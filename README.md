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

# iSG Android Control Bridge 增强功能设计

## 新增功能概述

基于现有的系统架构，新增两大核心功能模块以增强系统的自动化能力和设备管理功能。

## 1. iSG 应用守护进程功能

### 1.1 功能描述

实现对 iSG 核心应用（`com.linknlink.app.device.isg`）的自动守护，确保应用始终处于运行状态，提供系统的基础服务稳定性。

### 1.2 技术架构

#### 1.2.1 守护进程监控器 (ISGAppGuardian)
- **监控周期**: 10分钟间隔检查
- **检查机制**: 通过 ADB `pidof` 命令检测进程状态
- **自动修复**: 进程缺失时自动启动应用
- **状态记录**: 记录守护状态和修复次数

#### 1.2.2 集成设计
```
StateMonitor
    ├── 应用状态监控 (现有)
    ├── 设备状态监控 (现有)
    └── ISG应用守护 (新增)
        ├── 定时检查任务
        ├── 进程状态检测
        ├── 自动启动逻辑
        └── 故障统计报告
```

#### 1.2.3 监控策略
- **正常模式**: 每10分钟检查一次
- **故障模式**: 连续3次启动失败后，延长到30分钟检查
- **恢复模式**: 成功启动后恢复正常检查间隔
- **静默时段**: 深夜时段（02:00-06:00）降低检查频率

#### 1.2.4 MQTT 状态发布
- **守护状态**: `isg/{device_id}/guardian/status` (active/inactive)
- **检查时间**: `isg/{device_id}/guardian/last_check`
- **修复次数**: `isg/{device_id}/guardian/repair_count`
- **故障状态**: `isg/{device_id}/guardian/failures`

### 1.3 Home Assistant 集成

#### 1.3.1 实体注册
- **二进制传感器**: iSG 应用运行状态
- **传感器**: 守护进程统计信息
- **开关**: 守护功能启用/禁用控制

#### 1.3.2 自动化支持
```yaml
# 示例自动化：iSG应用异常告警
automation:
  - alias: "iSG应用守护告警"
    trigger:
      - platform: numeric_state
        entity_id: sensor.isg_guardian_failures
        above: 5
    action:
      - service: notify.mobile_app
        data:
          message: "iSG设备应用启动异常，需要检查"
```

## 2. 高级系统状态监控功能

### 2.1 功能范围扩展

在现有状态监控基础上，大幅扩展监控范围，提供完整的 Android 设备状态管理。

### 2.2 监控能力矩阵

#### 2.2.1 音频系统监控
| 参数 | 获取方式 | MQTT主题 | HA实体类型 |
|------|----------|----------|------------|
| 媒体音量 | `adb shell media volume --stream 3 --get` | `/audio/media_volume/state` | number |
| 通话音量 | `adb shell media volume --stream 0 --get` | `/audio/voice_volume/state` | number |
| 铃声音量 | `adb shell media volume --stream 2 --get` | `/audio/ring_volume/state` | number |
| 系统音量 | `adb shell media volume --stream 1 --get` | `/audio/system_volume/state` | number |
| 音频输出设备 | `adb shell dumpsys audio` | `/audio/output_device/state` | sensor |
| 静音状态 | Termux API `termux-audio-info` | `/audio/mute_status/state` | binary_sensor |

#### 2.2.2 显示系统监控
| 参数 | 获取方式 | MQTT主题 | HA实体类型 |
|------|----------|----------|------------|
| 屏幕亮度 | `adb shell settings get system screen_brightness` | `/display/brightness/state` | number |
| 自动亮度 | `adb shell settings get system screen_brightness_mode` | `/display/auto_brightness/state` | switch |
| 屏幕超时 | `adb shell settings get system screen_off_timeout` | `/display/screen_timeout/state` | number |
| 屏幕状态 | `adb shell dumpsys display` | `/display/screen_state/state` | binary_sensor |
| 屏幕分辨率 | `adb shell wm size` | `/display/resolution/state` | sensor |
| 屏幕密度 | `adb shell wm density` | `/display/density/state` | sensor |

#### 2.2.3 网络连接监控
| 参数 | 获取方式 | MQTT主题 | HA实体类型 |
|------|----------|----------|------------|
| WiFi状态 | Termux API `termux-wifi-connectioninfo` | `/network/wifi_status/state` | binary_sensor |
| WiFi信号强度 | Termux API `termux-wifi-connectioninfo` | `/network/wifi_signal/state` | sensor |
| IP地址 | `adb shell ifconfig wlan0` | `/network/ip_address/state` | sensor |
| 网络类型 | Termux API `termux-telephony-deviceinfo` | `/network/connection_type/state` | sensor |
| 数据流量 | `adb shell cat /proc/net/dev` | `/network/data_usage/state` | sensor |
| 网络速度 | Termux API `termux-wifi-connectioninfo` | `/network/link_speed/state` | sensor |

#### 2.2.4 系统资源监控
| 参数 | 获取方式 | MQTT主题 | HA实体类型 |
|------|----------|----------|------------|
| CPU使用率 | `adb shell top -n 1` | `/system/cpu_usage/state` | sensor |
| 内存使用量 | `adb shell cat /proc/meminfo` | `/system/memory_usage/state` | sensor |
| 存储空间 | `adb shell df /data` | `/system/storage_usage/state` | sensor |
| 电池电量 | Termux API `termux-battery-status` | `/system/battery_level/state` | sensor |
| 电池温度 | Termux API `termux-battery-status` | `/system/battery_temp/state` | sensor |
| 系统温度 | `adb shell cat /sys/class/thermal/thermal_zone0/temp` | `/system/device_temp/state` | sensor |

### 2.3 控制能力扩展

#### 2.3.1 音频控制
```python
# 音频控制接口
class AudioController:
    async def set_media_volume(self, level: int)     # 媒体音量控制
    async def set_system_volume(self, level: int)    # 系统音量控制
    async def toggle_mute(self)                      # 静音切换
    async def set_audio_output(self, device: str)    # 音频输出设备切换
```

#### 2.3.2 显示控制
```python
# 显示控制接口  
class DisplayController:
    async def set_brightness(self, level: int)       # 亮度设置
    async def toggle_auto_brightness(self)           # 自动亮度切换
    async def set_screen_timeout(self, seconds: int) # 息屏时间设置
    async def wake_screen(self)                      # 唤醒屏幕
    async def sleep_screen(self)                     # 息屏
```

#### 2.3.3 网络控制
```python
# 网络控制接口
class NetworkController:
    async def toggle_wifi(self)                      # WiFi开关
    async def connect_wifi(self, ssid: str, password: str)  # WiFi连接
    async def disconnect_wifi(self)                  # 断开WiFi
    async def set_static_ip(self, config: dict)      # 静态IP设置
```

### 2.4 Home Assistant 实体扩展

#### 2.4.1 新增设备类别
- **iSG Audio** - 音频控制设备
- **iSG Display** - 显示控制设备  
- **iSG Network** - 网络管理设备
- **iSG System** - 系统监控设备

#### 2.4.2 实体类型映射
```yaml
# 数值控制实体
number:
  - media_volume (0-15)
  - brightness (0-255)  
  - screen_timeout (15-1800秒)

# 开关控制实体
switch:
  - auto_brightness
  - wifi_enabled
  - screen_wake

# 传感器实体
sensor:
  - cpu_usage (%)
  - memory_usage (MB)
  - battery_level (%)
  - wifi_signal (dBm)
  - ip_address
  - network_speed (Mbps)

# 二进制传感器
binary_sensor:
  - screen_on
  - wifi_connected
  - charging_status
```

## 3. 系统架构更新

### 3.1 模块结构扩展

```
src/
├── controllers/
│   ├── adb_controller.py (现有增强)
│   ├── audio_controller.py (新增)
│   ├── display_controller.py (新增)
│   ├── network_controller.py (新增)
│   └── system_controller.py (新增)
├── monitors/
│   ├── state_monitor.py (现有增强)
│   ├── isg_guardian.py (新增)
│   └── system_monitor.py (新增)
├── integrations/
│   ├── termux_api.py (新增)
│   └── advanced_adb.py (新增)
```

### 3.2 监控频率策略

```python
# 差异化监控间隔设计
MONITOR_INTERVALS = {
    # 高频监控 (关键状态)
    'isg_app_status': 600,      # 10分钟 - iSG应用守护
    'screen_state': 30,         # 30秒 - 屏幕状态
    'audio_volume': 60,         # 1分钟 - 音量状态
    
    # 中频监控 (重要参数)  
    'network_status': 120,      # 2分钟 - 网络状态
    'battery_level': 300,       # 5分钟 - 电池状态
    'memory_usage': 300,        # 5分钟 - 内存使用
    
    # 低频监控 (稳定参数)
    'system_info': 1800,        # 30分钟 - 系统信息
    'storage_usage': 3600,      # 1小时 - 存储使用
    'device_temperature': 600,   # 10分钟 - 设备温度
}
```

### 3.3 数据处理优化

#### 3.3.1 批量数据获取
```python
# 优化的状态获取策略
class OptimizedStateCollector:
    async def collect_audio_states(self) -> Dict[str, Any]
    async def collect_display_states(self) -> Dict[str, Any]  
    async def collect_network_states(self) -> Dict[str, Any]
    async def collect_system_states(self) -> Dict[str, Any]
```

#### 3.3.2 智能缓存机制
- **状态缓存**: 相同查询5秒内使用缓存结果
- **变化检测**: 只发布实际变化的状态值
- **批量发布**: 合并同一时间窗口的状态更新

## 4. 配置扩展

### 4.1 增强配置结构

```yaml
devices:
  local_isg:
    # 现有配置...
    
    # iSG应用守护配置
    guardian:
      enabled: true
      check_interval: 600  # 10分钟
      package: "com.linknlink.app.device.isg"
      auto_start: true
      max_failures: 5
      quiet_hours:
        start: "02:00"
        end: "06:00"
    
    # 系统监控配置  
    monitoring:
      audio:
        enabled: true
        monitor_all_streams: true
      display:
        enabled: true  
        monitor_auto_brightness: true
      network:
        enabled: true
        monitor_data_usage: true
      system:
        enabled: true
        monitor_temperature: true
        
    # 控制权限配置
    controls:
      audio_control: true
      display_control: true  
      network_control: false  # 网络控制默认禁用
      system_control: false   # 系统控制默认禁用
```

### 4.2 Termux API 集成配置

```yaml
# Termux API 配置
termux_api:
  enabled: true
  fallback_to_adb: true  # API失败时回退到ADB
  timeout: 10
  supported_apis:
    - termux-audio-info
    - termux-battery-status  
    - termux-wifi-connectioninfo
    - termux-telephony-deviceinfo
```

## 5. 用户体验增强

### 5.1 Home Assistant 仪表板

#### 5.1.1 设备控制卡片
```yaml
# iSG设备控制面板
type: entities
title: iSG Android Box 控制
entities:
  - entity: switch.youtube
  - entity: switch.spotify
  - entity: number.media_volume
  - entity: number.brightness
  - entity: switch.auto_brightness
  - entity: binary_sensor.screen_on
  - entity: sensor.battery_level
  - entity: sensor.wifi_signal
  - entity: binary_sensor.isg_app_running
```

#### 5.1.2 系统状态总览
```yaml
# 系统监控面板
type: grid
cards:
  - type: gauge
    entity: sensor.cpu_usage
    min: 0
    max: 100
    severity:
      green: 0
      yellow: 60
      red: 80
      
  - type: gauge  
    entity: sensor.memory_usage
    unit: MB
    
  - type: sensor
    entity: sensor.ip_address
    icon: mdi:ip-network
```

### 5.2 自动化场景示例

#### 5.2.1 智能节能模式
```yaml
automation:
  - alias: "深夜自动降低亮度"
    trigger:
      - platform: time
        at: "22:00:00"
    action:
      - service: number.set_value
        target:
          entity_id: number.brightness
        data:
          value: 50
```

#### 5.2.2 网络异常恢复
```yaml
automation:
  - alias: "WiFi断开自动重连"  
    trigger:
      - platform: state
        entity_id: binary_sensor.wifi_connected
        to: 'off'
        for: '00:02:00'
    action:
      - service: switch.turn_off
        entity_id: switch.wifi_enabled
      - delay: '00:00:05'  
      - service: switch.turn_on
        entity_id: switch.wifi_enabled
```

## 6. 性能和安全考虑

### 6.1 性能优化策略

- **异步并发**: 所有监控任务并发执行
- **智能调度**: 根据设备状态动态调整监控频率  
- **资源限制**: 限制同时执行的ADB命令数量
- **数据压缩**: 批量状态更新减少MQTT消息数量

### 6.2 安全性增强

- **权限控制**: 敏感控制功能默认禁用
- **操作审计**: 记录所有控制操作和执行结果
- **访问限制**: 限制网络和系统级别的控制权限
- **故障保护**: 异常情况下自动回退到安全状态

## 7. 实施优先级

### Phase 1 (高优先级)
1. iSG应用守护进程实现
2. 基础系统状态监控（CPU、内存、电池）
3. 音频和显示控制扩展

### Phase 2 (中优先级) 
1. 网络状态监控和控制
2. Termux API 集成
3. Home Assistant 实体扩展

### Phase 3 (低优先级)
1. 高级自动化场景
2. 性能优化和缓存机制
3. 安全审计和权限管理

这些增强功能将显著提升 iSG Android Control Bridge 的实用性和完整性，使其成为真正意义上的 Android 设备全方位管理系统。
