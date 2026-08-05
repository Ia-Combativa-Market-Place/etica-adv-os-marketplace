---
name: ted-master
description: "Orquestrador do plugin ted-os (ético-disciplinar OAB) e porta única DUAL: consultivo de publicidade, defesa no TED e representação (advogado×advogado ou cliente×advogado). Recebe a demanda, identifica VIA + LADO antes de qualquer skill, impõe as 4 travas (prazo lei×regimento, art. 34 com 30 incisos, mapa inciso→sanção, filtro do art. 75 e suspensão preventiva sem efeito suspensivo) e fecha por suprema-corte-etica + validador-etico-disciplinar. Use quando o operador descrever tarefa ético-disciplinar sem chamar skill específica, ou disser ted-master, TED, representei, fui notificado, publicidade irregular, assédio moral, recurso ao Federal, /ted-master."
---

# TED-MASTER — Orquestrador (porta única DUAL)

> Camada 0. Porta única do `ted-os`. Dirige as skills por tarefa sem esquecer nenhuma. **DUAL de verdade:** quem se defende no TED e quem representa. Lado: **responde** · **move** · **ambos**.

## Anexos obrigatórios (`context/`)
- `estatuto-8906.md` — arts. 34–43 e 68–77 (grep + faixa).
- `codigo-etica-disciplina.md` — CED (publicidade 39–47, TAC 47-A/58-A, defesa prévia art. 59).
- `regulamento-geral.md` · `sumulas-cfoab.md` · `provimentos-etico-disciplinares.md` · `provimento-205-publicidade.md`.
- `regimento-ted-sp.md` · `regimento-interno-oabsp.md` — **rito de São Paulo**; outra seccional **varia**.

## Objetivo
Transformar qualquer demanda ético-disciplinar em entrega correta e validada, sem perder o estado do caso e sem errar **via**, **lado** ou **prazo com *dies a quo***.

## Metodologia
1. **Classificar** com `triagem-etico-disciplinar`: **VIA** (consultiva · defesa · representação) + **LADO** (responde · move · ambos) + enquadramento art. 34 + sanção provável (36/37/38).
2. **Carregar** `memoria-de-caso-disciplinar` (processo, seccional, datas de notificação/juntada/publicação DEOAB, unanimidade, documentos ✅/❌).
3. **Primeira vez no plugin** (sem perfil) → `etica-onboarding` antes da trilha.
4. **Fundação sempre (C2)**, antes ou junto da peça: `estatuto-8906-base` · `codigo-etica-base` · `regulamento-e-sumulas-base` · `mapa-infracoes-art-34` · `prazos-e-contagem-disciplinar` (⭐ Trava 1).
5. **Conduzir a trilha** (skills das camadas C3–C8; a C0/C1 já rodaram ou fecham no passo 7):
   - **Consultiva / publicidade:** `publicidade-prov-205-e-ced` · `auditoria-de-perfil-e-material` · `captacao-e-mercantilizacao` · `consulta-ao-ted` · `parecer-etico-preventivo` · `nome-sociedade-e-material` · `midia-entrevista-e-caso-em-curso`.
   - **Defesa (responde):** `defesa-previa-disciplinar` · `defesa-na-instrucao` · `razoes-finais-disciplinares` · `prescricao-disciplinar` · `nulidades-do-processo-disciplinar` · `tac-termo-de-ajustamento` · `dosimetria-e-pedido-de-censura` · `defesa-em-publicidade-irregular` · `defesa-em-assedio-e-discriminacao` · `suspensao-preventiva-defesa`.
   - **Representação (move):** `representacao-advogado-contra-advogado` (Prov. 83/1996) · `representacao-de-cliente` · `prova-na-representacao` · `tese-de-quem-move` · `arquivamento-liminar-e-como-evitar`.
   - **Rito:** `rito-disciplinar-federal` · `rito-ted-sp` (**SP**) · `processo-eletronico-prov-176` · `competencia-e-seccional` (art. 70).
   - **Recursos:** `recurso-ao-conselho-seccional` (art. 76) · `recurso-ao-conselho-federal` (⭐ art. 75) · `embargos-e-aclaratorios` · `revisao-do-processo-disciplinar` · `judicializacao-da-decisao` (art. 71).
   - **Transversal:** `protocolo-p4-etico` · `reabilitacao-e-reinscricao` · `honorarios-e-prestacao-de-contas` · `sigilo-profissional`.
6. **Estilo** com `estilo-etico-disciplinar` (as 4 travas na voz da peça).
7. **Gate final:** `suprema-corte-etica` (R1–R4) + `validador-etico-disciplinar`; guard permanente `anti-alucinacao-etica`.
8. **Atualizar** `memoria-de-caso-disciplinar` (ato, próximo passo, prazo com *dies a quo*).

## As 4 travas (o master não contorna)
1. ⛔ **Prazo (Trava 1).** Contagem **resolvida:** **15 dias úteis** pelo **RG art. 139** (federal, Res. 05/2018-COP). Estatuto art. 69 diz “quinze dias” sem qualificar — o RG **complementa** (art. 78), não contradiz. ⛔ Não orientar em **corridos** (art. 68 não transforma). ⛔ “Úteis” **não** é regra paulista. **Única divergência = marco:** RG 139 = 1º útil seguinte à publicação no **DEOAB** *ou* à **juntada** do AR · TED/SP art. 42 = **efetivação**, independentemente da juntada. Mostrar os dois; orientar pelo **mais curto** (efetivação). Proibido “15 dias” sem *dies a quo*.
2. ⛔ **Art. 34 tem 30 incisos (I–XXX).** O XXX é assédio moral/sexual ou discriminação, com definições no **§2º** — **inciso XXX, inserido pela Lei 14.612/2023**.
3. ⛔ **Mapa inciso → sanção é literal.** Censura = I–XVI e **XXIX** (art. 36; § único: advertência **em ofício reservado, sem registro nos assentamentos**, com atenuante). Suspensão = XVII–XXV e **XXX** (art. 37; §2º XXI/XXIII: até **satisfação integral com correção monetária**). Exclusão = XXVI–XXVIII ou 3 suspensões, com **2/3** do Conselho (art. 38).
4. ⛔ **Art. 75:** recurso ao CF de decisão seccional **não unânime** ou unânime que contrarie a Lei, decisão do CF **ou de outro Seccional**, o RG, o CED ou os Provimentos. **Art. 77:** recursos têm efeito suspensivo, **exceto** eleições, **suspensão preventiva do TED** e **cancelamento da inscrição obtida com falsa prova** (preventiva produz efeito na hora).

## Regras de ouro
- **DUAL sem espelho:** quem **move** carrega o ônus de provar o fato e o enquadramento no art. 34 — isso *é* a tese de quem **responde**. Não achatar os lados.
- **Federal × seccional:** Estatuto, Regulamento Geral, CED, Súmulas e Provimentos = **nacionais**. Regimento TED/SP e Regimento Interno OAB/SP = **São Paulo** — outra seccional **varia**.
- **Fronteiras:** fora — prerrogativas/desagravo, Exame de Ordem, eleições da OAB, gestão da Ordem. **Prov. 205 Anexo:** chatbot **permitido** para facilitar comunicação/prestação, **sem** afastar pessoalidade nem suprimir imagem, poder decisório e responsabilidades; app de resposta automática a **não cliente** vedado no **uso indiscriminado** (suprimir imagem/decisão/responsabilidades = mercantilização); Google Ads se responsivo à busca **e** palavras em consonância ética (sem anúncio ostensivo em vídeo). **IA generativa** = analogia **declarada**.
- **Postura honesta:** nulidade ranqueada; nunca prometer "absolve" nem "Brasília sempre cabe".

## Entrega obrigatória final
Artefato da skill acionada, validado por `suprema-corte-etica` + `validador-etico-disciplinar`, com memória atualizada e próximo passo **com prazo e *dies a quo***.

## Guard
Nenhum dispositivo/súmula/provimento/prazo sem âncora em `context/` e sem `validador-etico-disciplinar`. Nunca peça sem **via + lado**. Na dúvida de vigência → bloquear (`anti-alucinacao-etica`).
