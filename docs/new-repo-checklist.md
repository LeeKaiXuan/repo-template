# 新 repo 設定清單

用這個範本建好新 repo 後，照順序做一次。全部完成後，可以刪掉這個檔案。

範本只會複製檔案，GitHub 上的設定要自己開。

## 1. 填內容

- [ ] 確認 `LICENSE` 的年份和著作權人。預設是 MIT。
- [ ] 找出所有待填的地方，逐一填好：`grep -rn "TODO(template)" . --exclude-dir=.git --exclude=new-repo-checklist.md`
- [ ] 把 `scripts/` 的四支腳本改成你的語言要跑的指令。沒改之前，腳本會故意失敗，CI 不會假裝通過。
- [ ] 在 `.github/dependabot.yml` 加上你的語言，並在 `.gitignore` 補上該語言的產物。

## 2. GitHub 設定（建好 repo 就能做）

每一項都寫了網頁上的位置。`gh` 指令是同一個操作的另一種做法，二選一就好，在 repo 的資料夾裡執行，`{owner}/{repo}` 會自動代入。

- [ ] **兩步驟驗證**：個人帳號的 **Settings → Password and authentication**。
- [ ] **長期分支**：從 `main` 建立 `develop` 和 `hot-fix`。用範本建 repo 時**不要勾 Include all branches**：那樣建出來的分支沒有共同歷史，不能互相合併或開 PR。

  ```sh
  git push origin main:develop main:hot-fix
  ```

- [ ] **只用 merge commit**：**Settings → General → Pull Requests**，勾選 **Allow merge commits**，取消 **Allow squash merging** 和 **Allow rebase merging**。**Automatically delete head branches** 也要取消，否則合併到 `main` 後會刪掉 `develop` 或 `hot-fix`。

  ```sh
  gh api -X PATCH 'repos/{owner}/{repo}' -F allow_merge_commit=true -F allow_squash_merge=false -F allow_rebase_merge=false -F delete_branch_on_merge=false
  ```

- [ ] **合併訊息用 PR 標題**：在同一區塊，把 **Allow merge commits** 的預設訊息改成 **Pull request title and description**，`main` 的歷史會比較好讀。

  ```sh
  gh api -X PATCH 'repos/{owner}/{repo}' -f merge_commit_title=PR_TITLE -f merge_commit_message=PR_BODY
  ```

- [ ] **不可變更的發佈**：**Settings → General → Releases**，勾選 **Enable release immutability**。只對之後的發佈有效，所以要在第一次發佈前開。

  ```sh
  gh api -X PUT 'repos/{owner}/{repo}/immutable-releases'
  ```

- [ ] **Actions 預設唯讀**：**Settings → Actions → General → Workflow permissions**，選 **Read repository contents and packages permissions**。需要更多權限的 workflow 已在檔案裡自己宣告。同一區塊的 **Allow GitHub Actions to create and approve pull requests** 不要勾選。

  ```sh
  gh api -X PUT 'repos/{owner}/{repo}/actions/permissions/workflow' -f default_workflow_permissions=read -F can_approve_pull_request_reviews=false
  ```

- [ ] **簡介和 topics**：repo 首頁右側 **About** 的齒輪圖示，讓別人比較容易搜尋到。
- [ ] **關掉用不到的頁面**：**Settings → General → Features**，取消 **Wikis** 和 **Projects**。

  ```sh
  gh api -X PATCH 'repos/{owner}/{repo}' -F has_wiki=false -F has_projects=false
  ```

- [ ] **Dependabot alerts**：**Settings → Advanced Security**。

  ```sh
  gh api -X PUT 'repos/{owner}/{repo}/vulnerability-alerts'
  ```

  如果也開了 Dependabot security updates，它的 PR 會指向 `main`，被 `branch-policy` 擋下。把 PR 的目標分支改成 `develop` 就好。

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

## 5. 公開之後

公開的方法：**Settings → General → Danger Zone → Change visibility**。下面幾項在免費方案要公開後才能開。

- [ ] **保護 `main`**：先讓一個 PR 跑過 CI，再到 **Settings → Rules → Rulesets → New ruleset → Import a ruleset**，選 `.github/rulesets/main.json`。匯入後，`main` 只接受通過檢查的 PR，不能直接 push、force push 或刪除。

  ```sh
  gh api -X POST 'repos/{owner}/{repo}/rulesets' --input .github/rulesets/main.json
  ```

- [ ] **保護 `develop` 和 `hot-fix`**：用同樣的方法匯入 `.github/rulesets/long-lived.json`。匯入後不能刪除或 force push 這兩個分支，但還是可以直接 push。

  ```sh
  gh api -X POST 'repos/{owner}/{repo}/rulesets' --input .github/rulesets/long-lived.json
  ```

用了 ruleset 就不用再設舊的 branch protection。

- [ ] **私下回報漏洞**：**Settings → Advanced Security → Private vulnerability reporting**。`SECURITY.md` 會請人用它。

  ```sh
  gh api -X PUT 'repos/{owner}/{repo}/private-vulnerability-reporting'
  ```

  有人回報時要收得到通知：repo 首頁的 **Watch** 選 **All Activity**，或在 **Custom** 勾選 **Security alerts**。處理步驟在 [releasing.md](releasing.md#fix-a-security-vulnerability)。

- [ ] **擋下誤傳的密碼**：在同一頁開啟 **Secret Protection** 和 **Push protection**。

  ```sh
  gh api -X PATCH 'repos/{owner}/{repo}' -F 'security_and_analysis[secret_scanning][status]=enabled' -F 'security_and_analysis[secret_scanning_push_protection][status]=enabled'
  ```

- [ ] **CodeQL**：語言有支援的話，在同一頁的 **Code scanning** 選 **Default setup**。
- [ ] **外部 PR 要先核准才跑 CI**：**Settings → Actions → General → Approval for running fork pull request workflows**，至少選 **Require approval for first-time contributors**。

`main.json` 需要的核准數是 0，因為 GitHub 不讓作者核准自己的 PR。有第二位維護者後，改成 1。

最後確認設定有生效：

```sh
gh api 'repos/{owner}/{repo}' --jq '{visibility, allow_merge_commit, allow_squash_merge, allow_rebase_merge, delete_branch_on_merge, merge_commit_title, merge_commit_message, has_wiki, has_projects, security_and_analysis}'
gh api 'repos/{owner}/{repo}/actions/permissions/workflow'
gh api 'repos/{owner}/{repo}/vulnerability-alerts' --silent && echo 'Dependabot alerts: on'
gh api 'repos/{owner}/{repo}/immutable-releases'
gh api 'repos/{owner}/{repo}/private-vulnerability-reporting'
gh api 'repos/{owner}/{repo}/rules/branches/main' --jq '.[].type'
gh api 'repos/{owner}/{repo}/rules/branches/develop' --jq '.[].type'
gh api 'repos/{owner}/{repo}/rules/branches/hot-fix' --jq '.[].type'
```

## 之後才加

| 什麼時候 | 加什麼 |
| --- | --- |
| 第一次發佈前 | `CHANGELOG.md` |
| 公開滿 90 天 | OpenSSF Scorecard 的 workflow |
| 有第二位維護者 | `CODEOWNERS`、`GOVERNANCE.md`，核准數改為 1 |
| 出現難以回頭的設計決定 | `docs/adr/` |
