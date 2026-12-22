# zelper 開発 phase 一覧

zelper の開発 phase、現 phase、各 phase の完了条件、次 phase への残件をまとめる文書。phase の状態の正本はこの文書とする。

根拠は `docs/design/first/260821/development-plan.md`（Phase 1〜9 の定義と各 phase の完了条件）、成果物そのものの実在、および dev ブランチの commit 履歴（最新 `d7b0f0b`、PR #13）。phase の完了と残件は、各 phase の完了条件と成果物の状態だけで判断する。tm（`.git/task-memory.json`）は記録された作業項目の一覧としてだけ参照し、その件数や status の内訳からプロジェクトの完了度や残件の網羅を判断することはしない。記録から判断できない項目は「不明」と書く。

## 現 phase

| 項目 | 内容 |
|------|------|
| 現 phase | **Phase 9 完了後の保守・拡張期。** development-plan の Phase 1〜9 について、各 phase の完了条件に対応する成果物がすべて実在することを確認した（下表）。v0.2.0 の release 済み（PR #7）。各 phase の完了条件に照らして、満たされていない条件は確認できない。保守・拡張期そのものの phase 定義は記録に無いため、その範囲の残件は phase の形では定義されていない（「次 phase への残件」参照） |
| 判定の根拠 | Phase 9 の成果物（README、usage 配布物 `docs/usage/`、互換性記載）は実在する。Phase 6〜8 の対象だった verb 群（remap v2/v3、session lifecycle、watch、move 系）の実装は repo 内に実在し、release 系の修正（PR #11）と error.class 全 11 種の pin（PR #13、dev 取り込み済み）まで commit として確認できる |
| 注意 | development-plan は初回開発の手順定義であり、保守・拡張期の phase 定義は記録に無い。新規の大きな機能系列を始めるときは、この文書に新しい phase として定義を追記してから着手する |

## phase 一覧

`docs/design/first/260821/development-plan.md` の Phase 1〜9 に、各 phase の完了条件と成果物の実在を突き合わせた。状態は 2026-12-23 時点。

| phase | 内容 | 状態 | 根拠 |
|-------|------|------|------|
| 1 | Research（Zellij 機能の実機検証） | 完了 | `docs/research/zellij-capabilities.md`（zellij 0.44.3 実機検証済み） |
| 2 | Requirements review（要件分類と DD 章マップ） | 完了 | `docs/design/requirements-traceability.md` |
| 3 | Detailed design（DD-1〜DD-15） | 完了 | `docs/design/detailed-design.md` |
| 4 | Design review | 完了 | レビューの指摘と処置の記録が作業記録側に残っている |
| 5 | Test design before implementation | 完了 | `docs/testing/test-plan.md`、条件書は `tests/design/` へ移行済み（TASK-80） |
| 6 | Implementation（Rust） | 完了 | verb 群の実装が `src/` に実在し、release 済み |
| 7 | Test and verification | 完了 | L1〜L4 test と E2E acceptance の実施記録が `docs/testing/test-plan.md` にある |
| 8 | Final traceability audit | 完了 | `docs/design/requirements-traceability.md` の P0→DD マップ |
| 9 | User documentation | 完了 | README、`docs/usage/` 配布物（llm.md / skill / snippet） |

## 各 phase の完了条件

development-plan の各 Phase の Required work / 成果物指定から引用した。

| phase | 完了条件 |
|-------|----------|
| 1 | `docs/research/zellij-capabilities.md` に Capability マトリクスと再現コマンドを記録すること |
| 2 | 全要件を supported directly / by orchestration / approximately / not possible に分類し、P0 全件を DD 章へ対応づけること |
| 3 | CLI grammar、domain/state model、backend interface、output contracts、各 P0 verb の operation design を `docs/design/detailed-design.md` に含むこと |
| 4 | requirements completeness 等の観点でレビューし、指摘と処置をすべて記録すること。実装でごまかせることをもって解決としない |
| 5 | core behavior の test を実装に先行して設計し、`docs/testing/test-plan.md` に階層と領域別対応を書くこと |
| 6 | backend / domain / selector / output の基盤の上に verb 群を実装すること。remap は planner 経由とし、ad-hoc な subprocess 呼び出しの大きな command にしない |
| 7 | fmt / lint / unit / fake-backend / CLI contract / 実 Zellij integration / dry-run / remap preservation の各 test を実行すること |
| 8 | P0 全件について design section・実装 module・自動 test の対応を監査し、implemented / implemented with documented limitation / not implemented に分類すること |
| 9 | README、examples、CLI help / completion、compatibility statement、known limitations を届けること |

## 次 phase への残件

phase の完了条件に照らした残件は次のとおり。

- Phase 1〜9 の完了条件で、対応する成果物の実在が確認できないものは無い。したがって初回開発の phase 系列に残件は無い。
- 保守・拡張期の phase 定義は記録に無い。新規の大きな機能系列を始めるときは、この文書に新しい phase（内容と完了条件）を定義してから着手する。その定義づけ自体が、次 phase に進むための残っている段取りである。

### 記録された作業項目について（参考）

作業項目の一覧（tm）には、作成時点で wip だった項目として TASK-60 があった。その内容は phase の残件ではなく、条件書と test に基づく個別の判断事項であり、2026-12-23 に処理が完了した。作業項目の一覧は記録の参照用であり、ここに挙がっていない作業が無いことや、プロジェクト全体の完了を意味しない。

| 項目 | tm ID | 状態 | 備考 |
|------|-------|------|------|
| JSON stable fields の snapshot 無変更強制機構の導入判断 | TASK-60 | 判断確定（2026-12-23） | 非導入（案 e: 現状維持）で確定。2026-12-23 に独立レビューを実施し前提を実物で再検証（DD-4.2 の stable fields 限定、現行6条件の field assert が全 leaf path を検証、error.class 全11種 pin 済み、gap-B/gap-C closed、envelope の inline 構築は read/send/remove/watch だが実出力は CLI 条件で検証）。tests/design/json-contract.toml の excluded 行の reason を判断結果へ差し替え済み（item/source 不変、decided_at は判断確定日の 2026-09-14）。mise run verify-conditions は pass（20 files / 360 conditions / 363 tags / 61 excluded） |

## 運用

- phase の状態が変わったらこの文書を更新する。phase の完了と残件の判断は、この文書の完了条件と成果物の実在だけで行い、作業項目の件数や status の内訳を根拠にしない。task 単位の状態は tm（`.git/task-memory.json`）が持つが、それは作業項目の一覧の管理であり、phase 判定とは分ける。
- この文書は `docs/plan/` カテゴリの正本であり、`docs/README.md` の索引とセットで管理する（zelper docs の配置規則: 新カテゴリはディレクトリ作成と索引更新をセットで行う）。
