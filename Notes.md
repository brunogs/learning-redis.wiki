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
