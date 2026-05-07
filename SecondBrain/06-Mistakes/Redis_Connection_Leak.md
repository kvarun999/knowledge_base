---
tags: [mistake, backend]
---
# Mistake: Redis Connection Exhaustion

### Goal
Process high volume of messages from Redis Streams.

### Problem
Created a new Redis connection per request, exhausting the connection pool.

### Fix
Implemented a global Redis connection pool using dependency injection.

Links: [[Redis_Streams]], [[Dashboard]]
