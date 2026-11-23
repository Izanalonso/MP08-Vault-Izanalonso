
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

# Instal·lació de Moodle amb XAMPP 8.2 a Windows

## 1. Objectiu de la pràctica

Instal·lar i configurar Moodle en un ordinador amb Windows utilitzant XAMPP 8.2.

Durant la pràctica configurarem PHP, crearem una base de dades, prepararem el directori de dades, instal·larem Moodle i comprovarem que funciona correctament.

### Estructura final

```text
C:\
├── xampp\
│   ├── apache\
│   ├── mysql\
│   ├── php\
│   └── htdocs\
│       └── moodle\
│           └── public\
│
└── moodledata\
```

- `htdocs/moodle`: conté els fitxers de Moodle.
- `moodledata`: conté els fitxers pujats pels usuaris i altres dades internes.
- `moodle_db`: base de dades on Moodle desa la informació.

**Important:** la carpeta `moodledata` ha d'estar fora de `htdocs` per evitar que els seus continguts siguin accessibles directament des del navegador.

---

## 2. Configuració del fitxer php.ini

El fitxer `php.ini` conté la configuració de PHP i permet activar les extensions necessàries per executar Moodle.

### 2.1. Obrir php.ini

1. Obrir XAMPP Control Panel.
2. Buscar el mòdul Apache.
3. Prémer el botó `Config`.
4. Seleccionar `PHP (php.ini)`.

Ruta del fitxer:

```text
C:\xampp\php\php.ini
```

Abans de modificar-lo, és recomanable fer una còpia de seguretat.

### 2.2. Activar les extensions PHP

Per activar una extensió cal eliminar el punt i coma (`;`) que apareix davant de la línia.

Exemple:

```ini
;extension=curl
```

Canviar per:

```ini
extension=curl
```

Extensions que cal comprovar:

```ini
extension=curl
extension=gd
extension=intl
extension=mbstring
extension=mysqli
extension=openssl
extension=soap
extension=sodium
extension=zip
extension=fileinfo
extension=exif
extension=dom
extension=simplexml
extension=xml
extension=xmlreader
extension=xmlwriter
```

No cal duplicar les extensions que ja estiguin activades.

### 2.3. Configurar els paràmetres de PHP

Buscar aquests paràmetres i configurar-los:

```ini
max_execution_time = 300
max_input_time = 300
max_input_vars = 5000

memory_limit = 512M

post_max_size = 128M
upload_max_filesize = 128M

max_file_uploads = 20

default_charset = "UTF-8"

file_uploads = On
session.auto_start = Off
```

**Funció dels paràmetres:**

| Paràmetre | Funció |
|---|---|
| max_execution_time | Temps màxim d'execució d'un script |
| max_input_time | Temps màxim per processar dades d'entrada |
| max_input_vars | Nombre màxim de variables d'entrada |
| memory_limit | Memòria màxima disponible per PHP |
| post_max_size | Mida màxima d'una petició POST |
| upload_max_filesize | Mida màxima d'un fitxer pujat |
| max_file_uploads | Nombre màxim de fitxers pujats simultàniament |

### 2.4. Reiniciar Apache

Després de guardar els canvis:

1. Obrir XAMPP.
2. Prémer `Stop` a Apache.
3. Esperar uns segons.
4. Prémer `Start`.

### 2.5. Comprovar la configuració PHP

Crear un fitxer anomenat `info.php` a:

```text
C:\xampp\htdocs\info.php
```

Contingut:

```php
<?php
phpinfo();
?>
```

Obrir el navegador:

```text
http://localhost/info.php
```

Comprovar:

- PHP Version: 8.2.x.
- Loaded Configuration File: `C:\xampp\php\php.ini`.
- Extensions activades: curl, gd, intl, mbstring, mysqli, openssl, sodium i zip.

Després de comprovar-ho, eliminar el fitxer `info.php` per motius de seguretat.

---

## 3. Crear la base de dades moodle_db

Moodle necessita una base de dades per guardar usuaris, cursos, configuracions i altra informació.

### 3.1. Iniciar MySQL

Obrir XAMPP Control Panel i prémer `Start` al mòdul MySQL.

Comprovar que Apache i MySQL apareixen en funcionament.

### 3.2. Obrir phpMyAdmin

Accedir a:

```text
http://localhost/phpmyadmin/
```

### 3.3. Crear la base de dades

1. Seleccionar `Nueva` o `New`.
2. Escriure el nom:

```text
moodle_db
```

3. Seleccionar la intercalació:

```text
utf8mb4_unicode_ci
```

4. Prémer `Crear`.

També es pot crear mitjançant SQL:

```sql
CREATE DATABASE moodle_db
DEFAULT CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

Per comprovar que existeix:

```sql
SHOW DATABASES;
```

La base de dades `moodle_db` ha d'aparèixer a la llista.

### 3.4. Usuari de la base de dades

Per a una pràctica local es pot utilitzar l'usuari `root` de XAMPP.

En una instal·lació més segura és recomanable crear un usuari específic per a Moodle amb permisos limitats a la base de dades `moodle_db`.

---

## 4. Crear la carpeta moodledata

Moodle necessita un directori per guardar documents, imatges, fitxers pujats pels usuaris i altres dades.

### 4.1. Crear la carpeta

Obrir l'Explorador de Windows i entrar a:

```text
C:\
```

Crear una carpeta anomenada:

```text
moodledata
```

També es pot fer des de CMD:

```cmd
mkdir C:\moodledata
```

### 4.2. Comprovar la ubicació

La carpeta ha de quedar així:

```text
C:\moodledata
```

No ha d'estar dins de:

```text
C:\xampp\htdocs
```

### 4.3. Configurar els permisos

1. Clicar amb el botó dret sobre `C:\moodledata`.
2. Seleccionar `Propietats`.
3. Obrir la pestanya `Seguretat`.
4. Comprovar els permisos de l'usuari que executa Apache.
5. Assegurar-se que té permisos de lectura i escriptura.

No és necessari donar permisos totals a tothom.

---

## 5. Comprovar la versió de MariaDB/MySQL

Abans d'instal·lar Moodle cal comprovar que la versió de la base de dades sigui compatible.

Per Moodle 5.1, els requisits són:

- PHP 8.2 o superior.
- MariaDB 10.11.0 o superior.
- O MySQL 8.4 o superior.
- Extensió PHP sodium.
- `max_input_vars` igual o superior a 5000.

Per comprovar la versió, entrar a phpMyAdmin i executar:

```sql
SELECT VERSION();
```

També es pot consultar des de CMD:

```cmd
C:\xampp\mysql\bin\mysql.exe -u root -e "SELECT VERSION();"
```

Si la versió de MariaDB és inferior a 10.11, Moodle 5.1 no compleix els requisits oficials.

En aquest cas cal actualitzar el motor de base de dades o utilitzar una versió de Moodle compatible amb la versió instal·lada.

No és recomanable modificar els fitxers interns de Moodle per saltar-se les comprovacions de compatibilitat.

---

## 6. Descarregar i instal·lar Moodle

### 6.1. Descarregar Moodle

Accedir a la pàgina oficial:

https://download.moodle.org/releases/supported/

Seleccionar una versió estable compatible amb PHP 8.2 i amb la base de dades instal·lada.

Per exemple, es pot utilitzar Moodle 5.1 si es compleixen tots els requisits.

Descarregar el paquet ZIP.

### 6.2. Descomprimir Moodle

1. Obrir la carpeta de descàrregues.
2. Localitzar el fitxer ZIP.
3. Extreure'n el contingut.
4. Copiar la carpeta Moodle a:

```text
C:\xampp\htdocs\
```

La ruta final serà:

```text
C:\xampp\htdocs\moodle
```

### 6.3. Configurar Apache per Moodle 5.1

Moodle 5.1 utilitza una estructura amb un directori públic anomenat `public`.

Per tant, el servidor web ha d'apuntar a:

```text
C:\xampp\htdocs\moodle\public
```

Obrir el fitxer:

```text
C:\xampp\apache\conf\extra\httpd-vhosts.conf
```

Afegir aquesta configuració:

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

Guardar el fitxer.

### 6.4. Configurar el fitxer hosts de Windows

Obrir el Bloc de notes com a administrador.

Obrir:

```text
C:\Windows\System32\drivers\etc\hosts
```

Afegir al final:

```text
127.0.0.1 moodle.local
```

Guardar els canvis.

Reiniciar Apache des del XAMPP Control Panel.

Ara Moodle hauria de ser accessible mitjançant:

```text
http://moodle.local/
```

---

## 7. Executar l'assistent d'instal·lació

Obrir el navegador i accedir a:

```text
http://moodle.local/
```

### 7.1. Seleccionar l'idioma

Seleccionar:

```text
Català (ca)
```

Prémer `Següent`.

### 7.2. Configurar les rutes

Introduir les dades següents:

**Adreça web:**

```text
http://moodle.local
```

**Directori Moodle:**

```text
C:\xampp\htdocs\moodle
```

**Directori de dades:**

```text
C:\moodledata
```

Comprovar que la carpeta de dades està fora de `htdocs`.

### 7.3. Seleccionar el controlador de base de dades

Seleccionar:

```text
MariaDB (native/mariadb)
```

Si no apareix, comprovar la configuració de PHP i les opcions disponibles de la versió instal·lada.

### 7.4. Configurar la connexió a la base de dades

Introduir les dades:

| Camp | Valor |
|---|---|
| Servidor | localhost |
| Base de dades | moodle_db |
| Usuari | root |
| Contrasenya | La configurada a MySQL |
| Prefix | mdl_ |
| Port | 3306 |

Si l'usuari root no té contrasenya, es pot deixar el camp buit en aquesta pràctica local.

Prémer `Següent`.

### 7.5. Comprovar els requisits del servidor

Moodle farà una comprovació automàtica.

Comprovar:

- Versió de PHP compatible.
- Extensions obligatòries instal·lades.
- Base de dades compatible.
- Paràmetres PHP correctes.
- Directori moodledata accessible.

Tots els requisits obligatoris han d'aparèixer correctament.

No s'han d'ignorar els errors obligatoris.

### 7.6. Crear l'administrador

Introduir les dades del compte administrador:

- Nom d'usuari: admin.
- Contrasenya: una contrasenya segura.
- Nom i cognoms.
- Correu electrònic.
- País.
- Zona horària.

Guardar les credencials en un lloc segur.

### 7.7. Configurar el lloc

Exemple de configuració:

| Camp | Valor |
|---|---|
| Nom complet | Aula Virtual de Pràctiques |
| Nom curt | AULA |
| País | Espanya |
| Zona horària | Europe/Madrid |

Prémer `Desa els canvis`.

La instal·lació hauria d'haver finalitzat correctament.

---

## 8. Comprovar que Moodle funciona

### 8.1. Comprovar l'accés

Accedir a:

```text
http://moodle.local/
```

Iniciar sessió amb el compte administrador.

Comprovar que es pot accedir al tauler i a l'administració del lloc.

### 8.2. Comprovar l'entorn del servidor

Entrar a:

```text
Administració del lloc
    → Servidor
        → Entorn
```

Comprovar que no hi ha errors obligatoris.

### 8.3. Comprovar la informació PHP

Entrar a:

```text
Administració del lloc
    → Servidor
        → Informació PHP
```

Comprovar la versió de PHP i les extensions carregades.

### 8.4. Comprovar les tasques programades

Entrar a:

```text
Administració del lloc
    → Servidor
        → Tasques programades
```

Comprovar que les tasques no presenten errors importants.

### 8.5. Fer proves pràctiques

Realitzar les proves següents:

- Iniciar sessió com a administrador.
- Crear un curs.
- Consultar els usuaris.
- Pujar una imatge.
- Pujar un document PDF.
- Tancar la sessió.
- Tornar a iniciar sessió.

La pujada de fitxers és especialment important perquè permet comprovar que Moodle pot escriure a `moodledata`.

---

## 9. Errors habituals i solucions

### Error 1. Apache no s'inicia

**Possible causa:** el port 80 està ocupat per un altre servei.

Comprovar-ho des de CMD:

```cmd
netstat -ano | findstr :80
```

Identificar el procés que ocupa el port i tancar el servei conflictiu o configurar Apache perquè utilitzi un altre port.

### Error 2. Extension intl missing

**Causa:** l'extensió intl està desactivada.

Solució al `php.ini`:

```ini
extension=intl
```

Guardar els canvis i reiniciar Apache.

### Error 3. Database connection failed

Possibles causes:

- MySQL està aturat.
- El nom de la base de dades és incorrecte.
- L'usuari o la contrasenya són incorrectes.
- La versió de la base de dades no és compatible.

Solució:

1. Comprovar que MySQL està en funcionament.
2. Obrir phpMyAdmin.
3. Comprovar que existeix `moodle_db`.
4. Verificar les credencials.
5. Comprovar la versió de MariaDB/MySQL.

### Error 4. No es pot escriure a moodledata

**Causa:** permisos insuficients.

Solució:

1. Comprovar que existeix `C:\moodledata`.
2. Revisar els permisos de la carpeta.
3. Comprovar que l'usuari que executa Apache pot escriure-hi.

### Error 5. Pantalla blanca

**Possible causa:** error PHP.

Activar temporalment al `php.ini`:

```ini
display_errors = On
log_errors = On
error_reporting = E_ALL
```

Reiniciar Apache.

Consultar el registre:

```text
C:\xampp\apache\logs\error.log
```

Quan es resolgui el problema, desactivar `display_errors`.

### Error 6. Moodle no troba el directori public

**Causa:** Apache no apunta al directori públic de Moodle 5.1.

Comprovar que el VirtualHost utilitza:

```apache
DocumentRoot "C:/xampp/htdocs/moodle/public"
```

Reiniciar Apache.

### Error 7. Error de versió de MariaDB

**Causa:** el motor de base de dades no compleix els requisits de Moodle.

Comprovar la versió:

```sql
SELECT VERSION();
```

Solució: instal·lar una versió compatible de MariaDB/MySQL o utilitzar una versió de Moodle adequada.

---

## 10. Activar la depuració de Moodle

Si apareix un error que no es pot identificar, es pot activar temporalment la depuració.

Obrir:

```text
C:\xampp\htdocs\moodle\config.php
```

Afegir abans de la línia final `require_once`:

```php
@error_reporting(E_ALL);
@ini_set('display_errors', '1');

$CFG->debug = E_ALL;
$CFG->debugdisplay = 1;
```

Això permet veure informació detallada dels errors.

Quan s'hagi solucionat el problema, desactivar la visualització d'errors i retirar les línies temporals de depuració.

---

## 11. Revisar el fitxer config.php

Quan finalitza la instal·lació, Moodle genera automàticament:

```text
C:\xampp\htdocs\moodle\config.php
```

Aquest fitxer conté les dades de configuració de Moodle.

Exemple orientatiu:

```php
<?php

unset($CFG);

global $CFG;

$CFG = new stdClass();

$CFG->dbtype    = 'mariadb';
$CFG->dblibrary = 'native';
$CFG->dbhost    = 'localhost';
$CFG->dbname    = 'moodle_db';
$CFG->dbuser    = 'USUARI_PRIVAT';
$CFG->dbpass    = 'CONTRASENYA_PRIVADA';

$CFG->prefix    = 'mdl_';

$CFG->wwwroot   = 'http://moodle.local';
$CFG->dataroot  = 'C:\\moodledata';

$CFG->admin     = 'admin';

require_once(__DIR__ . '/lib/setup.php');
```

**Important:** aquest codi és un exemple per documentar la pràctica. No s'ha de substituir el `config.php` real per aquest exemple.

### 11.1. Preparar una còpia sanejada

Per guardar-lo a Obsidian, eliminar o substituir:

- Contrasenyes.
- Claus secretes.
- Credencials.
- Qualsevol altra dada sensible.

Exemple:

```php
$CFG->dbhost = 'localhost';
$CFG->dbname = 'moodle_db';
$CFG->dbuser = 'USUARI_OCULT';
$CFG->dbpass = '********';

$CFG->wwwroot = 'http://moodle.local';
$CFG->dataroot = 'C:\\moodledata';
```

No publicar mai el fitxer `config.php` original.

---

## 12. Documentar la pràctica a Obsidian

Crear una carpeta:

```text
Instal·lació Moodle XAMPP/
```

Estructura recomanada:

```text
Instal·lació Moodle XAMPP/
│
├── 01 - Introducció.md
├── 02 - Configuració PHP.md
├── 03 - Base de dades.md
├── 04 - Moodledata.md
├── 05 - Instal·lació Moodle.md
├── 06 - Configuració final.md
├── 07 - Proves i verificacions.md
├── 08 - Errors i solucions.md
├── 09 - config.php sanejat.md
│
└── Captures/
    ├── 01 - XAMPP.png
    ├── 02 - php.ini.png
    ├── 03 - phpinfo.png
    ├── 04 - phpMyAdmin.png
    ├── 05 - moodledata.png
    ├── 06 - Carpetes Moodle.png
    ├── 07 - Instal·lador.png
    ├── 08 - Requisits Moodle.png
    ├── 09 - Moodle principal.png
    └── 10 - Prova PDF.png
```

### 12.1. Captures que cal guardar

- XAMPP amb Apache i MySQL en funcionament.
- `php.ini` amb les extensions activades.
- `phpinfo()` mostrant PHP 8.2.
- phpMyAdmin amb la base de dades creada.
- Carpeta `moodledata` fora de `htdocs`.
- Carpeta Moodle amb el directori `public`.
- Assistent d'instal·lació.
- Comprovació de requisits.
- Moodle amb sessió iniciada.
- Pujada correcta d'un PDF.
- Còpia sanejada de `config.php`.

### 12.2. Plantilla per registrar errors

Per cada error que aparegui, documentar:

```markdown
## Error: [Nom de l'error]

### Descripció
Què ha passat?

### Missatge d'error
Copiar el missatge exacte.

### Causa
Quin era el problema?

### Solució
Quins passos s'han seguit?

### Resultat
S'ha solucionat correctament?

### Captura
[Afegir captura de pantalla]
```

---

## 15. Documentació oficial

- [Web oficial de XAMPP](https://www.apachefriends.org/)
- [Descàrrega oficial de Moodle](https://download.moodle.org/releases/supported/)
- [Documentació de Moodle](https://docs.moodle.org/)
- [Requisits de Moodle 5.1](https://moodledev.io/general/releases/5.1)
- [Instal·lació de Moodle](https://docs.moodle.org/501/en/Install)
- [Documentació de PHP](https://www.php.net/manual/en/ini.core.php)


## config.php (versió anonimitzada)

```php
[enganxa aquí el teu config.php un cop generat per l'assistent --
substitueix qualsevol valor sensible per XXXX si no és buit]
```

![[moodle-admin-sense-avisos.png]]

> [!WARNING] Error trobat durant la instal·lació
> **Símptoma:** [descriu l'error, o escriu "cap error"]
> **Causa:** [per què passa, si n'hi ha]
> **Solució aplicada:** [què has fet exactament]
