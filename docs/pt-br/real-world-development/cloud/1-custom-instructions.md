---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: pré-requisitos][previous-lesson] · [Próxima lição: agente de nuvem →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisar ser feita de uma maneira específica ou houver informações de contexto que o Copilot deva conhecer, deixe-as acessíveis. Os [arquivos de instruções][instruction-files] fornecem essa orientação para que o Copilot entenda não apenas *o que* você quer, mas também *como* deve fazer o trabalho.

Neste exercício, você vai:

- explorar como o contexto do projeto, as diretrizes de código e os padrões de documentação chegam ao Copilot por meio das instruções do repositório e de arquivos específicos a caminhos.
- adicionar um novo padrão global a `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos percursos de VS Code e CLI, você não executará um prompt antes e depois para comparar os resultados. O agente de nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, então é mais difícil demonstrar o impacto lado a lado. Você verá a influência das instruções mais adiante, ao revisar as pull requests geradas pelo agente.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem diretrizes para as práticas de desenvolvimento:

- A camada de dados sempre precisa de testes unitários.
- A interface deve usar o modo escuro e ter uma aparência moderna.
- O código deve incluir comentários de documentação TSDoc.
- Um bloco de comentários no início de cada arquivo deve descrever sua finalidade.

Os arquivos de instruções garantem que o Copilot receba o contexto necessário para seguir essas práticas.

### Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências ao Copilot. Você pode especificar convenções de código, bibliotecas e os tipos de comentários que prefere. Crie instruções para todo o repositório ou para tipos específicos de arquivo e tarefas.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um arquivo enviado ao Copilot em **todas** as solicitações do repositório. Inclua nele informações gerais, como a pilha de tecnologia, uma visão geral do projeto, práticas recomendadas e orientações globais.
- `.github/instructions/*.instructions.md`, arquivos que podem fornecer diretrizes para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> No IDE, os arquivos de instruções são usados para gerar código no Copilot Chat, não para conclusões de código ou sugestões de próxima edição. O Copilot Chat, o Copilot CLI e o agente de nuvem usam as instruções do repositório e os arquivos `*.instructions.md` com frontmatter `applyTo`. O Copilot também oferece suporte a outros padrões, como AGENTS.md e CLAUDE.md.

### Práticas recomendadas para gerenciar arquivos de instruções

- Mantenha `copilot-instructions.md` focado em orientações do projeto, como descrição, estrutura e padrões globais.
- Use `*.instructions.md` para tipos de arquivo e tarefas específicos, como testes unitários, componentes Astro e camada de dados.
- Use linguagem natural e mantenha as instruções claras, com exemplos do que fazer e do que evitar.

Não há uma única maneira correta de criar arquivos de instruções. Experimente para descobrir o que funciona melhor para o projeto.

> [!TIP]
> Projetos que usam o GitHub Copilot devem ter um conjunto sólido de instruções. Neste projeto, há orientações para [atualizações de interface][ui-instructions] e [Astro][astro-instructions]. O Copilot também pode ajudar a gerar instruções, por exemplo, com **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI. Para modelos, explore o repositório [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções personalizadas deste projeto

Abra os arquivos de instruções no editor ou na interface Web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**, incluindo a orientação aninhada **GitHub Actions Workflows**.
3. Examine a pasta `.github/instructions`, que contém instruções para Astro, a camada de dados Drizzle, testes e outros tópicos.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`, um glob relativo à raiz do repositório. Por exemplo, ele pode corresponder a arquivos TypeScript de teste como `**/*.test.ts`.
5. Observe as instruções para criar testes unitários.
6. Abra `.github/instructions/drizzle.instructions.md` e examine os links para outros arquivos de instruções e arquivos do projeto. Esses links permitem dividir instruções maiores em arquivos reutilizáveis e fornecer exemplos.

> [!NOTE]
> A seção **Code formatting requirements** documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará comentários TSDoc e cabeçalhos de arquivo.

## Adicione um padrão ao repositório

O agente de nuvem lê as instruções da branch para a qual a issue aponta. Faça as alterações em uma branch e mescle-as em `main` para que o agente as use no próximo exercício.

1. No terminal do Codespace, crie e selecione uma branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Reabra `.github/copilot-instructions.md` e localize a seção **Code formatting requirements**, próxima da linha 27.
3. Adicione estas regras para exigir cabeçalhos de arquivo e comentários TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Use as instruções do repositório para padrões globais e arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas.

## Confirme, envie e mescle a atualização das instruções

O agente de nuvem usará as instruções da branch de destino da issue. No próximo exercício, ele criará uma branch com base em `main`; portanto, mescle as instruções em `main`.

1. Prepare e confirme a alteração:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. No github.com, abra uma pull request de `custom-instructions-cloud` para `main` e mescle-a. O agente de nuvem poderá usar as instruções quando receber issues no próximo exercício.

> [!TIP]
> Se preferir trabalhar diretamente em `main`, ignore as etapas da branch e confirme as alterações nessa branch.

## Resumo e próxima etapa

Você explorou como o Copilot usa os arquivos de instruções e adicionou um padrão global a `.github/copilot-instructions.md`. Veja como esse padrão aparece nas pull requests produzidas pelo agente de nuvem nas próximas lições.

Em seguida, [atribua sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [Cinco dicas para escrever instruções melhores para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
