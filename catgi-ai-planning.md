# Projecte d'Integració de la IA — CATGI

## Context del Client

**CATGI** és el **Col·legi de l'Arquitectura Tècnica de Girona**, un col·legi professional d'aparelladors i arquitectes tècnics de la demarcació de Girona.

**Web:** https://www.catgi.cat

### Àrees principals
- Gestió de membres col·legiats (professionals)
- **CECAM**: Centre d'Estudis de la Construcció i Anàlisi de Materials (laboratori d'assajos i certificació)
- Tràmits i visats
- Formació
- Comunicació i normativa sectorial

### Restriccions conegudes
- Nivell de privadesa **alt** (dades personals i professionals de col·legiats, expedients tècnics, certificats — RGPD aplicable)
- Nombre d'usuaris: **desconegut** (cal preguntar)
- Pressupost: **desconegut** (cal preguntar)

---

## Preguntes de Descoberta

### Bloc 1 — Organització i Persones

1. Quants empleats té el col·legi (personal intern)?
2. Quants col·legiats actius hi ha aproximadament?
3. Quins departaments o àrees funcionals existeixen? (Administració, CECAM, Formació, Comunicació, Visats…)
4. **Qui serien els usuaris finals de la IA?** Només el personal intern, o també els col·legiats des de la seva àrea privada?
5. Hi ha perfils tècnics a l'equip intern (informàtica, IT) o tot és externalitzat?

---

### Bloc 2 — Processos i Casos d'Ús

6. Quins processos actuals consumeixen més temps o recursos? (ex: gestió de tràmits, atenció a col·legiats, visats, informes CECAM…)
7. Hi ha tasques molt repetitives que es fan manualment ara?
8. Reben moltes consultes per telèfon o email que es podrien automatitzar?
9. Generen molts documents tipus (certificats, informes, notificacions)? Quin volum?
10. **CECAM específicament:** hi ha tasques de laboratori o d'informes que voldrien automatitzar?
11. Hi ha algun procés on es comet errors amb freqüència o que sigui difícil de controlar?

---

### Bloc 3 — Tecnologia Actual

12. Quins sistemes de gestió utilitzen ara? (ERP, CRM, web, app de col·legiats, etc.)
13. Disposen d'una intranet o àrea privada per als col·legiats?
14. Les dades estan en servidors propis (on-premise), en el núvol, o en un hosting extern?
15. Qui gestiona els sistemes IT? (intern o proveïdor extern?)
16. Quin és el nivell digital del personal? Estan còmodes amb eines digitals?
17. Hi ha integracions existents entre sistemes (ex: web ↔ gestió de col·legiats)?

---

### Bloc 4 — Privadesa i Compliment Legal

18. Quines categories de dades personals gestionen? (Dades dels col·legiats, expedients, dades bancàries, etc.)
19. Tenen un DPD (Delegat de Protecció de Dades) o assessorament RGPD?
20. **Tenen restriccions sobre enviar dades a serveis cloud externs?** (Condicionarà si podem usar IA en núvol com OpenAI/Anthropic o cal solució local)
21. Hi ha requeriments legals específics del col·legi professional que afectin la tecnologia?
22. Els col·legiats han de poder controlar les seves dades en el sistema nou?

---

### Bloc 5 — Objectius i Expectatives

23. Quin és l'objectiu principal que volen aconseguir amb la IA? (Estalvi de temps, millor atenció, nous serveis, reducció de costos…)
24. Hi ha alguna funcionalitat concreta que hagin vist en altres llocs i que vulguin?
25. En quina escala volen començar? Una àrea pilot o implementació global?
26. Com mesuraran si la implementació és un èxit? Quins indicadors?
27. Hi ha alguna cosa que **no** volen que la IA faci (línies vermelles)?

---

### Bloc 6 — Calendari i Pressupost

28. Hi ha alguna data límit o fita important? (Assemblees, renovació de sistemes, etc.)
29. Quin rang de pressupost anual es plantegen per a aquest projecte?
30. Prefereixen una implementació gradual (petit pilot → expansió) o un desplegament complet?
31. Qui pren les decisions finals sobre tecnologia? (Junta, gerent, comissió…)

---

### Bloc 7 — Formació i Canvi Organitzatiu

32. Com creu que reaccionarà el personal davant la incorporació de la IA?
33. Es necessitarà formació? Qui la faria?
34. Hi ha resistència interna previsible?
35. Volen que els col·legiats sàpiguen que usen IA o prefereixen que sigui transparent?

---

## Respostes del Client

> *Afegir aquí les respostes de CATGI a mesura que es recullin*

| # | Pregunta | Resposta |
|---|----------|----------|
| 1 | Empleats interns | |
| 2 | Col·legiats actius | |
| 3 | Departaments | |
| 4 | Usuaris finals IA | |
| 5 | Perfil IT intern | |
| ... | ... | |

---

## Properes Passes

- [ ] Reunió de descoberta amb CATGI (Blocs 1-4 prioritaris)
- [ ] Identificar 1-2 casos d'ús pilot
- [ ] Valorar arquitectura: cloud vs. on-premise (clau per privadesa)
- [ ] Elaborar proposta tècnica inicial
- [ ] Presentar proposta i validar amb el client

---

## Notes

- La restricció de privadesa/cloud és **la decisió clau** que condicionarà tota l'arquitectura.
- CECAM pot ser un bon pilot: procés ben definit, volum de documents mesurable.
- Considerar si el col·legi té convenis amb altres col·legis (CAATEEB, etc.) que puguin afectar l'abast.
