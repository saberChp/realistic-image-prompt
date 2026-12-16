# 物理规则手册（physics-rules.md）

本手册是写实物理提示词技能的判定标准与修法来源。写提示词前通读一遍，返修时按崩坏类型查速查表。

## 一、动作可摆性判定

图像模型不理解骨骼与关节，只按像素图案统计作画，训练数据中大量瑜伽/舞蹈/体操/特效照片导致「不可能姿势」高频出现。判定与处理规则：

1. **真人复现测试**：设想一个普通人原地能否摆出该姿势。不能 → 必改写。
2. **关节方向审计**：肘、膝只能单向弯；手腕旋转不超过约 90 度；脚背不可能贴到自己脸（非柔术专业描写）。
3. **重心与支撑审计**：人物必须有点支撑（双脚、单脚+扶物、坐、躺、靠）。悬空姿势需明确「跳跃瞬间（jumping mid-air, captured at peak）」或依托物，否则必然画成飘浮。
4. **持物审计**：手持物必须有对应手型（握刀是握、端碗是端），重量级物品（大石、铁箱）禁止单手拎。
5. **大动作拆镜**：「翻越栏杆」拆为：①手扶栏杆侧身 ②起跳瞬间（单脚蹬地）③落地缓冲（屈膝）。每镜都是静态可实现姿势。连续叙事靠多图拼接，不靠单图逞能。
6. **笼统动词替换**：打/跳/翻滚/激战/飞扑等必须替换为姿势分解（见 prompt-vocabulary.md 的动作写实化替换表）。
7. **写实风格额外锚定**：写实图加 `photo of a real person, natural human anatomy, physically plausible pose`；二次元/插画风格容忍度更低（训练数据本身夸张姿势密集），需更严格拆镜。

## 二、比例与参照物

模型无空间尺度概念，人物画多大取决于描述权重，默认偏大（人像特写数据占比高）。规则：

1. **参照物锚定**：每张有人物的场景图至少写一个已知尺寸参照物，并写明与人物的关系。含具体物件（桌/床/门/椅等）时，先按 `real-object-scale.md` 搜索实物规格并换算尺寸，写「尺寸数字 + 身体部位对应」双锚：
   - 门/门框：`the character stands under the door frame, frame a head taller than the character`
   - 桌椅：`sitting at the table, tabletop at chest height when seated`
   - 台阶/楼梯：`standing on the third step`
   - 窗/栏杆/床：同理写明相对高度或距离。
2. **「人物在大场景中显小」的写法**：明说 `small figure within vast environment, camera pulled back, wide shot`，并给环境占画面比例（`hall occupies most of the frame, character at one-fifth height`）。
3. **远近二选一**：人物「远（全身小）」与「近（半身大）」不可在同一图中模糊共存；先定景别。
4. **同场多人比例**：多人时写明站位与相对高差（`A stands behind B, half a head taller`），否则远近人物大小随机。
5. **图生视频注意**：首帧的比例错误会被视频继承放大，首帧必须先过参照物审计。

## 三、机位与透视

1. **先机位后人物**：景别词前置。模型对提示词开头的词权重更高。
2. **景别唯一**：一张图一个景别；特写细节词与大场景词打架时删其一。
3. **镜头语言**：
   - `wide-angle lens, low camera at floor level` → 人显大、环境显深（透视夸张）
   - `telephoto lens from afar` → 人小、空间压平
   - `eye-level camera` → 平视常态
   - `over-the-shoulder shot` / `low angle` / `high angle` 按叙事选择。
4. **地平线与地面**：需要接地感时写 `character's feet firmly on the ground, horizon line behind at knee height` 之类，防止人飘或穿地。
5. **透视参照**：走廊/街道写 `one-point perspective, vanishing point at center`，给模型透视骨架。

## 四、光影与物理

1. **光源唯一主光**：`single key light from upper left window`；辅光可加但注明弱于主光。
2. **投影自洽**：有光必有影，影在背光侧且贴地：`soft shadow cast to the right on the floor`。写「无影悬浮」是漂移重灾区。
3. **材质物理**：玻璃要透明折射、金属有反射、水面有倒影（`reflection on wet ground`）；布料下垂方向符合重力（`fabric drapes downward naturally`）。
4. **天气联动**：雨天地面湿+反射；雪天有呼气白雾+衣物压雪。环境元素不得互相矛盾（烈日+湿雾=崩）。
5. **接触点审计**：人坐椅必有臀部接触变形描述（`weight pressing into the cushion`）；靠墙必有肩背贴合。模型容易画「悬空坐」。

## 五、一致性（跨图锁）

1. **角色咒语**：固定特征（发型/发色/脸型/体型/年龄感/服装/疤痕）写成一段，每图原样复制，一字不改。
2. **场景卡**：同一场景固定（墙面颜色、光源方向、门窗位置、陈设），每图原样复制。
3. **参数锁**：同一角色/场景的所有图：模型、seed、画幅、风格咒语全固定，只改动作与景别。
4. **优先垫图**：纯文字永远锁不住长相。有条件时用同一张定妆照做参考图（图生图/参考图生成），相似度权重拉高，文字咒语做辅助。
5. **先场景后人物**（图生图工作流）：先出空场景定稿，再低重绘幅度（0.3–0.5）把人物放进场景，防止人物生成把场景结构带跑。

## 六、崩坏模式速查表

| 崩坏类型 | 识别特征 | 修法（只动对应段落） |
|---|---|---|
| 动作离谱 | 反关节/悬空/腿掰头 | 姿势写实化或拆镜；加写实锚定词；负面包加 impossible pose |
| 比例失真 | 人和门一样大 / 全景里人占半屏 | 景别前置 + 补参照物 + 写比例关系 |
| 透视错乱 | 没有地平线 / 人穿地飘浮 | 指定机位与镜头；写 feet on ground / horizon |
| 角色变脸 | 跨图长相不同 | 复制角色咒语原样；换垫图工作流；锁 seed |
| 画风漂移 | 跨图风格不同 | 复制风格锚定咒语原样；锁模型与画幅 |
| 光影矛盾 | 无影 / 双影 / 光源打架 | 指定唯一主光 + 投影方向 |
| 手/肢体崩 | 多指、融合手 | 负面包 extra fingers 等；手部动作简化（袖手、持物遮挡、背手） |
| 悬空坐/飘 | 坐没接触 | 写接触与承重描述 |

## 七、改写前后对照示例

**坏**：`两个武林高手在大殿里激烈打斗，宫殿很宏伟，能看到高手精致的面容`

问题：笼统动词（打斗）、特写词（精致面容）与大场景词（宏伟宫殿）打架、无机位、无参照物、无光影。

**好**：
```
Wide shot, eye-level camera, one-point perspective.
In the foreground, two martial artists locked in a sword clash:
the older man steps forward into a lunge, right arm extended holding
the blade, body leaning about 30 degrees; the younger one plants both
feet, parrying with his sword raised to shoulder height — both poses
physically grounded, feet firmly on the stone floor.
Vast temple hall around them, pillars towering three body-heights tall,
the two figures at one-fifth of the pillar height, hall occupying most
of the frame. Single key light slanting from the left window, long soft
shadows cast to the right on the floor.
Photo-realistic, cinematic still, muted warm tones, 35mm film look.
[角色一致性咒语原样插入此处]
Negative: impossible pose, distorted limbs, twisted joints, extra
fingers, floating, disconnected feet, double shadows, distorted
perspective
```

改写要点：景别机位前置、打斗拆成两个可摆的静态姿势、柱子做参照物并写明人物高度比例、唯一主光+投影方向、写实锚定+物理负面包。
