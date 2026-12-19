---
title: "Exercício 3 - Teste sua funcionalidade com o servidor MCP do Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: modo de agente][previous-lesson] · [Próxima lição: agentes personalizados →][next-lesson]

Você acabou de desenvolver a funcionalidade de filtros com o modo de agente. Antes de abrir uma pull request, confirme que ela funciona no navegador. Em vez de testar tudo manualmente, conecte o **servidor MCP do Playwright** e peça ao Copilot que use um navegador real. Depois, publique a branch e abra a PR.

Neste exercício, você vai:

- aprender o que é o Model Context Protocol (MCP) e como servidores MCP ampliam as ferramentas do Copilot.
- adicionar o servidor MCP do Playwright ao workspace.
- pedir ao Copilot que teste manualmente os filtros no navegador.
- publicar a branch e abrir uma pull request.

## O que é o Model Context Protocol (MCP)?

O modo de agente fica mais poderoso quando pode acessar ferramentas externas ao editor. O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) é um padrão para agentes se comunicarem com ferramentas e serviços externos. O MCP permite acessar informações atualizadas por meio de recursos e executar ações em seu nome por meio de ferramentas.

![Diagrama do modo de agente e sua interação com o contexto, o LLM e as ferramentas, incluindo ferramentas fornecidas por servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

Um servidor MCP atua como ponte entre o agente de IA e as ferramentas ou serviços externos. Alguns servidores conhecidos:

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)**: oferece APIs para gerenciar repositórios, issues e pull requests.
- **[Servidor MCP do Playwright](https://github.com/microsoft/playwright-mcp)**: oferece automação de navegadores com o Playwright.

O GitHub mantém um [registro de MCP](https://github.com/mcp) para facilitar a descoberta de servidores.

> [!CAUTION]
> Trate os servidores MCP como qualquer dependência. Revise o código-fonte, verifique quem o publicou e considere as implicações de segurança. Use somente servidores confiáveis e tenha cuidado ao conceder acesso a recursos ou operações sensíveis.

## Revise a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis no workspace do VS Code.

1. Abra `.vscode/mcp.json` no Codespace.
2. Confirme que o servidor `github` já está configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

O modelo do projeto inclui essa entrada, que permitiu ao Copilot ler o backlog. Ela usa o [servidor MCP remoto do GitHub][remote-github-mcp-server]; não é preciso instalá-lo localmente. O VS Code conecta-se por HTTP, e você autentica na primeira utilização.

## Adicione o servidor MCP do Playwright

1. Em `.vscode/mcp.json`, adicione uma entrada `playwright` ao lado de `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Salve o arquivo.

Diferentemente do servidor remoto `github`, `playwright` é local: o VS Code o inicia com `npx @playwright/mcp@latest`. O sinalizador `--headless` executa o navegador sem uma janela visível, necessário em um Codespace sem ambiente gráfico.

> [!NOTE]
> O projeto já usa o Playwright nos testes de ponta a ponta. Se o Copilot informar que falta um navegador, peça que execute `npx playwright install chromium` e tente novamente.

## Inicie e confie no servidor

O VS Code inicia servidores MCP sob demanda, quando o Copilot precisa das ferramentas. Ele pedirá que você confirme se confia no servidor.

1. Em `.vscode/mcp.json`, selecione **Start** acima da entrada `playwright` para iniciar o servidor e confirmar a configuração.
2. Se o VS Code solicitar confirmação de confiança, revise a configuração e autorize o servidor.

Essa etapa é opcional: se você ignorá-la, o VS Code iniciará o servidor e solicitará confiança quando o Copilot usar as ferramentas.

## Teste os filtros

O servidor MCP do Playwright dá ao Copilot acesso a um navegador real. Ele pode abrir uma página, navegar, aplicar filtros, ler os resultados e apresentar um resumo. O servidor usa a [árvore de acessibilidade][playwright-mcp-server] da página em vez de capturas de tela, portanto a verificação funcional também ajuda a conferir os elementos rotulados.

Com o servidor conectado e o aplicativo em execução, envie:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot abrirá o navegador pelo servidor MCP do Playwright, percorrerá as etapas e apresentará os resultados. Compare o relatório com os critérios de aceitação da issue. Se houver problemas, faça perguntas ou peça correções antes de abrir a PR.

> [!NOTE]
> O aplicativo precisa estar em execução em `http://localhost:4321`. Se o servidor de desenvolvimento tiver sido parado, inicie-o antes de enviar o prompt. Na primeira utilização, o Playwright MCP pode precisar baixar um navegador; se isso acontecer, peça ao Copilot que execute `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publique a branch e crie uma pull request

1. Abra **Source Control** no Codespace e revise as alterações feitas pelo Copilot.
2. Prepare as alterações com o ícone **+**.
3. Gere uma mensagem de commit com o botão **Sparkle**.
4. Selecione **Publish** para enviar a branch `filtering-vscode` ao repositório.

## Crie a pull request

1. No painel Copilot Chat, selecione **New Chat**.
2. Confirme que **Agent** está selecionado para permitir o uso das ferramentas do GitHub.
3. Envie este prompt:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecione **Continue** quando necessário para permitir que o Copilot reúna informações e execute ações. Na primeira utilização de uma ferramenta do GitHub, talvez seja necessário autenticar.
5. Revise a PR aberta pelo Copilot, mas **não a mescle ainda**.

## Resumo e próxima etapa

Você aprendeu sobre MCP, adicionou o servidor do Playwright, testou os filtros no navegador e publicou a branch com uma pull request. Em seguida, [crie um agente personalizado][next-lesson] para tarefas focadas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor MCP do Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Registro de MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
