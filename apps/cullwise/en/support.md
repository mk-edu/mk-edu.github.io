---
layout: app
app: cullwise
lang: en
title: Cullwise Support
permalink: /apps/cullwise/en/support/
icon: /apps/cullwise/icon.png
---
<!-- このファイルは Cullwise のリポジトリの scripts/sync_support_site.py が書き出す。直接編集しない -->
{% assign app = site.data.apps | where: "slug", page.app | first %}

# Support

Cullwise is an iPhone app (for iPhone with iOS 26 or later). You write, in your own words, which photos are safe to delete, and AI judges them one by one. You decide only the ones it is unsure about.

<div class="card" markdown="1">

### Contact Us

To report a problem or send a request, please use the contact below.

<a class="btn" href="{{ app.support_form_url }}">Open the Contact Form</a>

Reply time: within 7 days / Run by: the developer of Cullwise (an individual)

</div>

When you contact us, please include:

- Your iPhone model and iOS version
- The Cullwise version (shown at the bottom of Settings)
- What you did and what happened. If an error screen appeared, its text

**Please do not send photos or category text.** We will ask if we need them.

## FAQ

### I want my deleted photos back

Photos that Cullwise deletes go to "Recently Deleted" in iOS. You can restore them for about 30 days.

1. Open the Photos app.
2. Open "Recently Deleted". Unlock it with Face ID or Touch ID.
3. Select the photos you want back, then tap "Recover".

After 30 days they are gone for good. Cullwise has no "undo" feature of its own.

Apple's guide: [How to recover deleted photos](https://support.apple.com/en-us/124460)

If you use iCloud Photos, deleting on one device also deletes the photo on your other devices signed in to the same Apple Account.

### Will anything be deleted without my say-so?

No. Cullwise deletes only the photos you have checked and chosen to delete.

### What happens to my tickets when I change phones?

On the new iPhone, sign in to the App Store with the same Apple Account and open Cullwise. Your balance of purchased tickets comes back. You do not need to sign in or run a transfer step inside Cullwise.

Your judgment records are on your iPhone. If they do not carry over to the new iPhone, the same photos have to be judged again. If our server remembers a photo, it uses no tickets. If it does not remember it, or you recreated a category, tickets may be used.

If the Apple Account is different, the balance does not come back.

### Did my tickets go down? Did they go up?

- Judging one photo uses one ticket, however many categories you chose.
- Tickets used for a communication error or a failed judgment come back automatically.
- When the same photo can be recognized, judging it again with the same combination of categories uses no tickets. When it cannot be recognized, and after you ask us to delete your judged records, tickets may be used.
- Free tickets return to 200 at midnight Japan time on the 1st of each month. Free tickets are used first.
- Purchased tickets do not expire. It is not a subscription.

### I bought tickets but my balance did not go up

1. Check whether it says "Waiting for approval". The tickets are added once the purchase is approved.
2. Close Cullwise and open it again.
3. If it still does not go up, contact us with the time of purchase and the receipt email from Apple.

### I want a refund

Apple handles refunds of tickets. Apply at [Request a refund for apps or content that you bought from Apple](https://support.apple.com/en-us/118223). Cullwise cannot issue refunds.

Refunded tickets are deducted from your balance. If tickets you have already used are refunded, you may not be able to judge photos. You can still buy tickets and check your balance.


### It says judging isn't available

One of these appears:

- "Judging is paused. Try again later.": We have stopped judging on our side, for example while we fix a problem.
- "Judging is temporarily unavailable. Try again later.": The AI service or our server is having trouble.
- "The limit for today has been reached. Try again tomorrow.": The daily limit that protects our costs has been reached.

In every case, tickets are not used. Please try again later.

If a refund leaves your balance of purchased tickets below zero, the judging sheet says "Not enough tickets" and you cannot start judging. If our server refuses, it says "Judging is not available for this account." Buy enough tickets to cover the negative amount, and your purchased balance returns to zero or more, so you can judge again. You can still buy tickets and check your balance while it is below zero.

### Where are my photos sent? Are they stored?

Only the photos being judged are sent to an external AI service (OpenAI). We ask for your permission first. Cullwise's server does not store photos and does not write them to logs. After a photo reaches OpenAI, OpenAI's terms apply: to monitor for abuse, it normally stays with OpenAI for up to 30 days. It may stay longer when the law requires it or when needed to prevent harm. OpenAI states that it does not use the photo to train its AI.

For details, see the [Privacy Policy](/apps/cullwise/en/privacy/).

### I want to stop allowing photos to be sent to AI

In Settings, tap "Stop allowing photos to be sent to AI". The app asks again before the next judgment.

### Too many (or too few) delete candidates

On the result screen, move the slider to change the confidence needed for a delete candidate. Moving it does not use tickets.

### I want to request disclosure or deletion of my data

Use the form above and include the "Support ID" shown in the App's Settings. To prevent requests by someone else, we may ask for a screenshot of the Settings screen or the order ID on your Apple receipt. For a deletion request, we delete your judged records. After that, judging the same photo again uses tickets. We keep your ticket balance and purchase records so the balance stays correct. See section 7 of the [Privacy Policy](/apps/cullwise/en/privacy/).

## Legal notice (Act on Specified Commercial Transactions of Japan)

| Item | Details |
| --- | --- |
| Seller's name, address, and phone number | Disclosed without delay in writing or by email on request. Use the form above |
| Price | Shown on the App Store purchase screen |
| Other costs | Internet connection charges |
| Payment | App Store payment, charged when you confirm the purchase |
| Delivery | Tickets are available as soon as the purchase completes |
| Returns and cancellation | Digital goods cannot be cancelled after purchase. Apple handles refunds (see "I want a refund") |
| System requirements | iPhone with iOS 26 or later |

## Policies

- [Privacy Policy](/apps/cullwise/en/privacy/)
- [Terms of Use](/apps/cullwise/en/terms/)
