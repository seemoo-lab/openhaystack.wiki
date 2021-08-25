Some nRF chips in a small form factor need to be flashed manually. Either by using a J-Link (which can be expensive) or a cheaper ST-Link in combination with openocd. 

## Steps 
1. [Install openOCD](http://openocd.org/doc-release/README.macOS)
2. Connect the pins to the correct ST-Link pins. A sample schematic of an nRF52 Beacon can be found below 
3. Build your firmware with the correct keys 
4. Run `openocd` with the correct configuration 
    ```bash
    openocd -f share/openocd/scripts/interface/stlink.cfg -f share/openocd/scripts/target/nrf52.cfg
    ```
   
    The first parameter here uses the configuration file for the connected interface (stlink-v2) and the second parameter loads the config file for the nrf52 boards 

5. Now `openocd` is running. You can connect to it using telnet: 
    ```bash
    telnet localhost 4444
    ```
   You can get all available commands using the `help` command 
6. Stop the execution with `halt` 
7. You can backup the existing firmware: 
    ```bash
    dump_image /Your/File/Path/flash.bin 0 0x40000`
    ```
8. Erase the flash using
   ```bash
    nrf5 mass_erase
   ```
9. Verify and program your device by using (use the .bin not .hex file) 
   ```bash
   program /your/path/to/the/firmware.bin verify
   program /your/path/to/the/firmware.bin
   ```
10. Resume the execution
   ```bash
   resume
   ```

This tutorial is largely based on comment of @sthorley [here](https://github.com/seemoo-lab/openhaystack/issues/35#issuecomment-828338751)

![NRF52 Pins](https://github.com/seemoo-lab/openhaystack/blob/main/Resources/Pins-NRF52832.jpg?raw=true)