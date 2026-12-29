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

引っ越す前に近所がわかるアプリです。気になる物件を追加すると、駅やスーパーまで歩いて何分かを調べて並べて比べられます。

- 駅、スーパー、コンビニ、ジム、病院などから、近くにほしい場所を選べる
- 徒歩、自転車、車から行き方を選び、何分までかを自分で決めて、条件に合う物件から順に並べる
- 会社や学校まで電車で何分かも比べる
- 気になる物件を表で見比べる
- 内見のメモと写真、入居時の傷を物件ごとに残す
- 店までの道を3Dの地図で見られる
- 物件ページのスクショを選ぶと住所と家賃が入る。画像はiPhoneの中だけで読み取ります
- アカウント登録なし。物件、条件、メモ、写真はiCloudに自動で保存します

無料で2件まで追加できます。Proは買い切りで、何件でも追加でき、よく行く店を選んで比べられます。広告も消えます。

iOS 17以降のiPhoneに対応しています。

{% if app.app_store_url %}<a class="btn" href="{{ app.app_store_url }}">App Store で見る</a>{% endif %}
