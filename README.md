# Redis主从复制与哨兵监控

这是一个基于Docker Compose的Redis主从复制和哨兵监控环境，用于快速搭建高可用的Redis集群。

## 项目结构

```
redis-master-slave/
├── docker-compose.yml  # Docker Compose配置文件
├── .env               # 环境变量配置文件
├── sentinel.conf      # Redis哨兵配置文件
└── README.md          # 项目说明文档
```

## 功能特性

- **主从复制**：1个Redis主节点 + 2个Redis从节点
- **哨兵监控**：3个Redis哨兵节点，实现自动故障转移
- **高可用**：当主节点故障时，哨兵会自动选举新的主节点
- **健康检查**：所有服务都配置了健康检查，确保服务正常运行
- **启动顺序控制**：主节点先启动，然后是从节点，最后是哨兵节点

## 配置说明

### .env 文件

```bash
# Redis 密码（建议修改为更复杂的密码）
REDIS_PASSWORD=123456
# IP 地址（当前未使用，保留备用）
HOST=127.0.0.1
```

### sentinel.conf 文件

```bash
port 26379
dir /tmp
sentinel monitor mymaster {HOST<替换成实际IP>} 6379 2
sentinel auth-pass mymaster ${REDIS_PASSWORD}
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 10000
```

## 快速开始

### 1. 克隆或进入项目目录

```bash
cd redis-master-slave
```

### 2. 修改配置（可选）

可以根据需要修改`.env`文件中的Redis密码。

### 3. 启动服务

```bash
docker-compose up -d
```

### 4. 验证服务状态

```bash
docker-compose ps
```

## 使用说明

### 连接Redis主节点

```bash
docker-compose exec redis-master redis-cli -a ${REDIS_PASSWORD}
```

### 连接Redis从节点

```bash
# 连接到redis-slave1
docker-compose exec redis-slave1 redis-cli -a ${REDIS_PASSWORD}

# 连接到redis-slave2
docker-compose exec redis-slave2 redis-cli -a ${REDIS_PASSWORD}
```

### 连接Redis哨兵

```bash
# 连接到sentinel1
docker-compose exec sentinel1 redis-cli -p 26379

# 连接到sentinel2
docker-compose exec sentinel2 redis-cli -p 26379

# 连接到sentinel3
docker-compose exec sentinel3 redis-cli -p 26379
```

### 查看集群状态

在哨兵节点中执行：

```bash
sentinel master mymaster
sentinel slaves mymaster
sentinel sentinels mymaster
```

## 测试故障转移

### 1. 停止主节点

```bash
docker-compose stop redis-master
```

### 2. 查看哨兵日志

```bash
docker-compose logs -f sentinel1
```

### 3. 验证新主节点

```bash
docker-compose exec sentinel1 redis-cli -p 26379 sentinel master mymaster
```

### 4. 重启原主节点

```bash
docker-compose start redis-master
```

重启后，原主节点会自动成为新主节点的从节点。

## 停止服务

```bash
docker-compose down
```

## 注意事项

1. **密码安全**：生产环境中请使用强密码，并妥善保管`.env`文件
2. **端口映射**：主节点映射到主机6379端口，从节点分别映射到6380和6381端口
3. **网络配置**：使用了桥接网络`redis-net`，所有容器在同一网络内通信
4. **数据持久化**：当前配置未启用数据持久化，生产环境建议启用
5. **哨兵数量**：哨兵数量建议为奇数，当前配置为3个

## 技术栈

- Redis 7
- Docker
- Docker Compose

## 版本历史

- v1.0: 初始版本，包含主从复制和哨兵监控功能
- v1.1: 优化了启动顺序，添加了健康检查
- v1.2: 更新了Redis镜像版本，移除了硬编码IP