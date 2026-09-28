01-RA1-GestorsContinguts/A2-Conceptes/conceptes-web.md

---
tags: [MP08, RA1, A2, conceptes, web, CMS]
created: [28/09/26]
status: completat
---

# A2 -- Conceptes Bàsics Web i CMS

## Tasca 1 · Conceptes clau

> [!INFO] Enunciat
> Defineix amb les teves pròpies paraules (no copiades) els sis conceptes
> següents: URL, HTTP/HTTPS, servidor web, CMS, base de dades i
> client-servidor. Cada definició ha d'anar acompanyada d'un exemple real.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): tots els conceptes definits amb paraules pròpies,
>   amb exemples i citats correctament.
> - Suficient (5-8): conceptes presents però parcialment copiats o sense
>   exemples.
> - Insuficient (0-4): nota absent, buida o copiada íntegrament.

> [!NOTE] Definicions clau
>## Conceptes d'Aplicacions Web

### 1. URL
Es la adreça que serveix per trobar una pagina o un recurs a Internet. Per exemple, `https://www.google.com` es una URL.

### 2. HTTP/HTTPS
Es un protocol que fa que el navegador i el servidor es comuniquin. HTTPS es la versio segura d'HTTP perque les dades estiguin xifrades.

### 3. Servidor web
Es un ordinador o programa que guarda i envia les pagines web quan un usuari les demana des del navegador.

### 4. CMS
Es un sistema que permet crear i gestionar una pagina web sense haver de programar tot manualment, com per exemple, WordPress.

### 5. Base de dades
Es un sistema on es guarda informacio de manera ordenada perque es pugui consultar, modificar o eliminar facilment. com per exemple, pot guardar els usuaris i contrasenyes d'una web.

### 6. Client-servidor
Es un model on el client o navegador fa una peticio al servidor, i el servidor li respon amb la informacio que ha demanat, com per exemple, quan entrem en una pagina web, el navegador demana la pagina al servidor i el servidor l'envia.

## Tasca 2 · Mapa mental de l'arquitectura CMS

> [!INFO] Enunciat
> Crea un mapa mental de l'arquitectura d'un CMS fent servir llistes
> imbricades de Markdown. Ha de tenir les quatre capes (presentació,
> lògica, dades, infraestructura), cadascuna amb els seus elements.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): mapa complet amb les quatre capes.
> - Suficient (5-8): mapa present però incomplet (falten capes).
> - Insuficient (0-4): sense mapa mental o incorrecte.

## Mapa Mental -- Arquitectura d'un CMS

- # Mapa mental: Arquitectura d'un CMS

- **CMS**
  - **Capa de presentacio**
    - Interficie d'administracio
    - Plantilles i temes
    - Pagines web
    - Formularis
  - **Capa de logica**
    - Gestio d'usuaris
    - Gestio de continguts
    - Gestio de permisos
    - Plugins i extensions
  - **Capa de dades**
    - Base de dades
    - Taules
    - Fitxers multimedia
    - Copies de seguretat
  - **Capa d'infraestructura**
    - Servidor web
    - Sistema operatiu
    - Servidor de base de dades
    - Connexio a Internet

## Tasca 3 · Taula comparativa amb IA

> [!INFO] Enunciat
> Usa una eina d'IA amb el prompt indicat a sota, exactament com està
> escrit. Enganxa la resposta i afegeix una reflexió sobre què n'has
> revisat o canviat.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): prompt complet + taula generada + reflexió
>   crítica sobre la resposta.
> - Suficient (5-8): prompt present però sense reflexió crítica.
> - Insuficient (0-4): sense ús de IA o sense documentació.

> [!QUOTE] Prompt utilitzat
> «Actua com a professor de Formació Professional d'Informàtica. Estic
> cursant el mòdul MP08 (Aplicacions Web) del cicle SMX. Necessito una
> taula comparativa entre web estàtica i web dinàmica amb les columnes:
> Característica, Web Estàtica, Web Dinàmica. Afegeix exemples reals de
> cada tipus. Respon en català i en format Markdown.»

## Taula Comparativa (generada amb IA -- revisada per mi)

| Característica | Web Estàtica | Web Dinàmica |
|---|---|---|
| **Contingut** | El contingut és fix i es mostra igual per a tots els usuaris. | El contingut es pot generar o modificar segons l'usuari, les dades o altres factors. |
| **Tecnologies habituals** | HTML i CSS, amb JavaScript opcional. | HTML, CSS i JavaScript + llenguatges de servidor com PHP, Python, Java o Node.js. |
| **Base de dades** | Normalment no necessita una base de dades. | Sovint utilitza una base de dades per emmagatzemar i consultar informació. |
| **Generació de pàgines** | Les pàgines ja estan creades i el servidor les envia directament. | El servidor pot generar la pàgina en temps real a partir de dades o peticions de l'usuari. |
| **Interacció amb l'usuari** | Limitada, tot i que JavaScript pot afegir interactivitat. | Més elevada: registres, inicis de sessió, compres, comentaris, cerques, etc. |
| **Actualització del contingut** | Cal modificar els fitxers manualment i tornar-los a publicar. | El contingut es pot actualitzar des d'un gestor o aplicació. |
| **Rendiment** | Generalment molt ràpida, ja que el servidor lliura fitxers preexistents. | Pot requerir més recursos perquè el servidor ha de processar les peticions. |
| **Complexitat** | Més senzilla de desenvolupar i mantenir. | Més complexa perquè pot implicar servidor, bases de dades i lògica d'aplicació. |
| **Exemple real** | Una pàgina personal o un lloc web corporatiu senzill format per fitxers HTML. | Amazon, on els productes, preus, cistella i compte d'usuari es generen a partir de dades. |
| **Altres exemples** | Documentació HTML o un portafolis personal senzill. | YouTube, Instagram o un campus virtual. |


> [### Reflexió IA

He revisat la resposta de la IA i he comprovat que la informacio sigui correcta i si hi havien alguns errors per part de la IA, per aixi corregirlos, pero ha tingut molts pocs errors en general i finalment he afegit uns exemples reals per saber millor la diferencia que hi havia entre les webs estatiques i dinamiques.

## Tasca 4 · Diari d'aprenentatge

> [!INFO] Enunciat
> Omple l'entrada d'avui al diari d'aprenentatge amb dues o tres frases
> sobre què has après i què t'ha costat més. Es guarda en una nota
> independent: `06-Diari-Aprenentatge/[ANY-MES-DIA].md`.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): diari omplert amb reflexió sobre l'aprenentatge
>   del dia.
> - Suficient (5-8): diari present però superficial.
> - Insuficient (0-4): sense entrada al diari.
