# g22 smartwatch reverse engineering
Reverse engineering g22 smartwatch (bluetrum AB ab5610b)
<br>
This smartwatch has BlueTrum AB5610B based 32 bit risc-v SoC

Find the debug pin, grab a usb ttl adaptor and connect tx pin with 200 ohm and rx pin directly on the same debug pin.

Run downloader.py found in kaigamiq/bluetrum-tools: <code>download.py --port /dev/ttyUSB0 --baud 115200</code>
 Once I dump the firmware this repo will be populated more
