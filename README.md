# Alban Billiette

**Game security and full-stack developer.** I reverse-engineer anti-cheats, write Windows kernel drivers and build full-stack products.

French, based in Warsaw, studying at 42 Warsaw. **EU citizen, available full time.**

[Portfolio](https://kaveo.dev) · [CV (PDF)](https://kaveo.dev/Alban-Billiette-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/kaveooo/) · [contact@kaveo.dev](mailto:contact@kaveo.dev)

## Featured work

### Rustorigin: a custom anti-cheat for live game servers

I design and build the anti-cheat for my own Rust servers, which run a build without EasyAntiCheat.

- **Client:** the launcher detects injected code, memory readers, kernel drivers and overlays.
- **Server:** catches recoil scripts and aimbots.
- **Review panel:** staff turn detections into bans, with 318 bans in the 30-day period shown in the case study.

`C#` `.NET` `Win32` `Windows internals` `Node.js` · [Case study](https://kaveo.dev/work/rustorigin/)

<img src="assets/ban-appeals.png" width="100%" alt="Collage of ban appeals from cheaters on my Rust servers">

### More projects

| Project | What it is | Stack |
| --- | --- | --- |
| [Rustaveo](https://kaveo.dev/work/rustaveo/) | Paid companion SaaS for Rust players, built and run solo. Sent raid alerts to Discord, Telegram, phone calls and web push. | TypeScript, Fastify, PostgreSQL, React, Docker |
| [AssaultCubeDMA](https://github.com/kaveOO/AssaultCubeDMA) | Research project that reads game memory through a PCIe DMA card, with structures reversed in IDA Pro. [Case study](https://kaveo.dev/work/assaultcube-dma/) · [Demo](https://www.youtube.com/watch?v=T_itQoNx3rk) | C++, MemProcFS, ImGui |
| [kaveOS](https://github.com/kaveOO/kaveOS) | x86 kernel written from scratch, with its own GDT, keyboard driver, virtual screens and shell. | C, x86 Assembly, GRUB |
| [ReadWriteKernel](https://github.com/kaveOO/ReadWriteKernel) | Windows kernel driver that reads and writes another process's memory, built to learn Windows internals. | C, WDK |

## Hackathons

| Result | Event | Project |
| --- | --- | --- |
| **1st on Track B, 2nd overall** | Codaro x Google for Startups | [Arbor](https://github.com/kaveOO/Arbor): booking engine that adapts to a new industry through one JSON file (team) |
| **Semifinalist, top 5 in track** | HackNation 2026 | [Pomysłownik!](https://github.com/Delta-43/ft_marvins-pomyslownik): radar of Polish innovations with sourced scores (team) |
| **Most innovative idea** | 42 Warsaw Hacks | [Campus dashboard](https://github.com/kaveOO/42WarsawHacks): live 42 API dashboard in Go and Next.js, built solo in 30 hours |
| Participant | Warsaw Open Data Hackathon 2026 | [Find YOUR way](https://github.com/Delta-43/1_ft_ddos_waw_open_data_hackathon): guided walks through Warsaw on a 3D map (team) |

## Open source

Proposed and helped shape block and underline text cursors in [Rune](https://github.com/anomalyco/rune), OpenCode's native UI framework: [my proposal](https://github.com/anomalyco/rune/issues/11393), [shipped in #12675](https://github.com/anomalyco/rune/pull/12675).

## Writing

- [Thread Hijacking Shellcode Injection usage in Game Hacking](https://kaveo.dev/notes/thread-hijacking/)
- [How to Build Your First Windows Driver (WDK + Visual Studio)](https://kaveo.dev/notes/first-windows-driver/)

## Skills

- **Low level:** C, C++, x86/x64 Assembly, Windows internals, kernel drivers
- **Reverse engineering:** IDA Pro, DMA, anti-cheat analysis
- **Full stack:** TypeScript, React, Next.js, Node.js, C#/.NET, Go, Python, PostgreSQL, Docker
