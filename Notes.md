# Random Notes

> Redis is a very fast non-relational database that stores a mapping of keys to five different types of values. Redis supports in-memory persistent storage on disk, replication to scale read performance, and client-side sharding to scale write performance

> Redis supports some data structures: Strings, lists, sets, hashes, sorted sets

> Interesting features: Publish/Subscribe, disk persistence, scripting


### Available structure type

|Type	| Detail                                |
|-------|:-------------------------------------:|
|STRING |       A simple string value           |
|LIST	|	Linked list of String           |
|SET	|	Collection of unique strings    |
|HASH	|	hash table                      |
|ZSET	|	Ordered Set (using score by key)|


### Commands available 
|Type	| Commands                            |
|-------|:-----------------------------------:|
|STRING |SET, GET, DEL                        |
|LIST   |RPUSH, LRANGE, LINDEX, LPOP          |
|SET    |SADD, SMEMBERS, SISMEMBER, SREM      |
|HASH   |HSET, HMSET, HGET, HGETALL, HDEL     |
|ZREM   |ZADD, ZRANGE, ZRANGEBYSCORE, ZREM    |  

### LIST example
```
127.0.0.1:6379> rpush list-key item
(integer) 1
127.0.0.1:6379> rpush list-key item2
(integer) 2
127.0.0.1:6379> rpush list-key item
(integer) 3
127.0.0.1:6379> lrange list-key 0 -1
1) "item"
2) "item2"
3) "item"
127.0.0.1:6379> lindex list-key 0
"item"
127.0.0.1:6379> lpop list-key
"item"
```

### SET example
```
127.0.0.1:6379> SADD set-key item
(integer) 1
127.0.0.1:6379> SADD set-key item2
(integer) 1
127.0.0.1:6379> SADD set-key item3
(integer) 1
127.0.0.1:6379> SADD set-key item
(integer) 0
127.0.0.1:6379> SMEMBERS set-key
1) "item"
2) "item3"
3) "item2"
127.0.0.1:6379> sismember set-key item4
(integer) 0
127.0.0.1:6379> sismember set-key item
(integer) 1
127.0.0.1:6379> srem set-key item2
(integer) 1
127.0.0.1:6379> srem set-key item2
(integer) 0
127.0.0.1:6379> smembers set-key
1) "item"
2) "item3"
127.0.0.1:6379> 
```

### HASH Example
```
127.0.0.1:6379> hset hash-key sub-key1 value1
(integer) 1
127.0.0.1:6379> hset hash-key sub-key2 value2
(integer) 1
127.0.0.1:6379> hset hash-key sub-key1 value1
(integer) 0
127.0.0.1:6379> hgetall hash-key
1) "sub-key1"
2) "value1"
3) "sub-key2"
4) "value2"
127.0.0.1:6379> hdel hash-key sub-key2
(integer) 1
127.0.0.1:6379> hdel hash-key sub-key2
(integer) 0
127.0.0.1:6379> hget hash-key sub-key1
"value1"
127.0.0.1:6379> hgetall hash-key
1) "sub-key1"
2) "value1"
127.0.0.1:6379> 
```

### ZSET example
```
127.0.0.1:6379> zadd zset-key 728 member1
(integer) 1
127.0.0.1:6379> zadd zset-key 982 member0
(integer) 1
127.0.0.1:6379> zadd zset-key 982 member0
(integer) 0
127.0.0.1:6379> zrange zset-key 0 -1
1) "member1"
2) "member0"
127.0.0.1:6379> zrange zset-key 0 -1 withscores
1) "member1"
2) "728"
3) "member0"
4) "982"
127.0.0.1:6379> zrangebyscore zset-key 0 800 withscores
1) "member1"
2) "728"
127.0.0.1:6379> zrem zset-key member1
(integer) 1
127.0.0.1:6379> zrem zset-key member1
(integer) 0
127.0.0.1:6379> zrange zset-key 0 -1 withscores
1) "member0"
2) "982"
127.0.0.1:6379> 
```


### Advanced commands in String
|Command| Description                                               |
|-------|:---------------------------------------------------------:|
|INCR   |Increments the value stored by 1                           |
|DECR   |Decrement the value stored by 1                            |
|INCRBY |Increments the value stored by custom value                |
|DECRBY |Decrements the value stored by custom value                |
|INCRBYFLOAT   |Increment the value stored by custom float value    |

### Increment and Decrement example
```
>>> import redis
>>> conn = redis.Redis()
>>> conn.get('key')
>>> conn.incr('key')
1
>>> conn.incr('key', 15)
16
>>> conn.decr('key', 5)
11
>>> conn.get('key')
'11'
>>> conn.set('key', '13')
True
>>> conn.incr('key')
14
>>> 
```  

### Advanced commands in LIST
|Command  | Description                                                                      |
|---------|:--------------------------------------------------------------------------------:|
|RPUSH    |Pushes values to right of the list                                                |
|LPUSH    |Pushes values to left of the list                                                 |
|RPOP     | Remove and return from right end                                                 |
|LPOP     | Remove and return from left end                                                  |
|LINDEX   |Returns the item at given offset (LINDEX key-name offset)                         |
|LRANGE   |Return the items in range (LRANGE key-name start end)                             |
|LTRIM    | Remove itens, keep only the range between start-end (LTRIM key-name start end)   |
|BLPOP    | Pop the left item or wait the timeout in seconds for an item                     |
|BRPOP    | Pop the right item or wait the timeout in seconds for an item                     |
|RPOPLPUSH| Pop the right item from source and LPUSH the item to destinations                 |
|BRPOPLPUSH| Pop the right item from source, LPUSH the item to destinations and wait timeout  |



###Examples with Lists (pop, trim, left push)

```
>>> conn.rpush('list-key', 'last')
1L
>>> conn.lpush('list-key', 'first')
2L
>>> conn.rpush('list-key', 'new last')
3L
>>> conn.lrange('list-key', 0, -1)
['first', 'last', 'new last']
>>> conn.lpop('list-key')
'first'
>>> conn.lpop('list-key')
'last'
>>> conn.lrange('list-key', 0, -1)
['new last']
>>> conn.rpush('list-key', 'a', 'b', 'c')
4L
>>> conn.lrange('list-key', 0, -1)
['new last', 'a', 'b', 'c']
>>> conn.ltrim('list-key', 2, -1)
True
>>> conn.lrange('list-key', 0, -1)
['b', 'c']
>>> 

```

### Examples with list (blocking pop: BRPOPLPUSH, BLPOP)

```
>>> conn.rpush('list', 'item1')
1L
>>> conn.rpush('list', 'item2')
2L
>>> conn.rpush('list', 'item3')
3L
>>> conn.rpop('list')
'item3'
>>> conn.lrange('list', 0, -1)
['item1', 'item2']
>>> conn.rpush('list2', 'item3')
1L
>>> conn.brpoplpush('list2', 'list', 1)
'item3'
>>> conn.brpoplpush('list2', 'list', 1)
>>> conn.lrange('list', 0, -1)
['item3', 'item1', 'item2']
>>> conn.brpoplpush('list', 'list2', 1)
'item2'
>>> conn.blpop(['list', 'list2'], 1)
('list', 'item3')
>>> conn.blpop(['list', 'list2'], 1)
('list', 'item1')
>>> conn.blpop(['list', 'list2'], 1)
('list2', 'item2')
>>> conn.blpop(['list', 'list2'], 1)
>>> 

```

### Expiration commands
|Command  | Description                                                                      |
|---------|:--------------------------------------------------------------------------------:|
|PERSIST  | Removes the expiration from a key                                                |
|TTL	  | Returns the amount of time remaining before a key will expire                    |
|EXPIRE   | Sets the key to expire in the given number of seconds                            |
|EXPIREAT | Sets the expiration time as the given Unix timestamp                             |
|PTTL     | Returns the number of milliseconds before the key will expire                    |
|PEXPIRE  | Sets the key to expire in the given number of milliseconds                       |
|PEXPIREAT| Sets the expiration time to be the given Unix timestamp specified in milliseconds| 


## Pipeline

> By passing True to the pipeline() method (or omitting it), we’re telling our client to wrap the sequence of commands that we’ll call with a MULTI/EXEC pair. If instead of passing True we were to pass False, we’d get an object that prepared and collected commands to execute similar to the transactional pipeline, only it wouldn’t be wrapped with MULTI/EXEC. For situations where we want to send more than one command to Redis, the result of one command doesn’t affect the input to another, and we don’t need them all to execute transactionally, passing False to the pipeline() method can further improve overall Redis performance. Let’s look at an example.