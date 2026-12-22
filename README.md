# 東京科学大学（理工学系 / 旧・東京工業大学）前期日程 過去問7年分・傾向分析・本番形式対策予想問題

東京科学大学（旧・東京工業大学）理工学系 一般選抜（前期日程）の直近7年分（2020〜2026年度）の過去問・公式「出題の意図」を収集・分析し、**公式試験冊子に準拠した LaTeX 対策予想問題（問題冊子・解答用紙・解答解説の3点セット × 4科目）** を収録したリポジトリです。

## ディレクトリ構成

```text
sciencetokyo-exam-prep/
├── past_exams/            # 過去問PDF・公式「出題の意図」（2020〜2026年度 / 全24ファイル）
│   ├── 2026_R8/           # 数・物・化（問題＋出題の意図）、英（出題の意図）
│   ├── 2025_R7/           # 数・物・化（問題＋出題の意図）、英（出題の意図）
│   ├── 2024_R6/           # 数・物・化（問題）、数・化・英（出題の意図）
│   └── 2020_R2〜2023_R5/  # 数学問題（4年分）
├── analysis/
│   └── trend_analysis.md  # 7年分定量分析・公式「出題の意図」統合分析・出題枠マッピング
└── practice_exams/        # 本番準拠 LaTeX 予想問題（LuaLaTeX + TikZ）
    ├── isct_common.sty    # 公式表紙・四角囲み大問番号・解答用紙枠・原稿用紙マクロ
    ├── math_{exam,answer_sheet,solutions}.{tex,pdf}
    ├── physics_{exam,answer_sheet,solutions}.{tex,pdf}
    ├── chemistry_{exam,answer_sheet,solutions}.{tex,pdf}
    └── english_{exam,answer_sheet,solutions}.{tex,pdf}
```

## 対策予想問題（本番準拠 3点セット × 4科目）

実際の2026年度（令和8年度）公式問題冊子・解答用紙のレイアウトを参照し、以下を忠実に再現しています：
- **公式表紙**：右上年号表記、字間を広げた明朝科目名、試験時間、注意事項、受験番号の数字見本枠（0〜9）
- **TikZ ベクター図版**：数学（空間四面体・複素数平面）、物理（平行レールとばね・可変コンデンサーLC回路・断熱シリンダーとばねピストン）、化学（電気分解槽・面心立方格子・芳香族変換系統図・構造式）
- **本番形式の解答用紙**：受験番号枠（上部）・受験番号下2桁枠（下部）、物理の「答＋導出過程」枠、化学の「6択（1〜2個選択）＋1桁数字枠＋記述・構造式枠」、英語の「65字/35字原稿用紙マス目＋罫線和訳・英訳枠」

| 科目 | 試験時間 / 配点 | 問題冊子 | 解答用紙 | 解答・解説 |
| :--- | :--- | :--- | :--- | :--- |
| **数学** | 180分 / 300点 | `math_exam.pdf` (B5・12p) | `math_answer_sheet.pdf` (B5・5p) | `math_solutions.pdf` (2p) |
| **物理** | 120分 / 150点 | `physics_exam.pdf` (B5・20p) | `physics_answer_sheet.pdf` (B5・3p) | `physics_solutions.pdf` (2p) |
| **化学** | 120分 / 150点 | `chemistry_exam.pdf` (B5・33p) | `chemistry_answer_sheet.pdf` (B5・1p) | `chemistry_solutions.pdf` (2p) |
| **英語** | 90分 / 150点 | `english_exam.pdf` (B5・10p) | `english_answer_sheet.pdf` (B5・2p) | `english_solutions.pdf` (2p) |

## 再ビルド方法

```bash
cd practice_exams
for f in *_exam.tex *_answer_sheet.tex *_solutions.tex; do
  lualatex -interaction=nonstopmode "$f"
done
```
