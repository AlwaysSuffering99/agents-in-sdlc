---
title: "Exercício 4 - Monitoramento e gerenciamento de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você atribuiu três tarefas ao agente de nuvem do Copilot para melhorar a experiência e adicionar funcionalidades. Embora o agente trabalhe de forma assíncrona e autônoma, ainda é importante acompanhar essas tarefas.

Há várias ferramentas para gerenciar as tarefas atribuídas ao agente de nuvem, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse painel de controle, você vê as tarefas com pull requests abertas, examina as operações executadas e orienta sessões em andamento.

Nesta lição, você vai:

- explorar a página de agentes para acompanhar as tarefas do agente de nuvem.
- orientar uma sessão em andamento e solicitar funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a implementação do modo de alto contraste, a equipe percebeu que também seria útil adicionar um modo claro. Como o agente já estava atualizando o estilo do site e adicionando controles de tema, você orientará o trabalho para incluir o modo claro.

## Revise as tarefas do agente de nuvem

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Examine as tarefas nas áreas principal e lateral. Você deverá ver tarefas como documentar o código, gerar APIs para modificar jogos e adicionar o modo de alto contraste.
3. Selecione uma tarefa em andamento e revise as operações do Copilot, que podem incluir a clonagem do código, a preparação do ambiente, a configuração de servidores MCP e outras etapas.

> [!NOTE]
> As etapas mostradas variam conforme o estado do trabalho do Copilot e a abordagem escolhida.

4. Observe também o painel de pull request à direita, que mostra a PR e os arquivos alterados.

## Oriente o agente de nuvem

Agora, peça ao Copilot que adicione também um controle de modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão referente ao modo de alto contraste. O título exato depende do nome escolhido pelo Copilot e do estado do trabalho.

    ![Sessão de acessibilidade no painel de controle](../../../_images/ex6-accessibility-session.png)

2. Aguarde até que o Copilot conclua a configuração e comece a trabalhar.
3. Na caixa de diálogo **Steer active session while Copilot is working**, envie este prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Tarefa do agente de nuvem com a caixa de diálogo de orientação destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot confirma a solicitação e a incorpora ao trabalho.

## Deixe o Copilot trabalhar

O Copilot incorporará a nova solicitação ao fluxo depois de concluir a etapa em andamento. Isso pode levar alguns minutos; aproveite o tempo para refletir sobre o que aprendeu.

## Resumo e próxima etapa

Você explorou a página de agentes do Copilot, o painel central para acompanhar e orientar tarefas do agente de nuvem. Você:

- acompanhou as tarefas do agente de nuvem no painel de controle.
- redirecionou uma sessão em andamento para pedir funcionalidade adicional.

Com o Copilot trabalhando nos recursos de acessibilidade, [vamos iterar nas pull requests que ele criou][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: agentes personalizados][previous-lesson] | [Próxima lição: iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
