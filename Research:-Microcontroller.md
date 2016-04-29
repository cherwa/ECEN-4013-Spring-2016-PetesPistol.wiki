
Microcontroller:

I. Requirements:

   A. Must be powered by a small rechargeable or replaceable battery

   B. Must interface with the following components:

      1. Bluetooth Receiver/Transmitter (UART)
      2. IR Transmitter (PWM)
      3. LCD Screen (Serial or Parallel)
      4. LED Array (Serial)
      5. Physical Switches (General I/O)
      6. Audio Controller (Serial)

   C. The total numbers of needed ports are as follows:

      1. Set Up 1
         a. 1 x UART
         b. 1 x PWM
         c. 3 x General I/O

      2. Set Up 2
         ■ 3 x Serial

      3. Option 3
         ■ 2 x Serial
         ■ 1 x Parallel

II. Goals:

      1.  1 Inexpensive
      2. Low power consumption
      3. Program memory is sufficiently large
      4. Redundant I/O ports
      5. Small physical dimensions
      6. Programmable with C language
      7. Creates as little heat as possible

III. Options:
(Available in the next update)
{| class="wikitable"
|+
|-
|Manufacturer
|Atmel
|Microchip
|-
|Model
|ATmega1284
|PIC24FJ64GB002
|-
|Images
| image::http://i.imgur.com/FcuXZ9t.jpg [Atmel Chip]
| image::http://i.imgur.com/ffiNZMG.png [Microchip]
|-
|Architecture
|8-Bit
|16-bit
|-
|Max. Operating Frequency
|20 MIPS @ 20 MHz
|16 MIPS @ 32 MHz
|-
|Pin Count
|44
|28
|-
|Max I/O Pins
|32
|21
|-
|SPI
|3
|2
|-
|I2C
|1
|2
|-
|UART
|2
|2
|-
|Storage
|128 kB
|64 kB
|-
|Operating Voltage
|1.8 - 5.5 V
|2.0 - 3.6 V
|-
|Package
|SPDIP
|SPDIP
|-
|Price
|$7.67
|$3.64
|-

|}

IV. Selection:

The Atmel was chosen over the Microchip due to programming libraries available for use.


V. ATMEL 1284 Pinout:
[[File:example.jpg|link=http://serebii.net/anime/pokemon/251.gif|ATMELLayout]]

VI. Main Control Loop:

Requirements:

     1. Must orchestrate operation of attached devices
     2. Must fit on microcontroller’s on-board memory

VII. Control Flowchart:


References:

1.	Microchip.com, "PIC24FJ64GB004 Family Data Sheet.", 2016. [Online].
Available: http://ww1.microchip.com/downloads/en/DeviceDoc/39940d.pdf
[Accessed: 23- Feb- 2016].
2.	Atmel.com, "Atmel ATmega164A/164PA/324A/324PA/644A/644PA/1284/1284P Datasheet", 2016. [Online].
Available: http://www.atmel.com/. [Accessed: 23- Feb- 2016].
3.	Difference btw, "Difference btw | Diff Btw This vs. That", 2016. [Online].
Available: http://www.differencebtw.com/. [Accessed: 23- Feb- 2016].
4.	Electricstuff.co.uk, "Mike's Electric Stuff", 2016. [Online].
Available: http://electricstuff.co.uk/. [Accessed: 23- Feb- 2016].
5.	Belogic.com, "Uzebox - The ATMega Game Console", 2016. [Online].
Available: http://belogic.com/uzebox/index.asp. [Accessed: 23- Feb- 2016].
6.	Akizukidenshi.com, "Akizukidenshi Catalog", 2016. [Online].
Available: http://akizukidenshi.com/catalog/default.aspx. [Accessed: 23- Feb- 2016].
