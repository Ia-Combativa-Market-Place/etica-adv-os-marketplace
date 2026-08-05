# etica-adv-os — regras internas

Plugin do **ético-disciplinar da OAB**. 48 skills em 9 camadas. **Dual**: atende quem se
defende no TED e quem representa. O `ted-master` identifica a **via** (consultiva, defesa,
representação) e o **lado** no próprio pedido.

## Invioláveis

1. **Nenhuma citação sem âncora em `context/`.** Artigo, súmula, provimento, prazo — grep
   o dispositivo, leia a faixa, cite pelo anexo. Nunca de memória.
2. **Procure em mais de uma grafia antes de concluir que algo não existe.** `Lei 14.612` e
   `Lei n. 14.612`; `5 anos` e `cinco anos`. Busca em grafia única já produziu dois gaps
   falsos neste plugin.
3. **Prazo sempre com o *dies a quo* e com a divergência** (Trava 1).
4. **Camada federal × seccional explícita.** O rito do TED/SP é de São Paulo.

## As 4 travas

| # | Trava |
|---|---|
| 1 | **Prazo:** Estatuto art. 69 (quinze dias, do 1º dia útil após a **juntada** do AR) × Regimento TED/SP arts. 41-42 (15 dias **úteis**, da **efetivação** independentemente da juntada) × art. 68 (subsidiário **penal**). Expor as duas, orientar pela **mais curta**. |
| 2 | **Art. 34 tem 30 incisos (I-XXX).** O XXX é assédio moral, assédio sexual ou discriminação, **inserido pela Lei 14.612/2023**, definido no §2º. |
| 3 | **Mapa literal:** censura I-XVI e XXIX (36) · suspensão XVII-XXV e XXX (37) · exclusão XXVI-XXVIII ou 3 suspensões com **2/3** (38). |
| 4 | **Recursos:** ao CF só de decisão **não unânime** (art. 75). Suspensão preventiva do TED **sem** efeito suspensivo (art. 77). |

## Publicidade — o Anexo Único é tabela

O Anexo Único do Prov. 205/2021 é **tabela de duas colunas**. Ler pela coluna.
**Chatbot é PERMITIDO** ("para facilitar a comunicação ou melhorar a prestação de
serviços"). O **vedado** é o **aplicativo** que responde consulta jurídica automaticamente
a **não cliente**. Nunca escrever que chatbot é proibido.

## Regras da família

- Pasta de skill = **só `SKILL.md`**.
- `SKILL.md` ≤ **11.000 B**, `wc -c` como último ato.
- `description` + `when_to_use` ≤ 1024 chars.
- Corpo **acentuado** (PT-BR correto).
- **Hook = `SessionStart` com `echo`. Nunca python.**
- `plugin.json` com 4 campos canônicos.
