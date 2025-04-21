# Soldering and Wiring

This section covers the soldering and wiring steps for building your Novostok V0.5.  
The design uses common ground rails, colour-coded wiring, and careful layout to fit within the compact enclosure.

---

## Wiring Plan

Before starting:

- **Grounds:** Create two ground rails using stripboard proto-PCBs.
- **Colour Code:** Stick to the following wire colours:
  - **Brown** for Ground
  - **Red** for Signal
  - **Yellow** for Power

Using common ground rails reduces wiring clutter and keeps assembly cleaner.

---

> **Note:** Some risks exist with this method (e.g., noise from long ground wires). These are minor but noted later.

---

## Materials and Prep

Make sure you have ready:

- Pre-cut stripboard proto-PCBs (see 3D printing guide)
- Multimeter (for continuity testing)
- Wire, solder, and Kapton (polyimide) tape
- All your components laid out inside the enclosure to check fit

---

## Step 1: Build the Ground Rails

1. Solder a continuous brown ground wire along each proto-PCB.
2. Bridge the two ground rails with a single brown wire across the faceplate.

> **Warning:** The bridging wire may pick up minor electrical noise. If inputs feel unstable later, software filtering or debouncing can be added.

3. After soldering, test continuity:
   - Use a multimeter in continuity mode.
   - Check that resistance between any two ground points is **below 0.2Ω**.

---

## Step 2: Apply Polyimide Tape

Protect the enclosure and internal components:

- Line the base of the enclosure where the Pi 5 and Pico will sit (see Figure 17).
- Apply tape to key components:
  - The ADS1115 module
  - The Raspberry Pi Pico
  - The right joystick’s metal shielding

> **Tip:** While Kapton tape is highly heat resistant, avoid excessive soldering heat directly over it to prevent punctures.

---

## Step 3: Mount the ADS1115

Mount the ADS1115 directly onto the faceplate:

1. Solder the **GND** and **ADDR** pads together to ground.
   - This sets the I2C address to `0x48`.
2. Connect the joystick axes:
   - Solder **A0–A3** analog inputs to the corresponding joystick axis wires.
   - Route analog wires close to ground wires to save space.

---

## Step 4: Install and Solder the Pico

1. Place the Raspberry Pi Pico inside the enclosure.

2. Follow this soldering order to minimize strain:
   - Shoulder buttons first
   - 3V power rails next
   - D-Pad buttons
   - Start and Select buttons
   - Joystick click switches
   - A/B/X/Y face buttons
   - Joystick modules

3. Connect the ADS1115:
   - Solder **SCL** and **SDA** lines to the Pico early for stability.
   - Share 3V power between the ADS1115 and left joystick.

4. Finalise the wiring:
   - Solder both ground rails to two separate ground pads on the Pico.
   - Connect 3V power to the right joystick.
   - Complete any remaining signal wires for buttons and switches.

---

## Special Notes

- **Ground Sharing:**  
  The ADS1115 and joystick modules **must share** the same ground rail.  
  If they don't, analog readings will be inaccurate.

- **Pico Reset Jumper:**  
  Solder a jumper from the Pi’s **GPIO28** to the Pico’s **RUN** header.  
  This forces the Pico to reset properly at Pi boot, allowing it to enumerate as an input device inside the enclosure.

> **Without this jumper:** You would need to unplug and replug the Pico manually after boot — not practical inside a closed system.

---

> **Safety Tip:** Always wear eye protection and ensure good ventilation when soldering.

---

[Forward to Input handling](https://github.com/naomisilver/Novostok/wiki/Input-Handling)

[Back to wiki](https://github.com/naomisilver/Novostok/wiki)
