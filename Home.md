## 本工程剪裁自Spring Security OAuth2 官方示例 sparklr。
### 实现的功能：
1. 认证授权服务器
1. 资源服务器（受保护的资源仅仅是用户基本信息）

### 环境要求：
* JDK1.8+
* MAVEN

### 测试数据插入：
* 客户端数据
`http://localhost:8081/test/insertClientData`
* 用户数据
`http://localhost:8081/test/insertUsersData`

### 数据库查看：
`http://localhost:8081/h2-console/`

* ``jdbc url: jdbc:h2:mem:dev``
* ``username: sa``
* ``password:` `
