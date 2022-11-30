
## Docker-compose 指令

## 重啟單一服務
```
docker-compose restart mysql 
```
## 重新部署單一服務

```
docker-compose build mysql --nocache
```


```
docker-compose up -d mysql
```



* Sample

  [nginx + php-fpm](https://github.com/daniel-qa/Docker-Compose/blob/main/Sample/nginx%2Bphp-fpm/docker-compose.yml) 