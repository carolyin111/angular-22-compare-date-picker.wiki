這個 warning 的根本原因是：持有 grid 的 Angular component 被銷毀後（@if/*ngIf 移除、route 切換、dialog 關閉），你存在 component、service 或非同步 callback 裡的 GridApi 參考還活著，之後有人拿它呼叫方法就會觸發。修正的大方向有三層，建議由上往下做。

方向一：集中管理 api 參考，而不是每個 component 各自處理

你專案裡 ag-grid 用在很多地方，逐一加 onGridPreDestroyed 會很分散。建議寫一個共用的 wrapper，把「取得 api、檢查是否還活著、銷毀時清掉」封裝起來。

// shared/grid/safe-grid-api.ts
import { GridApi, GridOptions, GridReadyEvent } from 'ag-grid-community';

export class SafeGridApi {
  private api: GridApi | null = null;

  /** 給 gridOptions 用，會自動掛上 onGridReady / onGridPreDestroyed */
  attach<T = unknown>(options: GridOptions<T> = {}): GridOptions<T> {
    return {
      ...options,
      onGridReady: (e: GridReadyEvent<T>) => {
        this.api = e.api;
        options.onGridReady?.(e);
      },
      onGridPreDestroyed: (e) => {
        options.onGridPreDestroyed?.(e);
        this.api = null;
      },
    };
  }

  /** 還活著才執行，否則靜默略過 */
  run<R>(fn: (api: GridApi) => R): R | undefined {
    const api = this.api;
    if (!api || api.isDestroyed()) {
      return undefined;
    }
    return fn(api);
  }

  get isReady(): boolean {
    return !!this.api && !this.api.isDestroyed();
  }
}

Component 端改成這樣用：

@Component({ /* ... */ })
export class OrderListComponent {
  readonly grid = new SafeGridApi();

  gridOptions: GridOptions<Order> = this.grid.attach({
    rowSelection: { mode: 'multiRow' },
    // 原本其他的 options 照放
  });

  onRefresh() {
    this.http.get<Order[]>('/api/orders').subscribe((rows) => {
      // component 若在 HTTP 回來前被銷毀，這裡什麼都不會發生
      this.grid.run((api) => api.setGridOption('rowData', rows));
    });
  }

  highlightRow(id: string) {
    const node = this.grid.run((api) => api.getRowNode(id));
    node?.setSelected(true);
  }
}

Template 只要綁 [gridOptions]，不要再用 (gridReady) 另外存一份 api。官方文件特別提到 gridPreDestroyed 在 Angular 必須走 gridOptions，@Output 綁定不會正確觸發。

<ag-grid-angular [gridOptions]="gridOptions" [rowData]="rows" />

方向二：非同步 callback 一律過 isDestroyed() 或綁定 component 生命週期

最常中招的是 setTimeout、HTTP subscribe、interval、WebSocket 推播。除了上面 run() 的保護，RxJS 的訂閱也應該在 component 銷毀時一起停掉，避免 callback 根本不該跑：

import { DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

export class OrderListComponent {
  private destroyRef = inject(DestroyRef);

  ngOnInit() {
    this.socket.orderUpdates$
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe((update) => {
        this.grid.run((api) => api.applyTransaction({ update: [update] }));
      });
  }
}

這樣 component 一拆掉，訂閱就斷，不會留下指向已銷毀 grid 的 callback。

方向三：找出「跨 component 持有 api」的地方

如果你有 service 存 GridApi（例如全域的 toolbar 操作某個 grid、export service），這種最危險，因為 service 活得比 component 久。建議改成：

- Service 不存 GridApi，改存 SafeGridApi 實例或改用事件通知 component 自己操作。
- 若真的要存，component 的 onGridPreDestroyed 要負責呼叫 service 清掉。

@Injectable({ providedIn: 'root' })
export class ActiveGridService {
  private active: SafeGridApi | null = null;

  register(grid: SafeGridApi) { this.active = grid; }
  unregister(grid: SafeGridApi) { if (this.active === grid) this.active = null; }

  exportCsv() { this.active?.run((api) => api.exportDataAsCsv()); }
}

實際排查的步驟

1. 全專案搜尋 gridApi、: GridApi、event.api、params.api，列出所有存參考的地方。
2. 先處理 service 層的（方向三），這些通常是真正會爆的來源。
3. 再把 component 的 (gridReady) 存法改成 SafeGridApi.attach()（方向一）。
4. 最後看非同步 callback，補 takeUntilDestroyed（方向二）。

另外一個常見陷阱：在同一個 component 裡用 @if 切換顯示 grid，grid 會被重建，但 component 沒被銷毀，所以舊的 gridApi 還掛在 component 上。onGridPreDestroyed 清 null 正是為了這種情況，SafeGridApi 的 attach 會自動處理。