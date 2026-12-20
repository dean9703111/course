# PPA 講義（ppacourse）

寫或改任何一章的 `content.md` 之前，先讀：

1. `../../video/ppa_course/_共用/講義規格.md`：作者 2026-12-20 逐行手改後定案的寫法，跟 skill 或 `course/CLAUDE.md` 衝突時以它為準
2. `01-claude/content.md`：照規格定稿的範本

作者常在編輯器同時改 `content.md`，動手前重讀檔案，只改目標段落，不要整份覆蓋。

改完從 repo 根目錄跑，前兩個都要 0 項／0 警告：

```
python3 video/ppa_course/tools/check_handout.py course/ppacourse/<章>
node .agents/skills/course-page-generator/scripts/build.mjs course/ppacourse --check
node .agents/skills/course-page-generator/scripts/generate-og.mjs course/ppacourse
```

還沒開放的章：`course.yaml` 的 `published` 沒列到的章，`index.html` 是「課程設計中」頁，完整內容在同資料夾的 `preview.html`（不進 git）。開放一章＝把資料夾名稱加進 `published`，再重跑上面的 build 與 OG。要不要開放由作者決定。

作者又手動改了新的地方時，比對出規則，補進講義規格與 `check_handout.py`。
