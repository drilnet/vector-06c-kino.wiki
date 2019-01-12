### Лицензия: Free.
![](https://github.com/drilnet/vector-06c-kino/blob/master/UA.png)

Что содержит репозиторий ([https://github.com/drilnet/vector-06c-kino](https://github.com/drilnet/vector-06c-kino)):

    Каталог: Disk Images 839            - Образы дисков Вектор-06Ц с фильмами (4-ре фильма).
    Каталог: Frames - Demidov S. Disk 1 - Готовые кадры.
    Каталог: Frames - Demidov S. Disk 2 - Готовые кадры.
    Каталог: Frames - Rykov V           - Готовые кадры.
    Каталог: Frames - Tretyakov A       - Готовые кадры.
    Каталог: GIF Animation              - Здесь готовая анимация.
    Каталог: Vector-06C                 - CINEMA с исходниками.

    160x128_Gray.bmp     - Файл используется для получения заголовка.
    160x128_Gray.bmp.hex - Заголовок в Hex (в шестнадцатеричной системе счисления).

    Скрипты которые конвертируют фильмы:

       ConvertKino839.Demidov.S.Disk.1.pl
       ConvertKino839.Demidov.S.Disk.2.pl
       ConvertKino839.Rykov.V.pl
       ConvertKino839.Tretyakov.A.pl

    File160x128Graybmp2Hex.pl = Этот скрипт возвращает заголовок (в Hex) из bmp файла (из файла: 160x128_Gray.bmp).
    MergedImages(Gray).pl     - Этот скрипт для объединения двух изображений.

    Readme.RUS.1251.txt - Краткое описание в кодировке cp1251 (кодировка Windows).
    Readme.RUS.UTF8.txt - Краткое описание в кодировке UTF-8.

Все скрипты (*.**pl**) в кодировке **UTF-8**.

Я когда "дрыкнул" эти фильмы - я получил удовольствие! Здорово!

![](https://github.com/drilnet/vector-06c-kino/blob/master/GIF%20Animation/Kino.%20Gray.%20Rykov%20V.gif)

Остальные фильмы:

[Третьяков Андрей](https://github.com/drilnet/vector-06c-kino/blob/master/GIF%20Animation/Kino.%20Gray.%20Rykov%20V.gif)
<br>
[Демидов Cтанислав (видео 1)](https://github.com/drilnet/vector-06c-kino/blob/master/GIF%20Animation/Kino.%20Gray.%20Demidov%20S.%201.gif)
<br>
[Демидов Станислав (видео 2)](https://github.com/drilnet/vector-06c-kino/blob/master/GIF%20Animation/Kino.%20Gray.%20Demidov%20S.%202.gif)

**Ой**! Мне не совсем понятно что это за анимация!
<br>
**Ой**! Посмотрите [это](https://github.com/drilnet/vector-06c-kino)!

Что не было упомянуто!

**Размер гибкого диска Вектор-06Ц:**
* 5 секторов по 1024 байт = 5120 байт одна дорожка
* 82 дорожки * 5120 байт = 419840 байт одна сторона диска
* 2 стороны диска * 419840 = 839680 байт один гибкий диск

**Размер кадра:**
* 160 px * 128 px = 20480 px
* 20480 px / 8 байт = 2560 байт (это одна плоскость)
* 2560 байт * 2 плоскости (4-ре цвета) = 5120 байт один кадр

**Сколько кадров на одном гибком диске?**
* Размер диска 839680 байт / 5120 байт = 164 кадра на одном диске

**Сколько кадров в секунду?**

Если принять, что вращение диска 300 об.мин., то исходя из этого,
<br>
60 сек. / 300 об.мин = 0.2 сек. один оборот диска,
<br>
т.е. одну дорожку можно считать за один оборот диска, а это 1 кадр.
<br>
1 кадр / 0.2 сек = 5 кадров в секунду.

Для **gif**-анимации я поставил задержку между кадрами в 0.2 сек.
<br>
А как на самом деле? Как на самом деле я не знаю!
<br>
Надо разбираться с исходниками **CINEMA**...

**Удачного творчества!**