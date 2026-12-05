# He Chase Then — Memória Geral do Projeto

## Visão Geral do Jogo
- **Conceito final planejado**: Jogo de terror **multiplayer assimétrico estilo Dead by Daylight** (um jogador controla o animatrônico **Ennard** e persegue os outros jogadores **Sobreviventes / Dante**).
- **Engine atual**: **Godot 4.3+ (Forward+)** na pasta `godot/` (migramos do protótipo inicial em HTML/Three.js em `web/`).

---

## Estrutura do Projeto Godot (`godot/`)

### Cenas Principais
- `godot/scenes/main_menu.tscn` + `godot/scripts/main_menu.gd`:
  - **Intro cinemática**: Ao abrir, a câmera faz close no Ennard (`Ennard` em `(0, 1.19, -45)`) com **DOF blur** no fundo (`CameraAttributesPractical`), tocando `wake_up` (`Ennard_Levantar_v3` em velocidade padrão `1.0x`). Ao terminar, transiciona para `idle` em loop e os botões aparecem fluidamente.
  - **Visual**: Título `HE CHASE THEN` (`RubikWetPaint-Regular.ttf`) no topo esquerdo com linha inferior, marcador lateral `▌` carmesim + faixa degradê ao passar o mouse.
  - **Menu de Configurações**: Sub-telas `Settings`, `Video Settings`, `Audio Settings`, `Input Settings` com seletores `< Valor >`, sliders e barra inferior (`◇ Back`, `◇ Defaults`, `◇ Set Ultra Insane`).
  - **Apagão periódico**: Luzes do palco piscam e apagam mantendo os olhos vermelhos do Ennard acesos e faíscas (`GPUParticles3D`), sem esconder a UI do menu.

- `godot/scenes/game.tscn` + `godot/scripts/game.gd`:
  - Carrega `map.glb` gerando colisões `trimesh` com **`backface_collision = true`** (evita noclip em paredes simples) e rebaixa `Asfalto` em `-0.03` no eixo Y (evita Z-fighting com `Piso_Salao`, `Piso_Arcade`, `Calcada`, `Piso_Festa`).
  - Carrega luzes de `assets/lights.json` (quantidade controlada por `GameSettings.max_map_lights`: 15, 30, 50 ou 75) com iluminação escura/atmosférica.
  - Baka `NavigationRegion3D` em runtime para a IA.
  - Dois modos selecionáveis no Menu:
    1. **Play as Survivor** (`Player` + `EnnardAI`)
    2. **Play as Ennard** (`EnnardPlayer` + 3 bots `SurvivorAI`)

### Scripts de Gameplay
- `godot/scripts/game_settings.gd` (Autoload):
  - Salva em `user://settings.cfg`.
  - **Presets**: Low, Medium, High, Ultra (`SSAO`, `Glow/Bloom ACES`, `4x MSAA`, `Soft Shadows High`, `4096` shadow atlas, 75 luzes; *Volumetric Fog* desativado para evitar cubos/froxels na lanterna).
- `godot/scripts/player.gd` (Sobrevivente Dante):
  - Usa `dante.glb` (`scale = 0.36`, `Bip01 Head` e `Bip01 Pelvis`).
  - **Controles livres estilo Roblox (sem Shift-Lock)**: mouse orbita livremente (`_cam_yaw`, `_pitch`) e `WASD` gira o personagem na direção do movimento.
  - **3 golpes antes do Jumpscare**: cada golpe aumenta a vinheta de sangue (`blood_vignette.gdshader`). Se tomado correndo -> toca `Dante_Extra` (`3.2x`, com transferência de `Bip01 Pelvis` no final para não dar TP); se andando/parado -> toca `Dante_Hit` (`2.2x`). No 4º golpe -> Jumpscare.
- `godot/scripts/ennard_ai.gd` (IA do Ennard):
  - Patrulha (`walk`), persegue (`run` a `8.4`), ataca (`attack` completo), agacha em portas baixas (`crouch_walk` detectando batentes até `3.45m` com `crouch_speed = 3.6`), e no 4º golpe dispara `jumpscare.glb` (câmera em 1ª pessoa do Blender).
  - **Jumpscare em 3 fases**: `0–1.35s` tela limpa -> `1.35s` (impale) espirro de sangue (`blood_a = 1.0`) -> `3.65s+` (engolida) tela fecha para preto total (`BlackSwallow`).
- `godot/scripts/ennard_player.gd` (Ennard jogável):
  - Usa `ennard.glb` com controles livres estilo Roblox (`V` alterna 3ª pessoa e 1ª pessoa com `Head_jnt` em escala `0.001`).
  - **Ataque**: cooldown `2.5s` se acertar, `5.0s` + lentidão se errar; `Head_jnt` seguido pela câmera e `R_Hip_jnt` transferido no fim para não dar TP.
  - **Portas baixas**: trava controles e alinha reto na porta tocando `crouch_walk` inteira até sair do outro lado.
  - **Finalização**: no 4º golpe em um bot, toca o jumpscare completo (`~5s`) no rig real do Dante.
- `godot/scripts/survivor_ai.gd` (Bots Sobreviventes):
  - Usam `dante.glb` com lanterna, patrulham e fogem (`NavigationAgent3D`) quando o Ennard se aproxima, reagindo com `Dante_Extra` ou `Dante_Hit`.

---

## Exportação de Assets do Blender (`tools/`)
- `tools/export_ennard_all.py`: exporta `godot/assets/ennard.glb` juntando `idle`, `attack_v2` (`attack`) e `jumpscare` de `TestJumpscare.blend`, com `walk`, `run`, `duck_door_v4` (`crouch_walk`) e `Ennard_Levantar_v3` (`wake_up`) puxados de `C:\Users\user\Documents\Ennard\`.
- `tools/export_jumpscare.py`: faz bake da `FP_Camera` + `RIG_Ennard` de `TestJumpscare.blend` e junta os 431 canais em uma única animação `jumpscare` em `godot/assets/jumpscare.glb`.
- `tools/export_dante.py`: exporta `Bip01` + `s_danteDark_ingame` de `Survivor_anims.blend` com `Dante_Idle`, `Dante_Walk`, `Dante_Run`, `Dante_Extra` e `Dante_Hit` para `godot/assets/dante.glb`.

---

## Ferramenta Auxiliar Python (`fake_coder/`)
App independente para simular digitação de código direto na Godot/IDE (`run_fake_coder.bat`):
- `fake_coder/app.py`: janela principal com caixa para colar código, **ATIVAR (5s)**, **PAUSAR (F4)**, **PARAR (ESC)**, modo **Manual** (bloqueia teclas reais e digita o código certo) e **Auto** (velocidade humana média, pausas e erros corrigidos com Backspace), bloqueio opcional de cliques fora do app, e **Copiar Prompt IA + Histórico (`history.json`) + Diff (`diff_planner.py`)** para corrigir apenas as linhas alteradas.
- `fake_coder/sound_engine.py`: fatia `sounds/concatenated_audio.wav` usando `sounds/config.json` em 82 clipes `.wav` em `sounds/clips/`.
- `fake_coder/win_input.py`: hooks globais 64-bit (`WH_KEYBOARD_LL`, `WH_MOUSE_LL`) e injeção `SendInput`.

---

## Códigos Completos do Projeto

### godot/project.godot
`ini
; Engine configuration file.
; It's best edited using the editor UI and not directly,
; since the parameters that go here are not all obvious.
;
; Format:
;   [section] ; section goes between []
;   param=value ; assign values to parameters

config_version=5

[animation]

compatibility/default_parent_skeleton_in_mesh_instance_3d=true

[application]

config/name="He Chase Then"
config/description="He Chase Then"
run/main_scene="res://scenes/main_menu.tscn"
config/features=PackedStringArray("4.7", "Forward Plus")

[autoload]

GameSettings="*res://scripts/game_settings.gd"

[display]

window/size/viewport_width=1280
window/size/viewport_height=720
window/stretch/mode="canvas_items"
window/stretch/aspect="expand"

[input]

move_forward={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":87,"key_label":0,"unicode":119,"location":0,"echo":false,"script":null)
, Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194320,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)
]
}
move_backward={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":83,"key_label":0,"unicode":115,"location":0,"echo":false,"script":null)
, Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194322,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)
]
}
move_left={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":65,"key_label":0,"unicode":97,"location":0,"echo":false,"script":null)
, Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194319,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)
]
}
move_right={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":68,"key_label":0,"unicode":100,"location":0,"echo":false,"script":null)
, Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194321,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)
]
}
sprint={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194325,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)
]
}
jump={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":32,"key_label":0,"unicode":32,"location":0,"echo":false,"script":null)
]
}
flashlight={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":70,"key_label":0,"unicode":102,"location":0,"echo":false,"script":null)
]
}
pause={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":4194305,"key_label":0,"unicode":0,"location":0,"echo":false,"script":null)
]
}

[rendering]

lights_and_shadows/positional_shadow/soft_shadow_filter_quality=3
anti_aliasing/quality/msaa_3d=2
`

### godot/scripts/game_settings.gd
`gdscript
extends Node

signal settings_changed

const SAVE_PATH := "user://settings.cfg"

# Display / Video
var window_mode: int = 0          # 0: Windowed, 1: Borderless, 2: Fullscreen
var resolution_index: int = 0     # 0: 1280x720, 1: 1600x900, 2: 1920x1080
var vsync: bool = true
var max_fps: int = 0              # 0: Unlimited, 60, 120, 144
var fov: float = 75.0

# Graphics (Ultra Insane support)
var quality_preset: int = 2       # 0: Low, 1: Medium, 2: High, 3: Ultra
var render_scale: float = 1.0     # 0.5 .. 1.0
var brightness: float = 1.1       # 0.5 .. 2.2 (Gamma / Exposure)
var shadow_quality: int = 2       # 0: Off, 1: Low, 2: High, 3: Ultra
var msaa_level: int = 1           # 0: Off, 1: 2x, 2: 4x
var effects_quality: int = 2      # 0: Off, 1: Medium, 2: High, 3: Ultra (SSAO + SSIL + SSR)
var post_processing: int = 2      # 0: Off, 1: Medium, 2: High, 3: Ultra (Volumetric Fog + Glow + ACES)
var glow_enabled: bool = true
var fog_enabled: bool = true
var max_map_lights: int = 50      # 15, 30, 50, 75

# Audio
var master_volume: float = 1.0
var sfx_volume: float = 1.0
var ambient_volume: float = 1.0

# Controls
var mouse_sensitivity: float = 1.0
var invert_y: bool = false

# Role (not saved)
var play_as_ennard: bool = false

const RESOLUTIONS := [
	Vector2i(1280, 720),
	Vector2i(1600, 900),
	Vector2i(1920, 1080),
]

func _ready() -> void:
	load_settings()
	apply_all()

func load_settings() -> void:
	var cfg := ConfigFile.new()
	if cfg.load(SAVE_PATH) != OK:
		return
	window_mode = int(cfg.get_value("display", "window_mode", window_mode))
	resolution_index = int(cfg.get_value("display", "resolution_index", resolution_index))
	vsync = bool(cfg.get_value("display", "vsync", vsync))
	max_fps = int(cfg.get_value("display", "max_fps", max_fps))
	fov = float(cfg.get_value("display", "fov", fov))

	quality_preset = int(cfg.get_value("graphics", "quality_preset", quality_preset))
	render_scale = float(cfg.get_value("graphics", "render_scale", render_scale))
	brightness = float(cfg.get_value("graphics", "brightness", brightness))
	shadow_quality = int(cfg.get_value("graphics", "shadow_quality", shadow_quality))
	msaa_level = int(cfg.get_value("graphics", "msaa_level", msaa_level))
	effects_quality = int(cfg.get_value("graphics", "effects_quality", effects_quality))
	post_processing = int(cfg.get_value("graphics", "post_processing", post_processing))
	glow_enabled = bool(cfg.get_value("graphics", "glow_enabled", glow_enabled))
	fog_enabled = bool(cfg.get_value("graphics", "fog_enabled", fog_enabled))
	max_map_lights = int(cfg.get_value("graphics", "max_map_lights", max_map_lights))

	master_volume = float(cfg.get_value("audio", "master_volume", master_volume))
	sfx_volume = float(cfg.get_value("audio", "sfx_volume", sfx_volume))
	ambient_volume = float(cfg.get_value("audio", "ambient_volume", ambient_volume))

	mouse_sensitivity = float(cfg.get_value("controls", "mouse_sensitivity", mouse_sensitivity))
	invert_y = bool(cfg.get_value("controls", "invert_y", invert_y))

func save_settings() -> void:
	var cfg := ConfigFile.new()
	cfg.set_value("display", "window_mode", window_mode)
	cfg.set_value("display", "resolution_index", resolution_index)
	cfg.set_value("display", "vsync", vsync)
	cfg.set_value("display", "max_fps", max_fps)
	cfg.set_value("display", "fov", fov)

	cfg.set_value("graphics", "quality_preset", quality_preset)
	cfg.set_value("graphics", "render_scale", render_scale)
	cfg.set_value("graphics", "brightness", brightness)
	cfg.set_value("graphics", "shadow_quality", shadow_quality)
	cfg.set_value("graphics", "msaa_level", msaa_level)
	cfg.set_value("graphics", "effects_quality", effects_quality)
	cfg.set_value("graphics", "post_processing", post_processing)
	cfg.set_value("graphics", "glow_enabled", glow_enabled)
	cfg.set_value("graphics", "fog_enabled", fog_enabled)
	cfg.set_value("graphics", "max_map_lights", max_map_lights)

	cfg.set_value("audio", "master_volume", master_volume)
	cfg.set_value("audio", "sfx_volume", sfx_volume)
	cfg.set_value("audio", "ambient_volume", ambient_volume)

	cfg.set_value("controls", "mouse_sensitivity", mouse_sensitivity)
	cfg.set_value("controls", "invert_y", invert_y)
	cfg.save(SAVE_PATH)

func reset_defaults() -> void:
	window_mode = 0
	resolution_index = 0
	vsync = true
	max_fps = 0
	fov = 75.0
	brightness = 1.1
	master_volume = 1.0
	sfx_volume = 1.0
	ambient_volume = 1.0
	mouse_sensitivity = 1.0
	invert_y = false
	apply_preset(2)

func apply_preset(preset: int) -> void:
	quality_preset = clampi(preset, 0, 3)
	match quality_preset:
		0: # Low
			render_scale = 0.70
			shadow_quality = 0
			msaa_level = 0
			effects_quality = 0
			post_processing = 0
			glow_enabled = false
			fog_enabled = false
			max_map_lights = 15
		1: # Medium
			render_scale = 0.85
			shadow_quality = 1
			msaa_level = 0
			effects_quality = 1
			post_processing = 1
			glow_enabled = true
			fog_enabled = true
			max_map_lights = 30
		2: # High
			render_scale = 1.0
			shadow_quality = 2
			msaa_level = 1
			effects_quality = 2
			post_processing = 2
			glow_enabled = true
			fog_enabled = true
			max_map_lights = 50
		3: # Ultra (Insane)
			render_scale = 1.0
			shadow_quality = 3
			msaa_level = 1
			effects_quality = 3
			post_processing = 3
			glow_enabled = true
			fog_enabled = true
			max_map_lights = 56
	apply_all()
	save_settings()

func apply_all() -> void:
	apply_display()
	apply_graphics()
	apply_audio()
	emit_signal("settings_changed")

func apply_display() -> void:
	match window_mode:
		0:
			DisplayServer.window_set_mode(DisplayServer.WINDOW_MODE_WINDOWED)
			DisplayServer.window_set_flag(DisplayServer.WINDOW_FLAG_BORDERLESS, false)
			var res: Vector2i = RESOLUTIONS[clampi(resolution_index, 0, RESOLUTIONS.size() - 1)]
			DisplayServer.window_set_size(res)
		1:
			DisplayServer.window_set_mode(DisplayServer.WINDOW_MODE_WINDOWED)
			DisplayServer.window_set_flag(DisplayServer.WINDOW_FLAG_BORDERLESS, true)
		2:
			DisplayServer.window_set_mode(DisplayServer.WINDOW_MODE_EXCLUSIVE_FULLSCREEN)

	DisplayServer.window_set_vsync_mode(
		DisplayServer.VSYNC_ENABLED if vsync else DisplayServer.VSYNC_DISABLED
	)
	Engine.max_fps = max_fps

func apply_graphics() -> void:
	var vp := get_viewport()
	if vp:
		vp.scaling_3d_scale = clampf(render_scale, 0.5, 1.0)
		match msaa_level:
			0: vp.msaa_3d = Viewport.MSAA_DISABLED
			1: vp.msaa_3d = Viewport.MSAA_2X
			_: vp.msaa_3d = Viewport.MSAA_4X
		if shadow_quality >= 3:
			vp.positional_shadow_atlas_size = 4096
		elif shadow_quality == 2:
			vp.positional_shadow_atlas_size = 4096
		else:
			vp.positional_shadow_atlas_size = 2048

	var shadow_q := RenderingServer.SHADOW_QUALITY_HARD
	match shadow_quality:
		1: shadow_q = RenderingServer.SHADOW_QUALITY_SOFT_LOW
		2: shadow_q = RenderingServer.SHADOW_QUALITY_SOFT_MEDIUM
		3: shadow_q = RenderingServer.SHADOW_QUALITY_SOFT_MEDIUM
	RenderingServer.positional_soft_shadow_filter_set_quality(shadow_q)
	RenderingServer.directional_soft_shadow_filter_set_quality(shadow_q)

func apply_audio() -> void:
	var lin := clampf(master_volume, 0.0001, 1.0)
	AudioServer.set_bus_volume_db(0, linear_to_db(lin))

func apply_to_environment(env: Environment) -> void:
	if not env:
		return
	env.tonemap_mode = Environment.TONE_MAPPER_ACES
	env.tonemap_exposure = clampf(brightness, 0.4, 2.2)

	# Post-processing: Glow + Exponential Fog (sem Volumetric Fog para evitar cubos na lanterna)
	env.glow_enabled = glow_enabled and post_processing > 0
	if env.glow_enabled:
		env.glow_intensity = 0.55 if post_processing >= 3 else 0.38
		env.glow_bloom = 0.12 if post_processing >= 3 else 0.08
		env.glow_hdr_threshold = 1.0

	env.fog_enabled = fog_enabled
	env.volumetric_fog_enabled = false

	# Effects: SSAO limpo (sem SSIL/SSR ruidoso no escuro)
	env.ssao_enabled = effects_quality >= 1
	if env.ssao_enabled:
		env.ssao_radius = 1.3
		env.ssao_intensity = 2.4 if effects_quality >= 3 else (1.7 if effects_quality == 2 else 1.1)

	env.ssil_enabled = false
	env.ssr_enabled = false
`

### godot/scripts/main_menu.gd
`gdscript
extends Node3D

@onready var menu_camera: Camera3D = $MenuCamera
@onready var map_instance: Node3D = $StageMap
@onready var ennard_instance: Node3D = $Ennard
@onready var key_light: SpotLight3D = $StageLights/KeyLight
@onready var rim_light: SpotLight3D = $StageLights/RimLight
@onready var fill_light: SpotLight3D = $StageLights/FillLight
@onready var top_light: SpotLight3D = $StageLights/TopLight
@onready var sparks: GPUParticles3D = $Sparks
@onready var world_env: WorldEnvironment = $WorldEnvironment

@onready var ui_root: Control = $UI/Root
@onready var header_title: Label = $UI/Root/Header/Title
@onready var highlight_bar: TextureRect = $UI/Root/HighlightBar
@onready var hover_diamond: Label = $UI/Root/HighlightBar/Diamond

@onready var page_main: VBoxContainer = $UI/Root/Pages/MainPage
@onready var page_settings: VBoxContainer = $UI/Root/Pages/SettingsPage
@onready var page_video: VBoxContainer = $UI/Root/Pages/VideoPage
@onready var page_audio: VBoxContainer = $UI/Root/Pages/AudioPage
@onready var page_input: VBoxContainer = $UI/Root/Pages/InputPage
@onready var page_credits: VBoxContainer = $UI/Root/Pages/CreditsPage
@onready var bottom_bar: HBoxContainer = $UI/Root/BottomBar
@onready var btn_back: Button = $UI/Root/BottomBar/BackBtn
@onready var btn_defaults: Button = $UI/Root/BottomBar/DefaultsBtn
@onready var btn_ultra: Button = $UI/Root/BottomBar/UltraBtn
@onready var fade_rect: ColorRect = $UI/FadeOverlay

# Video labels/sliders
@onready var gamma_slider: HSlider = $UI/Root/Pages/VideoPage/GammaRow/Slider
@onready var gamma_val: Label = $UI/Root/Pages/VideoPage/GammaRow/Val
@onready var res_val: Label = $UI/Root/Pages/VideoPage/ResRow/Val
@onready var win_val: Label = $UI/Root/Pages/VideoPage/WinRow/Val
@onready var vsync_val: Label = $UI/Root/Pages/VideoPage/VsyncRow/Val
@onready var preset_val: Label = $UI/Root/Pages/VideoPage/PresetRow/Val
@onready var scale_slider: HSlider = $UI/Root/Pages/VideoPage/ScaleRow/Slider
@onready var scale_val: Label = $UI/Root/Pages/VideoPage/ScaleRow/Val
@onready var msaa_val: Label = $UI/Root/Pages/VideoPage/MsaaRow/Val
@onready var fx_val: Label = $UI/Root/Pages/VideoPage/FxRow/Val
@onready var post_val: Label = $UI/Root/Pages/VideoPage/PostRow/Val
@onready var shadow_val: Label = $UI/Root/Pages/VideoPage/ShadowRow/Val
@onready var lights_val: Label = $UI/Root/Pages/VideoPage/LightsRow/Val
@onready var fps_val: Label = $UI/Root/Pages/VideoPage/FpsRow/Val

# Audio sliders
@onready var master_slider: HSlider = $UI/Root/Pages/AudioPage/MasterRow/Slider
@onready var master_val: Label = $UI/Root/Pages/AudioPage/MasterRow/Val
@onready var sfx_slider: HSlider = $UI/Root/Pages/AudioPage/SfxRow/Slider
@onready var sfx_val: Label = $UI/Root/Pages/AudioPage/SfxRow/Val
@onready var amb_slider: HSlider = $UI/Root/Pages/AudioPage/AmbRow/Slider
@onready var amb_val: Label = $UI/Root/Pages/AudioPage/AmbRow/Val

# Input controls
@onready var sens_slider: HSlider = $UI/Root/Pages/InputPage/SensRow/Slider
@onready var sens_val: Label = $UI/Root/Pages/InputPage/SensRow/Val
@onready var invert_val: Label = $UI/Root/Pages/InputPage/InvertRow/Val

const CAM_INTRO_POS := Vector3(0.52, 2.72, -41.8)
const CAM_INTRO_LOOK := Vector3(0.0, 2.62, -45.0)
const CAM_MENU_POS := Vector3(0.0, 2.45, -36.8)
const CAM_MENU_LOOK := Vector3(-1.55, 2.68, -45.0)

const KEY_BASE := 210.0
const RIM_BASE := 160.0
const FILL_BASE := 26.0
const TOP_BASE := 20.0

var _time: float = 0.0
var _intro_done: bool = false
var _intro_progress: float = 0.0
var _anim_player: AnimationPlayer = null
var _scare_active: bool = false
var _scare_start: float = 0.0
var _next_scare: float = 12.0
var _eye_materials: Array[StandardMaterial3D] = []
var _hover_player: AudioStreamPlayer
var _click_player: AudioStreamPlayer
var _current_page: String = "main"
var _syncing_ui: bool = false

func _ready() -> void:
	Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE)
	_fix_floor_overlap(map_instance)
	_setup_ui_audio()
	_setup_highlight_events()
	_setup_ennard_intro()
	_sync_all_settings_ui()
	_show_page("main")

	GameSettings.settings_changed.connect(_apply_env_settings)
	_apply_env_settings()

	# UI começa invisível durante a animação WakeUp e entra fluida ao terminar
	ui_root.modulate.a = 0.0
	highlight_bar.modulate.a = 0.0
	if fade_rect:
		fade_rect.color = Color(0, 0, 0, 1)
		var tw := create_tween()
		tw.tween_property(fade_rect, "color:a", 0.0, 0.8).set_trans(Tween.TRANS_SINE)

func _fix_floor_overlap(node: Node) -> void:
	if not node:
		return
	if node is MeshInstance3D and "asfalto" in node.name.to_lower():
		(node as MeshInstance3D).position.y -= 0.03
	for c in node.get_children():
		_fix_floor_overlap(c)

func _setup_ui_audio() -> void:
	_hover_player = AudioStreamPlayer.new()
	_hover_player.stream = _make_tone_wav(460.0, 0.038, 0.12)
	add_child(_hover_player)

	_click_player = AudioStreamPlayer.new()
	_click_player.stream = _make_tone_wav(150.0, 0.08, 0.22)
	add_child(_click_player)

func _make_tone_wav(freq: float, duration: float, amp: float) -> AudioStreamWAV:
	var sample_rate := 22050
	var count := int(sample_rate * duration)
	var data := PackedByteArray()
	data.resize(count * 2)
	for i in range(count):
		var t := float(i) / float(sample_rate)
		var env := pow(1.0 - float(i) / float(count), 2.2)
		var s := sin(TAU * freq * t) * amp * env
		var val := clampi(int(s * 32767.0), -32768, 32767)
		data[i * 2] = val & 0xFF
		data[i * 2 + 1] = (val >> 8) & 0xFF
	var wav := AudioStreamWAV.new()
	wav.format = AudioStreamWAV.FORMAT_16_BITS
	wav.mix_rate = sample_rate
	wav.data = data
	return wav

func _play_hover_sfx() -> void:
	if _hover_player and _intro_done:
		_hover_player.volume_db = linear_to_db(maxf(0.0001, GameSettings.sfx_volume))
		_hover_player.pitch_scale = randf_range(0.95, 1.05)
		_hover_player.play()

func _play_click_sfx() -> void:
	if _click_player:
		_click_player.volume_db = linear_to_db(maxf(0.0001, GameSettings.sfx_volume))
		_click_player.play()

func _setup_highlight_events() -> void:
	var pages := [page_main, page_settings]
	for p in pages:
		for c in p.get_children():
			if c is Button:
				var btn := c as Button
				btn.mouse_entered.connect(_on_nav_hover.bind(btn, true))
				btn.mouse_exited.connect(_on_nav_hover.bind(btn, false))
				btn.focus_entered.connect(_on_nav_hover.bind(btn, true))
				btn.pressed.connect(_play_click_sfx)

func _on_nav_hover(btn: Button, hovered: bool) -> void:
	if not _intro_done:
		return
	if hovered:
		_play_hover_sfx()
		btn.add_theme_color_override("font_color", Color(1.0, 1.0, 1.0, 1.0))
		var tw := create_tween().set_parallel(true).set_trans(Tween.TRANS_CUBIC).set_ease(Tween.EASE_OUT)
		tw.tween_property(highlight_bar, "global_position:y", btn.global_position.y - 2.0, 0.12)
		tw.tween_property(highlight_bar, "size:y", btn.size.y + 4.0, 0.12)
		tw.tween_property(highlight_bar, "modulate:a", 1.0, 0.12)
	else:
		btn.add_theme_color_override("font_color", Color(0.68, 0.67, 0.62, 1.0))

func _setup_ennard_intro() -> void:
	if not ennard_instance:
		_reveal_menu_ui()
		return
	_collect_eye_materials(ennard_instance)
	_anim_player = _find_animation_player(ennard_instance)
	if _anim_player:
		var wake_name := ""
		var idle_name := ""
		for a in _anim_player.get_animation_list():
			var anim := _anim_player.get_animation(a)
			var low := a.to_lower()
			if "wake" in low:
				wake_name = a
				if anim:
					anim.loop_mode = Animation.LOOP_NONE
			elif "idle" in low:
				idle_name = a
				if anim:
					anim.loop_mode = Animation.LOOP_LINEAR
		if wake_name != "":
			# WakeUp.blend foi animado a 30fps (150 frames = 5s), exportado em 60fps -> 0.5x = velocidade real
			_anim_player.speed_scale = 0.5
			_anim_player.play(wake_name)
			_anim_player.animation_finished.connect(_on_wake_finished.bind(idle_name), CONNECT_ONE_SHOT)
			return
		elif idle_name != "":
			_anim_player.speed_scale = 0.9
			_anim_player.play(idle_name)
	_reveal_menu_ui()

func _on_wake_finished(_anim_name: String, idle_name: String) -> void:
	if _anim_player and idle_name != "":
		_anim_player.speed_scale = 0.9
		_anim_player.play(idle_name, 0.4)
	_reveal_menu_ui()

func _reveal_menu_ui() -> void:
	if _intro_done:
		return
	_intro_done = true
	var tw := create_tween().set_trans(Tween.TRANS_CUBIC).set_ease(Tween.EASE_OUT)
	tw.tween_property(ui_root, "modulate:a", 1.0, 0.85)
	# Transição suave da câmera do close para a posição lateral do menu
	var cam_tw := create_tween().set_trans(Tween.TRANS_CUBIC).set_ease(Tween.EASE_IN_OUT)
	cam_tw.tween_property(self, "_intro_progress", 1.0, 1.2)

func _find_animation_player(node: Node) -> AnimationPlayer:
	if node is AnimationPlayer:
		return node
	for child in node.get_children():
		var found := _find_animation_player(child)
		if found:
			return found
	return null

func _collect_eye_materials(node: Node) -> void:
	if node is MeshInstance3D:
		var mesh_inst := node as MeshInstance3D
		var mesh := mesh_inst.mesh
		if mesh:
			for i in range(mesh.get_surface_count()):
				var mat := mesh_inst.get_active_material(i)
				if mat is StandardMaterial3D:
					var m_name := mat.resource_name.to_lower()
					var n_name := mesh_inst.name.to_lower()
					if "eye" in m_name or "olho" in m_name or "pupil" in m_name or "eye" in n_name or "olho" in n_name:
						var dup := mat.duplicate() as StandardMaterial3D
						mesh_inst.set_surface_override_material(i, dup)
						_eye_materials.append(dup)
	for child in node.get_children():
		_collect_eye_materials(child)

func _apply_env_settings() -> void:
	if world_env and world_env.environment:
		GameSettings.apply_to_environment(world_env.environment)
	if key_light:
		key_light.shadow_enabled = GameSettings.shadow_quality > 0

func _process(delta: float) -> void:
	_time += delta
	_update_camera()
	_update_scare()

func _update_camera() -> void:
	var base_pos := CAM_INTRO_POS.lerp(CAM_MENU_POS, _intro_progress)
	var base_look := CAM_INTRO_LOOK.lerp(CAM_MENU_LOOK, _intro_progress)
	var dx := sin(_time * 0.19) * 0.12 + sin(_time * 0.08 + 1.1) * 0.05
	var dy := sin(_time * 0.24 + 0.5) * 0.03
	var dz := cos(_time * 0.14) * 0.08
	menu_camera.position = base_pos + Vector3(dx, dy, dz)
	menu_camera.look_at(base_look + Vector3(dx * 0.4, dy * 0.3, 0.0), Vector3.UP)
	if menu_camera.attributes is CameraAttributesPractical:
		var attr := menu_camera.attributes as CameraAttributesPractical
		attr.dof_blur_far_distance = lerpf(4.6, 9.8, _intro_progress)

func _update_scare() -> void:
	if not _intro_done:
		key_light.light_energy = KEY_BASE
		rim_light.light_energy = RIM_BASE
		fill_light.light_energy = FILL_BASE
		top_light.light_energy = TOP_BASE
		return

	if not _scare_active and _time >= _next_scare:
		_scare_active = true
		_scare_start = _time
		sparks.restart()
		sparks.emitting = true

	var mul := 1.0
	var eye_glow := 0.5
	var blackout := false

	if _scare_active:
		var u := _time - _scare_start
		if u < 0.05:
			mul = 1.65
		elif u < 0.17:
			var k := int((u - 0.05) / 0.022)
			mul = 0.7 if k % 2 == 0 else 0.04
			eye_glow = 1.0
		elif u < 1.8:
			mul = 0.0
			eye_glow = 4.0
			blackout = true
		elif u < 2.8:
			var f := u - 1.8
			var seq := [0.85, 0.04, 1.0, 0.18, 0.0, 0.9, 0.4, 0.0, 1.0, 0.7, 0.3, 1.0]
			var step := mini(int(f / 0.085), seq.size() - 1)
			mul = seq[step]
			eye_glow = maxf(0.5, (1.0 - f / 1.1) * 3.0)
		else:
			_scare_active = false
			_next_scare = _time + randf_range(16.0, 26.0)

	key_light.light_energy = KEY_BASE * (0.97 + sin(_time * 1.15) * 0.03) * mul
	rim_light.light_energy = RIM_BASE * (0.94 + sin(_time * 0.73 + 2.1) * 0.06) * mul
	fill_light.light_energy = FILL_BASE * (0.95 + sin(_time * 0.51 + 0.8) * 0.05) * mul
	top_light.light_energy = TOP_BASE * (0.92 + sin(_time * 0.37 + 1.6) * 0.08) * mul

	if map_instance:
		map_instance.visible = not blackout
	if world_env and world_env.environment:
		world_env.environment.ambient_light_energy = 0.0 if blackout else 0.10

	for mat in _eye_materials:
		mat.emission_enabled = eye_glow > 0.01
		mat.emission = Color(1.0, 0.06, 0.04)
		mat.emission_energy_multiplier = eye_glow

# --- Navegação de páginas estilo Friday the 13th ---
func _show_page(page_name: String) -> void:
	_current_page = page_name
	highlight_bar.modulate.a = 0.0
	page_main.visible = page_name == "main"
	page_settings.visible = page_name == "settings"
	page_video.visible = page_name == "video"
	page_audio.visible = page_name == "audio"
	page_input.visible = page_name == "input"
	page_credits.visible = page_name == "credits"

	match page_name:
		"main":
			header_title.text = "HE CHASE THEN"
			bottom_bar.visible = false
		"settings":
			header_title.text = "Settings"
			bottom_bar.visible = true
			btn_defaults.visible = false
			btn_ultra.visible = false
		"video":
			header_title.text = "Video Settings"
			bottom_bar.visible = true
			btn_defaults.visible = true
			btn_ultra.visible = true
		"audio":
			header_title.text = "Audio Settings"
			bottom_bar.visible = true
			btn_defaults.visible = true
			btn_ultra.visible = false
		"input":
			header_title.text = "Input Settings"
			bottom_bar.visible = true
			btn_defaults.visible = true
			btn_ultra.visible = false
		"credits":
			header_title.text = "Credits"
			bottom_bar.visible = true
			btn_defaults.visible = false
			btn_ultra.visible = false

func _start_game(as_ennard: bool) -> void:
	GameSettings.play_as_ennard = as_ennard
	if fade_rect:
		var tw := create_tween()
		tw.tween_property(fade_rect, "color:a", 1.0, 0.4).set_trans(Tween.TRANS_SINE)
		await tw.finished
	get_tree().change_scene_to_file("res://scenes/game.tscn")

func _on_play_survivor_pressed() -> void:
	_start_game(false)

func _on_play_ennard_pressed() -> void:
	_start_game(true)

func _on_settings_pressed() -> void:
	_show_page("settings")

func _on_credits_pressed() -> void:
	_show_page("credits")

func _on_quit_pressed() -> void:
	get_tree().quit()

func _on_open_audio_pressed() -> void:
	_show_page("audio")

func _on_open_video_pressed() -> void:
	_show_page("video")

func _on_open_input_pressed() -> void:
	_show_page("input")

func _on_back_pressed() -> void:
	_play_click_sfx()
	if _current_page in ["video", "audio", "input"]:
		_show_page("settings")
	else:
		_show_page("main")

func _on_defaults_pressed() -> void:
	_play_click_sfx()
	GameSettings.reset_defaults()
	_sync_all_settings_ui()

func _on_ultra_pressed() -> void:
	_play_click_sfx()
	GameSettings.apply_preset(3)
	_sync_all_settings_ui()

# --- Sincronização dos controles de Settings ---
func _sync_all_settings_ui() -> void:
	_syncing_ui = true
	gamma_slider.value = GameSettings.brightness
	gamma_val.text = "%.1f" % GameSettings.brightness
	var res_names := ["1280 x 720", "1600 x 900", "1920 x 1080"]
	res_val.text = res_names[clampi(GameSettings.resolution_index, 0, 2)]
	var win_names := ["Windowed", "Borderless", "Fullscreen"]
	win_val.text = win_names[clampi(GameSettings.window_mode, 0, 2)]
	vsync_val.text = "Yes" if GameSettings.vsync else "No"
	var q_names := ["Low", "Medium", "High", "Ultra"]
	preset_val.text = q_names[clampi(GameSettings.quality_preset, 0, 3)]
	scale_slider.value = GameSettings.render_scale * 100.0
	scale_val.text = "%d%%" % int(scale_slider.value)
	var msaa_names := ["Off", "2x MSAA", "4x MSAA"]
	msaa_val.text = msaa_names[clampi(GameSettings.msaa_level, 0, 2)]
	fx_val.text = q_names[clampi(GameSettings.effects_quality, 0, 3)]
	post_val.text = q_names[clampi(GameSettings.post_processing, 0, 3)]
	shadow_val.text = ["Off", "Low", "High", "Ultra"][clampi(GameSettings.shadow_quality, 0, 3)]
	lights_val.text = "%d Lights" % GameSettings.max_map_lights
	fps_val.text = "Unlimited" if GameSettings.max_fps == 0 else ("%d FPS" % GameSettings.max_fps)

	master_slider.value = GameSettings.master_volume * 100.0
	master_val.text = "%d%%" % int(master_slider.value)
	sfx_slider.value = GameSettings.sfx_volume * 100.0
	sfx_val.text = "%d%%" % int(sfx_slider.value)
	amb_slider.value = GameSettings.ambient_volume * 100.0
	amb_val.text = "%d%%" % int(amb_slider.value)

	sens_slider.value = GameSettings.mouse_sensitivity
	sens_val.text = "%.2f" % GameSettings.mouse_sensitivity
	invert_val.text = "Yes" if GameSettings.invert_y else "No"
	_syncing_ui = false

func _cycle(val: int, delta: int, size: int) -> int:
	return (val + delta + size) % size

func _on_gamma_changed(v: float) -> void:
	if _syncing_ui: return
	GameSettings.brightness = v
	gamma_val.text = "%.1f" % v
	GameSettings.apply_all()
	GameSettings.save_settings()

func _on_res_step(delta: int) -> void:
	_play_click_sfx()
	GameSettings.resolution_index = _cycle(GameSettings.resolution_index, delta, 3)
	GameSettings.apply_all()
	GameSettings.save_settings()
	_sync_all_settings_ui()

func _on_win_step(delta: int) -> void:
	_play_click_sfx()
	GameSettings.window_mode = _cycle(GameSettings.window_mode, delta, 3)
	GameSettings.apply_all()
	GameSettings.save_settings()
	_sync_all_settings_ui()

func _on_vsync_toggle() -> void:
	_play_click_sfx()
	GameSettings.vsync = not GameSettings.vsync
	GameSettings.apply_all()
	GameSettings.save_settings()
	_sync_all_settings_ui()

func _on_preset_step(delta: int) -> void:
	_play_click_sfx()
	var p := _cycle(GameSettings.quality_preset, delta, 4)
	GameSettings.apply_preset(p)
	_sync_all_settings_ui()

func _on_scale_changed(v: float) -> void:
	if _syncing_ui: return
	GameSettings.render_scale = v / 100.0
	scale_val.text = "%d%%" % int(v)
	GameSettings.apply_all()
	GameSettings.save_settings()

func _on_msaa_step(delta: int) -> void:
	_play_click_sfx()
	GameSettings.msaa_level = _cycle(GameSettings.msaa_level, delta, 3)
	GameSettings.apply_all()
	GameSettings.save_settings()
	_sync_all_settings_ui()

func _on_fx_step(delta: int) -> void:
	_play_click_sfx()
	GameSettings.effects_quality = _cycle(GameSettings.effects_quality, delta, 4)
	GameSettings.apply_all()
	GameSettings.save_settings()
	_sync_all_settings_ui()

func _on_post_step(delta: int) -> void:
	_play_click_sfx()
	GameSettings.post_processing = _cycle(GameSettings.post_processing, delta, 4)
	GameSettings.glow_enabled = GameSettings.post_processing > 0
	GameSettings.fog_enabled = GameSettings.post_processing > 0
	GameSettings.apply_all()
	GameSettings.save_settings()
	_sync_all_settings_ui()

func _on_shadow_step(delta: int) -> void:
	_play_click_sfx()
	GameSettings.shadow_quality = _cycle(GameSettings.shadow_quality, delta, 4)
	GameSettings.apply_all()
	GameSettings.save_settings()
	_sync_all_settings_ui()

func _on_lights_step(delta: int) -> void:
	_play_click_sfx()
	var opts := [15, 30, 50, 75]
	var idx := opts.find(GameSettings.max_map_lights)
	if idx == -1: idx = 2
	GameSettings.max_map_lights = opts[_cycle(idx, delta, opts.size())]
	GameSettings.apply_all()
	GameSettings.save_settings()
	_sync_all_settings_ui()

func _on_fps_step(delta: int) -> void:
	_play_click_sfx()
	var opts := [0, 60, 120, 144]
	var idx := opts.find(GameSettings.max_fps)
	if idx == -1: idx = 0
	GameSettings.max_fps = opts[_cycle(idx, delta, opts.size())]
	GameSettings.apply_all()
	GameSettings.save_settings()
	_sync_all_settings_ui()

func _on_master_changed(v: float) -> void:
	if _syncing_ui: return
	GameSettings.master_volume = v / 100.0
	master_val.text = "%d%%" % int(v)
	GameSettings.apply_all()
	GameSettings.save_settings()

func _on_sfx_changed(v: float) -> void:
	if _syncing_ui: return
	GameSettings.sfx_volume = v / 100.0
	sfx_val.text = "%d%%" % int(v)
	GameSettings.apply_all()
	GameSettings.save_settings()

func _on_amb_changed(v: float) -> void:
	if _syncing_ui: return
	GameSettings.ambient_volume = v / 100.0
	amb_val.text = "%d%%" % int(v)
	GameSettings.apply_all()
	GameSettings.save_settings()

func _on_sens_changed(v: float) -> void:
	if _syncing_ui: return
	GameSettings.mouse_sensitivity = v
	sens_val.text = "%.2f" % v
	GameSettings.save_settings()

func _on_invert_toggle() -> void:
	_play_click_sfx()
	GameSettings.invert_y = not GameSettings.invert_y
	GameSettings.save_settings()
	_sync_all_settings_ui()
`

### godot/scripts/game.gd
`gdscript
extends Node3D

const EnnardPlayerScript := preload("res://scripts/ennard_player.gd")
const SurvivorAIScript := preload("res://scripts/survivor_ai.gd")

@onready var world_env: WorldEnvironment = $WorldEnvironment
@onready var nav_region: NavigationRegion3D = $NavigationRegion3D
@onready var map_root: Node3D = $NavigationRegion3D/MapInstance
@onready var lights_root: Node3D = $MapLights
@onready var player: CharacterBody3D = $Player
@onready var ennard: CharacterBody3D = $EnnardAI

@onready var stamina_bar: ProgressBar = $HUD/StaminaBar
@onready var flash_label: Label = $HUD/FlashStatus
@onready var blood_overlay: ColorRect = $HUD/BloodVignette
@onready var white_flash: ColorRect = $HUD/WhiteFlash
@onready var black_swallow: ColorRect = $HUD/BlackSwallow
@onready var pause_panel: PanelContainer = $HUD/PausePanel
@onready var game_over_panel: PanelContainer = $HUD/GameOverPanel
@onready var game_over_title: Label = $HUD/GameOverPanel/VBox/Title

var _paused: bool = false
var _game_over: bool = false
var _blood_target: float = 0.0
var _blood_current: float = 0.0

var _ennard_player: CharacterBody3D = null
var _survivors: Array[Node] = []
var _total_survivors: int = 3
var _hud_hunter_label: Label = null

func _ready() -> void:
	pause_panel.visible = false
	game_over_panel.visible = false

	if world_env and world_env.environment:
		GameSettings.apply_to_environment(world_env.environment)

	_prepare_map(map_root)
	_bake_navigation()
	_spawn_lights_from_json()

	if GameSettings.play_as_ennard:
		_setup_ennard_hunter_mode()
	else:
		_setup_survivor_mode()

func _setup_survivor_mode() -> void:
	ennard.set_player(player)
	ennard.player_caught.connect(_on_player_caught)
	player.stamina_changed.connect(_on_stamina_changed)
	player.flashlight_changed.connect(_on_flashlight_changed)
	player.damage_taken.connect(_on_damage_taken)

func _setup_ennard_hunter_mode() -> void:
	if player:
		player.queue_free()
		player = null
	if ennard:
		ennard.queue_free()
		ennard = null

	stamina_bar.visible = false

	_ennard_player = CharacterBody3D.new()
	_ennard_player.set_script(EnnardPlayerScript)
	_ennard_player.position = Vector3(0.0, 1.32, -43.0)
	add_child(_ennard_player)
	_ennard_player.make_active()
	_ennard_player.hunter_vision_changed.connect(_on_hunter_vision_changed)
	_ennard_player.attack_landed.connect(_on_hunter_attack_landed)

	_hud_hunter_label = Label.new()
	_hud_hunter_label.position = Vector2(24.0, 20.0)
	_hud_hunter_label.add_theme_color_override("font_color", Color(1.0, 0.25, 0.22))
	_hud_hunter_label.add_theme_font_size_override("font_size", 18)
	$HUD.add_child(_hud_hunter_label)

	var spawns := [
		Vector3(0.0, 0.5, -2.5),
		Vector3(-14.0, 0.5, -18.0),
		Vector3(14.0, 0.5, -18.0),
	]
	for pos in spawns:
		var surv := CharacterBody3D.new()
		surv.set_script(SurvivorAIScript)
		surv.position = pos
		add_child(surv)
		surv.set_hunter(_ennard_player)
		surv.eliminated_signal.connect(_on_survivor_eliminated)
		_survivors.append(surv)

	_update_hunter_hud()

func _update_hunter_hud() -> void:
	if not _hud_hunter_label:
		return
	var alive := 0
	for s in _survivors:
		if is_instance_valid(s) and not s.get("eliminated"):
			alive += 1
	_hud_hunter_label.text = "SOBREVIVENTES: %d/%d  |  CLIQUE ESQ: ATACAR  |  V: CAMERA" % [alive, _total_survivors]

func _on_hunter_vision_changed(is_on: bool) -> void:
	flash_label.text = "VISAO CACADOR LIGADA" if is_on else "VISAO CACADOR DESLIGADA"
	flash_label.modulate = Color(1.0, 0.3, 0.25) if is_on else Color(0.6, 0.6, 0.6)

func _on_hunter_attack_landed(eliminated: bool) -> void:
	if eliminated:
		_blood_current = 0.65
		_blood_target = 0.0

func _on_survivor_eliminated(_surv: Node) -> void:
	_update_hunter_hud()
	var alive := 0
	for s in _survivors:
		if is_instance_valid(s) and not s.get("eliminated"):
			alive += 1
	if alive == 0:
		_game_over = true
		if _ennard_player:
			_ennard_player.set_frozen(true)
		Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE)
		if game_over_title:
			game_over_title.text = "TODOS ELIMINADOS"
		game_over_panel.visible = true

func _prepare_map(node: Node) -> void:
	if node is MeshInstance3D:
		var mesh_inst := node as MeshInstance3D
		if "asfalto" in mesh_inst.name.to_lower():
			mesh_inst.position.y -= 0.03
		if mesh_inst.mesh and mesh_inst.get_child_count() == 0:
			mesh_inst.create_trimesh_collision()
			for c in mesh_inst.get_children():
				for sub in c.get_children():
					if sub is CollisionShape3D and sub.shape is ConcavePolygonShape3D:
						(sub.shape as ConcavePolygonShape3D).backface_collision = true
	for child in node.get_children():
		_prepare_map(child)

func _bake_navigation() -> void:
	if nav_region and nav_region.navigation_mesh:
		nav_region.bake_navigation_mesh(true)

func _spawn_lights_from_json() -> void:
	var file := FileAccess.open("res://assets/lights.json", FileAccess.READ)
	if not file:
		return
	var json := JSON.new()
	if json.parse(file.get_as_text()) != OK:
		return
	var data = json.data
	if not (data is Dictionary) or not data.has("lights"):
		return

	var count := 0
	for l in data["lights"]:
		if count >= GameSettings.max_map_lights:
			break
		var pos_arr: Array = l.get("position", [0, 3, 0])
		var col_arr: Array = l.get("color", [1, 1, 1])
		var energy: float = float(l.get("energy", 100.0))
		var ltype: String = str(l.get("type", "POINT"))

		var light := OmniLight3D.new()
		light.position = Vector3(float(pos_arr[0]), float(pos_arr[1]), float(pos_arr[2]))
		light.light_color = Color(float(col_arr[0]), float(col_arr[1]), float(col_arr[2]))
		var factor := 0.0032 if ltype == "AREA" else 0.0022
		light.light_energy = clampf(energy * factor, 0.12, 1.8)
		light.omni_range = 12.0 if ltype == "AREA" else 9.5
		light.shadow_enabled = false
		lights_root.add_child(light)
		count += 1

func _process(delta: float) -> void:
	if absf(_blood_current - _blood_target) > 0.002:
		_blood_current = lerpf(_blood_current, _blood_target, 5.0 * delta)
		var mat := blood_overlay.material as ShaderMaterial
		if mat:
			mat.set_shader_parameter("blood_amount", _blood_current)

func _unhandled_input(event: InputEvent) -> void:
	if _game_over:
		return
	if event.is_action_pressed("pause"):
		_toggle_pause()

func _toggle_pause() -> void:
	_paused = not _paused
	pause_panel.visible = _paused
	if player and is_instance_valid(player):
		player.set_frozen(_paused)
	if ennard and is_instance_valid(ennard):
		ennard.set_frozen(_paused)
	if _ennard_player and is_instance_valid(_ennard_player):
		_ennard_player.set_frozen(_paused)
	for s in _survivors:
		if is_instance_valid(s) and s.has_method("set_frozen"):
			s.set_frozen(_paused)
	Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE if _paused else Input.MOUSE_MODE_CAPTURED)

func _on_stamina_changed(value: float) -> void:
	stamina_bar.value = value

func _on_flashlight_changed(is_on: bool) -> void:
	flash_label.text = "LANTERNA LIGADA" if is_on else "LANTERNA DESLIGADA"
	flash_label.modulate = Color(1.0, 0.85, 0.55) if is_on else Color(0.6, 0.6, 0.6)

func _on_damage_taken(blood_ratio: float) -> void:
	_blood_target = blood_ratio

func set_jumpscare_fx(white_a: float, blood_a: float, black_a: float) -> void:
	if white_flash:
		white_flash.color.a = clampf(white_a, 0.0, 1.0)
	if black_swallow:
		black_swallow.color.a = clampf(black_a, 0.0, 1.0)
	if blood_a >= 0.0:
		_blood_target = clampf(blood_a, 0.0, 1.0)
		_blood_current = _blood_target
		var mat := blood_overlay.material as ShaderMaterial
		if mat:
			mat.set_shader_parameter("blood_amount", _blood_current)

func _on_player_caught() -> void:
	_game_over = true
	if player and is_instance_valid(player):
		player.set_frozen(true)
	if ennard and is_instance_valid(ennard):
		ennard.set_frozen(true)
	Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE)
	if game_over_title:
		game_over_title.text = "FIM DE JOGO"
	game_over_panel.visible = true

func _on_resume_pressed() -> void:
	if _paused:
		_toggle_pause()

func _on_restart_pressed() -> void:
	get_tree().reload_current_scene()

func _on_menu_pressed() -> void:
	get_tree().change_scene_to_file("res://scenes/main_menu.tscn")
`

### godot/scripts/player.gd
`gdscript
extends CharacterBody3D

signal stamina_changed(value: float)
signal flashlight_changed(is_on: bool)
signal damage_taken(blood_ratio: float)

const DANTE_SCENE := preload("res://assets/dante.glb")

@export var walk_speed: float = 3.8
@export var sprint_speed: float = 6.6
@export var jump_velocity: float = 5.6
@export var gravity: float = 20.0
@export var base_sensitivity: float = 0.0022
@export var max_hits: int = 4

@onready var head: Node3D = $Head
@onready var camera: Camera3D = $Head/Camera3D
@onready var flashlight: SpotLight3D = $Head/Camera3D/Flashlight
@onready var col_shape: CollisionShape3D = $CollisionShape3D

var dante_model: Node3D
var _anim_player: AnimationPlayer = null
var _skeleton: Skeleton3D = null
var _head_bone: int = -1
var _pelvis_bone: int = -1
var _idle_pelvis_local: Vector3 = Vector3.ZERO
var _current_anim: String = ""

var _cam_yaw: float = 0.0
var _pitch: float = 0.0
var _body_yaw: float = 0.0
var _flashlight_on: bool = true
var _stamina: float = 100.0
var _exhausted: bool = false
var _is_sprinting: bool = false
var _spawn_pos: Vector3 = Vector3(0.0, 0.05, -2.5)
var _frozen: bool = false

var _hits_taken: int = 0
var _hit_anim_timer: float = 0.0
var _hit_extra_active: bool = false
var _shake_time: float = 0.0
var _shake_intensity: float = 0.0
var _hurt_audio: AudioStreamPlayer

func _ready() -> void:
	_spawn_pos = global_position
	Input.set_mouse_mode(Input.MOUSE_MODE_CAPTURED)
	if col_shape:
		col_shape.position.y = 0.89
	_setup_dante_model()
	flashlight.visible = _flashlight_on
	_setup_hurt_audio()
	_apply_player_settings()
	GameSettings.settings_changed.connect(_apply_player_settings)
	emit_signal("stamina_changed", _stamina)
	emit_signal("flashlight_changed", _flashlight_on)
	emit_signal("damage_taken", 0.0)

func _setup_dante_model() -> void:
	dante_model = DANTE_SCENE.instantiate() as Node3D
	dante_model.scale = Vector3(0.36, 0.36, 0.36)
	dante_model.rotation.y = PI
	add_child(dante_model)

	_anim_player = _find_anim_player(dante_model)
	_skeleton = _find_skeleton(dante_model)
	if _skeleton:
		_head_bone = _skeleton.find_bone("Bip01 Head")
		if _head_bone == -1:
			_head_bone = _skeleton.find_bone("Bip01 Neck")
		_pelvis_bone = _skeleton.find_bone("Bip01 Pelvis")

	if _anim_player:
		for anim_name in _anim_player.get_animation_list():
			var anim := _anim_player.get_animation(anim_name)
			if anim:
				var lower := anim_name.to_lower()
				if "idle" in lower or "walk" in lower or "run" in lower:
					anim.loop_mode = Animation.LOOP_LINEAR
				else:
					anim.loop_mode = Animation.LOOP_NONE
		_play_anim("Dante_Idle", 1.6)
		_anim_player.advance(0.0)
	if _skeleton and _pelvis_bone != -1:
		_idle_pelvis_local = _get_bone_local_pos(_pelvis_bone)

func _find_anim_player(node: Node) -> AnimationPlayer:
	if node is AnimationPlayer:
		return node
	for c in node.get_children():
		var f := _find_anim_player(c)
		if f:
			return f
	return null

func _find_skeleton(node: Node) -> Skeleton3D:
	if node is Skeleton3D:
		return node
	for c in node.get_children():
		var f := _find_skeleton(c)
		if f:
			return f
	return null

func _get_bone_local_pos(bone_idx: int) -> Vector3:
	if not _skeleton or bone_idx < 0:
		return Vector3(0.0, 1.55, 0.0)
	var world_pos := _skeleton.to_global(_skeleton.get_bone_global_pose(bone_idx).origin)
	return to_local(world_pos)

func _play_anim(target: String, speed: float = 1.0, blend: float = 0.14) -> float:
	if not _anim_player:
		return 0.0
	var chosen := ""
	var list := _anim_player.get_animation_list()
	var t_low := target.to_lower()
	for a in list:
		if a.to_lower() == t_low:
			chosen = a
			break
	if chosen == "":
		for a in list:
			if t_low in a.to_lower():
				chosen = a
				break
	if chosen == "" and list.size() > 0:
		chosen = list[0]
	if chosen != "":
		var anim := _anim_player.get_animation(chosen)
		if _current_anim != chosen or not _anim_player.is_playing():
			_current_anim = chosen
			_anim_player.speed_scale = speed
			_anim_player.play(chosen, blend)
		return (anim.length / maxf(speed, 0.01)) if anim else 1.0
	return 0.0

func _setup_hurt_audio() -> void:
	_hurt_audio = AudioStreamPlayer.new()
	var sr := 22050
	var dur := 0.22
	var count := int(sr * dur)
	var data := PackedByteArray()
	data.resize(count * 2)
	for i in range(count):
		var t := float(i) / float(sr)
		var env := pow(1.0 - float(i) / float(count), 1.8)
		var s := (sin(TAU * 92.0 * t) * 0.6 + randf_range(-0.35, 0.35)) * env
		var val := clampi(int(s * 32767.0), -32768, 32767)
		data[i * 2] = val & 0xFF
		data[i * 2 + 1] = (val >> 8) & 0xFF
	var wav := AudioStreamWAV.new()
	wav.format = AudioStreamWAV.FORMAT_16_BITS
	wav.mix_rate = sr
	wav.data = data
	_hurt_audio.stream = wav
	add_child(_hurt_audio)

func _apply_player_settings() -> void:
	if camera:
		camera.fov = GameSettings.fov
	if flashlight:
		flashlight.shadow_enabled = GameSettings.shadow_quality > 0

func set_frozen(frozen: bool) -> void:
	_frozen = frozen
	if frozen:
		velocity = Vector3.ZERO

func trigger_shake(intensity: float, duration: float) -> void:
	_shake_intensity = intensity
	_shake_time = duration

func take_hit(attacker_pos: Vector3) -> bool:
	_hits_taken += 1
	if _hurt_audio:
		_hurt_audio.volume_db = linear_to_db(maxf(0.0001, GameSettings.sfx_volume))
		_hurt_audio.play()

	if _hits_taken >= max_hits:
		emit_signal("damage_taken", 1.0)
		return true

	var ratio := clampf(float(_hits_taken) / float(max_hits - 1), 0.0, 1.0)
	emit_signal("damage_taken", ratio)
	trigger_shake(0.14, 0.38)

	# Se estava correndo quando tomou o golpe -> Dante_Extra; se andando/parado -> Dante_Hit
	if _is_sprinting:
		_hit_extra_active = true
		var len_extra := _play_anim("Dante_Extra", 3.2, 0.06)
		_hit_anim_timer = maxf(len_extra, 0.65)
	else:
		_hit_extra_active = false
		var len_hit := _play_anim("Dante_Hit", 2.2, 0.06)
		_hit_anim_timer = maxf(len_hit, 0.55)

	var push := (global_position - attacker_pos)
	push.y = 0.0
	if push.length() > 0.01:
		velocity += push.normalized() * 6.0
	_stamina = minf(100.0, _stamina + 25.0)
	_exhausted = false
	return false

func _unhandled_input(event: InputEvent) -> void:
	if _frozen:
		return

	if event is InputEventMouseMotion and Input.get_mouse_mode() == Input.MOUSE_MODE_CAPTURED:
		var sens := base_sensitivity * GameSettings.mouse_sensitivity
		var y_sign := -1.0 if GameSettings.invert_y else 1.0
		_cam_yaw -= event.relative.x * sens
		_pitch = clampf(_pitch - event.relative.y * sens * y_sign, deg_to_rad(-65.0), deg_to_rad(55.0))
		head.rotation = Vector3(_pitch, _cam_yaw, 0.0)

	if event.is_action_pressed("flashlight"):
		_flashlight_on = not _flashlight_on
		flashlight.visible = _flashlight_on
		emit_signal("flashlight_changed", _flashlight_on)

func _physics_process(delta: float) -> void:
	var cam_base := Vector3(0.0, 0.14, 2.35)
	if _shake_time > 0.0:
		_shake_time -= delta
		camera.position = cam_base + Vector3(
			randf_range(-_shake_intensity, _shake_intensity),
			randf_range(-_shake_intensity, _shake_intensity),
			0.0
		)
	else:
		camera.position = camera.position.lerp(cam_base, 12.0 * delta)

	if _frozen:
		return

	var was_hitting := _hit_anim_timer > 0.0
	if _hit_anim_timer > 0.0:
		_hit_anim_timer -= delta
		if _hit_anim_timer <= 0.0:
			if _hit_extra_active and _skeleton and _pelvis_bone != -1:
				var pelvis_now := _get_bone_local_pos(_pelvis_bone)
				var local_delta := pelvis_now - _idle_pelvis_local
				local_delta.y = 0.0
				if local_delta.length() > 0.05:
					var world_delta := global_transform.basis * local_delta
					move_and_collide(Vector3(world_delta.x, 0.0, world_delta.z))
			_hit_extra_active = false
			var base_h := Vector3(0.42, 1.65, 0.0)
			head.position = base_h
			_play_anim("Dante_Idle", 1.6, 0.0)
			if _anim_player:
				_anim_player.advance(0.0)

	if not is_on_floor():
		velocity.y -= gravity * delta
	elif Input.is_action_just_pressed("jump") and _hit_anim_timer <= 0.0:
		velocity.y = jump_velocity

	var input_dir := Input.get_vector("move_left", "move_right", "move_forward", "move_backward")
	var cam_basis := Basis(Vector3.UP, _cam_yaw)
	var direction := (cam_basis * Vector3(input_dir.x, 0.0, input_dir.y)).normalized()

	var wants_sprint := Input.is_action_pressed("sprint") and direction.length() > 0.1 and is_on_floor() and _hit_anim_timer <= 0.0
	var sprinting := wants_sprint and not _exhausted and _stamina > 0.0
	_is_sprinting = sprinting

	if sprinting:
		_stamina = maxf(0.0, _stamina - 18.0 * delta)
		if _stamina <= 0.0:
			_exhausted = true
	else:
		_stamina = minf(100.0, _stamina + 24.0 * delta)
		if _exhausted and _stamina >= 20.0:
			_exhausted = false

	emit_signal("stamina_changed", _stamina)

	var target_speed := sprint_speed if sprinting else walk_speed
	if _hit_anim_timer > 0.0:
		target_speed = walk_speed * (0.78 if _hit_extra_active else 0.65)

	if direction:
		velocity.x = lerpf(velocity.x, direction.x * target_speed, 12.0 * delta)
		velocity.z = lerpf(velocity.z, direction.z * target_speed, 12.0 * delta)
		# Personagem gira suavemente para a direção em que está andando (estilo Roblox livre)
		var target_yaw := atan2(direction.x, direction.z)
		_body_yaw = lerp_angle(_body_yaw, target_yaw, 12.0 * delta)
		if dante_model:
			dante_model.rotation.y = _body_yaw
	else:
		velocity.x = lerpf(velocity.x, 0.0, 12.0 * delta)
		velocity.z = lerpf(velocity.z, 0.0, 12.0 * delta)

	move_and_slide()

	# Câmera orbita livremente seguindo o osso da cabeça do Dante
	var base_head := Vector3(0.0, 1.58, 0.0)
	if _skeleton and _head_bone != -1:
		var head_local := _get_bone_local_pos(_head_bone)
		head.position = head.position.lerp(Vector3(head_local.x, head_local.y + 0.08, head_local.z), 18.0 * delta)
	else:
		head.position = head.position.lerp(base_head, 14.0 * delta)

	# Só troca para Idle/Walk/Run depois que a animação de Hit/Extra terminar inteira
	if _hit_anim_timer <= 0.0:
		var horiz := Vector2(velocity.x, velocity.z).length()
		if horiz > 0.4:
			_play_anim("Dante_Run" if sprinting else "Dante_Walk", 2.25 if sprinting else 1.95)
		else:
			_play_anim("Dante_Idle", 1.6)

	if global_position.y < -12.0:
		global_position = _spawn_pos
		velocity = Vector3.ZERO
`

### godot/scripts/ennard_ai.gd
`gdscript
extends CharacterBody3D

signal player_caught

@export var patrol_speed: float = 3.6
@export var chase_speed: float = 8.4
@export var crouch_speed: float = 3.6
@export var detection_range: float = 24.0
@export var attack_range: float = 1.95
@export var attack_cooldown_time: float = 2.1
@export var gravity: float = 20.0

@onready var nav_agent: NavigationAgent3D = $NavigationAgent3D
@onready var vision_ray: RayCast3D = $VisionRay
@onready var col_shape: CollisionShape3D = $CollisionShape3D
@onready var model: Node3D = $EnnardModel

enum State { PATROL, CHASE, ATTACK, JUMPSCARE }

var _state: State = State.PATROL
var _player: CharacterBody3D = null
var _patrol_points: Array[Vector3] = [
	Vector3(0.0, 1.0, -42.0),
	Vector3(-14.0, 1.0, -24.0),
	Vector3(14.0, 1.0, -24.0),
	Vector3(-10.0, 1.0, -8.0),
	Vector3(10.0, 1.0, -8.0),
]
var _patrol_idx: int = 0
var _wait_timer: float = 0.0
var _lose_sight_timer: float = 0.0
var _attack_cooldown: float = 0.0
var _attack_recover: float = 0.0
var _jumpscare_timer: float = 0.0
var _frozen: bool = false

var _anim_player: AnimationPlayer = null
var _current_anim: String = ""
var _eye_materials: Array[StandardMaterial3D] = []
var _j_cam: Camera3D = null
var _j_face_light: SpotLight3D = null
var _j_base_fov: float = 55.0
var _j_elapsed: float = 0.0
var _is_crouching: bool = false
var _door_pass_timer: float = 0.0
var _door_cooldown: float = 0.0
var _door_pass_dir: Vector3 = Vector3.ZERO
var _ceil_ray: RayCast3D = null
var _door_ray_high: RayCast3D = null
var _door_ray_mid: RayCast3D = null
var _door_ray_low: RayCast3D = null

func _ready() -> void:
	_setup_model()
	_setup_crouch_rays()
	_pick_next_patrol()

func _setup_crouch_rays() -> void:
	_ceil_ray = RayCast3D.new()
	_ceil_ray.position = Vector3(0.0, 0.85, 0.0)
	_ceil_ray.target_position = Vector3(0.0, 2.95, 0.0)
	_ceil_ray.enabled = true
	add_child(_ceil_ray)

	_door_ray_high = RayCast3D.new()
	_door_ray_high.position = Vector3(0.0, 3.45, 0.0)
	_door_ray_high.target_position = Vector3(0.0, 0.0, 1.8)
	_door_ray_high.enabled = true
	add_child(_door_ray_high)

	_door_ray_mid = RayCast3D.new()
	_door_ray_mid.position = Vector3(0.0, 2.55, 0.0)
	_door_ray_mid.target_position = Vector3(0.0, 0.0, 1.8)
	_door_ray_mid.enabled = true
	add_child(_door_ray_mid)

	_door_ray_low = RayCast3D.new()
	_door_ray_low.position = Vector3(0.0, 0.75, 0.0)
	_door_ray_low.target_position = Vector3(0.0, 0.0, 1.8)
	_door_ray_low.enabled = true
	add_child(_door_ray_low)

func _check_low_clearance() -> bool:
	if _ceil_ray and _ceil_ray.is_colliding():
		return true
	var low_blocked := _door_ray_low != null and _door_ray_low.is_colliding() and _door_ray_low.get_collider() != _player
	if not low_blocked:
		var high_hit := _door_ray_high != null and _door_ray_high.is_colliding() and _door_ray_high.get_collider() != _player
		var mid_hit := _door_ray_mid != null and _door_ray_mid.is_colliding() and _door_ray_mid.get_collider() != _player
		if high_hit or mid_hit:
			return true
	return false

func _set_crouching(crouch: bool) -> void:
	if _is_crouching == crouch:
		return
	_is_crouching = crouch
	if col_shape and col_shape.shape is CapsuleShape3D:
		var cap := col_shape.shape as CapsuleShape3D
		cap.height = 1.25 if crouch else 2.1
		col_shape.position.y = 0.625 if crouch else 1.05

func set_player(p: CharacterBody3D) -> void:
	_player = p

func set_frozen(frozen: bool) -> void:
	_frozen = frozen
	if frozen:
		velocity = Vector3.ZERO

func _setup_model() -> void:
	if not model:
		return
	_anim_player = _find_anim_player(model)
	if _anim_player:
		for anim_name in _anim_player.get_animation_list():
			var anim := _anim_player.get_animation(anim_name)
			if anim:
				var lower := anim_name.to_lower()
				if "idle" in lower or ("walk" in lower and not "crouch" in lower) or "run" in lower:
					anim.loop_mode = Animation.LOOP_LINEAR
				else:
					anim.loop_mode = Animation.LOOP_NONE
		_play_anim("idle")
	_collect_eye_materials(model)

func _find_anim_player(node: Node) -> AnimationPlayer:
	if node is AnimationPlayer:
		return node
	for c in node.get_children():
		var f := _find_anim_player(c)
		if f:
			return f
	return null

func _has_anim(target: String) -> bool:
	if not _anim_player:
		return false
	for a in _anim_player.get_animation_list():
		if target in a.to_lower():
			return true
	return false

func _play_anim(target: String, speed: float = 1.0) -> float:
	if not _anim_player:
		return 0.0
	var chosen := ""
	var list := _anim_player.get_animation_list()
	var t_low := target.to_lower()
	for a in list:
		if a.to_lower() == t_low:
			chosen = a
			break
	if chosen == "":
		for a in list:
			if t_low in a.to_lower():
				chosen = a
				break
	if chosen == "" and list.size() > 0:
		chosen = list[0]
	if chosen != "":
		var anim := _anim_player.get_animation(chosen)
		if _current_anim != chosen or not _anim_player.is_playing():
			_current_anim = chosen
			_anim_player.speed_scale = speed
			_anim_player.play(chosen, 0.18)
		return (anim.length / maxf(speed, 0.01)) if anim else 1.0
	return 0.0

func _collect_eye_materials(node: Node) -> void:
	if node is MeshInstance3D:
		var m := node as MeshInstance3D
		if m.mesh:
			for i in range(m.mesh.get_surface_count()):
				var mat := m.get_active_material(i)
				if mat is StandardMaterial3D:
					var mn := mat.resource_name.to_lower()
					var nn := m.name.to_lower()
					if "eye" in mn or "olho" in mn or "pupil" in mn or "eye" in nn or "olho" in nn:
						var dup := mat.duplicate() as StandardMaterial3D
						m.set_surface_override_material(i, dup)
						_eye_materials.append(dup)
	for c in node.get_children():
		_collect_eye_materials(c)

func _set_eye_glow(energy: float) -> void:
	for mat in _eye_materials:
		mat.emission_enabled = energy > 0.01
		mat.emission = Color(1.0, 0.06, 0.04)
		mat.emission_energy_multiplier = energy

func _pick_next_patrol() -> void:
	_patrol_idx = (_patrol_idx + 1) % _patrol_points.size()
	nav_agent.target_position = _patrol_points[_patrol_idx]

func _can_see_player() -> bool:
	if not _player:
		return false
	var dist := global_position.distance_to(_player.global_position)
	if dist > detection_range:
		return false
	if dist < 4.5:
		return true
	var from := global_position + Vector3(0.0, 1.5, 0.0)
	var to := _player.global_position + Vector3(0.0, 1.3, 0.0)
	vision_ray.global_position = from
	vision_ray.target_position = vision_ray.to_local(to)
	vision_ray.force_raycast_update()
	if not vision_ray.is_colliding():
		return true
	return vision_ray.get_collider() == _player

func _find_camera(node: Node) -> Camera3D:
	if node is Camera3D:
		return node
	for c in node.get_children():
		var f := _find_camera(c)
		if f:
			return f
	return null

func _start_jumpscare() -> void:
	_state = State.JUMPSCARE
	velocity = Vector3.ZERO
	if _player:
		_player.set_frozen(true)

	var j_scene := load("res://assets/jumpscare.glb") as PackedScene
	if j_scene:
		var j_root := j_scene.instantiate() as Node3D
		get_tree().current_scene.add_child(j_root)
		j_root.global_position = global_position
		j_root.rotation.y = rotation.y
		j_root.scale = Vector3(0.85, 0.85, 0.85)
		if model:
			model.visible = false

		var j_cam := _find_camera(j_root)
		if j_cam:
			_j_cam = j_cam
			_j_base_fov = j_cam.fov
			_j_elapsed = 0.0
			j_cam.current = true
			var face_light := SpotLight3D.new()
			face_light.light_color = Color(1.0, 0.78, 0.72)
			face_light.light_energy = 7.5
			face_light.spot_range = 9.0
			face_light.spot_angle = 44.0
			j_cam.add_child(face_light)
			_j_face_light = face_light

		var j_anim := _find_anim_player(j_root)
		if j_anim and j_anim.get_animation_list().size() > 0:
			var anim_name := j_anim.get_animation_list()[0]
			var anim := j_anim.get_animation(anim_name)
			if anim:
				anim.loop_mode = Animation.LOOP_NONE
			_jumpscare_timer = anim.length if anim else 3.0
			j_anim.play(anim_name)
			return

	# Fallback se não achar o jumpscare.glb
	_jumpscare_timer = 1.65
	_set_eye_glow(5.0)
	if _player:
		_player.trigger_shake(0.11, 1.6)
	_play_anim("jumpscare", 1.15)

func _physics_process(delta: float) -> void:
	if _frozen or not _player:
		return

	if _state == State.JUMPSCARE:
		_jumpscare_timer -= delta
		_j_elapsed += delta
		if _j_cam and is_instance_valid(_j_cam):
			var trauma := clampf(1.0 - _j_elapsed * 0.2, 0.4, 1.0)
			var shake := 0.085 * trauma
			_j_cam.h_offset = randf_range(-shake, shake)
			_j_cam.v_offset = randf_range(-shake, shake)
			var target_fov := _j_base_fov - clampf(_j_elapsed * 6.0, 0.0, 14.0)
			_j_cam.fov = lerpf(_j_cam.fov, target_fov, 8.0 * delta)
			_j_cam.rotation.z = sin(_j_elapsed * 7.5) * 0.075 * trauma
		if _j_face_light and is_instance_valid(_j_face_light):
			var impact_flicker := (0.35 if int(_j_elapsed * 24.0) % 2 == 1 else 1.2) if _j_elapsed < 0.22 else 1.0
			var pulse := 0.9 + 0.1 * sin(_j_elapsed * 10.0)
			_j_face_light.light_energy = 7.5 * impact_flicker * pulse
			_j_face_light.light_color = Color(1.0, 0.84, 0.78).lerp(Color(1.0, 0.22, 0.18), 0.25 + 0.2 * sin(_j_elapsed * 5.0))

		# 0..1.35s: tela limpa | 1.35s (impale): espirra sangue | 3.65s+ (engole): tela preta
		var scene_root := get_tree().current_scene
		if scene_root and scene_root.has_method("set_jumpscare_fx"):
			var blood_a := 0.0
			var black_a := 0.0
			if _j_elapsed >= 1.35:
				blood_a = 1.0
			if _j_elapsed >= 3.65:
				black_a = clampf((_j_elapsed - 3.65) / 0.40, 0.0, 1.0)
			scene_root.set_jumpscare_fx(0.0, blood_a, black_a)

		if _jumpscare_timer <= 0.0:
			_frozen = true
			emit_signal("player_caught")
		return

	if _attack_cooldown > 0.0:
		_attack_cooldown -= delta
	if _door_cooldown > 0.0:
		_door_cooldown -= delta

	if not is_on_floor():
		velocity.y -= gravity * delta

	if _door_pass_timer > 0.0:
		_door_pass_timer -= delta
		_set_crouching(true)
		var pass_spd := minf(crouch_speed, 3.8) if _state == State.CHASE else 2.8
		velocity.x = _door_pass_dir.x * pass_spd
		velocity.z = _door_pass_dir.z * pass_spd
		rotation.y = lerp_angle(rotation.y, atan2(_door_pass_dir.x, _door_pass_dir.z), 14.0 * delta)
		move_and_slide()
		if _door_pass_timer <= 0.0:
			if _ceil_ray != null and _ceil_ray.is_colliding():
				_door_pass_timer = 0.08
			else:
				_door_cooldown = 1.6
				_set_crouching(false)
		return

	if _state == State.ATTACK:
		_attack_recover -= delta
		velocity.x = lerpf(velocity.x, 0.0, 10.0 * delta)
		velocity.z = lerpf(velocity.z, 0.0, 10.0 * delta)
		move_and_slide()
		if _attack_recover <= 0.0:
			_state = State.CHASE
		return

	var dist_to_player := global_position.distance_to(_player.global_position)
	if dist_to_player <= attack_range and _attack_cooldown <= 0.0:
		var fatal: bool = _player.take_hit(global_position)
		if fatal:
			_start_jumpscare()
			return
		_state = State.ATTACK
		var atk_len := _play_anim("attack", 1.25)
		_attack_recover = maxf(atk_len, 1.2)
		_attack_cooldown = _attack_recover + 1.0
		return

	var sees := _can_see_player()
	if sees:
		if _state != State.CHASE:
			_state = State.CHASE
			_set_eye_glow(3.2)
		_lose_sight_timer = 5.0
		nav_agent.target_position = _player.global_position
	elif _state == State.CHASE:
		_lose_sight_timer -= delta
		nav_agent.target_position = _player.global_position
		if _lose_sight_timer <= 0.0:
			_state = State.PATROL
			_set_eye_glow(0.8)
			_pick_next_patrol()

	var target_pos := nav_agent.target_position
	if not nav_agent.is_navigation_finished():
		target_pos = nav_agent.get_next_path_position()
	elif _state == State.PATROL:
		_wait_timer -= delta
		if _wait_timer <= 0.0:
			_wait_timer = randf_range(1.5, 3.5)
			_pick_next_patrol()

	var move_dir := target_pos - global_position
	move_dir.y = 0.0
	var need_crouch := _check_low_clearance()
	if need_crouch and _door_cooldown <= 0.0 and move_dir.length() > 0.2:
		_door_pass_dir = move_dir.normalized()
		if _door_ray_mid and _door_ray_mid.is_colliding():
			var n := _door_ray_mid.get_collision_normal()
			n.y = 0.0
			if n.length() > 0.1:
				_door_pass_dir = -n.normalized()
		elif _door_ray_high and _door_ray_high.is_colliding():
			var n := _door_ray_high.get_collision_normal()
			n.y = 0.0
			if n.length() > 0.1:
				_door_pass_dir = -n.normalized()
		_set_crouching(true)
		var crouch_len := _play_anim("crouch_walk", 0.85)
		_door_pass_timer = maxf(crouch_len, 0.85)
		return
	_set_crouching(false)

	var speed := chase_speed if _state == State.CHASE else patrol_speed
	if _is_crouching:
		speed = minf(speed, crouch_speed) if _state == State.CHASE else minf(speed, 2.2)

	if move_dir.length() > 0.2:
		move_dir = move_dir.normalized()
		velocity.x = lerpf(velocity.x, move_dir.x * speed, 8.0 * delta)
		velocity.z = lerpf(velocity.z, move_dir.z * speed, 8.0 * delta)
		var target_yaw := atan2(move_dir.x, move_dir.z)
		rotation.y = lerp_angle(rotation.y, target_yaw, 8.0 * delta)
		if _is_crouching:
			var crouch_anim := "crouch" if _has_anim("crouch") else ("baixo" if _has_anim("baixo") else "walk")
			_play_anim(crouch_anim, 1.0)
		else:
			_play_anim("run" if _state == State.CHASE else "walk", 1.55 if _state == State.CHASE else 1.25)
	else:
		velocity.x = lerpf(velocity.x, 0.0, 8.0 * delta)
		velocity.z = lerpf(velocity.z, 0.0, 8.0 * delta)
		_play_anim("idle", 1.0)

	move_and_slide()
`

### godot/scripts/ennard_player.gd
`gdscript
extends CharacterBody3D

signal attack_landed(survivor_eliminated: bool)
signal hunter_vision_changed(is_on: bool)

const ENNARD_SCENE := preload("res://assets/ennard.glb")
const JUMPSCARE_SCENE := preload("res://assets/jumpscare.glb")

@export var walk_speed: float = 5.4
@export var sprint_speed: float = 9.2
@export var jump_velocity: float = 5.8
@export var gravity: float = 20.0
@export var base_sensitivity: float = 0.0022
@export var attack_range: float = 3.4
@export var hit_cooldown_time: float = 2.5
@export var miss_cooldown_time: float = 5.0

var head: Node3D
var camera: Camera3D
var hunter_light: SpotLight3D
var body_pivot: Node3D
var ennard_model: Node3D
var _anim_player: AnimationPlayer = null
var _skeleton: Skeleton3D = null
var _head_bone: int = -1
var _hip_bone: int = -1
var _idle_hip_local_z: float = 0.0
var _current_anim: String = ""
var _was_attacking: bool = false
var _door_pass_timer: float = 0.0
var _door_cooldown: float = 0.0
var _door_pass_dir: Vector3 = Vector3.ZERO
var _finisher_timer: float = 0.0
var _finisher_target: Node3D = null
var _finisher_j_root: Node3D = null
var _finisher_j_cam: Camera3D = null
var _finisher_j_light: SpotLight3D = null
var _finisher_elapsed: float = 0.0
var _finisher_base_fov: float = 55.0

var _cam_yaw: float = 0.0
var _pitch: float = 0.0
var _body_yaw: float = PI
var _vision_on: bool = true
var _third_person: bool = true
var _attack_cooldown: float = 0.0
var _attack_anim_timer: float = 0.0
var _lunge_timer: float = 0.0
var _miss_slow_timer: float = 0.0
var _attack_hit_checked: bool = false
var _attack_landed_hit: bool = false
var _bob_phase: float = 0.0
var _frozen: bool = false
var _shake_time: float = 0.0
var _shake_intensity: float = 0.0
var _slash_audio: AudioStreamPlayer

func _ready() -> void:
	_build_rig()
	_setup_audio()
	Input.set_mouse_mode(Input.MOUSE_MODE_CAPTURED)
	GameSettings.settings_changed.connect(_apply_settings)
	_apply_settings()
	emit_signal("hunter_vision_changed", _vision_on)

func _build_rig() -> void:
	var col := CollisionShape3D.new()
	col.name = "ColShape"
	var cap := CapsuleShape3D.new()
	cap.radius = 0.42
	cap.height = 2.1
	col.shape = cap
	col.position = Vector3(0.0, 1.05, 0.0)
	add_child(col)

	var ceil_ray := RayCast3D.new()
	ceil_ray.name = "CeilRay"
	ceil_ray.position = Vector3(0.0, 0.85, 0.0)
	ceil_ray.target_position = Vector3(0.0, 3.1, 0.0)
	ceil_ray.enabled = true
	add_child(ceil_ray)

	# Pivot do corpo gira livremente na direção das teclas WASD (estilo Roblox sem shift-lock)
	body_pivot = Node3D.new()
	body_pivot.rotation.y = _body_yaw
	add_child(body_pivot)

	# Modelo real do Ennard
	ennard_model = ENNARD_SCENE.instantiate() as Node3D
	ennard_model.scale = Vector3(0.85, 0.85, 0.85)
	ennard_model.rotation.y = 0.0
	body_pivot.add_child(ennard_model)

	var door_high := RayCast3D.new()
	door_high.name = "DoorHigh"
	door_high.position = Vector3(0.0, 3.55, 0.0)
	door_high.target_position = Vector3(0.0, 0.0, 1.15)
	door_high.enabled = true
	body_pivot.add_child(door_high)

	var door_mid := RayCast3D.new()
	door_mid.name = "DoorMid"
	door_mid.position = Vector3(0.0, 2.55, 0.0)
	door_mid.target_position = Vector3(0.0, 0.0, 1.15)
	door_mid.enabled = true
	body_pivot.add_child(door_mid)

	var door_low := RayCast3D.new()
	door_low.name = "DoorLow"
	door_low.position = Vector3(0.0, 0.75, 0.0)
	door_low.target_position = Vector3(0.0, 0.0, 1.15)
	door_low.enabled = true
	body_pivot.add_child(door_low)

	_anim_player = _find_anim_player(ennard_model)
	_skeleton = _find_skeleton(ennard_model)
	if _skeleton:
		_head_bone = _skeleton.find_bone("Head_jnt")
		_hip_bone = _skeleton.find_bone("R_Hip_jnt")
	if _anim_player:
		for anim_name in _anim_player.get_animation_list():
			var anim := _anim_player.get_animation(anim_name)
			if anim:
				var lower := anim_name.to_lower()
				if "idle" in lower or ("walk" in lower and not "crouch" in lower) or "run" in lower:
					anim.loop_mode = Animation.LOOP_LINEAR
				else:
					anim.loop_mode = Animation.LOOP_NONE
		_play_anim("idle", 1.0)
		_anim_player.advance(0.0)
	if _skeleton and _hip_bone != -1:
		_idle_hip_local_z = _get_bone_local_pos(_hip_bone).z
	_enable_red_eyes(ennard_model)

	head = Node3D.new()
	head.position = Vector3(0.0, 1.85, 0.0)
	add_child(head)

	camera = Camera3D.new()
	camera.fov = GameSettings.fov
	camera.near = 0.04
	camera.position = Vector3(0.0, 0.2, 2.75)
	head.add_child(camera)

	hunter_light = SpotLight3D.new()
	hunter_light.light_color = Color(1.0, 0.28, 0.22)
	hunter_light.light_energy = 14.0
	hunter_light.spot_range = 38.0
	hunter_light.spot_angle = 38.0
	hunter_light.shadow_enabled = GameSettings.shadow_quality > 0
	camera.add_child(hunter_light)

func _find_anim_player(node: Node) -> AnimationPlayer:
	if node is AnimationPlayer:
		return node
	for c in node.get_children():
		var f := _find_anim_player(c)
		if f:
			return f
	return null

func _find_skeleton(node: Node) -> Skeleton3D:
	if node is Skeleton3D:
		return node
	for c in node.get_children():
		var f := _find_skeleton(c)
		if f:
			return f
	return null

func _get_bone_local_pos(bone_idx: int) -> Vector3:
	if not _skeleton or bone_idx < 0:
		return Vector3.ZERO
	var world_pos := _skeleton.to_global(_skeleton.get_bone_global_pose(bone_idx).origin)
	return to_local(world_pos)

func _enable_red_eyes(node: Node) -> void:
	if node is MeshInstance3D:
		var m := node as MeshInstance3D
		if m.mesh:
			for i in range(m.mesh.get_surface_count()):
				var mat := m.get_active_material(i)
				if mat is StandardMaterial3D:
					var mn := mat.resource_name.to_lower()
					var nn := m.name.to_lower()
					if "eye" in mn or "olho" in mn or "pupil" in mn or "eye" in nn or "olho" in nn:
						var dup := mat.duplicate() as StandardMaterial3D
						dup.emission_enabled = true
						dup.emission = Color(1.0, 0.06, 0.04)
						dup.emission_energy_multiplier = 3.2
						m.set_surface_override_material(i, dup)
	for c in node.get_children():
		_enable_red_eyes(c)

func _play_anim(target: String, speed: float = 1.0, blend: float = 0.14) -> float:
	if not _anim_player:
		return 0.0
	var chosen := ""
	var list := _anim_player.get_animation_list()
	var t_low := target.to_lower()
	for a in list:
		if a.to_lower() == t_low:
			chosen = a
			break
	if chosen == "":
		for a in list:
			if t_low in a.to_lower():
				chosen = a
				break
	if chosen == "" and list.size() > 0:
		chosen = list[0]
	if chosen != "":
		var anim := _anim_player.get_animation(chosen)
		if _current_anim != chosen or not _anim_player.is_playing():
			_current_anim = chosen
			_anim_player.speed_scale = speed
			_anim_player.play(chosen, blend)
		return (anim.length / maxf(speed, 0.01)) if anim else 1.0
	return 0.0

func _setup_audio() -> void:
	_slash_audio = AudioStreamPlayer.new()
	var sr := 22050
	var dur := 0.16
	var count := int(sr * dur)
	var data := PackedByteArray()
	data.resize(count * 2)
	for i in range(count):
		var t := float(i) / float(sr)
		var env := pow(1.0 - float(i) / float(count), 1.6)
		var s := (sin(TAU * (240.0 - t * 900.0) * t) * 0.5 + randf_range(-0.4, 0.4)) * env
		var val := clampi(int(s * 32767.0), -32768, 32767)
		data[i * 2] = val & 0xFF
		data[i * 2 + 1] = (val >> 8) & 0xFF
	var wav := AudioStreamWAV.new()
	wav.format = AudioStreamWAV.FORMAT_16_BITS
	wav.mix_rate = sr
	wav.data = data
	_slash_audio.stream = wav
	add_child(_slash_audio)

func _apply_settings() -> void:
	if camera:
		camera.fov = GameSettings.fov
	if hunter_light:
		hunter_light.shadow_enabled = GameSettings.shadow_quality > 0

func make_active() -> void:
	if camera:
		camera.current = true

func set_frozen(frozen: bool) -> void:
	_frozen = frozen
	if frozen:
		velocity = Vector3.ZERO

func _toggle_camera_view() -> void:
	_third_person = not _third_person
	if _third_person:
		head.position = Vector3(0.45, 1.85, 0.0)
		camera.position = Vector3(0.0, 0.2, 2.75)
		if _skeleton and _head_bone != -1:
			_skeleton.set_bone_pose_scale(_head_bone, Vector3.ONE)
	else:
		head.position = Vector3(0.0, 1.62, -0.15)
		camera.position = Vector3.ZERO
		if _skeleton and _head_bone != -1:
			_skeleton.set_bone_pose_scale(_head_bone, Vector3(0.001, 0.001, 0.001))

func _unhandled_input(event: InputEvent) -> void:
	if _frozen or _door_pass_timer > 0.0 or _finisher_timer > 0.0:
		return

	if event is InputEventMouseMotion and Input.get_mouse_mode() == Input.MOUSE_MODE_CAPTURED:
		var sens := base_sensitivity * GameSettings.mouse_sensitivity
		var y_sign := -1.0 if GameSettings.invert_y else 1.0
		_cam_yaw -= event.relative.x * sens
		_pitch = clampf(_pitch - event.relative.y * sens * y_sign, deg_to_rad(-65.0), deg_to_rad(55.0))
		head.rotation = Vector3(_pitch, _cam_yaw, 0.0)

	if event.is_action_pressed("flashlight"):
		_vision_on = not _vision_on
		if hunter_light:
			hunter_light.visible = _vision_on
		emit_signal("hunter_vision_changed", _vision_on)

	if event is InputEventKey and event.pressed and not event.echo and event.keycode == KEY_V:
		_toggle_camera_view()

	if event is InputEventMouseButton and event.pressed and event.button_index == MOUSE_BUTTON_LEFT:
		_try_attack()

func _try_attack() -> void:
	if _attack_cooldown > 0.0:
		return
	var atk_len := _play_anim("attack", 1.45)
	_attack_anim_timer = maxf(atk_len, 1.0)
	_attack_cooldown = hit_cooldown_time
	_lunge_timer = 0.65
	_was_attacking = true
	_attack_hit_checked = false
	_attack_landed_hit = false

	if _slash_audio:
		_slash_audio.volume_db = linear_to_db(maxf(0.0001, GameSettings.sfx_volume))
		_slash_audio.play()

	_shake_intensity = 0.05
	_shake_time = 0.16
	_check_attack_hit()

func _check_attack_hit() -> void:
	if _attack_hit_checked:
		return
	var fwd := Vector3(sin(_body_yaw), 0.0, cos(_body_yaw))

	var hit_origin := global_position + fwd * 1.35
	if _skeleton and _head_bone != -1:
		var head_w := _skeleton.to_global(_skeleton.get_bone_global_pose(_head_bone).origin)
		hit_origin = hit_origin.lerp(head_w, 0.5)

	var survivors := get_tree().get_nodes_in_group("survivors")
	var best_target: Node3D = null
	var best_dist := attack_range
	for s in survivors:
		if not is_instance_valid(s) or not s.has_method("take_hit"):
			continue
		if s.get("eliminated"):
			continue
		# Distância horizontal para não errar por diferença de altura
		var d_center := Vector2(s.global_position.x - hit_origin.x, s.global_position.z - hit_origin.z).length()
		var d_body := Vector2(s.global_position.x - global_position.x, s.global_position.z - global_position.z).length()
		var d := minf(d_center, d_body)
		if d <= best_dist:
			best_dist = d
			best_target = s

	if best_target:
		_attack_hit_checked = true
		_attack_landed_hit = true
		_attack_cooldown = hit_cooldown_time
		var eliminated: bool = best_target.take_hit(global_position)
		if eliminated:
			_start_finisher_jumpscare(best_target)
		else:
			_shake_intensity = 0.09
			_shake_time = 0.22
		emit_signal("attack_landed", eliminated)

func _find_camera_in(node: Node) -> Camera3D:
	if node is Camera3D:
		return node
	for c in node.get_children():
		var f := _find_camera_in(c)
		if f:
			return f
	return null

func _start_finisher_jumpscare(target: Node3D) -> void:
	_finisher_target = target
	_finisher_elapsed = 0.0
	_lunge_timer = 0.0
	_attack_anim_timer = 0.0
	_was_attacking = false
	velocity = Vector3.ZERO

	var scene_root := get_tree().current_scene
	if scene_root and scene_root.has_method("set_jumpscare_fx"):
		scene_root.set_jumpscare_fx(0.0, 0.0, 0.0)
	# Posiciona o Ennard na distância exata do alcance da mordida do jumpscare
	var to_target := target.global_position - global_position
	to_target.y = 0.0
	if to_target.length() > 0.05:
		var dir := to_target.normalized()
		_body_yaw = atan2(dir.x, dir.z)
		if body_pivot:
			body_pivot.rotation.y = _body_yaw
		global_position = target.global_position - dir * 1.65
		target.rotation.y = atan2(-dir.x, -dir.z)

	if _third_person:
		# Em 3a pessoa: mantém o rig real do Dante visível e tocando Dante_Hit enquanto o Ennard faz o jumpscare nele
		target.visible = true
		if target.has_method("_play_anim"):
			target._play_anim("Dante_Hit", 1.2, 0.05)
		var j_len := _play_anim("jumpscare", 1.15, 0.05)
		_finisher_timer = maxf(j_len, 4.2)
		_shake_intensity = 0.07
		_shake_time = 0.5
	else:
		# Em 1a pessoa: mantém o rig real do Dante e toca o jumpscare.glb com a câmera do sobrevivente
		ennard_model.visible = false
		target.visible = true
		if target.has_method("_play_anim"):
			target._play_anim("Dante_Hit", 1.2, 0.05)
		_finisher_j_root = JUMPSCARE_SCENE.instantiate() as Node3D
		get_tree().current_scene.add_child(_finisher_j_root)
		_finisher_j_root.global_position = global_position
		_finisher_j_root.rotation.y = _body_yaw
		_finisher_j_root.scale = Vector3(0.85, 0.85, 0.85)

		_finisher_j_cam = _find_camera_in(_finisher_j_root)
		if _finisher_j_cam:
			_finisher_base_fov = _finisher_j_cam.fov
			_finisher_j_cam.current = true
			_finisher_j_light = SpotLight3D.new()
			_finisher_j_light.light_color = Color(1.0, 0.8, 0.74)
			_finisher_j_light.light_energy = 7.5
			_finisher_j_light.spot_range = 9.0
			_finisher_j_light.spot_angle = 44.0
			_finisher_j_cam.add_child(_finisher_j_light)

		var j_anim := _find_anim_player(_finisher_j_root)
		if j_anim and j_anim.get_animation_list().size() > 0:
			var aname := j_anim.get_animation_list()[0]
			var a := j_anim.get_animation(aname)
			if a:
				a.loop_mode = Animation.LOOP_NONE
			_finisher_timer = a.length if a else 4.8
			j_anim.play(aname)
		else:
			_finisher_timer = 4.8

func _end_finisher_jumpscare() -> void:
	var scene_root := get_tree().current_scene
	if scene_root and scene_root.has_method("set_jumpscare_fx"):
		scene_root.set_jumpscare_fx(0.0, 0.0, 0.0)
	# Posiciona o Ennard na distância exata do alcance da mordida do jumpscare
	if _finisher_j_root and is_instance_valid(_finisher_j_root):
		_finisher_j_root.queue_free()
	_finisher_j_root = null
	_finisher_j_cam = null
	_finisher_j_light = null
	ennard_model.visible = true
	if camera:
		camera.current = true
	if _finisher_target and is_instance_valid(_finisher_target) and _finisher_target.has_method("finish_elimination"):
		_finisher_target.finish_elimination()
	_finisher_target = null
	_play_anim("idle", 1.0, 0.05)

func _physics_process(delta: float) -> void:
	if _attack_cooldown > 0.0:
		_attack_cooldown -= delta
	if _attack_anim_timer > 0.0:
		_attack_anim_timer -= delta
	if _miss_slow_timer > 0.0:
		_miss_slow_timer -= delta
	if _door_cooldown > 0.0:
		_door_cooldown -= delta

	var cam_base := Vector3(0.0, 0.2, 2.75) if _third_person else Vector3.ZERO
	if _shake_time > 0.0:
		_shake_time -= delta
		camera.position = cam_base + Vector3(
			randf_range(-_shake_intensity, _shake_intensity),
			randf_range(-_shake_intensity, _shake_intensity),
			0.0
		)

	if _frozen:
		return

	if _finisher_timer > 0.0:
		_finisher_timer -= delta
		_finisher_elapsed += delta
		if _finisher_j_cam and is_instance_valid(_finisher_j_cam):
			var trauma := clampf(1.0 - _finisher_elapsed * 0.25, 0.35, 1.0)
			_finisher_j_cam.h_offset = randf_range(-0.08, 0.08) * trauma
			_finisher_j_cam.v_offset = randf_range(-0.08, 0.08) * trauma
			_finisher_j_cam.fov = lerpf(_finisher_j_cam.fov, _finisher_base_fov - 12.0, 8.0 * delta)
			_finisher_j_cam.rotation.z = sin(_finisher_elapsed * 7.5) * 0.07 * trauma
		if _finisher_j_light and is_instance_valid(_finisher_j_light):
			var imp := (0.35 if int(_finisher_elapsed * 24.0) % 2 == 1 else 1.2) if _finisher_elapsed < 0.22 else 1.0
			_finisher_j_light.light_energy = 7.5 * imp
		var scene_root := get_tree().current_scene
		if scene_root and scene_root.has_method("set_jumpscare_fx"):
			var t_anim := _finisher_elapsed * (1.15 if _third_person else 1.0)
			var blood_a := 1.0 if t_anim >= 1.35 else 0.0
			var black_a := clampf((t_anim - 3.65) / 0.40, 0.0, 1.0) if (not _third_person and t_anim >= 3.65) else 0.0
			scene_root.set_jumpscare_fx(0.0, blood_a, black_a)
		if _finisher_timer <= 0.0:
			_end_finisher_jumpscare()
		return

	if not is_on_floor():
		velocity.y -= gravity * delta
	elif Input.is_action_just_pressed("jump") and _lunge_timer <= 0.0:
		velocity.y = jump_velocity

	var input_dir := Input.get_vector("move_left", "move_right", "move_forward", "move_backward")
	var cam_basis := Basis(Vector3.UP, _cam_yaw)
	var direction := (cam_basis * Vector3(input_dir.x, 0.0, input_dir.y)).normalized()
	var ceil_ray := get_node_or_null("CeilRay") as RayCast3D
	var door_high := body_pivot.get_node_or_null("DoorHigh") as RayCast3D
	var door_mid := body_pivot.get_node_or_null("DoorMid") as RayCast3D
	var door_low := body_pivot.get_node_or_null("DoorLow") as RayCast3D
	var col_shape := get_node_or_null("ColShape") as CollisionShape3D

	# Inicia sequência travada de passagem por porta baixa apenas quando está fora de batentes
	if _door_pass_timer <= 0.0 and _door_cooldown <= 0.0 and not _was_attacking and direction.length() > 0.1:
		var under_ceil := ceil_ray != null and ceil_ray.is_colliding()
		var low_blocked := door_low != null and door_low.is_colliding()
		var hit_ray: RayCast3D = null
		if not under_ceil and not low_blocked:
			if door_mid != null and door_mid.is_colliding():
				hit_ray = door_mid
			elif door_high != null and door_high.is_colliding():
				hit_ray = door_high
		if hit_ray != null:
			var n := hit_ray.get_collision_normal()
			n.y = 0.0
			var fwd_body := Vector3(sin(_body_yaw), 0.0, cos(_body_yaw))
			if n.length() > 0.1 and absf(n.normalized().dot(fwd_body.normalized())) > 0.35:
				_door_pass_dir = -n.normalized()
			else:
				_door_pass_dir = fwd_body.normalized()
			# Alinha o Ennard reto com a parede/porta
			_body_yaw = atan2(_door_pass_dir.x, _door_pass_dir.z)
			body_pivot.rotation.y = _body_yaw
			var crouch_len := _play_anim("crouch_walk", 0.7, 0.06)
			_door_pass_timer = crouch_len if crouch_len > 0.1 else 0.9
			if col_shape and col_shape.shape is CapsuleShape3D:
				var cap := col_shape.shape as CapsuleShape3D
				cap.height = 1.25
				col_shape.position.y = 0.625

	var crouching := _door_pass_timer > 0.0 or Input.is_key_pressed(KEY_CTRL) or (ceil_ray != null and ceil_ray.is_colliding())
	if col_shape and col_shape.shape is CapsuleShape3D:
		var cap := col_shape.shape as CapsuleShape3D
		cap.height = 1.25 if crouching else 2.1
		cap.radius = 0.24 if _door_pass_timer > 0.0 else 0.42
		col_shape.position.y = 0.625 if crouching else 1.05

	var sprinting := Input.is_action_pressed("sprint") and direction.length() > 0.1 and _miss_slow_timer <= 0.0 and not crouching
	var target_speed := sprint_speed if sprinting else (walk_speed * 0.68 if crouching else walk_speed)
	if _miss_slow_timer > 0.0:
		target_speed = walk_speed * 0.38

	if _door_pass_timer > 0.0:
		_door_pass_timer -= delta
		# Jogador não controla durante a passagem: Ennard atravessa reto para o outro lado
		velocity.x = _door_pass_dir.x * 4.0
		velocity.z = _door_pass_dir.z * 4.0
		# Se ainda está embaixo do batente quando o timer zera, continua avançando até sair
		if _door_pass_timer <= 0.0:
			if ceil_ray != null and ceil_ray.is_colliding():
				_door_pass_timer = 0.08
			else:
				_door_cooldown = 1.8
	elif _lunge_timer > 0.0:
		_lunge_timer -= delta
		_check_attack_hit()
		if _lunge_timer <= 0.0 and not _attack_landed_hit:
			_miss_slow_timer = 2.2
			_attack_anim_timer = maxf(_attack_anim_timer, 1.35)
			_attack_cooldown = miss_cooldown_time
			if _anim_player:
				_anim_player.speed_scale = 0.72

	if _door_pass_timer > 0.0:
		pass
	elif _was_attacking and _attack_anim_timer > 0.0:
		velocity.x = lerpf(velocity.x, 0.0, 8.0 * delta)
		velocity.z = lerpf(velocity.z, 0.0, 8.0 * delta)
		_check_attack_hit()
	elif direction:
		velocity.x = lerpf(velocity.x, direction.x * target_speed, 14.0 * delta)
		velocity.z = lerpf(velocity.z, direction.z * target_speed, 14.0 * delta)
		_body_yaw = lerp_angle(_body_yaw, atan2(direction.x, direction.z), 12.0 * delta)
		if body_pivot:
			body_pivot.rotation.y = _body_yaw
	else:
		velocity.x = lerpf(velocity.x, 0.0, 14.0 * delta)
		velocity.z = lerpf(velocity.z, 0.0, 14.0 * delta)

	move_and_slide()

	# A câmera segue o osso real da cabeça em todas as animações (idle, walk, run e attack)
	var base_head := Vector3(0.45, 1.85, 0.0) if _third_person else Vector3(0.0, 1.62, -0.15)
	if _skeleton and _head_bone != -1:
		# Esconde a cabeça só em 1a pessoa para nunca tampar a visão
		_skeleton.set_bone_pose_scale(_head_bone, Vector3.ONE if _third_person else Vector3(0.001, 0.001, 0.001))
		var head_local := _get_bone_local_pos(_head_bone)
		var target_head := (head_local + Vector3(0.45, 0.25, 0.0)) if _third_person else (head_local + Vector3(0.0, 0.05, -0.14))
		head.position = head.position.lerp(target_head, 18.0 * delta)
	else:
		head.position = head.position.lerp(base_head, 16.0 * delta)

	var horiz := Vector2(velocity.x, velocity.z).length()
	if _door_pass_timer > 0.0:
		pass
	elif _attack_anim_timer <= 0.0:
		if _was_attacking:
			_was_attacking = false
			# Antes de voltar para idle/run, move o corpo físico para onde o ataque parou
			# e troca a animação sem blend (0.0) para não dar TP para trás!
			if _skeleton and _hip_bone != -1:
				var hip_local := _get_bone_local_pos(_hip_bone)
				var forward_offset := Vector2(hip_local.x, hip_local.z).length()
				if forward_offset > 0.05:
					var fwd := Vector3(sin(_body_yaw), 0.0, cos(_body_yaw))
					move_and_collide(fwd * forward_offset)
			head.position = base_head
			_play_anim("run" if (horiz > 0.4 and sprinting) else ("walk" if horiz > 0.4 else "idle"), 1.0, 0.0)
			if _anim_player:
				_anim_player.advance(0.0)
		elif horiz > 0.4:
			if crouching:
				_play_anim("crouch", 1.15)
			else:
				_play_anim("run" if sprinting else "walk", 1.5 if sprinting else 1.2)
		else:
			_play_anim("crouch" if crouching else "idle", 0.25 if crouching else 1.0)

	if _shake_time <= 0.0 and _lunge_timer <= 0.0:
		if not _third_person and horiz > 0.4:
			_bob_phase += delta * (11.5 if sprinting else 8.0)
			camera.position.y = sin(_bob_phase) * 0.03
			camera.position.x = cos(_bob_phase * 0.5) * 0.015
			camera.position.z = lerpf(camera.position.z, 0.0, 10.0 * delta)
		else:
			camera.position = camera.position.lerp(cam_base, 10.0 * delta)
`

### godot/scripts/survivor_ai.gd
`gdscript
extends CharacterBody3D

signal eliminated_signal(survivor: Node)

const DANTE_SCENE := preload("res://assets/dante.glb")

@export var patrol_speed: float = 3.0
@export var flee_speed: float = 6.0
@export var danger_distance: float = 20.0
@export var gravity: float = 20.0
@export var max_hits: int = 4

var eliminated: bool = false
var _hits: int = 0
var _hunter: Node3D = null
var _nav_agent: NavigationAgent3D
var _dante_model: Node3D
var _anim_player: AnimationPlayer = null
var _current_anim: String = ""
var _flashlight: SpotLight3D
var _flee_repath_timer: float = 0.0
var _panic_boost_timer: float = 0.0
var _hit_anim_timer: float = 0.0
var _is_fleeing: bool = false
var _frozen: bool = false

const WAYPOINTS: Array[Vector3] = [
	Vector3(0.0, 0.5, -2.5),
	Vector3(-18.0, 0.5, -14.0),
	Vector3(18.0, 0.5, -14.0),
	Vector3(-22.0, 0.5, -36.0),
	Vector3(22.0, 0.5, -36.0),
	Vector3(0.0, 0.5, -42.0),
	Vector3(-12.0, 0.5, -52.0),
	Vector3(12.0, 0.5, -52.0),
]

func _ready() -> void:
	add_to_group("survivors")
	_build_visual_and_collision()
	_pick_patrol_point()

func set_hunter(h: Node3D) -> void:
	_hunter = h

func set_frozen(frozen: bool) -> void:
	_frozen = frozen
	if frozen:
		velocity = Vector3.ZERO

func _build_visual_and_collision() -> void:
	var col := CollisionShape3D.new()
	col.name = "ColShape"
	var cap := CapsuleShape3D.new()
	cap.radius = 0.34
	cap.height = 1.78
	col.shape = cap
	col.position = Vector3(0.0, 0.89, 0.0)
	add_child(col)

	_dante_model = DANTE_SCENE.instantiate() as Node3D
	_dante_model.scale = Vector3(0.36, 0.36, 0.36)
	add_child(_dante_model)

	_anim_player = _find_anim_player(_dante_model)
	if _anim_player:
		for anim_name in _anim_player.get_animation_list():
			var anim := _anim_player.get_animation(anim_name)
			if anim:
				var lower := anim_name.to_lower()
				if "idle" in lower or "walk" in lower or "run" in lower:
					anim.loop_mode = Animation.LOOP_LINEAR
				else:
					anim.loop_mode = Animation.LOOP_NONE
		_play_anim("Dante_Idle", 1.6)

	# Lanterna na mão do sobrevivente para ser visível no escuro
	_flashlight = SpotLight3D.new()
	_flashlight.light_color = Color(1.0, 0.94, 0.82)
	_flashlight.light_energy = 10.0
	_flashlight.spot_range = 24.0
	_flashlight.spot_angle = 26.0
	_flashlight.shadow_enabled = false
	_flashlight.position = Vector3(0.22, 1.25, 0.25)
	_flashlight.rotation_degrees = Vector3(-5.0, 180.0, 0.0)
	add_child(_flashlight)

	_nav_agent = NavigationAgent3D.new()
	_nav_agent.path_desired_distance = 0.9
	_nav_agent.target_desired_distance = 1.4
	add_child(_nav_agent)

func _find_anim_player(node: Node) -> AnimationPlayer:
	if node is AnimationPlayer:
		return node
	for c in node.get_children():
		var f := _find_anim_player(c)
		if f:
			return f
	return null

func _play_anim(target: String, speed: float = 1.0, blend: float = 0.14) -> float:
	if not _anim_player:
		return 0.0
	var chosen := ""
	var list := _anim_player.get_animation_list()
	var t_low := target.to_lower()
	for a in list:
		if a.to_lower() == t_low:
			chosen = a
			break
	if chosen == "":
		for a in list:
			if t_low in a.to_lower():
				chosen = a
				break
	if chosen == "" and list.size() > 0:
		chosen = list[0]
	if chosen != "":
		var anim := _anim_player.get_animation(chosen)
		if _current_anim != chosen or not _anim_player.is_playing():
			_current_anim = chosen
			_anim_player.speed_scale = speed
			_anim_player.play(chosen, blend)
		return (anim.length / maxf(speed, 0.01)) if anim else 1.0
	return 0.0

func _pick_patrol_point() -> void:
	if _nav_agent:
		_nav_agent.target_position = WAYPOINTS[randi() % WAYPOINTS.size()]

func _pick_flee_point() -> void:
	if not _hunter or not _nav_agent:
		_pick_patrol_point()
		return
	var best_pt := WAYPOINTS[0]
	var best_dist := -1.0
	for wp in WAYPOINTS:
		var d := wp.distance_to(_hunter.global_position)
		if d > best_dist:
			best_dist = d
			best_pt = wp
	_nav_agent.target_position = best_pt

func take_hit(from_pos: Vector3) -> bool:
	if eliminated:
		return false
	_hits += 1
	_panic_boost_timer = 1.4

	if _is_fleeing:
		var len_extra := _play_anim("Dante_Extra", 2.65, 0.06)
		_hit_anim_timer = maxf(len_extra, 0.8)
	else:
		var len_hit := _play_anim("Dante_Hit", 2.0, 0.06)
		_hit_anim_timer = maxf(len_hit, 0.65)

	var push := global_position - from_pos
	push.y = 0.0
	if push.length() > 0.01:
		velocity += push.normalized() * 6.0

	_pick_flee_point()

	if _hits >= max_hits:
		eliminated = true
		_frozen = true
		velocity = Vector3.ZERO
		var col := get_node_or_null("ColShape") as CollisionShape3D
		if col:
			col.set_deferred("disabled", true)
		return true
	return false

func finish_elimination() -> void:
	emit_signal("eliminated_signal", self)
	queue_free()

func _physics_process(delta: float) -> void:
	if eliminated or _frozen or not _nav_agent:
		return

	if not is_on_floor():
		velocity.y -= gravity * delta

	if _panic_boost_timer > 0.0:
		_panic_boost_timer -= delta
	if _hit_anim_timer > 0.0:
		_hit_anim_timer -= delta

	var fleeing := false
	if _hunter:
		var d := global_position.distance_to(_hunter.global_position)
		if d < danger_distance:
			fleeing = true
			_flee_repath_timer -= delta
			if _flee_repath_timer <= 0.0:
				_flee_repath_timer = 0.9
				_pick_flee_point()
	_is_fleeing = fleeing

	if _nav_agent.is_navigation_finished():
		if fleeing:
			_pick_flee_point()
		else:
			_pick_patrol_point()

	var target := _nav_agent.get_next_path_position()
	var dir := target - global_position
	dir.y = 0.0

	var spd := flee_speed if fleeing else patrol_speed
	if _hit_anim_timer > 0.0:
		spd *= 0.55
	elif _panic_boost_timer > 0.0:
		spd *= 1.22

	if dir.length() > 0.2:
		dir = dir.normalized()
		velocity.x = lerpf(velocity.x, dir.x * spd, 8.0 * delta)
		velocity.z = lerpf(velocity.z, dir.z * spd, 8.0 * delta)
		var target_yaw := atan2(dir.x, dir.z)
		rotation.y = lerp_angle(rotation.y, target_yaw, 8.0 * delta)
		if _hit_anim_timer <= 0.0:
			_play_anim("Dante_Run" if fleeing else "Dante_Walk", 2.25 if fleeing else 1.95)
	else:
		velocity.x = lerpf(velocity.x, 0.0, 8.0 * delta)
		velocity.z = lerpf(velocity.z, 0.0, 8.0 * delta)
		if _hit_anim_timer <= 0.0:
			_play_anim("Dante_Idle", 1.6)

	move_and_slide()
`

### godot/scripts/blood_vignette.gdshader
`glsl
shader_type canvas_item;

uniform float blood_amount : hint_range(0.0, 1.0) = 0.0;
uniform float pulse_speed = 3.2;

float hash(vec2 p) {
	return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453123);
}

float noise(vec2 p) {
	vec2 i = floor(p);
	vec2 f = fract(p);
	f = f * f * (3.0 - 2.0 * f);
	float a = hash(i);
	float b = hash(i + vec2(1.0, 0.0));
	float c = hash(i + vec2(0.0, 1.0));
	float d = hash(i + vec2(1.0, 1.0));
	return mix(mix(a, b, f.x), mix(c, d, f.x), f.y);
}

void fragment() {
	if (blood_amount <= 0.001) {
		COLOR = vec4(0.0);
	} else {
		vec2 uv = UV - 0.5;
		float dist = length(uv * vec2(1.0, 1.15));
		float n = noise(UV * 7.5) * 0.14 + noise(UV * 18.0) * 0.07;
		float pulse = 0.88 + 0.12 * sin(TIME * pulse_speed * (0.6 + blood_amount));
		float edge = smoothstep(0.62 - blood_amount * 0.34, 0.92 - blood_amount * 0.22, dist + n);
		float alpha = clamp(edge * blood_amount * 0.92 * pulse, 0.0, 0.88);
		vec3 col = mix(vec3(0.42, 0.01, 0.01), vec3(0.78, 0.03, 0.02), n * 3.0);
		COLOR = vec4(col, alpha);
	}
}
`

### godot/scripts/title_gradient.gdshader
`glsl
shader_type canvas_item;

uniform float line_height = 78.0;
varying float local_y;

void vertex() {
	local_y = VERTEX.y;
}

void fragment() {
	float t = clamp(local_y / line_height, 0.0, 1.0);
	vec3 top_col = mix(vec3(0.80, 0.0, 0.0), vec3(0.64, 0.0, 0.0), clamp(t / 0.52, 0.0, 1.0));
	vec3 bot_col = mix(vec3(1.0), vec3(0.93), clamp((t - 0.53) / 0.47, 0.0, 1.0));
	vec3 grad = t < 0.525 ? top_col : bot_col;
	COLOR.rgb *= grad;
}
`

### tools/export_ennard_all.py
`python
import bpy
import os
from mathutils import Vector

ROOT = r"C:\Users\user\Documents\He Chase Then"
ENNARD_DIR = r"C:\Users\user\Documents\Ennard"
OUT = os.path.join(ROOT, "godot", "assets", "ennard.glb")

scene = bpy.context.scene
rig = bpy.data.objects.get("RIG_Ennard")
mesh = bpy.data.objects.get("RIG_Ennard.007")
assert rig and mesh, "Ennard rig/mesh not found"

for old_name in ("walk", "run", "crouch_walk", "duck_door_v4", "wake_up", "Ennard_Levantar_v3"):
    old = bpy.data.actions.get(old_name)
    if old:
        bpy.data.actions.remove(old)

def append_action(filepath, action_name):
    with bpy.data.libraries.load(filepath, link=False) as (data_from, data_to):
        if action_name in data_from.actions:
            data_to.actions = [action_name]
        else:
            raise RuntimeError(f"Action '{action_name}' not found in {filepath}")
    return data_to.actions[0]

walk_act = append_action(os.path.join(ENNARD_DIR, "Walk.blend"), "walk")
walk_act.name = "walk"

run_act = append_action(os.path.join(ENNARD_DIR, "Run.blend"), "run")
run_act.name = "run"

crouch_act = append_action(os.path.join(ENNARD_DIR, "WalkBaixo.blend"), "duck_door_v4")
crouch_act.name = "crouch_walk"

wake_act = append_action(os.path.join(ENNARD_DIR, "WakeUp.blend"), "Ennard_Levantar_v3")
wake_act.name = "wake_up"

WANT = {
    "idle": "idle",
    "wake_up": "wake_up",
    "walk": "walk",
    "run": "run",
    "crouch_walk": "crouch_walk",
    "attack_v2": "attack",
    "jumpscare": "jumpscare",
}

kept = []
for src_name, dst_name in WANT.items():
    act = bpy.data.actions.get(src_name)
    if act:
        act.name = dst_name
        kept.append(act)
        print("KEPT_ACTION:", dst_name, "frames:", act.frame_range[:])
    else:
        print("MISSING_ACTION:", src_name)

for act in list(bpy.data.actions):
    if act not in kept:
        bpy.data.actions.remove(act)

if not rig.animation_data:
    rig.animation_data_create()
rig.animation_data.action = bpy.data.actions.get("idle")
for tr in list(rig.animation_data.nla_tracks):
    rig.animation_data.nla_tracks.remove(tr)

for act in kept:
    tr = rig.animation_data.nla_tracks.new()
    tr.name = act.name
    f_start = int(act.frame_range[0])
    strip = tr.strips.new(act.name, f_start, act)
    strip.name = act.name

scene.render.fps = 60
scene.frame_set(1)

deps = bpy.context.evaluated_depsgraph_get()
ev = mesh.evaluated_get(deps)
corners = [ev.matrix_world @ Vector(c) for c in ev.bound_box]
cx = (min(c.x for c in corners) + max(c.x for c in corners)) * 0.5
cy = (min(c.y for c in corners) + max(c.y for c in corners)) * 0.5
min_z = min(c.z for c in corners)

rig.location.x -= cx
rig.location.y -= cy
rig.location.z -= min_z
bpy.context.view_layer.update()

rig.hide_set(False)
rig.hide_viewport = False
mesh.hide_set(False)
mesh.hide_viewport = False
bpy.context.view_layer.update()

bpy.ops.object.select_all(action='DESELECT')
rig.select_set(True)
mesh.select_set(True)
bpy.context.view_layer.objects.active = rig

os.makedirs(os.path.dirname(OUT), exist_ok=True)
bpy.ops.export_scene.gltf(
    filepath=OUT,
    export_format='GLB',
    use_selection=True,
    export_animations=True,
    export_frame_range=False,
    export_anim_slide_to_zero=True,
    export_animation_mode='NLA_TRACKS',
    export_nla_strips=True,
    export_nla_strips_merged_animation_name='',
    export_apply=False,
    export_yup=True,
    export_texcoords=True,
    export_normals=True,
    export_skins=True,
    export_materials='EXPORT',
    export_cameras=False,
    export_lights=False,
    export_extras=False,
    export_optimize_animation_size=False,
)
print("EXPORTED_ALL:", OUT, os.path.getsize(OUT))
`

### tools/export_jumpscare.py
`python
import bpy
import os
from mathutils import Vector

OUT = r"C:\Users\user\Documents\He Chase Then\godot\assets\jumpscare.glb"

scene = bpy.context.scene
rig = bpy.data.objects.get("RIG_Ennard")
mesh = bpy.data.objects.get("RIG_Ennard.007")
cam = bpy.data.objects.get("FP_Camera")
assert rig and mesh and cam, "RIG_Ennard, RIG_Ennard.007 or FP_Camera not found"

# Set jumpscare action on rig
j_act = bpy.data.actions.get("jumpscare")
assert j_act, "jumpscare action not found"
if not rig.animation_data:
    rig.animation_data_create()
rig.animation_data.action = j_act

f_start = int(j_act.frame_range[0])
f_end = int(j_act.frame_range[1])
scene.frame_start = f_start
scene.frame_end = f_end
scene.render.fps = 60

# Compute Ennard bounds at frame 1 FIRST so we can offset both rig and baked camera
scene.frame_set(f_start)
deps = bpy.context.evaluated_depsgraph_get()
ev = mesh.evaluated_get(deps)
corners = [ev.matrix_world @ Vector(c) for c in ev.bound_box]
cx = (min(c.x for c in corners) + max(c.x for c in corners)) * 0.5
cy = (min(c.y for c in corners) + max(c.y for c in corners)) * 0.5
min_z = min(c.z for c in corners)
offset = Vector((cx, cy, min_z))

# Bake FP_Camera world transform to a standalone camera so constraints (TrackTo)
# and parent motion (PLAYER_Root -> PLAYER_Eye) are preserved cleanly in glTF.
baked_cam_data = cam.data.copy()
baked_cam = bpy.data.objects.new("JumpscareCamera", baked_cam_data)
scene.collection.objects.link(baked_cam)
baked_cam.rotation_mode = 'QUATERNION'

for f in range(f_start, f_end + 1):
    scene.frame_set(f)
    mw = cam.matrix_world.copy()
    loc, rot, _ = mw.decompose()
    baked_cam.location = loc - offset
    baked_cam.rotation_quaternion = rot
    baked_cam.keyframe_insert(data_path="location", frame=f)
    baked_cam.keyframe_insert(data_path="rotation_quaternion", frame=f)

rig.location.x -= cx
rig.location.y -= cy
rig.location.z -= min_z

rig.hide_set(False)
rig.hide_viewport = False
mesh.hide_set(False)
mesh.hide_viewport = False
baked_cam.hide_set(False)
baked_cam.hide_viewport = False
bpy.context.view_layer.update()

bpy.ops.object.select_all(action='DESELECT')
rig.select_set(True)
mesh.select_set(True)
baked_cam.select_set(True)
bpy.context.view_layer.objects.active = rig

os.makedirs(os.path.dirname(OUT), exist_ok=True)
bpy.ops.export_scene.gltf(
    filepath=OUT,
    export_format='GLB',
    use_selection=True,
    export_animations=True,
    export_frame_range=True,
    export_anim_slide_to_zero=True,
    export_animation_mode='SCENE',
    export_apply=False,
    export_yup=True,
    export_texcoords=True,
    export_normals=True,
    export_skins=True,
    export_materials='EXPORT',
    export_cameras=True,
    export_lights=False,
    export_extras=False,
    export_optimize_animation_size=False,
)
print("EXPORTED_JUMPSCARE:", OUT, os.path.getsize(OUT))

# Merge all glTF animations (camera + Ennard rig) into a single 'jumpscare'
# animation so Godot's AnimationPlayer plays both together.
import struct, json
with open(OUT, 'rb') as f:
    magic, version, total_len = struct.unpack('<III', f.read(12))
    json_len, json_type = struct.unpack('<II', f.read(8))
    json_bytes = f.read(json_len)
    bin_header = f.read(8)
    bin_bytes = f.read()

gltf = json.loads(json_bytes.decode('utf-8'))
anims = gltf.get('animations', [])
if len(anims) > 1:
    merged_samplers = []
    merged_channels = []
    for a in anims:
        base = len(merged_samplers)
        merged_samplers.extend(a.get('samplers', []))
        for ch in a.get('channels', []):
            ch_copy = dict(ch)
            ch_copy['sampler'] = ch['sampler'] + base
            merged_channels.append(ch_copy)
    gltf['animations'] = [{
        'name': 'jumpscare',
        'samplers': merged_samplers,
        'channels': merged_channels,
    }]
    new_json = json.dumps(gltf, separators=(',', ':')).encode('utf-8')
    pad = (4 - (len(new_json) % 4)) % 4
    new_json += b' ' * pad
    new_total = 12 + 8 + len(new_json) + 8 + len(bin_bytes)
    with open(OUT, 'wb') as f:
        f.write(struct.pack('<III', magic, version, new_total))
        f.write(struct.pack('<II', len(new_json), json_type))
        f.write(new_json)
        f.write(bin_header)
        f.write(bin_bytes)
    print("MERGED_ANIMATIONS:", len(merged_channels), "channels into 'jumpscare'")
`

### tools/export_dante.py
`python
import bpy
import os
from mathutils import Vector

OUT = r"C:\Users\user\Documents\He Chase Then\godot\assets\dante.glb"

scene = bpy.context.scene
rig = bpy.data.objects.get("Bip01")
mesh = bpy.data.objects.get("s_danteDark_ingame")
assert rig and mesh, "Bip01 or s_danteDark_ingame not found"

WANT = ["Dante_Idle", "Dante_Walk", "Dante_Run", "Dante_Extra", "Dante_Hit"]
kept = []
for name in WANT:
    act = bpy.data.actions.get(name)
    if act:
        kept.append(act)
        print("KEPT_ACTION:", name, "frames:", act.frame_range[:])
    else:
        print("MISSING_ACTION:", name)

for act in list(bpy.data.actions):
    if act not in kept:
        bpy.data.actions.remove(act)

if not rig.animation_data:
    rig.animation_data_create()
rig.animation_data.action = bpy.data.actions.get("Dante_Idle")
for tr in list(rig.animation_data.nla_tracks):
    rig.animation_data.nla_tracks.remove(tr)

for act in kept:
    tr = rig.animation_data.nla_tracks.new()
    tr.name = act.name
    f_start = int(act.frame_range[0])
    strip = tr.strips.new(act.name, f_start, act)
    strip.name = act.name

scene.render.fps = 30
scene.frame_set(1)

deps = bpy.context.evaluated_depsgraph_get()
ev = mesh.evaluated_get(deps)
corners = [ev.matrix_world @ Vector(c) for c in ev.bound_box]
min_x = min(c.x for c in corners)
max_x = max(c.x for c in corners)
min_y = min(c.y for c in corners)
max_y = max(c.y for c in corners)
min_z = min(c.z for c in corners)
max_z = max(c.z for c in corners)
cx = (min_x + max_x) * 0.5
cy = (min_y + max_y) * 0.5
print("DANTE_BOUNDS:", (round(min_x,3), round(max_x,3), round(min_y,3), round(max_y,3), round(min_z,3), round(max_z,3)), "HEIGHT:", round(max_z - min_z, 3))

rig.location.x -= cx
rig.location.y -= cy
rig.location.z -= min_z
bpy.context.view_layer.update()

rig.hide_set(False)
rig.hide_viewport = False
mesh.hide_set(False)
mesh.hide_viewport = False
bpy.context.view_layer.update()

if bpy.context.active_object and bpy.context.active_object.mode != 'OBJECT':
    bpy.ops.object.mode_set(mode='OBJECT')
for o in bpy.context.view_layer.objects:
    o.select_set(o in (rig, mesh))
bpy.context.view_layer.objects.active = rig

os.makedirs(os.path.dirname(OUT), exist_ok=True)
bpy.ops.export_scene.gltf(
    filepath=OUT,
    export_format='GLB',
    use_selection=True,
    export_animations=True,
    export_frame_range=False,
    export_anim_slide_to_zero=True,
    export_animation_mode='NLA_TRACKS',
    export_nla_strips=True,
    export_nla_strips_merged_animation_name='',
    export_apply=False,
    export_yup=True,
    export_texcoords=True,
    export_normals=True,
    export_skins=True,
    export_materials='EXPORT',
    export_cameras=False,
    export_lights=False,
    export_extras=False,
    export_optimize_animation_size=False,
)
print("EXPORTED_DANTE:", OUT, os.path.getsize(OUT))
`

### fake_coder/app.py
`python
import os
import random
import tkinter as tk
from tkinter import ttk

from diff_planner import AI_PROMPT, HistoryStore, build_patch_steps
from sound_engine import KeySoundEngine
from win_input import (
    GlobalKeyInterceptor,
    GlobalMouseBlocker,
    send_backspace,
    send_ctrl_home,
    send_down,
    send_home,
    send_shift_down,
    send_unicode_char,
)

DEFAULT_CODE = '''extends CharacterBody3D

@export var speed: float = 5.0

func _physics_process(delta: float) -> void:
\tvar dir := Input.get_vector("move_left", "move_right", "move_forward", "move_backward")
\tvelocity.x = dir.x * speed
\tvelocity.z = dir.y * speed
\tmove_and_slide()
'''

NEARBY_KEYS = {
    "a": "sqwz", "b": "vghn", "c": "xdfv", "d": "serfcx", "e": "wrsd",
    "f": "drtgvc", "g": "ftyhbv", "h": "gyujnb", "i": "ujko", "j": "huikmn",
    "k": "jiolm", "l": "kop", "m": "njk", "n": "bhjm", "o": "iklp",
    "p": "ol", "q": "wa", "r": "edft", "s": "awedxz", "t": "rfgy",
    "u": "yhji", "v": "cfgb", "w": "qase", "x": "zsdc", "y": "tghu",
    "z": "asx",
}


class FakeCoderApp:
    def __init__(self, root: tk.Tk) -> None:
        self.root = root
        self.root.title("FakeCoder - Digitar na Godot / IDE")
        self.root.geometry("860x660")
        self.root.configure(bg="#1b1b1e")

        base_dir = os.path.dirname(os.path.abspath(__file__))
        self.sound = KeySoundEngine(os.path.join(base_dir, "sounds"))
        self.history = HistoryStore(os.path.join(base_dir, "history.json"))

        self.target_code = DEFAULT_CODE
        self.cursor_idx = 0
        self.history_stack: list[int] = []

        # Patch / Diff state
        self.patch_mode_active = False
        self.patch_steps: list[tuple[str, str]] = []
        self.patch_idx = 0

        self.mode_var = tk.StringVar(value="manual")
        self.skip_indent_var = tk.BooleanVar(value=True)
        self.use_patch_var = tk.BooleanVar(value=True)
        self.lock_mouse_var = tk.BooleanVar(value=True)
        self.always_on_top_var = tk.BooleanVar(value=True)
        self.speed_mult = 1.0

        self.active = False
        self.paused = False
        self.countdown = 0
        self.countdown_job = None
        self.auto_job = None
        self.pending_actions: list[tuple[str, str, int]] = []

        self.hook = GlobalKeyInterceptor(
            on_key_callback=lambda: self.root.after(0, self._on_global_key),
            on_backspace_callback=lambda: self.root.after(0, self._on_global_backspace),
            on_stop_callback=lambda: self.root.after(0, self.stop_all),
            on_pause_callback=lambda: self.root.after(0, self.toggle_pause),
        )
        self.mouse_blocker = GlobalMouseBlocker()

        self._build_ui()
        self.root.attributes("-topmost", True)
        self.root.protocol("WM_DELETE_WINDOW", self._on_close)

    def _build_ui(self) -> None:
        top = tk.Frame(self.root, bg="#252526", padx=14, pady=10)
        top.pack(fill=tk.X)

        self.activate_btn = tk.Button(
            top, text="ATIVAR (5s)", command=self.toggle_activate,
            bg="#0e639c", fg="#ffffff", activebackground="#1177bb",
            activeforeground="#ffffff", relief=tk.FLAT, bd=0,
            font=("Segoe UI", 10, "bold"), padx=14, pady=7, cursor="hand2"
        )
        self.activate_btn.pack(side=tk.LEFT, padx=(0, 6))

        self.pause_btn = tk.Button(
            top, text="PAUSAR (F4)", command=self.toggle_pause,
            bg="#4d4d52", fg="#ffffff", activebackground="#626268",
            activeforeground="#ffffff", relief=tk.FLAT, bd=0,
            font=("Segoe UI", 9, "bold"), padx=10, pady=7, cursor="hand2", state=tk.DISABLED
        )
        self.pause_btn.pack(side=tk.LEFT, padx=(0, 8))

        tk.Button(
            top, text="Copiar Prompt IA", command=self.copy_ai_prompt,
            bg="#68217a", fg="#ffffff", activebackground="#7e2a94",
            activeforeground="#ffffff", relief=tk.FLAT, bd=0,
            font=("Segoe UI", 9, "bold"), padx=12, pady=7, cursor="hand2"
        ).pack(side=tk.LEFT, padx=(0, 6))

        tk.Button(
            top, text="Salvar Base", command=self.save_current_base,
            bg="#2d5b3e", fg="#ffffff", activebackground="#37704c",
            activeforeground="#ffffff", relief=tk.FLAT, bd=0,
            font=("Segoe UI", 9, "bold"), padx=10, pady=7, cursor="hand2"
        ).pack(side=tk.LEFT, padx=(0, 12))

        tk.Radiobutton(
            top, text="Manual", variable=self.mode_var, value="manual",
            bg="#252526", fg="#e6e6e6", selectcolor="#1b1b1e",
            activebackground="#252526", activeforeground="#ffffff",
            font=("Segoe UI", 9, "bold")
        ).pack(side=tk.LEFT, padx=4)

        tk.Radiobutton(
            top, text="Auto", variable=self.mode_var, value="auto",
            bg="#252526", fg="#e6e6e6", selectcolor="#1b1b1e",
            activebackground="#252526", activeforeground="#ffffff",
            font=("Segoe UI", 9, "bold")
        ).pack(side=tk.LEFT, padx=4)

        self.sound_btn = tk.Button(
            top, text="Som: ON", command=self.toggle_sound,
            bg="#333337", fg="#e6e6e6", relief=tk.FLAT, bd=0,
            font=("Segoe UI", 9, "bold"), padx=10, pady=6, cursor="hand2"
        )
        self.sound_btn.pack(side=tk.RIGHT)

        tk.Button(
            top, text="Reiniciar", command=self.reset_progress,
            bg="#333337", fg="#e6e6e6", relief=tk.FLAT, bd=0,
            font=("Segoe UI", 9, "bold"), padx=10, pady=6, cursor="hand2"
        ).pack(side=tk.RIGHT, padx=(0, 6))

        tk.Button(
            top, text="Limpar Hist.", command=self.clear_history,
            bg="#333337", fg="#e0af68", relief=tk.FLAT, bd=0,
            font=("Segoe UI", 9, "bold"), padx=10, pady=6, cursor="hand2"
        ).pack(side=tk.RIGHT, padx=(0, 6))

        # Second bar
        opts = tk.Frame(self.root, bg="#202023", padx=14, pady=6)
        opts.pack(fill=tk.X)

        tk.Checkbutton(
            opts, text="Modo Correcao (usar historico)",
            variable=self.use_patch_var, command=self._check_history_badge,
            bg="#202023", fg="#e0af68", selectcolor="#1b1b1e",
            activebackground="#202023", activeforeground="#ffffff",
            font=("Segoe UI", 9, "bold")
        ).pack(side=tk.LEFT, padx=(0, 12))

        tk.Checkbutton(
            opts, text="Pular indentacao Enter (Godot)",
            variable=self.skip_indent_var,
            bg="#202023", fg="#cccccc", selectcolor="#1b1b1e",
            activebackground="#202023", activeforeground="#ffffff",
            font=("Segoe UI", 9)
        ).pack(side=tk.LEFT, padx=(0, 10))

        tk.Checkbutton(
            opts, text="Bloquear cliques fora",
            variable=self.lock_mouse_var,
            bg="#202023", fg="#cccccc", selectcolor="#1b1b1e",
            activebackground="#202023", activeforeground="#ffffff",
            font=("Segoe UI", 9)
        ).pack(side=tk.LEFT, padx=(0, 10))

        tk.Checkbutton(
            opts, text="Topo",
            variable=self.always_on_top_var, command=self._toggle_topmost,
            bg="#202023", fg="#cccccc", selectcolor="#1b1b1e",
            activebackground="#202023", activeforeground="#ffffff",
            font=("Segoe UI", 9)
        ).pack(side=tk.LEFT)

        tk.Label(opts, text="Vel:", bg="#202023", fg="#bbbbbb", font=("Segoe UI", 9)).pack(side=tk.LEFT, padx=(12, 4))
        self.speed_slider = ttk.Scale(opts, from_=0.4, to=2.4, value=1.0, length=90, command=self._on_speed_change)
        self.speed_slider.pack(side=tk.LEFT)

        self.progress_lbl = tk.Label(opts, text="0%", bg="#202023", fg="#8ec07c", font=("Consolas", 10, "bold"))
        self.progress_lbl.pack(side=tk.RIGHT)

        # Match info banner
        info_row = tk.Frame(self.root, bg="#1b1b1e", padx=14, pady=6)
        info_row.pack(fill=tk.X)
        self.match_lbl = tk.Label(
            info_row,
            text="Cole seu codigo abaixo (se ja existir no historico, corrige so o erro!).",
            bg="#1b1b1e", fg="#aaaaaa", font=("Segoe UI", 9)
        )
        self.match_lbl.pack(side=tk.LEFT)

        text_frame = tk.Frame(self.root, bg="#1b1b1e", padx=14, pady=4)
        text_frame.pack(fill=tk.BOTH, expand=True)

        scroll = tk.Scrollbar(text_frame)
        scroll.pack(side=tk.RIGHT, fill=tk.Y)

        self.code_box = tk.Text(
            text_frame, bg="#141416", fg="#d4d4d4", insertbackground="#ffffff",
            font=("Consolas", 11), relief=tk.FLAT, padx=10, pady=10,
            wrap=tk.NONE, yscrollcommand=scroll.set
        )
        self.code_box.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
        scroll.config(command=self.code_box.yview)
        self.code_box.insert("1.0", DEFAULT_CODE)
        self.code_box.bind("<KeyRelease>", lambda _e: self._check_history_badge())
        self.code_box.bind("<<Paste>>", lambda _e: self.root.after(40, self._check_history_badge))

        self.status = tk.Label(
            self.root,
            text=" PRONTO  |  Cole o codigo, clique ATIVAR (5s) e clique dentro da Godot  |  ESC para tudo",
            bg="#007acc", fg="#ffffff", anchor="w", font=("Segoe UI", 9, "bold"), padx=10, pady=5
        )
        self.status.pack(fill=tk.X, side=tk.BOTTOM)
        self._check_history_badge()

    def copy_ai_prompt(self) -> None:
        raw = self.code_box.get("1.0", tk.END).rstrip("\n")
        if raw.strip():
            self.history.save_code(raw)
            self._check_history_badge()
            full_msg = f"{AI_PROMPT}\n\n```\n{raw}\n```"
        else:
            full_msg = AI_PROMPT
        self.root.clipboard_clear()
        self.root.clipboard_append(full_msg)
        self.root.update()
        self.status.config(
            text=" PROMPT + CODIGO COPIADOS e salvos no historico! Mande pra IA e cole a resposta aqui.",
            bg="#68217a"
        )

    def save_current_base(self) -> None:
        raw = self.code_box.get("1.0", tk.END).rstrip("\n")
        if raw.strip():
            self.history.save_code(raw)
            self._check_history_badge()
            self.status.config(text=" Codigo base salvo no historico para comparacao!", bg="#2d5b3e")

    def clear_history(self) -> None:
        self.history.items = []
        if os.path.exists(self.history.path):
            try:
                os.remove(self.history.path)
            except Exception:
                pass
        self._check_history_badge()
        self.status.config(text=" Historico apagado!", bg="#333337")

    def _check_history_badge(self) -> None:
        raw = self.code_box.get("1.0", tk.END).rstrip("\n")
        if not self.use_patch_var.get():
            self.match_lbl.config(text="Modo codigo completo (escreve do zero).", fg="#aaaaaa")
            return
        matched, ratio = self.history.find_best_match(raw)
        if matched is None:
            self.match_lbl.config(text="Nenhum codigo parecido no historico: vai digitar do zero.", fg="#aaaaaa")
        elif ratio >= 0.999:
            self.match_lbl.config(text="Codigo identico ao ultimo salvo no historico (nenhuma alteracao).", fg="#e0af68")
        else:
            _, changed = build_patch_steps(matched, raw, self.skip_indent_var.get())
            self.match_lbl.config(
                text=f"CORRECAO DETECTADA ({int(ratio * 100)}% igual ao historico, ~{changed} linhas alteradas)!",
                fg="#8ec07c"
            )

    def _toggle_topmost(self) -> None:
        self.root.attributes("-topmost", self.always_on_top_var.get())

    def _on_speed_change(self, val: str) -> None:
        self.speed_mult = float(val)

    def toggle_sound(self) -> None:
        self.sound.enabled = not self.sound.enabled
        self.sound_btn.config(text="Som: ON" if self.sound.enabled else "Som: OFF")

    def reset_progress(self) -> None:
        self.stop_all()
        self.cursor_idx = 0
        self.patch_idx = 0
        self.patch_steps.clear()
        self.patch_mode_active = False
        self.history_stack.clear()
        self.pending_actions.clear()
        self._update_progress()

    def toggle_activate(self) -> None:
        if self.active or self.countdown_job is not None:
            self.stop_all()
            return

        raw = self.code_box.get("1.0", tk.END).rstrip("\n")
        if not raw.strip():
            self.status.config(text=" ERRO: Cole algum codigo primeiro!", bg="#a12622")
            return

        self.target_code = raw.replace("\r\n", "\n") + "\n"
        self.patch_mode_active = False
        self.patch_steps.clear()
        self.patch_idx = 0

        if self.use_patch_var.get():
            matched, ratio = self.history.find_best_match(self.target_code)
            if matched is not None and ratio < 0.999:
                steps, changed = build_patch_steps(matched, self.target_code, self.skip_indent_var.get())
                if len(steps) > 1:
                    self.patch_mode_active = True
                    self.patch_steps = steps
                    self.match_lbl.config(
                        text=f"Aplicando CORRECAO (~{changed} linhas) em vez de reescrever tudo!",
                        fg="#8ec07c"
                    )

        if not self.patch_mode_active and self.cursor_idx >= len(self.target_code):
            self.cursor_idx = 0
            self.history_stack.clear()

        self.code_box.config(state=tk.DISABLED)
        self.countdown = 5
        self.activate_btn.config(text="CANCELAR (5s)", bg="#c27d13")
        self._tick_countdown()

    def _tick_countdown(self) -> None:
        if self.countdown <= 0:
            self.countdown_job = None
            self._start_active()
            return
        self.activate_btn.config(text=f"CANCELAR ({self.countdown}s)")
        tag = "CORRECAO" if self.patch_mode_active else "CODIGO NOVO"
        self.status.config(
            text=f" CLIQUE NA GODOT AGORA! ({tag}) Comecando em {self.countdown}s...",
            bg="#c27d13"
        )
        self.countdown -= 1
        self.countdown_job = self.root.after(1000, self._tick_countdown)

    def _get_app_rect(self) -> tuple[int, int, int, int]:
        x1 = self.root.winfo_rootx() - 12
        y1 = self.root.winfo_rooty() - 36
        x2 = x1 + self.root.winfo_width() + 24
        y2 = y1 + self.root.winfo_height() + 48
        return (x1, y1, x2, y2)

    def _start_active(self) -> None:
        self.active = True
        self.paused = False
        self.activate_btn.config(text="PARAR (ESC)", bg="#b5332a")
        self.pause_btn.config(text="PAUSAR (F4)", state=tk.NORMAL, bg="#c27d13")
        if self.lock_mouse_var.get():
            self.mouse_blocker.start(self._get_app_rect())
        tag = "CORRECAO" if self.patch_mode_active else "COMPLETO"
        if self.mode_var.get() == "auto":
            self.status.config(
                text=f" ATIVO (AUTO - {tag})  |  F4 Pausar  |  ESC Parar",
                bg="#8f2922"
            )
            self.hook.start(intercept_typing=False)
            self._schedule_next_auto(80)
        else:
            self.status.config(
                text=f" ATIVO (MANUAL - {tag})  |  F4 Pausar  |  ESC Parar",
                bg="#1d7a46"
            )
            self.hook.start(intercept_typing=True)

    def toggle_pause(self) -> None:
        if not self.active:
            return
        self.paused = not self.paused
        if self.paused:
            if self.auto_job is not None:
                self.root.after_cancel(self.auto_job)
                self.auto_job = None
            self.hook.intercept_typing = False
            self.mouse_blocker.stop()
            self.pause_btn.config(text="CONTINUAR (F4)", bg="#1d7a46")
            self.status.config(
                text=" PAUSADO  |  Mouse e teclado livres. Aperte F4 ou CONTINUAR para retomar.",
                bg="#5c4a12"
            )
        else:
            self.pause_btn.config(text="PAUSAR (F4)", bg="#c27d13")
            if self.lock_mouse_var.get():
                self.mouse_blocker.start(self._get_app_rect())
            if self.mode_var.get() == "auto":
                self.hook.intercept_typing = False
                self.status.config(text=" ATIVO (AUTO)  |  Retomando...  |  F4 Pausar  |  ESC Parar", bg="#8f2922")
                self._schedule_next_auto(350)
            else:
                self.hook.intercept_typing = True
                self.status.config(text=" ATIVO (MANUAL)  |  Retomado!  |  F4 Pausar  |  ESC Parar", bg="#1d7a46")

    def stop_all(self, completed: bool = False) -> None:
        if self.countdown_job is not None:
            self.root.after_cancel(self.countdown_job)
            self.countdown_job = None
        if self.auto_job is not None:
            self.root.after_cancel(self.auto_job)
            self.auto_job = None
        self.hook.stop()
        self.mouse_blocker.stop()
        was_active = self.active
        self.active = False
        self.paused = False
        self.pending_actions.clear()
        self.code_box.config(state=tk.NORMAL)
        self.activate_btn.config(text="ATIVAR (5s)", bg="#0e639c")
        self.pause_btn.config(text="PAUSAR (F4)", state=tk.DISABLED, bg="#4d4d52")

        if completed or (was_active and (self.cursor_idx > 10 or self.patch_idx > 2)):
            self.history.save_code(self.target_code)
            self._check_history_badge()

        self.status.config(
            text=" CONCLUIDO e salvo no historico!" if completed else " PARADO  |  Aperte ATIVAR (5s) ou Reiniciar",
            bg="#1d7a46" if completed else "#007acc"
        )

    def _execute_patch_step(self) -> tuple[str, str] | None:
        if self.patch_idx >= len(self.patch_steps):
            return None
        op, payload = self.patch_steps[self.patch_idx]
        self.patch_idx += 1

        if op == "ctrl_home":
            send_ctrl_home()
        elif op == "down":
            send_down()
        elif op == "home":
            send_home()
        elif op == "delete_line":
            send_home()
            send_shift_down()
            send_backspace()
            self.sound.play_backspace()
        elif op == "char":
            send_unicode_char(payload)
            self.sound.play_for_char(payload)

        self._update_progress()
        return op, payload

    def _next_char_and_advance(self) -> str | None:
        if self.cursor_idx >= len(self.target_code):
            return None
        prev_idx = self.cursor_idx
        ch = self.target_code[self.cursor_idx]
        self.cursor_idx += 1

        if ch == "\n" and self.skip_indent_var.get():
            while self.cursor_idx < len(self.target_code) and self.target_code[self.cursor_idx] in (" ", "\t"):
                self.cursor_idx += 1

        self.history_stack.append(prev_idx)
        self._update_progress()
        return ch

    def _on_global_key(self) -> None:
        if not self.active or self.mode_var.get() != "manual":
            return
        if self.patch_mode_active:
            res = self._execute_patch_step()
            if res is None:
                self.stop_all(completed=True)
            return

        ch = self._next_char_and_advance()
        if ch is None:
            self.stop_all(completed=True)
            return
        send_unicode_char(ch)
        self.sound.play_for_char(ch)

    def _on_global_backspace(self) -> None:
        if not self.active or self.mode_var.get() != "manual":
            return
        send_backspace()
        self.sound.play_backspace()
        if not self.patch_mode_active and self.history_stack:
            self.cursor_idx = self.history_stack.pop()
            self._update_progress()

    def _schedule_next_auto(self, delay_ms: int) -> None:
        if self.auto_job is not None:
            self.root.after_cancel(self.auto_job)
        if not self.active or self.mode_var.get() != "auto":
            return
        scaled = max(18, int(delay_ms / max(0.3, self.speed_mult)))
        self.auto_job = self.root.after(scaled, self._auto_step)

    def _auto_step(self) -> None:
        if not self.active or self.mode_var.get() != "auto":
            return

        if self.pending_actions:
            op, ch, next_delay = self.pending_actions.pop(0)
            if op == "raw":
                send_unicode_char(ch)
                self.sound.play_for_char(ch)
            elif op == "bs":
                send_backspace()
                self.sound.play_backspace()
            elif op == "real":
                if self.patch_mode_active:
                    self._execute_patch_step()
                else:
                    real_ch = self._next_char_and_advance()
                    if real_ch is not None:
                        send_unicode_char(real_ch)
                        self.sound.play_for_char(real_ch)
            self._schedule_next_auto(next_delay)
            return

        if self.patch_mode_active:
            if self.patch_idx >= len(self.patch_steps):
                self.stop_all(completed=True)
                return
            next_op, next_payload = self.patch_steps[self.patch_idx]
            if next_op == "char" and next_payload.isalpha() and random.random() < 0.055:
                pool = NEARBY_KEYS.get(next_payload.lower(), "asdf")
                typo = random.choice(pool)
                if next_payload.isupper():
                    typo = typo.upper()
                self.pending_actions.append(("raw", typo, random.randint(150, 290)))
                self.pending_actions.append(("bs", "", random.randint(90, 170)))
                self.pending_actions.append(("real", "", random.randint(55, 110)))
                self._schedule_next_auto(20)
                return

            res = self._execute_patch_step()
            if res is None:
                self.stop_all(completed=True)
                return
            op, payload = res
            if op in ("ctrl_home", "home"):
                delay = 140
            elif op == "down":
                delay = random.randint(55, 105)
            elif op == "delete_line":
                delay = random.randint(200, 340)
            elif payload == "\n":
                delay = random.randint(360, 740)
            elif payload in ".:{}()[];,":
                delay = random.randint(160, 310)
            else:
                delay = random.randint(85, 175)
            self._schedule_next_auto(delay)
            return

        if self.cursor_idx >= len(self.target_code):
            self.stop_all(completed=True)
            return

        next_ch = self.target_code[self.cursor_idx]
        if next_ch.isalpha() and random.random() < 0.055:
            pool = NEARBY_KEYS.get(next_ch.lower(), "asdf")
            typo = random.choice(pool)
            if next_ch.isupper():
                typo = typo.upper()
            self.pending_actions.append(("raw", typo, random.randint(210, 380)))
            self.pending_actions.append(("bs", "", random.randint(130, 230)))
            self.pending_actions.append(("real", "", random.randint(95, 170)))
            self._schedule_next_auto(40)
            return

        ch = self._next_char_and_advance()
        if ch is None:
            self.stop_all(completed=True)
            return
        send_unicode_char(ch)
        self.sound.play_for_char(ch)

        if ch == "\n":
            delay = random.randint(380, 780)
        elif ch in ".:{}()[];,":
            delay = random.randint(170, 320)
        elif ch == " ":
            delay = random.randint(105, 195)
        elif random.random() < 0.035:
            delay = random.randint(450, 920)
        else:
            delay = random.randint(85, 175)

        self._schedule_next_auto(delay)

    def _update_progress(self) -> None:
        if self.patch_mode_active:
            total = max(1, len(self.patch_steps))
            pct = int((self.patch_idx / total) * 100)
            self.progress_lbl.config(text=f"PATCH {pct}% ({self.patch_idx}/{len(self.patch_steps)})")
        else:
            total = max(1, len(self.target_code))
            pct = int((self.cursor_idx / total) * 100)
            self.progress_lbl.config(text=f"{pct}% ({self.cursor_idx}/{len(self.target_code)})")

    def _on_close(self) -> None:
        self.stop_all()
        self.root.destroy()


def main() -> None:
    root = tk.Tk()
    FakeCoderApp(root)
    root.mainloop()


if __name__ == "__main__":
    main()
`

### fake_coder/diff_planner.py
`python
import difflib
import json
import os
from datetime import datetime

AI_PROMPT = (
    "Corrija ou atualize o codigo abaixo conforme o erro/pedido que vou mandar.\n"
    "IMPORTANTE: me devolva o codigo COMPLETO atualizado do inicio ao fim, "
    "sem resumir, sem pular partes e sem escrever '...' ou 'resto igual'. "
    "Mande tudo dentro de um unico bloco de codigo."
)


class HistoryStore:
    def __init__(self, path: str, max_items: int = 30) -> None:
        self.path = path
        self.max_items = max_items
        self.items: list[dict] = []
        self.load()

    def load(self) -> None:
        if not os.path.exists(self.path):
            self.items = []
            return
        try:
            with open(self.path, "r", encoding="utf-8") as f:
                data = json.load(f)
                if isinstance(data, list):
                    self.items = data
        except Exception:
            self.items = []

    def save_code(self, code: str) -> None:
        norm = code.replace("\r\n", "\n").strip("\n")
        if not norm.strip():
            return
        # Remove duplicata exata se já existir
        self.items = [it for it in self.items if it.get("code") != norm]
        self.items.insert(0, {
            "saved_at": datetime.now().isoformat(timespec="seconds"),
            "code": norm,
        })
        self.items = self.items[: self.max_items]
        try:
            with open(self.path, "w", encoding="utf-8") as f:
                json.dump(self.items, f, ensure_ascii=False, indent=2)
        except Exception:
            pass

    def find_best_match(self, new_code: str, min_ratio: float = 0.45) -> tuple[str | None, float]:
        norm_new = new_code.replace("\r\n", "\n").strip("\n")
        if not norm_new or not self.items:
            return None, 0.0

        new_lines = norm_new.split("\n")
        best_code = None
        best_ratio = 0.0
        for it in self.items:
            old_code = it.get("code", "")
            if not old_code:
                continue
            if old_code == norm_new:
                return old_code, 1.0
            old_lines = old_code.split("\n")
            ratio = difflib.SequenceMatcher(None, old_lines, new_lines).ratio()
            if ratio > best_ratio:
                best_ratio = ratio
                best_code = old_code

        if best_ratio >= min_ratio:
            return best_code, best_ratio
        return None, best_ratio


def build_patch_steps(old_code: str, new_code: str, skip_indent: bool = True) -> tuple[list[tuple[str, str]], int]:
    """
    Returns (steps, changed_lines_count).
    Each step is (op, payload):
      - ('ctrl_home', '')
      - ('down', '')
      - ('home', '')
      - ('delete_line', '')
      - ('char', '<single_char>')
    """
    old_lines = old_code.replace("\r\n", "\n").strip("\n").split("\n")
    new_lines = new_code.replace("\r\n", "\n").strip("\n").split("\n")

    sm = difflib.SequenceMatcher(None, old_lines, new_lines)
    opcodes = sm.get_opcodes()

    steps: list[tuple[str, str]] = [("ctrl_home", "")]
    live_line = 0
    line_shift = 0
    changed_lines = 0

    for tag, i1, i2, j1, j2 in opcodes:
        if tag == "equal":
            continue

        target_live = i1 + line_shift
        while live_line < target_live:
            steps.append(("down", ""))
            live_line += 1

        steps.append(("home", ""))

        if tag in ("replace", "delete"):
            del_count = i2 - i1
            changed_lines += del_count
            for _ in range(del_count):
                steps.append(("delete_line", ""))
            line_shift -= del_count

        if tag in ("replace", "insert"):
            ins_lines = new_lines[j1:j2]
            changed_lines += len(ins_lines)
            text_block = "\n".join(ins_lines) + "\n"
            idx = 0
            while idx < len(text_block):
                ch = text_block[idx]
                steps.append(("char", ch))
                idx += 1
                if ch == "\n" and skip_indent:
                    while idx < len(text_block) and text_block[idx] in (" ", "\t"):
                        idx += 1
            live_line += len(ins_lines)
            line_shift += len(ins_lines)

    return steps, changed_lines
`

### fake_coder/sound_engine.py
`python
import json
import os
import random
import wave
import winsound


class KeySoundEngine:
    """Slices concatenated_audio.wav using config.json into WAV clip files for reliable async playback."""

    def __init__(self, sounds_dir: str) -> None:
        self.enabled = True
        self.clips: dict[str, list[str]] = {}
        self.letter_pool: list[str] = []
        self._load(sounds_dir)

    def _load(self, sounds_dir: str) -> None:
        cfg_path = os.path.join(sounds_dir, "config.json")
        if not os.path.exists(cfg_path):
            return
        with open(cfg_path, "r", encoding="utf-8") as f:
            cfg = json.load(f)

        wav_path = os.path.join(sounds_dir, cfg.get("audio_file", "concatenated_audio.wav"))
        if not os.path.exists(wav_path):
            return

        clips_dir = os.path.join(sounds_dir, "clips")
        os.makedirs(clips_dir, exist_ok=True)

        with wave.open(wav_path, "rb") as wf:
            n_channels = wf.getnchannels()
            sampwidth = wf.getsampwidth()
            framerate = wf.getframerate()
            raw_frames = wf.readframes(wf.getnframes())

        frame_size = n_channels * sampwidth
        total_frames = len(raw_frames) // frame_size

        defs = cfg.get("definitions", {})
        for key_name, info in defs.items():
            timings = info.get("timing", [])
            key_clips: list[str] = []
            for idx, (start_ms, end_ms) in enumerate(timings):
                s_idx = max(0, int((float(start_ms) / 1000.0) * framerate))
                e_idx = min(total_frames, int((float(end_ms) / 1000.0) * framerate))
                if e_idx <= s_idx:
                    continue
                safe_name = "".join(c if c.isalnum() else "_" for c in key_name)
                clip_path = os.path.join(clips_dir, f"{safe_name}_{idx}.wav")
                if not os.path.exists(clip_path):
                    chunk = raw_frames[s_idx * frame_size : e_idx * frame_size]
                    with wave.open(clip_path, "wb") as out_wf:
                        out_wf.setnchannels(n_channels)
                        out_wf.setsampwidth(sampwidth)
                        out_wf.setframerate(framerate)
                        out_wf.writeframes(chunk)
                key_clips.append(clip_path)
                if key_name.startswith("Key") or key_name.startswith("Digit"):
                    self.letter_pool.append(clip_path)
            if key_clips:
                self.clips[key_name] = key_clips

    def _play_file(self, clip_path: str) -> None:
        if not self.enabled or not clip_path:
            return
        try:
            winsound.PlaySound(clip_path, winsound.SND_FILENAME | winsound.SND_ASYNC)
        except RuntimeError:
            pass

    def play_for_char(self, ch: str) -> None:
        if not self.enabled:
            return
        if ch == "\n":
            pool = self.clips.get("Enter") or self.letter_pool
        elif ch == " ":
            pool = self.clips.get("Space") or self.letter_pool
        elif ch == "\t":
            pool = self.clips.get("Tab") or self.letter_pool
        else:
            key = f"Key{ch.upper()}" if ch.isalpha() else ""
            pool = self.clips.get(key) or self.letter_pool
        if pool:
            self._play_file(random.choice(pool))

    def play_backspace(self) -> None:
        if not self.enabled:
            return
        pool = self.clips.get("Backspace") or self.letter_pool
        if pool:
            self._play_file(random.choice(pool))
`

### fake_coder/win_input.py
`python
import ctypes
from ctypes import wintypes
import threading
import time

user32 = ctypes.WinDLL("user32", use_last_error=True)
kernel32 = ctypes.WinDLL("kernel32", use_last_error=True)

WH_KEYBOARD_LL = 13
WH_MOUSE_LL = 14
WM_KEYDOWN = 0x0100
WM_SYSKEYDOWN = 0x0104
WM_LBUTTONDOWN = 0x0201
WM_RBUTTONDOWN = 0x0204
LLKHF_INJECTED = 0x10

INPUT_KEYBOARD = 1
KEYEVENTF_KEYUP = 0x0002
KEYEVENTF_UNICODE = 0x0004

VK_BACK = 0x08
VK_TAB = 0x09
VK_RETURN = 0x0D
VK_SHIFT = 0x10
VK_CONTROL = 0x11
VK_MENU = 0x12
VK_ESCAPE = 0x1B
VK_F4 = 0x73
VK_CAPITAL = 0x14
VK_END = 0x23
VK_HOME = 0x24
VK_UP = 0x26
VK_DOWN = 0x28

MODIFIER_VKS = {
    VK_SHIFT, 0xA0, 0xA1,
    VK_CONTROL, 0xA2, 0xA3,
    VK_MENU, 0xA4, 0xA5,
    VK_CAPITAL, 0x5B, 0x5C,
}


class KEYBDINPUT(ctypes.Structure):
    _fields_ = [
        ("wVk", wintypes.WORD),
        ("wScan", wintypes.WORD),
        ("dwFlags", wintypes.DWORD),
        ("time", wintypes.DWORD),
        ("dwExtraInfo", ctypes.POINTER(wintypes.ULONG)),
    ]


class MOUSEINPUT(ctypes.Structure):
    _fields_ = [
        ("dx", wintypes.LONG),
        ("dy", wintypes.LONG),
        ("mouseData", wintypes.DWORD),
        ("dwFlags", wintypes.DWORD),
        ("time", wintypes.DWORD),
        ("dwExtraInfo", ctypes.POINTER(wintypes.ULONG)),
    ]


class HARDWAREINPUT(ctypes.Structure):
    _fields_ = [
        ("uMsg", wintypes.DWORD),
        ("wParamL", wintypes.WORD),
        ("wParamH", wintypes.WORD),
    ]


class _INPUT_UNION(ctypes.Union):
    _fields_ = [
        ("ki", KEYBDINPUT),
        ("mi", MOUSEINPUT),
        ("hi", HARDWAREINPUT),
    ]


class INPUT(ctypes.Structure):
    _fields_ = [
        ("type", wintypes.DWORD),
        ("union", _INPUT_UNION),
    ]


class KBDLLHOOKSTRUCT(ctypes.Structure):
    _fields_ = [
        ("vkCode", wintypes.DWORD),
        ("scanCode", wintypes.DWORD),
        ("flags", wintypes.DWORD),
        ("time", wintypes.DWORD),
        ("dwExtraInfo", ctypes.POINTER(wintypes.ULONG)),
    ]


class MSLLHOOKSTRUCT(ctypes.Structure):
    _fields_ = [
        ("pt", wintypes.POINT),
        ("mouseData", wintypes.DWORD),
        ("flags", wintypes.DWORD),
        ("time", wintypes.DWORD),
        ("dwExtraInfo", ctypes.POINTER(wintypes.ULONG)),
    ]


HOOKPROC = ctypes.WINFUNCTYPE(ctypes.c_ssize_t, ctypes.c_int, wintypes.WPARAM, wintypes.LPARAM)

kernel32.GetModuleHandleW.argtypes = [wintypes.LPCWSTR]
kernel32.GetModuleHandleW.restype = wintypes.HMODULE
kernel32.GetCurrentThreadId.restype = wintypes.DWORD

user32.SetWindowsHookExW.argtypes = [ctypes.c_int, HOOKPROC, wintypes.HINSTANCE, wintypes.DWORD]
user32.SetWindowsHookExW.restype = wintypes.HHOOK
user32.UnhookWindowsHookEx.argtypes = [wintypes.HHOOK]
user32.UnhookWindowsHookEx.restype = wintypes.BOOL
user32.CallNextHookEx.argtypes = [wintypes.HHOOK, ctypes.c_int, wintypes.WPARAM, wintypes.LPARAM]
user32.CallNextHookEx.restype = ctypes.c_ssize_t
user32.SendInput.argtypes = [wintypes.UINT, ctypes.POINTER(INPUT), ctypes.c_int]
user32.SendInput.restype = wintypes.UINT
user32.WindowFromPoint.argtypes = [wintypes.POINT]
user32.WindowFromPoint.restype = wintypes.HWND
user32.GetAncestor.argtypes = [wintypes.HWND, wintypes.UINT]
user32.GetAncestor.restype = wintypes.HWND


def send_vk(vk: int) -> None:
    down = INPUT(type=INPUT_KEYBOARD, union=_INPUT_UNION(ki=KEYBDINPUT(wVk=vk, wScan=0, dwFlags=0, time=0, dwExtraInfo=None)))
    up = INPUT(type=INPUT_KEYBOARD, union=_INPUT_UNION(ki=KEYBDINPUT(wVk=vk, wScan=0, dwFlags=KEYEVENTF_KEYUP, time=0, dwExtraInfo=None)))
    arr = (INPUT * 2)(down, up)
    user32.SendInput(2, arr, ctypes.sizeof(INPUT))


def send_unicode_char(ch: str) -> None:
    if ch == "\n":
        send_vk(VK_RETURN)
        return
    if ch == "\t":
        send_vk(VK_TAB)
        return
    code = ord(ch)
    down = INPUT(type=INPUT_KEYBOARD, union=_INPUT_UNION(ki=KEYBDINPUT(wVk=0, wScan=code, dwFlags=KEYEVENTF_UNICODE, time=0, dwExtraInfo=None)))
    up = INPUT(type=INPUT_KEYBOARD, union=_INPUT_UNION(ki=KEYBDINPUT(wVk=0, wScan=code, dwFlags=KEYEVENTF_UNICODE | KEYEVENTF_KEYUP, time=0, dwExtraInfo=None)))
    arr = (INPUT * 2)(down, up)
    user32.SendInput(2, arr, ctypes.sizeof(INPUT))


def send_backspace() -> None:
    send_vk(VK_BACK)


def send_combo(mod_vk: int, key_vk: int) -> None:
    d1 = INPUT(type=INPUT_KEYBOARD, union=_INPUT_UNION(ki=KEYBDINPUT(wVk=mod_vk, wScan=0, dwFlags=0, time=0, dwExtraInfo=None)))
    d2 = INPUT(type=INPUT_KEYBOARD, union=_INPUT_UNION(ki=KEYBDINPUT(wVk=key_vk, wScan=0, dwFlags=0, time=0, dwExtraInfo=None)))
    u2 = INPUT(type=INPUT_KEYBOARD, union=_INPUT_UNION(ki=KEYBDINPUT(wVk=key_vk, wScan=0, dwFlags=KEYEVENTF_KEYUP, time=0, dwExtraInfo=None)))
    u1 = INPUT(type=INPUT_KEYBOARD, union=_INPUT_UNION(ki=KEYBDINPUT(wVk=mod_vk, wScan=0, dwFlags=KEYEVENTF_KEYUP, time=0, dwExtraInfo=None)))
    arr = (INPUT * 4)(d1, d2, u2, u1)
    user32.SendInput(4, arr, ctypes.sizeof(INPUT))


def send_ctrl_home() -> None:
    send_combo(VK_CONTROL, VK_HOME)


def send_home() -> None:
    send_vk(VK_HOME)


def send_down() -> None:
    send_vk(VK_DOWN)


def send_shift_end() -> None:
    send_combo(VK_SHIFT, VK_END)


def send_shift_down() -> None:
    send_combo(VK_SHIFT, VK_DOWN)


class GlobalKeyInterceptor:
    """Global low-level Windows keyboard hook running on a dedicated Win32 message thread."""

    def __init__(self, on_key_callback, on_backspace_callback, on_stop_callback, on_pause_callback=None) -> None:
        self.on_key = on_key_callback
        self.on_backspace = on_backspace_callback
        self.on_stop = on_stop_callback
        self.on_pause = on_pause_callback
        self.intercept_typing = True
        self.active = False
        self._thread: threading.Thread | None = None
        self._thread_id: int = 0
        self._hook = None
        self._proc = None

    def start(self, intercept_typing: bool = True) -> None:
        self.intercept_typing = intercept_typing
        if self.active:
            return
        self.active = True
        self._thread = threading.Thread(target=self._run_loop, daemon=True)
        self._thread.start()

    def stop(self) -> None:
        self.active = False
        if self._thread_id:
            user32.PostThreadMessageW(self._thread_id, 0x0012, 0, 0)  # WM_QUIT

    def _run_loop(self) -> None:
        self._thread_id = kernel32.GetCurrentThreadId()

        def low_level_handler(nCode: int, wParam: int, lParam: int) -> int:
            if nCode >= 0 and self.active:
                kb = ctypes.cast(lParam, ctypes.POINTER(KBDLLHOOKSTRUCT)).contents
                # Ignora eventos injetados pelo nosso próprio SendInput
                if (kb.flags & LLKHF_INJECTED) == 0:
                    if wParam in (WM_KEYDOWN, WM_SYSKEYDOWN):
                        vk = kb.vkCode
                        if vk == VK_ESCAPE:
                            self.active = False
                            if self.on_stop:
                                self.on_stop()
                            return 1
                        if vk == VK_F4:
                            if self.on_pause:
                                self.on_pause()
                            return 1
                        if not self.intercept_typing:
                            return user32.CallNextHookEx(self._hook, nCode, wParam, lParam)
                        if vk in MODIFIER_VKS:
                            return user32.CallNextHookEx(self._hook, nCode, wParam, lParam)
                        # Deixa Ctrl+C / Ctrl+V / Alt+Tab passarem normalmente
                        if (user32.GetAsyncKeyState(VK_CONTROL) & 0x8000) or (user32.GetAsyncKeyState(VK_MENU) & 0x8000):
                            return user32.CallNextHookEx(self._hook, nCode, wParam, lParam)
                        if vk == VK_BACK or vk == 0x2E:  # Backspace / Delete
                            if self.on_backspace:
                                self.on_backspace()
                            return 1
                        if self.on_key:
                            self.on_key()
                        return 1
            return user32.CallNextHookEx(self._hook, nCode, wParam, lParam)

        self._proc = HOOKPROC(low_level_handler)
        hmod = kernel32.GetModuleHandleW(None)
        self._hook = user32.SetWindowsHookExW(WH_KEYBOARD_LL, self._proc, hmod, 0)
        if not self._hook:
            self.active = False
            return

        msg = wintypes.MSG()
        while self.active and user32.GetMessageW(ctypes.byref(msg), None, 0, 0) > 0:
            user32.TranslateMessage(ctypes.byref(msg))
            user32.DispatchMessageW(ctypes.byref(msg))

        if self._hook:
            user32.UnhookWindowsHookEx(self._hook)
            self._hook = None


class GlobalMouseBlocker:
    """Blocks accidental mouse clicks outside the FakeCoder window rectangle while active."""

    def __init__(self) -> None:
        self.allowed_rect = (0, 0, 0, 0)
        self.active = False
        self._thread: threading.Thread | None = None
        self._thread_id: int = 0
        self._hook = None
        self._proc = None

    def start(self, rect: tuple[int, int, int, int]) -> None:
        self.allowed_rect = rect
        if self.active:
            return
        self.active = True
        self._thread = threading.Thread(target=self._run_loop, daemon=True)
        self._thread.start()

    def stop(self) -> None:
        self.active = False
        if self._thread_id:
            user32.PostThreadMessageW(self._thread_id, 0x0012, 0, 0)

    def _run_loop(self) -> None:
        self._thread_id = kernel32.GetCurrentThreadId()

        def mouse_handler(nCode: int, wParam: int, lParam: int) -> int:
            if nCode >= 0 and self.active and wParam in (WM_LBUTTONDOWN, WM_RBUTTONDOWN):
                ms = ctypes.cast(lParam, ctypes.POINTER(MSLLHOOKSTRUCT)).contents
                x1, y1, x2, y2 = self.allowed_rect
                inside_app = (x1 <= ms.pt.x <= x2) and (y1 <= ms.pt.y <= y2)
                if not inside_app:
                    return 1
            return user32.CallNextHookEx(self._hook, nCode, wParam, lParam)

        self._proc = HOOKPROC(mouse_handler)
        hmod = kernel32.GetModuleHandleW(None)
        self._hook = user32.SetWindowsHookExW(WH_MOUSE_LL, self._proc, hmod, 0)
        if not self._hook:
            self.active = False
            return

        msg = wintypes.MSG()
        while self.active and user32.GetMessageW(ctypes.byref(msg), None, 0, 0) > 0:
            user32.TranslateMessage(ctypes.byref(msg))
            user32.DispatchMessageW(ctypes.byref(msg))

        if self._hook:
            user32.UnhookWindowsHookEx(self._hook)
            self._hook = None
`
