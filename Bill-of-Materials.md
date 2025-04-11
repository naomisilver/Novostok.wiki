They are separated into categories for convenience. Note, the pricing is at the time of writing and is subject to change, for the most accurate representation of pricing, please follow the link to view the item.

---
## Main components

| Item                  | Description                        | Qty | Unit price | Total     | Link                 | Notes                       |
| :-------------------: | :--------------------------------: | :-: | :--------: | :-------: | :------------------: | :-------------------------: |
| Raspberry Pi 5 (8GB)  | Main SBC                           | 1   | £76.50     | £76.50    | [Buy](https://thepihut.com/products/raspberry-pi-5?src=raspberrypi&variant=42531604955331) | 8GB is not necessary, you can expect roughly the same performance with the 4GB model but likely diminished performance on the 2GB model.
| 32GB Micro SD card    | Boot drive for the pi              | 1   | £7.49      | £7.49     | [Buy](https://amzn.eu/d/5jtNzAn) | Any storage amount above 16GB~ will suffice, but a little extra for more ROMS will be helpful.
| Raspberry Pi Pico 2   | Input handling via USB HID         | 1   | £4.80      | £4.80     | [Buy](https://thepihut.com/products/raspberry-pi-pico-2) | Similarly, the '2' isn't entirely necessary but the £1 in cost difference is negligible. 
| ADS1115 Module        | Reads analogue joystick input      | 1   | £4.99      | £4.99     | [Buy](https://hobbycomponents.com/sensors/751-ads1115-i2c-16bit-adc-module) | While this is the exact model used in this project, you can expect the same functionality with a similar board. However, the build guide will cover this board so the wiring will differ if you chose a different board.
| Tactile buttons       | Face, D-Pad                        | 8   | £0.125     | £2.50     | [Buy](https://thepihut.com/products/soft-silicone-top-6mm-push-buttons-20-pack) | This is a pack of 20, the choice of silicon dome buttons was to more closely mimic the feel of retro consoles with 'mushier' buttons, however you could use any old 4 leg buttons provided their button stem length is 6mm.
| Tactile buttons       | Shoulder buttons, start and select | 4   | £0.24      | £4.80     | [Buy](https://thepihut.com/products/tactile-switch-buttons-6mm-slim-x-20-pack) | Similarly, the choice here was to be more 'clicky' to better emulate retro consoles. These aren't necessary either, any 6mm stem length, 2 or 4 leg buttons will work. But note, the build guide may not reflect your setup.
| Proto-PCB (3x7cm) | Used for mounting buttons      | 2   | £0.66      | £3.30     | [Buy](https://thepihut.com/products/proto-pcb-10-pack-3x7cm?variant=43674382958787) | This size is necessary to fit all the components, would highly recommend going with this size and pitch
| Proto-PCB (2x8cm) | Used for mounting buttons      | 3   | £0.90      | £3.00     | [Buy](https://thepihut.com/products/proto-pcb-10-pack-2x8cm?variant=43674272366787) | You could use a different size but risk them not being compatible 
| Joysticks             | Analogue joysticks                 | 2   | £4.60      | £9.20     | [Buy](https://thepihut.com/products/mini-analog-thumbstick-similar-to-joycon-style) | These were chosen specifically to be medium height joysticks. To avoid the mess of the joysticks on the 3DS and PSP and to save space over full size joysticks like on an xbox controller. You could choose an alternative but the faceplate model will need to be adapted to fit and your soldering will differ significantly.
| Display               | Primary display, DSI interface     | 1   | £46.30     | £46.30    | [Buy](https://thepihut.com/products/5-ips-dsi-capacitive-touch-display-for-raspberry-pi-1024-x-600) | This display was chosen for no particular reason, it is highly unlikely that the enclosure design would support an alternative.
| USB Micro B cable     | Used for Pico power                | 1   | £1.96      | £5.88     | [Buy](https://amzn.eu/d/131d32n) | Again, these were chosen for no particular reason other than that they're short and appeared low profile. I had modified them to remove the braiding and strain relief to help fit them in the enclosure but any short micro B cable with work here as it is just used for data and power.

---

## Enclosure and internal hardware

| Item                  | Description                        | Qty | Unit price | Total     | Link                 | Notes                       |
| :-------------------: | :--------------------------------: | :-: | :--------: | :-------: | :------------------: | :-------------------------: |
| 3D Printing filament  | ABS (approx. 250g)                 | ~1  | £17.99     | £17.99    | [Buy](https://uk.store.bambulab.com/products/abs-filament?from=home_web) | You can use any brand you wish, and you don't need to stick to ABS. I would advise against PLA or anything with low glass transition temperature to prevent any warping but ABS/PETG work fine.
| M3 Screws             | Used in mounting PCBs (M3 x 5mm)   | 10  | £8.99      | £8.99     | [Buy](https://amzn.eu/d/f8EmJ88) | Any M3 screws with a 5mm height will work here, ideally with countersunk to reduce overall height of the screw. The link is just to a generic set kit
| M2.5 Screws           | Used in mounting the display (M2.5 x 8mm)| 4   | £7.49      | £7.49     | [Buy](https://amzn.eu/d/3jPP44i) | Same as the above, any MM2.5 x 8mm screws will work. Sadly the display standoffs use the more uncommon M2.5 screw so these are necessary.
| Stripboard or Veroboard  | For a shared ground                | 1   | £1.298     | £6.49     | [Buy](https://amzn.eu/d/eEbz571) | Any Stripboard will work here, even copper tape, just something conductive to create the shared ground rails. 
| Wire                  | General internal wiring            | 1   | £12.00     | £12.00    | [Buy](https://thepihut.com/products/hook-up-wire-spool-set-22awg-stranded-core-6-x-25ft?variant=27740328145) | Any wire will suffice here, linked is the spool set I bought as it has multiple colours which is useful to differentiate between ground, signal, power etc... Stranded core is highly recommended as it is more flexible than solid core wire.
| Super glue            | Used to glue wires in place      | 1   | £2.49      | £2.49     | [Buy](https://amzn.eu/d/8brRrO7) | This is used in certain place to affix wires in place. Many other adhesives won't work as they won't bond with the ABS, you could hot glue them as it is temporary but risk them coming undone, cyanoacrylate glue will bond with the ABS properly. Just DO NOT use acetone to try and dissolve super glue as it will also degrade the ABS.
| Kapton tape/Polyimide tape    | Used to insulate certain components      | 1   | £7.99      | £7.99     | [Buy](https://amzn.eu/d/bPJkVec) | Used to both prevent shorts later on in the build guide and to provide a little more thermal insulation to the enclosure.

---

## Power and cooling

| Item                  | Description                        | Qty | Unit price | Total     | Link                 | Notes                       |
| :-------------------: | :--------------------------------: | :-: | :--------: | :-------: | :------------------: | :-------------------------: |
| Raspberry Pi 5 PSU    | Official power supply for the pi 5 | 1   | £11.40      | £11.40     | [Buy](https://thepihut.com/products/raspberry-pi-27w-usb-c-power-supply) | This is required, the Pi 5 has the weird standard of 5V 5A and not many other power options exist for it.
| Active cooler         | Raspberry Pi heatsink and fan      | 1   | £4.50      | £4.50     | [Buy](https://thepihut.com/products/active-cooler-for-raspberry-pi-5?src=raspberrypi) | The Pi 5 effectively requires active cooling to be fully utilised and the official cooler is inexpensive and effective, note if you choose an alternative that the clearance of the enclosure might be affected.


---

## Tools

| Item                  | Description                        | Qty | Unit price | Total     | Link                 | Notes                       |
| :-------------------: | :--------------------------------: | :-: | :--------: | :-------: | :------------------: | :-------------------------: |
| Soldering iron        | Soldering                          | 1   | £79.99     | £79.99    | [Buy](https://amzn.eu/d/53uYIZz) | I would recommend not cheaping out on the soldering iron, there are cheaper alternatives like the [Sequre S99](https://amzn.eu/d/ifAfFCd) but it is down to personal preference. The heat gun attachment on the linked one will be helpful for heating up heatshrink sleeving later.
| Multimeter            | Continuity testing                 | 1   | £7.99      | £7.99     | [Buy](https://amzn.eu/d/37pHTs4) | While not strictly necessary it will significantly help with headaches later on when testing connections. I wouldn't recommend taking this cheap one to your mains but will handle microelectronics perfectly fine.
| M3 tap bit            | Thread mounting posts              | 1   | £5.59      | £5.59     | [Buy](https://amzn.eu/d/2lKfANh) | No particular reason to pick this one, just any old bit would work.
| M3-M8 tap wrench      | Hold the M3 thread bit             | 1   | £8.92      | £8.92     | [Buy](https://amzn.eu/d/6YVTGwD) | This particular one comes with an M3 thread bit but a tap wrench is required as the bits won't fit in a conventional multi bit screwdriver

---

## (Optional) Nice to have things

> the tables above cover everything **required** for the project, assuming you have things like flux and solder etc... but these things below will help in various ways.

| Item                  | Description                        | Qty | Unit price | Total     | Link                 | Notes                       |
| :-------------------: | :--------------------------------: | :-: | :--------: | :-------: | :------------------: | :-------------------------: |
| Helping hands         | very handy (haha) in holding components while soldering | 1   | £7.88     | £7.88    | [Buy](https://amzn.eu/d/1Cm7QhI) | Lifesaver when tinning wires or when you need that third hand
| Isopropyl alcohol     | helpful in cleaning up flux paste        | 1   | £6.59      | £6.59     | [Buy](https://amzn.eu/d/fNBBVKc) | Super easy to just wipe away residual flux and prevent oxidization and eroding 
| An emotional support miku | To save you from the brink of insanity      | 1   | £424.95      | £424.95     | [Buy](https://hobbyfigures.co.uk/collections/hatsune-miku/products/hatsune-miku-pvc-statue-1-7-39s-special-day-ver-24cm) | This may be in the optional section but this is 110% required and an absolute must for this project.

---

[Forward to build guides](https://github.com/naomisilver/Novostok/wiki/3D-Printing-and-Enclosure-Post%E2%80%90processing)

[Back to wiki](https://github.com/naomisilver/Novostok/wiki)