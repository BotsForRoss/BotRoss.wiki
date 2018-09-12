TODO: Fill in each section with details.

* [G0 - Rapid Move](#g0---rapid-move)
* [G1 - Linear Move](#g1---linear-move)
* [G2 - Circular Move, Clockwise](#g2---circular-move-clockwise)
* [G3 - Circular Move, Counter-clockwise](#g3---circular-move-counter-clockwise)
* [G4 - Dwell](#g4---dwell)
* [G17 - XY Plane Select](#g17---xy-plane-select)
* [G18 - ZX Plane Select](#g18---zx-plane-select)
* [G19 - YZ Plane Select](#g19---yz-plane-select)
* [G20 - Set Units to Inches](#g20---set-units-to-inches)
* [G21 - Set Units to Millimeters](#g21---set-units-to-millimeters)
* [G28 - Move to Origin (Home)](#g28---move-to-origin-(home))
* [G90 - Set to Absolute Positioning](#g90---set-to-absolute-positioning)
* [G91 - Set to Relative Positioning](#g91---set-to-relative-positioning)
* [M2 / M30 - Program End](#m2-/-m30---program-end)
* [M72 - Play Sound](#m72---play-sound)
* [M84 - Disable Stepper Motors](#m84---disable-stepper-motors)
* [M111 - Enable Debug Mode](#m111---enable-debug-mode)
* [M114 - Get Current Position](#m114---get-current-position)
* [T - Select Extruder](#t---select-extruder)

### G0 - Rapid Move

```G-code
G0 X10  (move to x-coordinate 10 at max speed)
G0 E50  (move to extruder to 50 at max speed)
G0 X20 Y20 Z30 E30  (move several axes at once)
```

### G1 - Linear Move

```G-code
G1 X10 F1000  (move to x-coordinate 10 at 1000 mm/minute)
```

### G2 - Circular Move, Clockwise

### G3 - Circular Move, Counter-clockwise

### G4 - Dwell

```G-code
G4 P5  (wait 5 seconds)
```

### G17 - XY Plane Select

### G18 - ZX Plane Select

### G19 - YZ Plane Select

### G20 - Set Units to Inches

### G21 - Set Units to Millimeters

This is the default setting.

### G28 - Move to Origin (Home)

### G90 - Set to Absolute Positioning

This is the default setting.

```G-code
G90
G0 X10  (move x-axis to 10 units)
G0 X10  (do nothing)
```

### G91 - Set to Relative Positioning

```G-code
G91
G0 X10  (move x-axis 10 units)
G0 X10  (move x-axis another 10 units)
```

### M2 / M30 - Program End

### M72 - Play Sound

```G-code
M72 P3  (play audio #3)
```

The `AUDIO_FILES` variable in [config.py](https://github.com/BotsForRoss/PyCNC/blob/master/cnc/config.py) defines what `P` argument maps to what audio file. Only WAV files are supported.

The command is non-blocking (asynchronous). A `M27` command will cancel any audio from a previous `M27` command before playing its own.

### M84 - Disable Stepper Motors

### M111 - Enable Debug Mode

### M114 - Get Current Position

### T - Select Extruder

```G-code
T3  (select the third extruder)
```

Select an extruder, effectively selecting a paint color.

Extruders are numbered 0 through 5.