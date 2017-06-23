
场景：类似于微博、知乎等，那种feed流

## 服务端

1. https://www.zhihu.com/question/19645686
2. http://www.cnblogs.com/sunli/archive/2010/08/24/twitter_feeds_push_pull.html
3. http://www.tuicool.com/articles/ZNB7Vfb

## 客户端

1. 缓存策略
1.1 物理：db 缓存，db 分库
1.2 更新：已有信息，➕feed订阅（订阅操作，细粒度更新）
引用：http://www.cnblogs.com/lantianhf/p/5336577.html