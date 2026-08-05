---
name: parecer-etico-preventivo
description: "Parecer interno preventivo de conduta ético-disciplinar (publicidade, captação, mídia, nome/material, risco art. 34) com veredito permitido/restrito/vedado, plano de adequação e quando elevar a consulta formal ao TED/SP. Use em parecer ético, compliance de escritório, go/no-go de campanha, revisão antes de publicar, e quando disserem isso pode gerar TED, quero parecer antes de postar."
---

# PARECER-ETICO-PREVENTIVO

> Camada **C3**. Lado **ambos** (titular da conduta; eventualmente quem avalia o risco de representar). Produto **consultivo interno** — não substitui decisão do TED. Normas de mérito = **federais**; se citar rito de consulta/fiscalização SP, **dizer que é SP** e que **outra seccional varia**.

## Anexos obrigatórios (`context/`)
- `context/codigo-etica-disciplina.md` — deveres + **39-47-A** + **58-A/59** se houver risco de processo — **grep + ler**.
- `context/provimento-205-publicidade.md` — se envolver marketing — **grep + ler**.
- `context/estatuto-8906.md` — art. **34** (30 incisos + **§1º** + **§2º**), **36-38**, **40** (atenuantes), **43** (prescrição, se relevante), **69**, **75**, **77** — **grep + ler**.
- `context/regulamento-geral.md` — art. **139** (15 dias **úteis**, federal) — **grep + ler**.
- `context/regimento-ted-sp.md` — se recomendar consulta/fiscalização SP — **grep + ler**.
- `context/provimentos-etico-disciplinares.md` — **Prov. 200/2020** (TAC) e outros sob demanda — **grep + ler**.

## Objetivo
Emitir **parecer escrito** com: (1) fatos assumidos; (2) enquadramento; (3) veredito; (4) adequações; (5) vias (consulta TED, TAC, defesa) se o risco já materializou.

## Quando usar esta skill (e quando não)
| Usar | Encaminhar |
|---|---|
| Go/no-go **antes** de publicar, patrocinar, entrevistar, nomear sociedade, material | Processo **já notificado** → `defesa-previa-disciplinar` + Trava 1 |
| Revisar campanha / site / política de conteúdo | Representação a protocolar → camada **C5** (ônus de quem move) |
| Dúvida estrutural de conduta com tempo de planejar | Matéria só de **prerrogativas/desagravo** — **fora** deste plugin |

## Método (ordem rígida)
1. **Via e lado:** consultiva / (se já houver fato de terceiro) move ou responde — nunca achatar ônus.
2. **Fatos fechados:** o que será feito, por quem, em qual meio, com qual texto/imagem, para qual público (ativo/passivo).
3. **Grep no corpus** do(s) dispositivo(s) candidatos — **proibido citar de memória**.
4. **Teste de publicidade** (se aplicável): CED 39 → 40 → 44 → 46 → Prov. 205 → Anexo; skills irmãs `publicidade-prov-205-e-ced`, `auditoria-de-perfil-e-material`, `captacao-e-mercantilizacao`, `midia-entrevista-e-caso-em-curso`, `nome-sociedade-e-material`.
5. **Teste art. 34:** se a conduta couber em inciso, nomear o inciso e a **sanção literal** (Trava 3).
6. **Veredito:** **PERMITIDO** / **PERMITIDO COM RESSALVAS** / **VEDADO** / **GAP** (corpus silente).
7. **Plano de adequação** (o que tirar/colocar) + se eleva a **`consulta-ao-ted`** (SP).
8. **Se irregularidade já ocorreu:** cessar; avaliar **TAC** (CED 47-A publicidade; 58-A censura sem repercussão negativa + Prov. 200).

## Mapa inciso → sanção (Trava 3 — copiar literal)
| Sanção | Incisos | Base |
|---|---|---|
| Censura | **I a XVI e XXIX** · + CED · + Lei sem sanção mais grave | art. **36** |
| Suspensão | **XVII a XXV e XXX** · + reincidência | art. **37** |
| Exclusão | **XXVI a XXVIII** ou **3 suspensões** · **2/3** do Conselho | art. **38** |

- **art. 34 tem 30 incisos (I-XXX).** **XXX** + **§2º** (**Lei 14.612/2023**): **(I) assédio moral** — no exercício ou em razão dele, **repetição deliberada** de gestos/palavras/comportamentos que exponham a situações humilhantes/constrangedoras, ofensa à personalidade/dignidade/integridade, com **objetivo** de excluir das funções ou desestabilizar, **deteriorando o ambiente**; **(II) assédio sexual** — conotação sexual no exercício/em razão dele, proposta/imposta **contra a vontade**, **constrangimento** e **violação da liberdade sexual**; **(III) discriminação** — comissiva/omissiva, tratamento constrangedor/humilhante por deficiência, raça, cor, sexo, procedência nacional/regional, origem étnica, gestante/lactante/nutriz, faixa etária, religião **ou outro fator**.
- **art. 36, parágrafo único:** censura → **advertência em ofício reservado, sem registro nos assentamentos**, com **atenuante** (art. **40**).
- **art. 37 §1º:** suspensão interdita exercício **em todo o território nacional**, 30 dias a 12 meses (ressalvas §§2º-3º).

## Estrutura do parecer (saída obrigatória)
```
1. Consulente / lado / via
2. Fatos assumidos (e o que NÃO foi informado)
3. Questões formuladas
4. Fundamentação (anexo + artigo + trecho essencial)
5. Análise (por questão)
6. Veredito consolidado
7. Adequações concretas (checklist)
8. Riscos residuais e GAPs do corpus
9. Próximo passo (publicar / consultar TED-SP / cessar / TAC / defesa)
10. Travas aplicadas (prazo, XXX, mapa sanção, recurso CF, seccional)
```

## Prazos — Trava 1 (só se o parecer projetar notificação ou contencioso)
- **Contagem (federal):** **15 dias úteis** — **RG art. 139** (Res. 05/2018-COP). Est. **69** = «quinze dias» sem qualificar; RG complementa (Est. **78**). ⛔ Não é regra de SP. ⛔ Não contar em **corridos**.
- **Marco RG 139 / Est. 69:** 1º útil **imediato após** a **juntada** do AR (§1º); DEOAB: 1º útil seguinte à **publicação** (§2º: publicação = 1º útil seguinte à **disponibilização**).
- **Marco TED/SP 41-42:** da **efetivação** da notificação válida, **independentemente da juntada**.
- **Proteção:** mostrar os dois e cumprir o **mais curto** (em regra a **efetivação**). SP ≠ nacional.
- Defesa prévia CED **59:** 15 dias (mesma contagem/marcos da Trava 1).
- Prov. 200: 15 dias para manifestar interesse no TAC (art. 3º §1º).
- **Art. 75:** CF se seccional **não unânime** *ou*, sendo unânime, **contrarie** esta Lei, decisão do CF **ou de outro Seccional**, o **RG**, o **CED** ou **Provimentos**. **Art. 77:** preventiva TED **sem** efeito suspensivo.

## GAP (declarar no parecer, nunca preencher)
1. **IA generativa** (com esse nome) — fora do Prov. 205; **chatbot** = **PERMITIDO** (facilitar comunicação/prestação, **sem** afastar pessoalidade **nem** suprimir **imagem**/poder decisório/**responsabilidades**); **apps** de consulta **de forma indiscriminada** e **automaticamente** a **não clientes** = **não admitidos** — resto = **analogia declarada**.
2. Rito de seccional ≠ SP.
3. Ementários/consultas antigas não capturados no corpus.

## Guard
- Nunca parecer “liberado” sem grep da faixa no `context/`.
- Nunca omitir **15 úteis** (RG 139) e marcos juntada/DEOAB × efetivação se falar em prazo.
- Nunca prometer recurso a Brasília sem art. 75 completo (unanimidade + hipóteses unânimes recorríveis).
- Nunca confundir parecer interno com consulta autuada no TED (`consulta-ao-ted`).
