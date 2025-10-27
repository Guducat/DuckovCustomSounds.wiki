# 核心功能
自定义物品使用音效系统 - 替换游戏原版消耗品使用音效为自定义音效

---

## 涉及内容：
食物饮料音效 - 替换食物饮料使用时的音效(CustomItemSounds/food/)
药品使用音效 - 替换药品使用时的音效(CustomItemSounds/meds/)
注射器音效 - 替换注射器使用时的音效(CustomItemSounds/syringe/)
变体随机播放 - 支持同一物品多种音效变体随机播放
3D空间音效 - 支持基于玩家位置的3D音效播放

涉及以下文件夹(Escape from Duckov/DuckovCustomSounds/)：
```
CustomItemSounds/
├── food/                     # 食物饮料音效
│   ├── 84.mp3               # 特定物品(TypeID=84) **仅为演示，实际上ID不对应**
│   ├── 84_1.mp3             # 变体音效1
│   ├── 84_2.mp3             # 变体音效2
│   └── default.mp3          # 默认食物音效
├── meds/                     # 药品音效
│   ├── 20.mp3               # 假设的特定药品(TypeID=20) **仅为演示，实际上ID不对应**
│   ├── 20_1.mp3             # 变体音效
│   └── default.mp3          # 默认药品音效
└── syringe/                  # 注射器音效
    ├── 15.mp3               # 假设的特定注射器(TypeID=15) **仅为演示，实际上ID不对应**
    └── default.mp3          # 默认注射器音效
```

## 自定义指南

**1. 食物饮料音效**
- 位置：`CustomItemSounds/food/`
- 格式：MP3、WAV、OGG、OGA
- 命名：`{TypeID}.mp3` 或 `{TypeID}_1.mp3`、`{TypeID}_2.mp3`（变体）
- 默认：`default.mp3`（当找不到特定TypeID时使用）
- 触发：使用食物或饮料时播放

**2. 药品音效**
- 位置：`CustomItemSounds/meds/`
- 格式：MP3、WAV、OGG、OGA
- 命名：`{TypeID}.mp3` 或 `{TypeID}_1.mp3`、`{TypeID}_2.mp3`（变体）
- 默认：`default.mp3`
- 触发：使用药品时播放

**3. 注射器音效**
- 位置：`CustomItemSounds/syringe/`
- 格式：MP3、WAV、OGG、OGA
- 命名：`{TypeID}.mp3` 或 `{TypeID}_1.mp3`、`{TypeID}_2.mp3`（变体）
- 默认：`default.mp3`
- 触发：使用注射器时播放

**4. 变体随机播放**
- 为同一物品提供多种音效：`{TypeID}_1.mp3`、`{TypeID}_2.mp3`...
- 系统会在所有变体中随机选择一个播放
- 避免单一音效的重复感

**5. 兼容性结构**
- 支持扁平结构：直接在`CustomItemSounds/`下放置`{TypeID}.mp3`
- 优先级：分类目录 > 扁平结构 > 默认音效
- 仍建议在分类目录下加入音效，减少轮询的性能损耗

**6. 配置选项(ModConfig)**
```json
{
  "enabled": true,              // 启用CustomItemSounds
  "volume": 1.0,               // 音量倍率(0~2)
  "enable_food": true,         // 启用食物/饮料声音
  "enable_meds": true,         // 启用药品声音
  "enable_syringe": true       // 启用注射器声音
}
```

**7. 完整示例**
```
DuckovCustomSounds/
└── CustomItemSounds/
    ├── food/
    │   ├── 84.mp3            # 吃鸭蛋音效
    │   ├── 84_1.mp3          # 吃鸭蛋音效变体1
    │   ├── 84_2.mp3          # 吃鸭蛋音效变体2
    │   ├── 85.mp3            # 其他（可能的）食物
    │   └── default.mp3       # 默认食物音效
    ├── meds/
    │   ├── 20.mp3            # （可能的）药物音效
    │   ├── 20_1.mp3          # （可能的）药物音效变体
    │   └── default.mp3       # 默认药品音效
    └── syringe/
        ├── 15.mp3            # （可能的）注射器音效
        └── default.mp3       # 默认注射器音效
```

**注意事项**
- 支持多种音频格式：MP3、WAV、OGG、OGA
- 音效会根据玩家位置进行3D播放
- 变体音效文件命名格式：`{TypeID}_{数字}.mp3`，一定需要按照顺序
- 可通过ModConfig进行细分的分类开关控制