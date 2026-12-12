# 蔡安妍 An Yen Tsai｜個人簡歷網站

這是我的個人簡歷單頁網站，介紹我的學歷、技能、經歷與作品。

- 學校：輔仁大學醫學資訊與創新應用學士學位學程
- Email：anyentsai@gmail.com
- GitHub：https://github.com/anyentsai-png
- 網站：https://anyentsai-png.github.io/anyentsai-website/

## 網站內容

- 關於我
- 技能
- 工作／經歷時間軸
- 專案作品集
- 聯絡方式

網站支援響應式排版，在手機寬度下會改為單欄顯示，並包含錨點平滑捲動與卡片 hover 動畫。頭貼在滑鼠停留或手機點按時，會出現紅色小惡魔貓耳與尾巴的互動裝飾。

## A/B 版本實驗

我針對技能區實作了兩個版本，並分別建立分支與 Pull Request：

- A 版（`feature/skills-bars`，PR #1）：以進度條呈現三項技能，並標示熟練程度百分比。
- B 版（`feature/skills-tags`，PR #2）：以標籤雲呈現三項技能，版面較簡潔。

最後我採用 A 版進度條並合併 PR #1，因為進度條能讓瀏覽者一眼看出每項技能的熟練程度差異，資訊量較完整，也與網站的米白淺咖配色搭配。B 版標籤雲雖然簡潔可愛，但無法呈現程度高低，因此未採用，PR #2 已關閉但未合併。

## git revert 說明

我在這次作業中使用 git revert 回復某個 commit，原因是我嘗試將網站背景改為較深的米咖色（`style: try darker beige background`）後，發現背景與文字的對比降低、閱讀較吃力，因此使用 `git revert --no-edit HEAD` 回復該次修改，保留完整的版本紀錄並恢復原本較清楚的米白背