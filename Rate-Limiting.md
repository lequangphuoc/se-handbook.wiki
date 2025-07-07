when a Public API limits the number of requests to its API ex: 60 requests per minute.
the API is protected from excessive requests from individual clients. If a client exceeds the limit of 60 requests/minute, subsequent requests will receive a HTTP 429 Too Many Requests response. 
How our client API consumer can handle it?

### Difference between Fixed Window and Sliding Window

Feature | FixedWindowRateLimiter | SlidingWindowRateLimiter
-- | -- | --
Window type | Fixed time intervals (e.g., 1 minute, 1 hour) | Rolling time window (e.g., any 60 seconds)
Request counting | Counts requests within each fixed interval | Counts requests within a continuously sliding window
Accuracy | Simple but can allow bursts at window edges | More accurate and smoother request control
Implementation complexity | Easy to implement | Slightly more complex
Best suited for | Simple rate limiting with relaxed constraints | Strict rate limits or when backend services are sensitive to bursts

1. UseFixedWindow

```
builder.Services.AddHttpClient("Aircall", client =>
{
    client.BaseAddress = new Uri("https://api.aircall.io/");
})
.AddResilienceHandler("aircall-pipeline", pipeline =>
{
    pipeline.AddRateLimiter("rate-limiter", limiter =>
    {
        limiter.UseFixedWindow(options =>
        {
           options.PermitLimit = 60;
           options.Window = TimeSpan.FromMinutes(1);
           options.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
           options.QueueLimit = 10;
        });
    });
});
```

2. UseSlidingWindow

```
builder.Services.AddHttpClient("Aircall", client =>
{
    client.BaseAddress = new Uri("https://api.aircall.io/");
})
.AddResilienceHandler("aircall-pipeline", pipeline =>
{
    pipeline.AddRateLimiter("rate-limiter", limiter =>
    {
        limiter.UseSlidingWindow(options =>
        {
            options.PermitLimit = 60;
            options.Window = TimeSpan.FromMinutes(1);
            options.SegmentsPerWindow = 6;
            options.QueueLimit = 10;
        });
    });
});
```

If the following headers are available in API headers' responses when the rate limit has been reached, we can update on your API usage:

![image](https://github.com/user-attachments/assets/3a08f06c-6bb5-4d6c-942a-207c8f9ced14)

```
using System.Net;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;

public class ProactiveRateLimitHandler : DelegatingHandler
{
    // Sử dụng SemaphoreSlim để đảm bảo chỉ một luồng có thể cập nhật các biến tĩnh tại một thời điểm.
    private static readonly SemaphoreSlim _semaphore = new SemaphoreSlim(1, 1);

    private static int _remainingRequests = 60;
    private static DateTimeOffset _resetTime = DateTimeOffset.UtcNow.AddMinutes(1);

    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
    {
        await _semaphore.WaitAsync(cancellationToken); // Chờ để có quyền truy cập độc quyền.

        try
        {
            // Chỉ delay khi số lượng request còn lại thấp VÀ thời gian reset vẫn còn trong tương lai.
            if (_remainingRequests < 5 && _resetTime > DateTimeOffset.UtcNow)
            {
                var delay = _resetTime - DateTimeOffset.UtcNow;
                if (delay > TimeSpan.Zero)
                {
                    await Task.Delay(delay, cancellationToken);
                }
            }
        }
        finally
        {
            _semaphore.Release(); // Giải phóng semaphore để các request khác có thể tiếp tục.
        }

        var response = await base.SendAsync(request, cancellationToken);

        // Lấy và phân tích các header một cách riêng biệt.
        if (response.Headers.TryGetValues("X-AircallApi-Remaining", out var remainingValues))
        {
            if (int.TryParse(remainingValues.FirstOrDefault(), out var remaining))
            {
                Interlocked.Exchange(ref _remainingRequests, remaining);
            }
        }

        if (response.Headers.TryGetValues("X-AircallApi-Reset", out var resetValues))
        {
            if (long.TryParse(resetValues.FirstOrDefault(), out var unixTimestamp))
            {
                // Chỉ cập nhật _resetTime, không cần gán lại cho một biến mới.
                _resetTime = DateTimeOffset.FromUnixTimeSeconds(unixTimestamp);
            }
        }
        
        // Nếu nhận được lỗi 429, ta cũng nên chờ cho đến khi thời gian reset.
        if (response.StatusCode == HttpStatusCode.TooManyRequests)
        {
             if (_resetTime > DateTimeOffset.UtcNow)
             {
                var delay = _resetTime - DateTimeOffset.UtcNow;
                if (delay > TimeSpan.Zero)
                {
                    await Task.Delay(delay, cancellationToken);
                }
             }
        }

        return response;
    }
}

```
