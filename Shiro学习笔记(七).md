## 会话管理
Shiro提供了完整的企业级会话管理功能，不依赖于底层容器（如web容器tomcat），不管JavaSE还是JavaEE环境都可以使用，提供了会话管理、会话事件监听、会话存储/持久化、容器无关的集群、失效/过期支持、对Web的透明支持、SSO单点登录的支持等特性。即直接使用Shiro的会话管理可以直接替换如Web容器的会话管理。

### 会话管理器
会话管理器管理着应用中所有Subject的会话的创建、维护、删除、失效、验证等工作。是Shiro的核心组件，顶层组件SecurityManager直接继承了SessionManager，且提供了SessionsSecurityManager实现直接把会话管理委托给相应的SessionManager，DefaultSecurityManager及DefaultWebSecurityManager默认SecurityManager都继承了SessionsSecurityManager。

![SessionManager类结构](attachment/img/7/sessionmanager-class-hierarchy.png)

Shiro提供了三个默认实现：
- DefaultSessionManager：DefaultSecurityManager使用的默认实现，用于JavaSE环境；
- ServletContainerSessionManager：DefaultWebSecurityManager使用的默认实现，用于Web环境，其直接使用Servlet容器的会话；
- DefaultWebSessionManager：用于Web环境的实现，可以替代ServletContainerSessionManager，自己维护着会话，直接废弃了Servlet容器的会话管理。

会话过期时间默认为30分钟(默认值在AbstractSessionManager中), 可通过AbstractSessionManager.globalSessionTimeout进行全局配置. 另外, Session.setTimeout()可进行单个session超时时间配置.


在Servlet容器中，默认使用JSESSIONID Cookie维护会话，且会话默认是跟容器绑定的；在某些情况下可能需要使用自己的会话机制，此时我们可以使用DefaultWebSessionManager来维护会话:
```
sessionIdCookie=org.apache.shiro.web.servlet.SimpleCookie  
sessionManager=org.apache.shiro.web.session.mgt.DefaultWebSessionManager  
sessionIdCookie.name=sid  
#sessionIdCookie.domain=sishuok.com  
#sessionIdCookie.path=  
sessionIdCookie.maxAge=1800  
sessionIdCookie.httpOnly=true  
sessionManager.sessionIdCookie=$sessionIdCookie  
sessionManager.sessionIdCookieEnabled=true  
securityManager.sessionManager=$sessionManager
```

### 会话监听器
AbstractNativeSessionManager中有提供SessionListener配置,以及SessionListener各个方法的触发机制.
SessionListener接口如下:
```
//会话创建时触发
void onStart(Session session);

//会话停止时触发
void onStop(Session session);

//会话过期是触发
void onExpiration(Session session);
```

### 会话存储器
Shiro提供SessionDAO用于会话的CRUD，即DAO（Data Access Object）模式实现:
```
//如DefaultSessionManager在创建完session后会调用该方法；如保存到关系数据库/文件系统/NoSQL数据库；即可以实现会话的持久化；返回会话ID；主要此处返回的ID.equals(session.getId())；  
Serializable create(Session session);  

//根据会话ID获取会话  
Session readSession(Serializable sessionId) throws UnknownSessionException;  

//更新会话；如更新会话最后访问时间/停止会话/设置超时时间/设置移除属性等会调用  
void update(Session session) throws UnknownSessionException;  

//删除会话；当会话过期/会话停止（如用户退出时）会调用  
void delete(Session session); 
 
//获取当前所有活跃用户，如果用户量多此方法影响性能  
Collection<Session> getActiveSessions();  
```
![SessionDAO类结构](attachment/img/7/sessiondao-class-hierarchy.png)

### 会话验证
Shiro提供了会话验证调度器，用于定期的验证会话是否已过期，如果过期将停止会话；出于性能考虑，一般情况下都是获取会话时来验证会话是否过期并停止会话的；但是如在web环境中，如果用户不主动退出是不知道会话是否过期的，因此需要定期的检测会话是否过期，Shiro提供了会话验证调度器SessionValidationScheduler来做这件事情。在AbstractValidatingSessionManager及其子类中可进行配置.
```
sessionValidationScheduler=org.apache.shiro.session.mgt.ExecutorServiceSessionValidationScheduler  
sessionValidationScheduler.interval = 3600000  
sessionValidationScheduler.sessionManager=$sessionManager  
sessionManager.globalSessionTimeout=1800000  
sessionManager.sessionValidationSchedulerEnabled=true  
sessionManager.sessionValidationScheduler=$sessionValidationScheduler   
```

### 会话工厂
DefaultSessionManager 有提供sessionFactory配置. sessionFactory用于会话创建