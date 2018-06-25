# spring boot + elasticsearch 整合

## 环境配置

### 安装 elasticsearch 
docker 环境搭建请自行问度娘

```
 由于5.0+ elasticsearch 默认初始化jvm 2g内存，在本地服务器或者虚拟机可能会因为内存不存而启动错误
-e 设置参数 
 docker run  -e ES_JAVA_OPTS "-Xms512m -Xmx512m" -d -p 9300:9300 -p 9200:9200 --name es elasticsearch:5.6.5
```
### 安装中文插件ik 英文可以略过
参考 `https://blog.csdn.net/shiyaru1314/article/details/54425828`
主要注意版本对应，很简单

