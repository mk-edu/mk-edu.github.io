---
layout: app
app: cullwise
lang: en
title: Cullwise
permalink: /apps/cullwise/en/
icon: /apps/cullwise/icon.png
---
<!-- このファイルは Cullwise のリポジトリの scripts/sync_support_site.py が書き出す。直接編集しない -->
{% assign app = site.data.apps | where: "slug", page.app | first %}

# Cullwise

Describe in your own words which photos are safe to delete, and AI judges them one by one. Only the photos it is confident about become delete candidates; you decide the ones it is unsure about.

- Write categories in plain text, like "receipts" or "price tag photos"
- Every judgment comes with a probability. Look only at the unsure photos and decide one by one
- Nothing is deleted on its own. Deleted photos go to "Recently Deleted" and can be restored for about 30 days
- Not a subscription: you pay per photo judged, with tickets. 200 tickets a month are free
- No account needed. With the same Apple Account, purchased tickets come back after you change phones
- Only the photos being judged are sent to an external AI service, and we ask for your permission first

Requires iOS 26 or later on iPhone.

{% if app.app_store_url %}<a class="btn" href="{{ app.app_store_url }}">View on the App Store</a>{% endif %}
