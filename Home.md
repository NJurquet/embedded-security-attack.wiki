# Attack The Vault! - Write-up

## Asset description

The Arduino is a vault. Inside the vault, there is a **secret keyphrase stored**.

The vault will prompt you to input a **password**. When correctly entered, a hash of the secret keyphrase is replied, along with the associated salt.
**That hash and salt constitutes the assets we are trying to obtain.**

## Attack tree

Here are some key points that will help us find the right attack:
- We have **physical access** to the target.
- The **target needs to be functional** after the attack, otherwise we would not get access to the rest of the system.
- Assets: Either the **password** that would get us access to the secret keyphrase hash, or the **keyphrase hash** itself.
- Attacker: **Any layperson having access to the hardware** should be able to perform the attack.

Several attacks are well known for their use against a login/authentication prompt.

1. The first idea would be to test all **most common passwords** in case the user has set a low security password.
Considering we are trying to attack a target that used a higher security password and that it is not the subject of this write up, we will skip that part.

2. One common method used by low security programs for checking if a password is indeed the right one is to compare each character one by one.
Testing a password having common characters with the correct password might take more time to process than a completely wrong password, as it usually exit a loop early when finding a particular character is wrong.
It would therefore be a good motivation to do a **Timing Attack**. We would test every character and see which one get the highest processing time, and repeat for each character of the password.
Nevertheless, even if it was possible in this case, it would be very easy to add a fixed processing time (by for example, adding a dynamic processing delay) to counter that approach.

3. Another method would be to analyse the power consumption of the attack target by performing a **Power Analysis**.
It can be easily done by adding a shunt resistor between the supply and the target and measure power across that resistor.
The advantage of this method is that it does not depend on the processing time but rather on the power consumed.
As the power consumption when processing the password and sleeping is different, we could get insights on correct password characters.

4. A probably better method, but more difficult to implement, would be to find a way to completely bypass the password.
**Fault Injection** consist on injecting a fault on a target with the intention of making the program or hardware fail at a specific point in time or location.
In particular, **Voltage Glitching** could be used to short-circuit the target power supply for a very short time at the right moment.
It would allow to glitch the part of the program that checks the password, so that it would fall into an access granted state.

We are some motivated engineers, so **let's try out a Voltage Glitch on the Arduino!**

### Vulnerability severity assessment

To help us score the severity of the vulnerability we are trying to exploit, we can use the _Common Vulnerability Scoring System_ (CVSS), an open framework for communicating the characteristics and severity of software vulnerabilities.
The US _National Institute of Standards and Techology_ (NIST) provide a great tool to calculate the vulnerability severity based on the attack.
Their [CVSS v4.0 calculator](https://nvd.nist.gov/vuln-metrics/cvss/v4-calculator) indicates a **6.9/10 severity score**, classified as Medium.

Here is the evaluation code:
```
CVSS:4.0/AV:P/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:A/S:P/AU:Y/R:A/V:C/U:Red
```

While this score is not highly critical because it requires a physical access to the hardware, it is still very severe considering:
- The attack is not complex
- No privileges or user interaction are needed
- It can be completely automated
- Attacks and solutions to simplify them already exist
- It poses significant risks in terms of confidentiality and integrity if someone enters the system to get access to or modify user's data

## Hardware needed

- `ChipWhisperer Nano`: to perform the attack
- `Arduino UNO`: the target
- `USB to TTL/UART adapter`: for serial communication
- `Breadboard`: the circuit
- `Wires`: enough of them to make the circuit
- `1k resistor`: glitch current limiting resistor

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

|  ATmega328P  |  Arduino  | Adapter |
|:------------:|:---------:|:-------:|
|   `Pin 1`    |  `Reset`  |         |
|   `Pin 7`    |           |  `5V`   | 
|   `Pin 8`    |           |  `GND`  |
|   `Pin 9`    | `Pin 9` ATmega328P socket (internal osc) |  |
|   `Pin 10`   | `Pin 10` ATmega328P socket (internal osc) |  |
|   `Pin 20`   |           |  `5V`   | 
|   `Pin 22`   |           |  `GND`  |

By plugging the adapter in, connecting the `RX`/`TX` pins of the adapter to each of the Arduino digital pins in turn (check out the awesome [ATmega328P pinout diagram](https://circuitstate.com/wp-content/uploads/2023/01/ATmega328P-28-DIP-Pinout-Diagram-Rev-0.5-CIRCUITSTATE-Electronics-1_1.png) from CircuitState for Arduino pins reference) and pressing the `RESET` button on the Arduino, we can see that there is only 2 pins, **`16` and `17` (10 and 11 on the Arduino)**, that makes the adapter RX/TX LED blink (some that should not be taken into account might have a constant voltage leaving the LED on), meaning that **we found 2 pins communicating in serial**.
_If the LED shows a red color, RX/TX pins might have been inverted._

Opening a new PuTTY session with 9600 baud rate on the adapter port resulted in getting the password prompt terminal:

> [!NOTE]
> Several baud rates could have been used, so the most common ones were tested: 9600 and 115200

<div align="center">
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/89278084-33aa-4aed-a823-d3296899f2b9" />
</div>

## Attack implementation

## Proposed counter-measures