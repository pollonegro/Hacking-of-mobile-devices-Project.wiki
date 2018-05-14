## [Rubber Ducky](https://hakshop.com/products/usb-rubber-ducky-deluxe)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/rub.png)

El USB Rubber Ducky es una herramienta de inyección de teclas disfrazada como una unidad flash genérica (pendrive USB). Las computadoras lo reconocen como un teclado normal y aceptan payloads preprogramados a más de 1000 palabras por minuto.
Los payloads se crean con un lenguaje de scripting simple y se pueden usar para ejecutar shells inversas, inyectar binarios, iterar códigos pin por fuerza bruta y muchas otras funciones.
Esto vale 45$ + envío total creo recordar 60$.
Lo mismo se puede hacer con Arduino:

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/1.png)![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/2.png)![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/3.png)![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/4.png)![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/5.png)![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/6.png)![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/7.png)![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/8.png)


[Rubber ducky con Arduino por 3$](https://seytonic.com/2016/11/04/3-usb-rubber-ducky/)

[Comprarlo en Aliexpress ](https://es.aliexpress.com/store/product/Pro-Micro-ATmega32U4-5V-16MHz-Replace-ATmega328-For-Arduino-Pro-Mini-With-2-Row-Pin-Header/221555_32808519179.html?spm=a219c.search0104.3.2.122642955b2LhO&ws_ab_test=searchweb0_0,searchweb201602_2_10152_10151_10065_10344_10068_10342_10547_10343_10340_10548_10341_10696_10084_10083_10618_10307_10301_10303_5711215_10313_10059_10184_10534_10682_10681_10683_100031_10103_10624_10680_10623_443_10622_10621_10620,searchweb201603_6,ppcSwitch_5&algo_expid=4f14a2d3-999d-4fc6-abfa-3813c6ec1978-0&algo_pvid=4f14a2d3-999d-4fc6-abfa-3813c6ec1978&transAbTest=ae803_4&priceBeautifyAB=0)

[En Aliexpres ATmega32u3 “badusb”](https://es.aliexpress.com/wholesale?catId=0&initiative_id=SB_20180318235611&SearchText=badusb)


# Programar el dispositivo:

Puede hacerse mediante una archivo java descargado del repositorio del autor o mediante su servicio web con generado de Payloads, Encoder-Decoder y algunos ejemplos de scripts de usuarios

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/a.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/b.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/c.png)

Encoder:

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/d.png)

Decoder:

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/e.png)


### Generador VID y PID:

En las últimas versiones del firmware, es posible cambiar el VID y el PID lo que le dice al sistema operativo cuál es el fabricante y el tipo de dispositivo.
Esta página le permite generar un archivo que se coloca en la tarjeta SD junto con inject.bin y cambiará la forma en que el sistema operativo registra el dispositivo
Por ejemplo, al seleccionar Apple.Inc y Keyboard [ALPS] hará que el patito aparezca en el sistema operativo como un teclado legítimo de Apple.
Esta lista se actualiza regularmente desde http://www.linux-usb.org/usb.ids, que mantiene una lista de USB IDS.


![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/f.png)

Scripts de usuarios:

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/g.png)

Firmwares diferentes:

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/h.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/i.png)

Payloads:

[Payloads de ha5darren en GitHub.](https://github.com/hak5darren/USB-Rubber-Ducky/wiki/Payloads)

[Foro de hak5 con payloads..](https://forums.hak5.org/forum/56-usb-rubber-ducky/)




### [Fuerza bruta al código pin de móvil: ](https://forums.hak5.org/topic/28165-payload-android-brute-force-4-digit-pin/)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/j.png)

Con un PIN de 4 dígitos y el valor predeterminado de 5 intentos seguidos por un tiempo de espera de 30 segundos, lo consigue en aproximadamente 16.6 horas. (nunca se cansa, aburre o tiene que orinar). Para 5 dígitos, tardaría 166 horas. 10 dígitos en 1902.2 años. 



![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/k.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/l.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/m.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/n.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/o.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/p.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/q.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/r.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/s.png)





