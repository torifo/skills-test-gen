[English](#english) | [日本語](#日本語)

---

## English

### skills-test-gen

> Generates test cases covering happy path, edge cases, and error cases for existing functions

A [Claude Code](https://claude.ai/code) skill that reads a function's signature and behavior, then generates tests across all categories, matching the project's existing framework and conventions.

#### Install

```bash
git clone https://github.com/torifo/skills-test-gen /tmp/skills-test-gen
cp -r /tmp/skills-test-gen/test-gen ~/.claude/skills/
```

#### Usage

Use when adding tests to existing functions without coverage.

**What it does:**
1. Detects test framework (jest, vitest, pytest, go test, etc.)
2. Analyzes function signature, branches, side effects, and dependencies
3. Generates tests across three categories:
   - **Happy path** — typical inputs, expected output
   - **Edge cases** — empty, null, boundary values, large input
   - **Error cases** — invalid types, missing params, thrown errors
4. Matches existing project naming and assertion style
5. Runs tests to verify all pass on first run

#### Related Skills

- [skills-run-tests](https://github.com/torifo/skills-run-tests) — runs the generated tests
- [skills-mock-design](https://github.com/torifo/skills-mock-design) — adds mocks when tests need deterministic external dependencies

---

## 日本語

### skills-test-gen

> 既存関数の正常系・エッジケース・エラーケースのテストを生成する

[Claude Code](https://claude.ai/code) のスキル。関数のシグネチャと動作を読み取り、プロジェクトの既存フレームワークと規約に合わせて全カテゴリのテストを生成します。

#### インストール

```bash
git clone https://github.com/torifo/skills-test-gen /tmp/skills-test-gen
cp -r /tmp/skills-test-gen/test-gen ~/.claude/skills/
```

#### 使い方

カバレッジのない既存関数にテストを追加するときに使います。

**動作:**
1. テストフレームワークを検出（jest、vitest、pytest、go testなど）
2. 関数のシグネチャ・分岐・副作用・依存関係を分析
3. 3カテゴリのテストを生成:
   - **正常系** — 典型的な入力と期待される出力
   - **エッジケース** — 空・null・境界値・大きな入力
   - **エラーケース** — 不正な型・必須パラメータ欠如・例外
4. 既存プロジェクトの命名とアサーションスタイルに合わせる
5. テストを実行して初回でパスすることを確認

#### 関連スキル

- [skills-run-tests](https://github.com/torifo/skills-run-tests) — 生成したテストを実行する
- [skills-mock-design](https://github.com/torifo/skills-mock-design) — 外部依存を決定的にするためのモックを追加する
