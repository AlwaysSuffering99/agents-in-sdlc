---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot são assistentes de IA especializados em tarefas ou domínios do fluxo de desenvolvimento. Ao defini-los em arquivos Markdown na pasta `.github/agents`, você fornece instruções focadas, práticas recomendadas, padrões de código e conhecimento de domínio. As equipes podem codificar sua experiência em agentes reutilizáveis, como um agente de acessibilidade que aplica as diretrizes [WCAG][wcag], um agente de segurança ou um agente de testes.

Cada agente personalizado é definido em um arquivo Markdown na pasta `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. O arquivo inclui frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento e as instruções do agente.

### Agentes personalizados e skills de agente

Agentes personalizados e [skills de agente][agent-skills-concept] têm algumas semelhanças: ambos são definidos principalmente em arquivos Markdown e orientam uma IA a executar tarefas. A distinção mais simples é: o **agente personalizado** é quem executa o trabalho; as **skills** são as ferramentas. Os agentes têm uma janela de contexto própria e podem orquestrar skills ou outros agentes. Neste laboratório, o agente de acessibilidade revisará e atualizará o site conforme as diretrizes e poderá usar skills para executar fluxos de PR ou administrar testes.

> [!NOTE]
> Não há uma única maneira correta de criar um agente personalizado. Teste e itere para encontrar o que funciona melhor nos seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys quer tornar sua plataforma acessível a todas as pessoas, independentemente de suas capacidades ou preferências visuais. Comentários de usuários indicaram que o tema escuro atual é difícil de ler devido ao baixo contraste entre texto e plano de fundo. A equipe de design solicitou um modo de alto contraste que as pessoas possam ativar e desativar.

Neste exercício, você vai revisar um agente personalizado de acessibilidade e usá-lo no Copilot Chat para implementar o modo de alto contraste.

## Revise o agente personalizado de acessibilidade

O agente de acessibilidade já foi criado. Volte ao Codespace e crie uma branch separada para esse trabalho:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` são obrigatórios no frontmatter dos agentes personalizados.

3. Examine as responsabilidades, as práticas de acessibilidade, os exemplos de HTML, CSS e JavaScript e os erros comuns.

## Use o agente personalizado no Copilot Chat

O VS Code mostra os agentes personalizados de `.github/agents` no seletor de agentes do Copilot Chat. Você pode selecionar um agente para usar suas instruções e ferramentas na sessão.

> [!TIP]
> **Abra o Copilot Chat**
>
> Volte ao Codespace, abra o painel Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam conforme o exercício; cada etapa indica as opções aplicáveis.

1. No seletor de agentes da visualização Chat, selecione **Agent**, se ainda não estiver selecionado.
2. Abra o seletor de agentes na parte inferior da visualização Chat.
3. Selecione **Accessibility agent**.
4. Envie este prompt:

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. O Copilot Chat explorará o código, proporá alterações e editará os arquivos do projeto. Cada edição aparecerá na conversa com o caminho e um diff para revisão.
6. Observe o indicador **Files changed**, que mostra os arquivos modificados pelo agente.

> [!NOTE]
> O processo pode levar alguns minutos. O Copilot fará alterações reais no repositório, inclusive em componentes Astro, CSS e testes relacionados.

Você acompanhará e orientará esse trabalho em andamento no próximo exercício.

## Resumo e próxima etapa

Você explorou agentes personalizados, assistentes especializados que ajudam a codificar a experiência e os padrões da equipe. Em seguida, [acompanhe e oriente o trabalho do agente][next-lesson] e adicione um controle de modo claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]
- [Agentes personalizados do awesome-copilot][awesome-copilot-agents]

---

| [← Lição anterior: teste sua funcionalidade com o servidor MCP do Playwright][previous-lesson] | [Próxima lição: monitoramento e gerenciamento de agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
