---
title: "Lição 3 - Modos do agente: Plan e Autopilot"
description: "Use o modo Plan para concordar com uma abordagem, o modo Autopilot para criar a filtragem a partir de uma issue e o modo Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando uma pequena funcionalidade ao projeto. Porém, alterações maiores exigem um processo mais robusto. Felizmente, o GitHub Copilot CLI foi criado para trabalhar com o fluxo existente de uma organização, garantindo que construamos as coisas certas da maneira certa. Esta é a primeira de várias lições nas quais você seguirá um processo típico de desenvolvimento baseado em agentes, começando por uma issue para gerar uma nova funcionalidade, garantindo a validade do código, confirmando o comportamento da funcionalidade e, por fim, fazendo sua fusão.

> [!NOTE]
> Você usará a mesma conversa e branch conforme avançar pelo fluxo da funcionalidade. Normalmente, haveria branches ou PRs diferentes para tipos de arquivos diferentes, mas usaremos um atalho para nos concentrarmos nos conceitos essenciais.

Para começar esta lição, você vai:

- iniciar uma nova conversa do Copilot a partir de uma issue do GitHub.
- definir requisitos no modo Plan.
- implementar a nova funcionalidade no modo Autopilot.
- revisar o código.
- validar a funcionalidade manualmente em um navegador encaminhado.

Conforme você continuar esta funcionalidade, atualizará as instruções do repositório, personalizará a skill existente `quality-checks`, adicionará validação MCP, criará um agente de QA e abrirá o PR da funcionalidade.

## Cenário

O catálogo da Tailspin Toys está crescendo, e os visitantes precisam restringir os jogos por categoria e editora. A issue do backlog descreve a funcionalidade, mas detalhes como a combinação de categorias precisam ser aprovados antes da programação. Você usará o modo Plan para resolver essas decisões e, depois, autorizará uma implementação limitada com o modo Autopilot.

## Contexto

A introdução de agentes de programação com IA ao seu fluxo de desenvolvimento não altera os fundamentos. Na verdade, os torna ainda mais importantes! A maioria dos desenvolvedores segue um fluxo semelhante a este:

1. Começar a partir de uma issue registrada que descreve o trabalho necessário.
2. Criar um plano do que deve ser desenvolvido.
3. Desenvolver e revisar o código.
4. Executar os testes para validar o código.
5. Validar manualmente a nova funcionalidade.
6. Criar um pull request (PR).
7. Depois que o código for revisado e o processo de integração contínua concluir com sucesso, mesclar o código.

> [!NOTE]
> Dependendo da sua equipe e da sua organização, os detalhes exatos podem variar. Porém, a maioria seguirá uma variação desse mesmo tema.

Ao seguir essa abordagem padrão, você garante que o código gerado por IA atenda aos requisitos e passe pelo mesmo processo de avaliação de um código escrito manualmente.

## Modos de conversa

O **modo de conversa** controla quanto de autonomia o agente tem. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre os modos:

- **Interactive**: você e o agente trabalham juntos. O agente sugere alterações e aguarda sua entrada antes de continuar.
- **Plan**: o agente cria um plano primeiro e fica impedido de editar arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma — escreve código, executa testes e repete o processo até concluir a tarefa.

Comece no modo Plan, revise o plano e use o modo Autopilot para implementá-lo.

## Começar a partir da issue

Antes de iniciar o trabalho de filtragem, volte ao Codespace e confirme que o repositório e o terminal estão prontos.

1. Volte ao Codespace. Se ele estiver parado, reinicie-o antes de continuar.
2. Confirme que o PR da avaliação por estrelas foi mesclado.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Atualize a `main` e crie uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a aba **Issues**.
7. Pressione <kbd>A</kbd> para exibir todas as issues.
8. Use as teclas de seta para destacar a issue intitulada **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e voltar à aba **Session**.

Observe que o prompt agora começa com `#7` (ou um número semelhante). O `#` permite trazer uma issue ou um pull request (PR) do GitHub para o contexto.

## Planejar a funcionalidade de filtragem

O planejamento permite definir a abordagem para implementar uma funcionalidade ou realizar tarefas antes de entregá-la ao Copilot. É sempre uma boa ideia reservar um tempo para planejar tarefas complexas. Vamos mudar para o modo Plan e pedir ao Copilot que crie o plano.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para mudar para o modo Plan. Confirme que o indicador de modo abaixo do prompt exibe **Plan**.
2. Depois da referência à issue adicionada na etapa anterior, digite o seguinte prompt:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot começará a criar o plano. Primeiro, explorará o projeto e, depois, determinará a melhor abordagem.

3. Ao longo do processo, o Copilot poderá fazer perguntas sobre o funcionamento dos filtros. Responda com base em suas preferências. Não há respostas erradas aqui!
4. Quando o plano estiver concluído, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandir o plano.
5. Role para cima e para baixo para revisar o plano.
6. Peça ao Copilot que revise qualquer parte do plano que não corresponda às suas decisões.

## Aprovar o modo Autopilot

Com o plano escrito e revisado, chegou a hora de implementá-lo! Vamos deixar o Copilot trabalhar usando o modo Autopilot.

O modo Autopilot permitirá que o Copilot repita o processo de solução até acreditar que concluiu a tarefa.

1. Selecione **Accept plan and build on autopilot (recommended)** ou a opção com rótulo semelhante instalada na sua versão.
2. Confirme que o indicador de modo abaixo do prompt exibe **Autopilot**.
3. Observe o Copilot repetir o plano estabelecido, gerar código e executar testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente; por isso, revise o plano primeiro. Se o Copilot informar dependências ausentes ou conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas.

## Revisar e verificar a implementação

Depois que o código for gerado, ele precisa ser revisado antes da fusão, assim como qualquer outro código. Vamos revisar o código e executar o site para confirmar que tudo está correto.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interactive. Confirme que o indicador de modo não exibe mais **Plan** nem **Autopilot**.
2. Digite `/diff` e inspecione a implementação dos filtros e os testes.
3. Compare o resultado com a issue e as decisões tomadas durante o planejamento.
4. Depois de revisar o código, pressione <kbd>Esc</kbd> para sair da visualização de diff.
5. Revise a saída das verificações do projeto e peça ao Copilot que resolva eventuais falhas.

## Explorar a nova funcionalidade

OK, o código parece bom — mas ele roda? Vamos iniciar o aplicativo como antes e abrir o site pela porta encaminhada do Codespaces.

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Experimente o filtro por categoria, o filtro por editora e as combinações decididas no plano.
4. Confirme que os comportamentos de redefinição e resultado vazio correspondem à issue e às decisões tomadas.
5. Volte ao Codespace e peça ao Copilot que interrompa o servidor de desenvolvimento iniciado.

## Resumo e próximos passos

Você usou diferentes modos de conversa para desenvolver e revisar uma funcionalidade. Nesta lição, você:

- iniciou uma nova conversa do Copilot a partir de uma issue do GitHub.
- definiu requisitos no modo Plan.
- implementou a nova funcionalidade no modo Autopilot.
- validou a funcionalidade manualmente em um navegador encaminhado.

Em seguida, vamos explorar um pouco mais como o código é gerado, garantindo que ele siga as práticas documentadas, usando [instruções personalizadas][next-lesson].

## Recursos

- [Modo Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
