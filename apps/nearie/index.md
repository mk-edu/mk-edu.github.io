---
layout: app
app: nearie
lang: ja
title: Nearie
permalink: /apps/nearie/
icon: /apps/nearie/icon.png
---
{% assign app = site.data.apps | where: "slug", page.app | first %}

# Nearie

住所を入れると、部屋のまわりのスーパー、コンビニ、駅などまで、歩いて何分かかるかを調べられるアプリです。引っ越し先を選ぶときに使えます。

- 住所を入れるだけ。アカウント登録はなし
- 歩く時間と、そこまでの道を地図で確かめられる
- 無料で使えます。Proを購入すると、使える機能が増え、広告が出なくなります

{% if app.app_store_url %}<a class="btn" href="{{ app.app_store_url }}">App Store で見る</a>{% endif %}
