
-----------ESSENTIAL-----------------

sudo apt-get install git curl vim build-essential libsqlite3-dev libnfc-* libtool  libcurl4-openssl-dev rcconf

https://discourse.osmc.tv/t/testing-bluetooth-audio-streaming-a2dp/9116

Create /etc/init.d/nfc2http + sudo rcconf

---- END ESSENTIAL--------------------

FONCTIONNEMENT RFID

0- Paquets
sudo apt-get install libusb-0.1-4 dh-autoreconf libtool pkg-config libusb-dev git curl libcurl4-openssl-dev build-essential libsqlite3-dev
 libstdc++-devel libnfc

1-Install Libnfc
http://nfc-tools.org/index.php?title=Libnfc#Debian_.2F_Ubuntu

2- Test it : sudo nfc-poll

3- Code and compile nfc2httprequest
http://nfc-tools.org/index.php?title=Libnfc:quick_start_example

4- Use curl to perform a simple http request
http://curl.haxx.se/libcurl/c/simple.html

g++ -o nfc2http nfc2http.c -lnfc -lcurl -lsqlite3

5- Generate a service au launched (not systemd)
cd /etc/init.d/
sudo nano nfc2http

6- sqlite C
http://www.tutorialspoint.com/sqlite/sqlite_c_cpp.htm

6 - spreadsheet c++
http://google.github.io/google-api-cpp-client/latest/start/get_started.html

http://www.dreamincode.net/forums/topic/122300-sqlite-in-c/
