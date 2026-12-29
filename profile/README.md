For a small server that runs 24/7, RackNerd wins on raw cost by a wide margin: its 1 GB KVM yearly special is **$21.99/year** (about $1.83/month), while Hetzner's cheapest US cloud plan works out to roughly **$94/year**. Hetzner wins on everything you can't put a low price tag on: hourly billing you can walk away from, much faster single-core CPUs, 20 TB of traffic in Europe, and a location in Singapore.

Most "RackNerd vs Hetzner" posts compare RackNerd's promo price against Hetzner's monthly price and stop there. The parts that actually decide the purchase are the renewal terms, the refund rules, and one IPv6 quirk that trips people up after checkout. This article covers all three, with current plan tables.

> **Quick pick:** if you want a cheap always-on box (VPN, blog, bots, self-hosted apps) and the specs fit, take RackNerd's **1 GB KVM yearly special at $21.99/year**. It renews at the same price for life. If you might cancel within months, or need Singapore or native IPv6 outside Los Angeles, Hetzner's hourly billing is the safer choice. 👉 See the 1 GB yearly special on RackNerd

<img width="3188" height="1323" alt="image" src="https://github.com/user-attachments/assets/54ee89d6-7a00-4a7b-b0e9-d6abfc4034b1" />

## What each one actually costs

RackNerd's entire pricing advantage lives in its yearly specials. The same company's regular monthly plans are priced close to Hetzner, and buying them throws away most of the savings. Here is the current specials lineup, checked against RackNerd's specials page in late December 2026:

| Plan | Specs | Yearly price | Effective monthly | Renewal | Order |
| --- | --- | --- | --- | --- | --- |
| 1 GB KVM | 1 vCPU, 1 GB RAM, 20 GB SSD, 3 TB/mo | **$21.99/yr** | ~$1.83/mo | Same price, for life | [Order the 1 GB special](https://my.racknerd.com/cart.php?a=add&pid=952&aff=17013) |
| 512 MB KVM | 1 vCPU, 512 MB RAM, 30 GB SSD, 500 GB/mo | $26.99/yr | ~$2.25/mo | Same price | [Order the 512 MB plan](https://my.racknerd.com/cart.php?a=add&pid=1&aff=17013) |
| 2 GB KVM | 2 GB RAM KVM special | $35.99/yr | ~$3.00/mo | Same price | [Check the 2 GB special](https://my.racknerd.com/aff.php?aff=17013) |
| 4 GB KVM | 4 GB RAM KVM special | $59.99/yr | ~$5.00/mo | Same price | [Check the 4 GB special](https://my.racknerd.com/aff.php?aff=17013) |

Notice the odd one out: the 512 MB plan costs more per year than the 1 GB plan. There's no reason to buy it unless you specifically want the larger disk. Most people should start at 1 GB.

During Black Friday 2026, the same 1 GB plan sold for $15.98/year and a 4 GB promo went for $47.98/year. Those ended. RackNerd runs promos year-round, so if your timing is flexible, waiting for a sale event saves another 25–30%.

For comparison, RackNerd's regular monthly KVM plans (the ones you should generally skip):

| Plan | Specs | Monthly price |
| --- | --- | --- |
| 1 GB | 2 vCPU, 50 GB SSD, 1 TB/mo | $17.99 |
| 2 GB | 3 vCPU, 75 GB SSD, 2 TB/mo | $20.59 |
| 4 GB | 4 vCPU, 130 GB SSD, 3 TB/mo | $24.59 |
| 6 GB | 5 vCPU, 170 GB SSD, 4 TB/mo | $27.59 |
| 8 GB | 6 vCPU, 220 GB SSD, 5 TB/mo | $36.59 |
| 12 GB | 7 vCPU, 300 GB SSD, 6 TB/mo | $55.99 |

Hetzner's side of the math: entry shared-vCPU cloud plans start around €5.49–5.99/month (for example CX22/CX23 with 4 GB RAM, 2 vCPU, 40 GB SSD, 20 TB traffic in Europe). Two things inflate the US bill. Hetzner's US footprint is limited to Ashburn, Virginia and Hillsboro, Oregon, where plan prices run roughly 20% higher and the included traffic drops from 20 TB to as low as 1 TB. A 12-month total for the US entry CX23 comes to about $93.89 billed annually. Traffic overage in Europe is €1.19/TB.

So the honest 12-month comparison for a US always-on box: $21.99 (RackNerd 1 GB special) versus about $93.89 (Hetzner US entry), a gap of roughly $72. Hetzner only wins that budget if you spin up instances for a few hours and delete them the same day, because Hetzner bills hourly with a monthly cap and stops charging the moment you delete.

## The yearly lock-in: refunds and cancellation rules

This is the biggest non-price difference between the two.

RackNerd bills a full year upfront, has **no default refunds**, and its promo plans are explicitly non-refundable. Its terms require a five-day cancellation notice, and there is no included backup service — backups are your job. Buying a yearly special is a bet that the project will still exist next year. RackNerd's orders can also be held briefly for a fraud review, though setup is usually quick.

Hetzner charges hourly up to a monthly cap, and deleting the server stops the billing. That makes it the natural choice for experiments, short-term client work, or anything you're not sure you'll keep. One trap to know even there: shutting a Hetzner VM down from the console does not pause the bill. Charges accrue every hour until you actually delete the server.

If the lock-in is the part that makes you hesitate, start with the cheapest tier rather than a multi-year plan: 👉 Check RackNerd's current yearly specials and terms

## Renewals: the part most comparisons get wrong

RackNerd's specials page describes its promos as "lifetime recurring," meaning the renewal price stays at your original rate as long as you keep the service. This matters because the regular catalog rates are two to three times higher; if specials renewed at catalog rates, the deal would evaporate. When a review site asked RackNerd's billing team directly in November 2026 whether a Black Friday plan would renew at the discounted rate, they confirmed in writing that it would, with a reply in under three hours during the sale rush.

Hetzner, for its part, raised cloud prices twice in 2026 and limits new cloud servers for some customers. It is a pay-current-prices model, so your renewal follows whatever the list price is at that time. In a year when memory costs pushed hosting prices up across the industry, a plan with a fixed renewal price carries real extra value.

## Performance: different winners depending on how you measure

The headline benchmarks favor Hetzner's hardware. Median Geekbench 6 single-core scores tracked by VPSrate put Hetzner at 1369 against RackNerd's 422, and Hetzner also shows lower peak-hour latency (256.5 ms vs 341.1 ms) with 0% packet loss versus 1.14%. If your workload is single-thread sensitive, Hetzner's newer EPYC-based nodes are the faster machines.

Weighted for price, the picture flips. VPSBenchmarks' price-adjusted score gave RackNerd's Ryzen 2 vCPU / 4 GB plan a 47 versus 29 for Hetzner's CX23, an 18-point lead, largely because the CX line runs on older shared hardware generations. A 30-day test of RackNerd's 1 GB Black Friday plan recorded a median CPU steal of 0.00%, 100% uptime across checks, about 532 Mbps on iperf3, and strong 4K disk IOPS (roughly 85k read / 75k write under fio).

The practical read: RackNerd's cheap plans run on shared entry-level CPUs, so expect modest raw speed, but for light web apps, bots, and VPN duty the performance per dollar is excellent and the consistency reported so far is solid. Hetzner is worth its premium when compile times or request latency directly cost you something.

## Locations and the IPv6 catch

RackNerd runs around 20 datacenter locations, heavily weighted to the US (Los Angeles, San Jose, Seattle, Dallas, Chicago, New Jersey, Atlanta), plus Canada, Amsterdam, Strasbourg and Singapore. It accepts Alipay, which matters for buyers without international cards.

Here is the detail that catches people after checkout: **RackNerd only provisions free IPv6 addresses in Los Angeles and France** (up to 100, requested via a support ticket after ordering). Its East Coast and central US servers are strictly IPv4-only. If your service needs IPv6, either pick Los Angeles or go with Hetzner, which includes IPv6 by default.

Hetzner has fewer locations (Germany, Finland, two US regions, Singapore) but includes firewalls, snapshots, backups as a paid add-on, load balancers, and basic DDoS protection — none of which RackNerd offers. Some new Hetzner accounts are asked for ID verification before the first server, so factor in a possible KYC step.

## Which one for which job

| Your situation | Better pick | Why |
| --- | --- | --- |
| Small site, VPN, bots, kept for years | RackNerd yearly special | Fixed lowest cost, renewal never rises |
| Experiments you create and delete often | Hetzner | Hourly billing, delete stops the meter |
| Might cancel within 3–6 months | Hetzner | RackNerd's prepayment is non-refundable |
| Need IPv6 in the US | Hetzner, or RackNerd Los Angeles only | RackNerd is IPv4-only elsewhere |
| Users in Asia-Pacific | Hetzner Singapore | RackNerd's nearest node is Singapore, but with standard international routing |
| Need managed extras (backups, LB, DDoS) | Hetzner | RackNerd is self-managed with no included backups |
| 4 GB RAM class on a budget | RackNerd 4 GB special ($59.99/yr) | Hetzner's 4 GB class costs about twice that per year in the US |

## Before you click order

Three things worth confirming on the RackNerd order page:

1. The plan you're buying is a yearly special, billed 12 months upfront, and specs may differ from the regular catalog — compare vCPU, disk and transfer, not just price.
2. IPv6 availability in your chosen city, if you need it.
3. No refund after provisioning, so don't prepay a plan you're unsure about.

## The bottom choice rule

Keep it for a year or more and 1–4 GB fits the workload → RackNerd's yearly specials, starting with the 1 GB plan at $21.99. Uncertain lifespan, need hourly flexibility, or need Singapore and IPv6 by default → Hetzner. Many people end up using both: a cheap yearly RackNerd box for always-on services and an hourly cloud server for short-lived work. If that's where you land, 👉 [order the RackNerd 1 GB KVM yearly special](https://my.racknerd.com/cart.php?a=add&pid=952&aff=17013) and set up your Hetzner experiments separately.
