01-RA1-GestorsContinguts/A3-XAMPP/instal·lacio-xampp.md
---
tags: [MP08, RA1, A3, XAMPP, Apache, MySQL]
created: [8/10/2026]
status: completat
---

# A3 -- Instal·lació XAMPP

> [!INFO] Enunciat
> Demana a la IA una guia d'instal·lació de XAMPP i guarda-la sense
> seguir-la encara. Instal·la XAMPP seguint el procés oficial de
> l'activitat, documentant cada pas amb una captura de ShareX.
> Acaba comparant la resposta de la IA amb el que realment has fet.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): procés real documentat amb captures a cada pas
>   clau + comparativa que identifica correctament si la IA s'ha
>   equivocat o ha inventat algun pas.
> - Suficient (5-8): captures presents però comparativa superficial
>   o inexistent.
> - Insuficient (0-4): sense captures, o la resposta de la IA es
>   presenta com si fos el procés real.

## Resposta de la IA (guia d'instal·lació)

# Instal·lar XAMPP a Windows per a WordPress

Descarrega **XAMPP per a Windows** des de la web oficial d'Apache Friends.

Durant la instal·lació, selecciona aquests components:

```text
Apache
MariaDB
PHP
phpMyAdmin
```

Pots deixar la carpeta d'instal·lació per defecte:

```text
C:\xampp
```

Quan acabi la instal·lació, obre **XAMPP Control Panel** i inicia **Apache** i **MySQL/MariaDB**.

Per comprovar que Apache funciona, obre:

```text
http://localhost
```

Per comprovar la base de dades, obre:

```text
http://localhost/phpmyadmin
```

Ara descarrega WordPress, descomprimeix-lo i copia la carpeta `wordpress` dins:

```text
C:\xampp\htdocs\
```

Crea una base de dades anomenada:

```text
wordpress
```

A continuació, obre:

```text
http://localhost/wordpress
```

Durant la instal·lació de WordPress utilitza:

```text
Base de dades: wordpress
Usuari: root
Contrasenya: [buida]
Servidor: localhost
```

Quan finalitzi, el lloc estarà disponible a:

```text
http://localhost/wordpress
```

I el panell d'administració a:

```text
http://localhost/wordpress/wp-admin
```

Si aquestes adreces funcionen i Apache i MariaDB apareixen com a actius al XAMPP Control Panel, l'entorn local està correctament configurat.


## Procés real (captures ShareX)

### 1. Descàrrega
![[xampp-01-descarrega.png]]
![[Captura de pantalla 2026-10-07 132108.png]]
### 2. Selecció de components
![[xampp-02-components.png]]

### 3. Control Panel amb Apache i MySQL actius
![[xampp-03-control-panel.png]]

### 4. localhost funcionant
![[xampp-04-localhost.png]]

### 5. phpMyAdmin i base de dades creada
![[xampp-05-phpmyadmin.png]]

## Versió instal·lada
- **XAMPP**: [versió]
- **PHP**: [versió]
- **SO**: [la teva versió de Windows]

> [!WARNING] Error trobat
> **Símptoma:** [descriu l'error, o escriu "cap error"]
> **Causa:** [per què passa, si n'hi ha]
> **Solució aplicada:** [què has fet exactament]

> [!TIP] Comparativa: IA vs. procés real
> [Ha explicat la IA algun pas de manera diferent al que realment has
> fet? S'ha inventat o saltat algun pas? Ha estat útil o l'has hagut
> de corregir? Escriu-ho aquí amb exemples concrets.]


