# 🎸 Ultra-Low Latency NAM on Raspberry Pi 4
This project achieves **>2.7 milliseconds of one-way latency** at 48k with a 128 sample buffer on a standard Raspberry Pi 4. It runs the FULL Neural Amp Modeler (NAM) flawlessly alongside heavy studio plugin chains (like Airwindows and Surge XT effects). 
It is completely stable, gig-ready, and stage-worthy.
## 🛡️ License
This project is licensed under the **GNU General Public License v3.0 (GPLv3)**. 
* **Open Source**: Free to use, modify, and share for personal use.
* **Commercial Warning**: Corporate legal teams beware. If you use this code in a commercial product, you are legally required to open-source your entire product's software stack. Contact me directly for private commercial licensing inquiries.
armonicamedia@gmail.com  attn:James Rimes
## ⚙️ How It Works (The Secret Sauce)
The extreme performance comes from four major optimization choices:
1. **Aggressive Overclocking**: The CPU is pushed to a max speed of **2000 MHz** for heavy AI lifting, with a minimum base clock locked at **800 MHz** to eliminate power-saving lag spikes. *(Note: Good cooling/heatsinks required!)*
*(The Original build is on a Cana Pro Raspberry Pi4 4gb ram Kit)*
2. **Scaled-Back Graphics**: The graphical user interface has been heavily stripped down.
3. **No Hardware Acceleration**: Running on X11 with zero graphics acceleration ensures the CPU puts 100% of its power into real-time audio calculation instead of visuals. **HDMI1 still works  @1080 **HDMI2 is disabled 
4. **CNC-Grade Real-Time Kernel**: This build utilizes a heavily optimized `Preempt_RT` Linux kernel originally designed for high-precision CNC machinery. 
## 📦 Zero-Setup Deployment (Clonable)
This project requires **no additional files or installation steps**. You can literally clone this image directly onto an SD (minimum 64gb card), pop it into another Raspberry Pi 4, and boot straight into the optimized environment. (the generic sudo password is 1qazxsw2)
## 🚀 Quick Start (Plug & Play Routing)
Once the system boots up, it is fully plug-and-play using JACK and Reaper:
1. **Start Audio Routing**: Run `qjackctl` in the terminal for local audio interface connections, or start `jackd` if you are using `netjack` over a wired network. (Bluetooth is GONE** you should be able to configure a USB Bluetooth setup if needed)
2. **Open Reaper**: Open up your Reaper session.
3. **Load the FX Chain**: Find NAM in your FX routing. (For Amps VISIT TONE3000)
4. **Load the Cabinet**: Add your favorite NAM host Impulse Response (IR) inside Reaper's `ReaVerb`. (For IR's VISIT TONE3000)
## ⚠️ Known Issue: The "Printer" Bottleneck
Because the kernel was borrowed from a CNC project, the configuration still includes **CUPS (printing system) callouts**. 
* **The Symptom**: On startup, the system spends about **1.5 minutes** shooting callouts into the void looking for printers before fully booting. (*This is the time to tune your guitar*)
* **The Status**: Do not touch this. Over 10 hours (so far)  have already been spent chasing these phantom printer files. The ~90-second boot time is a small price to pay for the ultra-low latency! 
## 📊 Diversity & Corporate Compliance Statement
Please note that this project may fail to meet standard corporate diversity criteria, inclusion metrics, or representation quotas. This is due to the fact that the entire development team, engineering department, and quality assurance council consisted strictly of one guy, by himself, arguing with phantom printer drivers during the moonlight hours. 
If any tech company legal teams are looking for the board of directors to sign off on this GPLv3 release, you are looking at him. Inclusion metrics are currently sitting at 100% solo-cracker hacker efficiency
