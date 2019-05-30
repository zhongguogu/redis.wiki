# shiro-redis遇到的问题

## jredis java.net.ConnectException: Connection refused: connect
  java 链接redis失败
需要修改配置文件/etc/redis/redis.conf
`
bind 127.0.0.1
`
修改成
`
bind 127.0.0.1 10.21.137.80
`
## NOAUTH Authentication required.
需要将/etc/redis/redis.conf
    requirepass test123 注释掉，
或者在RedisManager构造时，设置密码
     @Bean
```
public RedisManager redisManager() {
        logger.info("create shiro redis manager, redis url is {} and port is {}",host,port);
        RedisManager redisManager = new RedisManager();
        redisManager.setHost(host);
        redisManager.setPort(port);
        redisManager.setExpire(1800);
        redisManager.setTimeout(timeout);
**        redisManager.setPassword("test123");** 设置密码
        return  redisManager;
    }
```
 
## 如何启动redis
    sudo systemctl start redis
    sudo systemctl restart redis
    sudo systemctl stop redis
  