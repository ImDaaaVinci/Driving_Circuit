# Ultrasound Driver Architecture — Problem Evaluation (Design Flow Notes)

**Goal:** 500 kHz–1 MHz burst-capable driver, controllable amplitude, ~150 Vpp at transducer, sine-like drive preferred.  
**Constraints:** Start with **bench HV**. End-state **USB‑C PD**. Amplitude **does not need to change instantaneously**; OK to “wait until steady state then fire”.

---

## 0) Requirements checklist (what “done” looks like)

### Waveform & timing
- Frequency range: **500 kHz to 1 MHz**
- Burst control:
  - `N_CYCLES` (cycles per burst)
  - `PRF` (pulse repetition frequency)
  - Trigger mode (single burst on command) + Loop mode
- Gating: output must be **fully off** outside bursts

### Amplitude
- Target output: **~150 Vpp** at transducer node (with matching module later)
- Fine amplitude “step size” desired
- OK if amplitude changes slowly; can **wait for HV settle** before firing

### Safety & robustness
- Avoid burning power channels
- Clamps/snubbers where spikes occur
- Interlocks (“don’t fire unless HV is ready”)

---

## 1) Solution A — HV_BUS + Half-Bridge + Resonant Shaping (Recommended)

### What it is
- Generate a DC **HV_BUS** (bench now; adjustable converter later).
- Use a **half-bridge MOSFET stage** to switch the bus at the carrier frequency during bursts.
- Use resonant/matching (separate module later) to make the transducer node **sine-like**.

### What it solves well
- **Efficiency** (especially important at high duty, up to 50%).
- **Scales to 150 Vpp** reliably.
- **Burst gating is clean** (via driver enable or PWM gating).
- **Amplitude control is clean** (change HV_BUS setpoint).
- Works naturally with “HV steady state then fire”.

### Main problems / failure modes
1. **Switching layout sensitivity**
   - Large di/dt loops cause ringing/spikes → MOSFET stress.
2. **MOSFET switching loss at 1 MHz**
   - High gate charge / slow devices overheat.
3. **Gate driver limitations**
   - Not all half-bridge drivers behave well at 1 MHz.
4. **Overvoltage spikes**
   - Leakage inductance + wiring → drain spikes, avalanche.
5. **Frequency dependence**
   - With matching module removed, transducer load changes with frequency → output changes.

### Mitigations / design rules
- Gate with **driver enable** (preferred) rather than toggling HV converter.
- Use **tight power loop** (driver–MOSFET–decoupling) + local HV decoupling.
- Choose **low-Qg MOSFETs**, adequate Vds margin (commonly ≥200 V).
- Add **snubber/TVS** at the right node (often SW_NODE/MOSFET drains).
- Add **HV sense** + interlock:
  - Fire only when HV within tolerance for dwell time.
  - Optional abort if HV droops below threshold mid-burst.
- Calibrate amplitude vs frequency using a lookup table (later).

### Amplitude step size
- **Very fine** if HV setpoint is driven by a DAC/PWM-to-DC.
- With bench supply: coarse HV knob + fine “dose” control (cycles/PRF).

### Best fit with your constraints
✅ **Best overall** given “sine preferred”, 150 Vpp, and up to 50% duty.

---

## 2) Solution B — Push-Pull MOSFETs + Center-Tapped Transformer + Resonant Secondary

### What it is
- Drive a center-tapped primary from a lower DC bus (e.g., 12–24 V).
- Transformer steps up to high voltage.
- Resonance/matching at the secondary makes output sine-like.

### What it solves well
- **High efficiency**, potentially smaller HV converter burden.
- Transformer provides **voltage gain** without high HV_BUS.
- Good for compactness if transformer is well designed.

### Main problems / failure modes
1. **Transformer design is non-trivial at 500 kHz–1 MHz**
   - Core saturation (volt-seconds), insufficient magnetizing inductance.
2. **Leakage inductance spikes**
   - Drain spikes kill MOSFETs if snubbing/clamping is poor.
3. **Requires complementary drive + dead-time**
   - If both MOSFETs conduct → shoot-through → instant failure.
4. **Amplitude control is less direct**
   - Usually via bus voltage, burst parameters, or pulse density.

### Mitigations / design rules
- Use a PWM peripheral that can generate **complementary outputs + dead-time**.
- Transformer: ensure enough primary turns; check flux and magnetizing current.
- Snubbers/clamps across primary halves or MOSFET drains.
- Start at low bus voltage; validate waveforms into dummy load first.

### Amplitude step size
- Good if bus voltage adjustable; otherwise use dose/pulse-density.

### Fit with your constraints
⚠️ Good long-term, but **harder to get right** quickly than half-bridge HV_BUS.

---

## 3) Solution C — Linear HV Follower (OPA455 / BJT emitter follower style)

### What it is
- Create a low-voltage sine (DDS or filtered), scale amplitude in analog,
  then use HV rail + BJT/linear stage to “follow” the waveform into the load.

### What it solves well
- Very intuitive “what you generate is what you output”.
- Easy to implement **arbitrary pulse envelopes** (ramps, windows, shaped bursts).

### Main problems / failure modes
1. **Inefficiency and heat**
   - At higher duty (e.g., up to 50%), power dissipation is large.
2. **Stability at 500 kHz–1 MHz**
   - Op-amp + BJT + capacitive load can oscillate.
3. **Not ideal for 150 Vpp continuous-ish operation**
   - Thermal design becomes hard; channels can burn.

### Mitigations / design rules
- Only use for **low duty** or early proof-of-concept.
- Add compensation, isolation resistors, careful grounding.
- Heatsinking and thermal monitoring.

### Amplitude step size
- Excellent (analog gain control), but you pay with heat/complexity.

### Fit with your constraints
❌ Not recommended as the main architecture if you want up to 50% duty and 150 Vpp.

---

## 4) Solution D — “All-digital” amplitude via burst/dose control (no HV adjustment)

### What it is
- Keep HV constant.
- Change delivered energy by changing:
  - `N_CYCLES`, PRF, duty window
  - pulse-density modulation

### What it solves well
- Extremely fine “step size” (digital resolution).
- No need for an adjustable HV converter.

### Main problems / limitations
- Peak amplitude doesn’t change much (it’s “dose”, not true amplitude).
- Can introduce spectral sidebands (PDM).

### Fit with your constraints
✅ Great as **secondary knob** and for bench-testing.
⚠️ Not a replacement if you truly need peak amplitude control.

---

## 5) Recommended design flow (to keep your mind tidy)

### Phase 1 — Prove timing and gating (no HV)
- Use ESP32 to generate 500 kHz–1 MHz carrier and burst timing.
- Verify burst length in cycles and PRF with scope.
- Verify “OFF really means OFF” (driver enable gating).

### Phase 2 — Prove power switching at low voltage
- Half-bridge at 12–24 V into a dummy capacitive load.
- Confirm no overheating, no shoot-through, clean switching.

### Phase 3 — Add HV sense + “HV settled then fire” logic
- Add HV divider to ADC/comparator.
- Implement dwell-based HV_OK check.

### Phase 4 — Raise HV with bench supply
- Step HV_BUS: 30 → 60 → 90 → 100 V with current limit.
- Add snubbers/TVS based on observed ringing.

### Phase 5 — Matching module per transducer
- Plug-in matching/resonant module tuned per transducer.
- Build amplitude vs frequency calibration table.

### Phase 6 — Replace bench HV with USB‑C PD + adjustable HV converter
- Add PD trigger (12–20 V) → HV converter.
- Use DAC/PWM-to-DC for fine HV step control.
- Reuse same HV_OK interlock.

---

## 6) Summary choice

### Best primary architecture
✅ **HV_BUS + Half-Bridge + Resonant shaping**

### Best amplitude strategy (given “not instantaneous needed”)
- **Primary:** adjust **HV_BUS setpoint** (fine steps via DAC/PWM)
- **Secondary:** `N_CYCLES` / PRF dose control
- **Safety:** fire only after **HV_OK stable** (software + optional hardware AND)

---
