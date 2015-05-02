# Документация Alljoint

**Настройка Putty для логина по ключам авторизации**  
[Сюда](http://blog.matros.com.ua/ssh-аутентификация-через-putty/)

**Монтирование windows разделов:**  
`# mount -t cifs -o noperm,username=1,password=1 //192.168.100.1/obmen /home/obmen`

**Установка Ubuntu в OpenVZ контейнер ALTLinux**  
Ссылки по теме:  
[ALTLinux OpenVZ Wiki](http://www.altlinux.org/OpenVZ)  
["Виртуализация с OpenVZ" на Хабрахабр](http://habrahabr.ru/post/211915/)


Устанавливаем OpenVZ:  
`# apt-get install vzctl kernel-image-ovz-el`  
скачиваем шаблон ОС для Ubuntu: [Ubuntu 14.04 OpenVZ template](http://download.openvz.org/template/precreated/ubuntu-14.04-x86-minimal.tar.gz)  
и помещаем его в `/var/lib/vz/template/cache/`  
Создаем VDS:  
`# vzctl create 200 --ostemplate ubuntu-14.04-x86_64-minimal --config vswap-1g`  
Делаем так, чтобы VDS запускалась при загрузке ОС:  
`# vzctl set 200 --onboot yes --save`  
Задаем название хоста:  
`# vzctl set 200 --hostname hostname.alljoint.ru --save`  
Задаем IP адрес VDS:  
`# vzctl set 200 --save --ipadd 192.168.1.200`  
Задаем DNS для VDS:  
`# vzctl set 200 --save --nameserver 192.168.1.200`  
Задаем лимиты использования процессора. CPULIMIT - ограничивает общий максимальный процент использования процессора. Им и только им по сути определяется мощность процессора на VDS. CPUS - ограничивает число доступных ядер и при этом распределяет (а не умножает) выделенный CPULIMIT среди этих ядер.  
CPULIMIT = 100 + CPUS = 1 даст на VDS один проц в частоту ядра  
CPULIMIT = 100 + CPUS = 2 даст на VDS 2 процессора в четверть частоты ядра  
CPUUNITS - задает приоритет использования процессора различными VDS.  
`# vzctl set 200 --save --cpus 2`  
`# vzctl set 200 --save --cpulimit 180`  
`# vzctl set 200 --save --cpuunits 700`  
Задаем количество оперативной памяти для VDS:  
`# vzctl set 200 --save --ram 1536M`  
Задаем размер раздела подкачки:  
`# vzctl set 200 --save --swap 2G`  
Задаем размер дискового пространства для VDS:  
`# vzctl set 200 --save --diskspace 30G`  
Запускаем VDS:  
`# vzctl start 200`  
Устанавливаем пароль для root:  
`# vzctl exec 200 passwd`  
Соединяемся с VDS:  
`# ssh root@192.168.1.200`  
Обновляем базу пакетов Ubuntu:  
`# apt-get update`  
Устанавливаем пакеты локализации:  
`# apt-get install unicode-data language-pack-ru-base`  
`# vim /etc/default/locale` отредактировать `LANG="ru_RU.UTF-8"`  
Обновляем Ubuntu:  
`# apt-get dist-upgrade`  
Изменяем часовой пояс на наш:  
`# dpkg-reconfigure tzdata`  
Устанавливаем утилиты для apt:  
`# apt-get install software-properties-common`

**Использование vzdump для backup-а**  
`# vzdump --compress --dumpdir /home/backup --stop 200`  
можно использовать приостановку, вместо остановки VPS:  
`# vzdump --compress --dumpdir /home/backup --suspend 200`  

**Использование vzdump для восстановления**  
`# vzdump --restore /home/vzdump-200.tgz 200`

**Изменение часового пояса в Ubuntu**  
`# dpkg-reconfigure tzdata`

**Установка русского языкового пакета в Ubuntu**  
`# apt-get install unicode-data language-pack-ru-base`.  
Если требуется настроить локаль то:  
`# nano /etc/default/locale`  
отредактировать `LANG="ru_RU.UTF-8"`