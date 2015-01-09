1. Включаем root пользователя
<br/>`sudo passwd root`
<br/>После этого вводим пароль и логинимся под root-ом
2. Отключить обновление времени по интернету
<br/>Выполняем 
<br/>`nano /etc/default/ntp`
<br/>и коментим строку
<br/>`NTPD_OPTS='-g'`
3. Настройка для 3g модема
<br/>Установка usb-modeswitch
<br/>`sudo apt-get install usb-modeswitch`
<br/>Установка ppp
<br/>`sudo apt-get install ppp`
<br/>Установка sakis3g
<br/>Скачиваем
<br/>`wget "http://www.sakis3g.org/versions/latest/armv4t/sakis3g.gz"`
<br/>Распаковываем
<br/>`tar -xzvf sakis3g.tar.gz`
<br/>Делаем исполняемым
<br/>`chmod +x sakis3g`
<br/>Добавляем в команды терминала
<br/>`sudo mkdir -p /opt/sakis3g/`
<br/>`sudo mv sakis3g /opt/sakis3g`
<br/>`sudo chown root:root /opt/sakis3g/sakis3g`
<br/>`sudo ln -s /opt/sakis3g/sakis3g /usr/bin`
<br/>Редактируем конфигурацию
<br/>`sudo visudo`
<br/>Последняя строка в этом файле должна выглядеть так
<br/>`root ALL = NOPASSWD: /opt/sakis3g/sakis3g`
4. Установить python
5. Установить snap7 для питона
6. Настроить точку доступа SKD