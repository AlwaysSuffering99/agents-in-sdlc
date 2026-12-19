---
title: "Exercício 2 - Adicione funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até as atualizações mais simples de um aplicativo podem exigir alterações em vários arquivos e a execução de testes. O modo de agente do Copilot pode explorar a estrutura do projeto, fazer alterações coordenadas, executar tarefas como testes e corrigir problemas encontrados.

> [!NOTE]
> O modo de agente e o agente de nuvem oferecem experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de feedback. O agente de nuvem trabalha de forma assíncrona, interagindo por meio de issues e pull requests.

Neste exercício, você aprenderá como o modo de agente explora o projeto, identifica os arquivos relevantes, implementa funcionalidades na interface e na camada de dados e ajuda a revisar as alterações e os testes.

## Cenário

À medida que a lista de jogos cresce, as pessoas precisam filtrar por categoria e editora. Você já criou um auxiliar para editoras no exercício anterior; agora, concluirá a camada de dados, a interface e os testes com o modo de agente.

## Execute o site Tailspin Toys

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro. Trata-se de um único aplicativo Astro, que renderiza páginas HTML estáticas durante a compilação. As páginas consultam diretamente um banco de dados SQLite local com Drizzle ORM. Os auxiliares reutilizáveis de acesso a dados ficam em `src/lib/`; a interatividade usa pequenos elementos `<script>` do Astro e APIs DOM padrão.

1. Volte ao Codespace e confirme que está na branch `main`.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie uma branch para o trabalho de filtros:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

5. Quando o servidor Astro estiver pronto em `http://localhost:4321`, mantenha <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) pressionada e selecione o endereço no terminal. Em um Codespace, o link local será encaminhado para uma URL privada do Codespaces.
6. Explore a página inicial e selecione um jogo para abrir a página de detalhes.

## Explore o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> No Codespace, abra o painel Copilot Chat e selecione **New Chat**. Os modos e modelos variam conforme o exercício.

1. No seletor de agentes do Chat, selecione **Agent**.
2. Selecione **Claude Sonnet 4.5** na lista de modelos disponíveis.

> [!CAUTION]
> A menção a um modelo não representa uma preferência dos autores. Ele foi usado para criar o workshop e ajudar a manter os resultados consistentes, mas as sugestões podem variar devido à natureza probabilística dos modelos de linguagem.

> [!NOTE]
> O Copilot pode usar um comando MCP diferente, mas ainda deve conseguir concluir a tarefa.

3. Peça ao Copilot para mostrar e priorizar as issues:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando que lista as issues e revise o resultado.

## Revise os arquivos de instruções

Antes de pedir ao agente que gere código, examine `.github/instructions/ui.instructions.md`, que apresenta a arquitetura e as orientações para adicionar funcionalidades.

1. No Codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe a arquitetura, os princípios de projeto de componentes, testabilidade e acessibilidade, e os links para instruções de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Os caminhos dos arquivos de instruções são relativos ao próprio arquivo. Assim, você pode reutilizar orientações e dividir conjuntos complexos em arquivos menores, com exemplos.

## Implemente os filtros

A funcionalidade exige alterações na camada de dados (`src/lib/`), testes do comportamento dos filtros e uma interface para filtrar a lista de jogos.

1. Continue a conversa atual ou inicie uma nova.
2. Selecione **Add Context**, **Instructions** e o arquivo `ui`.
3. Confirme que **Agent** continua selecionado e que o modelo **Claude Sonnet 4.5** está ativo.
4. Peça ao Copilot que implemente a funcionalidade conforme a issue do backlog:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Acompanhe o Copilot enquanto ele explora os arquivos da camada de dados, da interface e dos testes, modifica o código e executa os testes.

> [!NOTE]
> A tarefa pode levar alguns minutos. Durante o trabalho, os botões **Keep** e **Undo** podem aparecer no editor. Aguarde o fim antes de aceitar ou desfazer o conjunto de alterações.

6. Quando o Copilot solicitar, selecione **Continue** para executar os testes.
7. Alguns testes podem falhar durante o processo; o Copilot pode iterar entre alterações e testes até não detectar erros.
8. Revise o código gerado.

> [!CAUTION]
> Revise sempre o código gerado pelo Copilot ou por qualquer outra ferramenta de IA.

9. Volte ao navegador, teste a funcionalidade e, quando confirmar que funciona e revisar o código, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximas etapas

Você usou o modo de agente do GitHub Copilot para adicionar funcionalidades ao site, explorar o projeto, identificar arquivos relevantes e coordenar alterações. Em seguida, [teste a funcionalidade com o servidor MCP do Playwright][next-lesson] e abra uma pull request.

### Exercício extra — implemente a paginação

À medida que a lista de jogos cresce, talvez seja necessário adicionar paginação. Use as instruções existentes, decida se o tamanho da página será configurável ou fixo e forneça orientações claras ao Copilot. Itere nos resultados e acrescente contexto conforme necessário.

## Recursos

- [Modos ask, edit e agent do Copilot: o que fazem e quando usar cada um][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
