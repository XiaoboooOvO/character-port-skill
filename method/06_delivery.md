# 06 交付包：离线和 Unity 之间的合同

离线各步（01–05）的产出只有通过这个包才进 Unity；Unity 侧只装包里有的东西，缺字段就退单。

## 目的

定死交付包的目录、文件、必填字段和校验值，让安装 agent 照单装、主 agent 照单审。字段取自 Unity 侧**实际用到**的内容。

## 进入条件

包里每个模块都已过离线检查；**本包模块**该问使用者的图已问完（眼睛 A/B、头发样子与耳朵）。着色版本要在 Unity 对比图上才问得出来，所以着色可带几个候选版本进包。

## 目录（每次安装一个包）

```
<WORK_ROOT>/<CHAR>/delivery/<日期>_<版本>/
  MANIFEST.json          # 包内每个文件：相对路径、sha256、字节数、目标资源路径、导入设置、来自哪一步；另有 toggles[]
  outfit/                # 01/02：衣服 FBX（含特殊件、已按帽子变换移过的帽子）、install_spec_outfit.json、遮罩 png
  hair/                  # 03：头发 FBX、贴图、物理骨规格（只放选定的那份）、帽子变换、install_notes.json
  eyes/                  # 04：第二层贴图（只放使用者选的那版）、alpha 遮罩、install_spec_eyes.json
  shading/               # 05：烘焙贴图、球面图 png、material_spec.json（可含多个候选版本）
  preview/               # 给使用者看过的图，只作对照
```

## 每个文件必须说清什么

- **MANIFEST.json**：每个条目 `path`、`sha256`、`bytes`、`target_asset_path`、`replace_in_place`（true 时写明保留 .meta / GUID）、`import`（见下）、`from_step`。另有 `target_root`、`user_choices`（从 STATE 抄）、`toggles[]`。安装第一件事就是按它重算校验值。
- **`toggles[]`**：每个开关一条——`name`、`menu_path`、`default`、`objects`（开时打开/关掉哪些物件）、`blendshapes`（渲染器、键、值）、`material_replacers[]`（渲染器、槽、目标材质、是否需要软弹类插件的预转换副本）。眼睛开关例：开关换脸材质的槽 0，同时换基础体的皮肤材质（暖肤色跟着眼睛开关走；是否需要这一条看目标项目）。
- **`outfit/install_spec_outfit.json`**：`fbx`（源 → 目标资源路径，原地替换）、`material_map`（FBX 槽 → 材质）、`shape_changer`（基础体键和值）、`blendshape_sync`（每个渲染器同步哪些键，只列 FBX 里真有的）、`mesh_cutter`（物件名、遮罩文件、导入设置、过滤模式：删黑/任一顶点/UV 通道/材质序号）、`head_adjust_bone`（帽子调整骨；帽子已按变换改过时要清它的实例覆盖）、`menu`（衣装切换项名、父菜单）。遮罩 png 进 MANIFEST。
- **FBX 与贴图导入**（安装侧照抄）：头发材质导入 None、Generic、不导动画；有形态键且 Blendshape Normals = Calculate 时开 Legacy Blendshape Normals；贴图开 mipmap 的同时开 Streaming Mip Maps；遮罩贴图 Read/Write、sRGB 关、Point、无压缩、无 mip。
- **头发 `install_notes.json`**：`fbx`（源 → 目标）、`armature`（骨架构成、Merge Armature 目标）、`meshes`（每个网格用哪个材质：复用已有材质写路径和贴图校验值；新材质写"复制哪个材质、换哪些贴图属性"）、`components`（Merge Armature、Mesh Settings 的 root bone / probe anchor、开关要连带关掉哪个现有发型、要设的 BlendShape（如耳隐藏键）及使用者选择）、`physbones`、`hat`、`backlit`。
- **物理骨规格**：`chains[]` 每条 `name`、`root_bone`、`bones[]`、`length_m`、`radius_m`、`limitType`、`maxAngle`、`endpoint_position`、`allowCollision`、`pull/spring/stiffness/gravity/immobile`、`colliders[]`（**现有**碰撞体的层级路径，不新增）；`totals`；`_doc` 写值的来源。
- **帽子变换**：`scale`，三种坐标下的式子（Blender 世界、绕目标 Head 骨的枢轴、源空间），`_doc` 写明由 01 在重导衣服时应用、安装时清调整骨的覆盖。帽子是改衣服 FBX 实现的，Unity 侧不做变换。
- **`install_spec_eyes.json`**：顶层 `files`（每张图 path/sha256/size_px）、`variants`、`material`（`copy_from` 源材质全路径、`new_asset` 新材质名不许改原材质、`set` 第二层贴图/AlphaMask 及 scale/offset、`keep_unchanged` 第二层开关、渲染队列等、`warning`）、`texture_import`（照抄目标现有眼贴图）、`layout`（岛像素范围、角色左右）、`pupil_highlight_keys`、`binding`（直接绑 Body 槽 0 还是开关换材质）、`chosen_variant`（使用者选的那版，从 STATE 抄）。
- **`material_spec.json`（着色）**：每个目标材质——从哪个材质复制、新名、要改的属性和值（阴影色、阴影边界、阴影遮罩、AO 偏移、MatCap 组）、贴图槽与导入设置、渲染器槽映射。要点名哪些材质会被动画换上（对应 `toggles[].material_replacers`），因为它们要软弹类插件的预转换副本（见 10）。
- **脸槽 0 的最终材质名**：眼睛和着色都改脸材质时，两个规格要指向**同一个最终材质名**；合成顺序见 `10_install_order_and_pitfalls.md` 的"材质链"。
- **校验值**：MANIFEST 里每个文件都写；交付前由组包者现算一次，与各步报告一致才交。
- **大小证据**：按目标项目自己的尺寸规则填。包体大小只写 SDK 构建的实测值，不从文件、贴图、场景大小推算。

## 示例（字段结构；值是占位符）

`MANIFEST.json`：

```json
{
  "target_root": "<TARGET_ROOT>",
  "user_choices": [{"what": "eyes", "choice": "A", "said": "<原话>", "date": "<日期>"}],
  "files": [
    {"path": "outfit/<CHAR>_outfit.fbx", "sha256": "<64 位十六进制>", "bytes": 0,
     "target_asset_path": "Assets/<角色目录>/<CHAR>_outfit.fbx", "replace_in_place": true,
     "import": {"legacy_blendshape_normals": true, "materials": "none"}, "from_step": "02"},
    {"path": "outfit/mask_hands_feet.png", "sha256": "<...>", "bytes": 0,
     "target_asset_path": "Assets/<角色目录>/Textures/mask_hands_feet.png", "replace_in_place": false,
     "import": {"read_write": true, "srgb": false, "filter": "Point", "compression": "none", "mipmaps": false}, "from_step": "02"}
  ],
  "toggles": [
    {"name": "<CHAR> hair", "menu_path": "<菜单路径>", "default": false,
     "objects": {"on": ["<发型物件>"], "off": ["<现有发型物件>"]},
     "blendshapes": [{"renderer": "Body", "key": "<耳隐藏键>", "value": 100}],
     "material_replacers": []},
    {"name": "<CHAR> eyes", "menu_path": "<菜单路径>", "default": false,
     "objects": {"on": [], "off": []}, "blendshapes": [],
     "material_replacers": [{"renderer": "Body", "slot": 0, "material": "<最终脸材质路径>", "needs_preconverted_copy": true}]}
  ]
}
```

`outfit/install_spec_outfit.json`（材质）：

```json
{
  "fbx": {"source": "outfit/<CHAR>_outfit.fbx", "target": "Assets/<角色目录>/<CHAR>_outfit.fbx", "replace_in_place": true},
  "material_map": {"<FBX 材质槽名>": "Assets/<角色目录>/Materials/<材质>.mat"},
  "shape_changer": [{"renderer": "Body_base", "key": "<体型键>", "value": 100}],
  "blendshape_sync": {"<渲染器名>": ["<FBX 里真有的键>"]},
  "mesh_cutter": {"object": "<遮罩物件名>", "mask": "outfit/mask_hands_feet.png", "mode": "DeleteBlack",
                  "import": {"read_write": true, "srgb": false, "filter": "Point", "compression": "none", "mipmaps": false}},
  "head_adjust_bone": {"name": "<调整骨名>", "clear_instance_override": true},
  "menu": {"name": "<衣装切换项名>", "parent": "<父菜单>"}
}
```

`hair/install_notes.json`（头发）：

```json
{
  "fbx": {"source": "hair/<CHAR>_hair.fbx", "target": "Assets/<角色目录>/<CHAR>_hair.fbx"},
  "armature": {"bones": "<骨架构成、链骨前缀与数量>", "merge_target": "<目标 Armature 路径>"},
  "meshes": {
    "<网格 A>": {"material": "reuse", "path": "Assets/<...>/<材质>.mat", "texture_sha256": "<...>"},
    "<网格 B>": {"material": "new", "copy_from": "<已有材质路径>", "set": {"_MainTex": "hair/<贴图>.png"}}
  },
  "components": {
    "merge_armature": true,
    "mesh_settings": {"root_bone": "<骨名>", "probe_anchor": "<骨名>"},
    "toggle": {"turn_off_existing_hair": "<现有发型物件>"},
    "blendshapes": [{"renderer": "Body", "key": "<耳隐藏键>", "value": 100, "user_choice": "<原话>"}]
  },
  "physbones": "hair/physbone_spec.json",
  "hat": "hair/hat_transform.json",
  "backlit": "<动画里要追加的网格路径，没有就写 none>"
}
```

`hair/physbone_spec.json`（物理骨）：

```json
{
  "_doc": "<值的来源>",
  "chains": [
    {"name": "<链名>", "root_bone": "<根骨>", "bones": ["<骨 0>", "<骨 1>"],
     "length_m": 0.12, "radius_m": 0.02, "limitType": "Angle", "maxAngle": 30,
     "endpoint_position": [0, 0, 0], "allowCollision": true,
     "pull": 0.2, "spring": 0.1, "stiffness": 0.5, "gravity": 0.5, "immobile": 0.8,
     "colliders": ["<现有碰撞体的层级路径>"]}
  ],
  "totals": {"components": 1, "transforms": 2, "new_colliders": 0}
}
```

`eyes/install_spec_eyes.json`（眼睛）：

```json
{
  "files": {"eyes_A_main2nd.png": {"path": "eyes/eyes_A_main2nd.png", "sha256": "<...>", "size_px": [4096, 4096]},
            "eyes_alpha_mask.png": {"path": "eyes/eyes_alpha_mask.png", "sha256": "<...>", "size_px": [4096, 4096]}},
  "variants": {"A": "<A 版说明>", "B": "<B 版说明>"},
  "chosen_variant": "A",
  "material": {
    "copy_from": "<脸槽 0 当前材质全路径>",
    "new_asset": "<新材质名，不改原材质>",
    "set": {"_Main2ndTex": "eyes_A_main2nd.png", "_AlphaMask": "eyes_alpha_mask.png"},
    "keep_unchanged": {"_UseMain2ndTex": 1, "_AlphaMaskMode": 1, "queue": "<与源相同>"},
    "warning": "_UseMain2ndTex 保持 1，否则构建时第二层被剥"
  },
  "texture_import": "<照抄目标现有眼贴图的导入设置>",
  "layout": {"island_px": {"left": [0, 0, 0, 0], "right": [0, 0, 0, 0]}, "left_right": "<角色左右对应哪个岛>"},
  "pupil_highlight_keys": ["<键名>"],
  "binding": "toggle_material_swap"
}
```

`material_spec.json`（着色）：

```json
{
  "materials": [
    {"copy_from": "<材质路径>", "new_name": "<新材质名>",
     "set": {"_ShadowColor": [0.8, 0.8, 0.9, 1], "_ShadowBorder": 0.5, "_ShadowAOShift": [1, 0, 1, 0]},
     "textures": {"_ShadowStrengthMask": {"path": "shading/<AO 图>.png", "import": {"srgb": false, "max_size": 1024, "compression": "HighQuality"}}},
     "renderer_slots": [{"renderer": "<渲染器>", "slot": 0}],
     "swapped_by_animation": false}
  ]
}
```

## 检查什么（不含容差）

- MANIFEST 每个文件存在、校验值重算一致；每个 JSON 上面列的字段齐全；没有写到目标原有材质、别人产品里的文件的操作；使用者选择都有原话出处。
- 看图：`preview/` 里的图就是使用者点头的那几张。

## 派工

中档组包 + 自查；主 agent 审。机械活。

## 问使用者

不问。

## 交出

整个包目录路径，写进 STATE，交 10。

## 坑

- 烘焙贴图一律先进包，别直接写进工程 Assets。
- 碰撞体引用存不进 prefab，规格里写路径，安装侧在场景实例上指。
- 一个文件改了（如头发重导），依赖它的烘焙贴图和帽子变换都要重出，旧的构建结论标成失效（写进 STATE 的 `stale`），不带过源改动。
- 新材质若从别的角色的材质复制，会带进别人的非贴图特性（如 HDR 逆光），规格要列出逆光/反射/MatCap 等也要对一遍，不只看贴图槽。
