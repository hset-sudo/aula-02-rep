---
name: revisar-pr
description: Revisa apenas as mudanças do branch atual em relação à main — use antes de abrir um Pull Request para revisar o próprio diff, ou para revisar o branch de um colega que já foi baixado localmente (git fetch/checkout já feitos, sem usar gh CLI nem pedir número de PR). Dispare esta skill sempre que o usuário disser algo como "revisa minhas mudanças antes de eu abrir o PR", "dá uma olhada nesse branch antes de eu subir", "revisa o PR do fulano", "compara com a main e vê se tem bug", ou qualquer pedido de revisão de código restrito ao que mudou (não ao repositório inteiro). Separa bugs reais ("quebra o programa") de preferência de estilo, exige arquivo+linha+reprodução em todo achado, tenta rodar testes/build/lint do repositório para confirmar bugs antes de reportar, e no final declara o que foi verificado por execução versus apenas por leitura.
---

# Revisar PR

Revisão de código focada no diff entre o branch atual e `main` — nunca no
repositório inteiro. O objetivo é imitar uma revisão humana criteriosa: só
aponta o que realmente importa, sempre diz onde está e como confirmar, e é
honesto sobre o que foi de fato testado versus só lido.

Serve tanto para revisar o próprio trabalho antes de abrir um PR quanto para
revisar o branch de um colega — nos dois casos o fluxo é o mesmo: comparar o
branch que já está no checkout local com `main`. Não use `gh` nem peça número
de PR; se o usuário quer revisar o trabalho de outra pessoa, assuma que ela já
fez `git fetch`/`checkout` da branch antes de pedir a revisão.

## Passo 1 — Delimitar o diff

1. Confirme o branch atual (`git branch --show-current`). Se ele for `main`
   (ou o branch base), não há o que revisar — avise o usuário e peça para
   fazer checkout do branch que ele quer revisar antes de continuar.
2. Encontre o ponto onde o branch atual divergiu de `main`:
   `git merge-base main HEAD`.
3. Gere o diff a partir desse ponto, não da `main` atual — isso evita incluir
   mudanças que já foram feitas na `main` depois que o branch foi criado:
   `git diff main...HEAD` (a notação com três pontos já faz isso;
   equivalente a `git diff $(git merge-base main HEAD) HEAD`).
4. Liste os arquivos alterados (`git diff --stat main...HEAD`) para ter o
   raio de ação antes de entrar em detalhe.
5. Se o diff estiver vazio, diga isso claramente e pare — não invente
   achados.

Tudo que vier depois deste passo deve estar dentro desse diff. Você pode
abrir arquivos inteiros para entender o contexto ao redor de uma mudança
(por exemplo, para saber se uma função chamada por uma linha alterada já
existe e o que ela faz), mas um achado só é válido se a causa raiz estiver
numa linha que o diff tocou. Bugs pré-existentes em código que o diff não
mexeu são fora de escopo desta revisão.

## Passo 2 — Ler o diff com dois filtros

Para cada trecho alterado, pergunte-se duas coisas, sem misturá-las:

**Isso quebra o programa?** Bugs de lógica, erros que geram exceção/crash,
resultado errado, condição de corrida, edge case não tratado, tipo
incompatível, recurso não liberado, off-by-one, etc. — qualquer coisa que
faça o código se comportar diferente do que deveria.

**Isso é só uma preferência?** Forma alternativa de escrever a mesma lógica,
nome de variável, estrutura de arquivo — mudanças que não afetam o
comportamento, só o gosto de quem lê.

Essas duas categorias nunca aparecem juntas no mesmo achado. Um item é bug
ou é preferência — se você está em dúvida, é sinal de que falta entender
melhor o código antes de reportar, não de misturar as duas coisas "para
garantir".

Três coisas que esta revisão deliberadamente **não faz** — e o motivo de
cada uma:

- **Não reclama de formatação** (espaçamento, ponto e vírgula, aspas,
  ordenação de imports). Isso é trabalho de formatter/linter automático;
  um humano (ou uma skill) gastando atenção nisso é sinal de que a
  automação está faltando, não de que a revisão precisa cobrir a lacuna.
- **Não aponta um problema sem dizer exatamente onde.** Todo achado leva
  `arquivo:linha`. "Tem um bug de concorrência em algum lugar desse
  arquivo" não é um achado, é um palpite — continue investigando até
  achar a linha ou descarte.
- **Não sugere refatoração sem dizer que problema concreto ela resolve.**
  "Isso podia ser mais limpo" não é um achado. "Isso podia ser uma função
  porque a mesma lógica de validação está duplicada em três lugares e um
  dos três já ficou desatualizado" é um achado de preferência válido.

## Passo 3 — Tentar confirmar por execução

Antes de reportar um achado de "quebra o programa", tente confirmá-lo
rodando algo, não só lendo. Isso é o que separa um palpite de um achado
verificado.

1. Descubra que ferramentas de teste/build/lint o repositório já tem —
   procure por sinais como `package.json` (scripts `test`/`build`/`lint`),
   `pytest.ini`/`pyproject.toml`/`tox.ini`, `Makefile`, `pom.xml`/`build.gradle`,
   `go.mod`, `Cargo.toml`, `*.sln`/`*.csproj`, ou qualquer outro arquivo de
   configuração de build que exista neste repositório especificamente — não
   assuma uma stack fixa.
2. Rode apenas o que for relevante para as linguagens/arquivos que o diff
   tocou (não precisa rodar a suíte de testes de um projeto Java se o diff
   só mexeu em Python, por exemplo).
3. Quando um achado de bug puder ser exercitado por um teste existente,
   rode esse teste e cite o resultado. Se não existir teste cobrindo o
   caso, e for viável, escreva um teste mínimo e descartável só para
   confirmar o comportamento, rode, e diga que foi isso que você fez.
4. Se o repositório não tiver nenhuma ferramenta de teste/build/lint
   configurada (como pode ser o caso aqui, já que é um repositório de
   aula), diga isso explicitamente em vez de fingir que rodou algo — a
   verificação nesse caso é só leitura, e o relatório final precisa
   deixar isso claro.

Nem todo achado é verificável por execução (ex.: um problema que só
aparece em produção com uma condição de rede específica) — nesse caso,
descreva a reprodução em termos de input/passos concretos mesmo sem ter
rodado nada, e classifique-o como "apenas lido" no relatório final.

## Passo 4 — Relatório

Sempre use esta estrutura. Se uma seção ficar vazia, escreva "nenhum
achado" nela — não omita a seção.

```markdown
# Revisão: <branch atual> vs main

## Quebra o programa
- **arquivo.ext:linha** — <descrição do bug>
  Como reproduzir: <passos ou input concreto que dispara o problema>
  Verificação: <ex.: "rodei `npm test -- auth.test.js`, falhou com X"
  ou "sem ferramenta de teste configurada no repo, confirmado só por leitura">

## Preferência
- **arquivo.ext:linha** — <sugestão>
  Por quê: <problema concreto que a mudança resolve>

## O que foi verificado executando comando
- <comando rodado> → <resultado, inclusive quando passou>

## O que foi apenas lido
- <arquivo(s) ou achado(s) que não deu para confirmar rodando, e por quê>
```

Não adicione seções além dessas. Se não achou nenhum bug, diga isso sem
inventar achados de preferência para preencher espaço — "nenhum achado" é
um resultado legítimo e útil.
