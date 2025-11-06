## 🔁 Idempotency with `idemptx`

The idempotency system in the project is based on the approach from [this Medium article](https://medium.com/@riley.dev/a-simple-way-to-handle-idempotency-in-fastapi-using-idemptx-08d57f0faf88).  
It allows API endpoints to safely handle repeated or retried client requests without running the same operation twice. By adding the `@idempotent` decorator from the `idemptx` package, the application automatically detects duplicate requests that include the same `Idempotency-Key` header and returns the previously cached response instead of reprocessing the logic.  

A shared Redis backend (`async_redis_backend`) is configured in `idempotency.py` and used across multiple routers — not just in the employee endpoints. This ensures consistent behavior throughout the API whenever idempotency is needed. Each cached response is stored in Redis for a short time (for example, 10 minutes), making the service more reliable and preventing duplicate data creation or repeated heavy operations when clients retry requests.
