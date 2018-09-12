TODO: Fill in each section with details.

* [G0 - Rapid Move](#G0---Rapid-Move)
* [G1 - Linear Move](#G1---Linear-Move)
* [G2 - Circular Move, Clockwise](G2---Circular-Move,-Clockwise)
* [G3 - Circular Move, Counter-clockwise](G3---Circular-Move,-Counter-clockwise)
* [G4 - Dwell](G4---Dwell)
* [G17 - XY Plane Select](G17---XY-Plane-Select)
* [G18 - ZX Plane Select](G18---ZX-Plane-Select)
* [G19 - YZ Plane Select](G19---YZ-Plane-Select)
* [G20 - Set Units to Inches](G20---Set-Units-to-Inches)
* [G21 - Set Units to Millimeters](G21---Set-Units-to-Millimeters)
* [G28 - Move to Origin (Home)](G28---Move-to-Origin-(Home))
* [G90 - Set to Absolute Positioning](G90---Set-to-Absolute-Positioning)
* [G91 - Set to Relative Positioning](G91---Set-to-Relative-Positioning)
* [M2 / M30 - Program End](M2-/-M30---Program-End)
* [M72 - Play Sound](M72---Play-Sound)
* [M84 - Disable Stepper Motors](M84---Disable-Stepper-Motors)
* [M111 - Enable Debug Mode](M111---Enable-Debug-Mode)
* [M114 - Get Current Position](M114---Get-Current-Position)
* [T - Select Extruder](T---Select-Extruder)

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