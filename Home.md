# Attack The Vault! - Write-up

## Asset description

The Arduino is a vault. Inside the vault, there is a **secret keyphrase stored**.

The vault will prompt you to input a password. When correctly entered, a hash of the secret keyphrase is replied, along with the associated salt.
**That hash and salt constitutes the assets we are trying to obtain.**

## Attack tree

### Vulnerability severity assessment

## Hardware needed

- `ChipWhisperer Nano`: to perform the attack
- `Arduino UNO`: the target
- `USB to TTL/UART adapter`: for serial communication
- `Breadboard`: the circuit
- `Wires`: enough of them to make the circuit
- `MOSFET`: fault injection control

## Setup

First, get yourself an [Arduino UNO](https://store.arduino.cc/products/arduino-uno-rev3) which uses ATmega328P IC.

Then, download the firmware [secure_firmware.elf](https://github.com/NJurquet/embedded-security-attack/blob/main/secure_firmware.elf) we want to attack available on the repository.

Plug in the Arduino, find the serial port, and upload the firmware to the Arduino from a terminal:
```bash
avrdude -v -p atmega328p -c arduino -P [PORT] -b 115200 -U flash:w:secure_firmware.elf
```
> [!NOTE]
> On **Windows**, have a look in your Device Manager to find the COM port used.
> You might also need to install `avrdude` by downloading files on their [Release page](https://github.com/avrdudes/avrdude/releases) and adding the folder path to your System Environment Variables.
>
> On **Linux**, have a look in the `/dev` directory for a `ttyUSB`. You might also need to install `avrdude` with `sudo apt-get install avrdude`.

Now open a serial session at 115200 baud rate (the one used to upload the firmware), with [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for example, you should get the following message:

<div align="center">
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/f23a74e2-8d5e-473f-ae48-0ff3e96b6ff0" />
</div>

We get to see that there seems to be another way to access the prompt interface. It should ask us the password to enter.
An Arduino Uno only have 1 UART interface but others can be created from software.
Using a USB to TTL adapter, we could try to find which pins of the Arduino are used for the software serial RX/TX.

<div align="center">
<img width="50%" alt="uart-ttl-usb-adapter" src="https://github.com/user-attachments/assets/c5e32583-7392-4375-bd83-7f08fdfe0967" />
</div>

To start with, we first need to pull the ATmega328P out of his socket to have an isolated access without any decoupling capacitors, and make some connections.
The adapter will supply the 5V to the circuit. For the Arduino, either use the 5V supply from the adapter to power the Arduino, or use the usb cable.

| ATmega328P | Arduino | Adapter |
|:----------:|:-------:|:-------:|
|   Pin 1    |  Reset  |
|   Pin 7    |         |   5V    | 
|   Pin 8    |         |   GND   |
|   Pin 9    | Pin 9 socket (internal osc) |  |
|   Pin 10   | Pin 10 socket (internal osc) |  |
|   Pin 20   |         |   5V    | 
|   Pin 22   |         |   GND   |

By plugging the adapter in, connecting the RX/TX pins of the adapter to each of the Arduino digital pins in turn (check out the awesome [ATmega328P pinout diagram](https://circuitstate.com/wp-content/uploads/2023/01/ATmega328P-28-DIP-Pinout-Diagram-Rev-0.5-CIRCUITSTATE-Electronics-1_1.png) from CircuitState for Arduino pins reference) and pressing the `RESET` button on the Arduino, we can see that there is only 2 pins, **16 and 17 (10 and 11 on the Arduino)**, that makes the adapter RX/TX LED blink (some that should not be taken into account might have a constant voltage leaving the LED on), meaning that **we found 2 pins communicating in serial**.
_If the LED shows a red color, RX/TX pins might have been inverted._

Opening a new PuTTY session with 9600 baud rate on the adapter port resulted in getting the password prompt terminal:

> [!NOTE]
> Several baud rates could have been used, so the most common ones were tested: 9600 and 115200

<div align="center">
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/89278084-33aa-4aed-a823-d3296899f2b9" />
</div>

## Attack implementation

## Proposed counter-measures