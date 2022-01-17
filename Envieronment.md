環境變數的優先權
由於有多種載入環境變數的方式，所以這些方式之間也是有優先權的，以下次序是由官方文件提供：

* Compose file
* Shell environment variables
* Environment file
* Dockerfile

越前面的項目，其優先權較大，例如同時在 docker-compose.yml 與 Dockerfile 中都設定相同的環境變數時，最後會以 docker-compose.yml 中的設定為準。