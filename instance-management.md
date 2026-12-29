# 实例管理

## 实例创建

![nacos-instance-create.png](/images/nacos-instance-create.png)
用户可点击“创建实例”按钮，选择所需配置创建注册配置中心实例。

### 实例版本

当前 Nacos 支持 Nacos 3.1.2。

### 节点配置

1. 节点规格为单节点配置，可选规格以购买页面展示为准。
2. 节点数量支持 3、5、7、9。

### 管理设置

![nacos-instance-settings.png](/images/nacos-instance-settings.png)
管理账号固定为 `nacos`。

密码用于 Nacos 控制台登录与管理接口认证，须为 8–32 位可见 ASCII 字符，包含字母和数字，不能包含空格、双引号或反斜杠，请妥善保存。

## 实例列表

![nacos-instance-list.png](/images/nacos-instance-list.png)
通过实例列表可获取实例 ID、名称及备注、运行状态、接入地址、控制台地址、VPC、子网及创建时间等基本信息。

## 实例概览

![nacos-instance-overview.png](/images/nacos-instance-overview.png)
点击对应实例“详情”按钮，可查看实例概览、监控信息等。仅状态为“可用”的实例返回详情。

概览页包括：

- 基础信息：实例 ID、名称、备注、状态、接入地址、控制台地址、创建时间、VPC、子网。
- 配置信息：Nacos 内核版本、节点规格、节点数量。
- 计费信息：计费方式、到期时间、是否自动续费。

## 实例修改

支持修改实例名称与备注，只需修改传入的字段：

- 实例名称：1–64 个字母、数字、连字符或下划线。
- 实例备注：最多 128 个字符。

## 密码重置

支持重置 Nacos 控制台 `nacos` 管理员密码，仅状态为“可用”的实例支持重置。

新密码须为 8–32 位可见 ASCII 字符，包含字母和数字，不能包含空格、双引号或反斜杠。管理员账号固定为 `nacos`，不支持修改账号名或删除管理员账号。

## 实例删除

删除实例会回收实例关联的全部资源，并停止计费。实例内的配置、服务、命名空间与 AI Registry 数据全部清除且不可恢复，请务必谨慎操作。

![nacos-instance-delete.png](/images/nacos-instance-delete.png)
