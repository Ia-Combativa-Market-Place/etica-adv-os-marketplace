---
name: estatuto-8906-base
description: "Fundação da Lei 8.906/94 no corpus: mapa estrutural (prerrogativas fora do núcleo), infrações e sanções (arts. 34-43), processo disciplinar (68-74), recursos (75-77) e as 4 travas. Não redige peça: entrega o endereço normativo federal. Use antes de qualquer skill de rito, defesa, representação ou recurso; ou quando pedirem Estatuto, EAOAB, art. 34, censura, suspensão, exclusão, recurso ao CF, suspensão preventiva."
---

# ESTATUTO-8906-BASE — Fundação Lei 8.906/94

> Camada C2 · **Lado: ambos**. Fundação federal. Não redige peça: devolve o dispositivo **pela faixa lida** em `context/estatuto-8906.md` para C3–C8 usarem.

## Anexos obrigatórios (context/)
- `context/estatuto-8906.md` — Lei 8.906/94 integral (coletânea CFOAB 2025) — **grep o artigo e leia a faixa**, nunca de memória.
- Cruzamentos leves: `codigo-etica-disciplina.md` (art. 33 do Estatuto manda cumprir o CED); `regulamento-geral.md` (notificações/recursos 137-D a 144-A); `regimento-ted-sp.md` **só** quando o rito for seccional SP (avisar que outra seccional varia).

## Objetivo
Mapear o Estatuto da Advocacia e da OAB como **um corpo federal** e carregar as **4 travas** do domínio. Toda citação sai com artigo + faixa do anexo.

## Mapa estrutural (o que esta skill carrega)

| Bloco | Arts. (grep no anexo) | Uso no plugin |
|---|---|---|
| Atividade / inscrição | 1–14 (faixa) | contexto; não é o núcleo disciplinar |
| Prerrogativas | 7 e ss. | **fora do núcleo** deste plugin (desagravo = outro produto) |
| Sociedade / honorários | 15–26 | honorários/prestação de contas (cross C8) |
| Ética e disciplina (núcleo) | **31–43** | mapa de infrações + sanções + prescrição + reabilitação |
| Processo disciplinar | **68–74** | rito federal; subsidiário penal (68) |
| Recursos | **75–77** | filtro de unanimidade (75); efeito suspensivo e exceções (77) |

## Núcleo disciplinar — âncoras que decidem

### Infrações e sanções (Cap. IX)
- ✅ **Art. 34** — 30 incisos (I a **XXX**) + §1º (conduta incompatível) + §2º (definições de assédio moral, assédio sexual e discriminação). **Inciso XXX e §2º inseridos pela Lei 14.612/2023** (nota do corpus). Detalhe literal → skill `mapa-infracoes-art-34`.
- ✅ **Art. 35** — censura, suspensão, exclusão, multa; parágrafo único: sanções nos assentamentos após trânsito; censura sem publicidade.
- ✅ **Art. 36** — censura: I (**I a XVI e XXIX**); II (violação do CED); III (violação da Lei **sem sanção mais grave**). § único: conversão em **advertência em ofício reservado, sem registro nos assentamentos**, com atenuante.
- ✅ **Art. 37** — suspensão: **XVII a XXV e XXX** + reincidência. §1º: interdição **nacional**, 30 dias a 12 meses. §2º: nos **XXI e XXIII**, até **satisfação integral da dívida, inclusive com correção monetária**. §3º: no **XXIV**, até novas provas de habilitação.
- ✅ **Art. 38** — exclusão: **XXVI a XXVIII** ou **3 suspensões**; § único: **2/3** dos membros do Conselho Seccional.
- ✅ **Arts. 39–40** — multa cumulativa; atenuantes (40).
- ✅ **Art. 41** — reabilitação **um ano** após cumprimento (+ reabilitação criminal se a sanção veio de crime).
- ✅ **Art. 43** — prescrição **5 anos** da constatação oficial; §1º paralisação **> 3 anos pendente de despacho ou julgamento**; §2º interrupção (I instauração/notificação válida; **II decisão condenatória recorrível**). Detalhe → `prescricao-disciplinar` + Súmula 01/2011/COP.

### Processo (Cap. II do Tít. III)
- ✅ **Art. 68** — subsidiário: **processual penal comum** no disciplinar; administrativo + processual civil nos demais, **nessa ordem**.
- ✅ **Art. 69** — prazos de **quinze dias** (caput **não** diz “úteis” — o **RG art. 139** complementa: **úteis**); §1º *dies a quo* = 1º dia útil imediato à **juntada** do AR; §2º DEOAB = prazo inicia no 1º dia útil **seguinte à publicação**, e a publicação é o 1º útil **seguinte à disponibilização** (dois marcos — **não** colapsar num só dia).
- ✅ **Art. 70** — poder de punir: **exclusivo do Conselho Seccional** da **base territorial da infração** (salvo falta perante o CF). §1º TED julga. §2º comunicação de condenação à inscrição principal. §3º **suspensão preventiva** pelo TED da inscrição principal (repercussão prejudicial; ouvido em sessão especial; **máx. 90 dias** para concluir o disciplinar — corpus **não** fixa *dies a quo* do zero do prazo; declarar 🟡 se o marco de início não estiver nos autos).
- ✅ **Art. 71** — jurisdição disciplinar **não exclui** a comum; crime/contravenção → comunica autoridade. Base do P4.
- ✅ **Art. 72** — ofício ou representação; §2º **sigilo** até o término.
- ✅ **Art. 73** — relator; defesa prévia; razões finais; defesa oral; indeferimento liminar (§2º); defensor dativo (§4º); revisão (§5º).
- ✅ **Art. 74** — medidas para devolução de documentos após suspensão/exclusão.

### Recursos (Cap. III)
- ✅ **Art. 75** — recurso ao **Conselho Federal** de decisões definitivas do Seccional **quando não unânimes** ou, **sendo unânimes**, contrariem a Lei, decisão do CF **ou de outro Conselho Seccional**, o RG, o CED ou os Provimentos. **Trava 4:** proibido prometer Brasília sem checar unanimidade e o parâmetro contrariado.
- ✅ **Art. 76** — recurso ao Seccional de decisões do Presidente, TED, diretoria de Subseção ou Caixa.
- ✅ **Art. 77** — recursos com **efeito suspensivo**, **exceto** eleições, **suspensão preventiva do TED** e cancelamento por falsa prova. A preventiva **produz efeito na hora**; recorrer não segura.

## As 4 travas (sempre-on nesta fundação)
1. **Prazo (Trava 1):** contagem = **15 dias úteis** (**RG art. 139**, federal — o art. 69 diz “quinze dias” sem qualificar e o RG **complementa**). ⛔ Não corridos (68 não transforma). ⛔ Úteis ≠ regra paulista. **Marco:** 69 §1º/RG 139 = **juntada**/DEOAB · TED/SP 42 = **efetivação** (independente da juntada). Mostrar os dois; orientar pelo **mais curto**. Detalhe → `prazos-e-contagem-disciplinar`.
2. **Art. 34 tem 30 incisos** (I–XXX); XXX + §2º pela **Lei 14.612/2023**.
3. **Mapa inciso→sanção literal** (36/37/38) — sem arredondar.
4. **Recurso ao CF com filtro** (75 completo); preventiva **sem** efeito suspensivo (77).

## Camada federal × seccional
Estatuto = **federal**, vale no país. Regimento do TED e RI da Seccional = **locais**. Rito capturado em detalhe = **OAB/SP** (`regimento-ted-sp.md`). **Outra seccional varia** — nunca apresentar rito paulista como regra nacional.

## Metodologia
1. Classificar o pedido: infração · sanção · rito · recurso · prescrição · reabilitação.
2. Grep + ler faixa inteira (caput, incisos, parágrafos) em `estatuto-8906.md`.
3. Devolver: dispositivo · efeito · *dies a quo* se prazo · skill de destino · trava aplicável.
4. Fechar por `validador-etico-disciplinar` e `suprema-corte-etica`.

## O que esta skill RECUSA
- Omitir a **Lei 14.612/2023** ao tratar do art. 34, XXX/§2º, ou inventar outra lei.
- Prometer recurso ao CF sem filtro completo do art. 75.
- Dizer “15 dias” sem *dies a quo*, sem RG 139 (úteis federal) ou sem a divergência de **marco** (juntada/DEOAB × efetivação TED/SP 42).
- Tratar rito de SP como se fosse o Estatuto.
- Redigir peça de defesa/representação (isso é C4/C5).

## Cross-link
`mapa-infracoes-art-34` · `prazos-e-contagem-disciplinar` · `codigo-etica-base` · `regulamento-e-sumulas-base` · rito C6 · recursos C7 · defesa C4 · representação C5.
