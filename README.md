# config

Spring Cloud Config 的 Git 配置仓库。

- server.yml：公共配置。
- server-dev.yml：开发环境覆盖配置。

它不是独立业务服务，应作为 Config Server 的 Git backend 使用。请检查数据库、Redis、消息队列、注册中心地址，敏感值改用环境变量或密钥管理系统。