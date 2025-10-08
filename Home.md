# Attack The Vault! - Write-up

## Asset description

The Arduino is a vault. Inside the vault, there is a **secret keyphrase stored**.

The vault will prompt you to input a password. When correctly entered, a hash of the secret keyphrase is replied, along with the associated salt.
**That hash and salt constitutes the assets we are trying to obtain.**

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

Now open a serial session at 115200 baud rate, with [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for example, you should get the following message:

<div align="center">
<img width="600" alt="image" src="https://github.com/user-attachments/assets/f23a74e2-8d5e-473f-ae48-0ff3e96b6ff0" />
</div>

We get to see that there seems to be another way to access the prompt interface. It should ask us the password to enter.