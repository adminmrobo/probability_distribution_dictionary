**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 확률분포 딕셔너리와 분포표 연구실

확률분포 21종의 관계를 3D 지도로 보는 딕셔너리(1편)와, 분포표 읽는 법·단측과 양측검정·가설검정과 신뢰구간·1종과 2종 오류·검정력을 다루는 연구실 해설(2편)입니다. 2편은 v2.0에서 Z·t·χ²·F 네 표, 부록 자유도, 해석의 함정(1종·2종 오류) 구성으로 다시 짰습니다.

| 편 | 파일 | 내용 |
|---|---|---|
| 목차 | `index.html` | 두 편으로 가는 첫 화면 |
| 1편 | `dictionary.html` | 이산확률분포의 세계와 연속확률분포의 세계로 나눈 3D 관계 지도(분포마다 3D 그래프, 두 세계를 잇는 다리), 분포별 식·용도·파이썬 호출·생성 AI 프롬프트 |
| 2편 목차 | `tables.html` | 장 카드, 연구실 식구, 말과 기호, 정리 표 (예전 `tables.html#table-z` 같은 링크는 해당 장으로 넘어감) |
| 2편 1장 | `table_z.html` | Z분포 |
| 2편 2장 | `table_t.html` | t분포 — 자유도가 커지면 t값 → z값 |
| 2편 3장 | `table_chi2.html` | 카이제곱분포 |
| 2편 4장 | `table_f.html` | F분포 |
| 2편 부록 | `appendix_df.html` | 자유도란 무엇인가, 왜 n − 1인가 (쉬운 5단계) |
| 2편 함정 | `trap_errors.html` | 1종·2종 오류, 판정표 Y·Ŷ(픽셀 그림 `assets/cm_*.png`, `build/gen_cm.py`), 분포표 주의사항 |
| (옛 설명) | — | 분포표 읽기: ① Z분포 ② t분포(자유도가 커지면 t값 → z값) ③ 카이제곱분포 ④ F분포, 부록 자유도(왜 표본 수 − 1인가), 해석의 함정 1종·2종 오류(판정표 Y·Ŷ, 기준이 뚫리는 모의실험, 다중검정, 거짓 발견 비율, 검정력)와 분포표 주의사항. 흰 배경. **일반 설명 / 쉬운 설명(연구실 식구 총출동)** 선택 |

- 검토 기록: `review/persona_review.md`
- 다시 만들기: `build/` (`gen_data.py`로 표 값 계산 → `gen_cm.py`로 판정표 픽셀 그림 → `gen_info.py`로 장마다 첫머리 픽셀 인포그래픽(`assets/info_*.png`, 같은 그림이 썸네일 `thumbs/ch_*.webp`, 글꼴 갈무리 SIL OFL `build/fonts/`) → `build.py`가 `tables.src.html` 하나에서 목차와 장 페이지 7개를 만들고 지식 색인을 다시 붙임)
- 표 값은 scipy 1.18.1로 계산했습니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 표지 그림 프롬프트 (2편, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 저작권

캐릭터 이름·설정·그림은 저작권자 안상선의 허락 없이 사용할 수 없습니다.

글 · 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Probability Distribution Dictionary and Distribution Table Lab

Part 1 is a dictionary that maps 21 probability distributions in a 3D map; Part 2 is a lab commentary on how to read distribution tables, one- vs. two-sided tests, hypothesis testing and confidence intervals, Type I and Type II errors, and power. Part 2 was reorganized in v2.0 into four tables (Z, t, χ², F), an appendix on degrees of freedom, and pitfalls of interpretation (Type I and II errors).

| part | Files | Content |
|---|---|---|
| Contents | `index.html` | Entrance to the two parts |
| Part 1 | `dictionary.html` | A 3D relationship map splitting the world of discrete probability distributions from the world of continuous ones (a 3D graph for each distribution, and bridges connecting the two worlds), plus formulas, uses, Python calls, and generative AI prompts for each distribution |
| Part 2 contents | `tables.html` | Chapter cards, lab members, terms and symbols, summary tables (old links like `tables.html#table-z` jump to the corresponding chapter) |
| Part 2, Chapter 1 | `table_z.html` | Z distribution |
| Part 2, Chapter 2 | `table_t.html` | t distribution — as degrees of freedom grow, t values → z values |
| Part 2, Chapter 3 | `table_chi2.html` | Chi-square distribution |
| Part 2, Chapter 4 | `table_f.html` | F distribution |
| Part 2, Appendix | `appendix_df.html` | What degrees of freedom are, and why n − 1 (an easy five steps) |
| Part 2, pitfalls | `trap_errors.html` | Type I and II errors, the confusion matrix Y·Ŷ (pixel figures `assets/cm_*.png`, `build/gen_cm.py`), cautions for distribution tables |
| (old description) | — | How to read distribution tables: ① Z distribution ② t distribution (as degrees of freedom grow, t values → z values) ③ Chi-square distribution ④ F distribution; appendix on degrees of freedom (why sample size − 1); pitfalls of interpretation: Type I and II errors (confusion matrix Y·Ŷ, simulation of the threshold being breached, multiple testing, false discovery rate, power), and cautions for distribution tables. White background. Choose **regular explanation / easy explanation (the whole lab gang)** |

- Review record: `review/persona_review.md`
- Rebuilding: `build/` (`gen_data.py` computes table values → `gen_cm.py` makes the pixel confusion-matrix figures → `gen_info.py` makes a pixel infographic for the opening of each chapter (`assets/info_*.png`; the same images serve as thumbnails `thumbs/ch_*.webp`; font is the SIL OFL-licensed `build/fonts/`) → `build.py` builds the contents page and seven chapter pages from the single `tables.src.html` and reattaches the knowledge index)
- Table values were computed with scipy 1.18.1.

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: when you first visit the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Cover image prompt (Part 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 概率分布词典与分布表实验室

用三维地图看 21 种概率分布之间关系的词典（第 1 篇），以及讲解如何读分布表、单侧与双侧检验、假设检验与置信区间、第一类与第二类错误、检验力的研究室解说（第 2 篇）。第 2 篇在 v2.0 中重新编排为 Z、t、χ²、F 四张表、附录自由度、判读的陷阱（第一类与第二类错误）。

| 篇 | 文件 | 内容 |
|---|---|---|
| 目录 | `index.html` | 通往两篇的首页 |
| 第 1 篇 | `dictionary.html` | 把离散概率分布世界与连续概率分布世界分开的三维关系地图（每种分布都有三维图形，两个世界之间有桥梁）、各分布的公式、用途、Python 调用与生成式 AI 提示词 |
| 第 2 篇目录 | `tables.html` | 章卡片、研究室成员、用语与符号、总结表（以前的 `tables.html#table-z` 之类的链接会跳转到对应章节） |
| 第 2 篇第 1 章 | `table_z.html` | Z 分布 |
| 第 2 篇第 2 章 | `table_t.html` | t 分布——自由度变大时 t 值 → z 值 |
| 第 2 篇第 3 章 | `table_chi2.html` | 卡方分布 |
| 第 2 篇第 4 章 | `table_f.html` | F 分布 |
| 第 2 篇附录 | `appendix_df.html` | 什么是自由度，为什么是 n − 1（5 个简单步骤） |
| 第 2 篇陷阱 | `trap_errors.html` | 第一类与第二类错误、判定表 Y·Ŷ（像素图 `assets/cm_*.png`，`build/gen_cm.py`）、分布表的注意事项 |
| （旧说明） | — | 分布表读法：① Z 分布 ② t 分布（自由度变大时 t 值 → z 值）③ 卡方分布 ④ F 分布，附录自由度（为什么是样本数 − 1），判读的陷阱第一类与第二类错误（判定表 Y·Ŷ、标准线被突破的模拟实验、多重检验、错误发现率、检验力）以及分布表的注意事项。白底。可选择**一般说明 / 简单说明（研究室全员出动）** |

- 审阅记录：`review/persona_review.md`
- 重新生成：`build/`（用 `gen_data.py` 计算表格数值 → 用 `gen_cm.py` 生成判定表像素图 → 用 `gen_info.py` 生成每章开头的像素信息图（`assets/info_*.png`，同一张图也用作缩略图 `thumbs/ch_*.webp`，字体为 SIL OFL 许可的 `build/fonts/`）→ `build.py` 从 `tables.src.html` 一个文件生成目录和 7 个章节页面，并重新附上用语索引）
- 表格数值用 scipy 1.18.1 计算。

## 语言

本系列有韩文原版和 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。若以译本地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 封面插图提示词（第 2 篇，16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 版权

角色名称、设定与插图未经版权所有者安相善的许可不得使用。

文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 確率分布辞典と分布表研究室

確率分布21種の関係を3Dマップで見る辞典（1編）と、分布表の読み方・片側と両側の検定・仮説検定と信頼区間・第1種と第2種の誤り・検定力を扱う研究室解説（2編）です。2編はv2.0で、Z・t・χ²・Fの4表、付録 自由度、解釈の罠（第1種・第2種の誤り）の構成に組み直しました。

| 編 | ファイル | 内容 |
|---|---|---|
| 目次 | `index.html` | 二つの編への最初の画面 |
| 1編 | `dictionary.html` | 離散確率分布の世界と連続確率分布の世界に分けた3D関係マップ（分布ごとに3Dグラフ、二つの世界をつなぐ橋）、分布ごとの式・用途・Python呼び出し・生成AIプロンプト |
| 2編 目次 | `tables.html` | 章カード、研究室の仲間、言葉と記号、まとめ表（以前の `tables.html#table-z` のようなリンクは該当の章へ移ります） |
| 2編 第1章 | `table_z.html` | Z分布 |
| 2編 第2章 | `table_t.html` | t分布 — 自由度が大きくなるとtの値 → zの値 |
| 2編 第3章 | `table_chi2.html` | カイ二乗分布 |
| 2編 第4章 | `table_f.html` | F分布 |
| 2編 付録 | `appendix_df.html` | 自由度とは何か、なぜn − 1なのか（やさしい5段階） |
| 2編 罠 | `trap_errors.html` | 第1種・第2種の誤り、判定表Y・Ŷ（ピクセル図 `assets/cm_*.png`、`build/gen_cm.py`）、分布表の注意点 |
| （古い説明） | — | 分布表の読み方：① Z分布 ② t分布（自由度が大きくなるとtの値 → zの値） ③ カイ二乗分布 ④ F分布、付録 自由度（なぜ標本数 − 1なのか）、解釈の罠 第1種・第2種の誤り（判定表Y・Ŷ、基準が突破されるシミュレーション、多重検定、偽発見率、検定力）と分布表の注意点。白背景。**一般の説明 / やさしい説明（研究室の仲間総出演）**を選択 |

- レビュー記録：`review/persona_review.md`
- 作り直し：`build/`（`gen_data.py`で表の値を計算 → `gen_cm.py`で判定表のピクセル図 → `gen_info.py`で章ごとの冒頭ピクセルインフォグラフィック（`assets/info_*.png`、同じ図がサムネイル `thumbs/ch_*.webp`、フォントは SIL OFL の `build/fonts/`） → `build.py`が `tables.src.html` ひとつから目次と章ページ7つを作り、知識索引を付け直す）
- 表の値はscipy 1.18.1で計算しました。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 表紙画像のプロンプト（2編、16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 著作権

キャラクターの名前・設定・絵は著作権者のAhn Sangsunの許諾なしに使用できません。

文 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ehtimollik taqsimotlari lug‘ati va taqsimot jadvallari laboratoriyasi

21 ta ehtimollik taqsimotining munosabatini 3D xaritada ko‘rsatadigan lug‘at (1-qism) va taqsimot jadvallarini o‘qish, bir tomonlama va ikki tomonlama tekshiruv, gipoteza tekshiruvi va ishonch oralig‘i, 1-tur va 2-tur xatolar, quvvat haqida laboratoriya sharhi (2-qism). 2-qism v2.0 da Z·t·χ²·F to‘rt jadvali, erkinlik darajasi ilovasi, tahlil tuzoqlari (1-tur va 2-tur xatolar) tarkibi bilan qayta yozilgan.

| qism | Fayllar | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Ikki qismga birinchi sahifa |
| 1-qism | `dictionary.html` | Diskret taqsimotlar olami va uzluksiz taqsimotlar olami bo‘yicha 3D munosabatlar xaritasi (har bir taqsimot uchun 3D grafik, ikki olamni bog‘lovchi ko‘prik), taqsimotlar bo‘yicha formula, qo‘llanish, Python chaqiruvi, generativ AI promptlari |
| 2-qism mundarijasi | `tables.html` | Bob kartochkalari, laboratoriya a’zolari, so‘z va belgilar, xulosa jadvallari (eski `tables.html#table-z` kabi havolalar tegishli bobga o‘tadi) |
| 2-qism, 1-bob | `table_z.html` | Z-taqsimot |
| 2-qism, 2-bob | `table_t.html` | t taqsimoti — erkinlik darajasi oshsa t qiymati → z qiymati |
| 2-qism, 3-bob | `table_chi2.html` | Xi-kvadrat taqsimot |
| 2-qism, 4-bob | `table_f.html` | F-taqsimot |
| 2-qism, ilova | `appendix_df.html` | Erkinlik darajasi nima, nega n − 1 (oson 5 qadam) |
| 2-qism, tuzoqlar | `trap_errors.html` | 1-tur va 2-tur xatolar, bashorat jadvali Y·Ŷ (piksel rasm `assets/cm_*.png`, `build/gen_cm.py`), taqsimot jadvali ehtiyot choralari |
| (eski izoh) | — | Taqsimot jadvallarini o‘qish: ① Z taqsimoti ② t taqsimoti (erkinlik darajasi oshsa t qiymati → z qiymati) ③ χ² taqsimoti ④ F taqsimoti, ilova erkinlik darajasi (nega namuna soni − 1), tahlil tuzoqlari 1-tur va 2-tur xatolar (bashorat jadvali Y·Ŷ, chegara teshilishini ko‘rsatadigan simulyatsiya, ko‘p tekshiruv, yolg‘on kashfiyot darajasi, quvvat) va taqsimot jadvali ehtiyot choralari. Oq fon. **Umumiy izoh / oson izoh (laboratoriya a’zolari to‘liq)** tanlovi |

- Ko‘rib chiqish yozuvi: `review/persona_review.md`
- Qayta yaratish: `build/` (`gen_data.py` jadval qiymatlarini hisoblaydi → `gen_cm.py` bashorat jadvali piksel rasmlarini yaratadi → `gen_info.py` har bob boshidagi piksel infografikani yaratadi (`assets/info_*.png`, xuddi shu rasm kichik nusxa `thumbs/ch_*.webp`, shriftlar SIL OFL `build/fonts/`) → `build.py` bitta `tables.src.html` dan mundarija va 7 ta bob sahifasini yaratadi va lug‘at indeksini qayta ulaydi)
- Jadval qiymatlari scipy 1.18.1 bilan hisoblangan.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashri bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Muqova rasmi prompti (2-qism, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Mualliflik huquqi

Personajlarning ismlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Словарь распределений вероятности и лаборатория таблиц распределений

Словарь (часть 1) показывает связи 21 распределения вероятностей на 3D-карте, а лаборатория (часть 2) — как читать таблицы распределений, односторонний и двусторонний тесты, связь проверки гипотез и доверительных интервалов, ошибки I и II рода и мощность. Часть 2 в версии v2.0 переработана: четыре таблицы Z, t, χ², F, приложение о степенях свободы и ловушки интерпретации (ошибки I и II рода).

| часть | Файлы | Содержание |
|---|---|---|
| Оглавление | `index.html` | Главный экран двух частей |
| Часть 1 | `dictionary.html` | 3D-карта связей между миром дискретных и миром непрерывных распределений вероятностей (3D-график для каждого распределения, мост между двумя мирами), формулы, применение, вызовы на Python и промпты для генеративного ИИ по каждому распределению |
| Оглавление части 2 | `tables.html` | Карточки глав, сотрудники лаборатории, слова и обозначения, сводные таблицы (прежние ссылки вроде `tables.html#table-z` ведут на соответствующую главу) |
| Часть 2, глава 1 | `table_z.html` | Распределение Z |
| Часть 2, глава 2 | `table_t.html` | t-распределение — при росте степеней свободы значения t → значения z |
| Часть 2, глава 3 | `table_chi2.html` | Распределение хи-квадрат |
| Часть 2, глава 4 | `table_f.html` | F-распределение |
| Часть 2, приложение | `appendix_df.html` | Что такое степени свободы и почему n − 1 (5 простых шагов) |
| Часть 2, ловушки | `trap_errors.html` | Ошибки I и II рода, таблица решений Y·Ŷ (пиксельные картинки `assets/cm_*.png`, `build/gen_cm.py`), предостережения при работе с таблицами распределений |
| (старое описание) | — | Как читать таблицы распределений: ① распределение Z ② t-распределение (при росте степеней свободы значения t → значения z) ③ хи-квадрат ④ F, приложение о степенях свободы (почему число выборки минус 1), ловушки интерпретации: ошибки I и II рода (таблица решений Y·Ŷ, симуляция пробития границы, множественные проверки, доля ложных открытий, мощность) и предостережения при работе с таблицами. Белый фон. Выбор **обычного объяснения / простого объяснения (вся лаборатория)** |

- Протокол проверки: `review/persona_review.md`
- Пересборка: `build/` (`gen_data.py` вычисляет значения таблиц → `gen_cm.py` рисует пиксельные таблицы решений → `gen_info.py` создаёт для каждой главы пиксельную инфографику в начале (`assets/info_*.png`; та же картинка — миниатюра `thumbs/ch_*.webp`; шрифт — свободная лицензия SIL OFL `build/fonts/`) → `build.py` из одного `tables.src.html` создаёт оглавление и семь страниц глав и снова подключает указатель знаний)
- Значения таблиц вычислены с помощью scipy 1.18.1.

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Если вы открыли адрес языковой версии, она откроется как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Промпт для обложки (часть 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Авторские права

Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Từ điển phân phối xác suất và phòng nghiên cứu bảng phân phối

Từ điển (phần 1) là bản đồ 3D về quan hệ của 21 phân phối xác suất, và Phòng thí nghiệm (phần 2) là giải thích cách đọc bảng phân phối, kiểm định một phía và hai phía, kiểm định giả thuyết và khoảng tin cậy, sai lầm loại 1 và loại 2, độ mạnh. Phần 2 bản v2.0 được làm lại với bốn bảng Z·t·χ²·F, phụ lục bậc tự do và bẫy khi diễn giải (sai lầm loại 1·2).

| phần | Tệp | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Màn hình đầu đến hai phần |
| Phần 1 | `dictionary.html` | Bản đồ quan hệ 3D chia thành thế giới phân phối rời rạc và thế giới phân phối liên tục (mỗi phân phối có đồ thị 3D, cầu nối hai thế giới), công thức, công dụng, lời gọi Python và prompt AI tạo sinh cho từng phân phối |
| Mục lục phần 2 | `tables.html` | Thẻ chương, thành viên phòng thí nghiệm, lời và ký hiệu, bảng tổng hợp (liên kết cũ như `tables.html#table-z` sẽ chuyển đến chương tương ứng) |
| Phần 2 Chương 1 | `table_z.html` | Phân phối Z |
| Phần 2 Chương 2 | `table_t.html` | Phân phối t — khi bậc tự do tăng, giá trị t → giá trị z |
| Phần 2 Chương 3 | `table_chi2.html` | Phân phối χ² |
| Phần 2 Chương 4 | `table_f.html` | Phân phối F |
| Phần 2 Phụ lục | `appendix_df.html` | Bậc tự do là gì, vì sao là n − 1 (5 bước dễ hiểu) |
| Phần 2 Bẫy | `trap_errors.html` | Sai lầm loại 1·2, bảng phán đoán Y·Ŷ (hình pixel `assets/cm_*.png`, `build/gen_cm.py`), lưu ý khi đọc bảng phân phối |
| (Giải thích cũ) | — | Cách đọc bảng phân phối: ① Phân phối Z ② Phân phối t (khi bậc tự do tăng, giá trị t → giá trị z) ③ Phân phối chi-bình phương ④ Phân phối F, phụ lục bậc tự do (vì sao là cỡ mẫu − 1), bẫy khi diễn giải sai lầm loại 1·2 (bảng phán đoán Y·Ŷ, mô phỏng mốc bị vượt, kiểm định nhiều lần, tỷ lệ phát hiện sai, độ mạnh) và lưu ý khi đọc bảng phân phối. Nền trắng. Chọn **giải thích thường / giải thích dễ hiểu (cả phòng thí nghiệm)** |

- Ghi chép rà soát: `review/persona_review.md`
- Dựng lại: `build/` (`gen_data.py` tính giá trị bảng → `gen_cm.py` tạo hình pixel bảng phán đoán → `gen_info.py` tạo infographic pixel mở đầu từng chương (`assets/info_*.png`, cùng hình làm ảnh thu nhỏ `thumbs/ch_*.webp`, font SIL OFL `build/fonts/`) → `build.py` từ một file `tables.src.html` tạo mục lục và 7 trang chương rồi gắn lại từ điển)
- Giá trị bảng được tính bằng scipy 1.18.1.

## Ngôn ngữ

Bộ sách này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Prompt ảnh bìa (phần 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

Văn: Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Probability Distribution Dictionary and Distribution Table Lab

Part 1 is a dictionary that maps 21 probability distributions in a 3D map; Part 2 is a lab commentary on how to read distribution tables, one- vs. two-sided tests, hypothesis testing and confidence intervals, Type I and Type II errors, and power. Part 2 was reorganized in v2.0 into four tables (Z, t, χ², F), an appendix on degrees of freedom, and pitfalls of interpretation (Type I and II errors).

| part | Files | Content |
|---|---|---|
| Contents | `index.html` | Entrance to the two parts |
| Part 1 | `dictionary.html` | A 3D relationship map splitting the world of discrete probability distributions from the world of continuous ones (a 3D graph for each distribution, and bridges connecting the two worlds), plus formulas, uses, Python calls, and generative AI prompts for each distribution |
| Part 2 contents | `tables.html` | Chapter cards, lab members, terms and symbols, summary tables (old links like `tables.html#table-z` jump to the corresponding chapter) |
| Part 2, Chapter 1 | `table_z.html` | Z distribution |
| Part 2, Chapter 2 | `table_t.html` | t distribution — as degrees of freedom grow, t values → z values |
| Part 2, Chapter 3 | `table_chi2.html` | Chi-square distribution |
| Part 2, Chapter 4 | `table_f.html` | F distribution |
| Part 2, Appendix | `appendix_df.html` | What degrees of freedom are, and why n − 1 (an easy five steps) |
| Part 2, pitfalls | `trap_errors.html` | Type I and II errors, the confusion matrix Y·Ŷ (pixel figures `assets/cm_*.png`, `build/gen_cm.py`), cautions for distribution tables |
| (old description) | — | How to read distribution tables: ① Z distribution ② t distribution (as degrees of freedom grow, t values → z values) ③ Chi-square distribution ④ F distribution; appendix on degrees of freedom (why sample size − 1); pitfalls of interpretation: Type I and II errors (confusion matrix Y·Ŷ, simulation of the threshold being breached, multiple testing, false discovery rate, power), and cautions for distribution tables. White background. Choose **regular explanation / easy explanation (the whole lab gang)** |

- Review record: `review/persona_review.md`
- Rebuilding: `build/` (`gen_data.py` computes table values → `gen_cm.py` makes the pixel confusion-matrix figures → `gen_info.py` makes a pixel infographic for the opening of each chapter (`assets/info_*.png`; the same images serve as thumbnails `thumbs/ch_*.webp`; font is the SIL OFL-licensed `build/fonts/`) → `build.py` builds the contents page and seven chapter pages from the single `tables.src.html` and reattaches the knowledge index)
- Table values were computed with scipy 1.18.1.

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: when you first visit the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Cover image prompt (Part 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Probability Distribution Dictionary and Distribution Table Lab

Part 1 is a dictionary that maps 21 probability distributions in a 3D map; Part 2 is a lab commentary on how to read distribution tables, one- vs. two-sided tests, hypothesis testing and confidence intervals, Type I and Type II errors, and power. Part 2 was reorganized in v2.0 into four tables (Z, t, χ², F), an appendix on degrees of freedom, and pitfalls of interpretation (Type I and II errors).

| part | Files | Content |
|---|---|---|
| Contents | `index.html` | Entrance to the two parts |
| Part 1 | `dictionary.html` | A 3D relationship map splitting the world of discrete probability distributions from the world of continuous ones (a 3D graph for each distribution, and bridges connecting the two worlds), plus formulas, uses, Python calls, and generative AI prompts for each distribution |
| Part 2 contents | `tables.html` | Chapter cards, lab members, terms and symbols, summary tables (old links like `tables.html#table-z` jump to the corresponding chapter) |
| Part 2, Chapter 1 | `table_z.html` | Z distribution |
| Part 2, Chapter 2 | `table_t.html` | t distribution — as degrees of freedom grow, t values → z values |
| Part 2, Chapter 3 | `table_chi2.html` | Chi-square distribution |
| Part 2, Chapter 4 | `table_f.html` | F distribution |
| Part 2, Appendix | `appendix_df.html` | What degrees of freedom are, and why n − 1 (an easy five steps) |
| Part 2, pitfalls | `trap_errors.html` | Type I and II errors, the confusion matrix Y·Ŷ (pixel figures `assets/cm_*.png`, `build/gen_cm.py`), cautions for distribution tables |
| (old description) | — | How to read distribution tables: ① Z distribution ② t distribution (as degrees of freedom grow, t values → z values) ③ Chi-square distribution ④ F distribution; appendix on degrees of freedom (why sample size − 1); pitfalls of interpretation: Type I and II errors (confusion matrix Y·Ŷ, simulation of the threshold being breached, multiple testing, false discovery rate, power), and cautions for distribution tables. White background. Choose **regular explanation / easy explanation (the whole lab gang)** |

- Review record: `review/persona_review.md`
- Rebuilding: `build/` (`gen_data.py` computes table values → `gen_cm.py` makes the pixel confusion-matrix figures → `gen_info.py` makes a pixel infographic for the opening of each chapter (`assets/info_*.png`; the same images serve as thumbnails `thumbs/ch_*.webp`; font is the SIL OFL-licensed `build/fonts/`) → `build.py` builds the contents page and seven chapter pages from the single `tables.src.html` and reattaches the knowledge index)
- Table values were computed with scipy 1.18.1.

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: when you first visit the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Cover image prompt (Part 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 概率分布词典与分布表实验室

用三维地图看 21 种概率分布之间关系的词典（第 1 篇），以及讲解如何读分布表、单侧与双侧检验、假设检验与置信区间、第一类与第二类错误、检验力的研究室解说（第 2 篇）。第 2 篇在 v2.0 中重新编排为 Z、t、χ²、F 四张表、附录自由度、判读的陷阱（第一类与第二类错误）。

| 篇 | 文件 | 内容 |
|---|---|---|
| 目录 | `index.html` | 通往两篇的首页 |
| 第 1 篇 | `dictionary.html` | 把离散概率分布世界与连续概率分布世界分开的三维关系地图（每种分布都有三维图形，两个世界之间有桥梁）、各分布的公式、用途、Python 调用与生成式 AI 提示词 |
| 第 2 篇目录 | `tables.html` | 章卡片、研究室成员、用语与符号、总结表（以前的 `tables.html#table-z` 之类的链接会跳转到对应章节） |
| 第 2 篇第 1 章 | `table_z.html` | Z 分布 |
| 第 2 篇第 2 章 | `table_t.html` | t 分布——自由度变大时 t 值 → z 值 |
| 第 2 篇第 3 章 | `table_chi2.html` | 卡方分布 |
| 第 2 篇第 4 章 | `table_f.html` | F 分布 |
| 第 2 篇附录 | `appendix_df.html` | 什么是自由度，为什么是 n − 1（5 个简单步骤） |
| 第 2 篇陷阱 | `trap_errors.html` | 第一类与第二类错误、判定表 Y·Ŷ（像素图 `assets/cm_*.png`，`build/gen_cm.py`）、分布表的注意事项 |
| （旧说明） | — | 分布表读法：① Z 分布 ② t 分布（自由度变大时 t 值 → z 值）③ 卡方分布 ④ F 分布，附录自由度（为什么是样本数 − 1），判读的陷阱第一类与第二类错误（判定表 Y·Ŷ、标准线被突破的模拟实验、多重检验、错误发现率、检验力）以及分布表的注意事项。白底。可选择**一般说明 / 简单说明（研究室全员出动）** |

- 审阅记录：`review/persona_review.md`
- 重新生成：`build/`（用 `gen_data.py` 计算表格数值 → 用 `gen_cm.py` 生成判定表像素图 → 用 `gen_info.py` 生成每章开头的像素信息图（`assets/info_*.png`，同一张图也用作缩略图 `thumbs/ch_*.webp`，字体为 SIL OFL 许可的 `build/fonts/`）→ `build.py` 从 `tables.src.html` 一个文件生成目录和 7 个章节页面，并重新附上用语索引）
- 表格数值用 scipy 1.18.1 计算。

## 语言

本系列有韩文原版和 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。若以译本地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 封面插图提示词（第 2 篇，16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 版权

角色名称、设定与插图未经版权所有者安相善的许可不得使用。

文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 確率分布辞典と分布表研究室

確率分布21種の関係を3Dマップで見る辞典（1編）と、分布表の読み方・片側と両側の検定・仮説検定と信頼区間・第1種と第2種の誤り・検定力を扱う研究室解説（2編）です。2編はv2.0で、Z・t・χ²・Fの4表、付録 自由度、解釈の罠（第1種・第2種の誤り）の構成に組み直しました。

| 編 | ファイル | 内容 |
|---|---|---|
| 目次 | `index.html` | 二つの編への最初の画面 |
| 1編 | `dictionary.html` | 離散確率分布の世界と連続確率分布の世界に分けた3D関係マップ（分布ごとに3Dグラフ、二つの世界をつなぐ橋）、分布ごとの式・用途・Python呼び出し・生成AIプロンプト |
| 2編 目次 | `tables.html` | 章カード、研究室の仲間、言葉と記号、まとめ表（以前の `tables.html#table-z` のようなリンクは該当の章へ移ります） |
| 2編 第1章 | `table_z.html` | Z分布 |
| 2編 第2章 | `table_t.html` | t分布 — 自由度が大きくなるとtの値 → zの値 |
| 2編 第3章 | `table_chi2.html` | カイ二乗分布 |
| 2編 第4章 | `table_f.html` | F分布 |
| 2編 付録 | `appendix_df.html` | 自由度とは何か、なぜn − 1なのか（やさしい5段階） |
| 2編 罠 | `trap_errors.html` | 第1種・第2種の誤り、判定表Y・Ŷ（ピクセル図 `assets/cm_*.png`、`build/gen_cm.py`）、分布表の注意点 |
| （古い説明） | — | 分布表の読み方：① Z分布 ② t分布（自由度が大きくなるとtの値 → zの値） ③ カイ二乗分布 ④ F分布、付録 自由度（なぜ標本数 − 1なのか）、解釈の罠 第1種・第2種の誤り（判定表Y・Ŷ、基準が突破されるシミュレーション、多重検定、偽発見率、検定力）と分布表の注意点。白背景。**一般の説明 / やさしい説明（研究室の仲間総出演）**を選択 |

- レビュー記録：`review/persona_review.md`
- 作り直し：`build/`（`gen_data.py`で表の値を計算 → `gen_cm.py`で判定表のピクセル図 → `gen_info.py`で章ごとの冒頭ピクセルインフォグラフィック（`assets/info_*.png`、同じ図がサムネイル `thumbs/ch_*.webp`、フォントは SIL OFL の `build/fonts/`） → `build.py`が `tables.src.html` ひとつから目次と章ページ7つを作り、知識索引を付け直す）
- 表の値はscipy 1.18.1で計算しました。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 表紙画像のプロンプト（2編、16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 著作権

キャラクターの名前・設定・絵は著作権者のAhn Sangsunの許諾なしに使用できません。

文 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ehtimollik taqsimotlari lug‘ati va taqsimot jadvallari laboratoriyasi

21 ta ehtimollik taqsimotining munosabatini 3D xaritada ko‘rsatadigan lug‘at (1-qism) va taqsimot jadvallarini o‘qish, bir tomonlama va ikki tomonlama tekshiruv, gipoteza tekshiruvi va ishonch oralig‘i, 1-tur va 2-tur xatolar, quvvat haqida laboratoriya sharhi (2-qism). 2-qism v2.0 da Z·t·χ²·F to‘rt jadvali, erkinlik darajasi ilovasi, tahlil tuzoqlari (1-tur va 2-tur xatolar) tarkibi bilan qayta yozilgan.

| qism | Fayllar | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Ikki qismga birinchi sahifa |
| 1-qism | `dictionary.html` | Diskret taqsimotlar olami va uzluksiz taqsimotlar olami bo‘yicha 3D munosabatlar xaritasi (har bir taqsimot uchun 3D grafik, ikki olamni bog‘lovchi ko‘prik), taqsimotlar bo‘yicha formula, qo‘llanish, Python chaqiruvi, generativ AI promptlari |
| 2-qism mundarijasi | `tables.html` | Bob kartochkalari, laboratoriya a’zolari, so‘z va belgilar, xulosa jadvallari (eski `tables.html#table-z` kabi havolalar tegishli bobga o‘tadi) |
| 2-qism, 1-bob | `table_z.html` | Z-taqsimot |
| 2-qism, 2-bob | `table_t.html` | t taqsimoti — erkinlik darajasi oshsa t qiymati → z qiymati |
| 2-qism, 3-bob | `table_chi2.html` | Xi-kvadrat taqsimot |
| 2-qism, 4-bob | `table_f.html` | F-taqsimot |
| 2-qism, ilova | `appendix_df.html` | Erkinlik darajasi nima, nega n − 1 (oson 5 qadam) |
| 2-qism, tuzoqlar | `trap_errors.html` | 1-tur va 2-tur xatolar, bashorat jadvali Y·Ŷ (piksel rasm `assets/cm_*.png`, `build/gen_cm.py`), taqsimot jadvali ehtiyot choralari |
| (eski izoh) | — | Taqsimot jadvallarini o‘qish: ① Z taqsimoti ② t taqsimoti (erkinlik darajasi oshsa t qiymati → z qiymati) ③ χ² taqsimoti ④ F taqsimoti, ilova erkinlik darajasi (nega namuna soni − 1), tahlil tuzoqlari 1-tur va 2-tur xatolar (bashorat jadvali Y·Ŷ, chegara teshilishini ko‘rsatadigan simulyatsiya, ko‘p tekshiruv, yolg‘on kashfiyot darajasi, quvvat) va taqsimot jadvali ehtiyot choralari. Oq fon. **Umumiy izoh / oson izoh (laboratoriya a’zolari to‘liq)** tanlovi |

- Ko‘rib chiqish yozuvi: `review/persona_review.md`
- Qayta yaratish: `build/` (`gen_data.py` jadval qiymatlarini hisoblaydi → `gen_cm.py` bashorat jadvali piksel rasmlarini yaratadi → `gen_info.py` har bob boshidagi piksel infografikani yaratadi (`assets/info_*.png`, xuddi shu rasm kichik nusxa `thumbs/ch_*.webp`, shriftlar SIL OFL `build/fonts/`) → `build.py` bitta `tables.src.html` dan mundarija va 7 ta bob sahifasini yaratadi va lug‘at indeksini qayta ulaydi)
- Jadval qiymatlari scipy 1.18.1 bilan hisoblangan.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashri bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Muqova rasmi prompti (2-qism, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Mualliflik huquqi

Personajlarning ismlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Словарь распределений вероятности и лаборатория таблиц распределений

Словарь (часть 1) показывает связи 21 распределения вероятностей на 3D-карте, а лаборатория (часть 2) — как читать таблицы распределений, односторонний и двусторонний тесты, связь проверки гипотез и доверительных интервалов, ошибки I и II рода и мощность. Часть 2 в версии v2.0 переработана: четыре таблицы Z, t, χ², F, приложение о степенях свободы и ловушки интерпретации (ошибки I и II рода).

| часть | Файлы | Содержание |
|---|---|---|
| Оглавление | `index.html` | Главный экран двух частей |
| Часть 1 | `dictionary.html` | 3D-карта связей между миром дискретных и миром непрерывных распределений вероятностей (3D-график для каждого распределения, мост между двумя мирами), формулы, применение, вызовы на Python и промпты для генеративного ИИ по каждому распределению |
| Оглавление части 2 | `tables.html` | Карточки глав, сотрудники лаборатории, слова и обозначения, сводные таблицы (прежние ссылки вроде `tables.html#table-z` ведут на соответствующую главу) |
| Часть 2, глава 1 | `table_z.html` | Распределение Z |
| Часть 2, глава 2 | `table_t.html` | t-распределение — при росте степеней свободы значения t → значения z |
| Часть 2, глава 3 | `table_chi2.html` | Распределение хи-квадрат |
| Часть 2, глава 4 | `table_f.html` | F-распределение |
| Часть 2, приложение | `appendix_df.html` | Что такое степени свободы и почему n − 1 (5 простых шагов) |
| Часть 2, ловушки | `trap_errors.html` | Ошибки I и II рода, таблица решений Y·Ŷ (пиксельные картинки `assets/cm_*.png`, `build/gen_cm.py`), предостережения при работе с таблицами распределений |
| (старое описание) | — | Как читать таблицы распределений: ① распределение Z ② t-распределение (при росте степеней свободы значения t → значения z) ③ хи-квадрат ④ F, приложение о степенях свободы (почему число выборки минус 1), ловушки интерпретации: ошибки I и II рода (таблица решений Y·Ŷ, симуляция пробития границы, множественные проверки, доля ложных открытий, мощность) и предостережения при работе с таблицами. Белый фон. Выбор **обычного объяснения / простого объяснения (вся лаборатория)** |

- Протокол проверки: `review/persona_review.md`
- Пересборка: `build/` (`gen_data.py` вычисляет значения таблиц → `gen_cm.py` рисует пиксельные таблицы решений → `gen_info.py` создаёт для каждой главы пиксельную инфографику в начале (`assets/info_*.png`; та же картинка — миниатюра `thumbs/ch_*.webp`; шрифт — свободная лицензия SIL OFL `build/fonts/`) → `build.py` из одного `tables.src.html` создаёт оглавление и семь страниц глав и снова подключает указатель знаний)
- Значения таблиц вычислены с помощью scipy 1.18.1.

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Если вы открыли адрес языковой версии, она откроется как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Промпт для обложки (часть 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Авторские права

Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Từ điển phân phối xác suất và phòng nghiên cứu bảng phân phối

Từ điển (phần 1) là bản đồ 3D về quan hệ của 21 phân phối xác suất, và Phòng thí nghiệm (phần 2) là giải thích cách đọc bảng phân phối, kiểm định một phía và hai phía, kiểm định giả thuyết và khoảng tin cậy, sai lầm loại 1 và loại 2, độ mạnh. Phần 2 bản v2.0 được làm lại với bốn bảng Z·t·χ²·F, phụ lục bậc tự do và bẫy khi diễn giải (sai lầm loại 1·2).

| phần | Tệp | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Màn hình đầu đến hai phần |
| Phần 1 | `dictionary.html` | Bản đồ quan hệ 3D chia thành thế giới phân phối rời rạc và thế giới phân phối liên tục (mỗi phân phối có đồ thị 3D, cầu nối hai thế giới), công thức, công dụng, lời gọi Python và prompt AI tạo sinh cho từng phân phối |
| Mục lục phần 2 | `tables.html` | Thẻ chương, thành viên phòng thí nghiệm, lời và ký hiệu, bảng tổng hợp (liên kết cũ như `tables.html#table-z` sẽ chuyển đến chương tương ứng) |
| Phần 2 Chương 1 | `table_z.html` | Phân phối Z |
| Phần 2 Chương 2 | `table_t.html` | Phân phối t — khi bậc tự do tăng, giá trị t → giá trị z |
| Phần 2 Chương 3 | `table_chi2.html` | Phân phối χ² |
| Phần 2 Chương 4 | `table_f.html` | Phân phối F |
| Phần 2 Phụ lục | `appendix_df.html` | Bậc tự do là gì, vì sao là n − 1 (5 bước dễ hiểu) |
| Phần 2 Bẫy | `trap_errors.html` | Sai lầm loại 1·2, bảng phán đoán Y·Ŷ (hình pixel `assets/cm_*.png`, `build/gen_cm.py`), lưu ý khi đọc bảng phân phối |
| (Giải thích cũ) | — | Cách đọc bảng phân phối: ① Phân phối Z ② Phân phối t (khi bậc tự do tăng, giá trị t → giá trị z) ③ Phân phối chi-bình phương ④ Phân phối F, phụ lục bậc tự do (vì sao là cỡ mẫu − 1), bẫy khi diễn giải sai lầm loại 1·2 (bảng phán đoán Y·Ŷ, mô phỏng mốc bị vượt, kiểm định nhiều lần, tỷ lệ phát hiện sai, độ mạnh) và lưu ý khi đọc bảng phân phối. Nền trắng. Chọn **giải thích thường / giải thích dễ hiểu (cả phòng thí nghiệm)** |

- Ghi chép rà soát: `review/persona_review.md`
- Dựng lại: `build/` (`gen_data.py` tính giá trị bảng → `gen_cm.py` tạo hình pixel bảng phán đoán → `gen_info.py` tạo infographic pixel mở đầu từng chương (`assets/info_*.png`, cùng hình làm ảnh thu nhỏ `thumbs/ch_*.webp`, font SIL OFL `build/fonts/`) → `build.py` từ một file `tables.src.html` tạo mục lục và 7 trang chương rồi gắn lại từ điển)
- Giá trị bảng được tính bằng scipy 1.18.1.

## Ngôn ngữ

Bộ sách này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Prompt ảnh bìa (phần 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

Văn: Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 概率分布词典与分布表实验室

用三维地图看 21 种概率分布之间关系的词典（第 1 篇），以及讲解如何读分布表、单侧与双侧检验、假设检验与置信区间、第一类与第二类错误、检验力的研究室解说（第 2 篇）。第 2 篇在 v2.0 中重新编排为 Z、t、χ²、F 四张表、附录自由度、判读的陷阱（第一类与第二类错误）。

| 篇 | 文件 | 内容 |
|---|---|---|
| 目录 | `index.html` | 通往两篇的首页 |
| 第 1 篇 | `dictionary.html` | 把离散概率分布世界与连续概率分布世界分开的三维关系地图（每种分布都有三维图形，两个世界之间有桥梁）、各分布的公式、用途、Python 调用与生成式 AI 提示词 |
| 第 2 篇目录 | `tables.html` | 章卡片、研究室成员、用语与符号、总结表（以前的 `tables.html#table-z` 之类的链接会跳转到对应章节） |
| 第 2 篇第 1 章 | `table_z.html` | Z 分布 |
| 第 2 篇第 2 章 | `table_t.html` | t 分布——自由度变大时 t 值 → z 值 |
| 第 2 篇第 3 章 | `table_chi2.html` | 卡方分布 |
| 第 2 篇第 4 章 | `table_f.html` | F 分布 |
| 第 2 篇附录 | `appendix_df.html` | 什么是自由度，为什么是 n − 1（5 个简单步骤） |
| 第 2 篇陷阱 | `trap_errors.html` | 第一类与第二类错误、判定表 Y·Ŷ（像素图 `assets/cm_*.png`，`build/gen_cm.py`）、分布表的注意事项 |
| （旧说明） | — | 分布表读法：① Z 分布 ② t 分布（自由度变大时 t 值 → z 值）③ 卡方分布 ④ F 分布，附录自由度（为什么是样本数 − 1），判读的陷阱第一类与第二类错误（判定表 Y·Ŷ、标准线被突破的模拟实验、多重检验、错误发现率、检验力）以及分布表的注意事项。白底。可选择**一般说明 / 简单说明（研究室全员出动）** |

- 审阅记录：`review/persona_review.md`
- 重新生成：`build/`（用 `gen_data.py` 计算表格数值 → 用 `gen_cm.py` 生成判定表像素图 → 用 `gen_info.py` 生成每章开头的像素信息图（`assets/info_*.png`，同一张图也用作缩略图 `thumbs/ch_*.webp`，字体为 SIL OFL 许可的 `build/fonts/`）→ `build.py` 从 `tables.src.html` 一个文件生成目录和 7 个章节页面，并重新附上用语索引）
- 表格数值用 scipy 1.18.1 计算。

## 语言

本系列有韩文原版和 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。若以译本地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 封面插图提示词（第 2 篇，16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 版权

角色名称、设定与插图未经版权所有者安相善的许可不得使用。

文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Probability Distribution Dictionary and Distribution Table Lab

Part 1 is a dictionary that maps 21 probability distributions in a 3D map; Part 2 is a lab commentary on how to read distribution tables, one- vs. two-sided tests, hypothesis testing and confidence intervals, Type I and Type II errors, and power. Part 2 was reorganized in v2.0 into four tables (Z, t, χ², F), an appendix on degrees of freedom, and pitfalls of interpretation (Type I and II errors).

| part | Files | Content |
|---|---|---|
| Contents | `index.html` | Entrance to the two parts |
| Part 1 | `dictionary.html` | A 3D relationship map splitting the world of discrete probability distributions from the world of continuous ones (a 3D graph for each distribution, and bridges connecting the two worlds), plus formulas, uses, Python calls, and generative AI prompts for each distribution |
| Part 2 contents | `tables.html` | Chapter cards, lab members, terms and symbols, summary tables (old links like `tables.html#table-z` jump to the corresponding chapter) |
| Part 2, Chapter 1 | `table_z.html` | Z distribution |
| Part 2, Chapter 2 | `table_t.html` | t distribution — as degrees of freedom grow, t values → z values |
| Part 2, Chapter 3 | `table_chi2.html` | Chi-square distribution |
| Part 2, Chapter 4 | `table_f.html` | F distribution |
| Part 2, Appendix | `appendix_df.html` | What degrees of freedom are, and why n − 1 (an easy five steps) |
| Part 2, pitfalls | `trap_errors.html` | Type I and II errors, the confusion matrix Y·Ŷ (pixel figures `assets/cm_*.png`, `build/gen_cm.py`), cautions for distribution tables |
| (old description) | — | How to read distribution tables: ① Z distribution ② t distribution (as degrees of freedom grow, t values → z values) ③ Chi-square distribution ④ F distribution; appendix on degrees of freedom (why sample size − 1); pitfalls of interpretation: Type I and II errors (confusion matrix Y·Ŷ, simulation of the threshold being breached, multiple testing, false discovery rate, power), and cautions for distribution tables. White background. Choose **regular explanation / easy explanation (the whole lab gang)** |

- Review record: `review/persona_review.md`
- Rebuilding: `build/` (`gen_data.py` computes table values → `gen_cm.py` makes the pixel confusion-matrix figures → `gen_info.py` makes a pixel infographic for the opening of each chapter (`assets/info_*.png`; the same images serve as thumbnails `thumbs/ch_*.webp`; font is the SIL OFL-licensed `build/fonts/`) → `build.py` builds the contents page and seven chapter pages from the single `tables.src.html` and reattaches the knowledge index)
- Table values were computed with scipy 1.18.1.

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: when you first visit the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Cover image prompt (Part 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 概率分布词典与分布表实验室

用三维地图看 21 种概率分布之间关系的词典（第 1 篇），以及讲解如何读分布表、单侧与双侧检验、假设检验与置信区间、第一类与第二类错误、检验力的研究室解说（第 2 篇）。第 2 篇在 v2.0 中重新编排为 Z、t、χ²、F 四张表、附录自由度、判读的陷阱（第一类与第二类错误）。

| 篇 | 文件 | 内容 |
|---|---|---|
| 目录 | `index.html` | 通往两篇的首页 |
| 第 1 篇 | `dictionary.html` | 把离散概率分布世界与连续概率分布世界分开的三维关系地图（每种分布都有三维图形，两个世界之间有桥梁）、各分布的公式、用途、Python 调用与生成式 AI 提示词 |
| 第 2 篇目录 | `tables.html` | 章卡片、研究室成员、用语与符号、总结表（以前的 `tables.html#table-z` 之类的链接会跳转到对应章节） |
| 第 2 篇第 1 章 | `table_z.html` | Z 分布 |
| 第 2 篇第 2 章 | `table_t.html` | t 分布——自由度变大时 t 值 → z 值 |
| 第 2 篇第 3 章 | `table_chi2.html` | 卡方分布 |
| 第 2 篇第 4 章 | `table_f.html` | F 分布 |
| 第 2 篇附录 | `appendix_df.html` | 什么是自由度，为什么是 n − 1（5 个简单步骤） |
| 第 2 篇陷阱 | `trap_errors.html` | 第一类与第二类错误、判定表 Y·Ŷ（像素图 `assets/cm_*.png`，`build/gen_cm.py`）、分布表的注意事项 |
| （旧说明） | — | 分布表读法：① Z 分布 ② t 分布（自由度变大时 t 值 → z 值）③ 卡方分布 ④ F 分布，附录自由度（为什么是样本数 − 1），判读的陷阱第一类与第二类错误（判定表 Y·Ŷ、标准线被突破的模拟实验、多重检验、错误发现率、检验力）以及分布表的注意事项。白底。可选择**一般说明 / 简单说明（研究室全员出动）** |

- 审阅记录：`review/persona_review.md`
- 重新生成：`build/`（用 `gen_data.py` 计算表格数值 → 用 `gen_cm.py` 生成判定表像素图 → 用 `gen_info.py` 生成每章开头的像素信息图（`assets/info_*.png`，同一张图也用作缩略图 `thumbs/ch_*.webp`，字体为 SIL OFL 许可的 `build/fonts/`）→ `build.py` 从 `tables.src.html` 一个文件生成目录和 7 个章节页面，并重新附上用语索引）
- 表格数值用 scipy 1.18.1 计算。

## 语言

本系列有韩文原版和 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。若以译本地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 封面插图提示词（第 2 篇，16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 版权

角色名称、设定与插图未经版权所有者安相善的许可不得使用。

文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 確率分布辞典と分布表研究室

確率分布21種の関係を3Dマップで見る辞典（1編）と、分布表の読み方・片側と両側の検定・仮説検定と信頼区間・第1種と第2種の誤り・検定力を扱う研究室解説（2編）です。2編はv2.0で、Z・t・χ²・Fの4表、付録 自由度、解釈の罠（第1種・第2種の誤り）の構成に組み直しました。

| 編 | ファイル | 内容 |
|---|---|---|
| 目次 | `index.html` | 二つの編への最初の画面 |
| 1編 | `dictionary.html` | 離散確率分布の世界と連続確率分布の世界に分けた3D関係マップ（分布ごとに3Dグラフ、二つの世界をつなぐ橋）、分布ごとの式・用途・Python呼び出し・生成AIプロンプト |
| 2編 目次 | `tables.html` | 章カード、研究室の仲間、言葉と記号、まとめ表（以前の `tables.html#table-z` のようなリンクは該当の章へ移ります） |
| 2編 第1章 | `table_z.html` | Z分布 |
| 2編 第2章 | `table_t.html` | t分布 — 自由度が大きくなるとtの値 → zの値 |
| 2編 第3章 | `table_chi2.html` | カイ二乗分布 |
| 2編 第4章 | `table_f.html` | F分布 |
| 2編 付録 | `appendix_df.html` | 自由度とは何か、なぜn − 1なのか（やさしい5段階） |
| 2編 罠 | `trap_errors.html` | 第1種・第2種の誤り、判定表Y・Ŷ（ピクセル図 `assets/cm_*.png`、`build/gen_cm.py`）、分布表の注意点 |
| （古い説明） | — | 分布表の読み方：① Z分布 ② t分布（自由度が大きくなるとtの値 → zの値） ③ カイ二乗分布 ④ F分布、付録 自由度（なぜ標本数 − 1なのか）、解釈の罠 第1種・第2種の誤り（判定表Y・Ŷ、基準が突破されるシミュレーション、多重検定、偽発見率、検定力）と分布表の注意点。白背景。**一般の説明 / やさしい説明（研究室の仲間総出演）**を選択 |

- レビュー記録：`review/persona_review.md`
- 作り直し：`build/`（`gen_data.py`で表の値を計算 → `gen_cm.py`で判定表のピクセル図 → `gen_info.py`で章ごとの冒頭ピクセルインフォグラフィック（`assets/info_*.png`、同じ図がサムネイル `thumbs/ch_*.webp`、フォントは SIL OFL の `build/fonts/`） → `build.py`が `tables.src.html` ひとつから目次と章ページ7つを作り、知識索引を付け直す）
- 表の値はscipy 1.18.1で計算しました。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 表紙画像のプロンプト（2編、16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 著作権

キャラクターの名前・設定・絵は著作権者のAhn Sangsunの許諾なしに使用できません。

文 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ehtimollik taqsimotlari lug‘ati va taqsimot jadvallari laboratoriyasi

21 ta ehtimollik taqsimotining munosabatini 3D xaritada ko‘rsatadigan lug‘at (1-qism) va taqsimot jadvallarini o‘qish, bir tomonlama va ikki tomonlama tekshiruv, gipoteza tekshiruvi va ishonch oralig‘i, 1-tur va 2-tur xatolar, quvvat haqida laboratoriya sharhi (2-qism). 2-qism v2.0 da Z·t·χ²·F to‘rt jadvali, erkinlik darajasi ilovasi, tahlil tuzoqlari (1-tur va 2-tur xatolar) tarkibi bilan qayta yozilgan.

| qism | Fayllar | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Ikki qismga birinchi sahifa |
| 1-qism | `dictionary.html` | Diskret taqsimotlar olami va uzluksiz taqsimotlar olami bo‘yicha 3D munosabatlar xaritasi (har bir taqsimot uchun 3D grafik, ikki olamni bog‘lovchi ko‘prik), taqsimotlar bo‘yicha formula, qo‘llanish, Python chaqiruvi, generativ AI promptlari |
| 2-qism mundarijasi | `tables.html` | Bob kartochkalari, laboratoriya a’zolari, so‘z va belgilar, xulosa jadvallari (eski `tables.html#table-z` kabi havolalar tegishli bobga o‘tadi) |
| 2-qism, 1-bob | `table_z.html` | Z-taqsimot |
| 2-qism, 2-bob | `table_t.html` | t taqsimoti — erkinlik darajasi oshsa t qiymati → z qiymati |
| 2-qism, 3-bob | `table_chi2.html` | Xi-kvadrat taqsimot |
| 2-qism, 4-bob | `table_f.html` | F-taqsimot |
| 2-qism, ilova | `appendix_df.html` | Erkinlik darajasi nima, nega n − 1 (oson 5 qadam) |
| 2-qism, tuzoqlar | `trap_errors.html` | 1-tur va 2-tur xatolar, bashorat jadvali Y·Ŷ (piksel rasm `assets/cm_*.png`, `build/gen_cm.py`), taqsimot jadvali ehtiyot choralari |
| (eski izoh) | — | Taqsimot jadvallarini o‘qish: ① Z taqsimoti ② t taqsimoti (erkinlik darajasi oshsa t qiymati → z qiymati) ③ χ² taqsimoti ④ F taqsimoti, ilova erkinlik darajasi (nega namuna soni − 1), tahlil tuzoqlari 1-tur va 2-tur xatolar (bashorat jadvali Y·Ŷ, chegara teshilishini ko‘rsatadigan simulyatsiya, ko‘p tekshiruv, yolg‘on kashfiyot darajasi, quvvat) va taqsimot jadvali ehtiyot choralari. Oq fon. **Umumiy izoh / oson izoh (laboratoriya a’zolari to‘liq)** tanlovi |

- Ko‘rib chiqish yozuvi: `review/persona_review.md`
- Qayta yaratish: `build/` (`gen_data.py` jadval qiymatlarini hisoblaydi → `gen_cm.py` bashorat jadvali piksel rasmlarini yaratadi → `gen_info.py` har bob boshidagi piksel infografikani yaratadi (`assets/info_*.png`, xuddi shu rasm kichik nusxa `thumbs/ch_*.webp`, shriftlar SIL OFL `build/fonts/`) → `build.py` bitta `tables.src.html` dan mundarija va 7 ta bob sahifasini yaratadi va lug‘at indeksini qayta ulaydi)
- Jadval qiymatlari scipy 1.18.1 bilan hisoblangan.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashri bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Muqova rasmi prompti (2-qism, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Mualliflik huquqi

Personajlarning ismlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Словарь распределений вероятности и лаборатория таблиц распределений

Словарь (часть 1) показывает связи 21 распределения вероятностей на 3D-карте, а лаборатория (часть 2) — как читать таблицы распределений, односторонний и двусторонний тесты, связь проверки гипотез и доверительных интервалов, ошибки I и II рода и мощность. Часть 2 в версии v2.0 переработана: четыре таблицы Z, t, χ², F, приложение о степенях свободы и ловушки интерпретации (ошибки I и II рода).

| часть | Файлы | Содержание |
|---|---|---|
| Оглавление | `index.html` | Главный экран двух частей |
| Часть 1 | `dictionary.html` | 3D-карта связей между миром дискретных и миром непрерывных распределений вероятностей (3D-график для каждого распределения, мост между двумя мирами), формулы, применение, вызовы на Python и промпты для генеративного ИИ по каждому распределению |
| Оглавление части 2 | `tables.html` | Карточки глав, сотрудники лаборатории, слова и обозначения, сводные таблицы (прежние ссылки вроде `tables.html#table-z` ведут на соответствующую главу) |
| Часть 2, глава 1 | `table_z.html` | Распределение Z |
| Часть 2, глава 2 | `table_t.html` | t-распределение — при росте степеней свободы значения t → значения z |
| Часть 2, глава 3 | `table_chi2.html` | Распределение хи-квадрат |
| Часть 2, глава 4 | `table_f.html` | F-распределение |
| Часть 2, приложение | `appendix_df.html` | Что такое степени свободы и почему n − 1 (5 простых шагов) |
| Часть 2, ловушки | `trap_errors.html` | Ошибки I и II рода, таблица решений Y·Ŷ (пиксельные картинки `assets/cm_*.png`, `build/gen_cm.py`), предостережения при работе с таблицами распределений |
| (старое описание) | — | Как читать таблицы распределений: ① распределение Z ② t-распределение (при росте степеней свободы значения t → значения z) ③ хи-квадрат ④ F, приложение о степенях свободы (почему число выборки минус 1), ловушки интерпретации: ошибки I и II рода (таблица решений Y·Ŷ, симуляция пробития границы, множественные проверки, доля ложных открытий, мощность) и предостережения при работе с таблицами. Белый фон. Выбор **обычного объяснения / простого объяснения (вся лаборатория)** |

- Протокол проверки: `review/persona_review.md`
- Пересборка: `build/` (`gen_data.py` вычисляет значения таблиц → `gen_cm.py` рисует пиксельные таблицы решений → `gen_info.py` создаёт для каждой главы пиксельную инфографику в начале (`assets/info_*.png`; та же картинка — миниатюра `thumbs/ch_*.webp`; шрифт — свободная лицензия SIL OFL `build/fonts/`) → `build.py` из одного `tables.src.html` создаёт оглавление и семь страниц глав и снова подключает указатель знаний)
- Значения таблиц вычислены с помощью scipy 1.18.1.

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Если вы открыли адрес языковой версии, она откроется как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Промпт для обложки (часть 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Авторские права

Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Từ điển phân phối xác suất và phòng nghiên cứu bảng phân phối

Từ điển (phần 1) là bản đồ 3D về quan hệ của 21 phân phối xác suất, và Phòng thí nghiệm (phần 2) là giải thích cách đọc bảng phân phối, kiểm định một phía và hai phía, kiểm định giả thuyết và khoảng tin cậy, sai lầm loại 1 và loại 2, độ mạnh. Phần 2 bản v2.0 được làm lại với bốn bảng Z·t·χ²·F, phụ lục bậc tự do và bẫy khi diễn giải (sai lầm loại 1·2).

| phần | Tệp | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Màn hình đầu đến hai phần |
| Phần 1 | `dictionary.html` | Bản đồ quan hệ 3D chia thành thế giới phân phối rời rạc và thế giới phân phối liên tục (mỗi phân phối có đồ thị 3D, cầu nối hai thế giới), công thức, công dụng, lời gọi Python và prompt AI tạo sinh cho từng phân phối |
| Mục lục phần 2 | `tables.html` | Thẻ chương, thành viên phòng thí nghiệm, lời và ký hiệu, bảng tổng hợp (liên kết cũ như `tables.html#table-z` sẽ chuyển đến chương tương ứng) |
| Phần 2 Chương 1 | `table_z.html` | Phân phối Z |
| Phần 2 Chương 2 | `table_t.html` | Phân phối t — khi bậc tự do tăng, giá trị t → giá trị z |
| Phần 2 Chương 3 | `table_chi2.html` | Phân phối χ² |
| Phần 2 Chương 4 | `table_f.html` | Phân phối F |
| Phần 2 Phụ lục | `appendix_df.html` | Bậc tự do là gì, vì sao là n − 1 (5 bước dễ hiểu) |
| Phần 2 Bẫy | `trap_errors.html` | Sai lầm loại 1·2, bảng phán đoán Y·Ŷ (hình pixel `assets/cm_*.png`, `build/gen_cm.py`), lưu ý khi đọc bảng phân phối |
| (Giải thích cũ) | — | Cách đọc bảng phân phối: ① Phân phối Z ② Phân phối t (khi bậc tự do tăng, giá trị t → giá trị z) ③ Phân phối chi-bình phương ④ Phân phối F, phụ lục bậc tự do (vì sao là cỡ mẫu − 1), bẫy khi diễn giải sai lầm loại 1·2 (bảng phán đoán Y·Ŷ, mô phỏng mốc bị vượt, kiểm định nhiều lần, tỷ lệ phát hiện sai, độ mạnh) và lưu ý khi đọc bảng phân phối. Nền trắng. Chọn **giải thích thường / giải thích dễ hiểu (cả phòng thí nghiệm)** |

- Ghi chép rà soát: `review/persona_review.md`
- Dựng lại: `build/` (`gen_data.py` tính giá trị bảng → `gen_cm.py` tạo hình pixel bảng phán đoán → `gen_info.py` tạo infographic pixel mở đầu từng chương (`assets/info_*.png`, cùng hình làm ảnh thu nhỏ `thumbs/ch_*.webp`, font SIL OFL `build/fonts/`) → `build.py` từ một file `tables.src.html` tạo mục lục và 7 trang chương rồi gắn lại từ điển)
- Giá trị bảng được tính bằng scipy 1.18.1.

## Ngôn ngữ

Bộ sách này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Prompt ảnh bìa (phần 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

Văn: Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 確率分布辞典と分布表研究室

確率分布21種の関係を3Dマップで見る辞典（1編）と、分布表の読み方・片側と両側の検定・仮説検定と信頼区間・第1種と第2種の誤り・検定力を扱う研究室解説（2編）です。2編はv2.0で、Z・t・χ²・Fの4表、付録 自由度、解釈の罠（第1種・第2種の誤り）の構成に組み直しました。

| 編 | ファイル | 内容 |
|---|---|---|
| 目次 | `index.html` | 二つの編への最初の画面 |
| 1編 | `dictionary.html` | 離散確率分布の世界と連続確率分布の世界に分けた3D関係マップ（分布ごとに3Dグラフ、二つの世界をつなぐ橋）、分布ごとの式・用途・Python呼び出し・生成AIプロンプト |
| 2編 目次 | `tables.html` | 章カード、研究室の仲間、言葉と記号、まとめ表（以前の `tables.html#table-z` のようなリンクは該当の章へ移ります） |
| 2編 第1章 | `table_z.html` | Z分布 |
| 2編 第2章 | `table_t.html` | t分布 — 自由度が大きくなるとtの値 → zの値 |
| 2編 第3章 | `table_chi2.html` | カイ二乗分布 |
| 2編 第4章 | `table_f.html` | F分布 |
| 2編 付録 | `appendix_df.html` | 自由度とは何か、なぜn − 1なのか（やさしい5段階） |
| 2編 罠 | `trap_errors.html` | 第1種・第2種の誤り、判定表Y・Ŷ（ピクセル図 `assets/cm_*.png`、`build/gen_cm.py`）、分布表の注意点 |
| （古い説明） | — | 分布表の読み方：① Z分布 ② t分布（自由度が大きくなるとtの値 → zの値） ③ カイ二乗分布 ④ F分布、付録 自由度（なぜ標本数 − 1なのか）、解釈の罠 第1種・第2種の誤り（判定表Y・Ŷ、基準が突破されるシミュレーション、多重検定、偽発見率、検定力）と分布表の注意点。白背景。**一般の説明 / やさしい説明（研究室の仲間総出演）**を選択 |

- レビュー記録：`review/persona_review.md`
- 作り直し：`build/`（`gen_data.py`で表の値を計算 → `gen_cm.py`で判定表のピクセル図 → `gen_info.py`で章ごとの冒頭ピクセルインフォグラフィック（`assets/info_*.png`、同じ図がサムネイル `thumbs/ch_*.webp`、フォントは SIL OFL の `build/fonts/`） → `build.py`が `tables.src.html` ひとつから目次と章ページ7つを作り、知識索引を付け直す）
- 表の値はscipy 1.18.1で計算しました。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 表紙画像のプロンプト（2編、16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 著作権

キャラクターの名前・設定・絵は著作権者のAhn Sangsunの許諾なしに使用できません。

文 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Probability Distribution Dictionary and Distribution Table Lab

Part 1 is a dictionary that maps 21 probability distributions in a 3D map; Part 2 is a lab commentary on how to read distribution tables, one- vs. two-sided tests, hypothesis testing and confidence intervals, Type I and Type II errors, and power. Part 2 was reorganized in v2.0 into four tables (Z, t, χ², F), an appendix on degrees of freedom, and pitfalls of interpretation (Type I and II errors).

| part | Files | Content |
|---|---|---|
| Contents | `index.html` | Entrance to the two parts |
| Part 1 | `dictionary.html` | A 3D relationship map splitting the world of discrete probability distributions from the world of continuous ones (a 3D graph for each distribution, and bridges connecting the two worlds), plus formulas, uses, Python calls, and generative AI prompts for each distribution |
| Part 2 contents | `tables.html` | Chapter cards, lab members, terms and symbols, summary tables (old links like `tables.html#table-z` jump to the corresponding chapter) |
| Part 2, Chapter 1 | `table_z.html` | Z distribution |
| Part 2, Chapter 2 | `table_t.html` | t distribution — as degrees of freedom grow, t values → z values |
| Part 2, Chapter 3 | `table_chi2.html` | Chi-square distribution |
| Part 2, Chapter 4 | `table_f.html` | F distribution |
| Part 2, Appendix | `appendix_df.html` | What degrees of freedom are, and why n − 1 (an easy five steps) |
| Part 2, pitfalls | `trap_errors.html` | Type I and II errors, the confusion matrix Y·Ŷ (pixel figures `assets/cm_*.png`, `build/gen_cm.py`), cautions for distribution tables |
| (old description) | — | How to read distribution tables: ① Z distribution ② t distribution (as degrees of freedom grow, t values → z values) ③ Chi-square distribution ④ F distribution; appendix on degrees of freedom (why sample size − 1); pitfalls of interpretation: Type I and II errors (confusion matrix Y·Ŷ, simulation of the threshold being breached, multiple testing, false discovery rate, power), and cautions for distribution tables. White background. Choose **regular explanation / easy explanation (the whole lab gang)** |

- Review record: `review/persona_review.md`
- Rebuilding: `build/` (`gen_data.py` computes table values → `gen_cm.py` makes the pixel confusion-matrix figures → `gen_info.py` makes a pixel infographic for the opening of each chapter (`assets/info_*.png`; the same images serve as thumbnails `thumbs/ch_*.webp`; font is the SIL OFL-licensed `build/fonts/`) → `build.py` builds the contents page and seven chapter pages from the single `tables.src.html` and reattaches the knowledge index)
- Table values were computed with scipy 1.18.1.

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: when you first visit the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Cover image prompt (Part 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 概率分布词典与分布表实验室

用三维地图看 21 种概率分布之间关系的词典（第 1 篇），以及讲解如何读分布表、单侧与双侧检验、假设检验与置信区间、第一类与第二类错误、检验力的研究室解说（第 2 篇）。第 2 篇在 v2.0 中重新编排为 Z、t、χ²、F 四张表、附录自由度、判读的陷阱（第一类与第二类错误）。

| 篇 | 文件 | 内容 |
|---|---|---|
| 目录 | `index.html` | 通往两篇的首页 |
| 第 1 篇 | `dictionary.html` | 把离散概率分布世界与连续概率分布世界分开的三维关系地图（每种分布都有三维图形，两个世界之间有桥梁）、各分布的公式、用途、Python 调用与生成式 AI 提示词 |
| 第 2 篇目录 | `tables.html` | 章卡片、研究室成员、用语与符号、总结表（以前的 `tables.html#table-z` 之类的链接会跳转到对应章节） |
| 第 2 篇第 1 章 | `table_z.html` | Z 分布 |
| 第 2 篇第 2 章 | `table_t.html` | t 分布——自由度变大时 t 值 → z 值 |
| 第 2 篇第 3 章 | `table_chi2.html` | 卡方分布 |
| 第 2 篇第 4 章 | `table_f.html` | F 分布 |
| 第 2 篇附录 | `appendix_df.html` | 什么是自由度，为什么是 n − 1（5 个简单步骤） |
| 第 2 篇陷阱 | `trap_errors.html` | 第一类与第二类错误、判定表 Y·Ŷ（像素图 `assets/cm_*.png`，`build/gen_cm.py`）、分布表的注意事项 |
| （旧说明） | — | 分布表读法：① Z 分布 ② t 分布（自由度变大时 t 值 → z 值）③ 卡方分布 ④ F 分布，附录自由度（为什么是样本数 − 1），判读的陷阱第一类与第二类错误（判定表 Y·Ŷ、标准线被突破的模拟实验、多重检验、错误发现率、检验力）以及分布表的注意事项。白底。可选择**一般说明 / 简单说明（研究室全员出动）** |

- 审阅记录：`review/persona_review.md`
- 重新生成：`build/`（用 `gen_data.py` 计算表格数值 → 用 `gen_cm.py` 生成判定表像素图 → 用 `gen_info.py` 生成每章开头的像素信息图（`assets/info_*.png`，同一张图也用作缩略图 `thumbs/ch_*.webp`，字体为 SIL OFL 许可的 `build/fonts/`）→ `build.py` 从 `tables.src.html` 一个文件生成目录和 7 个章节页面，并重新附上用语索引）
- 表格数值用 scipy 1.18.1 计算。

## 语言

本系列有韩文原版和 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。若以译本地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 封面插图提示词（第 2 篇，16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 版权

角色名称、设定与插图未经版权所有者安相善的许可不得使用。

文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 確率分布辞典と分布表研究室

確率分布21種の関係を3Dマップで見る辞典（1編）と、分布表の読み方・片側と両側の検定・仮説検定と信頼区間・第1種と第2種の誤り・検定力を扱う研究室解説（2編）です。2編はv2.0で、Z・t・χ²・Fの4表、付録 自由度、解釈の罠（第1種・第2種の誤り）の構成に組み直しました。

| 編 | ファイル | 内容 |
|---|---|---|
| 目次 | `index.html` | 二つの編への最初の画面 |
| 1編 | `dictionary.html` | 離散確率分布の世界と連続確率分布の世界に分けた3D関係マップ（分布ごとに3Dグラフ、二つの世界をつなぐ橋）、分布ごとの式・用途・Python呼び出し・生成AIプロンプト |
| 2編 目次 | `tables.html` | 章カード、研究室の仲間、言葉と記号、まとめ表（以前の `tables.html#table-z` のようなリンクは該当の章へ移ります） |
| 2編 第1章 | `table_z.html` | Z分布 |
| 2編 第2章 | `table_t.html` | t分布 — 自由度が大きくなるとtの値 → zの値 |
| 2編 第3章 | `table_chi2.html` | カイ二乗分布 |
| 2編 第4章 | `table_f.html` | F分布 |
| 2編 付録 | `appendix_df.html` | 自由度とは何か、なぜn − 1なのか（やさしい5段階） |
| 2編 罠 | `trap_errors.html` | 第1種・第2種の誤り、判定表Y・Ŷ（ピクセル図 `assets/cm_*.png`、`build/gen_cm.py`）、分布表の注意点 |
| （古い説明） | — | 分布表の読み方：① Z分布 ② t分布（自由度が大きくなるとtの値 → zの値） ③ カイ二乗分布 ④ F分布、付録 自由度（なぜ標本数 − 1なのか）、解釈の罠 第1種・第2種の誤り（判定表Y・Ŷ、基準が突破されるシミュレーション、多重検定、偽発見率、検定力）と分布表の注意点。白背景。**一般の説明 / やさしい説明（研究室の仲間総出演）**を選択 |

- レビュー記録：`review/persona_review.md`
- 作り直し：`build/`（`gen_data.py`で表の値を計算 → `gen_cm.py`で判定表のピクセル図 → `gen_info.py`で章ごとの冒頭ピクセルインフォグラフィック（`assets/info_*.png`、同じ図がサムネイル `thumbs/ch_*.webp`、フォントは SIL OFL の `build/fonts/`） → `build.py`が `tables.src.html` ひとつから目次と章ページ7つを作り、知識索引を付け直す）
- 表の値はscipy 1.18.1で計算しました。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 表紙画像のプロンプト（2編、16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 著作権

キャラクターの名前・設定・絵は著作権者のAhn Sangsunの許諾なしに使用できません。

文 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ehtimollik taqsimotlari lug‘ati va taqsimot jadvallari laboratoriyasi

21 ta ehtimollik taqsimotining munosabatini 3D xaritada ko‘rsatadigan lug‘at (1-qism) va taqsimot jadvallarini o‘qish, bir tomonlama va ikki tomonlama tekshiruv, gipoteza tekshiruvi va ishonch oralig‘i, 1-tur va 2-tur xatolar, quvvat haqida laboratoriya sharhi (2-qism). 2-qism v2.0 da Z·t·χ²·F to‘rt jadvali, erkinlik darajasi ilovasi, tahlil tuzoqlari (1-tur va 2-tur xatolar) tarkibi bilan qayta yozilgan.

| qism | Fayllar | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Ikki qismga birinchi sahifa |
| 1-qism | `dictionary.html` | Diskret taqsimotlar olami va uzluksiz taqsimotlar olami bo‘yicha 3D munosabatlar xaritasi (har bir taqsimot uchun 3D grafik, ikki olamni bog‘lovchi ko‘prik), taqsimotlar bo‘yicha formula, qo‘llanish, Python chaqiruvi, generativ AI promptlari |
| 2-qism mundarijasi | `tables.html` | Bob kartochkalari, laboratoriya a’zolari, so‘z va belgilar, xulosa jadvallari (eski `tables.html#table-z` kabi havolalar tegishli bobga o‘tadi) |
| 2-qism, 1-bob | `table_z.html` | Z-taqsimot |
| 2-qism, 2-bob | `table_t.html` | t taqsimoti — erkinlik darajasi oshsa t qiymati → z qiymati |
| 2-qism, 3-bob | `table_chi2.html` | Xi-kvadrat taqsimot |
| 2-qism, 4-bob | `table_f.html` | F-taqsimot |
| 2-qism, ilova | `appendix_df.html` | Erkinlik darajasi nima, nega n − 1 (oson 5 qadam) |
| 2-qism, tuzoqlar | `trap_errors.html` | 1-tur va 2-tur xatolar, bashorat jadvali Y·Ŷ (piksel rasm `assets/cm_*.png`, `build/gen_cm.py`), taqsimot jadvali ehtiyot choralari |
| (eski izoh) | — | Taqsimot jadvallarini o‘qish: ① Z taqsimoti ② t taqsimoti (erkinlik darajasi oshsa t qiymati → z qiymati) ③ χ² taqsimoti ④ F taqsimoti, ilova erkinlik darajasi (nega namuna soni − 1), tahlil tuzoqlari 1-tur va 2-tur xatolar (bashorat jadvali Y·Ŷ, chegara teshilishini ko‘rsatadigan simulyatsiya, ko‘p tekshiruv, yolg‘on kashfiyot darajasi, quvvat) va taqsimot jadvali ehtiyot choralari. Oq fon. **Umumiy izoh / oson izoh (laboratoriya a’zolari to‘liq)** tanlovi |

- Ko‘rib chiqish yozuvi: `review/persona_review.md`
- Qayta yaratish: `build/` (`gen_data.py` jadval qiymatlarini hisoblaydi → `gen_cm.py` bashorat jadvali piksel rasmlarini yaratadi → `gen_info.py` har bob boshidagi piksel infografikani yaratadi (`assets/info_*.png`, xuddi shu rasm kichik nusxa `thumbs/ch_*.webp`, shriftlar SIL OFL `build/fonts/`) → `build.py` bitta `tables.src.html` dan mundarija va 7 ta bob sahifasini yaratadi va lug‘at indeksini qayta ulaydi)
- Jadval qiymatlari scipy 1.18.1 bilan hisoblangan.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashri bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Muqova rasmi prompti (2-qism, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Mualliflik huquqi

Personajlarning ismlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Словарь распределений вероятности и лаборатория таблиц распределений

Словарь (часть 1) показывает связи 21 распределения вероятностей на 3D-карте, а лаборатория (часть 2) — как читать таблицы распределений, односторонний и двусторонний тесты, связь проверки гипотез и доверительных интервалов, ошибки I и II рода и мощность. Часть 2 в версии v2.0 переработана: четыре таблицы Z, t, χ², F, приложение о степенях свободы и ловушки интерпретации (ошибки I и II рода).

| часть | Файлы | Содержание |
|---|---|---|
| Оглавление | `index.html` | Главный экран двух частей |
| Часть 1 | `dictionary.html` | 3D-карта связей между миром дискретных и миром непрерывных распределений вероятностей (3D-график для каждого распределения, мост между двумя мирами), формулы, применение, вызовы на Python и промпты для генеративного ИИ по каждому распределению |
| Оглавление части 2 | `tables.html` | Карточки глав, сотрудники лаборатории, слова и обозначения, сводные таблицы (прежние ссылки вроде `tables.html#table-z` ведут на соответствующую главу) |
| Часть 2, глава 1 | `table_z.html` | Распределение Z |
| Часть 2, глава 2 | `table_t.html` | t-распределение — при росте степеней свободы значения t → значения z |
| Часть 2, глава 3 | `table_chi2.html` | Распределение хи-квадрат |
| Часть 2, глава 4 | `table_f.html` | F-распределение |
| Часть 2, приложение | `appendix_df.html` | Что такое степени свободы и почему n − 1 (5 простых шагов) |
| Часть 2, ловушки | `trap_errors.html` | Ошибки I и II рода, таблица решений Y·Ŷ (пиксельные картинки `assets/cm_*.png`, `build/gen_cm.py`), предостережения при работе с таблицами распределений |
| (старое описание) | — | Как читать таблицы распределений: ① распределение Z ② t-распределение (при росте степеней свободы значения t → значения z) ③ хи-квадрат ④ F, приложение о степенях свободы (почему число выборки минус 1), ловушки интерпретации: ошибки I и II рода (таблица решений Y·Ŷ, симуляция пробития границы, множественные проверки, доля ложных открытий, мощность) и предостережения при работе с таблицами. Белый фон. Выбор **обычного объяснения / простого объяснения (вся лаборатория)** |

- Протокол проверки: `review/persona_review.md`
- Пересборка: `build/` (`gen_data.py` вычисляет значения таблиц → `gen_cm.py` рисует пиксельные таблицы решений → `gen_info.py` создаёт для каждой главы пиксельную инфографику в начале (`assets/info_*.png`; та же картинка — миниатюра `thumbs/ch_*.webp`; шрифт — свободная лицензия SIL OFL `build/fonts/`) → `build.py` из одного `tables.src.html` создаёт оглавление и семь страниц глав и снова подключает указатель знаний)
- Значения таблиц вычислены с помощью scipy 1.18.1.

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Если вы открыли адрес языковой версии, она откроется как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Промпт для обложки (часть 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Авторские права

Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Từ điển phân phối xác suất và phòng nghiên cứu bảng phân phối

Từ điển (phần 1) là bản đồ 3D về quan hệ của 21 phân phối xác suất, và Phòng thí nghiệm (phần 2) là giải thích cách đọc bảng phân phối, kiểm định một phía và hai phía, kiểm định giả thuyết và khoảng tin cậy, sai lầm loại 1 và loại 2, độ mạnh. Phần 2 bản v2.0 được làm lại với bốn bảng Z·t·χ²·F, phụ lục bậc tự do và bẫy khi diễn giải (sai lầm loại 1·2).

| phần | Tệp | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Màn hình đầu đến hai phần |
| Phần 1 | `dictionary.html` | Bản đồ quan hệ 3D chia thành thế giới phân phối rời rạc và thế giới phân phối liên tục (mỗi phân phối có đồ thị 3D, cầu nối hai thế giới), công thức, công dụng, lời gọi Python và prompt AI tạo sinh cho từng phân phối |
| Mục lục phần 2 | `tables.html` | Thẻ chương, thành viên phòng thí nghiệm, lời và ký hiệu, bảng tổng hợp (liên kết cũ như `tables.html#table-z` sẽ chuyển đến chương tương ứng) |
| Phần 2 Chương 1 | `table_z.html` | Phân phối Z |
| Phần 2 Chương 2 | `table_t.html` | Phân phối t — khi bậc tự do tăng, giá trị t → giá trị z |
| Phần 2 Chương 3 | `table_chi2.html` | Phân phối χ² |
| Phần 2 Chương 4 | `table_f.html` | Phân phối F |
| Phần 2 Phụ lục | `appendix_df.html` | Bậc tự do là gì, vì sao là n − 1 (5 bước dễ hiểu) |
| Phần 2 Bẫy | `trap_errors.html` | Sai lầm loại 1·2, bảng phán đoán Y·Ŷ (hình pixel `assets/cm_*.png`, `build/gen_cm.py`), lưu ý khi đọc bảng phân phối |
| (Giải thích cũ) | — | Cách đọc bảng phân phối: ① Phân phối Z ② Phân phối t (khi bậc tự do tăng, giá trị t → giá trị z) ③ Phân phối chi-bình phương ④ Phân phối F, phụ lục bậc tự do (vì sao là cỡ mẫu − 1), bẫy khi diễn giải sai lầm loại 1·2 (bảng phán đoán Y·Ŷ, mô phỏng mốc bị vượt, kiểm định nhiều lần, tỷ lệ phát hiện sai, độ mạnh) và lưu ý khi đọc bảng phân phối. Nền trắng. Chọn **giải thích thường / giải thích dễ hiểu (cả phòng thí nghiệm)** |

- Ghi chép rà soát: `review/persona_review.md`
- Dựng lại: `build/` (`gen_data.py` tính giá trị bảng → `gen_cm.py` tạo hình pixel bảng phán đoán → `gen_info.py` tạo infographic pixel mở đầu từng chương (`assets/info_*.png`, cùng hình làm ảnh thu nhỏ `thumbs/ch_*.webp`, font SIL OFL `build/fonts/`) → `build.py` từ một file `tables.src.html` tạo mục lục và 7 trang chương rồi gắn lại từ điển)
- Giá trị bảng được tính bằng scipy 1.18.1.

## Ngôn ngữ

Bộ sách này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Prompt ảnh bìa (phần 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

Văn: Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ehtimollik taqsimotlari lug‘ati va taqsimot jadvallari laboratoriyasi

21 ta ehtimollik taqsimotining munosabatini 3D xaritada ko‘rsatadigan lug‘at (1-qism) va taqsimot jadvallarini o‘qish, bir tomonlama va ikki tomonlama tekshiruv, gipoteza tekshiruvi va ishonch oralig‘i, 1-tur va 2-tur xatolar, quvvat haqida laboratoriya sharhi (2-qism). 2-qism v2.0 da Z·t·χ²·F to‘rt jadvali, erkinlik darajasi ilovasi, tahlil tuzoqlari (1-tur va 2-tur xatolar) tarkibi bilan qayta yozilgan.

| qism | Fayllar | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Ikki qismga birinchi sahifa |
| 1-qism | `dictionary.html` | Diskret taqsimotlar olami va uzluksiz taqsimotlar olami bo‘yicha 3D munosabatlar xaritasi (har bir taqsimot uchun 3D grafik, ikki olamni bog‘lovchi ko‘prik), taqsimotlar bo‘yicha formula, qo‘llanish, Python chaqiruvi, generativ AI promptlari |
| 2-qism mundarijasi | `tables.html` | Bob kartochkalari, laboratoriya a’zolari, so‘z va belgilar, xulosa jadvallari (eski `tables.html#table-z` kabi havolalar tegishli bobga o‘tadi) |
| 2-qism, 1-bob | `table_z.html` | Z-taqsimot |
| 2-qism, 2-bob | `table_t.html` | t taqsimoti — erkinlik darajasi oshsa t qiymati → z qiymati |
| 2-qism, 3-bob | `table_chi2.html` | Xi-kvadrat taqsimot |
| 2-qism, 4-bob | `table_f.html` | F-taqsimot |
| 2-qism, ilova | `appendix_df.html` | Erkinlik darajasi nima, nega n − 1 (oson 5 qadam) |
| 2-qism, tuzoqlar | `trap_errors.html` | 1-tur va 2-tur xatolar, bashorat jadvali Y·Ŷ (piksel rasm `assets/cm_*.png`, `build/gen_cm.py`), taqsimot jadvali ehtiyot choralari |
| (eski izoh) | — | Taqsimot jadvallarini o‘qish: ① Z taqsimoti ② t taqsimoti (erkinlik darajasi oshsa t qiymati → z qiymati) ③ χ² taqsimoti ④ F taqsimoti, ilova erkinlik darajasi (nega namuna soni − 1), tahlil tuzoqlari 1-tur va 2-tur xatolar (bashorat jadvali Y·Ŷ, chegara teshilishini ko‘rsatadigan simulyatsiya, ko‘p tekshiruv, yolg‘on kashfiyot darajasi, quvvat) va taqsimot jadvali ehtiyot choralari. Oq fon. **Umumiy izoh / oson izoh (laboratoriya a’zolari to‘liq)** tanlovi |

- Ko‘rib chiqish yozuvi: `review/persona_review.md`
- Qayta yaratish: `build/` (`gen_data.py` jadval qiymatlarini hisoblaydi → `gen_cm.py` bashorat jadvali piksel rasmlarini yaratadi → `gen_info.py` har bob boshidagi piksel infografikani yaratadi (`assets/info_*.png`, xuddi shu rasm kichik nusxa `thumbs/ch_*.webp`, shriftlar SIL OFL `build/fonts/`) → `build.py` bitta `tables.src.html` dan mundarija va 7 ta bob sahifasini yaratadi va lug‘at indeksini qayta ulaydi)
- Jadval qiymatlari scipy 1.18.1 bilan hisoblangan.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashri bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Muqova rasmi prompti (2-qism, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Mualliflik huquqi

Personajlarning ismlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Probability Distribution Dictionary and Distribution Table Lab

Part 1 is a dictionary that maps 21 probability distributions in a 3D map; Part 2 is a lab commentary on how to read distribution tables, one- vs. two-sided tests, hypothesis testing and confidence intervals, Type I and Type II errors, and power. Part 2 was reorganized in v2.0 into four tables (Z, t, χ², F), an appendix on degrees of freedom, and pitfalls of interpretation (Type I and II errors).

| part | Files | Content |
|---|---|---|
| Contents | `index.html` | Entrance to the two parts |
| Part 1 | `dictionary.html` | A 3D relationship map splitting the world of discrete probability distributions from the world of continuous ones (a 3D graph for each distribution, and bridges connecting the two worlds), plus formulas, uses, Python calls, and generative AI prompts for each distribution |
| Part 2 contents | `tables.html` | Chapter cards, lab members, terms and symbols, summary tables (old links like `tables.html#table-z` jump to the corresponding chapter) |
| Part 2, Chapter 1 | `table_z.html` | Z distribution |
| Part 2, Chapter 2 | `table_t.html` | t distribution — as degrees of freedom grow, t values → z values |
| Part 2, Chapter 3 | `table_chi2.html` | Chi-square distribution |
| Part 2, Chapter 4 | `table_f.html` | F distribution |
| Part 2, Appendix | `appendix_df.html` | What degrees of freedom are, and why n − 1 (an easy five steps) |
| Part 2, pitfalls | `trap_errors.html` | Type I and II errors, the confusion matrix Y·Ŷ (pixel figures `assets/cm_*.png`, `build/gen_cm.py`), cautions for distribution tables |
| (old description) | — | How to read distribution tables: ① Z distribution ② t distribution (as degrees of freedom grow, t values → z values) ③ Chi-square distribution ④ F distribution; appendix on degrees of freedom (why sample size − 1); pitfalls of interpretation: Type I and II errors (confusion matrix Y·Ŷ, simulation of the threshold being breached, multiple testing, false discovery rate, power), and cautions for distribution tables. White background. Choose **regular explanation / easy explanation (the whole lab gang)** |

- Review record: `review/persona_review.md`
- Rebuilding: `build/` (`gen_data.py` computes table values → `gen_cm.py` makes the pixel confusion-matrix figures → `gen_info.py` makes a pixel infographic for the opening of each chapter (`assets/info_*.png`; the same images serve as thumbnails `thumbs/ch_*.webp`; font is the SIL OFL-licensed `build/fonts/`) → `build.py` builds the contents page and seven chapter pages from the single `tables.src.html` and reattaches the knowledge index)
- Table values were computed with scipy 1.18.1.

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: when you first visit the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Cover image prompt (Part 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 概率分布词典与分布表实验室

用三维地图看 21 种概率分布之间关系的词典（第 1 篇），以及讲解如何读分布表、单侧与双侧检验、假设检验与置信区间、第一类与第二类错误、检验力的研究室解说（第 2 篇）。第 2 篇在 v2.0 中重新编排为 Z、t、χ²、F 四张表、附录自由度、判读的陷阱（第一类与第二类错误）。

| 篇 | 文件 | 内容 |
|---|---|---|
| 目录 | `index.html` | 通往两篇的首页 |
| 第 1 篇 | `dictionary.html` | 把离散概率分布世界与连续概率分布世界分开的三维关系地图（每种分布都有三维图形，两个世界之间有桥梁）、各分布的公式、用途、Python 调用与生成式 AI 提示词 |
| 第 2 篇目录 | `tables.html` | 章卡片、研究室成员、用语与符号、总结表（以前的 `tables.html#table-z` 之类的链接会跳转到对应章节） |
| 第 2 篇第 1 章 | `table_z.html` | Z 分布 |
| 第 2 篇第 2 章 | `table_t.html` | t 分布——自由度变大时 t 值 → z 值 |
| 第 2 篇第 3 章 | `table_chi2.html` | 卡方分布 |
| 第 2 篇第 4 章 | `table_f.html` | F 分布 |
| 第 2 篇附录 | `appendix_df.html` | 什么是自由度，为什么是 n − 1（5 个简单步骤） |
| 第 2 篇陷阱 | `trap_errors.html` | 第一类与第二类错误、判定表 Y·Ŷ（像素图 `assets/cm_*.png`，`build/gen_cm.py`）、分布表的注意事项 |
| （旧说明） | — | 分布表读法：① Z 分布 ② t 分布（自由度变大时 t 值 → z 值）③ 卡方分布 ④ F 分布，附录自由度（为什么是样本数 − 1），判读的陷阱第一类与第二类错误（判定表 Y·Ŷ、标准线被突破的模拟实验、多重检验、错误发现率、检验力）以及分布表的注意事项。白底。可选择**一般说明 / 简单说明（研究室全员出动）** |

- 审阅记录：`review/persona_review.md`
- 重新生成：`build/`（用 `gen_data.py` 计算表格数值 → 用 `gen_cm.py` 生成判定表像素图 → 用 `gen_info.py` 生成每章开头的像素信息图（`assets/info_*.png`，同一张图也用作缩略图 `thumbs/ch_*.webp`，字体为 SIL OFL 许可的 `build/fonts/`）→ `build.py` 从 `tables.src.html` 一个文件生成目录和 7 个章节页面，并重新附上用语索引）
- 表格数值用 scipy 1.18.1 计算。

## 语言

本系列有韩文原版和 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。若以译本地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 封面插图提示词（第 2 篇，16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 版权

角色名称、设定与插图未经版权所有者安相善的许可不得使用。

文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 確率分布辞典と分布表研究室

確率分布21種の関係を3Dマップで見る辞典（1編）と、分布表の読み方・片側と両側の検定・仮説検定と信頼区間・第1種と第2種の誤り・検定力を扱う研究室解説（2編）です。2編はv2.0で、Z・t・χ²・Fの4表、付録 自由度、解釈の罠（第1種・第2種の誤り）の構成に組み直しました。

| 編 | ファイル | 内容 |
|---|---|---|
| 目次 | `index.html` | 二つの編への最初の画面 |
| 1編 | `dictionary.html` | 離散確率分布の世界と連続確率分布の世界に分けた3D関係マップ（分布ごとに3Dグラフ、二つの世界をつなぐ橋）、分布ごとの式・用途・Python呼び出し・生成AIプロンプト |
| 2編 目次 | `tables.html` | 章カード、研究室の仲間、言葉と記号、まとめ表（以前の `tables.html#table-z` のようなリンクは該当の章へ移ります） |
| 2編 第1章 | `table_z.html` | Z分布 |
| 2編 第2章 | `table_t.html` | t分布 — 自由度が大きくなるとtの値 → zの値 |
| 2編 第3章 | `table_chi2.html` | カイ二乗分布 |
| 2編 第4章 | `table_f.html` | F分布 |
| 2編 付録 | `appendix_df.html` | 自由度とは何か、なぜn − 1なのか（やさしい5段階） |
| 2編 罠 | `trap_errors.html` | 第1種・第2種の誤り、判定表Y・Ŷ（ピクセル図 `assets/cm_*.png`、`build/gen_cm.py`）、分布表の注意点 |
| （古い説明） | — | 分布表の読み方：① Z分布 ② t分布（自由度が大きくなるとtの値 → zの値） ③ カイ二乗分布 ④ F分布、付録 自由度（なぜ標本数 − 1なのか）、解釈の罠 第1種・第2種の誤り（判定表Y・Ŷ、基準が突破されるシミュレーション、多重検定、偽発見率、検定力）と分布表の注意点。白背景。**一般の説明 / やさしい説明（研究室の仲間総出演）**を選択 |

- レビュー記録：`review/persona_review.md`
- 作り直し：`build/`（`gen_data.py`で表の値を計算 → `gen_cm.py`で判定表のピクセル図 → `gen_info.py`で章ごとの冒頭ピクセルインフォグラフィック（`assets/info_*.png`、同じ図がサムネイル `thumbs/ch_*.webp`、フォントは SIL OFL の `build/fonts/`） → `build.py`が `tables.src.html` ひとつから目次と章ページ7つを作り、知識索引を付け直す）
- 表の値はscipy 1.18.1で計算しました。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 表紙画像のプロンプト（2編、16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 著作権

キャラクターの名前・設定・絵は著作権者のAhn Sangsunの許諾なしに使用できません。

文 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ehtimollik taqsimotlari lug‘ati va taqsimot jadvallari laboratoriyasi

21 ta ehtimollik taqsimotining munosabatini 3D xaritada ko‘rsatadigan lug‘at (1-qism) va taqsimot jadvallarini o‘qish, bir tomonlama va ikki tomonlama tekshiruv, gipoteza tekshiruvi va ishonch oralig‘i, 1-tur va 2-tur xatolar, quvvat haqida laboratoriya sharhi (2-qism). 2-qism v2.0 da Z·t·χ²·F to‘rt jadvali, erkinlik darajasi ilovasi, tahlil tuzoqlari (1-tur va 2-tur xatolar) tarkibi bilan qayta yozilgan.

| qism | Fayllar | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Ikki qismga birinchi sahifa |
| 1-qism | `dictionary.html` | Diskret taqsimotlar olami va uzluksiz taqsimotlar olami bo‘yicha 3D munosabatlar xaritasi (har bir taqsimot uchun 3D grafik, ikki olamni bog‘lovchi ko‘prik), taqsimotlar bo‘yicha formula, qo‘llanish, Python chaqiruvi, generativ AI promptlari |
| 2-qism mundarijasi | `tables.html` | Bob kartochkalari, laboratoriya a’zolari, so‘z va belgilar, xulosa jadvallari (eski `tables.html#table-z` kabi havolalar tegishli bobga o‘tadi) |
| 2-qism, 1-bob | `table_z.html` | Z-taqsimot |
| 2-qism, 2-bob | `table_t.html` | t taqsimoti — erkinlik darajasi oshsa t qiymati → z qiymati |
| 2-qism, 3-bob | `table_chi2.html` | Xi-kvadrat taqsimot |
| 2-qism, 4-bob | `table_f.html` | F-taqsimot |
| 2-qism, ilova | `appendix_df.html` | Erkinlik darajasi nima, nega n − 1 (oson 5 qadam) |
| 2-qism, tuzoqlar | `trap_errors.html` | 1-tur va 2-tur xatolar, bashorat jadvali Y·Ŷ (piksel rasm `assets/cm_*.png`, `build/gen_cm.py`), taqsimot jadvali ehtiyot choralari |
| (eski izoh) | — | Taqsimot jadvallarini o‘qish: ① Z taqsimoti ② t taqsimoti (erkinlik darajasi oshsa t qiymati → z qiymati) ③ χ² taqsimoti ④ F taqsimoti, ilova erkinlik darajasi (nega namuna soni − 1), tahlil tuzoqlari 1-tur va 2-tur xatolar (bashorat jadvali Y·Ŷ, chegara teshilishini ko‘rsatadigan simulyatsiya, ko‘p tekshiruv, yolg‘on kashfiyot darajasi, quvvat) va taqsimot jadvali ehtiyot choralari. Oq fon. **Umumiy izoh / oson izoh (laboratoriya a’zolari to‘liq)** tanlovi |

- Ko‘rib chiqish yozuvi: `review/persona_review.md`
- Qayta yaratish: `build/` (`gen_data.py` jadval qiymatlarini hisoblaydi → `gen_cm.py` bashorat jadvali piksel rasmlarini yaratadi → `gen_info.py` har bob boshidagi piksel infografikani yaratadi (`assets/info_*.png`, xuddi shu rasm kichik nusxa `thumbs/ch_*.webp`, shriftlar SIL OFL `build/fonts/`) → `build.py` bitta `tables.src.html` dan mundarija va 7 ta bob sahifasini yaratadi va lug‘at indeksini qayta ulaydi)
- Jadval qiymatlari scipy 1.18.1 bilan hisoblangan.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashri bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Muqova rasmi prompti (2-qism, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Mualliflik huquqi

Personajlarning ismlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Словарь распределений вероятности и лаборатория таблиц распределений

Словарь (часть 1) показывает связи 21 распределения вероятностей на 3D-карте, а лаборатория (часть 2) — как читать таблицы распределений, односторонний и двусторонний тесты, связь проверки гипотез и доверительных интервалов, ошибки I и II рода и мощность. Часть 2 в версии v2.0 переработана: четыре таблицы Z, t, χ², F, приложение о степенях свободы и ловушки интерпретации (ошибки I и II рода).

| часть | Файлы | Содержание |
|---|---|---|
| Оглавление | `index.html` | Главный экран двух частей |
| Часть 1 | `dictionary.html` | 3D-карта связей между миром дискретных и миром непрерывных распределений вероятностей (3D-график для каждого распределения, мост между двумя мирами), формулы, применение, вызовы на Python и промпты для генеративного ИИ по каждому распределению |
| Оглавление части 2 | `tables.html` | Карточки глав, сотрудники лаборатории, слова и обозначения, сводные таблицы (прежние ссылки вроде `tables.html#table-z` ведут на соответствующую главу) |
| Часть 2, глава 1 | `table_z.html` | Распределение Z |
| Часть 2, глава 2 | `table_t.html` | t-распределение — при росте степеней свободы значения t → значения z |
| Часть 2, глава 3 | `table_chi2.html` | Распределение хи-квадрат |
| Часть 2, глава 4 | `table_f.html` | F-распределение |
| Часть 2, приложение | `appendix_df.html` | Что такое степени свободы и почему n − 1 (5 простых шагов) |
| Часть 2, ловушки | `trap_errors.html` | Ошибки I и II рода, таблица решений Y·Ŷ (пиксельные картинки `assets/cm_*.png`, `build/gen_cm.py`), предостережения при работе с таблицами распределений |
| (старое описание) | — | Как читать таблицы распределений: ① распределение Z ② t-распределение (при росте степеней свободы значения t → значения z) ③ хи-квадрат ④ F, приложение о степенях свободы (почему число выборки минус 1), ловушки интерпретации: ошибки I и II рода (таблица решений Y·Ŷ, симуляция пробития границы, множественные проверки, доля ложных открытий, мощность) и предостережения при работе с таблицами. Белый фон. Выбор **обычного объяснения / простого объяснения (вся лаборатория)** |

- Протокол проверки: `review/persona_review.md`
- Пересборка: `build/` (`gen_data.py` вычисляет значения таблиц → `gen_cm.py` рисует пиксельные таблицы решений → `gen_info.py` создаёт для каждой главы пиксельную инфографику в начале (`assets/info_*.png`; та же картинка — миниатюра `thumbs/ch_*.webp`; шрифт — свободная лицензия SIL OFL `build/fonts/`) → `build.py` из одного `tables.src.html` создаёт оглавление и семь страниц глав и снова подключает указатель знаний)
- Значения таблиц вычислены с помощью scipy 1.18.1.

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Если вы открыли адрес языковой версии, она откроется как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Промпт для обложки (часть 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Авторские права

Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Từ điển phân phối xác suất và phòng nghiên cứu bảng phân phối

Từ điển (phần 1) là bản đồ 3D về quan hệ của 21 phân phối xác suất, và Phòng thí nghiệm (phần 2) là giải thích cách đọc bảng phân phối, kiểm định một phía và hai phía, kiểm định giả thuyết và khoảng tin cậy, sai lầm loại 1 và loại 2, độ mạnh. Phần 2 bản v2.0 được làm lại với bốn bảng Z·t·χ²·F, phụ lục bậc tự do và bẫy khi diễn giải (sai lầm loại 1·2).

| phần | Tệp | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Màn hình đầu đến hai phần |
| Phần 1 | `dictionary.html` | Bản đồ quan hệ 3D chia thành thế giới phân phối rời rạc và thế giới phân phối liên tục (mỗi phân phối có đồ thị 3D, cầu nối hai thế giới), công thức, công dụng, lời gọi Python và prompt AI tạo sinh cho từng phân phối |
| Mục lục phần 2 | `tables.html` | Thẻ chương, thành viên phòng thí nghiệm, lời và ký hiệu, bảng tổng hợp (liên kết cũ như `tables.html#table-z` sẽ chuyển đến chương tương ứng) |
| Phần 2 Chương 1 | `table_z.html` | Phân phối Z |
| Phần 2 Chương 2 | `table_t.html` | Phân phối t — khi bậc tự do tăng, giá trị t → giá trị z |
| Phần 2 Chương 3 | `table_chi2.html` | Phân phối χ² |
| Phần 2 Chương 4 | `table_f.html` | Phân phối F |
| Phần 2 Phụ lục | `appendix_df.html` | Bậc tự do là gì, vì sao là n − 1 (5 bước dễ hiểu) |
| Phần 2 Bẫy | `trap_errors.html` | Sai lầm loại 1·2, bảng phán đoán Y·Ŷ (hình pixel `assets/cm_*.png`, `build/gen_cm.py`), lưu ý khi đọc bảng phân phối |
| (Giải thích cũ) | — | Cách đọc bảng phân phối: ① Phân phối Z ② Phân phối t (khi bậc tự do tăng, giá trị t → giá trị z) ③ Phân phối chi-bình phương ④ Phân phối F, phụ lục bậc tự do (vì sao là cỡ mẫu − 1), bẫy khi diễn giải sai lầm loại 1·2 (bảng phán đoán Y·Ŷ, mô phỏng mốc bị vượt, kiểm định nhiều lần, tỷ lệ phát hiện sai, độ mạnh) và lưu ý khi đọc bảng phân phối. Nền trắng. Chọn **giải thích thường / giải thích dễ hiểu (cả phòng thí nghiệm)** |

- Ghi chép rà soát: `review/persona_review.md`
- Dựng lại: `build/` (`gen_data.py` tính giá trị bảng → `gen_cm.py` tạo hình pixel bảng phán đoán → `gen_info.py` tạo infographic pixel mở đầu từng chương (`assets/info_*.png`, cùng hình làm ảnh thu nhỏ `thumbs/ch_*.webp`, font SIL OFL `build/fonts/`) → `build.py` từ một file `tables.src.html` tạo mục lục và 7 trang chương rồi gắn lại từ điển)
- Giá trị bảng được tính bằng scipy 1.18.1.

## Ngôn ngữ

Bộ sách này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Prompt ảnh bìa (phần 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

Văn: Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Словарь распределений вероятности и лаборатория таблиц распределений

Словарь (часть 1) показывает связи 21 распределения вероятностей на 3D-карте, а лаборатория (часть 2) — как читать таблицы распределений, односторонний и двусторонний тесты, связь проверки гипотез и доверительных интервалов, ошибки I и II рода и мощность. Часть 2 в версии v2.0 переработана: четыре таблицы Z, t, χ², F, приложение о степенях свободы и ловушки интерпретации (ошибки I и II рода).

| часть | Файлы | Содержание |
|---|---|---|
| Оглавление | `index.html` | Главный экран двух частей |
| Часть 1 | `dictionary.html` | 3D-карта связей между миром дискретных и миром непрерывных распределений вероятностей (3D-график для каждого распределения, мост между двумя мирами), формулы, применение, вызовы на Python и промпты для генеративного ИИ по каждому распределению |
| Оглавление части 2 | `tables.html` | Карточки глав, сотрудники лаборатории, слова и обозначения, сводные таблицы (прежние ссылки вроде `tables.html#table-z` ведут на соответствующую главу) |
| Часть 2, глава 1 | `table_z.html` | Распределение Z |
| Часть 2, глава 2 | `table_t.html` | t-распределение — при росте степеней свободы значения t → значения z |
| Часть 2, глава 3 | `table_chi2.html` | Распределение хи-квадрат |
| Часть 2, глава 4 | `table_f.html` | F-распределение |
| Часть 2, приложение | `appendix_df.html` | Что такое степени свободы и почему n − 1 (5 простых шагов) |
| Часть 2, ловушки | `trap_errors.html` | Ошибки I и II рода, таблица решений Y·Ŷ (пиксельные картинки `assets/cm_*.png`, `build/gen_cm.py`), предостережения при работе с таблицами распределений |
| (старое описание) | — | Как читать таблицы распределений: ① распределение Z ② t-распределение (при росте степеней свободы значения t → значения z) ③ хи-квадрат ④ F, приложение о степенях свободы (почему число выборки минус 1), ловушки интерпретации: ошибки I и II рода (таблица решений Y·Ŷ, симуляция пробития границы, множественные проверки, доля ложных открытий, мощность) и предостережения при работе с таблицами. Белый фон. Выбор **обычного объяснения / простого объяснения (вся лаборатория)** |

- Протокол проверки: `review/persona_review.md`
- Пересборка: `build/` (`gen_data.py` вычисляет значения таблиц → `gen_cm.py` рисует пиксельные таблицы решений → `gen_info.py` создаёт для каждой главы пиксельную инфографику в начале (`assets/info_*.png`; та же картинка — миниатюра `thumbs/ch_*.webp`; шрифт — свободная лицензия SIL OFL `build/fonts/`) → `build.py` из одного `tables.src.html` создаёт оглавление и семь страниц глав и снова подключает указатель знаний)
- Значения таблиц вычислены с помощью scipy 1.18.1.

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Если вы открыли адрес языковой версии, она откроется как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Промпт для обложки (часть 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Авторские права

Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Probability Distribution Dictionary and Distribution Table Lab

Part 1 is a dictionary that maps 21 probability distributions in a 3D map; Part 2 is a lab commentary on how to read distribution tables, one- vs. two-sided tests, hypothesis testing and confidence intervals, Type I and Type II errors, and power. Part 2 was reorganized in v2.0 into four tables (Z, t, χ², F), an appendix on degrees of freedom, and pitfalls of interpretation (Type I and II errors).

| part | Files | Content |
|---|---|---|
| Contents | `index.html` | Entrance to the two parts |
| Part 1 | `dictionary.html` | A 3D relationship map splitting the world of discrete probability distributions from the world of continuous ones (a 3D graph for each distribution, and bridges connecting the two worlds), plus formulas, uses, Python calls, and generative AI prompts for each distribution |
| Part 2 contents | `tables.html` | Chapter cards, lab members, terms and symbols, summary tables (old links like `tables.html#table-z` jump to the corresponding chapter) |
| Part 2, Chapter 1 | `table_z.html` | Z distribution |
| Part 2, Chapter 2 | `table_t.html` | t distribution — as degrees of freedom grow, t values → z values |
| Part 2, Chapter 3 | `table_chi2.html` | Chi-square distribution |
| Part 2, Chapter 4 | `table_f.html` | F distribution |
| Part 2, Appendix | `appendix_df.html` | What degrees of freedom are, and why n − 1 (an easy five steps) |
| Part 2, pitfalls | `trap_errors.html` | Type I and II errors, the confusion matrix Y·Ŷ (pixel figures `assets/cm_*.png`, `build/gen_cm.py`), cautions for distribution tables |
| (old description) | — | How to read distribution tables: ① Z distribution ② t distribution (as degrees of freedom grow, t values → z values) ③ Chi-square distribution ④ F distribution; appendix on degrees of freedom (why sample size − 1); pitfalls of interpretation: Type I and II errors (confusion matrix Y·Ŷ, simulation of the threshold being breached, multiple testing, false discovery rate, power), and cautions for distribution tables. White background. Choose **regular explanation / easy explanation (the whole lab gang)** |

- Review record: `review/persona_review.md`
- Rebuilding: `build/` (`gen_data.py` computes table values → `gen_cm.py` makes the pixel confusion-matrix figures → `gen_info.py` makes a pixel infographic for the opening of each chapter (`assets/info_*.png`; the same images serve as thumbnails `thumbs/ch_*.webp`; font is the SIL OFL-licensed `build/fonts/`) → `build.py` builds the contents page and seven chapter pages from the single `tables.src.html` and reattaches the knowledge index)
- Table values were computed with scipy 1.18.1.

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: when you first visit the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Cover image prompt (Part 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 概率分布词典与分布表实验室

用三维地图看 21 种概率分布之间关系的词典（第 1 篇），以及讲解如何读分布表、单侧与双侧检验、假设检验与置信区间、第一类与第二类错误、检验力的研究室解说（第 2 篇）。第 2 篇在 v2.0 中重新编排为 Z、t、χ²、F 四张表、附录自由度、判读的陷阱（第一类与第二类错误）。

| 篇 | 文件 | 内容 |
|---|---|---|
| 目录 | `index.html` | 通往两篇的首页 |
| 第 1 篇 | `dictionary.html` | 把离散概率分布世界与连续概率分布世界分开的三维关系地图（每种分布都有三维图形，两个世界之间有桥梁）、各分布的公式、用途、Python 调用与生成式 AI 提示词 |
| 第 2 篇目录 | `tables.html` | 章卡片、研究室成员、用语与符号、总结表（以前的 `tables.html#table-z` 之类的链接会跳转到对应章节） |
| 第 2 篇第 1 章 | `table_z.html` | Z 分布 |
| 第 2 篇第 2 章 | `table_t.html` | t 分布——自由度变大时 t 值 → z 值 |
| 第 2 篇第 3 章 | `table_chi2.html` | 卡方分布 |
| 第 2 篇第 4 章 | `table_f.html` | F 分布 |
| 第 2 篇附录 | `appendix_df.html` | 什么是自由度，为什么是 n − 1（5 个简单步骤） |
| 第 2 篇陷阱 | `trap_errors.html` | 第一类与第二类错误、判定表 Y·Ŷ（像素图 `assets/cm_*.png`，`build/gen_cm.py`）、分布表的注意事项 |
| （旧说明） | — | 分布表读法：① Z 分布 ② t 分布（自由度变大时 t 值 → z 值）③ 卡方分布 ④ F 分布，附录自由度（为什么是样本数 − 1），判读的陷阱第一类与第二类错误（判定表 Y·Ŷ、标准线被突破的模拟实验、多重检验、错误发现率、检验力）以及分布表的注意事项。白底。可选择**一般说明 / 简单说明（研究室全员出动）** |

- 审阅记录：`review/persona_review.md`
- 重新生成：`build/`（用 `gen_data.py` 计算表格数值 → 用 `gen_cm.py` 生成判定表像素图 → 用 `gen_info.py` 生成每章开头的像素信息图（`assets/info_*.png`，同一张图也用作缩略图 `thumbs/ch_*.webp`，字体为 SIL OFL 许可的 `build/fonts/`）→ `build.py` 从 `tables.src.html` 一个文件生成目录和 7 个章节页面，并重新附上用语索引）
- 表格数值用 scipy 1.18.1 计算。

## 语言

本系列有韩文原版和 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。若以译本地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 封面插图提示词（第 2 篇，16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 版权

角色名称、设定与插图未经版权所有者安相善的许可不得使用。

文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 確率分布辞典と分布表研究室

確率分布21種の関係を3Dマップで見る辞典（1編）と、分布表の読み方・片側と両側の検定・仮説検定と信頼区間・第1種と第2種の誤り・検定力を扱う研究室解説（2編）です。2編はv2.0で、Z・t・χ²・Fの4表、付録 自由度、解釈の罠（第1種・第2種の誤り）の構成に組み直しました。

| 編 | ファイル | 内容 |
|---|---|---|
| 目次 | `index.html` | 二つの編への最初の画面 |
| 1編 | `dictionary.html` | 離散確率分布の世界と連続確率分布の世界に分けた3D関係マップ（分布ごとに3Dグラフ、二つの世界をつなぐ橋）、分布ごとの式・用途・Python呼び出し・生成AIプロンプト |
| 2編 目次 | `tables.html` | 章カード、研究室の仲間、言葉と記号、まとめ表（以前の `tables.html#table-z` のようなリンクは該当の章へ移ります） |
| 2編 第1章 | `table_z.html` | Z分布 |
| 2編 第2章 | `table_t.html` | t分布 — 自由度が大きくなるとtの値 → zの値 |
| 2編 第3章 | `table_chi2.html` | カイ二乗分布 |
| 2編 第4章 | `table_f.html` | F分布 |
| 2編 付録 | `appendix_df.html` | 自由度とは何か、なぜn − 1なのか（やさしい5段階） |
| 2編 罠 | `trap_errors.html` | 第1種・第2種の誤り、判定表Y・Ŷ（ピクセル図 `assets/cm_*.png`、`build/gen_cm.py`）、分布表の注意点 |
| （古い説明） | — | 分布表の読み方：① Z分布 ② t分布（自由度が大きくなるとtの値 → zの値） ③ カイ二乗分布 ④ F分布、付録 自由度（なぜ標本数 − 1なのか）、解釈の罠 第1種・第2種の誤り（判定表Y・Ŷ、基準が突破されるシミュレーション、多重検定、偽発見率、検定力）と分布表の注意点。白背景。**一般の説明 / やさしい説明（研究室の仲間総出演）**を選択 |

- レビュー記録：`review/persona_review.md`
- 作り直し：`build/`（`gen_data.py`で表の値を計算 → `gen_cm.py`で判定表のピクセル図 → `gen_info.py`で章ごとの冒頭ピクセルインフォグラフィック（`assets/info_*.png`、同じ図がサムネイル `thumbs/ch_*.webp`、フォントは SIL OFL の `build/fonts/`） → `build.py`が `tables.src.html` ひとつから目次と章ページ7つを作り、知識索引を付け直す）
- 表の値はscipy 1.18.1で計算しました。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 表紙画像のプロンプト（2編、16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 著作権

キャラクターの名前・設定・絵は著作権者のAhn Sangsunの許諾なしに使用できません。

文 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ehtimollik taqsimotlari lug‘ati va taqsimot jadvallari laboratoriyasi

21 ta ehtimollik taqsimotining munosabatini 3D xaritada ko‘rsatadigan lug‘at (1-qism) va taqsimot jadvallarini o‘qish, bir tomonlama va ikki tomonlama tekshiruv, gipoteza tekshiruvi va ishonch oralig‘i, 1-tur va 2-tur xatolar, quvvat haqida laboratoriya sharhi (2-qism). 2-qism v2.0 da Z·t·χ²·F to‘rt jadvali, erkinlik darajasi ilovasi, tahlil tuzoqlari (1-tur va 2-tur xatolar) tarkibi bilan qayta yozilgan.

| qism | Fayllar | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Ikki qismga birinchi sahifa |
| 1-qism | `dictionary.html` | Diskret taqsimotlar olami va uzluksiz taqsimotlar olami bo‘yicha 3D munosabatlar xaritasi (har bir taqsimot uchun 3D grafik, ikki olamni bog‘lovchi ko‘prik), taqsimotlar bo‘yicha formula, qo‘llanish, Python chaqiruvi, generativ AI promptlari |
| 2-qism mundarijasi | `tables.html` | Bob kartochkalari, laboratoriya a’zolari, so‘z va belgilar, xulosa jadvallari (eski `tables.html#table-z` kabi havolalar tegishli bobga o‘tadi) |
| 2-qism, 1-bob | `table_z.html` | Z-taqsimot |
| 2-qism, 2-bob | `table_t.html` | t taqsimoti — erkinlik darajasi oshsa t qiymati → z qiymati |
| 2-qism, 3-bob | `table_chi2.html` | Xi-kvadrat taqsimot |
| 2-qism, 4-bob | `table_f.html` | F-taqsimot |
| 2-qism, ilova | `appendix_df.html` | Erkinlik darajasi nima, nega n − 1 (oson 5 qadam) |
| 2-qism, tuzoqlar | `trap_errors.html` | 1-tur va 2-tur xatolar, bashorat jadvali Y·Ŷ (piksel rasm `assets/cm_*.png`, `build/gen_cm.py`), taqsimot jadvali ehtiyot choralari |
| (eski izoh) | — | Taqsimot jadvallarini o‘qish: ① Z taqsimoti ② t taqsimoti (erkinlik darajasi oshsa t qiymati → z qiymati) ③ χ² taqsimoti ④ F taqsimoti, ilova erkinlik darajasi (nega namuna soni − 1), tahlil tuzoqlari 1-tur va 2-tur xatolar (bashorat jadvali Y·Ŷ, chegara teshilishini ko‘rsatadigan simulyatsiya, ko‘p tekshiruv, yolg‘on kashfiyot darajasi, quvvat) va taqsimot jadvali ehtiyot choralari. Oq fon. **Umumiy izoh / oson izoh (laboratoriya a’zolari to‘liq)** tanlovi |

- Ko‘rib chiqish yozuvi: `review/persona_review.md`
- Qayta yaratish: `build/` (`gen_data.py` jadval qiymatlarini hisoblaydi → `gen_cm.py` bashorat jadvali piksel rasmlarini yaratadi → `gen_info.py` har bob boshidagi piksel infografikani yaratadi (`assets/info_*.png`, xuddi shu rasm kichik nusxa `thumbs/ch_*.webp`, shriftlar SIL OFL `build/fonts/`) → `build.py` bitta `tables.src.html` dan mundarija va 7 ta bob sahifasini yaratadi va lug‘at indeksini qayta ulaydi)
- Jadval qiymatlari scipy 1.18.1 bilan hisoblangan.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashri bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Muqova rasmi prompti (2-qism, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Mualliflik huquqi

Personajlarning ismlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Словарь распределений вероятности и лаборатория таблиц распределений

Словарь (часть 1) показывает связи 21 распределения вероятностей на 3D-карте, а лаборатория (часть 2) — как читать таблицы распределений, односторонний и двусторонний тесты, связь проверки гипотез и доверительных интервалов, ошибки I и II рода и мощность. Часть 2 в версии v2.0 переработана: четыре таблицы Z, t, χ², F, приложение о степенях свободы и ловушки интерпретации (ошибки I и II рода).

| часть | Файлы | Содержание |
|---|---|---|
| Оглавление | `index.html` | Главный экран двух частей |
| Часть 1 | `dictionary.html` | 3D-карта связей между миром дискретных и миром непрерывных распределений вероятностей (3D-график для каждого распределения, мост между двумя мирами), формулы, применение, вызовы на Python и промпты для генеративного ИИ по каждому распределению |
| Оглавление части 2 | `tables.html` | Карточки глав, сотрудники лаборатории, слова и обозначения, сводные таблицы (прежние ссылки вроде `tables.html#table-z` ведут на соответствующую главу) |
| Часть 2, глава 1 | `table_z.html` | Распределение Z |
| Часть 2, глава 2 | `table_t.html` | t-распределение — при росте степеней свободы значения t → значения z |
| Часть 2, глава 3 | `table_chi2.html` | Распределение хи-квадрат |
| Часть 2, глава 4 | `table_f.html` | F-распределение |
| Часть 2, приложение | `appendix_df.html` | Что такое степени свободы и почему n − 1 (5 простых шагов) |
| Часть 2, ловушки | `trap_errors.html` | Ошибки I и II рода, таблица решений Y·Ŷ (пиксельные картинки `assets/cm_*.png`, `build/gen_cm.py`), предостережения при работе с таблицами распределений |
| (старое описание) | — | Как читать таблицы распределений: ① распределение Z ② t-распределение (при росте степеней свободы значения t → значения z) ③ хи-квадрат ④ F, приложение о степенях свободы (почему число выборки минус 1), ловушки интерпретации: ошибки I и II рода (таблица решений Y·Ŷ, симуляция пробития границы, множественные проверки, доля ложных открытий, мощность) и предостережения при работе с таблицами. Белый фон. Выбор **обычного объяснения / простого объяснения (вся лаборатория)** |

- Протокол проверки: `review/persona_review.md`
- Пересборка: `build/` (`gen_data.py` вычисляет значения таблиц → `gen_cm.py` рисует пиксельные таблицы решений → `gen_info.py` создаёт для каждой главы пиксельную инфографику в начале (`assets/info_*.png`; та же картинка — миниатюра `thumbs/ch_*.webp`; шрифт — свободная лицензия SIL OFL `build/fonts/`) → `build.py` из одного `tables.src.html` создаёт оглавление и семь страниц глав и снова подключает указатель знаний)
- Значения таблиц вычислены с помощью scipy 1.18.1.

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Если вы открыли адрес языковой версии, она откроется как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Промпт для обложки (часть 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Авторские права

Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Từ điển phân phối xác suất và phòng nghiên cứu bảng phân phối

Từ điển (phần 1) là bản đồ 3D về quan hệ của 21 phân phối xác suất, và Phòng thí nghiệm (phần 2) là giải thích cách đọc bảng phân phối, kiểm định một phía và hai phía, kiểm định giả thuyết và khoảng tin cậy, sai lầm loại 1 và loại 2, độ mạnh. Phần 2 bản v2.0 được làm lại với bốn bảng Z·t·χ²·F, phụ lục bậc tự do và bẫy khi diễn giải (sai lầm loại 1·2).

| phần | Tệp | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Màn hình đầu đến hai phần |
| Phần 1 | `dictionary.html` | Bản đồ quan hệ 3D chia thành thế giới phân phối rời rạc và thế giới phân phối liên tục (mỗi phân phối có đồ thị 3D, cầu nối hai thế giới), công thức, công dụng, lời gọi Python và prompt AI tạo sinh cho từng phân phối |
| Mục lục phần 2 | `tables.html` | Thẻ chương, thành viên phòng thí nghiệm, lời và ký hiệu, bảng tổng hợp (liên kết cũ như `tables.html#table-z` sẽ chuyển đến chương tương ứng) |
| Phần 2 Chương 1 | `table_z.html` | Phân phối Z |
| Phần 2 Chương 2 | `table_t.html` | Phân phối t — khi bậc tự do tăng, giá trị t → giá trị z |
| Phần 2 Chương 3 | `table_chi2.html` | Phân phối χ² |
| Phần 2 Chương 4 | `table_f.html` | Phân phối F |
| Phần 2 Phụ lục | `appendix_df.html` | Bậc tự do là gì, vì sao là n − 1 (5 bước dễ hiểu) |
| Phần 2 Bẫy | `trap_errors.html` | Sai lầm loại 1·2, bảng phán đoán Y·Ŷ (hình pixel `assets/cm_*.png`, `build/gen_cm.py`), lưu ý khi đọc bảng phân phối |
| (Giải thích cũ) | — | Cách đọc bảng phân phối: ① Phân phối Z ② Phân phối t (khi bậc tự do tăng, giá trị t → giá trị z) ③ Phân phối chi-bình phương ④ Phân phối F, phụ lục bậc tự do (vì sao là cỡ mẫu − 1), bẫy khi diễn giải sai lầm loại 1·2 (bảng phán đoán Y·Ŷ, mô phỏng mốc bị vượt, kiểm định nhiều lần, tỷ lệ phát hiện sai, độ mạnh) và lưu ý khi đọc bảng phân phối. Nền trắng. Chọn **giải thích thường / giải thích dễ hiểu (cả phòng thí nghiệm)** |

- Ghi chép rà soát: `review/persona_review.md`
- Dựng lại: `build/` (`gen_data.py` tính giá trị bảng → `gen_cm.py` tạo hình pixel bảng phán đoán → `gen_info.py` tạo infographic pixel mở đầu từng chương (`assets/info_*.png`, cùng hình làm ảnh thu nhỏ `thumbs/ch_*.webp`, font SIL OFL `build/fonts/`) → `build.py` từ một file `tables.src.html` tạo mục lục và 7 trang chương rồi gắn lại từ điển)
- Giá trị bảng được tính bằng scipy 1.18.1.

## Ngôn ngữ

Bộ sách này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Prompt ảnh bìa (phần 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

Văn: Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Từ điển phân phối xác suất và phòng nghiên cứu bảng phân phối

Từ điển (phần 1) là bản đồ 3D về quan hệ của 21 phân phối xác suất, và Phòng thí nghiệm (phần 2) là giải thích cách đọc bảng phân phối, kiểm định một phía và hai phía, kiểm định giả thuyết và khoảng tin cậy, sai lầm loại 1 và loại 2, độ mạnh. Phần 2 bản v2.0 được làm lại với bốn bảng Z·t·χ²·F, phụ lục bậc tự do và bẫy khi diễn giải (sai lầm loại 1·2).

| phần | Tệp | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Màn hình đầu đến hai phần |
| Phần 1 | `dictionary.html` | Bản đồ quan hệ 3D chia thành thế giới phân phối rời rạc và thế giới phân phối liên tục (mỗi phân phối có đồ thị 3D, cầu nối hai thế giới), công thức, công dụng, lời gọi Python và prompt AI tạo sinh cho từng phân phối |
| Mục lục phần 2 | `tables.html` | Thẻ chương, thành viên phòng thí nghiệm, lời và ký hiệu, bảng tổng hợp (liên kết cũ như `tables.html#table-z` sẽ chuyển đến chương tương ứng) |
| Phần 2 Chương 1 | `table_z.html` | Phân phối Z |
| Phần 2 Chương 2 | `table_t.html` | Phân phối t — khi bậc tự do tăng, giá trị t → giá trị z |
| Phần 2 Chương 3 | `table_chi2.html` | Phân phối χ² |
| Phần 2 Chương 4 | `table_f.html` | Phân phối F |
| Phần 2 Phụ lục | `appendix_df.html` | Bậc tự do là gì, vì sao là n − 1 (5 bước dễ hiểu) |
| Phần 2 Bẫy | `trap_errors.html` | Sai lầm loại 1·2, bảng phán đoán Y·Ŷ (hình pixel `assets/cm_*.png`, `build/gen_cm.py`), lưu ý khi đọc bảng phân phối |
| (Giải thích cũ) | — | Cách đọc bảng phân phối: ① Phân phối Z ② Phân phối t (khi bậc tự do tăng, giá trị t → giá trị z) ③ Phân phối chi-bình phương ④ Phân phối F, phụ lục bậc tự do (vì sao là cỡ mẫu − 1), bẫy khi diễn giải sai lầm loại 1·2 (bảng phán đoán Y·Ŷ, mô phỏng mốc bị vượt, kiểm định nhiều lần, tỷ lệ phát hiện sai, độ mạnh) và lưu ý khi đọc bảng phân phối. Nền trắng. Chọn **giải thích thường / giải thích dễ hiểu (cả phòng thí nghiệm)** |

- Ghi chép rà soát: `review/persona_review.md`
- Dựng lại: `build/` (`gen_data.py` tính giá trị bảng → `gen_cm.py` tạo hình pixel bảng phán đoán → `gen_info.py` tạo infographic pixel mở đầu từng chương (`assets/info_*.png`, cùng hình làm ảnh thu nhỏ `thumbs/ch_*.webp`, font SIL OFL `build/fonts/`) → `build.py` từ một file `tables.src.html` tạo mục lục và 7 trang chương rồi gắn lại từ điển)
- Giá trị bảng được tính bằng scipy 1.18.1.

## Ngôn ngữ

Bộ sách này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Prompt ảnh bìa (phần 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

Văn: Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Probability Distribution Dictionary and Distribution Table Lab

Part 1 is a dictionary that maps 21 probability distributions in a 3D map; Part 2 is a lab commentary on how to read distribution tables, one- vs. two-sided tests, hypothesis testing and confidence intervals, Type I and Type II errors, and power. Part 2 was reorganized in v2.0 into four tables (Z, t, χ², F), an appendix on degrees of freedom, and pitfalls of interpretation (Type I and II errors).

| part | Files | Content |
|---|---|---|
| Contents | `index.html` | Entrance to the two parts |
| Part 1 | `dictionary.html` | A 3D relationship map splitting the world of discrete probability distributions from the world of continuous ones (a 3D graph for each distribution, and bridges connecting the two worlds), plus formulas, uses, Python calls, and generative AI prompts for each distribution |
| Part 2 contents | `tables.html` | Chapter cards, lab members, terms and symbols, summary tables (old links like `tables.html#table-z` jump to the corresponding chapter) |
| Part 2, Chapter 1 | `table_z.html` | Z distribution |
| Part 2, Chapter 2 | `table_t.html` | t distribution — as degrees of freedom grow, t values → z values |
| Part 2, Chapter 3 | `table_chi2.html` | Chi-square distribution |
| Part 2, Chapter 4 | `table_f.html` | F distribution |
| Part 2, Appendix | `appendix_df.html` | What degrees of freedom are, and why n − 1 (an easy five steps) |
| Part 2, pitfalls | `trap_errors.html` | Type I and II errors, the confusion matrix Y·Ŷ (pixel figures `assets/cm_*.png`, `build/gen_cm.py`), cautions for distribution tables |
| (old description) | — | How to read distribution tables: ① Z distribution ② t distribution (as degrees of freedom grow, t values → z values) ③ Chi-square distribution ④ F distribution; appendix on degrees of freedom (why sample size − 1); pitfalls of interpretation: Type I and II errors (confusion matrix Y·Ŷ, simulation of the threshold being breached, multiple testing, false discovery rate, power), and cautions for distribution tables. White background. Choose **regular explanation / easy explanation (the whole lab gang)** |

- Review record: `review/persona_review.md`
- Rebuilding: `build/` (`gen_data.py` computes table values → `gen_cm.py` makes the pixel confusion-matrix figures → `gen_info.py` makes a pixel infographic for the opening of each chapter (`assets/info_*.png`; the same images serve as thumbnails `thumbs/ch_*.webp`; font is the SIL OFL-licensed `build/fonts/`) → `build.py` builds the contents page and seven chapter pages from the single `tables.src.html` and reattaches the knowledge index)
- Table values were computed with scipy 1.18.1.

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: when you first visit the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Cover image prompt (Part 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Copyright

The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 概率分布词典与分布表实验室

用三维地图看 21 种概率分布之间关系的词典（第 1 篇），以及讲解如何读分布表、单侧与双侧检验、假设检验与置信区间、第一类与第二类错误、检验力的研究室解说（第 2 篇）。第 2 篇在 v2.0 中重新编排为 Z、t、χ²、F 四张表、附录自由度、判读的陷阱（第一类与第二类错误）。

| 篇 | 文件 | 内容 |
|---|---|---|
| 目录 | `index.html` | 通往两篇的首页 |
| 第 1 篇 | `dictionary.html` | 把离散概率分布世界与连续概率分布世界分开的三维关系地图（每种分布都有三维图形，两个世界之间有桥梁）、各分布的公式、用途、Python 调用与生成式 AI 提示词 |
| 第 2 篇目录 | `tables.html` | 章卡片、研究室成员、用语与符号、总结表（以前的 `tables.html#table-z` 之类的链接会跳转到对应章节） |
| 第 2 篇第 1 章 | `table_z.html` | Z 分布 |
| 第 2 篇第 2 章 | `table_t.html` | t 分布——自由度变大时 t 值 → z 值 |
| 第 2 篇第 3 章 | `table_chi2.html` | 卡方分布 |
| 第 2 篇第 4 章 | `table_f.html` | F 分布 |
| 第 2 篇附录 | `appendix_df.html` | 什么是自由度，为什么是 n − 1（5 个简单步骤） |
| 第 2 篇陷阱 | `trap_errors.html` | 第一类与第二类错误、判定表 Y·Ŷ（像素图 `assets/cm_*.png`，`build/gen_cm.py`）、分布表的注意事项 |
| （旧说明） | — | 分布表读法：① Z 分布 ② t 分布（自由度变大时 t 值 → z 值）③ 卡方分布 ④ F 分布，附录自由度（为什么是样本数 − 1），判读的陷阱第一类与第二类错误（判定表 Y·Ŷ、标准线被突破的模拟实验、多重检验、错误发现率、检验力）以及分布表的注意事项。白底。可选择**一般说明 / 简单说明（研究室全员出动）** |

- 审阅记录：`review/persona_review.md`
- 重新生成：`build/`（用 `gen_data.py` 计算表格数值 → 用 `gen_cm.py` 生成判定表像素图 → 用 `gen_info.py` 生成每章开头的像素信息图（`assets/info_*.png`，同一张图也用作缩略图 `thumbs/ch_*.webp`，字体为 SIL OFL 许可的 `build/fonts/`）→ `build.py` 从 `tables.src.html` 一个文件生成目录和 7 个章节页面，并重新附上用语索引）
- 表格数值用 scipy 1.18.1 计算。

## 语言

本系列有韩文原版和 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。若以译本地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 封面插图提示词（第 2 篇，16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 版权

角色名称、设定与插图未经版权所有者安相善的许可不得使用。

文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 確率分布辞典と分布表研究室

確率分布21種の関係を3Dマップで見る辞典（1編）と、分布表の読み方・片側と両側の検定・仮説検定と信頼区間・第1種と第2種の誤り・検定力を扱う研究室解説（2編）です。2編はv2.0で、Z・t・χ²・Fの4表、付録 自由度、解釈の罠（第1種・第2種の誤り）の構成に組み直しました。

| 編 | ファイル | 内容 |
|---|---|---|
| 目次 | `index.html` | 二つの編への最初の画面 |
| 1編 | `dictionary.html` | 離散確率分布の世界と連続確率分布の世界に分けた3D関係マップ（分布ごとに3Dグラフ、二つの世界をつなぐ橋）、分布ごとの式・用途・Python呼び出し・生成AIプロンプト |
| 2編 目次 | `tables.html` | 章カード、研究室の仲間、言葉と記号、まとめ表（以前の `tables.html#table-z` のようなリンクは該当の章へ移ります） |
| 2編 第1章 | `table_z.html` | Z分布 |
| 2編 第2章 | `table_t.html` | t分布 — 自由度が大きくなるとtの値 → zの値 |
| 2編 第3章 | `table_chi2.html` | カイ二乗分布 |
| 2編 第4章 | `table_f.html` | F分布 |
| 2編 付録 | `appendix_df.html` | 自由度とは何か、なぜn − 1なのか（やさしい5段階） |
| 2編 罠 | `trap_errors.html` | 第1種・第2種の誤り、判定表Y・Ŷ（ピクセル図 `assets/cm_*.png`、`build/gen_cm.py`）、分布表の注意点 |
| （古い説明） | — | 分布表の読み方：① Z分布 ② t分布（自由度が大きくなるとtの値 → zの値） ③ カイ二乗分布 ④ F分布、付録 自由度（なぜ標本数 − 1なのか）、解釈の罠 第1種・第2種の誤り（判定表Y・Ŷ、基準が突破されるシミュレーション、多重検定、偽発見率、検定力）と分布表の注意点。白背景。**一般の説明 / やさしい説明（研究室の仲間総出演）**を選択 |

- レビュー記録：`review/persona_review.md`
- 作り直し：`build/`（`gen_data.py`で表の値を計算 → `gen_cm.py`で判定表のピクセル図 → `gen_info.py`で章ごとの冒頭ピクセルインフォグラフィック（`assets/info_*.png`、同じ図がサムネイル `thumbs/ch_*.webp`、フォントは SIL OFL の `build/fonts/`） → `build.py`が `tables.src.html` ひとつから目次と章ページ7つを作り、知識索引を付け直す）
- 表の値はscipy 1.18.1で計算しました。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## 表紙画像のプロンプト（2編、16:9）

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## 著作権

キャラクターの名前・設定・絵は著作権者のAhn Sangsunの許諾なしに使用できません。

文 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ehtimollik taqsimotlari lug‘ati va taqsimot jadvallari laboratoriyasi

21 ta ehtimollik taqsimotining munosabatini 3D xaritada ko‘rsatadigan lug‘at (1-qism) va taqsimot jadvallarini o‘qish, bir tomonlama va ikki tomonlama tekshiruv, gipoteza tekshiruvi va ishonch oralig‘i, 1-tur va 2-tur xatolar, quvvat haqida laboratoriya sharhi (2-qism). 2-qism v2.0 da Z·t·χ²·F to‘rt jadvali, erkinlik darajasi ilovasi, tahlil tuzoqlari (1-tur va 2-tur xatolar) tarkibi bilan qayta yozilgan.

| qism | Fayllar | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Ikki qismga birinchi sahifa |
| 1-qism | `dictionary.html` | Diskret taqsimotlar olami va uzluksiz taqsimotlar olami bo‘yicha 3D munosabatlar xaritasi (har bir taqsimot uchun 3D grafik, ikki olamni bog‘lovchi ko‘prik), taqsimotlar bo‘yicha formula, qo‘llanish, Python chaqiruvi, generativ AI promptlari |
| 2-qism mundarijasi | `tables.html` | Bob kartochkalari, laboratoriya a’zolari, so‘z va belgilar, xulosa jadvallari (eski `tables.html#table-z` kabi havolalar tegishli bobga o‘tadi) |
| 2-qism, 1-bob | `table_z.html` | Z-taqsimot |
| 2-qism, 2-bob | `table_t.html` | t taqsimoti — erkinlik darajasi oshsa t qiymati → z qiymati |
| 2-qism, 3-bob | `table_chi2.html` | Xi-kvadrat taqsimot |
| 2-qism, 4-bob | `table_f.html` | F-taqsimot |
| 2-qism, ilova | `appendix_df.html` | Erkinlik darajasi nima, nega n − 1 (oson 5 qadam) |
| 2-qism, tuzoqlar | `trap_errors.html` | 1-tur va 2-tur xatolar, bashorat jadvali Y·Ŷ (piksel rasm `assets/cm_*.png`, `build/gen_cm.py`), taqsimot jadvali ehtiyot choralari |
| (eski izoh) | — | Taqsimot jadvallarini o‘qish: ① Z taqsimoti ② t taqsimoti (erkinlik darajasi oshsa t qiymati → z qiymati) ③ χ² taqsimoti ④ F taqsimoti, ilova erkinlik darajasi (nega namuna soni − 1), tahlil tuzoqlari 1-tur va 2-tur xatolar (bashorat jadvali Y·Ŷ, chegara teshilishini ko‘rsatadigan simulyatsiya, ko‘p tekshiruv, yolg‘on kashfiyot darajasi, quvvat) va taqsimot jadvali ehtiyot choralari. Oq fon. **Umumiy izoh / oson izoh (laboratoriya a’zolari to‘liq)** tanlovi |

- Ko‘rib chiqish yozuvi: `review/persona_review.md`
- Qayta yaratish: `build/` (`gen_data.py` jadval qiymatlarini hisoblaydi → `gen_cm.py` bashorat jadvali piksel rasmlarini yaratadi → `gen_info.py` har bob boshidagi piksel infografikani yaratadi (`assets/info_*.png`, xuddi shu rasm kichik nusxa `thumbs/ch_*.webp`, shriftlar SIL OFL `build/fonts/`) → `build.py` bitta `tables.src.html` dan mundarija va 7 ta bob sahifasini yaratadi va lug‘at indeksini qayta ulaydi)
- Jadval qiymatlari scipy 1.18.1 bilan hisoblangan.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashri bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Muqova rasmi prompti (2-qism, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Mualliflik huquqi

Personajlarning ismlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Словарь распределений вероятности и лаборатория таблиц распределений

Словарь (часть 1) показывает связи 21 распределения вероятностей на 3D-карте, а лаборатория (часть 2) — как читать таблицы распределений, односторонний и двусторонний тесты, связь проверки гипотез и доверительных интервалов, ошибки I и II рода и мощность. Часть 2 в версии v2.0 переработана: четыре таблицы Z, t, χ², F, приложение о степенях свободы и ловушки интерпретации (ошибки I и II рода).

| часть | Файлы | Содержание |
|---|---|---|
| Оглавление | `index.html` | Главный экран двух частей |
| Часть 1 | `dictionary.html` | 3D-карта связей между миром дискретных и миром непрерывных распределений вероятностей (3D-график для каждого распределения, мост между двумя мирами), формулы, применение, вызовы на Python и промпты для генеративного ИИ по каждому распределению |
| Оглавление части 2 | `tables.html` | Карточки глав, сотрудники лаборатории, слова и обозначения, сводные таблицы (прежние ссылки вроде `tables.html#table-z` ведут на соответствующую главу) |
| Часть 2, глава 1 | `table_z.html` | Распределение Z |
| Часть 2, глава 2 | `table_t.html` | t-распределение — при росте степеней свободы значения t → значения z |
| Часть 2, глава 3 | `table_chi2.html` | Распределение хи-квадрат |
| Часть 2, глава 4 | `table_f.html` | F-распределение |
| Часть 2, приложение | `appendix_df.html` | Что такое степени свободы и почему n − 1 (5 простых шагов) |
| Часть 2, ловушки | `trap_errors.html` | Ошибки I и II рода, таблица решений Y·Ŷ (пиксельные картинки `assets/cm_*.png`, `build/gen_cm.py`), предостережения при работе с таблицами распределений |
| (старое описание) | — | Как читать таблицы распределений: ① распределение Z ② t-распределение (при росте степеней свободы значения t → значения z) ③ хи-квадрат ④ F, приложение о степенях свободы (почему число выборки минус 1), ловушки интерпретации: ошибки I и II рода (таблица решений Y·Ŷ, симуляция пробития границы, множественные проверки, доля ложных открытий, мощность) и предостережения при работе с таблицами. Белый фон. Выбор **обычного объяснения / простого объяснения (вся лаборатория)** |

- Протокол проверки: `review/persona_review.md`
- Пересборка: `build/` (`gen_data.py` вычисляет значения таблиц → `gen_cm.py` рисует пиксельные таблицы решений → `gen_info.py` создаёт для каждой главы пиксельную инфографику в начале (`assets/info_*.png`; та же картинка — миниатюра `thumbs/ch_*.webp`; шрифт — свободная лицензия SIL OFL `build/fonts/`) → `build.py` из одного `tables.src.html` создаёт оглавление и семь страниц глав и снова подключает указатель знаний)
- Значения таблиц вычислены с помощью scipy 1.18.1.

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Если вы открыли адрес языковой версии, она откроется как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Промпт для обложки (часть 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Авторские права

Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Từ điển phân phối xác suất và phòng nghiên cứu bảng phân phối

Từ điển (phần 1) là bản đồ 3D về quan hệ của 21 phân phối xác suất, và Phòng thí nghiệm (phần 2) là giải thích cách đọc bảng phân phối, kiểm định một phía và hai phía, kiểm định giả thuyết và khoảng tin cậy, sai lầm loại 1 và loại 2, độ mạnh. Phần 2 bản v2.0 được làm lại với bốn bảng Z·t·χ²·F, phụ lục bậc tự do và bẫy khi diễn giải (sai lầm loại 1·2).

| phần | Tệp | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Màn hình đầu đến hai phần |
| Phần 1 | `dictionary.html` | Bản đồ quan hệ 3D chia thành thế giới phân phối rời rạc và thế giới phân phối liên tục (mỗi phân phối có đồ thị 3D, cầu nối hai thế giới), công thức, công dụng, lời gọi Python và prompt AI tạo sinh cho từng phân phối |
| Mục lục phần 2 | `tables.html` | Thẻ chương, thành viên phòng thí nghiệm, lời và ký hiệu, bảng tổng hợp (liên kết cũ như `tables.html#table-z` sẽ chuyển đến chương tương ứng) |
| Phần 2 Chương 1 | `table_z.html` | Phân phối Z |
| Phần 2 Chương 2 | `table_t.html` | Phân phối t — khi bậc tự do tăng, giá trị t → giá trị z |
| Phần 2 Chương 3 | `table_chi2.html` | Phân phối χ² |
| Phần 2 Chương 4 | `table_f.html` | Phân phối F |
| Phần 2 Phụ lục | `appendix_df.html` | Bậc tự do là gì, vì sao là n − 1 (5 bước dễ hiểu) |
| Phần 2 Bẫy | `trap_errors.html` | Sai lầm loại 1·2, bảng phán đoán Y·Ŷ (hình pixel `assets/cm_*.png`, `build/gen_cm.py`), lưu ý khi đọc bảng phân phối |
| (Giải thích cũ) | — | Cách đọc bảng phân phối: ① Phân phối Z ② Phân phối t (khi bậc tự do tăng, giá trị t → giá trị z) ③ Phân phối chi-bình phương ④ Phân phối F, phụ lục bậc tự do (vì sao là cỡ mẫu − 1), bẫy khi diễn giải sai lầm loại 1·2 (bảng phán đoán Y·Ŷ, mô phỏng mốc bị vượt, kiểm định nhiều lần, tỷ lệ phát hiện sai, độ mạnh) và lưu ý khi đọc bảng phân phối. Nền trắng. Chọn **giải thích thường / giải thích dễ hiểu (cả phòng thí nghiệm)** |

- Ghi chép rà soát: `review/persona_review.md`
- Dựng lại: `build/` (`gen_data.py` tính giá trị bảng → `gen_cm.py` tạo hình pixel bảng phán đoán → `gen_info.py` tạo infographic pixel mở đầu từng chương (`assets/info_*.png`, cùng hình làm ảnh thu nhỏ `thumbs/ch_*.webp`, font SIL OFL `build/fonts/`) → `build.py` từ một file `tables.src.html` tạo mục lục và 7 trang chương rồi gắn lại từ điển)
- Giá trị bảng được tính bằng scipy 1.18.1.

## Ngôn ngữ

Bộ sách này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/probability_distribution_dictionary/index.vi.html) |
<!-- /i18n:langtable -->

## Prompt ảnh bìa (phần 2, 16:9)

16-bit RPG pixel art, night research lab with indigo-violet background and teal monitor glow. A huge glowing statistics table on the back wall drawn only as a grid of light cells (no letters or numbers), one cell highlighted in neon green with a cross-shaped path of lighter cells. In front: chibi scientist (thin teal rectangular glasses, spiky black hair with one white streak, small ponytail, white lab coat over black vest and tie) pointing at the bell curve; girl researcher (long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans) holding a clipboard; anthropomorphic fruit fly researcher (black body, big red compound eyes, blue helmet with gold stripe and pink and blue cables, white lab coat over black vest, black gloves) holding a magnifying glass; boxy beige retro CRT-monitor robot with mint pixel face, abacus-bead antenna and tank treads, holding a wooden abacus; two maid interns at the side, one with long straight black hair waving a small signal flag, one with ash-beige wavy hair and white frilled headband holding a pink teacup. A glowing bell curve floats in the middle with both tails shaded red. No text, no logos. 16:9.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

Văn: Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)
