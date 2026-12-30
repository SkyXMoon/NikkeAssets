# NIKKE Global 角色数据仓库

国际服全部可玩角色的本地资源提取数据。

## 目录结构

```nglobal/
├── characters/                 # 按角色组织（角色码目录）
│   └── {角色码}/
│       ├── images/
│       │   ├── full/           # 全身立绘（1024×1024，部分 2048×2048）
│       │   ├── mi/             # 半身（256×512）
│       │   ├── si/             # 头像（128×128 基准，含资源原始裁剪尺寸）
│       │   └── skills/         # 该角色技能图标（技能1/技能2/爆裂）
│       ├── favorite/           # 珍藏品（如有）：icon.png(收藏品场景头像128×128)/item.png(收藏品场景半身256×512)/item_icon.png(收藏品道具图标128×128)
│       └── meta.json           # 角色元数据 + 文件引用
├── data/                       # 全量数据表 + 技能图标库
│   ├── nikke_characters.csv    # 角色清单（含技能 Id 与图标引用）
│   ├── nikke_combat.csv        # 战斗数据（HP/攻击/防御/武器参数）
│   ├── nikke_skills.csv        # 技能数据（槽位/Id/中英名/描述/图标）
│   ├── nikke_skill_levels.csv  # 技能每级数值（全量）
│   ├── squad_list.csv          # 部队清单（SquadInfoTable，含图标引用）
│   ├── favorite_items.csv      # 珍藏品清单（角色/Id/中英名/描述/上限等级/稀有度/武器/场景头像·详情图·道具图标引用）
│   ├── favorite_item_levels.csv # 珍藏品等级数值（21 组 63 行：品级/等级/属性 Atk·Defence·Hp/收藏品技能等级）
│   ├── harmony_cubes.csv       # 谐调魔方清单（Id/ResourceId/中英名/稀有度/职业/等级组/技能组/图标）
│   ├── harmony_cube_levels.csv # 谐调魔方等级数值（等级组/等级/槽位/技能等级/材料ID·名称/数量/金币/属性）
│   ├── harmony_cube_skills.csv # 谐调魔方技能（每魔方 2 技能组 × 10 级：名称/描述/描述代入/数值/图标）
│   ├── cube_icons/            # 谐调魔方图标 PNG（ie_{ResourceId}.png，256×256）
│   └── squad_icons/            # 全量部队图标 PNG
└── index/                      # 索引与统计
    ├── characters_index.csv    # 角色索引（角色码/ResourceId/中英名/皮肤/技能图标/目录）
    └── index.json              # 汇总统计
```n
## 数据口径

- **战斗数据**（nikke_combat.csv）：Damage 除以 100；ChargeTime/ReloadTime 除以 100 换算秒；BurstEnergyPerShot 除以 10000 换算百分比；FullChargeDamage 除以 100 换算百分比。
- **技能每级数值**（nikke_skill_levels.csv）：来自 SkillInfoTable（DescriptionValueList），覆盖全部技能组的每一级成长数值，技能组 Id 与 nikke_skills.csv 的技能组 Id 对应。
- **皮肤序号**：00/01/02/…/99 等为各皮肤变体序号；同一角色多皮肤时 images/full、mi、si 内同名序号互相对应。
- **头像 si**：资源合图（Sprite Atlas）导出，尺寸以资源原始裁剪为准（基准 128×128）。
- **立绘 full**：极少数角色皮肤为 2048×2048 原生高清立绘，按资源原样保留。
- **珍藏品**（characters/{code}/favorite/）：每个拥有珍藏品(FavoriteItemTable,FavoriteType=2)的角色含 3 张图——**icon 收藏品场景头像**（FavoriteItemScene_cXXX_00_si, 128×128,~36KB）、**item 收藏品场景半身**（FavoriteItemScene_cXXX_00_mi, 256×512 竖版）、**item_icon 收藏品道具图标**（si_favoriteitem_cXXX_00, 128×128, c112 为 256×256）；场景图取自客户端预渲染的收藏品场景贴图（NAPS 大 bundle），道具图标取自 icons-favoriteitem 整包图集；清单见 data/favorite_items.csv（含收藏品中英名/描述/上限等级与图标引用）；等级数值见 data/favorite_item_levels.csv（品级/等级/属性/收藏品技能等级，21 组 63 行）。
- **谐调魔方**（data/harmony_cubes.csv、data/harmony_cube_levels.csv、data/harmony_cube_skills.csv、data/cube_icons/）：来自 ItemHarmonyCubeTable / ItemHarmonyCubeLevelTable；每种魔方图标 ie_{ResourceId}.png 取自 icons-equip(hd) 整包图集，统一 256×256 透明画布；清单 18 个、等级数值 270 行。**技能属性值**见 harmony_cube_skills.csv（360 行 = 18 魔方 × 2 技能组 × 10 级，取自 SkillInfoTable 组 40071~40242）：每行含技能名称、描述模板、`技能描述_代入`（占位符已替换为数值）、`数值`（DescriptionValueList 非空项，多值时以 | 连接）。
> ⚠ **`图标` 列是「技能图标」（SkillInfoTable.Icon），不是魔方本体图标**。魔方本体图标是 `data/cube_icons/ie_{ResourceId}.png`（18 张各不相同）；技能图标是通用技能图，多个技能可共用同一张（如「防御提升 HC」与「伤害减轻 HC」在源表里都是 `icn_skill_defup_01`，共 33 个技能组共用此防御图）。展示魔方时请用 `cube_icons`，展示技能时才用 `skill_icons`。魔方等级→技能等级见 harmony_cube_levels.csv 的『技能等级』列（如 Lv15 槽1=3 级、槽2=6 级）；升级材料名称（如「遗迹突击魔方电池 / Assault Battery」）见同表『材料名称/材料英文名』列。
- **部队图标**（squad_icons/）：来自 icons-squad(hd) 资源组解包，命名 icn_material_present_squad_<slug>.png，共 49 个；部队清单 69 个（SquadInfoTable），20 个无图标资源（联动/空降小队等），详见 squad_list.csv。
