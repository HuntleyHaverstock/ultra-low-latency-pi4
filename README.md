# 🎸 Ultra-Low Latency NAM on Raspberry Pi 4

This project achieves **>2.7 milliseconds of one-way latency** at 48kHz with a 128-sample buffer on a standard Raspberry Pi 4. It runs the FULL Neural Amp Modeler (NAM) flawlessly alongside heavy studio plugin chains (like Airwindows and Surge XT effects). 

It is completely stable, gig-ready, and stage-worthy.

## 🛡️ License

**Copyright (C) 2026 James Rimes / Armonica Media.**

The configuration scripts, build optimizations, custom kernel configurations, image build process, and other original Project Materials in this repository are licensed under the **GNU General Public License version 3 (GPLv3)**.

You are free to use, modify, and distribute them (or derivatives) in accordance with GPLv3. If you incorporate modifications of these Project Materials into commercial products, you must release those modifications under GPLv3 and provide corresponding source code as required by the license.

- Full GPLv3 text: See the `LICENSE` file in the root of this repository (or https://www.gnu.org/licenses/gpl-3.0.html).
- For questions regarding the Project Materials or configuration scripts: armonicamedia@gmail.com (Attn: James Rimes).

**Bundled / Referenced Third-Party Components** (retain their original licenses):

- **Neural Amp Modeler (NAM)**: MIT License. Free for commercial use with no source code release requirements. See NAM's original license for details.
- **Linux Kernel (with Preempt_RT patches)**: GPLv2. See kernel sources for complete information.
- **Reaper DAW**: NOT INCLUDED. Users must obtain and install their own licensed copy from https://reaper.fm. Reaper is proprietary software subject to its own license.
- **Ardor DAW**: Pre-installed and available as an alternative host. Retains its respective open-source license(s).
- Other system tools (JACK, qjackctl, etc.): Their individual licenses apply.

**Disclaimer**: This project is provided "AS IS", without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, or non-infringement. Use at your own risk—particularly with aggressive overclocking, thermal management, and real-time audio in live or studio settings. The author assumes no liability for hardware damage, audio issues, data loss, or other consequences.

## ⚙️ How It Works (The Secret Sauce)
The extreme performance comes from four major optimization choices:

1. **Aggressive Overclocking**: The CPU is pushed to a max speed of **2000 MHz** for heavy AI lifting, with a minimum base clock locked at **800 MHz** to eliminate power-saving lag spikes. *(Note: Good cooling/heatsinks and active cooling required! Original build tested on a Cana Pro Raspberry Pi 4 4GB RAM kit.)*
2. **Scaled-Back Graphics**: The graphical user interface has been heavily stripped down.
3. **No Hardware Acceleration**: Running on X11 with zero graphics acceleration ensures the CPU dedicates 100% of its power to real-time audio calculation. **HDMI1 works at 1080p; HDMI2 is disabled.**
4. **CNC-Grade Real-Time Kernel**: This build utilizes a heavily optimized `Preempt_RT` Linux kernel originally designed for high-precision CNC machinery.

**Warning**: 2000 MHz operation requires active cooling (fan) and a 5.1V/3A+ power supply. Passive heatsinks are insufficient for sustained audio DSP—thermal throttling will cause dropouts.

## 📦 Zero-Setup Deployment (Clonable)
This image does not include Reaper (or other proprietary software). 

No additional files or complex installation steps are required. Clone or write this image directly to an SD card (minimum 64GB), insert it into a Raspberry Pi 4, and boot into the optimized environment. (Default sudo password: `1qazxsw2` — change it immediately for security.)

## 🚀 Quick Start (Plug & Play Routing)
Once booted, the system supports flexible routing via JACK with either Reaper or Ardor:

1. **Start Audio Routing**: Run `qjackctl` for local interface connections, or start `jackd` for `netjack` over a wired network.
2. **Choose Your DAW**:
   - Install your licensed Reaper copy from https://reaper.fm if preferred.
   - Or launch the pre-installed Ardor.
3. **Load Your Session**: Open your DAW and configure the FX chain.
4. **NAM Integration**: Add NAM to your routing. (Amps: Visit TONE3000.)
5. **Cabinet/IR**: Insert your preferred Impulse Response via ReaVerb (in Reaper) or equivalent in Ardor. (IRs: Visit TONE3000.)

## ⚠️ Known Issue: The "Printer" Bottleneck
The CNC-derived kernel retains CUPS (printing system) callouts. On startup, the system spends \~1.5 minutes resolving phantom printer searches before full boot. (*This is ideal guitar-tuning time.*) 

Do not modify without deep kernel expertise—over 10 hours have already been invested. The \~90-second boot is a worthwhile trade-off for the ultra-low latency.

## 📊 Diversity & Corporate Compliance Statement
This project may not meet standard corporate diversity, inclusion, or representation metrics. The entire development team, engineering department, and quality assurance council consisted of one individual arguing with phantom printer drivers in the moonlight hours. 

If any tech company legal teams seek board approval for this GPLv3 release, you are looking at the board. Inclusion metrics stand at 100% solo-cracker hacker efficiency.
