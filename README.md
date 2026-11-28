# 指针面盘 · 经典四式

**Clock Faces · Classic Four** · [English README](README.en.md)

DeskOrder 内置指针时钟的四套面盘：**轨道 / 仪表 / 极光 / 留白**。
这是一个声明式 `appearance` 外观包，纯数据、不执行代码；安装并启用后即时生效，无需重启。

![轨道](screenshots/01-orbit.png)

## 四款面盘

| 面盘 | 秒针 | 特点 |
|------|------|------|
| **01 轨道 ORBIT** | 从 12 点开始扫过的弧光 | 12 个刻度点 + 4 个基准刻度，时间也有“进度感” |
| **02 仪表 INSTRUMENT** | 旋转秒针 + 端点 | 同心圆、十字准线、等宽数字 12/3/6/9 |
| **03 极光 AURORA** | 旋转秒针 + 端点 | 顶部亮、底部暗的极光刻度与冷色渐变 |
| **04 留白 VOID** | 沿表盘巡游的光点 | 四向基准刻度 + 8 个静点，留白最多 |

## 运行截图

> 以下都是从实际运行的 DeskOrder 时钟窗口截取的屏幕截图（Windows 11、125% DPI）；背景使用统一的深色模糊测试壁纸，便于对比面盘本身。

### 01 轨道 ORBIT

![轨道运行截图](screenshots/01-orbit.png)

### 02 仪表 INSTRUMENT

![仪表运行截图](screenshots/02-instrument.png)

### 03 极光 AURORA

![极光运行截图](screenshots/03-aurora.png)

### 04 留白 VOID

![留白运行截图](screenshots/04-void.png)

## 安装

要求 **DeskOrder 1.2.4 或更高版本**（1.2.4 起支持外观包的 `payload.faces`）。

1. 在插件市场搜索「指针面盘 · 经典四式」安装，或直接下载 [Release v1.0.1](https://github.com/Three-Freezen/DeskOrder-Plugin-ClockFaces/releases/tag/v1.0.1) 里的 `appearance-clockfaces-1.0.1.dopkg`，再通过 **插件市场 → 从本地导入…** 安装。
2. 确认安装并**启用**外观包。
3. 右键时钟 → **设置** → 「基本」区块 → **指针样式**。
4. 从下拉框选择任一面盘；每个时钟实例可以独立选择。

**恢复默认经纬**：下拉框第一项始终是「经纬（内置）」，选它即可切回内置表盘，不需要卸载插件。

> 如果安装时报 `payload must contain materials or presets`，说明宿主还是 1.2.3 或更早版本；先更新 DeskOrder 到 1.2.4，再安装本包。

## 细节

- **秒针**：跟随时钟的「显示秒」开关；关闭后四款面盘的秒针/弧光/光点一起隐藏。
- **颜色**：面盘的刻度与指针使用各设计稿的固定色；秒针/光点使用时钟设置里的「秒针颜色」，轨道的弧光使用「强调色」。卡片填充、玻璃、背景图仍由 DeskOrder 的时钟外观设置控制。
- **磁贴模式**：面盘在圆形磁贴内正常渲染，秒针与弧光同样可用。
- **回退**：停用或卸载本包时时钟回到内置经纬，但保留每个时钟的 `AnalogFace` 选择；重新启用后恢复。
- **无代码**：包内只有 JSON 面盘、图标和预览图，不会加载 DLL，也不会创建窗口。

## 包内容

```
plugin.json               # .dopkg 根目录，kind=appearance, apiVersion=0, payload.faces
faces/*.json              # 四套 220×220 矢量面盘
previews/*.png            # 16:10 市场预览图
icon.png
README.md
LICENSE
```

面盘 JSON 可参考宿主仓库的 `plugin-community/PLUGIN-SPEC.md` §4.1；支持 `path` / `circle` / `line` / `text`、渐变、`ink/accent/signal` token，以及 `rotate` / `orbitArc` / `dot` 秒针模式。

## 兼容性

- DeskOrder **1.2.4+**，Windows 10/11。
- 外观包 API：`apiVersion: 0`，声明式，不需要签名，不需要重启。
- 与现有材质/预设外观包兼容。

## 版本

- **1.0.0** — 首个版本：轨道、仪表、极光、留白四款面盘；支持普通窗口与圆形磁贴。
- **1.0.1** — 兼容性修正：`minAppVersion` 改为 1.2.4（1.2.3 及更早版本没有 `payload.faces` 校验）；重新打包并更新市场索引，面盘内容不变。

## 许可

Apache-2.0 · 作者：Three-Freezen
