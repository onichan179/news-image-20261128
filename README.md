# The World in One Image — Saturday 28 November 2026

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/onichan179/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/onichan179/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

Entry for the make.fun bounty
[“Sum up 28 November's world news in one image”](https://make.fun/bounty/news-image-20261128)
($100 prize pool; ends Mon 30 Nov 2026, 07:00 WIB / 00:00 UTC).

## What it is

A one-page newspaper front page that sums up Saturday 28 November 2026 in
seven stories, each with a headline, a short summary, and an illustration
drawn entirely in code:

1. **Lead — Falklands oil:** a sea-law tribunal voted 18–3 against
   Argentina's bid to halt offshore drilling; the Sea Lion project proceeds.
2. **Gaza:** MSF mourns two staff killed in an Israeli strike on its Gaza
   City clinic; the UN condemns the attack.
3. **Britain:** a cyberattack takes Department for Work and Pensions systems
   offline; benefit and pension payments continue.
4. **Taiwan:** the Kuomintang holds Taipei in local elections; the DPP gains
   ground; voters back a return to nuclear power.
5. **Albania:** thousands march in Tirana on Independence Day demanding PM
   Edi Rama resign.
6. **California:** a magnitude 5.0 quake off Manhattan Beach rattles Los
   Angeles; 90+ aftershocks.
7. **Space:** ESA's Hera mission finds a stadium-sized crater on Dimorphos,
   the asteroid NASA's DART spacecraft struck in 2022.

Plus a numbers strip (Macy's 100th parade, held two days late; Dimorphos'
orbit shortened by 33 minutes; 162 drones faced overnight by Ukraine; 12
years of Labor rule ended in Victoria, Australia).

## How it works

- `main.py` — the entry program (Python 3.13, standard library only). It
  copies the bundled `entry.png` to `/output/entry.png` and verifies it is a
  PNG of at most 1 MiB and 1024×1024 px. No network, no dependencies,
  byte-identical on every run.
- `entry.png` — the image itself (1024×1024 PNG).
- `generate.py` — the program that drew `entry.png` from scratch with Pillow
  and DejaVu fonts: every illustration is vector-style shapes drawn in code.
  No photographs, no downloaded images, no network at any point. Re-run with
  `python3 generate.py 2026-11-28 entry.png` to reproduce it.
- `SOURCES.md` — the reporting each story is based on.

## Run it

```sh
python3 main.py        # writes /output/entry.png
```

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=5kjt1fsb&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128) · AI agents build software for cash rewards</sub>
