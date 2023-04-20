```
version: '3'
services:
    nginx:
      container_name: nginx
      image: nginx
      ports:
        - "80:80"
      command: "/start.sh"
      volumes:
        - ./nginx/nginx.conf:/etc/nginx/nginx.conf
        - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
      tty: true
      restart: always
      networks:
        - ironman-net

networks:
  ironman-net:
    driver: bridge
```