# 核心功能
自定义背景音乐系统 - 替换游戏原版BGM为用户自定义音乐

---

## 涉及内容：
主菜单BGM - 替换标题画面音乐(TitleBGM/title.mp3)
进入地堡BGM - 替换进入地堡音乐(TitleBGM/start.mp3)
地堡留声机BGM - 支持多首音乐循环/随机/顺序播放(HomeBGM/)
特殊场景音效 - 包括死亡音效、撤离音效等
音乐播放控制 - 支持随机播放、循环模式、上一首/下一首切换，支持超过原游戏10首的限制

涉及以下文件夹(Escape from Duckov/DuckovCustomSounds/)：
```
TitleBGM/
├── title.mp3                 # 主菜单音乐
├── start.mp3                 # 进入游戏音效
├── death.mp3                 # 死亡音效
└── extraction.mp3            # 撤离音效

HomeBGM/                      # 大厅音乐文件夹
├── 曲名1 - 作者1.mp3
├── 曲名2 - 作者2.mp3
└── ...

Extraction/                   # 撤离音效文件夹
├── countdown.mp3             # 倒计时音效
└── extraction.mp3            # 撤离音效
```

## 自定义指南

**1. 主菜单音乐**
- 位置：`TitleBGM/title.mp3`
- 格式：MP3
- 命名：必须为`title.mp3`
- 可选：无此文件时使用原版音乐

**2. 地堡留声机音乐**
- 位置：`HomeBGM/`文件夹
- 格式：MP3
- 命名：推荐`曲名 - 作者.mp3`，简化`曲名.mp3`（作者显示为"群星"），但尽量避免写反，此时Mod能解析但是曲名与作者在UI上是反过来的
- 支持：多首音乐自动循环/顺序/随机播放，不存在时使用原版音乐

**3. 特殊音效**
- 进入地堡：`TitleBGM/start.mp3`
- 死亡音效：`TitleBGM/death.mp3`
- 撤离音效：`TitleBGM/extraction.mp3`(只在撤离后播放) 或 `Extraction/countdown.mp3`(撤离点倒计时就开始播放)

**4. 配置选项(settings.json)**
```json
{
  "HomeBgmAutoPlayNext": true,        // 自动播放下一首
  "HomeBgmRandomEnabled": false,      // 随机播放
  "HomeBgmRandomNoRepeat": true,      // 避免重复
  "OverrideExtractionBGM": true,     // 撤离音效，在倒计时时就开始播放，参考↑↑↓→的撤离音效逻辑
  "EnableAmbientIntercept": false     // 拦截环境音
}
```

**5. 完整示例**
```
DuckovCustomSounds/
├── TitleBGM/
│   ├── title.mp3          # 主菜单音乐
│   ├── start.mp3          # 进入音效
│   ├── extraction.mp3     # 撤离音乐
│   └── death.mp3          # 死亡音效
├── HomeBGM/
│   ├── 天天天国地獄国 - Aiobahn +81 (feat. ななひら & P丸様。).mp3
│   ├── 天知河 - 说说Crystal.mp3
│   └── 最炫民族风.mp3
└── Extraction/
    └── extraction.mp3      # 撤离音效
```

**注意事项**
- 此处所有文件最好必须是MP3格式
- 自定义BGM跟随游戏Music总线音量
- Music静音时自动停止自定义BGM
- 在进入音效放完前使用有自定义音效的近战武器，会因不可知的漏洞出现死锁导致程序无响应