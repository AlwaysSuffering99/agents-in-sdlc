---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシ コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せることで開発を加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次の操作を行います。

- コード生成環境をカスタマイズします。
- 操作が安全に行われるようにします。
- 明確に範囲を定めた issue の重要性を理解します。
- issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初の Web サイトを作成した開発者は、ドキュメントを十分に整備していません。まず、アプリケーションのエクスポート関数すべてに TSDoc のドキュメント コメントを追加します。

さらに、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する他のゲームを表示し、閲覧を続けられるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使える状態を目指します。現時点では作業を妨げているものの、優先度がより高い issue がほかにあります。

どちらも優先順位が下がりやすいタスクです。Copilot cloud agent に非同期で作業させれば、開発者は別の作業に集中し、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。たとえば、[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法があります。割り当てると Copilot はドラフトのプルリクエストを作成して進捗を記録し、環境を準備してタスクに取りかかります。セッションは実行中でも完了後でも確認でき、解決案をレビューできる状態になると、プルリクエストで通知されます。

## 適切な範囲の指示が重要

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な作業でも、詳しく調べると複雑なことがあります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペア プログラマーとして扱い、段階的に進め、学び、試し、調整します。生成 AI が加わっても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示とその働きを学びました。すでにカスタム指示の演習を完了していれば `.github/copilot-instructions.md` を使ったことがあるでしょう。まだの場合は、cloud agent に作業を割り当てる前に、リポジトリに含まれる指示ファイルを確認しておきます。後から、その影響を見つけやすくなります。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript の規約と TSDoc コメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter を確認します。この指示は `**/*.test.ts` に適用されます。

次のセクションで **Code lacks documentation** issue を cloud agent に割り当てるとき、作成されたプルリクエストに TSDoc コメント、TypeScript の規約、ファイル ヘッダーが反映されているか確認してください。後の演習で PR をレビューするときにも、改めて確認します。

## Copilot cloud agent の開発環境を設定する

コードを作成するときは、開発環境を準備する必要があります。Copilot にタスクを割り当てる場合も同じです。Copilot はソフトウェア エンジニアのように作業します。

cloud agent は作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` ファイルで構成する[セットアップ ワークフロー][setup-workflow]を作成すると、作業を始める前に必要なツールや依存関係をインストールできます。このラボの環境は事前に構成済みです。単一の Astro アプリのため、Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー、移行とシードが済んだ SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な権限だけを設定します。Copilot は操作用に独自のトークンを受け取ります。
    permissions:
      # セットアップでリポジトリをクローンする場合 (依存関係のインストールなど) は contents: read が必要です。クローンしない場合、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Node.js を使ったフロントエンド / アプリのセットアップ (現在のアプリは Astro + Drizzle/libSQL)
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

      # ビルドとテスト用にローカル SQLite データベースを移行し、シードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同じ形式ですが、次の点を確認してください。

- `copilot-setup-steps` という 1 つのジョブがあります。Copilot がプルリクエストで作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーがあり、リポジトリの **Actions** タブから手動で実行できます。Copilot が動かすまで待たずに、ワークフローが成功するか確認できます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古い、またはまったくないプロジェクトも多くあります。このような技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成にも役立ちます。まずはドキュメントの issue を Copilot cloud agent に割り当て、後の演習で結果をレビューしましょう。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![Copilot を issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの、新しく作成されたプルリクエスト (PR) を開きます。まだ表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot の ToDo リストが作成されていることを確認します。

> [!NOTE]
> Copilot が PR に ToDo リストを表示するまで、数分かかることがあります。Copilot は先ほど説明したワークフローを実行して環境を作り、プロジェクトを分析し、問題への最適な取り組み方を決めています。

13. リストと、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot のセッションを表示する](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された状態が表示されない場合は、ウィンドウを更新してください。

16. ライブ セッションをスクロールし、Copilot が問題に取り組む様子を確認します。コードを調査して状態を把握し、計画を考え、コードを作成する手順を見ることができます。

この作業には数分かかる場合があります。Copilot cloud agent の主な目的は、作業を非同期で実行し、開発者が別の作業に集中できるようにすることです。別のタスクも Copilot cloud agent に割り当ててから、アプリケーションに機能を追加しましょう。

## ゲーム詳細ページに関連ゲームを追加する

Copilot cloud agent の利点の 1 つは、作業を分けられることです。デザイン チーム向けの関連ゲームの追加に時間がかからないとしても、その時間を別の作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい issue のダイアログを開きます。
4. 空のテンプレートを使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![Copilot を issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、最初のコメントに Copilot が作業中であることを示す 👀 が表示されます。

![Copilot が issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取りかかりました。Copilot cloud agent はソフトウェア エンジニアと同じように動作するため、常に監視する必要はありません。完了後に結果をレビューできます。次はカスタム エージェントの作成と利用に取り組みます。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使い、GitHub issue を割り当てて非同期に作業できることを学びました。cloud agent は技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに利用できます。

このレッスンでは、次の操作を行いました。

- コード生成環境をカスタマイズしました。
- 操作が安全に行われるようにしました。
- 明確に範囲を定めた issue の重要性を確認しました。
- issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、次はカスタム エージェントを作成して使います。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで学んだカスタム指示も使えます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
