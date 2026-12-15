# GA4 demo account exploration guide

## 1. Get access (free)
1. Sign in to Google with your Gmail account.
2. Open the official demo account page: https://support.google.com/analytics/answer/6367342 (short link: https://goo.gle/ga-demo).
3. Click **Google Analytics 4 property: Google Merchandise Store (web data)**. You get Read and Analyze access, so you can look and build explorations but not change settings.
4. Check the property name at the top left says **GA4 - Google Merchandise Store**.

## 2. Set one date range and write it down
Use a fixed range, for example the last 28 days or one full month, and use the same range for every question. Write it in your report, so someone else can repeat your work.

## 3. Questions to answer (and where to look)
Menu names can change a little, so use the search box at the top if you cannot find a report.

| # | Question | Where to look |
|---|---|---|
| 1 | How many users and sessions were there, and how many new users? | Reports > Reports snapshot |
| 2 | Which channel brings the most sessions? Which gives the best engagement and conversions? | Reports > Acquisition > Traffic acquisition (look at the Session default channel group) |
| 3 | Which pages or screens get the most views? | Reports > Engagement > Pages and screens |
| 4 | How do mobile, desktop and tablet compare? | Reports > Tech > Tech details (Device category) |
| 5 | What are the top products by revenue or purchases? | Reports > Monetization > Ecommerce purchases |
| 6 | Where do people drop out of the purchase journey? | Explore > Funnel exploration template |
| 7 | Free question: compare two things you are curious about | Explore > Free form template |

## 4. For each question, write down
- the number you saw (and the date range),
- one sentence: what it means in business words,
- one question it makes you ask.

## 5. Take screenshots (Win + Shift + S)
One per question, with the date range and report name visible. Save in `screenshots/`.

## 6. Practise first with the sample export
`practice/` has a made-up GA4-style export and a script. It shows the same kind of analysis (engagement rate, key event rate, revenue per session) so you can write your findings quickly. It is practice data, not real GA4 data.

## Notes
- The demo account cannot be used with the Analytics Reporting API, so use the screens and exports.
- Do not mix numbers from the practice data into your report about the demo account.
