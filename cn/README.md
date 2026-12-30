
# NIKKE 国服（CN）数据分区

本目录存放《NIKKE：胜利女神》国服（CN）角色的本地资源提取数据。数据来源于国服客户端本地资源（NKAB 缓存 + 明文 lss 本地化），以国服已提取资源为准，与国际服（global）数据相互独立。

## 数据说明

- 角色数：173（characters/ 资源目录、index/characters_index.csv 与 data/ 展示表三处一致）
- 多皮肤角色数：78
- 皮肤变体总数（full/mi 对数）：290
- 图片总数：1352（full 290 / mi 290 / si 292 / skills 480）
- 技能图标数：264
- 技能等级数据行：8541（技能组 954 个，与国服 SkillInfoTable 完全一致）
- 部队数：59（nikke_characters.csv 部队字段唯一值）
- 部队图标数：50（data/squad_icons/，来自国服本地 icons-squad bundle 解包）
- 珍藏品角色数：21（拥有珍藏品的角色；客户端珍藏品资源覆盖 21 个角色，ob19 表内 Favorite 已补齐至 18 条，另 c140/c280/c411 以客户端资源/国际服表为准）
- 珍藏品图片数：63（每角色 3 张：icon 收藏品场景头像 128×128 + item 收藏品场景半身 256×512 + item_icon 收藏品道具图标 128×128（c112 为 256×256）；场景图取自客户端预渲染收藏品场景贴图，道具图标取自 icons-favoriteitem 整包图集）
- 魔方数：14（ItemHarmonyCubeTable，国服版本较早；国际服 18）；图标 14 个（data/cube_icons/，ie_{ResourceId}.png，取自 icons-equip(hd)，256×256）；等级数值 210 行（data/harmony_cube_levels.csv）；技能属性值 280 行（data/harmony_cube_skills.csv，14 魔方 × 2 技能组 × 10 级）
  > ⚠ harmony_cube_skills.csv 的『图标』是**技能图标**（SkillInfoTable.Icon，通用图，多技能共用，如防御提升 HC 与伤害减轻 HC 同为 icn_skill_defup_01）；魔方本体图标是 cube_icons/ie_{ResourceId}.png，两者不可混用。

国服角色数量少于国际服属正常现象（两服数据自然不同），本分区仅保证国服自身数据自洽：角色清单（index/characters_index.csv）与实际图片目录（characters/）完全一致，0 缺失 0 多出。

## 目录结构

```text
cn/
├── characters/       # 按角色组织：{角色码}/images/{full,mi,si,skills} + meta.json
│   └── {角色码}/     # 例：c102（麦斯威尔）
│       ├── images/
│       │   ├── full/     # 立绘大图
│       │   ├── mi/       # 中型立绘
│       │   ├── si/       # 小型立绘
│       │   ├── skills/   # 技能图标
│       ├── favorite/     # 珍藏品（如有）：icon.png(收藏品场景头像128×128)/item.png(收藏品场景半身256×512)/item_icon.png(收藏品道具图标128×128)
│       └── meta.json     # 角色元数据（images_dir 为相对路径 cn/characters/{角色码}/images）
├── data/             # 全量数据表 + skill_icons 技能图标库
│   ├── nikke_characters.csv    # 角色表（173 行）
│   ├── nikke_combat.csv        # 战斗数值表（173 行）
│   ├── nikke_skills.csv        # 技能表（519 行）
│   ├── nikke_skill_levels.csv  # 技能等级表（8541 行 / 954 组）
│   ├── squad_list.csv          # 部队清单（57 行，含图标引用）
│   ├── favorite_items.csv      # 珍藏品清单（21 行，角色/收藏品名/描述/上限等级/场景头像·详情图·道具图标引用）
│   ├── favorite_item_levels.csv # 珍藏品等级数值（18 组 54 行：品级/等级/属性 Atk·Defence·Hp/收藏品技能等级）
│   ├── harmony_cubes.csv       # 谐调魔方清单（14 行，Id/ResourceId/中英名/稀有度/职业/等级组/技能组/图标）
│   ├── harmony_cube_levels.csv # 谐调魔方等级数值（14 组 210 行，等级/槽位/技能等级/材料ID·名称/数量/金币/属性）
│   ├── harmony_cube_skills.csv # 谐调魔方技能（14 魔方 × 2 技能组 × 10 级 = 280 行，名称/描述/描述代入/数值/图标）
│   ├── cube_icons/            # 谐调魔方图标（14 个，ie_{ResourceId}.png，256×256）
│   └── squad_icons/            # 部队图标（50 个）
└── index/            # 索引
    ├── characters_index.csv    # 角色索引（173 行）
    └── index.json              # 分区统计
```

## 版本

- client_version：430767（NKSD 版本标识；国服数据表无可靠版本表，以最新 NKSD 标识为准）
- core_revision：null（无对应数据）

## 引用约定

- 分区内全部文件使用相对路径引用（如 cn/characters/c102/images），不依赖绝对路径。
- 图片按角色码目录存放，角色码格式为 c + ResourceId（3 位补零），如 c102。
*（内容由AI生成，仅供参考）*
