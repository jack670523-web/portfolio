# 袁真誠｜個人簡歷網站

輔仁大學醫學資訊與創新應用學士學位學程一年級的個人簡歷網站，包含個人資訊、技能、經歷時間軸、專案作品集與聯絡方式，並支援響應式設計（手機版單欄顯示）、錨點平滑捲動與 hover 動畫效果。

- 網站預覽（GitHub Pages）：https://jack670523-web.github.io/portfolio/
- Repo：https://github.com/jack670523-web/portfolio

## 使用技術
- HTML / CSS（CSS Grid、Flexbox、響應式排版）
- Git / GitHub（分支、Pull Request、git revert、GitHub Pages 部署）
- AI 協作：使用 AI 代理協助建立 HTML 架構、CSS 排版與響應式設計，並理解其建議與代碼邏輯後再採用。

## A/B 版本實驗（Skills 區塊）
- A 版（feature/skills-bars，進度條）：以進度條加上自我評估百分比呈現技能熟練程度。
- B 版（feature/skills-tags，標籤雲）：以關鍵字標籤呈現技能，版面較簡潔。
- 採用結果：合併 A 版進度條到 main，未合併 B 版標籤雲（PR 保留未合併）。
- 採用理由：進度條能同時呈現技能項目與熟練程度，資訊量較完整，也方便讀者快速比較不同技能的程度；標籤雲雖然簡潔，但看不出熟練程度的差異，因此未採用。

## Git 流程紀錄
- 至少 3 次具意義的 commit，message 清楚表達內容。
- 功能分支 feature/skills-bars 建立 Pull Request 並合併回 main。
- A/B 實驗兩個分支各建立 PR，僅合併一個版本。
- 一次 git revert 練習（未使用 reset）。

我在這次作業中使用 git revert 回復某個 commit，原因是嘗試把網站主色改成橘色後，發現與整體藍紫色調不協調、閱讀感受較差，因此用 git revert 回復該次顏色修改，保留完整的版本歷史紀錄，而不是用 reset 刪除紀錄。
