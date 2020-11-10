1. Коннектимся к серверу по ssh 

```
ssh handcontrol@paulrozhkin.ru
```

2. Находим запущенный инстанс

```
ps aux | grep java

handcon+ 3404844 40.0  4.9 3591868 199776 pts/0  Tl   20:50   0:12 java -jar server-1.0.jar
```
3. Убиваем его

```
kill -9 3404844
```

4. Удаляем директорию target
```
cd server
rm -r target
```
5. Запускаем скрипт на локальной машине 
```
./upload.sh
```
6. Запускаем джарку на сервере в фоне (пока мы не замерджили logback.xml перенаправляем в файл) 

```
java -jar server-1.0.jar > server.log &
```