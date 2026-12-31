# 新 repo 設定清單

用這個範本建好新 repo 後，照順序做一次。全部完成後，可以刪掉這個檔案。

範本只會複製檔案，GitHub 上的設定要自己開。

## 1. 填內容

- [ ] 確認 `LICENSE` 的年份和著作權人。預設是 MIT。
- [ ] 找出所有待填的地方，逐一填好：`grep -rn "TODO(template)" . --exclude-dir=.git --exclude=new-repo-checklist.md`
- [ ] 把 `scripts/` 的四支腳本改成你的語言要跑的指令。沒改之前，腳本會故意失敗，CI 不會假裝通過。
- [ ] 在 `.github/dependabot.yml` 加上你的語言，並在 `.gitignore` 補上該語言的產物。

## 2. 開 GitHub 設定

- [ ] 從 `main` 建立 `develop` 和 `hot-fix` 分支。用範本建 repo 時如果勾了 **Include all branches**，就已經有了。
- [ ] 到 **Settings → General → Pull Requests**，只留 **Allow merge commits**，關掉 squash 和 rebase。**Automatically delete head branches** 也要關著，否則合併到 `main` 後會刪掉 `develop` 或 `hot-fix`。
- [ ] 帳號開啟兩步驟驗證。
- [ ] 到 **Settings → Advanced Security** 開啟 Dependabot alerts。

下面三項在免費方案要等 repo 公開後才能開：

- [ ] 到 **Settings → Rules → Rulesets** 匯入 `.github/rulesets/main.json`。先讓一個 PR 跑過 CI，再匯入。
- [ ] 到 **Settings → Advanced Security** 開啟 Private vulnerability reporting。`SECURITY.md` 會請人用它回報漏洞。
- [ ] 語言有支援的話，在同一頁開啟 CodeQL 預設掃描。

`main.json` 需要的核准數是 0，因為 GitHub 不讓作者核准自己的 PR。有第二位維護者後，改成 1。

## 3. 鎖定 GitHub Actions 版本

`.github/workflows/actions.lock` 記錄每個 Action 和間接相依的確切 commit，CI 的 `verify-lockfile` 會檢查它有沒有過期。新增 workflow 或改了 `uses:` 之後，重新產生並一起提交：

```sh
gh extension install github/gh-actions-lock   # 只需要一次
gh actions-lock
```

## 4. 公開之前

- [ ] 如果你受雇於公司，先確認公司的智慧財產與開源規定。
- [ ] 版本歷史、issue 和 PR 裡沒有密碼或內部資料。
- [ ] 名稱沒有和現有專案或商標衝突。
- [ ] 相依套件的授權和你選的授權相容。

## 之後才加

| 什麼時候 | 加什麼 |
| --- | --- |
| 第一次發佈前 | `CHANGELOG.md`，並開啟不可變更的發佈 |
| 公開滿 90 天 | OpenSSF Scorecard 的 workflow |
| 有第二位維護者 | `CODEOWNERS`、`GOVERNANCE.md`，核准數改為 1 |
| 出現難以回頭的設計決定 | `docs/adr/` |
