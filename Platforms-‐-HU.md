# Platformok

*A dokumentáció, rajzok, áramköri vázlatok [CC BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.hu) license alatt érhetőek el.*

A ventillátor fordulatszám szabályozó projektet több platformon is megvalósítható, és idővel meg is valósítom. Az ötletet erre a [RealWorld](https://realworld-docs.netlify.app/) adta, ahol a kihívás, hogy egy specifikáció alapján valósítsuk meg ugyanazt a webes alkalmazást.

Az egyes platformokban nem fogunk elmélyedni, a projekt szempontjából domborítanék ki dolgokat. Igyekszem viszont linkekkel teletűzdelni, hogy aki még tudásra szomjazik, az sem maradjon szomjas.

## Arduino

Az Arduino egy nyílt forrású mikrovezérlő platform. A hardver termékek és leírások [CC BY-SA 2.5](https://choosealicense.com/licenses/cc-by-sa-4.0/) licensz alatt, míg a szoftver és a forráskódok [LGPL](https://choosealicense.com/licenses/lgpl-3.0/) vagy [GPL](https://choosealicense.com/licenses/gpl-3.0/) alatt érhetőek el. Nagyon jól [dokumentált](https://www.arduino.cc/en/Guide/Introduction). Ez egy olyan igazi [nyílt forrású hardver](https://en.wikipedia.org/wiki/Open-source_hardware), hogy akár mi is megépíthetjük magunknak otthon és az kompatibilis lesz az összes rá írt kóddal. [Fontos a nyílt forráskód.](https://www.arduino.cc/education/what-open-source-means-why-it-is-important) 2005 óta kisebb belső jogi viták ellenére töretlen a népszerűsége. Személyes véleményem, hogy aki mikrovezérlős projektbe szeretne kezdeni vagy csak elektronikával ismerkedni és tanulni, az kezdje kalandjait egy Arduino [UNO](https://docs.arduino.cc/hardware/uno-rev3) vagy [NANO](https://docs.arduino.cc/hardware/nano) lappal.

A futtatandó progamokat egy C szerű nyelvben kell megírni, amit vagy a régi [Arduino IDE 1](https://docs.arduino.cc/software/ide-v1) vagy az új [Arduino IDE 2](https://docs.arduino.cc/software/ide-v2) környezetben tudunk megtenni. Régen elmúltak már azok az idők, amikor assembly nyelven kell a mikrovezérlőt beállítani, majd leghatékonyabb programot megírni. Szerencsére az Arduino környezet és a telepített bootloader sok dolgot elvégez helyettünk. Manapság fontosabb az, hogy a fejlesztés gyorsan történjen, mint az hogy az utolsó órajelciklus is hatékonyan kihasználjuk. Ez továbbra is megmarad mint lehetőség.

Az első lépés, amit ki kell próbálni, az a mikrovezérlők Hello World! programja, a [Blinky!](https://www.arduino.cc/en/Tutorial/BuiltInExamples/Blink). A programokat Arduino zsargonban szkeccs-nek nevezzük. A **Fájl > Példák** között meg is találjuk már előre elkészítve. Ha sikerült fordítani és feltölteni, akkor a választott Arduino lapunkon az egyik led 50%-os kitöltési idővel fog villogni egy 2 másodperces időablakban.

![img](img/arduino-ide1.png)

Vagy válasszunk egy másikat a rengeteg [beépített példa](https://docs.arduino.cc/built-in-examples/) közül. Az általam legtöbbet látogatott oldal a [nyelvi hivatkozásos](https://www.arduino.cc/reference/en/) oldal, ahol minden függvény, változótípus, és egyéb nyelvi struktúra dokumentálva van. Ha programot írunk én 5 részt határoznék meg:

* Fejléc - a használt licensz és rövid dokumentáció helye, akár érintve a hardvert is. Természetesen [`/* */`](https://www.arduino.cc/reference/en/language/structure/further-syntax/blockcomment/) blokk kommentek között.
* Könyvtárak behívása és a globális változók helye - ha szeretnénk mások által megírt kiegészítéseket használni, akkor azt az [`#include`](https://www.arduino.cc/reference/en/language/structure/further-syntax/include/) kezdetű sorral tudjuk megtenni. Globális változóinkat, a Nano kimeneteinek az elnevezését is itt tudjuk megtenni. A változó tipikusan lehet:
  * [bool](https://www.arduino.cc/reference/en/language/variables/data-types/bool/) az igaz-hamis típusú adatokhoz
  * [byte](https://www.arduino.cc/reference/en/language/variables/data-types/byte/) a 8 biten tárolt egész számoknak a 0 - 255 tartományon.
  * [float](https://www.arduino.cc/reference/en/language/variables/data-types/float/) vagy [double](https://www.arduino.cc/reference/en/language/variables/data-types/double/) a 32 biten tárolt lebegőpontos számoknak, ATmega mikrovezérlőn nincs eltérés a két típus között.
  * [short](https://www.arduino.cc/reference/en/language/variables/data-types/short/), [int](https://www.arduino.cc/reference/en/language/variables/data-types/int/), [long](https://www.arduino.cc/reference/en/language/variables/data-types/long/) - az első kettő 16 biten, míg az utóbbi 32 biten tárolja el az egész számokat. Arra figyeljünk, hogy a 8 bites mikrovezérlőnk ezekkel a számokkal csak több órajel alatt tud műveleteket végezni.
  * [char](https://www.arduino.cc/reference/en/language/variables/data-types/char/) az ASCII karaktereknek, akiket egész számként is használhatunk.
  * [Serial](https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/) - a karakterláncok tárolására egy osztály, sok életünket könnyítő függvénnyel. Cserébe eszi az erőforrásokat.
* [setup()](https://www.arduino.cc/reference/en/language/structure/sketch/setup/) - ez a függvény kötelező, és minden indításkor egyszer fut le. Itt állítjuk be a bemenetek és kimenetek beállításait például, vagy indítjuk el a Soros port kommunikációját.
* Saját függvényeink - ide írjuk a saját függvényeinket, vagy szervezzük ki őket a [loop()](https://www.arduino.cc/reference/en/language/structure/sketch/loop/) részből. Ezeket akár más projektben is újra tudom használni, tehát igyekszem jól kommentelni őket.
* [loop()](https://www.arduino.cc/reference/en/language/structure/sketch/loop/) - ez egy `while(1) {}` jellegű függvény, ami mindig fut, amíg feszültség alatt van a mikrovezérlő. Ide írjuk a programunk fő részét, itt szoktak a csúnya dolgok történni.

*Nem szükséges ezt követni, sok féle megoldás van. Nekem ez vált be.*

Arduino projektjeim:

* [Kapcsolódás egy Thorlabs lézer meghatjóhoz](https://github.com/gajdipajti/thorlabs-ldc-arduino/tree/master)
* [Léptetőmotor vezérlés](https://github.com/gajdipajti/arduino_stepper_control)

### Arduino Nano

A projekthez az Arduino [Nano](https://docs.arduino.cc/hardware/nano) lapot választom, kis mérete és kényelmes tüskeelrendezése miatt. Ezek mind megkönnyítik a termékekbe történő beépítést. Csak a méretek miatt, összehasonlítva egy szabvány grafitceruzával. *Szeressétek a [Turris](https://www.turris.com/en/) csapatot, ők [elérhetővé teszik a terveket és a forráskódot](https://github.com/turris-cz).*

![nano-scale](./img/nano-scale.jpg)

A klasszikus Arduino lapok lelke egy [ATmega328P](https://www.microchip.com/en-us/product/atmega328p) 8-bites mikrovezérlő ami 16 MHz-es órajellel fut. Hardveresen támogatott a [I<sup>2</sup>C](https://www.arduino.cc/reference/en/language/functions/communication/wire/), az [SPI](https://www.arduino.cc/reference/en/language/functions/communication/spi/), és hardveres [Soros portja](https://www.arduino.cc/reference/en/language/functions/communication/serial/) (akarom mondani elágazás nélküli portja) is van.

A külvilággal 14 digitális lábbal tudunk kapcsolatot teremterni, amiből 6 **PWM** képes (páronként csatlakoznak a három Timer egyikéhez) és 2 érzékeny a külső megszakításokra [datasheet](https://docs.arduino.cc/resources/datasheets/A000005-datasheet.pdf). További 8 lábbal pedig analóg feszültségmérést tudunk végezni a beépített 10-bit felbontású **A/D** átalakítóval. Mind a digitális, mind az analóg lábak 0 - +5 V tartományon működnek, maximum 40 mA-re terhelhetőek, de inkább tartsuk őket 20 mA-nél vagy alatta.

![pinout-nano](./img/arduino-nano-pinout.png)

Tápellátást alapvetően USB-ről tudunk neki adni, de egy külső + 12V-os tápegységet is rá tudunk kötni a V<sub>IN</sub> és a GND lábakra, természetesen a megfelelő polaritással. Az Arduino Nano akár mindkettő forrásról is egyszerre táplálható. A +12 V-on történő működéséhez a beépített [LM1117MPX-5.0](https://www.ti.com/product/LM1117/part-details/LM1117MPX-5.0/NOPB) állandó feszültségű szabályozó biztosítja a +5 V feszültséget.

### Eltérések az Arduino Nano Every-től

A jövőben a [Nano Every](https://docs.arduino.cc/hardware/nano-every)-t tervezem még kipróbálni. Ez egy újabb mikrovezérlőre épít, az [ATmega4809](https://www.microchip.com/en-us/product/atmega4809)-re. Hardveresen nagyrészt egyezik a mezei Nanóval, míg a szoftveres támogatás külső könyvtár szinten nem biztos hogy minden esetben biztosított. Egy lényeges eltérést említenék, hogy 6 helyett csak 5 **PWM** képes kimenet érhető el.

### Eltérések az Arduino UNO-tól

Azért nem az [UNO](https://docs.arduino.cc/hardware/uno-rev3)-ra esett a választás, mert sokkal körülményesebb termékbe építeni. Tanulni és játszani megfelelő viszont, talán egyszerűbb is. Pár eltérést emelnék ki amit az ATmega328P mikrovezérlő eltérő tokozása okoz:

* Egyszerűen cserélhető, tehát akár javítható is kis erőbedobással.
* Csak 6 darab analóg bemenet van, nem úgy mint a Nano esetében, ahol 8.

### Eltérések az Arduino Leonardo-tól

Korábban a [Leonardo](https://docs.arduino.cc/hardware/leonardo) volt a kedvencem az erősebb [ATmega32u4](https://www.microchip.com/en-us/product/atmega32u4) mikrovezérlő miatt. 7 PWM csatorna, 12 ADC bemenet, [5 külső megszakítás](https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/) de rossz helyen. Két dolgot emelnék még ki:

* Van Timer4, ki is van vezetve és akár 96 MHz-ig meg lehet hajtani. [ref](http://r6500.blogspot.com/2014/12/fast-pwm-on-arduino-leonardo.html)
* Nincsen hardveres soros port, így a [`SerialEvent()`](https://www.arduino.cc/reference/en/language/functions/communication/serial/serialevent/) függvény megívásáról magunknak kell gondoskodnunk.

### További anyagok

Aki videó formában szeretne tanulni:

* [GreatScott! - Arduino Basics 101: Hardware Overview, Fundamental Code Commands](https://odysee.com/@GreatScott:a/arduino-basics-101-hardware-overview:5)
* [GreatScott! - Arduino Basics 102: Control Structures, Variables, Interrupts](https://odysee.com/@GreatScott:a/arduino-basics-102-control-structures:8)
* [GreatScott! - Arduino Basics 103: Library, Port Manipulation, Bit Math, Faster PWM/ADC](https://odysee.com/@GreatScott:a/arduino-basics-103-library-port:5)
* [EEVblog #45 - Arduino, PICAXE, and idiot assembler programmers](https://odysee.com/@eevblog:7/eevblog-45-arduino,-picaxe,-and-idiot:3)

## Raspberry Pi
