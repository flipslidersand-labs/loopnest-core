# 分析: loopnest-core

- 更新日: 2026-12-27
- 対象: `01da729`
- 結論: 良い点は、単体テストと42本の統合テストをCIで回すこと。弱点は、APIをコンテナで起動する手順がCIの対象外で、コード上は起動に失敗すること。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。コード、テスト、コンテナは動かしていません。書いてあるのは、リポの中身と GitHub の記録から言えることだけです。

## 指針

- 起動まわり(`infra/deploy/up.sh`、`apps/api/Dockerfile`)を変えたら、実際にイメージを作って `/health` が返ることを確かめる。`.github/workflows/` の 3 本に docker を使う手順は無いので、CI が緑でも確認にならない。
- 統合テストを足すときは、`tests/integration/<名前>.sh` を作り、`tests/integration/run-all.sh` の `SUITES` にも名前を足す。一覧に無いスクリプトは、引数なしの実行では動かない。
- マイグレーションは何度流しても壊れない SQL で足す。`infra/migrations/run.sh` は適用済みを記録せず、毎回すべてのファイルを名前順に流す。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| テスト | 良い | `run-all.sh` の一覧は 42 本で、`tests/integration/` の実行対象の `.sh` が漏れなく入る。`*.test.ts` は 18 ファイル。`ci.yml` は単体、統合、レート制限、軽い負荷の順に流す。`ci.yml` の master の直近の実行(2026-11-15)は成功。カバレッジの下限は lines 24 と低い |
| 運用と監視 | 悪い | `up.sh --with-api` は必須の `JWT_SECRET` を渡さない(R1)。`apps/api/Dockerfile` は Node 22 で、`package.json` の `engines`(24 以上)と違う。どの workflow もイメージを作らない |
| 進み方 | 注意 | master の最後のコミットは 2026-11-23。open の Issue は #224 と #280 の 2 件。直近 30 件の PR で open は #310 の 1 件。#310 では PR Health の `pull_request_target` の実行が `startup_failure`(run 51945367786)。原因は未確認 |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: README は M01 から M21 までを完了としている(各機能の動作は未確認)。テストと CI がそろい、2026-11 にも修正が入っている。
- まとめる材料: README は、再利用するライブラリ群を育てる場だと書いている。このリポの外で使われているかは未確認。
- archive の材料: 2026-11-23 より後に master のコミットが無い。README は対象を架空の企業としている。
- 決めるのに要る事実: 今後も機能を足すか、動かして使う予定があるか。

## 改善点

### R1 `up.sh --with-api` で API が起動するようにする

- 優先: 高
- 観点: 運用と監視
- 状態: 未着手
- 根拠: `apps/api/src/server.ts` は `JWT_SECRET` が無いと終了する。`infra/deploy/up.sh` の `docker run` は `DATABASE_URL`、`REDIS_HOST`、`REDIS_PORT`、`PORT` だけを渡す。その後の `/health` を待つ `until` には時間切れが無く、コンテナが終了しても待ち続ける。`infra/deploy/README.md` の環境変数の表にも `JWT_SECRET` が無い。コードを読んだ結果で、実行はしていない
- 直し方: `up.sh` は `--with-api` のとき `JWT_SECRET` が未設定なら止め、設定されていれば `-e JWT_SECRET` で渡す。値の既定は置かない。待つ処理に上限を付け、超えたら `docker logs loopnest-api` を出して失敗にする。README の表に 1 行足す
- 完了条件: `JWT_SECRET` を設定した `up.sh --with-api` が「API up」まで進む。未設定なら、名前を示してすぐ非 0 で終わる
- Issue: なし

### R2 API のイメージを Node 24 にそろえ、CI で起動まで確かめる

- 優先: 中
- 観点: 運用と監視
- 状態: 未着手
- 根拠: `apps/api/Dockerfile` の 2 段はどちらも `node:22-slim`。`package.json` の `engines` は `>=24.0.0`、README と `ci.yml` は Node 24。`.github/workflows/` に docker を使う手順は無い。`errors/deployment/arc-runner-no-docker-socket.md` があるので、runner によっては Docker が使えない
- 直し方: `Dockerfile` を `node:24-slim` にする。Docker が使える runner(`ubuntu-latest` など)で、イメージを作り、PostgreSQL と Redis を付けて起動し、`/health` を確かめるジョブを足す
- 完了条件: PR でそのジョブが成功する。`grep node:22 apps/api/Dockerfile` が何も出さない
- Issue: なし

### R3 `pnpm test` と README のカバレッジ表示を実態に合わせる

- 優先: 低
- 観点: テスト
- 状態: 未着手
- 根拠: ルートの `test` は `turbo run test`。`apps/api/package.json` には `test` が無く `test:unit` だけなので、API の単体テストは対象に入らない。README のバッジは下限 35% だが、`apps/api/coverage-thresholds.json` は lines 24
- 直し方: `apps/api/package.json` に `test` を足す(`vitest run --coverage`)。バッジは設定の値に直す。下限そのものは変えない
- 完了条件: `pnpm test` の出力に API の単体テストが出る。バッジの値と `coverage-thresholds.json` の lines が同じ
- Issue: なし
