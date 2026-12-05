# 최애돌☆ 릴레이 아카이브

웹 커뮤니티 릴레이 소설 '최애돌☆'(다차원 아이돌 섭외물) 투고작을 모아 전시하는 사이트입니다.
엘리아 편 〈신성하고 거룩하며 격조 높은 잠입작전〉은 비주얼 노벨로 다시 엮어 사이트 안에서 읽을 수 있습니다.

## 파일

| 파일 | 내용 |
| --- | --- |
| `index.html` | 사이트 전체 (비주얼 노벨 엔진, 세계관, 아카이브) |
| `elia-1.txt` | 엘리아 편 상편(1~7장) 비주얼 노벨 대본 |
| `img/bg/` | 배경 일러스트 |
| `img/ch/` | 인물 스탠딩 일러스트 |
| `.nojekyll` | GitHub Pages가 파일을 가공하지 않고 그대로 올리게 하는 표시 |

## 대본 형식 (`elia-1.txt`)

한 줄이 클릭 한 번입니다.

```
== 2 | 마탑 32층 · 정례 회의실 | jerry     장 번호 | 장소 | 시점 인물
[bg council]                               배경 바꾸기
[show hael right]                          인물 등장 (left / center / right, 뒤에 표정)
[hide hael]   [hide]                       인물 퇴장 / 전부 퇴장
[name elia 리아]                           이름표 바꾸기
[fx shake]                                 효과 (star, core, glow, flash, rise, pulse, portal, stamp, frost, ember)
[cut]                                      장 안의 장면 전환 (원고의 𝄞)
@hael “안 들어가?”                          대사 (@인물 ID)
그 외의 줄                                  지문
" // "                                     같은 화면 안의 줄바꿈
```

선택지(휘성의 목소리 연출용):

```
@voice 휘성의 목소리 문장
[choice]
- 선택지 문구 -> a
- 선택지 문구 -> b
[label a]
...
[jump e]
```

## 일러스트 넣기

`index.html` 안의 `ART` 에 경로를 적으면 임시 그림 대신 실제 그림이 나옵니다.

```js
ART.bg.halo_door = 'img/bg/광륜의 방 문 앞.jpg';
ART.ch['elia.기쁨'] = 'img/ch/엘리아-기쁨.png';
```

## 배포

GitHub Pages 설정에서 `main` 브랜치의 루트(`/`)를 배포 대상으로 고르면
`https://institute-changjo.github.io/WritingNovel-/` 에 올라갑니다.
