## Realm
AuthorizingRealm 将获取Subject的相关信息分成两部分:
- doGetAuthenticationInfo: 获取身份验证相关信息.组装并返回AuthenticationInfo对象
```
protected abstract AuthorizationInfo doGetAuthorizationInfo(PrincipalCollection principals);
```

- doGetAuthorizationInfo: 获取授权信息. 组装并返回AuthorizationInfo对象
```
protected abstract AuthenticationInfo doGetAuthenticationInfo(AuthenticationToken token) throws AuthenticationException;
```

### AuthenticationToken和AuthenticationInfo
AuthenticationToken用于收集用户提交的身份（如用户名）及凭据（如密码）
![AuthenticationToken](attachment/img/4/AuthenticationToken.png)

AuthenticationInfo有两个作用:

1. 如果Realm是AuthenticatingRealm子类，则提供给AuthenticatingRealm内部使用的CredentialsMatcher进行凭据验证；（如果没有继承它需要在自己的Realm中自己实现验证）；

2. 提供给SecurityManager来创建Subject（提供身份信息）；

![AuthenticationInfo](attachment/img/4/AuthenticationInfo.png)

### PrincipalCollection和AuthorizationInfo
因为我们可以在Shiro中同时配置多个Realm，所以呢身份信息可能就有多个；因此其提供了PrincipalCollection用于聚合这些身份信息

![PrincipalCollection](attachment/img/4/PrincipalCollection.png)

AuthorizationInfo用于聚合授权信息的, 当我们使用AuthorizingRealm时，如果身份验证成功，在进行授权时就通过doGetAuthorizationInfo方法获取角色/权限信息用于授权验证。

![AuthorizationInfo](attachment/img/4/AuthorizationInfo.png)


### Subject
Subject是一个门面(*facade*)对象, 用于
- 身份验证（login）
- 授权（hasRole*/isPermitted*或checkRole*/checkPermission*）
- 将相应的数据存储到会话（Session）
- 切换身份（RunAs）/多线程身份传播
- 退出


