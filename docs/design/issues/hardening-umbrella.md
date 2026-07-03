## 背景

Sentinelは未公開コードやAI生成差分を扱うため、local-first、no telemetry、XSS/path traversal対策、large diff性能が初期から必要になる。

## スコープ

- no telemetryをデフォルトにする
- 外部AI/API利用は明示opt-inにする
- localhost bindをデフォルトにする
- session idとstatic/API pathを検証する
- diff content、file path、agent outputをHTML escapeする
- secretらしき値を検出し、表示/export前に警告する
- large diffでUIが固まらないようstreaming/virtualization方針を決める
- `.sentinel/sessions/` の保存内容に秘密情報が含まれ得る前提で扱う

## 完了条件

- セキュリティ方針がdocsに明記される
- XSS/path traversalの基本テストがある
- secret warningの初期実装または仕様がある
- large diffの最低限の性能基準が定義される
- 外部送信が発生する機能は設定と実行時表示で明示される

Parent: #1
Applies to: #2, #3, #5, #7

---

## 細分化と設計の確定 (2026-07-03)

本 Issue は hardening の umbrella とする。guardrail の実装本体は #11（`internal/guardrails/{escape,paths,privacy,secrets,perf}` の5パッケージ）に分割し、**enforcement（強制適用）は各プロダクト経路の Issue 内の必須手順**として配賦した。ガードレールが「テストされているが製品経路から呼ばれない」状態を構造的に防ぐ。

### Enforcement matrix（どの Issue がどこで guardrail を呼ぶか）

| 境界 | 必須呼び出し | 担当 Issue |
|---|---|---|
| capture | `perf.Classify` → `secrets.ScanPatch` → 0600/0700 + 原子的 Save → block 時 exit 3 | #14 |
| load / reopen | `paths.ValidateSessionID` → schemaVersion 検査 → SHA-256 照合 | #12 |
| viewer | bind 検証・Host 検証(421)・token 認証(401)・CSRF(403)・CSP/nosniff/no-store・secret gate(403)・CORS なし | #15 |
| frontend | textContent 原則（innerHTML 例外は highlight の1関数のみ）・CSP 適合 | #16 #18 |
| review 書き込み | Origin + `X-Sentinel-Csrf` 必須・64KiB body 上限・op バリデーション | #17 |
| export / fix prompt | secret gate（`--allow-secrets` 必須）・絶対パス秘匿・fence 衝突回避 | #7 / #6 |
| agent 入力 | 抽出 patch を通常 capture と同一パイプラインへ（迂回経路禁止） | #20 |

### 確定済みポリシー（人間承認済み）

| 項目 | 決定 |
|---|---|
| secret 検出 | デフォルト block + `--allow-secrets` override（Q2）。findings に生値を保存しない（masked のみ） |
| テレメトリ | 存在しない（コードを書かない・依存を入れない・AGENTS.md で禁止） |
| 外部送信 | MVP に外部送信機能なし。将来も `privacy.Policy.AllowExternal`（default false）ゲート必須 |
| bind | `127.0.0.1` / `::1` / `localhost` のみ。それ以外は `--allow-nonlocal-bind` 明示 |
| viewer 認証 | crypto/rand 32byte token（URL 1回受け渡し → HttpOnly SameSite=Strict Cookie、constant-time 比較） |
| large diff | `perf.Classify`（warn: 1MiB/100files/10k行、large: 10MiB/1000files/100k行、hard cap 200MiB）。warn 以上は全 collapse 初期表示 + 遅延ロード |

この worktree で探索済みの Node guardrail 実装（7 tests）は仕様・テスト期待値の供給源とし、コードは #11 で Go に移植する。

### 完了条件（umbrella としての再定義）

- [ ] #11 が close（5パッケージ + 攻撃ケーステスト）
- [ ] 上記 matrix の各行が、担当 Issue の DoD に「必須手順」として含まれている（各 Issue 本文で担保済み）
- [ ] セキュリティ方針が Epic #1 の共通アーキテクチャ基準書 §5（R1〜R10）として文書化済み（済）
