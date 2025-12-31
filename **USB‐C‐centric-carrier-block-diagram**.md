Below is a **USB-C-centric carrier block diagram** you can build around a SOM (Compute Module / SMARC / COM Express), plus an explanation of:

* **USB host vs dual-role**
* **STM32 direct-USB vs “bridged through Linux”**
  so you can choose cleanly.

---

## 1) USB-C-centric carrier block diagram (high level)

### A. Your handheld as a **USB-C device** (plug into a PC for power + data)

This is the “instrument” model: plug into laptop/plant PC and it shows up as serial + network + storage.

```
             ┌──────────────────────────────────────────┐
USB-C Port ──┤ USB-C Receptacle                          │
             │  • CC/PD Controller (Sink)                │
             │  • ESD protection                          │
             └───────┬───────────────────────────────────┘
                     │
             ┌───────▼────────┐
             │ Power Path Mgmt │  (battery + USB-C PD)
             │  • Charger      │
             │  • Fuel gauge   │
             │  • 5V/3.3V regs │
             └───────┬────────┘
                     │
                     │  (USB 2.0 data lines)
             ┌───────▼───────────────────────────────┐
             │ Linux Compute (SOM)                    │
             │  • USB Device Controller (gadget)      │
             │  • Runs Django/UI/heatmaps             │
             │  • Local DB + cloud sync (Wi-Fi)       │
             └───────┬───────────────────────────────┘
                     │
         ┌───────────┴───────────┐
         │                       │
 ┌───────▼───────┐       ┌───────▼─────────┐
 │ STM32H7        │       │ Display/Touch   │
 │  • HV timing   │       │ (DSI/eDP/HDMI)  │
 │  • ADC capture │       └─────────────────┘
 │  • Preprocess  │
 └───────┬───────┘
         │
 ┌───────▼───────────────────────────┐
 │ Ultrasonic Front End              │
 │  • Pulser + T/R + Amp + ADC       │
 │  • Transducer connector           │
 └───────────────────────────────────┘
```

**What the outside world sees:** one USB-C port.
**What it can appear as on the host PC:**

* **USB serial** (control, debug)
* **USB Ethernet** (fast data + web UI)
* **USB mass storage** (export logs)
  All over a single cable.

---

### B. Your handheld as a **USB-C host** (plug in accessories)

This is the “tablet” model: your device powers/hosts USB peripherals like LTE dongle, USB storage, keyboard, etc.

```
USB-C Port (Host) → 5V VBUS out → USB peripherals
                     |
                 USB Host controller on SOM
```

Typically you’d still keep another internal or sealed connector for service/debug.

---

### C. **Dual-Role USB-C** (DRP): device mode *or* host mode depending on what you plug in

This is the most flexible, but adds complexity and power edge cases.

---

## 2) USB Host vs Dual-Role (DRP) explained

### USB **Host**

* Your handheld is “the computer.”
* It **provides 5V** on VBUS to power devices (flash drive, LTE modem).
* It enumerates peripherals.

**Pros**

* Works like a normal PC USB port
* Easy to use accessories

**Cons**

* Battery hit (you’re powering external things)
* More power-path complexity (VBUS sourcing + protection)
* Not what you want if your primary goal is “one-cable instrument to a PC”

---

### USB **Device**

* Your handheld behaves like a peripheral.
* The *other* computer powers it (or at least is the host).
* Your handheld enumerates as serial/network/storage.

**Pros**

* Perfect for “single USB-C port instrument”
* Simplifies user workflow: plug into PC → data shows up
* Lower power complexity (mostly PD sink)

**Cons**

* Harder to attach USB peripherals directly (unless you add a second port or hub internally)

---

### USB **Dual-Role / DRP**

* The port can be host or device.
* Decided by cable/orientation/CC logic and OS support.

**Pros**

* Flexibility: sometimes you’re a device, sometimes a host

**Cons (real-world)**

* More “gotchas” (what happens when charging + hosting?)
* More validation effort
* Can complicate enclosure IO and user expectations

✅ **Recommendation for your first build:**
**Start as USB-C Device (PD sink)**. It matches your “one port” goal and minimizes complexity. You can add DRP later if needed.

---

## 3) STM32 “Direct USB” vs “Bridged through Linux” (which is better?)

You have two clean patterns:

---

### Option 1 — **STM32 Direct USB to the outside world**

STM32 connects to the external USB-C port (either directly or via USB switch/hub).

**What this looks like**

* PC ↔ (USB) ↔ STM32
* Linux compute is separate (or not involved in raw capture)

**Pros**

* Extremely reliable, deterministic acquisition
* STM32 can implement:

  * USB CDC (serial)
  * USB bulk endpoints (high throughput)
* Great for firmware update / DFU

**Cons**

* Your Linux compute (SOM) becomes “secondary” unless you also connect it
* If you want the handheld to run standalone UI/heatmaps, you still need STM32 ↔ SOM internal link
* Harder to present one unified “device” interface (you might see *two* devices on a PC)

**Best when**

* You want the handheld to behave like a *probe* for an external PC
* Or you want bulletproof capture independent of Linux timing

---

### Option 2 — **STM32 bridged through Linux (SOM is the USB device to the outside)**

STM32 connects internally to SOM (UART/SPI/USB-internal). The SOM presents the one external USB-C device.

**What this looks like**

* STM32 ↔ (UART/SPI/USB internal) ↔ SOM ↔ (USB-C device) ↔ PC

**Pros**

* Cleanest “single USB-C” user experience
* SOM can present a **composite USB gadget**:

  * Ethernet (RNDIS/ECM) for web UI + fast data
  * Mass storage for exports
  * Serial for debug
* Your Django/UI/heatmaps run *on the handheld*, independent of host PC
* Easy cloud sync using SOM Wi-Fi

**Cons**

* You must design a robust internal protocol and buffering so Linux hiccups don’t drop capture
* Slightly more software plumbing

**Best when**

* You want a true **standalone handheld instrument**
* And USB-C is mainly for charging + syncing/exporting

✅ **Recommendation for your goal (handheld with heatmaps + TDB + cloud):**
**Bridge through Linux** (Option 2), while keeping STM32 able to expose USB for *service/debug* on an internal header or second sealed port if you want.

---

## 4) Decision cheat-sheet

### If you want…

* **“Plug into a PC and it just appears as an instrument + web UI + storage”**
  → **USB-C Device (PD sink) + Linux-bridged STM32**

* **“Use it mostly standalone, USB-C is for charging/sync only”**
  → **USB-C Device (PD sink) + Linux-bridged STM32** (same answer)

* **“Attach USB peripherals (LTE dongle, flash drive) directly to handheld”**
  → Add **second USB-C host port**, or move to **DRP** later

* **“Absolute minimal latency and Linux never touches acquisition”**
  → STM32 direct USB (plus internal link to SOM if you still want UI)

---

## 5) My recommended “v1 architecture” for you

Given your priorities (compact, single cable, reliable, future-proof):

1. **USB-C as PD sink + USB device (gadget) on the SOM**
2. **STM32 ↔ SOM internal link** (UART initially; SPI later if needed)
3. SOM exposes a **composite gadget**:

   * **USB Ethernet** (fast + convenient)
   * **USB serial** (control/debug)
   * Optional **USB mass storage** (exports)

That gives you a *professional instrument feel* and keeps the STM32 deterministic.

---

If you tell me which compute path you’re taking for the SOM side (e.g., **Pi 5 now + later Compute Module**, or **Compute Module directly**), I’ll turn this into a **more detailed block diagram including specific chips** (PD controller, power-path controller, hub/switch choices) without overcommitting to any one vendor yet.
