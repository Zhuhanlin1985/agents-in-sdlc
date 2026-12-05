---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

Quando você coloca o GitHub Copilot no modo agente, ele trabalha de forma autônoma — explorando o código, propondo alterações, editando arquivos e executando comandos. Como esse trabalho ocorre no seu computador em tempo real, o Copilot Chat no VS Code mostra todas as chamadas de ferramentas e todas as edições de arquivos. Você pode revisar cada diff, aceitar ou rejeitar alterações individuais e orientar a conversa com prompts de acompanhamento.

Neste exercício, você vai:

- monitorar o trabalho do agente de acessibilidade em tempo real.
- revisar e aceitar as alterações propostas.
- orientar o agente durante a sessão para adicionar um modo claro junto com o modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho está em andamento, a equipe de design pediu outro recurso — também desejam um modo claro para pessoas que consideram o tema padrão escuro demais. Em vez de começar uma conversa nova, você vai orientar a sessão existente para ampliar o trabalho.

## Monitorar o progresso do Copilot

A visualização do Copilot Chat mostra cada etapa executada pelo agente — arquivos explorados, comandos executados e edições propostas. Cada edição aparece inline no chat com um diff e controles **Keep** / **Undo**.

1. Volte à visualização do Copilot Chat do Exercício 4.
2. Conforme o agente trabalha, role o chat para acompanhar as chamadas de ferramentas. Você verá leituras de arquivos, edições e eventuais comandos de terminal.
3. Quando o agente propor uma edição, o diff aparecerá inline:
    - Selecione **Keep** para aceitar.
    - Selecione **Undo** para reverter e permitir outra tentativa.
4. Abra o indicador **Files changed** no início do chat para ver todos os arquivos modificados nesta sessão.

> [!NOTE]
> Se uma chamada de ferramenta pedir autorização, por exemplo para executar um comando de terminal, o agente pausará e exibirá um prompt **Allow**. Aprove apenas os comandos que você considera seguros.

5. Aguarde o agente terminar o modo de alto contraste e observe a mensagem final com o resumo das alterações.

## Orientar o agente para adicionar o modo claro

Agora que o modo de alto contraste está implementado, você ampliará a mesma conversa para adicionar um seletor de modo claro. Como continuará no mesmo chat, o agente manterá todo o contexto do trabalho anterior.

1. No campo do Copilot Chat, envie o prompt:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente retomará o trabalho, explorará as alterações já feitas e proporá adições para o modo claro.
3. Revise cada nova edição como fez para o modo de alto contraste, usando **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada, interrompa-o com o botão **Stop** ao lado do campo de chat e envie uma mensagem esclarecedora.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que começar do zero. Use prompts de acompanhamento para pedir ajustes, corrigir rumos ou ampliar o escopo.

## Revisar o conjunto de trabalho

Antes de confirmar o trabalho, faça uma revisão rápida de tudo que o agente alterou.

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista completa de arquivos alterados. Você deverá ver componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos alterados e revise os diffs. Confirme que os padrões de acessibilidade do agente estão presentes: atributos ARIA, navegação pelo teclado, HTML semântico e persistência via local storage.
4. Quando estiver satisfeito, prepare e confirme as alterações no painel de Controle de Código-fonte. Você fará a publicação na [próxima lição][next-lesson].

## Resumo e próximos passos

Você usou o modo agente do Copilot Chat para monitorar e orientar uma sessão em andamento — revisando cada edição, aceitando ou rejeitando alterações e enviando prompts de acompanhamento sem perder o contexto.

Nesta lição, você explorou:

- monitoramento em tempo real do trabalho de um agente;
- aceitação e rejeição de edições individuais;
- orientação de uma sessão em andamento com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade como pull request e revisará as alterações produzidas pelo agente personalizado.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
