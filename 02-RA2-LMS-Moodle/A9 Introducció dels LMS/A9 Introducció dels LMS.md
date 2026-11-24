
02-RA2-LMS-Moodle/A9-Introduccio/conceptes-lms.md
---
tags: [MP08, RA2, A9, LMS, Moodle, conceptes]
created: [10/11/26]
status: completat
---

# A9 -- Introducció als LMS

> [!INFO] Enunciat
> Defineix els conceptes clau d'un LMS, construeix un prompt R-C-T-F
> per comparar Moodle/Canvas/Google Classroom i verifica les dades,
> troba tres institucions catalanes que usin Moodle, i documenta la
> jerarquia d'un LMS.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): totes les definicions amb paraules pròpies i
>   exemples reals, taula comparativa verificada amb fonts, diagrama
>   complet amb tots els nivells.
> - Suficient (5-8): definicions presents però copiades o sense
>   exemples, o taula sense verificació, o diagrama parcial.
> - Insuficient (0-4): nota incompleta (menys de 3 definicions), sense
>   taula, o sense diagrama.

> [!NOTE] Definicions clau
> - **LMS**: És una plataforma que permet a un professor organitzar un curs i al alumnes aprendre, entregar tasques i consultar notes.
> - **SCORM**: És un estàndard que es poden utilitzar en diferents plataformes LMS compatibles
> - **xAPI (Tin Can)**: És un altre estàndard que permet registrar experiencies i activitats d'aprenentatge d'una persona, fins i tot fora d'un LMS
> - **Rols bàsics (estudiant/professor/administrador)**: Són els permisos que té cada usuari dins de la plataforma, l'estudiant consulta materials i fa activitats, el professor crea cursos i corregeix tasques, o l'administrador gestions els usuaris i confugira la plataforma.

> [!QUOTE] El prompt que he construït
> Actua com expert especialitzat en tecnologia educativa, soc alumne de 1 SMX, i vull entendre quin LMS s'adapta a quin context, necessito que en facis una taula amb columnes "Moodle/Canvas/Google classroom i les files que calguin, la resposta te que ser en format Markdown.

## Taula generada per la IA (sense editar)

| Característica | Moodle | Canvas | Google Classroom |
|---|---|---|---|
| **Model de llicència** | Programari lliure (GPL v3) | Codi obert (AGPLv3) i versió comercial | Programari propietari |
| **Cost** | Gratuït si s'instal·la en servidor propi; hosting i manteniment poden tenir cost | Versió institucional de pagament; cost segons contracte | Gratuït en l'edició Education Fundamentals per a institucions elegibles |
| **Hosting** | Autoallotjat o al núvol (MoodleCloud) | Principalment al núvol; també es pot autoallotjar la versió de codi obert | Només al núvol de Google |
| **Estàndards suportats (SCORM/xAPI)** | SCORM integrat; xAPI mitjançant plugins o integracions | SCORM mitjançant integració; xAPI parcial amb eines externes | No té suport natiu complet per SCORM ni xAPI |
| **Facilitat d'ús** | Mitjana: moltes opcions i pot requerir aprenentatge inicial | Alta: interfície moderna i organització clara | Molt alta: senzill i intuïtiu |
| **Personalització** | Molt alta: plugins, temes i modificació del codi | Alta: integracions i modificació del codi obert | Baixa: opcions limitades de personalització |
| **Millor cas d'ús** | Centres educatius i FP que necessiten cursos i avaluacions completes | Universitats i institucions que busquen una plataforma robusta | Escoles i professors que volen gestionar tasques i materials fàcilment |

> [!WARNING] Dades corregides després de verificar-les
> - **Dada 1**: La IA deia que Moodle és programari lliure amb llicència GPL v3 -> La font oficial confirma que Moodle es distribueix sota la llicència GNU GPL. -- Font: [https://docs.moodle.org/all/es/Licencia]()
> - **Dada 2**: La IA deia que Google Classroom és gratuït ->  La font oficial confirma que Google Classroom és gratuït amb l'edició Education Fundamentals per als centres educatius que compleixen els requisits. -- Font: [https://edu.google.com/intl/ALL_es/workspace-for-education/products/classroom/editions/]()

## Taula final (verificada i corregida)

| Característica | Moodle | Canvas | Google Classroom |
|---|---|---|---|
| **Model de llicència** | Programari lliure amb llicència GNU GPL v3 o posterior. | Codi obert amb llicència AGPLv3 i també versió comercial. | Programari propietari de Google. |
| **Cost** | Gratuït per descarregar i instal·lar. L'allotjament i manteniment poden tenir cost. MoodleCloud és de pagament. | La versió comercial institucional és de pagament. El codi obert es pot descarregar gratuïtament, però necessita infraestructura i manteniment. | Education Fundamentals és gratuït per a institucions elegibles. Altres edicions són de pagament. |
| **Hosting (autoallotjat o núvol)** | Es pot autoallotjar en un servidor propi o contractar allotjament extern. MoodleCloud funciona al núvol. | La versió comercial funciona al núvol d'Instructure. La versió de codi obert es pot autoallotjar. | Funciona al núvol de Google; no es pot instal·lar en un servidor propi. |
| **Estàndards suportats (SCORM/xAPI)** | SCORM 1.2 integrat. xAPI no té suport complet de fàbrica; necessita plugins o integracions. | SCORM 1.2 i 2004 mitjançant integració SCORM. xAPI parcial mitjançant eines externes. | No ofereix suport natiu complet per SCORM ni xAPI. Pot integrar eines externes. |
| **Facilitat d'ús** | Mitjana: ofereix moltes funcions, però pot requerir aprenentatge inicial. | Alta: interfície moderna i organització clara dels cursos. | Molt alta: interfície senzilla i intuïtiva. |
| **Personalització** | Molt alta: permet instal·lar plugins, canviar temes i modificar el codi. | Alta en la versió de codi obert; també permet integracions i extensions. | Baixa: personalització limitada a les opcions que ofereix Google. |
| **Millor cas d'ús** | Centres educatius, FP i universitats que necessiten cursos, activitats i avaluacions completes i personalitzables. | Universitats i institucions que busquen una plataforma completa, integrada i amb gestió avançada. | Escoles i professors que volen compartir materials, gestionar tasques i comunicar-se fàcilment amb els alumnes. |

## Exemples reals a Catalunya

- Universitat Autònoma de Barcelona (UAB) -- https://sso.uab.cat/cas/login?service=https%3A%2F%2Fcv.uab.cat%2Fprotected%2Findex.jsp
- Universitat Rovira i Virgili -- [https://campusvirtual.urv.cat/local/alternatelogin/index.php]()
- Universitat de Barcelona (UB) -- [https://campusvirtual.ub.edu/]()

## Jerarquia d'un LMS (Moodle)

```
Lloc Moodle (Site)
└── Categories -- Agrupen cursos relacionats. Exemple: Aplicacions Web
    └── Cursos -- Contenen els continguts d'una assignatura. Exemple: RA2 - LMS
        └── Seccions / Temes -- Organitzen els continguts del curs. Exemple:    Tema 1 - Introducció als LMS
            └── Activitats i Recursos -- Materials i excercicis per aprendre. Exemple: apunts PDF, qüestionaris i tasques.
```

## Enllaços
- [[A10-Instal·lacio-Moodle]] -- Instal·lació pràctica
- [[README-RA2]] -- Índex del RA2
