# Документация Alljoint

**Монтирование windows разделов:**  
`# mount -t cifs -o noperm,username=1,password=1 //192.168.100.1/obmen /home/obmen`

**Изменение часового пояса на Ubuntu:**  
`# dpkg-reconfigure tzdata`

**Установка русского языкового пакета на Ubuntu:**  
`# apt-get install unicode-data language-pack-ru-base`.  
Если требуется настроить локаль то:  
`# nano /etc/default/locale`  
отредактировать `LANG="ru_RU.UTF-8"`
