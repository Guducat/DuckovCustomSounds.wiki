# 自定义BGM模块说明
自定义背景音乐系统——用资源包中的音频替换游戏内BGM与相关提示音

---

## 涉及内容
- 标题页BGM：替换主菜单音乐（TitleBGM/title.mp3，循环）
- 基地提示音：进入基地短提示（TitleBGM/start.mp3，非循环，可在设置中开关）  **因存在问题，当前版本代码层面禁用**
- 死亡提示音：死亡Stinger（TitleBGM/death.mp3，非循环）
- 基地BGM：多首歌，自动切歌/随机/顺序（HomeBGM/，仅MP3）
- 撤离相关：倒计时提示音与成功提示音（Extraction/，见下）
- BossBGM：为特定BOSS播放专属BGM（BossBGM/，见下）
- 播放控制：基地界面可切换上一首/下一首；支持自动切歌、随机；音量随“音乐”滑块
- 说明：场景BGM与BossBGM为独立子模块；本文含简要指引，完整细节见相应目录下的 README

涉及的文件夹（相对于资源包根目录 DuckovCustomSounds/）
```
TitleBGM/
├── title.mp3        # 标题页BGM（循环）
├── start.mp3        # 进入基地提示（非循环；可在设置中启用/禁用）
├── death.mp3        # 死亡提示（非循环）
└── extraction.mp3   # 兼容备用：当缺少 Extraction/success.* 时用于“撤离成功”回退

HomeBGM/             # 基地BGM（仅MP3）
├── 天天天国地獄国 - Aiobahn +81 (feat. ななひら & P丸様。).mp3
├── 天知河 - 说说Crystal.mp3
└── 最炫民族风.mp3
└── ...

Extraction/          # 撤离相关音效
├── countdown.mp3    # 撤离区倒计时≤5s时播放（非循环，推荐命名）
├── success.mp3      # 撤离成功Stinger（非循环，推荐命名）
├── countdown.wav    # （可选）同上
├── success.wav      # （可选）同上
├── extraction.mp3   # （兼容旧包）作为倒计时音效的候选
└── extraction.wav   # （兼容旧包）作为倒计时音效的候选
```

## 自定义指引

**1. 标题页音乐（TitleBGM）**
- 位置：`TitleBGM/title.mp3`
- 格式：MP3
- 缺失时：使用游戏原曲

**2. 基地BGM（HomeBGM）**
- 位置：`HomeBGM/` 文件夹
- 格式：MP3（仅此格式）
- 文件命名：建议 `曲名 - 作者.mp3` 或 `曲名.mp3`；未写作者时界面显示为“群星”
- 切歌与显示：基地界面可切换上一首/下一首；切换时会显示“曲名 - 作者（序号）”
- 自动切歌与循环：默认自动切到下一首；可在设置中改为单曲循环
- 随机播放：可启用随机；支持“避免立即重复”；可选“上一首也随机”

**3. 撤离相关音效（Extraction）**
- 模式选择（游戏内 ModConfig → ExtractionBGM）：
  - 关闭：不改动任何撤离音效
  - 倒计时模式：当撤离区倒计时剩余≤5秒时播放 `Extraction/countdown.mp3|wav`（非循环）。若没有 `countdown.*` 会依次尝试 `Extraction/extraction.mp3|wav`（兼容旧包）。
  - 成功替换模式：替换撤离成功的Stinger，优先使用 `Extraction/success.mp3|wav`；若缺失则回退到 `TitleBGM/extraction.mp3`。
- 场景切换与停止：切换场景或游戏触发 `StopBGM` 时，会自动停止正在播放的倒计时/兼容旧版撤离声音

## BossBGM 简明指引

- 功能：为特定 BOSS 播放专属 BGM，按与玩家距离自动淡入/淡出；BOSS 消失或离开范围后停止。与场景/基地 BGM 同时出现时，BossBGM 优先级最高。
- 文件夹：`BossBGM/`
- 支持格式：`.mp3`、`.wav`、`.ogg`、`.flac`
- 命名规则：
  - 使用敌人 `NameKey` 去掉 `Cname_` 前缀作为文件名。例如：`Cname_BALeader` → `BALeader.mp3`；`Cname_Boss_Sniper` → `Boss_Sniper.ogg`
  - 通用回退：提供 `default_boss.*`；未找到专属文件时使用它；若仍缺失则不播放
- 配置：
  - ModConfig：启用开关；触发距离（10–200，默认 40）
  - 高级参数：`BossBGM/config.json` 可调整淡入淡出时长、更新频率、最小切换间隔、距离阈值、是否记忆进度、延迟停止与死亡淡出等
- 示例：
```
DuckovCustomSounds/
└── BossBGM/
    ├── default_boss.mp3
    ├── BALeader.mp3
    ├── Boss_Sniper.ogg
    └── ServerGuardian.flac
```
- 说明：音量随“音乐”滑块；默认走 Music 总线。完整说明见 `CustomBGM/BossBGM/README.md`。

## 设置项（ModConfig 与 settings.json）
- 推荐使用游戏内 ModConfig 菜单调整：
  - HomeBGM：启用、音量（百分比）、使用SFX总线（实验性）、随机播放、上一首也随机、避免立即重复、自动切歌、启用 start.mp3
  - ExtractionBGM：模式（关闭 / 倒计时 / 成功替换）
  - BossBGM：启用、触发距离
- 若没有 ModConfig，可编辑 `DuckovCustomSounds/settings.json`（键名大小写不敏感）：
```json
{
  "homeBgmAutoPlayNext": true,
  "homeBgmRandomEnabled": false,
  "homeBgmRandomNoRepeat": true,
  "homeBgmRandomizePrevious": false,
  "overrideExtractionBGM": false,
  "enableAmbientIntercept": false
}
```
- 说明：
  - HomeBGM 的音量与“切到SFX总线”仅能在 ModConfig 中设置
  - 所有自定义BGM默认走 Music 总线，和游戏“音乐”滑块一致

## 资源结构示例
```
DuckovCustomSounds/
├── TitleBGM/
│   ├── title.mp3
│   ├── start.mp3
│   ├── death.mp3
│   └── extraction.mp3
├── HomeBGM/
│   ├── 雨天 - 某人.mp3
│   ├── Skyline.mp3
│   └── 晴天.mp3
├── Extraction/
│   ├── countdown.mp3
│   └── success.mp3
└── BossBGM/
    ├── default_boss.mp3
    ├── BALeader.mp3
    └── Boss_Sniper.ogg
```

## 注意事项
- 路径均相对于当前资源包根目录（`DuckovCustomSounds/` 或当前选中的音效包路径）
- HomeBGM 与 TitleBGM 仅支持 MP3；Extraction 支持 MP3/WAV；BossBGM 支持 MP3/WAV/OGG/FLAC
- 自定义BGM默认走 Music 总线；可在 ModConfig 将“基地BGM”切到 SFX 总线（实验）以减少与环境音混合
- 当游戏内其他系统停止音乐时，自定义BGM也会停止
- 与场景BGM/BossBGM并用时，优先级：BossBGM > 场景BGM > 基地/标题BGM
- 文件名尽量使用半角连字符“-”分隔“曲名 - 作者”；避免使用中文破折号或下划线
- 建议音频规范：44.1k/48kHz，16bit，合理响度，避免削波

# BossBGM 资源包制作说明

为特定 BOSS 播放专属背景音乐。系统会根据与玩家的距离在靠近时淡入、远离时淡出；同时存在多个 BOSS 时，会自动选择“更有资格”的那位播放，其余静音等待。

---

## 适用对象
- 面向“资源包作者/整合作者”。不需要了解游戏代码，只需按文档准备音频与文件名即可。
- 不包含开发者/调试接口说明（这些在v2.x源码中）。

---

## 功能与优先级
- BOSS 识别：自动发现带有 boss 标识的敌人并尝试播放其专属 BGM。
- 距离触发：玩家距离小于触发距离时淡入；超出触发距离或离开场景时淡出并停止。
- 切换规则：多个 BOSS 同时存在时，仅播放“当前有效 BOSS”的音乐；内置抖动抑制与最小间隔，避免频繁切换。
- 优先级：BossBGM > 场景BGM > 基地/标题BGM。BossBGM 播放时，其它 BGM 会让位。
- 音量与总线：默认走 Music 总线，跟随游戏“音乐”音量滑块。

---

## 文件夹结构
```
DuckovCustomSounds/
└── BossBGM/
    ├── config.json          # 可选，高级参数；首次运行会自动生成
    ├── default_boss.mp3     # 通用回退（当找不到专属文件时使用）
    ├── BALeader.mp3         # 例：Cname_BALeader → BALeader.mp3
    ├── Boss_Sniper.ogg      # 例：Cname_Boss_Sniper → Boss_Sniper.ogg
    └── ServerGuardian.flac  # 例：Cname_ServerGuardian → ServerGuardian.flac
```

---

## 命名规则
- 取敌人 `NameKey` 去掉前缀 `Cname_` 作为文件名（不区分大小写）。
  - 例如：`Cname_BALeader` → `BALeader.mp3`
  - 例如：`Cname_Boss_Sniper` → `Boss_Sniper.ogg`
- 回退文件：若没有找到对应 BOSS 的专属文件，则使用 `default_boss.*`；若连回退也不存在，则不播放。

---

## 支持格式与建议
- 支持：MP3 / WAV / OGG / FLAC
- 建议：
  - 采样率 44.1kHz 或 48kHz，16bit
  - 时长不做硬性限制；建议循环或可长时间聆听的编曲
  - 控制响度，避免削波。参考混音目标 -14 LUFS（非强制）
  - 尽量控制单文件体积（建议 ≤10MB），以减少加载和切换的顿挫

---

## 快速开始
1) 在 `BossBGM/` 放入 `default_boss.mp3` 作为通用回退
2) 根据目标 BOSS 的 `NameKey` 去掉 `Cname_` 前缀命名对应文件（如 `BALeader.mp3`）
3) 进入游戏靠近 BOSS，听是否正确播放；查看控制台 `[BossBGM]` 日志可确认匹配情况

---

## 配置（ModConfig 与 config.json）

**ModConfig（游戏内菜单）**
- 启用 BossBGM
- 触发距离：10–200（默认 40）

**高级配置（`BossBGM/config.json`）**
- 首次运行自动生成，以下为主要字段（默认值仅供参考）：
```json
{
  "fadeDuration": 2.0,              // 淡入/淡出时长（秒）
  "updateInterval": 0.1,            // 控制器刷新间隔（秒）
  "managerUpdateInterval": 0.5,     // 管理器选择“当前BOSS”的刷新间隔（秒）
  "minSwitchIntervalSeconds": 2.0,  // 在不同BOSS间切换的最短间隔（秒）
  "minDistanceDeltaToSwitch": 5.0,  // 切换所需的最小距离优势（米）
  "resumePlaybackEnabled": true,    // 重新激活时是否尝试从上次进度恢复
  "delayedStopEnabled": true,       // 离开后延迟停止（避免瞬时抖动）
  "delayedStopSeconds": 1.0,        // 延迟停止时长（秒）
  "bossDeathFadeOutSeconds": 3.0    // BOSS 死亡时的淡出时长（秒）
}
```

说明
- ModConfig 负责“是否启用、触发距离”这类面向玩家的设置；
- config.json 负责淡入淡出与切换策略等高级细节，不建议频繁改动；
- 修改后无需重启即可生效（少量参数可能在下一次播放时生效）。

---

## 播放行为（你将听到什么）
- 接近 BOSS → 渐入（音量上升到工作电平）
- 远离或失去目标 → 渐出（音量下降至 0 后停止）
- 多个 BOSS 存在 → 仅播放一个；需要有明显距离优势才会切换，且切换频率受最小间隔限制
- 场景切换 / 关卡卸载 → 自动停止并清理

---

## 示例清单
```
BossBGM/
├── default_boss.mp3
├── BALeader.mp3
├── Boss_Sniper.ogg
└── ServerGuardian.flac
```

---

## 常见问题
- 听不到 BOSS 音乐？
  - 是否放在 `DuckovCustomSounds/BossBGM/`，且文件名与 `NameKey`（去掉 `Cname_`）匹配
  - 是否至少存在一个文件（专属或 `default_boss.*`）
  - ModConfig 中是否启用 BossBGM；触发距离是否过小
  - 查看控制台 `[BossBGM]` 日志确认匹配与播放状态
- 多个 BOSS 时为何不总是切过去？
  - 为避免来回抖动，系统设置了“最小切换间隔”和“最小距离优势”门槛；可在 config.json 调整
+- 音量不一致？
  - 音量随“音乐”滑块；建议在导出时统一响度，避免素材间差异过大

---

## 制作建议
- 建议循环段自然衔接；如不能无缝循环，确保段尾不突兀
- 素材层级简洁，避免过多超低频/超高频能量造成混浊或刺耳
- 对长时素材可考虑单声道或较低比特率的 MP3/OGG，减小体积

---

## 日志与排查
- 控制台日志前缀：`[BossBGM]`
- 常见日志：
  - “初始化完成，找到 N 个音乐文件”——扫描成功
  - “匹配到 BOSS 音乐: Cname_xxx → File”——命名匹配成功
  - “切换/停止”——表示优先级或距离触发的结果

---

如需更全面的技术细节（例如事件时序、控制器状态机），请入群询问作者，这些细节对资源包作者应该不是必需。
