# 登录 Nacos 控制台

Nacos 每个实例都提供 Nacos 原生管理控制台，用于管理命名空间、服务、配置、历史版本、监听查询以及 AI Registry 中的 MCP Registry、Agent 等。

1. 在实例列表或实例详情页复制“控制台地址”，格式为 `IP:8080`。
2. 在浏览器中打开该地址，使用用户名 `nacos` 与创建实例时设置的密码登录。

管理控制台仅提供内网地址，需要在与实例同 VPC 的机器上访问，或通过 ALB 从外部访问：

1. 创建 ALB。
   ![nacos-alb-create.png](/images/nacos-alb-create.png)
2. 创建协议为 HTTP、端口为 8080 的监听器，后端协议选择 HTTP。
   ![nacos-alb-listener.png](/images/nacos-alb-listener.png)
3. 在监听器中添加节点：资源类型选择“IP地址”，监听端口填写 8080，资源填写管理控制台地址中的 IP。
   ![nacos-alb-node.png](/images/nacos-alb-node.png)
