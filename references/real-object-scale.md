# 实物尺寸与比例换算表（real-object-scale.md）

用于在提示词中给出「有实物依据的比例」。先搜实物图确认真实规格，再用本表的换算方法把尺寸换成「占人物身高的比例 + 对应身体部位」。

## 一、搜实物图流程（优先于查表）

当画面含具体物件（桌子、床、门、椅子、杯子、汽车、楼梯等）时：

1. **搜索**：调用 WebSearch，`result_type="image"`，query 形如 `「咖啡馆圆桌 尺寸 实物」「办公椅 座高 标准」`。查看真实照片，确认形状与规格；必要时再搜一次带「尺寸/规格/mm/cm」关键词的页面取数值。
2. **记录**：记下「物件 + 实际尺寸（cm）+ 形态特征」（例：咖啡馆小圆桌 直径 60cm、高 72cm；实木、单柱底座）。
3. **对照标准表**：搜到的数值与本文件标准表一致或相近即可用；搜不到时直接用本表。
4. **换算**：按第三节方法换算成「占比 + 身体部位」。
5. **记住参考图可复用**：搜到的实物图可留作参考图，直接随 ImageGen 参考图参数传入，让模型照着真实比例画（"refer to image 1 for the table's proportions"）。

> 原则：搜到的实物照片只是「比例尺来源」，不需要让生成图照抄这张照片的款式；款式仍按你的画面设定走。

## 二、常见物件标准尺寸表（成人基准：男 172cm / 女 160cm，女 160cm ≈ 身高 100% 基准）

| 物件 | 标准尺寸（cm） | 换算到 160cm 人物 | 男性 172cm 参考 |
|---|---|---|---|
| 标准门高 | 200–210 | 125–131% 身高，门框高出一头多 | 门框高过头顶约 20–30cm |
| 门把手离地 | 100 | 62%，约腰/肘高度 | 约肘高 |
| 餐桌/咖啡桌高 | 70–75 | 44–47%，站立时到髋部/大腿根 | 到髋部偏下 |
| 坐姿时桌面高度 | 70–75 | 约胸口高度（坐姿臀高 45 + 坐姿胸高约 55–60） | 约胸口 |
| 书桌高 | 75 | 47%，站立到髋部 | 到髋部 |
| 办公椅坐高 | 42–47 | 26–29%，坐姿时小腿自然垂直 | 相同 |
| 餐椅坐高 | 45 | 28% | 相同 |
| 沙发坐高 | 40–45 | 25–28%，坐下时膝盖略高于坐垫 | 同 |
| 沙发靠背高 | 80–95 | 50–59%，坐姿时靠背到肩/后颈 | 到肩 |
| 床面高 | 50–60 | 31–37%，坐下时脚刚好着地 | 同 |
| 茶几高 | 40–45 | 25–28%，坐姿时到膝盖 | 到膝 |
| 栏杆/阳台护栏 | 90–110 | 56–69%，站立时到腰/髋 | 到腰 |
| 洗手台 | 80–85 | 50–53%，站立洗手时到髋/腰 | 约腕/髋 |
| 马桶坐高 | 40–42 | 25–26% | 同 |
| 楼梯单级踏步 | 高 15–18 / 深 26–30 | 每级约 10–11% 身高；台阶宽约 1.2–1.5 倍脚长 | 同 |
| 汽车高度（轿车） | 145–150 | 91–94%，站立时约到胸/肩下 | 到胸 |
| 轿车引擎盖高 | 90–100 | 56–63%，站立到腰/髋 | 到腰 |
| 方向盘直径 | 36–38 | 约人胸宽 | 同 |
| 咖啡杯高 | 8–10 | 5–6%，单手可握、手指环住 | 同 |
| 马克杯容量高 | 9–11 | 6–7% | 同 |
| 智能手机长边 | 14–16 | 约手掌长 | 同 |
| 矿泉水瓶高 | 21–23 | 13–14%，约前臂长 | 同 |
| 笔记本屏幕高 | 20–25 | 13–16% | 同 |
| 篮球直径 | 24 | 15%，约头高 1.2 倍 | 同 |
| 自行车车座高 | 85–95 | 53–59% | 到髋 |
| 长椅座高 | 42–45 | 26–28% | 同 |
| 电梯轿厢内高 | 210–230 | 131–144% | 同 |
| 路灯杆 | 600–800 | 375–500% | 同 |

## 三、换算方法（三步）

**第 1 步 · 定人物基准**
- 站立高度：女 160cm / 男 172cm（特殊设定按设定值，如 185cm）
- 坐姿臀高（坐垫到地面）：约 45cm（占 160 的 28%）
- 坐姿头顶高（坐垫到头顶）：约 80–85cm（坐姿总高约 125–130cm，是站高的 78–81%）
- 身体部位锚点（以 160cm 站立计）：膝 48cm / 髋（臀线上）80–85cm / 腰 95–100cm / 肘 100cm / 肩 132cm / 头顶 160cm。

**第 2 步 · 物件尺寸 ÷ 人物身高 = 占比**
- 例：75cm 餐桌 ÷ 160cm = 47% → 对应「站立时髋部 / 大腿根高度」
- 例：210cm 门 ÷ 160cm = 131% → 对应「门框高出身高约一头（30cm）」
- 例：坐姿时 （桌高 75 − 坐姿臀高 45 = 30cm 高于坐垫）→ 在坐姿胸廓范围内 → 对应「桌面在坐姿胸口高度」

**第 3 步 · 转成提示词双锚句**
每个物件写两个锚点：**尺寸数字**（模型能懂物理量）+ **身体部位对应**（模型能懂相对位置）。句式模板：

```
a [物件] [尺寸], [tabletop at hip height when standing / at chest height when seated]
the character [体型/身高], her head reaching [部位] of the [物件]
[物件] occupying [占比] of the frame height
standing beside the [物件] that reaches [身体部位]
```

实例（按 160cm 女性）：
- 站姿：`a 75cm-tall cafe table, tabletop at her hip height, table reaching 47% of her standing height`
- 坐姿：`seated at the table, tabletop at chest height, her head about one head higher than the tabletop`
- 门：`standing in a 210cm doorway, door frame a head taller than her`
- 床：`sitting on a 55cm-high bed, feet flat on the floor, mattress top at mid-shin`
- 雨伞/杯子：`holding a 10cm ceramic cup, wrapped in her right hand`

## 四、常见物件换算速写（写成提示词时可照抄）

- 桌：`a 75cm wooden table, tabletop at hip height`（站）/ `tabletop at chest height`（坐）
- 椅：`a 45cm-seat-height chair, seat at the back of her knee`（小腿长 ≈ 45cm）
- 门：`a 210cm door frame, one head taller than her`
- 栏杆：`a 105cm railing, at her waist when standing`
- 床：`a 55cm-high bed, mattress top at mid-shin when standing`
- 楼梯：`15cm steps, each riser at her ankle when stepping`
- 汽车：`a 148cm-tall sedan, roof at her shoulder/chest when standing beside it`
- 杯子：`a 10cm mug, held easily in one palm with fingers wrapped around`
- 手机：`a 15cm phone, palm-sized, fingers wrapping around the edge`

## 五、比例崩坏返修对照

| 崩坏表现 | 诊断 | 返修写法（只改参照段） |
|---|---|---|
| 人站着比桌子还矮 / 桌子到腰 | 没给桌子尺寸，或只写 body 关系没写数字 | 补尺寸数字 + 部位：`75cm table, tabletop at hip height` |
| 人坐在椅子里脚悬空 | 漏写坐高/脚落地 | `a 45cm-seat-height chair, feet flat on the floor` |
| 门和人一样高 | 漏写门高 | `210cm door frame, a head taller than her` |
| 床和桌子一样高 | 床尺寸错或没写 | `55cm-high bed, mattress at mid-shin` |
| 人手比杯子大太多/小太多 | 没写杯子尺寸 | `10cm mug, fist-sized in her palm` |
| 房间里家具体积感不对 | 缺场景层参照 | 补一个场景锚：`the room 3m ceiling, ceiling at nearly two body-heights` |

## 六、写作纪律

1. 尺寸数字统一用米/厘米的英文写法（`75cm-tall`, `210cm doorway`），并紧跟身体部位对应句。
2. 同一场景内所有物件按同一物人物基准换算，不得一张图用男基准一张图用女基准。
3. 换算结果同时写进「比例换算表」附在回复里，让用户能复核。
4. 搜实物得到的尺寸优先于本表；二者冲突以搜索得到的常见规格为准（并注明来源）。
