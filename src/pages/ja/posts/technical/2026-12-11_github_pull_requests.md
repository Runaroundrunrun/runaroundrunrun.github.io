---
layout: ../../../../layouts/ja/MarkdownPostLayoutJa.astro
title: GitHub上でブランチをマージする (Pull request)
published: 2026-12-11
modified: 2026-12-13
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

## Links
- <a class="icon-new-tab" target="_blank" href="https://docs.github.com/ja/pull-requests/how-tos/create-pull-requests/creating-a-pull-request">pull request の作成 - GitHubドキュメント</a> (最終閲覧日: 2026-12-13)
- <a class="icon-new-tab" target="_blank" href="https://docs.github.com/ja/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request">pull request のマージ - GitHubドキュメント</a> (最終閲覧日: 2026-12-13)