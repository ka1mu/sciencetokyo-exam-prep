# Science Tokyo (旧・東京工業大学) 理工学系 入試対策リポジトリ

直近7年間（2020〜2026年度）の東京科学大学（旧・東京工業大学）理工学系 一般選抜（前期日程）の過去問アーカイブ・出題傾向分析・LaTeX製オリジナル対策予想問題集をまとめたリポジトリです。

## ディレクトリ構成

```text
sciencetokyo-exam-prep/
├── past_exams/           # ダウンロード済み過去問・公式出題意図PDF（2020〜2026）
│   ├── 2026_R8/          # 数学・物理・化学（問題＋出題意図）、英語（出題意図）
│   ├── 2025_R7/          # 数学・物理・化学（問題）、数学・物理・英語（出題意図）
│   ├── 2024_R6/          # 数学・物理・化学（問題）、数学・化学・英語（出題意図）
│   ├── 2023_R5/          # 数学（問題）
│   ├── 2022_R4/          # 数学（問題）
│   ├── 2021_R3/          # 数学（問題）
│   └── 2020_R2/          # 数学（問題）
├── analysis/
│   └── trend_analysis.md # 7年間の英数物化 出題傾向分析レポート
└── practice_exams/       # 傾向を踏まえたLaTeX対策予想問題＋完全解答解説（PDF同梱）
    ├── math_practice.tex / .pdf
    ├── physics_practice.tex / .pdf
    ├── chemistry_practice.tex / .pdf
    └── english_practice.tex / .pdf
```

> **著作権・入手状況に関する注記**
> - **英語の問題本文**は著作権上の理由により大学公式サイトでは非公開（出題の意図のみ公開）のため、本リポジトリには公式「出題の意図」PDFのみ格納しています。
> - **2020〜2023年度の物理・化学**は2024年の大学統合に伴うサイト移行により公式公開が終了しているため、赤本または東進過去問データベース（要無料会員登録）等から別途入手してください。

## LaTeX コンパイル方法

```bash
cd practice_exams
lualatex math_practice.tex
lualatex physics_practice.tex
lualatex chemistry_practice.tex
lualatex english_practice.tex
```
