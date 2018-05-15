

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/l.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/m.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/n.png)

MitmAP automatiza fácilmente el proceso de creación de un punto de acceso maligno y puede esnifar datos de cualquier protocolo como HTTP, HTTPS o FTP, etc.
Características de MitmAP Python Script - 
•	SSLstrip2 (para detección de HTTPS)
•	Driftnet (para esnifar imágenes)
•	Tshark
•	Punto de acceso con todas las funciones, con límite de velocidad configurable
•	mitmproxy
•	Wireshark (para la captura de paquetes)
•	DNS Spoofing
•	Guardar resultados en el archivo


### Instalar MitmAP

git clone https://github.com/xdavidhu/mitmAP

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/o.png)

(Y) - Instalar (lo hace la primera vez) / Actualizar dependencias.
Mientras se busca el nombre de la interfaz wifi para usarla como ap " wlan0 " y eth0 es la interfaz desde la que estamos obteniendo Internet.

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/p.png)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/q.png)

Al configurar todas las configuraciones, el proceso se iniciará automáticamente y creará instantáneamente un AP falso denominado "mitmAP" que completaremos en la captura de pantalla anterior y obtendremos automáticamente el acceso a Internet desde la interfaz eth0 con la ayuda de las herramientas de bridge.

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/r.png)

Se abrirán automáticamente dos ventanas más, DRIFTNET (para esnifar imágenes) y WIRESHARK (para esnifar contraseñas).


Watch POC on Youtube:

<div align="center">
  <a href="https://youtu.be/7wjA2p3Fxx0"><img src="https://github.com/pollonegro/Lan-Dropbox/blob/master/img/asas.png" alt="Youtube Video"></a>
</div>


Contraseña de una sesión de FTP en formato de texto plano:

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/imgrub/s.png)

Se puede usar URLSNARF (para el rastreo de URL), MAILSNARF (para el rastreo de correo) y DSNIFF (para detectar más de 25 protocolos).
