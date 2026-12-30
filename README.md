## 4️⃣ GitHub publikavimas (terminalas)
sukūrus Private github.com/KesJus/new/webos-app

cd ~/Desktop/webos-app
git init
git add .
git commit -m "Initial commit: webOS Film App"
git branch -M main
git remote add origin https://github.com/KesJus/webos-app.git
git push -u origin main

struktūra:
webos-app/ipk-control/appingo.json
webos-app/ipk-data/index.html
webos-app/ipk-data/icon.png
aplikaciją subildinam sukėlę visus failus į webos-app//webos-app-build

ares-package . 
ares-install lt.film.webapp_1.0.0_all.ipk -d LG
ares-launch lt.film.webapp -d LG                  --perkelia į TV (atsiranda naujos app icona)

kompiuteris su VS code ir LG TV prijungti per LAN, WiFi uždraustas
LG TV įjungta:
Developer Mode Status ON
Key Server ON
atsiminti IP address ir Passphrase
patogu išbandyti Simuliatoriuje iš: https://webostv.developer.lge.com/develop/tools/simulator-installation

webos-app/
├─ appinfo.json
├─ index.html
├─ icon.png
paruošimui:
mkdir ~/Desktop/webos-app-build
cd ~/Desktop/webos-app-build
cp ~/Desktop/webos-app/ipk-control/appinfo.json .
cp ~/Desktop/webos-app/ipk-data/index.html .
cp ~/Desktop/webos-app/ipk-data/icon.png .
# webos2026-ipk-Filmai
 ares-setup-device    -- pasirenkam modify (device ir IP)               
name            deviceinfo                   connection  profile  passphrase
--------------  ---------------------------  ----------  -------  ----------
LGTV (default)  prisoner@192.168.0.230:9922  ssh         tv       DB987C    
LG              prisoner@192.168.0.230:9922  ssh         tv       DB987C    --nebereikalingas
emulator        developer@127.0.0.1:6622     ssh         tv                 

** You can modify the device info in the above list, or add new device.
? Select modify
? Select a device LGTV
? Enter Device IP address: 192.168.0.100
? Enter Device Port: 9922
? Enter ssh user: prisoner
? Enter description: Filmai
? Save ? Yes
name            deviceinfo                   connection  profile  passphrase
--------------  ---------------------------  ----------  -------  ----------
LGTV (default)  prisoner@192.168.0.100:9922  ssh         tv       DB987C    

( galima pakeisti json į v1.1.1)
sukuria ipk, instaliuoja televizoriuje ir paleidžia

ares-package .
ares-install --device LGTV ./lt.film.webapp_1.1.1_all.ipk
ares-launch --device LGTV lt.film.webapp
