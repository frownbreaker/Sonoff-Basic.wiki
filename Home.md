# Introduction
* First Python 3 latest, pip install esptool
* Find the USB port in Device manager Comm ports

# Backup existing firmware

`
c:\Program Files\Python37\Lib\site-packages>esptool.py  --port COM3 --baud 115200 read_flash 0x00000 0x100000 sonoff-basic-backup.bin
esptool.py v2.8
Serial port COM3
Connecting....
Detecting chip type... ESP8266
Chip is ESP8285
Features: WiFi, Embedded Flash
Crystal is 26MHz
MAC: dc:4f:22:fa:78:13
Uploading stub...
Running stub...
Stub running...
1048576 (100 %)
1048576 (100 %)
Read 1048576 bytes at 0x0 in 98.6 seconds (85.1 kbit/s)...
Hard resetting via RTS pin...`

# Wipe

`c:\Program Files\Python37\Lib\site-packages>esptool.py  --port COM3 erase_flash
esptool.py v2.8
Serial port COM3
Connecting....
Detecting chip type... ESP8266
Chip is ESP8285
Features: WiFi, Embedded Flash
Crystal is 26MHz
MAC: dc:4f:22:fa:78:13
Uploading stub...
Running stub...
Stub running...
Erasing flash (this may take a while)...
Chip erase completed successfully in 3.3s
Hard resetting via RTS pin...`

# Flash Custom Firmware

`
c:\Program Files\Python37\Lib\site-packages>esptool.py  --port COM3 write_flash -fs 1MB -fm dout 0x0  tasmota.bin
esptool.py v2.8
Serial port COM3
Connecting....
Detecting chip type... ESP8266
Chip is ESP8285
Features: WiFi, Embedded Flash
Crystal is 26MHz
MAC: dc:4f:22:fa:78:13
Uploading stub...
Running stub...
Stub running...
Configuring flash size...
Compressed 591504 bytes to 410198...
Wrote 591504 bytes (410198 compressed) at 0x00000000 in 36.6 seconds (effective 129.3 kbit/s)...
Hash of data verified.

Leaving...
Hard resetting via RTS pin...`