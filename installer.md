1 ---------------

#!/bin/bash

bash
#Dar permisos al usuario
sudo usermod -aG sudo $USER
# Este paso cambia la configuración del servidor
wget https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/hst.sh
sudo sh hst.sh
# Este paso cambia la configuración del servidor creandole una swap para mayor rendimiento
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/swp.sh | bash
# Este paso instala el ambiente basico para instalar las aplicaciones que necesitamos
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/basic.sh | bash
# Este paso instala las llaves de las aplicaciones que necesitamos para instalar las aplicaciones que necesitamos
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/keys.sh | bash
# Esta paso instala las aplicaciones servidor que vamos a utilizar
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/srvr.sh | bash
# Este paso descarga el instalador que necesitamos para realizar el paso 2
wget https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/canvas_install2.sh
# Algunas aplicaciones necesitan reinicio es obligatorio así que vamos a reiniciar
# si no se realiza este paso podrian no funcionar algunas funcionalidades
echo "Reboot the system & then run canvas_install2.sh"
sudo reboot

2 ---------------
bbash
#Este paso crea un archivo swap para aumentar el rendimiento de la maquina
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/swp.sh | bash
#Este paso instala las aplicaciones que seran necesarias para ejecutar canvas lms
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/aio.sh | bash
#Este paso verfica las aplicaciones que seran necesarias para ejecutar canvas lms
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/vrs.sh | bash
#Este paso descarga el siguiente script necesario para descargar canvas y sus valores canvas lms
wget https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/canvas_install3.sh
echo "Reboot the system & then run canvas_install3.sh"
#reiniciamos para que se puedan tomar los cambios
sudo reboot

3 ---------------
bash
#Este paso crea un archivo swap para aumentar el rendimiento de la maquina
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/swp.sh | bash
#Este paso crea las variables que seran necesarias para ejecutar canvas lms
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/venvr.sh |bash
#Este paso crea los archivos descargando todo el git que sera necesario para ejecutar canvas lms
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/dxc.sh | bash
#este paso permite descargar los archivos necesarios para terminar de configurar canvas
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/dld.sh |bash
#Este archivo descarga los pasos siguientes de la instalación
wget https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/canvas_install4.sh

4 ---------------
bash
#Este paso configura la base de datos de postgres
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/psql.sh | bash
#Este paso instala Canvas LMS
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/inscanvas.sh | bash
#este paso llena la base de datos de canva
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/pdb.sh | bash
#Este paso configura la instalación de Canvas RCE
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/rce.sh | bash
#Este paso es la postconfiguración de Canvas RCE
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/eco.sh | bash
#Este paso configura la configuración posterior de apache
https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/apch.sh
#bajar el ultimo script para terminar
wget https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/canvas_install5.sh | bash
sh canvas_install5.sh

5 ---------------
bash
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/xtr.sh | bash
curl -o- https://raw.githubusercontent.com/Kraken-Digital-Labs/canvas-lms/master/extras/clmsinit.sh | bash