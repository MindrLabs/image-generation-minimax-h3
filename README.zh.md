[English](README.md) · [한국어](README.ko.md) · [中文](README.zh.md)

# image-generation-minimax-h3

本服务接收英文场景描述并生成高分辨率写实图像，也接收多张参考照片和用 Picture 编号指代它们的指令，合成为一张图像。

![上传多张参考照片和提示词后，得到一张两位女性穿着新校服一起出现在地铁车厢里的图像](docs/images/demo.gif)

## 快速开始

在该提交发布到 PyPI 之前，需要安装 [model-compose](https://github.com/hanyeol/model-compose) 的 `960806c41bd734cce68cdce58c8862c9dfaecda1` 提交。

使用 [uv](https://docs.astral.sh/uv/) 安装：

```bash
uv pip install "model-compose @ git+https://github.com/hanyeol/model-compose@960806c41bd734cce68cdce58c8862c9dfaecda1"
```

或使用 pip 安装：

```bash
pip install "model-compose @ git+https://github.com/hanyeol/model-compose@960806c41bd734cce68cdce58c8862c9dfaecda1"
```

克隆此仓库：

```bash
git clone https://github.com/MindrLabs/image-generation-minimax-h3
cd image-generation-minimax-h3
```

运行：

```bash
model-compose up
```

API 地址为 http://localhost:8080/api ，Gradio 界面地址为 http://localhost:8081 。

## 摘要

在 DGX Spark 上，int8 工作流生成一张 4096×4096 图像的中位数耗时为 110 秒，把多张参考照片合成为一张图像的编辑中位数耗时为 587 秒。

| 设备 | 状态 | 设置 | 每张秒数 | 峰值内存（MiB） |
| :---: | --- | --- | --- | --- |
| DGX Spark | 已测量 | 参考编辑，int8 | 587 | 101879（VRAM） |

## 测量环境

使用 model-compose 0.4.127 测量。统计使用 95% 置信区间，低于 1.05× 的速度差异不作判定。

| 设置 | 输入 | 权重 | 声明判定规则 |
| :---: | --- | --- | --- |
| 参考编辑，int8 | 3 个输入 × 1 次重复 | [MiniMaxAI/MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/tree/8ced60068623def5b74b4d10558117cb61d6482d) | — |
| 文生图，int8 | 3 个输入 × 1 次重复 | [MiniMaxAI/MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/tree/8ced60068623def5b74b4d10558117cb61d6482d) | pixels ≥ 16; size_error ≤ 0 |

## 结果

### 多张参考图合成

把一张人物照片作为第一张参考图，再一起上传服装、道具、背景、姿势和光线的参考照片，并用 Picture 编号写明各自用在哪里，就会得到同一人物穿着新服装出现在新场景中的一张图像。

| 声明 | 核对方式 | 通过 |
| :---: | --- | --- |
| 参考图像按上传顺序在提示词中称为 Picture 1、Picture 2 等。 | 人工判定 | ✓ |
| MiniMax-H3-Image 能把一个空房间和九件家具共十张参考图合成为一个客厅场景。 | 人工判定 | ✓ |
| MiniMax-H3-Image 最多支持 16 张参考图像。 | 人工判定 | ✓ |

在 DGX Spark 上进行了测量。RTF 和每次调用秒数为不计入其他 GPU 任务期间调用的中位数，质量指标为平均值，峰值内存为各调用中的最高值。

| 设备 | 每张秒数 | 峰值内存（MiB） |
| :---: | --- | --- |
| DGX Spark | 587 | 101879（VRAM） |

![多张参考图合成（参考图像）](docs/images/multi-reference-edit-phone-booth-dark-haired-references.jpg)

![多张参考图合成](docs/images/multi-reference-edit-phone-booth-dark-haired.jpg)

> Use only the dark-haired woman from &lt;Picture 1&gt;, keeping her face, pale skin and choppy layered dark hair exactly as in &lt;Picture 1&gt;, but dress her in a new street school outfit: the crisp white collared shirt from &lt;Picture 7&gt; with the navy striped tie from &lt;Picture 13&gt;, the cream cable-knit vest from &lt;Picture 6&gt; over it, the oversized charcoal blazer from &lt;Picture 5&gt; worn open on top, the navy plaid pleated midi skirt from &lt;Picture 8&gt;, the black knee socks from &lt;Picture 9&gt;, the black low-top sneakers from &lt;Picture 10&gt;, the plain black baseball cap from &lt;Picture 11&gt; and the small black crossbody bag from &lt;Picture 12&gt; across her body. She stands in the open door of the red telephone box from &lt;Picture 2&gt; on the city street from &lt;Picture 3&gt;, in the same pose as the woman in &lt;Picture 14&gt;: standing in the doorway, holding the black payphone receiver from &lt;Picture 4&gt; to her ear with one hand, the other hand tucked in her blazer pocket. Soft flat overcast daylight like &lt;Picture 15&gt;, muted greys with only the reds kept strongly saturated like &lt;Picture 16&gt;, eye-level, vertical framing, natural phone photo.

![多张参考图合成（参考图像）](docs/images/multi-reference-edit-subway-both-references.jpg)

![多张参考图合成](docs/images/multi-reference-edit-subway-both.jpg)

> Use both women from &lt;Picture 1&gt;, keeping their faces, facial expressions, pale skin and hair exactly as in &lt;Picture 1&gt;: the blonde woman with long wavy bleached platinum blonde hair and the dark-haired woman with choppy layered dark hair. Both women are adults in their mid-twenties. Dress them in new street school outfits, both wearing the white shirt from &lt;Picture 5&gt;: the blonde woman wears the red tie from &lt;Picture 6&gt;, the oversized grey knit cardigan from &lt;Picture 4&gt;, the black pleated midi skirt from &lt;Picture 7&gt; and the black platform sneakers from &lt;Picture 8&gt;; the dark-haired woman wears the striped tie from &lt;Picture 10&gt;, the navy hooded duffle coat from &lt;Picture 9&gt;, the grey plaid pleated mini skirt from &lt;Picture 11&gt;, the black opaque tights from &lt;Picture 12&gt; and the black loafers from &lt;Picture 13&gt;. Inside the silver subway car from &lt;Picture 2&gt;, posed like the two people in &lt;Picture 14&gt;: the dark-haired woman in the duffle coat is the one sitting on the pale blue bench from &lt;Picture 3&gt;, looking up; the blonde woman in the grey cardigan is the one standing close in front of her with one hand resting on her shoulder, looking down at her. Flat mixed light from the ceiling fluorescent tubes and grey daylight through the windows as in &lt;Picture 15&gt;, soft shadows, with the casual smartphone snapshot look of &lt;Picture 16&gt;: slightly greenish fluorescent cast, mild digital noise, unedited colours, eye-level, vertical framing.

![多张参考图合成（参考图像）](docs/images/multi-reference-edit-wardrobe-blonde-references.jpg)

![多张参考图合成](docs/images/multi-reference-edit-wardrobe-blonde.jpg)

> Use only the blonde woman from &lt;Picture 1&gt;, keeping her face, pale skin and long wavy bleached platinum blonde hair exactly as in &lt;Picture 1&gt;, but dress her in a new street school outfit: the loose white button-up shirt from &lt;Picture 6&gt; with the collar open and the burgundy striped tie from &lt;Picture 7&gt; knotted loosely, the oversized navy knit vest from &lt;Picture 5&gt; over it, the grey pleated mini skirt from &lt;Picture 8&gt;, the white crew socks from &lt;Picture 9&gt;, the chunky black loafers from &lt;Picture 10&gt; and the grey zip-up hoodie from &lt;Picture 11&gt; draped over her shoulders, with the black wired headphones from &lt;Picture 13&gt; around her neck and the black nylon backpack from &lt;Picture 12&gt; on the floor beside her. She sits on the floor inside the open dark walnut wardrobe from &lt;Picture 2&gt;, in the same pose as the woman in &lt;Picture 14&gt;: her back leaning against the side panel, both knees drawn up loosely and tilted to one side, one arm resting on her knees. Clothes hang on the rail above her head, the dark red suitcase from &lt;Picture 3&gt; stands behind her and the folded patterned blanket from &lt;Picture 4&gt; lies under her. Lit by a direct on-camera flash like &lt;Picture 15&gt;, with the warm amber walnut tones of &lt;Picture 16&gt;, hard shadows inside the wardrobe, square framing, candid snapshot.

### 文字生成写实场景

输入用英文详细描述人物、服装、地点和光线的场景，就会得到夜晚的铁楼梯、雨后的小巷、满是涂鸦的洗手间这类带有颓废快照感的写实图像。

| 声明 | 核对方式 | 设备 | 通过 |
| :---: | --- | --- | --- |
| MiniMax-H3-Image 在所有宽高比下都生成约 16 兆像素的图像。 | 规则判定 | DGX Spark | ✓ |
| MiniMax-H3-Image 生成细节丰富、逼真写实的图像。 | 人工判定 | — | ✓ |
| 返回的图像与请求的宽度和高度完全一致。 | 规则判定 | DGX Spark | ✓ |

在 DGX Spark 上进行了测量。RTF 和每次调用秒数为不计入其他 GPU 任务期间调用的中位数，质量指标为平均值，峰值内存为各调用中的最高值。

| 设备 | 每张秒数 | 峰值内存（MiB） | height | pixels | size_error | width |
| :---: | --- | --- | --- | --- | --- | --- |
| DGX Spark | 110 | 75207（VRAM） | 4096 | 16777216 | 0 | 4096 |

| 指标 | 含义 | 更好的方向 |
| :---: | --- | --- |
| height | 输出图像或视频高度（像素） | 无 |
| pixels | 输出图像或视频宽乘高（像素） | 无 |
| size_error | 输出图像宽高与请求尺寸相差的像素数 | 越低 |
| width | 输出图像或视频宽度（像素） | 无 |

![文字生成写实场景](docs/images/photoreal-scene-bathroom.jpg)

> Low-angle smartphone photo shot from near the floor of a narrow white-tiled bar bathroom whose walls are covered in marker graffiti, stickers and scribbled band names, a woman in her mid-twenties with long wavy bleached platinum blonde hair and pale white skin, seen from behind and slightly to the side, standing on a closed toilet seat and reaching up to write on the wall with a marker, wearing a thin loose oversized white shirt falling to mid-thigh, a charcoal pleated skirt and black platform lace-up combat boots planted on the seat. A toilet brush on the floor. Over-sharpened phone JPEG texture

![文字生成写实场景](docs/images/photoreal-scene-stairs.jpg)

> Photograph at night taken from slightly below, two women in their mid-twenties on a rusty steel staircase with a graffiti wall on the right side of the frame. In front and closest to the camera, a woman with long wavy bleached platinum blonde hair and pale white skin sits low on a step, knees bent up together, her body turned to the right, her head at the height of the standing woman's waist; she wears a thin loose oversized white shirt falling to mid-thigh, a charcoal necktie, a charcoal pleated skirt and chunky black platform lace-up combat boots. Two steps above her and slightly to her right, a woman with dark hair in a choppy layered shag with face-framing wispy layers and pale white skin stands leaning against the graffiti wall, her body turned to the left, in a loose grey hoodie, black pleated skirt and chunky white sneakers. The wall is covered in saturated blue, red and white graffiti, the stairs above them falling into darkness. A single bare bulb above the stairs, reddish shadows, chipped paint and rust texture, high contrast, gritty grain, grungy underground mood, square framing with the railing cutting diagonally across the left

![文字生成写实场景](docs/images/photoreal-scene-umbrella.jpg)

> Night street snapshot on a smartphone in a narrow side street after rain. The dark-haired woman, a woman in her mid-twenties with dark hair in a choppy layered shag with face-framing wispy layers and pale white skin, is seen from behind, her back turned as she squats down close in front of the blonde woman; we see her choppy layered dark hair, her loose grey hoodie, a black pleated skirt and chunky white sneakers. Her friend, a woman in her mid-twenties with long wavy bleached platinum blonde hair and pale white skin, sits on a low black metal railing holding a clear plastic umbrella in one hand; she wears a thin loose oversized white shirt falling to mid-thigh, a charcoal necktie, a charcoal pleated skirt and chunky black platform lace-up combat boots; she tilts the umbrella over her crouching friend to keep her dry. Flat phone HDR exposure, cool blue-white street light blooming through the umbrella, slight flash glare on the plastic, horizon tilted a few degrees, mild digital noise, casual unposed snapshot.

## 建议

- 在 DGX Spark 上运行编辑时峰值内存达到 101879 MiB，最好不要在同一台机器上同时运行其他任务。
- 在 DGX Spark 上，生成一张图像的中位数耗时为 110 秒，编辑为 587 秒，批量制作时请据此预留等待时间。
- 在编辑指令中用 Picture 编号分别指代人物、服装、地点和姿势，可以明确每张参考图用在哪里。

## 局限与未测量的内容

- 文生图和编辑的每个输入都只测了一次，因此表中没有反映同一输入重复运行时耗时的波动。

### 测量条件

| 项目 | 内容 |
| :---: | --- |
| 声明判定规则 | 带规则的声明已在每台设备上与来源给出的数字对照判定。 |

### 未核实的模型卡声明

- 一张 B200 或 B300 可用约 135 GiB 装下整个 MiniMax-H3-Image 模型，单张 H200 则会卸载文本编码器。
- MiniMax-H3-Image 需要用英文详细描述整张图像的提示词。
- MiniMax-H3-Image 在文生图和图像编辑中都不支持负面提示词。
- 提示词按原样使用，并在 4096 个 token 处截断。
- MiniMax-H3-Image 能把一张无贴图的 3D 渲染图变成同一场景的电影剧照。
- 该检查点蒸馏为 6 个采样步（6 NFE），不使用 classifier-free guidance。
- MiniMax-H3-Image 在开源模型中指令遵循能力最强。
- MiniMax-H3-Image 能在黑板上渲染中英文逻辑谜题并正确解答。
- MiniMax-H3-Image 的有效工作范围约为 4 MP 到 20 MP。

## 许可证

| 适用对象 | 许可证 | 商业使用 |
| :---: | --- | --- |
| 本服务 | [`LICENSE`](LICENSE) | ✓ |
| MiniMaxAI/MiniMax-H3-Image 权重 | [`MODEL_LICENSE`](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/blob/main/LICENSE) | ✓（不适用于欧盟、英国、韩国和美国；年收入超过 100 万美元或向第三方提供托管服务需获得 MiniMax 的单独书面授权；商业产品须在界面上标注 MiniMax-H3-Image 并注明 Powered by MiniMax-H3-Image） |
