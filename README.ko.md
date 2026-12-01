[English](README.md) · [한국어](README.ko.md) · [中文](README.zh.md)

# image-generation-minimax-h3

영어 장면 묘사를 받아 고해상도 실사 이미지를 만들고, 참조 사진 여러 장과 Picture 번호로 가리키는 지시문을 받아 한 장으로 합친 이미지를 만듭니다.

![참조 사진 여러 장과 프롬프트를 올리면 두 인물이 새 교복 차림으로 지하철 안에 함께 있는 이미지 한 장이 나옵니다](docs/images/demo.gif)

## 빠른 시작

그 커밋이 PyPI에 올라오기 전까지는 [model-compose](https://github.com/hanyeol/model-compose)의 `960806c41bd734cce68cdce58c8862c9dfaecda1` 커밋으로 설치해야 합니다.

[uv](https://docs.astral.sh/uv/)로 설치:

```bash
uv pip install "model-compose @ git+https://github.com/hanyeol/model-compose@960806c41bd734cce68cdce58c8862c9dfaecda1"
```

또는 pip로 설치:

```bash
pip install "model-compose @ git+https://github.com/hanyeol/model-compose@960806c41bd734cce68cdce58c8862c9dfaecda1"
```

이 저장소 클론:

```bash
git clone https://github.com/MindrLabs/image-generation-minimax-h3
cd image-generation-minimax-h3
```

실행:

```bash
model-compose up
```

API 주소는 http://localhost:8080/api, Gradio UI 주소는 http://localhost:8081 입니다.

## 요약

DGX Spark는 int8 워크플로로 4096×4096 이미지 한 장을 중앙값 110초 걸려 만들었고, 참조 사진 여러 장을 한 장으로 합치는 편집은 중앙값 587초 걸렸습니다.

| 기기 | 상태 | 설정 | 장당 초 | 최대 메모리(MiB) |
| :---: | --- | --- | --- | --- |
| DGX Spark | 측정 | 참조 편집, int8 | 587 | 101879(VRAM) |

## 측정 환경

model-compose 0.4.127 버전으로 측정했습니다. 통계는 95% 구간을 쓰고 1.05배 미만 속도 차이는 판정하지 않습니다.

| 설정 | 입력 | 가중치 | 주장 판정 규칙 |
| :---: | --- | --- | --- |
| 참조 편집, int8 | 입력 3개 × 반복 1회 | [MiniMaxAI/MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/tree/8ced60068623def5b74b4d10558117cb61d6482d) | — |
| 텍스트로 이미지, int8 | 입력 3개 × 반복 1회 | [MiniMaxAI/MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/tree/8ced60068623def5b74b4d10558117cb61d6482d) | pixels ≥ 16; size_error ≤ 0 |

## 결과

### 참조 이미지 여러 장으로 합성

인물 사진 한 장을 첫 참조로 두고 옷, 소품, 배경, 포즈, 조명 참조 사진을 함께 올린 뒤 무엇을 어디에 쓸지 Picture 번호로 적으면, 같은 인물이 새 옷을 입고 새 장면에 들어간 이미지 한 장이 나옵니다.

| 주장 | 확인 방법 | 통과 |
| :---: | --- | --- |
| 참조 이미지는 올린 순서대로 프롬프트에서 Picture 1, Picture 2 식으로 가리킵니다. | 사람 판정 | ✓ |
| MiniMax-H3-Image는 빈 방 하나와 가구 아홉 점, 참조 열 장을 거실 한 장면으로 합칩니다. | 사람 판정 | ✓ |
| MiniMax-H3-Image는 참조 이미지를 최대 16장까지 받습니다. | 사람 판정 | ✓ |

DGX Spark 기기에서 측정했습니다. RTF와 호출당 초는 다른 GPU 작업 중에 한 호출을 뺀 중앙값이고 품질 지표는 평균이며 최대 메모리는 호출 중 가장 높았던 값입니다.

| 기기 | 장당 초 | 최대 메모리(MiB) |
| :---: | --- | --- |
| DGX Spark | 587 | 101879(VRAM) |

![참조 이미지 여러 장으로 합성(참조 이미지)](docs/images/multi-reference-edit-phone-booth-dark-haired-references.jpg)

![참조 이미지 여러 장으로 합성](docs/images/multi-reference-edit-phone-booth-dark-haired.jpg)

> Use only the dark-haired woman from &lt;Picture 1&gt;, keeping her face, pale skin and choppy layered dark hair exactly as in &lt;Picture 1&gt;, but dress her in a new street school outfit: the crisp white collared shirt from &lt;Picture 7&gt; with the navy striped tie from &lt;Picture 13&gt;, the cream cable-knit vest from &lt;Picture 6&gt; over it, the oversized charcoal blazer from &lt;Picture 5&gt; worn open on top, the navy plaid pleated midi skirt from &lt;Picture 8&gt;, the black knee socks from &lt;Picture 9&gt;, the black low-top sneakers from &lt;Picture 10&gt;, the plain black baseball cap from &lt;Picture 11&gt; and the small black crossbody bag from &lt;Picture 12&gt; across her body. She stands in the open door of the red telephone box from &lt;Picture 2&gt; on the city street from &lt;Picture 3&gt;, in the same pose as the woman in &lt;Picture 14&gt;: standing in the doorway, holding the black payphone receiver from &lt;Picture 4&gt; to her ear with one hand, the other hand tucked in her blazer pocket. Soft flat overcast daylight like &lt;Picture 15&gt;, muted greys with only the reds kept strongly saturated like &lt;Picture 16&gt;, eye-level, vertical framing, natural phone photo.

![참조 이미지 여러 장으로 합성(참조 이미지)](docs/images/multi-reference-edit-subway-both-references.jpg)

![참조 이미지 여러 장으로 합성](docs/images/multi-reference-edit-subway-both.jpg)

> Use both women from &lt;Picture 1&gt;, keeping their faces, facial expressions, pale skin and hair exactly as in &lt;Picture 1&gt;: the blonde woman with long wavy bleached platinum blonde hair and the dark-haired woman with choppy layered dark hair. Both women are adults in their mid-twenties. Dress them in new street school outfits, both wearing the white shirt from &lt;Picture 5&gt;: the blonde woman wears the red tie from &lt;Picture 6&gt;, the oversized grey knit cardigan from &lt;Picture 4&gt;, the black pleated midi skirt from &lt;Picture 7&gt; and the black platform sneakers from &lt;Picture 8&gt;; the dark-haired woman wears the striped tie from &lt;Picture 10&gt;, the navy hooded duffle coat from &lt;Picture 9&gt;, the grey plaid pleated mini skirt from &lt;Picture 11&gt;, the black opaque tights from &lt;Picture 12&gt; and the black loafers from &lt;Picture 13&gt;. Inside the silver subway car from &lt;Picture 2&gt;, posed like the two people in &lt;Picture 14&gt;: the dark-haired woman in the duffle coat is the one sitting on the pale blue bench from &lt;Picture 3&gt;, looking up; the blonde woman in the grey cardigan is the one standing close in front of her with one hand resting on her shoulder, looking down at her. Flat mixed light from the ceiling fluorescent tubes and grey daylight through the windows as in &lt;Picture 15&gt;, soft shadows, with the casual smartphone snapshot look of &lt;Picture 16&gt;: slightly greenish fluorescent cast, mild digital noise, unedited colours, eye-level, vertical framing.

![참조 이미지 여러 장으로 합성(참조 이미지)](docs/images/multi-reference-edit-wardrobe-blonde-references.jpg)

![참조 이미지 여러 장으로 합성](docs/images/multi-reference-edit-wardrobe-blonde.jpg)

> Use only the blonde woman from &lt;Picture 1&gt;, keeping her face, pale skin and long wavy bleached platinum blonde hair exactly as in &lt;Picture 1&gt;, but dress her in a new street school outfit: the loose white button-up shirt from &lt;Picture 6&gt; with the collar open and the burgundy striped tie from &lt;Picture 7&gt; knotted loosely, the oversized navy knit vest from &lt;Picture 5&gt; over it, the grey pleated mini skirt from &lt;Picture 8&gt;, the white crew socks from &lt;Picture 9&gt;, the chunky black loafers from &lt;Picture 10&gt; and the grey zip-up hoodie from &lt;Picture 11&gt; draped over her shoulders, with the black wired headphones from &lt;Picture 13&gt; around her neck and the black nylon backpack from &lt;Picture 12&gt; on the floor beside her. She sits on the floor inside the open dark walnut wardrobe from &lt;Picture 2&gt;, in the same pose as the woman in &lt;Picture 14&gt;: her back leaning against the side panel, both knees drawn up loosely and tilted to one side, one arm resting on her knees. Clothes hang on the rail above her head, the dark red suitcase from &lt;Picture 3&gt; stands behind her and the folded patterned blanket from &lt;Picture 4&gt; lies under her. Lit by a direct on-camera flash like &lt;Picture 15&gt;, with the warm amber walnut tones of &lt;Picture 16&gt;, hard shadows inside the wardrobe, square framing, candid snapshot.

### 글로 그리는 실사 장면

인물, 옷, 장소, 조명을 영어로 자세히 적은 장면 묘사를 넣으면 밤 철계단, 비 온 골목, 낙서 가득한 화장실 같은 그런지 스냅사진 느낌의 실사 이미지가 나옵니다.

| 주장 | 확인 방법 | 기기 | 통과 |
| :---: | --- | --- | --- |
| MiniMax-H3-Image는 모든 화면 비율에서 약 16메가픽셀 이미지를 만듭니다. | 규칙 판정 | DGX Spark | ✓ |
| MiniMax-H3-Image는 세밀하고 실사 같은 이미지를 만듭니다. | 사람 판정 | — | ✓ |
| 돌려받는 이미지는 요청한 가로와 세로 크기와 정확히 같습니다. | 규칙 판정 | DGX Spark | ✓ |

DGX Spark 기기에서 측정했습니다. RTF와 호출당 초는 다른 GPU 작업 중에 한 호출을 뺀 중앙값이고 품질 지표는 평균이며 최대 메모리는 호출 중 가장 높았던 값입니다.

| 기기 | 장당 초 | 최대 메모리(MiB) | height | pixels | size_error | width |
| :---: | --- | --- | --- | --- | --- | --- |
| DGX Spark | 110 | 75207(VRAM) | 4096 | 16777216 | 0 | 4096 |

| 지표 | 뜻 | 좋은 쪽 |
| :---: | --- | --- |
| height | 출력 이미지·영상 세로 픽셀 | 중립 |
| pixels | 출력 이미지·영상 가로와 세로를 곱한 픽셀 수 | 중립 |
| size_error | 출력 이미지 가로·세로가 요청한 크기와 다른 픽셀 수 | 낮을수록 |
| width | 출력 이미지·영상 가로 픽셀 | 중립 |

![글로 그리는 실사 장면](docs/images/photoreal-scene-bathroom.jpg)

> Low-angle smartphone photo shot from near the floor of a narrow white-tiled bar bathroom whose walls are covered in marker graffiti, stickers and scribbled band names, a woman in her mid-twenties with long wavy bleached platinum blonde hair and pale white skin, seen from behind and slightly to the side, standing on a closed toilet seat and reaching up to write on the wall with a marker, wearing a thin loose oversized white shirt falling to mid-thigh, a charcoal pleated skirt and black platform lace-up combat boots planted on the seat. A toilet brush on the floor. Over-sharpened phone JPEG texture

![글로 그리는 실사 장면](docs/images/photoreal-scene-stairs.jpg)

> Photograph at night taken from slightly below, two women in their mid-twenties on a rusty steel staircase with a graffiti wall on the right side of the frame. In front and closest to the camera, a woman with long wavy bleached platinum blonde hair and pale white skin sits low on a step, knees bent up together, her body turned to the right, her head at the height of the standing woman's waist; she wears a thin loose oversized white shirt falling to mid-thigh, a charcoal necktie, a charcoal pleated skirt and chunky black platform lace-up combat boots. Two steps above her and slightly to her right, a woman with dark hair in a choppy layered shag with face-framing wispy layers and pale white skin stands leaning against the graffiti wall, her body turned to the left, in a loose grey hoodie, black pleated skirt and chunky white sneakers. The wall is covered in saturated blue, red and white graffiti, the stairs above them falling into darkness. A single bare bulb above the stairs, reddish shadows, chipped paint and rust texture, high contrast, gritty grain, grungy underground mood, square framing with the railing cutting diagonally across the left

![글로 그리는 실사 장면](docs/images/photoreal-scene-umbrella.jpg)

> Night street snapshot on a smartphone in a narrow side street after rain. The dark-haired woman, a woman in her mid-twenties with dark hair in a choppy layered shag with face-framing wispy layers and pale white skin, is seen from behind, her back turned as she squats down close in front of the blonde woman; we see her choppy layered dark hair, her loose grey hoodie, a black pleated skirt and chunky white sneakers. Her friend, a woman in her mid-twenties with long wavy bleached platinum blonde hair and pale white skin, sits on a low black metal railing holding a clear plastic umbrella in one hand; she wears a thin loose oversized white shirt falling to mid-thigh, a charcoal necktie, a charcoal pleated skirt and chunky black platform lace-up combat boots; she tilts the umbrella over her crouching friend to keep her dry. Flat phone HDR exposure, cool blue-white street light blooming through the umbrella, slight flash glare on the plastic, horizon tilted a few degrees, mild digital noise, casual unposed snapshot.

## 추천

- DGX Spark에서 편집을 돌리면 최대 메모리가 101879MiB까지 오르니 같은 기기에 다른 작업을 함께 올리지 않는 편이 낫습니다.
- DGX Spark에서 생성은 한 장에 중앙값 110초, 편집은 중앙값 587초 걸리니 여러 장을 만들 때는 기다리는 시간을 그만큼 잡아 두는 편이 낫습니다.
- 편집 지시문에서는 인물, 옷, 장소, 포즈를 각각 Picture 번호로 가리키면 어느 참조를 어디에 쓸지 분명해집니다.

## 한계와 측정하지 않은 것

- 생성과 편집 모두 입력마다 한 번씩만 쟀으니 같은 입력을 다시 돌렸을 때 시간이 얼마나 흔들리는지는 표에 담겨 있지 않습니다.

### 측정 조건

| 항목 | 내용 |
| :---: | --- |
| 주장 판정 규칙 | 규칙이 있는 주장은 기기마다 출처가 밝힌 숫자와 대조해 판정했습니다. |

### 확인하지 않은 모델 카드 주장

- B200이나 B300 한 장에 MiniMax-H3-Image 전체가 약 135GiB로 들어가고, H200 한 장에서는 텍스트 인코더를 내려 둡니다.
- MiniMax-H3-Image는 이미지 전체를 영어로 자세히 묘사한 프롬프트를 기대합니다.
- MiniMax-H3-Image는 텍스트로 이미지 만들기와 이미지 편집 모두에서 네거티브 프롬프트를 지원하지 않습니다.
- 프롬프트는 받은 그대로 쓰이고 4096토큰에서 잘립니다.
- MiniMax-H3-Image는 텍스처 없는 3D 렌더 한 장을 같은 장면의 영화 스틸로 바꿉니다.
- 체크포인트는 classifier-free guidance 없이 6 샘플링 단계(6 NFE)로 증류됐습니다.
- MiniMax-H3-Image는 오픈소스 모델 가운데 지시를 가장 잘 따릅니다.
- MiniMax-H3-Image는 중국어와 영어 논리 퍼즐을 칠판에 그리고 맞게 풉니다.
- MiniMax-H3-Image가 잘 동작하는 범위는 약 4MP에서 20MP입니다.

## 라이선스

| 대상 | 라이선스 | 상업적 이용 |
| :---: | --- | --- |
| 이 서비스 | [`LICENSE`](LICENSE) | ✓ |
| MiniMaxAI/MiniMax-H3-Image 가중치 | [`MODEL_LICENSE`](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/blob/main/LICENSE) | ✓(EU·영국·한국·미국 제외, 연매출 100만 달러 초과나 제3자 호스팅 서비스는 MiniMax의 별도 서면 승인 필요, 상업 서비스 UI에 MiniMax-H3-Image 표기, 제품에 Powered by MiniMax-H3-Image 고지) |
