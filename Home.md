### 服務 yaml 範本

* [Nginx](https://github.com/daniel-qa/Docker-Compose/wiki/Nginx-Yaml)

## [設定時區](https://github.com/daniel-qa/Docker-Compose/wiki/%E8%A8%AD%E5%AE%9A%E6%99%82%E5%8D%80)

## Docker-compose 指令

## 重啟單一服務
```
docker-compose restart mysql 
```
## 重新部署單一服務

[build](https://docs.docker.com/engine/reference/commandline/compose_build/#options)
```
docker-compose build mysql --no-cache
```

如果dockerfile 有改變還是需要把服務 down 掉，再重啟

```
docker-compose up -d mysql
```

* Sample

  [nginx + php-fpm](https://github.com/daniel-qa/Docker-Compose/blob/main/Sample/nginx%2Bphp-fpm/docker-compose.yml) 

## [Volume 掛載](https://github.com/daniel-qa/Docker-Compose/wiki/Volume-%E6%8E%9B%E8%BC%89)