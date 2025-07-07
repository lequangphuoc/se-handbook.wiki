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
public class ProactiveRateLimitHandler : DelegatingHandler
{
    private static int _remainingRequests = 60;
    private static DateTimeOffset? _resetTime = DateTimeOffset.UtcNow.AddMinutes(1);

    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
    {
        var delay = _resetTime.Value - DateTimeOffset.UtcNow;
        
        if (_remainingRequests < 5) 
        {
            await Task.Delay(delay, cancellationToken);
        }

        var response = await base.SendAsync(request, cancellationToken);

        if (response.Headers.TryGetValues("X-AircallApi-Remaining", out var values))
        {
            if (int.TryParse(values.FirstOrDefault(), out var remaining))
            {
                Interlocked.Exchange(ref _remainingRequests, remaining);
            }
        }

        if (response.StatusCode == HttpStatusCode.TooManyRequests || 
            response.Headers.TryGetValues("X-AircallApi-Reset", out var values))
        {
            var resetValue = values.FirstOrDefault();
            if (long.TryParse(resetValue, out var unixTimestamp))
            {
                _resetTime = DateTimeOffset.FromUnixTimeSeconds(unixTimestamp);
            }
        }

        return response;
    }
}
```
