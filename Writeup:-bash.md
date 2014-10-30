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

Для начала, с помощью cut вырежем сам флаг:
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

## dense

Посмотрим на тип файла dense:
``` bash
$ file dense 
dense: Zip archive data, at least v2.0 to extract
```

Файл является zip архивом, распакуем его:
``` bash
$ unzip dense
Archive:  dense
replace dense? [y]es, [n]o, [A]ll, [N]one, [r]ename: y
  inflating: dense
```

После распаковки получаем текстовый файл:
``` bash
$ file dense 
dense: ASCII text
$ head dense 
7a16c7c75ece6f37fc9f680ce990b1fd1bd43132f35d22546dbd8df88142f89a2a14b231602ec417
2fc42e4ed3a874e61d8c47cb19ff446a07b75fadb22095d106efe4c3f89a29755aafa578f1753872
6460b996852047fddf2405db2e765fb9f3b930ce4224ca9180b39230bee37d3ace7de3d2d19d2456
dbf61cc7b2e03ff142f42fd8f647f4134131c871fe8de273d1a9f5e0c892203cb95e6e44e517724b
48ba8832ad5b57d2d274831e63a7c200520de13f19ad1da09c4dd574a804a6f8c396a412062af8f6
0651d4cf54f051d58444de16f203436735718385c8ba71b53c39046255e62ab2dd918b1d660020ff
4dfe88570a7dfc0c7cac8764558426533756960bc4da6f1328c713a3dfd3caf7f4afbd2b29372201
8737870efdcf53131b02a427aabb5a101f4b9fa2ed7e37ba56d9d558176ea23002b7c87e30eb3d82
8cd725c5850af7f8e168a2519c27432e3bc0ea0a6c05e743933463e9add96207794b57850cd21556
556c3ae37ddbe7c910e9ddcd67a56aff142b469275bd94ec6e45d02bb5f81e7bf718d9654d9c69f5
```

Попробуем поискать в этом файле флаг:
``` bash
$ cat dense | grep "flag"
978f3eace7e625df532a43aflag{4bf47e277be11d43b6817748359b8074}fa305888c9c097e2cd7
```

Ага, нашли.
Далее вырезаем его с помощью cut, приписываем имя и название задачи с помощью awk и отправляем на сервер с помощью nc.

## apart

Посмотрим на тип файла apart:
```
$ file apart 
apart: XZ compressed data
```

Погуглив или почитав man, можно узнать, что XZ архив можно распаковать с помощью tar вот так:
``` bash
$ tar -xJf apart
```

Более того, умный tar может сам догадаться до формата архива:
``` bash
$ tar -xf apart
```

После распаковки мы видим папку с тремя файлами:
``` bash
$ cd apart
$ ls
first  second  third
```

Посмотрим на типы этих файлов:
``` bash
$ file *
first:  PNG image data, 512 x 512, 8-bit/color RGBA, non-interlaced
second: data
third:  data
```

Файл first является png изображением, но если попробовать его открыть, ничего интересного мы не увидим:
``` bash
$ eog first
```

![](images/bash-apart-first.png)

Название задачи apart и названия файлов first, second и third намекают на то, что последние три файла - это один файл, разбитый на несколько частей.
Попробуем их склеить:
``` bash
$ cat first second third > result
$ file result 
result: PNG image data, 512 x 512, 8-bit/color RGBA, non-interlaced
$ eog result
```

![](images/bash-apart-result.png)

Вот он флаг.
Остается перепечатать его руками и сдать.

## storage

Посмотрим на тип файла storage:
``` bash
$ file storage 
storage: SQLite 3.x database
```

Файл является SQLite 3 базой данных.
С помощью sqlite3 можно ее открыть и посмотреть на существующие в ней таблицы и данные, которые в них хранятся.
Возможно где-то среди них окажется флаг.

Мы пойдем другим путем.
Попробуем поискать флаги с помощью grep:
``` bash
$ cat storage | grep "flag"
Binary file (standard input) matches
```

Поскольку файл storage не является текстовым, то grep всего-лишь говорит, что искомая подстрока в нем присутствует, но ее не выводит.
Чтобы таки вывести ее необходимо добавить параметр -a:
``` bash
$ cat storage | grep -a "flag"
... flag{c51c3651849563e8bb155a3a0dec7584} ... flag{fe63444fa3ad3ce44ac71f96d90de998} ...
...
```

Посмотрев на вывод, можно заметить, что флагов в этом файле присутствует несколько, но не очень много.
Попробуем отправить на сервер сразу все найденные флаги, вдруг какой-нибудь из них окажется правильным.

Для начала нам нужно их из файла извлечь, избавившись от лишних символов.
Напишем для этого регулярное выражение и воспользуемся параметром -o, чтобы grep выводил только ту часть строки, которая соответствует регулярному выражению:
``` bash
$ cat storage | egrep -ao "flag\{[a-f0-9]{32}\}"
flag{c51c3651849563e8bb155a3a0dec7584}
flag{fe63444fa3ad3ce44ac71f96d90de998}
flag{944203f995d26e88fc19d7a3f236fa2b}
...
```

Теперь попробуем отправить все флаги на сервер:
``` bash
cat storage | egrep -ao "flag\{[a-f0-9]{32}\}" | cut -c 6-37 | awk '{print "xairy storage " $0}' | nc andreyknvl.com 9998
Bad flag!
...
Bad flag!
Correct!
Bad flag!
...
Bad flag!
```

Один из флагов оказался правильным, задача сдана.

## path

Посмотрим на тип файла path:
``` bash
$ file path 
path: gzip compressed data, from Unix, last modified: Mon Oct 20 15:59:46 2014
```

Распакуем его с помощью умного tar'а:
``` bash
$ tar -xf path
```

Внутри оказывается большое количество вложенных папок:
``` bash
$ cd path
$ ls
56fc  7c33  a209  ce03
```

Попробуем поискать в этих папках файлы:
``` bash
$ find . -type f
./7c33/cfd1/423d/7710/171f/1f00/d000/5d79/gotcha
```

Ага, нашли.
В самом файле не оказывется ничего полезного:
``` bash
$ cat ./7c33/cfd1/423d/7710/171f/1f00/d000/5d79/gotcha
 ______
< Wat? >
 ------
      \                    / \  //\
       \    |\___/|      /   \//  \\
            /0  0  \__  /    //  | \ \    
           /     /  \/_/    //   |  \  \  
           @_^_@'/   \/_   //    |   \   \ 
           //_^_/     \/_ //     |    \    \
        ( //) |        \///      |     \     \
      ( / /) _|_ /   )  //       |      \     _\
    ( // /) '/,_ _ _/  ( ; -.    |    _ _\.-~        .-~~~^-.
  (( / / )) ,-{        _      `-.|.-~-.           .~         `.
 (( // / ))  '/\      /                 ~-. _ .-~      .-~^-.  \
 (( /// ))      `.   {            }                   /      \  \
  (( / ))     .----~-.\        \-'                 .~         \  `. \^-.
             ///.----..>        \             _ -~             `.  ^-`  ^-_
               ///-._ _ _ _ _ _ _}^ - - - - ~                     ~-- ,.-~
                                                                  /.-~
```

Однако название задачи намекает, что флагом может быть путь до этого файла.
Проверяем:
```
$ nc andreyknvl.com 9998
xairy path 7c33cfd1423d7710171f1f00d0005d79
Correct!
```

Получилось, задача решена.