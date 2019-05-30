#shiro-redis遇到的问题
##jredis java.net.ConnectException: Connection refused: connect

## NOAUTH Authentication required.
需要将/etc/redis/
    requirepass test123 注释掉，
或者在
    
 
## 如何启动redis
    sudo systemctl start redis
    sudo systemctl restart redis
    sudo systemctl stop redis
  