02-RA2-LMS-Moodle/A11-RecursosActivitats/recursos-activitats-moodle.md
---
tags: [MP08, RA2, A11, Moodle, tasca, forum, bloc-html]
created: [30/11/2026]
status: completat
---

# A11 -- Creació de Recursos i Activitats a un Curs Moodle

> [!INFO] Enunciat
> Crea un curs de proves amb una Tasca, un Fòrum i un Arxiu. Afegeix
> un bloc personalitzat amb codi HTML propi (fet a mà o amb ajuda de
> la IA) i documenta tot el procés.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): curs configurat + tasca, fòrum i arxiu
>   funcionals + bloc HTML personalitzat i documentat.
> - Suficient (5-8): falta un dels tres recursos, o el bloc HTML no
>   està documentat.
> - Insuficient (0-4): curs no creat, o menys de dos recursos
>   afegits, o sense bloc personalitzat.

## Curs creat
- **Nom**: MP08 - Prova de Continguts
- **Format**: Temes, 3 seccions
## Tasca

![[Tasca-configuracio.png]]

## Fòrum

![[forum-primera-discussio.png]]

## Arxiu

![[arxiu-visible.png]]

## Bloc personalitzat HTML

> [!QUOTE] Prompt utilitzat (si has fet servir IA)
>Actua com expert en Moodle y Codi, vull crear un bloc personalitzat per al meu curs de Moodle, que es diu MP08 - Prova de Continguts. Em pots fer un codi HTML senzill i amb un disseny bonic? Vull que estigui en català i que tingui un missatge de benvinguda, una petita explicació del curs i alguns recordatoris sobre les activitats, les dates de lliurament i el fòrum de dubtes. M'agradaria que tingués colors suaus i que fos fàcil de llegir.

```html
<div style="background-color:#eaf2f8; padding:15px; border-radius:10px; border-left:5px solid #2874a6; font-family:Arial,sans-serif;">
    <h3 style="color:#1b4f72;">Benvinguts al curs!</h3>

    <p>Benvinguts a l'espai virtual d'aprenentatge del curs <strong>MP08 - Prova de Continguts</strong>.</p>

    <p>En aquest espai trobareu els materials, les activitats i els recursos necessaris per seguir el curs.</p>

    <h4 style="color:#2874a6;">Recordeu:</h4>
    <ul>
        <li>Reviseu les activitats i les dates de lliurament.</li>
        <li>Consulteu el fòrum per resoldre els vostres dubtes.</li>
        <li>Entregueu les activitats dins del termini establert.</li>
    </ul>

    <p style="text-align:center; color:#1b4f72;"><strong>Bon curs i bona feina!</strong></p>
</div>
```

> [!TIP] Reflexió
> He utilitzat ChatGPT per crear el codi HTML del bloc personalitzat. El codi ha funcionat correctament a Moodle i he pogut afegir-lo sense haver de fer grans modificacions.
> 
> He après que Moodle permet personalitzar els blocs amb HTML i CSS, però que no tots els elements o estils es mostren sempre de la mateixa manera. Per això, és important utilitzar un codi senzill i comprovar com queda un cop guardat dins del cur

