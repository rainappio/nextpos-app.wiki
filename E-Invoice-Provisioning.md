## Install Turnkey in Docker

Run GUI application in Docker

https://cntnr.io/running-guis-with-docker-on-mac-os-x-a14df6a76efc

Download ubunut:latest image

Install Open JDK 8

`apt-get install openjdk-8-jdk`

Install GTK

`apt-get install libgtk2.0`

Install Language Pack and Font

https://help.accusoft.com/PrizmDoc/v12.1/HTML/Installing_Asian_Fonts_on_Ubuntu_and_Debian.html

https://askubuntu.com/questions/359753/gtk-warning-locale-not-supported-by-c-library-when-starting-apps-from-th

Make setenv and *.sct file executable

Create a Docker Container

`sudo docker run -it --name turnkey2 -v ~/Downloads/e-invoice/turnkey/:/source -e DISPLAY=192.168.2.244:0 ubuntu:latest bash`

`./runFirst.sct`

Set working directory

Start Turnkey Software

`./einvTurnkey.sct`


Reference:

工商憑證 Official Site

https://moeaca.nat.gov.tw/other/index.html



