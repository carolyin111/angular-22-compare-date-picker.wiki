# 任務：消除 AG Grid「grid has been destroyed」warning（#26）的全專案重構

  ## 背景

  專案路徑：`<填入專案根目錄>`
  框架：Angular（standalone components），AG Grid 版本：`<填入版本，例如 33.x>`
  套件名稱：`ag-grid-angular`、`ag-grid-community`（若有 enterprise 也一併注意）

  升級 AG Grid 後，執行期出現以下 warning：

  ```
  AG Grid: error #26 Grid API function getRowNode() cannot be called as the grid has been destroyed.
  Either clear local references to the grid api, when it is destroyed, or check gridApi.isDestroyed() to avoid calling methods against a destroyed grid.
  ```

  根本原因：持有 grid 的 component 被銷毀後（`@if` / `*ngIf` 移除、route 切換、dialog 關閉、grid 重建），
  存在 component 屬性、service、或非同步 callback（HTTP subscribe、setTimeout、interval、WebSocket）
  裡的 `GridApi` 參考仍然存在，之後被呼叫就觸發 warning。

  AG Grid 官方建議（Grid Lifecycle → Grid Pre-Destroyed）：
  1. 在 `gridOptions.onGridPreDestroyed` 內把保存的 api 參考清為 `null`。
  2. 非同步 callback 呼叫 api 前檢查 `api.isDestroyed()`。
  3. **Angular 專屬限制**：`gridPreDestroyed` 必須透過 `gridOptions` 註冊，
     不能用 template 的 `(gridPreDestroyed)="..."` @Output 綁定，否則不會正確觸發。

  ## 目標

  1. 全專案不再出現 error #26 warning。
  2. 所有 `GridApi` 的存取集中到一個共用的 `SafeGridApi` wrapper，不再有裸露的 `gridApi` 屬性。
  3. 所有會呼叫 grid api 的 RxJS 訂閱都綁定 component 生命週期（`takeUntilDestroyed`）。
  4. 不改變任何既有功能行為，不改 UI。

  ## 絕對限制

  - 不得升級或降級任何套件版本。
  - 不得修改 grid 的 columnDefs、rowData 來源、業務邏輯；只處理 api 參考的生命週期。
  - 不得刪除任何既有的 `onGridReady` 內的業務邏輯，必須保留並透過 wrapper 轉呼叫。
  - 不得使用 `any` 繞過型別。
  - 每個 commit 必須可編譯（`ng build` 通過）且 lint 通過。
  - 遇到無法確定的情況（例如 service 跨多個 grid 共用 api、動態建立 grid），先停下來在回報中說明，不要猜。

  ## 第 0 步：盤點（先做，不要改任何程式碼）

  執行以下搜尋並整理成清單，輸出到 `docs/ag-grid-api-audit.md`：

  ```bash
  grep -rnE "gridApi|: GridApi|<GridApi|event\.api|params\.api|\.api\b" src --include=*.ts | grep -v node_modules
  grep -rnE "\(gridReady\)|\(gridPreDestroyed\)|\[gridOptions\]" src --include=*.html
  grep -rnE "onGridReady|onGridPreDestroyed" src --include=*.ts
  ```

  清單需包含每個檔案的以下欄位：

  | 檔案 | 類型（component / service / directive / 其他） | 存 api 的方式 | 呼叫 api 的非同步來源（HTTP / timer / socket / 無） | 風險等級（高：service 持有；中：component 有非同步呼叫；低：只在同步事件內呼叫） |

  盤點完成後，先回報清單，等待確認後再進入第 1 步。
  （若被指示「直接執行」，則依風險等級由高到低依序處理。）

  ## 第 1 步：建立共用 wrapper

  新增檔案 `src/app/shared/grid/safe-grid-api.ts`，內容如下（可依專案 lint 規則微調格式，不得改語意）：

  ```ts

```ts
import { GridApi, GridOptions, GridPreDestroyedEvent, GridReadyEvent } from 'ag-grid-community';

/**
 * 包裝 AG Grid 的 GridApi，確保 grid 銷毀後不會再被呼叫。
 *
 * 用法：
 *   readonly grid = new SafeGridApi<Row>();
 *   gridOptions = this.grid.attach({ ...原本的 options });
 *   this.grid.run(api => api.getRowNode(id));
 */
export class SafeGridApi<TData = unknown> {
  private api: GridApi<TData> | null = null;

  /**
   * 回傳一份新的 GridOptions，自動掛上 onGridReady / onGridPreDestroyed。
   * 原本 options 內的同名 handler 會被保留並依序呼叫。
   */
  attach(options: GridOptions<TData> = {}): GridOptions<TData> {
    return {
      ...options,
      onGridReady: (event: GridReadyEvent<TData>) => {
        this.api = event.api;
        options.onGridReady?.(event);
      },
      onGridPreDestroyed: (event: GridPreDestroyedEvent<TData>) => {
        options.onGridPreDestroyed?.(event);
        this.api = null;
      },
    };
  }

  /** grid 還活著才執行 fn；否則回傳 undefined，不丟錯、不印 warning。 */
  run<R>(fn: (api: GridApi<TData>) => R): R | undefined {
    const api = this.api;
    if (!api || api.isDestroyed()) {
      return undefined;
    }
    return fn(api);
  }

  /** grid 是否可用。 */
  get isReady(): boolean {
    return this.api !== null && !this.api.isDestroyed();
  }

  /** 手動清除（給 service 或特殊情境用）。 */
  detach(): void {
    this.api = null;
  }
}
```

同時新增單元測試 `src/app/shared/grid/safe-grid-api.spec.ts`，至少涵蓋：
- `attach` 後觸發 `onGridReady`，`run` 能拿到 api。
- 觸發 `onGridPreDestroyed` 後，`run` 回傳 `undefined` 且不呼叫 fn。
- api 的 `isDestroyed()` 回傳 true 時，`run` 不呼叫 fn。
- 原本 options 內的 `onGridReady` / `onGridPreDestroyed` 仍被呼叫。

## 第 2 步：逐一重構 component（依風險由高到低）

對每個持有 `GridApi` 的 component，套用以下轉換：

### 2a. 屬性與 options

**改前：**
```ts
private gridApi!: GridApi;
gridOptions: GridOptions = { rowSelection: 'multiple', /* ... */ };

onGridReady(event: GridReadyEvent) {
  this.gridApi = event.api;
  this.loadData();
}
```

**改後：**
```ts
readonly grid = new SafeGridApi<Row>();   // Row 換成該 grid 的資料型別

gridOptions: GridOptions<Row> = this.grid.attach({
  rowSelection: 'multiple', /* ... 原本的 options 照搬 */
  onGridReady: () => this.loadData(),      // 原本 onGridReady 內的業務邏輯移到這裡
});
```

### 2b. Template

**改前：**
```html
<ag-grid-angular [gridOptions]="gridOptions" (gridReady)="onGridReady($event)" ... />
```

**改後：**
```html
<ag-grid-angular [gridOptions]="gridOptions" ... />
```

移除 `(gridReady)` 與任何 `(gridPreDestroyed)` 綁定；其他 input/output 綁定不動。
若 template 原本沒用 `[gridOptions]` 而是把每個 option 拆成獨立 input，仍要加上 `[gridOptions]="gridOptions"`，
獨立 input 可保留（AG Grid 會合併），但 `onGridReady` / `onGridPreDestroyed` 只能放在 gridOptions。

### 2c. 所有呼叫點

把每一處 `this.gridApi.xxx(...)` 改為 `this.grid.run(api => api.xxx(...))`。

```ts
// 改前
const node = this.gridApi.getRowNode(id);
node?.setSelected(true);
this.gridApi.setGridOption('rowData', rows);

// 改後
const node = this.grid.run(api => api.getRowNode(id));
node?.setSelected(true);
this.grid.run(api => api.setGridOption('rowData', rows));
```

注意事項：
- 若原本有 `if (this.gridApi)` 之類的守衛，直接移除，`run` 已經處理。
- 若呼叫結果有用到回傳值，型別會變成 `R | undefined`，下游要正確處理 undefined，不得用 `!` 斷言。
- 若在一個方法內連續呼叫多次 api，可合併成一個 `run` 區塊。

### 2d. 非同步訂閱

所有在 callback 內呼叫 grid api 的 RxJS 訂閱，加上 `takeUntilDestroyed`：

```ts
import { DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

private readonly destroyRef = inject(DestroyRef);

ngOnInit(): void {
  this.orderService.updates$
    .pipe(takeUntilDestroyed(this.destroyRef))
    .subscribe(update => {
      this.grid.run(api => api.applyTransaction({ update: [update] }));
    });
}
```

`setTimeout` / `setInterval` 若無法改成 RxJS，至少在 `ngOnDestroy` 清掉 timer，callback 內一律走 `run`。

## 第 3 步：重構 service 層（高風險）

對每個存有 `GridApi` 的 service：

- Service 改為持有 `SafeGridApi` 實例（由 component 註冊），而不是裸 `GridApi`。
- Component 在 `ngOnInit` 或 `onGridReady` 呼叫 `service.register(this.grid)`，
  在 `ngOnDestroy` 呼叫 `service.unregister(this.grid)`。
- Service 內所有 api 呼叫改走 `run`。

範例：

```ts
@Injectable({ providedIn: 'root' })
export class ActiveGridService {
  private active: SafeGridApi | null = null;

  register(grid: SafeGridApi): void { this.active = grid; }
  unregister(grid: SafeGridApi): void { if (this.active === grid) this.active = null; }

  exportCsv(): void { this.active?.run(api => api.exportDataAsCsv()); }
}
```

若一個 service 同時管理多個 grid（例如用 key 對應），改為 `Map<string, SafeGridApi>`，邏輯相同。
若發現 service 的設計無法用這個模式處理，停下來回報，不要自行發明新架構。

## 第 4 步：驗證

每完成一個檔案群組（例如一個 feature module）就執行：

```bash
npx ng build
npx ng lint
npx ng test --watch=false
```

全部完成後，再做以下確認並把結果寫進回報：

1. `grep -rnE "gridApi|: GridApi\b" src --include=*.ts` 應只剩 `safe-grid-api.ts` 與其 spec。
2. `grep -rn "(gridReady)" src --include=*.html` 應為 0 筆。
3. `grep -rn "(gridPreDestroyed)" src --include=*.html` 應為 0 筆。
4. 若專案有 e2e 或可啟動的 dev server，啟動後操作以下情境並確認 console 無 error #26：
   - 進入有 grid 的頁面，等資料載入後立刻切換 route。
   - 開啟含 grid 的 dialog，在資料載入中關閉。
   - 用 `@if` 切換 grid 顯示／隱藏後再操作工具列。

## 第 5 步：提交

- 分支名稱：`refactor/ag-grid-safe-api`
- 每個 commit 範圍：第 1 步一個 commit；之後每個 feature 目錄一個 commit；service 層一個 commit。
- Commit message 格式：`refactor(grid): <範圍> 改用 SafeGridApi 避免 destroyed api 呼叫`
- 不要 squash，保留逐步 commit 方便 review。

## 回報格式

完成後（或中途遇到阻塞時）以下列格式回報：

```
## 盤點結果
- 共 N 個檔案持有 GridApi：component X 個、service Y 個、其他 Z 個

## 已完成
- [檔案路徑]：改了什麼（一行）
- ...

## 未處理 / 需要決定
- [檔案路徑]：原因，以及建議的處理方式

## 驗證結果
- ng build：通過 / 失敗（附錯誤）
- ng lint：通過 / 失敗
- ng test：N 通過 / M 失敗（附失敗測試名稱）
- grep 殘留檢查：4 項各自結果
- 手動情境：各情境是否仍出現 #26

## 風險提醒
- 任何行為可能改變的地方（例如原本 `gridApi!` 斷言的地方現在變成靜默略過）
```

兩個使用上的提醒：

- 先只跑第 0 步。盤點清單出來後你再決定要不要讓 agent 一路做到底，這樣可以避免它在 service 層自作主張。
- 「靜默略過」是刻意的設計。run 在 grid 已銷毀時什麼都不做，這在絕大多數情況是正確的，但若你有某些操作「grid 不在就應該報錯」，請在 prompt 的「絕對限制」補一條把那些地方列出來。
