# zelper プロジェクト方針

承認日: 2026-12-25（オーナー承認済み）

## 本来の目的（どれも無視しない）

1. **人間・外部スクリプト・coding agent 共通の構造化 Zellij CLI**
   - 一貫した verb-first 文法
   - 機械可読な JSON 契約（`schema_version: 1`）
   - 既存プロセスを保持したまま再配置できる `remap`
2. **単一バイナリ＋埋め込み WASM plugin＋`zelper docs` の自己完結**
   - 追加アセット不要の単一バイナリ配布
   - インストール済みバイナリ単体で README・LLM usage・skill・snippet を取り出せる自己完結性
3. **実運用での使い勝手・フィルタ性・監視・配布・Zellij 追従**
   - 日常の多 pane／多 session 運用での操作性・対象選択の柔軟性・監視機能
   - 遅れのないリリース配布と Zellij 新版への追従

## 優先順位（確定）

### 最優先（`v0.3.0` 出荷）

- PR #17 の取り込み
- バイナリ埋め込み文書 3 件（`README.md`・`docs/usage/llm.md`・`docs/usage/skill/SKILL.md`）およびテスト設計条件書メタの乖離解消
- 壊れた `.github/workflows/release.yml` の廃止と `scripts/release.sh` への一本化（検証フェーズに `mise run verify-conditions` を組み込む）
- `add session --layout` の `ZELLIJ_LAYOUT_DIR` → `--layout-dir` 転送修正
- 上記完了後の `v0.3.0` 公開および本ホスト導入版の更新

### 次点

- PR / push 用 CI（`ci.yml`: `fmt` / `clippy` / `test` / `verify-conditions`）の新設
- 選択フィルタ強化（`src/selector.rs`: `--cwd` 前方一致、`--name` 部分一致）
- 必要時の Zellij `0.45` / `0.46` 実機再実証＋`zellij-tile` 更新＋plugin 不要 verb の version gate 分離

### 後回し（実需要が出てから）

- `watch` の `zellij subscribe` 化（`v0.4` 候補）
- `wait` semantics（プロセス終了待ち）
- `config.toml` 追加項目

※ 以下は現行機能で代替可能なため非着手とする（撤去した機能アイデアの記録は `changelog` に記載する）：
saved groups / bulk rename / `resize`・`add` の `--dry-run` / batch policies / `remap` の過剰拡張

## AI 作業者の厳守ルール

- 固定的な「完全完成」チェックリストは置かない。
- **`tm` が 0 件でも絶対に「完成」と宣言しない**。
- 残タスクが無いときは内向き作業を捏造せず、実 Zellij セッションで人間／coding agent 目線で試用し、配布遅れ・文書乖離・操作上の摩擦を自発的に発見・改善する。
- 撤去した機能アイデアの記録は `changelog` に記載する。
