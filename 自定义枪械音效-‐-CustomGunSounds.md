# 核心功能
自定义背景音乐系统 - 替换游戏原版BGM为用户自定义音乐

---

## 涉及内容：
- 枪械开枪
- 枪械换弹
- 枪械换弹结束

在DuckovCustomSounds模组根目录下创建`CustomGunSounds`目录，目录中放置枪械声音：

```
DuckovCustomSounds/
└── CustomGunSounds/ 
    ├── 258.mp3          # 枪械ID，这里是mp7
    ├── 655.ogg          # 枪械ID，这里是MP5
    └── ak47.mp3         # 当无法匹配到ak47的ID时会回退到枪族通用音效，但不推荐，例如ak103也会回退到这个音效
```

### 2. 支持的音频格式

- **主要格式：** `.mp3`（推荐）
- **支持格式：** `.wav`、`.ogg`、`.oga`
- **编码建议：** 使用标准编码，避免特殊字符

### 3. 射击音效配置

**基本命名规则：**
- `{武器ID}.mp3` - 特定武器射击音效
- `{武器ID}_mute.mp3` - 消音版本射击音效
- `{soundkey}.mp3` - 基于游戏soundkey的音效，例如pistol_light_mute.mp3，被一类枪族使用
- `default.mp3` - 通用默认射击音效，如果没有则默认沿用游戏的

**查找优先级：**
1. `{武器TypeID}_mute.mp3`（消音武器时）
2. `{武器TypeID}.mp3`
3. `{soundkey}.mp3`
4. `default.mp3`

### 4. 换弹音效配置

**分段换弹音效：**
- `{武器ID}_reload_start.mp3` - 换弹开始音效
- `{武器ID}_reload_end.mp3` - 换弹结束音效，但请注意有可能会和开始音效叠加

**如果没有后缀则会查找到本文件**

- `{武器ID}_reload.mp3` - 通用换弹音效

**默认换弹音效：**
- `default_reload_start.mp3` - 默认换弹开始
- `default_reload_end.mp3` - 默认换弹结束
- `default_reload.mp3` - 默认换弹音效

**查找优先级（换弹开始）：**
1. `{武器ID}_reload_start.mp3`
2. `{武器ID}_reload.mp3`
3. `{soundkey}.mp3`
4. `default_reload_start.mp3`
5. `default_reload.mp3`
6. `default.mp3`

### 5. 如何获取武器TypeID

**方法1：查看调试日志**
- 启用Settings.json中CustomGunSounds的Debug日志级别
- 游戏中射击武器，查看日志输出
- 日志会显示类似以下文本：
```
[CustomSounds:Gun:Debug] [GunShoot] TypeID=783, soundKey=pistol_light_mute, 查找顺序: [DuckovCustomSounds\CustomGunSounds\783_mute.mp3] → [DuckovCustomSounds\CustomGunSounds\783_mute.wav] → [DuckovCustomSounds\CustomGunSounds\783_mute.ogg] → [DuckovCustomSounds\CustomGunSounds\783_mute.oga] → [DuckovCustomSounds\CustomGunSounds\783.mp3] → [DuckovCustomSounds\CustomGunSounds\783.wav] → [DuckovCustomSounds\CustomGunSounds\783.ogg] → [DuckovCustomSounds\CustomGunSounds\783.oga] → [DuckovCustomSounds\CustomGunSounds\pistol_light_mute.mp3] → [DuckovCustomSounds\CustomGunSounds\pistol_light_mute.wav] → [DuckovCustomSounds\CustomGunSounds\pistol_light_mute.ogg] → [DuckovCustomSounds\CustomGunSounds\pistol_light_mute.oga], 最终使用: DuckovCustomSounds\CustomGunSounds\783.mp3
```

### 6. 配置选项（settings.json）

```json
{
  "GunShootRateLimitEnabled": true,        // 启用射击频率限制
  "GunShootMinIntervalMs": 95,             // 全局最小射击间隔(毫秒，建议至少95，否则高射速武器会有高崩溃风险)
  "GunShootRateLimitPerType": {            // 单独给某武器设置间隔
    "258": 100
  }
}
```

### 7. 完整示例结构

```
DuckovCustomSounds/
└── CustomGunSounds/
    ├── 射击音效
    │   ├── 258.mp3
    │   ├── 258_mute.mp3
    │   ├── 655.ogg
    │   └── 655_mute.ogg
    ├── 换弹音效
    │   ├── 258_reload_start.mp3
    │   ├── 258_reload_end.mp3
    │   ├── 258_reload.mp3
    │   ├── 655_reload_start.ogg
    │   ├── 655_reload_end.ogg
    │   ├── 655_reload.ogg
    │   ├── default_reload_start.mp3
    │   ├── default_reload_end.mp3
    │   └── default_reload.mp3
    └── 其他音效
        ├── pistol_light_mute.mp3
        └── pistol_light.mp3
```

### 注意事项
1.千万不要设置太低的射击间隔，否则会出现崩溃错误！
2.枪械声替换逻辑较为复杂
  - 并非2D枪声
  - 因游戏未提供自定义接口，更改逻辑困难，功能残缺请反馈等待修复

## **理论上**支持现有的自定义物品框架，请自行测试