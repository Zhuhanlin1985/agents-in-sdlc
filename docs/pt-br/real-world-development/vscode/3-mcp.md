---
title: "Exercício 3 - Testar sua funcionalidade com o servidor MCP do Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você acabou de criar a funcionalidade de filtragem no modo agente. Antes de abrir um pull request, deve confirmar que ela realmente funciona no navegador. Em vez de navegar pelo aplicativo manualmente, você conectará o **servidor MCP do Playwright** e permitirá que o Copilot controle um navegador real para testar a funcionalidade — depois, publicará sua branch e abrirá o PR.

Neste exercício, você vai:

- aprender o que é Model Context Protocol (MCP) e como servidores MCP ampliam o Copilot com novas ferramentas;
- adicionar o servidor MCP do Playwright ao workspace;
- pedir ao Copilot que o use para testar manualmente sua funcionalidade de filtragem em um navegador;
- publicar sua branch e abrir um pull request para o trabalho de filtragem.

## O que é Model Context Protocol (MCP)?

O modo agente se torna muito mais poderoso quando pode ir além do editor. O Model Context Protocol (MCP) é a forma como o Copilot faz isso — um padrão para o agente conversar com ferramentas e serviços externos.

![Diagrama mostrando o funcionamento interno do modo agente e como ele interage com contexto, LLM e ferramentas, incluindo ferramentas fornecidas por servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) oferece aos agentes de IA uma forma de comunicar-se com ferramentas e serviços externos. Por meio do MCP, os agentes podem acessar informações atualizadas e executar ações em seu nome.

Essas ferramentas e esses recursos são acessados por meio de um servidor MCP, que atua como ponte entre o agente de IA e as ferramentas externas. Cada servidor MCP representa um conjunto diferente de ferramentas e recursos.

Alguns servidores MCP populares são:

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: fornece acesso às APIs para gerenciar repositórios, issues e pull requests do GitHub.
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: fornece automação de navegador usando Playwright.

Há muitos outros servidores MCP disponíveis. O GitHub mantém um [registro de MCP][mcp-registry] para facilitar a descoberta e as contribuições ao ecossistema.

> [!CAUTION]
> Em matéria de segurança, trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um servidor MCP, revise cuidadosamente seu código-fonte, confirme o publicador e considere as implicações de segurança.

## Revisar a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace do VS Code.

1. Abra `.vscode/mcp.json` no codespace.
2. Você deverá ver um servidor `github` já configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

Essa entrada `github` vem com o template do projeto, motivo pelo qual o Copilot pôde ler o backlog na lição anterior. Ela usa o [servidor remoto GitHub MCP][remote-github-mcp-server], então não há instalação local.

## Adicionar o servidor MCP do Playwright

Agora você adicionará um segundo servidor. O [servidor MCP do Playwright][playwright-mcp-server] fornece ao Copilot um navegador que pode controlar, exatamente o que você precisa para testar a funcionalidade.

1. Em `.vscode/mcp.json`, adicione uma entrada `playwright` ao lado de `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Salve o arquivo.

Ao contrário do servidor remoto `github`, o `playwright` é um servidor **local**: o VS Code o inicia no seu computador executando `npx @playwright/mcp@latest`. A opção `--headless` faz o Playwright executar o navegador sem janela visível, exigência dentro de um codespace que não possui desktop.

> [!NOTE]
> O projeto Tailspin Toys já usa Playwright para testes ponta a ponta, então o navegador necessário normalmente já está instalado. Se o Copilot informar que falta um navegador, peça que ele execute `npx playwright install chromium` e tente novamente.

## Iniciar e confiar no servidor

O VS Code inicia servidores MCP **sob demanda** — na primeira vez que o Copilot precisa das ferramentas de um servidor, o VS Code o inicia e pede confirmação.

1. Em `.vscode/mcp.json`, aparece uma ação **Start** acima da entrada `playwright`. Selecione-a para iniciar o servidor agora e confirmar a configuração.
2. Se o VS Code pedir confirmação de confiança no servidor, revise a configuração e escolha confiar nele para que possa iniciar.

Iniciar manualmente é opcional — caso pule esta etapa, o VS Code iniciará o servidor e solicitará confiança na primeira vez que o Copilot precisar das ferramentas.

## Testar a funcionalidade de filtragem

O [servidor MCP do Playwright][playwright-mcp-server] oferece ao Copilot um navegador real. Em vez de você navegar pelo aplicativo, o agente pode abrir uma página, navegar, aplicar filtros e apresentar os resultados — uma forma rápida de confirmar o funcionamento esperado.

Com o servidor conectado e o aplicativo em execução, peça ao Copilot que teste a funcionalidade:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot iniciará o navegador pelo servidor MCP do Playwright, seguirá os passos e apresentará o que encontrou. Compare o resumo com os critérios de aceitação da issue. Se algo estiver incorreto, faça uma pergunta de acompanhamento ou devolva o código para correção antes de abrir o PR.

> [!NOTE]
> O aplicativo precisa estar ativo em `http://localhost:4321` para este teste. Se tiver interrompido o servidor de desenvolvimento, inicie-o novamente antes de enviar o prompt.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publicar a branch e criar um pull request

Agora que você confirmou o funcionamento da funcionalidade, está pronto para abrir um pull request (PR). O primeiro passo é publicar a branch `filtering-vscode`.

1. Abra o painel **Source Control** no codespace e revise as alterações feitas pelo Copilot.
2. Prepare as alterações selecionando o ícone **+**.
3. Gere uma mensagem de commit usando o botão **Sparkle**.
4. Selecione **Publish** para enviar a branch ao repositório.

## Criar o pull request

Há várias formas de criar um pull request. Como você já está usando o GitHub Copilot, vamos deixá-lo criar o PR. Ele pode encontrar a issue correspondente e associá-la ao PR.

1. Abra o painel do Copilot Chat e selecione **New Chat**.
2. Garanta que **Agent** esteja selecionado na lista de agentes.
3. Peça ao Copilot que crie o PR:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecione **Continue** quando solicitado para permitir que o Copilot reúna informações e realize operações.
5. Observe o Copilot pesquisar pelas issues, encontrar a correta e criar o PR.
6. Selecione o link gerado pelo Copilot para revisar o pull request, mas **não o mescle ainda**.

## Resumo e próximos passos

Parabéns! Neste exercício, você:

- aprendeu o que é Model Context Protocol (MCP) e como servidores MCP ampliam o Copilot;
- adicionou o servidor MCP do Playwright ao workspace;
- usou-o para testar manualmente a funcionalidade de filtragem em um navegador antes da entrega;
- publicou sua branch e abriu um pull request para o trabalho de filtragem.

Você usou um servidor MCP para *testar* uma funcionalidade — mas isso não é a única forma de ampliar o Copilot. Em seguida, vamos [criar um agente personalizado][next-lesson] para simplificar tarefas focadas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos falam dele?][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [Registro de MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
