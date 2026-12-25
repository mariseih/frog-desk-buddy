# Frog Desk Buddy

A 3D-printed, frog-shaped desk stand for the "Cheap Yellow Display" (ESP32-2432S028R with USB-C).

It was made for the [CYD Time Clock](https://github.com/mariseih/cyd-time-clock), a touchscreen time clock with microSD logging and Telegram notifications. The software and its installation guide are in that repository.

![Frog Desk Buddy, front view from the side](docs/frog_hero.jpg)

| Front | Back |
|---|---|
| ![Front view](docs/frog_front.jpg) | ![Back view with cover](docs/frog_back.jpg) |

*Rendered preview images, created with AI*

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
- Supports: none
- Orientation: already set

The 3MF files are the easiest way to print. They include the wall and infill settings and already contain two eyes and two pupils. Choose your printer, nozzle and filament in Bambu Studio and check the settings before you start.

The STL files hold no print settings, so enter the walls and infill from the table in your slicer. Each file contains one piece, so print the eye and the pupil twice.

Keep the 60 % infill for the body. Its weight keeps the stand steady.

## Before use

Remove the microSD card before fitting the board.

## License

[CC BY-NC 4.0](LICENSE), Copyright (c) 2026 [mariseih](https://github.com/mariseih). You may share and adapt the model with attribution, but not use it commercially.

---

<p align="center"><em>The 3D-printed frog stand was designed with the help of Claude (Anthropic), based on my own sketch and measurements.</em></p>
