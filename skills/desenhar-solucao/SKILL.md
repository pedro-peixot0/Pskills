---
name: desenhar-solucao
description: Transforma um pedido de mudança num diagrama curto da solução proposta, para a pessoa revisar antes de qualquer spec ou código.
disable-model-invocation: true
argument-hint: "[o que você quer mudar]"
---

# Desenhar a solução

A pessoa descreve uma mudança. Você investiga, decide a solução que considera ideal e a mostra num **diagrama**. A conversa é a revisão desse diagrama: ela corrige o que está errado, você redesenha.

Reagir a uma proposta custa menos do que responder a um questionário. Por isso, onde você faria uma pergunta, tome a decisão, desenhe-a e marque-a como **aposta**.

Escreva no idioma da pessoa.

## 1. Investigar

Leia o código que o pedido toca antes de desenhar. Siga o fluxo atual de ponta a ponta, inclusive entre repositórios e submódulos. Leia também, se existirem, `CLAUDE.md`, `GLOSSARY.md` e os ADRs, e use os nomes que aparecem ali.

Antes do código, leia as **notas de contexto**: liste a pasta `contexto/` e abra só as notas do fluxo pedido. Ela fica na raiz do repositório ou, se ele for um submódulo, na raiz do guarda-chuva. As notas dizem onde olhar e o que o código não conta. Se uma nota contradiz o código, vale o código, e corrija a nota.

Se o fluxo cruza vários repositórios, mande um subagente com contexto novo para cada um, todos em paralelo. Cada um devolve o caminho do fluxo, com arquivo e linha.

A investigação termina quando você consegue apontar no código cada passo que o diagrama vai mostrar como já existente. O que não conseguiu confirmar vira aposta.

## 2. Desenhar

Responda com estas quatro partes, nesta ordem, e nada além delas:

1. **Entendi assim:** uma ou duas frases com o problema e o resultado esperado.
2. **O diagrama**, em texto, dentro de um bloco de código.
3. **Apostas:** as decisões que você tomou sozinho e que mudariam o desenho. No máximo três, as mais arriscadas primeiro.
4. Uma linha final: "O que está errado? Se nada, diga ok."

Exemplo:

```
[1] Hóspede pede o cancelamento                app-reservas
 │
 ▼
[2] Busca a reserva                            api-reservas
 │
 ▼
[3] Confere o prazo de cancelamento  + NOVO    api-reservas   (A)
 │
 ├── fora do prazo ──▶ [4] Recusa e mostra o motivo   + NOVO   app-reservas
 │
 ▼
[5] Cancela a reserva                ~ MUDA    api-reservas
 │
 ▼
[6] Avisa o hotel                              worker-avisos
```

> **Apostas**
> **A.** O prazo é igual para todos os hotéis. Se cada hotel definir o seu, entra um passo antes do 3 para buscá-lo.

Regras do diagrama:

- Um passo por linha, numerado, com o que acontece em palavras do negócio e, à direita, o repositório ou serviço onde acontece.
- Marque `+ NOVO`, `~ MUDA` ou `- SAI`. Passo sem marca já existe e fica como está.
- Mostre só os passos que mudam e os vizinhos necessários para situá-los.
- **No máximo nove passos.** Se passar disso, suba o nível: junte passos vizinhos que não mudam. Se ainda não couber, são duas mudanças; diga isso e desenhe a primeira.
- Desvio só quando ele muda o que a pessoa vê ou o que o sistema grava. Tratamento técnico de erro fica fora.
- Nome de classe, função, tabela e arquivo fica fora do diagrama. Quem quiser esse detalhe pergunta pelo número do passo.

Uma aposta diz o que você escolheu e o que muda no desenho se estiver errada. A letra dela aparece no passo afetado. Decisão que não altera o diagrama não é aposta: tome-a e siga.

Só pergunte em vez de apostar quando duas leituras do pedido levarem a desenhos sem nada em comum. Nesse caso, faça uma única pergunta.

## 3. Revisar

A pessoa responde do jeito dela: "o 3 vem antes do 2", "A é por hotel", "falta avisar o hóspede". Para cada resposta:

- Se ela afirmar algo que o código contradiz, mostre onde, em uma linha, antes de redesenhar.
- Se ela explicar como o sistema funciona hoje, grave na nota de contexto na mesma hora, pelas regras de **Guardar o contexto**. Se a conversa parar no meio, a explicação não se perde.
- Redesenhe o diagrama **inteiro**, já corrigido, com os passos renumerados. Abra com uma linha dizendo o que mudou.
- Retire a aposta que ela confirmou ou corrigiu. O silêncio sobre uma aposta também conta como aceite, então não a pergunte de novo.
- O limite de nove passos continua valendo. Detalhe novo substitui ou se junta a um passo; só vira passo se mudar o fluxo.
- Se ela perguntar sobre um passo, responda em texto. Detalhe explicado não entra no desenho.

## 4. Fechar

Quando ela aprovar, mostre uma última vez:

- o diagrama aprovado;
- **Decidido:** as apostas aceitas e as correções dela, uma por linha;
- **Fora do escopo:** o que foi descartado na conversa, se houver.

Depois complete as notas de contexto com o que a investigação revelou, como descrito abaixo, e diga que o próximo passo é `to-spec`, que transforma esta conversa em spec. Para uma mudança pequena, sugira ir direto ao `implement`.

Não escreva código nem spec aqui, e não salve o diagrama em arquivo. Ele serve para alinhar esta mudança e depois é descartado; o que dura vai para a spec ou para as notas de contexto.

### Guardar o contexto

Guarde o que faria a próxima conversa sobre este fluxo começar mais adiante. Um fato entra na nota quando passa nos três testes:

- **Custou:** a pessoa precisou explicar ou corrigir, ou você só entendeu depois de cruzar várias partes do código.
- **Dura:** continua verdade depois desta tarefa.
- **Vale hoje:** descreve como o sistema funciona agora. A mudança que acabou de ser aprovada ainda não existe, então fica só na spec.

Se nada passar, não escreva nada.

Use um arquivo por fluxo e visão, como `contexto/reservas-hospede.md`. Procure a nota existente antes de criar outra, e crie a pasta se for a primeira.

```markdown
# Reservas, visão do hóspede

Como o hóspede cria, altera e cancela uma reserva.

- O hóspede só cancela pela api-reservas. O cancelamento feito pelo hotel passa por outro fluxo, no painel-hotel. (`api-reservas/cancelamento`)
- "Reserva fechada" quer dizer paga, não encerrada. (regra informada, 2026-03)
```

- Uma linha por fato, com a origem no fim: o lugar no código, ou "regra informada" com o mês.
- Corrija ou apague a linha que ficou errada em vez de acrescentar outra ao lado.
- **No máximo 40 linhas por nota.** Se passar, corte o que o código já mostra com clareza ou separe em outro fluxo.

Não peça permissão para gravar e não faça commit. No fechamento, mostre à pessoa, sob **Guardei no contexto**, as linhas que entraram, mudaram ou saíram, para que ela corrija se quiser.
