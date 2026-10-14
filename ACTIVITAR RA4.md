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
[enganxa aquí el teu wp-config.php -- si DB_PASSWORD o les claus
AUTH/SALT no són buides, substitueix els valors reals per XXXX]
```

## Estructura de directoris segons la IA

[enganxa aquí, tal qual, el que t'ha dit la IA sobre com queden
organitzats els fitxers de WordPress dins de htdocs]

## Estructura real (observada al teu ordinador)

[obre C:\xampp\htdocs\wordpress i escriu aquí què hi trobes
realment -- carpetes i fitxers principals]

> [!WARNING] Error trobat durant la instal·lació
> **Símptoma:** [descriu l'error, o escriu "cap error"]
> **Causa:** [per què passa, si n'hi ha]
> **Solució aplicada:** [què has fet exactament]

> [!TIP] Comparativa: IA vs. realitat
> [La guia de la IA tenia algun pas equivocat, desactualitzat o
> inventat? Coincidia l'estructura de directoris que et va donar amb
> la que has trobat realment? Explica-ho amb exemples concrets.]
