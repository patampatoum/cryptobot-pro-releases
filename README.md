# CryptoBot Pro

Desktop grid trading bot for BTC spot. The pair is BTC/USDC everywhere except Aster, which trades
BTC/USDT. The interface is Electron, the trading engine is a Go binary, and both run on your own
machine. There is no server of mine in the trading loop: the app talks to your exchange directly.
Shortly after start-up and then every 24 hours while it is open, it sends the email address of your
subscription, and nothing else, to a function on the website, which asks Stripe whether the
subscription is still active; the license expires when it is not. There is no account to create.
Your exchange API keys, and the wallet key used to sign on Hyperliquid and Aster, sit in clear text
in a config file on your disk, readable by anything running under your user account.

This repository holds the release binaries. The application is closed source.

- Website: https://gribbot-btc-usdc.netlify.app
- Setup guide: https://gribbot-btc-usdc.netlify.app/docs/setup-guide.html

![CryptoBot Pro dashboard](https://raw.githubusercontent.com/patampatoum/cryptobot-pro-releases/main/media/dashboard-light.png)

## How it trades

One pair, one strategy: BTC/USDC, and BTC/USDT on Aster. The bot places a limit buy below the
market. Once that buy fills, the next update places a sell above the buy price. When the sell fills,
the cycle closes and the spread minus fees is booked. No prediction, no signals, no leverage, no
shorts, no futures.

The bot never places a sell below the buy price plus the expected fees of both legs, so a cycle
closes only at a gain, and a losing position stays open instead of being sold at a loss. If BTC
leaves the bottom of your range, the bot keeps buying on the way down, the cycles go quiet, and you
hold spot BTC bought higher until the price comes back. The risk you are taking is that your money
stays locked up in BTC bought too high, for as long as it takes. It does not protect you from a
bear market. There is no liquidation, because there is no leverage.

## Exchanges

Hyperliquid, Bitvavo, Aster, Kraken, MEXC, KuCoin, and Binance outside the EU.

On Binance, Kraken, MEXC, KuCoin and Bitvavo, create the API key with trading allowed and
withdrawals disabled. The bot never needs withdrawal rights. Hyperliquid and Aster work differently:
since 3.0.6 you connect Hyperliquid with either an API wallet (created in the Hyperliquid app under
More, then API, valid for 180 days at most) or the private key of your wallet. An API wallet can
place and cancel orders but cannot withdraw to another address, while the private key of your
wallet cannot be limited to trading. Aster also signs with an API wallet key: allow spot trading
only and disable withdrawals where the option is offered. Hyperliquid has no IP whitelist, so a
stolen API wallet key can still place orders: on both exchanges, use a wallet that holds nothing
but your trading capital.
Your machine has to be running for the bot to trade.

## Install

The current version is 3.0.8, released on 1 December 2026 for Windows and Linux, and on
7 December 2026 for macOS.

Windows x64: download `CryptoBot-Pro-Setup-3.0.8.exe` and run it. The binaries are not code signed,
so SmartScreen shows a warning. Click "More info", then "Run anyway". Chocolatey users can run
`choco install cryptobot-pro`, which downloads the same installer and runs it silently, and upgrade
with `choco upgrade cryptobot-pro`. Installing or upgrading through Chocolatey closes CryptoBot Pro
if it is running and opens it when the installer finishes; if the app already updated itself to a
newer version, `choco upgrade` leaves it alone. The package source is in `packaging/chocolatey` of
this repository and the listing is at https://community.chocolatey.org/packages/cryptobot-pro.

Debian and Ubuntu: `sudo apt install ./cryptobot-pro_3.0.8_amd64.deb`

Other Linux: download `CryptoBot-Pro-3.0.8.AppImage`, then `chmod +x CryptoBot-Pro-3.0.8.AppImage`
and run it. On Ubuntu 22.04 and later, install FUSE 2 first: `sudo apt install libfuse2`, or
`sudo apt install libfuse2t64` on releases that ship it under that name, such as Ubuntu 24.04.
Without it the launch fails with an error about libfuse.so.2.

macOS on Apple Silicon: `CryptoBot-Pro-3.0.8-arm64.dmg`. macOS on Intel: `CryptoBot-Pro-3.0.8.dmg`.
The build is not notarized, so macOS blocks the first launch. Open System Settings, go to Privacy
and Security, allow the app there, then open it again. Homebrew users can install the same disk
image from the developer's tap:

```
brew install --cask patampatoum/tap/cryptobot-pro
xattr -dr com.apple.quarantine "/Applications/CryptoBot Pro.app"
```

Homebrew quarantines the download, and the quarantine flag stops the trading engine inside the
app, so run the `xattr` line after every install and every upgrade. Before you upgrade with
`brew update && brew upgrade --cask patampatoum/tap/cryptobot-pro`, pause and stop the scheduler
as described below. The cask source is at https://github.com/patampatoum/homebrew-tap.

Auto-update works on Windows and on the AppImage, the latter from 3.0.4 on. The .deb package and
the macOS builds do not update themselves, but the app checks this releases page once a day and
shows a banner with a link to the new version. The feed is
https://github.com/patampatoum/cryptobot-pro-releases/releases.atom

On Hyperliquid, 3.0.7 trades the wrong pair, XBTC/USDC instead of UBTC/USDC (XBTC is a token listed
on 25 November 2026). If you still run 3.0.7 with Hyperliquid, click Pause on the Plan page and keep
the scheduler paused or stopped until you install 3.0.8. While you are on 3.0.7, do not cancel a
Hyperliquid cycle. The 3.0.8 release notes list what to check on your Hyperliquid account.

From 3.0.8 on, Restart & Install stops the scheduler and waits up to 2 minutes for running tasks to
end. If a task is still running after that, the app installs nothing and asks you to retry.
The 3.0.7 updater leaves the scheduler running. To update from 3.0.7, first click Pause
on the Plan page, wait for running tasks to end and click Stop Scheduler. Then click Download and
Restart & Install in the update banner, or quit the app and run your installer. Once 3.0.8 is
open, click Start Scheduler, then Resume. Later updates need the same steps when you install them
yourself: the macOS dmg, Homebrew, the .deb, Chocolatey, winget, or the Windows installer run by
hand. On macOS and Linux, if the scheduler kept running during an update, restart it: Pause, wait,
Stop Scheduler, Start Scheduler, Resume. On Windows, if it did, run the installer again with the
same steps. The release notes give the details:
https://github.com/patampatoum/cryptobot-pro-releases/releases/tag/v3.0.8

## For package maintainers

The Windows installer is NSIS, one-click and per-machine, so it asks for elevation. Silent install
is `/S`. The installer application identifier, the one to put in a manifest, is
`com.cryptobotpro.tradingbot`. Note that the running app sets a different Windows AppUserModelID,
`com.cryptobot.pro`, so do not take the manifest identifier from an installed copy.

Windows is x86_64 only, there is no arm64 Windows build. Linux ships as a .deb for amd64 and an
AppImage for x86_64, with no arm64 and no 32-bit build. macOS ships as two .dmg files, one for Apple
Silicon and one for Intel, neither signed nor notarized.

SHA-256 for 3.0.8:

```
CryptoBot-Pro-Setup-3.0.8.exe    80c59c70d6e38340c674d13082339e0c81133ddf3be286f7edb0c2f2d4e79b16
cryptobot-pro_3.0.8_amd64.deb    e097b29ccee23b0dc8eeeebc7a536ef74a3c8ae0b3e81e0eebb6facec5dc23f2
CryptoBot-Pro-3.0.8.AppImage     3bb3dcde1dce16df4ade17613fab2708e599c80780aa4d9b3931fc582c3c6695
CryptoBot-Pro-3.0.8-arm64.dmg    e40eee3bc3899a60142f180e6b0d0fe806d83505c4470ce5f6be8b6c52c991a0
CryptoBot-Pro-3.0.8.dmg          284b2987506f63a50d3e645434d063b5cb4c9412e68555d3ff91ce7df02e370c
```

Packaging terms are in the "License and redistribution" section below.

## Features

Grid restructuring: regroup or split sells, or move a whole grid to another exchange. You get a
preview before anything is cancelled, and there is no way back once it runs.

A Telegram interface: one notification per closed cycle, read commands, and any mutation behind a
confirmation. It answers only while the scheduler is running.

Per-exchange sizing modes, an Excel tax export, automatic database backups, and a light and dark
theme.

An analytics dashboard, including Drop Cover: how far BTC can fall before a given exchange runs out
of free USDC.

Since 3.0.6, Hyperliquid can be connected with an API wallet, which can trade but cannot withdraw;
the private key of your wallet still works.

## Price

5.99 USD per month, 29.99 USD for 6 months, 49.99 USD for 12 months. Every plan has every feature.

The trial runs 90 days with everything included. No account is needed to download. Payment details
are taken when the trial starts, and the first charge is on day 91.

## Live results

My own money, net of real fees. The figures below were generated on 1 December 2026, and the last
cycle they include closed on 27 November 2026.

4,657 closed cycles since 19 December 2025, for +551.44 USDC net (620.95 gross, 69.51 paid in fees).
That is 0.1184 USDC net per cycle on average, on a capital base of 4,880 USDC: 11.30 % since the
start, 0.30 % over 30 days, 0.03 % over the last 7 days. This is eleven months of a single grid on
a single pair, and the last 30 days account for only 14.68 of the 551.44 USDC, under 3 % of the
total, so the recent figures are not a yearly rate.

All 4,657 closed cycles are winners, which is exactly what the rule above produces: no sell is
placed below its buy price plus the expected fees of both legs, and losing positions stay open.

The Hyperliquid part is verifiable on chain at 0xc2E2c523A41F66b09448AC432BEf01ab23cDF2Bd on
hypurrscan.io, and covers 2,154 of those cycles. The other 2,503 ran on Binance (942), Aster
(516), Kraken (498), Bitvavo (350) and MEXC (197); Hyperliquid is the only one where a published
address lets you check the cycles yourself. KuCoin is supported by the app, but I have no cycles of
my own there.

Live figures: https://gribbot-btc-usdc.netlify.app

## Bugs and questions

Open an issue here, or write to CryptoBro_Bot_Pro@proton.me

## License and redistribution

CryptoBot Pro is proprietary software. The terms are in LICENSE.txt in this repository and at
https://gribbot-btc-usdc.netlify.app/terms.html

Package maintainers and download sites: package repositories (such as winget, Chocolatey, the AUR,
Homebrew and AppImageHub) and software download sites may list CryptoBot Pro and either point at
the official files on this releases page or mirror those files unchanged. A recipe that downloads
an official file and unpacks it at install time, such as an AUR -bin PKGBUILD, is allowed. The
binaries must not be modified or bundled with other software. Write to CryptoBro_Bot_Pro@proton.me
if you want that permission in writing.

## Legal

CryptoBot Pro is a software tool. It is not an investment service and nothing here is financial
advice. A grid strategy can lose money, in particular during a long drawdown.

- Terms of sale and licence: https://gribbot-btc-usdc.netlify.app/terms.html
- Privacy: https://gribbot-btc-usdc.netlify.app/legal.html
