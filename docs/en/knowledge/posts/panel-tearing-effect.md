---
title: "Screen Tearing Explained: Read/Write Races, Sync Signals, and Rotation"
description: "Screen tearing has one root cause: the same frame store is written and read by two unsynchronized pointers. This article derives the speed window r/2 ≤ w ≤ 2r, explains what a TE sync signal can and cannot do, splits the fix by where the frame store lives, and shows why address-map rotation makes writes perpendicular to the scan, why diagonal bands shrink but never vanish, plus a bandwidth budget and a symptom-to-cause debugging order."
date: 2026-11-06
categories:
  - Display Interface
tags:
  - Display Interface
  - Display Technology
authors:
  - viewe_expert
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "TE is already enabled. Why does the screen still tear?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "TE only guarantees that the write starts at a frame boundary; it does not guarantee the write finishes before the read catches up. First compute t_w / T: if it is greater than 2, the write is too slow and the read will inevitably overtake the write frontier, so raise bandwidth, lower color depth, or shrink the update region. If the ratio is healthy and tearing persists, check whether the address-map swap bit is on, and whether the source buffer is being reused before the DMA transfer completes."
      }
    },
    {
      "@type": "Question",
      "name": "What is the difference between a fixed tear line and a slowly drifting one?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A fixed position points to a steady speed mismatch: w has been below r/2 for a long time, and the tear line settles at the height dictated by t_w / T. A slowly drifting line points to phase drift, usually no sync signal at all, a software timer, or heavily jittered interrupt latency. The first calls for a bandwidth or buffering change, the second for a change in how synchronization is done."
      }
    },
    {
      "@type": "Question",
      "name": "Does double buffering help when the frame store is inside the panel?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Barely. The panel contains only one GRAM, so preparing two buffers on the host still ends in the same storage and the tearing condition is unchanged. In this architecture there are only two paths: synchronize to the signal the panel provides, or push the write speed inside the speed window so the tearing window becomes too short to see."
      }
    },
    {
      "@type": "Question",
      "name": "Using a portrait panel as landscape, is tearing unsolvable?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With the address-map rotation kept on, yes, there is no complete fix. Writes advance along physical columns while the scan advances along physical rows; the two are perpendicular, and a sync signal can only align the start time, not the direction, so the diagonal band gets compressed but never disappears. To truly remove it, render in the physical coordinate system, split refresh into vertical strips so writes run parallel to the scan again, or pick a natively landscape module at the selection stage."
      }
    },
    {
      "@type": "Question",
      "name": "Raising the SPI clock from 40 MHz to 80 MHz: why does the tear only get narrower?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Because the diagonal band height is roughly t_w / T. Doubling the clock halves the transfer time of one frame, so the band height halves too, shrinking from half the screen to a few rows. But t_w never reaches zero, so the band never reaches zero. Until the direction problem is solved, that sliver at the top of the screen stays there, just thinner."
      }
    },
    {
      "@type": "Question",
      "name": "The module does not bring out the TE pin. What else can I do?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Four options, ranked by reliability: poll the current scanline through 0x45 or a vendor-equivalent command and avoid the danger zone; generate a periodic interrupt from a time base derived from the panel refresh rate; complete an atomic full-frame transfer inside one blanking interval; or lower the frame rate and rely on partial updates. The first two are synchronization, the third demands very high bandwidth, and the fourth only makes tearing rare enough to tolerate."
      }
    }
  ]
}
</script>

# Screen Tearing Explained: Read/Write Races, Sync Signals, and Rotation

!!! abstract "Quick answer"
    Tearing has exactly one root cause: the host writes into a frame store while the panel reads out of it, and the two pointers share no time base. When the frame store lives in host memory, use multiple buffers and swap during blanking; when it lives inside the panel, synchronize to the signal the panel provides and keep the write speed between r/2 and 2r. A sync signal answers "when to start", never "how fast" or "which direction"; rotating a portrait panel through the address map makes writes perpendicular to the scan, and the diagonal band can be compressed but never removed.

A horizontal seam cuts across the picture, and the two halves belong to different frames. This is one of the most common and most misdiagnosed display faults in embedded systems. It does not care whether the host is an ESP32, an STM32, or an i.MX; it does not care whether the interface is SPI, 8080, or MIPI DSI; it does not care whether the GUI is LVGL, TouchGFX, or something in-house. It depends on one thing only: **whether the write and the read are kept apart on the same frame store.**

This article breaks tearing into four layers: how to recognize it, why it happens, which fixes remove it, and why those fixes stop working once a portrait panel is used as landscape.

## 1. Tell the Five Kinds of "Wrong Picture" Apart

At least five different faults look like "the screen is wrong", and each one is handled differently. Test with a full-screen solid color alternating between black and white every frame; tearing has the most distinctive signature: a sharp seam with content from two different instants on either side, usually shifted horizontally.

<figure markdown="span" class="displaywiki-figure">
  [![A normal frame next to a torn frame, with a red seam and horizontal shift](panel-tearing-effect-fig1-tearing-vs-normal.png){ width="760" loading="lazy" }](panel-tearing-effect-fig1-tearing-vs-normal.png){ .displaywiki-image-link title="Open full-size image" }
  <figcaption>Figure 1. Normal frame versus torn frame: content on either side of the seam comes from different instants and is shifted horizontally.</figcaption>
</figure>

| Symptom | What you see | What it really is |
| --------- | ---- | ---- |
| Tearing | One seam; the two sides belong to different frames | Concurrent read and write, unsynchronized |
| Flicker | Whole-screen brightness pulsing | Backlight PWM beating against the refresh rate, or unstable VCOM |
| Stutter | Low frame rate, jumpy motion | Insufficient bandwidth or rendering capacity |
| Ghosting | Old content faintly lingering | Slow liquid crystal response, or a missing clear |
| Garbage patch | One rectangular region scrambled | Buffer reused too early, or DMA out of bounds |

The test for tearing is a single sentence: **within one scanline, columns come from different instants; or adjacent scanlines come from different frames.**

<figure markdown="span" class="displaywiki-figure">
  [![Five symptom tiles: tearing, flicker, stutter, ghosting, garbage](panel-tearing-effect-fig2-symptom-grid.png){ width="760" loading="lazy" }](panel-tearing-effect-fig2-symptom-grid.png){ .displaywiki-image-link title="Open full-size image" }
  <figcaption>Figure 2. How to tell the five look-alikes apart: tearing has a sharp seam, flicker moves the whole screen, stutter is uneven, ghosting fades, garbage stays inside a rectangle.</figcaption>
</figure>

Four test patterns cover everything you need:

- **Full-screen black/white alternation**: the most sensitive; any tear shows up as a step at the seam
- **A vertically moving block**: tearing shows as the block being cut
- **Static UI with single-value updates**: tells you whether tearing is even visible under partial refresh
- **Horizontal scrolling**: the fastest way to expose direction problems

**Classify first, then act. Chasing backlight PWM while the real fault is tearing sends you down the wrong road from step one.**

## 2. Two Necessary Conditions, Both Required

In a single-buffer, write-directly scenario, tearing happens when both of these hold:

1. **The same frame store is being written and read at the same time**
2. **The write and read pointers "go backwards" relative to each other**: part of what is read is new data and part is old

The first condition is decided by the architecture, the second by timing. Remove either one and tearing disappears, which also explains why some projects add one buffer and the problem "mysteriously goes away" — that changed the first condition.

To settle the first condition, ask who generates the sync signal. This is the most important fork in the whole article:

| Architecture | Sync signal | Generated by | Followed by |
| --------- | ---- | ---- | ---- |
| Video-type (RGB, DSI video, LVDS, eDP) | VSYNC / HSYNC / DE | **Host** | Panel |
| Command-type (SPI, 8080/I80, DSI command) | TE | **Panel** | Host |

The video type is "host pushes, panel receives": the host owns the rhythm and only needs to swap framebuffers during blanking, no extra pin required. The command type is "panel pulls, host follows": the host has no idea which row the panel is scanning and must be told — that is the entire reason TE exists.

**Who generates the sync signal decides whether you need multiple buffers or timing discipline. Get this one wrong and everything after it is wasted.**

## 3. Turn Tearing into a Speed Window

For a panel of H rows and frame time T, both the read and the write advance as linear frontiers:

```text
read position   y_read(t)  = H · t / T      restarts from row 0 every frame
write position  y_write(t) = H · t / t_w    starts from row 0 after the sync signal
```

Two frontiers, both advancing. Which one is faster and which one is ahead decides whether anything goes backwards.

<figure markdown="span" class="displaywiki-figure">
  [![Position-time race model with a blue read sawtooth and an orange write line meeting at t = 1.5T](panel-tearing-effect-fig3-race-model.png){ width="760" loading="lazy" }](panel-tearing-effect-fig3-race-model.png){ .displaywiki-image-link title="Open full-size image" }
  <figcaption>Figure 3. The race model: at one third of the read speed, the write is caught halfway through the second frame.</figcaption>
</figure>

**Lower bound: the write must not be too slow.** When a write takes longer than one frame (t_w > T), the read restarts from row 0 in the next frame and catches the write frontier at:

```text
t_catch = T · t_w / (t_w − T)        meaningful only when t_w > T
tearing when t_catch < t_w   →   t_w > 2T   →   w < r/2
```

(w and r are normalized as frames per frame time, with r = 1.)

**Upper bound: in free-running mode the write must not be too fast either.** If the host starts the next frame immediately after finishing one, without waiting for the sync signal, row 0 of the new frame overwrites rows the read has not reached yet — the write overtakes from behind. The condition is `t_w < T/2`, that is `w < 2r`. **This upper bound only applies when writing free-runs without waiting for sync**; when every frame re-aligns to the sync signal, it is not a constraint.

So the safe window is:

```text
free-running write:   r/2  ≤  w  ≤  2r
re-synced every frame:   r/2  ≤  w
```

This window explains a counter-intuitive experimental fact: writing at 1/3 of the read speed tears, but 1/2 does not. Slower simply makes it easier for the read to catch up.

<figure markdown="span" class="displaywiki-figure">
  [![Three tiles with the same content written at w = r/3, w = 1.4r, and w = 5r](panel-tearing-effect-fig4-speed-window.png){ width="760" loading="lazy" }](panel-tearing-effect-fig4-speed-window.png){ .displaywiki-image-link title="Open full-size image" }
  <figcaption>Figure 4. The speed window: same panel, same content, only the write speed changes, and the outcome changes completely.</figcaption>
</figure>

### 3.1 Convert Interface Bandwidth into w

For field calculations, w comes from the interface bandwidth:

```text
panel demand  (pixels/s) = W × H × fps
interface supply (pixels/s) = effective bus bandwidth / bits per pixel
ratio α = supply / demand        α is the normalized w
```

| α range | Verdict |
| --------- | ---- |
| α < 0.5 | A frame cannot be written inside the sync window; tearing is certain and the frame rate suffers too |
| 0.5 ≤ α < 1 | Writable, but the margin is thin; command and DMA overhead must be tightly controlled |
| 1 ≤ α ≤ 2 | The ideal range |
| α > 2 | In free-running mode the write may overtake; re-sync every frame |

Order-of-magnitude reference for RGB565 at theoretical peak:

<table class="plain">
  <thead><tr><th>Interface</th><th>Typical configuration</th><th>Pixel throughput</th></tr></thead>
  <tbody>
    <tr><td>SPI</td><td>40 MHz × 1 bit</td><td>2.5 Mpx/s</td></tr>
    <tr><td>SPI</td><td>80 MHz × 1 bit</td><td>5.0 Mpx/s</td></tr>
    <tr><td>QSPI</td><td>80 MHz × 4 bit</td><td>20 Mpx/s</td></tr>
    <tr><td>8080/I80</td><td>40 MHz × 8 bit</td><td>20 Mpx/s</td></tr>
    <tr><td>8080/I80</td><td>40 MHz × 16 bit</td><td>40 Mpx/s</td></tr>
    <tr><td>RGB</td><td>25 MHz PCLK × 24 bit</td><td>25 Mpx/s</td></tr>
    <tr><td>MIPI DSI</td><td>2 lane × 500 Mbps</td><td>62.5 Mpx/s</td></tr>
    <tr><td>MIPI DSI</td><td>4 lane × 1 Gbps</td><td>250 Mpx/s</td></tr>
  </tbody>
</table>

Real values must discount command overhead, DMA gaps, bus arbitration, and refresh overhead; expect 60% to 80% of the peak.

### 3.2 Average Bandwidth Is Not Enough: Check the Worst Frame

Take 480×800 RGB565: one frame is 768 000 bytes against a 16.67 ms frame time at 60 Hz:

| Resolution | Transfer time per frame (1 Gbps link) | Share of frame time |
| --------- | ---- | ---- |
| 480×800 | 6.14 ms | 36.9% |
| 720×1280 | 14.75 ms | 88.5% |
| 1080×1920 | 33.2 ms | 199% (does not fit) |

**When a frame does not fit, no sync signal can save you.** The only options are a faster link, lower color depth, a smaller update region, or a lower frame rate.

**Tearing is computable: measure t_w, compare it with the frame time, and if the ratio falls outside the window you can stop guessing.**

## 4. Tearing Shape Is a Diagnostic Clue

The shape, position, and stability of the tear line are free information:

<table class="plain">
  <thead><tr><th>Shape</th><th>Cause</th><th>How to verify</th></tr></thead>
  <tbody>
    <tr><td>Horizontal line, fixed</td><td>Speed mismatch, w &lt; r/2</td><td>Compute t_w / T</td></tr>
    <tr><td>Horizontal line, slowly drifting</td><td>Phase drift: no hardware sync, or a software timer</td><td>Check whether the sync signal is really active</td></tr>
    <tr><td>Diagonal band</td><td>Write direction perpendicular to the scan</td><td>Check the rotation bit in the address map</td></tr>
    <tr><td>Vertical line / band</td><td>Same as above, with the band compressed when writes are very fast</td><td>Same, plus compute t_w / T</td></tr>
    <tr><td>Scrambling inside one rectangle</td><td>Buffer ownership broken; DMA not finished before reuse</td><td>Check the three-state flags</td></tr>
    <tr><td>Tearing at one rotation angle only</td><td>Mirror bit inconsistent with the actual write direction</td><td>Check every mapping bit</td></tr>
  </tbody>
</table>

<figure markdown="span" class="displaywiki-figure">
  [![Four tearing shapes: fixed horizontal line, drifting horizontal lines, diagonal band, patchy rectangle](panel-tearing-effect-fig5-morphology.png){ width="760" loading="lazy" }](panel-tearing-effect-fig5-morphology.png){ .displaywiki-image-link title="Open full-size image" }
  <figcaption>Figure 5. Four tearing shapes and their causes: the shape itself is the diagnostic clue.</figcaption>
</figure>

**Shape is free diagnostics: horizontal lines mean speed or phase, diagonals mean direction. Once you see a diagonal, stop tuning clocks.**

## 5. Where the Frame Store Lives Decides the Fix

This is the most important table in the article. **First determine which side owns the frame store, then pick the fix — never the other way around.**

| Frame store location | Typical interfaces | Cause | Preferred fix | Sync pin needed |
| --------- | ---- | ---- | ---- | ---- |
| Host memory | RGB, DSI video, LVDS, eDP | The scan engine reads the framebuffer while the front buffer is being rewritten | Multi-buffering + swap during blanking | No (use its own VSYNC) |
| Inside the panel | SPI, QSPI with GRAM, 8080/I80, DSI command | The host writes GRAM while the panel is reading it | Sync signal + speed window | Yes (TE or equivalent) |
| No frame store | QSPI direct drive, some RGB | Same as "host memory" | Multi-buffering | No |

<figure markdown="span" class="displaywiki-figure">
  [![Two cards: frame store in host memory solved by multi-buffering, frame store in the panel solved by a sync signal](panel-tearing-effect-fig6-gram-location.png){ width="760" loading="lazy" }](panel-tearing-effect-fig6-gram-location.png){ .displaywiki-image-link title="Open full-size image" }
  <figcaption>Figure 6. Frame-store ownership decides the fix: the left path uses multiple buffers, the right path uses a sync signal.</figcaption>
</figure>

More buffers is not automatically better; the lower bound comes from "worst render time / frame time":

| Scheme | Buffers | Applies to |
| --------- | ---- | ---- |
| Single buffer + sync | 1 | Frame store in the panel, or bandwidth fast enough to transfer a full frame within one sync period |
| Double buffering | 2 | Host-side scanning, rendering and display alternate |
| Triple buffering | 3 | Render time fluctuates and one frame of latency is acceptable |
| Multi-buffer + partial refresh | 2~3 | Large panels with partial updates; watch rotation and partial-refresh compatibility |

**When the frame store is on the host side, split buffers; when it is in the panel, mind the timing. This one judgment matters more than which GUI library you pick.**

## 6. A Sync Signal Anchors Time, Not Speed or Direction

TE (Tearing Effect) is a pulse output by the panel controller at a known point in the scan cycle, telling the host "you are now at a safe point". It carries no data, it is not a clock, and it is not a handshake — **it is a signpost**.

<figure markdown="span" class="displaywiki-figure">
  [![TE timing: red pulses, blue scan sawtooth, v-blank window, and the amber write window t_w](panel-tearing-effect-fig7-te-timing.png){ width="760" loading="lazy" }](panel-tearing-effect-fig7-te-timing.png){ .displaywiki-image-link title="Open full-size image" }
  <figcaption>Figure 7. TE only marks the frame start; whether the write fits inside the window is decided by bandwidth.</figcaption>
</figure>

### 6.1 Pick One Event Mode, Not Several

| Mode | Pulses per frame | Verdict |
| --------- | ---- | ---- |
| Vertical blanking only | 1 | **The default choice**, clearest semantics |
| Vertical + horizontal blanking | Several (one per line) | Special purposes only; high interrupt load, easy to get wrong |

The classic symptom of picking the wrong mode is an interrupt rate H times higher than expected, a CPU dragged down, or counts that never add up. A rough sanity check: a 60 Hz panel should deliver about 600 events in 10 seconds; about 1200 means both edges are being counted; far more than 1200 means a floating pin, noise, or an interrupt flag that is never cleared.

### 6.2 The Commands, and Four Device-Level Traps

Most SPI / 8080 controllers accept these MIPI DCS commands:

| Command | Mnemonic | Purpose |
| --------- | ---- | ---- |
| 0x34 | TEOFF | Turn TE output off |
| 0x35 | TEON | Turn TE on; the parameter selects the event mode |
| 0x44 | STE | Set the trigger scanline |
| 0x45 | GSL | Read back the current scanline (not on every device) |

- **The commands are not idempotent**: sending "on" while TE is already on usually does nothing; to change modes, turn it off first
- **Reset clears everything**: after power-on, soft reset, or hard reset, TE is off by default and must be re-enabled
- **The pin may be pulled low during sleep**: with a falling-edge trigger, entering sleep hands you a phantom interrupt
- **Pulses only appear after display on**: send the sync command without the display-on command and the pin stays silent. This is the number one cause of "I sent the command and nothing happened"

### 6.3 What It Can and Cannot Do

The misconceptions concentrate here:

What a sync signal can do:

- Tell the host that a scan cycle has started
- Serve as the anchor that starts the write
- Provide lead time via a programmable scanline

What it cannot do:

- **It is not a time window** — data is not restricted to the high level
- **It provides no bandwidth** — a slow link stays slow
- **It does not lock buffers** — rewriting the source during transfer is not its business
- **It does not flush caches** — coherency is software's job
- **It does not prevent overlapping transfers** — queue management is yours
- **It does not change the write direction** — direction comes from the address map

A few electrical details that are easy to overlook:

- **Level** — panel TE output is commonly 1.8 V or 2.8 V push-pull; the host IO domain may differ — verify or level-shift
- **Polarity** — idle high pulsing low, or the reverse. **Follow the device timing diagram, never guess**
- **Pull-up** — no weak pull-up on push-pull outputs; open-drain outputs require one
- **Debounce** — **must be disabled**; input filtering eats narrow pulses, showing up as "TE comes and goes"
- **Routing** — keep it away from high-speed data lines to avoid crosstalk triggers
- **Not routed out** — on low-cost modules TE is often floating or on a test pad only — confirm at selection time

**A sync signal is a signpost, not a gate. It tells you when to start; it says nothing about how fast you run or where you head.**

## 7. Three Disciplines on the Host Side

### 7.1 In the ISR, Do Three Things Only

Clear the flag, count, wake the waiter. Never render, allocate memory, block, call GUI APIs, or log inside the interrupt.

Convert interrupt latency into frame-time budget. At 60 Hz one frame is 16.67 ms: 0.5 ms is 3%, 2 ms is 12%, 5 ms is 30%. Beyond 10%, raise the interrupt priority or switch to a dedicated DMA trigger.

### 7.2 Never Wait Forever

The timeout must exceed "maximum sync period + worst-case software latency". After a timeout, work through this order:

1. Drop the current frame (a torn frame is worse than no frame)
2. Check power, reset state, and sleep flags
3. Check pin level and interrupt configuration
4. Re-enable the interrupt
5. Re-send the sync enable command
6. Only then consider re-initializing the panel

Do not fall back to "write without waiting for sync" after a timeout — that is giving up on tear-free output.

### 7.3 Buffer Ownership Has Three States

This is the second-largest source of tearing, and it has nothing to do with the sync signal. Any buffer being read by a DMA has three independent states:

| State | Meaning | Set by |
| --------- | ---- | ---- |
| Render complete | CPU / GPU finished writing pixels | The render side |
| Transfer complete | DMA finished sending the data | The transfer-done callback |
| Link complete | Data actually reached the panel GRAM | Panel or bus confirmation (may not exist) |

<figure markdown="span" class="displaywiki-figure">
  [![Buffer state flow with a red wrong path labeled released early](panel-tearing-effect-fig8-buffer-states.png){ width="760" loading="lazy" }](panel-tearing-effect-fig8-buffer-states.png){ .displaywiki-image-link title="Open full-size image" }
  <figcaption>Figure 8. The three buffer states: only "transfer complete" releases a buffer; releasing early shows up as a scrambled rectangle.</figcaption>
</figure>

If the hardware provides no "link complete" signal, add a guard interval based on the worst-case transfer time. Hosts with a D-Cache also need coherency: clean before sending, invalidate before reading back, align buffers to cache lines, in the order "render complete → clean → start DMA".

**The condition for releasing a buffer is "transfer complete", not "transfer started". Get this one line wrong and the tearing disappears, replaced by something worse.**

## 8. Rotation: When Writes Run Perpendicular to the Scan

This is the most overlooked section. Use a portrait module as landscape and tearing suddenly becomes "untunable" — the reason is structural, not a parameter.

Rotation can happen at three layers:

| Layer | Means | Does it change the scan direction |
| --------- | ---- | ---- |
| Panel hardware | Pick a module with the native orientation | Yes (the real fix) |
| Address map | The controller's row/column swap bit | **No** — it only moves where writes land |
| Rendering | Generate pixels in the target orientation from the start | No, but it keeps writes parallel to the scan |

**Key fact: the panel's scan direction is fixed by the gate wiring on the glass and cannot be changed in software.** Controllers typically offer three kinds of orientation bits — mirror bits (MX / MY) that flip row or column order, the swap bit (MV) that exchanges row and column addresses, and scan-order bits (ML / MH) that change the send sequence. The first two only decide where the written image lands in the frame store, the third decides how the panel sends it, but **none of them provides the ability to swap the scan between rows and columns**.

### 8.1 Why Address-Map Rotation Breaks the Sync Semantics

Take a 240×320 portrait panel used as a 320×240 landscape display:

- Physically, X spans 240 columns (sources) and Y spans 320 rows (gates)
- With the swap bit on, logical and physical coordinates are exchanged
- A logical "row" (ly fixed, lx increasing) becomes one whole physical **column**

So the pixel stream the host sends advances along physical columns while the panel scan advances along physical rows — perpendicular. The sync signal still fires at the physical frame boundary and the write really does start at that moment, but from that moment on, every scanline cuts across the columns you are still writing.

<figure markdown="span" class="displaywiki-figure">
  [![Portrait panel with a horizontal tear line versus landscape panel with a diagonal band](panel-tearing-effect-fig9-rotation-orthogonal.png){ width="760" loading="lazy" }](panel-tearing-effect-fig9-rotation-orthogonal.png){ .displaywiki-image-link title="Open full-size image" }
  <figcaption>Figure 9. Address-map rotation makes writes perpendicular to the scan: the tear turns from a horizontal line into a diagonal band and the sync signal mostly stops helping.</figcaption>
</figure>

| Direction configuration | Write advances along | Tear shape | Sync signal effective? |
| --------- | ---- | ---- | ---- |
| Parallel | Rows | Horizontal line, position set by the speed difference | Yes |
| Perpendicular | Columns | Diagonal band | **Mostly no** |
| Anti-parallel | Rows, reversed | Horizontal line, at a different position | Yes (mind the mirror polarity) |

The band's coverage can be estimated:

```text
band height as a share of screen height ≈ t_w / T
```

This explains a common experience: raising the bus clock does improve landscape tearing. Not because "there is enough bandwidth now", but because t_w shrinks and the band retreats to the top few rows. **The improvement is real; the disappearance is not.**

<figure markdown="span" class="displaywiki-figure">
  [![Three panels showing the diagonal band narrowing as t_w / T drops from 1.00 to 0.25](panel-tearing-effect-fig10-diagonal-band.png){ width="760" loading="lazy" }](panel-tearing-effect-fig10-diagonal-band.png){ .displaywiki-image-link title="Open full-size image" }
  <figcaption>Figure 10. Band coverage versus t_w / T: faster writes narrow the band, but never remove it.</figcaption>
</figure>

### 8.2 Three Ways Out

**Path one: leave the address map alone, change the rendering.** Keep the swap bit at 0 and generate pixels in the target orientation directly, so writes run parallel to the scan. The cost: the GUI's drawing coordinate system must **be** the physical coordinate system (a library that only offers "rotate after rendering" solves nothing), the UI layer needs its own coordinate transform, and touch coordinates must be mapped inversely. Per-pixel software rotation costs roughly one read plus one write per pixel — unacceptable at high resolution; a 2D accelerator can do it in hardware.

**Path two: strip reordering.** Keep the swap bit on, but split the refresh region into logical vertical strips instead of horizontal ones — under the swap mapping, one logical column equals one physical row, so writing the strips in increasing logical x restores writes parallel to the scan. The cost: one window-setting command per strip, overhead growing linearly with the strip count, and transfer gaps accumulating between strips.

**Path three: pick a natively oriented module.** At the product-definition stage, choose a module whose physical orientation matches the target; with the swap bit at 0 the panel is already landscape and the problem never exists. This is the cheapest and most reliable option, with the single constraint that it must be decided before the hardware is fixed.

### 8.3 Pair the Input Coordinates

Rotating the display 90° means rotating touch by the same 90° in the opposite direction:

```text
display:  (lx, ly) → (px, py)
touch:    (px, py) → (lx, ly)
```

Changing the display without the touch shows up as "the tap lands one axis away from the visual position", or a mirrored response.

**Landscape tearing is not a tuning failure; it is structural. A faster clock narrows the band, and nothing narrows it to zero.**

## 9. Eight Common Misconceptions

1. **"Sync enabled means no tearing."** Sync fixes the start time only, not speed or direction.
2. **"Tearing always means insufficient bandwidth."** Direction problems ignore bandwidth; a landscape panel tears even with headroom.
3. **"Double buffering is enough."** Useless when the frame store is in the panel — there is only one storage.
4. **"Sending the sync command means the pin toggles."** Reset clears the setting, and without display on there are no pulses.
5. **"Data may only be sent while the sync line is high."** It is not a time window, just an edge event.
6. **"Raising the clock removes tearing."** It only compresses; for direction problems it does nothing.
7. **"Rotation is just a config bit."** It moves where writes land, not the scan direction, and introduces diagonal tearing.
8. **"A fixed tear line means a software bug."** A fixed position is the signature of a stable speed mismatch — a physical problem.

## 10. Conclusion

Tearing is one of the rare display faults that a single inequality can describe: the write speed must land between half and twice the read speed, and the two frontiers must run in the same direction. The sync signal owns the start, the bandwidth owns the speed, the address map owns the direction — and all three are required.

The debugging order follows the same three layers: read the shape to tell speed from direction, verify that t_w / T falls inside the window, and only then check whether the sync signal is really toggling. Walk those three steps and most "mysterious" tearing collapses into one specific number or one specific configuration bit.

## 11. Frequently Asked Questions

??? question "Q1: TE is already enabled. Why does the screen still tear?"
    TE only guarantees that the write starts at a frame boundary; it does not guarantee the write finishes before the read catches up. First compute t_w / T: if it is greater than 2, the write is too slow and the read will inevitably overtake the write frontier, so raise bandwidth, lower color depth, or shrink the update region. If the ratio is healthy and tearing persists, check whether the address-map swap bit is on, and whether the source buffer is being reused before the DMA transfer completes.

??? question "Q2: What is the difference between a fixed tear line and a slowly drifting one?"
    A fixed position points to a steady speed mismatch: w has been below r/2 for a long time, and the tear line settles at the height dictated by t_w / T. A slowly drifting line points to phase drift, usually no sync signal at all, a software timer, or heavily jittered interrupt latency. The first calls for a bandwidth or buffering change, the second for a change in how synchronization is done.

??? question "Q3: Does double buffering help when the frame store is inside the panel?"
    Barely. The panel contains only one GRAM, so preparing two buffers on the host still ends in the same storage and the tearing condition is unchanged. In this architecture there are only two paths: synchronize to the signal the panel provides, or push the write speed inside the speed window so the tearing window becomes too short to see.

??? question "Q4: Using a portrait panel as landscape, is tearing unsolvable?"
    With the address-map rotation kept on, yes, there is no complete fix. Writes advance along physical columns while the scan advances along physical rows; the two are perpendicular, and a sync signal can only align the start time, not the direction, so the diagonal band gets compressed but never disappears. To truly remove it, render in the physical coordinate system, split refresh into vertical strips so writes run parallel to the scan again, or pick a natively landscape module at the selection stage.

??? question "Q5: Raising the SPI clock from 40 MHz to 80 MHz: why does the tear only get narrower?"
    Because the diagonal band height is roughly t_w / T. Doubling the clock halves the transfer time of one frame, so the band height halves too, shrinking from half the screen to a few rows. But t_w never reaches zero, so the band never reaches zero. Until the direction problem is solved, that sliver at the top of the screen stays there, just thinner.

??? question "Q6: The module does not bring out the TE pin. What else can I do?"
    Four options, ranked by reliability: poll the current scanline through 0x45 or a vendor-equivalent command and avoid the danger zone; generate a periodic interrupt from a time base derived from the panel refresh rate; complete an atomic full-frame transfer inside one blanking interval; or lower the frame rate and rely on partial updates. The first two are synchronization, the third demands very high bandwidth, and the fourth only makes tearing rare enough to tolerate.

👉 Find more [Display](https://viewedisplay.com)

## Related reading

- [Bringing Up a MIPI Panel: The Full Chain from Power and Reset to DRM Output](mipi-panel-bringup.md)
- [LCD Panel Timing Parameters and MIPI DSI Bandwidth](lcd-panel-timing-parameters.md)
- [MIPI Interfaces Explained: DSI, CSI-2, D-PHY, and C-PHY](mipi-interface-basics.md)

!!! info "Can't find what you need?"
    If you need more products, resources or support, please contact our team:

    [**:material-archive-arrow-down: Knowledge Base**](../../knowledge/tags.md){ .md-button .md-button--primary }
    [**:material-magnify: Products & Solutions**](https://viewedisplay.com/){ .md-button }
    [**:material-email: Contact Support**](mailto:support@viewedisplay.com){ .md-button }
