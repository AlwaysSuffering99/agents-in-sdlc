---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: instruções personalizadas][previous-lesson] |
|:--|

Muitas organizações enfrentam dívidas técnicas, como problemas de segurança não resolvidos, código legado que precisa de atualização e solicitações de funcionalidades esquecidas no backlog. O agente de nuvem do GitHub Copilot pode atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir, ele abre uma pull request de rascunho para revisão por uma pessoa desenvolvedora. Assim, é possível delegar tarefas repetitivas e se concentrar em trabalho de maior impacto.

Neste exercício, você explorará como:

- personalizar o ambiente usado para gerar código.
- garantir que as operações sejam executadas com segurança.
- criar issues com escopo claro.
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys quer resolver algumas dívidas técnicas. Primeiro, a equipe quer adicionar comentários TSDoc às funções exportadas do aplicativo. A equipe de design também quer mostrar jogos relacionados na página de detalhes de cada jogo, para que as pessoas continuem navegando. A implementação ainda não precisa estar pronta para produção; a equipe quer usá-la em testes de aceitação da experiência.

Esses trabalhos costumam ser adiados e são bons candidatos para o agente de nuvem, que pode executá-los de forma assíncrona enquanto você trabalha em outras tarefas.

## Apresentação do agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) executa tarefas em segundo plano de forma semelhante a uma pessoa desenvolvedora. Você pode [atribuir uma issue do GitHub ao Copilot][assign-issue]. O Copilot abre uma pull request de rascunho para acompanhar o progresso, configura o ambiente e começa a trabalhar. Você pode consultar a sessão durante a execução ou depois de concluída; quando a solução estiver pronta para revisão, o agente mencionará você na pull request.

## A importância de instruções bem delimitadas

O GitHub Copilot não elimina a necessidade de pensar. Mesmo tarefas aparentemente simples podem ter detalhes complexos. Siga as [práticas recomendadas para definir o escopo de tarefas][cloud-agent-best-practices] e trate o agente como uma pessoa parceira de programação: trabalhe por etapas, aprenda, experimente e adapte o processo.

## Instruções personalizadas neste repositório

As lições anteriores apresentaram instruções personalizadas. Antes de atribuir trabalho ao agente de nuvem, examine os arquivos deste repositório para reconhecer o efeito deles mais adiante.

- `.github/copilot-instructions.md`: examine a seção **Code standards**, especialmente as convenções de TypeScript e os comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observe o frontmatter `applyTo`, que aplica as instruções a arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation`, observe na pull request os comentários TSDoc, as convenções TypeScript e os cabeçalhos de arquivo provenientes dessas instruções.

## Configure o ambiente de desenvolvimento do agente de nuvem

O agente usa [GitHub Actions][github-actions] para configurar o ambiente. Um fluxo especial `.github/workflows/copilot-setup-steps.yml` pode executar etapas antes do início do trabalho e instalar as ferramentas e dependências necessárias. O fluxo já está configurado neste laboratório com Node.js, dependências do projeto, navegadores para testes de ponta a ponta e o banco de dados SQLite migrado e preenchido.

O fluxo contém um job `copilot-setup-steps`, executado pelo GitHub Actions antes do trabalho do agente. O gatilho `workflow_dispatch` permite testá-lo manualmente na aba **Actions** do repositório. A configuração predefinida do laboratório:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração na aba "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Defina as permissões no menor nível necessário para *suas etapas*. O Copilot receberá seu próprio token para as operações dele.
    permissions:
      # Para clonar o repositório durante a configuração, por exemplo, para instalar dependências, você precisará da permissão `contents: read`. Se não clonar o repositório nessas etapas, o Copilot fará isso automaticamente quando elas terminarem.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuração do frontend/aplicativo - Node.js (o aplicativo agora usa Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra e preenche o banco de dados SQLite local para que compilações e testes tenham dados.
      - name: Set up the database
        run: npm run db:setup
```

## Adicione documentação

1. Abra o repositório no github.com em uma nova aba do navegador.
2. Selecione **Issues** e, em seguida, **New issue**.
3. Selecione **Blank issue**, defina o título como `Code lacks documentation` e use esta descrição:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

4. Selecione **Create** para criar a issue. No painel à direita, selecione **Assign to Copilot** para abrir a caixa de atribuição e depois selecione **Assign**.

    ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

5. Selecione a aba **Pull Requests** e abra a PR gerada, cujo título será semelhante a `[WIP]: Code lacks documentation`. Se ela ainda não aparecer, aguarde um ou dois minutos e atualize o navegador.
6. Aguarde a lista de tarefas do Copilot aparecer. Isso pode levar alguns minutos enquanto o agente prepara o ambiente, analisa o projeto e decide como executar a tarefa.
7. Revise as tarefas planejadas. Na linha do tempo da PR, procure a indicação de que o Copilot começou a trabalhar na issue.
8. Selecione **View session** para acompanhar a sessão ao vivo, incluindo a exploração do código, o planejamento e a criação de código. Atualize a janela se o indicador não aparecer.

    ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

O agente pode levar alguns minutos. Enquanto trabalha, você pode atribuir outra tarefa.

## Adicione uma seção de jogos relacionados à página de detalhes

1. Volte ao repositório no github.com.
2. Selecione **Issues** e **New issue**. Crie uma issue em branco com o título `Show related games on the game details page`.
3. Use esta descrição:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. Selecione **Create** para criar a issue. No painel à direita, selecione **Assign to Copilot** para abrir a caixa de atribuição e depois selecione **Assign**.

    ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

O Copilot começará a trabalhar na solicitação. Como o agente de nuvem trabalha de forma semelhante a uma pessoa desenvolvedora, você não precisa acompanhá-lo continuamente; revise o resultado quando estiver pronto.

## Resumo e próxima etapa

Você explorou o agente de nuvem, que pode trabalhar de forma assíncrona em issues para resolver dívidas técnicas, criar funcionalidades ou ajudar a migrar código. Você personalizou o ambiente, examinou as instruções e atribuiu issues ao Copilot. Agora, vamos [criar e usar agentes personalizados][next-lesson]. O agente de nuvem também pode usar servidores MCP e instruções personalizadas.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para configurar o ambiente do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
