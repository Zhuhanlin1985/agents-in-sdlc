---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo agente →][next-lesson]

O contexto é fundamental ao trabalhar com IA generativa. Quando uma tarefa precisa ser realizada de uma determinada maneira — ou há informações gerais que o Copilot deveria conhecer — é necessário disponibilizar esse contexto. Uma das principais formas é usar [arquivos de instruções][instruction-files], que fornecem orientações sobre a geração de código.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo de caminho;
- gerar o primeiro bloco de dados para filtragem, com as instruções atuais;
- adicionar um novo padrão global a `.github/copilot-instructions.md`;
- executar novamente o mesmo prompt e observar o código gerar conforme o novo padrão;
- confirmar a atualização das instruções e o bloco de filtragem na `main` para que o próximo exercício possa usar a orientação atualizada.

> [!CAUTION]
> O código gerado pode divergir de parte dos padrões definidos. O Copilot é probabilístico. O objetivo é observar a tendência de alteração após atualizar as instruções, não obter uma correspondência caráter por caráter.

## Arquivos de instruções

### Cenário

Como em qualquer boa empresa de desenvolvimento, a Tailspin Toys mantém um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- A camada de dados sempre precisa de testes unitários.
- A interface deve usar o modo escuro e ter uma aparência moderna.
- A documentação deve ser adicionada ao código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo explicando o que ele faz.

Ao usar arquivos de instruções, você garante que o Copilot tenha as informações corretas para executar as tarefas alinhadas a essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele entenda melhor seu estilo de programação e seus requisitos. Esse recurso ajuda a gerar sugestões e trechos de código mais relevantes. Você pode especificar convenções de programação, bibliotecas e até os tipos de comentários que prefere incluir.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot para **cada** solicitação feita no repositório. Ele deve conter informações de nível do projeto relevantes para a maioria das solicitações.
- Arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivo específicos. Eles podem fornecer diretrizes para linguagens como TypeScript ou Astro ou para tarefas como criar componentes de interface e novos testes.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados apenas para geração de código no Copilot Chat — não para code completions ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o Copilot cloud agent usam tanto os arquivos do repositório quanto os arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> O Copilot também [dá suporte a arquivos de instruções de outros padrões][custom-instructions-support], incluindo AGENTS.md e CLAUDE.md.

### Melhores práticas para gerenciar arquivos de instruções

Uma conversa completa sobre a criação de arquivos de instruções está além do escopo deste workshop. Os exemplos do projeto representam uma abordagem prática:

- Mantenha `copilot-instructions.md` focado em orientação do projeto: descrição do que está sendo desenvolvido, estrutura do projeto e padrões globais.
- Use arquivos `*.instructions.md` para tarefas ou tipos de arquivo específicos.
- Use linguagem natural, mantenha as orientações claras e forneça exemplos do que deve e não deve ser feito.

Não existe uma única forma correta de criar instruções. Você encontrará a melhor abordagem por experimentação.

> [!TIP]
> Todo projeto que usa GitHub Copilot deve ter uma boa coleção de arquivos de instruções. Ao explorar os arquivos deste projeto, observe que há instruções para [atualizações de interface][ui-instructions] e [Astro][astro-instructions].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções deste projeto

Reserve um momento para ler os arquivos de instruções fornecidos pelo repositório. Há um `copilot-instructions.md` central e uma coleção de arquivos `*.instructions.md` para várias tarefas.

1. Abra `.github/copilot-instructions.md`.
2. Observe a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra a pasta `.github/instructions`. Observe instruções para arquivos Astro, camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele delimita quais arquivos recebem as instruções.
5. Leia as instruções específicas para criar testes unitários.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o final. Observe os links para outros arquivos de instruções e para arquivos existentes no projeto.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código, mas ainda não exige documentação no próprio código.

## Criar uma branch para suas alterações

1. Volte ao codespace do exercício anterior.
2. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie e alterne para uma nova branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abrir o Copilot Chat**
>
> Antes de iniciar os exercícios abaixo, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

Para observar o efeito das instruções personalizadas, primeiro envie um prompt com o arquivo atual. Depois, atualize-o e reenvie o mesmo prompt para observar a diferença.

1. Feche abas abertas no editor para que o Copilot receba somente o contexto necessário.
2. Abra `src/lib/publishers.ts` para que o Copilot saiba onde o helper deve ficar.
3. Selecione **Agent** no seletor de agentes da visualização do Chat.
4. Envie o seguinte prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e aplicará as atualizações de arquivo.
6. Observe que o helper usa uma função tipada que recebe um cliente `db` como primeiro argumento e retorna uma matriz tipada de editoras — isso vem das convenções de camada de dados em `.github/instructions/drizzle.instructions.md`.
7. Observe que o código proposto não inclui comentários TSDoc nem um cabeçalho no arquivo.

> [!CAUTION]
> Como o Copilot é probabilístico, pode adicionar comentários TSDoc mesmo sem a instrução. Nesse caso, a melhoria de consistência após a atualização ainda é o ponto central.

## Adicionar um novo padrão ao repositório

Como destacado anteriormente, `.github/copilot-instructions.md` fornece informações de nível do projeto ao Copilot. Vamos documentar os padrões de código para melhorar as sugestões.

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements** perto da linha 27.
3. Adicione as linhas Markdown abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Arquivos de instruções podem ser criados no nível do repositório para orientação global ou como arquivos `*.instructions.md` para linguagens e tipos de arquivo específicos.

## Executar novamente o prompt e observar a alteração

1. Volte ao Copilot Chat e selecione **New Chat** para limpar o contexto.
2. Abra novamente `src/lib/publishers.ts`.
3. Envie o **mesmo prompt** de antes:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observe que o arquivo proposto agora começa com um bloco de comentários semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observe que a função agora inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Você orientou o Copilot a seguir um novo padrão e aplicá-lo a código real que será usado no próximo exercício.

## Confirmar as instruções e enviar a branch

Os arquivos de instruções são ativos gerenciados pelo controle de versão como qualquer outro item.

1. Abra uma nova janela de terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Confirme as alterações:

   ```bash
   git status
   ```

3. Prepare e confirme as alterações:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e mesclar um pull request

Com a branch enviada, vamos criar um pull request associado à issue de atualização de instruções.

1. Abra o Copilot Chat no codespace.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) e confirme que **Agent** está selecionado.
3. Peça ao Copilot que encontre a issue e crie o PR:

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. O Copilot localizará a issue e criará o PR.
5. Depois que o PR for criado, peça ao Copilot que o mescle e retorne à branch `main`:

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

Você criou e mesclou um pull request com a ajuda do GitHub Copilot!

## Resumo e próximos passos

Você explorou como o Copilot recebe contexto de arquivos de instruções e usou o Copilot Chat no VS Code para:

- enviar um prompt e observar o resultado com as instruções existentes;
- adicionar um novo padrão global a `.github/copilot-instructions.md`;
- executar o mesmo prompt e observar o código adotar o novo padrão;
- confirmar as instruções e o helper de editoras na `main`.

Em seguida, você aplicará essas instruções no [modo agente][next-lesson] enquanto o Copilot adiciona uma nova funcionalidade ao projeto.

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para Copilot][copilot-instructions-five-tips]
- [Instruções personalizadas para GitHub Copilot][personal-instructions]
- [Awesome Copilot — coleção de arquivos de instruções e recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
