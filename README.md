# 卷卷的账本 · 页面更新源

> ⚠️ 本仓库**只属于「卷卷的账本」这个个人记账 App**，只放它的页面文件，不放任何其他项目。

## 这是什么

- 给「卷卷的账本」安卓 App（包名 `com.juanjuan.ledger`）做**页面自动更新**用的。
- 仓库里只有两个文件：
  - `04-ledger.html` —— 账本 App 的页面代码（界面 + 逻辑）
  - `README.md` —— 你正在看的这份说明
- **不含任何账目 / 账本 / 个人数据**。所有记账数据只存在手机本地（`/data/user/0/com.juanjuan.ledger/files/ledger.json`），不会上传到这里。

## 以后怎么更新

把新版 `04-ledger.html` **覆盖上传**到本仓库根目录（Add file → Upload files，同名覆盖），
App 下次打开约 2 秒后会自动比对版本号，新版就自动换上，账本一笔不动。

## 更新源地址（App 里默认已填好）

- Raw：`https://raw.githubusercontent.com/chenye323/juanjuan-ledger/main/04-ledger.html`
- 加速（手机打不开 GitHub 时）：`https://cdn.jsdelivr.net/gh/chenye323/juanjuan-ledger@main/04-ledger.html`

仓库必须是 **Public**（公开），否则 App 读不到 Raw。
