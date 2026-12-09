02-RA2-LMS-Moodle/A12-UsuarisRols/usuaris-rols-moodle.md

---
tags: [MP08, RA2, A12, Moodle, usuaris, rols, CSV]
created: [9/12/26]
status: completat
---

# A12 -- Gestió d'Usuaris i Rols a Moodle

> [!INFO] Enunciat
> Crea els usuaris professor (rol de curs) i gestor (rol de lloc).
> Construeix un prompt per generar un CSV amb 5 estudiants ficticis,
> importa'l, matricula'ls, crea un grup, i verifica empíricament els
> permisos amb un compte d'estudiant.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): professor i gestor amb rols correctes + 5
>   estudiants importats i matriculats + grup amb 3 estudiants +
>   verificació de permisos documentada.
> - Suficient (5-8): 3-4 estudiants importats, o grup sense prou
>   estudiants, o verificació sense documentar.
> - Insuficient (0-4): usuaris no creats, CSV no importat, o sense
>   grup creat.

## Usuaris de lloc/curs creats
- **professor**: rol Professor al curs MP08 - PdC
- **gestor-smx**: rol Gestor a nivell de lloc

> [!QUOTE] El prompt que he construït
> **Actua com expert en administració de moodle fet sobre XAMPP, vull importar 5 estudiants ficticis al meu curs mitjançant el format CSV de Moodle, el meu curs s'anomena "MP08 - Prova de Continguts", y el nom curt es "MP08 - PdC" necessito que em generis el contingut del CSV complet i explica'm els camps obligatoris, fes-ho amb format CSV complet, llest per desar, no vull errors.**
>

## CSV generat (sense les contrasenyes reals si les has canviat)

```csv
username,password,firstname,lastname,email,course1,role1
marc.puig,Smx@2024!,Marc,Puig Ferrer,marc.puig@fp-smx.local,MP08-AW-2425,student
anna.costa,Smx@2024!,Anna,Costa Vila,anna.costa@fp-smx.local,MP08-AW-2425,student
pau.roca,Smx@2024!,Pau,Roca Mas,pau.roca@fp-smx.local,MP08-AW-2425,student
laia.font,Smx@2024!,Laia,Font Jorda,laia.font@fp-smx.local,MP08-AW-2425,student
joel.vidal,Smx@2024!,Joel,Vidal Camps,joel.vidal@fp-smx.local,MP08-AW-2425,student
```

![[A12_Izan_Alonso_usuaris-importats.png|700]]

![[A12_Izan_Alonso_GrupA_Estudiants.png]]

## Verificació de permisos (compte estudiant)

| Pot fer-ho un Estudiant? | Resultat real |
|---|---|
| **Veure el contingut del curs on està matriculat** | **Sí.** Des de «My courses» entra a MP08 - Prova de Continguts i veu les seccions i els recursos. |
| **Veure altres cursos de Moodle on NO està matriculat** | **No.** No pot entrar al contingut d'un curs on no està matriculat. |
| **Accedir a Administración del sitio** | **No.** No apareix el menú «Site administration» i, si escriu /admin a la URL, Moodle mostra un missatge de permisos. |
| **Editar el contingut del curs (afegir/eliminar recursos)** | **No.** No apareix l'interruptor «Edit mode» ni cap opció per afegir o eliminar recursos. |
| **Lliurar la tasca creada a l'activitat anterior** | **Sí.** A la tasca apareix el botó «Add submission» i pot pujar el lliurament. |

> [!TIP] Reflexió
> La veritat és que em pensava que el CSV donaria més problemes, però va funcionar a la primera: Moodle va crear els 5 estudiants i els va matricular al curs sense cap error. Lo únic que havia de vigilar era el nom curt del curs, perquè si no coincideix exactament, Moodle no els matricula, així que li ho vaig posar tal qual al prompt. 
