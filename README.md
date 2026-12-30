# Ninja Cop Saizou: English Translation v1.0

By RetchERezzed

Patch-only release for the original Japanese Famicom/NES game. Download the ZIP from [Releases](../../releases/tag/v1.0).

The other edition is available at [Ninja Cop Saizou: Redone](https://github.com/RetchERez/Ninja-Cop-Saizou-Redone).

<p align="center">
<img src="images/screenshot-1.png" alt="Ninja Cop Saizou: English Translation, picture 1" width="32%">
<img src="images/screenshot-2.png" alt="Ninja Cop Saizou: English Translation, picture 2" width="32%">
<img src="images/screenshot-3.png" alt="Ninja Cop Saizou: English Translation, picture 3" width="32%">
</p>

## Patch readme

Ninja Cop Saizou - English Translation v1.0
By RetchERezzed

Apply ONE included BPS patch to your own clean Ninja Cop Saizou (Japan) NES file, including its 16-byte header. Do not patch Wrath of the Black Manta or apply on top of another patch. A BPS patcher checks the source checksum.

Clean Japanese full-file CRC32: 62EEB523
Clean Japanese payload CRC32: 9E777EA5
Clean Japanese full-file SHA-256: 090821ddd6526b307d4adc6fe5153535baf23c39ed5195160e1d67be02dca288

Known limitations
- One original Stage 3 letter is translated and displayed in an isolated test, but its normal in-game access has not been established. It has not been proven inaccessible.
- One original Stage 2 secret record has not been located or proven inaccessible. Its possible effect on a full secret count is unverified.
- The English presentation changes dialogue and letter duration. Some music and sound timing, and some top-edge graphics during native bank switches, differ from the Japanese recording. In one faithful FCEUX campaign comparison, the upper playfield differed on 40 of 102,733 aligned gameplay frames; all 17 monitored gameplay fields matched. Audio waveforms are not identical.
- Tested in emulators; physical hardware has not been tested. Emulator and hardware timing can differ.

The original Japanese six-stage story, Japanese game content and staff credits, translated into English. Long letters display over two timed pages where needed. The original hidden Boss Rush remains available.

Testing: FCEUX libretro SVN 1a4f550d completed a controller-earned ordinary campaign. An isolated renderer exercised all dialogue pages and 20 letters; isolated display is not proof of physical reachability. The exact release's Mesen results are described below.

Output SHA-256: 20836cd28d79c244da6179875c0df0942fdaca6815ea03146cf0e462975df4ba
BPS SHA-256: 67d78806f30d10734a01acd266df31fee1af5399f5f2db451005f853e02f5537

Mesen 2.2.1: the recorded campaign completed; 10 of 10 selected checkpoints matched FCEUX for sampled game state and nametable bytes. This is not continuous full-screen or hardware verification.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
