Разбор [задачек по bash](https://github.com/xairy/mipt-ctf/tree/master/01-bash).

## simple

Воспользовавшись утилитой file, можно увидеть, что simple - это просто текстовый файл:
``` bash
$ file simple 
simple: ASCII text
```

Вывести его содержимое можно командой cat:
``` bash
$ cat simple 
flag{7dcdb5a749c7f5280762d65278bd678c}
```

Вот он флаг, осталось лишь его сдать.
Это можно сделать, используя только bash.

Для начала с помощью cut вырежем сам флаг:
``` bash
$ cat simple | cut -c 6-37
7dcdb5a749c7f5280762d65278bd678c
```

Теперь припишем имя для турнирной таблицы и название задачи с помощью awk:
``` bash
$ cat simple | cut -c 6-37 | awk '{print "xairy simple " $0}'
xairy simple 7dcdb5a749c7f5280762d65278bd678c
```

А теперь отправим все это на сервер:
``` bash
$ cat simple | cut -c 6-37 | awk '{print "xairy simple " $0}' | nc andreyknvl.com 9998
Correct!
```