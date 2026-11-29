**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 주판봇의 초파리 추적 대작전 (①·②)

초파리에게 놀림받은 주판봇이 끈끈이 미사일을 만들며 **공변미분**을 배우는 연구실 해설입니다. 주판봇 편(주판봇·조수 하루·인턴 시아·인턴 모아)과 초파리 편(초파리 연구원·박사·X1·X2·X3)이 추격전을 벌이고, 승패는 계산 결과가 정합니다.

- 본문: [index.html](https://adminmrobo.github.io/covariant_chase_lab/) — 다섯 단계(① 레이더 오작동 ② 보정표 Γ ③ 평행이동 ④ 곡률 ⑤ 측지선), 단계마다 게임형 실험, 대결, 2편 예고(드론 짐벌락), 지식 색인·꾸러미
- 2편: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「추적 드론과 짐벌락」. ① 세 각도(오일러각) ② 짐벌락 ③ 회전들의 공간과 측지선(slerp) ④ 쿼터니언과 이중 덮개 ⑤ 기하학적 제어, 그리고 공중제비 추격 대결.
- 부록: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 마지막 장 · 실전 연습장. 단계마다 가상 현장 대시보드 게임(관제탑 레이더실 · 회전 작업대 공장 · 항법 컴퓨터 · 측량 회사 · 항공 노선 기획), 미션 3개씩
- 부록: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.html) — 태풍 진로는 왜 맞히기 어려울까(다섯 가지 까닭, 일본기상청 평균 오차) + 예보 게임 2종: 지구 태풍 예보 센터, 헬게이트 난이도 행성 태풍(화성·목성·토성·해왕성), 기상 인공지능(GraphCast·Pangu-Weather·GenCast·AIFS), 확인 퀴즈, 지식 색인·꾸러미

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 폴더
| 경로 | 내용 |
|---|---|
| `index.html` | 본문 (단일 파일, 캐릭터 그림 내장) |
| `part2/index.html` | 2편 「추적 드론과 짐벌락」 |
| `practice/index.html` | 실전 연습장 (1편 현장 5곳 + 2편 현장 4곳) |
| `practice/typhoon.html` | 부록 · 태풍 편 (헬게이트 포함) |
| `assets/img/` | 표지·장면 그림 자리 (Genspark로 받은 뒤 WebP로 넣음) |
| `docs/` | 표지 지시문, 이미지 명세서, Genspark 요청서(1·2·3) |
| `data/` | 지식 색인(kg), 문헌(refs), 메타데이터 — 본문은 `data/`, 태풍 부록은 `data/typhoon/`, 2편은 `data/part2/` |
| `cover_manifest.json` | 표지 현황판(ahnboat_lab_cover_status) 연결 |

수식·코드를 몰라도 읽을 수 있게 만들었습니다. 모든 게임과 숫자는 설명용 모형·교육용 예시입니다.

글 · 안상선 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (주)M-Robo 대표
캐릭터 그림: adminmrobo/fruitfly-lab-expressions — 캐릭터 설정·그림은 저작권자 허락 없이 사용할 수 없습니다.

---

<a id="en"></a>

# AbaBot's Fruit Fly Chase Operation (① and ②)

A lab commentary in which AbaBot, teased by a fruit fly, learns **covariant differentiation** while building sticky-trap missiles. The AbaBot side (AbaBot, assistant Haru, intern Sia, intern Moa) and the fruit fly side (Fruit Fly Researcher, Doctor, X1, X2, X3) run a chase, and the results are decided by the calculations.

- Main text: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) — five stages (① radar malfunction ② correction table Γ ③ parallel transport ④ curvature ⑤ geodesics), a game-style experiment at each stage, showdowns, a preview of Part 2 (drone gimbal lock), a knowledge index and bundle
- Part 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — "Chase drones and gimbal lock". ① three angles (Euler angles) ② gimbal lock ③ the space of rotations and geodesics (slerp) ④ quaternions and the double cover ⑤ geometric control, and a somersault chase showdown.
- Appendix: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — final chapter · practice room. For each stage, a simulated field dashboard game (control-tower radar room · rotating workbench factory · navigation computer · surveying company · flight route planning), with three missions each
- Appendix: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.en.html) — Why are typhoon tracks hard to predict? (five reasons, JMA average errors) + two forecasting games: the Earth typhoon forecast center and the hell-gate difficulty planetary typhoon (Mars · Jupiter · Saturn · Neptune), AI weather models (GraphCast · Pangu-Weather · GenCast · AIFS), check quiz, knowledge index and bundle

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
| Path | Content |
|---|---|
| `index.html` | Main text (single file, character art embedded) |
| `part2/index.html` | Part 2 "Chase drones and gimbal lock" |
| `practice/index.html` | Practice room (5 field sites from Part 1 + 4 field sites from Part 2) |
| `practice/typhoon.html` | Appendix · typhoon edition (including hell-gate) |
| `assets/img/` | Cover and scene art placeholders (inserted as WebP after receiving from Genspark) |
| `docs/` | Cover brief, image specification, Genspark requests (1·2·3) |
| `data/` | Knowledge index (kg), references (refs), metadata — main text in `data/`, typhoon appendix in `data/typhoon/`, Part 2 in `data/part2/` |
| `cover_manifest.json` | Linked to the cover status board (ahnboat_lab_cover_status) |

Built so that you can read it even without knowing the math or code. All games and numbers are illustrative models and teaching examples.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.
Character art: adminmrobo/fruitfly-lab-expressions — character settings and artwork may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 算盘宝的果蝇追踪大作战（①·②）

被果蝇嘲笑的算盘宝，制作粘性导弹并学习**协变微分**的实验室讲解。算盘宝篇（算盘宝·助手Haru·实习生西娅·实习生茉雅）与果蝇篇（果蝇研究员·博士·X1·X2·X3）展开追逐，胜负由计算结果决定。

- 正文：[index.html](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) — 五个阶段（① 雷达故障 ② 修正表Γ ③ 平行移动 ④ 曲率 ⑤ 测地线），每阶段有游戏式实验、对决、第2篇预告（无人机万向节锁）、知识索引与工具包
- 第2篇：[part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追踪无人机与万向节锁」。① 三个角度（欧拉角）② 万向节锁 ③ 旋转空间与测地线（slerp）④ 四元数与双重覆盖 ⑤ 几何控制，以及空中翻转追逐对决。
- 附录：[practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最后一章 · 实战练习场。每阶段有虚拟现场仪表盘游戏（管制塔雷达室 · 旋转工作台工厂 · 导航计算机 · 测量公司 · 航线规划），每个任务3个
- 附录：[practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.zh.html) — 台风路径为何难以预报（五个原因，日本气象厅平均误差）+ 预报游戏2种：地球台风预报中心、地狱难度行星台风（火星·木星·土星·海王星）、气象人工智能（GraphCast·Pangu-Weather·GenCast·AIFS）、确认测验、知识索引与工具包

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持语言，会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
| 路径 | 内容 |
|---|---|
| `index.html` | 正文（单文件，内嵌角色插画） |
| `part2/index.html` | 第2篇「追踪无人机与万向节锁」 |
| `practice/index.html` | 实战练习场（第1篇5个现场 + 第2篇4个现场） |
| `practice/typhoon.html` | 附录 · 台风篇（含地狱模式） |
| `assets/img/` | 封面与场景插画位置（Genspark生成后转为WebP放入） |
| `docs/` | 封面说明、图像规格书、Genspark请求书（1·2·3） |
| `data/` | 知识索引(kg)、文献(refs)、元数据——正文在`data/`，台风附录在`data/typhoon/`，第2篇在`data/part2/` |
| `cover_manifest.json` | 连接封面状态看板（ahnboat_lab_cover_status） |

即使不懂公式和代码也能读懂。所有游戏与数字都是说明用模型 · 教学用示例。

作者 安相善（https://adminmrobo.github.io/who_am_i/who_am_i.html）· M-Robo 公司 CEO
角色插画：adminmrobo/fruitfly-lab-expressions — 未经版权持有人许可，不得使用角色设定与插画。

---

<a id="ja"></a>

# 算盤ボットのショウジョウバエ追跡大作戦 (①・②)

ショウジョウバエに からかわれた算盤ボットが、粘着ミサイルを作りながら**共変微分**を学ぶ研究室の解説です。算盤ボット編（算盤ボット・助手ハル・インターンのシア・インターンのモア）とショウジョウバエ編（ショウジョウバエ研究員・博士・X1・X2・X3）が追跡戦を繰り広げ、勝敗は計算の結果が決めます。

- 本編: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) — 五つの段階（① レーダーの誤作動 ② 補正表 Γ ③ 平行移動 ④ 曲率 ⑤ 測地線）、段階ごとのゲーム形式の実験、対決、2編の予告（ドローンのジンバルロック）、知識索引・パッケージ
- 2編: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追跡ドローンとジンバルロック」。① 三つの角度（オイラー角） ② ジンバルロック ③ 回転の空間と測地線（slerp） ④ クォータニオンと二重被覆 ⑤ 幾何学的制御、そして宙返り追跡の対決。
- 付録: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最後の章 · 実践演習場。段階ごとに仮想の現場ダッシュボードゲーム（管制塔のレーダー室・回転作業台の工場・航法コンピュータ・測量会社・航空路の企画）、ミッション各3つ
- 付録: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ja.html) — 台風の進路はなぜ当てにくいのか（五つのわけ、気象庁の平均誤差）＋予報ゲーム2種：地球の台風予報センター、ヘルゲート難易度の惑星台風（火星・木星・土星・海王星）、気象AI（GraphCast・Pangu-Weather・GenCast・AIFS）、確認クイズ、知識索引・パッケージ

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
| 経路 | 内容 |
|---|---|
| `index.html` | 本文（単一ファイル、キャラクター画を内蔵） |
| `part2/index.html` | 2編「追跡ドローンとジンバルロック」 |
| `practice/index.html` | 実践演習場（1編の現場5か所＋2編の現場4か所） |
| `practice/typhoon.html` | 付録・台風編（ヘルゲートを含む） |
| `assets/img/` | 表紙・場面画の場所（Gensparkで受け取った後にWebPで入れる） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（1・2・3） |
| `data/` | 知識索引（kg）、文献（refs）、メタデータ — 本文は `data/`、台風付録は `data/typhoon/`、2編は `data/part2/` |
| `cover_manifest.json` | 表紙の進捗ボード（ahnboat_lab_cover_status）と連携 |

数式やコードを知らなくても読めるように作りました。すべてのゲームと数字は説明用のモデル・教育用の例です。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表
キャラクター画：adminmrobo/fruitfly-lab-expressions — キャラクター設定・画像は著作権者の許可なく使用できません。

---

<a id="uz"></a>

# AbaBot Meva pashshasi kuzatuvi (①·②)

Meva pashshasidan masxara qilingan AbaBot yopishqoq raketa yasab, **kovariant differensial**ni o‘rganadigan laboratoriya sharhi. AbaBot tomoni (AbaBot, yordamchi Haru, stajyor Sia, stajyor Moa) va meva pashshasi tomoni (Meva pashshasi tadqiqotchisi, Doktor, X1, X2, X3) ta’qib qiladi, g‘alaba esa hisob-kitob natijasi bilan belgilanadi.

- Asosiy matn: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) — besh bosqich (① radar nosozligi ② tuzatish jadvali Γ ③ parallel ko‘chirish ④ egrilik ⑤ geodezik chiziq), har bosqichda o‘yin tipidagi tajriba, bellashuv, 2-qism anonsi (dron gimbal qulfi), bilimlar indeksi va to‘plam
- 2-qism: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Ta’qib dronlari va gimbal qulfi». ① uch burchak (Eyler burchaklari) ② gimbal qulfi ③ aylanishlar fazosi va geodezik chiziq (slerp) ④ kvaternionlar va ikki qavatli qoplama ⑤ geometrik boshqaruv, hamda havodagi takla bellashuvi.
- Ilova: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — oxirgi bob · amaliy mashg‘ulot xonasi. Har bosqichda virtual dashboard o‘yini (nazorat minorasi radar xonasi · aylanish stoli zavodi · navigatsiya kompyuteri · geodeziya kompaniyasi · avialiniya rejalashtiruvi), har biri 3 ta topshiriq
- Ilova: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.uz.html) — tayfun yo‘nalishi nega qiyin topiladi (besh sabab, Yaponiya meteorologiya agentligi o‘rtacha xatosi) + prognoz o‘yinlari 2 ta: Yer tayfun prognoz markazi, Do‘zax darvozasi qiyinlik darajasidagi sayyora tayfuni (Mars·Yupiter·Saturn·Neptun), sun’iy intellekt ob-havo (GraphCast·Pangu-Weather·GenCast·AIFS), tekshiruv savollari, bilimlar indeksi va to‘plam

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tildagi nusxada ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash qutisi yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzilidan kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nusxasi fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
| Yo‘l | Mazmun |
|---|---|
| `index.html` | Asosiy matn (yagona fayl, qahramon rasmlari ichida) |
| `part2/index.html` | 2-qism «Ta’qib dronlari va gimbal qulfi» |
| `practice/index.html` | Amaliy mashg‘ulot xonasi (1-qism 5 ta joy + 2-qism 4 ta joy) |
| `practice/typhoon.html` | Ilova · tayfun qismi (Do‘zax darvozasi bilan) |
| `assets/img/` | Muqova va sahna rasmlari joyi (Genspark orqali olinib, WebP ga aylantirib qo‘yiladi) |
| `docs/` | Muqova ko‘rsatmasi, rasm tavsifi, Genspark so‘rovlari (1·2·3) |
| `data/` | Bilimlar indeksi (kg), adabiyot (refs), metama’lumot — asosiy matn `data/`da, tayfun ilovasi `data/typhoon/`da, 2-qism `data/part2/`da |
| `cover_manifest.json` | Muqova holati paneli (ahnboat_lab_cover_status) ulandi |

Formula va kodni bilmasangiz ham o‘qiy olishingiz uchun tuzilgan. Barcha o‘yinlar va raqamlar tushuntirish modeli va o‘quv misollari.

Muallif — Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari
Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions — qahramon sozlamalari va rasmlari muallif ruxsatisiz ishlatilmaydi.

---

<a id="ru"></a>

# Операция Абакус против мухи (①·②)

Счёты-бот, которого высмеяла муха, делает липкую ракету и учится **ковариантной производной**. Команда Абакуса (АбаБот, ассистент Хару, стажёры Сия и Моа) и команда мухи (исследователь-дрозофила, Доктор, X1, X2, X3) гоняются друг за другом, а победа определяется вычислением.

- Основной текст: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) — пять шагов (① ложная тревога радара ② таблица поправок Γ ③ параллельный перенос ④ кривизна ⑤ геодезическая), в каждом шаге игровые опыты, поединки, анонс 2-й части (дрон и карданный замок), указатель знаний и набор материалов
- 2-я часть: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Дрон-преследователь и карданный замок». ① три угла (углы Эйлера) ② карданный замок ③ пространство вращений и геодезическая (slerp) ④ кватернионы и двойное накрытие ⑤ геометрическое управление и поединок погони со сальто.
- Приложение: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — последняя глава · практический полигон. В каждом шаге игра-панель в виртуальной ситуации (диспетчерская радара · фабрика поворотных столов · навигационный компьютер · геодезическая фирма · планирование авиалиний), по 3 миссии
- Приложение: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ru.html) — почему траекторию тайфуна трудно предсказать (пять причин, средние ошибки JMA) + две игры прогноза: Центр прогноза тайфунов на Земле и тайфуны на адской планете (Марс, Юпитер, Сатурн, Нептун), ИИ-прогноз (GraphCast · Pangu-Weather · GenCast · AIFS), контрольный вопрос, указатель знаний и набор материалов

## Язык

Этот сериал доступен в оригинале на корейском и в шести переводных версиях.

- Выбор: в верхнем меню выберите 🌐 Язык или внизу справа баннер 🌐. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы пришли по адресу переводной версии, она открывается сразу.
- Добавьте `?lang=en` в конец адреса, чтобы открыть нужный язык напрямую.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
| Путь | Содержание |
|---|---|
| `index.html` | Основной текст (один файл, рисунки персонажей встроены) |
| `part2/index.html` | 2-я часть «Дрон-преследователь и карданный замок» |
| `practice/index.html` | Практический полигон (5 площадок 1-й части + 4 площадки 2-й части) |
| `practice/typhoon.html` | Приложение · часть о тайфунах (включая Адскую планету) |
| `assets/img/` | Места для обложки и сценических рисунков (после получения из Genspark вставляются в WebP) |
| `docs/` | Описание обложки, спецификация изображений, запросы Genspark (1·2·3) |
| `data/` | Указатель знаний (kg), литература (refs), метаданные — основной текст в `data/`, приложение о тайфунах в `data/typhoon/`, 2-я часть в `data/part2/` |
| `cover_manifest.json` | Подключена панель статуса обложки (ahnboat_lab_cover_status) |

Сделано так, чтобы можно было читать, не зная формул и кода. Все игры и цифры — учебные модели и примеры.

Текст · Ан Сансон (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo
Рисунки персонажей: adminmrobo/fruitfly-lab-expressions — персонажи и рисунки нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Chiến dịch truy đuổi ruồi giấm của AbaBot (①·②)

Bài thuyết minh phòng thí nghiệm về việc AbaBot bị ruồi giấm trêu, chế tạo tên lửa keo và học **đạo hàm hiệp biến**. Phe AbaBot (AbaBot, Trợ lý Haru, Thực tập sinh Sia, Thực tập sinh Moa) và phe ruồi giấm (Nhà nghiên cứu Ruồi giấm, Tiến sĩ, X1, X2, X3) rượt đuổi nhau, và thắng bại được quyết định bằng kết quả tính toán.

- Bài chính: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) — Năm bước (① Radar trục trặc ② Bảng hiệu chỉnh Γ ③ Tịnh tiến song song ④ Độ cong ⑤ Đường trắc địa), mỗi bước có thí nghiệm dạng trò chơi, đối đầu, giới thiệu phần 2 (Drone và khóa Gimbal), chỉ mục tri thức, bộ tài liệu
- Phần 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「Drone truy đuổi và khóa Gimbal」. ① Ba góc (góc Euler) ② Khóa Gimbal ③ Không gian các phép quay và đường trắc địa (slerp) ④ Quaternion và nắp kép ⑤ Điều khiển hình học, cùng đối đầu truy đuổi lộn nhào trên không.
- Phụ lục: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — Chương cuối · Phòng luyện tập thực chiến. Mỗi bước có trò chơi bảng điều khiển hiện trường ảo (phòng radar trạm kiểm soát · xưởng bàn quay · máy tính hàng hải · công ty khảo sát · lập tuyến bay), mỗi nơi 3 nhiệm vụ
- Phụ lục: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.vi.html) — Vì sao khó dự báo đường đi bão (năm nguyên nhân, sai số trung bình Cơ quan Khí tượng Nhật Bản) + hai trò chơi dự báo: Trung tâm dự báo bão Trái Đất, và bão hành tinh độ khó Cổng địa ngục (Hỏa tinh·Mộc tinh·Thổ tinh·Hải vương tinh), AI thời tiết (GraphCast·Pangu-Weather·GenCast·AIFS), câu đố kiểm tra, chỉ mục tri thức, bộ tài liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Bài chính (một tệp, nhân vật nhúng sẵn) |
| `part2/index.html` | Phần 2 「Drone truy đuổi và khóa Gimbal」 |
| `practice/index.html` | Phòng luyện tập thực chiến (5 hiện trường phần 1 + 4 hiện trường phần 2) |
| `practice/typhoon.html` | Phụ lục · Phần bão (có Cổng địa ngục) |
| `assets/img/` | Chỗ cho tranh bìa và tranh cảnh (chèn sau khi nhận từ Genspark dưới dạng WebP) |
| `docs/` | Chỉ dẫn bìa, bản đặc tả hình ảnh, yêu cầu Genspark (1·2·3) |
| `data/` | Chỉ mục tri thức (kg), tài liệu (refs), siêu dữ liệu — bài chính ở `data/`, phụ lục bão ở `data/typhoon/`, phần 2 ở `data/part2/` |
| `cover_manifest.json` | Liên kết bảng trạng thái bìa (ahnboat_lab_cover_status) |

Được làm để đọc được cả khi không biết công thức hay code. Mọi trò chơi và con số đều là mô hình minh họa hoặc ví dụ giáo dục.

Tác giả · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo
Tranh nhân vật: adminmrobo/fruitfly-lab-expressions — Thiết lập và tranh nhân vật không được dùng khi chưa có sự cho phép của chủ sở hữu bản quyền.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# AbaBot's Fruit Fly Chase Operation (① and ②)

A lab commentary in which AbaBot, teased by a fruit fly, learns **covariant differentiation** while building sticky-trap missiles. The AbaBot side (AbaBot, assistant Haru, intern Sia, intern Moa) and the fruit fly side (Fruit Fly Researcher, Doctor, X1, X2, X3) run a chase, and the results are decided by the calculations.

- Main text: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) — five stages (① radar malfunction ② correction table Γ ③ parallel transport ④ curvature ⑤ geodesics), a game-style experiment at each stage, showdowns, a preview of Part 2 (drone gimbal lock), a knowledge index and bundle
- Part 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — "Chase drones and gimbal lock". ① three angles (Euler angles) ② gimbal lock ③ the space of rotations and geodesics (slerp) ④ quaternions and the double cover ⑤ geometric control, and a somersault chase showdown.
- Appendix: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — final chapter · practice room. For each stage, a simulated field dashboard game (control-tower radar room · rotating workbench factory · navigation computer · surveying company · flight route planning), with three missions each
- Appendix: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.en.html) — Why are typhoon tracks hard to predict? (five reasons, JMA average errors) + two forecasting games: the Earth typhoon forecast center and the hell-gate difficulty planetary typhoon (Mars · Jupiter · Saturn · Neptune), AI weather models (GraphCast · Pangu-Weather · GenCast · AIFS), check quiz, knowledge index and bundle

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
| Path | Content |
|---|---|
| `index.html` | Main text (single file, character art embedded) |
| `part2/index.html` | Part 2 "Chase drones and gimbal lock" |
| `practice/index.html` | Practice room (5 field sites from Part 1 + 4 field sites from Part 2) |
| `practice/typhoon.html` | Appendix · typhoon edition (including hell-gate) |
| `assets/img/` | Cover and scene art placeholders (inserted as WebP after receiving from Genspark) |
| `docs/` | Cover brief, image specification, Genspark requests (1·2·3) |
| `data/` | Knowledge index (kg), references (refs), metadata — main text in `data/`, typhoon appendix in `data/typhoon/`, Part 2 in `data/part2/` |
| `cover_manifest.json` | Linked to the cover status board (ahnboat_lab_cover_status) |

Built so that you can read it even without knowing the math or code. All games and numbers are illustrative models and teaching examples.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.
Character art: adminmrobo/fruitfly-lab-expressions — character settings and artwork may not be used without permission from the copyright holder.

---

<a id="en"></a>

# AbaBot's Fruit Fly Chase Operation (① and ②)

A lab commentary in which AbaBot, teased by a fruit fly, learns **covariant differentiation** while building sticky-trap missiles. The AbaBot side (AbaBot, assistant Haru, intern Sia, intern Moa) and the fruit fly side (Fruit Fly Researcher, Doctor, X1, X2, X3) run a chase, and the results are decided by the calculations.

- Main text: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) — five stages (① radar malfunction ② correction table Γ ③ parallel transport ④ curvature ⑤ geodesics), a game-style experiment at each stage, showdowns, a preview of Part 2 (drone gimbal lock), a knowledge index and bundle
- Part 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — "Chase drones and gimbal lock". ① three angles (Euler angles) ② gimbal lock ③ the space of rotations and geodesics (slerp) ④ quaternions and the double cover ⑤ geometric control, and a somersault chase showdown.
- Appendix: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — final chapter · practice room. For each stage, a simulated field dashboard game (control-tower radar room · rotating workbench factory · navigation computer · surveying company · flight route planning), with three missions each
- Appendix: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.en.html) — Why are typhoon tracks hard to predict? (five reasons, JMA average errors) + two forecasting games: the Earth typhoon forecast center and the hell-gate difficulty planetary typhoon (Mars · Jupiter · Saturn · Neptune), AI weather models (GraphCast · Pangu-Weather · GenCast · AIFS), check quiz, knowledge index and bundle

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
| Path | Content |
|---|---|
| `index.html` | Main text (single file, character art embedded) |
| `part2/index.html` | Part 2 "Chase drones and gimbal lock" |
| `practice/index.html` | Practice room (5 field sites from Part 1 + 4 field sites from Part 2) |
| `practice/typhoon.html` | Appendix · typhoon edition (including hell-gate) |
| `assets/img/` | Cover and scene art placeholders (inserted as WebP after receiving from Genspark) |
| `docs/` | Cover brief, image specification, Genspark requests (1·2·3) |
| `data/` | Knowledge index (kg), references (refs), metadata — main text in `data/`, typhoon appendix in `data/typhoon/`, Part 2 in `data/part2/` |
| `cover_manifest.json` | Linked to the cover status board (ahnboat_lab_cover_status) |

Built so that you can read it even without knowing the math or code. All games and numbers are illustrative models and teaching examples.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.
Character art: adminmrobo/fruitfly-lab-expressions — character settings and artwork may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 算盘宝的果蝇追踪大作战（①·②）

被果蝇嘲笑的算盘宝，制作粘性导弹并学习**协变微分**的实验室讲解。算盘宝篇（算盘宝·助手Haru·实习生西娅·实习生茉雅）与果蝇篇（果蝇研究员·博士·X1·X2·X3）展开追逐，胜负由计算结果决定。

- 正文：[index.html](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) — 五个阶段（① 雷达故障 ② 修正表Γ ③ 平行移动 ④ 曲率 ⑤ 测地线），每阶段有游戏式实验、对决、第2篇预告（无人机万向节锁）、知识索引与工具包
- 第2篇：[part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追踪无人机与万向节锁」。① 三个角度（欧拉角）② 万向节锁 ③ 旋转空间与测地线（slerp）④ 四元数与双重覆盖 ⑤ 几何控制，以及空中翻转追逐对决。
- 附录：[practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最后一章 · 实战练习场。每阶段有虚拟现场仪表盘游戏（管制塔雷达室 · 旋转工作台工厂 · 导航计算机 · 测量公司 · 航线规划），每个任务3个
- 附录：[practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.zh.html) — 台风路径为何难以预报（五个原因，日本气象厅平均误差）+ 预报游戏2种：地球台风预报中心、地狱难度行星台风（火星·木星·土星·海王星）、气象人工智能（GraphCast·Pangu-Weather·GenCast·AIFS）、确认测验、知识索引与工具包

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持语言，会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
| 路径 | 内容 |
|---|---|
| `index.html` | 正文（单文件，内嵌角色插画） |
| `part2/index.html` | 第2篇「追踪无人机与万向节锁」 |
| `practice/index.html` | 实战练习场（第1篇5个现场 + 第2篇4个现场） |
| `practice/typhoon.html` | 附录 · 台风篇（含地狱模式） |
| `assets/img/` | 封面与场景插画位置（Genspark生成后转为WebP放入） |
| `docs/` | 封面说明、图像规格书、Genspark请求书（1·2·3） |
| `data/` | 知识索引(kg)、文献(refs)、元数据——正文在`data/`，台风附录在`data/typhoon/`，第2篇在`data/part2/` |
| `cover_manifest.json` | 连接封面状态看板（ahnboat_lab_cover_status） |

即使不懂公式和代码也能读懂。所有游戏与数字都是说明用模型 · 教学用示例。

作者 安相善（https://adminmrobo.github.io/who_am_i/who_am_i.html）· M-Robo 公司 CEO
角色插画：adminmrobo/fruitfly-lab-expressions — 未经版权持有人许可，不得使用角色设定与插画。

---

<a id="ja"></a>

# 算盤ボットのショウジョウバエ追跡大作戦 (①・②)

ショウジョウバエに からかわれた算盤ボットが、粘着ミサイルを作りながら**共変微分**を学ぶ研究室の解説です。算盤ボット編（算盤ボット・助手ハル・インターンのシア・インターンのモア）とショウジョウバエ編（ショウジョウバエ研究員・博士・X1・X2・X3）が追跡戦を繰り広げ、勝敗は計算の結果が決めます。

- 本編: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) — 五つの段階（① レーダーの誤作動 ② 補正表 Γ ③ 平行移動 ④ 曲率 ⑤ 測地線）、段階ごとのゲーム形式の実験、対決、2編の予告（ドローンのジンバルロック）、知識索引・パッケージ
- 2編: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追跡ドローンとジンバルロック」。① 三つの角度（オイラー角） ② ジンバルロック ③ 回転の空間と測地線（slerp） ④ クォータニオンと二重被覆 ⑤ 幾何学的制御、そして宙返り追跡の対決。
- 付録: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最後の章 · 実践演習場。段階ごとに仮想の現場ダッシュボードゲーム（管制塔のレーダー室・回転作業台の工場・航法コンピュータ・測量会社・航空路の企画）、ミッション各3つ
- 付録: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ja.html) — 台風の進路はなぜ当てにくいのか（五つのわけ、気象庁の平均誤差）＋予報ゲーム2種：地球の台風予報センター、ヘルゲート難易度の惑星台風（火星・木星・土星・海王星）、気象AI（GraphCast・Pangu-Weather・GenCast・AIFS）、確認クイズ、知識索引・パッケージ

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
| 経路 | 内容 |
|---|---|
| `index.html` | 本文（単一ファイル、キャラクター画を内蔵） |
| `part2/index.html` | 2編「追跡ドローンとジンバルロック」 |
| `practice/index.html` | 実践演習場（1編の現場5か所＋2編の現場4か所） |
| `practice/typhoon.html` | 付録・台風編（ヘルゲートを含む） |
| `assets/img/` | 表紙・場面画の場所（Gensparkで受け取った後にWebPで入れる） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（1・2・3） |
| `data/` | 知識索引（kg）、文献（refs）、メタデータ — 本文は `data/`、台風付録は `data/typhoon/`、2編は `data/part2/` |
| `cover_manifest.json` | 表紙の進捗ボード（ahnboat_lab_cover_status）と連携 |

数式やコードを知らなくても読めるように作りました。すべてのゲームと数字は説明用のモデル・教育用の例です。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表
キャラクター画：adminmrobo/fruitfly-lab-expressions — キャラクター設定・画像は著作権者の許可なく使用できません。

---

<a id="uz"></a>

# AbaBot Meva pashshasi kuzatuvi (①·②)

Meva pashshasidan masxara qilingan AbaBot yopishqoq raketa yasab, **kovariant differensial**ni o‘rganadigan laboratoriya sharhi. AbaBot tomoni (AbaBot, yordamchi Haru, stajyor Sia, stajyor Moa) va meva pashshasi tomoni (Meva pashshasi tadqiqotchisi, Doktor, X1, X2, X3) ta’qib qiladi, g‘alaba esa hisob-kitob natijasi bilan belgilanadi.

- Asosiy matn: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) — besh bosqich (① radar nosozligi ② tuzatish jadvali Γ ③ parallel ko‘chirish ④ egrilik ⑤ geodezik chiziq), har bosqichda o‘yin tipidagi tajriba, bellashuv, 2-qism anonsi (dron gimbal qulfi), bilimlar indeksi va to‘plam
- 2-qism: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Ta’qib dronlari va gimbal qulfi». ① uch burchak (Eyler burchaklari) ② gimbal qulfi ③ aylanishlar fazosi va geodezik chiziq (slerp) ④ kvaternionlar va ikki qavatli qoplama ⑤ geometrik boshqaruv, hamda havodagi takla bellashuvi.
- Ilova: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — oxirgi bob · amaliy mashg‘ulot xonasi. Har bosqichda virtual dashboard o‘yini (nazorat minorasi radar xonasi · aylanish stoli zavodi · navigatsiya kompyuteri · geodeziya kompaniyasi · avialiniya rejalashtiruvi), har biri 3 ta topshiriq
- Ilova: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.uz.html) — tayfun yo‘nalishi nega qiyin topiladi (besh sabab, Yaponiya meteorologiya agentligi o‘rtacha xatosi) + prognoz o‘yinlari 2 ta: Yer tayfun prognoz markazi, Do‘zax darvozasi qiyinlik darajasidagi sayyora tayfuni (Mars·Yupiter·Saturn·Neptun), sun’iy intellekt ob-havo (GraphCast·Pangu-Weather·GenCast·AIFS), tekshiruv savollari, bilimlar indeksi va to‘plam

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tildagi nusxada ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash qutisi yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzilidan kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nusxasi fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
| Yo‘l | Mazmun |
|---|---|
| `index.html` | Asosiy matn (yagona fayl, qahramon rasmlari ichida) |
| `part2/index.html` | 2-qism «Ta’qib dronlari va gimbal qulfi» |
| `practice/index.html` | Amaliy mashg‘ulot xonasi (1-qism 5 ta joy + 2-qism 4 ta joy) |
| `practice/typhoon.html` | Ilova · tayfun qismi (Do‘zax darvozasi bilan) |
| `assets/img/` | Muqova va sahna rasmlari joyi (Genspark orqali olinib, WebP ga aylantirib qo‘yiladi) |
| `docs/` | Muqova ko‘rsatmasi, rasm tavsifi, Genspark so‘rovlari (1·2·3) |
| `data/` | Bilimlar indeksi (kg), adabiyot (refs), metama’lumot — asosiy matn `data/`da, tayfun ilovasi `data/typhoon/`da, 2-qism `data/part2/`da |
| `cover_manifest.json` | Muqova holati paneli (ahnboat_lab_cover_status) ulandi |

Formula va kodni bilmasangiz ham o‘qiy olishingiz uchun tuzilgan. Barcha o‘yinlar va raqamlar tushuntirish modeli va o‘quv misollari.

Muallif — Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari
Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions — qahramon sozlamalari va rasmlari muallif ruxsatisiz ishlatilmaydi.

---

<a id="ru"></a>

# Операция Абакус против мухи (①·②)

Счёты-бот, которого высмеяла муха, делает липкую ракету и учится **ковариантной производной**. Команда Абакуса (АбаБот, ассистент Хару, стажёры Сия и Моа) и команда мухи (исследователь-дрозофила, Доктор, X1, X2, X3) гоняются друг за другом, а победа определяется вычислением.

- Основной текст: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) — пять шагов (① ложная тревога радара ② таблица поправок Γ ③ параллельный перенос ④ кривизна ⑤ геодезическая), в каждом шаге игровые опыты, поединки, анонс 2-й части (дрон и карданный замок), указатель знаний и набор материалов
- 2-я часть: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Дрон-преследователь и карданный замок». ① три угла (углы Эйлера) ② карданный замок ③ пространство вращений и геодезическая (slerp) ④ кватернионы и двойное накрытие ⑤ геометрическое управление и поединок погони со сальто.
- Приложение: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — последняя глава · практический полигон. В каждом шаге игра-панель в виртуальной ситуации (диспетчерская радара · фабрика поворотных столов · навигационный компьютер · геодезическая фирма · планирование авиалиний), по 3 миссии
- Приложение: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ru.html) — почему траекторию тайфуна трудно предсказать (пять причин, средние ошибки JMA) + две игры прогноза: Центр прогноза тайфунов на Земле и тайфуны на адской планете (Марс, Юпитер, Сатурн, Нептун), ИИ-прогноз (GraphCast · Pangu-Weather · GenCast · AIFS), контрольный вопрос, указатель знаний и набор материалов

## Язык

Этот сериал доступен в оригинале на корейском и в шести переводных версиях.

- Выбор: в верхнем меню выберите 🌐 Язык или внизу справа баннер 🌐. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы пришли по адресу переводной версии, она открывается сразу.
- Добавьте `?lang=en` в конец адреса, чтобы открыть нужный язык напрямую.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
| Путь | Содержание |
|---|---|
| `index.html` | Основной текст (один файл, рисунки персонажей встроены) |
| `part2/index.html` | 2-я часть «Дрон-преследователь и карданный замок» |
| `practice/index.html` | Практический полигон (5 площадок 1-й части + 4 площадки 2-й части) |
| `practice/typhoon.html` | Приложение · часть о тайфунах (включая Адскую планету) |
| `assets/img/` | Места для обложки и сценических рисунков (после получения из Genspark вставляются в WebP) |
| `docs/` | Описание обложки, спецификация изображений, запросы Genspark (1·2·3) |
| `data/` | Указатель знаний (kg), литература (refs), метаданные — основной текст в `data/`, приложение о тайфунах в `data/typhoon/`, 2-я часть в `data/part2/` |
| `cover_manifest.json` | Подключена панель статуса обложки (ahnboat_lab_cover_status) |

Сделано так, чтобы можно было читать, не зная формул и кода. Все игры и цифры — учебные модели и примеры.

Текст · Ан Сансон (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo
Рисунки персонажей: adminmrobo/fruitfly-lab-expressions — персонажи и рисунки нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Chiến dịch truy đuổi ruồi giấm của AbaBot (①·②)

Bài thuyết minh phòng thí nghiệm về việc AbaBot bị ruồi giấm trêu, chế tạo tên lửa keo và học **đạo hàm hiệp biến**. Phe AbaBot (AbaBot, Trợ lý Haru, Thực tập sinh Sia, Thực tập sinh Moa) và phe ruồi giấm (Nhà nghiên cứu Ruồi giấm, Tiến sĩ, X1, X2, X3) rượt đuổi nhau, và thắng bại được quyết định bằng kết quả tính toán.

- Bài chính: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) — Năm bước (① Radar trục trặc ② Bảng hiệu chỉnh Γ ③ Tịnh tiến song song ④ Độ cong ⑤ Đường trắc địa), mỗi bước có thí nghiệm dạng trò chơi, đối đầu, giới thiệu phần 2 (Drone và khóa Gimbal), chỉ mục tri thức, bộ tài liệu
- Phần 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「Drone truy đuổi và khóa Gimbal」. ① Ba góc (góc Euler) ② Khóa Gimbal ③ Không gian các phép quay và đường trắc địa (slerp) ④ Quaternion và nắp kép ⑤ Điều khiển hình học, cùng đối đầu truy đuổi lộn nhào trên không.
- Phụ lục: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — Chương cuối · Phòng luyện tập thực chiến. Mỗi bước có trò chơi bảng điều khiển hiện trường ảo (phòng radar trạm kiểm soát · xưởng bàn quay · máy tính hàng hải · công ty khảo sát · lập tuyến bay), mỗi nơi 3 nhiệm vụ
- Phụ lục: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.vi.html) — Vì sao khó dự báo đường đi bão (năm nguyên nhân, sai số trung bình Cơ quan Khí tượng Nhật Bản) + hai trò chơi dự báo: Trung tâm dự báo bão Trái Đất, và bão hành tinh độ khó Cổng địa ngục (Hỏa tinh·Mộc tinh·Thổ tinh·Hải vương tinh), AI thời tiết (GraphCast·Pangu-Weather·GenCast·AIFS), câu đố kiểm tra, chỉ mục tri thức, bộ tài liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Bài chính (một tệp, nhân vật nhúng sẵn) |
| `part2/index.html` | Phần 2 「Drone truy đuổi và khóa Gimbal」 |
| `practice/index.html` | Phòng luyện tập thực chiến (5 hiện trường phần 1 + 4 hiện trường phần 2) |
| `practice/typhoon.html` | Phụ lục · Phần bão (có Cổng địa ngục) |
| `assets/img/` | Chỗ cho tranh bìa và tranh cảnh (chèn sau khi nhận từ Genspark dưới dạng WebP) |
| `docs/` | Chỉ dẫn bìa, bản đặc tả hình ảnh, yêu cầu Genspark (1·2·3) |
| `data/` | Chỉ mục tri thức (kg), tài liệu (refs), siêu dữ liệu — bài chính ở `data/`, phụ lục bão ở `data/typhoon/`, phần 2 ở `data/part2/` |
| `cover_manifest.json` | Liên kết bảng trạng thái bìa (ahnboat_lab_cover_status) |

Được làm để đọc được cả khi không biết công thức hay code. Mọi trò chơi và con số đều là mô hình minh họa hoặc ví dụ giáo dục.

Tác giả · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo
Tranh nhân vật: adminmrobo/fruitfly-lab-expressions — Thiết lập và tranh nhân vật không được dùng khi chưa có sự cho phép của chủ sở hữu bản quyền.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 算盘宝的果蝇追踪大作战（①·②）

被果蝇嘲笑的算盘宝，制作粘性导弹并学习**协变微分**的实验室讲解。算盘宝篇（算盘宝·助手Haru·实习生西娅·实习生茉雅）与果蝇篇（果蝇研究员·博士·X1·X2·X3）展开追逐，胜负由计算结果决定。

- 正文：[index.html](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) — 五个阶段（① 雷达故障 ② 修正表Γ ③ 平行移动 ④ 曲率 ⑤ 测地线），每阶段有游戏式实验、对决、第2篇预告（无人机万向节锁）、知识索引与工具包
- 第2篇：[part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追踪无人机与万向节锁」。① 三个角度（欧拉角）② 万向节锁 ③ 旋转空间与测地线（slerp）④ 四元数与双重覆盖 ⑤ 几何控制，以及空中翻转追逐对决。
- 附录：[practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最后一章 · 实战练习场。每阶段有虚拟现场仪表盘游戏（管制塔雷达室 · 旋转工作台工厂 · 导航计算机 · 测量公司 · 航线规划），每个任务3个
- 附录：[practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.zh.html) — 台风路径为何难以预报（五个原因，日本气象厅平均误差）+ 预报游戏2种：地球台风预报中心、地狱难度行星台风（火星·木星·土星·海王星）、气象人工智能（GraphCast·Pangu-Weather·GenCast·AIFS）、确认测验、知识索引与工具包

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持语言，会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
| 路径 | 内容 |
|---|---|
| `index.html` | 正文（单文件，内嵌角色插画） |
| `part2/index.html` | 第2篇「追踪无人机与万向节锁」 |
| `practice/index.html` | 实战练习场（第1篇5个现场 + 第2篇4个现场） |
| `practice/typhoon.html` | 附录 · 台风篇（含地狱模式） |
| `assets/img/` | 封面与场景插画位置（Genspark生成后转为WebP放入） |
| `docs/` | 封面说明、图像规格书、Genspark请求书（1·2·3） |
| `data/` | 知识索引(kg)、文献(refs)、元数据——正文在`data/`，台风附录在`data/typhoon/`，第2篇在`data/part2/` |
| `cover_manifest.json` | 连接封面状态看板（ahnboat_lab_cover_status） |

即使不懂公式和代码也能读懂。所有游戏与数字都是说明用模型 · 教学用示例。

作者 安相善（https://adminmrobo.github.io/who_am_i/who_am_i.html）· M-Robo 公司 CEO
角色插画：adminmrobo/fruitfly-lab-expressions — 未经版权持有人许可，不得使用角色设定与插画。

---

<a id="en"></a>

# AbaBot's Fruit Fly Chase Operation (① and ②)

A lab commentary in which AbaBot, teased by a fruit fly, learns **covariant differentiation** while building sticky-trap missiles. The AbaBot side (AbaBot, assistant Haru, intern Sia, intern Moa) and the fruit fly side (Fruit Fly Researcher, Doctor, X1, X2, X3) run a chase, and the results are decided by the calculations.

- Main text: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) — five stages (① radar malfunction ② correction table Γ ③ parallel transport ④ curvature ⑤ geodesics), a game-style experiment at each stage, showdowns, a preview of Part 2 (drone gimbal lock), a knowledge index and bundle
- Part 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — "Chase drones and gimbal lock". ① three angles (Euler angles) ② gimbal lock ③ the space of rotations and geodesics (slerp) ④ quaternions and the double cover ⑤ geometric control, and a somersault chase showdown.
- Appendix: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — final chapter · practice room. For each stage, a simulated field dashboard game (control-tower radar room · rotating workbench factory · navigation computer · surveying company · flight route planning), with three missions each
- Appendix: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.en.html) — Why are typhoon tracks hard to predict? (five reasons, JMA average errors) + two forecasting games: the Earth typhoon forecast center and the hell-gate difficulty planetary typhoon (Mars · Jupiter · Saturn · Neptune), AI weather models (GraphCast · Pangu-Weather · GenCast · AIFS), check quiz, knowledge index and bundle

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
| Path | Content |
|---|---|
| `index.html` | Main text (single file, character art embedded) |
| `part2/index.html` | Part 2 "Chase drones and gimbal lock" |
| `practice/index.html` | Practice room (5 field sites from Part 1 + 4 field sites from Part 2) |
| `practice/typhoon.html` | Appendix · typhoon edition (including hell-gate) |
| `assets/img/` | Cover and scene art placeholders (inserted as WebP after receiving from Genspark) |
| `docs/` | Cover brief, image specification, Genspark requests (1·2·3) |
| `data/` | Knowledge index (kg), references (refs), metadata — main text in `data/`, typhoon appendix in `data/typhoon/`, Part 2 in `data/part2/` |
| `cover_manifest.json` | Linked to the cover status board (ahnboat_lab_cover_status) |

Built so that you can read it even without knowing the math or code. All games and numbers are illustrative models and teaching examples.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.
Character art: adminmrobo/fruitfly-lab-expressions — character settings and artwork may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 算盘宝的果蝇追踪大作战（①·②）

被果蝇嘲笑的算盘宝，制作粘性导弹并学习**协变微分**的实验室讲解。算盘宝篇（算盘宝·助手Haru·实习生西娅·实习生茉雅）与果蝇篇（果蝇研究员·博士·X1·X2·X3）展开追逐，胜负由计算结果决定。

- 正文：[index.html](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) — 五个阶段（① 雷达故障 ② 修正表Γ ③ 平行移动 ④ 曲率 ⑤ 测地线），每阶段有游戏式实验、对决、第2篇预告（无人机万向节锁）、知识索引与工具包
- 第2篇：[part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追踪无人机与万向节锁」。① 三个角度（欧拉角）② 万向节锁 ③ 旋转空间与测地线（slerp）④ 四元数与双重覆盖 ⑤ 几何控制，以及空中翻转追逐对决。
- 附录：[practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最后一章 · 实战练习场。每阶段有虚拟现场仪表盘游戏（管制塔雷达室 · 旋转工作台工厂 · 导航计算机 · 测量公司 · 航线规划），每个任务3个
- 附录：[practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.zh.html) — 台风路径为何难以预报（五个原因，日本气象厅平均误差）+ 预报游戏2种：地球台风预报中心、地狱难度行星台风（火星·木星·土星·海王星）、气象人工智能（GraphCast·Pangu-Weather·GenCast·AIFS）、确认测验、知识索引与工具包

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持语言，会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
| 路径 | 内容 |
|---|---|
| `index.html` | 正文（单文件，内嵌角色插画） |
| `part2/index.html` | 第2篇「追踪无人机与万向节锁」 |
| `practice/index.html` | 实战练习场（第1篇5个现场 + 第2篇4个现场） |
| `practice/typhoon.html` | 附录 · 台风篇（含地狱模式） |
| `assets/img/` | 封面与场景插画位置（Genspark生成后转为WebP放入） |
| `docs/` | 封面说明、图像规格书、Genspark请求书（1·2·3） |
| `data/` | 知识索引(kg)、文献(refs)、元数据——正文在`data/`，台风附录在`data/typhoon/`，第2篇在`data/part2/` |
| `cover_manifest.json` | 连接封面状态看板（ahnboat_lab_cover_status） |

即使不懂公式和代码也能读懂。所有游戏与数字都是说明用模型 · 教学用示例。

作者 安相善（https://adminmrobo.github.io/who_am_i/who_am_i.html）· M-Robo 公司 CEO
角色插画：adminmrobo/fruitfly-lab-expressions — 未经版权持有人许可，不得使用角色设定与插画。

---

<a id="ja"></a>

# 算盤ボットのショウジョウバエ追跡大作戦 (①・②)

ショウジョウバエに からかわれた算盤ボットが、粘着ミサイルを作りながら**共変微分**を学ぶ研究室の解説です。算盤ボット編（算盤ボット・助手ハル・インターンのシア・インターンのモア）とショウジョウバエ編（ショウジョウバエ研究員・博士・X1・X2・X3）が追跡戦を繰り広げ、勝敗は計算の結果が決めます。

- 本編: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) — 五つの段階（① レーダーの誤作動 ② 補正表 Γ ③ 平行移動 ④ 曲率 ⑤ 測地線）、段階ごとのゲーム形式の実験、対決、2編の予告（ドローンのジンバルロック）、知識索引・パッケージ
- 2編: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追跡ドローンとジンバルロック」。① 三つの角度（オイラー角） ② ジンバルロック ③ 回転の空間と測地線（slerp） ④ クォータニオンと二重被覆 ⑤ 幾何学的制御、そして宙返り追跡の対決。
- 付録: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最後の章 · 実践演習場。段階ごとに仮想の現場ダッシュボードゲーム（管制塔のレーダー室・回転作業台の工場・航法コンピュータ・測量会社・航空路の企画）、ミッション各3つ
- 付録: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ja.html) — 台風の進路はなぜ当てにくいのか（五つのわけ、気象庁の平均誤差）＋予報ゲーム2種：地球の台風予報センター、ヘルゲート難易度の惑星台風（火星・木星・土星・海王星）、気象AI（GraphCast・Pangu-Weather・GenCast・AIFS）、確認クイズ、知識索引・パッケージ

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
| 経路 | 内容 |
|---|---|
| `index.html` | 本文（単一ファイル、キャラクター画を内蔵） |
| `part2/index.html` | 2編「追跡ドローンとジンバルロック」 |
| `practice/index.html` | 実践演習場（1編の現場5か所＋2編の現場4か所） |
| `practice/typhoon.html` | 付録・台風編（ヘルゲートを含む） |
| `assets/img/` | 表紙・場面画の場所（Gensparkで受け取った後にWebPで入れる） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（1・2・3） |
| `data/` | 知識索引（kg）、文献（refs）、メタデータ — 本文は `data/`、台風付録は `data/typhoon/`、2編は `data/part2/` |
| `cover_manifest.json` | 表紙の進捗ボード（ahnboat_lab_cover_status）と連携 |

数式やコードを知らなくても読めるように作りました。すべてのゲームと数字は説明用のモデル・教育用の例です。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表
キャラクター画：adminmrobo/fruitfly-lab-expressions — キャラクター設定・画像は著作権者の許可なく使用できません。

---

<a id="uz"></a>

# AbaBot Meva pashshasi kuzatuvi (①·②)

Meva pashshasidan masxara qilingan AbaBot yopishqoq raketa yasab, **kovariant differensial**ni o‘rganadigan laboratoriya sharhi. AbaBot tomoni (AbaBot, yordamchi Haru, stajyor Sia, stajyor Moa) va meva pashshasi tomoni (Meva pashshasi tadqiqotchisi, Doktor, X1, X2, X3) ta’qib qiladi, g‘alaba esa hisob-kitob natijasi bilan belgilanadi.

- Asosiy matn: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) — besh bosqich (① radar nosozligi ② tuzatish jadvali Γ ③ parallel ko‘chirish ④ egrilik ⑤ geodezik chiziq), har bosqichda o‘yin tipidagi tajriba, bellashuv, 2-qism anonsi (dron gimbal qulfi), bilimlar indeksi va to‘plam
- 2-qism: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Ta’qib dronlari va gimbal qulfi». ① uch burchak (Eyler burchaklari) ② gimbal qulfi ③ aylanishlar fazosi va geodezik chiziq (slerp) ④ kvaternionlar va ikki qavatli qoplama ⑤ geometrik boshqaruv, hamda havodagi takla bellashuvi.
- Ilova: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — oxirgi bob · amaliy mashg‘ulot xonasi. Har bosqichda virtual dashboard o‘yini (nazorat minorasi radar xonasi · aylanish stoli zavodi · navigatsiya kompyuteri · geodeziya kompaniyasi · avialiniya rejalashtiruvi), har biri 3 ta topshiriq
- Ilova: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.uz.html) — tayfun yo‘nalishi nega qiyin topiladi (besh sabab, Yaponiya meteorologiya agentligi o‘rtacha xatosi) + prognoz o‘yinlari 2 ta: Yer tayfun prognoz markazi, Do‘zax darvozasi qiyinlik darajasidagi sayyora tayfuni (Mars·Yupiter·Saturn·Neptun), sun’iy intellekt ob-havo (GraphCast·Pangu-Weather·GenCast·AIFS), tekshiruv savollari, bilimlar indeksi va to‘plam

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tildagi nusxada ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash qutisi yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzilidan kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nusxasi fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
| Yo‘l | Mazmun |
|---|---|
| `index.html` | Asosiy matn (yagona fayl, qahramon rasmlari ichida) |
| `part2/index.html` | 2-qism «Ta’qib dronlari va gimbal qulfi» |
| `practice/index.html` | Amaliy mashg‘ulot xonasi (1-qism 5 ta joy + 2-qism 4 ta joy) |
| `practice/typhoon.html` | Ilova · tayfun qismi (Do‘zax darvozasi bilan) |
| `assets/img/` | Muqova va sahna rasmlari joyi (Genspark orqali olinib, WebP ga aylantirib qo‘yiladi) |
| `docs/` | Muqova ko‘rsatmasi, rasm tavsifi, Genspark so‘rovlari (1·2·3) |
| `data/` | Bilimlar indeksi (kg), adabiyot (refs), metama’lumot — asosiy matn `data/`da, tayfun ilovasi `data/typhoon/`da, 2-qism `data/part2/`da |
| `cover_manifest.json` | Muqova holati paneli (ahnboat_lab_cover_status) ulandi |

Formula va kodni bilmasangiz ham o‘qiy olishingiz uchun tuzilgan. Barcha o‘yinlar va raqamlar tushuntirish modeli va o‘quv misollari.

Muallif — Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari
Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions — qahramon sozlamalari va rasmlari muallif ruxsatisiz ishlatilmaydi.

---

<a id="ru"></a>

# Операция Абакус против мухи (①·②)

Счёты-бот, которого высмеяла муха, делает липкую ракету и учится **ковариантной производной**. Команда Абакуса (АбаБот, ассистент Хару, стажёры Сия и Моа) и команда мухи (исследователь-дрозофила, Доктор, X1, X2, X3) гоняются друг за другом, а победа определяется вычислением.

- Основной текст: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) — пять шагов (① ложная тревога радара ② таблица поправок Γ ③ параллельный перенос ④ кривизна ⑤ геодезическая), в каждом шаге игровые опыты, поединки, анонс 2-й части (дрон и карданный замок), указатель знаний и набор материалов
- 2-я часть: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Дрон-преследователь и карданный замок». ① три угла (углы Эйлера) ② карданный замок ③ пространство вращений и геодезическая (slerp) ④ кватернионы и двойное накрытие ⑤ геометрическое управление и поединок погони со сальто.
- Приложение: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — последняя глава · практический полигон. В каждом шаге игра-панель в виртуальной ситуации (диспетчерская радара · фабрика поворотных столов · навигационный компьютер · геодезическая фирма · планирование авиалиний), по 3 миссии
- Приложение: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ru.html) — почему траекторию тайфуна трудно предсказать (пять причин, средние ошибки JMA) + две игры прогноза: Центр прогноза тайфунов на Земле и тайфуны на адской планете (Марс, Юпитер, Сатурн, Нептун), ИИ-прогноз (GraphCast · Pangu-Weather · GenCast · AIFS), контрольный вопрос, указатель знаний и набор материалов

## Язык

Этот сериал доступен в оригинале на корейском и в шести переводных версиях.

- Выбор: в верхнем меню выберите 🌐 Язык или внизу справа баннер 🌐. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы пришли по адресу переводной версии, она открывается сразу.
- Добавьте `?lang=en` в конец адреса, чтобы открыть нужный язык напрямую.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
| Путь | Содержание |
|---|---|
| `index.html` | Основной текст (один файл, рисунки персонажей встроены) |
| `part2/index.html` | 2-я часть «Дрон-преследователь и карданный замок» |
| `practice/index.html` | Практический полигон (5 площадок 1-й части + 4 площадки 2-й части) |
| `practice/typhoon.html` | Приложение · часть о тайфунах (включая Адскую планету) |
| `assets/img/` | Места для обложки и сценических рисунков (после получения из Genspark вставляются в WebP) |
| `docs/` | Описание обложки, спецификация изображений, запросы Genspark (1·2·3) |
| `data/` | Указатель знаний (kg), литература (refs), метаданные — основной текст в `data/`, приложение о тайфунах в `data/typhoon/`, 2-я часть в `data/part2/` |
| `cover_manifest.json` | Подключена панель статуса обложки (ahnboat_lab_cover_status) |

Сделано так, чтобы можно было читать, не зная формул и кода. Все игры и цифры — учебные модели и примеры.

Текст · Ан Сансон (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo
Рисунки персонажей: adminmrobo/fruitfly-lab-expressions — персонажи и рисунки нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Chiến dịch truy đuổi ruồi giấm của AbaBot (①·②)

Bài thuyết minh phòng thí nghiệm về việc AbaBot bị ruồi giấm trêu, chế tạo tên lửa keo và học **đạo hàm hiệp biến**. Phe AbaBot (AbaBot, Trợ lý Haru, Thực tập sinh Sia, Thực tập sinh Moa) và phe ruồi giấm (Nhà nghiên cứu Ruồi giấm, Tiến sĩ, X1, X2, X3) rượt đuổi nhau, và thắng bại được quyết định bằng kết quả tính toán.

- Bài chính: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) — Năm bước (① Radar trục trặc ② Bảng hiệu chỉnh Γ ③ Tịnh tiến song song ④ Độ cong ⑤ Đường trắc địa), mỗi bước có thí nghiệm dạng trò chơi, đối đầu, giới thiệu phần 2 (Drone và khóa Gimbal), chỉ mục tri thức, bộ tài liệu
- Phần 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「Drone truy đuổi và khóa Gimbal」. ① Ba góc (góc Euler) ② Khóa Gimbal ③ Không gian các phép quay và đường trắc địa (slerp) ④ Quaternion và nắp kép ⑤ Điều khiển hình học, cùng đối đầu truy đuổi lộn nhào trên không.
- Phụ lục: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — Chương cuối · Phòng luyện tập thực chiến. Mỗi bước có trò chơi bảng điều khiển hiện trường ảo (phòng radar trạm kiểm soát · xưởng bàn quay · máy tính hàng hải · công ty khảo sát · lập tuyến bay), mỗi nơi 3 nhiệm vụ
- Phụ lục: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.vi.html) — Vì sao khó dự báo đường đi bão (năm nguyên nhân, sai số trung bình Cơ quan Khí tượng Nhật Bản) + hai trò chơi dự báo: Trung tâm dự báo bão Trái Đất, và bão hành tinh độ khó Cổng địa ngục (Hỏa tinh·Mộc tinh·Thổ tinh·Hải vương tinh), AI thời tiết (GraphCast·Pangu-Weather·GenCast·AIFS), câu đố kiểm tra, chỉ mục tri thức, bộ tài liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Bài chính (một tệp, nhân vật nhúng sẵn) |
| `part2/index.html` | Phần 2 「Drone truy đuổi và khóa Gimbal」 |
| `practice/index.html` | Phòng luyện tập thực chiến (5 hiện trường phần 1 + 4 hiện trường phần 2) |
| `practice/typhoon.html` | Phụ lục · Phần bão (có Cổng địa ngục) |
| `assets/img/` | Chỗ cho tranh bìa và tranh cảnh (chèn sau khi nhận từ Genspark dưới dạng WebP) |
| `docs/` | Chỉ dẫn bìa, bản đặc tả hình ảnh, yêu cầu Genspark (1·2·3) |
| `data/` | Chỉ mục tri thức (kg), tài liệu (refs), siêu dữ liệu — bài chính ở `data/`, phụ lục bão ở `data/typhoon/`, phần 2 ở `data/part2/` |
| `cover_manifest.json` | Liên kết bảng trạng thái bìa (ahnboat_lab_cover_status) |

Được làm để đọc được cả khi không biết công thức hay code. Mọi trò chơi và con số đều là mô hình minh họa hoặc ví dụ giáo dục.

Tác giả · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo
Tranh nhân vật: adminmrobo/fruitfly-lab-expressions — Thiết lập và tranh nhân vật không được dùng khi chưa có sự cho phép của chủ sở hữu bản quyền.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 算盤ボットのショウジョウバエ追跡大作戦 (①・②)

ショウジョウバエに からかわれた算盤ボットが、粘着ミサイルを作りながら**共変微分**を学ぶ研究室の解説です。算盤ボット編（算盤ボット・助手ハル・インターンのシア・インターンのモア）とショウジョウバエ編（ショウジョウバエ研究員・博士・X1・X2・X3）が追跡戦を繰り広げ、勝敗は計算の結果が決めます。

- 本編: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) — 五つの段階（① レーダーの誤作動 ② 補正表 Γ ③ 平行移動 ④ 曲率 ⑤ 測地線）、段階ごとのゲーム形式の実験、対決、2編の予告（ドローンのジンバルロック）、知識索引・パッケージ
- 2編: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追跡ドローンとジンバルロック」。① 三つの角度（オイラー角） ② ジンバルロック ③ 回転の空間と測地線（slerp） ④ クォータニオンと二重被覆 ⑤ 幾何学的制御、そして宙返り追跡の対決。
- 付録: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最後の章 · 実践演習場。段階ごとに仮想の現場ダッシュボードゲーム（管制塔のレーダー室・回転作業台の工場・航法コンピュータ・測量会社・航空路の企画）、ミッション各3つ
- 付録: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ja.html) — 台風の進路はなぜ当てにくいのか（五つのわけ、気象庁の平均誤差）＋予報ゲーム2種：地球の台風予報センター、ヘルゲート難易度の惑星台風（火星・木星・土星・海王星）、気象AI（GraphCast・Pangu-Weather・GenCast・AIFS）、確認クイズ、知識索引・パッケージ

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
| 経路 | 内容 |
|---|---|
| `index.html` | 本文（単一ファイル、キャラクター画を内蔵） |
| `part2/index.html` | 2編「追跡ドローンとジンバルロック」 |
| `practice/index.html` | 実践演習場（1編の現場5か所＋2編の現場4か所） |
| `practice/typhoon.html` | 付録・台風編（ヘルゲートを含む） |
| `assets/img/` | 表紙・場面画の場所（Gensparkで受け取った後にWebPで入れる） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（1・2・3） |
| `data/` | 知識索引（kg）、文献（refs）、メタデータ — 本文は `data/`、台風付録は `data/typhoon/`、2編は `data/part2/` |
| `cover_manifest.json` | 表紙の進捗ボード（ahnboat_lab_cover_status）と連携 |

数式やコードを知らなくても読めるように作りました。すべてのゲームと数字は説明用のモデル・教育用の例です。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表
キャラクター画：adminmrobo/fruitfly-lab-expressions — キャラクター設定・画像は著作権者の許可なく使用できません。

---

<a id="en"></a>

# AbaBot's Fruit Fly Chase Operation (① and ②)

A lab commentary in which AbaBot, teased by a fruit fly, learns **covariant differentiation** while building sticky-trap missiles. The AbaBot side (AbaBot, assistant Haru, intern Sia, intern Moa) and the fruit fly side (Fruit Fly Researcher, Doctor, X1, X2, X3) run a chase, and the results are decided by the calculations.

- Main text: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) — five stages (① radar malfunction ② correction table Γ ③ parallel transport ④ curvature ⑤ geodesics), a game-style experiment at each stage, showdowns, a preview of Part 2 (drone gimbal lock), a knowledge index and bundle
- Part 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — "Chase drones and gimbal lock". ① three angles (Euler angles) ② gimbal lock ③ the space of rotations and geodesics (slerp) ④ quaternions and the double cover ⑤ geometric control, and a somersault chase showdown.
- Appendix: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — final chapter · practice room. For each stage, a simulated field dashboard game (control-tower radar room · rotating workbench factory · navigation computer · surveying company · flight route planning), with three missions each
- Appendix: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.en.html) — Why are typhoon tracks hard to predict? (five reasons, JMA average errors) + two forecasting games: the Earth typhoon forecast center and the hell-gate difficulty planetary typhoon (Mars · Jupiter · Saturn · Neptune), AI weather models (GraphCast · Pangu-Weather · GenCast · AIFS), check quiz, knowledge index and bundle

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
| Path | Content |
|---|---|
| `index.html` | Main text (single file, character art embedded) |
| `part2/index.html` | Part 2 "Chase drones and gimbal lock" |
| `practice/index.html` | Practice room (5 field sites from Part 1 + 4 field sites from Part 2) |
| `practice/typhoon.html` | Appendix · typhoon edition (including hell-gate) |
| `assets/img/` | Cover and scene art placeholders (inserted as WebP after receiving from Genspark) |
| `docs/` | Cover brief, image specification, Genspark requests (1·2·3) |
| `data/` | Knowledge index (kg), references (refs), metadata — main text in `data/`, typhoon appendix in `data/typhoon/`, Part 2 in `data/part2/` |
| `cover_manifest.json` | Linked to the cover status board (ahnboat_lab_cover_status) |

Built so that you can read it even without knowing the math or code. All games and numbers are illustrative models and teaching examples.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.
Character art: adminmrobo/fruitfly-lab-expressions — character settings and artwork may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 算盘宝的果蝇追踪大作战（①·②）

被果蝇嘲笑的算盘宝，制作粘性导弹并学习**协变微分**的实验室讲解。算盘宝篇（算盘宝·助手Haru·实习生西娅·实习生茉雅）与果蝇篇（果蝇研究员·博士·X1·X2·X3）展开追逐，胜负由计算结果决定。

- 正文：[index.html](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) — 五个阶段（① 雷达故障 ② 修正表Γ ③ 平行移动 ④ 曲率 ⑤ 测地线），每阶段有游戏式实验、对决、第2篇预告（无人机万向节锁）、知识索引与工具包
- 第2篇：[part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追踪无人机与万向节锁」。① 三个角度（欧拉角）② 万向节锁 ③ 旋转空间与测地线（slerp）④ 四元数与双重覆盖 ⑤ 几何控制，以及空中翻转追逐对决。
- 附录：[practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最后一章 · 实战练习场。每阶段有虚拟现场仪表盘游戏（管制塔雷达室 · 旋转工作台工厂 · 导航计算机 · 测量公司 · 航线规划），每个任务3个
- 附录：[practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.zh.html) — 台风路径为何难以预报（五个原因，日本气象厅平均误差）+ 预报游戏2种：地球台风预报中心、地狱难度行星台风（火星·木星·土星·海王星）、气象人工智能（GraphCast·Pangu-Weather·GenCast·AIFS）、确认测验、知识索引与工具包

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持语言，会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
| 路径 | 内容 |
|---|---|
| `index.html` | 正文（单文件，内嵌角色插画） |
| `part2/index.html` | 第2篇「追踪无人机与万向节锁」 |
| `practice/index.html` | 实战练习场（第1篇5个现场 + 第2篇4个现场） |
| `practice/typhoon.html` | 附录 · 台风篇（含地狱模式） |
| `assets/img/` | 封面与场景插画位置（Genspark生成后转为WebP放入） |
| `docs/` | 封面说明、图像规格书、Genspark请求书（1·2·3） |
| `data/` | 知识索引(kg)、文献(refs)、元数据——正文在`data/`，台风附录在`data/typhoon/`，第2篇在`data/part2/` |
| `cover_manifest.json` | 连接封面状态看板（ahnboat_lab_cover_status） |

即使不懂公式和代码也能读懂。所有游戏与数字都是说明用模型 · 教学用示例。

作者 安相善（https://adminmrobo.github.io/who_am_i/who_am_i.html）· M-Robo 公司 CEO
角色插画：adminmrobo/fruitfly-lab-expressions — 未经版权持有人许可，不得使用角色设定与插画。

---

<a id="ja"></a>

# 算盤ボットのショウジョウバエ追跡大作戦 (①・②)

ショウジョウバエに からかわれた算盤ボットが、粘着ミサイルを作りながら**共変微分**を学ぶ研究室の解説です。算盤ボット編（算盤ボット・助手ハル・インターンのシア・インターンのモア）とショウジョウバエ編（ショウジョウバエ研究員・博士・X1・X2・X3）が追跡戦を繰り広げ、勝敗は計算の結果が決めます。

- 本編: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) — 五つの段階（① レーダーの誤作動 ② 補正表 Γ ③ 平行移動 ④ 曲率 ⑤ 測地線）、段階ごとのゲーム形式の実験、対決、2編の予告（ドローンのジンバルロック）、知識索引・パッケージ
- 2編: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追跡ドローンとジンバルロック」。① 三つの角度（オイラー角） ② ジンバルロック ③ 回転の空間と測地線（slerp） ④ クォータニオンと二重被覆 ⑤ 幾何学的制御、そして宙返り追跡の対決。
- 付録: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最後の章 · 実践演習場。段階ごとに仮想の現場ダッシュボードゲーム（管制塔のレーダー室・回転作業台の工場・航法コンピュータ・測量会社・航空路の企画）、ミッション各3つ
- 付録: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ja.html) — 台風の進路はなぜ当てにくいのか（五つのわけ、気象庁の平均誤差）＋予報ゲーム2種：地球の台風予報センター、ヘルゲート難易度の惑星台風（火星・木星・土星・海王星）、気象AI（GraphCast・Pangu-Weather・GenCast・AIFS）、確認クイズ、知識索引・パッケージ

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
| 経路 | 内容 |
|---|---|
| `index.html` | 本文（単一ファイル、キャラクター画を内蔵） |
| `part2/index.html` | 2編「追跡ドローンとジンバルロック」 |
| `practice/index.html` | 実践演習場（1編の現場5か所＋2編の現場4か所） |
| `practice/typhoon.html` | 付録・台風編（ヘルゲートを含む） |
| `assets/img/` | 表紙・場面画の場所（Gensparkで受け取った後にWebPで入れる） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（1・2・3） |
| `data/` | 知識索引（kg）、文献（refs）、メタデータ — 本文は `data/`、台風付録は `data/typhoon/`、2編は `data/part2/` |
| `cover_manifest.json` | 表紙の進捗ボード（ahnboat_lab_cover_status）と連携 |

数式やコードを知らなくても読めるように作りました。すべてのゲームと数字は説明用のモデル・教育用の例です。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表
キャラクター画：adminmrobo/fruitfly-lab-expressions — キャラクター設定・画像は著作権者の許可なく使用できません。

---

<a id="uz"></a>

# AbaBot Meva pashshasi kuzatuvi (①·②)

Meva pashshasidan masxara qilingan AbaBot yopishqoq raketa yasab, **kovariant differensial**ni o‘rganadigan laboratoriya sharhi. AbaBot tomoni (AbaBot, yordamchi Haru, stajyor Sia, stajyor Moa) va meva pashshasi tomoni (Meva pashshasi tadqiqotchisi, Doktor, X1, X2, X3) ta’qib qiladi, g‘alaba esa hisob-kitob natijasi bilan belgilanadi.

- Asosiy matn: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) — besh bosqich (① radar nosozligi ② tuzatish jadvali Γ ③ parallel ko‘chirish ④ egrilik ⑤ geodezik chiziq), har bosqichda o‘yin tipidagi tajriba, bellashuv, 2-qism anonsi (dron gimbal qulfi), bilimlar indeksi va to‘plam
- 2-qism: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Ta’qib dronlari va gimbal qulfi». ① uch burchak (Eyler burchaklari) ② gimbal qulfi ③ aylanishlar fazosi va geodezik chiziq (slerp) ④ kvaternionlar va ikki qavatli qoplama ⑤ geometrik boshqaruv, hamda havodagi takla bellashuvi.
- Ilova: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — oxirgi bob · amaliy mashg‘ulot xonasi. Har bosqichda virtual dashboard o‘yini (nazorat minorasi radar xonasi · aylanish stoli zavodi · navigatsiya kompyuteri · geodeziya kompaniyasi · avialiniya rejalashtiruvi), har biri 3 ta topshiriq
- Ilova: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.uz.html) — tayfun yo‘nalishi nega qiyin topiladi (besh sabab, Yaponiya meteorologiya agentligi o‘rtacha xatosi) + prognoz o‘yinlari 2 ta: Yer tayfun prognoz markazi, Do‘zax darvozasi qiyinlik darajasidagi sayyora tayfuni (Mars·Yupiter·Saturn·Neptun), sun’iy intellekt ob-havo (GraphCast·Pangu-Weather·GenCast·AIFS), tekshiruv savollari, bilimlar indeksi va to‘plam

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tildagi nusxada ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash qutisi yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzilidan kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nusxasi fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
| Yo‘l | Mazmun |
|---|---|
| `index.html` | Asosiy matn (yagona fayl, qahramon rasmlari ichida) |
| `part2/index.html` | 2-qism «Ta’qib dronlari va gimbal qulfi» |
| `practice/index.html` | Amaliy mashg‘ulot xonasi (1-qism 5 ta joy + 2-qism 4 ta joy) |
| `practice/typhoon.html` | Ilova · tayfun qismi (Do‘zax darvozasi bilan) |
| `assets/img/` | Muqova va sahna rasmlari joyi (Genspark orqali olinib, WebP ga aylantirib qo‘yiladi) |
| `docs/` | Muqova ko‘rsatmasi, rasm tavsifi, Genspark so‘rovlari (1·2·3) |
| `data/` | Bilimlar indeksi (kg), adabiyot (refs), metama’lumot — asosiy matn `data/`da, tayfun ilovasi `data/typhoon/`da, 2-qism `data/part2/`da |
| `cover_manifest.json` | Muqova holati paneli (ahnboat_lab_cover_status) ulandi |

Formula va kodni bilmasangiz ham o‘qiy olishingiz uchun tuzilgan. Barcha o‘yinlar va raqamlar tushuntirish modeli va o‘quv misollari.

Muallif — Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari
Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions — qahramon sozlamalari va rasmlari muallif ruxsatisiz ishlatilmaydi.

---

<a id="ru"></a>

# Операция Абакус против мухи (①·②)

Счёты-бот, которого высмеяла муха, делает липкую ракету и учится **ковариантной производной**. Команда Абакуса (АбаБот, ассистент Хару, стажёры Сия и Моа) и команда мухи (исследователь-дрозофила, Доктор, X1, X2, X3) гоняются друг за другом, а победа определяется вычислением.

- Основной текст: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) — пять шагов (① ложная тревога радара ② таблица поправок Γ ③ параллельный перенос ④ кривизна ⑤ геодезическая), в каждом шаге игровые опыты, поединки, анонс 2-й части (дрон и карданный замок), указатель знаний и набор материалов
- 2-я часть: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Дрон-преследователь и карданный замок». ① три угла (углы Эйлера) ② карданный замок ③ пространство вращений и геодезическая (slerp) ④ кватернионы и двойное накрытие ⑤ геометрическое управление и поединок погони со сальто.
- Приложение: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — последняя глава · практический полигон. В каждом шаге игра-панель в виртуальной ситуации (диспетчерская радара · фабрика поворотных столов · навигационный компьютер · геодезическая фирма · планирование авиалиний), по 3 миссии
- Приложение: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ru.html) — почему траекторию тайфуна трудно предсказать (пять причин, средние ошибки JMA) + две игры прогноза: Центр прогноза тайфунов на Земле и тайфуны на адской планете (Марс, Юпитер, Сатурн, Нептун), ИИ-прогноз (GraphCast · Pangu-Weather · GenCast · AIFS), контрольный вопрос, указатель знаний и набор материалов

## Язык

Этот сериал доступен в оригинале на корейском и в шести переводных версиях.

- Выбор: в верхнем меню выберите 🌐 Язык или внизу справа баннер 🌐. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы пришли по адресу переводной версии, она открывается сразу.
- Добавьте `?lang=en` в конец адреса, чтобы открыть нужный язык напрямую.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
| Путь | Содержание |
|---|---|
| `index.html` | Основной текст (один файл, рисунки персонажей встроены) |
| `part2/index.html` | 2-я часть «Дрон-преследователь и карданный замок» |
| `practice/index.html` | Практический полигон (5 площадок 1-й части + 4 площадки 2-й части) |
| `practice/typhoon.html` | Приложение · часть о тайфунах (включая Адскую планету) |
| `assets/img/` | Места для обложки и сценических рисунков (после получения из Genspark вставляются в WebP) |
| `docs/` | Описание обложки, спецификация изображений, запросы Genspark (1·2·3) |
| `data/` | Указатель знаний (kg), литература (refs), метаданные — основной текст в `data/`, приложение о тайфунах в `data/typhoon/`, 2-я часть в `data/part2/` |
| `cover_manifest.json` | Подключена панель статуса обложки (ahnboat_lab_cover_status) |

Сделано так, чтобы можно было читать, не зная формул и кода. Все игры и цифры — учебные модели и примеры.

Текст · Ан Сансон (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo
Рисунки персонажей: adminmrobo/fruitfly-lab-expressions — персонажи и рисунки нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Chiến dịch truy đuổi ruồi giấm của AbaBot (①·②)

Bài thuyết minh phòng thí nghiệm về việc AbaBot bị ruồi giấm trêu, chế tạo tên lửa keo và học **đạo hàm hiệp biến**. Phe AbaBot (AbaBot, Trợ lý Haru, Thực tập sinh Sia, Thực tập sinh Moa) và phe ruồi giấm (Nhà nghiên cứu Ruồi giấm, Tiến sĩ, X1, X2, X3) rượt đuổi nhau, và thắng bại được quyết định bằng kết quả tính toán.

- Bài chính: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) — Năm bước (① Radar trục trặc ② Bảng hiệu chỉnh Γ ③ Tịnh tiến song song ④ Độ cong ⑤ Đường trắc địa), mỗi bước có thí nghiệm dạng trò chơi, đối đầu, giới thiệu phần 2 (Drone và khóa Gimbal), chỉ mục tri thức, bộ tài liệu
- Phần 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「Drone truy đuổi và khóa Gimbal」. ① Ba góc (góc Euler) ② Khóa Gimbal ③ Không gian các phép quay và đường trắc địa (slerp) ④ Quaternion và nắp kép ⑤ Điều khiển hình học, cùng đối đầu truy đuổi lộn nhào trên không.
- Phụ lục: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — Chương cuối · Phòng luyện tập thực chiến. Mỗi bước có trò chơi bảng điều khiển hiện trường ảo (phòng radar trạm kiểm soát · xưởng bàn quay · máy tính hàng hải · công ty khảo sát · lập tuyến bay), mỗi nơi 3 nhiệm vụ
- Phụ lục: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.vi.html) — Vì sao khó dự báo đường đi bão (năm nguyên nhân, sai số trung bình Cơ quan Khí tượng Nhật Bản) + hai trò chơi dự báo: Trung tâm dự báo bão Trái Đất, và bão hành tinh độ khó Cổng địa ngục (Hỏa tinh·Mộc tinh·Thổ tinh·Hải vương tinh), AI thời tiết (GraphCast·Pangu-Weather·GenCast·AIFS), câu đố kiểm tra, chỉ mục tri thức, bộ tài liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Bài chính (một tệp, nhân vật nhúng sẵn) |
| `part2/index.html` | Phần 2 「Drone truy đuổi và khóa Gimbal」 |
| `practice/index.html` | Phòng luyện tập thực chiến (5 hiện trường phần 1 + 4 hiện trường phần 2) |
| `practice/typhoon.html` | Phụ lục · Phần bão (có Cổng địa ngục) |
| `assets/img/` | Chỗ cho tranh bìa và tranh cảnh (chèn sau khi nhận từ Genspark dưới dạng WebP) |
| `docs/` | Chỉ dẫn bìa, bản đặc tả hình ảnh, yêu cầu Genspark (1·2·3) |
| `data/` | Chỉ mục tri thức (kg), tài liệu (refs), siêu dữ liệu — bài chính ở `data/`, phụ lục bão ở `data/typhoon/`, phần 2 ở `data/part2/` |
| `cover_manifest.json` | Liên kết bảng trạng thái bìa (ahnboat_lab_cover_status) |

Được làm để đọc được cả khi không biết công thức hay code. Mọi trò chơi và con số đều là mô hình minh họa hoặc ví dụ giáo dục.

Tác giả · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo
Tranh nhân vật: adminmrobo/fruitfly-lab-expressions — Thiết lập và tranh nhân vật không được dùng khi chưa có sự cho phép của chủ sở hữu bản quyền.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# AbaBot Meva pashshasi kuzatuvi (①·②)

Meva pashshasidan masxara qilingan AbaBot yopishqoq raketa yasab, **kovariant differensial**ni o‘rganadigan laboratoriya sharhi. AbaBot tomoni (AbaBot, yordamchi Haru, stajyor Sia, stajyor Moa) va meva pashshasi tomoni (Meva pashshasi tadqiqotchisi, Doktor, X1, X2, X3) ta’qib qiladi, g‘alaba esa hisob-kitob natijasi bilan belgilanadi.

- Asosiy matn: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) — besh bosqich (① radar nosozligi ② tuzatish jadvali Γ ③ parallel ko‘chirish ④ egrilik ⑤ geodezik chiziq), har bosqichda o‘yin tipidagi tajriba, bellashuv, 2-qism anonsi (dron gimbal qulfi), bilimlar indeksi va to‘plam
- 2-qism: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Ta’qib dronlari va gimbal qulfi». ① uch burchak (Eyler burchaklari) ② gimbal qulfi ③ aylanishlar fazosi va geodezik chiziq (slerp) ④ kvaternionlar va ikki qavatli qoplama ⑤ geometrik boshqaruv, hamda havodagi takla bellashuvi.
- Ilova: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — oxirgi bob · amaliy mashg‘ulot xonasi. Har bosqichda virtual dashboard o‘yini (nazorat minorasi radar xonasi · aylanish stoli zavodi · navigatsiya kompyuteri · geodeziya kompaniyasi · avialiniya rejalashtiruvi), har biri 3 ta topshiriq
- Ilova: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.uz.html) — tayfun yo‘nalishi nega qiyin topiladi (besh sabab, Yaponiya meteorologiya agentligi o‘rtacha xatosi) + prognoz o‘yinlari 2 ta: Yer tayfun prognoz markazi, Do‘zax darvozasi qiyinlik darajasidagi sayyora tayfuni (Mars·Yupiter·Saturn·Neptun), sun’iy intellekt ob-havo (GraphCast·Pangu-Weather·GenCast·AIFS), tekshiruv savollari, bilimlar indeksi va to‘plam

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tildagi nusxada ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash qutisi yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzilidan kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nusxasi fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
| Yo‘l | Mazmun |
|---|---|
| `index.html` | Asosiy matn (yagona fayl, qahramon rasmlari ichida) |
| `part2/index.html` | 2-qism «Ta’qib dronlari va gimbal qulfi» |
| `practice/index.html` | Amaliy mashg‘ulot xonasi (1-qism 5 ta joy + 2-qism 4 ta joy) |
| `practice/typhoon.html` | Ilova · tayfun qismi (Do‘zax darvozasi bilan) |
| `assets/img/` | Muqova va sahna rasmlari joyi (Genspark orqali olinib, WebP ga aylantirib qo‘yiladi) |
| `docs/` | Muqova ko‘rsatmasi, rasm tavsifi, Genspark so‘rovlari (1·2·3) |
| `data/` | Bilimlar indeksi (kg), adabiyot (refs), metama’lumot — asosiy matn `data/`da, tayfun ilovasi `data/typhoon/`da, 2-qism `data/part2/`da |
| `cover_manifest.json` | Muqova holati paneli (ahnboat_lab_cover_status) ulandi |

Formula va kodni bilmasangiz ham o‘qiy olishingiz uchun tuzilgan. Barcha o‘yinlar va raqamlar tushuntirish modeli va o‘quv misollari.

Muallif — Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari
Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions — qahramon sozlamalari va rasmlari muallif ruxsatisiz ishlatilmaydi.

---

<a id="en"></a>

# AbaBot's Fruit Fly Chase Operation (① and ②)

A lab commentary in which AbaBot, teased by a fruit fly, learns **covariant differentiation** while building sticky-trap missiles. The AbaBot side (AbaBot, assistant Haru, intern Sia, intern Moa) and the fruit fly side (Fruit Fly Researcher, Doctor, X1, X2, X3) run a chase, and the results are decided by the calculations.

- Main text: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) — five stages (① radar malfunction ② correction table Γ ③ parallel transport ④ curvature ⑤ geodesics), a game-style experiment at each stage, showdowns, a preview of Part 2 (drone gimbal lock), a knowledge index and bundle
- Part 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — "Chase drones and gimbal lock". ① three angles (Euler angles) ② gimbal lock ③ the space of rotations and geodesics (slerp) ④ quaternions and the double cover ⑤ geometric control, and a somersault chase showdown.
- Appendix: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — final chapter · practice room. For each stage, a simulated field dashboard game (control-tower radar room · rotating workbench factory · navigation computer · surveying company · flight route planning), with three missions each
- Appendix: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.en.html) — Why are typhoon tracks hard to predict? (five reasons, JMA average errors) + two forecasting games: the Earth typhoon forecast center and the hell-gate difficulty planetary typhoon (Mars · Jupiter · Saturn · Neptune), AI weather models (GraphCast · Pangu-Weather · GenCast · AIFS), check quiz, knowledge index and bundle

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
| Path | Content |
|---|---|
| `index.html` | Main text (single file, character art embedded) |
| `part2/index.html` | Part 2 "Chase drones and gimbal lock" |
| `practice/index.html` | Practice room (5 field sites from Part 1 + 4 field sites from Part 2) |
| `practice/typhoon.html` | Appendix · typhoon edition (including hell-gate) |
| `assets/img/` | Cover and scene art placeholders (inserted as WebP after receiving from Genspark) |
| `docs/` | Cover brief, image specification, Genspark requests (1·2·3) |
| `data/` | Knowledge index (kg), references (refs), metadata — main text in `data/`, typhoon appendix in `data/typhoon/`, Part 2 in `data/part2/` |
| `cover_manifest.json` | Linked to the cover status board (ahnboat_lab_cover_status) |

Built so that you can read it even without knowing the math or code. All games and numbers are illustrative models and teaching examples.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.
Character art: adminmrobo/fruitfly-lab-expressions — character settings and artwork may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 算盘宝的果蝇追踪大作战（①·②）

被果蝇嘲笑的算盘宝，制作粘性导弹并学习**协变微分**的实验室讲解。算盘宝篇（算盘宝·助手Haru·实习生西娅·实习生茉雅）与果蝇篇（果蝇研究员·博士·X1·X2·X3）展开追逐，胜负由计算结果决定。

- 正文：[index.html](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) — 五个阶段（① 雷达故障 ② 修正表Γ ③ 平行移动 ④ 曲率 ⑤ 测地线），每阶段有游戏式实验、对决、第2篇预告（无人机万向节锁）、知识索引与工具包
- 第2篇：[part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追踪无人机与万向节锁」。① 三个角度（欧拉角）② 万向节锁 ③ 旋转空间与测地线（slerp）④ 四元数与双重覆盖 ⑤ 几何控制，以及空中翻转追逐对决。
- 附录：[practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最后一章 · 实战练习场。每阶段有虚拟现场仪表盘游戏（管制塔雷达室 · 旋转工作台工厂 · 导航计算机 · 测量公司 · 航线规划），每个任务3个
- 附录：[practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.zh.html) — 台风路径为何难以预报（五个原因，日本气象厅平均误差）+ 预报游戏2种：地球台风预报中心、地狱难度行星台风（火星·木星·土星·海王星）、气象人工智能（GraphCast·Pangu-Weather·GenCast·AIFS）、确认测验、知识索引与工具包

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持语言，会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
| 路径 | 内容 |
|---|---|
| `index.html` | 正文（单文件，内嵌角色插画） |
| `part2/index.html` | 第2篇「追踪无人机与万向节锁」 |
| `practice/index.html` | 实战练习场（第1篇5个现场 + 第2篇4个现场） |
| `practice/typhoon.html` | 附录 · 台风篇（含地狱模式） |
| `assets/img/` | 封面与场景插画位置（Genspark生成后转为WebP放入） |
| `docs/` | 封面说明、图像规格书、Genspark请求书（1·2·3） |
| `data/` | 知识索引(kg)、文献(refs)、元数据——正文在`data/`，台风附录在`data/typhoon/`，第2篇在`data/part2/` |
| `cover_manifest.json` | 连接封面状态看板（ahnboat_lab_cover_status） |

即使不懂公式和代码也能读懂。所有游戏与数字都是说明用模型 · 教学用示例。

作者 安相善（https://adminmrobo.github.io/who_am_i/who_am_i.html）· M-Robo 公司 CEO
角色插画：adminmrobo/fruitfly-lab-expressions — 未经版权持有人许可，不得使用角色设定与插画。

---

<a id="ja"></a>

# 算盤ボットのショウジョウバエ追跡大作戦 (①・②)

ショウジョウバエに からかわれた算盤ボットが、粘着ミサイルを作りながら**共変微分**を学ぶ研究室の解説です。算盤ボット編（算盤ボット・助手ハル・インターンのシア・インターンのモア）とショウジョウバエ編（ショウジョウバエ研究員・博士・X1・X2・X3）が追跡戦を繰り広げ、勝敗は計算の結果が決めます。

- 本編: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) — 五つの段階（① レーダーの誤作動 ② 補正表 Γ ③ 平行移動 ④ 曲率 ⑤ 測地線）、段階ごとのゲーム形式の実験、対決、2編の予告（ドローンのジンバルロック）、知識索引・パッケージ
- 2編: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追跡ドローンとジンバルロック」。① 三つの角度（オイラー角） ② ジンバルロック ③ 回転の空間と測地線（slerp） ④ クォータニオンと二重被覆 ⑤ 幾何学的制御、そして宙返り追跡の対決。
- 付録: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最後の章 · 実践演習場。段階ごとに仮想の現場ダッシュボードゲーム（管制塔のレーダー室・回転作業台の工場・航法コンピュータ・測量会社・航空路の企画）、ミッション各3つ
- 付録: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ja.html) — 台風の進路はなぜ当てにくいのか（五つのわけ、気象庁の平均誤差）＋予報ゲーム2種：地球の台風予報センター、ヘルゲート難易度の惑星台風（火星・木星・土星・海王星）、気象AI（GraphCast・Pangu-Weather・GenCast・AIFS）、確認クイズ、知識索引・パッケージ

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
| 経路 | 内容 |
|---|---|
| `index.html` | 本文（単一ファイル、キャラクター画を内蔵） |
| `part2/index.html` | 2編「追跡ドローンとジンバルロック」 |
| `practice/index.html` | 実践演習場（1編の現場5か所＋2編の現場4か所） |
| `practice/typhoon.html` | 付録・台風編（ヘルゲートを含む） |
| `assets/img/` | 表紙・場面画の場所（Gensparkで受け取った後にWebPで入れる） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（1・2・3） |
| `data/` | 知識索引（kg）、文献（refs）、メタデータ — 本文は `data/`、台風付録は `data/typhoon/`、2編は `data/part2/` |
| `cover_manifest.json` | 表紙の進捗ボード（ahnboat_lab_cover_status）と連携 |

数式やコードを知らなくても読めるように作りました。すべてのゲームと数字は説明用のモデル・教育用の例です。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表
キャラクター画：adminmrobo/fruitfly-lab-expressions — キャラクター設定・画像は著作権者の許可なく使用できません。

---

<a id="uz"></a>

# AbaBot Meva pashshasi kuzatuvi (①·②)

Meva pashshasidan masxara qilingan AbaBot yopishqoq raketa yasab, **kovariant differensial**ni o‘rganadigan laboratoriya sharhi. AbaBot tomoni (AbaBot, yordamchi Haru, stajyor Sia, stajyor Moa) va meva pashshasi tomoni (Meva pashshasi tadqiqotchisi, Doktor, X1, X2, X3) ta’qib qiladi, g‘alaba esa hisob-kitob natijasi bilan belgilanadi.

- Asosiy matn: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) — besh bosqich (① radar nosozligi ② tuzatish jadvali Γ ③ parallel ko‘chirish ④ egrilik ⑤ geodezik chiziq), har bosqichda o‘yin tipidagi tajriba, bellashuv, 2-qism anonsi (dron gimbal qulfi), bilimlar indeksi va to‘plam
- 2-qism: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Ta’qib dronlari va gimbal qulfi». ① uch burchak (Eyler burchaklari) ② gimbal qulfi ③ aylanishlar fazosi va geodezik chiziq (slerp) ④ kvaternionlar va ikki qavatli qoplama ⑤ geometrik boshqaruv, hamda havodagi takla bellashuvi.
- Ilova: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — oxirgi bob · amaliy mashg‘ulot xonasi. Har bosqichda virtual dashboard o‘yini (nazorat minorasi radar xonasi · aylanish stoli zavodi · navigatsiya kompyuteri · geodeziya kompaniyasi · avialiniya rejalashtiruvi), har biri 3 ta topshiriq
- Ilova: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.uz.html) — tayfun yo‘nalishi nega qiyin topiladi (besh sabab, Yaponiya meteorologiya agentligi o‘rtacha xatosi) + prognoz o‘yinlari 2 ta: Yer tayfun prognoz markazi, Do‘zax darvozasi qiyinlik darajasidagi sayyora tayfuni (Mars·Yupiter·Saturn·Neptun), sun’iy intellekt ob-havo (GraphCast·Pangu-Weather·GenCast·AIFS), tekshiruv savollari, bilimlar indeksi va to‘plam

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tildagi nusxada ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash qutisi yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzilidan kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nusxasi fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
| Yo‘l | Mazmun |
|---|---|
| `index.html` | Asosiy matn (yagona fayl, qahramon rasmlari ichida) |
| `part2/index.html` | 2-qism «Ta’qib dronlari va gimbal qulfi» |
| `practice/index.html` | Amaliy mashg‘ulot xonasi (1-qism 5 ta joy + 2-qism 4 ta joy) |
| `practice/typhoon.html` | Ilova · tayfun qismi (Do‘zax darvozasi bilan) |
| `assets/img/` | Muqova va sahna rasmlari joyi (Genspark orqali olinib, WebP ga aylantirib qo‘yiladi) |
| `docs/` | Muqova ko‘rsatmasi, rasm tavsifi, Genspark so‘rovlari (1·2·3) |
| `data/` | Bilimlar indeksi (kg), adabiyot (refs), metama’lumot — asosiy matn `data/`da, tayfun ilovasi `data/typhoon/`da, 2-qism `data/part2/`da |
| `cover_manifest.json` | Muqova holati paneli (ahnboat_lab_cover_status) ulandi |

Formula va kodni bilmasangiz ham o‘qiy olishingiz uchun tuzilgan. Barcha o‘yinlar va raqamlar tushuntirish modeli va o‘quv misollari.

Muallif — Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari
Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions — qahramon sozlamalari va rasmlari muallif ruxsatisiz ishlatilmaydi.

---

<a id="ru"></a>

# Операция Абакус против мухи (①·②)

Счёты-бот, которого высмеяла муха, делает липкую ракету и учится **ковариантной производной**. Команда Абакуса (АбаБот, ассистент Хару, стажёры Сия и Моа) и команда мухи (исследователь-дрозофила, Доктор, X1, X2, X3) гоняются друг за другом, а победа определяется вычислением.

- Основной текст: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) — пять шагов (① ложная тревога радара ② таблица поправок Γ ③ параллельный перенос ④ кривизна ⑤ геодезическая), в каждом шаге игровые опыты, поединки, анонс 2-й части (дрон и карданный замок), указатель знаний и набор материалов
- 2-я часть: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Дрон-преследователь и карданный замок». ① три угла (углы Эйлера) ② карданный замок ③ пространство вращений и геодезическая (slerp) ④ кватернионы и двойное накрытие ⑤ геометрическое управление и поединок погони со сальто.
- Приложение: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — последняя глава · практический полигон. В каждом шаге игра-панель в виртуальной ситуации (диспетчерская радара · фабрика поворотных столов · навигационный компьютер · геодезическая фирма · планирование авиалиний), по 3 миссии
- Приложение: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ru.html) — почему траекторию тайфуна трудно предсказать (пять причин, средние ошибки JMA) + две игры прогноза: Центр прогноза тайфунов на Земле и тайфуны на адской планете (Марс, Юпитер, Сатурн, Нептун), ИИ-прогноз (GraphCast · Pangu-Weather · GenCast · AIFS), контрольный вопрос, указатель знаний и набор материалов

## Язык

Этот сериал доступен в оригинале на корейском и в шести переводных версиях.

- Выбор: в верхнем меню выберите 🌐 Язык или внизу справа баннер 🌐. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы пришли по адресу переводной версии, она открывается сразу.
- Добавьте `?lang=en` в конец адреса, чтобы открыть нужный язык напрямую.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
| Путь | Содержание |
|---|---|
| `index.html` | Основной текст (один файл, рисунки персонажей встроены) |
| `part2/index.html` | 2-я часть «Дрон-преследователь и карданный замок» |
| `practice/index.html` | Практический полигон (5 площадок 1-й части + 4 площадки 2-й части) |
| `practice/typhoon.html` | Приложение · часть о тайфунах (включая Адскую планету) |
| `assets/img/` | Места для обложки и сценических рисунков (после получения из Genspark вставляются в WebP) |
| `docs/` | Описание обложки, спецификация изображений, запросы Genspark (1·2·3) |
| `data/` | Указатель знаний (kg), литература (refs), метаданные — основной текст в `data/`, приложение о тайфунах в `data/typhoon/`, 2-я часть в `data/part2/` |
| `cover_manifest.json` | Подключена панель статуса обложки (ahnboat_lab_cover_status) |

Сделано так, чтобы можно было читать, не зная формул и кода. Все игры и цифры — учебные модели и примеры.

Текст · Ан Сансон (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo
Рисунки персонажей: adminmrobo/fruitfly-lab-expressions — персонажи и рисунки нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Chiến dịch truy đuổi ruồi giấm của AbaBot (①·②)

Bài thuyết minh phòng thí nghiệm về việc AbaBot bị ruồi giấm trêu, chế tạo tên lửa keo và học **đạo hàm hiệp biến**. Phe AbaBot (AbaBot, Trợ lý Haru, Thực tập sinh Sia, Thực tập sinh Moa) và phe ruồi giấm (Nhà nghiên cứu Ruồi giấm, Tiến sĩ, X1, X2, X3) rượt đuổi nhau, và thắng bại được quyết định bằng kết quả tính toán.

- Bài chính: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) — Năm bước (① Radar trục trặc ② Bảng hiệu chỉnh Γ ③ Tịnh tiến song song ④ Độ cong ⑤ Đường trắc địa), mỗi bước có thí nghiệm dạng trò chơi, đối đầu, giới thiệu phần 2 (Drone và khóa Gimbal), chỉ mục tri thức, bộ tài liệu
- Phần 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「Drone truy đuổi và khóa Gimbal」. ① Ba góc (góc Euler) ② Khóa Gimbal ③ Không gian các phép quay và đường trắc địa (slerp) ④ Quaternion và nắp kép ⑤ Điều khiển hình học, cùng đối đầu truy đuổi lộn nhào trên không.
- Phụ lục: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — Chương cuối · Phòng luyện tập thực chiến. Mỗi bước có trò chơi bảng điều khiển hiện trường ảo (phòng radar trạm kiểm soát · xưởng bàn quay · máy tính hàng hải · công ty khảo sát · lập tuyến bay), mỗi nơi 3 nhiệm vụ
- Phụ lục: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.vi.html) — Vì sao khó dự báo đường đi bão (năm nguyên nhân, sai số trung bình Cơ quan Khí tượng Nhật Bản) + hai trò chơi dự báo: Trung tâm dự báo bão Trái Đất, và bão hành tinh độ khó Cổng địa ngục (Hỏa tinh·Mộc tinh·Thổ tinh·Hải vương tinh), AI thời tiết (GraphCast·Pangu-Weather·GenCast·AIFS), câu đố kiểm tra, chỉ mục tri thức, bộ tài liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Bài chính (một tệp, nhân vật nhúng sẵn) |
| `part2/index.html` | Phần 2 「Drone truy đuổi và khóa Gimbal」 |
| `practice/index.html` | Phòng luyện tập thực chiến (5 hiện trường phần 1 + 4 hiện trường phần 2) |
| `practice/typhoon.html` | Phụ lục · Phần bão (có Cổng địa ngục) |
| `assets/img/` | Chỗ cho tranh bìa và tranh cảnh (chèn sau khi nhận từ Genspark dưới dạng WebP) |
| `docs/` | Chỉ dẫn bìa, bản đặc tả hình ảnh, yêu cầu Genspark (1·2·3) |
| `data/` | Chỉ mục tri thức (kg), tài liệu (refs), siêu dữ liệu — bài chính ở `data/`, phụ lục bão ở `data/typhoon/`, phần 2 ở `data/part2/` |
| `cover_manifest.json` | Liên kết bảng trạng thái bìa (ahnboat_lab_cover_status) |

Được làm để đọc được cả khi không biết công thức hay code. Mọi trò chơi và con số đều là mô hình minh họa hoặc ví dụ giáo dục.

Tác giả · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo
Tranh nhân vật: adminmrobo/fruitfly-lab-expressions — Thiết lập và tranh nhân vật không được dùng khi chưa có sự cho phép của chủ sở hữu bản quyền.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Операция Абакус против мухи (①·②)

Счёты-бот, которого высмеяла муха, делает липкую ракету и учится **ковариантной производной**. Команда Абакуса (АбаБот, ассистент Хару, стажёры Сия и Моа) и команда мухи (исследователь-дрозофила, Доктор, X1, X2, X3) гоняются друг за другом, а победа определяется вычислением.

- Основной текст: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) — пять шагов (① ложная тревога радара ② таблица поправок Γ ③ параллельный перенос ④ кривизна ⑤ геодезическая), в каждом шаге игровые опыты, поединки, анонс 2-й части (дрон и карданный замок), указатель знаний и набор материалов
- 2-я часть: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Дрон-преследователь и карданный замок». ① три угла (углы Эйлера) ② карданный замок ③ пространство вращений и геодезическая (slerp) ④ кватернионы и двойное накрытие ⑤ геометрическое управление и поединок погони со сальто.
- Приложение: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — последняя глава · практический полигон. В каждом шаге игра-панель в виртуальной ситуации (диспетчерская радара · фабрика поворотных столов · навигационный компьютер · геодезическая фирма · планирование авиалиний), по 3 миссии
- Приложение: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ru.html) — почему траекторию тайфуна трудно предсказать (пять причин, средние ошибки JMA) + две игры прогноза: Центр прогноза тайфунов на Земле и тайфуны на адской планете (Марс, Юпитер, Сатурн, Нептун), ИИ-прогноз (GraphCast · Pangu-Weather · GenCast · AIFS), контрольный вопрос, указатель знаний и набор материалов

## Язык

Этот сериал доступен в оригинале на корейском и в шести переводных версиях.

- Выбор: в верхнем меню выберите 🌐 Язык или внизу справа баннер 🌐. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы пришли по адресу переводной версии, она открывается сразу.
- Добавьте `?lang=en` в конец адреса, чтобы открыть нужный язык напрямую.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
| Путь | Содержание |
|---|---|
| `index.html` | Основной текст (один файл, рисунки персонажей встроены) |
| `part2/index.html` | 2-я часть «Дрон-преследователь и карданный замок» |
| `practice/index.html` | Практический полигон (5 площадок 1-й части + 4 площадки 2-й части) |
| `practice/typhoon.html` | Приложение · часть о тайфунах (включая Адскую планету) |
| `assets/img/` | Места для обложки и сценических рисунков (после получения из Genspark вставляются в WebP) |
| `docs/` | Описание обложки, спецификация изображений, запросы Genspark (1·2·3) |
| `data/` | Указатель знаний (kg), литература (refs), метаданные — основной текст в `data/`, приложение о тайфунах в `data/typhoon/`, 2-я часть в `data/part2/` |
| `cover_manifest.json` | Подключена панель статуса обложки (ahnboat_lab_cover_status) |

Сделано так, чтобы можно было читать, не зная формул и кода. Все игры и цифры — учебные модели и примеры.

Текст · Ан Сансон (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo
Рисунки персонажей: adminmrobo/fruitfly-lab-expressions — персонажи и рисунки нельзя использовать без разрешения правообладателя.

---

<a id="en"></a>

# AbaBot's Fruit Fly Chase Operation (① and ②)

A lab commentary in which AbaBot, teased by a fruit fly, learns **covariant differentiation** while building sticky-trap missiles. The AbaBot side (AbaBot, assistant Haru, intern Sia, intern Moa) and the fruit fly side (Fruit Fly Researcher, Doctor, X1, X2, X3) run a chase, and the results are decided by the calculations.

- Main text: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) — five stages (① radar malfunction ② correction table Γ ③ parallel transport ④ curvature ⑤ geodesics), a game-style experiment at each stage, showdowns, a preview of Part 2 (drone gimbal lock), a knowledge index and bundle
- Part 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — "Chase drones and gimbal lock". ① three angles (Euler angles) ② gimbal lock ③ the space of rotations and geodesics (slerp) ④ quaternions and the double cover ⑤ geometric control, and a somersault chase showdown.
- Appendix: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — final chapter · practice room. For each stage, a simulated field dashboard game (control-tower radar room · rotating workbench factory · navigation computer · surveying company · flight route planning), with three missions each
- Appendix: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.en.html) — Why are typhoon tracks hard to predict? (five reasons, JMA average errors) + two forecasting games: the Earth typhoon forecast center and the hell-gate difficulty planetary typhoon (Mars · Jupiter · Saturn · Neptune), AI weather models (GraphCast · Pangu-Weather · GenCast · AIFS), check quiz, knowledge index and bundle

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
| Path | Content |
|---|---|
| `index.html` | Main text (single file, character art embedded) |
| `part2/index.html` | Part 2 "Chase drones and gimbal lock" |
| `practice/index.html` | Practice room (5 field sites from Part 1 + 4 field sites from Part 2) |
| `practice/typhoon.html` | Appendix · typhoon edition (including hell-gate) |
| `assets/img/` | Cover and scene art placeholders (inserted as WebP after receiving from Genspark) |
| `docs/` | Cover brief, image specification, Genspark requests (1·2·3) |
| `data/` | Knowledge index (kg), references (refs), metadata — main text in `data/`, typhoon appendix in `data/typhoon/`, Part 2 in `data/part2/` |
| `cover_manifest.json` | Linked to the cover status board (ahnboat_lab_cover_status) |

Built so that you can read it even without knowing the math or code. All games and numbers are illustrative models and teaching examples.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.
Character art: adminmrobo/fruitfly-lab-expressions — character settings and artwork may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 算盘宝的果蝇追踪大作战（①·②）

被果蝇嘲笑的算盘宝，制作粘性导弹并学习**协变微分**的实验室讲解。算盘宝篇（算盘宝·助手Haru·实习生西娅·实习生茉雅）与果蝇篇（果蝇研究员·博士·X1·X2·X3）展开追逐，胜负由计算结果决定。

- 正文：[index.html](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) — 五个阶段（① 雷达故障 ② 修正表Γ ③ 平行移动 ④ 曲率 ⑤ 测地线），每阶段有游戏式实验、对决、第2篇预告（无人机万向节锁）、知识索引与工具包
- 第2篇：[part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追踪无人机与万向节锁」。① 三个角度（欧拉角）② 万向节锁 ③ 旋转空间与测地线（slerp）④ 四元数与双重覆盖 ⑤ 几何控制，以及空中翻转追逐对决。
- 附录：[practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最后一章 · 实战练习场。每阶段有虚拟现场仪表盘游戏（管制塔雷达室 · 旋转工作台工厂 · 导航计算机 · 测量公司 · 航线规划），每个任务3个
- 附录：[practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.zh.html) — 台风路径为何难以预报（五个原因，日本气象厅平均误差）+ 预报游戏2种：地球台风预报中心、地狱难度行星台风（火星·木星·土星·海王星）、气象人工智能（GraphCast·Pangu-Weather·GenCast·AIFS）、确认测验、知识索引与工具包

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持语言，会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
| 路径 | 内容 |
|---|---|
| `index.html` | 正文（单文件，内嵌角色插画） |
| `part2/index.html` | 第2篇「追踪无人机与万向节锁」 |
| `practice/index.html` | 实战练习场（第1篇5个现场 + 第2篇4个现场） |
| `practice/typhoon.html` | 附录 · 台风篇（含地狱模式） |
| `assets/img/` | 封面与场景插画位置（Genspark生成后转为WebP放入） |
| `docs/` | 封面说明、图像规格书、Genspark请求书（1·2·3） |
| `data/` | 知识索引(kg)、文献(refs)、元数据——正文在`data/`，台风附录在`data/typhoon/`，第2篇在`data/part2/` |
| `cover_manifest.json` | 连接封面状态看板（ahnboat_lab_cover_status） |

即使不懂公式和代码也能读懂。所有游戏与数字都是说明用模型 · 教学用示例。

作者 安相善（https://adminmrobo.github.io/who_am_i/who_am_i.html）· M-Robo 公司 CEO
角色插画：adminmrobo/fruitfly-lab-expressions — 未经版权持有人许可，不得使用角色设定与插画。

---

<a id="ja"></a>

# 算盤ボットのショウジョウバエ追跡大作戦 (①・②)

ショウジョウバエに からかわれた算盤ボットが、粘着ミサイルを作りながら**共変微分**を学ぶ研究室の解説です。算盤ボット編（算盤ボット・助手ハル・インターンのシア・インターンのモア）とショウジョウバエ編（ショウジョウバエ研究員・博士・X1・X2・X3）が追跡戦を繰り広げ、勝敗は計算の結果が決めます。

- 本編: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) — 五つの段階（① レーダーの誤作動 ② 補正表 Γ ③ 平行移動 ④ 曲率 ⑤ 測地線）、段階ごとのゲーム形式の実験、対決、2編の予告（ドローンのジンバルロック）、知識索引・パッケージ
- 2編: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追跡ドローンとジンバルロック」。① 三つの角度（オイラー角） ② ジンバルロック ③ 回転の空間と測地線（slerp） ④ クォータニオンと二重被覆 ⑤ 幾何学的制御、そして宙返り追跡の対決。
- 付録: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最後の章 · 実践演習場。段階ごとに仮想の現場ダッシュボードゲーム（管制塔のレーダー室・回転作業台の工場・航法コンピュータ・測量会社・航空路の企画）、ミッション各3つ
- 付録: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ja.html) — 台風の進路はなぜ当てにくいのか（五つのわけ、気象庁の平均誤差）＋予報ゲーム2種：地球の台風予報センター、ヘルゲート難易度の惑星台風（火星・木星・土星・海王星）、気象AI（GraphCast・Pangu-Weather・GenCast・AIFS）、確認クイズ、知識索引・パッケージ

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
| 経路 | 内容 |
|---|---|
| `index.html` | 本文（単一ファイル、キャラクター画を内蔵） |
| `part2/index.html` | 2編「追跡ドローンとジンバルロック」 |
| `practice/index.html` | 実践演習場（1編の現場5か所＋2編の現場4か所） |
| `practice/typhoon.html` | 付録・台風編（ヘルゲートを含む） |
| `assets/img/` | 表紙・場面画の場所（Gensparkで受け取った後にWebPで入れる） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（1・2・3） |
| `data/` | 知識索引（kg）、文献（refs）、メタデータ — 本文は `data/`、台風付録は `data/typhoon/`、2編は `data/part2/` |
| `cover_manifest.json` | 表紙の進捗ボード（ahnboat_lab_cover_status）と連携 |

数式やコードを知らなくても読めるように作りました。すべてのゲームと数字は説明用のモデル・教育用の例です。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表
キャラクター画：adminmrobo/fruitfly-lab-expressions — キャラクター設定・画像は著作権者の許可なく使用できません。

---

<a id="uz"></a>

# AbaBot Meva pashshasi kuzatuvi (①·②)

Meva pashshasidan masxara qilingan AbaBot yopishqoq raketa yasab, **kovariant differensial**ni o‘rganadigan laboratoriya sharhi. AbaBot tomoni (AbaBot, yordamchi Haru, stajyor Sia, stajyor Moa) va meva pashshasi tomoni (Meva pashshasi tadqiqotchisi, Doktor, X1, X2, X3) ta’qib qiladi, g‘alaba esa hisob-kitob natijasi bilan belgilanadi.

- Asosiy matn: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) — besh bosqich (① radar nosozligi ② tuzatish jadvali Γ ③ parallel ko‘chirish ④ egrilik ⑤ geodezik chiziq), har bosqichda o‘yin tipidagi tajriba, bellashuv, 2-qism anonsi (dron gimbal qulfi), bilimlar indeksi va to‘plam
- 2-qism: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Ta’qib dronlari va gimbal qulfi». ① uch burchak (Eyler burchaklari) ② gimbal qulfi ③ aylanishlar fazosi va geodezik chiziq (slerp) ④ kvaternionlar va ikki qavatli qoplama ⑤ geometrik boshqaruv, hamda havodagi takla bellashuvi.
- Ilova: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — oxirgi bob · amaliy mashg‘ulot xonasi. Har bosqichda virtual dashboard o‘yini (nazorat minorasi radar xonasi · aylanish stoli zavodi · navigatsiya kompyuteri · geodeziya kompaniyasi · avialiniya rejalashtiruvi), har biri 3 ta topshiriq
- Ilova: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.uz.html) — tayfun yo‘nalishi nega qiyin topiladi (besh sabab, Yaponiya meteorologiya agentligi o‘rtacha xatosi) + prognoz o‘yinlari 2 ta: Yer tayfun prognoz markazi, Do‘zax darvozasi qiyinlik darajasidagi sayyora tayfuni (Mars·Yupiter·Saturn·Neptun), sun’iy intellekt ob-havo (GraphCast·Pangu-Weather·GenCast·AIFS), tekshiruv savollari, bilimlar indeksi va to‘plam

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tildagi nusxada ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash qutisi yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzilidan kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nusxasi fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
| Yo‘l | Mazmun |
|---|---|
| `index.html` | Asosiy matn (yagona fayl, qahramon rasmlari ichida) |
| `part2/index.html` | 2-qism «Ta’qib dronlari va gimbal qulfi» |
| `practice/index.html` | Amaliy mashg‘ulot xonasi (1-qism 5 ta joy + 2-qism 4 ta joy) |
| `practice/typhoon.html` | Ilova · tayfun qismi (Do‘zax darvozasi bilan) |
| `assets/img/` | Muqova va sahna rasmlari joyi (Genspark orqali olinib, WebP ga aylantirib qo‘yiladi) |
| `docs/` | Muqova ko‘rsatmasi, rasm tavsifi, Genspark so‘rovlari (1·2·3) |
| `data/` | Bilimlar indeksi (kg), adabiyot (refs), metama’lumot — asosiy matn `data/`da, tayfun ilovasi `data/typhoon/`da, 2-qism `data/part2/`da |
| `cover_manifest.json` | Muqova holati paneli (ahnboat_lab_cover_status) ulandi |

Formula va kodni bilmasangiz ham o‘qiy olishingiz uchun tuzilgan. Barcha o‘yinlar va raqamlar tushuntirish modeli va o‘quv misollari.

Muallif — Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari
Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions — qahramon sozlamalari va rasmlari muallif ruxsatisiz ishlatilmaydi.

---

<a id="ru"></a>

# Операция Абакус против мухи (①·②)

Счёты-бот, которого высмеяла муха, делает липкую ракету и учится **ковариантной производной**. Команда Абакуса (АбаБот, ассистент Хару, стажёры Сия и Моа) и команда мухи (исследователь-дрозофила, Доктор, X1, X2, X3) гоняются друг за другом, а победа определяется вычислением.

- Основной текст: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) — пять шагов (① ложная тревога радара ② таблица поправок Γ ③ параллельный перенос ④ кривизна ⑤ геодезическая), в каждом шаге игровые опыты, поединки, анонс 2-й части (дрон и карданный замок), указатель знаний и набор материалов
- 2-я часть: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Дрон-преследователь и карданный замок». ① три угла (углы Эйлера) ② карданный замок ③ пространство вращений и геодезическая (slerp) ④ кватернионы и двойное накрытие ⑤ геометрическое управление и поединок погони со сальто.
- Приложение: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — последняя глава · практический полигон. В каждом шаге игра-панель в виртуальной ситуации (диспетчерская радара · фабрика поворотных столов · навигационный компьютер · геодезическая фирма · планирование авиалиний), по 3 миссии
- Приложение: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ru.html) — почему траекторию тайфуна трудно предсказать (пять причин, средние ошибки JMA) + две игры прогноза: Центр прогноза тайфунов на Земле и тайфуны на адской планете (Марс, Юпитер, Сатурн, Нептун), ИИ-прогноз (GraphCast · Pangu-Weather · GenCast · AIFS), контрольный вопрос, указатель знаний и набор материалов

## Язык

Этот сериал доступен в оригинале на корейском и в шести переводных версиях.

- Выбор: в верхнем меню выберите 🌐 Язык или внизу справа баннер 🌐. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы пришли по адресу переводной версии, она открывается сразу.
- Добавьте `?lang=en` в конец адреса, чтобы открыть нужный язык напрямую.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
| Путь | Содержание |
|---|---|
| `index.html` | Основной текст (один файл, рисунки персонажей встроены) |
| `part2/index.html` | 2-я часть «Дрон-преследователь и карданный замок» |
| `practice/index.html` | Практический полигон (5 площадок 1-й части + 4 площадки 2-й части) |
| `practice/typhoon.html` | Приложение · часть о тайфунах (включая Адскую планету) |
| `assets/img/` | Места для обложки и сценических рисунков (после получения из Genspark вставляются в WebP) |
| `docs/` | Описание обложки, спецификация изображений, запросы Genspark (1·2·3) |
| `data/` | Указатель знаний (kg), литература (refs), метаданные — основной текст в `data/`, приложение о тайфунах в `data/typhoon/`, 2-я часть в `data/part2/` |
| `cover_manifest.json` | Подключена панель статуса обложки (ahnboat_lab_cover_status) |

Сделано так, чтобы можно было читать, не зная формул и кода. Все игры и цифры — учебные модели и примеры.

Текст · Ан Сансон (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo
Рисунки персонажей: adminmrobo/fruitfly-lab-expressions — персонажи и рисунки нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Chiến dịch truy đuổi ruồi giấm của AbaBot (①·②)

Bài thuyết minh phòng thí nghiệm về việc AbaBot bị ruồi giấm trêu, chế tạo tên lửa keo và học **đạo hàm hiệp biến**. Phe AbaBot (AbaBot, Trợ lý Haru, Thực tập sinh Sia, Thực tập sinh Moa) và phe ruồi giấm (Nhà nghiên cứu Ruồi giấm, Tiến sĩ, X1, X2, X3) rượt đuổi nhau, và thắng bại được quyết định bằng kết quả tính toán.

- Bài chính: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) — Năm bước (① Radar trục trặc ② Bảng hiệu chỉnh Γ ③ Tịnh tiến song song ④ Độ cong ⑤ Đường trắc địa), mỗi bước có thí nghiệm dạng trò chơi, đối đầu, giới thiệu phần 2 (Drone và khóa Gimbal), chỉ mục tri thức, bộ tài liệu
- Phần 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「Drone truy đuổi và khóa Gimbal」. ① Ba góc (góc Euler) ② Khóa Gimbal ③ Không gian các phép quay và đường trắc địa (slerp) ④ Quaternion và nắp kép ⑤ Điều khiển hình học, cùng đối đầu truy đuổi lộn nhào trên không.
- Phụ lục: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — Chương cuối · Phòng luyện tập thực chiến. Mỗi bước có trò chơi bảng điều khiển hiện trường ảo (phòng radar trạm kiểm soát · xưởng bàn quay · máy tính hàng hải · công ty khảo sát · lập tuyến bay), mỗi nơi 3 nhiệm vụ
- Phụ lục: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.vi.html) — Vì sao khó dự báo đường đi bão (năm nguyên nhân, sai số trung bình Cơ quan Khí tượng Nhật Bản) + hai trò chơi dự báo: Trung tâm dự báo bão Trái Đất, và bão hành tinh độ khó Cổng địa ngục (Hỏa tinh·Mộc tinh·Thổ tinh·Hải vương tinh), AI thời tiết (GraphCast·Pangu-Weather·GenCast·AIFS), câu đố kiểm tra, chỉ mục tri thức, bộ tài liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Bài chính (một tệp, nhân vật nhúng sẵn) |
| `part2/index.html` | Phần 2 「Drone truy đuổi và khóa Gimbal」 |
| `practice/index.html` | Phòng luyện tập thực chiến (5 hiện trường phần 1 + 4 hiện trường phần 2) |
| `practice/typhoon.html` | Phụ lục · Phần bão (có Cổng địa ngục) |
| `assets/img/` | Chỗ cho tranh bìa và tranh cảnh (chèn sau khi nhận từ Genspark dưới dạng WebP) |
| `docs/` | Chỉ dẫn bìa, bản đặc tả hình ảnh, yêu cầu Genspark (1·2·3) |
| `data/` | Chỉ mục tri thức (kg), tài liệu (refs), siêu dữ liệu — bài chính ở `data/`, phụ lục bão ở `data/typhoon/`, phần 2 ở `data/part2/` |
| `cover_manifest.json` | Liên kết bảng trạng thái bìa (ahnboat_lab_cover_status) |

Được làm để đọc được cả khi không biết công thức hay code. Mọi trò chơi và con số đều là mô hình minh họa hoặc ví dụ giáo dục.

Tác giả · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo
Tranh nhân vật: adminmrobo/fruitfly-lab-expressions — Thiết lập và tranh nhân vật không được dùng khi chưa có sự cho phép của chủ sở hữu bản quyền.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Chiến dịch truy đuổi ruồi giấm của AbaBot (①·②)

Bài thuyết minh phòng thí nghiệm về việc AbaBot bị ruồi giấm trêu, chế tạo tên lửa keo và học **đạo hàm hiệp biến**. Phe AbaBot (AbaBot, Trợ lý Haru, Thực tập sinh Sia, Thực tập sinh Moa) và phe ruồi giấm (Nhà nghiên cứu Ruồi giấm, Tiến sĩ, X1, X2, X3) rượt đuổi nhau, và thắng bại được quyết định bằng kết quả tính toán.

- Bài chính: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) — Năm bước (① Radar trục trặc ② Bảng hiệu chỉnh Γ ③ Tịnh tiến song song ④ Độ cong ⑤ Đường trắc địa), mỗi bước có thí nghiệm dạng trò chơi, đối đầu, giới thiệu phần 2 (Drone và khóa Gimbal), chỉ mục tri thức, bộ tài liệu
- Phần 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「Drone truy đuổi và khóa Gimbal」. ① Ba góc (góc Euler) ② Khóa Gimbal ③ Không gian các phép quay và đường trắc địa (slerp) ④ Quaternion và nắp kép ⑤ Điều khiển hình học, cùng đối đầu truy đuổi lộn nhào trên không.
- Phụ lục: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — Chương cuối · Phòng luyện tập thực chiến. Mỗi bước có trò chơi bảng điều khiển hiện trường ảo (phòng radar trạm kiểm soát · xưởng bàn quay · máy tính hàng hải · công ty khảo sát · lập tuyến bay), mỗi nơi 3 nhiệm vụ
- Phụ lục: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.vi.html) — Vì sao khó dự báo đường đi bão (năm nguyên nhân, sai số trung bình Cơ quan Khí tượng Nhật Bản) + hai trò chơi dự báo: Trung tâm dự báo bão Trái Đất, và bão hành tinh độ khó Cổng địa ngục (Hỏa tinh·Mộc tinh·Thổ tinh·Hải vương tinh), AI thời tiết (GraphCast·Pangu-Weather·GenCast·AIFS), câu đố kiểm tra, chỉ mục tri thức, bộ tài liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Bài chính (một tệp, nhân vật nhúng sẵn) |
| `part2/index.html` | Phần 2 「Drone truy đuổi và khóa Gimbal」 |
| `practice/index.html` | Phòng luyện tập thực chiến (5 hiện trường phần 1 + 4 hiện trường phần 2) |
| `practice/typhoon.html` | Phụ lục · Phần bão (có Cổng địa ngục) |
| `assets/img/` | Chỗ cho tranh bìa và tranh cảnh (chèn sau khi nhận từ Genspark dưới dạng WebP) |
| `docs/` | Chỉ dẫn bìa, bản đặc tả hình ảnh, yêu cầu Genspark (1·2·3) |
| `data/` | Chỉ mục tri thức (kg), tài liệu (refs), siêu dữ liệu — bài chính ở `data/`, phụ lục bão ở `data/typhoon/`, phần 2 ở `data/part2/` |
| `cover_manifest.json` | Liên kết bảng trạng thái bìa (ahnboat_lab_cover_status) |

Được làm để đọc được cả khi không biết công thức hay code. Mọi trò chơi và con số đều là mô hình minh họa hoặc ví dụ giáo dục.

Tác giả · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo
Tranh nhân vật: adminmrobo/fruitfly-lab-expressions — Thiết lập và tranh nhân vật không được dùng khi chưa có sự cho phép của chủ sở hữu bản quyền.

---

<a id="en"></a>

# AbaBot's Fruit Fly Chase Operation (① and ②)

A lab commentary in which AbaBot, teased by a fruit fly, learns **covariant differentiation** while building sticky-trap missiles. The AbaBot side (AbaBot, assistant Haru, intern Sia, intern Moa) and the fruit fly side (Fruit Fly Researcher, Doctor, X1, X2, X3) run a chase, and the results are decided by the calculations.

- Main text: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) — five stages (① radar malfunction ② correction table Γ ③ parallel transport ④ curvature ⑤ geodesics), a game-style experiment at each stage, showdowns, a preview of Part 2 (drone gimbal lock), a knowledge index and bundle
- Part 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — "Chase drones and gimbal lock". ① three angles (Euler angles) ② gimbal lock ③ the space of rotations and geodesics (slerp) ④ quaternions and the double cover ⑤ geometric control, and a somersault chase showdown.
- Appendix: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — final chapter · practice room. For each stage, a simulated field dashboard game (control-tower radar room · rotating workbench factory · navigation computer · surveying company · flight route planning), with three missions each
- Appendix: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.en.html) — Why are typhoon tracks hard to predict? (five reasons, JMA average errors) + two forecasting games: the Earth typhoon forecast center and the hell-gate difficulty planetary typhoon (Mars · Jupiter · Saturn · Neptune), AI weather models (GraphCast · Pangu-Weather · GenCast · AIFS), check quiz, knowledge index and bundle

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
| Path | Content |
|---|---|
| `index.html` | Main text (single file, character art embedded) |
| `part2/index.html` | Part 2 "Chase drones and gimbal lock" |
| `practice/index.html` | Practice room (5 field sites from Part 1 + 4 field sites from Part 2) |
| `practice/typhoon.html` | Appendix · typhoon edition (including hell-gate) |
| `assets/img/` | Cover and scene art placeholders (inserted as WebP after receiving from Genspark) |
| `docs/` | Cover brief, image specification, Genspark requests (1·2·3) |
| `data/` | Knowledge index (kg), references (refs), metadata — main text in `data/`, typhoon appendix in `data/typhoon/`, Part 2 in `data/part2/` |
| `cover_manifest.json` | Linked to the cover status board (ahnboat_lab_cover_status) |

Built so that you can read it even without knowing the math or code. All games and numbers are illustrative models and teaching examples.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.
Character art: adminmrobo/fruitfly-lab-expressions — character settings and artwork may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 算盘宝的果蝇追踪大作战（①·②）

被果蝇嘲笑的算盘宝，制作粘性导弹并学习**协变微分**的实验室讲解。算盘宝篇（算盘宝·助手Haru·实习生西娅·实习生茉雅）与果蝇篇（果蝇研究员·博士·X1·X2·X3）展开追逐，胜负由计算结果决定。

- 正文：[index.html](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) — 五个阶段（① 雷达故障 ② 修正表Γ ③ 平行移动 ④ 曲率 ⑤ 测地线），每阶段有游戏式实验、对决、第2篇预告（无人机万向节锁）、知识索引与工具包
- 第2篇：[part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追踪无人机与万向节锁」。① 三个角度（欧拉角）② 万向节锁 ③ 旋转空间与测地线（slerp）④ 四元数与双重覆盖 ⑤ 几何控制，以及空中翻转追逐对决。
- 附录：[practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最后一章 · 实战练习场。每阶段有虚拟现场仪表盘游戏（管制塔雷达室 · 旋转工作台工厂 · 导航计算机 · 测量公司 · 航线规划），每个任务3个
- 附录：[practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.zh.html) — 台风路径为何难以预报（五个原因，日本气象厅平均误差）+ 预报游戏2种：地球台风预报中心、地狱难度行星台风（火星·木星·土星·海王星）、气象人工智能（GraphCast·Pangu-Weather·GenCast·AIFS）、确认测验、知识索引与工具包

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持语言，会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
| 路径 | 内容 |
|---|---|
| `index.html` | 正文（单文件，内嵌角色插画） |
| `part2/index.html` | 第2篇「追踪无人机与万向节锁」 |
| `practice/index.html` | 实战练习场（第1篇5个现场 + 第2篇4个现场） |
| `practice/typhoon.html` | 附录 · 台风篇（含地狱模式） |
| `assets/img/` | 封面与场景插画位置（Genspark生成后转为WebP放入） |
| `docs/` | 封面说明、图像规格书、Genspark请求书（1·2·3） |
| `data/` | 知识索引(kg)、文献(refs)、元数据——正文在`data/`，台风附录在`data/typhoon/`，第2篇在`data/part2/` |
| `cover_manifest.json` | 连接封面状态看板（ahnboat_lab_cover_status） |

即使不懂公式和代码也能读懂。所有游戏与数字都是说明用模型 · 教学用示例。

作者 安相善（https://adminmrobo.github.io/who_am_i/who_am_i.html）· M-Robo 公司 CEO
角色插画：adminmrobo/fruitfly-lab-expressions — 未经版权持有人许可，不得使用角色设定与插画。

---

<a id="ja"></a>

# 算盤ボットのショウジョウバエ追跡大作戦 (①・②)

ショウジョウバエに からかわれた算盤ボットが、粘着ミサイルを作りながら**共変微分**を学ぶ研究室の解説です。算盤ボット編（算盤ボット・助手ハル・インターンのシア・インターンのモア）とショウジョウバエ編（ショウジョウバエ研究員・博士・X1・X2・X3）が追跡戦を繰り広げ、勝敗は計算の結果が決めます。

- 本編: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) — 五つの段階（① レーダーの誤作動 ② 補正表 Γ ③ 平行移動 ④ 曲率 ⑤ 測地線）、段階ごとのゲーム形式の実験、対決、2編の予告（ドローンのジンバルロック）、知識索引・パッケージ
- 2編: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「追跡ドローンとジンバルロック」。① 三つの角度（オイラー角） ② ジンバルロック ③ 回転の空間と測地線（slerp） ④ クォータニオンと二重被覆 ⑤ 幾何学的制御、そして宙返り追跡の対決。
- 付録: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — 最後の章 · 実践演習場。段階ごとに仮想の現場ダッシュボードゲーム（管制塔のレーダー室・回転作業台の工場・航法コンピュータ・測量会社・航空路の企画）、ミッション各3つ
- 付録: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ja.html) — 台風の進路はなぜ当てにくいのか（五つのわけ、気象庁の平均誤差）＋予報ゲーム2種：地球の台風予報センター、ヘルゲート難易度の惑星台風（火星・木星・土星・海王星）、気象AI（GraphCast・Pangu-Weather・GenCast・AIFS）、確認クイズ、知識索引・パッケージ

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
| 経路 | 内容 |
|---|---|
| `index.html` | 本文（単一ファイル、キャラクター画を内蔵） |
| `part2/index.html` | 2編「追跡ドローンとジンバルロック」 |
| `practice/index.html` | 実践演習場（1編の現場5か所＋2編の現場4か所） |
| `practice/typhoon.html` | 付録・台風編（ヘルゲートを含む） |
| `assets/img/` | 表紙・場面画の場所（Gensparkで受け取った後にWebPで入れる） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（1・2・3） |
| `data/` | 知識索引（kg）、文献（refs）、メタデータ — 本文は `data/`、台風付録は `data/typhoon/`、2編は `data/part2/` |
| `cover_manifest.json` | 表紙の進捗ボード（ahnboat_lab_cover_status）と連携 |

数式やコードを知らなくても読めるように作りました。すべてのゲームと数字は説明用のモデル・教育用の例です。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表
キャラクター画：adminmrobo/fruitfly-lab-expressions — キャラクター設定・画像は著作権者の許可なく使用できません。

---

<a id="uz"></a>

# AbaBot Meva pashshasi kuzatuvi (①·②)

Meva pashshasidan masxara qilingan AbaBot yopishqoq raketa yasab, **kovariant differensial**ni o‘rganadigan laboratoriya sharhi. AbaBot tomoni (AbaBot, yordamchi Haru, stajyor Sia, stajyor Moa) va meva pashshasi tomoni (Meva pashshasi tadqiqotchisi, Doktor, X1, X2, X3) ta’qib qiladi, g‘alaba esa hisob-kitob natijasi bilan belgilanadi.

- Asosiy matn: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) — besh bosqich (① radar nosozligi ② tuzatish jadvali Γ ③ parallel ko‘chirish ④ egrilik ⑤ geodezik chiziq), har bosqichda o‘yin tipidagi tajriba, bellashuv, 2-qism anonsi (dron gimbal qulfi), bilimlar indeksi va to‘plam
- 2-qism: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Ta’qib dronlari va gimbal qulfi». ① uch burchak (Eyler burchaklari) ② gimbal qulfi ③ aylanishlar fazosi va geodezik chiziq (slerp) ④ kvaternionlar va ikki qavatli qoplama ⑤ geometrik boshqaruv, hamda havodagi takla bellashuvi.
- Ilova: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — oxirgi bob · amaliy mashg‘ulot xonasi. Har bosqichda virtual dashboard o‘yini (nazorat minorasi radar xonasi · aylanish stoli zavodi · navigatsiya kompyuteri · geodeziya kompaniyasi · avialiniya rejalashtiruvi), har biri 3 ta topshiriq
- Ilova: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.uz.html) — tayfun yo‘nalishi nega qiyin topiladi (besh sabab, Yaponiya meteorologiya agentligi o‘rtacha xatosi) + prognoz o‘yinlari 2 ta: Yer tayfun prognoz markazi, Do‘zax darvozasi qiyinlik darajasidagi sayyora tayfuni (Mars·Yupiter·Saturn·Neptun), sun’iy intellekt ob-havo (GraphCast·Pangu-Weather·GenCast·AIFS), tekshiruv savollari, bilimlar indeksi va to‘plam

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tildagi nusxada ko‘riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash qutisi yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzilidan kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nusxasi fayli `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
| Yo‘l | Mazmun |
|---|---|
| `index.html` | Asosiy matn (yagona fayl, qahramon rasmlari ichida) |
| `part2/index.html` | 2-qism «Ta’qib dronlari va gimbal qulfi» |
| `practice/index.html` | Amaliy mashg‘ulot xonasi (1-qism 5 ta joy + 2-qism 4 ta joy) |
| `practice/typhoon.html` | Ilova · tayfun qismi (Do‘zax darvozasi bilan) |
| `assets/img/` | Muqova va sahna rasmlari joyi (Genspark orqali olinib, WebP ga aylantirib qo‘yiladi) |
| `docs/` | Muqova ko‘rsatmasi, rasm tavsifi, Genspark so‘rovlari (1·2·3) |
| `data/` | Bilimlar indeksi (kg), adabiyot (refs), metama’lumot — asosiy matn `data/`da, tayfun ilovasi `data/typhoon/`da, 2-qism `data/part2/`da |
| `cover_manifest.json` | Muqova holati paneli (ahnboat_lab_cover_status) ulandi |

Formula va kodni bilmasangiz ham o‘qiy olishingiz uchun tuzilgan. Barcha o‘yinlar va raqamlar tushuntirish modeli va o‘quv misollari.

Muallif — Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari
Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions — qahramon sozlamalari va rasmlari muallif ruxsatisiz ishlatilmaydi.

---

<a id="ru"></a>

# Операция Абакус против мухи (①·②)

Счёты-бот, которого высмеяла муха, делает липкую ракету и учится **ковариантной производной**. Команда Абакуса (АбаБот, ассистент Хару, стажёры Сия и Моа) и команда мухи (исследователь-дрозофила, Доктор, X1, X2, X3) гоняются друг за другом, а победа определяется вычислением.

- Основной текст: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) — пять шагов (① ложная тревога радара ② таблица поправок Γ ③ параллельный перенос ④ кривизна ⑤ геодезическая), в каждом шаге игровые опыты, поединки, анонс 2-й части (дрон и карданный замок), указатель знаний и набор материалов
- 2-я часть: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — «Дрон-преследователь и карданный замок». ① три угла (углы Эйлера) ② карданный замок ③ пространство вращений и геодезическая (slerp) ④ кватернионы и двойное накрытие ⑤ геометрическое управление и поединок погони со сальто.
- Приложение: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — последняя глава · практический полигон. В каждом шаге игра-панель в виртуальной ситуации (диспетчерская радара · фабрика поворотных столов · навигационный компьютер · геодезическая фирма · планирование авиалиний), по 3 миссии
- Приложение: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.ru.html) — почему траекторию тайфуна трудно предсказать (пять причин, средние ошибки JMA) + две игры прогноза: Центр прогноза тайфунов на Земле и тайфуны на адской планете (Марс, Юпитер, Сатурн, Нептун), ИИ-прогноз (GraphCast · Pangu-Weather · GenCast · AIFS), контрольный вопрос, указатель знаний и набор материалов

## Язык

Этот сериал доступен в оригинале на корейском и в шести переводных версиях.

- Выбор: в верхнем меню выберите 🌐 Язык или внизу справа баннер 🌐. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы пришли по адресу переводной версии, она открывается сразу.
- Добавьте `?lang=en` в конец адреса, чтобы открыть нужный язык напрямую.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
| Путь | Содержание |
|---|---|
| `index.html` | Основной текст (один файл, рисунки персонажей встроены) |
| `part2/index.html` | 2-я часть «Дрон-преследователь и карданный замок» |
| `practice/index.html` | Практический полигон (5 площадок 1-й части + 4 площадки 2-й части) |
| `practice/typhoon.html` | Приложение · часть о тайфунах (включая Адскую планету) |
| `assets/img/` | Места для обложки и сценических рисунков (после получения из Genspark вставляются в WebP) |
| `docs/` | Описание обложки, спецификация изображений, запросы Genspark (1·2·3) |
| `data/` | Указатель знаний (kg), литература (refs), метаданные — основной текст в `data/`, приложение о тайфунах в `data/typhoon/`, 2-я часть в `data/part2/` |
| `cover_manifest.json` | Подключена панель статуса обложки (ahnboat_lab_cover_status) |

Сделано так, чтобы можно было читать, не зная формул и кода. Все игры и цифры — учебные модели и примеры.

Текст · Ан Сансон (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo
Рисунки персонажей: adminmrobo/fruitfly-lab-expressions — персонажи и рисунки нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Chiến dịch truy đuổi ruồi giấm của AbaBot (①·②)

Bài thuyết minh phòng thí nghiệm về việc AbaBot bị ruồi giấm trêu, chế tạo tên lửa keo và học **đạo hàm hiệp biến**. Phe AbaBot (AbaBot, Trợ lý Haru, Thực tập sinh Sia, Thực tập sinh Moa) và phe ruồi giấm (Nhà nghiên cứu Ruồi giấm, Tiến sĩ, X1, X2, X3) rượt đuổi nhau, và thắng bại được quyết định bằng kết quả tính toán.

- Bài chính: [index.html](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) — Năm bước (① Radar trục trặc ② Bảng hiệu chỉnh Γ ③ Tịnh tiến song song ④ Độ cong ⑤ Đường trắc địa), mỗi bước có thí nghiệm dạng trò chơi, đối đầu, giới thiệu phần 2 (Drone và khóa Gimbal), chỉ mục tri thức, bộ tài liệu
- Phần 2: [part2/index.html](https://adminmrobo.github.io/covariant_chase_lab/part2/) — 「Drone truy đuổi và khóa Gimbal」. ① Ba góc (góc Euler) ② Khóa Gimbal ③ Không gian các phép quay và đường trắc địa (slerp) ④ Quaternion và nắp kép ⑤ Điều khiển hình học, cùng đối đầu truy đuổi lộn nhào trên không.
- Phụ lục: [practice/index.html](https://adminmrobo.github.io/covariant_chase_lab/practice/) — Chương cuối · Phòng luyện tập thực chiến. Mỗi bước có trò chơi bảng điều khiển hiện trường ảo (phòng radar trạm kiểm soát · xưởng bàn quay · máy tính hàng hải · công ty khảo sát · lập tuyến bay), mỗi nơi 3 nhiệm vụ
- Phụ lục: [practice/typhoon.html](https://adminmrobo.github.io/covariant_chase_lab/practice/typhoon.vi.html) — Vì sao khó dự báo đường đi bão (năm nguyên nhân, sai số trung bình Cơ quan Khí tượng Nhật Bản) + hai trò chơi dự báo: Trung tâm dự báo bão Trái Đất, và bão hành tinh độ khó Cổng địa ngục (Hỏa tinh·Mộc tinh·Thổ tinh·Hải vương tinh), AI thời tiết (GraphCast·Pangu-Weather·GenCast·AIFS), câu đố kiểm tra, chỉ mục tri thức, bộ tài liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/covariant_chase_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Bài chính (một tệp, nhân vật nhúng sẵn) |
| `part2/index.html` | Phần 2 「Drone truy đuổi và khóa Gimbal」 |
| `practice/index.html` | Phòng luyện tập thực chiến (5 hiện trường phần 1 + 4 hiện trường phần 2) |
| `practice/typhoon.html` | Phụ lục · Phần bão (có Cổng địa ngục) |
| `assets/img/` | Chỗ cho tranh bìa và tranh cảnh (chèn sau khi nhận từ Genspark dưới dạng WebP) |
| `docs/` | Chỉ dẫn bìa, bản đặc tả hình ảnh, yêu cầu Genspark (1·2·3) |
| `data/` | Chỉ mục tri thức (kg), tài liệu (refs), siêu dữ liệu — bài chính ở `data/`, phụ lục bão ở `data/typhoon/`, phần 2 ở `data/part2/` |
| `cover_manifest.json` | Liên kết bảng trạng thái bìa (ahnboat_lab_cover_status) |

Được làm để đọc được cả khi không biết công thức hay code. Mọi trò chơi và con số đều là mô hình minh họa hoặc ví dụ giáo dục.

Tác giả · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo
Tranh nhân vật: adminmrobo/fruitfly-lab-expressions — Thiết lập và tranh nhân vật không được dùng khi chưa có sự cho phép của chủ sở hữu bản quyền.
