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

| Donor | Reach\* |
|---|---|
| EWR radar | ~40–200 nm |
| FPS-117 | ~40–150 nm |

**Ships**

| Donor | Reach\* |
|---|---|
| Ticonderoga | ~40–150 nm |
| Arleigh Burke · CVN carriers · Stennis | ~40–125 nm |
| Forrestal · Tarawa | ~40–100 nm |
| Perry | ~40–75 nm |

**SAM systems**

| Donor | Reach\* |
|---|---|
| Patriot | ~40–125 nm |
| Hawk | ~40–75 nm |
| IRIS-T | ~40–75 nm |
| NASAMS | ~40–50 nm |

**JTAC:** ~10 nm (ground contacts).

> \* **Reach depends on the target's altitude** (the radar horizon). The **low** figure is roughly what a ground/naval radar gets against a target on the deck; the **high** figure is its design range against a high-altitude target. See **How coverage is computed → Why a ground radar can't see everything**, below.

Friendly fighters outside your flight can also contribute their radar picture — the four nearest to you at any moment.

**How coverage is computed.**

- **Range.** AWACS coverage grows with the AWACS's own altitude — about `1.23 × √(altitude in ft)` nautical miles, capped per platform (300 nm for the E-3, 200 nm for the E-2). A 30,000 ft E-3, for instance, reaches ~210 nm and keeps extending toward its cap as it climbs. Ground and naval donors use the fixed ranges in the tables above.

- **Rounded-earth line of sight.** Because the Earth curves, a donor can only see a target that's above its radar horizon. A radar at height *Hd* (ft) can see a target at height *Ht* (ft) out to roughly `1.23 × (√Hd + √Ht)` nautical miles. Surface donors are given a small mast height (EWR ≈ 100 ft, ships and SAMs ≈ 60 ft) while airborne donors use their live altitude. That's why a low or on-the-deck target stays hidden behind the curve until it climbs or closes the range — even when it's within the donor's nominal range.

- **Delayed sweeps.** A real antenna doesn't refresh every contact instantly — it only revisits a contact as it sweeps around. Donor contacts update on that cadence: roughly every **6–10 seconds** for AWACS, EWR, and ships, and every **3–5 seconds** for SAM radars. Between sweeps the contact **coasts** — it keeps moving along its last-known heading and speed instead of freezing — so the symbol you see is the donor's last look, dead-reckoned forward to now. (Anything your **own** radar is painting is always shown live, with no delay.)

#### Why a ground radar can't see everything

A real long-range early-warning radar is *designed* to reach far — an AN/FPS-117 or TPS-77 is a 200–250 nm-class radar, and the big VHF surveillance radars (Nebo, P-14) are quoted at 300 nm+ against large, high-flying targets. The mod caps an EWR at its **200 nm design range**, and then the radar horizon reduces that further for anything not up high — because raw power doesn't beat the curve of the Earth. From the EWR's ~100 ft antenna, the *effective* reach (the smaller of the 200 nm range and the horizon) works out to roughly:

| Target altitude | Effective EWR reach |
|---|---|
| 30,000 ft and up | **~200 nm** (the full range cap — horizon is even farther) |
| 20,000 ft | ~185 nm |
| 10,000 ft | ~135 nm |
| 5,000 ft | ~100 nm |
| 500 ft (on the deck) | ~40 nm |

So an EWR only reaches its full 200 nm against high flyers; a low mover isn't seen much past **~40–100 nm** — it's below the horizon until it climbs or closes in.

**Every ground donor works this way.** EWR, SAM radars, and ships are each capped by their own antenna height — masts sit low (~60–100 ft), so a high-altitude raid is picked up far out while a low ingress stays invisible until it's close. That's the whole point of the coverage model: donor ranges are the *ceiling*, and the radar horizon is what you'll actually get.

### Fighter-to-Fighter — your flight's shared picture (JTIDS)

With **JTIDS turned on**, your F-15E continuously **reads (scrapes) your own radar picture** — every contact your radar is painting, plus your designated target — and shares it with your flight.

It does this over **DCS's own network layer**: your jet sends its picture as datalink messages **only to the other members of your flight — up to four F-15Es** — and only to flight members on your coalition who are also running the mod. 

**What it shares.** The messages carry your **radar contacts** — the tracks your radar is holding — your **lock line** (the line from your jet to your designated air target), and your **TGP designations** — the ground points your targeting pod has designated. Each flight member's tracks, lock lines, and designations then appear on your SIT, and yours on theirs.   Targets IFF and NCTR must be run locally to transmit that as well.  It can hold it in a short memory but if contact drops requires it to be IFF/NCTR.  Recommend using the AAI/EID - PDT setting for best results.

**How much data.** Very little. Each update is a small text message — roughly **1–2 KB** — sent a few times a second, so on the order of **10–20 KB/s to each flight member** (it scales with the size of your flight). It's a lightweight datalink message, not a video or screen share, so it's negligible next to DCS's own network traffic.

The result is one combined picture: everyone in the four-ship sees each other's contacts and locks on their SIT. And because it rides DCS's own networking rather than exports, the fighter-to-fighter datalink **works even on locked / export-disabled servers**, where donors do not.
