## Установка/Настройка raspbian
В этом меню отключаем GUI, включаем SSH и т.д.
<br/>`raspi-config`
## Удаление GUI
Нужно обязательно отключить gui через меню `raspi-config` и подключить к интернету
<br/>Удаляем gui
<br/>`apt-get remove -purge x11-common`
<br/>`apt-get remove --purge lxde`
<br/>`apt-get autoremove`
## Обновляем raspbian
`sudo apt-get update`
<br/>`sudo apt-get upgrade`
## Включаем root пользователя
`sudo passwd root`
<br/>После этого вводим пароль и логинимся под root-ом
## Отключить обновление времени по интернету
Выполняем 
<br/>`nano /etc/default/ntp`
<br/>и коментим строку
<br/>`NTPD_OPTS='-g'`
## Установка git
Устанавливаем
<br/>`apt-get install git`
## Настройка для 3g модема
Установка usb-modeswitch
<br/>`sudo apt-get install usb-modeswitch`
<br/>
<br/>Установка ppp
<br/>`sudo apt-get install ppp`
<br/>
### Установка sakis3g
Скачиваем
<br/>`wget "http://www.sakis3g.org/versions/latest/armv4t/sakis3g.gz"`
<br/>
<br/>Распаковываем
<br/>`tar -xzvf sakis3g.tar.gz`
<br/>
<br/>Делаем исполняемым
<br/>`chmod +x sakis3g`
<br/>
<br/>Добавляем в команды терминала
<br/>`sudo mkdir -p /opt/sakis3g/`
<br/>`sudo mv sakis3g /opt/sakis3g`
<br/>`sudo chown root:root /opt/sakis3g/sakis3g`
<br/>`sudo ln -s /opt/sakis3g/sakis3g /usr/bin`
<br/>
<br/>Редактируем конфигурацию
<br/>`sudo visudo`
<br/>Последняя строка в этом файле должна выглядеть так
<br/>`root ALL = NOPASSWD: /opt/sakis3g/sakis3g`
## Установить snap7 для питона
Чтобы скачать последнюю версию snap7, нужно перейти на офсайт [http://snap7.sourceforge.net/](http://snap7.sourceforge.net/)
<br/>Скачиваем архив snap7 (ссылка для версии 1.3.0)
<br/>`wget "http://citylan.dl.sourceforge.net/project/snap7/1.3.0/snap7-full-1.3.0.tar.gz"`
<br/>Распаковываем
<br/>`tar -xzvf snap7-full-1.3.0.tar.gz`
<br/>Переходим в подпапку
<br/>`cd snap7-full-1.3.0/build/unix`
<br/>Собираем и устанавливаем
<br/>`make -f arm_v6_linux.mk all`
## Настроить точку доступа SKD
## Установить node js
Скачиваем
<br/>`wget http://nodejs.org/dist/v0.10.2/node-v0.10.2-linux-arm-pi.tar.gz`
<br/>Распаковываем
<br/>`tar -xvzf node-v0.10.2-linux-arm-pi.tar.gz`
<br/>Можно перенести в любую папку и использовать
<br/>`mv node-v0.10.2-linux-arm-pi.tar.gz /devir/ModemCode/skd/`
<br/>Регистрируем переменные в системе
<br/>`NODE_JS_HOME=/home/pi/node-v0.10.2-linux-arm-pi`
<br/>`PATH=$PATH:$NODE_JS_HOME/bin`
<br/>Проверяем регистрацию
<br/>`npm —version`
### Установка node_modules
`npm install gpio`
<br/>`npm install express`
<br/>`npm install socket.io`
<br/>
<br/>
<br/>