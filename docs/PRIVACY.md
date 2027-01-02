# Privacy

Last updated 2 January 2027.

The short version: your scans, raids and settings stay on your PC. There are no accounts, ads or tracking.

## What stays on your PC

Your scan results, score history, raid recordings, settings and undo records are kept in the RaidReady folder inside your Windows AppData folder. We never receive them.

## What it reads

Your hardware and Windows settings, the list of running apps, Windows' error log, Tarkov's settings file, and Tarkov's log files for the map, server, loading times and ping.

Tarkov's logs also contain your game account number. RaidReady doesn't keep it, show it or send it.

## What leaves your PC, and when

Network test: small pings to your router, Cloudflare and Google, and test lookups to Cloudflare, Google, Quad9 and your own DNS server. Only when you press the button. If you choose to switch DNS, that service looks up addresses for this PC from then on, under its own privacy policy.

While you play: two small pings a second to your router and Cloudflare, so the debrief can show connection lag. You can switch this off on the Raid Mode page.

Drivers: when you check for drivers, Windows itself contacts Windows Update.

Update check: when RaidReady opens, and every few hours after that, it asks GitHub for the newest version number. If you press update, it downloads the new version from GitHub.

Pro: when you activate a key and about once a day after that, RaidReady sends Polar the key, its activation number, a one-way code for this PC and a short label like "PC 3F9A". Your PC's name isn't sent.

Like any internet request, these show your IP address to the service that answers.

## If you buy Pro

You buy on Polar's website, in your browser. RaidReady never sees your card. Polar gives us your order details, such as your email address and country, so we can help with your purchase. Polar's own privacy policy covers what it does with your details.

## Your rights

You can ask to see, correct or delete the order details we hold. To get in touch, [open an issue](https://github.com/0xR4Y0/RaidReady/issues), without private details. In Ireland you can also complain to the Data Protection Commission, or to your own country's regulator.

## Removing everything

Undo your changes on the Windows page first, put your old DNS back on the Network page and your page file back on the Raid Mode page if you changed them, and turn off Start with Windows in Settings if you use it. Then close RaidReady and delete its program folder and the RaidReady folder in AppData.
