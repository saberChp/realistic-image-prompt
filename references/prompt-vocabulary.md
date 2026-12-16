# 提示词词库（prompt-vocabulary.md）

写实物理提示词的可用词汇与模板。写词时按需取用，同一项目内同类词保持一致。

## 一、景别 / 机位 / 镜头（必须前置）

- 景别：`extreme close-up` 特写五官 / `close-up` 头颈 / `medium close-up` 胸上 / `medium shot` 膝上 / `full-body shot / wide shot` 全身全景 / `extreme wide shot / establishing shot` 大场景
- 机位：`eye-level camera` 平视 / `low angle` 仰拍 / `high angle` 俯拍 / `over-the-shoulder shot` 过肩 / `bird's-eye view` 鸟瞰
- 镜头：`wide-angle lens`（夸张透视）/ `telephoto lens`（压缩空间）/ `35mm / 50mm / 85mm lens` / `shallow depth of field` 浅景深
- 透视：`one-point perspective, vanishing point at center` / `feet firmly on the ground` / `horizon line at knee height`

## 二、参照物与比例关系写法

- 门：`standing under the door frame, frame a head taller`
- 桌椅：`tabletop at chest height` / `sitting on the chair, back against the chair`
- 柱/墙：`pillars three body-heights tall` / `wall twice the character's height`
- 台阶：`standing on the third step of the staircase`
- 窗/栏杆：`waist-high railing in the foreground`
- 人物显小：`small figure within vast environment, hall occupies most of the frame, character at one-fifth pillar height`
- 多人：`A stands half a head taller than B` / `A three steps behind B`

## 三、动作写实化替换表（笼统动词 → 姿势分解）

| 笼统词 | 替换写法 |
|---|---|
| 打斗 | `locked in a clash: one steps into a lunge, arm extended with the blade; the other plants both feet, parrying with weapon raised to shoulder height` |
| 奔跑 | `mid-stride sprint: one foot pushing off the ground, the other swung forward, torso leaning forward about 20 degrees, arms pumping opposite to legs` |
| 跳跃 | `captured at jump peak, knees tucked, arms raised`（明确瞬间） |
| 翻滚 | 拆镜：`crouched low, hands on the ground` → `mid-roll, shoulder down` → `landing crouch, one knee bent` |
| 坐下 | `seated on the chair, weight pressing into the cushion, back resting against the chair, feet flat on the floor` |
| 站立 | `standing upright, feet shoulder-width, weight on both feet` |
| 转身 | `torso twisted 45 degrees, head turned toward the door, feet still facing forward` |
| 举重物 | `both hands gripping the box, arms bent, shoulders braced`（双手） |
| 飞行/悬浮 | 必须依托：`leaping mid-air between rooftops, captured at peak` 或换写实设定 |
| 睡/躺 | `lying on the back on the bed, head sunk into the pillow, blanket draped over the torso, one arm resting at the side` |

通用公式：`支撑点 + 关节方向 + 重心描述 + 朝向`。

## 四、光影物理词

- 主光：`single key light from the upper-left window` / `soft daylight from camera right` / `warm lamplight from the bedside table`
- 投影：`soft shadow cast to the right on the floor` / `long shadows at dusk stretching toward the viewer`
- 材质：`glass with subtle refraction` / `polished metal reflecting the room` / `reflection on wet ground` / `fabric drapes downward naturally`
- 接触：`weight pressing into the cushion` / `shoulder resting against the wall` / `feet firmly on the stone floor`

## 五、写实锚定词包

- `photo of a real person, natural human anatomy, physically plausible pose`
- `photo-realistic, cinematic still, natural proportions`
- `candid documentary photography, unposed`
- 反面警示：二次元/插画风格不要用写实锚定包（风格冲突），改为更严格拆镜 + 物理负面包。

## 六、负面提示词物理包（negative-physics-pack）

固定基础包（每次必带）：
```
impossible pose, distorted limbs, twisted joints, dislocated shoulders,
extra fingers, fused fingers, malformed hands, floating, disconnected
feet, broken perspective, distorted proportions, double shadows
```
按崩坏追加：
- 手部崩：`deformed hands, six fingers, missing thumb`
- 比例崩：`giant figure, tiny head, elongated limbs, wrong scale`
- 一致性崩：`different face, inconsistent character`
- 画风崩：`blurry, lowres, jpeg artifacts, watermark, text`

## 七、风格锚定咒语模板（同项目原样复制）

```
[画幅] + [画风] + [打光基调] + [色调] + [渲染质感]
例：vertical 9:16, cinematic photo-realistic, soft natural lighting,
muted warm tones, 35mm film grain
```

## 八、角色一致性咒语模板（同角色每图原样复制）

```
[年龄/性别] + [发型与发色] + [脸型与五官特征] + [肤色] + [体型]
+ [标志性特征（痣/疤/眼镜等）] + [当日服装全套]
例：a 28-year-old man, short black hair with a sharp side part,
angular face with a small mole under the left eye, lean build,
wearing a navy stand-collar jacket with brass buttons
```
配套规则：有条件时改为垫参考图，文字咒语降级为辅助；同一角色所有图锁模型、锁 seed、锁画幅，只改动作与景别。

## 九、场景卡模板（同场景每图原样复制）

```
[空间类型] + [墙面/地面材质与颜色] + [光源方向与类型] + [固定陈设及位置]
例：a narrow tea house interior, dark wooden walls and tatami floor,
one paper lantern glowing at the left corner, a low table centered
by the window, rain-streaked window at the back
```
