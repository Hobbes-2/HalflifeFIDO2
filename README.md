## GOBIKEY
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


## Firmware setup instructions

First, make sure that you have Python and its dependencies installed on your computer.
Make a python enviornment in a folder youve created made specifically for Zephyr projects.
Install west and initialize it - update it too.
Install the zephyr python dependencies (west zephyr-export
and then install zephyr/scripts/requirements.txt)
Next, install the zephyr SDK. You can find the instructions for your computer at https://docs.zephyrproject.org/latest/develop/toolchains/zephyr_sdk.html.
Now go into your zephyr projects folder and run west build -p always \
    -b nrf52840dk/nrf52840 \
    zephyr/samples/hello_world
Thisll make a basic zephyr project to make sure its working. You should have a .bin, .hex, and .elf file.

Make a new folder for this specific project, and make a board.yml file in it. Fill it in with
board:
  name: my_security_dongle
  full_name: My Custom Security Dongle
  vendor: others
  socs:
    - name: nrf52840
Next, make a Kconfig file (nano Kconfig.my_security_dongle) and check which SOC versions Zephyr supports (grep -R "SOC_NRF52840_Q" \
    ~/zephyrproject/zephyr/soc/nordic)
In the same folder, make a dts file. (nano my_security_dongle_nrf52840.dts)
The basics for this file will be:
/dts-v1/;

#include <nordic/nrf52840_qfaa.dtsi>

/ {
    model = "My Custom Security Dongle";
    compatible = "others,my-security-dongle";

    chosen {
        zephyr,sram = &sram0;
        zephyr,flash = &flash0;
    };
};
at least for now.
Now set the default configs for the board. (nano my_security_dongle_nrf52840_defconfig). For now, put CONFIG_GPIO=y
CONFIG_SERIAL=y
CONFIG_UART_CONSOLE=y
CONFIG_CONSOLE=y
in it.
Now, make a test application by running
cd ~/zephyrproject/my-security-key

mkdir -p src
nano CMakeLists.txt

and put

cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(my_security_key)
target_sources(app PRIVATE src/main.c)

in it.
Now make a config file (nano prj.conf) and change the Kconfig file to
CONFIG_GPIO=y
CONFIG_PRINTK=y
CONFIG_SERIAL=y
CONFIG_CONSOLE=y
CONFIG_UART_CONSOLE=y

Make a new src folder above your boards and put a main.c file in it.

#include <zephyr/kernel.h>
#include <zephyr/sys/printk.h>

int main(void)
{
    printk("Custom nRF52840 Security Dongle\n");
    printk("Zephyr is running!\n");

    while (1) {
        printk("System alive\n");
        k_sleep(K_SECONDS(5));
    }

    return 0;
}

The above is what main.c will be for now.
Now build it. Run
source ~/zephyrproject/.venv/bin/activate

cd ~/zephyrproject

west build -p always \
    -b my_security_dongle/nrf52840 \
    ~/zephyrproject/my-security-key \
    -- -DBOARD_ROOT=$HOME/zephyrproject/my-security-key

and it should come out as a hex, elf, bin, and dts file.
Up next, we gotta configure MCUboot with zephyr. Since I wont explain it as well as the official instructions, use the https://docs.mcuboot.com/readme-zephyr.html zephyr docs to learn how.
Now build it!
(west build -p always \
    -b my_security_dongle/nrf52840 \
    --sysbuild \
    ~/zephyrproject/my-security-key)

Connect board to a swd programmer (like a raspberry pi) via the SWDIO and SWDCLK pins, GND to GND and the 3.3v ref on SWD programmer to the VTref on your board.
Identify it on your programmer and run "west flash" after connecting your progammer to computer. This command may change depending on what exact system your using.

Now were all set to put our actual code in main.c!

## IMPORTANT

The rules above are for uploading custom code and such into a zephyr project - for this project, we will be using the sample FIDO2 CTAP2 project that is provided with the install of Zephyr on your computer. This comes with the needed main.c, config file, and cmake file. Those files are uploaded in this repo, although you will still need to set up your zephyr enviornment for this project and its uploading to work.

## As of current, all code in the firmware folder is property of Zephyr, and I claim no ownership of such.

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
