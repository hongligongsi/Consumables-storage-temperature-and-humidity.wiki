# 智能耗材仓 · Wiki

ESP32-S3 N16R8 3D 打印耗材干燥 / 恒温仓控制器。Arduino 框架 + PlatformIO。

![状态](https://img.shields.io/badge/firmware-1.0.0-blue)

## 文档

| 页面 | 内容 |
| --- | --- |
| [[硬件接线与注意事项]] | 引脚映射、传感器接线、上电前必须复核的 4 项 |
| [[编译烧录与预编译固件]] | 编译、烧录、预编译固件、分区表偏移、OTA |
| [[联网功能]] | WiFi 配网、REST API、MQTT 主题、NTP、OTA |
| [[系统设置逐项说明]] | 设置页 27 项逐条说明与取值范围 |

## 快速开始

```powershell
git clone https://github.com/hongligongsi/Consumables-storage-temperature-and-humidity.git
cd Consumables-storage-temperature-and-humidity
pio run -t upload
pio device monitor -b 115200
```

首次上电若无 WiFi 凭据，设备会开出 `FilamentChamber-Setup` 热点，手机连上后配网。

## 源码

- 仓库：https://github.com/hongligongsi/Consumables-storage-temperature-and-humidity
- 引脚定义集中在 [include/pins.h](https://github.com/hongligongsi/Consumables-storage-temperature-and-humidity/blob/main/include/pins.h)，修改硬件版本只需改这一个文件

## 界面

`tools/ui_preview.html` 是可操作的真机模拟器，浏览器直接打开即可，渲染与操作逻辑和固件一致：

```powershell
python -m http.server 8765 --directory tools
```

访问 `http://localhost:8765/ui_preview.html` ，用屏下的 EC11 旋钮像真机一样操作。
