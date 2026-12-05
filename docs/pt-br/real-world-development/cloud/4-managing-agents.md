---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao Copilot cloud agent que assumisse três tarefas separadas voltadas a melhorar a experiência do usuário e adicionar funcionalidades. Embora o cloud agent tenha sido criado para operar de forma assíncrona e autônoma, o monitoramento dessas tarefas continua importante.

Há várias ferramentas disponíveis para gerenciar tarefas atribuídas ao cloud agent, incluindo a [página de agentes][agents-page] em GitHub.com. Nesse Mission Control, você pode ver todas as tarefas de agentes com pull requests abertos. Pode explorar as operações realizadas e até redirecionar uma sessão em andamento para orientá-la.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do cloud agent.
- orientar uma sessão em andamento para solicitar funcionalidades adicionais.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe decidiu que seria uma boa oportunidade adicionar também um modo claro. Como o trabalho já estava atualizando o estilo do site e adicionando a funcionalidade de alternância, parecia lógico incluir esse recurso. Você vai orientar o trabalho do agente para adicionar tanto o modo claro quanto o modo de alto contraste.

## Revisar as tarefas do Copilot cloud agent

Vamos conferir o estado atual de todas as tarefas atribuídas ao Copilot cloud agent.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas, tanto no painel principal quanto no painel esquerdo. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
    - Atualização da documentação do código.
    - Geração de APIs para modificar jogos.
    - Adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução. Revise as tarefas realizadas pelo Copilot. Elas podem incluir:
    - Fazer checkout do código do repositório.
    - Criar o ambiente do Copilot.
    - Configurar servidores MCP.
    - Executar várias etapas para concluir a tarefa atribuída.

> [!NOTE]
> As etapas exatas variam conforme o estado do trabalho do Copilot e a abordagem escolhida.

4. Observe também o painel de pull requests à direita. Ele permite ver o PR e os arquivos alterados para monitoramento adicional.

## Orientar o cloud agent

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título exato pode variar conforme o nome escolhido pelo Copilot e o estado atual do trabalho.

    ![Sessão de acessibilidade no Mission Control](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até que ela indique que concluiu a configuração e iniciou o trabalho.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura da tarefa do cloud agent na página de agentes com o diálogo de orientação destacado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo.

## Deixar o Copilot trabalhar

Como antes, o Copilot entrará em ação na tarefa atualizada e incorporará a nova solicitação ao fluxo depois que concluir a etapa em que estava trabalhando no momento do envio da mensagem.

O processo levará alguns minutos. É uma boa oportunidade para fazer uma pausa e refletir sobre tudo que você aprendeu e explorou até aqui.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu hub central para monitorar e orientar tarefas do Copilot cloud agent. Com este Mission Control, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar tarefas em andamento para ajustar o escopo ou fornecer orientação adicional.

Você explorou estes conceitos:

- usar o Mission Control e a página de agentes para monitorar tarefas do cloud agent.
- redirecionar uma sessão em andamento para solicitar funcionalidades adicionais.

Com o Copilot concluindo o trabalho das funcionalidades de acessibilidade, podemos voltar a atenção para [iterar sobre os pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
