---
name: "docker-mac-commands"
description: "提供Mac系统上Docker的常用命令集合，包括容器管理、镜像管理、网络管理等。当用户需要在Mac上使用Docker命令时调用。"
---

# Mac Docker 常用命令

## 1. Docker 服务管理

### 启动 Docker 服务
```bash
open -a Docker
```

### 关闭 Docker 服务
```bash
osascript -e 'quit app "Docker"'
```

### 检查 Docker 服务状态
```bash
docker info
```

### 查看 Docker 版本
```bash
docker --version
```

## 2. 镜像管理

### 拉取镜像
```bash
docker pull <镜像名:标签>
# 示例：拉取最新的Ubuntu镜像
docker pull ubuntu:latest
```

### 查看本地镜像
```bash
docker images
# 或使用 docker image ls
```

### 删除本地镜像
```bash
docker rmi <镜像ID或镜像名:标签>
# 示例：删除特定镜像
docker rmi ubuntu:latest
# 强制删除正在使用的镜像
docker rmi -f <镜像ID>
```

### 构建镜像
```bash
docker build -t <镜像名:标签> <Dockerfile路径>
# 示例：从当前目录构建镜像
docker build -t myapp:v1 .
```

### 推送镜像到仓库
```bash
docker push <仓库地址/镜像名:标签>
# 示例：推送到Docker Hub
docker push username/myapp:v1
```

### 查看镜像历史
```bash
docker history <镜像名:标签>
```

## 3. 容器管理

### 运行容器
```bash
docker run [选项] <镜像名:标签> [命令]
# 示例：运行交互式Ubuntu容器
docker run -it ubuntu:latest /bin/bash
# 示例：后台运行并映射端口
docker run -d -p 8080:80 --name mynginx nginx:latest
# 示例：挂载本地目录到容器
docker run -d -v /本地路径:/容器路径 --name myapp myapp:v1
```

### 查看运行中的容器
```bash
docker ps
# 查看所有容器（包括停止的）
docker ps -a
```

### 启动已停止的容器
```bash
docker start <容器ID或容器名>
```

### 停止容器
```bash
docker stop <容器ID或容器名>
# 强制停止容器
docker kill <容器ID或容器名>
```

### 重启容器
```bash
docker restart <容器ID或容器名>
```

### 进入运行中的容器
```bash
docker exec -it <容器ID或容器名> /bin/bash
# 或使用sh（如果容器没有bash）
docker exec -it <容器ID或容器名> /bin/sh
```

### 查看容器日志
```bash
docker logs <容器ID或容器名>
# 实时查看日志
docker logs -f <容器ID或容器名>
# 查看最新的N行日志
docker logs --tail 100 <容器ID或容器名>
```

### 查看容器详细信息
```bash
docker inspect <容器ID或容器名>
```

### 删除容器
```bash
docker rm <容器ID或容器名>
# 删除所有停止的容器
docker container prune
# 强制删除正在运行的容器
docker rm -f <容器ID或容器名>
```

### 查看容器资源使用情况
```bash
docker stats
# 查看特定容器的资源使用情况
docker stats <容器ID或容器名>
```

## 4. 网络管理

### 查看网络
```bash
docker network ls
```

### 创建网络
```bash
docker network create <网络名>
# 创建自定义桥接网络
docker network create --driver bridge mynetwork
```

### 查看网络详细信息
```bash
docker network inspect <网络名>
```

### 连接容器到网络
```bash
docker network connect <网络名> <容器ID或容器名>
```

### 断开容器与网络的连接
```bash
docker network disconnect <网络名> <容器ID或容器名>
```

### 删除网络
```bash
docker network rm <网络名>
# 删除所有未使用的网络
docker network prune
```

## 5. 数据卷管理

### 查看数据卷
```bash
docker volume ls
```

### 创建数据卷
```bash
docker volume create <卷名>
```

### 查看数据卷详细信息
```bash
docker volume inspect <卷名>
```

### 删除数据卷
```bash
docker volume rm <卷名>
# 删除所有未使用的数据卷
docker volume prune
```

## 6. Docker Compose 命令

### 启动服务
```bash
docker-compose up
# 后台启动
docker-compose up -d
```

### 停止服务
```bash
docker-compose down
# 停止并移除容器、网络，但保留数据卷
docker-compose down --volumes
```

### 查看服务状态
```bash
docker-compose ps
```

### 查看服务日志
```bash
docker-compose logs
# 实时查看日志
docker-compose logs -f
# 查看特定服务的日志
docker-compose logs <服务名>
```

### 构建服务镜像
```bash
docker-compose build
# 强制重新构建
docker-compose build --no-cache
```

### 重启服务
```bash
docker-compose restart
# 重启特定服务
docker-compose restart <服务名>
```

## 7. 清理命令

### 清理所有未使用的资源（镜像、容器、网络、数据卷）
```bash
docker system prune
# 清理所有资源，包括停止的容器和未使用的镜像
docker system prune -a
```

### 清理所有停止的容器
```bash
docker container prune
```

### 清理所有未使用的镜像
```bash
docker image prune
# 清理所有未使用的镜像（包括无标签镜像）
docker image prune -a
```

### 清理所有未使用的网络
```bash
docker network prune
```

### 清理所有未使用的数据卷
```bash
docker volume prune
```

## 8. 其他常用命令

### 查看Docker系统资源使用情况
```bash
docker system df
```

### 查看Docker事件日志
```bash
docker events
```

### 导出容器为镜像
```bash
docker export <容器ID> > <文件名.tar>
```

### 导入镜像
```bash
docker import <文件名.tar> <镜像名:标签>
```

## 9. Docker 镜像加速配置

### 配置镜像加速（阿里云示例）
在Docker Desktop中点击设置 -> Docker Engine，添加以下配置：
```json
{
  "registry-mirrors": [
    "https://<你的阿里云镜像加速地址>.mirror.aliyuncs.com"
  ]
}
```

保存后重启Docker服务即可生效。

## 10. 实用技巧

### 查看容器IP地址
```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <容器ID或容器名>
```

### 复制文件到容器
```bash
docker cp <本地文件路径> <容器ID或容器名>:<容器内路径>
```

### 从容器复制文件到本地
```bash
docker cp <容器ID或容器名>:<容器内文件路径> <本地路径>
```

### 批量停止所有运行中的容器
```bash
docker stop $(docker ps -q)
```

### 批量删除所有停止的容器
```bash
docker rm $(docker ps -a -q)
```

### 批量删除所有未使用的镜像
```bash
docker rmi $(docker images -f "dangling=true" -q)
```