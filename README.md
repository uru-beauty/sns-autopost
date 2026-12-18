# sns-autopost

予約表（`schedule.json`）に書いた投稿を、決まった時刻に Instagram と Threads へ自動で出す仕組み。

- `schedule.json` … いつ・どのアカウント（`uru` / `aura`）・どの画像・どの文章で出すか
- `docs/` … 投稿の画像（GitHub Pages で公開。Instagram と Threads がここから画像を取りにくる）。フォルダ名は番号だけにする（例 `u001/`、`a001/`）
- `post.py` … 投稿する。`posted.json` に記録して二重に出さない
- `refresh_tokens.py` … トークンを毎週延長する（`GH_SECRETS_TOKEN` が要る）
- `insights.py` … 毎週の反応を集める

## 秘密の設定（Settings → Secrets and variables → Actions）

| アカウント | 入れるもの |
|---|---|
| uru | `IG_TOKEN_URU` / `IG_USER_ID_URU` / `THREADS_TOKEN_URU` |
| aura | `IG_TOKEN_AURA` / `IG_USER_ID_AURA` / `THREADS_TOKEN_AURA` |
| 共通 | `GH_SECRETS_TOKEN`（トークン延長の書き戻し用。このリポジトリの Secrets を書ける GitHub の鍵） |

トークンが無いアカウントは、予約があっても飛ばす。

## テスト

Actions →「インスタ予約投稿」→ Run workflow →「テスト」にチェックのまま実行。投稿の直前で止まる。
