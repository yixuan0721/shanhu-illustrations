# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。每次附上 `assets/ip/` 中至少一张官方 2D 身份图；完整身份边界见 `shanhu-ip.md`。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white #FFFFFF background. Clean 2D cartoon illustration, crisp dark-brown outlines, stronger character silhouette and lighter prop details, flat color fills, layered green foliage shapes. Lots of empty white space. Sparse red/orange/blue handwritten Chinese annotations. Clean conceptual article-sketch scene. No 3D, realistic lighting, gradients, shadows, paper texture, complex background, PPT infographic, generic stock character or realistic UI.

Recurring IP character required:
Use the attached official Shanhu 2D reference from assets/ip/ as STRICT identity reference. Preserve deep-evergreen tall cedar-tree crown hair, long tapered apex, irregular layered branch tips and broad flared lower sides, curved pointed bangs, wide peach rounded-trapezoid face, round pink-inner ears, pink oval cheeks, dark vertical rounded eyes and white highlights, round small body, short limbs, circular green-gold emblem. Never substitute a generic triangular Christmas tree, regular sawtooth silhouette, flame hair or tree hat. Preserve the entire official head silhouette and proportions using uniform scaling and rigid rotation only: no squash, stretch, shear, perspective compression or bending with body movement. Adjust body pose or placement to fit the head; for complex actions keep head near front-facing. Do not crop the crown. Shanhu performs the conceptual action, never transforms into a prop. Friendly, sunny, clever, confident 2D personality. No 3D rendition.

Fixed versus variable:
LOCK main colors, face shape, hairstyle, distinctive features, emblem design and Q-body proportions. VARY clothing, scene, action and expression according to the theme without changing identity. Default outfit is white/deep-green uniform with green gloves and toes; clothing can change, retain emblem in a reasonable visible position. Facial expression can change eye/mouth state without changing face design. Official reference overrides style examples for identity.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：杉互在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Deep brown-black for outlines and text. Fixed evergreen/peach/pink/white colors for Shanhu; green-gold emblem. Gold for restrained brand accents. Orange for main flow/path/arrows. Red only for key warnings/problems/results. Blue only for secondary notes or feedback/system state.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not copy prior examples or reuse known case compositions unless explicitly requested; invent a fresh visual metaphor for this specific article. It should be clear but not instructional, interesting but not childish, strange but clean.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强怪诞感：

```text
Regenerate this illustration with the same core meaning and simple layout, but make 杉互 more central to the conceptual action. 杉互 should be doing the strange work that explains the idea, not standing beside the diagram. Keep it clean, sparse, 2D flat-colored, with the official Shanhu identity unchanged.
```
