# 06. Rate Limiter

## 1. Problem Statement

Design a rate limiter that restricts the number of API requests made by each user within a configurable time window.

## 2. Clarifying Questions

- Are request limits and time windows configurable?
- Are limits per user, endpoint, or globally?
- Are excess requests rejected or queued?
- Which rate-limiting algorithm should be used?
- What information should the result contain?

Assumptions:

- Limits are independent per user-endpoint combination.
- Use the Sliding Window Log algorithm.
- Excess requests are rejected immediately.
- The system is single-machine and in-memory.
- Concurrent requests are supported.

Out of scope: dynamic configuration, distributed rate limiting, background timers, API implementation, metrics, and monitoring.

## 3. Functional Requirements

- Configure request limits and window durations per endpoint.
- Accept requests containing a user ID and endpoint.
- Maintain request histories per user-endpoint combination.
- Remove expired request timestamps.
- Accept or reject requests based on the configured limit.
- Return status, remaining quota, and retry duration.
- Use a default configuration for unconfigured endpoints.

## 4. Classes and Methods

| Class | Responsibility | Methods |
|---|---|---|
| `RateLimitConfig` | Endpoint configurations | `endpoint_config()`, `get_config()` |
| `RateLimiter` | Request validation and timestamp tracking | `user_request()`, `remove_expired_requests()` |
| `RateLimitResult` | Immediate response object | `__init__(allowed, remaining, retry_after)` |

## 5. Data Structures

Configuration dictionary:

```python
config = {
    "/search": {
        "time_limit": 60,
        "request_count": 3,
    }
}
```

Request tracking dictionary:

```python
from collections import defaultdict, deque

requests = defaultdict(lambda: defaultdict(deque))

# requests[endpoint][user_id] = deque([timestamp1, timestamp2])
```

Each deque contains only accepted timestamps for one user-endpoint combination. Results are returned immediately, so no separate result database is required.

## 6. Core Logic

Sliding Window Log workflow:

1. Retrieve the endpoint configuration and user's deque.
2. Remove expired timestamps from the front of the deque.
3. If the deque is below the request limit, append the current timestamp and allow the request.
4. Otherwise, reject the request without modifying the deque.

```python
def user_request(self, user_id, endpoint, current_time):
    limit, window = self.config.get_config(endpoint)
    queue = self.requests[endpoint][user_id]

    while queue and current_time - queue[0] >= window:
        queue.popleft()

    if len(queue) < limit:
        queue.append(current_time)
        return RateLimitResult(
            allowed=True,
            remaining=limit - len(queue),
            retry_after=0,
        )

    retry_after = queue[0] + window - current_time

    return RateLimitResult(
        allowed=False,
        remaining=0,
        retry_after=retry_after,
    )
```

Example with a limit of three requests per 60 seconds:

```text
Requests at 0s, 10s, 20s → accepted
Request at 30s            → rejected; retry after 30s
Request at 61s            → removes 0s timestamp and is accepted
```

Amortized request time is `O(1)` because each timestamp is inserted and removed once. Space is `O(L)` per user-endpoint combination, where `L` is the request limit.

## 7. Concurrency and Design Considerations

- Use a mutex per user-endpoint combination.
- Expiration, quota checking, and timestamp insertion must be atomic.
- Different user-endpoint combinations can process requests concurrently.
- Synchronize initialization of shared queues and locks.
- Use a monotonic clock for elapsed-time calculations.
- Rejected requests do not consume quota.
- Clean up inactive users to prevent unbounded memory growth.
- No background timer is required; expiration is checked when a request arrives.

Use a `RateLimitStrategy` interface to support different algorithms:

| Algorithm | Approach |
|---|---|
| Fixed Window | Counter resets at fixed intervals; boundary bursts are possible. |
| Sliding Window Log | Timestamp deque; accurate but uses more memory. |
| Sliding Window Counter | Weighted current and previous window counters. |
| Token Bucket | Tokens refill over time and allow controlled bursts. |
