This page describes how to set up the stepper motors which control the X, Y, and Z axes of BotRoss.

## Hardware

- Stepper motor (4): [Kysan SKU 1124090](http://www.kysanelectronics.com/Products/Detail.php?recordID=7850)
- Motor driver (4): [DRV8825](https://www.pololu.com/product/2133)
- 50 uF capacitor (4)
- 12V power supply

## Layout

Follow the minimal wiring diagram from the motor driver's page:

![minimal wiring diagram](https://a.pololu-files.com/picture/0J4232.600.png?f2f6269e0a80c41f0a5147915106aa55)

The capacitor between motor power and ground is **absolutely required** (though it can be as weak as 47 uF).

Connect each stepper motor according this table:

| motor wire | driver pin |
|------------|------------|
| blue       | B2         |
| yellow     | B1         |
| red        | A1         |
| green      | A2         |

The ENABLE, STEP, and DIR pins should be connected according to [config.py](https://github.com/BotsForRoss/PyCNC/blob/master/cnc/config.py) (using BCM layout).

## Calibration

Each motor driver must have its current limit set. Failing to set the current limit will damage the motor.

1. Disconnect the four motor pins.
1. Set RESET and SLEEP high using logic voltage. ENABLE can be floating.
1. Confirm the motor power supply outputs 12V.
1. Confirm there is a 50 uF capacitor between VMOT and motor GND.
1. Connect the motor power supply.
1. Measure the FAULT pin. If it is low, the driver is damaged.
1. Measure the reference voltage using the top of the potentiometer and motor GND. Adjust the potentiometer so that the reference voltage reads 750 mV.