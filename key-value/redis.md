# redis

## Packaging

Docker

For testing

## CLI

https://redis.io/learn/howtos/quick-start/cheat-sheet

Connect
```shell
redis-cli -h $HOST -p $PORT
```

### Key/value

Create an entry
```shell
DEL foo
SET foo "bar"
GET foo
KEYS *
```

### Key/hash

```shell
DEL foo
HSET foo bar "foobar"
HGET foo bar
HGETALL foo
```
