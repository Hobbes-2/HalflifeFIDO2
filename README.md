GOBIKEY
(NOT a Yubikey)

This is for week 5 of Hackclub Half Life, and its a fairly simple (?) key thingy. It consists of USB A connection, a nRF52840 QIAA chip, two buttons, two lights, and some GPIO pins for testing purposes. It is not only for passwords and 2FA (although that was the original purpose), and should double as a devboard kinda thing if i did it right. 

I was looking into computer protection software and hardware, things like yubikeys. Turns out, theyre pretty expensive :/ So, I decided I might as well make my own that can also double just as a testable board! (In theory). The entire things was made in KiCad, with parts sourced from Digikey and JLCPCB. (See BOM)

Without further adeu, my (please please dont slime me for my bad wiring) designs:





Schematics












<img width="1076" height="712" alt="Screenshot_20261220_143448" src="https://github.com/user-attachments/assets/c47372a9-81f9-443b-926a-e3a019861c06" />









PCB












<img width="553" height="798" alt="Screenshot_20261220_143440" src="https://github.com/user-attachments/assets/d3081423-9235-4f26-9d02-61e01133918a" />










Render











<img width="478" height="656" alt="Screenshot_20261220_114346" src="https://github.com/user-attachments/assets/819d068e-76eb-4515-ad92-9bffec091343" />













Despite it being a simple board (for some ig), it took a lot of mental brainpower for me to complete this, and im not sure if it even works properly (try at own risk lol). It was inspired in part by this (https://docs.nordicsemi.com/r/bundle/ug_nrf52840_dongle/page/ug/nrf52840_dongle/kit_hw_content.html), and yubikeys in general.


To install the firmware, for now just look at this (https://docs.zephyrproject.org/latest/services/authentication/fido2/index.html), im not done with the firmware yet.



## Bill of Materials (BOM)

| Part | Quantity | Unit | Total (USD) | Vendor |
|---|---:|---:|---:|---|
| Button | 2 | $0.54 | $1.08 | [DigiKey](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/434133025816/9950810) |
| LED | 2 | $0.19 | $0.38 | [DigiKey](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/150060VS55040/8557182) |
| 1k Resistor | 2 | $0.10 | $0.20 | [DigiKey](https://www.digikey.com/en/products/detail/vishay-dale/CRCW06031K00FKEA/1174668) |
| 10k Resistor | 2 | $0.10 | $0.20 | [DigiKey](https://www.digikey.com/en/products/detail/vishay-dale/CRCW060310K0FKEA/1174782) |
| nRF52840 QFAA Chip | 1 | $8.01 | $8.01 | [DigiKey](https://www.digikey.com/en/products/detail/nordic-semiconductor-asa/NRF52840-QFAA-F-R/15929812) |
| 3.3V Regulator | 1 | $0.29 | $0.29 | [DigiKey](https://www.digikey.com/en/products/detail/diodes-incorporated/AP2112K-3-3TRG1/4470746) |
| USB Controller | 1 | $5.12 | $5.12 | [DigiKey](https://www.digikey.com/en/products/detail/silicon-labs/CP2102N-A02-GQFN20/9863475) |
| 1µF Capacitors | 2 | $0.33 | $0.66 | [DigiKey](https://www.digikey.com/en/products/detail/tdk/FG28X5R1H105KRT00/7384818) |
| PCB | 1 | $10.70 | $10.70 | [JLCPCB](https://cart.jlcpcb.com/shopcart/cart/) |
| **Total** | | | **$26.64** | |

*Note: Total cost excludes shipping.*
