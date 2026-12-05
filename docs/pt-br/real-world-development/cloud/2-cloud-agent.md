---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Poucos ou nenhum setor não enfrenta dificuldades com dívida técnica. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa de atualização ou solicitações de funcionalidades que ficaram no backlog por falta de tempo. O GitHub Copilot cloud agent foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Depois que conclui o trabalho, ele gera um PR em rascunho pronto para a revisão de uma pessoa desenvolvedora. Isso permite transferir tarefas tediosas e acelerar o desenvolvimento, liberando pessoas desenvolvedoras para se concentrar em itens mais amplos.

Você explorará o seguinte com o Copilot cloud agent:

- personalizar o ambiente para gerar código.
- garantir que as operações sejam realizadas com segurança.
- a importância de issues claramente delimitadas.
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys deseja resolver parte de sua dívida técnica. Os contratados que criaram a primeira versão do site deixaram a documentação em estado insuficiente — na verdade, ela está praticamente ausente. Como primeiro passo, a equipe quer que comentários TSDoc sejam adicionados a todas as funções exportadas do aplicativo.

Além disso, a equipe de design quer melhorar a descoberta de jogos. Ela deseja que a página de detalhes de cada jogo mostre jogos relacionados — outros títulos da mesma categoria — para que as pessoas possam continuar navegando. Ainda não precisam de uma implementação refinada; querem algo utilizável para testes de aceitação da experiência do usuário. Isso é um bloqueador, mas há outros itens com prioridade maior no momento.

Ambos são exemplos de tarefas que podem ser continuamente adiadas e são excelentes candidatas para atribuição ao Copilot cloud agent. O agente poderá trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora se concentre em outras tarefas e volte depois para revisar o trabalho do Copilot e confirmar que tudo está correto.

## Apresentando o GitHub Copilot cloud agent

O [GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, de modo semelhante ao trabalho de uma pessoa desenvolvedora. Assim como em uma equipe humana, isso pode ser feito de várias maneiras, inclusive [atribuindo uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request em rascunho para acompanhar o progresso, prepara um ambiente e começa a trabalhar na tarefa. Você pode acompanhar a sessão enquanto ela está em andamento ou depois que termina. Quando estiver pronto para revisão, o Copilot marcará você no pull request.

## A importância de instruções bem delimitadas

Não há mágica no GitHub Copilot — você não pode dispensar o pensamento. Até operações aparentemente simples carregam complexidade ao serem examinadas em profundidade; por isso, [delimite as tarefas do Copilot cloud agent com cuidado][cloud-agent-best-practices]. Trate-o como um(a) parceiro(a) de programação com IA: trabalhe por etapas, aprenda, experimente e adapte. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Exercícios anteriores apresentaram instruções personalizadas e a forma como elas orientam o Copilot. Se você já fez um exercício prático de instruções personalizadas, viu o arquivo `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para dar uma olhada rápida. Antes de atribuir trabalho ao Copilot cloud agent, faça uma leitura somente leitura dos arquivos de instruções já incluídos no repositório para observar seus efeitos depois.

Abra os arquivos a seguir na interface web do GitHub do repositório ou em um codespace já aberto:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as expectativas para convenções de TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que delimita essas instruções aos arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation` ao cloud agent na próxima seção, observe no pull request os comentários TSDoc, as convenções de TypeScript e os cabeçalhos de comentário — eles vêm desses arquivos de instruções. Voltaremos a mencionar isso ao revisar PRs em exercícios posteriores.

## Configurar o ambiente de desenvolvimento do Copilot cloud agent

Criar código, independentemente de quem esteja envolvido, exige um ambiente específico e scripts de configuração para garantir que tudo esteja pronto. Isso também vale ao atribuir tarefas ao Copilot, que realiza o trabalho de modo semelhante ao de um(a) engenheiro(a) de software.

O cloud agent usa o [GitHub Actions][github-actions] como ambiente. Você pode personalizá-lo criando um [workflow de configuração especial][setup-workflow], configurado em `.github/workflows/copilot-setup-steps.yml`, para executar antes que o agente comece. Isso permite acesso às ferramentas e dependências necessárias. Ele já foi pré-configurado para o laboratório e garante acesso ao Node.js, às dependências do projeto, aos navegadores do Playwright e ao banco SQLite migrado e populado do aplicativo Astro único:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Migrate + seed the local SQLite database
        run: npm run db:setup
```

O arquivo parece com qualquer outro workflow, mas possui alguns pontos-chave:

- Contém um único job chamado `copilot-setup-steps`.
- O gatilho `workflow_dispatch` permite executar o workflow manualmente na aba **Actions**.

## Adicionar documentação

A importância da documentação é compreendida por todos, mas muitos projetos têm informações desatualizadas ou não têm documentação. Esse tipo de dívida técnica não recebe atenção, reduz a produtividade e dificulta a integração de novas pessoas desenvolvedoras. Felizmente, o Copilot é bom em criar documentação, tornando esta uma issue perfeita para o Copilot cloud agent.

1. Acesse seu repositório em github.com em uma nova aba.
2. Selecione a aba **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Code lacks documentation`.
6. Defina a descrição como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.

9. Selecione **Assign**.

10. Selecione a aba **Pull Requests**.
11. Abra o novo pull request, cujo título será algo parecido com `[WIP]: Code lacks documentation`.
12. Depois de alguns minutos, Copilot terá criado uma lista de tarefas.

> [!NOTE]
> Pode levar alguns minutos para a lista de tarefas do Copilot aparecer no PR. O Copilot cria o ambiente, executa o workflow destacado anteriormente, analisa o projeto e determina a melhor abordagem.

13. Revise a lista e as tarefas que o Copilot pretende concluir.
14. Role a linha do tempo do pull request até ver uma atualização indicando que o Copilot começou a trabalhar.
15. Selecione **View session**.

> [!CAUTION]
> Talvez seja necessário atualizar a janela para ver o indicador atualizado.

16. Observe a sessão ao vivo e a forma como o Copilot resolve o problema: explorando o código, pensando, decidindo o plano e criando código.

Esse processo leva alguns minutos. Um dos principais objetivos do Copilot cloud agent é permitir trabalho assíncrono, liberando você para realizar outras tarefas. Vamos aproveitar esse recurso atribuindo outra tarefa ao Copilot cloud agent e voltando a atenção para escrever código.

## Adicionar uma seção de jogos relacionados à página de detalhes

Uma grande vantagem do GitHub Copilot cloud agent é a divisão do trabalho: você pode focar em uma tarefa enquanto o agente trabalha em outra. Vamos atribuir a seção de jogos relacionados à página de detalhes ao Copilot cloud agent.

1. Volte ao repositório em github.com.
2. Selecione a aba **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Show related games on the game details page`.
6. Defina a descrição como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.

Pouco depois, você verá um conjunto de 👀 no primeiro comentário da issue, indicando que o Copilot está trabalhando!

O Copilot agora está trabalhando diligentemente na segunda solicitação. Ele opera de modo semelhante a um engenheiro de software, então você não precisa monitorá-lo continuamente; basta revisar o trabalho depois que ele estiver concluído. Vamos voltar a atenção para criar e usar agentes personalizados.

## Resumo e próximos passos

Esta lição explorou o [GitHub Copilot cloud agent][copilot-agents]. Com o cloud agent, você pode atribuir issues ao Copilot para execução assíncrona. Pode usá-lo para resolver dívida técnica, criar novas funcionalidades ou ajudar a migrar código de um framework para outro.

Você explorou estes conceitos:

- personalizar o ambiente para gerar código.
- garantir operações seguras.
- a importância de tarefas bem delimitadas.
- atribuir issues ao Copilot.

Com o cloud agent trabalhando em segundo plano, podemos voltar a atenção para criar e usar agentes personalizados. [O Copilot cloud agent também pode usar servidores MCP][cloud-agent-mcp] e tem instruções personalizadas disponíveis, como exploramos nos módulos anteriores.

## Recursos

- [Sobre o Copilot cloud agent][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas para o workflow de configuração do Copilot cloud agent][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
