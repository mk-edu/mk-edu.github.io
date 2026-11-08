---
layout: app
app: cullwise
lang: ja
title: Cullwise
permalink: /apps/cullwise/
icon: /apps/cullwise/icon.png
---
<!-- このファイルは Cullwise のリポジトリの scripts/sync_support_site.py が書き出す。直接編集しない -->
{% assign app = site.data.apps | where: "slug", page.app | first %}

# Cullwise

消していい写真の条件を自分の言葉で書くと、AI が1枚ずつ判定してくれるアプリです。自信があるものだけを消す候補にし、迷った写真だけ、あなたが決めます。

- 「レシート」「値札の写真」のように、カテゴリを文章で書く
- 判定は確率つき。迷った写真だけを見て、1枚ずつ決められる
- 自動では消さない。消した写真は「最近削除した項目」に移り、約30日は戻せる
- サブスクではなく、判定した枚数分のチケット制。毎月200枚は無料
- アカウント登録なし。同じ Apple Account なら、機種を変えても買ったチケットが戻る
- 判定する写真だけを、外部の AI サービスに送る。送る前に、あなたの許可を取る

iOS 26 以降の iPhone に対応しています。

{% if app.app_store_url %}<a class="btn" href="{{ app.app_store_url }}">App Store で見る</a>{% endif %}
