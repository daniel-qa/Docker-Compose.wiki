docker 在掛載 volumn 的時候可以設定掛載的方式，有 consistent, cached, delegated 三種可以選擇。

* consistent: 是掛載 volumn 預設的行爲，也就是完全同步狀態，也是速度最慢的一種。

* cached: 在 host 變更的資料不會及時反映在 container 中。

* delegated: 在 container 變更的資料不會及時反映在 host 中，雖然文件是這樣寫，但 docker in mac 目前的實作行爲與 cached 一樣。

設定的方式也很簡單，只要在 volumn 的設定後加上:cached即可，

```
 ./shared_folder/bundle/bin:/usr/local/bundle/bin:cached
```