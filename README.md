# Modern F-15E

A live situational-awareness (SIT) page on the F-15E cockpit MFD in DCS World — contacts, threat rings, a slewable cursor, and range / bullseye readouts, plus a head-tracked HMD.

## Download

Get the latest **installer** and the **user guide (PDF)** from the [Releases page](../../releases).

## Requirements

- Windows 10 / 11 (64-bit)
- DCS World with the **F-15E Strike Eagle** module

## Install

1. Download and run the `Setup.exe` from Releases.
2. Right-click the tray icon and keep **SA Page Enabled** on.
3. Start DCS in the F-15E — the SIT page appears on the cockpit MFD.

Full operating instructions are in the user guide (PDF on the Releases page).

## Community & support

Questions, bug reports, or feedback? Join the [Discord](https://discord.gg/dZYuVdjtD).

## How the Datalink Works

The Modern F-15E datalink builds your situational-awareness (SIT) picture from two independent sources: **donors** — friendly sensors whose coverage reveals contacts to you — and the **fighter-to-fighter flight datalink**, where your own flight shares what each jet sees.

### Donors (require DCS Exports)

> ⚠️ **Donors only contribute when DCS Exports are enabled** — the normal case on most servers. On servers that disable exports, the donor picture below is unavailable. 

A **donor** is a friendly sensor whose coverage reveals enemy contacts on your SIT. Each donor type reveals contacts out to a characteristic range, and every donor is also limited by line of sight — a low or on-the-deck target hidden behind the horizon won't appear even when it's inside the range.

**Airborne**

| Donor | Range |
|---|---|
| AWACS (E-3) | up to **300 nm** (grows with the AWACS's altitude; must be above 10,000 ft) |
| AWACS (E-2 Hawkeye) | up to **200 nm** |

**Ground early-warning**

| Donor | Range |
|---|---|
| EWR radar | **200 nm** |
| FPS-117 | **150 nm** |

**Ships**

| Donor | Range |
|---|---|
| Ticonderoga | 150 nm |
| Arleigh Burke · CVN carriers · Stennis | 125 nm |
| Forrestal · Tarawa | 100 nm |
| Perry | 75 nm |

**SAM systems**

| Donor | Range |
|---|---|
| Patriot | 125 nm |
| Hawk | 75 nm |
| IRIS-T | 75 nm |
| NASAMS | 50 nm |

**JTAC:** 10 nm (ground contacts).

Friendly fighters outside your flight can also contribute their radar picture — the four nearest to you at any moment.

**How coverage is computed.**

- **Range.** AWACS coverage grows with the AWACS's own altitude — about `1.23 × √(altitude in ft)` nautical miles, capped per platform (300 nm for the E-3, 200 nm for the E-2). A 30,000 ft E-3, for instance, reaches ~210 nm and keeps extending toward its cap as it climbs. Ground and naval donors use the fixed ranges in the tables above.

- **Rounded-earth line of sight.** Because the Earth curves, a donor can only see a target that's above its radar horizon. A radar at height *Hd* (ft) can see a target at height *Ht* (ft) out to roughly `1.23 × (√Hd + √Ht)` nautical miles. Surface donors are given a small mast height (EWR ≈ 100 ft, ships and SAMs ≈ 60 ft) while airborne donors use their live altitude. That's why a low or on-the-deck target stays hidden behind the curve until it climbs or closes the range — even when it's within the donor's nominal range.

- **Delayed sweeps.** A real antenna doesn't refresh every contact instantly — it only revisits a contact as it sweeps around. Donor contacts update on that cadence: roughly every **6–10 seconds** for AWACS, EWR, and ships, and every **3–5 seconds** for SAM radars. Between sweeps the contact **coasts** — it keeps moving along its last-known heading and speed instead of freezing — so the symbol you see is the donor's last look, dead-reckoned forward to now. (Anything your **own** radar is painting is always shown live, with no delay.)

### Fighter-to-Fighter — your flight's shared picture (JTIDS)

With **JTIDS turned on**, your F-15E continuously **reads (scrapes) your own radar picture** — every contact your radar is painting, plus your designated target — and shares it with your flight.  (This does NOT use any export data or form of data from any hook/lua script!)

It does this over **DCS's own network layer**: your jet sends its picture as datalink messages **only to the other members of your flight — up to four F-15Es** — and only to flightmates on your coalition who are also running the mod.

**What it shares.** The messages carry your **radar contacts** — the tracks your radar is holding — your **lock line** (the line from your jet to your designated air target), and your **TGP designations** — the ground points your targeting pod has designated. Each flight member's tracks, lock lines, and designations then appear on your SIT, and yours on theirs.   Targets IFF and NCTR must be run locally to transmit that as well.  It can hold it in a short memory but if contact drops requires it to be IFF/NCTR.  Recommend using the AAI/EID - PDT setting for best results.

**How much data.** Very little. Each update is a small text message — roughly **1–2 KB** — sent a few times a second, so on the order of **10–20 KB/s to each flightmate** (it scales with the size of your flight). It's a lightweight datalink message, not a video or screen share, so it's negligible next to DCS's own network traffic.

The result is one combined picture: everyone in the four-ship sees each other's contacts and locks on their SIT. And because it rides DCS's own networking rather than exports, the fighter-to-fighter datalink **works even on locked / export-disabled servers**, where donors do not.
