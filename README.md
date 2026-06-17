# Evoxt Weekly Backup Explained: Is It Really Free? How Does Offsite Storage Work, Does It Restore in One Click, and Which Plan Actually Includes It? (Plus Full Pricing Comparison)

You're looking at a VPS provider and you spot this in the feature list: *weekly automatic offsite backup, included free*. And your first reaction is probably: yeah right, what's the catch?

That's a fair reaction. In the hosting world, backup features are one of the most reliably monetized upsells. DigitalOcean charges extra. Vultr charges extra. Most providers either charge extra or give you something so limited it barely counts. So when Evoxt says their weekly backup is included at no charge on every single plan — even the $2.99 one — it's worth actually digging into what that means before you just take it at face value.

Let's do that.

---

## What Is Evoxt's Weekly Backup, Exactly?

The feature is called **Weekly Offsite Backup**, and the name is pretty literal. Every Saturday, Evoxt automatically backs up your entire virtual machine and uploads it to servers that are completely separate from Evoxt's own infrastructure. Not a snapshot sitting on the same physical host. Not a copy on the same datacenter rack. Actual offsite storage — stored somewhere entirely outside Evoxt's servers.

The official description from Evoxt's own documentation puts it plainly: backups are "100% offsite" and "not stored in any of Evoxt's servers or located in any of Evoxt's infrastructure."

What that means practically: if something goes catastrophically wrong at the datacenter level — a fire, a hardware failure that takes out the entire host node — your backup is sitting somewhere else, untouched.

👉 [Check out Evoxt's plans and deploy your server](https://bit.ly/Evoxt)

---

## How the Restore Process Works

This is where Evoxt actually earns some points. The restore is a one-click operation through the control panel. You don't need to open a ticket, wait for support to run a script, or SSH into anything. You find the backup in your dashboard and click restore.

The catch: speed. Because the backup files are stored 100% offsite, restoring takes some time — roughly 5 minutes for every 20 GB of disk space. So if you have a 20 GB VM, you're looking at around 5 minutes. If you have an 80 GB VM, plan for 20 minutes.

That's not fast by any definition, but it's honest. The tradeoff is real disaster protection at the cost of some recovery time. For most users running dev environments, personal projects, or low-to-medium-traffic sites, that tradeoff is completely fine.

---

## The Free Weekly Backup vs. Paid Backup Plans

Here's where it gets nuanced. The free weekly backup gives you one backup copy, refreshed every Saturday. That means at any point, you have exactly one restore point — from the most recent Saturday.

If that's not enough for your use case, Evoxt offers paid backup plans with more flexibility:

- **Daily backups** with an extra manual backup option on demand
- **5 backup rotation copies** instead of just the one weekly copy

If you're running a production e-commerce site, a database server, or anything where losing a week's worth of data would actually hurt, the paid backup upgrade is probably worth considering. But for a personal project, a staging server, a Discord bot, or anything low-stakes — the free weekly backup is genuinely useful and better than nothing that most budget VPS providers give you.

---

## Does the Backup Count Against Your Disk Space?

No. Evoxt explicitly addresses this in their FAQ: backups are isolated from your VM and don't count toward your disk allocation. So if you have a 20 GB plan, you get the full 20 GB for your actual data, and the backup lives somewhere else entirely, not eating into your storage quota.

---

## Which Plans Include the Weekly Backup?

All of them. Every single Evoxt VM plan includes the weekly offsite backup at no additional charge. There's no tier where it's excluded. The $2.99/month VM-0.5 gets it. The $95.99/month VM-16 gets it. Same feature across the board.

👉 [Browse all Evoxt plans](https://bit.ly/Evoxt)

---

## Full Evoxt Plan Comparison (Standard Regions)

Standard regions include: US, UK, Canada, Germany, France, Netherlands, Poland, Switzerland, Japan (Tokyo), Malaysia, Indonesia, Australia, South Korea.

| Plan | CPU | RAM | Storage | Monthly Transfer | Price | Weekly Backup | Get Started |
|------|-----|-----|---------|-----------------|-------|--------------|-------------|
| VM-0.5 | 1 core (up to 6.0 GHz) | 512 MB | 5 GB NVMe | 500 GB | $2.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-0.75 | 1 core (up to 6.0 GHz) | 1 GB | 10 GB NVMe | 750 GB | $4.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-1 | 1 core (up to 6.0 GHz) | 2 GB | 20 GB NVMe | 1,000 GB | $5.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-1.5 | 2 cores (up to 6.0 GHz) | 2 GB | 20 GB NVMe | 1,500 GB | $6.95/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-2 | 2 cores (up to 6.0 GHz) | 4 GB | 30 GB NVMe | 2,000 GB | $11.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-3 | 4 cores (up to 6.0 GHz) | 4 GB | 30 GB NVMe | 3,000 GB | $14.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-4 | 4 cores (up to 6.0 GHz) | 8 GB | 60 GB NVMe | 4,000 GB | $23.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-6 | 8 cores (up to 6.0 GHz) | 8 GB | 60 GB NVMe | 5,000 GB | $29.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-8 | 8 cores (up to 6.0 GHz) | 16 GB | 80 GB NVMe | 6,000 GB | $47.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-12 | 16 cores (up to 6.0 GHz) | 16 GB | 80 GB NVMe | 8,000 GB | $60.95/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-16 | 16 cores (up to 6.0 GHz) | 32 GB | 100 GB NVMe | 10 TB | $95.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |

All plans run on 1 Gbps network ports.

### Premium Asia-Pacific Regions (Hong Kong, Japan Osaka, Malaysia Premium)

Same pricing, same specs — but monthly transfer allocation is roughly half compared to standard regions. Worth it if you specifically need lower latency into East Asian or Southeast Asian audiences, especially with CN2 routing via the Hong Kong node.

| Plan | CPU | RAM | Storage | Monthly Transfer | Price | Weekly Backup | Get Started |
|------|-----|-----|---------|-----------------|-------|--------------|-------------|
| VM-0.5 | 1 core (up to 6.0 GHz) | 512 MB | 5 GB NVMe | 250 GB | $2.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-1 | 1 core (up to 6.0 GHz) | 2 GB | 20 GB NVMe | 500 GB | $5.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-2 | 2 cores (up to 6.0 GHz) | 4 GB | 30 GB NVMe | 1,000 GB | $11.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-4 | 4 cores (up to 6.0 GHz) | 8 GB | 60 GB NVMe | 2,000 GB | $23.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |
| VM-6 | 8 cores (up to 6.0 GHz) | 8 GB | 60 GB NVMe | 2,000 GB | $29.99/mo | ✅ Free |  [Purchase](https://bit.ly/Evoxt) |

---

## Why Does the Evoxt Weekly Backup Actually Matter?

Let's be real about something. Most people using a budget VPS don't have a formal backup strategy. They SSH in, deploy their stuff, and trust that nothing will go wrong. Which is fine until something does go wrong — a botched update, a corrupted filesystem, an accidental `rm -rf` in the wrong directory.

At that point, having a one-week-old backup of your entire VM is genuinely lifesaving. Not perfect — you lose up to seven days of changes — but infinitely better than starting from zero.

The offsite storage piece matters too. On-host snapshots (which some providers offer instead of real backups) are stored on the same infrastructure as your VM. If the host goes down, the snapshot goes with it. Evoxt's backups living in separate infrastructure is a meaningfully different level of protection.

For casual users and smaller projects, this is a "nice to have that you'll only appreciate when you actually need it" kind of feature. For anyone running something even mildly production-grade, it's the kind of thing that should be a baseline expectation — and Evoxt gives it to you at baseline pricing.

---

## What Else Comes Included (Not Just Backup)

Since we're on the topic of what Evoxt bundles without charging extra, the list is worth going through:

- **Weekly offsite backup** — free on all plans, runs every Saturday
- **IPv4 + IPv6** — both included, some providers still charge for IPv6
- **KVM hypervisor** — full virtualization, not container-based
- **VNC browser console** — access your server even if SSH is broken
- **Enterprise Layer 3 firewall** — manageable from the control panel without SSH access
- **VM cloning** — duplicate your server for testing environments
- **Rescue mode** — one-click boot recovery when things go sideways
- **API access** — automate your infrastructure management
- **1-click apps** — WordPress (LiteSpeed), Docker, GitLab, Nextcloud, Minecraft, cPanel, CyberPanel, and more
- **Windows Server support** — at the same price as Linux plans, no licensing surcharge
- **Sub-account management** — useful for agencies or teams

Payment options include credit/debit cards, PayPal, Bitcoin, Litecoin, Ethereum, and USDT (Tron). The privacy-friendly payment options are a genuine differentiator if that matters to you.

---

## Promo Codes: How to Cut the Price Further

A few discount codes have been circulating across multiple sources with verification dates in early 2026:

- **EVOXT595** — 40% recurring discount on VM-1 and above. The word "recurring" here is key: it applies every billing cycle, not just month one. At 40% off, the VM-1 drops from $5.99 to roughly $3.59/month.
- **AFF1129-hostspot** — also reported to offer 40% recurring discount on VM-1 and above.
- **BHW595** — another code mentioned alongside a $5.95/month special plan offer.

How to use: choose your plan → configure your server → proceed to checkout → enter the code in the "Promotional Code" field → hit Apply. One code per order.

👉 [Deploy your Evoxt VPS and apply a promo code at checkout](https://bit.ly/Evoxt)

---

## Who Should (and Shouldn't) Choose Evoxt

**Good fit:**

- Developers running side projects, bots, test environments, or staging servers
- Small to medium WordPress or PHP-based sites where single-core CPU speed matters
- Users who want a simple, no-surprises hosting bill
- Anyone who's been burned by hidden bandwidth fees or surprise "burst" charges at other providers
- Users targeting Asian markets, particularly Southeast Asia or East Asia

**Not ideal for:**

- Mission-critical production workloads where you need sub-hour support response times — ticket response can run 4–8 hours during busy periods, and community channels (Telegram, Discord) tend to move faster
- Teams that need dedicated servers outside Malaysia — dedicated hardware is currently only available in Malaysia, with expansion planned
- Enterprise workloads requiring 100% guaranteed SLA with contractual remedies

---

## The Bottom Line on Evoxt Weekly Backup

The Evoxt weekly backup is exactly what it says it is. It runs automatically every Saturday. It's stored 100% offsite, separate from Evoxt's own infrastructure. It restores in a few clicks from the control panel. It doesn't count toward your disk quota. And it doesn't cost anything extra.

Is it a silver bullet? No. One backup copy per week, with recovery times that scale with your disk size, means it's not a substitute for a proper backup strategy if you're running something serious. But Evoxt also offers paid backup upgrades with daily snapshots and multiple rotation copies if you need more coverage.

For what it is — a free, automated safety net that protects against the most common disaster scenarios — it's a genuinely good inclusion at a price point where most providers give you nothing.

Combined with the high-frequency CPU performance (up to 6.0 GHz, versus the 2.3–2.4 GHz you'll find at AWS or DigitalOcean), transparent pricing with no hidden fees, and 16 datacenter locations worldwide, Evoxt makes a solid case for anyone shopping for budget VPS that doesn't feel like a budget VPS.

👉 [Start with Evoxt from $2.99/month — weekly backup included](https://bit.ly/Evoxt)
