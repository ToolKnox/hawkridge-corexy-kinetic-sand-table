# CoreXY Kinetic Sand Table with LED Lights

![CoreXY kinetic sand table with its LED ring lit, in a living room](images/cover.jpg)

A 3 x 3 ft coffee table that draws slow, mesmerising patterns in sand. A hidden magnet on a CoreXY gantry pulls a steel ball through a tray of fine white sand, while an addressable LED ring lights the patterns from the edge. You pick tracks and playlists from your phone through a web page served by a Raspberry Pi, and the table plays Sisyphus-style .thr tracks.

Remix of [Sand Table](https://github.com/rdudhagra/Sand-Table) by Ravi Dudhagra, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Everything the guide refers to is in this repository, at the same paths as in the original: the web app in `source/upstream/Website/`, the Marlin firmware in `source/upstream/Marlin-2.0.x/`, the LED sketch in `source/upstream/Light Strip Controller/`, and the assembly and electronics drawings plus the D-Bot build guide in `source/upstream/Build Guide/`. Clone it as `Sand-Table` (Step 1.6) and the paths below work as written. The 14 print files are in `print-files/`.

This guide builds a 3 x 3 ft (914 mm) coffee table, about 16 in (406 mm) tall. A magnet on a CoreXY gantry under a sand tray drags a steel ball through the sand. A Raspberry Pi hosts a web page where you upload tracks (Sisyphus `.thr` files work), build playlists and set the lights. An Arduino Mega with a RAMPS shield and two TMC2209 drivers moves the magnet; an Arduino Uno drives the LED ring. Budget a few weekends: most of the time goes into sanding and painting.

### Safety first

- Power comes from a plug-in 12 V 10 A desktop adapter. You never open or wire a mains supply.
- The 1 in cube magnet is strong enough to pinch skin and break itself. Keep it away from phones, cards and pacemakers, and fit it last.
- Use eye protection, a dust mask and hearing protection for sawing and sanding. Spray paint outdoors or in a ventilated space.
- The glass top is heavy. Get help to lift it, and use tempered glass with polished edges.

### What you need

The Bill of Material lists every electronic part, the gantry hardware, the consumables and the tools, with shop links. Print the 14 files from the print files folder (see Step 3).

Buy these locally from a hardware store, a glass shop and IKEA. They are not in the Bill of Material because they ship badly or are cut to size:

| Item | Amount | Used for |
|---|---|---|
| 1x8 pine board, 8 ft, square edges | 2 | the four outer walls |
| 1/2 in sanded plywood, 4 x 8 ft | 1 | bottom board and sand tray floor |
| 5 mm underlayment plywood, 4 x 4 ft | 1 | tray rims and the top ring |
| Square glass table top 36 x 36 in, 1/4 in, tempered | 1 | top cover |
| IKEA BRENNASEN bed legs (or similar screw-in legs) | 4 | legs |
| M8 nut and M8 washer | 4 each | fixing the legs |
| Spray primer (grey), gloss black, clear coat | 6, 4, 1 cans | finish |
| Wood glue and 2 in finishing nails | 1 each | box assembly |
| White canvas cloth | 1 piece, 36 x 36 in | lines the sand tray |

You also need a saw that cuts long straight lines (table saw or circular saw), a miter saw for 45 degree cuts, a drill with small bits and a 1 in bit for the power cable, clamps, a screwdriver and a 3D printer.

### Step 1: Prepare the software first

Do this before any wiring, so you can test each part as you connect it. The web app was built on Raspberry Pi OS Buster and Node.js 14. Newer Raspberry Pi OS releases (Bookworm) ship Python 3.11, and the app's native modules then fail to build. Use exactly the versions below. Builders confirmed this combination on a Raspberry Pi 4B in 2024 (upstream issues #54 and #55).

1. Flash Raspberry Pi OS Buster (2021-05-07, 32-bit) to the microSD card. The image is at https://downloads.raspberrypi.com/raspios_armhf/images/raspios_armhf-2021-05-28/2021-05-07-raspios-buster-armhf.zip. A Raspberry Pi 5 cannot run Buster: use a Pi 4 or 3B+.
2. Before the first boot, set up headless access: add an empty file named `ssh` to the boot partition and a `wpa_supplicant.conf` with your Wi-Fi name and password.
3. Boot the Pi, log in over SSH (user `pi`, password `raspberry`) and change the password straight away with `passwd`. Optionally set the host name to `sandtable` with `sudo raspi-config`.
4. Install the build tools the native modules need: `sudo apt-get update` and then `sudo apt-get install -y git build-essential autoconf python2 nginx`.
5. Install Node.js 14.18.3 with nvm: run the nvm 0.35.3 install script from https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh, reconnect the SSH session, then run `nvm install 14.18.3`, `nvm alias default 14.18.3` and `npm install -g npm@6.14`. Check with `node -v`.
6. Get the code: `mkdir -p ~/Documents && cd ~/Documents && git clone https://github.com/ToolKnox/hawkridge-corexy-kinetic-sand-table.git Sand-Table`. Then `cd Sand-Table/source/upstream/Website` and `npm install`. Expect a long build. If `npm install` fails, delete `node_modules` and check `node -v` first: almost every reported failure was a different Node version.
7. Flash the two Arduinos from a computer with PlatformIO or the Arduino IDE. The Mega gets the Marlin firmware in `source/upstream/Marlin-2.0.x` (PlatformIO environment `mega2560`; it is already configured for this table). The Uno gets `source/upstream/Light Strip Controller/main/main.ino` (needs the FastLED library).

The web app settings live in `Website/.env`. The table size is set there (`X_SIZE=640`, `Y_SIZE=633`) and in the Marlin configuration. You will set the two serial port names in Step 6.

### Step 2: Build the table body

Cut the wood to these sizes (the assembly diagrams are in `Build Guide/sand_table_assembly_guide.pdf` in the GitHub repo):

| Part | Amount | Size |
|---|---|---|
| Side walls (1x8 pine) | 4 | 36 in long on the outside face, both ends mitered at 45 degrees |
| Bottom board (1/2 in plywood) | 1 | 34.5 x 34.5 in |
| Tray floor (1/2 in plywood) | 1 | 33.875 x 33.875 in |
| Tray rims, short (underlayment) | 2 | 33.875 in x 2 in |
| Tray rims, long (underlayment) | 2 | 33.875 in plus twice the sheet thickness, x 2 in |
| Top ring strips (underlayment) | 4 | 36 in x 5 in, ends mitered at 45 degrees |

1. Glue the four walls into a frame around the bottom board, so you get an open box. Hold it with clamps or finishing nails while the glue dries.
2. Glue the 2 in rims around the tray floor to make a shallow tray. Seal every seam with glue so no sand can fall through onto the electronics.
3. Glue the four 5 in strips into a ring. Keep their edges level now and you save sanding later.
4. Fill gaps with wood filler or glue and sand flat.

Finish before you install anything. Sand all surfaces from 60 or 120 grit up to 400 grit. Spray primer, sand at 400, prime again, sand again. Outside faces get more primer coats wet-sanded at 800 and then 1200 grit by hand. Finish with gloss black and one clear coat on the outside. Take your time on the early sanding: every bump shows through the gloss.

When the paint has cured, drill a hole for each leg, fix the legs with an M8 nut and washer from the inside, and keep them flush with the corners. Drill the 1 in hole for the power cable in one wall near a corner; the electronics will sit on that side.

### Step 3: Print the gantry parts

Print every file in the print files folder. The number at the start of each file name is how many you need:

| File | Print |
|---|---|
| 1-MagnetClamp.stl | 1 |
| 1-MotorMountLeft.stl, 1-MotorMountRight.stl | 1 each |
| 1-RearIdlerLeft.stl, 1-RearIdlerRight.stl | 1 each |
| 2-HbarEnd.stl | 2 |
| 2-HbarEndPlate.stl | 2 |
| 2-PrintCarriage.stl | 2 |
| 24-WheelSpacer.stl | 24 |
| 4-BeltClamp.stl | 4 |
| 4-Riser.stl | 4 |

These parts carry the belt tension, so print them solid or with many perimeters. PETG is tougher than PLA. The alternates folder has rear idlers without the rear bar and a front carriage plate for M3 heat-set inserts (inserts not included in the Bill of Material); use them only if you need them.

### Step 4: Assemble the gantry

The gantry is the top half of a D-Bot printer. The D-Bot build guide (included in the GitHub repo as `Build Guide/D-Bot_Build_Guide.pdf`) has clear drawings for the shared steps; page numbers below refer to it.

1. Cut the V-slot. Cut one 1500 mm extrusion into two equal side rails. Cut the second one into two pieces where one is 25 mm longer than the other: the longer piece is the hbar rail, the shorter is the back rail. Allow for the saw blade width.
2. Build 12 wheel units: each mini V-wheel gets its two MR105ZZ bearings with the shim between them (D-Bot page 11).
3. Fit the belt idler bearings. Each rear idler holds two stacks of bolt, plastic, F623ZZ, washer, F623ZZ, plastic, nut, on M3 x 25 screws (page 12). Each hbar end holds two stacks with washers on both sides and an M3 lock nut (page 13).
4. Bolt the two rear idlers to the back rail with M5 x 10 screws, washers and M5 square nuts in the V-slot channel (page 13 shows the original part; this one is modified).
5. Fit the side rails to the rear idlers.
6. Fit the hbar ends to the hbar rail with M5 x 10 screws and square nuts (pages 43-44). Add the end plates and wheels: each wheel turns on an M5 x 40 screw with a printed spacer on each side, a washer under the head and an M5 lock nut (page 45). The printed spacers have a lip: install them with the lip against the bearing.
7. Fit the print carriage plates with their wheels to the hbar rail, and mount the hbar rail on the side rails. Watch the idler orientation (bearings up or down) against pages 39 and 43-46.
8. Fit the four belt clamps loosely to the carriage with M3 x 10 screws and washers (page 38).
9. Fit the magnet clamp to the carriage with M3 x 10 screws, washers and nuts on the inside, but leave the magnet out for now.
10. Fit the motor mounts on the ends of the side rails, with the vibration dampers if you bought them. Fix the motors with M3 x 8 screws and washers, and fit a 16-tooth pulley on each motor shaft in line with the mount opening.
11. Run the two belts along the CoreXY paths (D-Bot page 48 diagram; the two belts are separate loops) and tighten them at the belt clamps. They should be firm; slack belts make the patterns wobble.
12. Adjust each wheel so it rolls without play. Push the carriage around by hand: it must move freely across the whole area.

Place the gantry inside the table box. The margins differ on each side, so centre the carriage's travel area on the table, not the frame itself. Screw the four corner parts to the bottom board. A thin foam pad under each one reduces noise.

### Step 5: Wire the electronics

The full drawing is `Build Guide/sand_table_electronics_diagram.pdf` in the GitHub repo. Mount all boards with double-sided tape on the side with the power-cable hole. Unplug the 12 V adapter whenever you change wiring.

Power wiring:

| From | To |
|---|---|
| 12 V adapter plug | DC jack adapter (screw terminals) |
| DC jack + and - | RAMPS main power input (the terminal that feeds the drivers, not the heated-bed terminal) |
| DC jack + and - | 12 V input of the 5 V step-down converter |
| Converter 5 V + and - | Raspberry Pi header pin 2 (5 V) and pin 6 (GND) |
| Converter 5 V + and - | LED strip 5 V and GND, one pair to each 1 m section |

Data wiring:

| From | To |
|---|---|
| Raspberry Pi USB | Arduino Mega USB (motion) |
| Raspberry Pi USB | Arduino Uno USB (lights) |
| Arduino Uno pin 3 | 330 ohm resistor, then LED strip DIN |
| Arduino Uno GND | LED strip GND |

The resistor in the data line matters: anything from 220 to 470 ohm works. Without one, three 1 kohm resistors in parallel give about 330 ohm.

Stepper drivers (the firmware talks to the TMC2209s over UART and homes without endstop switches):

1. Seat the RAMPS shield on the Mega, all pins aligned.
2. Remove the three microstep jumpers under the X and Y driver sockets. The firmware sets microstepping over UART and expects both drivers at address 0.
3. Plug the TMC2209s into the X and Y sockets with the enable pin matching the socket's EN mark. Set nothing on the drivers' trimmers: the firmware sets the current (800 mA RMS).
4. Wire each driver's PDN/UART pin to the RAMPS AUX-2 pins with a 1 kohm resistor between the TX and RX lines, as in the table below.
5. Wire each driver's DIAG pin to the signal pin of its MIN endstop connector, so the drivers report a stall when the carriage reaches the edge.
6. Plug the motors into the X and Y motor headers.

Driver pins from the firmware (`Marlin/src/pins/ramps/pins_RAMPS.h` lines 326-343, `Configuration.h` line 615):

| Driver | UART TX pin | UART RX pin (to PDN/UART) | DIAG to |
|---|---|---|---|
| X | D40 | D63 (A9) | X-MIN signal (D3) |
| Y | D59 (A5) | D64 (A10) | Y-MIN signal (D14) |

Connect the RX pin straight to the driver's PDN/UART pin, and the TX pin to the same PDN/UART pin through the 1 kohm resistor.

Check every connection twice before power-on. At first power-on the Pi's red light comes on and the green one blinks; nothing else should move yet.

### Step 6: Start the web app and test

1. On the Pi, list serial ports with `ls /dev/tty*`, plug in one Arduino at a time and note which new entry appears for each. Put them in `Website/.env` as `MARLIN_ARDUINO_SERIAL_PORT` and `LED_STRIP_ARDUINO_SERIAL_PORT`, and set `PRODUCTION_PORT=3000`.
2. Set up nginx as a proxy from port 80 to port 3000 so the app does not need root. Use a server block that listens on port 80, sets `client_max_body_size 50M` (large `.thr` files) and passes `/` to `http://127.0.0.1:3000` with long timeouts (1800 s). The upstream Build Guide README has the exact block.
3. Run `npm run prod` in the Website folder and open `http://<your Pi's address>` from a phone or computer. You should be able to switch the lights, and the gantry should home and move to the centre.
4. If homing bumps hard or stops early, adjust the stall sensitivity in `Configuration_adv.h` (`X_STALL_SENSITIVITY`, `Y_STALL_SENSITIVITY`) and reflash the Mega.
5. Make it start on boot: copy the unit file from the upstream Build Guide README into a new `sandtable.service` in the systemd system folder, but point it at your clone: `ExecStart=/home/pi/Documents/Sand-Table/source/upstream/Website/start.sh` and `WorkingDirectory=/home/pi/Documents/Sand-Table/source/upstream/Website` (keep `User=pi` and `Restart=always`). Then run `sudo systemctl enable --now sandtable.service`.

### Step 7: Finish the table

1. Unplug the adapter. Glue the four printed risers into the corners and set the sand tray on them.
2. Insert the magnet into the clamp. A zip tie in the groove and a wrap of electrical tape stop it slipping.
3. Power up and move the carriage around: the magnet should sit as close to the tray floor as possible without rubbing. Shim the risers if it rubs.
4. Line the tray with white canvas cloth.
5. Stick the LED strip around the edge of the tray with the input end at the corner nearest the Uno. A small groove lets the wires pass under the tray. Test the lights before adding sand.
6. Pour in about 10 lb of sand and level it. The table levels the middle by itself; smooth the edges by hand.
7. Put the steel ball on the sand above the magnet, fit the top ring and lay the glass on top.

Find tracks by searching for Sisyphus table tracks and upload them through the web page.

### Troubleshooting

| Problem | Check |
|---|---|
| `npm install` fails | `node -v` must say v14.18.3 and the OS must be Buster; install `autoconf` and `python2`, delete `node_modules`, retry |
| Web page does not load | nginx running, `.env` port 3000, `sudo systemctl status sandtable.service` for errors |
| Gantry does not move | serial port names in `.env`, Mega USB cable, X/Y microstep jumpers removed |
| Homing never stops or stops at once | DIAG wires on X-MIN and Y-MIN signal pins; tune the stall sensitivity |
| Patterns are skewed or wobbly | belt tension, pulley set screws tight, wheels without play |
| LEDs flicker or show wrong colours | common GND between Uno and strip, 330 ohm resistor in the data line, strip type WS2813 |
| Ball lags behind the magnet | magnet too far from the tray floor: lower the risers |

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-corexy-kinetic-sand-table/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=corexy-kinetic-sand-table)
- [Bill of Material (PDF)](docs/CoreXY%20Kinetic%20Sand%20Table%20with%20LED%20Lights%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/CoreXY%20Kinetic%20Sand%20Table%20with%20LED%20Lights%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 14 print files (STL): gantry parts, magnet clamp and tray risers, plus 3 alternates, unchanged from the original.
- `source/upstream/` - the original Sand Table repository at commit `23026e293cdcdd8e5770aa4fe7b8c6fcd6add02e`: web app, Marlin 2.0.x configuration, LED sketch, build guide with drawings, the D-Bot build guide PDF, photos and the GPL-3.0 `LICENSE`. The large step-by-step screenshots and full-size photos are left out; they stay at the original commit.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Ravi Dudhagra, Sand Table - https://github.com/rdudhagra/Sand-Table (commit `23026e293cdcdd8e5770aa4fe7b8c6fcd6add02e`).

GNU General Public License v3.0 - see `LICENSE` (the upstream licence text, also kept at `source/upstream/LICENSE`; Marlin keeps its own GPL-3.0 notice).

File notice: `print-files/4-BeltClamp.stl` (also `source/upstream/Build Guide/STLs/4-BeltClamp.stl`) is the unchanged `Belt_Clamp.stl` from the [D-Bot Core-XY 3D Printer](https://www.thingiverse.com/thing:1001065) by spauda01, licensed CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). `source/upstream/Build Guide/D-Bot_Build_Guide.pdf` is the unchanged D-Bot build guide by spauda01, also CC BY-SA. All other files are GPL-3.0.

The CoreXY gantry is adapted from D-Bot by spauda01, itself a remix of [C-Bot](https://www.thingiverse.com/thing:500041) by cfeniak.

Changes in this repository: a new build guide (software first on a pinned Raspberry Pi OS and Node.js version, table body, gantry, wiring with pin tables, first run, finishing and troubleshooting) and Bill of Material, and the print files collected in `print-files/`. Firmware, web app and print files are unchanged.
