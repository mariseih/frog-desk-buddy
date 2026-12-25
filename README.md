# Frog Desk Buddy

A 3D-printed, frog-shaped desk stand for the "Cheap Yellow Display" (ESP32-2432S028R with USB-C).

It was made for the [CYD Time Clock](https://github.com/mariseih/cyd-time-clock), a touchscreen time clock with microSD logging and Telegram notifications. The software and its installation guide are in that repository.

## Parts

| Part | Quantity | Color | Walls | Infill | Files |
|---|---|---|---|---|---|
| Fit test, print this first | 1 | any | 2 | 15 % | [STL](STL/Frog_Fit_Test.stl), [3MF](3MF_Bambu_P2S/Frog_0_Fit_Test_green.3mf) |
| Body | 1 | green | 3 | 60 % | [STL](STL/Frog_Body.stl), [3MF](3MF_Bambu_P2S/Frog_1_Body_green.3mf) |
| Back cover | 1 | green | 4 | 40 % | [STL](STL/Frog_Back_Cover.stl), [3MF](3MF_Bambu_P2S/Frog_2_Back_Cover_green.3mf) |
| Eye | 2 | white | 3 | 100 % | [STL](STL/Frog_Eye_White_x2.stl), [3MF](3MF_Bambu_P2S/Frog_3_Eyes_white.3mf) |
| Pupil | 2 | black | 3 | 100 % | [STL](STL/Frog_Pupil_Black_x2.stl), [3MF](3MF_Bambu_P2S/Frog_4_Pupils_black.3mf) |

You also need 4 stick-on rubber feet, 8 mm round and 2 mm high.

## Printing

- PLA, 0.2 mm layers, no supports. All parts are already in print orientation
- The 3MF files carry the wall and infill settings and already contain two eyes and two pupils
- STL files hold no print settings, so set walls and infill in the slicer. Print two eyes and two pupils
- Choose your printer, nozzle and filament in Bambu Studio, then check the settings
- The body needs its 60 % infill, the weight keeps the stand steady

## Before use

- Remove the microSD card before fitting the board
- Stability was only simulated, with the rubber feet and 60 % infill. The snap-fit cover and the eye fit are untested. Have someone with experience check the design first

## Credits

The 3D-printed frog stand was designed with the help of Claude (Anthropic), based on my own sketch and measurements.

## License

[CC BY-NC 4.0](LICENSE), Copyright (c) 2026 [mariseih](https://github.com/mariseih). You may share and adapt the model with attribution, but not use it commercially.
