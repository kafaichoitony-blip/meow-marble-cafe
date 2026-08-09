# 技術架構設計文件
# Meow Marble Cafe - Technical Architecture Document
# Version: 1.0

## Godot 4.x 專案架構

### 引擎選型決策
- 引擎：Godot 4.3+
- 物理後端：Jolt Physics（替換預設 GodotPhysics，在大量彈珠碰撞時性能提升約 40%）
- 語言：GDScript（主要）+ GDExtension 預留介面（未來擴充）
- 目標平台：Android（主力）+ iOS（次要）

### 目錄結構
```
meow_marble_cafe/
├── project.godot
├── addons/
│   └── jolt_physics/
├── autoloads/
│   ├── GameManager.gd        # 全局狀態管理
│   ├── AudioManager.gd       # 音效管理（SFX Pool）
│   ├── AdManager.gd          # 廣告整合（跨平台）
│   ├── SaveManager.gd        # 存檔系統
│   ├── EventBus.gd           # 全局信號總線
│   └── EconomyManager.gd     # 金幣/體力/食材管理
├── scenes/
│   ├── main_menu/
│   ├── pachinko/             # 彈珠機場景
│   │   ├── PachinkoMachine.tscn
│   │   ├── Ball.tscn
│   │   ├── Peg.tscn
│   │   ├── Bumper.tscn
│   │   └── FoodSlot.tscn
│   ├── prep_zone/            # 整備區/合成場景
│   ├── restaurant/           # 餐廳建造場景
│   └── ui/                   # 通用UI元件
├── resources/
│   ├── balls/                # 彈珠資源定義
│   ├── foods/                # 食材資源定義
│   ├── machines/             # 機台佈局資源
│   └── staff/                # 店員資源定義
├── scripts/
│   ├── systems/
│   │   ├── FeverSystem.gd
│   │   ├── MergeSystem.gd
│   │   ├── IdleSystem.gd
│   │   └── QuestSystem.gd
│   └── utils/
│       ├── ObjectPool.gd
│       └── MathHelper.gd
└── assets/
    ├── sprites/
    ├── audio/
    └── fonts/
```

### Resource 資料定義

```gdscript
# resources/balls/BallData.gd
class_name BallData
extends Resource

@export var ball_id: String
@export var display_name: String
@export var tier: int  # 1, 2, 3
@export var coin_per_hit: int
@export var special_effect: BallEffect  # enum
@export var texture: Texture2D
@export var hit_sound: AudioStream
@export var merge_cost: Array[FoodData]  # 合成所需食材
```

```gdscript
# resources/foods/FoodData.gd
class_name FoodData
extends Resource

@export var food_id: String
@export var display_name: String
@export var tier: int
@export var texture: Texture2D
@export var drop_weight: float  # 掉落權重（彈珠機機率計算用）
```

### 彈珠機物理系統

```gdscript
# scenes/pachinko/Ball.gd
class_name Ball
extends RigidBody2D

const MAX_SPEED: float = 1200.0
const FRICTION: float = 0.2
const LINEAR_DAMP_VAL: float = 0.1

var ball_data: BallData
var hit_count: int = 0
var is_active: bool = false

func _ready() -> void:
    contact_monitor = true
    max_contacts_reported = 4
    continuous_cd = RigidBody2D.CCD_MODE_CAST_SHAPE  # 啟用 CCD

func _integrate_forces(state: PhysicsDirectBodyState2D) -> void:
    # 速度上限限制，防止物理模擬失控
    if state.linear_velocity.length() > MAX_SPEED:
        state.linear_velocity = state.linear_velocity.normalized() * MAX_SPEED

func on_hit_peg(normal: Vector2, bumper_impulse: float) -> void:
    apply_central_impulse(normal * bumper_impulse)
    hit_count += 1
    _emit_hit_effect()
    EventBus.ball_hit_peg.emit(self, ball_data.coin_per_hit)

func _emit_hit_effect() -> void:
    # 生成金幣飄字
    var popup := CoinPopup.instantiate()
    popup.value = ball_data.coin_per_hit
    get_tree().root.add_child(popup)
    popup.global_position = global_position
```

```gdscript
# scenes/pachinko/FeverSystem.gd
class_name FeverSystem
extends Node

signal fever_started(fever_type: String)
signal fever_ended
signal fever_extended(seconds: float)

@export var normal_fever_duration: float = 10.0
@export var super_fever_duration: float = 15.0
@export var fever_extension_per_combo: float = 3.0
@export var max_fever_duration: float = 30.0

var _fever_active: bool = false
var _fever_timer: float = 0.0
var _center_combo: int = 0

func _process(delta: float) -> void:
    if not _fever_active:
        return
    _fever_timer -= delta
    if _fever_timer <= 0:
        _end_fever()

func try_trigger_fever(ball_tier: int) -> void:
    if ball_tier == 3:
        _start_fever("super")
        return
    _center_combo += 1
    if _center_combo >= 3:
        _start_fever("normal")
        _center_combo = 0

func _start_fever(type: String) -> void:
    _fever_active = true
    _fever_timer = super_fever_duration if type == "super" else normal_fever_duration
    fever_started.emit(type)

func extend_fever() -> void:
    if not _fever_active:
        return
    _fever_timer = min(_fever_timer + fever_extension_per_combo, max_fever_duration)
    fever_extended.emit(fever_extension_per_combo)

func _end_fever() -> void:
    _fever_active = false
    _center_combo = 0
    fever_ended.emit()
```

### Object Pooling（彈珠復用）

```gdscript
# scripts/utils/ObjectPool.gd
class_name ObjectPool
extends Node

@export var prefab: PackedScene
@export var initial_size: int = 20

var _pool: Array[Node] = []

func _ready() -> void:
    for i in initial_size:
        _create_object()

func get_object() -> Node:
    for obj in _pool:
        if not obj.is_active:
            obj.is_active = true
            obj.show()
            return obj
    return _create_object()  # 超出預設數量時動態創建

func return_object(obj: Node) -> void:
    obj.is_active = false
    obj.hide()
    obj.linear_velocity = Vector2.ZERO

func _create_object() -> Node:
    var obj: Node = prefab.instantiate()
    add_child(obj)
    obj.hide()
    _pool.append(obj)
    return obj
```

### 存檔系統

```gdscript
# autoloads/SaveManager.gd
# 使用 ConfigFile（輕量，適合行動端）

const SAVE_PATH: String = "user://save_data.cfg"

var player_data: Dictionary = {
    "level": 1,
    "total_coins": 0,
    "ball_inventory": {},
    "food_inventory": {},
    "restaurant_level": 1,
    "staff_unlocked": ["meow_chef"],
    "last_save_time": 0,
}

func save() -> void:
    var config := ConfigFile.new()
    for key in player_data.keys():
        config.set_value("player", key, player_data[key])
    config.save(SAVE_PATH)

func load_save() -> void:
    var config := ConfigFile.new()
    if config.load(SAVE_PATH) != OK:
        return  # 新存檔，使用預設值
    for key in player_data.keys():
        player_data[key] = config.get_value("player", key, player_data[key])
    _calculate_offline_earnings()

func _calculate_offline_earnings() -> void:
    var time_diff: int = Time.get_unix_time_from_system() - player_data.last_save_time
    var offline_minutes: float = time_diff / 60.0
    var max_offline_hours: float = 8.0  # 最多累積8小時離線收益
    offline_minutes = min(offline_minutes, max_offline_hours * 60.0)
    var idle_rate: float = EconomyManager.get_idle_rate()
    var offline_earnings: int = int(offline_minutes * idle_rate)
    player_data.total_coins += offline_earnings
    EventBus.offline_earnings_ready.emit(offline_earnings)
```

### 廣告整合架構

```gdscript
# autoloads/AdManager.gd
# 使用 AdMob GDExtension（Android/iOS 均支援 Godot 4）

signal ad_rewarded(reward_type: String, reward_amount: int)
signal ad_failed(error_message: String)

enum AdType {
    OFFLINE_DOUBLE,     # 離線收益翻倍
    STAMINA_REFILL,     # 體力補充 50
    FEVER_TRIGGER,      # 直接觸發 Fever
    VIPBUFF_COINS,      # 3分鐘金幣 ×1.5
    DELIVERY_CAT,       # 貓咪外送員禮包
}

func show_rewarded_ad(ad_type: AdType) -> void:
    # 根據平台呼叫對應廣告SDK
    if OS.get_name() == "Android":
        _show_android_rewarded(ad_type)
    elif OS.get_name() == "iOS":
        _show_ios_rewarded(ad_type)
    else:
        # 編輯器模式：模擬廣告完成
        await get_tree().create_timer(1.0).timeout
        _on_rewarded_complete(ad_type)

func _on_rewarded_complete(ad_type: AdType) -> void:
    match ad_type:
        AdType.OFFLINE_DOUBLE:
            ad_rewarded.emit("coins", EconomyManager.pending_offline * 2)
        AdType.STAMINA_REFILL:
            ad_rewarded.emit("stamina", 50)
        AdType.FEVER_TRIGGER:
            ad_rewarded.emit("fever", 1)
        AdType.VIPBUFF_COINS:
            ad_rewarded.emit("vip_buff", 180)  # 秒數
        AdType.DELIVERY_CAT:
            ad_rewarded.emit("food_pack", randi() % 3 + 1)  # 隨機1-3種稀有食材
```

### 效能優化策略

1. **VisibleOnScreenNotifier2D**：機台中所有裝飾性 Sprite 離開螢幕後暫停動畫
2. **Object Pooling**：彈珠、特效、金幣飄字全部使用對象池
3. **SubViewport**：彈珠機台使用獨立 SubViewport 渲染，避免影響 UI 層幀率
4. **LOD 材質**：低效能設備自動切換簡化 Shader
5. **限制模擬彈珠數**：同時在機台內的彈珠上限為 15 顆，超出則以「幽靈態」延遲生成

### 目標效能指標

| 設備等級 | 最低要求 | 目標幀率 |
|---------|---------|---------|
| 低端 Android | Android 8.0, RAM 2GB | 30 FPS 穩定 |
| 中端 Android | Android 10.0, RAM 4GB | 60 FPS 穩定 |
| iPhone | iPhone X 以上 | 60 FPS 穩定 |
