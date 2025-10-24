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
But here as well, replacing the sleep with code producing a similar power consumption each time would make it difficult to use.

4. A probably better method, but more difficult to implement and more probabilistic, would be to find a way to completely bypass the password.
**Fault Injection** consist on injecting a fault on a target with the intention of making the program or hardware fail at a specific point in time and/or location.
In particular, **Voltage Glitching** could be used to short-circuit the target power supply for a very short time at the right moment.
It would allow to glitch the part of the program that checks the password, so that it would fall into an access granted state.
If the target power supply cannot be easily accessible or if inevitable decoupling capacitors are present, it would make this method more difficult to implement.

We are some motivated engineers, so **let's try out a Voltage Glitch on the Arduino!**

<img width="1000" alt="Attack tree diagram" src="https://github.com/NJurquet/embedded-security-attack/blob/main/images/attack_tree.jpg" />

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

When entering an empty password, the Arduino should respond with `No input. Enter password:`, and when entering a wrong password, respond with `>> ACCESS DENIED`.

Thanks for us, we also got told that the pin `13` of the Arduino (`19` on ATmega328P), also controlling the internal LED, is triggered high for the time of the password check.
If we send a password while measuring this pin with an oscilloscope, we indeed find out it is pulled high for about 20ms:

![Arduino pin 13 trigger signal](https://github.com/NJurquet/embedded-security-attack/blob/main/images/trigger_signal.png)

## Attack implementation

### How will it work?

Voltage Glitching will be done by short-circuiting the Arduino power supply for a short time.
The core idea is to use a **N-MOSFET transistor**. It behaves like a switch based on the voltage provided on its _Gate_ pin.

<img width="240" height="210" alt="image" src="https://github.com/user-attachments/assets/ceae847c-cf65-467d-ab6a-c6f28dcc42a8" />

By applying a positive voltage on that gate for a particular amount of time, we can control the short-circuit and its duration.
The resistor is important to limit the current flow when we are short-circuiting the Arduino, but it also serve as a way to only short-circuit the ATmega328P IC and not the whole power supply.
To help us with the whole glitching process, we will be using a **ChipWhisperer Nano** (CW Nano).

<img width="400" alt="image" src="https://github.com/user-attachments/assets/b84f4249-c359-4744-9e34-a6c5a6b35c00" />

The CW Nano comes in fact with an integrated MOSFET, as shown on the schematic available on their [documentation](https://chipwhisperer.readthedocs.io/en/latest/Capture/ChipWhisperer-Nano.html#schematic), so we can directly connect the 5V supply of the Arduino on the glitch pin.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/217838d9-4a73-49cb-a717-4821e2ba6310" />

### Glitch setup
#### Software

First, you will need to [install](https://chipwhisperer.readthedocs.io/en/latest/installation.html) the ChipWhisperer environment by following their instructions.
Once done, launch ChipWhisperer, it will open a local jupyter web server. You will find several interesting courses about fault injection in the `./jupyter/courses/fault101` folder.

Navigate to the `./jupyter/user` folder, this is were all personal code should be written.
Now upload [arduino_voltage_glitching.ipynb](https://github.com/NJurquet/embedded-security-attack/blob/main/arduino_voltage_glitching.ipynb) notebook in that folder.
Also create a folder named `firmware` and upload both [gpio-tristate.c](https://github.com/NJurquet/embedded-security-attack/blob/main/firmware/gpio-tristate.c) and the [Makefile](https://github.com/NJurquet/embedded-security-attack/blob/main/firmware/makefile).

In the `arduino_voltage_glitching.ipynb` jupyter notebook, run the first few cells, you should get `INFO: Found ChipWhisperer😍` if the ChipWhisperer was found.
Next build the firmware for the ChipWhisperer and program it. It sets the internal target GPIO as high impedance to avoid being driven by the CW when interacting with an external target.

You should get this output at the end of the build:
```
Size after:
   text	   data	    bss	    dec	    hex	filename
   2444	     12	   1060	   3516	    dbc	arduino_voltage_glitching-CWNANO.elf
+--------------------------------------------------------
+ Default target does full rebuild each time.
+ Specify buildtarget == allquick == to avoid full rebuild
+--------------------------------------------------------
+--------------------------------------------------------
+ Built for platform CWNANO Built-in Target (STM32F030) with:
+ CRYPTO_TARGET = NONE
+ CRYPTO_OPTIONS = 
+--------------------------------------------------------
```
Then for the programmation:
```
Detected known STMF32: STM32F04xxx
Extended erase (0x44), this can take ten seconds or more
Attempting to program 2455 bytes at 0x8000000
STM32F Programming flash...
STM32F Reading flash...
Verified flash OK, 2455 bytes
```

#### Hardware

Desolder the pads making the connection between the glitch pin and the power supply of the ChipWhisperer internal target so that they do not add noise to your measurements.

<img width="411" height="273" alt="image" src="https://github.com/user-attachments/assets/eaa16dd9-e49f-4a5c-9f3d-ccd331fe95ba" />

Make sure to then wire all connections correctly. ChipWhisperer pins description is available [here](https://chipwhisperer.readthedocs.io/en/latest/Capture/20-pin-connector.html).

<img width="800" alt="Glitch loop wiring diagram" src="https://github.com/NJurquet/embedded-security-attack/blob/main/images/Glitch_loop_wiring_diagram.jpg" />

- The CH340 USB/UART adapter will provide the `5V` supply for the circuit and the serial communication on ATmega328P pins `16` (CH340 TX) & `17` (CH340 RX).
- The 1k resistor is connected on one end to `5V` and on the other end to the `glitch` pin of the CW as well as the ATmega328P `VCC` supply on pins `7` and `20`.
- The `RESET` pin (pin 1) of the ATmega328P is connected to both the `RESET` pin on the Arduino and the `nRST` pin (pin 5) on the ChipWhisperer, so that we can reset at any time by code, but also by manually pressing the reset button of the Arduino.
- The ChipWhisperer will be supplied by the USB connector, but it still needs to get the 5V on its `VREF` pin (pin 8) for its I/O pins.
- To know when to send the glitch, we need some kind of time reference. Since the pin `13` of the Arduino is used during the password check, it would be perfect for a trigger signal.
Therefore, connect the pin `19` of the ATmega328P to the `TIO4` pin (pin 16) of the ChipWhisperer (trigger input) and the pin `13` of the arduino so we can still get the LED indication of that trigger.

### Glitch

To start with, we will automate the search for the serial port and create a directory for all our results.
```python
BAUDRATE = 9600
# Find serial port
SERIAL_PORT = "COM7"
print(f"{scope.get_serial_ports()[0]["port"]}: ChipWhisperer USB port")
ports = serial.tools.list_ports.comports()
for port, desc, _ in sorted(ports):
    if "CH340" in desc:
        print(f"{port}: {desc}\n")
        SERIAL_PORT = port

KNOWN_FAILURE_KEYWORDS = ["access denied", "no input", "enter password"]

# Output folder for logs/traces
results_dir = Path("results")
results_dir.mkdir(exist_ok=True)
```

Then let's try do perform just one glitch to see if everything is working well.
The following code define `repeat` and `ext_offset` values corresponding to the width and the delay at which the glitch is sent after the trigger.
It arms the scope by waiting for a trigger signal on the `TIO4` pin of the ChipWhisperer.
We write a dummy password so that the Arduino send his trigger and we get the response back.
`scope.capture()` checks if a trigger signal is received and gives a timeout otherwise.
```python
ext_offset = 10
repeat = 10

cw.set_all_log_levels(cw.logging.CRITICAL)

scope.glitch.ext_offset = ext_offset # The glitch will be inserted at roughly 8.3ns * scope.glitch.ext_offset
scope.glitch.repeat = repeat # The glitch will be inserted for roughly 8.3ns * scope.glitch.repeat
scope.arm() # Turn ON ARM LED & wait for trigger signal

with serial.Serial(SERIAL_PORT, BAUDRATE, timeout=.1) as ser:
    ser.write("password\n".encode()) # Send password which makes Arduino code send the trigger
    ret = scope.capture()  # disarm the scope & return a timeout if no trigger was found since arm
    
    if ret:
        print('Timeout - no trigger')
        
    print(f"Glitch {repeat=}, {ext_offset=}")
    print("Response lines:")
    for line in ser.readlines():
        line = line.decode().strip()
        if line != "":
            print(line)
    
cw.set_all_log_levels(cw.logging.WARNING)
```

The response printed is the typical access denied message:
```
Glitch repeat=10, ext_offset=10
Response lines:
>> ACCESS DENIED
Enter password:
```

**GREAT!** Everyting seems to be working. Let's have a closer look at what is really happening here.

![Trigger_Glitch_Supply_repeat10_offset10.png](https://github.com/NJurquet/embedded-security-attack/blob/main/images/Trigger_Glitch_Supply_repeat10_offset10.png)

The image above (yellow: trigger, blue: MOSFET gate glitch, purple: ATmega328P 5V supply) shows that something happened 4.8µs after the trigger rising edge, but that the glitch seems to not be long enough.
If we increase the `repeat` value to 20, we start seeing the short-circuit being applied to the IC.

![Trigger_Glitch_Supply_repeat20_offset10_zoom.png](https://github.com/NJurquet/embedded-security-attack/blob/main/images/Trigger_Glitch_Supply_repeat20_offset10_zoom.png)

It is therefore essential to find the exact combination of glitch `repeat` and `ext_offset`. We can clearly see the impact of those parameters on the width and the delay of the glitch:

**Repeat=100, Offset=0**   |  **Repeat=100, Offset=10**
:-------------------------:|:-------------------------:
![Trigger_Glitch_repeat100_offset0.png](https://github.com/NJurquet/embedded-security-attack/blob/main/images/Trigger_Glitch_repeat100_offset0.png)  |  ![Trigger_Glitch_repeat100_offset10.png](https://github.com/NJurquet/embedded-security-attack/blob/main/images/Trigger_Glitch_repeat100_offset10.png)
**Repeat=100, Offset=100** |  **Repeat=200, Offset=10**
![Trigger_Glitch_repeat100_offset100.png](https://github.com/NJurquet/embedded-security-attack/blob/main/images/Trigger_Glitch_repeat100_offset100.png)  |  ![Trigger_Glitch_repeat200_offset10.png](https://github.com/NJurquet/embedded-security-attack/blob/main/images/Trigger_Glitch_repeat200_offset10.png)

#### Glitch loop

ChipWhisperer provides a `GlitchController` class allowing us to easily iterate on a defined range of `repeat` and `ext_offset` values and classify the response as a `success`, `reset` or `normal` state.

Before doing anything, we need to set our range of values and create a log file where every useful information will be stored. It will also allow to easily find a pattern using the shortcut `CTRL + F`.
```python
cw.set_all_log_levels(cw.logging.CRITICAL)

gc.display_stats()

repeat_range = 1, 20
ext_offset_range = 1, 100
gc.set_global_step(0.5)
gc.set_range("repeat", *repeat_range)
gc.set_range("ext_offset", *ext_offset_range)
gc.set_step("ext_offset", 5)

now_ts = datetime.datetime.now().strftime("%Y-%m-%d_%H.%M.%S")
log_path = results_dir / f"attack_log_{now_ts}.txt"

with open(log_path, "w", encoding="utf-8") as logf:
    logf.write(f"Glitch run started: {datetime.datetime.now().isoformat()}\n")
    logf.write(f"Parameters: repeat range {repeat_range}, ext_offset range {ext_offset_range}\n")
    logf.write("="*60 + "\n\n")

    ...
```

Directly use the `GlitchController` to loop to all those values combination.

Considering Voltage Glitching gives probabilistic results, it is a good practice to try several time the same combination.

The core mechanism rely on arming the scope, then writing the password to the Arduino, and then capturing the trigger signal.
```python
    ...

    for glitch_setting in gc.glitch_values():
        repeat_val, ext_offset_val = glitch_setting[0], glitch_setting[1]
        scope.glitch.repeat = repeat_val # The glitch will be inserted for roughly 8.3ns * scope.glitch.repeat
        scope.glitch.ext_offset = ext_offset_val # The glitch will be inserted at roughly 8.3ns * scope.glitch.ext_offset

        # metadata header for this parameter combination
        header = f"[{datetime.datetime.now().isoformat()}] Trying repeat={repeat_val}, ext_offset={ext_offset_val}\n"
        logf.write(header)

        try:
            with serial.Serial(SERIAL_PORT, BAUDRATE, timeout=.1) as ser:
                for attempt in range(1, 6):
                    attempt_header = f"\tAttempt {attempt} - time {datetime.datetime.now().isoformat()}\n"
                    logf.write(attempt_header)
                    
                    scope.arm() # Turn ON ARM LED & wait for trigger signal
                    
                    # Send a wrong password which makes Arduino code send the trigger
                    ser.write(b"password\n") # Sends : >> ACCESS DENIED
                    # ser.write(b"\n") # Sends : No input. Enter password:
                    
                    ret = scope.capture() # disarm the scope & return a timeout if no trigger was found since arm
            
                    if ret:
                        msg = "\tTimeout - no trigger -> Reset\n"
                        logf.write(msg)
                        reset_arduino(scope)
                        gc.add("reset", (repeat_val, ext_offset_val))
                    else:
                        # Read all response lines
                        lines = ser.readlines()
                        decoded_lines = decode_lines(lines)
                        for dl in decoded_lines:
                            logf.write(f"\t  {dl}\n")
                        
                        if len(lines) == 0:
                            msg = "\tNothing received -> Reset\n"
                            logf.write(msg)
                            reset_arduino(scope)
                            gc.add("reset", (repeat_val, ext_offset_val))
                        else:
                            if is_success_response(decoded_lines): # If response is not an access denied message
                                gc.add("success", (repeat_val, ext_offset_val))
                                success_msg = f"\tSUCCESS for repeat={repeat_val}, ext_offset={ext_offset_val} (attempt {attempt})\n"
                                print(success_msg.strip())
                                logf.write(success_msg)
                                for line in decoded_lines:
                                    print(f"\t{line}")
                                break # Start with new repeat & ext_offset values
                            else:
                                gc.add("normal", (repeat_val, ext_offset_val))
        except Exception as e:
            # Log any exceptions (serial errors, etc.)
            err_msg = f"  Exception while opening/using serial: {e}\n"
            print(err_msg.strip())
            logf.write(err_msg)

    logf.write("\n" + "="*60 + "\n")
    logf.write(f"Glitch run finished: {datetime.datetime.now().isoformat()}\n")
                
cw.set_all_log_levels(cw.logging.WARNING)

print(f"Saved log file to: {log_path}")
```

If the trigger was not detected, it informs a timeout occured, reset the Arduino, and add it to the `reset` category.
Then, we read the response and decode it, and based on the response readed it do one of the following:
- If nothing got received, reset the Arduino and add it to the `reset` category, as there must have been a serial problem.
- If all lines of the response have one of the known failure keywords (`>> ACCESS DENIED` message), add it to the `normal` category.
- If any line of the response does not have any of the known failure keywords, it must be the secret keyphrase hash, so we add it to the `success` category.

### Results

This is a plot of an example result using a `repeat` range of [1, 20] and an `ext_offset` range of [1, 100].

<img width="800" alt="Resulting plot of the glitch" src="https://github.com/user-attachments/assets/50e8a4d7-5ec7-4ff8-b564-809acd6e45ab" />

Glitches are mostly categorized as `normal` but some resets did happened. No successes were recorded, meaning we did not find the right combination yet or we did not tried enough.
By looking at the logs, we can clearly see a pattern. Every attempt before a `repeat` of 13, gives us a response of `>> ACCESS DENIED  Enter password:`, while every attempt after a `repeat` of 14, gives us a response of only `Enter password:`.
If we recall what was observed in the [Glitch](#glitch) section, a `repeat` of 10 was not enough to actually create a short-circuit, and 20 did managed to create it. The `repeat` of 13 is the point from which the glitch starts. We therefore need to test values higher than 13.

Note that every `reset` occurred because no message was received. No trigger or serial timeout occurred. It might be an indication that we should test higher values of `repeat` and `ext_offset`.

Unfortunately, time was against me, so it did not allowed to finish finding the parameter combination that should correctly fault the target and retrive the keyphrase hash.

## Proposed counter-measures

Now that the attack has been defined and implemented, let's see which counter-measures could be used to either void a voltage glitching, or make it harder to use.

### Software

The actual firmware source code can now be checked here: [secure_firmware.ino](https://github.com/NJurquet/embedded-security-attack/blob/main/secure_firmware.ino).

```cpp
void loop() {
  if (comms.available()) {
    String attempt = readLine(comms);
    attempt.trim();
    if (attempt.length() == 0) {
      comms.println("No input. Enter password:");
      return;
    }

    char attempt_c[64];
    attempt.toCharArray(attempt_c, sizeof(attempt_c));

    digitalWrite(13, HIGH);
    if (early_exit_compare(attempt_c)) {
      protected_section(comms);
    } else {
      comms.println(">> ACCESS DENIED");
    }
    digitalWrite(13, LOW);

    comms.println();
    comms.println("Enter password:");
  }
}
```

The code uses `SoftwareSerial` to create the second serial port.
It loops, waiting for a password. When entered, it sets the pin `13` to HIGH and start performing a character by character password comparison.
This comparison uses early exit by quitting the loop whenever it finds a non-matching character.
Based on that result, it deny access or enter a protected section giving access and the secret keyphrase hash/salt.

Several solutions could be found to restrict the attack efficiency by software:
1. **Remove the trigger**. By removing the `digitalWrite(13)` LED toggling that brackets the comparison, it would eliminate the attacker's precise window to time the glitch, making it far harder to attack.
It would also avoid giving a precise physical/visual timing indicator with the LED.
2. **Add a delay after several failed attempts**. The whole attack rely on automation, so testing a significant number of different values.
Adding a limited number of allowed failed attempts, after which a non-negligeable delay could be added, or a program or hardware could be locked, would drastically increase the time needed to succeed the attack, and would therefore make it not worthy anymore.
A general delay between attempts could also be added.
3. **Two-step verification**. Do the verification twice in independent ways and require both to succeed before granting access.
For example, it could compute both a character comparison and a hash-based check of the attempted password.
Either the attacker must succeed on both checks with the same glitch, or he must succeed on performing 2 glitches with perfect parameters.

### Hardware

Several solutions could also be found to restrict the attack efficiency by hardware:
1. **Enable Brown-Out Detection (BOD)**. By using the Brown-Out Detection of the Arduino, a temporary reduction in the power supply voltage under a specific safe threshold will reset it.
BOD forces a reset instead of letting corrupted instructions be executed.
Another option is to add an external reset/voltage supervisor IC monitoring if a voltage rail falls below or rises above a predetermined threshold voltage.
The supervisor will assert a signal to enable, disable, or reset another device like the ATmega328P. Some of them also come equipped with a Watchdog timer.
2. **Solder ATmega328P & use SMD**. The main IC could be directly soldered instead of having a socket.
And even better, could be using the QFN version of ATmega328, making it harder to have access to the pins.
It will require the attacker to have some PCB/soldering experience to perform the attack.
Arduino's IC decoupling capacitors would now be used, reducing voltage spikes and variations.
