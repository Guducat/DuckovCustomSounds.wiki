# 核心功能
自定义脚步音效系统 - 替换游戏原版脚步声、跑步声和翻滚声

---

## 涉及内容：
行走脚步声 - 替换角色行走时的脚步音效(footstep_walk_light/heavy)
跑步脚步声 - 替换角色跑步时的脚步音效(footstep_run_light/heavy)
翻滚冲刺声 - 替换角色翻滚/冲刺时的音效(dash)
多规则适配音效 - 根据不同类型敌人(organic/mech/danger)播放不同音效
角色识别系统 - 支持按角色类型(玩家/Scav/Usec等)分别配置音效

涉及以下文件夹(Escape from Duckov/DuckovCustomSounds/)：
```
CustomFootStepSounds/
├── Player/                     # 玩家角色音效文件夹
│   ├── normal_player_footstep_walk_light_organic.mp3
│   ├── normal_player_footstep_run_heavy_mech.mp3
│   └── normal_player_dash.mp3
├── Scav/                       # 拾荒者音效文件夹
│   ├── normal_scav_footstep_walk_light.mp3
│   ├── normal_scav_footstep_run_heavy.mp3
│   └── normal_scav_dash.mp3
└── Usec/                       # 雇佣兵音效文件夹
    ├── normal_usec_footstep_walk_light_danger.mp3
    ├── normal_usec_footstep_run_heavy.mp3
    └── normal_usec_dash.mp3
```

## 自定义指南

**1. 脚步音效命名规则**
- 位置：`CustomFootStepSounds/{角色文件夹}/`
- 格式：MP3/WAV
- 命名：`{rank}_{voiceType}_footstep_{move}_{strength}_{material}.mp3`
- 可选：当种类敌人不存在时，会回退到通用版本(无material后缀)

**2. 音效类型说明**
- **移动类型(move)**：walk(行走) | run(跑步)
- **强度(strength)**：light(轻步) | heavy(重步)
- **敌人类型(material)**：organic(有机体) | mech(机械？) | danger(危险) | nosound(无声)
- **角色等级(rank)**：normal(普通) | elite(精英) | boss(首领)
- **声音类型(voiceType)**：player(玩家) | scav(拾荒者) | usec(雇佣兵)

**3. 翻滚冲刺音效**
- 位置：`CustomFootStepSounds/{角色文件夹}/`
- 命名：`{rank}_{voiceType}_dash_{material}.mp3` 或 `{rank}_{voiceType}_dash.mp3`
- 支持：根据类型播放不同音效，类型不存在时使用通用版本

**4. 配置选项(footstep_voice_rule.json)**
```json
{
  "Debug": {
    "Enabled": true,                    // 启用调试日志
    "Level": "Debug",                   // 日志级别
    "ValidateFileExists": true          // 路由前检查文件存在
  },
  "Fallback": {
    "UseOriginalWhenMissing": true,     // 文件缺失时使用原版音效
    "PreferredExtensions": [".mp3", ".wav"]  // 扩展名优先级
  },
  "MinCooldownSeconds": 0.3,            // 最小冷却时间(防叠加)
  "UseSimpleRules": true,               // 启用简化规则
  "SimpleRules": [                      // 简化规则配置
    {
      "Team": "player", 
      "FilePattern": "CustomFootStepSounds/Player"
    },
    {
      "NameKey": "Cname_Scav", 
      "FilePattern": "CustomFootStepSounds/Scav"
    }
  ],
  "PriorityInterruptEnabled": false,    // 优先级打断
  "BindVariantIndexPerEnemy": false     // 某一敌人只用某种变体音效
}
```

**5. 音量控制(settings.json)**
```json
{
  "enableCustomFootStepSounds": true,   // 启用自定义脚步音效
  "footstepVolumeScale": 1.0            // 音量缩放(0.0-2.0)
}
```

**6. 完整示例**
```
DuckovCustomSounds/
├── CustomFootStepSounds/
│   ├── Player/
│   │   ├── normal_player_footstep_walk_light_organic.mp3
│   │   ├── normal_player_footstep_walk_heavy.mp3
│   │   ├── normal_player_footstep_run_light_mech.mp3
│   │   ├── normal_player_footstep_run_heavy.mp3
│   │   └── normal_player_dash.mp3
│   ├── Scav/
│   │   ├── normal_scav_footstep_walk_light.mp3
│   │   ├── normal_scav_footstep_run_heavy_danger.mp3
│   │   └── normal_scav_dash_mech.mp3
│   └── footstep_voice_rule.json
└── settings.json
```

**注意事项**
- 推荐使用MP3格式，但也支持WAV格式
- 如果需要，建议加长冷却时间建议，防止音效播放不完整(默认0.3秒)
- 支持变体文件：base.mp3、base_1.mp3、base_2.mp3等随机选择
- 脚步音效具有3D空间音效，会根据距离衰减
- 当配置文件不存在时会自动生成示例配置