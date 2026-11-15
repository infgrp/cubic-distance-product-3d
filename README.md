# 세 근이 같은 높이에 있을 때 — 거리곱 3D

[cubic-distance-product](../cubic-distance-product)의 3D 판입니다.
문장, 수식, 그래프가 모두 **입체 조형물**로 무대 위에 놓이고, 카메라가 빛의 길을 따라 정거장을 하나씩 지나며 풀이를 보여 줍니다.

## 어떻게 3D 글자를 만드나

| 대상 | 방법 |
|---|---|
| 한글 문장 | OFL 글꼴(Noto Sans KR 700, Gowun Batang Bold)의 글리프 윤곽을 opentype.js로 읽어 `ExtrudeGeometry`로 돌출 |
| 수식 | MathJax(SVG 출력)의 경로를 `SVGLoader`로 읽어 같은 방식으로 돌출 (`\color{…}`가 그대로 색이 됨) |
| 등장 | 글자마다 순서대로 솟아오르도록 정점 셰이더에서 처리 |

글꼴 파일 전체를 넣지 않습니다. 화면에 쓰인 글자만 담은 부분집합을 `index.html` 안에 base64로 넣습니다.
**문장을 고친 뒤에는 반드시 다시 실행하세요.**

```
python build_fonts.py NotoSansKR[wght].ttf GowunBatang-Bold.ttf
```

글꼴 원본은 google/fonts 저장소의 `ofl/notosanskr`, `ofl/gowunbatang`에 있습니다.

## 3D 그래프

- 곡선은 빛나는 관입니다.
- 곡선과 기준선 사이는 빛의 커튼과 세로 갈비뼈로 채웁니다. y=k 위쪽은 파랑, 아래쪽은 분홍입니다.
- y=k는 수평 유리판으로, 세 근은 빛기둥으로 나타냅니다.
- 거리는 판 밖으로 휘어 나오는 점선 호로 나타냅니다.
- ② 단계에서는 a가 7 → 4 → 1로 움직이며 접선 색(빨강 ✗ / 초록 ✓)이 바뀝니다.

## 조작

- 다음: → / Space, 이전: ←, 처음부터: Home
- 「자동 재생」: 단계를 저절로 넘깁니다.
- `?step=6`: 그 단계에서 바로 시작
- `?pr=1`: 4K 끄기 (느린 컴퓨터용)
- `?msaa=0`: 안티에일리어싱 끄기

바로 보기: https://infgrp.github.io/cubic-distance-product-3d/
