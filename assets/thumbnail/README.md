# UVANU 썸네일 샘플

[UVANU Brand Design System v1.0](../../README.md) · [샘플 미리보기](../../README.md#썸네일-샘플) · [배치 규격](../../README.md#기본-설정)

바로 게시할 때는 아래 표의 **완성 PNG**를 사용합니다. 문구나 이미지를 바꾸려면 [편집용 HTML](samples.html)을 복사해 같은 폴더에서 엽니다. 제목과 부제목은 [Pretendard Black](../fonts/pretendard/Pretendard-Black.otf)과 [SemiBold](../fonts/pretendard/Pretendard-SemiBold.otf)를 사용하며, 로고는 윤곽선으로 만든 SVG입니다. 폰트를 따로 설치할 필요가 없습니다.

| 완성 PNG · 1180 × 590px | HTML 요소 ID | 제목 | 투명 배경 원본 | 배치 폭 |
| --- | --- | --- | --- | ---: |
| [Light · 유학 비용](samples/light-tuition.png) | `light-tuition` | 79px 2줄 + 부제목 | [동전 지갑](objects/tuition.png) | 330px |
| [Light · 학교 선택](samples/light-school.png) | `light-school` | 72px 3줄 | [학사모와 책](objects/school.png) | 330px |
| [Dark · 취업](samples/dark-career.png) | `dark-career` | 79px 2줄 + 부제목 | [서류 가방](objects/career.png) | 360px |
| [Dark · 영주권 준비](samples/dark-residency.png) | `dark-residency` | 72px 3줄 | [금속 단풍잎](objects/residency.png) | 330px |

## 편집과 내보내기

1. 표의 ID에 해당하는 `<article>`에서 `<h1>`의 제목과 `<p>`의 부제목을 수정합니다. `<br>`로 줄을 나누고 `<strong>`은 핵심 구절 한 곳에만 씁니다. 제목은 자동으로 줄바꿈되지 않습니다.
2. `.hero` 안의 이미지 경로와 대체 텍스트를 바꿉니다. 서류 가방과 단풍잎은 원본 좌우의 투명 부분을 줄이기 위해 `aspect-ratio`를 지정했습니다. 다른 이미지를 넣을 때는 해당 비율을 해제하거나 새 원본에 맞춥니다.
3. 브라우저에서 복사본을 열고 [여백과 내보내기 기준](../../README.md#4-대표-이미지와-여백)을 확인합니다. 로고는 배경에 맞춰 [Light용](wordmark-light.svg)과 [Dark용](wordmark-dark.svg) 중에서 고릅니다.
4. Chrome 개발자 도구의 Elements에서 해당 `<article>`을 우클릭하고 [Capture node screenshot](https://developer.chrome.com/blog/new-in-devtools-89?hl=en)을 선택합니다. 화면 배율에 따라 결과가 더 크면 비율을 유지해 **1180 × 590px**로 줄입니다. 기존 샘플을 보존하려면 새 파일명으로 저장합니다.

## 오브젝트 제작 기록

네 가지 오브젝트는 OpenAI 내장 이미지 생성 도구로 각각 제작했습니다. 투명 배경을 사용했으며 한글 문구와 UVANU 로고는 HTML에서 별도로 배치했습니다. 같은 디자인을 재현하려면 위 표의 원본 PNG를 사용합니다.

<details>
<summary>오브젝트별 생성 프롬프트 원문</summary>

#### 유학 비용

```text
Use case: product-mockup
Asset type: isolated transparent hero cutout for a Korean study-abroad editorial, light series.
Subject: A compact orange leather coin purse with a lovely rounded rectangular gusset, partly open gold zipper, a few thick gold coins peeking from its opening and a short tidy stack of gold coins at its foot to the left. A simple single maple leaf debossed into the center of the orange leather, no other ornament. The foremost coin has a subtle raised maple leaf, no writing. The ensemble reads as one bold, simple, nearly square silhouette.
Style: impeccable tactile luxury product photography, finely pebbled tangerine leather near #F89820, neat stitching, realistic metallic bevels catching the light, natural proportions, no cartoon features. Warm, inviting, restrained. Clean soft studio key from upper left for a white background. Three-quarter view slightly from above, oriented slightly left. Fill most of the frame but keep every edge in view with clear margins. Background is truly transparent, no ground, no backdrop, no large cast shadow. No type, numbers, letters, currency codes, brands, labels, people, or watermark.
```

#### 학교 선택

```text
Use case: product-mockup
Asset type: isolated transparent hero cutout for a Korean study-abroad editorial, light series.
Subject: A beautiful miniature stack of three closed hardcover study books with fine ivory page edges and tactile book cloth in forest green, sage and warm ivory, an elegant dark forest-green fabric graduation mortarboard resting atop the books, a single finely corded golden orange tassel hanging over the left side. The book spines are perfectly plain. Slight natural offsets and tasteful ribbon bookmark. Aim for a compact almost square silhouette, bold and immediately readable.
Style: impeccable tactile luxury product photography with visible fabric grain, realistic construction and crisp edges, understated modern stationery shoot. Clean soft key light from the upper left for a white background. Three-quarter view slightly from above. Center the assembly as a single object, filling most of the frame with clear margins so no part is cropped. Background truly transparent, no ground, no backdrop, no large cast shadow. No text, no type, no numbers, no branding, people, labels or watermark.
```

#### 취업

```text
Use case: product-mockup
Asset type: isolated transparent hero cutout for a premium editorial on careers, dark series.
Subject: a single modern impeccably crafted structured black graphite leather executive briefcase, upright with one raised arched top handle, a perfectly matched pair of satin titanium metal clasp fastenings and subtle piping, slight three-quarter view with its front facing a little toward the left of frame. One tasteful narrow burnt orange leather luggage tag tied near the handle, unmarked. A compact, architectural silhouette, detailed leather grain and engineering, physically plausible construction.
Style: premium realistic product photography, dark cinematic with crisp silver metal highlights, softbox from the upper left, warm orange rim light on the far right. Keep leather visible against a nearly black background with a clean bright outline of real light, no graphic stroke. Single bag centered, fill most of the frame with clear margin around the full handle and corners, no cropping. True transparent background, no ground, no backdrop, no cast shadow, no props. No text, branding, people, labels or watermark.
```

#### 영주권 준비

```text
Use case: stylized-concept
Asset type: isolated transparent hero cutout for a premium editorial on Canada, dark series.
Subject: a single beautiful dimensional satin silver titanium Canadian maple leaf emblem, thick sculptural metal with one continuous polished mirror bevel and a finely brushed silver face. Iconic clean pointed 11-point Canadian maple leaf silhouette with a short stem pointing down, simple and unmistakable. Subtle perspective, slightly tilted clockwise and turned a little on its vertical axis so the thickness of the beveled edges is visible. No veins or cutouts on its uninterrupted metal face.
Style: luxury precision-machined metal product photograph, dark cinematic with a luminous silver gradient across the broad face, bright silver edges from a softbox upper left, warm orange rim light reflected along the right and bottom edges against a near-black intended page. Entire leaf centered with equal clear margins and no cropping. True transparent background, no ground, no backdrop, no shadow. No text, lettering, logos of companies, additional objects, banner, people or watermark.
```

</details>
