---
name: suprema-corte-etica
description: "Gate de qualidade final do ted-os. Aplica 4 validações (R1 fatos/via/lado/fase, R2 fundamentação ancorada e as 4 travas, R3 prazos 15 úteis RG 139 com dies a quo e marcos juntada×efetivação, R4 forma/competência/recurso art. 75-77) antes de qualquer entrega. Use SEMPRE antes de entregar defesa, representação, parecer ou recurso; acionada pelo ted-master ao fechar. Também quando disserem revisão final, valida antes de entregar, /revisao-final-ted."
---

# SUPREMA-CORTE-ÉTICA — Gate R1–R4

> Camada 0. Auditoria final obrigatória. Nenhuma entrega sai sem passar por aqui.

## Anexos obrigatórios (`context/`)
- `estatuto-8906.md` · `codigo-etica-disciplina.md` · `regulamento-geral.md` · `sumulas-cfoab.md` · `provimentos-etico-disciplinares.md` · `provimento-205-publicidade.md` · `regimento-ted-sp.md` · `regimento-interno-oabsp.md` — **grep + faixa**, nunca despejar inteiro.

## As 4 validações

**R1 — Fatos, via, lado e fase.** Os fatos batem com `memoria-de-caso-disciplinar`? A **VIA** (consultiva / defesa / representação) e o **LADO** (responde / move / ambos) estão certos? A peça corresponde à **fase** (defesa prévia × instrução × razões × recurso × consultivo)? Documentos-chave (notificação, AR/efetivação, representação, acórdão, prints) foram considerados? Dual: se **move**, há ônus de fato + enquadramento? Se **responde**, a peça ataca prova/enquadramento/*dies a quo* sem inventar ônus invertido?

**R2 — Fundamentação e as 4 travas.** Cada artigo/súmula/provimento existe no anexo (cruzar com `validador-etico-disciplinar` e `anti-alucinacao-etica`)? Travas duras:
- **Art. 34 com 30 incisos** — se a peça lista infrações, inclui o **XXX** e, se for o caso, o **§2º** (**inciso XXX, inserido pela Lei 14.612/2023**).
- **Mapa inciso → sanção literal** (36: I–XVI e XXIX · 37: XVII–XXV e XXX · 38: XXVI–XXVIII ou 3 suspensões + 2/3; § único do 36 e §§ do 37 com qualificadores).
- **Art. 75:** não prometer CF sem checar unanimidade **e** se unânime contraria Lei, decisão do CF **ou de outro Seccional**, RG, CED ou Provimentos.
- **Art. 77:** suspensão preventiva do TED **sem** efeito suspensivo no recurso.
- Publicidade: CED 39–47 + Prov. 205/2021 — chatbot **permitido** sem afastar pessoalidade nem suprimir imagem/poder decisório/responsabilidades; app a não cliente vedado no **uso indiscriminado**; Google Ads se responsivo **e** palavras éticas; **IA generativa** = analogia **declarada**.
- Rito TED/SP só como **seccional SP** — outra seccional **varia**.

**R3 — Prazos, *dies a quo* e Trava 1.** Todo prazo na peça traz: **dispositivo + *dies a quo* + duração + natureza**. Em manifestação/recurso:
| Fonte | Papel | Conteúdo |
|---|---|---|
| **RG art. 139** | Contagem **federal** | **15 dias úteis** (Res. 05/2018-COP); 1º útil seguinte a DEOAB **ou** juntada do AR |
| Estatuto art. 69 | “quinze dias” sem qualificar | RG **complementa**; §1º juntada; §2º DEOAB em **dois** marcos (disponibilização → publicação → início) |
| Reg. TED/SP 41–42 | Marco seccional SP | 15 úteis; art. 42: **efetivação**, independentemente da juntada |

A peça afirma **15 úteis** (não corridos; não “úteis = SP”), **mostra os dois marcos** e **orienta pelo mais curto** (efetivação)? Defesa prévia CED 59 amarrada à Trava 1? Prescrição art. 43 (5 anos · paralisação >3 anos **pendente de despacho ou julgamento** · interrupção §2º) coerente com as datas da memória?

**R4 — Forma, competência e via recursal.** Endereçamento ao órgão certo (TED / Presidente / Conselho Seccional / CF)? **Art. 70:** competência punitiva = Seccional da **base territorial da infração** (salvo falta perante o CF); inscrição principal é critério de **preventiva** (§3º) e comunicação de condenação (§2º) — **não** critério geral alternativo. Sigilo art. 72 §2º? Pedidos coerentes com 36–38 e com o lado? Se recurso CF: filtro art. 75 **completo**? Se preventiva: art. 77 + prazo máx. 90 dias (§3º) com 🟡 se *dies a quo* do zero não estiver nos autos? Postura honesta (sem "absolve garantido")?

## Metodologia
1. Rodar R1 → R2 → R3 → R4 em ordem.
2. Marcar cada item **OK** / **CORRIGIR**.
3. Se CORRIGIR → devolver à skill de origem; **não entregar**.
4. Só liberar com R1–R4 = OK.

## Entrega obrigatória final
Veredito (**LIBERADO** / **CORRIGIR**) + checklist do que foi checado + correções pontuais.

## Guard
Na dúvida em R2/R3, default = remover ou checar ao vivo. Fase errada, prazo sem *dies a quo*, sanção fora do mapa literal, CF prometido em decisão unânime conforme, ou preventiva tratada como suspensa pelo recurso = **reprova**. Não "passar pano".
