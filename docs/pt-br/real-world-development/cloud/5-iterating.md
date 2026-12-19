---
title: "Exercício 5: Iteração no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: gerenciamento de agentes][previous-lesson] |
|:--|

## Revise o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em tarefas para melhorar a experiência e adicionar funcionalidades. Pediu ao Copilot que documentasse o código, desenvolvesse a funcionalidade de jogos relacionados e implementasse recursos de acessibilidade, incluindo controles de alto contraste e modo claro. Agora, revise as alterações e, se necessário, envie comentários para que o Copilot aprimore o trabalho.

### Cenário

Os fundamentos de desenvolvimento de software e DevOps não mudam com a IA generativa. Revise o código gerado e siga o processo DevOps habitual. Vamos analisar as sugestões do Copilot para a documentação, os jogos relacionados e os recursos de acessibilidade antes de habilitar a revisão pela equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente executa tarefas de forma assíncrona e sem supervisão, há restrições de segurança:

- O Copilot tem acesso de leitura ao repositório e acesso de escrita **somente** à branch usada para o trabalho.
- O agente de nuvem é executado no GitHub Actions, em um ambiente separado e temporário.
- Os fluxos de trabalho do GitHub Actions precisam da aprovação de uma pessoa antes de serem executados.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), inclusive para servidores MCP.

## Revise a documentação gerada

1. No repositório, abra **Pull Requests** e a PR referente à documentação criada pelo Copilot.

> [!NOTE]
> A PR pode mostrar um aviso de que o firewall bloqueou o GitHub Copilot. Isso é esperado, pois o acesso a recursos externos, incluindo servidores MCP, é limitado por padrão. Você pode [personalizar ou desativar o firewall do agente de nuvem][agent-firewall].

2. Se ela ainda estiver marcada como **[WIP]**, aguarde a conclusão do trabalho.
3. Selecione **Files changed** e revise os comentários TSDoc, as convenções TypeScript e os cabeçalhos de arquivo.

    ![Aba Files changed da pull request](../../../_images/shared-pr-files-changed.png)

4. Volte à aba **Conversation**. Se os fluxos estiverem aguardando aprovação, selecione **Approve and run workflows** e aguarde as verificações do projeto.
5. Se o Copilot ainda estiver trabalhando, aguarde a conclusão e, depois, confirme que as verificações do projeto passaram.

    ![Opção Approve and run workflows](../../../_images/shared-approve-workflows.png)

6. Para solicitar alterações, adicione um comentário na PR ou em uma linha do código, mencione **@copilot** e peça a atualização. Por exemplo, solicite cabeçalhos de arquivo, comentários TSDoc ou um README da estrutura Astro.
7. Selecione **View Session** para acompanhar a nova sessão. Quando terminar, revise o novo commit e as alterações.

Itere até ficar satisfeito. Depois, marque a PR como pronta para revisão e mescle-a conforme o processo da equipe.

## Revise a funcionalidade de jogos relacionados

1. Abra a PR que mostra jogos relacionados na página de detalhes.
2. Revise **Files changed** e, depois, retorne à aba **Conversation**.
3. Aprove os fluxos de trabalho quando necessário e aguarde as verificações.
4. Se os fluxos estiverem aguardando aprovação, selecione **Approve and run workflows**. Aguarde as verificações do projeto para o aplicativo Astro.
5. Opcionalmente, teste manualmente a funcionalidade em um Codespace:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Substitua `<branch-name>` pela branch criada pelo Copilot, por exemplo, `copilot/fix-8`. Depois, inicie o aplicativo e teste os jogos relacionados no navegador. Você também pode solicitar alterações na PR, por exemplo, para ajustar a quantidade de jogos relacionados ou adicionar comentários TSDoc e cabeçalhos de arquivo.

## Revise os recursos de acessibilidade

1. Abra a PR referente ao modo de alto contraste.
2. Revise a implementação dos controles de tema, a persistência no armazenamento local, o CSS e os atributos de acessibilidade, como rótulos ARIA e navegação por teclado.
3. Aprove os fluxos de trabalho quando necessário e aguarde as verificações.
4. Confirme se a implementação inclui controles para alternar entre os modos, persiste as preferências da pessoa usuária no armazenamento local e oferece suporte à navegação por teclado.
5. Opcionalmente, faça checkout da branch no Codespace e teste os controles de alto contraste e modo claro no navegador, inclusive após recarregar a página.

Se notar problemas de acessibilidade, mencione **@copilot** em um comentário e solicite atualizações.

## Exercício opcional — continue delegando

Crie outras issues para o agente de nuvem. Algumas ideias:

- Criar um formulário para demonstrar interesse em um jogo.
- Implementar paginação na lista de jogos.
- Adicionar validação de entrada e tratamento de erros aos auxiliares de acesso a dados.

## Resumo

Você concluiu o percurso do agente de nuvem. Você examinou instruções personalizadas, atribuiu issues ao agente e acompanhou a configuração e a execução assíncronas. Também criou um agente personalizado de acessibilidade, monitorou e orientou a sessão e revisou e iterou nas pull requests.

## Revisão e próximas etapas

Se quiser continuar explorando, os outros percursos complementam o que você praticou:

- 🖥️ **[Percurso do VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração com MCP no IDE.
- 💻 **[Percurso da CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills, um agente de QA, Playwright MCP, Agent Merge e delegação opcional ao agente de nuvem.

No próprio repositório, atribua uma issue de refatoração ou cobertura de testes ao agente, crie um agente personalizado para outro domínio ou configure `copilot-setup-steps.yml` para outra pilha.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para configurar o agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: gerenciamento de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
