# 监控视图

监控视图在实例详情页的“监控信息”中展示，按基础监控、注册中心监控、配置中心监控、推送监控、JVM 监控五个页签提供监控数据。监控数据由平台定时采集上报，默认采集间隔为 60 秒。

## 基础监控

![nacos-monitor-basic.png](/images/nacos-monitor-basic.png)
基础监控展示实例的 CPU 使用率、内存使用率、数据盘使用率、网络入流量、网络出流量、每秒查询数、每秒操作数与连接数等指标。

## 注册中心监控

![nacos-monitor-naming.png](/images/nacos-monitor-naming.png)
注册中心监控展示服务数、服务提供者数、服务订阅者数、注册中心 TPS、注册中心 QPS、注册中心读写 RT 与每秒 HTTP 请求数等指标。

## 配置中心监控

![nacos-monitor-config.png](/images/nacos-monitor-config.png)
配置中心监控展示配置数、配置监听者数、配置中心 TPS、配置中心 QPS、配置中心读写 RT 与每秒 HTTP 请求数等指标。

## 推送监控

![nacos-monitor-push.png](/images/nacos-monitor-push.png)
推送监控展示服务推送成功率、服务推送耗时、服务推送 TPS 与服务推空比例等指标。

## JVM 监控

![nacos-monitor-jvm.png](/images/nacos-monitor-jvm.png)
JVM 监控按节点维度展示 Young GC 次数、Young GC 耗时、Full GC 次数、Full GC 耗时与堆内存使用率等指标。

## 监控项说明

| 页签         | 监控项                 | 指标标识                   | 说明                                     |
| ------------ | ---------------------- | -------------------------- | ---------------------------------------- |
| 基础监控     | CPU 使用率             | `cpu_usage`                | 节点 CPU 使用率。                        |
| 基础监控     | 内存使用率             | `mem_usage`                | 节点内存使用率。                         |
| 基础监控     | 数据盘使用率           | `storage_usage`            | 节点数据盘使用率。                       |
| 基础监控     | 网络入流量             | `network_in`               | 实例网络入方向流量。                     |
| 基础监控     | 网络出流量             | `network_out`              | 实例网络出方向流量。                     |
| 基础监控     | 每秒查询数             | `request_qps`              | 每秒查询数，统计 gRPC 读请求。           |
| 基础监控     | 每秒操作数             | `request_tps`              | 每秒操作数，统计 gRPC 写请求。           |
| 基础监控     | 连接数                 | `connection_count`         | 当前客户端与服务端长连接总数。           |
| 注册中心监控 | 服务数                 | `naming_service_count`     | 当前注册的服务总数。                     |
| 注册中心监控 | 服务提供者数           | `naming_instance_count`    | 当前服务提供者实例数（实例发布条目数）。 |
| 注册中心监控 | 服务订阅者数           | `naming_subscriber_count`  | 客户端到服务的订阅关系数。               |
| 注册中心监控 | 注册中心 TPS           | `naming_tps`               | 注册中心每秒写请求数，如服务注册、注销。 |
| 注册中心监控 | 注册中心 QPS           | `naming_qps`               | 注册中心每秒读请求数，如服务查询、订阅。 |
| 注册中心监控 | 注册中心写 RT          | `naming_write_rt`          | 注册中心写请求平均耗时，单位毫秒。       |
| 注册中心监控 | 注册中心读 RT          | `naming_read_rt`           | 注册中心读请求平均耗时，单位毫秒。       |
| 注册中心监控 | 注册中心 HTTP 请求数量 | `naming_http_request_rate` | 注册中心每秒 HTTP 请求数。               |
| 配置中心监控 | 配置数                 | `config_count`             | 当前配置总数。                           |
| 配置中心监控 | 配置监听者数           | `config_listener_count`    | 配置监听者数量，含长轮询与 gRPC 监听。   |
| 配置中心监控 | 配置中心 TPS           | `config_tps`               | 配置中心每秒写操作数，如发布配置。       |
| 配置中心监控 | 配置中心 QPS           | `config_qps`               | 配置中心每秒读操作数，如查询配置。       |
| 配置中心监控 | 配置中心写 RT          | `config_write_rt`          | 配置写操作平均耗时，单位毫秒。           |
| 配置中心监控 | 配置中心读 RT          | `config_read_rt`           | 配置读操作平均耗时，单位毫秒。           |
| 配置中心监控 | 配置中心 HTTP 请求数量 | `config_http_request_rate` | 配置中心每秒 HTTP 请求数。               |
| 推送监控     | 服务推送成功率         | `push_success_ratio`       | 推送成功数占推送总数的比例。             |
| 推送监控     | 服务推送耗时           | `push_rt`                  | 服务推送平均耗时。                       |
| 推送监控     | 服务推送 TPS           | `push_tps`                 | 每秒服务推送次数。                       |
| 推送监控     | 服务推空比例           | `push_empty_ratio`         | 推送成功且实例列表为空的比例。           |
| JVM 监控     | Young GC 次数          | `jvm_young_gc_count`       | 节点 Young GC 次数。                     |
| JVM 监控     | Young GC 时间          | `jvm_young_gc_time`        | 节点 Young GC 耗时。                     |
| JVM 监控     | Full GC 次数           | `jvm_full_gc_count`        | 节点 Full GC 次数。                      |
| JVM 监控     | Full GC 时间           | `jvm_full_gc_time`         | 节点 Full GC 耗时。                      |
| JVM 监控     | 堆内存使用率           | `jvm_heap_usage`           | 节点堆内存使用率。                       |
