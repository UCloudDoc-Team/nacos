# 性能测试

本文介绍 Nacos 实例的性能测试方法、指标、场景与测试结果。

## 测试指标

一定压力下的 QPS 或 TPS 平均 CPU 使用率。

- QPS（Query Per Second）：单位时间内服务器接收到的查询数量。
- TPS（Transaction Per Second）：单位时间内服务器处理的事务数量。

压测环境相对稳定，实际生产环境可能因业务大规模扩缩容、网络异常等引发推送风暴，导致 CPU 短时飙升。容量评估时除正常使用情况外，还需考虑突发状况并预留规格余量。

## 测试环境

压测程序运行在压测机上，压测机与 Nacos 实例网络类型均为专有网络（VPC）且在同一 VPC，网络互通。

- Nacos 实例以 3 节点集群部署，测试规格为 3 节点 × 2 核 4 GiB、3 节点 × 4 核 8 GiB。
- 集群参数为默认参数，每个场景压测时长为 600 秒。

## 测试场景

### 注册服务

模拟注册一定数量的服务提供者，按照一定频率注册服务提供者，记录固定 TPS 情况下的集群 CPU 使用率。

### 查询服务

模拟查询一定规模的服务提供者，按照一定频率查询，记录固定 QPS 情况下的集群 CPU 使用率。

### 查询配置

频繁查询一定大小的配置，记录固定 QPS 情况下的集群 CPU 使用率。

## 测试工具

Nacos-Bench 是一款开源工具，用于压测 Nacos 核心接口性能，本次测试使用 `nacos-bench-amd64`。

| 参数 | 说明 | 默认值 |
| ---- | ---- | ------ |
| `--configContentLength` | 配置内容长度 | 128 字节 |
| `--configCount` | 配置个数 | 1000 |
| `--instanceCountPerService` | 每个服务注册的服务提供者数 | 3 |
| `--nacosClientCount` | 每个进程模拟的 Nacos client 数 | 1000 |
| `--nacosServerAddr` | Nacos 服务端地址 | 127.0.0.1 |
| `--namingMetadataLength` | 服务提供者 metadata 数据大小 | 128 字节 |
| `--perfApi` | 需要压测的接口，本文使用 namingReg、namingQuery、configGet | namingReg |
| `--perfMode` | 压测模式，可选为 naming、config | naming |
| `--perfTime` | 压测时间，单位为秒 | 600 |
| `--perfTps` | 压测 TPS/QPS | 500 |
| `--serviceCount` | 模拟注册服务名数量 | 15000 |

## 测试方法

以下命令中的 `<Nacos_IP>` 与 `<控制台密码>` 请替换为实际值。

### 测试数据准备

登录获取 `accessToken` 后，创建配置查询所需的 1000 个配置（128 字节内容）：

```bash
HOST=<Nacos_IP>
CONTENT=$(printf 'a%.0s' $(seq 1 128))
TOKEN=$(curl -sS -m 5 -X POST "http://$HOST:8848/nacos/v3/auth/user/login" \
  --data-urlencode 'username=nacos' \
  --data-urlencode 'password=<控制台密码>' \
  | sed -E 's/.*"accessToken":"([^"]+)".*/\1/')
for ((i=0; i<1000; i++)); do
  curl -sS -H "Authorization: Bearer $TOKEN" \
    --data-urlencode "dataId=nacos.config.perf.test.dataId.$i" \
    --data-urlencode "group=DEFAULT_GROUP" \
    --data-urlencode "content=$CONTENT" \
    -X POST "http://$HOST:8848/nacos/v1/cs/configs"
done
```

### 测试步骤

#### 3 节点 × 2 核 4 GiB

- 服务注册：

```bash
./nacos-bench-amd64 --nacosServerAddr=<Nacos_IP> --perfMode=naming --perfApi=namingReg \
  --perfTps=5000 --perfTime=600 --nacosClientCount=10000 --serviceCount=1000000 --namingMetadataLength=128
```

- 服务查询：

```bash
./nacos-bench-amd64 --nacosServerAddr=<Nacos_IP> --perfMode=naming --perfApi=namingQuery \
  --perfTps=10000 --perfTime=600 --nacosClientCount=10000 --serviceCount=1000000 --namingMetadataLength=128
```

- 配置查询（并发启动 5 个进程，共 2 万客户端、目标 2 万 QPS）：

```bash
for ((i=0; i<5; i++)); do
  ./nacos-bench-amd64 --nacosServerAddr=<Nacos_IP> --perfMode=config --perfApi=configGet \
    --perfTps=4000 --perfTime=600 --nacosClientCount=4000 --configCount=1000 --configContentLength=128 &
done
wait
```

#### 3 节点 × 4 核 8 GiB

- 服务注册：

```bash
./nacos-bench-amd64 --nacosServerAddr=<Nacos_IP> --perfMode=naming --perfApi=namingReg \
  --perfTps=10000 --perfTime=600 --nacosClientCount=20000 --serviceCount=1000000 --namingMetadataLength=128
```

- 服务查询：

```bash
./nacos-bench-amd64 --nacosServerAddr=<Nacos_IP> --perfMode=naming --perfApi=namingQuery \
  --perfTps=20000 --perfTime=600 --nacosClientCount=20000 --serviceCount=1000000 --namingMetadataLength=128
```

- 配置查询（并发启动 5 个进程，共 2 万客户端、目标 2 万 QPS，预置 2000 个配置项）：

```bash
for ((i=0; i<5; i++)); do
  ./nacos-bench-amd64 --nacosServerAddr=<Nacos_IP> --perfMode=config --perfApi=configGet \
    --perfTps=4000 --perfTime=600 --nacosClientCount=4000 --configCount=2000 --configContentLength=128 &
done
wait
```

## 测试结果

**3 节点 × 2 核 4 GiB**

| 场景 | 压力设置 | TPS/QPS | 服务端 CPU 平均使用率 |
| ---- | -------- | ------- | --------------------- |
| 服务注册 | 1 万连接、3 万服务提供者，每个服务提供者的 metadata 数据为 128 字节 | 5000 | 38% |
| 服务查询 | 1 万连接、3 万服务提供者，每个服务提供者的 metadata 数据为 128 字节 | 10000 | 30% |
| 配置查询 | 2 万连接、1000 配置项，单个配置内容大小为 128 字节 | 19300 | 约 50% |

**3 节点 × 4 核 8 GiB**

| 场景 | 压力设置 | TPS/QPS | 服务端 CPU 平均使用率 |
| ---- | -------- | ------- | --------------------- |
| 服务注册 | 2 万连接、6 万服务提供者，每个服务提供者的 metadata 数据为 128 字节 | 10000 | 40% |
| 服务查询 | 2 万连接、6 万服务提供者，每个服务提供者的 metadata 数据为 128 字节 | 20000 | 29%-37% |
| 配置查询 | 2 万连接、2000 配置项，单个配置内容大小为 128 字节 | 20000 | 28%-33% |
