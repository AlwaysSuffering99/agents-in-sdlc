---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: pré-requisitos][previous-lesson] · [Próxima lição: modo de agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] fornecem ao Copilot contexto sobre como gerar código, incluindo convenções e padrões do projeto.

Neste exercício, você vai:

- explorar como o contexto do projeto, as diretrizes de código e os padrões de documentação chegam ao Copilot.
- gerar o primeiro recorte de dados dos filtros com as instruções atuais.
- adicionar um padrão global a `.github/copilot-instructions.md`.
- repetir o prompt e observar como o código gerado segue o novo padrão.
- confirmar as instruções e o recorte de filtros em `main`.

> [!CAUTION]
> O código gerado pode não seguir todos os padrões definidos, pois o Copilot é não determinístico. O objetivo é observar a tendência depois da atualização das instruções, não obter resultados idênticos.

## Arquivos de instruções

### Cenário

A Tailspin Toys exige testes unitários para a camada de dados, um modo escuro com aparência moderna, comentários TSDoc no código e um bloco de comentários no início de cada arquivo explicando sua finalidade.

### Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências ao Copilot. Você pode especificar convenções de código, bibliotecas e os tipos de comentários desejados, para todo o repositório ou para arquivos e tarefas específicos.

- `.github/copilot-instructions.md` é enviado ao Copilot em **todas** as solicitações do repositório e deve conter contexto geral, como a pilha de tecnologia, a finalidade do projeto e práticas recomendadas.
- `.github/instructions/*.instructions.md` fornece orientações para tipos de arquivo ou tarefas específicas.

> [!NOTE]
> No IDE, os arquivos de instruções afetam a geração de código no Copilot Chat, não as conclusões de código ou sugestões de próxima edição. O Copilot Chat, o Copilot CLI e o agente de nuvem também usam arquivos `*.instructions.md` com frontmatter `applyTo`. Há suporte para outros formatos, como AGENTS.md e CLAUDE.md.

### Práticas recomendadas para instruções

Mantenha `copilot-instructions.md` focado nas informações globais do projeto. Use arquivos `*.instructions.md` para tarefas ou tipos de arquivo específicos. Escreva instruções claras, em linguagem natural, e inclua exemplos.

> [!TIP]
> O projeto inclui instruções para [atualizações de interface][ui-instructions] e [Astro][astro-instructions]. O Copilot também pode gerar instruções; no VS Code, use **Configure Chat → Generate Agent Instructions**; no Copilot CLI, use `/init`. Para modelos, consulte [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções deste projeto

1. Abra `.github/copilot-instructions.md` e examine seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**, incluindo a orientação **GitHub Actions Workflows**.
2. Examine `.github/instructions`, que contém instruções para Astro, a camada de dados Drizzle, testes e outros tópicos.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`, que define um glob relativo à raiz do repositório, como `**/*.test.ts`.
4. Leia as instruções para criar testes unitários.
5. Abra `.github/instructions/drizzle.instructions.md` e examine os links para instruções e exemplos do projeto.

> [!NOTE]
> A seção **Code formatting requirements** ainda não exige documentação no código. Você adicionará comentários TSDoc e cabeçalhos de arquivo mais adiante.

## Crie uma branch para as alterações

1. Volte ao Codespace e abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Crie uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Use o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abra o Copilot Chat**
>
> No Codespace, abra o painel Copilot Chat e selecione **New Chat**. O modo e o modelo variam conforme o exercício; as etapas indicam as opções necessárias.

1. Feche as abas do editor que não são necessárias e abra `src/lib/publishers.ts`.
2. No seletor de agentes da visualização Chat, selecione **Agent**.
3. Envie este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. O Copilot explorará o projeto e poderá alterar o arquivo auxiliar e os testes. Observe que a função recebe um cliente `db` e retorna uma matriz tipada, seguindo `.github/instructions/drizzle.instructions.md`.
5. Observe se a proposta não inclui comentários TSDoc nem cabeçalho de arquivo.

Uma função auxiliar proposta deverá receber um cliente `db` como primeiro argumento e retornar uma matriz de editoras tipada. Essa convenção vem de `.github/instructions/drizzle.instructions.md`, aplicada a `src/lib/*.ts`.

> [!CAUTION]
> Como o Copilot é probabilístico, talvez ele adicione comentários mesmo sem a instrução explícita. Tudo bem: o objetivo é observar a consistência depois da atualização.

## Adicione um padrão ao repositório

1. Reabra `.github/copilot-instructions.md` e localize a seção **Code formatting requirements**, próxima da linha 27.
2. Abaixo dos padrões existentes, adicione:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. Salve o arquivo.

> [!TIP]
> As instruções do repositório são adequadas para padrões globais; use arquivos `*.instructions.md` para linguagens, tipos de arquivo e tarefas específicas.

## Repita o prompt e observe a alteração

1. No Copilot Chat, selecione **New Chat** e volte a abrir `src/lib/publishers.ts`.
2. Envie o mesmo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

3. Observe que o arquivo proposto começa com um comentário semelhante a este:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

4. Observe que a função proposta inclui um comentário TSDoc semelhante a este:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Você orientou o Copilot a seguir um novo padrão do projeto e a aplicá-lo ao código que será usado no próximo exercício.

## Confirme as instruções e envie a branch

1. Abra um terminal e use `git status` para verificar as instruções e os arquivos auxiliares alterados.
2. No terminal, confirme que as instruções e as alterações do auxiliar estão presentes executando `git status`.
3. Prepare e confirme a atualização das instruções e todos os arquivos alterados pelo Copilot para criar a base do auxiliar:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Se git status mostrar outras alterações relacionadas (por exemplo, testes), adicione esses arquivos também.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Crie e mescle uma pull request

Com a branch publicada, crie uma pull request (PR) associada à issue sobre o padrão de documentação. O Copilot pode localizar a issue, criar a PR e associá-la.

> [!NOTE]
> Este é o primeiro exercício em que o Copilot executa ações no GitHub. O modelo do projeto já conecta as ferramentas do GitHub ao workspace, então não é preciso configurar nada. Na primeira utilização, o VS Code talvez solicite que você entre na sua conta do GitHub.

1. Abra o Copilot Chat no Codespace.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir a visualização Copilot Chat e confirme que **Agent** está selecionado.
3. Peça ao Copilot que localize a issue sobre a atualização dos arquivos de instruções e crie uma PR a partir da branch atual:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Aguarde o Copilot localizar a issue e criar a PR.
5. Quando solicitado, revise os comandos para ações do GitHub e selecione **Allow** conforme apropriado.
6. Depois que a PR for criada, peça ao Copilot que a mescle em `main` e atualize seu repositório local:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Quando solicitado, revise e autorize as ações do GitHub e os comandos do shell.

Você criou e mesclou uma pull request com a ajuda do GitHub Copilot.

## Resumo e próxima etapa

Você observou o código gerado com as instruções existentes, adicionou um padrão global a `.github/copilot-instructions.md`, repetiu o prompt e confirmou a atualização das instruções e a base do auxiliar em `main`. Em seguida, use essas instruções no [modo de agente][next-lesson] para implementar uma funcionalidade.

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [Dicas para escrever instruções melhores para o Copilot][copilot-instructions-five-tips]
- [Instruções pessoais para o GitHub Copilot][personal-instructions]
- [Awesome Copilot — coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
