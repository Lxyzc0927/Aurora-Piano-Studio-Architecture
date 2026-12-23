> **提交归属说明**：关于近期提交作者归属显示错误的致歉与修正，请见[公开说明 Issue #1](https://github.com/Lxyzc0927/Aurora-Piano-Studio-Architecture/issues/1)。

# Aurora Piano Studio Architecture

Aurora Piano Studio（暗室光河）是一个钢琴瀑布流播放器。线上前端目前运行在 [piano.shisanerliu.party](https://piano.shisanerliu.party/)，本仓库公开技术架构、数据流、接口契约和部署边界，前端视觉方案与私有实现继续独立维护。

## 公开内容

- 浏览器端的模块边界和播放时序
- MusicXML / MIDI 导入后的标准化事件模型
- Web Audio 音频调度与时间轴契约
- 静态资源、API 和反向代理部署约定
- 健康检查、错误处理与本地开发命令

## 运行时架构

```text
MusicXML / MIDI
      │
      ▼
Parser ──► Score Model ──► Timeline Scheduler ──► Piano Renderer
                                      │                  │
                                      ▼                  ▼
                               Web Audio Graph      Canvas / WebGL
```

### 模块职责

| 模块 | 职责 | 输入 | 输出 |
| --- | --- | --- | --- |
| Parser | 读取 MusicXML、MXL 和 MIDI，统一音符、拍号和力度 | 文件或 ArrayBuffer | 标准化乐谱模型 |
| Score Model | 保存小节、声部、音符和标记，提供只读查询 | Parser 输出 | 时间范围与音符查询 |
| Timeline Scheduler | 将演奏时间映射到音频时间和渲染时间 | 乐谱模型、速度、循环段 | 调度事件流 |
| Audio Engine | 复用音色节点，处理开始、暂停、定位和淡出 | 调度事件流 | Web Audio 输出 |
| Piano Renderer | 绘制瀑布流、键盘和当前播放位置 | 调度事件流 | Canvas/WebGL 画面 |

## 事件模型

事件时间统一使用秒，音高使用 MIDI note number，力度范围为 `0..1`。下面是播放器内部跨模块传递的最小事件：

```json
{
  "id": "bar-12-track-1-note-004",
  "track": 1,
  "pitch": 60,
  "velocity": 0.78,
  "start": 18.25,
  "duration": 0.5,
  "channel": 0,
  "tie": { "start": false, "stop": false }
}
```

时间轴状态使用以下字段，确保音频和画面共享同一时钟：

```json
{
  "status": "playing",
  "position": 18.25,
  "rate": 1,
  "loop": { "enabled": true, "start": 12, "end": 24 }
}
```

## 本地开发

仓库只包含架构资料，不复制私有前端源码。可以直接使用线上实例验证行为，也可以将文档中的事件模型接入自己的 React/Vite 播放器。

```powershell
git clone https://github.com/Lxyzc0927/Aurora-Piano-Studio-Architecture.git
cd Aurora-Piano-Studio-Architecture
Get-Content .\docs\API.md
```

## 部署边界

- `piano.shisanerliu.party` 提供线上播放器入口
- 本仓库不包含私有前端视觉素材、预设名称、商业音色或生产密钥
- 公开架构中的接口定义和数据模型可以用于学习和独立实现
- 使用本仓库内容时请保留许可证和来源说明

详细内容见 [API 契约](docs/API.md)、[部署说明](docs/DEPLOYMENT.md) 和 [架构决策记录](docs/DECISIONS.md)。

## 许可证

本仓库自有文档和示例采用 [MITNC-1.0](https://github.com/the-shop/mitnc)。第三方依赖和引用材料继续遵循各自许可证。
