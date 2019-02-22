## 安装

### 1. 安装 Docker
```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
```

### 2. 拉取配置文件
```sh
curl https://raw.githubusercontent.com/metowolf/BilibiliHelper/master/.env.example > .env
```

### 3. 编辑配置文件
```sh
vim .env
```

### 4. 启动容器
```sh
docker run --restart=always -itd --env-file .env --name=bilibili metowolf/bilibilihelper
```

## 更新

### 1. 拉取镜像
```sh
docker pull metowolf/bilibilihelper
```

### 2. 删除旧容器
```sh
docker kill bilibili && docker rm bilibili
```

### 3. 启动新容器
```sh
docker run --restart=always -itd --env-file .env --name=bilibili metowolf/bilibilihelper
```

## 查看日志

### 查看实时日志
```sh
docker logs --tail 30 -f bilibili
```

### 查看最近一天日志
```
docker logs --since 24h bilibili 
```