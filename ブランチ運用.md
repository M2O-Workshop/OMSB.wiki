当ページでは、OMSBにおけるブランチ運用の考え方を簡単にまとめる。

# ブランチ運用方式の選択
代表的なブランチ運用の手法として、*Git Flow*と*GitHub Flow*がある。  
OMSBにおいては、より簡便は運用にしたいので、[GitHub Flow](http://qiita.com/tbpgr/items/4ff76ef35c4ff0ec8314)をベースに、m2oの事情を加味したブランチ運用とする。

# GitHub Flow(m2o版)

## 基本的考え方
- ブランチの種類は、以下の2種類とする。
  - master  
    常にデプロイ可能な状態とする。よって、masterへ直接commit/mergeは禁止とし、  
    必ずPullRequestによるレビュ後にmergeする。
  - feature  
  　アプリケーションに対するあらゆる改修・機能追加は、featureブランチにて行う。  
    featureブランチは改修・機能追加の単位に複数作成し、ローカルにて開発、テストを実施する。  
    masterブランチへのmergeは、必ずPullRequestにて行う。

###### イメージ図
![Installed JREs](images/branch_policy_sample01.png)

# ブランチ命名規約
以下の通りとする。

| 用途            | 命名規約                  |例                            |
| :-------------- | :----------------------- | :--------------------------- |
| 新機能開発・改修  | feature-(機能名)-(issue#)|feature-add-login-auth-#13    |
| masterのバグ改修 | hotfix-(機能名)-(issue#) |hotfix-overtime-calculation-#42|
