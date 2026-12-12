Use these ATM90E36A settings with **IPEM Plus** and the standard IPEM/EPEM **YHDC SCT-013-000, 100 A / 50 mA** current-output clamp. Start with the board’s CT input configuration.

[CT Clamps](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [Current and Power Monitoring](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring)

## FliX and FLEX reference defaults

The values below were extracted from DitroniX’s **FliX Lite Development Code for IPEM Plus** profile in `include/Hardware.h`. Use the branch for your metering chip and the frequency and wiring of your fixture. Calibration values depend on the installed CT, input burden and voltage transformer. [Firmware code and examples](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware/tree/main/Code/FliX%20Lite%20Development%20Code%20for%20IPEM%20Plus)

<table width="100%">
<thead><tr><th width="340">Configuration field</th><th width="660">Source value</th></tr></thead>
<tbody>
<tr><td><code>LineFreq</code> → <code>MMode0</code> (0x33)</td><td>389 (<code>0x0185</code>) in the 50 Hz example, with integration off. This is a mode word, not a plain frequency value.</td></tr>
<tr><td><code>PGAGain</code> → <code>MMode1</code> (0x34)</td><td><code>0x5555</code> in the source, 2× analogue and 2× current digital gain.</td></tr>
<tr><td><code>CurrentGainCT1</code> → <code>IgainA</code> (0x62)</td><td>33,500 (0x82DC); the same starting coefficient is used for the three phase inputs and sampled neutral in the profile.</td></tr>
<tr><td><code>VoltageGain1</code></td><td>20,200 (0x4EE8); calibrate for the installed voltage sensor.</td></tr>
</tbody>
</table>

The ATM90E36A reference `MMode1 = 0x5555` sets 2× analogue gain on the ADC channels and 2× digital gain on the current channels. For an I1-only 4× analogue example, use `0x5556`. The current digital gain stays at 2×. [ATM90E36A configuration registers](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=59)

## Full-range current readout

The FliX/FLEX example getter divides the unsigned upper `IrmsA` (`0xDD`) word by 1,000. That word can hold **65,535 counts**, so a 1× application readout calibrated in primary amperes has a **65.535 A reporting ceiling**. For **0–100 A**, target **50,000 counts at 100 A** and multiply the driver's reading by **2.0** once in the application. Its displayed step is 2 mA per count. The clamp and ADC still have to remain linear at the intended endpoint. [Current RMS register format](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=76)

Use these starting values only if the baseline `Igain` of **33,500 (0x82DC)** was calibrated on this channel at the example **2× analogue gain**. If the baseline differs, use the calibrated value in the calculation. The 50 A and 20 A examples double the CT1 analogue gain to 4× and target the same 50,000 register counts at their selected endpoints.

<table width="100%">
<thead><tr><th width="150">CT1 range</th><th width="210"><code>MMode1</code> example</th><th width="230">Starting <code>IgainA</code></th><th width="185">Display multiplier</th><th width="225">Target at range top</th></tr></thead>
<tbody>
<tr><td>0–100 A</td><td><code>0x5555</code> (2×)</td><td>16,750 (0x416E)</td><td>2.0</td><td>50,000 counts</td></tr>
<tr><td>0–50 A</td><td><code>0x5556</code> (4× on I1)</td><td>16,750 (0x416E)</td><td>1.0</td><td>50,000 counts</td></tr>
<tr><td>0–20 A</td><td><code>0x5556</code> (4× on I1)</td><td>41,875 (0xA393)</td><td>0.4</td><td>50,000 counts</td></tr>
</tbody>
</table>

### Applying the settings

For example, in `include/Hardware.h`, the 0–100 A setup uses:

```cpp
unsigned short PGAGain = 0x5555;
unsigned short CurrentGainCT1 = 0x416E;
```

Use the table row for 50 A or 20 A instead when working at those ranges. Replace the existing declarations in the active device branch. Preserve the other channels’ fields when the firmware already uses a different gain word. Use one scale factor at the display or telemetry readout, after the driver has converted the register to amperes:

```cpp
constexpr double currentScaleCT1 = 2.0;  // Select 2.0, 1.0, or 0.4 from the table.
double primaryAmps = meter.GetLineCurrentCT1() * currentScaleCT1;
```

Here `meter` is the instance for the selected IC. Apply equivalent scaling in the host application if it reads the registers directly. Keep power and energy calibration separate.

## High-current CT clamps (100–500 A)

Use a **50 mA current-output CT** rated for the expected primary current. Each row below uses a different CT primary rating with the same 50 mA secondary rating. In standard CT mode, **50 mA RMS** produces about **240 mV RMS** across the **4.8 Ω burden** on the reviewed input circuit.

Use **2× analogue PGA** and calibrate first with the standard reference CT. The estimates below assume **33,500 (0x82DC)** was calibrated with the **100 A / 50 mA** reference on the same channel, with the same burden and gain settings. The ATM90E36A example uses `MMode1 = 0x5555` for 2× analogue gain and 2× current digital gain.

<table width="100%">
  <thead><tr><th width="130">Primary range</th><th width="155">CT rating</th><th width="160">Current ratio</th><th width="195">Starting <code>IgainA</code></th><th width="160">Display multiplier</th><th width="200">Target <code>IrmsA</code> at rated current</th></tr></thead>
  <tbody>
    <tr><td>0–100 A</td><td>100 A / 50 mA</td><td>2,000:1</td><td>16,750 (<code>0x416E</code>)</td><td>2×</td><td>50,000</td></tr>
    <tr><td>0–200 A</td><td>200 A / 50 mA</td><td>4,000:1</td><td>16,750 (<code>0x416E</code>)</td><td>4×</td><td>50,000</td></tr>
    <tr><td>0–300 A</td><td>300 A / 50 mA</td><td>6,000:1</td><td>16,750 (<code>0x416E</code>)</td><td>6×</td><td>50,000</td></tr>
    <tr><td>0–400 A</td><td>400 A / 50 mA</td><td>8,000:1</td><td>16,750 (<code>0x416E</code>)</td><td>8×</td><td>50,000</td></tr>
    <tr><td>0–500 A</td><td>500 A / 50 mA</td><td>10,000:1</td><td>16,750 (<code>0x416E</code>)</td><td>10×</td><td>50,000</td></tr>
  </tbody>
</table>

The table targets **50,000 counts** (50.000 A in the register-derived driver reading) at the top of each range. Apply the multiplier once in the current readout. For example, a **400 A / 50 mA** CT at **200 A** supplies **25 mA**, targets **25,000 counts**, and displays **200 A** after multiplying **25.000 by 8**.

If your calibrated 100 A / 50 mA reference coefficient differs, start with **half that coefficient** for these 50 mA examples. Verify several points against a reference meter. The display scaling provides register headroom. Verify CT and ADC linearity separately, and calibrate power and energy for the sensor and range in use. [High-current clamp selection](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps#high-current-ct-clamps-100500-a)

## Raw Rogowski coil example

Select the burden-free input path described in the [Rogowski guide](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils#wiring-and-input-design). Enable the raw-coil integrator by setting **`MMode0.didtEn` (bit 10)**. For example, setting that bit in the 50 Hz configuration word `0x0185` gives `0x0585`. Preserve the actual wiring and frequency fields. The integrator applies to the IC, so use an appropriate signal path if mixing sensor types. For a coil with an external integrator, use compatible voltage input and leave the IC integrator off. Calibrate each coil against a reference current. [ATM90E36A metering method](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=58)

## Bench checks

1. Use the [board’s CT or Rogowski setup](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring) and an isolated low-voltage AC current loop. Pass the conductor through the sensor in one direction and keep the return outside. Five passes carrying 10 A give 50 A equivalent primary current.
2. Compare the reference and meter at zero, a low point, and the chosen endpoint. At the endpoint, the range-specific examples target **50,000 raw counts**, which becomes 100 A, 50 A or 20 A after scaling.
3. Adjust the current calibration below clipping using `new Igain = old Igain × reference amps ÷ displayed amps`. Repeat the sweep. If tracking breaks down, inspect for CT saturation, input clipping and register limits separately. A calculation gives starting values. The bench sweep establishes the usable range.

[FliX and FLEX source documentation](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware/tree/main/Code)
