# Frog Desk Buddy

A 3D-printed, frog-shaped desk stand for the "Cheap Yellow Display" (ESP32-2432S028R with USB-C).

It was made for the [CYD Time Clock](https://github.com/mariseih/cyd-time-clock), a touchscreen time clock with microSD logging and Telegram notifications. The software and its installation guide are in that repository.

| Front | Side | Back |
|---|---|---|
| ![Front view](docs/frog_front.jpg) | ![Front view from the side](docs/frog_hero.jpg) | ![Back view with cover](docs/frog_back.jpg) |

*Rendered preview images, created with AI. The actual result may differ.*

## Parts

Print the fit check first. It is small and shows whether your board fits before you start the large body.

| Part | Quantity | Color | Walls | Infill | Files |
|---|---|---|---|---|---|
| Fit check | 1 | any | 2 | 15 % | [STL](stl/frog_fit_check.stl), [3MF](3mf/frog_fit_check.3mf) |
| Body | 1 | green | 3 | 60 % | [STL](stl/frog_body.stl), [3MF](3mf/frog_body.3mf) |
| Back cover | 1 | green | 4 | 40 % | [STL](stl/frog_back_cover.stl), [3MF](3mf/frog_back_cover.3mf) |
| Eye | 2 | white | 3 | 100 % | [STL](stl/frog_eye.stl), [3MF](3mf/frog_eyes.3mf) |
| Pupil | 2 | black | 3 | 100 % | [STL](stl/frog_pupil.stl), [3MF](3mf/frog_pupils.3mf) |

You also need four stick-on rubber feet, 8 mm round and 2 mm high.

## Printing

- Material: PLA
- Layer height: 0.2 mm
- Supports: usually none
- Orientation: already set

The parts are designed to print without supports. This can vary between printers, so check the preview in your slicer and add supports if your printer needs them.

**Bambu Lab users:** The frog is also on [MakerWorld](https://makerworld.com/en/models/3919529-frog-desk-buddy-stand-for-cyd#profileId-4554696), with a print profile for Bambu Studio. I printed it on a Bambu Lab P2S.

The 3MF files are the easiest way to print. They include the wall and infill settings and already contain two eyes and two pupils. Choose your printer, nozzle and filament in Bambu Studio. Not every slicer applies the included settings, so compare walls and infill with the table before you start.

The STL files hold no print settings, so enter the walls and infill from the table in your slicer. Each file contains one piece, so print the eye and the pupil twice.

The 60 % infill makes the body very sturdy, and its weight keeps the stand steady. Less infill would probably work too, but I haven't tried it. The frog will be lighter.

**Nice tip:** If you want to change the frog, try [Layerling](https://layerling.com/). It is a free 3D CAD tool that runs in your browser, without an account. It opens the STL and 3MF files from this repository and exports them again for printing. (This is a personal recommendation, not a paid one.)

## Before use

Unplug the USB-C cable and remove the microSD card before fitting the board.

**Safety:** Electronics can get warm, and PLA softens at around 60 °C. Keep the ventilation slots free and keep the stand away from heat and direct sunlight. Keep an eye on the device while it is powered, and do not leave it running unattended. Unplug it right away if it gets hot, smells or changes shape.

**Disclaimer:** This is a non-commercial hobby project. It is provided as is, without any warranty, and has not been professionally tested or certified. You print, build and use it at your own risk. To the extent permitted by law, no liability is accepted for any damage or injury.

## License

Copyright (c) 2026 [mariseih](https://github.com/mariseih). The 3D models and images are licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt them with attribution, but not use them commercially. See [LICENSE](LICENSE) for the full text.

---

<p align="center"><em>The frog was designed with the help of Claude (Anthropic), based on my own sketch and measurements.</em></p>
