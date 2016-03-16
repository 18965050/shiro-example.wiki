## 缓存管理
Shiro提供了类似于Spring的Cache抽象，即Shiro本身不实现Cache，但是对Cache进行了又抽象，方便更换不同的底层Cache实现。
主要的接口有:
- Cache: 缓存接口.
- CacheManager: 缓存管理接口. 用于缓存对象获取
- CacheManagerAware: Shiro内部相应的组件（DefaultSecurityManager）会自动检测相应的对象（如Realm）是否实现了CacheManagerAware并自动注入相应的CacheManager。
	Shiro内部的CachingRealm已实现了CacheManagerAware接口, 因此此类的子类(AuthenticatingRealm, AuthorizingRealm)均可直接获取CacheManager

### Session缓存
- 我们可直接给SessionManager设置了CacheManager, 或
- 设置SecurityManager的SessionManager属性,并判断此SecurityManager是否为SessionsSecurityManager的子类, 是则此SecurityManager会将它的CacheManager传递给SessionManager. SessionManager(比如DefaultSessionManager)会进一步判断其SessionDAO是否实现了CacheManagerAware接口(比如CacheingSessionDAO), 如果实现的话会再将此CacheManger传递给SessionDAO

## RememberMe
RememberMe是记住我功能. 一般通过cookie来实现. shiro中专门提供了RememberMeManager, 用于此功能管理. 
可将此RememberManager设置到SecurityManager中

## 切换SSL
shiro内部提供了SslFilter用于SSL连接. 注意走SSL时需要有证书(可通过keystool命令生成)