# EZ1 UART protocol

Between the ESP32-C2 (communication board) and the TI C2000 DSP (the actual
inverter). 57600 baud 8N1, ESP TX = GPIO2, RX = GPIO1.

Everything here was taken from the vendor DCM firmware (EZ1 1.7.0, Jul 2025,
and 1.3.17.0, Mar 2026; the parts below are identical in both). "Inferred"
marks the places where the code shows *where* a value is but not exactly what
it means.

## Frame

```
FB FB <len> <data[len]> <chk_hi> <chk_lo> FE FE
```

`chk` = 16-bit sum of `len` and all data bytes. All values are big-endian.

Requests are always 13 bytes (`len` = 6):

```
FB FB 06 <cmd> <sub> 00 00 <val_hi> <val_lo> <chk_hi> <chk_lo> FE FE
```

| Request | Frame | Reply |
|---|---|---|
| Status | `FB FB 06 BB 00 00 00 00 00 00 C1 FE FE` | 99 bytes, cmd `BB` |
| Parameters 1 (grid protection, on/off) | `FB FB 06 DD 00 00 00 00 00 00 E3 FE FE` | 99 bytes, cmd `DD`, sub `DD` |
| Parameters 2 (rated power, derating) | `FB FB 06 DE 00 00 00 00 00 00 E4 FE FE` | 99 bytes, cmd `DD`, sub `DE` |
| Parameters 3 | `FB FB 06 D9 00 00 00 00 00 00 DF FE FE` | 99 bytes, cmd `DD`, sub `D9` |
| Model / version | `FB FB 06 DC 00 00 00 00 00 00 E2 FE FE` | 17 bytes, cmd `DD`, sub `DC` |
| Write (power limit etc.) | `FB FB 06 AA <order> 00 00 <hi> <lo> ...` | 13 bytes, cmd `DE` |
| On | `FB FB 06 C1 00 00 00 00 00 00 C7 FE FE` | 13 bytes, cmd `DE` |
| Off | `FB FB 06 C2 00 00 00 00 00 00 C8 FE FE` | 13 bytes, cmd `DE` |

The vendor firmware retries a write up to 3 times when the `DE` reply is
missing, and does not verify the checksum of `DD` replies.

Offsets below are into `p = &frame[4]` (the byte after the command).

## Status reply (0xBB)

| Offset | Value | Conversion |
|---|---|---|
| p[1] | Device type | `0x20` on the EZ1-M |
| p[2..5] | DSP firmware version | `u16(2) * 1000 + u16(4)`, e.g. 5642 |
| p[11..15] | Alarm bits | see [Alarms](#alarms) |
| p[16..17] | CH1 DC voltage | × 0.02016 V |
| p[18..19] | CH2 DC voltage | × 0.02016 V |
| p[20..21] | CH1 DC current | × 0.0117 A |
| p[22..23] | CH2 DC current | × 0.0117 A |
| p[24..25] | Grid voltage | × 0.268 V |
| p[26..27] | Grid frequency | × 0.01 Hz |
| p[28..29] | Run time since DSP start | s |
| p[30..31] | AC active power | W |
| p[32..33] | Reactive power | signed, var |
| p[36..37] | DC bus voltage | × 0.32267 V |
| p[38..39] | Temperature | 10 kΩ NTC, see [Temperature](#temperature) |
| p[40..43] | CH1 energy since DSP start | × 1.674e-8 kWh |
| p[44..47] | CH2 energy since DSP start | × 1.674e-8 kWh |
| p[48] | State | 0 producing, 2 standby, 3 ramping (observed, not used by vendor code) |
| p[50..51] | Power-limit setpoint | inverse of the [power formula](#power-limit) |
| p[57..58] | Effective output target | × 0.06027, then inverse power formula (inferred, 1.3.17 only) |

The vendor app shows per-channel power as `V × I × 0.925` and energy as
`raw × 1.674e-8 × 0.925`: 0.925 is a flat DC→AC efficiency estimate, not a
measurement. Apparent power is `√(P² + Q²)`.

### Temperature

```
R = (4095 / raw - 1) * 10000
T = 1e7 / (8208.56 + 2637.38 * ln R + 1.33 * ln³ R) - 273.15   [°C]
```

(Steinhart-Hart, A = 8.20856e-4, B = 2.63738e-4, C = 1.33e-7.)

### Alarms

| Bit | Vendor name | Meaning |
|---|---|---|
| p[11] bit 0 | `isce1` | DC input 1 short circuit |
| p[11] bit 1 | `isce2` | DC input 2 short circuit |
| p[11] bit 2 | `og` | Off-grid |
| p[11] bits 3–4, p[12..15] | – | Reported to the cloud as a 48-character code string; names are resolved server-side and not in the firmware |

Two more alarms are computed on the ESP side:

- `oe` (output fault): status bit p[13].4 set for more than 29 polls (with at
  most 2 polls in a row without it) while both channels deliver ≤ 29 W.
- `nc` (no communication): the status poll gets no valid reply.

## Power limit

Order `0xE1`, value = 16-bit raw:

```
raw = round((5e-5·W² + 1.0008·W + 18.058) · 4247.88134 / 256)      W = 30..800
```

`raw = 0` sets 0 W (vendor "meter control 0 W"). The readback at p[50..51]
inverts this:

```
t = raw · 256 / 4247.88134
W = (√(1.0016006 − 0.0002 · (18.058 − t)) − 1.0008) / 1e-4
```

The factory "no limit" setpoint decodes above 800 W; clamp it. 4247.88134/256 ≈
16.59 = 1 / 0.06027: the setpoint is a DC-side power in the DSP's internal unit,
and the quadratic is the vendor's loss model.

If the 3rd character of the device ID is `1`, the vendor multiplies raw by an
extra 1.82 (1.7.0) or 2 (1.3.17) and defaults the maximum to 500 W. Device IDs
like `E07…` use the formula above.

## Parameters 1 (0xDD / 0xDD)

| Offset | Vendor key | Name | Conversion |
|---|---|---|---|
| p[1..2] | AI / IR | over_voltage_fast | × 0.268 V |
| p[3..4] | AH / IT | under_voltage_fast | × 0.268 V |
| p[5..6] | AD / IU | over_voltage_slow | × 0.268 V |
| p[7..8] | AQ / IV | under_voltage_stage_2 | × 0.268 V |
| p[9..10] | AY / IW | over_voltage_slow_90 | × 0.268 V |
| p[11..12] | AC / IX | under_voltage_slow | × 0.268 V |
| p[13..14] | BA / IY | Over_Voltage_stage3 | × 0.268 V |
| p[15..16] | AZ / IZ | under_voltage_slow_90 | × 0.268 V |
| p[17..18] | AK | over_frequency_fast | × 0.01 Hz |
| p[19..20] | AJ | under_frequency_fast | × 0.01 Hz |
| p[21..22] | AF | over_frequency_slow | × 0.01 Hz |
| p[23..24] | AE | under_frequency_slow | × 0.01 Hz |
| p[25..26] | BM | Tvmaxm_HHH | × 0.01 s |
| p[27..28] | BL | Tvmaxm_LLL | × 0.01 s |
| p[29..30] | BC | Over_Voltage1_clearance_time | × 0.01 s |
| p[31..32] | BB | Under_Voltage1_clearance_time | × 0.01 s |
| p[33..34] | BE | Over_Voltage2_clearance_time | × 0.01 s |
| p[35..36] | BD | Under_Voltage2_clearance_time | × 0.01 s |
| p[37..38] | BG | Over_Voltage3_clearance_time | × 0.01 s |
| p[39..40] | BF | Under_Voltage3_clearance_time | × 0.01 s |
| p[41..43] | BI | Over_Frequency1_clearance_time | 24-bit × 0.01 s |
| p[44..46] | BH | Under_Frequency1_clearance_time | 24-bit × 0.01 s |
| p[49..50] | BS / JD | Start_over_voltage | × 0.268 V |
| p[51..52] | BR / JC | Start_under_voltage | × 0.268 V |
| p[53..54] | BU | Start_over_frequency | × 0.01 Hz |
| p[55..56] | BT | Start_under_frequency | × 0.01 Hz |
| p[57..58] | AS | start_time | s |
| p[61..62] | BO / JB | Reconnection_over_voltage | × 0.268 V |
| p[63..64] | BN / JA | Reconnection_under_voltage | × 0.268 V |
| p[65..66] | BQ | Reconnection_over_frequency | × 0.01 Hz |
| p[67..68] | BP | Reconnection_under_frequency | × 0.01 Hz |
| p[69..70] | AG | grid_recovery_time | × 0.02 s |
| p[73] bits 7–6 | AT | GFDI status | raw |
| p[73] bits 5–4 | AU | On/off | `1` = on |
| p[73] bits 3–2 | AV | IRD status | raw |
| p[73] bits 1–0 | ER | – | raw |
| p[76..78] | BK | Over_Frequency2_clearance_time | 24-bit × 0.01 s |
| p[79..81] | BJ | Under_Frequency2_clearance_time | 24-bit × 0.01 s |

p[59..60] (CR), p[71..72] (CS), p[74] (ES), p[75] (ET), p[82..86] (GA, GB,
GC) are read by the vendor but not named.

## Parameters 2 (0xDD / 0xDE)

| Offset | Vendor key | Name | Conversion |
|---|---|---|---|
| p[1] bits 3–2 | CM | relay_protect | raw |
| p[2] bits 1–0 | CK | Ride_Through_mode_set | raw |
| p[3..4] | DA | Rated_power | × 0.06027 |
| p[5] | CV | Over_frequency_Watt_set | raw |
| p[8..9] | CC | Over_frequency_Watt_High_set | × 0.01 Hz |
| p[10..11] | CB | Over_frequency_Watt_Low_set | × 0.01 Hz |
| p[18] | CU | Over_voltage_Watt_set | raw |
| p[19..20] | CD / JE | Over_voltage_power_limit_over_voltage | × 0.268 V |
| p[21..22] | CE / JF | Over_voltage_power_limit_start_voltage | × 0.268 V |
| p[45..46] | BV | Over_Bus_voltage | × 0.32267 V |
| p[47..48] | BW | Under_Bus_voltage | × 0.32267 V |
| p[49..50] | AB | min10_Over_average_voltage | × 0.268 V |
| p[51..52] | BZ | Over_temperature_protect_set | NTC → °C |
| p[54..55] | BX | Over_temperature_Watt_temp_set | NTC → °C |
| p[56..57] | BY | Over_temperature_Watt_set | × 0.06027 |
| p[60] | CW | Under_frequency_Watt_set | raw |

## Model reply (0xDD / 0xDC)

17-byte frame. `p[1]` model, `u16(2) * 1000 + u16(5)` version, `p[7]` update code.

## Writes

Order + value via the `AA` frame (`val` in the last two data bytes):

| Order | Value | Effect |
|---|---|---|
| `E1` | raw | Power limit (see above) |
| `44` | 3 | Clear GFDI fault |
| `43` | 0..3 | IRD mode |
| others | – | Grid-protection settings. Don't: they are part of the VDE-AR-N 4105 certification. |

## DSP firmware

The DCM updates the DSP over the same UART (start packet, numbered chunks,
resend of lost packets, CRC). DSP images end in a 7-byte trailer
(`update code, device type, …, CRC-16/CCITT`); the CRC over the whole file is 0.
Current image: `DS3_280025_20250703_Rev1_V5_T642` (version 5642, device type
`0x20`). Not implemented here: a failed DSP flash can't be recovered from the
ESP side.
