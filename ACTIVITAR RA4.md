---
tags:
  - MP08
  - RA1
  - A4
  - WordPress
  - wp-config
  - XAMPP
created:
  - 14/10/2026
status: completat
---
01-RA1-GestorsContinguts/A4-WordPress/instalacio-wordpress.md
# A4 -- Instal·lació de WordPress sobre XAMPP

> [!INFO] Enunciat
> Construeix el teu propi prompt (R-C-T-F) per demanar a la IA una
> guia pràctica d'instal·lació de WordPress sobre XAMPP. Segueix el
> procés oficial d'aquesta activitat mentre compares cada pas amb el
> que et diu la IA. Documenta wp-config.php (anonimitzat), l'estructura
> de directoris que et doni la IA, i la comparativa amb el que trobis
> realment al teu ordinador.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): WordPress accessible i wp-admin operatiu +
>   comparativa detallada IA vs. realitat, amb errors detectats si
>   n'hi ha.
> - Suficient (5-8): WordPress instal·lat però comparativa superficial
>   o wp-config.php amb constants sense explicar.
> - Insuficient (0-4): WordPress no accessible, o la guia de la IA es
>   presenta com si fos el procés seguit sense verificar-la.

> [!QUOTE] El prompt que he construït
> Actua com a expert en temes de Wordpress i entorns de desenvolupament local, en el meu cas ja tinc XAMPP actiu i tinc una BD anomenada wordpress_db amb una cotació utf8mb4_unicode_ci, necessito que em facis una guía pas a pas per instal·lar i configurar WordPress, incloent wp-config.php, vull la resposta amb pasos numerats y una resposta no tan llarga, resumida i directa, en format Markdown

## Resposta de la IA (guia d'instal·lació)
# Instal·lació de WordPress amb XAMPP

## 1. Descarregar WordPress

1. Descarrega WordPress des de https://wordpress.org/download/.
2. Descomprimeix el fitxer ZIP.
3. Copia la carpeta `wordpress` dins de:

   `C:\xampp\htdocs\`

4. Canvia el nom de la carpeta a `elmeuprojecte`, si ho desitges.

## 2. Iniciar XAMPP

1. Obre el tauler de control de XAMPP.
2. Inicia els serveis **Apache** i **MySQL**.
3. Comprova que tots dos estiguin actius.

## 3. Configurar `wp-config.php`

1. Accedeix a `C:\xampp\htdocs\elmeuprojecte\`.
2. Duplica el fitxer `wp-config-sample.php`.
3. Canvia el nom de la còpia a `wp-config.php`.
4. Obre el fitxer i configura les dades de la base de dades:

```php
define( 'DB_NAME', 'wordpress_db' );
define( 'DB_USER', 'root' );
define( 'DB_PASSWORD', '' );
define( 'DB_HOST', 'localhost' );
```

5. Comprova que la configuració de codificació sigui:

```php
define( 'DB_CHARSET', 'utf8mb4' );
define( 'DB_COLLATE', 'utf8mb4_unicode_ci' );
```

6. Desa els canvis.

**Nota:** aquests valors són els habituals de XAMPP. Si MySQL té una contrasenya configurada, introdueix-la a `DB_PASSWORD`.

## 4. Executar l'instal·lador

1. Obre el navegador i accedeix a:

   `http://localhost/elmeuprojecte/`

2. Selecciona l'idioma.
3. Introdueix el títol del lloc web.
4. Crea l'usuari administrador i una contrasenya segura.
5. Introdueix el correu electrònic.
6. Prem **Instal·la WordPress**.

## 5. Accedir a WordPress

Per entrar al panell d'administració, accedeix a:

`http://localhost/elmeuprojecte/wp-admin/`

Introdueix les credencials creades durant la instal·lació.

## 6. Configuració inicial

1. Ves a **Configuració → Generals** i comprova les dades del lloc.
2. Ves a **Configuració → Enllaços permanents** i selecciona **Nom de l'entrada**.
3. Comprova que la pàgina principal es carregui correctament.
4. Actualitza WordPress, els temes i els connectors quan sigui necessari.

## 7. Resum de dades

| Element | Valor |
|---|---|
| Servidor local | `localhost` |
| Base de dades | `wordpress_db` |
| Usuari MySQL | `root` |
| Contrasenya MySQL | Buida, per defecte a XAMPP |
| Codificació | `utf8mb4` |
| Col·lació | `utf8mb4_unicode_ci` |
| URL del projecte | `http://localhost/elmeuprojecte/` |
| Administració | `http://localhost/elmeuprojecte/wp-admin/` |

**Important:** la configuració amb `root` sense contrasenya és habitual en entorns locals, però no és recomanable per a un servidor de producció.
## wp-config.php (versió anonimitzada)

```php
define( 'DB_NAME', 'wordpress_db' );

/** Database username */
define( 'DB_USER', 'root' );

/** Database password */
define( 'DB_PASSWORD', '' );

/** Database hostname */
define( 'DB_HOST', 'localhost' );

/** Database charset to use in creating database tables. */
define( 'DB_CHARSET', 'utf8mb4' );

/** The database collate type. Don't change this if in doubt. */
define( 'DB_COLLATE', 'utf8mb4_unicode_ci' );

define('AUTH_KEY',         XXXXXXXXXXX);

define('SECURE_AUTH_KEY',  XXXXXXXXXXX);

define('LOGGED_IN_KEY',    XXXXXXXXXXX);

define('NONCE_KEY',        XXXXXXXXXXX);

define('AUTH_SALT',        XXXXXXXXXXX);

define('SECURE_AUTH_SALT', XXXXXXXXXXX);

define('LOGGED_IN_SALT',   XXXXXXXXXXX);

define('NONCE_SALT',      XXXXXXXXXXXX);

define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', false );

```

## Estructura de directoris segons la IA

## Estructura de directoris segons la IA

WordPress és un sistema de gestió de continguts (CMS) que organitza els seus fitxers en diferents directoris, cadascun amb una funció específica. En una instal·lació local amb XAMPP a Windows, l'estructura habitual es troba dins del directori `C:\xampp\htdocs\wordpress\`.

L'estructura principal de directoris i fitxers de WordPress és la següent:

```text
C:\xampp\htdocs\wordpress\
│
├── wp-admin\              # Fitxers del panell d'administració
│
├── wp-content\            # Continguts i elements personalitzables
│   ├── plugins\            # Extensions instal·lades
│   ├── themes\             # Temes i dissenys del lloc web
│   └── uploads\            # Imatges i altres fitxers multimèdia
│
├── wp-includes\            # Funcions i biblioteques internes del nucli
│
├── index.php               # Punt d'entrada principal de WordPress
├── wp-config.php           # Configuració de WordPress i connexió a la BD
├── wp-login.php            # Formulari d'inici de sessió
├── wp-load.php              # Carrega l'entorn i la configuració de WordPress
├── wp-settings.php          # Inicialitza els components del sistema
├── .htaccess                # Regles de configuració d'Apache, si existeix
└── readme.html              # Informació general de WordPress, si existeix
```

### Funció dels directoris principals

- **`wp-admin`**: conté els fitxers necessaris per gestionar el lloc web des del panell d'administració.
- **`wp-content`**: emmagatzema els elements que es poden personalitzar, com ara els temes, les extensions i els fitxers multimèdia.
- **`wp-includes`**: conté funcions, classes i biblioteques que formen part del nucli de WordPress.

### Relació amb la base de dades

El fitxer `wp-config.php` conté els paràmetres de configuració necessaris perquè WordPress es connecti amb el servidor de bases de dades MySQL o MariaDB. En aquesta instal·lació local, els valors configurats són:

- **Nom de la base de dades:** `wordpress_db`
- **Usuari de la base de dades:** `root`
- **Servidor de la base de dades:** `localhost`
- **Contrasenya:** buida, si es manté la configuració predeterminada de XAMPP.

La base de dades emmagatzema principalment les entrades, les pàgines, els usuaris i diverses opcions de configuració del lloc web. En canvi, els temes, les extensions i els fitxers multimèdia es guarden principalment al sistema de fitxers.

Aquesta separació permet que WordPress combini els fitxers del servidor amb les dades de la base de dades per generar les pàgines web dinàmicament.

**Nota:** aquesta és l'estructura habitual d'una instal·lació de WordPress. La presència d'alguns fitxers, com ara `.htaccess` i `readme.html`, pot variar segons la configuració i la versió instal·lada.

## Estructura real (observada al teu ordinador)

## Estructura observada al meu ordinador

Dins del directori `C:\xampp\htdocs\wordpress\`, hi ha les carpetes i els fitxers de la instal·lació local de WordPress.

**Wordpress/**
**wp-admin/**
**wp-content/**
**wp-includes/**
**index.php**
**wp-config-php**
**wp-login.php**
**wp-load.php**
**wp-settings.php**
**wp-blog-header.php**
**wp-cron.php**
**xmlrpc.php**
**readme.html**
**license.txt**

Aquesta estructura correspon als directoris i fitxers principals de WordPress. La llista definitiva s'ha de completar a partir dels elements que hi ha realment a l'ordinador.

> [!WARNING] Error trobat durant la instal·lació
> **Símptoma:** No he tingut cap error a l'hora de la instalació
> **Causa:** No ha passat cap error
> **Solució aplicada:** Res ja que no hi ha cap error

> [!TIP] Comparativa: IA vs. realitat
>La guia de la IA estava bé i no s'ha equivocat. L'estructura de directoris que em va donar coincidia amb la que he trobat al meu ordinador dins de la carpeta C:\xampp\htdocs\wordpress, Per exemple, he vist les carpetes **wp-admin, wp-content i wp-includes**. També hi ha fitxers importants com **index.php i wp-config.php**, Cada carpeta i fitxer té una funció diferent: wp-admin serveix per administrar **WordPress, wp-content** conté els temes, els plugins i les imatges, i **wp-config.php** conté la configuració per connectar amb la base de dades. Per tant, l'estructura que m'havia explicat la IA coincidia amb la instal·lació de WordPress que he fet amb XAMPP. No he trobat cap error important en aquesta part.

