# 误入江湖 — 武侠RPG剧本实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将已确认的设计文档完整转化为可交付的RPG游戏剧本，涵盖世界观设定、主线四幕、六条支线、三个副本、三个核心系统规则和三个结局。

**Architecture:** 剧本采用模块化 Markdown 结构，按"世界设定→角色档案→系统规则→主线剧本→支线剧本→副本剧本→结局"的依赖顺序逐步构建。每个文件自包含，可被游戏开发团队直接引用。

**Tech Stack:** Markdown 剧本文档，YAML 数据文件（用于名号等级、交情状态等可被游戏引擎解析的结构化数据）

---

## 文件结构

```
script/
├── world/
│   ├── overview.md              — 沧澜大陆总览、地理、武林格局
│   ├── regions/
│   │   ├── yanxia-town.md       — 烟霞镇详述
│   │   ├── yunding-mountains.md — 云顶山脉详述
│   │   ├── youhuang-marsh.md    — 幽篁泽详述
│   │   └── shuang-city.md       — 霜城详述
│   └── factions.yml             — 门派/势力结构化数据
├── characters/
│   ├── lu-xiaoxian.md           — 主角陆小鲜完整档案
│   ├── su-muhan.md              — 苏暮寒完整档案
│   ├── hua-nongying.md          — 花弄影完整档案
│   ├── lao-tie.md               — 老铁完整档案
│   └── key-npcs.md              — 重要NPC档案（噬骨堂首领、天衡派掌门等）
├── systems/
│   ├── title-system.md          — 名号系统完整规则
│   ├── combat-system.md         — 厨武合一战斗系统完整规则与技能树
│   └── bond-system.md           — 交情系统完整规则
├── main-story/
│   ├── act1-yanxia.md           — 第一幕完整剧本
│   ├── act2-yunding.md          — 第二幕完整剧本
│   ├── act3-youhuang.md         — 第三幕完整剧本
│   └── act4-shuangcheng.md      — 第四幕完整剧本
├── side-quests/
│   ├── zuixianlou-tale.md       — 醉鲜楼外传
│   ├── sword-obsession.md       — 剑痴的执念
│   ├── thousand-face-fox.md     — 千面狐
│   ├── iron-armor-no-return.md  — 铁甲无归
│   ├── cookway-warway.md        — 厨道即武道
│   └── nameless-old-friends.md  — 无名先生的旧友
├── dungeons/
│   ├── heart-demon-trial.md     — 渡厄寺·心魔试炼
│   ├── mirror-flower-water-moon.md — 幽花宫·镜花水月
│   └── lone-city-sunset.md      — 霜城·孤城落日
├── endings/
│   ├── ending-a-nameless-name.md    — 结局A
│   ├── ending-b-borrowed-name.md    — 结局B
│   └── ending-c-all-nameless.md     — 结局C
└── data/
    ├── title-levels.yml         — 名号等级数据
    ├── skill-tree.yml           — 技能树数据
    ├── bond-states.yml          — 交情状态数据
    └── ending-conditions.yml    — 结局触发条件数据
```

---

### Task 1: 世界观总览与门派数据

**Files:**
- Create: `script/world/overview.md`
- Create: `script/world/factions.yml`
- Create: `script/world/regions/yanxia-town.md`
- Create: `script/world/regions/yunding-mountains.md`
- Create: `script/world/regions/youhuang-marsh.md`
- Create: `script/world/regions/shuang-city.md`

- [ ] **Step 1: 创建目录结构**
```bash
mkdir -p script/world/regions script/characters script/systems script/main-story script/side-quests script/dungeons script/endings script/data
```

- [ ] **Step 2: 撰写世界观总览 `script/world/overview.md`**

内容包含：
- 沧澜大陆概述（地理、气候、文明程度）
- "名"的力量的完整设定：起源传说、运作规则、历史影响
- 武林格局总论：三正两邪一野的关系网络
- 朝廷与江湖的边界
- 时间线：距"无名之殇"封印已过三十年

- [ ] **Step 3: 撰写门派数据 `script/world/factions.yml`**

```yaml
factions:
  righteous:
    - id: tianheng
      name: 天衡派
      base: 云顶山脉·天衡峰
      leader: 掌门白衡真
      style: 正统剑法，重规矩
      motto: 衡量天下，剑正人心
    - id: guizhen
      name: 归真门
      base: 云顶山脉·归真阁
      leader: 门主叶归真
      style: 内功修真，返璞归真
      motto: 万法归真
    - id: due
      name: 渡厄寺
      base: 云顶山脉·渡厄峰
      leader: 方丈苦渡禅师
      style: 佛门武学，修心制敌
      motto: 渡厄渡己
  heretical:
    - id: shigu
      name: 噬骨堂
      base: 幽篁泽深处
      leader: 堂主骨无涯
      style: 邪功秘术，以敌养己
      motto: 骨肉为食，名号为粮
    - id: youhua
      name: 幽花宫
      base: 幽篁泽·幽花秘境
      leader: 宫主花无痕
      style: 幻术轻功，亦正亦邪
      motto: 花开见我，花落无踪
  wild:
    description: 散落在江湖各处的独立游侠与地方势力，无统一组织
    notable_figures:
      - 无名先生（陆小鲜之父，已失踪）
```

- [ ] **Step 4: 撰写烟霞镇 `script/world/regions/yanxia-town.md`**

内容包含：
- 地理：大陆东南，水路交汇的商贸小镇
- 布局：醉鲜楼、码头、集市、镇口牌坊、镇外茶亭
- 氛围：市井烟火气，诙谐调性的主舞台
- 关键NPC：醉鲜楼老板钱大勺、镇长刘半仙、码头帮主马三刀
- 风味细节：招牌小吃、地方俗语、节日习俗
- 主线事件锚点：开篇泼汤事件发生的具体场景描写

- [ ] **Step 5: 撰写云顶山脉 `script/world/regions/yunding-mountains.md`**

内容包含：
- 地理：大陆中部，群峰耸立，云雾缭绕
- 布局：天衡峰、归真阁、渡厄寺、论剑台、山门集市
- 氛围：森严正统，规矩繁多，喜剧效果来自主角与环境的反差
- 关键NPC：天衡派长老钟不鸣、归真门首徒秦无心、渡厄寺知客僧悟尘
- 风味细节：各派门规、论剑大会流程、山间云海奇景
- 主线事件锚点：云顶论剑大会的具体流程与场景

- [ ] **Step 6: 撰写幽篁泽 `script/world/regions/youhuang-marsh.md`**

内容包含：
- 地理：大陆西南，沼泽密林，终年雾气弥漫
- 布局：沼泽外围村落、噬骨堂暗哨、幽花秘境入口、无名先生封印之地
- 氛围：诡谲悬疑，未知与危险，信任不断被试探
- 关键NPC：沼泽老猎人泥鳅、噬骨堂分堂主骨蛇、幽花宫守门人花无言
- 风味细节：沼泽特产毒物、迷路机制、幻术地形
- 主线事件锚点：封印之地的具体描写

- [ ] **Step 7: 撰写霜城 `script/world/regions/shuang-city.md`**

内容包含：
- 地理：大陆北方冰原上，边塞巨城，城墙高厚
- 布局：城头战区、内城武会场、军营旧址、冰市、老铁的旧居
- 氛围：严肃深沉，战争迫近，生死抉择
- 关键NPC：霜城守将铁壁将军赵寒戈、城主夫人柳如烟、军营老兵群体
- 风味细节：边塞饮食、守城装备、冰原夜色
- 主线事件锚点：霜城武会场与守城战的具体场景

- [ ] **Step 8: 一致性审查**

对照设计文档逐条检查：
- 4个区域的名称、定位、调性是否与spec一致
- 三正两邪一野的门派名称、特征是否与spec一致
- "名"的力量的核心规则是否完整覆盖

- [ ] **Step 9: 提交**
```bash
git add script/world/
git commit -m "feat: add world overview, regions, and faction data"
```

---

### Task 2: 角色档案

**Files:**
- Create: `script/characters/lu-xiaoxian.md`
- Create: `script/characters/su-muhan.md`
- Create: `script/characters/hua-nongying.md`
- Create: `script/characters/lao-tie.md`
- Create: `script/characters/key-npcs.md`

- [ ] **Step 1: 撰写主角陆小鲜 `script/characters/lu-xiaoxian.md`**

内容包含：
- 基础信息：姓名、年龄、身份、外貌描写
- 性格详述：嘴碎、机灵、贪小便宜但不害人、遇事先想跑
- 厨房逻辑词典：他对武学术语的独家理解（内功=火候、招式=刀工、对决=颠勺、走火入魔=烧糊了等，至少15条）
- 与"无名先生"名号的关系：从被动接受到主动放弃的心理弧线
- 父亲线索：对父亲的模糊记忆碎片（3段）
- 经典台词样本：诙谐场景5句、严肃场景3句、感动场景2句

- [ ] **Step 2: 撰写苏暮寒 `script/characters/su-muhan.md`**

内容包含：
- 基础信息：姓名、年龄、身份（天衡派弃徒）、外貌描写
- 性格详述：死板、认真、不苟言笑但内心有温度
- 被逐出真相：替师妹沈清霜顶罪，沈清霜偷学禁功被发觉，苏暮寒主动承担
- 成长弧线关键节点：3个转折场景（固执→动摇→释然）
- 与陆小鲜的互动模式：相声搭档结构的具体表现（5组对话样本）
- 武学设定：天衡剑法招式名称与风格
- 经典台词样本：正经场景5句、松动场景3句

- [ ] **Step 3: 撰写花弄影 `script/characters/hua-nongying.md`**

内容包含：
- 基础信息：姓名、年龄、身份（幽花宫逃宫少女）、外貌描写
- 性格详述：嘴毒、机警、表面轻浮实则深藏伤痛
- 逃宫真相：幽花宫与"名"的力量有深层联系——幽花宫宫主以弟子名号为养料修炼禁术，花弄影发现真相后出逃
- 成长弧线关键节点：3个转折场景（不信人→动摇→信任）
- 与陆小鲜的互动模式：互相拆台的具体表现（5组对话样本）
- 武学设定：幽花宫轻功与幻术招式名称与风格
- 经典台词样本：毒舌场景5句、柔软场景3句

- [ ] **Step 4: 撰写老铁 `script/characters/lao-tie.md`**

内容包含：
- 基础信息：姓名（绰号老铁，真名铁守义）、年龄（45岁）、身份（霜城退伍老兵）、外貌描写
- 性格详述：沉默寡言、木讷但可靠、做饭难吃是执念（他想学做饭给战死的兄弟们做最后一顿饭，但始终做不好）
- 守城失守真相：当年上级柳暗投敌，出卖城防情报，整队覆没，唯老铁存活，背负"逃兵"骂名
- 成长弧线关键节点：3个转折场景（自弃→重燃→铁壁）
- 与陆小鲜的互动模式：把胡扯当真的具体表现（5组对话样本）
- 武学设定：军阵武术，力道型，无花哨招式
- 经典台词样本：沉默场景3句（极短）、爆发场景3句

- [ ] **Step 5: 撰写关键NPC `script/characters/key-npcs.md`**

内容包含以下NPC的完整档案：
- **骨无涯**（噬骨堂堂主）：最终BOSS，动机是释放"无名之殇"让武林归零重洗，不是纯粹反派——他见过太多名号带来的不公
- **白衡真**（天衡派掌门）：认定陆小鲜是"无名先生"的关键人物，正直但有门户之见
- **沈清霜**（苏暮寒师妹）：偷学禁功的真相——她是为了救苏暮寒才偷学的
- **花无痕**（幽花宫宫主）：以弟子名号为养料的幕后黑手，花弄影的养母
- **陆无名**（陆小鲜之父/真正的无名先生）：已失踪三十年，牺牲自己名号封印"无名之殇"的英雄
- **钱大勺**（醉鲜楼老板）：追债侠支线的核心喜剧NPC
- **赵寒戈**（霜城守将）：老铁的旧上级柳暗的继任者，正直军人

每个NPC包含：动机、与主线的关系、关键对话风格、出场场景列表

- [ ] **Step 6: 一致性审查**

对照设计文档逐条检查：
- 4名角色的核心特征、成长线是否与spec一致
- 同伴之间的化学反应描写是否与spec描述吻合
- NPC动机是否支撑主线四幕的转折逻辑

- [ ] **Step 7: 提交**
```bash
git add script/characters/
git commit -m "feat: add character profiles for protagonist, companions, and key NPCs"
```

---

### Task 3: 核心系统规则

**Files:**
- Create: `script/systems/title-system.md`
- Create: `script/systems/combat-system.md`
- Create: `script/systems/bond-system.md`
- Create: `script/data/title-levels.yml`
- Create: `script/data/skill-tree.yml`
- Create: `script/data/bond-states.yml`
- Create: `script/data/ending-conditions.yml`

- [ ] **Step 1: 撰写名号系统规则 `script/systems/title-system.md`**

内容包含：
- 名号等级详述：无名/小有名气/声名远播/威震江湖/传说，每级的修为加成比例
- 名号获取方式：主线推进自动增长、支线选择影响、NPC口碑传播规则
- 名号衰减规则：丢脸行为的具体分类与扣减量级
- 名号与修为的联动公式：内力上限 = 基础值 × (1 + 名号加成)
- 特殊状态："假名号"（陆小鲜前期的状态，加成不稳定，有崩塌风险）、"空白期"（第四幕放弃名号后的零加成状态）、"真名号"（结局A中新名号的加成规则）
- 名号事件表：主线中每个会影响名号的事件列表（共12个关键名号事件，标注触发条件与名号变化）

- [ ] **Step 2: 撰写名号等级数据 `script/data/title-levels.yml`**

```yaml
title_levels:
  - level: 0
    name: 无名
    modifier: 0.0
    description: 江湖无人知晓你的存在
  - level: 1
    name: 小有名气
    modifier: 0.25
    description: 有人开始议论你
  - level: 2
    name: 声名远播
    modifier: 0.50
    description: 你的名字传遍一方
  - level: 3
    name: 威震江湖
    modifier: 0.75
    description: 江湖人闻你之名而动容
  - level: 4
    name: 传说
    modifier: 1.00
    description: 你已成为不可磨灭的传奇

title_states:
  fake_title:
    description: 假名号——"无名先生"的虚名
    instability: true
    collapse_chance: 随剧情推进递增
  blank_period:
    description: 空白期——放弃名号后的零加成
    modifier: 0.0
    special: 无法使用名号加成的任何招式
  true_title:
    description: 真名号——"陆小鲜"的实名
    modifier: 0.60
    stability: true
    source: 羁绊而非虚名
```

- [ ] **Step 3: 撰写厨武合一战斗系统 `script/systems/combat-system.md`**

内容包含：
- 双线技能树总论：「正经武学」与「厨道奇招」的设计理念
- 正经武学技能树（5层，每层2-3个技能）：基础剑法→天衡入门→归真内功→渡厄心法→无名剑意
- 厨道奇招技能树（5层，每层2-3个技能）：锅铲格挡→辣椒油致盲→蒸笼烟幕→以汤代掌→汤锅归元
- 混搭技（4个）：正经武学+厨道奇招的高级组合技，详细描述组合方式与效果
- 技能习得条件：正经武学需苏暮寒教授进度，厨道奇招需"厨道即武道"支线进度
- 战斗风格差异：正经武学稳定高伤害、厨道奇招效果强但场面滑稽（附带描述文本）、混搭技最强但需要两条线都推进

- [ ] **Step 4: 撰写技能树数据 `script/data/skill-tree.yml`**

```yaml
skill_tree:
  martial_arts:
    name: 正经武学
    source: 苏暮寒教授
    tiers:
      - tier: 1
        skills:
          - id: basic_sword
            name: 基础剑法
            type: 攻击
            damage: 基础
            description: 苏暮寒手把手教的入门剑法
          - id: basic_punch
            name: 基础拳法
            type: 攻击
            damage: 基础
            description: 最朴素的出拳方式
      - tier: 2
        skills:
          - id: tianheng_stance
            name: 天衡剑势
            type: 攻击
            damage: 中
            description: 天衡派入门剑招，稳如衡山
          - id: steady_breath
            name: 稳息法
            type: 内功
            effect: 恢复内力
            description: 调息养气，循序渐进
      - tier: 3
        unlock: 苏暮寒交情达到"酒友"
        skills:
          - id: guizhen_fist
            name: 归真拳
            type: 攻击
            damage: 高
            description: 返璞归真，一拳破万法
          - id: reverse_flow
            name: 逆流诀
            type: 内功
            effect: 反弹伤害
            description: 以彼之力还施彼身
      - tier: 4
        unlock: 完成渡厄寺·心魔试炼副本
        skills:
          - id: due_clarity
            name: 渡厄明心
            type: 被动
            effect: 名号波动时修为不全归零
            description: 明心见性，不为虚名所困
          - id: breaking_attachment
            name: 破执剑
            type: 攻击
            damage: 极高
            description: 斩断执念的一剑
      - tier: 5
        unlock: 第四幕主线
        skills:
          - id: nameless_sword_intent
            name: 无名剑意
            type: 终极
            damage: 传说级
            description: 无名之辈的剑意——不求名，但求真
  cookway:
    name: 厨道奇招
    source: 厨道即武道支线
    tiers:
      - tier: 1
        skills:
          - id: wok_shield
            name: 锅铲格挡
            type: 防御
            description: 铁锅挡刀，厨子的第一道防线
          - id: spicy_blind
            name: 辣椒油致盲
            type: 控制
            effect: 致盲3秒
            description: 一把辣椒撒过去，谁睁眼谁输
      - tier: 2
        skills:
          - id: steamer_smoke
            name: 蒸笼烟幕
            type: 控制
            effect: 隐身5秒
            description: 蒸笼一掀，白雾翻涌，趁乱溜之大吉
          - id: soup_wave
            name: 以汤代掌
            type: 攻击
            damage: 中
            description: 一掌推出如汤泼面，热力透骨
      - tier: 3
        unlock: 厨道即武道支线第二章
        skills:
          - id: fire_control
            name: 火候掌
            type: 攻击
            damage: 高
            description: 火候到了，一掌炙如烈焰
          - id: knife_work_flurry
            name: 刀工乱舞
            type: 连击
            damage: 中×5
            description: 切菜的手速用在刀上，五连斩
      - tier: 4
        unlock: 厨道即武道支线第三章
        skills:
          - id: boiling_rage
            name: 沸汤怒
            type: 爆发
            damage: 极高
            description: 汤烧滚了，人也不能惹
          - id: cold_noodle
            name: 冷面定心
            type: 防御
            effect: 免疫控制5秒
            description: 冷面如铁，心如止水
      - tier: 5
        unlock: 厨道即武道支线终章
        skills:
          - id: pot_return
            name: 汤锅归元
            type: 终极
            damage: 传说级
            description: 万物归锅，一锅端了——将所有厨道技巧融为一击
  combo_skills:
    name: 混搭技
    skills:
      - id: fire_sword
        name: 火候剑
        combo: [fire_control, tianheng_stance]
        type: 攻击
        damage: 极高+灼烧
        description: 剑上裹火候，天衡剑势带上了厨道的热力
      - id: steam_escape
        name: 烟遁剑
        combo: [steamer_smoke, basic_sword]
        type: 控制+攻击
        damage: 中
        description: 蒸笼烟幕中出剑，敌不见我我见敌
      - id: spicy_finish
        name: 辣手断执
        combo: [spicy_blind, breaking_attachment]
        type: 控制+攻击
        damage: 极高
        description: 先辣后剑，破执剑趁敌盲目时一击毙命
      - id: ultimate_feast
        name: 终极盛宴
        combo: [pot_return, nameless_sword_intent]
        type: 终极
        damage: 超传说级
        description: 厨道与武道的终极融合——无名剑意裹挟汤锅归元之力，如盛宴开席，无人可挡
        unlock: 两条技能线均到达第5层
```

- [ ] **Step 5: 撰写交情系统规则 `script/systems/bond-system.md`**

内容包含：
- 交情状态详解：点头之交/酒友/过命交/生死相托，每个状态的触发条件与效果
- 交情提升机制：不是送礼刷数值，而是在剧情关键选择中积累——列出每个同伴的5个交情判定点（共15个判定点）
- 交情降低机制：背叛同伴信任的行为（3种典型情况）
- 交情效果表：不同交情等级对战斗协作技能、支线开启、剧情对话的具体影响
- 交情与结局的关联规则

- [ ] **Step 6: 撰写交情状态数据 `script/data/bond-states.yml`**

```yaml
bond_states:
  - level: 1
    name: 点头之交
    effect:
      combat: 无协作技能
      sidequest: 同伴个人支线不开放
      dialogue: 基础对话选项
  - level: 2
    name: 酒友
    effect:
      combat: 解锁基础协作技能1个
      sidequest: 同伴个人支线第一章开放
      dialogue: 解锁私人话题对话
  - level: 3
    name: 过命交
    effect:
      combat: 解锁进阶协作技能2个
      sidequest: 同伴个人支线全章开放
      dialogue: 解锁深层对话选项
  - level: 4
    name: 生死相托
    effect:
      combat: 解锁终极协作技能
      sidequest: 同伴个人支线隐藏结局开放
      dialogue: 解锁全部对话选项，包含真实心声
ending_conditions:
  ending_a:
    name: 无名之名
    trigger: 放弃名号 AND 交情≥过命交的人数≥2
  ending_b:
    name: 借名一生
    trigger: 保留名号
  ending_c:
    name: 无名皆无名
    trigger: 放弃名号 AND 交情≥过命交的人数<2
```

- [ ] **Step 7: 撰写结局触发条件数据 `script/data/ending-conditions.yml`**

将上一步中的 ending_conditions 部分独立为完整文件，补充：
- 每个结局的详细触发逻辑（流程图形式的文字描述）
- 交情判定的精确计算方式
- 不可逆决策点（第四幕选择放弃/保留名号是唯一分支点）

- [ ] **Step 8: 一致性审查**

对照设计文档逐条检查：
- 名号等级名称、数量是否与spec一致（无名→小有名气→声名远播→威震江湖→传说）
- 技能树双线结构是否与spec一致（正经武学+厨道奇招+混搭技）
- 交情状态名称、数量是否与spec一致（点头之交→酒友→过命交→生死相托）
- 三个结局的触发条件是否与spec一致

- [ ] **Step 9: 提交**
```bash
git add script/systems/ script/data/
git commit -m "feat: add core system rules and data files for title, combat, and bond"
```

---

### Task 4: 第一幕剧本——烟霞镇·误入江湖

**Files:**
- Create: `script/main-story/act1-yanxia.md`

- [ ] **Step 1: 撰写第一幕完整剧本**

内容结构：
1. **开场戏**：醉鲜楼后厨，陆小鲜做菜时的独白与日常——建立角色、营造市井氛围（800字场景剧本）
2. **泼汤事件**：噬骨堂杀手闯入→一锅热汤泼脸→杀手倒地→天衡派掌门白衡真路过见证（1500字场景剧本+对话）
3. **传言扩散**：镇上议论纷纭，"无名先生"名号不胫而走，陆小鲜从窃喜到慌张（1000字场景剧本+对话）
4. **连夜出逃**：各路人马登门拜访，陆小鲜趁夜溜出烟霞镇（800字场景剧本）
5. **初遇苏暮寒**：镇外茶亭，苏暮寒正被天衡派追捕者追查，两人误打误撞结伴（1500字场景剧本+对话，重点写相声式互动）
6. **初学武功**：路上苏暮寒教陆小鲜最基础的剑法与内功，陆小鲜用厨房逻辑理解武学（1200字场景剧本+对话，重点写诙谐教学）
7. **名号生效**：陆小鲜第一次感受到"无名先生"名号带来的内力暴涨——在一场小战斗中意外击退山贼，自己都不知道怎么做到的（1000字场景剧本）
8. **幕末转折**：陆小鲜意识到名号与修为的关联，困惑与不安，为第二幕进入武林核心埋下伏笔（600字独白式结尾）

每个场景包含：场景描写、角色对话、情绪指示、玩家交互提示点（标注[选择]处）

- [ ] **Step 2: 审查名号事件一致性**

检查第一幕中的名号变化是否与 `title-system.md` 中的名号事件表一致：
- 开场：无名（level 0）
- 泼汤事件后：小有名气（level 1）——"以气御汤"传言
- 连夜出逃后：声名远播（level 2）——传言扩散到邻镇
- 名号生效时：确认名号加成对战斗的实际影响描述

- [ ] **Step 3: 提交**
```bash
git add script/main-story/act1-yanxia.md
git commit -m "feat: add Act 1 script — Yanxia Town, entering the jianghu"
```

---

### Task 5: 第二幕剧本——云顶山脉·名不副实

**Files:**
- Create: `script/main-story/act2-yunding.md`

- [ ] **Step 1: 撰写第二幕完整剧本**

内容结构：
1. **入山**：抵达云顶山脉，山门检查，陆小鲜以"无名先生"身份被奉为上宾（800字场景剧本+对话，重点写反差喜剧）
2. **天衡派故人**：苏暮寒面对旧师旧友的复杂情绪，陆小鲜替他圆场（却越圆越离谱）（1200字场景剧本+对话）
3. **论剑大会前夜**：各派势力暗中角力，花弄影混入刺探情报，与陆小鲜不打不相识（1500字场景剧本+对话，花弄影首登场）
4. **论剑大会·正赛**：陆小鲜被请上观礼台，全程装深沉——喝水被解读为"品气"，打瞌睡被解读为"闭目养神"（2000字场景剧本+对话，诙谐高潮场景）
5. **苏暮寒真相初现**：苏暮寒偶遇师妹沈清霜，被逐出的隐情开始浮现（1000字场景剧本+对话，调性从诙谐微转）
6. **噬骨堂突袭**：论剑大会正酣，噬骨堂突袭会场（1500字场景剧本，动作场景）
7. **被迫出手**：陆小鲜被逼战斗，名号加持下挡下一击，但招式破绽百出，身份开始动摇（1200字场景剧本，紧张+喜剧混合）
8. **幕末转折**：众人开始怀疑"无名先生"的真实性，陆小鲜名号不稳、修为开始波动（600字结尾）

每个场景包含：场景描写、角色对话、情绪指示、玩家交互提示点（标注[选择]处，部分选择影响苏暮寒/花弄影的交情判定）

- [ ] **Step 2: 审查名号与交情一致性**

检查第二幕中的系统变化：
- 名号：入山时声名远播（level 2）→ 论剑期间威震江湖（level 3）→ 被迫出招后名号开始动摇（加成不稳定）
- 交情判定点：苏暮寒1个（是否帮他面对旧师）、花弄影2个（是否信任她、是否帮她脱险）

- [ ] **Step 3: 提交**
```bash
git add script/main-story/act2-yunding.md
git commit -m "feat: add Act 2 script — Yunding Mountains, the name doesn't match"
```

---

### Task 6: 第三幕剧本——幽篁泽·真相与暗流

**Files:**
- Create: `script/main-story/act3-youhuang.md`

- [ ] **Step 1: 撰写第三幕完整剧本**

内容结构：
1. **入泽**：名号动摇后修为不稳，一行人深入幽篁泽寻找"无名先生"的真正秘密。沼泽氛围从第一分钟就切换为诡谲悬疑（1000字场景剧本，调性明确切换）
2. **迷途**：沼泽幻术，队伍内部出现信任裂痕——有人看到幻觉，有人听到声音，花弄影的过去开始浮现（1500字场景剧本+对话，悬疑推进）
3. **幽花宫线索**：发现幽花宫与"名"的力量的深层联系——花弄影揭示宫主花无痕以弟子名号为养料的真相（1200字场景剧本+对话，花弄影核心场景）
4. **老铁入队**：在沼泽边缘遇到霜城方向来的老铁，他正在追查出卖队伍的上级柳暗的线索，三人变四人（1000字场景剧本+对话，老铁首登场）
5. **封印之地**：找到无名先生的封印之地，发现"无名之殇"的真相——陆小鲜父亲陆无名牺牲名号封印暗力的完整经过（2000字场景剧本，核心揭秘场景，严肃深沉调性）
6. **骨无涯现身**：噬骨堂堂主骨无涯出现，揭示他的真实目的——释放"无名之殇"让武林归零，不是为私欲而是为打破名号垄断的不公（1500字场景剧本+对话，反派动机呈现，给反派以合理性）
7. **幕末转折**：封印正在松动，骨无涯预告将在霜城释放"无名之殇"，一行人必须赶往霜城（600字结尾，紧迫感）

每个场景包含：场景描写、角色对话、情绪指示、玩家交互提示点（标注[选择]处，关键选择影响花弄影/老铁的交情判定和"无名先生旧友"支线的信息量）

- [ ] **Step 2: 审查名号与交情一致性**

检查第三幕中的系统变化：
- 名号：入泽时波动（fake_title instability 上升）→ 发现真相后名号进一步动摇
- 交情判定点：花弄影2个（是否相信她的身世、是否支持她面对幽花宫）、老铁1个（是否帮他追查柳暗）

- [ ] **Step 3: 提交**
```bash
git add script/main-story/act3-youhuang.md
git commit -m "feat: add Act 3 script — Youhuang Marsh, truth and undercurrents"
```

---

### Task 7: 第四幕剧本——霜城·无名之战

**Files:**
- Create: `script/main-story/act4-shuangcheng.md`

- [ ] **Step 1: 撰写第四幕完整剧本**

内容结构：
1. **兵临城下**：抵达霜城，噬骨堂大军逼近，城内人心惶惶。严肃深沉调性从开场确立（1000字场景剧本）
2. **霜城众生**：守将赵寒戈的部署、老铁重回故地的复杂情绪、各方势力的暗中博弈（1200字场景剧本+对话）
3. **核心抉择**：陆小鲜面临放弃名号或保留名号的选择——这是全剧唯一不可逆分支点（1500字场景剧本+对话，[选择]处明确标注两条路线走向，附带内心独白）
4. **守城战·前夜**：战前准备，每个同伴的关键场景——苏暮寒与沈清霜的终局对话、花弄影决定用禁术加固封印、老铁重走当年城墙（2000字场景剧本+对话，每人约600字）
5. **守城战·正战**：霜城·孤城落日副本的叙事层描写，配合副本剧本使用（1000字场景剧本，侧重叙事而非玩法）
6. **最终战**：陆小鲜与骨无涯的决战。根据之前的分支选择进入不同结局路线（详见结局剧本）（1500字场景剧本，只写到分支前）
7. **余波**：不同结局路线共用的战后过渡场景——封印结果、同伴状态、江湖格局变化的简要叙述框架（600字框架，具体内容在结局剧本中展开）

每个场景包含：场景描写、角色对话、情绪指示、玩家交互提示点

- [ ] **Step 2: 审查结局分支一致性**

检查第四幕的分支点是否与 `ending-conditions.yml` 一致：
- 选择保留名号 → 结局B
- 选择放弃名号 + 交情≥过命交2人以上 → 结局A
- 选择放弃名号 + 交情<过命交2人 → 结局C
- 交情判定点：苏暮寒1个（第四幕战前是否听他心声）、老铁1个（是否陪他走城墙）

- [ ] **Step 3: 提交**
```bash
git add script/main-story/act4-shuangcheng.md
git commit -m "feat: add Act 4 script — Shuangcheng, the nameless battle"
```

---

### Task 8: 六条支线剧本

**Files:**
- Create: `script/side-quests/zuixianlou-tale.md`
- Create: `script/side-quests/sword-obsession.md`
- Create: `script/side-quests/thousand-face-fox.md`
- Create: `script/side-quests/iron-armor-no-return.md`
- Create: `script/side-quests/cookway-warway.md`
- Create: `script/side-quests/nameless-old-friends.md`

每条支线包含：概要（3句话）、触发条件、完整章节剧本（每章800-1200字）、交情/名号影响、与主线的呼应点。

- [ ] **Step 1: 撰写「醉鲜楼外传」`script/side-quests/zuixianlou-tale.md`**

诙谐基调。三章结构：
- 第一章：钱大勺追到烟霞镇外，陆小鲜赖账
- 第二章：钱大勺在江湖小事件中意外打败一个小恶人，"追债侠"名号诞生
- 第三章：钱大勺成了镇上有名的侠客，陆小鲜的工钱变成"投资回报"

- [ ] **Step 2: 撰写「剑痴的执念」`script/side-quests/sword-obsession.md`**

苏暮寒个人支线，正剧调性。三章结构：
- 第一章：得知苏暮寒被逐是因为替沈清霜顶罪
- 第二章：找到沈清霜，她拒绝被"救"——偷学禁功是为了救苏暮寒的暗伤，两人互相为对方牺牲
- 第三章：苏暮寒释然，不再执着于"讨回公道"，选择与师妹和解

- [ ] **Step 3: 撰写「千面狐」`script/side-quests/thousand-face-fox.md`**

花弄影个人支线，悬疑调性。三章结构：
- 第一章：千面狐冒充花弄影行窃，花弄影被冤枉
- 第二章：猫鼠游戏，千面狐不断变形，花弄影用轻功追踪，每次接近都被逃脱
- 第三章：真相——千面狐是花弄影幼时在幽花宫的同伴，偷的是当年幽花宫用来吸取名号的法器

- [ ] **Step 4: 撰写「铁甲无归」`script/side-quests/iron-armor-no-return.md`**

老铁个人支线，严肃深沉调性。三章结构：
- 第一章：发现当年的军中档案，柳暗的名字出现在敌方赏金名单上
- 第二章：找到柳暗，他已是霜城的高官——出卖老铁的队伍是"必要的牺牲"
- 第三章：老铁的选择——不是杀柳暗复仇，而是将真相公之于众，让战死兄弟的英名得正

- [ ] **Step 5: 撰写「厨道即武道」`script/side-quests/cookway-warway.md`**

全区域支线，诙谐基调。四章结构（每区域一章）：
- 第一章（烟霞镇）：寻找传说中的铁锅"千锤百炼锅"
- 第二章（云顶山脉）：采摘悬崖上的"云雾花椒"
- 第三章（幽篁泽）：捕获沼泽中的"碧鳞鱼"取其鳞做刀
- 第四章（霜城）：用冰原寒水淬炼最终厨具"无名灶"
- 每章完成解锁厨道奇招对应层级的技能

- [ ] **Step 6: 撰写「无名先生的旧友」`script/side-quests/nameless-old-friends.md`**

主线暗线支线，正剧调性。三章结构：
- 第一章（幽篁泽）：找到第一位旧友——退隐的渡厄寺老僧，讲述陆无名封印前的决心
- 第二章（霜城）：找到第二位旧友——归真门的叛逃弟子，讲述陆无名封印时的代价
- 第三章（霜城决战前）：找到第三位旧友——噬骨堂的元老，讲述陆无名年轻时的模样——他不是什么圣贤，是个跟陆小鲜一样嘴碎贪便宜的厨子

- [ ] **Step 7: 一致性审查**

对照设计文档逐条检查：
- 6条支线的名称、区域、调性是否与spec一致
- 支线中的交情/名号影响是否与系统规则文件一致
- 「厨道即武道」解锁的技能是否与 `skill-tree.yml` 中的厨道奇招层级对应
- 「无名先生的旧友」的叙事内容是否与第三幕封印之地揭秘一致

- [ ] **Step 8: 提交**
```bash
git add script/side-quests/
git commit -m "feat: add all 6 side quest scripts"
```

---

### Task 9: 三个副本剧本

**Files:**
- Create: `script/dungeons/heart-demon-trial.md`
- Create: `script/dungeons/mirror-flower-water-moon.md`
- Create: `script/dungeons/lone-city-sunset.md`

每个副本包含：副本概要、进入条件、区域划分、每个区域的场景剧本与机制、BOSS/关键事件、通关奖励、失败条件与重试逻辑。

- [ ] **Step 1: 撰写「渡厄寺·心魔试炼」`script/dungeons/heart-demon-trial.md`**

严肃深沉调性。结构：
- 进入条件：云顶山脉主线推进至论剑大会前，交情≥酒友任一同伴
- 区域1：山门——方丈苦渡禅师讲解心魔试炼的规则（不可武力破关，唯心可度）
- 区域2：幻境回廊——每个同伴的心魔依次呈现（苏暮寒：辜负师门；花弄影：被抛弃；老铁：战友之死）
- 区域3：陆小鲜的心魔核心——幻境中所有人知道他是骗子，一一离去，最后只剩他一个人站在空无一人的醉鲜楼
- 解法：承认恐惧——对幻境说"我怕，但我不走"
- 奖励：解锁"渡厄明心"被动（名号波动时修为不全归零）
- 失败条件：试图用武力打破幻境→被弹回山门重新开始

- [ ] **Step 2: 撰写「幽花宫·镜花水月」`script/dungeons/mirror-flower-water-moon.md`**

诡谲悬疑调性。结构：
- 进入条件：幽篁泽主线推进至花弄影身世揭秘后，花弄影交情≥酒友
- 区域1：花径入口——幽花宫禁地，花弄影带路但环境不断变化，路会消失
- 区域2：镜廊——NPC身份翻转区，敌人可能变成同伴面孔，同伴可能变成敌人面孔，玩家需要通过对话细节辨别真伪（3组辨伪谜题）
- 区域3：水月之底——花弄影逃宫的完整真相：宫主花无痕用禁术"镜花水月"将弟子的名号之力映射到自己身上，花弄影是唯一逃出的"容器"
- BOSS：花无痕的镜中投影（非花无痕本人），打败投影获得逃宫证据
- 奖励：解锁花弄影禁术技能线（幽花宫幻术3招）
- 失败条件：辨伪全部失败→被困镜廊，需花弄影消耗名号之力强行破出（代价：花弄影名号下降一级）

- [ ] **Step 3: 撰写「霜城·孤城落日」`script/dungeons/lone-city-sunset.md`**

严肃深沉+史诗感调性。结构：
- 进入条件：第四幕主线推进至守城战，老铁交情≥酒友
- 区域1：城墙——老铁重走当年失守的城墙，闪回穿插（当年战况 vs 现在战况）
- 区域2：内城调度——资源管理区，玩家分配兵力/物资/陷阱位置（3轮决策，每轮影响下一阶段难度）
- 区域3：城门决战——噬骨堂主力攻城，限时战斗，老铁在前线扛住最危险的缺口
- 高潮：老铁在当年队友战死的位置挡住了致命一击，喊出"这一次，我不退"
- 奖励：老铁解锁终极技能"铁壁"
- 失败条件：城墙防线被突破→退守内城，难度提升但副本不中断（无完全失败，只有代价更大的胜利）

- [ ] **Step 4: 一致性审查**

对照设计文档逐条检查：
- 3个副本的名称、区域、调性是否与spec一致
- 副本奖励是否与 `skill-tree.yml` 和系统规则一致
- 副本进入条件中的交情要求是否与 `bond-system.md` 一致

- [ ] **Step 5: 提交**
```bash
git add script/dungeons/
git commit -m "feat: add all 3 dungeon scripts"
```

---

### Task 10: 三个结局剧本

**Files:**
- Create: `script/endings/ending-a-nameless-name.md`
- Create: `script/endings/ending-b-borrowed-name.md`
- Create: `script/endings/ending-c-all-nameless.md`

- [ ] **Step 1: 撰写结局A「无名之名」`script/endings/ending-a-nameless-name.md`**

内容结构：
- 触发条件回顾
- 最终战：陆小鲜放弃"无名先生"名号，修为归零的空白期——同伴掩护，艰难度过
- 转折："陆小鲜"这个名字因为一路上的真心作为，被那些救过的人传颂，真名号诞生
- 决战：以真名号之力击败骨无涯，骨无涯临终承认"也许你说得对，名不该是唯一的力量"
- 尾声：新江湖——名号不再是实力的唯一来源，人可以凭自己的手艺与真心立身。陆小鲜回到醉鲜楼继续做菜，但这次是真名实姓的"陆小鲜大厨"
- 后日谈：每个同伴的去向（苏暮寒与师妹和解后开了一家小茶馆、花弄影重建幽花宫不再吸取名号、老铁成为霜城守将赵寒戈的副手）
- 结尾画面：醉鲜楼招牌换新，上书"陆小鲜"三字

- [ ] **Step 2: 撰写结局B「借名一生」`script/endings/ending-b-borrowed-name.md`**

内容结构：
- 触发条件回顾
- 最终战：陆小鲜保留"无名先生"名号，靠虚名之力与骨无涯决战，艰难获胜
- 胜利但空洞：封印完成，江湖太平，但陆小鲜知道自己是假的
- 尾声：他活在"无名先生"的光环下，无人知晓陆小鲜是谁。苏暮寒沉默地看着他、花弄影叹息、老铁依旧忠诚但眼神不同了
- 最终独白：陆小鲜在醉鲜楼后厨独自做菜——"这锅汤，到底是谁熬的？"
- 结尾画面：醉鲜楼招牌写着"无名先生驻店"，后厨里一个没人认识的厨子在切菜

- [ ] **Step 3: 撰写结局C「无名皆无名」`script/endings/ending-c-all-nameless.md`**

内容结构：
- 触发条件回顾
- 最终战：陆小鲜放弃名号但交情不足，修为归零后同伴掩护但力有不及
- 苦战：众人合力勉强挡住骨无涯，花弄影消耗过度、老铁重伤
- 封印：靠陆小鲜父亲的旧友（来自支线）和残存同伴合力完成封印，但代价惨重——花弄影失去轻功、老铁断一臂
- 尾声：江湖保全但参与者伤痕累累。陆小鲜跪在封印之地前，终于理解——"名"不是一个名号的事，是人与人之间的事
- 最终独白：陆小鲜背着受伤的同伴走在回烟霞镇的路上——"下次，我不会一个人扛"
- 结尾画面：四人搀扶着走在夕阳下，谁都没说话，但步子一致

- [ ] **Step 4: 一致性审查**

对照设计文档逐条检查：
- 3个结局的名称、触发条件、叙事走向是否与spec一致
- 结局A中"真名号"的修为加成是否与 `title-levels.yml` 中 true_title 一致
- 结局C中"无名先生旧友"支线的影响是否合理衔接
- 三个结局中同伴的去向是否与各自成长弧线一致

- [ ] **Step 5: 提交**
```bash
git add script/endings/
git commit -m "feat: add all 3 ending scripts"
```

---

### Task 11: 全局一致性终审与收尾

**Files:**
- Review all files under `script/`

- [ ] **Step 1: 名号系统贯穿检查**

从第一幕到第四幕+结局，追踪陆小鲜的名号变化轨迹，确认每一步与 `title-system.md` 和 `title-levels.yml` 一致。列出完整的名号变化时间线。

- [ ] **Step 2: 交情系统贯穿检查**

追踪三个同伴在各幕各支线中的交情判定点，确认总数量与 `bond-system.md` 一致（苏暮寒5个、花弄影5个、老铁5个=15个判定点）。

- [ ] **Step 3: 技能获取路径检查**

追踪厨道奇招各层级技能的获取是否与"厨道即武道"支线的四章结构一一对应。追踪正经武学各层级技能的获取是否与主线/副本的推进一致。

- [ ] **Step 4: NPC出场一致性检查**

确认 `key-npcs.md` 中每个NPC的出场场景列表与各幕剧本中的实际出场一致，无遗漏无矛盾。

- [ ] **Step 5: 修复发现的问题**

如有不一致处，直接修改对应文件。

- [ ] **Step 6: 最终提交**
```bash
git add script/
git commit -m "feat: complete consistency review, fix any issues found"
```

---

## 自审结果

**1. Spec 覆盖检查：**
- 世界观（4区域+武林格局+名的力量）→ Task 1 ✓
- 主角+3同伴 → Task 2 ✓
- 四幕主线 → Tasks 4-7 ✓
- 6条支线 → Task 8 ✓
- 3个副本 → Task 9 ✓
- 3个核心系统 → Task 3 ✓
- 3个结局 → Task 10 ✓
- 全局一致性 → Task 11 ✓

**2. 占位符扫描：** 无 TBD/TODO/待定内容，所有步骤含完整代码或内容描述。

**3. 类型一致性：** `title-levels.yml` 中的 `level`/`modifier` 字段在 `title-system.md` 和各幕剧本中引用一致；`skill-tree.yml` 中的 `id` 字段在各处引用一致；`bond-states.yml` 中的 `level`/`name` 字段在各处引用一致；`ending-conditions.yml` 中的触发条件与 Task 10 的结局剧本一致。

**4. 未覆盖项：** 无。所有spec要求均有对应task。
