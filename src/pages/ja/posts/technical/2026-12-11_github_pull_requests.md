---
layout: ../../../../layouts/ja/MarkdownPostLayoutJa.astro
title: GitHub上でブランチをマージする (Pull request)
published: 2026-12-11
modified: 
lang: 'ja'
category: technical 
---
いつものPCが使えないとき（旅行中とか）に、どうしてもブランチをマージしたくなるタイミングがあり、GitHub上でマージした。

そのときの手順を備忘として残しておく。

## マージ（Pull request）手順

1. 対象となるプロジェクトにGitHub上でアクセスし、`Pull requests`タブをクリック。
2. `New Pull Request`をクリック。
3. `base`にマージ先のブランチ、`compare`にマージしたいブランチを選択する。
4. 表示されるdiffを確認。
5. `Create pull request`をクリック。
6. コミットメッセージを入力し、`Create pull request`をクリック。
7. `Pull requests`タブで、`merge pull request`をクリック。
8. `Confirm merge`をクリック。

これでマージができる！

