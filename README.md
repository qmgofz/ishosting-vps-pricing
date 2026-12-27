# ishosting price: Plans, Monthly vs Annual Rates, Hidden Costs and Renewal Terms Explained

The short answer is that **ishosting price depends heavily on billing term and, right now, even on which official price block you read**. The US VPS page advertises Lite from **$5.94/month with annual billing**, while its individual plan card shows **“From $11.18/1 month.”** Higher plans have the same kind of split.

That difference is large enough that you should verify the checkout total before paying, rather than assuming the lowest advertised figure is a monthly plan.

I may earn a commission if you buy through my links. That does not change your price, and it gives me a good reason to point out the catches—especially anything that could lead to an early cancellation and an unwelcome renewal or refund dispute.

**Want to buy now?** Open the official configurator through my link and compare the full-term total with the equivalent monthly rate before entering payment details:

[👉 Check current is*hosting plans and the price shown at checkout](https://ishosting.com/affiliate/ODM2NCM2)

## Current is*hosting VPS prices and configurations

The table below reproduces the configurations displayed on the official US VPS page. “1 month” in the last-but-one column is the billing label shown on each card, not a claim that every customer will be charged that exact amount after location, term, IP and other selections.

There are **six plan tiers**, but most also come in two hardware versions: Xeon with SSD storage, and AMD Ryzen 9 with NVMe storage.

| Plan and hardware | CPU / RAM / storage | Bandwidth | Displayed starting price | Order |
| --- | --- | --- | --- | --- |
| Lite, Xeon | 1 × 2.20 GHz / 1 GB / 20 GB SSD | 2 TB | $11.18 per 1 month | [ Buy Lite](https://ishosting.com/affiliate/ODM2NCM2) |
| Start, Xeon | 2 × 2.20 GHz / 2 GB / 30 GB SSD | 3 TB | $19.18 per 1 month | [ Buy Start](https://ishosting.com/affiliate/ODM2NCM2) |
| Start, Ryzen 9 | 2 vCPU / 2 GB / 30 GB NVMe | 3 TB | $19.20 per 1 month | [ Buy Start NVMe](https://ishosting.com/affiliate/ODM2NCM2) |
| Medium, Xeon | 3 × 2.20 GHz / 4 GB / 40 GB SSD | Unmetered | $39.98 per 1 month | [ Buy Medium](https://ishosting.com/affiliate/ODM2NCM2) |
| Medium, Ryzen 9 | 3 vCPU / 4 GB / 40 GB NVMe | Unmetered | $40.00 per 1 month | [ Buy Medium NVMe](https://ishosting.com/affiliate/ODM2NCM2) |
| Premium, Xeon | 4 × 2.20 GHz / 8 GB / 50 GB SSD | Unmetered | $63.98 per 1 month | [ Buy Premium](https://ishosting.com/affiliate/ODM2NCM2) |
| Premium, Ryzen 9 | 4 vCPU / 8 GB / 50 GB NVMe | Unmetered | $72.00 per 1 month | [ Buy Premium NVMe](https://ishosting.com/affiliate/ODM2NCM2) |
| Elite, Xeon | 6 × 2.20 GHz / 16 GB / 80 GB SSD | Unmetered | $95.98 per 1 month | [ Buy Elite](https://ishosting.com/affiliate/ODM2NCM2) |
| Elite, Ryzen 9 | 6 vCPU / 16 GB / 80 GB NVMe | Unmetered | $104.00 per 1 month | [ Buy Elite NVMe](https://ishosting.com/affiliate/ODM2NCM2) |
| Exclusive, Xeon | 8 × 2.20 GHz / 32 GB / 100 GB SSD | Unmetered | $143.98 per 1 month | [ Buy Exclusive](https://ishosting.com/affiliate/ODM2NCM2) |
| Exclusive, Ryzen 9 | 8 vCPU / 32 GB / 100 GB NVMe | Unmetered | $152.00 per 1 month | [ Buy Exclusive NVMe](https://ishosting.com/affiliate/ODM2NCM2) |

All of these include KVM virtualization, weekly backups and a 1 Gbps port. The IPv4 field on the cards says **“IPV4 optional,”** so do not automatically budget $0 for IPv4 until the order form confirms whether an address is included with your selection.

### The annual prices shown elsewhere on the same page

The US page’s introductory text and FAQ give a lower annual-billing picture:

- **Lite:** from **$5.94/month**, explicitly tied to annual billing. At that rate, twelve months cost **$71.28**.
- **Exclusive:** the introductory text gives **$71.99/month** on an annual term, equivalent to **$863.88 for twelve months**. The same page’s FAQ, however, also refers to **$89.99/month** for Exclusive. That conflict is another reason to trust the checkout breakdown over summary copy.
- The official material supplied here does **not** reliably state annual monthly-equivalent prices for Start, Medium, Premium or Elite. I am not going to fill those gaps by guessing.

A third-party review dated October 15 listed monthly prices of $6.99 for Lite, $11.99 for Start, $24.99 for Medium, $39.99 for Premium, $59.99 for Elite and $89.99 for Exclusive. Those figures are lower than the current official plan-card amounts and are not the prices I would use for a purchase decision today. They are useful mainly as an explanation for why other “ishosting price” articles may quote numbers you cannot reproduce.

**Practical rule:** use the plan cards above to compare configurations, then treat the order summary as authoritative. If checkout shows the lower annual rate only after selecting annual prepayment, compare that against paying for one month at a time. Also check the renewal amount, not just the discounted first invoice.

[👉 Open the official order page and verify your exact billing total](https://ishosting.com/affiliate/ODM2NCM2)

## Which plan is worth paying for?

The Ryzen/NVMe version usually costs only slightly more at the lower tiers. Start is **$19.20 versus $19.18** for Xeon/SSD, and Medium is **$40.00 versus $39.98**. For an extra $0.02 at checkout, NVMe storage is an easy choice if both options are available in your chosen location. The difference grows higher up: Premium is $72.00 against $63.98, a **$8.02 monthly difference**, so the Xeon option deserves more consideration there.

### Lite: for one small project, not a Windows server

Lite gives you 1 GB of RAM, 20 GB of storage and 2 TB of traffic. It suits a lightweight Linux site, a small bot, a VPN endpoint, or a development environment where you control memory usage.

The plan table lists Linux only. If you need Windows, start at Start rather than trying to economize on Lite. Lite is also the tier with the biggest gap between its advertised annual rate and its plan-card monthly rate, so it is especially important to decide whether you are comfortable prepaying.

### Start: the sensible entry point for Windows or two small sites

Start doubles RAM to 2 GB and increases storage to 30 GB. Traffic rises to 3 TB. It is the first tier in the table supporting Windows as well as Linux; Windows Server licensing adds **$20/month** according to the US FAQ.

That makes the real starting cost of a Windows VPS substantially higher than the base VPS price:

- Start Xeon card price: **$19.18/month**
- Windows license: **$20/month**
- Combined starting cost before other add-ons: **$39.18/month**

### Medium: where bandwidth stops being a concern

Medium provides 3 CPU cores, 4 GB RAM and 40 GB storage. Its important upgrade over Start is not merely extra memory: **bandwidth becomes unmetered**. If you run media-heavy sites, downloads, regular backups over the network or anything with unpredictable traffic, that matters more than saving $0.02–$0.20 by taking a smaller plan and risking overage or congestion.

For a CMS site with moderate traffic, Medium is the first tier I would consider a comfortable general-purpose choice rather than a constrained entry package.

### Premium and Elite: pay for headroom, not bragging rights

Premium offers 8 GB RAM and 50 GB storage. Elite doubles RAM to 16 GB and raises storage to 80 GB. Both have unmetered bandwidth.

Choose Premium for a busier application, several sites on one server, or a stack with a database and caching services. Choose Elite when your workload genuinely uses the extra memory or CPU. Buying Elite for a small WordPress site does not make the site eight times faster; it mostly gives you idle capacity.

The plan cards list macOS on Premium, Elite and Exclusive. One section of the official copy says macOS starts at Medium, while the FAQ and plan cards point to Premium and above. If macOS is your reason for buying, **select the OS in the configurator before paying** and make sure it is accepted without upgrading.

### Exclusive: for a large workload or many isolated services

Exclusive provides 8 vCPUs, 32 GB RAM and 100 GB of storage, with unmetered bandwidth. It is expensive on the one-month card price, but the annual figure quoted in the page introduction is dramatically lower.

That makes it a poor tier to buy blindly on a long prepayment simply because the monthly equivalent looks attractive. A workload needing 32 GB RAM is expensive to migrate if it turns out to be oversized. Start smaller only if your platform lets you resize cleanly and the price change is clear; is*hosting says upgrades and downgrades can be requested through support tickets, with resources changed without data loss. It does not promise that every downgrade is financially immediate or free of billing consequences, so ask before paying for a large term.

## Add-ons that change the real monthly price

The base plan is rarely the whole bill. These are the additional monthly charges listed on the US page:

| Add-on | Official listed price | What to know |
| --- | ---: | --- |
| Extra RAM | $3–$20/month | Listed size range is 2 GB to 40 GB |
| Extra SSD or NVMe storage | $2–$30/month | Listed range is 25 GB to 300 GB |
| Daily backup | $5/month | Optional alternative to the included weekly backup |
| Additional IP address | $4/month | Do not confuse this with the price of your first IPv4 address |
| DirectAdmin | $10/month | Paid control-panel option |
| ispmanager v6 Lite | $6/month | For 10 sites |
| ispmanager v6 Pro | $12/month | For 50 sites |
| ispmanager v6 Host | $20/month | Unlimited sites, for reselling |
| cPanel Admin Cloud | $29.99/month | 5 accounts |
| cPanel Pro Cloud | $42.99/month | 30 accounts |
| cPanel Plus Cloud | $54/month | 50 accounts |
| cPanel Premier Cloud | $60.99/month | 100+ accounts |
| VIP administration | $30/month | A control panel is required |
| Windows license | $20/month | Stated in the US FAQ for licensed Windows versions |

The control panel can cost more than the VPS. A Medium Ryzen server at the displayed **$40.00/month** plus cPanel Admin Cloud at **$29.99/month** comes to **$69.99/month**, before extra IPs or backups. A free panel such as HestiaCP, VestaCP, aaPanel or the free management options supported by the Linux package can make more financial sense if you do not specifically need cPanel.

The Linux VPS page lists **ispmanager, VestaCP, HestiaCP, DirectAdmin and aaPanel** as panel choices. Changing panels later may require a complete OS reinstall; the company says data can be saved and restored afterward, but that is still a maintenance job you would rather avoid. Pick the panel before deployment.

## Backups, migration and support: what is included without paying extra

Every VPS tier in the US table includes weekly backups. The Linux FAQ adds useful detail: free automatic backups apply to VPS drives **up to 100 GB**, which covers all the base configurations in the table. With the free service, the company says specialists retain **four to five copies** available on request. Paid daily backup keeps copies for the **last 30 days**.

A weekly backup is useful insurance, but it is not a substitute for your own off-server copy if losing up to a week of orders, user content or database changes would hurt. The $5/month daily-backup add-on narrows that recovery window and is relatively cheap compared with the cost of rebuilding a business site.

Project migration from an old provider is advertised as **free, fast and without interrupting availability**. You need to request it through technical support. This is worth using rather than attempting a complicated DNS and database cutover yourself, although you should still keep your own backup of the old server until the new one is verified.

Support is available around the clock through tickets and chat. The company also advertises monitoring and recovery, plus standard and VIP administration packages. Do not read that as unlimited free server management: VIP administration is explicitly listed at **$30/month** and requires a control panel.

## US locations, network and what you get for the money

US VPS pricing is stated to be identical across five cities:

- Chicago
- Los Angeles
- New York
- Tampa
- Dallas

Location choice is therefore about latency and routing, not finding a cheaper city. Los Angeles is a natural candidate for US West Coast users and traffic across the Pacific; New York or Chicago often make more sense for East Coast and Midwest audiences. Tampa and Dallas are highlighted by the company for southbound routing toward Latin America.

Each server gets a **1 Gbps port**. That is port capacity, not a guarantee that a remote user will download at 1 Gbps. Lite has 2 TB of bandwidth and Start has 3 TB; Medium and above are listed as unmetered.

The facilities are described as holding SOC 2, SOC 3, PCI-DSS and ISO 27001 certifications, with on-site generators, 24/7 monitoring and N+1 or N+2 power redundancy. Partners named on the US page include Digital Realty, Hivelocity, Equinix and Evocative.

The Basic SLA states **99.99% uptime**, which the company translates to less than 53 minutes of potential downtime per year. An SLA is a contractual service commitment, not a promise that your application will never fail; your own software, configuration and updates remain part of the uptime equation.

Servers use **KVM virtualization**, so resources and operating-system environments are isolated from neighboring VPS customers. Linux is available on every plan. Windows is listed from Start upward. Linux choices include Ubuntu, Debian, AlmaLinux, Rocky Linux, CentOS, Alpine Linux and MikroTik CHR; Windows Server versions listed run from 2012 R2 through 2022.

The company states deployment takes **5–15 minutes after payment**, with SSH or RDP credentials sent by email. That applies to deployment, not to how long a complex migration, DNS propagation or application configuration will take.

## Cancellation and refunds: the part that matters with annual billing

Do not assume there is a simple, no-questions-asked 30-day VPS money-back guarantee. The relevant official help-center policy supplied here is an **EU refund policy**, and the detailed excerpt emphasizes statutory withdrawal rights and specific cancellation calculations rather than promising blanket full refunds on every VPS order.

The important rule for discounted longer terms is clear:

If you buy a prepaid period longer than one month at a discount and then cancel early for reasons unrelated to the company failing to provide the service as agreed, **the discount is not applied to the time already used**. That used time is charged at the standard, non-promotional **one-month price for the same service and configuration**, using the price disclosed before purchase. Incomplete months are calculated proportionately.

In other words, an apparently cheap annual VPS can become much more expensive if you cancel after two or three months. This is exactly why an annual prepayment is only a bargain when you are reasonably sure you will keep the server.

Other official terms worth knowing:

- Refunds due under that early-cancellation section are to be issued within **14 calendar days** after the company receives the refund request or the effective cancellation date, whichever is later.
- Refunds generally go back to the **original payment method**. If that is not practicable, an alternative method or account balance may be approved.
- Identity, account-ownership, source-of-funds or compliance checks can be required before processing, where reasonably necessary.

Before choosing a long term, save a copy or screenshot of the checkout page showing the **full amount paid, standard monthly price, discount, term and renewal price**. Those are also the figures you would want available if you later dispute how an early cancellation was calculated.

[👉 Review the live price and prepaid-term options before ordering](https://ishosting.com/affiliate/ODM2NCM2)

## Who should buy is*hosting, and who should keep looking?

is*hosting makes sense if you want KVM isolation, a 1 Gbps port, weekly backups and broad location choice. The company advertises **40+ hosting locations**, infrastructure from 2005 and more than 50,000 customers. For US buyers, five cities under one pricing model make it easier to choose a location for network reasons rather than shopping around for city-specific discounts.

It is a particularly reasonable fit when:

- You want Lite or Start and can use Linux.
- You can avoid expensive panels and licenses, or have budgeted for them properly.
- Your traffic fits 2–3 TB on the entry tiers, or you are moving to Medium for unmetered bandwidth.
- You are willing to keep a discounted prepaid service for its full term.

Look elsewhere or ask support more questions before buying when:

- You need a confirmed, ultra-low monthly price with no annual commitment. The official monthly figures currently conflict with lower prices quoted in summaries and older reviews.
- You need several Windows licenses, cPanel and extra IPs, which can multiply the base cost.
- You are unsure how long you will keep the project and are considering a discounted annual term.
- You require macOS on Medium, since the official copy is inconsistent on that point.
- Your compliance requirements exclude US jurisdiction. US VPS servers physically fall under US jurisdiction; the company also offers EU and other non-US locations, but you must choose those deliberately rather than assuming a US server solves European data-residency requirements.

## My buying recommendation

For a first Linux server, **Lite on a one-month term is the cleanest test**, provided checkout actually offers a monthly price you are comfortable with. Do not let a low annual monthly-equivalent headline push you into a commitment before you have checked performance, support and location latency.

For a production site with growth potential, **Medium Ryzen/NVMe at the displayed $40.00 per one-month label** is the more balanced configuration: 4 GB RAM, NVMe storage and unmetered bandwidth, with only a $0.02 difference from the SSD card price. Use a free control panel if its features are enough for you.

For Windows, budget from roughly **$39.18/month before other extras** on the displayed Start Xeon card rate plus the stated $20 license. For cPanel users, calculate the panel and VPS as one bill rather than comparing bare VPS prices.

Above all, compare the **total amount charged today, total amount for the first full term, and renewal amount**. That is the real ishosting price—not the smallest number on the landing page.

[👉 Go to is*hosting through my link and check the final configurator price](https://ishosting.com/affiliate/ODM2NCM2)
