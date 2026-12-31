**English** · [Italiano](README.it.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [中文](README.zh.md)

# PROTON

**A complete FT8, FT4 and JTTY station for Windows: receiver, transmitter, automatic operator, logbook and phone remote in one program.**

by IU5VLR · Gabriele Ciampalini

**[⬇ Download](https://github.com/IU5VLR/proton-update/releases/latest)** · free for 30 days

[![PROTON](docs/img/cover.en.jpg)](https://iu5vlr.github.io/proton-update/?lang=en)

![PROTON](docs/img/radio.png)

*The Radio screen. The stations come from public test recordings.*

## What PROTON is

PROTON is software for licensed radio amateurs. You connect your transceiver to the PC with its USB cable and PROTON does everything a digital-mode station needs: it listens to the band, decodes the signals, transmits your replies, tunes the radio and writes the log.

It needs no other digital-mode program: the decoder and the transmitter are its own.

## What it does, in practice

- **Decodes FT8 and FT4** with its own receiver and shows every station with flag, country, distance and bearing.
- **Makes the QSO for you, if you want.** In AUTO it chooses whom to call, completes the contact and logs it. In MANUAL you click and it follows you, as in the programs you already know.
- **Tells you who is worth calling.** The Ranking screen orders the stations of each period: new countries and other continents first, and whoever is calling you always on top.
- **Shows where you are being heard**, live on a map, from the public reception reports.
- **Loses nobody who calls you.** Callers that arrive during a QSO wait in a queue and are answered right after it.
- **Drives the radio by itself**: finds the port, sets band, mode and frequency, and reads power and SWR.
- **Keeps the log**: ADIF and Excel export, with eQSL, QRZ.com logbook and DX cluster spots sent the moment a QSO is logged.
- **Works from your phone.** Scan a QR code and you run the station from anywhere, also on 4G and 5G, with the audio of the radio. Nothing to install on the phone.
- **JTTY**, the new free-text mode, with QSO logging.
- **Nine languages**: English, Italian, German, Spanish, French, Portuguese, Russian, Japanese, Chinese.

## It knows who is going to answer.

Every 15 seconds PROTON looks at each station it hears and estimates the chance that the QSO will really be completed from your station, today, on this band. Then it weighs what that contact is worth to you.

- **In AUTO it is your operator.** It calls, answers, completes and logs by itself. It gives way to a caller from another continent, queues whoever calls during a QSO and stops insisting when nobody replies.
- **In Ranking you stay in command.** The same predictions become an ordered list, with the chance of a reply next to every callsign. You choose with one click, and PROTON never takes over.
- **It tells you why.** Every suggestion comes with its reasons in plain words: just finished a QSO, nobody else is calling, new country.

**When PROTON gives a number, that is what happens.** Checked on 525,742 cases from regions and days it had never seen.

| PROTON says | 20 % | 40 % | 60 % | 80 % |
|---|:---:|:---:|:---:|:---:|
| It happened | **20 %** | **38 %** | **57 %** | **77 %** |

**Two stations call, one gets the reply.** PROTON picks the right one 81 times out of 100. Tested on 67,419 calls it had never seen.

![Ranking](docs/img/ranking.png)

*The Ranking screen: who to call now, with the chance of a reply.*

## Measured, not promised

We ran PROTON and the two most widely used FT8 programs on the same recordings. **A** is the most used one, **B** the best-known alternative. Both were set to their most sensitive decoding.

### 1. Real band recordings

62 periods of 15 seconds from a public FT8 test set, 38 of them from a crowded 20 m band.

| | Messages decoded | PROTON advantage |
|---|---:|---:|
| PROTON, each period on its own | **1,836** | |
| Program B | 1,645 | **+12 %** |
| Program A | 1,460 | **+26 %** |
| PROTON as you use it (it remembers the previous periods) | **2,038** | **+24 %** on B · **+40 %** on A |

Of the messages decoded by A, PROTON missed 1.3 %. Of those decoded by B, it missed 3.0 %.

### 2. Weak signals, with known truth

600 signals generated at exact levels in white noise, 60 for each level.

![sensitivity](docs/img/sensitivity.png)

| Signal level | PROTON | A | B |
|---|:---:|:---:|:---:|
| −21 dB | **59 / 60** | 30 / 60 | 3 / 60 |
| −22 dB | **50 / 60** | 2 / 60 | 0 / 60 |
| −23 dB | **32 / 60** | 0 / 60 | 0 / 60 |
| −24 dB | **16 / 60** | 0 / 60 | 0 / 60 |
| Half of the signals decoded at | **−23 dB** | −21 dB | −20 dB |

### 3. Crowded band, with known truth

1,200 generated signals, 40 in each period, from very weak to very strong.

| | PROTON | A | B |
|---|:---:|:---:|:---:|
| All signals | **95.9 %** | 85.6 % | 83.6 % |
| Weak signals (below −15 dB) | **86 %** | 56 % | 46 % |

### What this means for you

PROTON decodes signals **2 dB weaker than A and 3 dB weaker than B**. To be decoded by the other programs, the same station would need about 60 % more power (A) or twice the power (B). This is about reception: it does not change how far your own signal travels.

### How we measured, and the limits

- The other programs were used exactly as distributed, unmodified, in the versions packaged by Ubuntu 24.04 LTS (December 2026). Newer versions may behave differently.
- Generated signals are standard messages in Gaussian noise, with the signal-to-noise ratio referred to 2500 Hz as usual. Real bands also have fading and interference, which is why both kinds of test are shown.
- Your results depend on your antenna, your noise and propagation. That is what the free month is for.

## Our transmitter works better.

Decoding more is half of the job. The other half is getting your call through when ten stations are calling the same one. PROTON manages the transmission for you.

- **It books the call.** With Book, your call waits while the station is busy and leaves as soon as it can listen to you.
- **A clean signal, automatically.** PROTON keeps the audio drive in check so the ALC stays where it should, and shows power and SWR while you transmit.
- **It never wastes a period.** Replies leave in the very next period, and when a QSO ends the next caller is already being answered.

| | replies every 100 calls | |
|---|:---:|:---:|
| PROTON | **17** | |
| Program B, default settings | 10 | **+70 %** |
| Program A, default settings | 15 | **+13 %** |

Computed from the reply rates measured on 172,596 real calls made by 13,434 stations, in the same period and with the same signal. The other two programs are at their default transmit settings.

## Built like a control system

- **Core written in Rust**: native speed, no runtime to install, memory safe. The window uses web technology, so PC, tablet and phone share one interface.
- **A design borrowed from the real-time systems used in cars and industrial plants**: many small processes, each with one job, that talk only through checked messages. If one stops, it is restarted alone and the others keep working.
- **A guardian above everything**, with one rule: when in doubt, the transmitter is off. Every transmission has an expiry, and if the program dies the radio goes back to receive.
- **Close the window and everything stops** in under one second (0.6 s measured).
- **Transmitter protection**: an adjustable limit on the minutes of transmission per hour.
- **Remote link encrypted** end to end, direct between phone and station.
- **More than 800 automatic checks** are run before each release.
- **No code taken from other programs**: the decoder was written from scratch. Third-party licences are listed in the package.

![Dashboard](docs/img/dashboard.png)

*The Dashboard: the QSO in progress and the map of where you are heard (Italian interface shown).*

<img src="docs/img/phone.png" width="300" alt="PROTON on a phone">

*The same station on a phone.*

## Try it free for 30 days

1. [Download the installer](https://github.com/IU5VLR/proton-update/releases/latest) and run it.
2. Connect the radio with its USB cable.
3. Write your callsign and locator. PROTON finds the radio by itself.

It is the full version: no payment card, no registration. During the public beta the licence code after the 30 days is free too: ask IU5VLR.

### What you need

- Windows 10 or 11, 64-bit.
- An Icom (CI-V) or Yaesu (CAT) transceiver with USB. PROTON is developed and tested on air with an Icom IC-7300.
- Internet only for the maps, the reception reports and the phone link.

---

PROTON is a public beta, non commercial, supplied without any warranty. Each copy is personal and may not be redistributed. Transmitting is the responsibility of the licensed operator: follow the rules of your country, including those on automatic operation.

© 2026 IU5VLR · Gabriele Ciampalini
