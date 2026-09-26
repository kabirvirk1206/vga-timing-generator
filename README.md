# vga-timing-generator

640 × 480 @ 60 Hz video from my own SystemVerilog timing logic on a DE10-Lite, out through the board's VGA DAC. Test patterns from the switches and a box moved with the keys.

<!-- photo:start -->
<!-- photo:end -->

<!-- results:start -->
<!-- results:end -->

## How it works

- **Pixel clock.** A PLL turns the 50 MHz board clock into 25.175 MHz. The PLL's `locked` output drives an LED.
- **Timing.** Two nested counters, 800 clocks per line and 525 lines per frame. The vertical counter only steps when the horizontal one wraps. They drive active-low hsync/vsync and a visible-area signal.

  | | Visible | Front porch | Sync | Back porch | Total |
  |---|---|---|---|---|---|
  | Horizontal (clocks) | 640 | 16 | 96 | 48 | 800 |
  | Vertical (lines) | 480 | 10 | 2 | 33 | 525 |

- **Patterns.** Colour bars, grid, gradient and checkerboard, picked with the switches.
- **Moving box.** KEY0/KEY1 move it. The position updates once per frame on vsync, so there's no tearing.
- The timing core is parameterized, so other resolutions drop in. It was also the warm-up for the clock and timing work in my [fpga-logic-analyzer](https://github.com/kabirvirk1206/fpga-logic-analyzer).

## Hardware

| Part | Notes |
|---|---|
| Terasic DE10-Lite | built-in 4-bit-per-colour VGA DAC |
| VGA cable + monitor | or an active VGA-to-HDMI adapter |
| Logic analyzer | hsync/vsync timing |

## Build and run

Toolchain: Quartus Prime Lite, Timing Analyzer, cocotb + Icarus Verilog.

```bash
cd tb && make          # cocotb tests
```

Open the Quartus project, compile, program over USB-Blaster. Pin assignments are from the DE10-Lite manual's VGA table.

## Verification

- cocotb: 800 clocks between hsync pulses, 525 lines between vsync pulses, correct sync widths.
- Timing closed with an `.sdc` (50 MHz clock + derived PLL clocks); Fmax from Timing Analyzer.
- Logic analyzer on hsync/vsync for line and frame period.

## Photos and captures

<!-- monitor with test patterns, analyzer capture, moving box -->

## Repo layout

```
rtl/          SystemVerilog
tb/           cocotb testbenches
constraints/  .sdc and pin assignments
docs/         photos, analyzer captures
```
