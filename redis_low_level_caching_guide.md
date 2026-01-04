# Redis and Low-Level Caching in Rails - Step-by-Step Guide

## What is Redis?
Redis is an in-memory database that stores data as key-value pairs. Unlike traditional databases, it keeps everything in RAM for lightning-fast access. It's perfect for caching, sessions, queues, and real-time features.

**Key Concepts:**
- **In-memory**: Data stored in RAM, not disk
- **Key-value store**: Every piece of data has a unique key
- **Data structures**: Not just strings, but lists, sets, hashes, etc.
- **Atomic operations**: Commands execute completely or not at all
- **Persistence**: Can save data to disk (RDB snapshots, AOF logs)

## Step 1: Basic Setup
First, install and start Redis, then connect from Rails:

```bash
# Install Redis (macOS with Homebrew)
brew install redis
redis-server

# In another terminal
redis-cli ping  # Should return PONG
```

```ruby
# config/initializers/redis.rb
$redis = Redis.new(url: ENV['REDIS_URL'] || 'redis://localhost:6379')

# config/environments/production.rb
config.cache_store = :redis_cache_store, { url: ENV['REDIS_URL'] }
```

## Step 2: String Operations (Most Basic)
Strings are the simplest data type. Think of them as simple key-value pairs.

**Common Commands:**
- `SET key value` - Store a value
- `GET key` - Retrieve a value
- `SETEX key seconds value` - Set with expiration
- `INCR key` - Increment a number
- `DEL key` - Delete a key

**Examples:**
```bash
# Store and retrieve
SET user:name "John Doe"
GET user:name  # Returns "John Doe"

# With expiration (auto-delete after 1 hour)
SETEX session:123 3600 "user_data_here"
TTL session:123  # Shows remaining seconds

# Counters
SET views 0
INCR views  # Now 1
INCR views  # Now 2
GET views   # Returns "2"
```

**Use Cases:** User sessions, simple caching, counters, flags.

## Step 3: Hash Operations (Object Storage)
Hashes store multiple field-value pairs under one key. Like a Ruby hash, but in Redis.

**Common Commands:**
- `HSET key field value` - Set a field in hash
- `HGET key field` - Get a field value
- `HGETALL key` - Get all fields and values
- `HINCRBY key field increment` - Increment a numeric field
- `HDEL key field` - Delete a field

**Examples:**
```bash
# Store user data
HSET user:123 name "John"
HSET user:123 email "john@example.com"
HSET user:123 age 30

# Get single field
HGET user:123 name  # "John"

# Get all data
HGETALL user:123  # name, email, age with values

# Increment age
HINCRBY user:123 age 1  # Now 31
```

**Use Cases:** User profiles, configuration objects, counters per user.

## Step 4: List Operations (Queues/Stacks)
Lists are ordered collections of strings. Perfect for queues and stacks.

**Common Commands:**
- `LPUSH key value` - Add to front (left)
- `RPUSH key value` - Add to back (right)
- `LPOP key` - Remove from front
- `RPOP key` - Remove from back
- `LLEN key` - Get list length
- `LRANGE key start stop` - Get range of elements

**Examples:**
```bash
# Queue (FIFO - First In, First Out)
RPUSH notifications "New message"  # Add to back
RPUSH notifications "System update"
LPOP notifications  # Remove "New message" (front)
LLEN notifications  # 1 item left

# Stack (LIFO - Last In, First Out)
LPUSH stack "item1"  # Add to front
LPUSH stack "item2"  # item2 is now at front
LPOP stack  # Removes "item2"

# Get all items
LRANGE notifications 0 -1  # All items
```

**Use Cases:** Job queues, recent activity feeds, chat messages.

## Step 5: Set Operations (Unique Collections)
Sets are unordered collections of unique strings. No duplicates allowed.

**Common Commands:**
- `SADD key member` - Add member(s) to set
- `SMEMBERS key` - Get all members
- `SISMEMBER key member` - Check if member exists
- `SCARD key` - Get set size
- `SREM key member` - Remove member
- `SINTER key1 key2` - Intersection of sets

**Examples:**
```bash
# User tags/interests
SADD user:123:tags "ruby" "rails" "javascript"
SADD user:123:tags "ruby"  # Duplicate, ignored
SMEMBERS user:123:tags  # ruby, rails, javascript

# Check membership
SISMEMBER user:123:tags "python"  # 0 (false)
SISMEMBER user:123:tags "ruby"    # 1 (true)

# Friends/followers
SADD user:123:friends 456 789
SCARD user:123:friends  # 2 friends
```

**Use Cases:** Tags, unique visitors, followers, permissions.

## Step 6: Sorted Set Operations (Ranked Collections)
Sorted sets are like sets but each member has a score for ordering.

**Common Commands:**
- `ZADD key score member` - Add member with score
- `ZRANGE key start stop` - Get members by position
- `ZREVRANGE key start stop` - Get members in reverse order
- `ZRANK key member` - Get member's rank
- `ZSCORE key member` - Get member's score
- `ZINCRBY key increment member` - Increase score

**Examples:**
```bash
# Leaderboard
ZADD leaderboard 1500 "user:123"
ZADD leaderboard 1200 "user:456"
ZADD leaderboard 1800 "user:789"

# Top 3 players (highest scores)
ZREVRANGE leaderboard 0 2 WITHSCORES
# user:789 1800, user:123 1500, user:456 1200

# User's rank (0-based)
ZRANK leaderboard "user:123"  # 1 (2nd place)

# Update score
ZINCRBY leaderboard 100 "user:456"  # Now 1300
```

**Use Cases:** Leaderboards, rankings, priority queues, time-series data.

## Step 7: Rails.cache Integration
Rails.cache provides a high-level API that can use Redis as backend.

**Rails.cache vs Direct Redis:**
- **Rails.cache**: Simple, handles serialization, good for basic caching
- **Direct Redis**: Full control, complex data structures, atomic operations

**Rails.cache Examples:**
```ruby
# Basic caching
Rails.cache.write('user:123', {name: 'John', age: 30})
user = Rails.cache.read('user:123')

# Fetch with block (only executes if not cached)
user = Rails.cache.fetch('user:123', expires_in: 1.hour) do
  User.find(123)  # Expensive operation
end

# For complex operations, use direct Redis
$redis.incr('page_views')  # Atomic counter
$redis.sadd('active_users', current_user.id)  # Unique set
```

## Step 7.5: How Redis Stores Jobs and Caches Views

### Storing Jobs (Background Job Queues)
Redis uses **lists** to store background jobs. Jobs are serialized as JSON strings and pushed to queues.

**How Jobs Are Stored:**
```bash
# Real job data example
RPUSH queues:default '{"class":"SendWelcomeEmailJob","args":[123,"john@example.com"],"jid":"abc123def","enqueued_at":1640995200.123,"queue":"default","retry":true,"retry_count":0}'

RPUSH queues:mailers '{"class":"OrderConfirmationJob","args":[{"order_id":456,"user_id":789,"amount":"$99.99"}],"jid":"def456ghi","enqueued_at":1640995300.456,"queue":"mailers"}'

# Worker retrieves job
LPOP queues:default
# Returns: {"class":"SendWelcomeEmailJob","args":[123,"john@example.com"],"jid":"abc123def","enqueued_at":1640995200.123,"queue":"default","retry":true,"retry_count":0}
```

**With Sidekiq (popular Rails background job library):**
```ruby
# Jobs stored in Redis lists: queue:default, queue:mailers, etc.
LLEN queue:default                    # Check queue length
LRANGE queue:default 0 2             # View pending jobs
ZADD retry <timestamp> <failed_job>  # Failed jobs with retry time
SADD dead <dead_job>                 # Permanently failed jobs
```

**Job Storage Pattern:**
- **Queue**: Redis list (RPUSH to add, LPOP/BLPOP to process)
- **Retry**: Failed jobs go to retry sorted set with timestamps
- **Dead**: Permanently failed jobs in a set
- **Stats**: Counters and hashes for job statistics

### Caching Views/Pages (Fragment Caching)
Redis stores cached views as **strings** containing HTML fragments or full pages.

**How Views Are Cached:**
```bash
# Cache a navigation header fragment
SETEX views:header:en 3600 "<nav class='navbar'><a href='/'>Home</a> | <a href='/about'>About</a> | <a href='/contact'>Contact</a></nav>"

# Cache a product list fragment
SETEX views/products/list:abc123 1800 "<div class='products'><div class='product'><h3>iPhone 14</h3><p>$999</p><button>Add to Cart</button></div><div class='product'><h3>MacBook Pro</h3><p>$2499</p><button>Add to Cart</button></div></div>"

# Cache a full homepage
SETEX pages:home:def456 3600 "<!DOCTYPE html><html><head><title>My Store</title></head><body><header><nav>...</nav></header><main><h1>Welcome to Our Store</h1><section class='featured-products'>...</section></main><footer>...</footer></body></html>"

# Retrieve cached content
GET views:header:en
# Returns: <nav class='navbar'><a href='/'>Home</a> | <a href='/about'>About</a> | <a href='/contact'>Contact</a></nav>
```

**Rails Fragment Caching with Redis:**
```ruby
# In view: <% cache 'product_list' do %>
# This HTML gets stored in Redis as a string

# Redis key format: "views/products/index:digest"
SETEX views/products/index:27c2b8c 3600 "<div id='products'><div class='product-card'><img src='/iphone.jpg'/><h3>iPhone 14 Pro</h3><p class='price'>$999.00</p><p class='description'>Latest iPhone with amazing camera</p></div><div class='product-card'><img src='/macbook.jpg'/><h3>MacBook Pro 16</h3><p class='price'>$2499.00</p><p class='description'>Powerful laptop for professionals</p></div></div>"

# Russian doll caching (nested fragments)
SETEX views/product:123:en 3600 "<article class='product-detail'><header><h1>iPhone 14 Pro</h1><p class='price'>$999</p></header><section class='specs'><ul><li>6.1 inch display</li><li>A16 Bionic chip</li><li>48MP camera</li></ul></section></article>"

SETEX views/reviews:123 1800 "<div class='reviews'><div class='review'><div class='stars'>★★★★★</div><p>Amazing phone!</p><cite>- John D.</cite></div><div class='review'><div class='stars'>★★★★☆</div><p>Great camera</p><cite>- Jane S.</cite></div></div>"
```

**Cache Key Strategies:**
```ruby
# Simple key
"views/homepage"

# Versioned key (invalidates on model change)
"views/products:#{Product.maximum(:updated_at).to_i}"

# Digest key (includes template changes)
"views/products/index:27c2b8c"

# Multi-level key
"views/users/123/profile/en"
```

**Cache Storage Details:**
- **Data Type**: Strings (HTML content)
- **Expiration**: SETEX with TTL
- **Compression**: Often compressed to save memory
- **Serialization**: Rails handles object serialization automatically

**Comparison:**
| Feature | Job Storage | View Caching |
|---------|-------------|--------------|
| Data Type | Lists/Sets/Sorted Sets | Strings |
| Operations | RPUSH/LPOP (queues) | SETEX/GET |
| Expiration | Usually persistent | Time-based TTL |
| Access Pattern | FIFO/LIFO processing | Key-based lookup |
| Size | Small JSON objects | Large HTML strings |

This shows how Redis efficiently handles both asynchronous job processing and fast view serving in Rails applications.

## Step 8: Configuration by Environment

### Development
```ruby
config.cache_store = :redis_cache_store, {
  url: 'redis://localhost:6379/0'
}
```

### Production
```ruby
config.cache_store = :redis_cache_store, {
  url: ENV['REDIS_URL'],
  expires_in: 24.hours,
  compress: true,
  race_condition_ttl: 10.seconds
}
```

### Redis Server (redis.conf)
```redis.conf
maxmemory 256mb              # Memory limit
maxmemory-policy allkeys-lru # Eviction policy
save 900 1                   # Save every 15 min if 1 change
save 300 10                  # Save every 5 min if 10 changes
save 60 10000               # Save every 1 min if 10000 changes
bind 127.0.0.1              # Only local connections
protected-mode yes          # Security
```

## Common Patterns

### 1. Cache Invalidation
```ruby
# Time-based (automatic)
Rails.cache.fetch('user:123', expires_in: 1.hour) { User.find(123) }

# Manual invalidation
Rails.cache.delete('user:123')

# Version-based keys
cache_key = "user:#{user.id}:#{user.updated_at.to_i}"
```

### 2. Rate Limiting
```ruby
def rate_limit(user_id, limit: 100, window: 3600)
  key = "rate_limit:#{user_id}"
  now = Time.now.to_i

  # Remove old requests
  $redis.zremrangebyscore(key, 0, now - window)

  # Add current request
  $redis.zadd(key, now, now)

  # Check if under limit
  $redis.zcard(key) <= limit
end
```

### 3. Distributed Locks
```ruby
require 'redlock'

lock_manager = Redlock::Client.new([$redis])
lock_manager.lock("resource:lock", 10000) do |lock|
  # Critical section - only one process at a time
  do_something_atomic()
end
```

This step-by-step approach should make Redis concepts flow logically from basic setup through advanced patterns.

## Interview Questions

### 1. What is Redis? Why use it?
Redis is in-memory data store for fast access. Use for caching, sessions, queues, real-time features when speed > durability.

### 2. Redis persistence?
RDB: snapshots at intervals. AOF: log every write. Both for durability.

### 3. Rails caching types?
- Page: entire HTML, bypasses Rails
- Action: controller level, allows auth
- Fragment: view parts, most flexible

### 4. Cache invalidation strategies?
Time-based expiration, key-based deletion, versioned keys, model callbacks.

### 5. Cache stampede prevention?
Race condition TTL, cache warming, distributed locks.

### 6. Implement distributed lock?
Use Redlock algorithm with multiple Redis instances.

### 7. Rate limiting with Redis?
Use sorted sets: add timestamps, remove old, check count <= limit.

### 8. Redis clustering?
Sharding data across nodes, replicas for HA, automatic failover.

### 9. Handle Redis failures?
Connection pooling, retry logic, circuit breakers, fallbacks to DB.

### 10. When NOT to use Redis?
Complex queries, ACID transactions, limited memory, data must never be lost.

### 11. Redis memory management?
Set maxmemory, eviction policies (LRU/LFU), monitor usage.

### 12. Implement leaderboard?
Sorted sets: ZADD for scores, ZREVRANGE for top, ZRANK for position.

### 13. Session management?
Store as hashes with expiration, validate existence/timestamp.

## Quick Reference
```bash
# Strings: SET/GET/INCR/EXPIRE
# Hashes: HSET/HGET/HGETALL
# Lists: LPUSH/RPUSH/LPOP
# Sets: SADD/SMEMBERS/SCARD
# Sorted Sets: ZADD/ZRANGE/ZREVRANK
```

```ruby
Rails.cache.fetch(key, expires_in: 1.hour) { block }
```