# 이미지 제작 명세서 — 부록 A2 역제곱 법칙과 휘어진 면

> 그림체: 16비트 RPG풍 픽셀아트 (시리즈 공통) · 배경: 낮의 연구실(흰 바탕) · 그림 안 글자 금지

## 1. 그림 목록

| 키 | 판 | 상태 | 자리 | 내용 |
|---|---|---|---|---|
| is_01 | 3:2 (1200×800 WebP, 180 KB 이하) | **새로 그림** | 머리말 장면 | 아래 프롬프트 |
| 캐릭터 표정 | 96px | 캐릭터 팩 재사용 | 말풍선·게임 그림 | fruitfly-lab-expressions @ 86d04ac |

> 레이더 그림·지구 옆모습·그래프는 코드(SVG)로 그리므로 그림이 필요 없습니다. og:image는 1편 표지(og_01)를 같이 씁니다.
> is_01을 받기 전에는 캐릭터 그림과 "장면 그림 준비 중" 표시가 그 자리를 채웁니다. `assets/img/is_01.webp`로 넣으면 자동으로 바뀝니다.

## 2. 프롬프트 — is_01

참고 그림: 1편 표지(cover_01)와 장면 그림 1장(sc_01)을 함께 올려 그림체를 맞춘다.

```
16-bit RPG pixel art, drawn directly at 1600px+ width with small dense pixels; faces, hands and props finely detailed. Bright white daytime lab background. No text, letters or numbers anywhere in the image.
Scene (3:2): On the left, the boxy teal robot "Jupanbot" (abacus robot) stands at a radar console and cranks a big output dial with both hands, confident grin. From the radar dish, pale blue concentric circular rings spread to the right, getting fainter and more widely spaced with distance.
On the far right, the small fruit-fly researcher in a lab coat flies just beyond the faintest ring, arms crossed, teasing smile.
In the middle background, the doctor (white lab coat, glasses) points at a whiteboard showing only simple drawings: three nested squares of size 1, 2 and 3 (no writing).
Assistant Haru (pink-haired girl) peeks at the radar screen beside the robot with a surprised face.
Comic, friendly mood. Same character designs as the attached reference images.
```

저장 이름: `is_01.png` → `LANCZOS` 1200×800 WebP(180 KB 이하)로 줄여 `assets/img/is_01.webp`.
