---
title: "Exercício 1 - Instruções personalizadas (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Copilot cloud agent →][next-lesson]

O contexto é fundamental ao trabalhar com IA generativa. Quando uma tarefa precisa ser realizada de uma determinada maneira — ou há informações gerais que o Copilot deveria conhecer — você precisa garantir que esse contexto esteja acessível. Os [arquivos de instruções][instruction-files] são a forma de fornecer essa orientação, para que o Copilot entenda não apenas *o que* você quer, mas *como* você quer que seja feito.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo de caminho;
- adicionar um novo padrão em todo o repositório a `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos conjuntos do VS Code e do CLI, você não executará um prompt de *antes/depois* aqui — o Copilot cloud agent trabalha de forma assíncrona em issues do GitHub, então o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções mais adiante neste conjunto, ao revisar os pull requests gerados pelo cloud agent.

## Arquivos de instruções

### Cenário

Como em qualquer boa empresa de desenvolvimento, a Tailspin Toys mantém um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- A camada de dados sempre precisa de testes unitários.
- A interface deve usar o modo escuro e ter uma aparência moderna.
- A documentação deve ser adicionada ao código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo explicando o que o arquivo faz.

Ao usar arquivos de instruções, você garantirá que o Copilot tenha as informações corretas para executar as tarefas alinhadas às práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele entenda melhor seu estilo de programação e seus requisitos. Esse recurso ajuda a gerar sugestões e trechos de código mais relevantes. Você pode criar instruções para todo o repositório ou para tipos de arquivo específicos, fornecendo contexto por tarefa.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot para **cada** solicitação feita no repositório. Ele deve conter informações sobre o projeto relevantes para a maioria das solicitações de chat ou CLI.
- Arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivo específicos. Eles podem fornecer diretrizes para linguagens como TypeScript ou Astro, ou para tarefas como criar um componente de interface ou um novo conjunto de testes unitários.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados apenas para geração de código no Copilot Chat — não para conclusões de código ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o Copilot cloud agent usam os arquivos de instruções do repositório e os arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> Por fim, o Copilot [dá suporte a arquivos de instruções usando outros padrões][custom-instructions-support], incluindo AGENTS.md e CLAUDE.md.

### Melhores práticas para gerenciar arquivos de instruções

Uma conversa completa sobre como criar arquivos de instruções está além do escopo deste workshop. Contudo, os exemplos fornecidos no projeto demonstram uma abordagem representativa:

- Mantenha as instruções em `copilot-instructions.md` voltadas à orientação do projeto, como descrição do que está sendo desenvolvido, estrutura do projeto e padrões globais de código.
- Use arquivos `*.instructions.md` para instruções específicas de tipo de arquivo ou tarefa — testes unitários, componentes Astro, camada de dados etc.
- Use linguagem natural. Torne as orientações claras e forneça exemplos do que deve e não deve ser feito.

Não existe uma única maneira correta de criar instruções, assim como não existe uma única maneira correta de usar IA. Você encontrará a abordagem ideal por meio da experimentação.

> [!TIP]
> Todo projeto que usa GitHub Copilot deve ter uma boa coleção de arquivos de instruções. Ao explorar os arquivos deste projeto, você encontrará instruções para muitas tarefas, incluindo [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada interface expõe esse recurso de maneira diferente — por exemplo, **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI.
>
> Está procurando templates ou um ponto de partida? Explore o [awesome-copilot][awesome-copilot], um repositório cheio de arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções personalizadas deste projeto

Reserve um momento para ler os arquivos de instruções fornecidos pelo repositório — há um `copilot-instructions.md` central e uma coleção de arquivos `*.instructions.md` para diferentes tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo, observando a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe a orientação aninhada para **GitHub Actions Workflows**. Elas se aplicam a todas as interações com o Copilot.
3. Abra a pasta `.github/instructions` e navegue pelos arquivos. Observe que existem instruções para arquivos Astro, a camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele delimita as instruções a um glob relativo à raiz do repositório. Aqui, qualquer arquivo de teste TypeScript, como `**/*.test.ts`, será correspondente.
5. Observe as instruções específicas para criar testes unitários neste projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o final. Observe os links para outros arquivos de instruções, como `unit-tests.instructions.md`, e para arquivos existentes do projeto.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no próprio código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Adicionar um novo padrão ao repositório

O próximo passo é a única edição que você fará aqui: adicionar uma regra em todo o projeto indicando que a documentação deve ficar no código como comentários TSDoc e um cabeçalho de arquivo. O cloud agent usará essa orientação ao trabalhar nas issues atribuídas a ele neste conjunto.

Antes de editar, configure uma branch (o cloud agent lerá suas instruções a partir da branch definida pela issue, mas você também pode confirmar suas alterações corretamente):

1. No terminal do codespace, crie e alterne para uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como destacado antes, `.github/copilot-instructions.md` foi criado para fornecer informações de nível do projeto ao Copilot. Vamos documentar os padrões de programação para melhorar as sugestões.

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, que deve estar perto da linha 27.
3. Adicione as linhas Markdown a seguir imediatamente abaixo dos padrões existentes para orientar o Copilot a adicionar comentários TSDoc e cabeçalhos:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Assim como vimos na lição anterior, arquivos de instruções podem ser criados no nível do repositório (`.github/copilot-instructions.md`) para orientação global ou como arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas.

## Confirmar, enviar e mesclar a atualização das instruções

O cloud agent lê os arquivos de instruções a partir da branch definida pela issue. Ao atribuir uma issue ao Copilot no próximo exercício, o Copilot partirá da `main`; portanto, suas alterações devem chegar à `main`.

1. Prepare e confirme:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request de `custom-instructions-cloud` para `main` em github.com e mescle-o. Depois disso, o cloud agent lerá essas instruções ao trabalhar nas issues atribuídas no próximo exercício.

> [!TIP]
> Se preferir trabalhar diretamente na `main` neste workshop, pode ignorar a branch e confirmar diretamente na `main`.

## Resumo e próximos passos

Você explorou como o Copilot recebe contexto de arquivos de instruções neste projeto e adicionou um novo padrão global a `.github/copilot-instructions.md`. Você verá esse padrão aplicado nos pull requests gerados pelo cloud agent nas próximas lições.

Em seguida, você [atribuirá sua primeira issue ao Copilot cloud agent][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — coleção de instruções, agentes personalizados e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
