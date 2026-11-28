# Redis Cache Decision Checklist

Use this checklist before adding Redis to an ASP.NET Core endpoint. Caching should solve a measured bottleneck, not hide an inefficient query or unclear ownership boundary.

## Good candidates

- Frequently read data that changes infrequently
- Expensive projections or aggregates with a measurable reuse rate
- Reference data shared by multiple application instances
- Responses where bounded staleness is acceptable

## Avoid or limit caching

- Balances, inventory reservations, authorization decisions, or other strongly consistent data
- Write-heavy data with complex invalidation rules
- Endpoints whose latency is already within the service-level objective
- Large objects that create memory pressure or high network transfer cost

## Implementation baseline

- Prefer cache-aside: read Redis, fall back to the database, then populate the cache
- Choose TTL per data type and add small random jitter to prevent synchronized expiry
- Invalidate affected keys after a successful write; use versioned keys when dependencies are complex
- Protect hot keys from cache stampede with single-flight or a short distributed lock
- Use short timeouts and a database fallback so Redis failure does not become API failure

## Observability

Track hit ratio, miss latency, database fallback rate, evictions, memory usage, and stale-data incidents. Review these metrics regularly and remove caches that add complexity without improving user-visible latency or infrastructure cost.
