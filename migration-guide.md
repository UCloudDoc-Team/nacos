# 迁移指南

## 已使用开源 Nacos

如果业务已经使用开源 Nacos 与 Nacos 1.x、2.x、3.x 客户端，迁移时需修改客户端连接配置、配置鉴权信息并迁移数据：

1. 确认客户端版本：Nacos 3.x 服务端兼容 1.x、2.x、3.x 客户端（1.x 计划在 3.2 后停止支持）；0.x 客户端不兼容。
2. 创建实例并获取接入地址，参考[实例创建](/nacos/instance-management.md#实例创建)。
3. 在 Nacos 控制台创建对应的命名空间。Nacos 3.x 默认命名空间 ID 为 `public`。
4. 迁移配置数据：调用 `GET /v3/console/cs/config/export2` 导出配置 ZIP，再调用 `POST /v3/console/cs/config` 创建对应配置。接口说明见[控制台 API 文档](https://nacos.io/docs/v3.1/manual/admin/console-api/)。
5. 修改客户端的连接配置：

| 配置项     | 修改为                               |
| ---------- | ------------------------------------ |
| serverAddr | 实例列表中的接入地址 `IP:8848`       |
| namespace  | 目标实例的命名空间 ID，默认 `public` |

## 未使用开源 Nacos

如果业务使用的是其他注册配置中心或自建方案，需要接入 Nacos 客户端并改造业务代码，接入方式参考[接入指南](/nacos/access-guide.md)。
