# Raspberry Pi 5 Software Setup

This section walks you through setting up the Raspberry Pi 5 for use in the Novostok V0.5 system. This includes installing Raspberry Pi OS Lite, configuring RetroPie, enabling the DSI display, sharing ROMs over a network, and ensuring proper USB enumeration of the Pico gamepad.

---

## Step 1: Install Raspberry Pi OS Lite

Begin by installing Raspberry Pi OS Lite onto a microSD card using the official Raspberry Pi Imager. Once written, insert the card into your Pi 5 and boot it up to proceed with the software configuration.

---

## Step 2: Set Up RetroPie

Install RetroPie by cloning the official repository and launching its setup script. Choose the **full installation** option to ensure that all available emulation cores and configuration tools are installed.

```bash
   git clone --depth=1 https://github.com/RetroPie/RetroPie-Setup.git
   cd RetroPie-Setup
   sudo ./retropie_setup.sh
```

Once installed, RetroPie can be launched and used as the primary emulation environment.

> Tip: Additional or beta emulator cores can be installed later from within RetroPie’s menus.

---

## Step 3: Enable DSI Display Output

To activate the display:

- Modify the Pi’s boot configuration file to enable DSI output.
- Install the Waveshare backlight control script to manage screen brightness.
- Create a startup script and accompanying systemd service to automatically set the brightness when the Pi boots.

This step is critical — without the brightness control script and service, the display will remain black after boot.

---

## Step 4: Set Up ROM Transfer via Network (Samba)

To simplify ROM management:

- Configure Samba to share the `roms/` directory over your local network.
- This allows you to drag and drop ROM files from another device, rather than relying on USB drives or pre-flashing content into the SD image.

```bash
sudo apt update
sudo apt install samba samba-common-bin
```

This makes ROM deployment faster and easier, especially during testing.

> Note: Only transfer ROMs you legally own — such as backups from your personal collection.

---

## Step 5: Address Pico USB Detection Issues

In a sealed enclosure, manually unplugging and reconnecting the Pico to trigger USB detection is not practical. On the Pi 5, the Pico may not be detected properly if connected at boot.

Software workarounds (such as re-enumerating or toggling USB power via software) were tested but proved unreliable.

### Hardware Fix:

Wire one of the Pi’s GPIO pins (e.g., GPIO 22) to the Pico’s RUN pad. This allows the Pi to reset the Pico automatically after boot:

- A Python script is used to momentarily pull the RUN pad low.
- A systemd service is used to run this script shortly after startup.

This ensures the Pico is re-enumerated as a USB HID gamepad every time the Pi boots, resolving the detection issue without manual intervention.

---

> Tip: If your Pico still isn’t detected after boot, double-check your GPIO wiring and confirm that the reset script and service are running correctly.

---

- And finally, put it all together. Congrats, you've made your own emulation console.

---

[Back to wiki](https://github.com/naomisilver/Novostok/wiki)
