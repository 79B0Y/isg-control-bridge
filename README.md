# iSG Android Control Bridge

## 项目简介

iSG Android Control Bridge 是一个专为 iSG 平板盒子设计的智能家居控制桥接系统。通过在 Termux proot Ubuntu 环境中部署，将 Android 设备无缝集成到 Home Assistant 智能家居生态中。

## 主要功能

- 🎛️ **应用开关控制**：统一的应用管理界面，真实状态反馈
- 🎮 **遥控器模拟**：完整的按键映射和事件发送
- 📺 **HDMI-CEC 集成**：自动输入源切换
- 🏠 **Home Assistant 集成**：MQTT Discovery 自动注册
- 📱 **深链接播放**：直接播放 YouTube 视频和 Spotify 音乐
- 📊 **状态监控**：实时设备状态同步
- 🔄 **故障自愈**：自动重连和恢复机制

## 项目结构

```
isg_android_control/
├── README.md                    # 项目说明文档
├── LICENSE                      # 开源许可证
├── VERSION                      # 版本号文件
├── requirements.txt             # Python 依赖
├── install.sh                   # 自动安装脚本
├── config.yaml.example          # 配置文件模板
├── src/                         # 源代码目录
│   ├── __init__.py             # 包初始化
│   ├── main.py                 # 主程序入口
│   ├── config.py               # 配置管理
│   ├── adb_controller.py       # ADB 控制器
│   ├── cec_controller.py       # CEC 控制器
│   ├── device_manager.py       # 设备管理器
│   ├── mqtt_client.py          # MQTT 客户端
│   ├── mqtt_discovery.py       # HA 自动发现
│   ├── deep_link.py            # 深链接播放
│   ├── state_monitor.py        # 状态监控
│   ├── command_queue.py        # 命令队列
│   └── utils/                  # 工具模块
│       ├── __init__.py
│       ├── logger.py           # 日志管理
│       ├── health_check.py     # 健康检查
│       └── process_utils.py    # 进程工具
├── scripts/                    # 管理脚本
│   ├── isg-control             # 服务管理脚本
│   ├── isg-cli                 # 命令行工具
│   ├── monitor.sh              # 监控脚本
│   └── backup.sh               # 备份脚本
├── config/                     # 配置目录
│   └── templates/              # 配置模板
│       ├── youtube.yaml        # YouTube 配置模板
│       ├── spotify.yaml        # Spotify 配置模板
│       └── apps.yaml           # 应用配置模板
├── logs/                       # 日志目录
├── data/                       # 数据目录
└── tests/                      # 测试文件
    ├── __init__.py
    ├── test_adb.py
    ├── test_mqtt.py
    └── test_integration.py
```

## 系统要求

### 硬件要求
- ARM64 或 x86_64 架构的 Android 设备
- 最少 256MB 可用 RAM，推荐 512MB
- 最少 500MB 可用存储空间

### 软件要求
- Termux + proot Ubuntu 环境
- Python 3.9+
- ADB (Android Debug Bridge)
- CEC Utils (HDMI-CEC 工具包)
- 外部 MQTT Broker (Home Assistant)

## 快速开始

### 1. 环境准备

在 Termux 中安装 proot Ubuntu：
```bash
# 更新 Termux
pkg update && pkg upgrade

# 安装 proot-distro
pkg install proot-distro

# 安装 Ubuntu
proot-distro install ubuntu

# 进入 Ubuntu 环境
proot-distro login ubuntu
```

### 2. 安装项目

```bash
# 克隆项目
git clone https://github.com/your-org/isg-android-control.git
cd isg-android-control

# 运行安装脚本
chmod +x install.sh
./install.sh
```

### 3. 配置系统

```bash
# 复制配置模板
cp config.yaml.example config.yaml

# 编辑配置文件
nano config.yaml
```

### 4. 启动服务

```bash
# 启动服务
isg-control start

# 查看状态
isg-control status

# 查看日志
isg-control logs
```

## 配置说明

### 基础配置
```yaml
mqtt:
  host: 192.168.1.100          # Home Assistant IP
  port: 1883
  username: mqtt_user
  password: your_password
  base_topic: isg

devices:
  local_isg:
    name: iSG Android Box
    adb_serial: 127.0.0.1:5555
    cec_physical_address: "10:00"
    
    apps:
      youtube:
        name: YouTube
        package: com.google.android.youtube.tv
      spotify:
        name: Spotify
        package: com.spotify.music
```

### 深链接播放配置
```yaml
deep_links:
  youtube_favorites:
    name: "我的 YouTube 收藏"
    command: "am start -a android.intent.action.VIEW -d 'https://www.youtube.com/playlist?list=YOUR_PLAYLIST_ID'"
  
  spotify_daily:
    name: "Spotify 每日推荐"
    command: "am start -a android.intent.action.VIEW 'spotify:playlist:37i9dQZF1DX0XUsuxWHRQd'"
```

## 服务管理

### 基本命令
```bash
isg-control start      # 启动服务
isg-control stop       # 停止服务
isg-control restart    # 重启服务
isg-control status     # 查看状态
isg-control logs       # 查看日志
isg-control version    # 查看版本
```

### 命令行工具
```bash
# 列出设备和应用
isg-cli list

# 启动应用
isg-cli launch local_isg youtube

# 发送按键
isg-cli key local_isg volume_up

# 播放内容
isg-cli play youtube "搜索关键词"
isg-cli play spotify "artist:周杰伦"

# 检查设备状态
isg-cli status local_isg
```

## Home Assistant 集成

安装完成后，系统会自动在 Home Assistant 中注册以下实体：

### 设备
- **iSG App** - 应用开关控制设备
- **iSG Box** - 媒体播放器和传感器设备

### 实体类型
- `switch.youtube` - YouTube 应用开关
- `switch.spotify` - Spotify 应用开关
- `media_player.isg_box_media` - 媒体播放器实体
- `sensor.isg_current_app` - 当前前台应用
- `sensor.isg_volume` - 系统音量

### 自动化示例
```yaml
# 播放音乐时自动调节环境
automation:
  - alias: "播放音乐时调节环境"
    trigger:
      - platform: state
        entity_id: switch.spotify
        to: 'on'
    action:
      - service: switch.turn_off
        entity_id: switch.youtube
      - service: light.turn_on
        entity_id: light.living_room
        data:
          brightness: 128
```

## 常见问题

### ADB 连接问题
1. 确保 ADB 已启用 TCP 模式：`adb tcpip 5555`
2. 连接本地 ADB：`adb connect 127.0.0.1:5555`
3. 验证连接：`adb devices`

### MQTT 连接问题
1. 检查网络连接：`ping YOUR_HA_IP`
2. 验证 MQTT 凭据
3. 检查防火墙设置

### 应用控制问题
1. 确保应用已安装
2. 验证包名正确性
3. 检查应用权限设置

## 开发指南

### 添加新应用支持
1. 在 `config.yaml` 中添加应用配置
2. 获取应用包名：`adb shell pm list packages | grep app_name`
3. 重启服务生效

### 自定义深链接
1. 研究目标应用的 Intent 支持
2. 在配置文件中添加深链接命令
3. 测试命令可用性

### 插件开发
参考 `src/plugins/` 目录下的示例插件，实现自定义功能扩展。

## 版本历史

- **v1.0.0** - 初始版本，基础功能实现
- **v1.1.0** - 添加深链接播放支持  
- **v1.2.0** - 性能优化和稳定性改进

## 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本项目
2. 创建功能分支
3. 提交更改
4. 创建 Pull Request

## 许可证

本项目采用 MIT 许可证，详见 [LICENSE](LICENSE) 文件。

## 支持

- 📧 邮箱：support@example.com
- 💬 讨论：[GitHub Discussions](https://github.com/your-org/isg-android-control/discussions)
- 🐛 问题反馈：[GitHub Issues](https://github.com/your-org/isg-android-control/issues)
