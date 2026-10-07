El prompt, Actua com a tècnic de sistemes. Explica'm pas a pas com instal·lar XAMPP a Windows per fer-lo servir com a servidor local de desenvolupament per WordPress. Inclou els components que he de seleccionar durant la instal·lació i com verificar que ha funcionat.

La resposta.
XAMPP inclou Apache, MariaDB, PHP i Perl; per a WordPress, els components essencials són sobretot Apache + MariaDB + PHP + phpMyAdmin. XAMPP està pensat per a desenvolupament, no per exposar un servidor a Internet en producció.

1. Descarrega XAMPP

Descarrega l'instal·lador de Windows des de la pàgina oficial de XAMPP.

Si tens Windows 10 o 11 de 64 bits, escull la versió de Windows 64-bit compatible amb la versió de PHP que necessitis.

Important per a WordPress: abans de triar una versió antiga de XAMPP, comprova que la versió de PHP sigui compatible amb la versió de WordPress i amb els plugins/temes que utilitzaràs.

2. Executa l'instal·lador

Fes doble clic sobre el fitxer .exe.

Si Windows mostra una advertència de Control de comptes d'usuari (UAC), accepta-la.

És possible que XAMPP mostri un avís indicant que instal·lar-lo dins de Program Files pot donar problemes de permisos. Per evitar-los, et recomano:

C:\xampp

Això també coincideix amb la ubicació habitual de XAMPP a Windows.

3. Selecciona els components

Quan aparegui Select Components, veuràs una llista semblant a aquesta:

Component	Seleccionar?	Per què
Apache	✅ Sí	Servidor web que executarà WordPress
MySQL / MariaDB	✅ Sí	Base de dades de WordPress
PHP	✅ Sí	Llenguatge amb què funciona WordPress
phpMyAdmin	✅ Sí	Administrar la base de dades des del navegador
Perl	⚪ Opcional	No el necessites per a WordPress
FileZilla FTP Server	❌ No	Innecessari per a desenvolupament local
Mercury Mail Server	❌ No	No necessari inicialment
Tomcat	❌ No	Serveix per a aplicacions Java, no WordPress
Webalizer	❌ No	Estadístiques; no necessari

Configuració que jo triaria:

☑ Apache
☑ MariaDB/MySQL
☑ PHP
☑ phpMyAdmin
☐ Perl
☐ FileZilla FTP Server
☐ Mercury Mail Server
☐ Tomcat
☐ Webalizer

El nom pot variar lleugerament segons la versió de XAMPP. XAMPP actual utilitza MariaDB en lloc de MySQL.

4. Tria la carpeta d'instal·lació

Quan pregunti on instal·lar XAMPP, posa:

C:\xampp

Evitaria:

C:\Program Files\xampp

perquè la carpeta Program Files està més restringida per Windows i pot provocar problemes de permisos amb fitxers del servidor.

Continua amb Next fins que comenci la instal·lació.

5. Finalitza la instal·lació

Quan acabi, deixa marcada l'opció:

Do you want to start the Control Panel now?

i prem Finish.

S'obrirà el XAMPP Control Panel, que és el centre des del qual controlaràs el servidor.

6. Inicia Apache i MariaDB

Al XAMPP Control Panel busca:

Apache
MariaDB

i prem Start en tots dos.

Hauries de veure alguna cosa semblant a:

Apache     Running
MariaDB    Running

Normalment els serveis que estan funcionant apareixen ressaltats en verd.

Per WordPress, aquests són els dos serveis que necessites tenir actius.

No cal iniciar FileZilla, Mercury ni Tomcat.

7. Comprova Apache

Obre el navegador i escriu:

http://localhost/

També pots utilitzar:

http://127.0.0.1/

Si tot funciona correctament, apareixerà la pàgina inicial de XAMPP. Aquesta és precisament la comprovació que recomana la documentació de XAMPP.

Què acabes de verificar?

Has comprovat que:

Navegador
    ↓
Apache
    ↓
XAMPP

funciona correctament.

8. Comprova MariaDB i phpMyAdmin

Ara obre:

http://localhost/phpmyadmin/

Hauries de veure la interfície de phpMyAdmin.

Això comprova que:

phpMyAdmin
     ↓
MariaDB

estan funcionant.

XAMPP inclou phpMyAdmin precisament per facilitar la gestió de la base de dades des del navegador.

9. Crea la base de dades per a WordPress

A phpMyAdmin:

Ves a Bases de dades.
Busca Crear base de dades.
Escriu, per exemple:
wordpress
Com a intercalació/collation, si et dona l'opció, pots utilitzar:
utf8mb4_unicode_ci
Prem Crear.

Ja tens la base de dades buida on WordPress guardarà:

usuaris
entrades
pàgines
configuració
comentaris
plugins
opcions del lloc
10. Prepara la carpeta de WordPress

La carpeta pública d'Apache a XAMPP és:

C:\xampp\htdocs\

Per exemple, si vols crear un lloc anomenat prova, pots tenir:

C:\xampp\htdocs\prova\

i posar-hi dins els fitxers de WordPress.

La URL serà:

http://localhost/prova/

Per tant, pots tenir diversos projectes alhora:

C:\xampp\htdocs\
│
├── client1\
├── client2\
├── botiga\
└── prova\

i accedir-hi amb:

http://localhost/client1/
http://localhost/client2/
http://localhost/botiga/
http://localhost/prova/
11. Comprovar que PHP funciona

Per fer una comprovació independent, pots crear:

C:\xampp\htdocs\info.php

amb aquest contingut:

<?php
phpinfo();

Després visita:

http://localhost/info.php

Si apareix una pàgina amb informació de PHP, Apache està executant PHP correctament.

Després elimina info.php; no cal deixar aquesta pàgina disponible.

12. Comprovar que tot està preparat per WordPress

Abans d'instal·lar WordPress, hauries de poder verificar aquestes quatre coses:

Prova	URL/element	Resultat esperat
Apache	http://localhost/	Pàgina de XAMPP
PHP	http://localhost/info.php	Informació de PHP
MariaDB	XAMPP Control Panel	Running
phpMyAdmin	http://localhost/phpmyadmin/	Interfície de phpMyAdmin

Si les quatre proves són correctes, XAMPP ja està preparat com a servidor local de WordPress.

⚠️ Si Apache no arrenca

Aquest és un problema bastant habitual.

Si prems Start i Apache s'atura immediatament, sovint hi ha un conflicte amb el port 80 o 443. Per exemple, algun altre programa o servei de Windows pot estar utilitzant aquests ports.

Al XAMPP Control Panel pots consultar:

Apache → Logs → Apache (error.log)

També pots revisar la configuració dels ports amb:

Apache → Config → httpd.conf

No canviaria els ports d'entrada de manera preventiva: primer comprova si realment hi ha un conflicte.

⚠️ Si MariaDB no arrenca

Fes una comprovació similar:

MariaDB → Logs

Busca missatges d'error relacionats amb el port o amb la base de dades.

I evita tenir simultàniament altres instal·lacions de MySQL/MariaDB funcionant si no les necessites, perquè poden competir pel mateix port.

Configuració final recomanada

Per començar amb WordPress, jo deixaria XAMPP així:

C:\xampp
│
├── apache\
├── htdocs\
│   └── el-meu-wordpress\
├── mariadb\
├── php\
└── phpMyAdmin\

I al XAMPP Control Panel:

Apache       🟢 Running
MariaDB      🟢 Running
FileZilla    ⚪ Stopped
Mercury      ⚪ Stopped
Tomcat       ⚪ Stopped

A partir d'aquí, la següent fase és instal·lar WordPress dins de C:\xampp\htdocs\ i connectar-lo a la base de dades wordpress.