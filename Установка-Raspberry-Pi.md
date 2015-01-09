### Обновляем raspbian
<br/>`sudo apt-get update`
### Включаем root пользователя
<br/>`sudo passwd root`
<br/>После этого вводим пароль и логинимся под root-ом
### Отключить обновление времени по интернету
<br/>Выполняем 
<br/>`nano /etc/default/ntp`
<br/>и коментим строку
<br/>`NTPD_OPTS='-g'`
### Настройка для 3g модема
<br/>Установка usb-modeswitch
<br/>`sudo apt-get install usb-modeswitch`
<br/>
<br/>Установка ppp
<br/>`sudo apt-get install ppp`
<br/>
<br/>Установка sakis3g
<br/>
<br/>Скачиваем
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
### Установить python
### Установить snap7 для питона
### Настроить точку доступа SKD