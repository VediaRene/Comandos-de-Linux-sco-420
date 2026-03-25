
# 1. Estructura del Sistema de Archivos #

| **Símbolo/Valor** | **Nombre**         | **Descripción**                                                                   |
| ----------------- | ------------------ | --------------------------------------------------------------------------------- |
| **/**             | **Raíz**           | Directorio raíz del sistema. Todo parte desde aquí.                               |
| **/home**         | **Personales**     | Directorios personales de cada usuario (ej. /home/juan).                          |
| **/var**          | **Variables**      | Archivos que cambian en tiempo de ejecución: logs, caché, colas de impresión.     |
| **/etc**          | **Configuración**  | Archivos de configuración del sistema y aplicaciones.                             |
| **/dev**          | **Dispositivos**   | Archivos especiales que representan dispositivos de hardware.                     |
| **/usr**          | **Programas**      | Programas, librerías y recursos del sistema para todos los usuarios.              |
| **/bin**          | **Binarios**       | Comandos esenciales disponibles para todos los usuarios.                          |
| **/sbin**         | **Administración** | Comandos de administración reservados principalmente para root.                   |
| **/tmp**          | **Temporales**     | Archivos temporales; se borran al reiniciar el sistema.                           |
| **/boot**         | **Arranque**       | Archivos necesarios para el arranque del sistema (kernel, grub).                  |
| **/lib**          | **Librerías**      | Librerías esenciales del sistema compartidas por /bin y /sbin.                    |
| **/proc**         | **Procesos**       | Sistema de archivos virtual con información en tiempo real del kernel y procesos. |
| **/root**         | **Root home**      | Directorio personal del usuario administrador (root).                             |
| **/opt**          | **Opcional**       | Software adicional o de terceros instalado manualmente.                           |
| **/mnt**          | **Montaje**        | Punto de montaje temporal para dispositivos externos.                             |

# 2. Comandos de Navegación #

| **Comando**       | **Descripción / Para qué sirve**                                                     |
| ----------------- | ------------------------------------------------------------------------------------ |
| **ls**            | Lista archivos y directorios del directorio actual.                                  |
| **ls -l**         | Lista detallada: permisos, propietario, tamaño y fecha.                              |
| **ls -r**         | Lista en orden inverso (alfabético descendente).                                     |
| **ls -lt**        | Lista ordenada por fecha de modificación (más reciente primero).                     |
| **ls -la**        | Lista todos los archivos incluyendo los ocultos (que comienzan con punto).           |
| **ls -lh**        | Lista detallada con tamaños en formato legible (KB, MB, GB).                         |
| **pwd**           | Muestra la ruta completa del directorio actual (Print Working Directory).            |
| **cd nombre_dir** | Cambia al directorio especificado.                                                   |
| **cd ..**         | Sube un nivel al directorio padre.                                                   |
| **cd ~**          | Va directamente al directorio home del usuario actual.                               |
| **cd /**          | Va al directorio raíz del sistema.                                                   |
| **cd -**          | Regresa al directorio anterior visitado.                                             |
| **tree**          | Muestra la estructura de directorios en forma de árbol (puede requerir instalación). |

# 3. Visualización de Archivos #

|**Comando**|**Descripción / Para qué sirve**|
|---|---|
|**cat archivo.txt**|Muestra el contenido completo del archivo en pantalla.|
|**less archivo.txt**|Visualiza el archivo de forma paginada (q para salir, flechas para navegar).|
|**more archivo.txt**|Similar a less pero más básico; avanza página por página con espacio.|
|**head archivo.txt**|Muestra las primeras 10 líneas del archivo.|
|**head -n 5 archivo.txt**|Muestra las primeras 5 líneas del archivo (el número es configurable).|
|**tail archivo.txt**|Muestra las últimas 10 líneas del archivo.|
|**tail -n 5 archivo.txt**|Muestra las últimas 5 líneas del archivo.|
|**tail -f archivo.txt**|Muestra el archivo en tiempo real; útil para monitorear logs en vivo.|
|**wc archivo.txt**|Cuenta líneas, palabras y caracteres del archivo.|
|**wc -l archivo.txt**|Cuenta solo el número de líneas del archivo.|
|**file archivo**|Identifica el tipo de archivo (texto, binario, imagen, etc.).|
|**strings archivo**|Extrae cadenas de texto legibles de archivos binarios.|

# 4. Usuarios y Privilegios #

|**Comando**|**Descripción / Para qué sirve**|
|---|---|
|**su -**|Cambia al usuario root iniciando una sesión completa con su entorno.|
|**su usuario**|Cambia al usuario especificado.|
|**sudo comando**|Ejecuta un comando con privilegios de superusuario (root).|
|**sudo -i**|Inicia una sesión interactiva como root.|
|**sudo -l**|Lista los comandos que el usuario actual puede ejecutar con sudo.|
|**whoami**|Muestra el nombre del usuario actualmente conectado.|
|**id**|Muestra el UID, GID y grupos del usuario actual.|
|**id usuario**|Muestra información de identificación de un usuario específico.|
|**passwd**|Cambia la contraseña del usuario actual.|
|**passwd usuario**|Cambia la contraseña de un usuario (requiere privilegios de root).|
|**passwd -S usuario**|Muestra el estado de la contraseña de un usuario.|
|**passwd -l usuario**|Bloquea (lock) la cuenta de un usuario.|
|**passwd -u usuario**|Desbloquea (unlock) la cuenta de un usuario.|
|**chage -l usuario**|Muestra la política de expiración de la contraseña de un usuario.|
|**chage -d 0 usuario**|Fuerza al usuario a cambiar su contraseña en el próximo inicio de sesión.|
|**chage -M 90 usuario**|Establece que la contraseña expira en 90 días.|
|**useradd usuario**|Crea un nuevo usuario en el sistema.|
|**useradd -m usuario**|Crea un nuevo usuario con su directorio home.|
|**usermod -aG grupo usuario**|Agrega un usuario a un grupo sin quitarlo de los demás.|
|**userdel usuario**|Elimina un usuario del sistema.|
|**userdel -r usuario**|Elimina el usuario y su directorio home.|
|**groupadd grupo**|Crea un nuevo grupo en el sistema.|
|**groupdel grupo**|Elimina un grupo del sistema.|
|**groups usuario**|Muestra los grupos a los que pertenece un usuario.|
|**who**|Muestra quién está conectado actualmente al sistema.|
|**w**|Muestra usuarios conectados y qué están haciendo en el sistema.|
|**last**|Muestra el historial de inicios de sesión del sistema.|

# 5a. Tipos de Permisos y Usuarios #

|**Símbolo/Valor**|**Nombre**|**Descripción**|
|---|---|---|
|**r (4)**|**Leer**|Permiso para leer el contenido de un archivo o listar un directorio.|
|**w (2)**|**Escribir**|Permiso para modificar un archivo o crear/eliminar archivos en un directorio.|
|**x (1)**|**Ejecutar**|Permiso para ejecutar un archivo o acceder/entrar a un directorio.|
|**- (0)**|**Sin permiso**|No tiene el permiso correspondiente.|
|**u**|**Usuario**|El propietario del archivo.|
|**g**|**Grupo**|Usuarios que pertenecen al grupo propietario del archivo.|
|**o**|**Otros**|Todos los demás usuarios del sistema.|
|**a**|**Todos**|Aplica el cambio a usuario, grupo y otros simultáneamente.|

# 5b. Comandos de Permisos y Propietario #

|**Comando**|**Descripción / Para qué sirve**|
|---|---|
|**chmod u+x archivo.sh**|Agrega permiso de ejecución al usuario propietario.|
|**chmod g-w archivo.txt**|Quita el permiso de escritura al grupo.|
|**chmod o=r archivo.txt**|Establece permiso exacto de solo lectura para otros.|
|**chmod 755 archivo.sh**|Método numérico: rwxr-xr-x (propietario todo, grupo/otros lectura+ejecución).|
|**chmod 644 archivo.txt**|Método numérico: rw-r--r-- (propietario lee/escribe, el resto solo lee).|
|**chmod 600 archivo.txt**|Método numérico: rw------- (solo el propietario puede leer y escribir).|
|**chmod 777 directorio/**|Todos los permisos para todos los usuarios (evitar en producción).|
|**chmod -R 755 dir/**|Aplica los permisos de forma recursiva a todo el contenido del directorio.|
|**chown usuario archivo.txt**|Cambia el propietario del archivo al usuario especificado.|
|**chown usuario:grupo archivo**|Cambia el propietario y el grupo del archivo simultáneamente.|
|**chown -R usuario dir/**|Cambia propietario de forma recursiva en todo el directorio.|
|**chgrp grupo archivo.txt**|Cambia solo el grupo propietario del archivo.|
|**chgrp -R grupo dir/**|Cambia el grupo de forma recursiva en todo el directorio.|
|**umask**|Muestra la máscara de permisos predeterminada para nuevos archivos.|
|**umask 022**|Establece la máscara: archivos nuevos con 644, directorios con 755.|
|**chmod u+s archivo**|Setuid: el archivo se ejecuta con permisos del propietario.|
|**chmod g+s directorio/**|Setgid: los archivos creados en el dir heredan el grupo padre.|
|**chmod +t directorio/**|Sticky bit: solo el propietario puede borrar sus propios archivos.|

# 6. Tipos de Archivos (primer carácter en ls -l) #

|**Símbolo/Valor**|**Nombre**|**Descripción**|
|---|---|---|
|**-**|**Normal**|Archivo de datos regular (texto, binario, ejecutable).|
|**d**|**Directorio**|Un directorio o carpeta.|
|**l**|**Enlace simbólico**|Acceso directo (symlink) que apunta a otro archivo o directorio.|
|**s**|**Socket**|Archivo de comunicación entre procesos.|
|**p**|**Pipe**|Tubería con nombre para comunicación entre procesos.|
|**b**|**Bloque**|Dispositivo de bloque (ej. discos duros /dev/sda).|
|**c**|**Carácter**|Dispositivo de carácter (ej. terminales, impresoras /dev/tty).|

# 7. Copiar, Mover y Eliminar #

|**Comando**|**Descripción / Para qué sirve**|
|---|---|
|**cp archivo.txt copia.txt**|Copia un archivo al destino especificado.|
|**cp -r carpeta/ destino/**|Copia un directorio y todo su contenido de forma recursiva.|
|**cp -p archivo dest/**|Copia preservando permisos, propietario y fecha de modificación.|
|**cp -i archivo dest/**|Pide confirmación antes de sobreescribir archivos existentes.|
|**mv archivo.txt destino/**|Mueve un archivo a otro directorio.|
|**mv viejo.txt nuevo.txt**|Renombra un archivo.|
|**mv -i archivo dest/**|Pide confirmación antes de sobreescribir al mover.|
|**rm archivo.txt**|Elimina un archivo (sin papelera, es permanente).|
|**rm -r carpeta/**|Elimina un directorio y todo su contenido de forma recursiva.|
|**rm -rf carpeta/**|Fuerza la eliminación sin pedir confirmación (usar con mucha precaución).|
|**rm -i archivo.txt**|Pide confirmación antes de eliminar cada archivo.|
|**mkdir directorio**|Crea un nuevo directorio.|
|**mkdir -p a/b/c**|Crea directorios anidados, creando los intermedios si no existen.|
|**rmdir directorio**|Elimina un directorio vacío.|
|**touch archivo.txt**|Crea un archivo vacío o actualiza su fecha de modificación.|
|**ln -s origen destino**|Crea un enlace simbólico (acceso directo) al archivo origen.|
|**dd if=/dev/sda of=/dev/sdb**|Copia a nivel de bits de disco a disco (clon completo). Usar con cuidado.|
|**dd if=/dev/sda of=img.img**|Crea una imagen completa del disco /dev/sda en un archivo.|

# 8. Filtrado y Búsqueda de Texto #

|**Comando**|**Descripción / Para qué sirve**|
|---|---|
|**grep palabra archivo.txt**|Busca líneas que contengan la palabra en el archivo.|
|**grep -i palabra archivo**|Búsqueda sin distinguir mayúsculas/minúsculas.|
|**grep -r palabra dir/**|Búsqueda recursiva en todos los archivos del directorio.|
|**grep -n palabra archivo**|Muestra el número de línea donde aparece la coincidencia.|
|**grep -v palabra archivo**|Muestra las líneas que NO contienen la palabra (inverso).|
|**grep -c palabra archivo**|Cuenta el número de líneas que contienen la palabra.|
|**grep -l palabra dir/**|Muestra solo los nombres de archivos que contienen la palabra.|
|**grep -E 'regex' archivo**|Usa expresiones regulares extendidas para buscar patrones.|
|**find / -name archivo.txt**|Busca un archivo por nombre desde la raíz del sistema.|
|**find . -name '*.log'**|Busca todos los archivos .log en el directorio actual y subdirectorios.|
|**find . -type d**|Busca solo directorios en la ruta actual.|
|**find . -mtime -7**|Encuentra archivos modificados en los últimos 7 días.|
|**find . -size +100M**|Encuentra archivos de más de 100 MB.|
|**locate archivo.txt**|Búsqueda rápida usando una base de datos indexada del sistema.|
|**which comando**|Muestra la ruta del ejecutable de un comando.|
|**whereis comando**|Muestra rutas del binario, fuentes y manual de un comando.|
|**sed 's/viejo/nuevo/g' f**|Reemplaza texto (sin modificar el archivo, muestra resultado en pantalla).|
|**sed -i 's/viejo/nuevo/g' f**|Reemplaza texto directamente dentro del archivo.|
|**awk '{print $1}' archivo**|Extrae la primera columna de cada línea del archivo.|
|**sort archivo.txt**|Ordena las líneas del archivo alfabéticamente.|
|**sort -n archivo.txt**|Ordena las líneas del archivo numéricamente.|
|**uniq archivo.txt**|Elimina líneas duplicadas consecutivas del archivo.|
|**cut -d':' -f1 /etc/passwd**|Extrae el primer campo delimitado por ':' de cada línea.|
|**tr 'a-z' 'A-Z'**|Convierte minúsculas a mayúsculas (transforma caracteres).|

# 9. Redirección y Pipes #

|**Comando**|**Descripción / Para qué sirve**|
|---|---|
|**comando > archivo.txt**|Redirige la salida estándar a un archivo (sobreescribe si existe).|
|**comando >> archivo.txt**|Redirige la salida y la añade al final del archivo (no sobreescribe).|
|**comando 2> error.log**|Redirige solo los errores (stderr) a un archivo.|
|**comando 2>&1**|Combina stderr con stdout (redirige errores a donde va la salida normal).|
|**comando &> archivo.txt**|Redirige tanto stdout como stderr al mismo archivo.|
|**comando < archivo.txt**|Toma el contenido del archivo como entrada estándar del comando.|
|**cmd1 \| cmd2**|Pipe: envía la salida de cmd1 como entrada de cmd2.|
|**cmd1 \| cmd2 \| cmd3**|Encadena múltiples comandos con pipes consecutivos.|
|**tee archivo.txt**|Muestra la salida en pantalla y la guarda en el archivo simultáneamente.|
|**cat archivo.txt \| grep hola**|Filtra las líneas que contienen 'hola' del archivo usando pipe.|
|**echo 'texto' > archivo.txt**|Escribe 'texto' en el archivo (sobreescribe el contenido previo).|
|**xargs**|Convierte la entrada estándar en argumentos para otro comando.|


# 10 . Configuración y Diagnóstico de Red #

|**Comando**|**Descripción / Para qué sirve**|
|---|---|
|**ifconfig**|Muestra y configura interfaces de red (herramienta clásica de Linux).|
|**ifconfig eth0 up**|Activa la interfaz de red eth0.|
|**ifconfig eth0 down**|Desactiva la interfaz de red eth0.|
|**ip a**|Muestra todas las interfaces de red y sus direcciones IP (herramienta moderna).|
|**ip link show**|Muestra el estado (activo/inactivo) de las interfaces de red.|
|**ip route**|Muestra la tabla de rutas de red del sistema.|
|**ping 8.8.8.8**|Prueba la conectividad enviando paquetes ICMP a la dirección indicada.|
|**ping -c 4 host**|Envía exactamente 4 paquetes de ping y muestra estadísticas.|
|**traceroute host**|Muestra la ruta (saltos) que siguen los paquetes hasta el destino.|
|**netstat -tuln**|Muestra todos los puertos TCP/UDP abiertos y en estado de escucha.|
|**netstat -rn**|Muestra la tabla de rutas de red en formato numérico.|
|**ss -tuln**|Alternativa moderna a netstat para ver puertos en escucha.|
|**ss -tp**|Muestra conexiones TCP activas con el proceso que las usa.|
|**nmap host**|Escanea puertos abiertos en un host (requiere instalación).|
|**curl url**|Realiza una petición HTTP/HTTPS y muestra la respuesta en pantalla.|
|**wget url**|Descarga un archivo desde una URL directamente al directorio actual.|
|**ssh usuario@host**|Conecta de forma segura a un servidor remoto mediante SSH.|
|**scp archivo user@host:/ruta**|Copia archivos de forma segura entre sistemas via protocolo SSH.|
|**rsync -avz origen dest/**|Sincroniza archivos/directorios eficientemente (local o remoto).|
|**hostname**|Muestra el nombre del host actual del sistema.|
|**hostname -I**|Muestra todas las direcciones IP asignadas al sistema.|
|**dig dominio**|Realiza consultas DNS detalladas para un dominio.|
|**nslookup dominio**|Consulta DNS para resolver nombres de dominio (herramienta clásica).|
|**iptables -L**|Lista todas las reglas del firewall del sistema.|
|**ufw status**|Muestra el estado del firewall UFW (Uncomplicated Firewall, Ubuntu).|
|**ufw allow 22/tcp**|Permite el tráfico entrante en el puerto 22 (SSH) en UFW.|

# 11. Administración de Paquetes (Debian/Ubuntu) #

|**Comando**|**Descripción / Para qué sirve**|
|---|---|
|**sudo apt update**|Actualiza la lista de paquetes disponibles desde los repositorios configurados.|
|**sudo apt upgrade**|Actualiza todos los paquetes instalados a su versión más reciente.|
|**sudo apt full-upgrade**|Actualización completa; puede agregar o eliminar paquetes si es necesario.|
|**sudo apt install paquete**|Instala un paquete y sus dependencias automáticamente.|
|**sudo apt install -y paquete**|Instala el paquete sin pedir confirmación interactiva.|
|**sudo apt remove paquete**|Elimina un paquete pero conserva sus archivos de configuración.|
|**sudo apt purge paquete**|Elimina el paquete y todos sus archivos de configuración del sistema.|
|**sudo apt autoremove**|Elimina paquetes que se instalaron como dependencias y ya no se necesitan.|
|**sudo apt autoclean**|Limpia el caché de paquetes descargados que ya no son necesarios.|
|**sudo apt search nombre**|Busca paquetes disponibles por nombre o en su descripción.|
|**sudo apt show paquete**|Muestra información detallada de un paquete (versión, tamaño, deps).|
|**sudo apt list --installed**|Lista todos los paquetes actualmente instalados en el sistema.|
|**dpkg -l**|Lista todos los paquetes instalados con dpkg, el gestor de bajo nivel.|
|**dpkg -i paquete.deb**|Instala un paquete .deb descargado manualmente (sin resolver deps).|
|**dpkg -r paquete**|Elimina un paquete instalado con dpkg.|
|**dpkg -s paquete**|Muestra el estado e información de un paquete instalado.|
|**add-apt-repository ppa:x/y**|Agrega un repositorio PPA externo a las fuentes de paquetes.|
|**aptitude moo**|Comando curioso: muestra una animacion ASCII de una vaca. ;)|


# 12. Apagar y Reiniciar el Sistema #

|**Comando**|**Descripción / Para qué sirve**|
|---|---|
|**shutdown now**|Apaga el sistema de forma segura inmediatamente.|
|**shutdown -h now**|Apaga (halt) el sistema deteniendo todos los servicios correctamente.|
|**shutdown -h +10**|Programa el apagado del sistema en 10 minutos.|
|**shutdown -r now**|Reinicia el sistema inmediatamente de forma segura.|
|**shutdown -r +5 'mensaje'**|Reinicia en 5 minutos enviando un aviso a los usuarios conectados.|
|**shutdown -c**|Cancela un apagado o reinicio que ha sido programado.|
|**reboot**|Reinicia el sistema inmediatamente.|
|**halt**|Detiene todos los procesos del sistema (apagado sin cortar energía).|
|**poweroff**|Apaga el sistema y corta la energía eléctrica.|
|**systemctl reboot**|Reinicia el sistema usando el gestor de servicios systemd.|
|**systemctl poweroff**|Apaga el sistema usando systemd.|
|**systemctl halt**|Detiene el sistema usando systemd.|

# 13. Ejecutar Scripts y Programas #

|**Comando**|**Descripción / Para qué sirve**|
|---|---|
|**./script.sh**|Ejecuta un script directamente (requiere permiso de ejecución chmod +x).|
|**bash script.sh**|Ejecuta el script con bash, sin necesitar permiso de ejecución.|
|**sh script.sh**|Ejecuta el script con sh (shell POSIX estándar).|
|**python3 script.py**|Ejecuta un script de Python 3.|
|**chmod +x script.sh**|Otorga permiso de ejecución al script antes de poder ejecutarlo.|
|**#!/bin/bash**|Shebang: primera línea de un script que indica el intérprete a usar.|
|**source script.sh**|Ejecuta el script en el shell actual (sus variables quedan disponibles).|
|**. script.sh**|Equivalente a 'source script.sh'; punto como alias de source.|
|**crontab -e**|Edita las tareas programadas del usuario actual (usar CRON expressions).|
|**crontab -l**|Lista las tareas programadas del usuario actual.|
|**systemctl start servicio**|Inicia un servicio del sistema gestionado por systemd.|
|**systemctl stop servicio**|Detiene un servicio del sistema.|
|**systemctl restart servicio**|Reinicia un servicio del sistema.|
|**systemctl enable servicio**|Habilita un servicio para que inicie automáticamente con el sistema.|
|**systemctl disable servicio**|Deshabilita el inicio automático de un servicio.|
|**systemctl status servicio**|Muestra el estado actual y los últimos logs de un servicio.|
|**journalctl -u servicio**|Muestra todos los logs de un servicio gestionado por systemd.|
|**journalctl -f**|Sigue los logs del sistema en tiempo real (equivalente a tail -f).|

