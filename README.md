# NomadHub Web V2.1

NomadHub 智能房车与露营舱边缘协同系统 Web 前端正式版本。

## 当前版本

```text
V2.1
```

## 技术栈

- Vue 3 + TypeScript
- Vite
- Vue Router + Pinia
- Axios
- SCSS
- WebGL2 数字房车

## 数据链路

```text
状态：U5 / F103 / Modbus → 02 → System V 共享内存 → 06 Auth/Web → HTTP → 浏览器
控制：浏览器 → HTTP → 06 Auth/Web → MQTT → 03 → IPC → 02 → 真实设备
```

Web 不直接连接 STM32 串口/TCP，不直接访问 System V IPC，不消费 `mtype=100`，也不修改 `rules.json`。

## V2.1 主要功能

- 统一登录、注册与 `owner/member` 家庭权限；
- 房车、露营舱、营地能源设备状态与真实控制；
- 房车/露营舱独立场景和控制模式；
- 总览“房车安全”动态状态卡；
- 安全告警 + 事件告警，保留真实火焰、烟雾、安全状态、急停与离线事件；
- 移除 Web 阈值/自动联动规则显示，避免读取失败与伪事件；
- 视频监控支持 MJPEG、断流重连、车主修改视频地址并由 06 后端持久化；
- 默认视频页面 `http://192.168.50.143:8080/stream_simple.html`；
- 网关状态、历史数据、家庭成员管理；
- WebGL2 房车数字孪生总览。

## 构建

```bash
cd webui
npm ci
npm run build
```

生产静态资源输出到：

```text
webui/dist/
```

详细部署见 [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)，功能边界见 [docs/FEATURES.md](docs/FEATURES.md)。
