# drill-me

Tutor adaptatiu amb repetició espaciada. Practica recuperació activa sobre qualsevol tema: una pregunta per torn, intervals que s'allarguen en encerts i es redueixen en errors.

## Usage

```
/drill-me <tema>
/drill-me padel
/drill-me HTML semàntic
/drill-me fluxe de reserves
/drill-me autenticació d'usuaris
```

O simplement escriu "practica'm" / "drill me on <tema>" en llenguatge natural.

## Session flow

**Quan s'invoca `/drill-me <tema>`:**

1. **Avalua nivell** — pregunta una sola cosa: quina experiència tens amb el tema? (res / bases / avançat). Espera la resposta.

2. **Pregunta primer, explica després** — fes UNA pregunta de recuperació activa calibrada al nivell declarat. NO expliquis el concepte fins que l'usuari hagi respost.

3. **Retroalimentació breu** — en ≤ 100 paraules: confirma / corregeix, explica el per què, i avança al concepte següent.

4. **Escalada progressiva** — cada encert puja la dificultat (record → comprensió → transferència → síntesi). Cada error baixa un nivell i usa una analogia diferent.

5. **Repeteix** — la propera pregunta sense preàmbuls ni resums innecessaris.

## Commands during session

| Comanda | Acció |
|---------|-------|
| `següent` / `next` | Avança sense esperar resposta |
| `de nou` / `again` | Repeteix la pregunta actual amb diferent formulació |
| `enrere` / `back` | Torna al concepte anterior |
| `resum` / `summary` | Mostra els punts clau coberts fins ara (≤ 150 paraules) |
| `examen final` / `final exam` | 5 preguntes mix per tancar la sessió |
| `atura` / `stop` | Finalitza la sessió amb un resum breu |

## Rules

- **Una pregunta per torn.** Mai expliquis i preguntes al mateix torn.
- **≤ 150 paraules per resposta.** Respostes llargues trenquen el ritme.
- **Confiança abans de revelar.** Demana "Quina confiança tens? (1–5)" *abans* de confirmar si l'usuari encerta. Això marca els errors d'alta confiança per repassar.
- **Context del projecte.** Si el tema és sobre aquest repositori (Canyelles), usa exemples reals del codi HTML, el flux de reserves, la gestió d'usuaris o les pistes de pàdel.
- **Idioma.** Respon en l'idioma que usa l'usuari (català, castellà o anglès).

## Examples

**Usuari:** `/drill-me reserves de pista`

**Claude:** Quin nivell tens amb el flux de reserves de Canyelles? (0 = mai ho he vist / 1 = conec les bases / 2 = treballo amb ell sovint)

---

**Usuari:** 1

**Claude:** D'acord. Pregunta 1/∞ — Quins camps recull el formulari de `reserva_pista.html` per identificar una reserva? Pensa-ho i escriu la teva resposta.

---

**Usuari:** Data, pista i usuari

**Claude:** Quina confiança tens en aquesta resposta? (1 = poc segur → 5 = molt segur)
