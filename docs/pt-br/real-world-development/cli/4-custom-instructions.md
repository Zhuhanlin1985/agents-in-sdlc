---
title: "Lição 4 - Orientar o Copilot com instruções personalizadas"
description: "Explore instruções do repositório, adicione um padrão de documentação e aplique-o ao código da filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O contexto é fundamental ao trabalhar com IA generativa. Quando uma tarefa precisa ser realizada de uma forma específica, você deseja que essa orientação esteja disponível para o Copilot. Os [arquivos de instruções][instruction-files] descrevem não apenas *o que* você quer que o código faça, mas *como* ele deve ser estruturado. Agora que você criou a filtragem, explorará as instruções usadas pelo Copilot, adicionará um padrão de documentação e o aplicará ao seu código.

Nesta lição, você vai:

- explorar como instruções do repositório e arquivos de instruções com escopo de caminho chegam ao agente.
- atualizar o arquivo de instruções para garantir o cumprimento dos padrões de programação.
- observar o impacto dos arquivos de instruções no código.

## Cenário

Como em qualquer boa empresa de desenvolvimento, a Tailspin Toys mantém um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- Comentários devem explicar a intenção e decisões não óbvias, em vez de repetir o código.
- Funções exportadas em `db/` e `src/lib/` devem documentar sua finalidade, parâmetros e valores de retorno com TSDoc/JSDoc, inclusive o argumento injetável `db`, quando houver.
- Componentes reutilizáveis do Astro devem documentar seus contratos de `Props`, e os comentários devem permanecer atuais quando o código relacionado mudar.
- Orientações existentes de formatação e lint devem ser preservadas.

Ao usar arquivos de instruções, você garantirá que o Copilot tenha as informações corretas para executar as tarefas alinhadas às práticas destacadas.

## Arquivos de instruções

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele entenda melhor seu estilo de programação e seus requisitos. Esse recurso é poderoso e ajuda a orientar o Copilot para sugestões e trechos de código mais relevantes. Você pode especificar convenções de programação, bibliotecas e até os tipos de comentários que prefere incluir. É possível criar instruções para todo o repositório ou para tipos de arquivos específicos, oferecendo contexto para uma tarefa.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo de instruções enviado ao Copilot para **cada** solicitação feita no repositório. Esse arquivo deve conter informações de nível do projeto relevantes para a maioria das solicitações.
- Arquivos `.github/instructions/*.instructions.md`, que fornecem diretrizes para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> Outros formatos de instruções e seu suporte variam conforme o ambiente. Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support] antes de depender de um formato específico.

## Explorar os arquivos de instruções personalizadas deste projeto

Para ajudar, um conjunto de arquivos de instruções já foi incluído no projeto inicial. Vamos explorar o que já existe antes de fazer uma alteração e observar seu efeito.

1. Volte ao Codespace.
2. No editor do Codespaces, não no terminal, abra `.github/copilot-instructions.md`.
3. Explore o arquivo, observando a breve descrição do projeto e suas orientações de programação. Essas instruções se aplicam a cada interação com o Copilot neste repositório.
4. Abra a pasta `.github/instructions` e explore os arquivos. Observe que há instruções para arquivos Astro, a camada de dados Drizzle, testes e muito mais.
5. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob que determina quais arquivos recebem as instruções.
6. Abra `.github/instructions/drizzle.instructions.md` e observe seus links para outros arquivos de instruções e arquivos existentes do projeto. Isso permite dividir conjuntos maiores de instruções em partes reutilizáveis.

## Atualizar arquivos de instruções para corresponder às orientações da equipe

Os arquivos já criados são um bom começo, mas ainda há uma lacuna. Vamos modificar o arquivo central `copilot-instructions.md` para garantir que comentários TSDoc sejam adicionados ao novo código TypeScript.

1. Em `.github/copilot-instructions.md`, localize a seção intitulada **Code formatting guidance**, que deve estar perto da linha 35.
2. Adicione o seguinte como último item:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

O arquivo será salvo automaticamente!

## Usar a orientação atualizada

O Copilot CLI carrega instruções do repositório quando uma conversa começa. Após salvar as instruções atualizadas, saia e retome a conversa de filtragem para que o Copilot comece com a orientação nova sem perder o contexto da funcionalidade.

1. Se a conversa de filtragem ainda estiver aberta, digite `/exit` para fechá-la. O Copilot CLI salva as conversas automaticamente.
2. Na raiz do repositório, na branch `game-filters-cli`, retome a conversa salva:

   ```bash
   copilot --resume
   ```

   Se solicitado, selecione a conversa de filtragem e confirme que a branch `game-filters-cli` está check-out.
3. Peça ao Copilot que aplique a orientação atualizada:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Digite `/diff` e leia os arquivos TypeScript alterados. Observe os novos comentários TSDoc e confirme que eles explicam o código com precisão.

## Resumo e próximos passos

Você explorou como o Copilot CLI recebe contexto de arquivos de instruções e aplicou um novo padrão à sua funcionalidade. Em particular, você:

- explorou como instruções do repositório e arquivos de instruções com escopo de caminho chegam ao agente.
- atualizou o arquivo de instruções para garantir o cumprimento dos padrões de programação.
- observou o impacto dos arquivos de instruções no código.

Em seguida, você [personalizará e executará a skill reutilizável quality-checks][next-lesson] para garantir que lint e testes sejam executados de forma consistente.

## Recursos

- [Adicionar instruções personalizadas ao Copilot CLI][instruction-files]
- [Suporte a instruções personalizadas][custom-instructions-support]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
