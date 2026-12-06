# GitHub Pages：從零開始部署靜態網站

這是實機教學使用的網站。預覽：https://j0935586110-lgtm.github.io/github-pages-tutorial-demo/

## 準備

安裝 [Git](https://git-scm.com/downloads) 和 [GitHub CLI](https://cli.github.com/)。Windows 可使用 Git Bash。準備 GitHub 帳號，不要將密碼、API 金鑰等放入公開儲存庫。

```bash
gh auth login
gh auth setup-git
git config --global user.name "你的名稱"
git config --global user.email "你的 GitHub noreply 電郵"
mkdir my-first-website
cd my-first-website
```

在資料夾建立 `index.html`，可直接複製本儲存庫的 [首頁](index.html) 並修改內容。

```bash
git init -b main
git add index.html
git commit -m "Create first website"
gh repo create my-first-website --public --source=. --remote=origin --push
```

上傳完成後，在瀏覽器開啟自己的儲存庫，選擇 **Settings → Pages → Deploy from a branch → main → / (root) → Save**。

或使用 Git Bash / Linux / macOS 的指令：

```bash
OWNER=$(gh api user --jq .login)
gh api --method POST "repos/$OWNER/my-first-website/pages" \
  -f 'source[branch]=main' -f 'source[path]=/' --jq .html_url
gh api "repos/$OWNER/my-first-website/pages" --jq '{url:.html_url,status:.status}'
```

等部署完成後，打開 `https://你的GitHub帳號.github.io/my-first-website/`。首次部署可能需要幾分鐘。

日後修改首頁：

```bash
git add index.html
git commit -m "Update website"
git push
```

GitHub Pages 適用於靜態 HTML/CSS/JavaScript，不直接提供後端程式或資料庫。免費方案可用公開儲存庫；公開儲存庫與網站內容皆可被外部訪問。

官方文件：https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
