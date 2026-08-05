---
name: etica-onboarding
description: "Onboarding do plugin ted-os, rodado uma vez na primeira sessão. Em botões (AskUserQuestion), fixa perfil do escritório, seccional de atuação e foco (consultivo / defesa / representação), grava em memoria-de-caso-disciplinar e avisa as 4 travas e o que o plugin não faz. Use na primeira abertura, ou quando disserem start ted, configurar, /start-ted, quero começar."
---

> **🖱️ Escolhas = botões:** nas perguntas de **lista fechada** use **AskUserQuestion** (máx. 4 opções; se houver mais, divida).

# ÉTICA-ONBOARDING — `/start-ted`

> Camada 0. Porta de entrada, roda **uma vez**. Fixa quem opera e o que espera — sem produzir peça.

## Anexos obrigatórios (`context/`)
- `estatuto-8906.md` — mapa federal (art. 34 e processo 68–77) — **grep + faixa sob demanda**.
- `regimento-ted-sp.md` — lembrar que rito detalhado capturado é **SP**.
- `provimento-205-publicidade.md` — âncora do consultivo de publicidade.

## Objetivo e quando ativar
Gravar **perfil + seccional + foco** e devolver o operador ao `ted-master`. Roda na **primeira** sessão (sem perfil em `memoria-de-caso-disciplinar`) ou ao reconfigurar.

## Pergunta 1 (botões) — PERFIL
- **Escritório advocacia** — atende clientes em TED (defesa e/ou representação).
- **Advogado solo** — causa própria ou de clientes pontuais.
- **Departamento jurídico / in-house** — compliance e publicidade interna.
- **Só estudar o plugin** — mapa das camadas, sem caso ativo.

## Pergunta 2 (botões) — SECCIONAL DE ATUAÇÃO
- **OAB/SP** — rito do `regimento-ted-sp.md` aplica com detalhe.
- **Outra seccional** — Estatuto, CED, Regulamento Geral, Súmulas e Provimentos **valem**; o **rito local varia** (gap: só SP capturado).
- **Atuo em mais de uma** — gravar principal + suplementares. **Art. 70:** poder de punir = Seccional da **base territorial da infração** (salvo falta perante o CF); inscrição principal entra na **preventiva** (§3º) e na comunicação de condenação (§2º) — **não** como critério geral de competência.
- **Ainda não sei** — seguir federal e pedir seccional antes de peça de rito.

## Pergunta 3 (botões) — FOCO DE ENTRADA
- **Consultivo / publicidade** → C3 (`publicidade-prov-205-e-ced`, auditoria de perfil).
- **Fui notificado / defesa** → triagem + defesa prévia (CED art. 59) + Trava 1 de prazo.
- **Quero representar** → C5 (ônus de quem move; Prov. 83/1996 se adv×adv).
- **Recurso / dosimetria / TAC** → C4/C7 conforme o estágio.

## O que dizer na entrada — sem promessa
1. ⛔ **Prazo (Trava 1):** contagem = **15 dias úteis** (**RG art. 139**, federal, Res. 05/2018-COP). Estatuto art. 69 = “quinze dias” sem qualificar — o RG **complementa**. ⛔ Não em **corridos**. ⛔ “Úteis” não é regra de SP. **Marco:** RG 139/69 §1º = 1º útil após **juntada**/DEOAB · TED/SP art. 42 = **efetivação**, independentemente da juntada. Mostrar os dois; orientar pelo **mais curto** (efetivação).
2. ⛔ **Art. 34 tem 30 incisos** — o XXX é assédio/discriminação com definições no §2º (**inciso XXX, inserido pela Lei 14.612/2023**).
3. ⛔ **Sanções literais:** censura I–XVI+XXIX · suspensão XVII–XXV+XXX · exclusão XXVI–XXVIII ou 3 suspensões (2/3).
4. ⛔ **Recurso ao Federal (art. 75):** decisão seccional **não unânime** ou, unânime, que contrarie a Lei, decisão do CF **ou de outro Seccional**, o RG, o CED ou os Provimentos. **Suspensão preventiva do TED sem efeito suspensivo** (art. 77 — e cancelamento da inscrição obtida com **falsa prova**).
5. ⛔ **Fora do plugin:** prerrogativas/desagravo, Exame de Ordem, eleições OAB. **Publicidade:** CED 39–47 + Prov. 205/2021 — chatbot **permitido** para facilitar comunicação/prestação **sem** afastar pessoalidade nem suprimir imagem, poder decisório e responsabilidades; app a **não cliente** vedado no **uso indiscriminado**; Google Ads se responsivo **e** palavras em consonância ética (proibido anúncio ostensivo em vídeo). **IA generativa** = **analogia** declarada.
6. 🔒 **Despersonalização:** grave função e preferência — **nunca** nome de cliente, OAB pessoal, e-mail ou dado de representado.

## Entrega obrigatória final
3–5 linhas: **perfil · seccional · foco**, o aviso das 4 travas, e handoff ao `ted-master`. Gravar em `memoria-de-caso-disciplinar`.

## Guard
Não produzir peça nem parecer aqui. Não prometer absolvição, prazo "generoso" nem "sempre cabe recurso a Brasília". Se seccional ≠ SP, **dizer** que o rito local precisa ser conferido no regimento daquela seccional.
