---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até mesmo a menor atualização em um aplicativo normalmente exige alterações em vários arquivos e operações como a execução de testes. Como pessoa desenvolvedora, seu fluxo envolve localizar todos os arquivos necessários, fazer alterações, executar testes, depurar problemas, descobrir que deixou um arquivo de fora, fazer outra atualização... a lista continua.

É aqui que entra o modo agente do Copilot.

O modo agente foi criado para atuar de forma mais autônoma no IDE. Ele se comporta de maneira semelhante a uma pessoa desenvolvedora: começa explorando a estrutura do projeto, faz as alterações necessárias, executa tarefas como testes e corrige automaticamente qualquer erro encontrado. Vamos explorar como usar o modo agente para introduzir nova funcionalidade no site.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo agente e o cloud agent foram criados para experiências diferentes. O modo agente realiza tarefas no IDE, permitindo ciclos rápidos de feedback e interação. O cloud agent funciona como uma pessoa parceira de programação, trabalhando de forma assíncrona como integrante da equipe e interagindo por issues e pull requests.

Neste exercício, você aprenderá como:

- o modo agente explora o projeto, identifica arquivos relevantes e realiza alterações coordenadas;
- o GitHub Copilot Agent Mode implementa novas funcionalidades na interface e na camada de dados;
- revisar alterações e testes gerados pelo modo agente antes da fusão no código.

## Cenário

À medida que a lista de jogos cresce, você quer permitir que as pessoas filtrem por categoria e editora. Você já adicionou um helper de editoras no exercício anterior e agora concluirá o restante do trabalho de camada de dados, interface e testes com o modo agente.

## Executar o site da Tailspin Toys

Antes de fazer alterações, vamos explorar o site da Tailspin Toys para entender a funcionalidade atual.

A plataforma permite listar jogos e exibir detalhes sobre eles. É um único aplicativo Astro que gera páginas como HTML estático durante a compilação. As páginas consultam diretamente um banco SQLite local no frontmatter por meio do Drizzle ORM — não há uma API separada nem framework de interface no cliente. Helpers reutilizáveis ficam em `src/lib/`, e a interatividade é adicionada com um `<script>` Astro pequeno e delimitado usando APIs DOM padrão.

### Iniciar o site

1. Volte ao codespace. Você deve estar na `main` após o exercício anterior.
2. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e alterne para uma branch de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Execute:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, você verá uma URL semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se uma caixa de diálogo pedir que você abra `http://localhost:4321`, feche-a selecionando o **x**.

5. Abra o site segurando <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecionando o endereço `http://localhost:4321` no terminal.

### Explorar o site

Os recursos principais incluem:

- **Página inicial**: exibe uma lista de jogos de tabuleiro com títulos, imagens e descrições.
- **Página de detalhes do jogo**: ao selecionar um jogo, você vê mais informações, incluindo título, descrição, editora e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> Antes de iniciar os exercícios abaixo, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

A implementação inicial já funciona, mas queremos adicionar novos recursos. Vamos revisar o backlog. Ao configurar o projeto a partir do template, um backlog de issues foi criado automaticamente — peça ao GitHub Copilot que liste os itens.

1. Selecione **Agent** no seletor de agentes da visualização Chat.
2. Selecione **Claude Sonnet 4.5** entre os modelos disponíveis.

> [!CAUTION]
> Este workshop não indica preferência por um modelo específico. Claude Sonnet 4.5 foi usado durante a criação, mas outros modelos podem produzir sugestões diferentes porque os LLMs são probabilísticos.

3. Envie ao Copilot o seguinte prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando e listar as issues.
5. Revise a lista gerada.

Observe como o Copilot também pode priorizar os itens com base na utilidade para o usuário.

## Revisar arquivos de instruções

Antes de iniciar o agente para gerar código, revise o arquivo de instruções usado para fornecer contexto. Você aproveitará o arquivo de [interface do usuário (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que contém orientações sobre como adicionar funcionalidades ao site.

1. No codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe:
   - visão geral da arquitetura;
   - princípios de design de componentes, testabilidade e acessibilidade;
   - links para instruções específicas de arquivos como Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Arquivos de instruções podem referenciar outros arquivos e arquivos do projeto. Os caminhos são relativos à localização do arquivo de instruções.

## Implementar a funcionalidade de filtragem

Para concluir a filtragem, são necessários pelo menos três grupos de alterações:

- adicionar ou refinar a lógica de filtragem na camada de dados (`src/lib/`);
- adicionar ou atualizar testes do comportamento de filtragem;
- atualizar a página de listagem de jogos para introduzir a interface de filtragem.

Os testes precisam ser executados e passar antes da fusão. O modo agente pode realizar essas tarefas.

1. Continue na conversa atual ou inicie outra selecionando **New Chat**.
2. Selecione **Add Context**, **Instructions** e o arquivo `ui`.
3. Confirme que **Agent** está selecionado.
4. Confirme que **Claude Sonnet 4.5** está selecionado.
5. Peça ao Copilot que implemente a funcionalidade com base na issue correspondente:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot explorar o projeto e localizar os arquivos associados à funcionalidade, incluindo a camada de dados, a interface e os testes. Depois, ele começará a modificar os arquivos e executar testes.

> [!NOTE]
> O Copilot realizará várias tarefas e pode levar alguns minutos. Botões **Keep** e **Undo** podem aparecer no editor. Quando o trabalho terminar, você poderá aceitar ou desfazer todas as alterações.

7. Selecione **Continue** quando solicitado para executar os testes.
8. Pode haver pausas e até falhas temporárias nos testes. Isso é normal: o Copilot alterna entre geração de código e testes até concluir sem detectar erros.
9. Explore o código gerado em busca de possíveis problemas.

> [!CAUTION]
> Sempre revise o código gerado pelo Copilot ou por qualquer ferramenta de IA.

10. Volte ao navegador com o site em execução e explore a nova funcionalidade.
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** no Copilot Chat.

## Resumo e próximos passos

Parabéns! Neste exercício, você explorou o modo agente do GitHub Copilot para adicionar novas funcionalidades ao site da Tailspin Toys e aprendeu como:

- o modo agente implementa funcionalidades na interface e na camada de dados;
- ele explora o projeto e identifica os arquivos relevantes;
- revisar alterações e testes antes da fusão.

Agora vamos [testar sua funcionalidade com o servidor MCP do Playwright][next-lesson] e abrir um pull request.

### Exercício bônus — implementar paginação

À medida que a lista de jogos cresce, será necessário habilitar paginação. Usando o que aprendeu neste exercício, peça ao Copilot que atualize o site:

- siga as melhores práticas e os arquivos de instruções existentes;
- decida como a paginação será implementada e se o usuário poderá escolher o tamanho da página;
- forneça orientação suficiente no prompt;
- itere com o GitHub Copilot, pedindo alterações e fornecendo contexto. Esse é o fluxo normal.

## Recursos

- [Modos Ask, Edit e Agent do Copilot: o que fazem e quando usar][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
