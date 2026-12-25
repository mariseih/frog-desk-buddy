# Frog Desk Buddy

A 3D-printed, frog-shaped desk stand for the "Cheap Yellow Display" (ESP32-2432S028R with USB-C).

It was made for the [CYD Time Clock](https://github.com/mariseih/cyd-time-clock), a touchscreen time clock with microSD logging and Telegram notifications. The software and its installation guide are in that repository.

## Parts

Print the fit check first. It is small and shows whether your board fits before you start the large body.

| Part | Quantity | Color | Walls | Infill | Files |
|---|---|---|---|---|---|
| Fit check | 1 | any | 2 | 15 % | [STL](STL/Frog_Fit_Test.stl), [3MF](3MF_Bambu_P2S/Frog_0_Fit_Test_green.3mf) |
| Body | 1 | green | 3 | 60 % | [STL](STL/Frog_Body.stl), [3MF](3MF_Bambu_P2S/Frog_1_Body_green.3mf) |
| Back cover | 1 | green | 4 | 40 % | [STL](STL/Frog_Back_Cover.stl), [3MF](3MF_Bambu_P2S/Frog_2_Back_Cover_green.3mf) |
| Eye | 2 | white | 3 | 100 % | [STL](STL/Frog_Eye_White_x2.stl), [3MF](3MF_Bambu_P2S/Frog_3_Eyes_white.3mf) |
| Pupil | 2 | black | 3 | 100 % | [STL](STL/Frog_Pupil_Black_x2.stl), [3MF](3MF_Bambu_P2S/Frog_4_Pupils_black.3mf) |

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

The stability was only simulated, with the rubber feet and 60 % infill. The snap-fit cover and the eye fit are untested. Have someone with experience check the design first.

## License

[CC BY-NC 4.0](LICENSE), Copyright (c) 2026 [mariseih](https://github.com/mariseih). You may share and adapt the model with attribution, but not use it commercially.

---

<p align="center"><em>The 3D-printed frog stand was designed with the help of Claude (Anthropic), based on my own sketch and measurements.</em></p>
