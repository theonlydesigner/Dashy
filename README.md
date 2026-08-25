# dashy: resource monitor + macropad

![Thumbnail](https://raw.githubusercontent.com/theonlydesigner/Dashy/refs/heads/main/assets/thumbnail.png)

## project goals
* **Target Specs:** pc resource monitor and macropad with 4 analog ammeter gauges driven by an mcp4728 dac, 8 cherry mx switches, an st7735 lcd display and a rotary encoder all running on a raspberry pi pico.
* **Design Philosophy:** split the hardware into two separate 2-layer pcbs so the keys, display and gauges sit at a 45-degree angle while the pico sits flat inside a multi-part 3d printed case [because trying to fit everything onto one flat board would have been a terrible idea].
* **Why I'm building this:** i wanted to see cpu, ram and temp stats at a glance without keeping monitoring apps open on my screen, plus i added an 8-key macropad after going through the hack club hackpad guides.
* **What I have learned:** (to be updated at the end of my build once i survive this)

## deep brief
dashy is a desktop pc resource monitor combined with an 8-key macropad. instead of relying on software overlays on your monitor, it shows live system stats on four physical 85c1 analog ammeters driven by an mcp4728 dac chip alongside a 1.77-inch st7735 lcd screen for time, notifications and current song info. the top half also packs eight cherry mx switches mapped to f13-f21 and an ec11 rotary encoder with a push mute button.

the hardware is split into a main pcb and an input pcb connected with jst-xh locking cables so the controls and gauges sit at an ergonomic 45-degree angle. the 3d printed enclosure made in onshape is split into smaller halves so it fits on standard printer beds and uses heatset inserts and plastic welding to hold everything together. on the software side, the firmware, linux driver and shared library are written in rust to read system data via lm-sensors and push updates over serial.

![image](https://raw.githubusercontent.com/theonlydesigner/Dashy/refs/heads/main/assets/printables.png)

## bill of materials (BOM)

| Designator | Qty |
| :--- | :---: |
| 1.77inch ST7735 Display | 1 |
| 85C1 Ammeter 5mA | 4 |
| FIXME SCREWS | 1 |
| M3 X 4.2 X L4.0 Brass Heatset Insert 100pcs | 1 |
| M2 X 3.2 X L4.0 Brass Heatset Insert 100pcs | 1 |
| Countersunk M3x8mm screw | 12 |
| Countersunk M3x20mm screw | 4 |
| Panhead M2x8mm screw | 4 |
| Panhead M3x8mm screw | 4 |
| Cherry MX Compatible Switches 10pcs | 8 |
| XDA2 1U Keycaps 10pcs | 1 |
| EC11 Rotary Encoder 20mm with Switch | 1 |
| JST-XH Kit | 1 |
| Raspberry Pi Pico | 1 |
| MCP4728-E | 1 |
| 10uF Tantalum Capacitor 1206 | 1 |
| 100nF Ceramic Capacitor 1206 | 1 |
| 10KΩ 4x0603 Concave Resistor Network | 1 |
| 665Ω Resistor | 4 |
| Main Board at JLCPCB (PCBA) | 1 |
| Input board at JLCPCB | 1 |
| 3D Printed parts | 7 |

*full BOM with links, LCSC part numbers and prices is in `production/BOM.csv` and the JLCPCB main board BOM is in `production/mainBoard/jlcpcb_bom.csv`.*

## hardware & wiring
* **Case & CAD:** designed in onshape (`https://cad.onshape.com/documents/7a011eb20805904977c177d5/w/a067597b5f59176ac0462f9e/e/cd9f322a8a7fd2db88f34c94?renderMode=0&uiState=6b18dea6e6395d93bc27fd3`). main case, front plate and front case are split in two for smaller printers so you have to weld them together with a plastic welder or cheap soldering iron.
* **JST-XH Connections (left to right viewed from above with GND on the rounded rectangle):**
  * `DisplayConnector` (BL, SCK, SDA, CS, RESET, CS, VCC, GND) -> matching display pins
  * `LeftKeyConnector` (Switch1, Switch2, Switch3, Switch4, GND) -> input board
  * `RightKeyConnector` (Switch5, Switch6, Switch7, Switch8, GND) -> input board
  * `EncoderConnector` (B, A, Switch, GND) -> input board
* **PCBA Note:** only order smd assembly for the main board and hand-solder the 665-ohm resistors and through-hole parts. input board is all through-hole so solder that yourself too.
* **Meter Labels:** print `production/meterLabels.svg` on a4 sticker paper for the gauges. there is also an unused led header on the pcb if you want to mod it later.

![Schematic](https://raw.githubusercontent.com/theonlydesigner/Dashy/refs/heads/main/assets/mainBoardSchematic.png)
![3D Model](https://raw.githubusercontent.com/theonlydesigner/Dashy/refs/heads/main/assets/mainBoardModel.png)
![Schematic](https://raw.githubusercontent.com/theonlydesigner/Dashy/refs/heads/main/assets/inputBoardSchematic.png)
![3D Model](https://raw.githubusercontent.com/theonlydesigner/Dashy/refs/heads/main/assets/inputBoardModel.png)

## software setup (rust)
install `rustup`, `lm-sensors` and either `probe-rs` (for debug probe) or `picotool` (for usb flashing).

* **Firmware (Raspberry Pi Pico 1):**
  ```bash
  git clone https://github.com/theonlydesigner/Dashy.git
  cd Dashy/software/firmware
  # via debug probe on SWD:
  cargo run --release
  # or via USB:
  cargo run -F usb-deploy --release
  ```
* **Linux Driver (systemd + udev):**
  ```bash
  sudo usermod -aG dialout $USER
  git clone https://github.com/theonlydesigner/Dashy.git
  cd Dashy/software/driver
  cargo build --release
  sudo cp target/release/dashy-driver /usr/local/bin
  sudo chmod 755 /usr/local/bin/dashy-driver
  sudo cp dashy-driver@.service /etc/systemd/system
  sudo cp 99-dashy.rules /etc/udev/rules.d
  sudo systemctl daemon-reload
  sudo udevadm control --reload-rules
  sudo udevadm trigger
  ```
* **Debugging & Shortcuts:** check logs with `systemctl status dashy-driver@<serialport>.service` or `journalctl -u dashy-driver@<serialport>.service` (usually `ttyUSB0`). main board has a uart debug port. press keys 1 + 8 together to reset the pico or keys 4 + 5 together to enter dfu mode. full assembly guide is in `ASSEMBLY.md`.