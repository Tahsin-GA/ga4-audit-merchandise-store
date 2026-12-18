# GA4 Audit: Google Merchandise Store (demo account)

A learning project that analyzes the public Google Analytics 4 demo account (Google Merchandise Store). It is not client work. Every number comes from a Google Sheet tab, stored in two workbooks in the `data/` folder (one for Parts 1 to 3, one for Parts 4 to 6). Each table names its source tab.

**Date range for all numbers unless stated: Sep 13 to Oct 10, 2026 (custom).**

---

## 1. Executive summary

**Headline finding (Direct traffic on mobile)**

- **I observe** that Direct mobile users reach View Item at 2.98% (1,406 of 47,188 users), against 43.67% for Direct desktop (7,921 of 18,137).
- **This matters because** Direct mobile is 72.16% of Direct users, and 45,782 of them (70.0% of all Direct users) did not reach View Item. If Direct mobile matched Direct's overall rate (14.30%), about 5,344 more users would reach View Item, about 424 more purchasers, worth roughly $65.7K to $107.0K in the window depending on the order value assumed. This is a possibility, not a forecast. Why the gap exists is untested; candidates are a page that fails on mobile and non-human traffic.
- **The business should** have an analyst open `/` (where 93.4% of Direct mobile sessions land) on one iPhone and one Android within 7 days, typing the store address directly, and flag the page if its main content or product links fail to load on either device.

**Other findings**

- Site funnel: 22.32% of session-start users reach View Item and 1.77% purchase. The largest leak is session start to View Item.
- `google / cpc` converts at 0.54% against 1.46% for `google / organic` and `(direct) / (none)`.
- Switching from Paid and organic last click to Data-driven attribution moved no channel's credit by more than 9.68 purchases out of 1,870 (0.52%).
- Of users first seen in a week, 1.98% to 4.36% were active again in the following week (any event, all devices).

---

## 2. Scope and method

- **Data:** GA4 demo account, view-only (no export). Tables were rebuilt in Google Sheets from what GA4 displayed. GitHub does not preview `.xlsx` files, so download the workbooks to open them.
- **Repository contents:** `README.md`; `screenshots/` (numbered images used below); `data/` with two workbooks. The Parts 1 to 3 workbook holds the tabs `Part1_Channels`, `GA4_Funnel_Part2`, `Device`, `Channel`, `Direct_x_Device`, `Paid` and `Direct_Mobile_Impact`. The Parts 4 to 6 workbook holds `UTM_Builder`, `Part5_Landing`, `Part5_Cohort` and `Part5_Attribution`.
- **GA4 tools used:** Reports, Explore (funnel exploration, free form, cohort exploration), Advertising > Attribution > Attribution models.
- **Own test property:** a GA4 property and a Google Sites test site, used to practice tracking setup (section 7).
- **Definitions:** a *user* is a browser or device ID; a *session* is one visit (ends after 30 minutes of inactivity); an *engaged session* lasts over 10 seconds, has a key event, or has 2 or more page views; a *key event* is an event marked as important (formerly "conversion").
- **Funnel settings:** closed funnel, "indirectly followed by", no time limit; step 5 = `purchase` or `in_app_purchase`. Step counts are users.
- **Segments (event scope, read from the segment editor):**
  - *Direct traffic*: include events when Session default channel group exactly matches Direct.
  - *Paid traffic*: include events when Session default channel group is one of Paid Shopping, Paid Search, Paid Social and further paid values (the list is truncated on screen).
- **Checks used:**
  - Rule 1 (sample size): treat a segment as reliable only with at least 24 purchasers. 24 is a borrowed rule of thumb, not a law.
  - Margin of a rate: 1.96 x SQRT(p x (1 - p) / n) x 100 points (n = previous step's users, assuming independent users). A gap counts as real only if it is bigger than the margin.

---

## 3. Part 1: revenue per session by source / medium

Source: Sheet tab `Part1_Channels` (Explore, free form).

| Source / medium | Sessions | Engagement rate | Avg engagement time | Transactions | Revenue | Conversion | AOV | Revenue per session |
|---|---|---|---|---|---|---|---|---|
| **Total** | 130,136 | 42.63% | 55s | 1,870 | $325,190.93 | 1.44% | $173.90 | $2.50 |
| (direct) / (none) | 80,732 | 30.19% | 45s | 1,177 | $182,271.41 | 1.46% | $154.86 | $2.26 |
| google / organic | 33,751 | 72.09% | 1m 16s | 493 | $99,343.26 | 1.46% | $201.51 | $2.94 |
| (not set) | 7,055 | 13.03% | 57s | 40 | $4,319.41 | 0.57% | $107.99 | $0.61 |
| google / cpc | 5,876 | 35.60% | 25s | 32 | $8,069.02 | 0.54% | $252.16 | $1.37 |
| art-analytics.appspot.com / referral | 1,154 | 79.55% | 2m 37s | 64 | $10,305.15 | 5.55% | $161.02 | $8.93 |
| bing / organic | 1,049 | 63.20% | 56s | 2 | $89.55 | 0.19% | $44.78 | $0.09 |

Revenue per session = conversion x AOV. Conversion = transactions / sessions. AOV = revenue / transactions.

**Findings**

- `google / organic` earns about 2.1x the revenue per session of `google / cpc` ($2.94 against $1.37).
- The gap comes from conversion (1.46% against 0.54%, about 2.7x), not order value (cpc's AOV is higher, about 1.25x).
- cpc visitors are less engaged: 35.60% against 72.09%, and 25s against 1m 16s (organic visitors spend about 3.04x as long).
- `bing / organic` (2 transactions) fails Rule 1 and is not interpreted. `(not set)` (7,055 sessions, 40 transactions) passes Rule 1, but its cause is unexplained, so it is not interpreted either.

---

## 4. Funnel findings

Source: Sheet tab `GA4_Funnel_Part2`. Counts are users.

| Step | Users | % of step 1 | Step conversion | Drop-off | Users lost |
|---|---|---|---|---|---|
| session_start | 94,612 | 100% | | | |
| view_item | 21,114 | 22.32% | 22.32% | 77.68% | 73,498 |
| add_to_cart | 6,329 | 6.69% | 29.98% | 70.02% | 14,785 |
| begin_checkout | 3,397 | 3.59% | 53.67% | 46.33% | 2,932 |
| purchase | 1,676 | 1.77% | 49.34% | 50.66% | 1,721 |

- Overall completion is 1.77%. View Item to purchase is 7.94% (1,676 of 21,114).
- **Biggest leak:** session start to View Item (73,498 users lost).
- **Scenario:** if 1 more point of session-start users reached View Item, that is 946 users, about 75 more purchasers, or $15,136 to $18,940 (4.66% to 5.83% of window revenue, using $201.51 to $252.16 AOV). Cross-check: 75.11 more purchasers is +4.48% on 1,676. This is a possibility, not a forecast.

![Funnel settings and chart](screenshots/01_funnel_settings_fexploration.png)

---

## 5. Device, channel and paid findings

### Device (Sheet tab `Device`)

| Device | Start users | View Item users | Reach rate | Share of lost users |
|---|---|---|---|---|
| Mobile | 61,387 | 6,416 | 10.45% | 74.15% |
| Desktop | 33,356 | 14,639 | 43.89% | 25.25% |
| Tablet | 621 | 174 | 28.02% | 0.60% |
| Total | 95,364 | 21,229 | 22.26% | 100% |

Rows sum to more than the funnel total (94,612) because a user on several devices appears in each row (hypothesis, untested).

![Device table](screenshots/02_device_table.png)

### Channel (Sheet tab `Channel`; Session default channel group)

| Channel | Start users | View Item users | Reach rate |
|---|---|---|---|
| Direct | 65,264 | 9,445 | 14.47% |
| Organic Search | 21,148 | 9,570 | 45.25% |
| Paid Search | 4,475 | 441 | 9.85% |
| Referral | 1,117 | 439 | 39.30% |
| Unassigned | 1,223 | 356 | 29.11% |
| Cross-network | 807 | 240 | 29.74% |
| Organic Shopping | 503 | 430 | 85.49% |
| Organic Social | 340 | 168 | 49.41% |
| Organic Video | 32 | 21 | 65.63% |
| Email | 7 | 5 | 71.43% |

Organic Video (32 users) and Email (7 users) are too small to interpret.

### Direct by device (Sheet tab `Direct_x_Device`)

| Device | Start users | View Item users | Reach rate | Margin (± points) |
|---|---|---|---|---|
| Mobile | 47,188 | 1,406 | 2.98% | 0.15 |
| Desktop | 18,137 | 7,921 | 43.67% | 0.72 |
| Tablet | 67 | 27 | 40.30% | 11.75 (unusable) |
| Total | 65,392 | 9,354 | 14.30% | 0.27 |

- **Main finding:** Direct mobile lost 45,782 users, 70.0% of all Direct users. Direct desktop behaves like all desktop, so the anomaly is Direct on mobile. It is about 62% of the 74,135 users lost in the Device table (the two tables use different bases and overlap, so treat that share as approximate).
- **Next page for Direct mobile users:** 96.62% had no next page.

| Next page | Users | Share of 47,188 |
|---|---|---|
| (no next action) | 45,594 | 96.62% |
| /shop/collections/1998-retro-collection | 389 | 0.82% |
| /shop/lifestyle/drinkware | 102 | 0.22% |
| /shop/apparel/mens | 91 | 0.19% |
| /shop/new | 79 | 0.17% |

"(no next action)" cannot separate users who stayed from users who left.

![Direct segment by device](screenshots/03_direct_segment_table.png)

### Direct mobile revenue scenarios (Sheet tab `Direct_Mobile_Impact`)

Extra purchasers = extra View Item users x 7.94% (site-wide View Item to purchase rate).

| Scenario | Extra View Item users | Extra purchasers | Extra revenue | % of window revenue ($324,868.21) |
|---|---|---|---|---|
| Floor (match Direct's 14.30%), AOV $201.51 | 5,344 | 424 | $85,480 | 26.31% |
| Floor, AOV $252.16 | 5,344 | 424 | $106,966 | 32.93% |
| Floor, Direct's own AOV $154.86 | 5,344 | 424 | about $65,700 | about 20.2% |
| Ceiling (match Direct desktop's 43.67%), AOV $201.51 | 19,202 | 1,524 | $307,147 | 94.55% |
| Ceiling, AOV $252.16 | 19,202 | 1,524 | $384,349 | 118.31% |

The ceiling at high AOV exceeds total window revenue and is not believable. The floor and ceiling are possibilities, never forecasts. Cross-check: 424 extra purchasers is +25% on 1,676.

### Paid traffic funnel (Sheet tab `Paid`)

| Step | Users | Step conversion | Site step conversion | Gap (points) | Margin (± points) | Gap bigger than margin? |
|---|---|---|---|---|---|---|
| Session start | 5,381 | | | | | |
| View Item | 725 | 13.47% | 22.32% | -8.85 | 0.91 | Yes |
| Add to cart | 167 | 23.03% | 29.98% | -6.95 | 3.06 | Yes |
| Begin checkout | 85 | 50.90% | 53.67% | -2.77 | 7.58 | No |
| Purchase | 38 | 44.71% | 49.34% | -4.63 | 10.57 | No |

Paid users are weaker than the site at the first two steps (real gaps). For the last two steps the sample is too small to tell.

![Paid funnel](screenshots/04_paid_funnel.png)

---

## 6. Landing pages, retention and attribution

### 6.1 Direct mobile landing pages (Sheet tab `Part5_Landing`; Explore, free form)

Filters: Session default channel group exactly matches Direct, and Device category exactly matches mobile. Total: 47,714 sessions.

| Landing page | Sessions | Engagement rate | Session key event rate | Share of Direct mobile sessions |
|---|---|---|---|---|
| / | 44,546 | 3.59% | 1.65% | 93.36% |
| /shop/new | 523 | 66.16% | 25.62% | 1.10% |
| /account | 121 | 56.20% | 9.92% | 0.25% |
| /checkout | 107 | 36.45% | 18.69% | 0.22% |
| /shop/apparel | 104 | 32.69% | 19.23% | 0.22% |
| (not set), not a page | 1,752 | 0.63% | 0.29% | 3.67% |
| All other pages | 561 | | | 1.18% |

- **I observe** that 93.4% of Direct mobile sessions (44,546 of 47,714) landed on `/`, and 3.59% of those sessions were engaged (about 1,599).
- The top 5 pages combined (45,401 sessions) have 4.60% engagement, calculated from the rows. Including `(not set)` in place of `/shop/apparel` gives about 4.4%. Both are far below Direct's 30.19%.
- Pages other than `/` are small samples: `/account`, `/checkout` and `/shop/apparel` have about 12 to 20 sessions with a key event, under the 24 threshold.
- GA4's Total row showed 6.71% engagement and 3.66% key event rate. These do not reconcile with the rows: the 10 landing pages GA4 listed (47,389 of the 47,714 sessions) give about 4.7% and 2.1%, and the other 325 sessions cannot lift engagement above about 5.4%. The Total row rates are not used.

![Direct mobile landing pages](screenshots/08_direct_mobile_landing_table.png)

### 6.2 Weekly cohorts (Sheet tab `Part5_Cohort`; Explore, cohort exploration)

Settings: first touch, any event, weekly, standard calculation. Counts are users.

| Cohort | Week 0 | Week 1 | Week 2 | Week 3 |
|---|---|---|---|---|
| All users | 85,410 | 2,314 | 1,407 | 1,248 |
| Sep 13 - 19 | 21,966 | 434 | 380 | 178 |
| Sep 20 - 26 | 22,070 | 962 | 265 | 324 |
| Sep 27 - Oct 3 | 23,728 | 539 | 510 | 569 |
| Oct 4 - 10 | 17,920 | 379 | 252 | 177 |

Retention % = users active in the week / Week 0 users of the same row.

| Cohort | Week 1 | Week 2 | Week 3 |
|---|---|---|---|
| All users | 2.71% | 1.65% | 1.46% |
| Sep 13 - 19 | 1.98% | 1.73% | 0.81% |
| Sep 20 - 26 | 4.36% | 1.20% | 1.47% |
| Sep 27 - Oct 3 | 2.27% | 2.15% | 2.40% |
| Oct 4 - 10 | 2.11% | 1.41% | 0.99% |

- **I observe** that 1.98% of users first seen Sep 13 to 19 (434 of 21,966) were active again in Week 1; across the four cohorts Week 1 ranged from 1.98% to 4.36%.
- The margin on 1.98% is about ±0.18 points (assuming independent users). The 2.11% cohort is inside it, the 2.27% cohort is just outside it, and the 4.36% cohort is well outside it.
- Retention does not decline every week for every cohort, so one cohort's pattern is not a rule.

![Cohort exploration](screenshots/09_cohort_table.png)

### 6.3 Attribution (Sheet tab `Part5_Attribution`; Advertising > Attribution > Attribution models)

Key event: `purchase` only. Primary channel group (currently the unchanged default channel group).

| Channel | Last click (Paid and organic) | Data-driven | Difference |
|---|---|---|---|
| Direct | 1,186 | 1,186.00 | 0.00 |
| Organic Search | 502 | 492.32 | -9.68 |
| Referral | 91 | 96.38 | +5.38 |
| Paid Search | 36 | 38.21 | +2.21 |
| Organic Social | 25 | 28.19 | +3.19 |
| Organic Shopping | 20 | 19.92 | -0.08 |
| Organic Video | 5 | 4.98 | -0.02 |
| Unassigned | 3 | 2.00 | -1.00 |
| Cross-network | 2 | 2.01 | +0.01 |
| **Total** | **1,870** | **1,870.01** | |

- **I observe** that no channel's credit changed by more than 9.68 purchases (Organic Search, 502 to 492.32), out of 1,870 (0.52%).
- Direct holds 63.4% of purchases under both models (1,186 of 1,870). Why its credit is identical is untested; one possibility is that these purchases came from Direct-only paths.
- Percent changes on small counts mislead: Unassigned shows -33.33%, which is 1 purchase. Use differences in counts.

![Attribution models](screenshots/10_attribution_model_purchase.png)

---

## 7. Tracking setup evidence (own test property)

I built a GA4 property with a web data stream and a Google Sites test site, and tagged links with UTM parameters. All visits were made by me, so volumes are small (20 sessions).

Source: Sheet tab `UTM_Builder`.

| Source | Medium | Campaign | Expected channel | Visited? | Channel GA4 assigned |
|---|---|---|---|---|---|
| facebook | paid_social | winter_sale | Paid Social | Yes | Paid Social |
| facebook | social | winter_sale | Organic Social | Yes | Organic Social |
| newsletter | email | winter_sale | Email | Yes | Email |
| newsletter | newsletter | winter_sale | Unassigned (deliberate trap) | Yes | Unassigned |
| google | cpc | winter_sale | Paid Search | No | not tested |
| instagram | social | winter_sale | Organic Social | No | not tested |

- 4 of 4 tested links landed in the expected channel (Traffic acquisition, Session default channel group). Two links were not visited.
- **Verification:** in the browser's Network tab (Chrome incognito, filter `collect`), a `page_view` request for the `facebook / social` link returned status 204 (success), and its `dl` parameter held `utm_source=facebook`, `utm_medium=social` and `utm_campaign=winter_sale` (screenshots 06 and 06b). An earlier check of the `facebook / paid_social` link inspected a `scroll` event rather than a page view.
- **Privacy browsers:** in Brave, the `collect` request was blocked with Shields on and sent with Shields off. Whether this affects the Direct mobile finding is untested.
- **Key event:** `scroll` was marked as a key event during testing and then switched off, because key events should map to business goals. The 3 key events recorded on `facebook / paid_social` are most likely scroll (untested).
- **Realtime limits:** Realtime does not show first user source for new users. Attribution is checked in Acquisition reports after 24 to 48 hours.

![Realtime, test property](screenshots/05_realtime_test_property.png)
![Network collect request](screenshots/06_network_collect_request.png)
![Network collect request, status 204](screenshots/06b_network_collect_headers_statuscode.png)
![UTM builder](screenshots/07_utm_builder_sheet.png)

---

## 8. Limitations

1. **Demo account, view-only.** No export; tables were rebuilt by hand. A later re-pull of the Device breakdown did not match the Sheet values, and the cause was not investigated.
2. **Reports vs Explore:** the same window gives different totals (130,136 vs 129,986 sessions; Direct 80,732 vs 80,287; revenue $325,190.93 vs $324,868.21, a 0.10% gap). Cause unexplained. Part 1 uses Explore; the revenue scenarios use the Reports revenue.
3. **Direct transactions:** 1,177 in Explore vs 1,186 in Attribution. Unexplained.
4. **Overlapping rows:** Device rows sum to 95,364 and Channel rows to 94,916, against 94,612 in the funnel. Multi-device and multi-channel users are a likely cause (untested).
5. **Segments:** Direct users are 65,392 in the segment and 65,264 in the Channel table; the Paid traffic segment has 5,381 users against 4,475 for Paid Search. The segments are event-scoped; the differences are unexplained.
6. **Earlier funnel build:** an earlier build showed different values for steps 3 to 5 (4.48%, 2.19%, 1.2%). Unexplained.
7. **Unexplained rows:** `(not set)` is 7,055 sessions as a source / medium and 1,752 Direct mobile sessions as a landing page. Cohort week 0 rows add to 85,684 against 85,410 for All users.
8. **Direct is a catch-all** (unattributable visits); it can include non-human traffic. This is untested.
9. **Small samples:** `google / cpc` has 32 transactions (8 above the 24 rule of thumb, which is borrowed, not derived for this data).
10. **Borrowed assumptions in revenue scenarios:** the 7.94% rate is site-wide, not Direct mobile's. The AOV range ($201.51 to $252.16) comes from Organic and cpc; Direct's own AOV is $154.86, which lowers the floor scenario to about $65.7K.
11. **Cohort:** "any event" counts all activity, including non-human, and activity after Oct 10 appears to be included (untested).
12. **Test property:** self-generated traffic only; 2 of 6 tagged links were not visited.
13. **Funnel as a saved report:** documented by Google but unconfirmed in the demo.

---

## 9. Recommendations with stress tests

### R1. Check the Direct mobile landing page `/`

- **Action:** an analyst opens `/` on one iPhone and one Android within 7 days, typing the store address directly. Pass means the main content and product links load. Flag if 1 or more of the 2 devices fail. After any fix, re-pull Direct mobile reach to View Item over 28 days and compare with 2.98%.
- **Challenge:** two phones do not cover all models and browsers. If the low engagement comes from non-human traffic, a page fix will not change reach.
- **Number:** floor scenario of 5,344 more View Item users, about 424 purchasers (+25% on 1,676). A possibility, not a forecast.
- **Assumptions:** extra users convert at 7.94% (site-wide rate) because no Direct mobile rate exists; if they have lower intent, purchasers are overstated. AOV is borrowed ($201.51 to $252.16); Direct's own $154.86 lowers the revenue.

### R2. Raise `google / cpc` conversion

- **Action:** the paid media owner lists the top 5 landing pages for `google / cpc` within 14 days and compares each page's engagement rate with the cpc average of 35.60%.
- **Challenge:** the conversion gap may come from visitor intent rather than the page.
- **Number:** a target of 1.00% (midpoint of 0.54% and 1.46%) adds 27 transactions (5,876 x 0.46 points), or $5,447 to $6,816 per 28 days at AOV $201.51 to $252.16 (+68% to +84% of cpc revenue, $8,069.02). Cross-check: +27 on 1,870 transactions is +1.4%.
- **Assumptions:** AOV stays within $201.51 to $252.16; ad spend, margin and page-build cost are unknown.

---

## 10. How I verified this

**What AI did.** I used Claude (Anthropic's AI assistant) as a tutor and drafting aid. It explained GA4 methods, gave step-by-step instructions, reviewed my sheets and writing, and drafted this README from my Sheet data.

**What I did.** I pulled every number from GA4 myself, rebuilt it in Google Sheets with my own formulas, ran the tracking tests in section 7 on my own test property, and compared each README table with its source tab.

**How numbers were checked.** Each rate, share, margin and revenue scenario was recalculated in the Sheet and compared with what GA4 displayed. Where a total existed, I checked the rows against it (funnel steps against the chart labels, landing pages against GA4's Total row).

**Errors I caught.**
- A share showed 98.12% instead of 93.36%. It used only the top 5 pages as its base, not all 47,714 Direct mobile sessions.
- A check that rows never exceed the total could not fail, because the total was itself the sum of the rows. I replaced it with GA4's own count.
- GA4's Total row showed 6.71% engagement for Direct mobile, but the landing-page rows give about 4.7%. I stopped using that total.

**What stays unverified.** The causes of several mismatches (Reports vs Explore, overlapping rows, segment totals) and every hypothesis labelled untested, such as non-human traffic or a page that fails on mobile. Section 8 lists them instead of guessing.
