# 3D Printing & Enclosure Post-Processing

> This version of the Novostok (V0.5) is a proof-of-concept and not intended as a final retail-style unit. That said, you are welcome to replicate it! A future version will include fully realised custom PCBs and a more refined design, as stated in the readme, a new repo will be made for the V2.

---

## STL Prep & Slicing

You’ll find all STL files inside the `hardware/stl/` directory. Slice these using your preferred slicer and printer settings.

For example (the settings used by me):

- **Printer:** Prusa MK4S  
- **Material:** ABS  
- **Settings:** 0.2mm layer height, 50% infill, no supports

Adjust for your machine and filament — PETG, PLA, or ABS all work with different trade-offs.
 
> note, PLA is not recommended given it's lower glass transition temperature. Unlikely to be an issue but is something to be avoided

---

## Printing

Once your slicing settings are finalised:

- Use the generated print file/code
- Ensure the "Top 0.5.3" model is printed first, this will be tapped first

---

## Post-Processing

Once printing is complete:

1. **Tap the Mounting Posts**  
   - Use a tap wrench fitted with an M3 bit  
   - Spray a light lubricant (e.g. WD40) into each post  
   - Carefully tap each hole until you feel resistance  
   - Back the tap out slowly to avoid stripping

2. **Prepare Buttons and PCBs**  
   - Fit your printed buttons into place on the faceplate  
   - Mount the proto-PCBs as shown in reference image below

     <img src="https://github.com/naomisilver/Novostok/blob/main/assets/images/Faceplate%20-%20pcbs.jpg" width="480">
 
   - Align joystick modules using the positioning shown below

     <img src="https://github.com/naomisilver/Novostok/blob/main/assets/images/Faceplate%20-%20joysticks.jpg" width="480">

3. **Joystick Mounting**  
   - Because these joystick holes are non-threaded and too small for M-thread sizes, apply a few drops of super glue to the joystick mounting points  
   - Hold in position for 30 seconds or until set

4. **Shoulder Buttons**  
   - Mount these into place using the revised enclosure model  
   - Earlier designs required glue; the version you downloaded allows thread tapping

     <img src="https://github.com/naomisilver/Novostok/blob/main/assets/images/Enclosure%20-%20shoulder%20buttons.jpg" width="480">

5. **Kapton tape/Polyimide film adhesive prep**
   - Within the enclosure, to protect both the enclosure from the heat generated from the Pi and the Pico when soldering in place, Kapton tape will be applied as shown below. This will aid in the enclosure not warping under load.

---

> Warning: Wear eye protection and a mask while sanding or drilling. This process produces plastic dust that you don’t want in your lungs.

---

[Forward to soldering and wiring](https://github.com/naomisilver/Novostok/wiki/Soldering-and-Wiring)

[Back to wiki](https://github.com/naomisilver/Novostok/wiki)
