---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas a melhorar a experiência do usuário e adicionar funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse uma funcionalidade de jogos relacionados para a equipe de design e implementasse recursos de acessibilidade, incluindo modos de alto contraste e claro. Vamos explorar as alterações de código e, se necessário, fornecer feedback ao Copilot para melhorar o trabalho.

### Cenário

Como já destacamos muitas vezes, os fundamentos de projeto de software e DevOps não mudam com a IA generativa. Sempre queremos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para criar a documentação, a funcionalidade de jogos relacionados e os recursos de acessibilidade antes de ativar a revisão para o restante da equipe.

## Segurança e GitHub Copilot cloud agent

Como o Copilot cloud agent realiza suas tarefas de forma assíncrona e sem supervisão contínua, certas restrições de segurança foram implementadas para manter tudo seguro. Elas incluem:

- O Copilot tem apenas acesso de leitura ao repositório e acesso de gravação somente à branch usada para o código.
- O cloud agent executa seus trabalhos dentro do GitHub Actions, criando um ambiente efêmero e separado.
- Qualquer workflow do GitHub Actions exige aprovação humana antes da execução.
- [O acesso a recursos externos é limitado por padrão][agent-firewall], incluindo servidores MCP.

## Revisar a documentação gerada

Vamos começar explorando o primeiro pull request (PR) gerado pelo Copilot cloud agent — a adição de documentação ao código. Você realizará esta tarefa usando a interface padrão de PR do GitHub.

> [!NOTE]
> Ao explorar o PR, talvez apareça um aviso informando que o GitHub Copilot foi bloqueado pelo firewall. Isso **é esperado**, pois o Copilot tem acesso limitado a recursos externos por padrão, incluindo chamadas a servidores MCP externos. Se quiser, você pode [personalizar ou desativar o firewall do Copilot cloud agent][agent-firewall].

1. Volte ao repositório em github.com.
2. Selecione **Pull Requests**.
3. Abra o pull request cujo título seja semelhante a **Add missing documentation**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request conterá a marca **[WIP]**. Nesse caso, aguarde a conclusão, que pode levar alguns minutos.

4. Quando o pull request estiver pronto, selecione a aba **Files changed** e revise as alterações.

    ![Aba Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código atualizado, que deve incluir comentários TSDoc e outras documentações. As alterações exatas podem variar.

   Ao revisar, procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentários. Eles vêm dos arquivos de instruções personalizados revisados no início do Exercício 2.

6. Depois de revisar as atualizações e confirmar que estão corretas, volte à aba **Conversation** e role até o final.
7. Você deverá ver um indicador de workflows aguardando aprovação.
8. Se workflows estiverem aguardando, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows entrarão na fila e aparecerão na seção de verificações do pull request. Caso tudo esteja correto, o projeto passará nas verificações do único aplicativo Astro.

## Solicitar alterações ao GitHub Copilot

Trabalhar com o Copilot em um pull request não é uma via de mão única. Você também pode marcar o Copilot em comentários — como faria com outros membros da equipe — no PR ou em comentários inline no código. O Copilot verá os comentários e iniciará outra sessão para tratar da solicitação. Como os resultados não são determinísticos, não podemos fornecer um texto prescritivo. Algumas ideias incluem:

- Adicionar cabeçalhos de comentário ao início de cada arquivo de código, com uma breve descrição do que ele faz.
- Adicionar comentários TSDoc a arquivos TypeScript e Astro.
- Criar um README com uma descrição da estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e marque **@copilot**, como faria com qualquer usuário.
2. Selecione **View Session** para acompanhar o trabalho do Copilot. Observe como o Copilot inicia uma nova sessão para fazer as alterações.
3. Selecione **Back to pull request** para retornar ao PR.

4. Depois que o Copilot concluir as alterações, você verá um novo commit no pull request.
5. Selecione a aba **Files changed** para revisar as alterações.

Continue iterando até ficar satisfeito. Quando estiver pronto, converta o PR de rascunho para pronto para revisão e mescle-o na branch principal.

## Revisar a funcionalidade de jogos relacionados

Retorne ao PR criado pelo Copilot para resolver a issue sobre exibir jogos relacionados na página de detalhes.

1. Volte ao repositório em github.com.
2. Selecione a aba **Pull Requests**.
3. Selecione o PR com título semelhante a **Show related games on the game details page**.
4. Selecione a aba **Files changed** e revise o código gerado.
5. Depois de revisar as atualizações e confirmar que estão corretas, volte à aba **Conversation**.
6. Aprove os workflows que estiverem aguardando, se necessário.
7. Confirme que as verificações do projeto passam para o único aplicativo Astro.
8. **Opcional:** mude para a branch criada pelo Copilot no Codespace e teste manualmente a funcionalidade:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou a funcionalidade de jogos relacionados. Assim como antes, você pode trabalhar iterativamente com o Copilot cloud agent para solicitar ajustes, por exemplo, alterar a quantidade de jogos relacionados ou garantir cabeçalhos de comentário e comentários TSDoc.

## Revisar os recursos de acessibilidade

Por fim, revise os recursos de acessibilidade implementados pelo agente personalizado. Este PR deve incluir tanto o modo de alto contraste atribuído no Exercício 3 quanto o modo claro solicitado no Mission Control no Exercício 4.

1. Volte ao repositório em github.com.
2. Selecione a aba **Pull Requests**.
3. Selecione o PR com título semelhante a **Add high contrast mode to website**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request conterá a marca **[WIP]**. Aguarde a conclusão.

4. Selecione a aba **Files changed** e revise o código gerado.
5. Revise a implementação, prestando atenção especial a:
   - componentes da interface para alternar entre modos;
   - uso de local storage para persistir preferências;
   - alterações de CSS ou estilo nos modos de alto contraste e claro;
   - atributos de acessibilidade, como ARIA e navegação pelo teclado;
   - código JavaScript/TypeScript que gerencia a troca de modos.

6. Depois de revisar as atualizações e confirmar que estão corretas, volte à aba **Conversation**.
7. Aprove os workflows que estiverem aguardando.
8. Confirme que as verificações do projeto passam.
9. **Opcional:** mude para a branch criada pelo Copilot no Codespace e teste manualmente os modos de alto contraste e claro.

Observe como o agente personalizado de acessibilidade orientou o Copilot a implementar esses recursos seguindo as melhores práticas de acessibilidade. Se identificar preocupações ou melhorias, marque **@copilot** em um comentário para solicitar alterações, como fez nos PRs anteriores.

## Exercício opcional — continuar delegando

O cloud agent funciona melhor quando você pode entregar itens reais do backlog e voltar a atenção para outro trabalho. Para criar esse hábito, registre mais algumas issues no repositório e atribua-as ao Copilot. Algumas ideias:

- Criar um formulário de interesse de apoiadores na página de detalhes do jogo.
- Implementar paginação na lista de jogos.
- Adicionar validação de entrada e tratamento de erros aos helpers da camada de dados.

## Resumo

Você concluiu o conjunto do Cloud agent. Ao longo destas lições, você:

- **Inspecionou os arquivos de instruções personalizados fornecidos por este repositório** para observar seus efeitos na saída do cloud agent.
- **Atribuiu issues ao Copilot cloud agent** e acompanhou a preparação do ambiente, o planejamento e a execução assíncrona.
- **Criou e usou um agente personalizado** para acessibilidade, adicionando os modos de alto contraste e claro.
- **Usou a página de agentes do Copilot como Mission Control** para monitorar e orientar a sessão de acessibilidade em andamento.
- **Revisou e iterou sobre os pull requests do cloud agent**, marcando `@copilot` para solicitar alterações e aprovando workflows.

## Revisão e próximos passos

Você concluiu o conjunto do Copilot cloud agent. Se quiser continuar explorando, os outros conjuntos complementam o que você praticou aqui:

- 🖥️ **[Conjunto do VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração MCP diretamente no IDE.
- 💻 **[Conjunto do CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills de agente, um agente personalizado de QA, Playwright MCP, Agent Merge e uma ponte opcional `/delegate` ao cloud agent.

Em seu próprio repositório, experimente estas ideias:

- Atribuir uma issue de refatoração ou cobertura de testes ao cloud agent.
- Criar um agente personalizado para outro domínio.
- Configurar `copilot-setup-steps.yml` para uma stack diferente.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas para o workflow de configuração do cloud agent][cloud-agent-best-practices]
- [Configurar o firewall do Copilot cloud agent][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
