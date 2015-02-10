## Установка/Настройка raspbian
В этом меню отключаем GUI, включаем SSH и т.д.
<br/>`raspi-config`
## Чистка системы (удаление GUI и т.п.)
Нужно обязательно отключить gui через меню `raspi- config` и подключить к интернету
<br/>`apt-get remove --purge x11-common`
<br/>`apt-get autoremove`
## Обновляем raspbian
`sudo apt-get update`
<br/>`sudo apt-get upgrade`
## Включаем root пользователя
`sudo passwd root`
## Отключить обновление времени по интернету (нужно закоментить файл)
`nano /etc/default/ntp`
## GIT
<br/>`apt-get install git`
<br/>`cd /devir`
<br/>`git config --global user.name Nirvaner`
<br/>`git config --global user.email SetInNirvana@gmail.com`
<br/>`git clone https://github.com/Nirvaner/ModemCode.git`
## Настройка для 3g модема
Установка usb-modeswitch
<br/>`sudo apt-get install usb-modeswitch`
<br/>
<br/>Установка ppp
<br/>`sudo apt-get install ppp`
<br/>
### Установка sakis3g
Скачиваем
<br/>`cd /devir/install`
<br/>`wget "http://www.sakis3g.com/downloads/sakis3g.tar.gz" -O sakis3g.tar.gz`
<br/>`wget http://downloads.sourceforge.net/project/vim-n4n0/sakis3g.tar.gz`
<br/>`tar -xzvf sakis3g.tar.gz`
<br/>`chmod +x sakis3g`
<br/>`sudo mkdir -p /opt/sakis3g/`
<br/>`sudo mv sakis3g /opt/sakis3g`
<br/>`sudo chown root:root /opt/sakis3g/sakis3g`
<br/>`sudo ln -s /opt/sakis3g/sakis3g /usr/bin`
<br/>`sudo visudo`
<br/>Последняя строка в этом файле должна выглядеть так
<br/>`root ALL = NOPASSWD: /opt/sakis3g/sakis3g`
## Установить snap7 для питона
`apt-get install python-pip`
<br/>`pip install python-snap7`
<br/>Чтобы скачать последнюю версию snap7, нужно перейти на офсайт [http://snap7.sourceforge.net/](http://snap7.sourceforge.net/)
<br/>`wget "http://citylan.dl.sourceforge.net/project/snap7/1.3.0/snap7-full-1.3.0.tar.gz"`
<br/>`tar -xzvf snap7-full-1.3.0.tar.gz`
<br/>`cd snap7-full-1.3.0/build/unix`
<br/>`make -f arm_v6_linux.mk install`
<br/>`ldconfig`
## Настроить точку доступа SKD
Скачиваем программы
<br/>`apt-get install isc-dhcp-server`
<br/>`apt-get install hostapd`
<br/>
<br/>Редактируем файлы
<br/>`nano /etc/dhcp/dhcpd.conf`
<br/>subnet 10.0.0.0 netmask 255.255.255.0 {
<br/>range 10.0.0.10 10.0.0.20;
<br/>option domain-name-servers 8.8.8.8;
<br/>option routers 10.0.0.1;
<br/>interface wlan0;
<br/>}
<br/>
<br/>`nano /etc/hostapd/hostapd.conf`
<br/>interface=wlan0
<br/>ssid=skd
<br/>hw_mode=g
<br/>channel=11
<br/>wpa=1
<br/>wpa_passphrase=12345678
<br/>wpa_key_mgmt=WPA-PSK
<br/>wpa_pairwise=TKIP CCMP
<br/>wpa_ptk_rekey=600
<br/>macaddr_acl=0
<br/>
<br/>`nano /etc/network/interfaces`
<br/>auto lo
<br/>iface lo inet loopback
<br/>
<br/>auto eth0
<br/>allow-hotplup eth0
<br/>iface eth0 inet static
<br/>address 192.168.66.200
<br/>netmask 255.255.255.0
<br/>gateway 192.168.66.5
<br/>
<br/>auto wlan0
<br/>#allow-hotplug wlan0
<br/>iface wlan0 inet static
<br/>address 10.0.0.1
<br/>netmask 255.255.255.0
<br/>gateway 10.0.0.1
<br/>
<br/>`nano /etc/rc.local`
<br/>sudo -u root -p root service isc-dhcp-server start
<br/>sudo -u root -p root hostapd -B /etc/hostapd/hostapd.conf
<br/>
## Установить node js
<br/>Скачиваем
<br/>`wget http://nodejs.org/dist/v0.10.2/node-v0.10.2-linux-arm-pi.tar.gz`
<br/>Распаковываем
<br/>`tar -xvzf node-v0.10.2-linux-arm-pi.tar.gz`
<br/>Можно перенести в любую папку и использовать
<br/>`mv node-v0.10.2-linux-arm-pi /devir/ModemCode/skd/`
<br/>Переименовать
<br/>`mv node-v0.10.2-linux-arm-pi NodeJs`
<br/>Регистрируем переменные в системе
<br/>`NODE_JS_HOME=/devir/ModemCode/skd/NodeJs`
<br/>`PATH=$PATH:$NODE_JS_HOME/bin`
<br/>Проверяем регистрацию
<br/>`npm —version`
### Установка node_modules
`npm install gpio`
<br/>`npm install express`
<br/>`npm install socket.io`
<br/>`npm install underscore`
<br/>
<br/>