[English](README.md) · [한국어](README.ko.md) · [中文](README.zh.md)

# image-generation-minimax-h3

This service takes an English scene description and returns a high-resolution photoreal image, and it takes several reference photos with an instruction that points to them by Picture number and returns one composed image.

![Several reference photos and a prompt go in, and one image comes out with two women in new school outfits together inside a subway car](docs/images/demo.gif)

## Quick Start

It needs [model-compose](https://github.com/hanyeol/model-compose) built from commit `960806c41bd734cce68cdce58c8862c9dfaecda1` until that commit is published on PyPI.

Install with [uv](https://docs.astral.sh/uv/):

```bash
uv pip install "model-compose @ git+https://github.com/hanyeol/model-compose@960806c41bd734cce68cdce58c8862c9dfaecda1"
```

Or with pip:

```bash
pip install "model-compose @ git+https://github.com/hanyeol/model-compose@960806c41bd734cce68cdce58c8862c9dfaecda1"
```

Clone this repository:

```bash
git clone https://github.com/MindrLabs/image-generation-minimax-h3
cd image-generation-minimax-h3
```

Run it:

```bash
model-compose up
```

The API listens on http://localhost:8080/api and the Gradio UI opens at http://localhost:8081.

## Summary

On the DGX Spark the int8 workflow took a median of 110 seconds to make one 4096×4096 image, and composing several reference photos into one image took a median of 587 seconds.

| Machine | Status | Settings | Seconds per image | Peak memory (MiB) |
| :---: | --- | --- | --- | --- |
| DGX Spark | Measured | Reference edit, int8 | 587 | 101879 (VRAM) |

## Setup

Measured with model-compose 0.4.127. Statistics use 95% intervals, and speed differences under 1.05× are not called.

| Settings | Inputs | Weights | Claim rules |
| :---: | --- | --- | --- |
| Reference edit, int8 | 3 inputs × 1 repeat | [MiniMaxAI/MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/tree/8ced60068623def5b74b4d10558117cb61d6482d) | — |
| Text to image, int8 | 3 inputs × 1 repeat | [MiniMaxAI/MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/tree/8ced60068623def5b74b4d10558117cb61d6482d) | pixels ≥ 16; size_error ≤ 0 |

## Results

### Compose from Reference Images

Upload one photo of a person as the first reference together with reference photos of clothes, props, a background, a pose and lighting, write which Picture goes where, and one image comes out with the same person wearing the new clothes in the new scene.

| Claim | Check | Pass |
| :---: | --- | --- |
| Reference images are addressed in the prompt as Picture 1, Picture 2 and so on in upload order. | Judged by a person | ✓ |
| MiniMax-H3-Image composes ten references, an empty room and nine pieces of furniture, into one living room. | Judged by a person | ✓ |
| MiniMax-H3-Image supports up to 16 reference images. | Judged by a person | ✓ |

We measured on DGX Spark. RTF and seconds per call are medians that leave out any call made during other GPU work, quality metrics are means, and peak memory is the highest any call reached.

| Machine | Seconds per image | Peak memory (MiB) |
| :---: | --- | --- |
| DGX Spark | 587 | 101879 (VRAM) |

![Compose from Reference Images (Reference images)](docs/images/multi-reference-edit-phone-booth-dark-haired-references.jpg)

![Compose from Reference Images](docs/images/multi-reference-edit-phone-booth-dark-haired.jpg)

> Use only the dark-haired woman from &lt;Picture 1&gt;, keeping her face, pale skin and choppy layered dark hair exactly as in &lt;Picture 1&gt;, but dress her in a new street school outfit: the crisp white collared shirt from &lt;Picture 7&gt; with the navy striped tie from &lt;Picture 13&gt;, the cream cable-knit vest from &lt;Picture 6&gt; over it, the oversized charcoal blazer from &lt;Picture 5&gt; worn open on top, the navy plaid pleated midi skirt from &lt;Picture 8&gt;, the black knee socks from &lt;Picture 9&gt;, the black low-top sneakers from &lt;Picture 10&gt;, the plain black baseball cap from &lt;Picture 11&gt; and the small black crossbody bag from &lt;Picture 12&gt; across her body. She stands in the open door of the red telephone box from &lt;Picture 2&gt; on the city street from &lt;Picture 3&gt;, in the same pose as the woman in &lt;Picture 14&gt;: standing in the doorway, holding the black payphone receiver from &lt;Picture 4&gt; to her ear with one hand, the other hand tucked in her blazer pocket. Soft flat overcast daylight like &lt;Picture 15&gt;, muted greys with only the reds kept strongly saturated like &lt;Picture 16&gt;, eye-level, vertical framing, natural phone photo.

![Compose from Reference Images (Reference images)](docs/images/multi-reference-edit-subway-both-references.jpg)

![Compose from Reference Images](docs/images/multi-reference-edit-subway-both.jpg)

> Use both women from &lt;Picture 1&gt;, keeping their faces, facial expressions, pale skin and hair exactly as in &lt;Picture 1&gt;: the blonde woman with long wavy bleached platinum blonde hair and the dark-haired woman with choppy layered dark hair. Both women are adults in their mid-twenties. Dress them in new street school outfits, both wearing the white shirt from &lt;Picture 5&gt;: the blonde woman wears the red tie from &lt;Picture 6&gt;, the oversized grey knit cardigan from &lt;Picture 4&gt;, the black pleated midi skirt from &lt;Picture 7&gt; and the black platform sneakers from &lt;Picture 8&gt;; the dark-haired woman wears the striped tie from &lt;Picture 10&gt;, the navy hooded duffle coat from &lt;Picture 9&gt;, the grey plaid pleated mini skirt from &lt;Picture 11&gt;, the black opaque tights from &lt;Picture 12&gt; and the black loafers from &lt;Picture 13&gt;. Inside the silver subway car from &lt;Picture 2&gt;, posed like the two people in &lt;Picture 14&gt;: the dark-haired woman in the duffle coat is the one sitting on the pale blue bench from &lt;Picture 3&gt;, looking up; the blonde woman in the grey cardigan is the one standing close in front of her with one hand resting on her shoulder, looking down at her. Flat mixed light from the ceiling fluorescent tubes and grey daylight through the windows as in &lt;Picture 15&gt;, soft shadows, with the casual smartphone snapshot look of &lt;Picture 16&gt;: slightly greenish fluorescent cast, mild digital noise, unedited colours, eye-level, vertical framing.

![Compose from Reference Images (Reference images)](docs/images/multi-reference-edit-wardrobe-blonde-references.jpg)

![Compose from Reference Images](docs/images/multi-reference-edit-wardrobe-blonde.jpg)

> Use only the blonde woman from &lt;Picture 1&gt;, keeping her face, pale skin and long wavy bleached platinum blonde hair exactly as in &lt;Picture 1&gt;, but dress her in a new street school outfit: the loose white button-up shirt from &lt;Picture 6&gt; with the collar open and the burgundy striped tie from &lt;Picture 7&gt; knotted loosely, the oversized navy knit vest from &lt;Picture 5&gt; over it, the grey pleated mini skirt from &lt;Picture 8&gt;, the white crew socks from &lt;Picture 9&gt;, the chunky black loafers from &lt;Picture 10&gt; and the grey zip-up hoodie from &lt;Picture 11&gt; draped over her shoulders, with the black wired headphones from &lt;Picture 13&gt; around her neck and the black nylon backpack from &lt;Picture 12&gt; on the floor beside her. She sits on the floor inside the open dark walnut wardrobe from &lt;Picture 2&gt;, in the same pose as the woman in &lt;Picture 14&gt;: her back leaning against the side panel, both knees drawn up loosely and tilted to one side, one arm resting on her knees. Clothes hang on the rail above her head, the dark red suitcase from &lt;Picture 3&gt; stands behind her and the folded patterned blanket from &lt;Picture 4&gt; lies under her. Lit by a direct on-camera flash like &lt;Picture 15&gt;, with the warm amber walnut tones of &lt;Picture 16&gt;, hard shadows inside the wardrobe, square framing, candid snapshot.

### Photoreal Scene from Text

Put in a detailed English description of the people, clothes, place and lighting, and a photoreal image comes out with the feel of a grungy snapshot, such as a steel staircase at night, an alley after rain or a bathroom covered in graffiti.

| Claim | Check | Machine | Pass |
| :---: | --- | --- | --- |
| MiniMax-H3-Image generates images of about 16 megapixels at every aspect ratio. | Checked by rule | DGX Spark | ✓ |
| MiniMax-H3-Image produces images with intricate detail and lifelike realism. | Judged by a person | — | ✓ |
| The returned image has exactly the requested width and height. | Checked by rule | DGX Spark | ✓ |

We measured on DGX Spark. RTF and seconds per call are medians that leave out any call made during other GPU work, quality metrics are means, and peak memory is the highest any call reached.

| Machine | Seconds per image | Peak memory (MiB) | height | pixels | size_error | width |
| :---: | --- | --- | --- | --- | --- | --- |
| DGX Spark | 110 | 75207 (VRAM) | 4096 | 16777216 | 0 | 4096 |

| Metric | Meaning | Better |
| :---: | --- | --- |
| height | Output image or video height in pixels | Neither |
| pixels | Output image or video width times height | Neither |
| size_error | Pixels the output image width and height differ from the requested ones | Lower |
| width | Output image or video width in pixels | Neither |

![Photoreal Scene from Text](docs/images/photoreal-scene-bathroom.jpg)

> Low-angle smartphone photo shot from near the floor of a narrow white-tiled bar bathroom whose walls are covered in marker graffiti, stickers and scribbled band names, a woman in her mid-twenties with long wavy bleached platinum blonde hair and pale white skin, seen from behind and slightly to the side, standing on a closed toilet seat and reaching up to write on the wall with a marker, wearing a thin loose oversized white shirt falling to mid-thigh, a charcoal pleated skirt and black platform lace-up combat boots planted on the seat. A toilet brush on the floor. Over-sharpened phone JPEG texture

![Photoreal Scene from Text](docs/images/photoreal-scene-stairs.jpg)

> Photograph at night taken from slightly below, two women in their mid-twenties on a rusty steel staircase with a graffiti wall on the right side of the frame. In front and closest to the camera, a woman with long wavy bleached platinum blonde hair and pale white skin sits low on a step, knees bent up together, her body turned to the right, her head at the height of the standing woman's waist; she wears a thin loose oversized white shirt falling to mid-thigh, a charcoal necktie, a charcoal pleated skirt and chunky black platform lace-up combat boots. Two steps above her and slightly to her right, a woman with dark hair in a choppy layered shag with face-framing wispy layers and pale white skin stands leaning against the graffiti wall, her body turned to the left, in a loose grey hoodie, black pleated skirt and chunky white sneakers. The wall is covered in saturated blue, red and white graffiti, the stairs above them falling into darkness. A single bare bulb above the stairs, reddish shadows, chipped paint and rust texture, high contrast, gritty grain, grungy underground mood, square framing with the railing cutting diagonally across the left

![Photoreal Scene from Text](docs/images/photoreal-scene-umbrella.jpg)

> Night street snapshot on a smartphone in a narrow side street after rain. The dark-haired woman, a woman in her mid-twenties with dark hair in a choppy layered shag with face-framing wispy layers and pale white skin, is seen from behind, her back turned as she squats down close in front of the blonde woman; we see her choppy layered dark hair, her loose grey hoodie, a black pleated skirt and chunky white sneakers. Her friend, a woman in her mid-twenties with long wavy bleached platinum blonde hair and pale white skin, sits on a low black metal railing holding a clear plastic umbrella in one hand; she wears a thin loose oversized white shirt falling to mid-thigh, a charcoal necktie, a charcoal pleated skirt and chunky black platform lace-up combat boots; she tilts the umbrella over her crouching friend to keep her dry. Flat phone HDR exposure, cool blue-white street light blooming through the umbrella, slight flash glare on the plastic, horizon tilted a few degrees, mild digital noise, casual unposed snapshot.

## Recommendations

- Editing on the DGX Spark peaks at 101879 MiB of memory, so it is better not to run other work on the same machine at the same time.
- On the DGX Spark one image takes a median of 110 seconds to generate and a median of 587 seconds to edit, so plan the waiting time accordingly when making many images.
- In an edit instruction, pointing to the person, clothes, place and pose each by its Picture number makes clear which reference goes where.

## Limitations and What We Did Not Measure

- Each input for text to image and for editing was measured once, so the tables do not show how much the time varies when the same input runs again.

### Measurement Conditions

| Item | Detail |
| :---: | --- |
| Claim rules | Claims with a rule were checked on each machine against the number their source gives. |

### Unchecked Model Card Claims

- A B200 or B300 holds the whole MiniMax-H3-Image model in about 135 GiB, and one H200 offloads the text encoder.
- MiniMax-H3-Image expects a detailed English description of the whole image.
- MiniMax-H3-Image does not support a negative prompt for text-to-image or image editing.
- The prompt is used as given and truncated to 4096 tokens.
- MiniMax-H3-Image turns one untextured 3D render into a film still of the same scene.
- The checkpoint is distilled to 6 sampling steps (6 NFEs) with no classifier-free guidance.
- MiniMax-H3-Image delivers the strongest instruction following among open-source models.
- MiniMax-H3-Image renders logic puzzles in Chinese and English and solves them correctly on the board.
- The effective working range of MiniMax-H3-Image is about 4 MP to 20 MP.

## License

| Covers | License | Commercial use |
| :---: | --- | --- |
| This service | [`LICENSE`](LICENSE) | ✓ |
| MiniMaxAI/MiniMax-H3-Image weights | [`MODEL_LICENSE`](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/blob/main/LICENSE) | ✓ (Not in the EU, the UK, Korea or the US; annual revenue above 1 million USD or a hosted service for third parties needs separate written approval from MiniMax; a commercial product must show MiniMax-H3-Image in its UI and a Powered by MiniMax-H3-Image notice) |
