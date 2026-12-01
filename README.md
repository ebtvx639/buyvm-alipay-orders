# buyvm alipay: Does BuyVM Accept Alipay, Can You Get a Refund, and What Cancels an Order Before the Server Boots? (Full Plan Table and Signup Rules)

Yes, BuyVM accepts Alipay. It sits at checkout next to verified PayPal, credit and debit cards, and cryptocurrency. The terms of service also answer the question most Alipay buyers ask next: section **5,4,1** reads, in full, "Alipay payments are not eligible for refunds."

Card and PayPal payments get a three-day window to ask for money back. An Alipay payment gets none. That single line should shape how you buy: pick the right slice the first time, because there is no undo button and no partial refund if you change your mind on day two.

What follows is the plan table with the prices announced for new orders in October 2026, the full money path from Alipay to account credit, and the three things that get an Alipay order cancelled or an account frozen before the server ever boots.

> **Quick picks**
> - **Most people:** the 1 GB KVM slice at $5/month for new orders. Enough for a small site, a proxy, or a few containers.
> - **Tightest budget:** the 512 MB slice at $3/month.
> - **Need a guaranteed core:** start at 4 GB, $20/month. It's the first tier with a dedicated CPU core rather than a shared one.
>
> 👉 [See every slice and the current cart price](https://my.frantech.ca/aff.php?aff=7343)

## The plans, and what they cost after the October 2026 change

BuyVM sells two things that matter for a small deployment: KVM slices (the VPS itself) and storage plans. The rates below are what BuyVM announced for **new orders** in an October 2026 price notice. The same notice set lower revised rates for services that were already running, applied at each customer's next renewal.

| Plan | Specs | Price, new orders (USD/mo) | Billing | Order |
| --- | --- | --- | --- | --- |
| KVM Slice 512 | 512 MB RAM · shared core · 10 GB SSD | $3 | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 1024 | 1 GB RAM · shared core · 20 GB SSD | $5 | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 2048 | 2 GB RAM · shared core · 40 GB SSD | $10 | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 4096 | 4 GB RAM · 1 dedicated core · 80 GB SSD | $20 | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 8GB | 8 GB RAM · 2 dedicated cores · 160 GB SSD | $38 | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 12GB | 12 GB RAM · 3 dedicated cores · 240 GB SSD | $56 | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 16GB | 16 GB RAM · 4 dedicated cores · 320 GB SSD | $75 | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 20GB | 20 GB RAM · 5 dedicated cores · 400 GB SSD | $95 | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 24GB | 24 GB RAM · 6 dedicated cores · 480 GB SSD | $115 | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 28GB | 28 GB RAM · 7 dedicated cores · 560 GB SSD | $130 | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 32GB | 32 GB RAM · 8 dedicated cores · SSD | $145 | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |

Two things about that table are worth spelling out, because most reviews you'll find still show the old numbers.

Existing customers were moved to **$2.50, $4.50, $8.50 and $17** for the first four tiers, applied at renewal. New customers pay more than renewing ones. If you're comparing notes with someone who has held an account for years, their invoice will look cheaper than your cart, and that's expected. The prices you'll see quoted on review sites ($2, $3.50, $7, $15, and the 512 MB plan at $24 a year) are the pre-adjustment figures.

Storage plans, as listed by third-party trackers:

| Plan | RAM | Disk | Price (USD/mo) | Order |
| --- | --- | --- | --- | --- |
| Storage 1 | 1 GB | 250 GB | $7 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Storage 2 | 2 GB | 500 GB | $15 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Storage 3 | 4 GB | 1000 GB | $30 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Storage 4 | 2 GB | 2000 GB | $60 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Storage 5 | 12 GB | 3000 GB | $90 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Storage 6 | 16 GB | 4000 GB | $120 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |

The RAM-to-disk ratios in that second table don't move in a straight line, and I couldn't confirm the current storage lineup against an official page. Treat it as a rough map and check the cart before paying. If all you need is extra disk attached to a slice you already have, BuyVM's official Block Storage Slabs add-on is **$1.25 per month per 256 GB**, and a slab can be moved between services in the same facility without a reboot.

## How an Alipay payment works, start to finish

BuyVM's terms sort payment methods into two groups, and the split is the whole story.

| Method | Refund window | How to request |
| --- | --- | --- |
| Verified PayPal | 3 days from the initial payment | Ticket to the Billing Department |
| Credit / debit card | 3 days from the initial payment | Ticket to the Billing Department |
| Alipay | None | Not available |
| Cryptocurrency | None | Not available |

There's no self-service refund button anywhere. Even in the two cases where a refund exists, you have to open a billing ticket inside those three days, and billing staff work Monday to Friday, 7:00 AM to 4:00 PM GMT-7, Saturday 8:00 AM to noon, closed Sundays and US holidays. A Friday-night payment leaves you two working days to change your mind.

The Alipay route has a second half that almost nothing written about BuyVM covers properly. Money that doesn't come back to Alipay goes into **account credit**:

- The **Add Funds** function inside the client portal creates credit in amounts from $15.00 to $300.00 USD. Pay that invoice and the total lands in your credit balance.
- Credit **does not expire**, but it cannot be transferred from one client to another and cannot be withdrawn or cashed out.
- Cancel a service early and the unused portion of the billing cycle is deposited into account credit, not sent back to your Alipay account.
- Downgrade a plan mid-cycle and the difference also goes to credit.

So the money path runs one way. Alipay in, credit for anything that would otherwise be a refund, and credit only spendable at BuyVM. For a $5 monthly slice that's a small risk. For a yearly prepay on a bigger tier, it's the difference between "I'll try it" and "I'm committed."

👉 [Check the current plan prices before you commit](https://my.frantech.ca/aff.php?aff=7343)

## Three things that cancel an Alipay order

### 1. The account name doesn't match the Alipay account

BuyVM's terms require "current and accurate identification, contact information, and other details" at registration, and state that account details must match the information provided by the payment method. Alipay is a real-name payment system. If the BuyVM account is registered to one person and the Alipay wallet belongs to a relative, a friend, or a company, you have created a mismatch between two identity records that BuyVM explicitly checks against each other.

Changing account details later isn't a settings-page edit either: all modifications to account details require a ticket to the billing department.

Also on the registration form: a legitimate name and surname, a residential address, no P.O. boxes, no mail-forwarding addresses. A phone number is not required.

### 2. You ordered from a VPN, a proxy, or a server

The terms state that registration and order placement must take place from the client's residential ISP. Ordering over a VPN, a proxy, Tor, or a datacenter connection is exactly what that clause targets. Third-party reviewers who track signup requirements read the same rule the same way, and one of them notes it effectively rules out signing up through anything other than a home connection.

This is where payment method stops being a neutral choice. An Alipay payment carried a real name with it. If the connection the order came from doesn't look residential, there is no anonymity left to fall back on, and the order is easy to flag.

### 3. You file a chargeback or open a dispute

Section 5,5,1 is blunt. A chargeback or dispute against any payment results in immediate suspension of all services on the account until the dispute is removed, and the account is prohibited from placing further orders. At the billing department's discretion, every service on the account may be terminated without compensation.

Filing a dispute on an Alipay payment is not a workaround for the no-refund rule. It's a way to lose the account and the server together.

> A 2018 LowEndTalk thread is the clearest public example of how this plays out. A user reported paying about $5.25 by Alipay for a Las Vegas VPS and a block storage slab, then finding the next day that their IP was banned and both services cancelled. The ticket reply said the user had been reported for malware distribution and added: "You made payment with Alipay which we do not grant refunds." The user denied the report. It is one person's account of one incident eight years ago, not a pattern, but the sequence (Alipay payment, cancelled service, no refund, terms cited) is the one described above.

👉 [Start with the smallest slice if you want to test the signup process](https://my.frantech.ca/aff.php?aff=7343)

## Invoices, suspension, and what happens to your data

BuyVM runs a tight billing cycle, and it matters more when your payment method can't be reversed.

Invoices for recurring services are generated **10 days before** the due date. Service is suspended **4 days** after the due date and terminated **6 days** after. An unpaid order that never gets paid is removed from the system after **24 hours**.

Provisioning is instant during business hours and can take up to 24 hours outside them. Support runs 24 hours on weekdays, and weekend tickets are usually handled within about two hours, while billing questions wait for the billing department's business hours.

Cancellation has two modes. An **Immediate** cancellation is executed automatically at 1:00 AM GMT-7 the following day. An **End of Cycle** cancellation runs at 1:00 AM GMT-7 on the next due date. Once either has run, all related data and backups are destroyed, associated IP addresses go back into the pool, and the process cannot be reversed.

BuyVM also reserves the right in section 1,3 to cancel or suspend access at any time for any reason without notice. If it cancels a service in its entirety without cause, you get a pro-rata refund of the remaining portion. Abuse reports follow a different path: the service is taken offline and left suspended, a ticket is opened, and once you respond it comes back with 24 hours to fix the problem.

## What the monthly price does and doesn't cover

The headline number buys the slice, unmetered bandwidth, one IPv4 address, and access to the Stallion control panel. Three costs sit outside it.

**CPU is shared below 4 GB.** BuyVM's own product page lists the 512 MB, 1 GB and 2 GB slices at roughly 15%, 25% and 50% of a physical core on average. Only the 4 GB tier and above get a dedicated core. A 1 GB slice handles a proxy, a static site, a small database or a handful of containers without trouble. It will not handle sustained compilation, transcoding, or a busy application server, and no amount of tuning fixes that.

**DDoS protection is an add-on.** Protected IPs cost **$3.00 per month per IP address**. Nothing in the base plan filters attacks.

**Backups are an add-on.** Automatic backups are priced at 10% of the instance's base price, or $0.50 per month on the 512 MB and 1 GB slices. Snapshots are separate; third-party testing notes five free snapshots per VPS.

What's included is more generous than the price suggests: over 100 OS templates covering Linux, FreeBSD, OpenBSD and NetBSD, custom ISO support, full disk encryption, IPv6 assignment from the panel, floating and anycast IPs, a DirectAdmin license (restricted to BuyVM IP addresses), and a Stallion panel with an API compatible with SolusVM. Tor and I2P exit, relay and bridge nodes are explicitly allowed, which is rare at this price point.

## Who owns BuyVM now

Since **January 6, 2025**, BuyVM has been owned by Cloudzy AI. Both companies are owned and operated by the same CEO, Hanan Nozari, and the terms describe them as providing identical services in Cloud VPS hosting. Customers can buy from either site, and if resources are temporarily unavailable on one platform, they may be redirected to the other.

BuyVM has sold VPS since 2010 as part of Frantech Solutions, and that track record is the reason its name comes up in budget-hosting threads at all. A review site focused on KYC requirements notes that the 2025 ownership change matters "for anyone relying on its older reputation," and that BuyVM's site doesn't clearly state its jurisdiction or logging policy. Nothing about the acquisition changes the Alipay rules above. It does mean the brand you're buying from today is a division of a larger company, not the independent shop the older reviews describe.

## Who this fits, and who should pay another way

BuyVM with Alipay fits you if:

- You want the lowest monthly price per gigabyte of RAM among hosts with a long operating record. The same reviewer that flags the strict signup also recorded **99.98% measured uptime**.
- You're running a Tor or I2P relay, exit, or bridge, which BuyVM permits and many hosts don't.
- You want a US or Luxembourg location and don't mind putting a real name on the account.
- You're paying monthly, so the no-refund rule caps your exposure at one month.

It doesn't fit you if:

- **Anonymity is the point.** Name, residential address, residential-ISP ordering and payment-name matching together mean the account is tied to a real person. Paying in crypto doesn't change that.
- **You want a cooling-off period.** Three days exists for cards and PayPal only. Alipay is final.
- **You need DDoS protection included.** It's $3 per IP per month on top.
- **You want heavy CPU on a cheap plan.** Below 4 GB you're sharing a core.

## Before you pay

Match the plan to the job, not to the price ladder:

- **A proxy, a tunnel, a static page, a relay:** 512 MB at $3/month, or 1 GB at $5/month if you want room to breathe.
- **Docker with a few services and a small database:** 2 GB at $10/month.
- **Anything that pegs the CPU (build server, game server, transcoding, busy app):** 4 GB at $20/month, for the dedicated core.
- **Disk is the actual requirement:** a storage plan, or Block Storage Slabs at $1.25 per 256 GB attached to a slice you already have.

Then confirm three things before you click pay. The BuyVM account name and address match the Alipay account exactly. You're ordering from your home connection, not a VPN. And you've accepted that this payment cannot be refunded, only converted into account credit if the service is cancelled early.

👉 [Pick a slice and pay with Alipay](https://my.frantech.ca/aff.php?aff=7343)
