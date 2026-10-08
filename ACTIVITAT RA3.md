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
![[Captura de pantalla 2026-10-07 132108.png]]
### 2. Selecció de components
![[Captura de pantalla 2026-10-07 132235.png]]
### 3. Control Panel amb Apache i MySQL actius
![[Captura de pantalla 2026-10-07 132343.png]]
### 4. localhost funcionant
![[Captura de pantalla 2026-10-07 132425.png]]
### 5. phpMyAdmin i base de dades creada
![[Captura de pantalla 2026-10-07 132646.png]]
## Versió instal·lada
- **XAMPP**: Versió 8.2.12
- **PHP**: Versió 8.2.12
- **SO**: Windows 11 Pro, Dev versión OS Build 21996.1

> [!WARNING] Error trobat
> **Símptoma:** Durant la instal·lació i configuració de XAMPP no s'ha produït cap error
> **Causa:** No hi ha
> **Solució aplicada:** No hi ha solució perquè XAMPP s'ha instal·lat i configurat correctament 

> [!TIP] Comparativa: IA vs. procés real
>En general, la resposta de la IA ha estat bastant bé, no s'ha inventat cap pas, els pasos han coincidit perfectament amb el procés que jo he fet servir sense IA, les instruccions han estat clares i fàcils de seguir, especialment a l'hora de seleccionar els components necessaris i comprovar que XAMPP funcionava correctament.


