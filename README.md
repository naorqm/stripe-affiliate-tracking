# Affiliate Tracking Software for Stripe: Plan Prices, Renewal Commissions and Who Actually Funds the Payout

Four things decide whether a Stripe affiliate tool fits your business: which Stripe events it can attribute, whether renewals keep paying commission and for how long, what happens to a commission after a refund or dispute, and who puts up the money at payout time. Tapfiliate answers two of those in its documentation. A tracked sale needs the Stripe customer ID and the charge ID on your thank-you page, and connecting your Stripe account switches on automatic recurring commissions plus automatic handling of refunds and disputes. Published pricing runs **$89/month**, then **$179/month**, then a custom quote.

The rest of this piece works through the parts that decide the bill: what each Tapfiliate tier includes, how much development the Stripe wiring takes, where renewal commissions can run away from you, and how the payout models differ across the tools people shortlist.

> **Quick pick:** if you run a Stripe-only subscription business with fewer than 50 active affiliates and under 5,000 clicks a month, Tapfiliate's **$89/month Launch tier** covers tracking, recurring commissions, coupon tracking and the Stripe connection. Move to the **$179/month tier** when you pass 50 affiliates, need bonuses, deep links or five team seats. Anything above 100,000 clicks a month or a custom affiliate structure goes to the quote-on-request tier.
>
> 👉 [See Tapfiliate's current plans and prices](https://tapfiliate.com/pricing?ref=yjrkyjf)

## All Tapfiliate plans side by side

| Plan | What it includes | Limits | Price | Link |
| --- | --- | --- | --- | --- |
| Launch | Click, conversion and commission tracking, branded affiliate dashboard, 30+ integrations including Stripe, recurring commissions, coupon tracking, Zapier and Mailchimp automation, multi-language portal | 1 active program, 50 affiliates, 5,000 clicks/month, 500 conversions/month, 1 team member | $89/month | [Start with Launch](https://tapfiliate.com/pricing?ref=yjrkyjf) |
| Step-up tier ($179/month) | Everything in Launch plus bonuses for top performers, custom signup fields, deep links, affiliate groups, caps, XML product feeds, group commissions, sales goals, priority phone and email support, SEPA exports, in-platform messaging | Unlimited affiliates and programs, 100,000 clicks/month, 10,000 conversions/month, 5 team members | $179/month | [See what the $179 tier adds](https://tapfiliate.com/pricing?ref=yjrkyjf) |
| Custom | Quoted individually; configuration not published | Not published | On request | [Request a custom quote](https://tapfiliate.com/pricing?ref=yjrkyjf) |

Tapfiliate's help centre names the $89 tier Launch and describes the $179 tier as everything in Launch plus the items above; the pricing page also lists a third option priced on request. Overage is charged per thousand: on Launch, $1.50 per extra 1,000 clicks and $15 per extra 1,000 conversions; on the $179 tier those drop to $1 and $10. Annual billing terms and any discount for paying yearly aren't shown in the material I checked, so confirm at checkout before you compare it against a competitor's annual price.

## How the Stripe integration is actually wired

Tapfiliate tracks Stripe with a script, not with a one-click app install. You put the tracking snippet in the `<head>` of every page (their guide advises against loading it through Google Tag Manager because it sets an optional cookie), initialise it with your account ID and `integration: "stripe"`, then fire the conversion call on your thank-you page.

Which call depends on how customers start paying you:

- **Free trial first, purchase later.** After the trial starts, fire `tap('trial', 'STRIPE CUSTOMER ID')` on the thank-you page. A developer has to pull that customer ID from Stripe's API, so this path isn't copy-paste.
- **Immediate purchase.** Fire the conversion call with the Stripe customer ID, the charge ID (the value starting `ch_`) and the order amount, which is what percentage commissions are calculated from.

Once the script reports correctly, you connect your Stripe account inside Tapfiliate and the automation takes over: recurring and lifetime commissions, refunds, disputes, order currency, per-category commission rates, and new Stripe customers being added as affiliate prospects automatically. The documentation is blunt about one failure mode: only values starting `cus_` and `ch_` work. Anything else silently breaks attribution.

Two practical notes before you commit. Tapfiliate's guide ends by telling you to test a conversion before you invite affiliates, and its own support docs cover how to do that, but it doesn't spell out whether Stripe test mode and test cards are enough or whether you need a small real charge. Insert Affiliate states outright that test mode and test cards aren't supported and suggests creating a Stripe promo code to keep the test purchase free or nearly free. Ask Tapfiliate support which applies to your account; it changes your launch checklist.

The second note matters more if you use Stripe's hosted surfaces. The documented flow assumes a page you control where you can print the customer and charge IDs. If you sell through Payment Links, Pricing Tables or Buy Buttons, the guide I reviewed doesn't cover those, and it redirects merchants billing through Shopify or another cart to separate integration guides. Get written confirmation that your specific checkout type is supported before you build.

👉 [Read Tapfiliate's Stripe integration guide before you build](https://tapfiliate.com/docs/integrations/stripe?ref=yjrkyjf)

## Renewal commissions are where the cost lives

Connecting Stripe lets Tapfiliate handle recurring and lifetime commissions automatically: each renewal on a referred subscription can generate its own commission instead of stopping at the first payment. For a SaaS business that's the whole point of the tool, and it's also the line item that can quietly outgrow your revenue.

Tapfiliate's public documentation doesn't state whether you can cap recurring commissions by number of payments or by months. AffiliateBase does, with caps set by payment count or months, and that's a useful benchmark for the question you should ask any vendor: at a 25% recurring rate and 30-month average retention, you're paying roughly 7.5 months of revenue per customer to the affiliate. A cap turns that into a fixed acquisition cost.

Ask three things before signing up: whether a cap exists, whether commission is calculated on gross or net of tax and discounts, and whether the cap counts payments or months.

## Refunds, disputes and chargebacks

Tapfiliate handles refunds and disputes automatically once Stripe is connected, so a reversed payment should reverse or reduce the matching commission without you editing records by hand. AffiliateBase describes the same behaviour, with refunds and disputes voiding or reducing commissions; Partnero advertises automatic refund and chargeback handling; Insert Affiliate reflects refunds in what each affiliate is owed.

The detail none of these pages answer cleanly is timing. If a commission was already paid out last month and the customer charges back this month, does the system carry a negative balance forward, deduct it from the next payout, or leave it to you to chase? For a program paying monthly, that's the difference between a clean ledger and a spreadsheet. Get the answer in writing.

## Payout: who holds the money and who starts the transfer

Tapfiliate's $179 tier lists SEPA exports, which tells you at least one payout path is a file you export and pay through your own bank or payment provider. That's the most common model in this category and it keeps the vendor out of your cash flow.

The alternatives differ in ways worth understanding:

- **Stripe Connect transfers from your own balance.** AffiliateBase pays affiliates with Stripe transfers funded from your Stripe balance, each one started manually by you; AffiliateBase never holds funds. You need Stripe Connect set up and a restricted key added. Note that its Global Payouts support was retired in version 1.1.16 on 1 October 2026, so older descriptions of how it pays are out of date.
- **Stripe both ways.** Insert Affiliate tracks web sales through Stripe and pays affiliates through Stripe as well: manual payouts from the dashboard, or opt-in automatic payouts that run daily against a saved card and a minimum balance, paying only affiliates who have finished Stripe onboarding. Both you and the affiliate need verified Stripe accounts.
- **Batch files to PayPal or Wise.** FirstPromoter runs Mass PayPal payouts in one operation; PromoteKit supports PayPal Mass Payments and Wise Batch Payments.

Three questions sort these apart quickly: do you have to pre-fund anything, which party absorbs the transfer fee, and does the affiliate need to open a Stripe account before they can be paid. That last one is a real drop-off point for influencers and bloggers who invoice in another currency.

👉 [Check the current tier limits on Tapfiliate's pricing page](https://tapfiliate.com/pricing?ref=yjrkyjf)

## What $89 a month buys, and when the limits bite

$89/month is **$1,068 for a year**; the $179 tier is **$2,148**. Neither includes a free plan, and the pricing page advertises a free trial without stating its length, so confirm the trial window before you plan a launch around it.

The limits that actually trigger an upgrade aren't the click allowances. At $1.50 per extra 1,000 clicks, an extra 20,000 clicks costs $30, which is noise next to the subscription. The real ceilings are **50 affiliates** and **one team member** on Launch. A program recruiting 100 influencers crosses that line in the first month, and $90 in extra monthly spend is cheaper than a staging spreadsheet.

For comparison on entry pricing: AffiliateBase includes 5 referrals per month on a free plan and starts paid plans at $39/month; FirstPromoter offers a 14-day trial with no credit card; PromoteKit advertises a free plan without publishing its limits. Insert Affiliate and Partnero publish no prices on the pages I reviewed, which makes them hard to budget against without a sales call.

## How the alternatives differ

| Tool | Where it fits | Pricing published |
| --- | --- | --- |
| AffiliateBase | Stripe-native tracking with recurring commission caps, free tier of 5 referrals/month, paid from $39/month, payouts via Stripe Connect from your own balance | Yes |
| FirstPromoter | Stripe plus Chargebee, Paddle, Recurly and Braintree; retroactive commissions imported from past billing records; Mass PayPal payouts; collects W-9 and W-8BEN | No |
| Insert Affiliate | Mobile apps first, Stripe for web tracking and affiliate payouts; commission can be limited to selected products; no Stripe test mode | No |
| PromoteKit | Stripe Checkout, Subscriptions and Payment Links with coupon tracking; PayPal and Wise batch payouts; free plan | Free plan yes, limits no |
| Partnero | Stripe App integration, two-way coupon sync, tiered and product-level commissions, refund and chargeback handling | No |

If your billing runs on Paddle or Chargebee as well as Stripe, FirstPromoter is the only tool in this group that covers those natively, and that alone can settle the decision.

## FAQ

**Can affiliate software track Stripe subscription renewals?**
Only if it reads subscription invoices or renewal events, not just the first charge. Tapfiliate does this once your Stripe account is connected, and it supports lifetime commissions as an alternative model.

**Do I need a developer to set it up?**
For Tapfiliate, yes, at least briefly. The trial-first flow requires pulling the Stripe customer ID through the API, and the conversion call needs your charge ID and order amount on the thank-you page. Insert Affiliate takes a similar route, passing the referring affiliate when the checkout session is created.

**Can I test tracking in Stripe test mode?**
Tapfiliate's guide asks you to test a conversion before inviting affiliates but doesn't state whether test mode is sufficient. Insert Affiliate says explicitly that test mode and test cards don't work and recommends a promo code to make a real test purchase cheap. Confirm your own account's behaviour rather than assuming.

**Is the $89 plan enough for a first program?**
It is if you stay under 50 active affiliates and 500 conversions a month. Programs that recruit influencers in bulk, run multiple programs, or need bonuses and deep links hit the $179 tier quickly.

**What happens to commission after a refund?**
Tapfiliate handles refunds and disputes automatically. Ask how an already-paid commission is recovered, whether it's deducted from the next payout or carried as a negative balance.

## How to choose

Stripe-only subscription business, under 50 affiliates, wants recurring commissions and refund handling without building them: Tapfiliate Launch at $89/month is the straightforward pick, and the Stripe connection is what makes renewals pay.

More than 50 affiliates, multiple programs, or you need bonuses, deep links, product feeds and five team seats: the $179 tier, where the click and conversion overage rates also drop.

Billing on Paddle, Chargebee, Recurly or Braintree alongside Stripe: FirstPromoter, and accept that you'll need a quote.

Want a free tier and payouts funded straight from your Stripe balance: AffiliateBase, whose free plan covers 5 referrals a month.

Before you pay anyone, confirm two things in writing: that your checkout type (hosted Checkout, Payment Links, Pricing Tables, Buy Buttons) is covered by the integration, and whether recurring commissions have a cap by payment count or months. Those two answers change the three-year cost more than the monthly fee does.

👉 [Start with Tapfiliate's $89/month Launch plan](https://tapfiliate.com/pricing?ref=yjrkyjf)
