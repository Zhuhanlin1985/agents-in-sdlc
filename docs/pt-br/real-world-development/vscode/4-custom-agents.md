---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou domínios específicos dentro do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você fornece ao Copilot instruções focadas, melhores práticas, padrões de código e conhecimento específico de domínio. As equipes podem codificar sua experiência em agentes reutilizáveis — um agente de acessibilidade que aplica [WCAG][wcag], um agente de segurança que segue práticas seguras ou um agente de testes que mantém padrões consistentes.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com `name` e `description`, seguido de um prompt Markdown que define o comportamento, a expertise e as instruções do agente.

### Agentes personalizados comparados com skills de agente

Há sobreposição lógica entre agentes personalizados e [skills de agente][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e orientam uma IA sobre como executar operações. A separação mais clara é: o **agente personalizado** é o trabalhador, e as **skills** são ferramentas.

Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site conforme diretrizes de acessibilidade.

> [!NOTE]
> Não existe uma única forma correta de criar um agente personalizado. Como em tudo relacionado à IA, teste e repita até encontrar o que funciona melhor no seu ambiente.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Neste exercício, você vai:

- revisar um agente personalizado de acessibilidade existente.
- usar o agente de acessibilidade no Copilot Chat para implementar um modo de alto contraste.

## Cenário

A Tailspin Toys quer garantir que sua plataforma de financiamento coletivo seja acessível a todas as pessoas. Comentários recentes indicaram que alguns usuários consideram o tema escuro difícil de ler por causa do contraste insuficiente. A equipe de design pediu um modo de alto contraste que possa ser ativado ou desativado.

## Revisar o agente personalizado de acessibilidade

Um agente personalizado de acessibilidade já foi criado para você.

Volte ao codespace, abra um terminal e mude para uma branch nova a partir da `main` para o trabalho de acessibilidade:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> O frontmatter com `name` e `description` é obrigatório para agentes personalizados.

3. Leia as seções seguintes:
   - Responsabilidades essenciais ao gerar código acessível.
   - Melhores práticas de acessibilidade.
   - Exemplos de código em HTML, CSS e JavaScript.
   - Armadilhas e erros comuns.

## Usar o agente personalizado no Copilot Chat

O VS Code mostra todos os agentes personalizados definidos em `.github/agents` no seletor de agentes na parte inferior do Copilot Chat.

1. Selecione **Agent** no seletor de agentes do Chat se ainda não estiver selecionado.
2. Selecione o seletor de agentes na parte inferior da visualização do chat.
3. Selecione **Accessibility agent** na lista de agentes disponíveis.
4. Envie o seguinte prompt ao agente de acessibilidade:

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. O Copilot Chat entrará em ação — explorará o código, proporá alterações e editará arquivos do projeto.
6. Conforme as edições aparecerem, o indicador **Files changed** será atualizado.

> [!NOTE]
> Esse processo pode levar alguns minutos. O Copilot fará alterações reais no repositório — poderá editar componentes Astro, CSS e testes relacionados.

Você revisará e orientará esse trabalho em andamento no próximo exercício.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents] do GitHub Copilot, assistentes especializados para tarefas específicas. Com agentes personalizados, você pode codificar padrões da equipe em agentes reutilizáveis.

Você explorou:

- como agentes personalizados são definidos.
- como usar um agente personalizado no modo agente do Copilot Chat.

Em seguida, você [monitorará e orientará o trabalho do agente][next-lesson] — revisando as alterações à medida que aparecem e adicionando um modo claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]

---

| [← Lição anterior: Testar sua funcionalidade com o Playwright MCP][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
