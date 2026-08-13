# NomadHub Web V2.1 部署说明

## 1. 适用范围

本文只说明 `NomadHub--web` V2.1 的构建、接入和检查方式。最终 Web 页面由完整 NomadHub 工程中的 `06_auth_web` Linux C HTTP 服务托管，HTTP 端口为 `8080`。

本仓库不接管 `00/02/03` 的运行方式：

- `00_gateway_common`：公共 IPC/ABI 库，只编译，不作为独立进程运行；
- `03_gateway_report_service`：按主工程文档直接运行，负责创建固定 IPC 与控制路由；
- `02_gateway_device_agents`：按主工程文档直接运行 U5/F103 Agent；
- `06_auth_web`：正式部署后由 `nomadhub.service` 管理。

推荐联调顺序：

```text
03 → U5 Agent → F103 Agent → 06 Web
```

当前工程约束下，如果 03 重启，应同步重新启动 U5/F103 Agent，避免继续持有旧 IPC 句柄。

## 2. 更新现有 Git 仓库

如果本机已经克隆 `NomadHub--web-`，建议用 V2.1 目录完整替换旧 Web 基线，而不是继续叠加 V1.6.x 的阶段文件：

```bash
cd <NomadHub--web-父目录>
rsync -a --delete --exclude='.git/' NomadHub--web-V2.1/ NomadHub--web-/
cd NomadHub--web-

git status
git add -A
git commit -m "release(web): NomadHub Web V2.1"
git push origin main
```

V2.1 根目录只保留 `README.md`、版本文件、`docs/DEPLOYMENT.md`、`docs/FEATURES.md` 与正式 `webui/`。旧的上传状态、阶段说明、临时审查报告不再作为 Web 发布仓库内容。

## 3. 获取与构建 Web

```bash
git pull
cd webui
npm ci
npm run build
```

确认生产资源：

```bash
test -f dist/index.html
test -f dist/assets/v173-runtime.js
test -f dist/assets/v173-runtime.css
```

## 4. 接入完整 06 工程

将本仓库 `webui/` 同步到完整 NomadHub 工程：

```text
projects/06_auth_web/webui/
```

然后只使用 06 自己的正式部署脚本：

```bash
cd <nomad-hub>/projects/06_auth_web
bash scripts/deploy_ubuntu18.sh
```

不要让 Web 仓库创建或接管 00/02/03 的 systemd 服务。

## 5. 部署后检查

```bash
sudo systemctl status nomadhub.service --no-pager -l
wget -qO- http://127.0.0.1:8080/healthz
echo
wget -qO- http://127.0.0.1:8080/readyz
echo
```

浏览器访问：

```text
http://<Ubuntu网关IP>:8080
```

- `/healthz`：06 进程存活；
- `/readyz`：IPC + MQTT 业务链路就绪。

## 6. 视频

当前默认视频页面：

```text
http://192.168.50.143:8080/stream_simple.html
```

实际 MJPEG：

```text
http://192.168.50.143:8080/?action=stream
```

配套 V2.1/当前 06 后端下，车主可直接在 Web 视频页修改地址并“保存并连接”；06 将新地址持久化到 Linux 本地。以后 IP 变化无需修改前端源码。

## 7. 常用诊断

```bash
# 06 日志
sudo journalctl -u nomadhub.service -n 100 --no-pager

# HTTP / MQTT / Agent 监听
ss -lntp | grep -E ':8080|:1883|:9101|:9102'

# 固定 IPC
ipcs -m | grep -i 4e480101
ipcs -q | grep -i 4e480102
ipcs -s | grep -i 4e480103
```

固定 IPC 基线：

```text
SHM  0x4E480101
MSG  0x4E480102
SEM  0x4E480103
节点 50
权限 0660
```

浏览器仍显示旧页面时：

```text
Ctrl + F5
```

## 8. 禁止事项

Web 更新不得擅自修改：

- `/app/data/down`、`/app/data/up`；
- `request_id` 范围；
- 点位 key / dev_type / device_id；
- SysV `mtype`；
- U5/F103 JSON Lines 协议；
- `rules.json` 唯一写入者边界；
- 00/02/03 的既定职责和运行方式。
