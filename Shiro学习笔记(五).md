## 与Web和Spring集成
- web.xml文件中进行如下配置:
```
	<filter>
		<filter-name>shiroFilter</filter-name>
		<filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
		<init-param>
			<param-name>targetFilterLifecycle</param-name>
			<param-value>true</param-value>
		</init-param>
	</filter>
	<filter-mapping>
		<filter-name>shiroFilter</filter-name>
		<url-pattern>/*</url-pattern>
		<dispatcher>REQUEST</dispatcher>
		<dispatcher>FORWARD</dispatcher>
	</filter-mapping>
```
DelegatingFilterProxy会找到名称为shiroFilter的bean,并将fliter操作委托给这个bean. targetFilterLifecycle参数设置为true表明此bean纳入生命周期管理(init()和destroy()方法会在应用启动和销毁时调用)

- 配置SecurityManager bean. 这个bean中可以配置多个Realm(realm用来进行认证和授权的操作). 当然, SecurityManager中还可以配置CacheManager,SessionManager, AuthenticationStrategy等
```
<bean id="securityManager" class="com.focustech.ins.achilles.common.security.authc.FocusWebSecurityManager">
	<property name="realms">
		<list>
			<ref bean="limitUserRealm" />
            <ref bean="domainRealm" />
		</list>
	</property>
	<property name="cacheManager" ref="shiroEhcacheManager" />
    <property name="sessionManager" ref="sessionManager" />
	</bean>
```

- 配置shiroFilter bean. 一般通过ShiroFilterFactoryBean工厂类来创建, 这个工厂类会创建一个认证过滤器链. 里面包括了一些默认的认证过滤器:
![默认Filter-1](attachment/img/5/default-filter-1.png)
![默认Filter-2](attachment/img/5/default-filter-2.png)

	另外, ShiroFilterFactoryBean还可以配置其他属性, 包括securityManager, loginUrl,successUrl,unauthorizedUrl等等. 还可以在过滤器链中包含自定义的filter. 其中, 最重要的一个配置是filterChainDefinitions,用于定义不同url对应的不同filter.
	url匹配模式默认采用ANT匹配模式:

	- ? : 匹配一个字符，如”/admin?”将匹配/admin1，但不匹配/admin或/admin12
	- \* : 匹配零个或多个字符串，如/admin*将匹配/admin、/admin123，但不匹配/admin/1
	- \*\* ：匹配路径中的零个或多个路径，如/admin/**将匹配/admin/a或/admin/a/b

	另外, url匹配是有顺序的.


###  过滤器链
![过滤器类结构](attachment/img/5/filter-class-hierarchy.png)

### 与Spring集成
- org.apache.shiro.spring.LifecycleBeanPostProcessor: 配置此bean可以使任何实现Initiable和Destroyable接口的bean进行初始化和销毁操作

- 打开shiro权限注解

```
<!--如果shiro注解适配在Controller上, 需注意一般此配置防止springmvc的bean配置文件中 --> 
<aop:config proxy-target-class="true"></aop:config> 
或
<bean class="org.springframework.aop.framework.autoproxy.DefaultAdvisorAutoProxyCreator" depends-on="lifecycleBeanPostProcessor">
	<property name="proxyTargetClass" value="true" />
</bean>

<bean class="  
org.apache.shiro.spring.security.interceptor.AuthorizationAttributeSourceAdvisor">  
    <property name="securityManager" ref="securityManager"/>  
</bean>
```
	目前shiro注解包括
	- @RequiresAuthentication: 表示当前Subject已经通过login进行了身份验证；即Subject. isAuthenticated()返回true
	- @RequiresUser: 表示当前Subject已经身份验证或者通过记住我登录的
	- @RequiresGuest: 表示当前Subject没有身份验证或通过记住我登录过，即是游客身份
	- @RequiresRoles(value={“admin”, “user”}, logical= Logical.AND): 表示当前Subject需要角色admin和user
	- @RequiresPermissions (value={“user:a”, “user:b”}, logical= Logical.OR): 表示当前Subject需要权限user:a或user:b  