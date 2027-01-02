# CryptoBot Pro

Desktop grid trading bot for BTC spot. The pair is BTC/USDC everywhere except Aster, which trades
BTC/USDT. The interface is Electron, the trading engine is a Go binary, and both run on your own
machine. There is no server of mine in the trading loop: the app talks to your exchange directly,
and no CryptoBot Pro server receives your API keys or wallet keys. Since 3.0.9 the app also encrypts
them on your disk, as described under [Security](#security).

Once a day, and when you activate the license, the app sends the email address of your subscription,
and nothing else, to a function on the website, which asks Stripe whether the subscription is still
active; the license expires when it is not. There is no account to create.

This repository holds the release binaries. The application is closed source.

- Website: https://gribbot-btc-usdc.netlify.app
- Setup guide: https://gribbot-btc-usdc.netlify.app/docs/setup-guide.html
- Security: https://gribbot-btc-usdc.netlify.app/security.html

![CryptoBot Pro dashboard](https://raw.githubusercontent.com/patampatoum/cryptobot-pro-releases/main/media/dashboard-light.png)

## Security

The bot runs on your computer and uses your keys there, to sign its requests to your exchange. Since
3.0.9, `bot.conf`, the app's config file, holds them encrypted: the API key and secret key of every
exchange, with the KuCoin passphrase, the Hyperliquid private key and the Aster signer key, and the
Telegram bot token.

| System | Encryption |
| --- | --- |
| Windows | DPAPI, the data protection built into Windows, tied to your Windows account |
| macOS | AES-256-GCM, with a 256-bit key stored in your Keychain (item "cryptobot-pro") |
| Linux | AES-256-GCM, with a 256-bit key stored outside the data folder, in `~/.local/state/cryptobot-pro/secret.key`, which only your account can read |

At its first start, 3.0.9 encrypts by itself the keys you had already saved. A key you type in the
app is encrypted before the file is written, and the Configuration page never shows a saved key again.
Someone who gets a copy of `bot.conf`, from a backup or a cloud drive for example, cannot read the
keys in it. Two leftovers stay readable: a key in a line that starts with #, and the logs of 3.0.8
or older, where an error about a badly formed line of `bot.conf` could copy keys. The release notes
say what to delete. Public wallet addresses, the other settings, the logs and the local database,
which holds your trading history and the email address of your license, are not encrypted. The app
stores no payment data.

The app contacts only your exchanges, GitHub for updates, the license function described above, and
Telegram if you set a bot token. There is no telemetry. The bot has no withdrawal function and never
needs withdrawal rights, so create its keys with withdrawals disabled (see [Exchanges](#exchanges)).

Encryption does not protect an infected computer: a program that already runs under your account can
ask the system for the keys, as the bot does. On Windows, the encryption relies on your Windows
password: if the whole disk is stolen and that password is weak or empty, the keys may be recovered.
On Linux the key file is on the same disk as `bot.conf`, so a stolen disk that is not encrypted, a
full disk image or a backup of your whole home folder gives both. The app is closed source, has had
no third-party audit, and its installers are not code signed.

To check a file you downloaded, compare its SHA-256 with [the list below](#sha-256), which repeats
the one GitHub shows on the release page. The command is `Get-FileHash <file>` in PowerShell,
`shasum -a 256 <file>` on macOS and `sha256sum <file>` on Linux.

More detail: https://gribbot-btc-usdc.netlify.app/security.html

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

Hyperliquid, Bitvavo, Aster, Kraken, MEXC, Binance (outside the EU) and KuCoin. KuCoin is not for EU
citizens, wherever they live, for anyone in the EU, or for companies set up under the law of an EU
country: since 18 December 2026, EU sanctions ban dealings with it.

On Binance, Kraken, MEXC, KuCoin and Bitvavo, create the API key with trading allowed and
withdrawals disabled, and add an IP whitelist where the exchange offers one, except on KuCoin, where
it can lock you out. Hyperliquid and Aster work differently: since 3.0.6 you connect Hyperliquid
with either an API wallet (created in the Hyperliquid app under More, then API, valid for 180 days
at most) or the private key of your wallet. An API wallet can place and cancel orders but cannot
withdraw to another address, while the private key of your wallet cannot be limited to trading.
Aster also signs with an API wallet key: allow spot trading only and disable withdrawals where the
option is offered. Hyperliquid has no IP whitelist, so a stolen API wallet key can still place
orders: on both exchanges, use a wallet that holds nothing but your trading capital.

Your machine has to be running for the bot to trade.

## Install

The current version is 3.0.9, released on 28 December 2026 for Windows, Linux and macOS.

Windows x64: download `CryptoBot-Pro-Setup-3.0.9.exe` and run it. The binaries are not code signed,
so SmartScreen shows a warning. Click "More info", then "Run anyway".

On Windows 11 and on Windows 10 from version 1809, you can also install CryptoBot Pro from a
terminal with winget, Microsoft's package manager:

```
winget install CryptoBotPro.CryptoBotPro
```

The command downloads the same installer, checks its SHA-256 against the one in the package manifest
and runs it silently. Windows asks for administrator rights. To upgrade, first pause and stop the
scheduler as described under [Update](#update), then run `winget upgrade CryptoBotPro.CryptoBotPro`.
The installer closes the app if it is running, but leaves the scheduler running. Neither command
opens the app when the installer finishes, so start it from the Start menu or the desktop shortcut.
A new version appears in winget only after it is submitted and reviewed there, so the package can be
behind this page for a while; the update banner in the app does not wait for it. The manifest is in
the winget community repository at
https://github.com/microsoft/winget-pkgs/tree/master/manifests/c/CryptoBotPro/CryptoBotPro.

Chocolatey users can run `choco install cryptobot-pro`, which downloads the same installer and runs
it silently, and upgrade with `choco upgrade cryptobot-pro`. Installing or upgrading through
Chocolatey closes CryptoBot Pro if it is running and opens it when the installer finishes; if the
app already updated itself to a newer version, `choco upgrade` leaves it alone. Chocolatey reviews
each version before it publishes it, so the package can be behind this page for a while. The package
source is in `packaging/chocolatey` of this repository and the listing is at
https://community.chocolatey.org/packages/cryptobot-pro.

Debian and Ubuntu: `sudo apt install ./cryptobot-pro_3.0.9_amd64.deb`

Other Linux: download `CryptoBot-Pro-3.0.9.AppImage`, then `chmod +x CryptoBot-Pro-3.0.9.AppImage`
and run it. On Ubuntu 22.04 and later, install FUSE 2 first: `sudo apt install libfuse2`, or
`sudo apt install libfuse2t64` on releases that ship it under that name, such as Ubuntu 24.04.
Without it the launch fails with an error about libfuse.so.2.

macOS on Apple Silicon: `CryptoBot-Pro-3.0.9-arm64.dmg`. macOS on Intel: `CryptoBot-Pro-3.0.9.dmg`.
The build is not notarized, so macOS blocks the first launch. Open System Settings, go to Privacy
and Security, allow the app there, then open it again. Homebrew users can install the same disk
image from the developer's tap:

```
brew install --cask patampatoum/tap/cryptobot-pro
xattr -dr com.apple.quarantine "/Applications/CryptoBot Pro.app"
```

Homebrew quarantines the download, and the quarantine flag stops the trading engine inside the
app, so run the `xattr` line after every install and every upgrade. To upgrade, use
`brew update && brew upgrade --cask patampatoum/tap/cryptobot-pro` with the steps under
[Update](#update). The cask source is at https://github.com/patampatoum/homebrew-tap.

## Update

Auto-update works on Windows and on the AppImage, the latter from 3.0.4 on. The .deb package and
the macOS builds do not update themselves, but the app checks this releases page once a day and
shows a banner with a link to the new version. The feed is
https://github.com/patampatoum/cryptobot-pro-releases/releases.atom

Before you update to 3.0.9:

- If you connected Hyperliquid with the private key of your wallet, keep a copy of that key somewhere
  safe. Once `bot.conf` is encrypted, only your account on this computer can read it, and a backup of
  the file no longer saves the key.
- On a new computer, a new user account or a reinstalled system, your history and settings follow with
  the data folder, but you have to type the keys again on the Configuration page. The same goes for a
  return to 3.0.8, which cannot read encrypted keys.
- Copies of `bot.conf` made before 3.0.9 still hold your keys in plain text. Delete them from your
  backups and cloud drives, and keep the one in the app's data folder, which is the one in use.

From 3.0.8, on Windows and the AppImage, Restart & Install in the update banner does everything: it
stops the scheduler, waits up to 2 minutes for running tasks to end, installs the update, and the
scheduler starts again when the app reopens. If a task is still running after those 2 minutes,
nothing is installed and the scheduler stays stopped: click Restart & Install again, or Start
Scheduler on the Plan page.

By hand (macOS dmg, .deb, Windows installer, winget, Homebrew or Chocolatey): on the Plan page,
click Pause, wait for running tasks to end (3 hours at most) and click Stop Scheduler. Quit the app,
install the update, open the app again, then click Start Scheduler and Resume. If the scheduler kept
running during the update, go through the same steps again, with the Windows installer if you used
winget or Chocolatey: they skip a version that is already installed. On macOS and Linux you can skip
the reinstall.

`winget upgrade --all` includes CryptoBot Pro, even a copy you installed by hand, and does not stop
the scheduler: run `winget pin add CryptoBotPro.CryptoBotPro` once to leave it out.

From 3.0.7, follow the steps for an update by hand even if you use the banner, because its Restart &
Install leaves the scheduler running: click Stop Scheduler before you click Download. If you use
Hyperliquid, click Pause now. There, 3.0.7 trades the wrong pair, XBTC/USDC instead of UBTC/USDC
(XBTC is a token listed on 25 November 2026). Keep the scheduler paused or stopped until 3.0.9 is
installed, and do not cancel a Hyperliquid cycle in the meantime. The 3.0.8 release notes list what
to check on your Hyperliquid account:
https://github.com/patampatoum/cryptobot-pro-releases/releases/tag/v3.0.8

The rest is in the 3.0.9 release notes:
https://github.com/patampatoum/cryptobot-pro-releases/releases/tag/v3.0.9

## SHA-256

For 3.0.9:

```
CryptoBot-Pro-Setup-3.0.9.exe    855f53c6d4fad7950aecf000a4937116db460df59422998e2319d744f56377a1
cryptobot-pro_3.0.9_amd64.deb    d1cc404c94b9da55db9ac5519d4552c2a7530eb58863dab4a9dde99ec82c8cce
CryptoBot-Pro-3.0.9.AppImage     3d8f698cbd3fbeb14106b66d5f24f0e64a4f59d2030b74cad02ba09edf30aacf
CryptoBot-Pro-3.0.9-arm64.dmg    a5d6f0f0c3b43429997cf5bb9b48a2167319284f3b4544d8f3141b6c2e6f23e8
CryptoBot-Pro-3.0.9.dmg          851613a631bc82dcb738f2938d0eef5e9413a79f5d556435e5f493c48197e015
```

## For package maintainers

The Windows installer is NSIS, one-click and per-machine, so it asks for elevation. Silent install
is `/S`. The installer application identifier, the one to put in a manifest, is
`com.cryptobotpro.tradingbot`. Note that the running app sets a different Windows AppUserModelID,
`com.cryptobot.pro`, so do not take the manifest identifier from an installed copy.

Windows is x86_64 only, there is no arm64 Windows build. Linux ships as a .deb for amd64 and an
AppImage for x86_64, with no arm64 and no 32-bit build. macOS ships as two .dmg files, one for Apple
Silicon and one for Intel, neither signed nor notarized.

Packaging terms are in the "License and redistribution" section below.

## Features

Grid restructuring: regroup or split sells, or move a whole grid to another exchange. You get a
preview before anything is cancelled, and there is no way back once it runs.

A Telegram interface: one notification per closed cycle, read commands, and any mutation behind a
confirmation. It answers only while the scheduler is running.

Start with Windows, new in 3.0.9: a checkbox on the Plan page, off by default. When it is on, the app
opens in the tray when you sign in to Windows and restarts the scheduler if it was running.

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

My own money, net of real fees. The figures below were generated on 28 December 2026, and the last
cycle they include closed on 27 December 2026.

4,691 closed cycles since 19 December 2025, for +558.00 USDC net (627.85 gross, 69.86 paid in fees).
That is 0.119 USDC net per cycle on average, on a capital base of 4,958 USDC: 11.25 % since the
start, 0.13 % over 30 days, 0.06 % over the last 7 days. This is just over a year of one strategy on
BTC. The last 30 days account for only 6.55 of the 558.00 USDC, a little over 1 % of the total, so do
not read the total as a steady yearly rate.

All 4,691 closed cycles are winners, which is exactly what the rule above produces: no sell is
placed below its buy price plus the expected fees of both legs, and losing positions stay open.

The Hyperliquid part is verifiable on chain at 0xc2E2c523A41F66b09448AC432BEf01ab23cDF2Bd on
hypurrscan.io, and covers 2,154 of those cycles. The other 2,537 ran on Binance (942), Aster
(516), Kraken (498), Bitvavo (384) and MEXC (197); Hyperliquid is the only one where a published
address lets you check the cycles yourself. KuCoin is supported by the app, with the restriction
given under [Exchanges](#exchanges), but I have no cycles of my own there.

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
