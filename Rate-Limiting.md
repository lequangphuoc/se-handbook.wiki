when a Public API limits the number of requests to its API ex: 60 requests per minute. How our client API consumer can handle it?

### Difference between Fixed Window and Sliding Window

Feature | FixedWindowRateLimiter | SlidingWindowRateLimiter
-- | -- | --
Window type | Fixed time intervals (e.g., 1 minute, 1 hour) | Rolling time window (e.g., any 60 seconds)
Request counting | Counts requests within each fixed interval | Counts requests within a continuously sliding window
Accuracy | Simple but can allow bursts at window edges | More accurate and smoother request control
Implementation complexity | Easy to implement | Slightly more complex
Best suited for | Simple rate limiting with relaxed constraints | Strict rate limits or when backend services are sensitive to bursts