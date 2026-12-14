# UVANU 폰트 보관함

[디자인 시스템의 서체 규격](../../README.md#폰트-가이드)을 재현하는 데 필요한 파일입니다. 서비스별로 사용하는 버전과 글자 범위를 유지했습니다.

## 디자인 도구에서 사용하기

| 작업 | 설치할 파일 | 설정 |
| --- | --- | --- |
| 한글·영문 썸네일 문구 | [Pretendard Variable](pretendard/PretendardVariable.ttf) | 제목 900, 부제목 600 |
| 고정 굵기만 지원하는 도구 | [Pretendard Black](pretendard/Pretendard-Black.otf) · [Pretendard SemiBold](pretendard/Pretendard-SemiBold.otf) | 제목용과 부제목용 OTF를 각각 설치 |
| 썸네일 로고 조판 | [Inter Variable](inter/InterVariable.ttf) | 굵기 800, 크기 32px, 자간 −0.8px, 광학 크기 14 |

Pretendard는 가변 TTF와 고정 굵기 OTF 중 도구에 맞는 한 가지 방식을 선택합니다. 웹 로고를 배치할 때는 [밝은 배경용 SVG](../web/wordmark-light.svg) 또는 [어두운 배경용 SVG](../web/wordmark-dark.svg)를 사용합니다.

## 웹과 OG 이미지에서 사용하기

| 사용처 | 파일 | 함께 가져갈 항목 |
| --- | --- | --- |
| UVANU 웹·프로모션 본문 | [uvanu-sans.css](uvanu-sans/uvanu-sans.css) | [같은 폴더](uvanu-sans)의 WOFF2 92개 |
| 관리자 본문 | [pretendardvariable-dynamic-subset.css](pretendard/pretendardvariable-dynamic-subset.css) | [woff2-dynamic-subset](pretendard/woff2-dynamic-subset)의 WOFF2 92개 |
| Pretendard 단일 웹폰트 | [pretendardvariable.css](pretendard/pretendardvariable.css) | [woff2/PretendardVariable.woff2](pretendard/woff2/PretendardVariable.woff2) |
| JobMatch·밴쿠버 정착 서비스 OG | [Pretendard-Bold.subset.woff](pretendard/Pretendard-Bold.subset.woff) | 굵기 700으로 등록. 새 문구에 필요한 글자가 포함되어 있는지 확인 |
| 프로모션 일반 제목 | [MerriweatherVariable.woff2](merriweather/MerriweatherVariable.woff2) | 굵기 300–900 |
| 썸네일 로고의 웹용 원본 | [InterVariable.woff2](inter/InterVariable.woff2) | 굵기 800 |

글자 범위별로 나뉜 웹폰트는 CSS가 문구에 필요한 파일을 선택합니다. CSS와 폰트의 상대 경로를 유지하고, Pretendard의 분할형과 단일 파일형 중 하나만 불러옵니다.

## 굵기별 미리보기

[네 서체를 한눈에 비교](../../README.md#서체-미리보기)하거나 아래 이미지를 눌러 원본 크기로 볼 수 있습니다. 예문은 모두 28px, 자간 0으로 맞췄습니다. Inter의 광학 크기는 썸네일 로고와 같은 14입니다.

Inter와 Merriweather에는 한글이 없습니다. 두 이미지에서 **초록색 한글**은 영문과 같은 굵기의 한글 서체를 조합한 예시입니다. Inter에는 Pretendard를, Merriweather에는 UVANU Sans를 사용했습니다.

[![UVANU Sans의 한글·영문·숫자. 웹 본문 400부터 헤더 로고 900까지 400, 500, 700, 900 비교](previews/uvanu-sans.png)](previews/uvanu-sans.png)

[![Pretendard의 한글·영문·숫자. 기본 400, 관리자 본문 450, 썸네일 부제목 600, OG 문구 700, 썸네일 제목 900 비교](previews/pretendard.png)](previews/pretendard.png)

[![Inter의 영문·숫자와 Pretendard 한글 조합. 400, 600, 700, 썸네일 로고 800 비교](previews/inter.png)](previews/inter.png)

[![Merriweather의 영문·숫자와 UVANU Sans 한글 조합. 300, 400, 700, 900 비교](previews/merriweather.png)](previews/merriweather.png)

## 출처와 라이선스

| 서체 | 출처와 버전 | 보관한 고지 |
| --- | --- | --- |
| UVANU Sans | `uvanu/packages/ui/fonts/`의 Pretendard 1.3.9 파생본 | [LICENSE.txt](uvanu-sans/LICENSE.txt) |
| Pretendard | [공식 1.3.9](https://github.com/orioncactus/pretendard/releases/tag/v1.3.9) · `pretendard@1.3.9`의 배포 파일 | [LICENSE.txt](pretendard/LICENSE.txt) |
| Inter | [공식 4.0](https://github.com/rsms/inter/tree/v4.0/docs/font-files) · 썸네일 로고에 사용한 WOFF2와 같은 버전의 TTF | [LICENSE.txt](inter/LICENSE.txt) |
| Merriweather | `uvanu/apps/promotion/public/fonts/`의 WOFF2 · 파일 내부 버전 2.100 | [OFL.txt](merriweather/OFL.txt) · [NOTICE.txt](merriweather/NOTICE.txt) |

UVANU Sans는 원본의 중복 이름 레코드를 정리하고 예약된 글꼴 이름을 변경한 파생 서체입니다. CSS에서는 `UVANU Sans`, 폰트 내부에서는 `UVANUSans Variable`로 표시됩니다. 제작 과정은 `uvanu/scripts/prepare-web-fonts.py`에 있습니다.

네 서체에 적용되는 [SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/)의 주요 조건은 다음과 같습니다.

- 폰트를 프로젝트에 포함해 재배포할 때는 해당 저작권 고지와 라이선스 원문을 함께 제공하고 폰트 자체에 OFL을 유지합니다.
- 폰트 파일이나 구성 요소를 단독으로 판매할 수 없습니다. 폰트로 제작한 이미지나 문서에는 OFL 적용 의무가 없습니다.
- 수정본을 배포할 때는 저작권자의 명시적 서면 허가 없이 예약된 이름인 `Pretendard`와 `Merriweather`를 해당 수정본의 기본 서체명으로 사용할 수 없습니다. [웹폰트 변환 및 글자 범위 변경 안내](https://openfontlicense.org/ofl-faq/)

JobMatch의 Avenir Next, 앱의 시스템 서체와 기기별 대체 글꼴은 설치된 환경에서 참조합니다. 이 보관함에는 해당 파일을 포함하지 않습니다.
