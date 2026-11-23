
02-RA2-LMS-Moodle/A10-InstalacioMoodle/instalacio-moodle.md
---
tags: [MP08, RA2, A10, Moodle, XAMPP, php.ini]
created: [23/11/2026]
status: completat
---

# A10 -- Instal·lació de Moodle sobre XAMPP

> [!INFO] Enunciat
> Construeix un prompt per preparar php.ini per a Moodle. Prepara la
> BD i el directori moodledata (fora de htdocs), configura php.ini,
> i completa la instal·lació. Documenta config.php (anonimitzat) i
> qualsevol error trobat.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): Moodle accessible sense avisos crítics + totes
>   les extensions PHP actives + BD i moodledata correctes + nota
>   completa amb config.php i errors documentats.
> - Suficient (5-8): falta alguna extensió, o moodledata mal ubicat,
>   o errors sense documentar.
> - Insuficient (0-4): Moodle no instal·lat, o php.ini no modificat,
>   o BD/directori no creats.

> [!QUOTE] El prompt que he construït
> Actua com un expert en Moodle i XAMPP, estic fent una pràctica on he d'instal·lar Moodle al meu ordinador amb Windows i XAMPP 8.2. Necessito que m'ajudis a fer tots els passos de la instal·lació.
> 
> Primer, vull que m'expliquis com configurar el fitxer php.ini i quines extensions he d'activar, després, com he de crear la base de dades moodle_db i la carpeta moodledata fora de htdocs.
> 
> També necessito ajuda per instal·lar Moodle i comprovar que funciona correctament i que no hi ha avisos importants.
> 
> Explica'm els passos de manera fàcil d'entendre, amb les comandes i els codis que necessiti. Si apareix algun error, ajuda'm a trobar què passa i com solucionar-lo.
## Resposta de la IA

# Instalación de Moodle en Windows con XAMPP 8.2

## 1. Introducción

El objetivo de esta práctica es instalar y configurar Moodle en un ordenador con Windows utilizando XAMPP 8.2 como servidor local.

Moodle es una plataforma de aprendizaje virtual (LMS) que permite crear cursos, gestionar usuarios y compartir recursos educativos.

Para realizar la instalación utilizaremos:

- Windows 10 o Windows 11.
- XAMPP 8.2.
- Apache como servidor web.
- PHP 8.2.
- MariaDB/MySQL como sistema gestor de bases de datos.
- Moodle como plataforma educativa.

Al finalizar, tendremos Moodle funcionando en nuestro ordenador mediante `localhost` o un dominio local.

## 2. Preparar XAMPP

### 2.1. Iniciar los servicios

1. Abrir XAMPP Control Panel.
2. Iniciar Apache.
3. Iniciar MySQL.
4. Comprobar que ambos servicios aparecen como `Running`.

Para comprobar que Apache funciona, abrir el navegador y acceder a:

```text
http://localhost
```

Debería aparecer la página principal de XAMPP.

### 2.2. Comprobar las versiones

Acceder a phpMyAdmin:

```text
http://localhost/phpmyadmin
```

Ejecutar la siguiente consulta SQL:

```sql
SELECT VERSION();
```

Esto permite conocer la versión de MariaDB/MySQL instalada.

También es importante comprobar la versión de PHP, que debe ser compatible con la versión de Moodle que instalaremos.

## 3. Configurar el archivo php.ini

### 3.1. Localizar php.ini

La ubicación habitual del archivo es:

```text
C:\xampp\php\php.ini
```

Para abrirlo:

1. Abrir XAMPP Control Panel.
2. Buscar Apache.
3. Pulsar el botón Config.
4. Seleccionar PHP (php.ini).

También podemos abrirlo con Visual Studio Code o el Bloc de notas.

### 3.2. Activar las extensiones PHP

Buscar las siguientes extensiones en el archivo.

Si aparecen comentadas con un punto y coma (`;`), eliminarlo.

```ini
extension=curl
extension=gd
extension=intl
extension=mbstring
extension=mysqli
extension=openssl
extension=soap
extension=xml
extension=zip
extension=sodium
extension=exif
extension=fileinfo
```

Las extensiones principales son:

| Extensión | Función |
|---|---|
| curl | Conexiones HTTP y HTTPS |
| gd | Procesamiento de imágenes |
| intl | Internacionalización |
| mbstring | Gestión de caracteres |
| mysqli | Conexión con MySQL/MariaDB |
| openssl | Conexiones seguras |
| soap | Servicios web |
| xml | Procesamiento XML |
| zip | Gestión de archivos comprimidos |
| sodium | Funciones criptográficas |
| exif | Metadatos de imágenes |
| fileinfo | Identificación de archivos |

No hay que añadir extensiones duplicadas ni activar extensiones que no estén disponibles en la instalación de PHP.

### 3.3. Configurar los parámetros de PHP

Buscar los siguientes parámetros y configurar sus valores:

```ini
memory_limit=512M

max_execution_time=300

max_input_time=600

max_input_vars=5000

post_max_size=128M

upload_max_filesize=128M

file_uploads=On

session.auto_start=Off
```

Descripción:

| Parámetro | Valor | Función |
|---|---|---|
| memory_limit | 512M | Memoria máxima para PHP |
| max_execution_time | 300 | Tiempo máximo de ejecución |
| max_input_time | 600 | Tiempo máximo de procesamiento de datos |
| max_input_vars | 5000 | Variables de entrada permitidas |
| post_max_size | 128M | Tamaño máximo de datos POST |
| upload_max_filesize | 128M | Tamaño máximo de archivos subidos |
| file_uploads | On | Permite subir archivos |

Estos valores son orientativos para un entorno local de prácticas. Hay que respetar los requisitos de la versión concreta de Moodle.

### 3.4. Guardar los cambios

1. Guardar el archivo `php.ini`.
2. Volver al XAMPP Control Panel.
3. Detener Apache.
4. Iniciar Apache nuevamente.

Es necesario reiniciar Apache para que PHP cargue la nueva configuración.

### 3.5. Comprobar PHP

Crear un archivo llamado `info.php` dentro de:

```text
C:\xampp\htdocs
```

Introducir el siguiente código:

```php
<?php
phpinfo();
?>
```

Abrir el navegador y acceder a:

```text
http://localhost/info.php
```

Comprobar:

- La versión de PHP.
- El archivo de configuración cargado.
- Las extensiones activadas.
- Los valores de configuración modificados.

El archivo de configuración cargado debería ser:

```text
C:\xampp\php\php.ini
```

Una vez terminada la comprobación, eliminar `info.php` por seguridad.

## 4. Crear la base de datos moodle_db

Moodle necesita una base de datos para almacenar usuarios, cursos, actividades, calificaciones y configuraciones.

### 4.1. Acceder a phpMyAdmin

Abrir:

```text
http://localhost/phpmyadmin
```

### 4.2. Crear la base de datos

1. Seleccionar la pestaña Bases de datos.
2. Introducir el nombre:

```text
moodle_db
```

3. Seleccionar la intercalación:

```text
utf8mb4_unicode_ci
```

4. Pulsar Crear.

### 4.3. Crear la base de datos mediante SQL

También podemos utilizar la pestaña SQL:

```sql
CREATE DATABASE moodle_db
DEFAULT CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

Comprobar que se ha creado:

```sql
SHOW DATABASES;
```

Debe aparecer `moodle_db` en el listado.

### 4.4. Usuario de la base de datos

En una instalación local de XAMPP es habitual encontrar esta configuración:

```text
Usuario: root
Contraseña: vacía
Servidor: localhost
Puerto: 3306
```

Para una instalación real o un servidor público, es recomendable crear un usuario específico para Moodle, con permisos únicamente sobre su base de datos, y utilizar una contraseña segura.

## 5. Crear la carpeta moodledata

Moodle necesita una carpeta para almacenar los archivos que suben los usuarios.

Esta carpeta se denomina `moodledata`.

### 5.1. Crear la carpeta

Abrir el Explorador de archivos de Windows.

Acceder a:

```text
C:\
```

Crear una carpeta llamada:

```text
moodledata
```

La ruta completa será:

```text
C:\moodledata
```

### 5.2. Estructura de directorios

La estructura del entorno quedará así:

```text
C:\
│
├── xampp\
│   │
│   ├── apache\
│   ├── mysql\
│   ├── php\
│   │
│   └── htdocs\
│       └── moodle\
│
└── moodledata\
```

Es muy importante que `moodledata` esté fuera de `htdocs`.

### 5.3. Configurar los permisos

Apache necesita permisos de lectura y escritura sobre `C:\moodledata`.

Para comprobarlos:

1. Hacer clic derecho sobre la carpeta.
2. Seleccionar Propiedades.
3. Abrir la pestaña Seguridad.
4. Comprobar los permisos del usuario con el que se ejecuta Apache.
5. Conceder los permisos necesarios de modificación y escritura.

No es recomendable conceder permisos totales a todos los usuarios de Windows.

## 6. Comprobar la compatibilidad de Moodle

Antes de descargar Moodle debemos comprobar que las versiones de PHP y MariaDB son compatibles.

No todas las versiones de Moodle funcionan con todas las versiones de XAMPP.

Consultar los requisitos oficiales:

- https://moodledev.io/general/releases
- https://moodledev.io/general/releases/5.1
- https://www.apachefriends.org/download.html

Comprobar especialmente:

- Versión de PHP.
- Versión de MariaDB/MySQL.
- Extensiones PHP obligatorias.
- Configuración de PHP.

Por ejemplo, Moodle 5.1 necesita PHP 8.2 como mínimo y MariaDB 10.11 como mínimo.

Si nuestra instalación de XAMPP incorpora una versión de MariaDB anterior, será necesario utilizar un servidor de base de datos compatible.

No debemos intentar saltarnos los requisitos de compatibilidad.

## 7. Descargar e instalar Moodle

### 7.1. Descargar Moodle

Acceder a la página oficial:

https://download.moodle.org/

Descargar la versión compatible con nuestro entorno.

### 7.2. Extraer los archivos

1. Abrir la carpeta de descargas.
2. Localizar el archivo ZIP de Moodle.
3. Extraer su contenido.
4. Localizar la carpeta `moodle`.
5. Copiarla dentro de:

```text
C:\xampp\htdocs\
```

La ruta resultante será:

```text
C:\xampp\htdocs\moodle
```

### 7.3. Comprobar la estructura

La carpeta debe contener directorios y archivos como:

```text
moodle\
│
├── admin\
├── auth\
├── blocks\
├── course\
├── lib\
├── mod\
├── theme\
├── version.php
└── ...
```

**Importante:** Moodle 5.1 y versiones posteriores utilizan un directorio `public` como raíz pública del sitio web.

En esas versiones, Apache debe servir:

```text
C:\xampp\htdocs\moodle\public
```

El directorio de datos debe continuar fuera de `htdocs`.

## 8. Configurar Apache para Moodle

Para utilizar un dominio local, podemos crear un VirtualHost.

### 8.1. Modificar httpd-vhosts.conf

Abrir:

```text
C:\xampp\apache\conf\extra\httpd-vhosts.conf
```

Añadir:

```apache
<VirtualHost *:80>
    ServerName moodle.local

    DocumentRoot "C:/xampp/htdocs/moodle/public"

    <Directory "C:/xampp/htdocs/moodle/public">
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Esta configuración corresponde a Moodle 5.1 o posterior.

Si utilizamos una versión anterior sin directorio `public`, debemos adaptar el DocumentRoot a la estructura de esa versión.

### 8.2. Modificar el archivo hosts

Abrir como administrador:

```text
C:\Windows\System32\drivers\etc\hosts
```

Añadir al final:

```text
127.0.0.1 moodle.local
```

Guardar los cambios.

### 8.3. Reiniciar Apache

Volver a XAMPP:

1. Detener Apache.
2. Iniciar Apache.

Ahora podremos acceder mediante:

```text
http://moodle.local
```

## 9. Instalar Moodle desde el navegador

### 9.1. Abrir el instalador

Acceder a:

```text
http://moodle.local
```

Debería aparecer el asistente de instalación de Moodle.

Seleccionar el idioma:

```text
Català
```

o el idioma que deseemos utilizar.

### 9.2. Configurar las rutas

Introducir las siguientes rutas:

| Campo | Valor |
|---|---|
| Dirección web | http://moodle.local |
| Directorio Moodle | C:\xampp\htdocs\moodle |
| Directorio de datos | C:\moodledata |

El directorio Moodle es la carpeta principal,


## config.php (versió anonimitzada)

```php
<?php  // Moodle configuration file

unset($CFG);
global $CFG;
$CFG = new stdClass();

$CFG->dbtype    = 'mariadb';
$CFG->dblibrary = 'native';
$CFG->dbhost    = 'localhost';
$CFG->dbname    = 'moodle_db';
$CFG->dbuser    = 'XXXXX';
$CFG->dbpass    = 'XXXXX';
$CFG->prefix    = 'mdl_';
$CFG->dboptions = array (
  'dbpersist' => 0,
  'dbport' => '',
  'dbsocket' => '',
  'dbcollation' => 'utf8mb4_unicode_ci',
);

$CFG->wwwroot   = 'http://localhost/moodle';
$CFG->dataroot  = 'C:\\xampp\\moodledata';
$CFG->admin     = 'admin';

$CFG->directorypermissions = 0777;

require_once(__DIR__ . '/lib/setup.php');

// There is no php closing tag in this file,
// it is intentional because it prevents trailing whitespace problems!

```

![[Imatge Server Checks.png]]

> [!WARNING] Error trobat durant la instal·lació
> **Símptoma:** he tingut problemes amb l'extensió cURL i l'extensió intl
> 
> **Causa:** php_curl.dll no podia carregar-se perqué no trobava les seves DLL dependents, C:\xampp\php no era al path de windows, la extensió intl, fallava pel mateix motiu
> 
> **Solució aplicada:** Afegir C:\xampp\php al path del sistema, tancar XAMPP, reiniciar el PC i tornar a iniciar apache com a administrador.
