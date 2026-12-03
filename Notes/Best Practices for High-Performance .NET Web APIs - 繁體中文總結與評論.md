# 《Best Practices for High-Performance .NET Web APIs》繁體中文總結與評論

> 原文：[Best Practices for High-Performance .NET Web APIs](<../Orignal/Best Practices for High-Performance .md>)
> 主題：ASP.NET Core Web API 效能、資料存取、快取與流量治理
> 筆記說明：依原文 12 項技巧整理；標示「實務補充」與「原文修正」的內容為額外分析，並附官方文件。原文的 .NET 9 數據保留其版本背景。
> 範例說明：各節程式片段獨立示範；`AppDbContext`、Entity、DTO 與 Service 須由實際專案提供，服務註冊及資料庫連線設定依專案補齊。

---

## 📋 文章總結

這篇文章整理了 12 個改善 .NET Web API 效能的方向：非同步 I/O、資料庫查詢、縮小回傳資料、JSON 序列化、快取、壓縮、Middleware 順序、HTTP/2 與 HTTP/3、CDN、限流、Minimal APIs，以及 GraphQL。

可以把這些技巧歸納成三個目的：**減少重複工作、減少等待時占用的資源、減少需要傳輸與處理的資料。** 不過，各項技巧解決的瓶頸不同：`async` 主要改善 I/O 等待下的併發能力；索引與查詢設計影響資料取得成本；快取省去重複計算；壓縮與 CDN 改善傳輸。Minimal APIs 與 GraphQL 則涉及介面設計，是否值得採用，應由需求與量測結果決定。

---

### 1. 非同步程式設計（async / await）

API 常常需要等待資料庫、檔案或外部 HTTP 呼叫。使用真正的非同步 I/O，能讓執行緒在等待期間處理其他工作，提高同一台機器可承受的併發量。

**核心思想：讓等待 I/O 的請求釋放執行緒，改善資源使用效率。**

#### 常見問題

```csharp
// 即使底層是非同步 API，.Result 仍會同步阻塞目前的執行緒。
var orders = orderService.GetOrdersAsync(cancellationToken).Result;
```

#### 改善範例

```csharp
app.MapGet("/orders", async (
    IOrderService orderService,
    CancellationToken cancellationToken) =>
{
    var orders = await orderService.GetOrdersAsync(cancellationToken);
    return Results.Ok(orders);
});
```

**實務補充：** 呼叫鏈應一路使用非同步 API，避免 `.Result`、`.Wait()`，也不要用 `Task.Run` 包住同步資料庫查詢，期待它變成非同步 I/O。`async` 不會直接縮短 SQL 的執行時間，也不會讓 CPU 密集運算自動加速。[Microsoft：ASP.NET Core Best Practices](https://learn.microsoft.com/aspnet/core/fundamentals/best-practices)

`CancellationToken` 應繼續往下傳，讓下游支援取消的操作能在請求中止時停止不必要的工作。

---

### 2. 改善資料存取模式（EF Core / Dapper）

API 的瓶頸經常出現在 SQL、索引或資料庫往返次數。EF Core 與 Dapper 都需要良好的查詢設計，換 ORM 並不會自動修好慢查詢。

**核心思想：先處理查詢本身，再減少 ORM 額外的處理成本。**

```csharp
// 唯讀且需要實體物件的情境，可停用 Change Tracking。
var users = await db.Users
    .AsNoTracking()
    .Where(user => user.IsActive)
    .OrderBy(user => user.Id)
    .Take(100)
    .ToListAsync(cancellationToken);
```

重點包括：

- 觀察實際 SQL 與執行計畫，確認篩選、排序是否有適合的索引。
- 減少資料庫往返，留意迴圈查詢及 Lazy Loading 引起的 N+1 問題。
- Dapper 的查詢仍應參數化，並控制結果筆數與 SQL 成本。

索引也有寫入與儲存成本，應針對實際查詢設計；只加 `AsNoTracking()` 無法解決掃描大量資料的問題。[Microsoft：Efficient Querying](https://learn.microsoft.com/ef/core/performance/efficient-querying)

**實務補充：** 如果 `Select` 的結果只有 DTO 純量欄位，沒有 Entity 實例，EF Core 本來就不會追蹤 Entity；此時 `AsNoTracking()` 通常不再帶來追蹤方面的額外收益。[Microsoft：Tracking vs. No-Tracking Queries](https://learn.microsoft.com/ef/core/querying/tracking)

---

### 3. 用投影、篩選與分頁減少資料量（Projection / Filtering / Pagination）

只回傳需要的欄位與筆數，可以同時減少資料庫傳輸、物件配置、JSON 序列化與網路流量。這些限制應盡量在查詢仍為 `IQueryable` 時完成，讓資料庫執行。

**核心思想：在資料來源端就縮小結果，避免全部載入後才加工。**

#### 常見問題

```csharp
// 全部資料已載入記憶體，後面的篩選與分頁無法減少資料庫讀取量。
var allUsers = await db.Users.ToListAsync(cancellationToken);
var users = allUsers.Where(user => user.IsActive).Take(20).ToList();
```

#### 改善範例：Keyset Pagination

```csharp
app.MapGet("/users", async Task<IResult> (
    int? afterId,
    int? pageSize,
    AppDbContext db,
    CancellationToken cancellationToken) =>
{
    var size = pageSize ?? 20;
    if (afterId is < 0 || size is < 1 or > 100)
    {
        return Results.BadRequest("afterId 必須大於等於 0，pageSize 必須介於 1 到 100。");
    }

    var query = db.Users.Where(user => user.IsActive);
    if (afterId is int cursor)
    {
        query = query.Where(user => user.Id > cursor);
    }

    var users = await query
        .OrderBy(user => user.Id)
        .Take(size)
        .Select(user => new UserDto(user.Id, user.Name))
        .ToListAsync(cancellationToken);

    return Results.Ok(users);
});

public sealed record UserDto(int Id, string Name);
```

下一頁以這一頁最後一筆的 `Id` 作為 `afterId`。這個範例假設 `Id` 為正整數且有適當索引。

**原文修正：** 原文的 `Skip` / `Take` 缺少 `OrderBy`，結果順序沒有保證。無論採用哪種分頁，都應使用可唯一決定順序的排序，例如 `CreatedAt` 再加 `Id`，並驗證分頁參數。Offset 分頁可支援跳頁，但很深的頁數仍須處理前面被略過的資料；逐頁瀏覽可考慮上述 Keyset 分頁。分頁本身也不代表取得跨頁一致的資料快照。[Microsoft：Pagination](https://learn.microsoft.com/ef/core/querying/pagination)

原文查詢書籍時，若只需 `Author.Name`，通常可直接透過導覽屬性投影，不必為了 DTO 額外 `Include` 整個 Author；仍應確認產生的 SQL。[Microsoft：Efficient Querying](https://learn.microsoft.com/ef/core/performance/efficient-querying)

---

### 4. 降低 JSON 序列化成本（System.Text.Json）

原文建議使用內建的 `System.Text.Json`，並略過不需要的欄位。最直接的改善仍是設計精簡 DTO，避免把完整資料模型直接回傳。

**核心思想：先減少需要序列化的資料，再調整序列化選項。**

```csharp
using System.Text.Json.Serialization;

builder.Services
    .AddControllers()
    .AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.DefaultIgnoreCondition =
            JsonIgnoreCondition.WhenWritingNull;
    });
```

**原文修正：** `IgnoreNullValues = true` 已標示為 obsolete，應改用 `DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull`。[Microsoft：IgnoreNullValues](https://learn.microsoft.com/dotnet/api/system.text.json.jsonserializeroptions.ignorenullvalues)

省略 `null` 會改變回應內容，須確認客戶端允許「欄位不存在」與「欄位為 null」的差異。`CamelCase` 主要是命名契約，也不能直接視為效能優化。

上述設定適用於 Controllers；Minimal APIs 的 HTTP JSON 設定應使用 `ConfigureHttpJsonOptions`。若考慮更換序列化函式庫，應一起驗證相容性與實際負載表現，避免直接套用「一定比較快」的結論。[Microsoft：Minimal API responses](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/responses#configure-json-serialization-options)

---

### 5. 加入快取（Output Cache / Distributed Cache / HybridCache）

熱門商品、公開分類等資料若重複被讀取，可以透過快取省去重複查詢。但快取必須同時定義資料隔離、有效期限與更新後的失效方式。

**核心思想：省去重複工作，同時明確管理資料可以過期多久。**

| 技術 | 儲存內容／位置 | 實務重點 |
|------|---------------|----------|
| Output Cache | HTTP 回應 | 適合可共用的回應，須設計快取政策與變化維度 |
| `IMemoryCache` | 單一 Process 的資料 | 存取快，但不同應用程式實例各自持有一份 |
| `IDistributedCache` | 外部共用的資料快取 | 多實例可共用，仍有網路與序列化成本 |
| `HybridCache` | 本機記憶體，搭配可選的分散式快取 | 統一取得資料的流程，提供同一實例內的回源合併 |

#### Output Cache：公開商品列表

```csharp
builder.Services.AddOutputCache(options =>
{
    options.AddPolicy("PublicProducts", policy => policy
        .Expire(TimeSpan.FromSeconds(60))
        .Tag("products"));
});

var app = builder.Build();
app.UseOutputCache();

app.MapGet("/products", async (
    IProductService productService,
    CancellationToken cancellationToken) =>
{
    var products = await productService.GetPublicProductsAsync(cancellationToken);
    return Results.Ok(products);
}).CacheOutput("PublicProducts");
```

範例假設這是可共用、回傳數量受控的公開資料。若有驗證、授權或 CORS，Middleware 順序還需依第 7 節安排。

預設政策只快取 GET / HEAD 的 200 回應，且排除已驗證請求與設定 Cookie 的回應。商品異動後，可透過 `IOutputCacheStore.EvictByTagAsync` 讓 `products` 標籤失效。[Microsoft：Output caching](https://learn.microsoft.com/aspnet/core/performance/caching/output)

#### HybridCache：快取資料，保留回應處理彈性

需安裝 `Microsoft.Extensions.Caching.Hybrid` 並呼叫 `builder.Services.AddHybridCache()`；以下另假設已註冊 `IDbContextFactory<AppDbContext>`。

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Caching.Hybrid;

app.MapGet("/products/{id:int}", async Task<IResult> (
    int id,
    HybridCache cache,
    IDbContextFactory<AppDbContext> dbFactory,
    CancellationToken cancellationToken) =>
{
    var product = await cache.GetOrCreateAsync<ProductDto?>(
        $"product:v1:{id}",
        async token =>
        {
            await using var db = await dbFactory.CreateDbContextAsync(token);
            return await db.Products
                .Where(product => product.Id == id)
                .Select(product => new ProductDto(product.Id, product.Name, product.Price))
                .SingleOrDefaultAsync(token);
        },
        options: new HybridCacheEntryOptions
        {
            Expiration = TimeSpan.FromMinutes(5),
            LocalCacheExpiration = TimeSpan.FromSeconds(30)
        },
        cancellationToken: cancellationToken);

    return product is null ? Results.NotFound() : Results.Ok(product);
});

public sealed record ProductDto(int Id, string Name, decimal Price);
```

**原文修正：** 官方 API 注入型別是 `HybridCache`，不是原文的 `IHybridCache`；Factory 的參數是 `CancellationToken`，有效期限透過 `HybridCacheEntryOptions` 設定。上例在 Factory 內建立並釋放 DbContext，讓這次回源工作擁有自己的資料庫存取生命週期。[Microsoft：HybridCache](https://learn.microsoft.com/aspnet/core/performance/caching/hybrid)

**實務補充：** 單獨註冊 `AddHybridCache()` 不會自動連上 Redis；需要另行配置 `IDistributedCache`。同一個 `HybridCache` 實例會合併相同 Key 的並行回源，但這項協調不跨其他實例，不等於叢集的分散式鎖。[Microsoft：HybridCache](https://learn.microsoft.com/aspnet/core/performance/caching/hybrid)

設計時還要回答：

- 多商店資料是否把 `ShopId` 納入 Key？價格是否依幣別、會員等級而異？
- 更新後，哪些資料快取與 HTTP 回應快取要失效？各節點本機副本如何到期或更新？
- 快取服務不可用時，資料庫能否承受回源流量？

Redis 等外部快取可獨立於應用程式重啟而存在，但資料仍可能到期、被淘汰或受服務故障影響，不能當成唯一的業務資料來源。

---

### 6. 啟用回應壓縮（Brotli / Gzip）

JSON、HTML 等文字資料通常具有良好的壓縮空間。壓縮能減少傳輸位元組，但會增加 CPU 成本，應觀察壓縮前後的回應大小與延遲。

**核心思想：用適量 CPU 換取較小的網路傳輸量。**

```csharp
using System.IO.Compression;
using Microsoft.AspNetCore.ResponseCompression;

builder.Services.AddResponseCompression(options =>
{
    // 此範例限已評估適合壓縮的公開回應。
    options.EnableForHttps = true;
    options.Providers.Add<BrotliCompressionProvider>();
    options.Providers.Add<GzipCompressionProvider>();
});

builder.Services.Configure<BrotliCompressionProviderOptions>(options =>
{
    options.Level = CompressionLevel.Fastest;
});

builder.Services.Configure<GzipCompressionProviderOptions>(options =>
{
    options.Level = CompressionLevel.Fastest;
});

var app = builder.Build();
app.UseResponseCompression();
```

**實務補充：** 是否壓縮還取決於客戶端 `Accept-Encoding`、回應 MIME Type 等條件。已壓縮圖片或很小的回應，收益可能不足以抵銷成本；若壓縮由反向代理或 CDN 處理，也應先確認那一層的設定。[Microsoft：Response compression](https://learn.microsoft.com/aspnet/core/performance/response-compression)

**原文修正：** `EnableForHttps = true` 不是一律適用的設定。官方預設關閉 HTTPS 壓縮，原因包含動態敏感內容的 BREACH 風險；啟用時應依回應內容評估。[Microsoft：Response compression](https://learn.microsoft.com/aspnet/core/performance/response-compression)

---

### 7. 正確安排 Middleware Pipeline

Middleware 的請求階段依註冊順序執行，回應階段則反向通過已進入的 Middleware。會提早回傳的元件，可能讓後面元件沒有執行機會，因此順序同時影響功能、權限檢查與效能。

**核心思想：依相依關係與是否會提早回傳，決定 Middleware 順序。**

```csharp
// 假設對應服務、驗證機制與 WebClient CORS Policy 均已完成註冊。
app.UseHttpsRedirection();
app.UseResponseCompression();
app.UseStaticFiles(); // 此位置提供的是公開靜態檔案。

app.UseRouting();
app.UseCors("WebClient");
app.UseAuthentication();
app.UseRateLimiter(); // 可使用路由資訊與已驗證的使用者身分。
app.UseAuthorization();
app.UseOutputCache();

app.MapControllers();
```

壓縮若需涵蓋靜態檔案，應放在提供檔案的元件之前；Authentication 應先於 Authorization。Output Cache 應放在適用的 Routing、CORS、Authentication 與 Authorization 之後，避免快取提早回傳而略過必要處理。[Microsoft：Middleware](https://learn.microsoft.com/aspnet/core/fundamentals/middleware), [Microsoft：Output caching](https://learn.microsoft.com/aspnet/core/performance/caching/output)

上例把限流放在 Output Cache 之前，因此命中快取的 API 請求也會計入限額。這是這個流程的選擇，並非所有專案都只有一種有效排列。

---

### 8. 使用 HTTP/2 與 HTTP/3

HTTP/2 支援單一連線上的多路復用；HTTP/3 使用 QUIC，改善 TCP 層級的隊頭阻塞問題。收益與網路延遲、封包遺失、連線重用及請求模式有關。

**核心思想：改善連線與傳輸效率，仍須搭配後端查詢與處理效能。**

```csharp
using Microsoft.AspNetCore.Server.Kestrel.Core;

builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(5001, listenOptions =>
    {
        listenOptions.Protocols = HttpProtocols.Http1AndHttp2AndHttp3;
        listenOptions.UseHttps();
    });
});
```

這只是 Kestrel 端設定，還需要可用的憑證與部署環境支援。HTTP/3 依賴 QUIC / MsQuic、HTTPS，以及對應的 UDP 連線能通過網路設備；應保留 HTTP/1.1、HTTP/2 的相容路徑。[Microsoft：Kestrel HTTP/3](https://learn.microsoft.com/aspnet/core/fundamentals/servers/kestrel/http3)

**實務補充：** 若前面有 CDN、Load Balancer 或反向代理，應分別確認「客戶端到代理」與「代理到應用程式」的協定。不能只改 Kestrel，就假設所有使用者已透過 HTTP/3 存取；客戶端的支援與協定協商仍會影響結果。

---

### 9. 使用 CDN（Content Delivery Network）

CDN 把可快取內容放到接近使用者的邊緣節點，減少回源流量及跨區傳輸延遲。原文以遠端使用者讀取圖片、CSS、JavaScript 等靜態內容為主要場景。

**核心思想：讓可共用內容就近提供，降低 Origin 的重複服務成本。**

| 內容 | 快取設計重點 |
|------|--------------|
| 商品圖片、版本化 JS / CSS | 檔名或 URL 帶版本，搭配適當的有效期限 |
| 公開商品資訊 | 決定資料更新容忍時間，以及更新後的失效策略 |
| 訂單、會員資料、個人化價格 | 先確認授權與資料隔離，不能直接沿用公開內容政策 |

```text
未命中：使用者 → CDN 邊緣節點 → Origin
已命中：使用者 → CDN 邊緣節點 → 回傳內容
```

**實務補充：** CDN 是否有幫助，應觀察命中率、回源流量與使用者端延遲。若快取 Key 遺漏商店、語系或其他影響內容的維度，即使回應很快，也可能回傳錯誤內容。

---

### 10. 限流與節流（Rate Limiting / Throttling）

限流讓 API 在過量請求下保有可預期的資源使用，也能依使用者或方案分配配額。它的目的包含保護容量與公平使用，並不會讓單一 SQL 自動執行得更快。

**核心思想：在超出容量前限制工作量，避免所有請求一起變慢。**

```csharp
using System.Threading.RateLimiting;

builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    options.AddPolicy("per-client", context =>
    {
        var subject = context.User.FindFirst("sub")?.Value;
        var key = subject is not null
            ? $"user:{subject}"
            : $"ip:{context.Connection.RemoteIpAddress?.ToString() ?? "unknown"}";

        return RateLimitPartition.GetFixedWindowLimiter(key, _ =>
            new FixedWindowRateLimiterOptions
            {
                PermitLimit = 100,
                Window = TimeSpan.FromMinutes(1),
                AutoReplenishment = true,
                QueueLimit = 0
            });
    });
});

// Middleware 順序參考第 7 節；若不使用驗證，則以 IP 分組。
app.MapGet("/limited-ping", () => Results.Ok("pong"))
    .RequireRateLimiting("per-client");
```

這是依已驗證 `sub` Claim 或來源 IP 分組的端點政策；`sub` 必須由可信任的驗證機制提供。這個範例的每個 Key，在單一應用程式實例內每個固定視窗可通過 100 次請求，超額不排隊並回傳 429。[Microsoft：Rate limiting](https://learn.microsoft.com/aspnet/core/performance/rate-limit)

**實務補充：**

- Fixed Window 在視窗交界可能出現集中突發；需要時可評估 Sliding Window、Token Bucket 或 Concurrency Limiter。
- IP 可能代表公司 NAT 或代理，未必是一位使用者；代理後方的真實 IP 必須依可信任代理設定處理。
- 應用程式內的限流器不會自動跨節點共用計數。需要整體配額時，應在 Gateway 等適當層級協調。
- 應用層限流無法單獨承擔大規模 DDoS 防護。[Microsoft：Rate limiting](https://learn.microsoft.com/aspnet/core/performance/rate-limit)

---

### 11. 評估 Minimal APIs

Minimal APIs 可減少 MVC 部分處理流程與設定成本，適合希望以輕量端點組織 API 的情境。端點仍可使用 DI、授權、驗證及 Filters，業務流程也可交給適當的 owner 處理。

**核心思想：依功能需求與量測結果選擇端點模型。**

```csharp
app.MapGet("/customers/{id:int}", async Task<IResult> (
    int id,
    AppDbContext db,
    CancellationToken cancellationToken) =>
{
    var customer = await db.Customers
        .Where(customer => customer.Id == id)
        .Select(customer => new CustomerDto(customer.Id, customer.Name))
        .SingleOrDefaultAsync(cancellationToken);

    return customer is null ? Results.NotFound() : Results.Ok(customer);
});

public sealed record CustomerDto(int Id, string Name);
```

**原文修正：** 原文直接使用 `_dbContext`，卻未展示它在 Minimal API 中的取得方式。上例透過 Handler 參數注入每次請求使用的 DbContext，避免誤把共用 DbContext 捕捉進端點。

**數據解讀：** 「RPS 增加 15%、記憶體減少 93%」出現在 .NET 9 公告的 TechEmpower 基準測試，官方將記憶體下降連結到 Server GC 的改變。這不能解讀成「把 Controllers 改成 Minimal APIs，就普遍會得到這些收益」。[Microsoft：Announcing .NET 9](https://devblogs.microsoft.com/dotnet/announcing-dotnet-9/)

若主要延遲來自慢 SQL、外部服務或過大 Payload，應先改善那些成本，再評估遷移端點模型的價值。

---

### 12. 依需求評估 GraphQL

GraphQL 讓客戶端宣告需要的欄位，也能在一次 HTTP 請求內查詢多個資源，適合不同畫面對資料形狀有不同需求的場景。它能改善資料取得介面的彈性，但實際資料庫工作量仍取決於 Resolver 設計。

**核心思想：減少客戶端資料拼裝與不必要欄位，同時管理伺服器端查詢成本。**

以下示範兩個 Query 根欄位的 Resolver；假設已註冊 `IDbContextFactory<AppDbContext>`，Hot Chocolate 套件與 Schema 註冊須依專案版本設定。

```csharp
using HotChocolate;
using Microsoft.EntityFrameworkCore;

public sealed class Query
{
    [GraphQLName("productById")]
    public async Task<ProductDto?> GetProductByIdAsync(
        int id,
        IDbContextFactory<AppDbContext> dbFactory,
        CancellationToken cancellationToken)
    {
        await using var db = await dbFactory.CreateDbContextAsync(cancellationToken);
        return await db.Products
            .Where(product => product.Id == id)
            .Select(product => new ProductDto(product.Id, product.Name, product.Price))
            .SingleOrDefaultAsync(cancellationToken);
    }

    [GraphQLName("reviewsByProductId")]
    public async Task<List<ReviewDto>> GetReviewsByProductIdAsync(
        int productId,
        IDbContextFactory<AppDbContext> dbFactory,
        CancellationToken cancellationToken)
    {
        await using var db = await dbFactory.CreateDbContextAsync(cancellationToken);
        return await db.Reviews
            .Where(review => review.ProductId == productId)
            .OrderBy(review => review.Id)
            .Take(100)
            .Select(review => new ReviewDto(review.Id, review.Content, review.Rating))
            .ToListAsync(cancellationToken);
    }
}

public sealed record ProductDto(int Id, string Name, decimal Price);
public sealed record ReviewDto(int Id, string Content, int Rating);
```

```graphql
query {
  productById(id: 1) {
    id
    name
    price
  }
  reviewsByProductId(productId: 1) {
    id
    content
    rating
  }
}
```

這裡商品與評論都位於 Query 根層，與 C# 定義一致。範例評論最多回傳 100 筆，正式介面還應提供分頁。平行執行的 Resolver 不應共用同一個正在使用的 DbContext；上例透過 Factory，讓每個 Resolver 各自建立並釋放 DbContext。[ChilliCream：Resolvers](https://chillicream.com/docs/hotchocolate/resolvers), [Microsoft：DbContext threading](https://learn.microsoft.com/ef/core/dbcontext-configuration/#avoiding-dbcontext-threading-issues)

**原文修正：**

- 有方法使用 `await` 卻未宣告 `async`，也有回傳 `Task<Review>`、實際卻回傳評論清單等型別錯誤，原始片段不能直接編譯。
- 原文只定義 Query 根欄位，卻在查詢中把評論與推薦放到 Product 之下；要這樣巢狀查詢，需另外定義 Product 上的對應欄位與 Resolver。
- Hot Chocolate 的預設命名會移除方法的 `Get` 前綴與 `Async` 後綴。上例用 `[GraphQLName]` 明確指定名稱，避免 C# 方法名稱與 Schema 欄位混淆。[ChilliCream：Queries](https://chillicream.com/docs/hotchocolate/defining-a-schema/queries)

**實務補充：** 一次 HTTP 請求仍可能觸發大量 SQL。巢狀關聯查詢應處理 N+1，例如透過 DataLoader 批次載入；還需限制分頁與查詢成本。客戶端少選欄位，也不代表任意 Resolver 就會自動少查 SQL 欄位。[ChilliCream：DataLoader](https://chillicream.com/docs/hotchocolate/fetching-data/batching/dataloader), [ChilliCream：Securing Your API](https://chillicream.com/docs/hotchocolate/security)

---

## 🎯 專業 C#/.NET 資深工程師評論

### 整體評價

這篇文章適合建立 API 效能優化的方向清單，尤其是非同步 I/O、查詢最佳化、投影、分頁與快取。這些技巧能直接對應到執行緒、資料庫、記憶體及網路成本，適合用來檢視現有 API。

限制在於，文章把效能改善、容量保護與架構選型放在同一份清單，容易讓讀者把「導入更多技術」當成優化進度。實務上必須先確定哪一段成本占比最高；Minimal APIs、GraphQL 或 HTTP/3 的價值，都應放回實際負載中評估。原文部分範例也有 API 或型別錯誤，需修正後使用。

### 值得肯定的地方

**資料量控制具有連鎖收益。** 例如列表只選取 4 個欄位、每次回傳 20 筆，除了改善 SQL 結果量，也能減少物件配置、序列化及傳輸成本。這是很值得優先檢查的方向。

**把非同步與快取納入基礎設計很務實。** 前者讓 I/O 等待更有效率，後者減少重複回源；搭配適當的查詢設計，才有機會在高流量下維持穩定延遲。

**文章最後有要求逐步量測。** 這應該貫穿整個流程，讓每次修改都能回答「改善了什麼、付出什麼成本」。

### 可以更深入的地方

#### 先分清楚延遲、吞吐量與容量保護

| 目標 | 例子 | 建議觀察 |
|------|------|----------|
| 降低單次請求延遲 | 修正慢查詢、減少依賴呼叫 | p50 / p95 / p99、SQL 與外部呼叫耗時 |
| 提高可持續吞吐量 | 非同步 I/O、減少配置與重複查詢 | 成功 RPS、CPU、GC、Thread Pool 與連線池等待 |
| 降低資料傳輸成本 | 投影、分頁、壓縮、CDN | 回應大小、傳輸時間、CDN 命中率與回源量 |
| 保護過載中的服務 | 限流、控制排隊與並行量 | 429 / 5xx、排隊時間、服務恢復情況 |

限流後延遲下降，可能是因為更多請求被拒絕；報告應同時列出成功吞吐量與拒絕比例。平均延遲也可能掩蓋少數非常慢的請求，因此應一起看尾端延遲。

#### 快取需要一致性與故障策略

多商店、多幣別與會員價格是常見例子：若 Key 未反映資料差異，快取會放大錯誤。資料更新後也要處理不同快取層與各節點副本；只寫 TTL，仍不足以描述業務可接受的資料新鮮度。

#### 非同步之後，仍要控制資源用量

資料庫連線池、外部服務與 CPU 都有容量上限。即使全程 `async`，無限制地展開並行工作，仍可能把壓力轉移到下游。查詢次數、逾時、取消與必要的並行限制，都應一起考量。

#### 用負載證據決定修改順序

1. 選定代表性的 Endpoint、資料量與請求比例，建立延遲、成功 RPS、錯誤率及資源用量基線。
2. 透過 Trace / SQL 診斷，找出主要時間花在應用程式、資料庫、外部服務或傳輸的哪一段。
3. 一次修改一個主要因素，觀察它是否真的減少對應成本。
4. 在相同條件下重測，快取情境分別確認命中與未命中的行為。
5. 以 API 負載測試驗證整體結果；個別方法的 Microbenchmark 作為局部證據。

以上是本筆記依原文整理的實務判斷流程，實際優先順序應由量測結果決定。

### 總結評分

| 面向 | 評分 |
|------|------|
| 實用性 | ⭐⭐⭐⭐☆ |
| 深度 | ⭐⭐⭐☆☆ |
| 新穎性 | ⭐⭐☆☆☆ |
| 範例可直接採用程度 | ⭐⭐☆☆☆，快取與 GraphQL 等片段需補正 |
| 適合對象 | 已能開發 ASP.NET Core API，準備建立效能排查方法的初中階工程師 |

---

## 📝 複習重點

- **`async` 改善 I/O 等待下的資源使用；慢 SQL 仍須改善 SQL。**
- **資料限制盡量放在資料庫查詢端：先篩選、排序、分頁與投影，再取回結果。**
- **快取設計要說清楚 Key、TTL、失效方式與資料隔離。**
- **壓縮、CDN 與 HTTP 協定的收益，必須連同部署拓樸與客戶端一起確認。**
- **限流保護容量；Minimal APIs 與 GraphQL 則依需求和證據選用。**

## 延伸閱讀

- [Microsoft：ASP.NET Core Best Practices](https://learn.microsoft.com/aspnet/core/fundamentals/best-practices)：建立非同步、熱點與資源使用的基本觀念。
- [Microsoft：EF Core Efficient Querying](https://learn.microsoft.com/ef/core/performance/efficient-querying)：理解索引、投影、結果數量與關聯載入成本。
- [Microsoft：HybridCache](https://learn.microsoft.com/aspnet/core/performance/caching/hybrid)：核對快取 API、回源合併及分散式快取設定。
- [Microsoft：Rate limiting](https://learn.microsoft.com/aspnet/core/performance/rate-limit)：比較限流演算法與分組政策。
- [ChilliCream：DataLoader](https://chillicream.com/docs/hotchocolate/fetching-data/batching/dataloader)：理解 GraphQL 的 N+1 與批次載入。
