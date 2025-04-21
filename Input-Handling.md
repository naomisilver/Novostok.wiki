# Input Handling

This section describes how to configure the Raspberry Pi Pico 2 for input handling on Novostok V0.5.  
The Pico acts as a USB HID gamepad, reporting both digital button presses and analog joystick movements to the host system.

---

## Step 1: Prepare CircuitPython and Libraries

- Install CircuitPython **version 9.x.x or newer** onto your Raspberry Pi Pico 2.
- Install the `adafruit_hid` and `adafruit_ads1x15` libraries.
  - Note that `hid_gamepad.py` has been deprecated.  
  - A custom HID report descriptor will be used instead.

> **Note:** Version 9.x.x of CircuitPython does not include the old `hid_gamepad.py`, requiring manual HID report definition.

---

## Step 2: Create a Custom HID Report Descriptor

Because `hid_gamepad.py` is deprecated, you will need to define your own HID report descriptor:

- In your `boot.py`, add a custom six-byte descriptor that describes:
  - 16 digital buttons
  - 4 analog axes: **X, Y, Z, Rz**
- Use USB HID usage tables to set logical and physical ranges properly.

The descriptor should then be passed to the `usb_hid.Device()` class and enabled during startup using `usb_hid.enable()`.  
This ensures that the Pico 2 is recognized as a USB gamepad when plugged in — before the main script (`code.py`) even runs.

---

## Step 3: Configure Inputs in `code.py`

1. **Set up I2C for Analog Joysticks**  
   - Configure **GP27 (SCL)** and **GP26 (SDA)** to communicate with the ADS1115 over I2C.
   - Assign each joystick axis to one of the ADS1115’s analog input channels using the `AnalogIn` class.

2. **Set up Digital Button Inputs**  
   - Define a `button_pins` dictionary that maps each physical button to a GPIO pad on the Pico.
   - Use pull-up resistors (`DigitalInOut` with `pull=Pull.UP`) to configure each button.
   - Store the buttons inside a dictionary to allow fast lookup and reading.

3. **Create the Gamepad Object**  
   - Instantiate a `gamepad` object to send HID reports to the host device.

> **Tip:** Keeping the button readout structure lightweight helps minimize input latency during gameplay.

---

## Step 4: Build the Input Handling Loop

In the main loop:

- **Read joystick values**:
  - Use the `scale_axis()` function to apply a deadzone, centre the input around 0, and map analog readings to HID range (-127 to 127).

- **Update joystick movement**:
  - Call the `move_joysticks()` method with the scaled X, Y, Z, and Rz axis values.

- **Check and send button states**:
  - Iterate through all mapped buttons.
  - If a button is pressed (logic low), use `press_buttons()`.
  - If released (logic high), use `release_buttons()`.

- **Add a short delay**:
  - Insert a `sleep(0.01)` (10ms) pause each loop cycle to prevent excessive CPU load and debounce inputs naturally.

---

## Step 5: Testing and Debugging

After uploading `boot.py` and `code.py`:

1. Connect the Pico 2 via USB.
2. Check that:
   - The Pico appears as a **USB HID gamepad** in your operating system.
   - Joystick movements and button presses are detected correctly.

You can test inputs using:

- The **serial console** to observe raw debug output (Figure 26a).
- Tools like **jstest** or RetroPie’s input configuration utility (Figure 26b).

> **Note:** On Raspberry Pi 5 systems, the Pico 2 may fail to enumerate as a gamepad if connected during boot.  
> A hard-reset jumper from **GPIO28** to the Pico’s **RUN** pin ensures the Pico re-enumerates correctly after boot.

---

> **Troubleshooting Tip:**  
> If the controller is not detected, try unplugging and replugging the USB cable after boot, or check the HID descriptor for mistakes.

---

> Or, alternatively just copy in the code from [the repo](https://github.com/naomisilver/Novostok/tree/main/firmware/pico)

---

[Forward to Software setup](https://github.com/naomisilver/Novostok/wiki/Software-Setup)

[Back to wiki](https://github.com/naomisilver/Novostok/wiki)
