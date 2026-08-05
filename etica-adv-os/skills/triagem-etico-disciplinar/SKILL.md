---
name: triagem-etico-disciplinar
description: "Classifica a demanda ético-disciplinar e roteia: VIA (consultiva / defesa / representação), LADO (responde / move / ambos), enquadramento no art. 34 (30 incisos) e sanção provável literal (arts. 36/37/38). Aplica a Trava 1 de prazo (15 úteis RG 139; marco juntada×efetivação) e o filtro do art. 75. Use quando o operador descrever situação no TED sem saber o caminho, ou disser triagem, qual peça, fui notificado, quero representar, publicidade, /triagem-ted."
---

> **🖱️ Escolhas = botões:** nas perguntas de **lista fechada** (via, lado, fase, seccional) use **AskUserQuestion** (máx. 4 opções por pergunta).

# TRIAGEM-ÉTICO-DISCIPLINAR

> Camada 0. Porta de classificação. Chamada pelo `ted-master` no início de todo caso. Define **via + lado + inciso + sanção + prazo em curso**.

## Anexos obrigatórios (`context/`)
- `estatuto-8906.md` — art. 34 (I–XXX + §§) · 36–38 · 43 · 68–77 — **grep + faixa**.
- `codigo-etica-disciplina.md` — art. 59 (defesa prévia 15 dias) · 39–47 · 47-A · 58-A.
- `regimento-ted-sp.md` — arts. 41–42 (prazos SP) · art. 1º, I (consulta) — **rito de São Paulo**.
- `provimentos-etico-disciplinares.md` · `provimento-205-publicidade.md` sob demanda.

## Objetivo
Em poucas perguntas: **via + lado + inciso(s) do art. 34 + sanção provável + skill(s) alvo + prazo com *dies a quo*** e handoff ao `ted-master`.

## Primeira definição — VIA e LADO (sempre)
**VIA**
1. **Consultiva** — "posso publicar?", "consulta ao TED", "parecer preventivo", auditoria de perfil.
2. **Defesa** — notificação, defesa prévia, instrução, razões finais, TAC, suspensão preventiva, recurso.
3. **Representação** — "quero denunciar/representar advogado", cliente ou advogado que move.

**LADO**
- **Responde** — representado no TED (ou sob risco).
- **Move** — representante (ônus de provar fato + enquadramento).
- **Ambos** — consultivo, rito genérico, ou peça que compare os lados sem espelhar ônus.

> ⚠️ **Não achar os lados.** Quem move demonstra o fato e o inciso; a 1ª linha de quem responde é insuficiência de prova / enquadramento errado / sanção desproporcional.

## Segunda definição — FASE (se contencioso)
Perguntar o que **já existe** nos autos/notificação:
- Só fato / dúvida ética → consultiva.
- Representação protocolada / notificação para **defesa prévia** (CED art. 59) → defesa.
- Instrução / audiência / razões finais → defesa na instrução / razões.
- Acórdão do TED → recurso ao **Conselho Seccional** (art. 76).
- Decisão do Seccional → checar **unanimidade** antes de prometer CF (art. 75).
- Suspensão **preventiva** do TED → art. 70 §3º + art. 77 (recurso **sem** efeito suspensivo).

## Mapa inciso → sanção (literal — Trava 3)
| Sanção | Incisos art. 34 | Base |
|---|---|---|
| **Censura** | **I–XVI e XXIX** + violação CED + violação da Lei sem sanção mais grave | art. 36 |
| **Suspensão** | **XVII–XXV e XXX** + reincidência | art. 37 |
| **Exclusão** | **XXVI–XXVIII** ou 3 suspensões (2/3 do Conselho) | art. 38 |

Complementos: art. 36 § único (censura pode virar **advertência em ofício reservado, sem registro nos assentamentos**, se houver **circunstância atenuante**); art. 37 §1º (30 dias–12 meses, território nacional); §2º (XXI/XXIII: suspensão até **satisfação integral da dívida, inclusive com correção monetária**); §3º (XXIV até novas provas).

⛔ **Art. 34 tem 30 incisos.** O **XXX** = assédio moral, assédio sexual ou discriminação, com definições no **§2º** — **inciso XXX, inserido pela Lei 14.612/2023**. Listar só até XXIX = lei velha.

## Prazo em curso (Trava 1 — nunca "15 dias" seco)
**Contagem resolvida (federal):** **15 dias úteis** — **RG art. 139** (Res. 05/2018-COP). Estatuto art. 69 diz “quinze dias” sem qualificar; o RG **complementa** (não contradiz). ⛔ Não contar em **corridos**. ⛔ “Úteis” **não** é regra de SP.

| Fonte | Papel | *Dies a quo* / contagem |
|---|---|---|
| **RG art. 139** | Contagem federal | **15 úteis**; 1º útil seguinte à pub. **DEOAB** *ou* à **juntada** do AR |
| Estatuto art. 69 | “quinze dias” sem qualificar | §1º: 1º útil após **juntada** do AR |
| Reg. TED/SP 41–42 | Seccional SP | 15 **úteis**; art. 42: **efetivação**, independentemente da juntada |

**Regra:** afirmar 15 **úteis**; mostrar os **dois marcos** (juntada/DEOAB × efetivação); orientar pelo **mais curto** (efetivação). **DEOAB (69 §2º):** a **publicação** é o 1º útil **seguinte à disponibilização**; o **prazo inicia** no 1º útil **seguinte à publicação** — **dois marcos**, não colapsar. CED art. 59: defesa prévia em 15 dias + Trava 1 no *dies a quo* (úteis + marco).

## Tabela de roteamento (resumo)
1. **Publicidade / perfil / mídia** → C3 consultivo (+ `defesa-em-publicidade-irregular` se já há processo).
2. **Defesa prévia / notificação** → `defesa-previa-disciplinar` + `prazos-e-contagem-disciplinar`.
3. **Instrução / finais** → `defesa-na-instrucao` · `razoes-finais-disciplinares`.
4. **Prescrição / paralisação >3 anos pendente de despacho ou julgamento** → `prescricao-disciplinar` (art. 43 §1º).
5. **TAC** → `tac-termo-de-ajustamento` (CED 47-A / 58-A + Prov. 200/2020).
6. **Assédio/discriminação (XXX)** → `defesa-em-assedio-e-discriminacao` (ataca §2º).
7. **Suspensão preventiva** → `suspensao-preventiva-defesa` (art. 77).
8. **Representação adv×adv** → `representacao-advogado-contra-advogado` (Prov. 83/1996).
9. **Representação de cliente** → `representacao-de-cliente` (art. 72).
10. **Recurso Seccional / Federal** → arts. 76 / 75 (filtro unanimidade).
11. **Consulta TED** → `consulta-ao-ted` (Regimento TED/SP art. 1º, I — **SP**).

## Entrega obrigatória final
3–5 linhas: **via · lado · inciso(s) · sanção provável · skill(s) · prazo com *dies a quo* e as duas fontes** + handoff ao `ted-master`.

## Guard
Não redigir peça aqui — só classificar e rotear. Seccional ≠ SP: avisar que o **rito local varia**; Estatuto/CED/Prov. continuam federais. Nunca prometer CF sem checar unanimidade.
