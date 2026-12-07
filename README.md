# config

Spring Cloud 配置中心使用的配置仓库，当前包含通用配置 `server.yml` 和开发环境配置 `server-dev.yml`。

## 使用方式

将本仓库作为 Spring Cloud Config Server 的 Git 配置源，并按环境选择对应配置文件。配置文件中的数据库、Redis 等连接信息应根据实际环境替换，敏感信息建议使用环境变量或密钥管理服务。