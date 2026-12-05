---
name: reverse-glass-painting
description: >-
  初版薄玻璃背面平涂；晶玻版仅编辑现有海报下半，厚透明倒角、窗形反射与真实折射焦散。
  使用用户提供的授权照片或明确标注的模拟随拍；适用于“玻璃背画”相关请求。
metadata:
  author: 德里克文
  version: "0.1.0"
  status: "backup-staged"
  source_case: dw-reverse-glass-painting
---

# 玻璃背画｜Reverse Glass Painting

## 目标

初版薄玻璃背面平涂；晶玻版仅编辑现有海报下半，厚透明倒角、窗形反射与真实折射焦散。 生成一张独立作品，按所选母词的画幅、构图与材料逻辑执行。用户仅要求提示词时输出提示词；工具可用且要求成图时才实际生成。不要把新整理的 Skill 宣称为逐图复刻实测。

## 输入与执行

1. 读取用户上传的【源图】或用户指定的【场景】。没有上传图且用户要求示例时，明确标为 AI 模拟随拍；不虚构源照片或未经授权的人像。
2. 按母词中实际出现的变量选择【配色】、【版式】、【标题】等；未指定的字段用源图与母词默认规则，勿增加不必要的必填项。
3. 按以下控制点生成转译部分。真实原照保留原文件，无法无损嵌入时交付待合成的画面并明确说明。玻璃背画晶玻模式须使用已生成的上下海报作为输入，不把编辑词冒充直出母词。
4. 检查原图与转译的锚点、材质、光向、文字与画幅；若不合格只修正对应区域，不凭空重排场景。

## 关键控制与验收

- 保持原上半完全不变，保留同一画面叙事
- 背面颜料扁平透亮，不做厚涂或漆线
- 晶玻板边缘厚透明斜切面可见
- 少量双反射、色散、板外蓝琥珀焦散
- 反光避开主体与准确文字

失败纠偏：主体或动作漂移时重新锁定原照的构图和关键识别点；材质像滤镜时加强母词规定的真实结构与纹理；字形不准时修文字或交无字底图；对照中不得用 AI 仿拍代替真实上传原照。按用户明确要求逐张独立输出。

## 母提示词（历史来源原文）

### A. 初版母词（薄玻璃效果）

生成一张独立的 3:4 竖版「玻璃背画」对照海报。若有上传照片，以该照片为唯一画面来源；若没有，先按【照片】模拟一张自然手机随拍。上半幅放未经转绘的照片，下半幅用同样的取景、机位、动作、主体位置及前后关系重画。保留人物五官、服装或对象最容易辨认的细节，不更换场景或左右翻转。成图只比较这一张照片和它的转绘。
下半画面像从正面观看一块背面手绘的平玻璃。轮廓、眼神或物体亮边是细密而略不齐整的手绘颜料线；边线后叠实色小块和细笔扫开的半透明颜料，保留少数透明底与扁平笔触，不做凸起漆线。主色取自照片；若给出【配色】则用其统领，保留真实照片的主色关系。透过玻璃能清楚看到笔触，在边角留一小条浅反光和很窄的玻璃边，反光不能遮主体，不做裂纹、镶铅玻璃、窗格、镜面倒影、霓虹或写实照片加玻璃滤镜。背景物可以简化，但不凭空添加。下半保留一处连续的安静色块供排版。【文字】为无字时，画面不放任何文字；若给出中英标题，仅在下半留白写这两个标题：中文主标题用细横粗竖、带上挑收笔的手绘招牌字，英文用约中文三分之一字高的窄体小型大写，贴同一条边或基线，以象牙白或画面深色落字，不压主体，不加其他文字、水印或伪字。

### B. 晶玻版实际编辑指令（原英文）

适用输入：已有成品上下双生图。英文保留实际编辑用语，不是面向 X 的发帖文案。

Edit the provided finished upper/lower comparison poster. Keep the whole upper photograph exactly as in the source: no changes to cropping, colors, objects or fine detail; retain vertical 3:4 canvas and the original split. Redesign only the bottom panel. Strong visible contrast: a photographed thick optically clear precision-cut lead-free crystal glass slab, lying tilted a few degrees on a dark matte neutral staging surface, framed close, one long side and its cross-section plainly visible. Keep the scene of the lower artwork recognizably the same as the source image; retain positions, direction, posture, and existing visual story. Paint the scene as flat hand-painted reverse glass from the back, using luminous translucent enamel washes, hard-edged transparent color, selectively opaque foreground marks. Remove all oily impasto, heavy dry bristles and opaque painted backdrop. Leave clear irregular sections in the image's nonessential background and a wide unpainted perimeter so one can see through the actual material. Key: prominent broad faceted bevel, silvery glass specular accents with paired offset reflections in clear regions at different depths, realistic lightbending and double-image offsets only at bevels, a small selective rainbow dispersion at one corner and a wide sharp-edged blue/amber light caustic visibly cast beyond the slab onto the backdrop. Put bevel and caustic asymmetrically where strongest. Place two restrained studio window reflection bands, prioritize glass lens-like clarity; protect subjects and words by keeping glare in blank areas. Hero polished not plastic, no diamond chips, no shards, no collage, no extra text. Entire bottom view still very large, physical slab occupies most of the lower half.

## 证据与边界

初版模拟示例与晶玻六张局部编辑分开；晶玻英文编辑词有原文，尚未验证单条上传照母词。 精确测试模型未核实，留空。备份版本仅用于保留可复用的方法与已知成图记录；原始图片的公开权属须逐张复查。没有在 GitHub 上传的图片不显示为可用预览。对应 staged Case：`dw-reverse-glass-painting`。
