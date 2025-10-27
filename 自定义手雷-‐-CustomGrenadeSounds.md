# 核心功能
自定义手雷音效系统 - 替换游戏原版手雷相关音效为用户自定义音效

**本模块依然处于未完善状态，未来会再次更新**

---

## 涉及内容：
手雷投掷音效 - 替换手雷投掷时的音效(CustomGrenadeSounds/throw.mp3)
手雷碰撞音效 - 替换手雷落地弹跳时的音效(CustomGrenadeSounds/collide.mp3) **当前默认禁用，因为涉及到音效逻辑冲突问题**
手雷爆炸音效 - 替换手雷爆炸时的音效(CustomGrenadeSounds/explode.mp3)
3D空间音效 - 支持基于位置的3D音效播放，具有距离衰减效果

涉及以下文件夹(Escape from Duckov/DuckovCustomSounds/)：
```
CustomGrenadeSounds/
├── throw.mp3                 # 手雷投掷音效
├── collide.mp3              # 手雷碰撞弹跳音效
└── explode.mp3              # 手雷爆炸音效
```

## 自定义指南

**1. 手雷投掷音效（完整）**
- 位置：`CustomGrenadeSounds/throw.mp3`
- 格式：MP3
- 命名：必须为`throw.mp3`
- 触发：当玩家投掷手雷时播放
- 3D距离：1m（最小）- 20m（最大）

**2. 手雷碰撞音效**
- 位置：`CustomGrenadeSounds/collide.mp3`
- 格式：MP3
- 命名：必须为`collide.mp3`
- 触发：手雷落地弹跳时播放
- 3D距离：1m（最小）- 30m（最大）

**3. 手雷爆炸音效（初版，仅覆盖手雷，闪光弹/烟雾弹等尚未加入覆盖）**
- 位置：`CustomGrenadeSounds/explode.mp3`
- 格式：MP3
- 命名：必须为`explode.mp3`
- 触发：手雷爆炸时播放
- 3D距离：2m（最小）- 60m（最大）

**4. 完整示例**
```
DuckovCustomSounds/
└── CustomGrenadeSounds/
    ├── throw.mp3           # 投掷音效
    ├── collide.mp3         # 碰撞音效
    └── explode.mp3         # 爆炸音效
```

**注意事项**
- 所有文件必须是MP3格式
- 音效会根据手雷在游戏世界中的位置进行3D播放
- 自定义音效缺失时会自动回退到原版音效