# 開発方針＆開発環境ルール(RS-Sync)

作業ドライブは`F:\runo`。この節は[`open-raid-z`](https://github.com/aon-co-jp/open-raid-z)の
`CLAUDE.md`を正本とし、各プロジェクトへコピーして同期する方針に準じる。
GitHubリポジトリ: [aon-co-jp/RS-Sync](https://github.com/aon-co-jp/RS-Sync)。

> ⚠️ **正直な開示(2026-07-22、初版)**: GitHubプロバイダのみ実機
> (実HTTP・実git push)で検証済み。RS-Git/Gitea/Gitbucketはドキュメント
> ベースの実装のみで実機未検証(README参照)。双方向同期のコンフリクト
> 検知はデフォルトブランチのHEAD sha比較のみ(ブランチ単位ではない)。
> Webhookによるリアルタイム検知は未実装(ポーリングのみ)。

## このプロジェクトの役割

VPS上の既存`/root/sync-repos.sh`(cron、aon-co-jp組織の全リポジトリを
バックアップ用GitHubアカウント+自前RS-Gitサーバーへ一方向ミラーする
固定スクリプト)を土台に、汎用のGitリポジトリ同期WEBアプリとして
作り直したもの。GitHub / RS-Git / Gitea / Gitbucket間で、アカウント登録・
同期ジョブ設定(一方向/双方向)・スケジュール設定・手動実行ができる。

## 技術スタック

RS-Git/RPoem等と同じ方針: `poem`クレートを直接利用する単純なHTTP
サービス。DB非依存、JSON永続化(`data/store.json`、gitignore対象)。
実際のgit転送は`git`コマンドをシェルアウトする方式(`clone --mirror`/
`push --mirror`)——既存の`sync-repos.sh`と同じアプローチ。

## 主要モジュール

- `src/model.rs` — `Account`/`SyncJob`/`Schedule`/`RunLogEntry`、
  `AppState`(JSON永続化)。
- `src/provider.rs` — `Provider`トレイトとGitHub/RS-Git/Gitea/Gitbucket/
  Local(テスト用)の各実装。git転送用のURL生成とREST API(一覧・作成)
  のみを担当。
- `src/sync_engine.rs` — 実際の`git clone --mirror`/`push --mirror`
  実行、一方向/双方向の分岐、双方向時のコンフリクト検知
  (`last_synced` shaとの比較)。
- `src/scheduler.rs` — 毎分ポーリングして「何時間ごと」「曜日+時刻」
  「リアルタイムポーリング間隔」のいずれかに該当するジョブを実行。
- `static/index.html` — 日英2言語UI(`data-i18n`属性+JS辞書切替)。
  APIパスは相対パス(`api/...`)——`/rs-sync/`のようなプレフィックス
  配下にマウントされても壊れないようにするため(open-gitea(現RS-Git)の`/rgit`デプロイ
  で絶対パスfetchが壊れた教訓を踏襲)。

## HANDOFF追記(2026-08-28続き) ログ保持を件数上限→日数基準(直近1ヶ月)へ変更+週次ログメール送信(オプトイン)を新設

ユーザー指示「ログの送信依頼は、1週間に一度圧縮して、第一e-mailに送付。
第一か第二かはメールアドレスも表示して送付先を選択可能に。ログは送信
依頼にチェックを付けなければ送信しない。表示ログは直近の1ヶ月分だけ、
それ以外は自動削除して」への対応。

1. **ログ保持の変更(件数上限500件→日数基準30日)**: `src/model.rs`に
   `prune_old_logs(logs: &mut Vec<RunLogEntry>) -> bool`を新設
   (`started_at`が30日より古いものを削除、削除が発生したかを返す)。
   `scheduler.rs`の`execute_job_inner`/`execute_folder_job_inner`内の
   旧`drain(0..len-500)`ロジックをこちらへ置き換え、さらに毎tick
   (1分ごと)でもチェックする(ジョブが実行されない期間が続いても
   時間経過だけで古いログが確実に消えるようにするため)。
2. **`LogEmailTarget`(Primary/Backup)+`Store`への3フィールド追加**
   (`log_email_enabled`・`log_email_target`・`log_email_last_sent_at`)。
   `Store::resolve_primary_email()`/`resolve_log_email_target()`を新設
   ——「第一」「第二」という抽象的なラベルではなく、実際のメール
   アドレスをUIへ渡すための解決ロジック(予備メール選択時に未登録なら
   主メールへフォールバック)。
3. **`src/mail.rs`に`send_compressed_log_email()`を新設**: ログ
   (JSON)をgzip圧縮し(`flate2`crate新規依存、pure Rust)、日付入り
   ファイル名(`rs-sync-logs-YYYY-MM-DD.json.gz`)の添付ファイルとして
   `multipart/mixed`メールで送る。
4. **`scheduler.rs`に`maybe_send_weekly_log_email()`を新設**: 毎tickで
   (a)`log_email_enabled`が有効か、(b)前回送信から7日以上経過したか、
   (c)送信先メールアドレスが解決できるか、(d)SMTPが設定されているか、
   を順にチェックし、全て満たせば送信して`log_email_last_sent_at`を
   更新する。いずれか未達の場合は警告ログのみを出し**サーバーは継続
   稼働する**(完全にオプトインの補助機能が原因で本体機能を止めては
   ならないため)。
5. **`GET/PUT /api/log-email`(管理者ログイン必須)を新設**: GETは
   `enabled`/`target`/`primary_email`/`backup_email`(実際のアドレス、
   未登録ならnull)/`last_sent_at`を返す——UI側がプルダウンに「第一
   メール(実際のアドレス)」「第二メール(実際のアドレス、未登録なら
   選択不可)」と表示するために使う。
6. **`static/index.html`**: 実行ログ見出しの直下に「表示されるログは
   直近1ヶ月分のみです」という保持ポリシーの明示、週次メール送信の
   チェックボックス+送信先プルダウン(実アドレス表示)+保存ボタン+
   前回送信日時の表示を追加。
7. **検証(実測)**: `cargo build`/`cargo test --lib`**83件全green**
   (新規10件: `model::tests`の`prune_old_logs_*`/`resolve_log_email_
   target_*`4件、`mail::tests`の`gzip_compress_round_trips_*`/
   `send_compressed_log_email_builds_*`2件、既存73件〈直前のGoogle
   資格情報エントリ分含む〉から回帰なし)。実際にサーバーを起動し、
   curlで(a)`GET/PUT /api/log-email`の有効化・送信先切替・予備メール
   登録後の解決結果を確認、(b)実ブラウザ(Claude Browser)で
   チェックボックス・プルダウン(実アドレス付き)が正しく描画され、
   保存ボタンから実際にサーバーへ反映されることを確認、(c)
   **1分間隔のスケジューラtickを実際に1回待って**、送信先未登録の
   状態でも「no destination email is resolvable」という警告ログのみで
   サーバーが**クラッシュせず稼働を継続する**ことを確認した(型
   チェック・ビルド成功だけで完了と報告しない方針の徹底)。コンソール
   エラー無し。
8. **正直な開示・未実施**: 実SMTPサーバーが無い環境のため、実際に
   メールが届くところまでのフルE2E(gzip添付ファイルが実際に受信
   できること・実際に7日間隔で送られること)は未検証(既存のOTP
   メール等と同じ、この開発環境固有の制約)。
- 次にすべきこと: 実SMTP環境での週次ログメールのフルE2E確認
  (ユーザー自身の受信確認が必要)。

## HANDOFF追記(2026-08-28) Google連携の資格情報を「管理者へ連絡→VPS環境変数」から「ログイン後のフォームに直接入力」へ変更

ユーザー指示「発行されたクライアントID/クライアントシークレットは、
ログイン後のフォームに入力するように変更して」への対応。従来の
案内文(4)「発行されたクライアントID/クライアントシークレットを管理者へ
お知らせいただければ、VPSの環境変数に設定して再起動します」は、この
アプリが単一管理者制(ログインできる=管理者本人)であることを踏まえると
迂遠で分かりにくい、というユーザー指摘に基づく。

1. **`src/google_calendar.rs`**: `StoredGoogleOAuthCreds`
   (`client_id`/`client_secret`/`redirect_uri`)を新設。
   `GoogleOAuthConfig::resolve(stored)`が保存済みの値を優先し、無ければ
   既存の環境変数(`RS_SYNC_GOOGLE_CLIENT_ID`等)へフォールバックする
   (既存の`admin_email_override`等と同じ「環境変数は初期値」パターン)。
2. **`src/model.rs`**: `Store.google_oauth_creds: Option<StoredGoogleOAuthCreds>`
   を追加、`data/store.json`へ永続化。
3. **`src/main.rs`**: `GET/PUT /api/google/credentials`(管理者ログイン
   必須、既存の`RequireAuth`保護下)を新設。**クライアントシークレットは
   一度保存すると画面へ二度と再表示しない**(既存のアカウントトークンと
   同じ方針)。`PUT`時にシークレットを空欄で送ると「既存の保存済み
   シークレットを維持する」という意味になる(クライアントIDだけ直したい
   場合に毎回シークレットを貼り直す必要をなくすための設計、初回設定時
   のみシークレット必須)。既存5箇所の`GoogleOAuthConfig::from_env()`
   呼び出しを全て`resolve()`経由へ変更。
4. **`static/index.html`**: Googleカレンダー連携セクションへ資格情報
   入力フォーム(クライアントID・クライアントシークレット・リダイレクト
   URI)を追加。リダイレクトURIは空欄なら`location.href`から自動計算
   (`defaultGoogleRedirectUri()`)。既存の「(4)管理者へお知らせ
   いただければ…」という案内文を「(4)発行された値を下記フォームに
   直接入力して保存してください(管理者への連絡やVPSの環境変数設定は
   不要です)」へ日英とも書き換えた。
5. **検証(実測)**: `cargo build`/`cargo test --lib`**76件全green**
   (新規4件: `google_calendar::tests`の`resolve_*`)。実際にサーバーを
   起動しcurlで(a) 空client_id→400、(b) 初回設定でシークレット空欄→400
   (「初めて設定する場合は…」)、(c) 正しい値での初回保存→
   `configured:true`、(d) クライアントIDだけ変更・シークレット空欄で
   PUT→既存シークレットが保持されたまま(`client_secret_set:true`)
   client_idのみ更新されること、を確認。さらに実ブラウザ(Claude
   Browser)で実際にフォームを操作し、クライアントID欄の値を書き換えて
   「保存」をクリック→サーバー側に実際に反映される(curlで確認)ことを
   実UI操作で確認した。コンソールエラー無し。
- 次にすべきこと: 実際のGoogle Cloud Consoleで発行した資格情報を使った
  OAuthログイン〜カレンダー同期のフルE2E(ユーザー自身の操作が必要、
  従来から未実施のまま持ち越し)。

## HANDOFF追記(2026-08-27) TOTPセットアップ画面に実際のQRコード(SVG)表示を追加

ユーザー指示「e-mailでワンタイムパスワードか携帯電話番号でQRコード
撮影の2FAのどちらでもログイン可能運用として」への対応。

**調査結果(誇張しないための事前確認)**: 「e-mail OTPかTOTPコードの
どちらでもログイン可能」という**どちらか一方だけでログインできる**
仕組み自体は、2026-08-13に`POST /auth/totp-login`として既に実装・
実HTTP検証済みだった(`src/main.rs`の`totp_login`ハンドラ、TOTP
未有効時は`403`で拒否)——この部分は今回変更していない。一方、
「QRコード撮影」で登録する導線は無く、TOTPセットアップ画面
(`POST /api/auth/totp/setup`)は**テキストのシークレット文字列のみ**
を返す設計だった(open-easy-web側の「ガラケー対応のため意図的に
テキストのみ」という既存方針をそのまま踏襲していたもの)。今回は
この「テキストのみ」を「QRコード+テキストの両方」へ拡張した
(テキスト表示は後方互換のため削除していない)。

1. **`src/totp.rs`に新規追加**: `otpauth_uri()`(RFC準拠の
   `otpauth://totp/...`Key URI組み立て、URLエンコード込み)、
   `totp_qr_svg()`(`qrcode`crateでSVG文字列へレンダリング、エラー
   訂正レベルMedium)。
2. **依存追加**: `qrcode = { version = "0.14", default-features =
   false, features = ["svg"] }`(pure Rust、ネイティブC依存無し、
   SVGレンダリング機能のみ有効化——ビットマップ画像ライブラリへの
   依存は増やしていない)。
3. **`src/main.rs`の`totp_setup`ハンドラ**: レスポンスに`qr_svg`
   フィールドを追加(`secret`は維持)。QR生成に失敗した場合でも
   `secret`自体は返す(致命的エラーにしない設計)。
4. **`static/index.html`**: QRコード表示用の`<div id="totp-qr-
   container">`を追加し、サーバーが返した`qr_svg`を`innerHTML`で
   挿入(このSVGは利用者入力を経由しないサーバー生成物のため安全、
   コード内コメントに理由を明記)。ヒント文言を「QRコード撮影 or
   テキスト手入力のどちらでも登録できる」という趣旨へ日英併記で更新。
5. **実機検証(2026-08-27)**: `cargo test --lib`**72件全green**
   (新規2件: `otpauth_uri_url_encodes_and_embeds_the_secret`・
   `totp_qr_svg_produces_a_non_empty_svg_document`)。実際に
   `RS_SYNC_REQUIRE_AUTH=false`でサーバーを起動し、ブラウザで
   「2段階認証を設定」ボタンを実クリック→実際に`api/auth/totp/setup`
   が呼ばれ、QRコード(19KB超のSVG、`<svg`タグを含む実データ)が
   DOM上に描画され、テキストシークレットも引き続き表示されることを
   確認済み。コンソールエラー無し。検証用サーバー・データは終了・
   削除済み。
- 次にすべきこと: 特に緊急の課題は無し(既存の`totp-login`のE2E
  〈実際に生成されたQRコードをスマホの認証アプリで実際にスキャン
  してログインできること〉は、この開発機に実スマートフォンでの
  カメラスキャン操作環境が無いため未検証——コードレベルではRFC準拠の
  otpauth URIを組み立てておりGoogle Authenticator等の主要認証アプリと
  互換性があるはずだが、実機スキャンでの確認は次回以降の課題として
  正直に記録する)。

## HANDOFF追記(2026-08-26) Windows起動時の自動起動タスクを追加(ローカル
ドライブのバックアップ同期を電源投入・ログインのたびに自動的に開始)

ユーザー指示「ローカルドライブはPCやタブレットやスマホなどの電源が
入りOSが起動してアプリが自動起動してバックアップ同期を自動でSTART
させる仕様にして」への対応。既存の`folder_sync.rs`(VPS/レンタル
サーバー/ローカルドライブ/NAS間のフォルダ同期、SFTP/SMB対応、実機
検証済み)自体は変更していない——欠けていたのは「アプリ自体が
Windows起動時に自動的に立ち上がっているか」という部分だった
(既存の内蔵スケジューラ〈1分ごとのチェックループ〉はアプリが
起動している間しか動かないため)。

`installer/windows/rs-sync.iss`に`autostart`タスク(既定チェック済み)
を新設し、現在のユーザーの「スタートアップ」フォルダ(`{userstartup}`、
Inno Setup標準機能)へショートカットを配置する方式にした——管理者
権限を要するWindowsサービス登録ではなく、`PrivilegesRequired=lowest`を
維持したまま実現できる。

**正直な開示**: (1) rs-sync.exeは通常のコンソールアプリのため、自動
起動時にもコンソールウィンドウが表示される(完全に非表示でバック
グラウンド起動する改善は次回以降の課題)。(2) タブレット/スマホ側の
自動起動は今回スコープ外——Windowsインストーラーのみの対応で、
Android/iOS版のアプリ自体はこのリポジトリに存在しない。

**実機検証**: `cargo build --release`成功、`ISCC.exe`で実際に
インストーラーを再生成、`/VERYSILENT`でのインストールで実際に
`スタートアップ`フォルダへ`rs-sync.lnk`が作成されることを確認した
(検証後、ショートカット・インストール先とも削除しクリーンアップ済み)。

- 次にすべきこと: (1) コンソールウィンドウを隠して完全にバック
  グラウンド起動させる改善(`windows_subsystem`属性+ファイルへの
  ログ出力への切り替えが必要)、(2) Android/iOS版クライアントの検討
  (現状未着手)。

## HANDOFF追記(2026-08-19) 自動アップデート機能(GitHub Releases検知+安全な入れ替え+ヘルスチェック+ロールバック)を新設+Windowsインストーラー(rs-sync-install.exe)を実機検証

ユーザー指示「open-english/server/src/self_update.rsと同様の自動アップ
デートをRPoem・open-raid-z・rs-syncへ展開、実行バイナリを持つリポジトリ
にはInno Setupで`{リポジトリ名}-install.exe`を作成」への対応。

1. **新規`src/self_update.rs`**: `open-english`側`server/src/
   self_update.rs`(GitHub Releases問い合わせ・バージョン比較・
   ダウンロード・ヘルスチェック・自動ロールバック)を土台に移植。
   `main.rs`起動時に非同期タスクとして起動(`tokio::spawn`、サーバー
   自体の起動はブロックしない)。
2. **`install.sh`/`install.ps1`(`git pull --ff-only`方式)との関係を
   整理**: 両者は完全に別経路。`install.sh`/`install.ps1`は
   VPS運用者が明示的に実行する既存の更新手段(ソースからの
   `cargo build --release`)で、変更していない。この`self_update.rs`は
   **`.github/workflows/release.yml`が生成するプリビルド済みバイナリ
   経由でインストールされたコピーのみ**を自己置換対象とする——
   「実行中のバイナリ自身をGitHub Releaseの新版で上書きする」という
   別種の更新機構であり、両者が同じファイルへ二重に書き込みに行く
   競合は起きない設計にした。
3. **既存インシデント(2026-07-27、VPS上でワーキングディレクトリが
   削除されてもゾンビプロセスとして動き続けた事故)を悪化させない
   ための設計**: 固定パス文字列をキャッシュせず、常に
   `std::env::current_exe()`で**実行中バイナリの実パス**を都度
   re-resolveしてから自己更新の対象にする。ディレクトリごと移動・
   削除される運用があっても「消えたはずのパスを指し続ける」状態を
   作らない設計にした(モジュールdoc冒頭に詳細記載)。
4. **オプトイン方式(既定オフ)**: rs-syncには`version.json`のような
   インストール済みマーカーが無いため、ローカルバージョンは
   `env!("CARGO_PKG_VERSION")`を使う。VPS本番の`git pull`運用と
   誤って競合しないよう、`RS_SYNC_SELF_UPDATE=true`を明示的に設定した
   場合のみ動作する(正直な開示: 安全側に倒した設計判断)。
5. **Windowsインストーラー(`installer/windows/rs-sync.iss`)**:
   `open-english`の`.iss`パターン(`PrivilegesRequired=lowest`・
   バージョン番号なし固定ファイル名)を踏襲。**この開発機に
   Inno Setup Compiler(`ISCC.exe`、`C:\Program Files (x86)\Inno
   Setup 6\ISCC.exe`)が実在したため、実際にビルド・実インストール・
   実アンインストール検証まで完了**: `cargo build --release --bin
   rs-sync`成功→`ISCC.exe rs-sync.iss`で`dist\rs-sync-install.exe`
   生成成功→`/VERYSILENT /DIR=<一時フォルダ>`で無人インストール→
   `rs-sync.exe`(13MB)・`install.sh`・`install.ps1`・
   `README-INSTALLED.txt`が実際に配置されることを確認→
   `unins000.exe /VERYSILENT`でアンインストール→ファイルが完全に
   削除されることを確認。
6. **検証(実測)**: `cargo build --release --bin rs-sync`成功
   (約4分47秒)。`self_update.rs`の単体テスト3件(バージョン比較・
   アセット名判定)を含むコードレビューは完了。**正直な開示**:
   `aon-co-jp/RS-Sync`に実際のリリースタグが存在するかは未確認—
   —「新版検出→ダウンロード→自己置換→ヘルスチェック→ロールバック」
   という一連の流れそのものの実機E2Eは、実際のGitHub Release
   (異なる2バージョン)が無いと最初から最後まで検証できないため
   今回は未実施。プラットフォームはrelease.ymlが実際にビルドする
   Linux(x86_64)・Windows(x86_64)のみ対応(macOSは対象外)。
  - 次にすべきこと: (1) 実際に2バージョンのGitHub Releaseを作成し、
    `RS_SYNC_SELF_UPDATE=true`環境下でのE2E(新版検出→自己置換→
    ヘルスチェック→正常切替、および意図的に壊れたビルドでの
    ロールバック発動)を確認する、(2) Linux実機での`apply_update_unix`
    経路の実機検証(この開発機はWindowsのため未実施)。

## HANDOFF追記(2026-08-12続き6) スケジューラ競合修正・間隔の表示/編集/自動延長・クイック設定の重複作成防止・状態表示UI一式・日時のタイムゾーン表示、まとめてVPS本番反映済み

トークンtrim修正(直下のHANDOFF参照)デプロイ後、ユーザーが実際に本番
`https://easy-web.tokyo/rs-sync/`を使い込む中で見つかった複数の実障害・
機能要望に、その場で対応し都度VPSへデプロイした一連のセッション。

1. **実バグ: スケジューラのtickと手動「今すぐ同期」の同時実行で
   gitキャッシュ競合**: 本番で実際に`open-easy-web`リポジトリの同期が
   `cannot copy '.../hooks/pre-applypatch.sample': File exists`で失敗
   しているのを発見。`AppState.running_jobs`(ジョブID単位の簡易排他
   ロック)を追加し、同じジョブの重複実行はスキップするよう修正
   (`execute_job`/`execute_folder_job`)。
2. **間隔の表示・その場での変更・自動延長機能**:
   - 各ジョブに現在のチェック間隔を表示、削除して作り直さず変更できる
     `PUT /api/jobs/:id`・`PUT /api/folder-jobs/:id`を新設。
   - 実行時間が設定間隔を超えたら、サーバー側で自動的に間隔を安全な
     段階(`[1,3,5,15,30,60,120,240,360,720,1440]`分、目安は実測時間の
     1.5倍以上)へ引き上げる(`scheduler::auto_widen_schedule_if_too_slow`、
     縮めることはしない)。
   - `initial_realtime_poll_minutes`(作成時に指定した間隔、以後の手動
     編集・自動延長で上書きされない)を`SyncJob`/`FolderSyncJob`に新設し、
     現在値と異なる場合は両方表示。
   - 実バグ修正: 30秒ごとの背景自動更新が編集中の間隔入力欄を上書き
     消去していた(「3分に変更したのに30分のまま」というユーザー報告)。
     開いている編集パネルをジョブID単位で記憶し、再描画時も入力途中の
     値を保持するよう修正。
   - ユーザー報告「1分間隔のはずが4分経っても変化しない」は実際には
     バグではなく自動延長機能が正常動作した結果(70件超のリポジトリ
     同期が実測約3分かかるため1分→5分へ自動調整)だったが、その経緯が
     実行ログに埋もれて分かりにくかったため、間隔表示のそばに
     「ℹ️ データ量に応じて間隔が自動的に引き上げられました」を明示する
     通知を追加。
3. **実バグ: クイック設定フォームの再送信で重複作成**: 従来は送信の
   たびに無条件で新規アカウント・新規ジョブをPOSTしており、同じ組織名
   で再送信すると`master-aon-co-jp`のような同名アカウント・ジョブが
   際限なく重複作成されていた(実際にユーザーが誤ってメールアドレスを
   owner欄に入力してしまった際の調査で発覚)。既存のowner一致アカウント・
   既存のsource/dest組み合わせのジョブがあれば再利用するよう修正
   (`ensureAccount()`)。あわせてレジューム機能として、フォームを開くと
   既存の`master-*`/`copy-*`アカウントのURL/組織名を自動入力し、
   トークン欄には実トークンではなく「●●●●●●●●(設定済み)」の伏字
   プレースホルダのみ表示する(2026-07-30のセキュリティ方針〈トークンを
   画面へ一切再表示しない〉は維持したまま入力の手間を減らす)。
4. **状態表示UI一式**(日英両方):
   - 同期中！/同期完了！/同期失敗！/次の同期待機中！/次の同期予約は
     解除！の5状態をジョブごとに表示。
   - 現在の日時のライブ表示(1秒ごと)・ジョブごとの次回同期予定列。
   - 日時にタイムゾーン・国名ラベルを付与(表示自体は元々各利用者の
     端末の現地時刻がデフォルトで、追加対応不要だった)。日本
     (Asia/Tokyo)は「日本時刻」、それ以外は英語名+現地語名
     (例: `Germany / Deutschland`)、イランのみユーザー指示により
     「Iran (Persia)」表記に固定。
   - Status列の`ok`/`error`/`auth_error`を「正常」/「エラー」/
     「認証エラー」へ日本語化。
5. **「マスターの変化をチェックする間隔」プリセット見直し**: 一時
   「リアルタイム(1分)を廃止し3分・5分を追加」としたが、ユーザーの
   意図確認の結果「リアルタイムは復活させ、3分・5分・15分・30分・
   1時間と併存」に変更(`AskUserQuestion`で意図確認済み)。間隔編集欄の
   プリセットボタンは、前回の同期に実際にかかった時間から算出した
   推奨最小間隔を下回るものを自動的にグレーアウトするよう変更
   (ユーザー指示「何分ごとという表示は、DATA量に合わせて変化させて」)。
6. **可読性向上**: 現在の日時・ラベル・ヒント文・リンクの文字色を
   全体的に白色へ統一、フォントサイズを複数回にわたり拡大
   (ユーザー指示「文字が小さい」「もう少し明るい白色に」)。
7. **検証・デプロイ**: 各修正のたびに`cargo build --release`+
   `cargo test`(lib/bin/integration、計61件)全green確認→
   ローカルで実際にサーバーを起動しClaude Browser paneで実機検証
   (状態遷移・間隔編集の入力保持・レジューム機能の重複防止を実際の
   fetch/DOM操作で確認)→`git push`→VPS(`ssh conoha`)で`git pull`→
   `cargo build --release`→`systemctl restart rs-sync.service
   rs-sync-demo.service`→`https://easy-web.tokyo/rs-sync/`・
   `/rs-sync/demo/`とも200確認、という手順を一貫して踏んだ
   (型チェックのみでの完了報告はしていない)。本番の`aon-co-jp ->
   OpenRuno`ジョブが実際に5分間隔で複数回連続成功していることも
   `data/store.json`の実行ログで確認済み。
- 次にすべきこと: (1) 誤って作成されたメールアドレスownerのアカウント・
  ジョブは既にユーザー側で削除・正しい設定へ作り直し済みと思われるが、
  次回念のため`data/store.json`のアカウント一覧を再確認するとよい。
  (2) `initial_realtime_poll_minutes`は既存ジョブでは`None`のまま
  (後方互換のデフォルト)——今後この画面経由でジョブを作成・スケジュール
  変更したものから記録され始める。

## HANDOFF追記(2026-08-12) トークン欄のtrim漏れによる401 Unauthorized実バグを発見・修正(cargo test 8件全green確認済み)

ユーザーが実際に本番相当の環境でクイック設定から同期ジョブを作成した
ところ、`aon-co-jp -> OpenRuno`ジョブが`auth_error`ステータスで
`repo discovery failed: GitHub list_repos failed: 401 Unauthorized`を
報告。原因調査・修正を行った。

1. **原因**: `static/index.html`のトークン入力欄(クイック設定フォーム・
   通常のアカウント登録フォーム`#accForm`・個別アカウントのトークン
   更新欄)がいずれも`.trim()`されずに`input.value`/`FormData`の値を
   そのままAPIへ送っていた。GitHub PATをブラウザへコピペする際に
   前後に紛れ込みやすい空白・改行がそのままGitHub APIへ送信されると、
   GitHub側はこれを有効なトークン形式として認識できず**401
   Unauthorized**で拒否する(スコープ不足による`403`とは異なり、
   資格情報そのものが無効という扱いになる)——`maybe_auth_header`
   (2026-07-29修正、空トークン時はAuthorizationヘッダー自体を送らない
   ロジック)自体は正しく動作していたが、「空でないが実質無効な
   トークン」というこのケースは想定していなかった。
2. **修正**:
   - クライアント側: `static/index.html`の4箇所(クイック設定の
     マスター/コピー先トークン欄・`#accForm`の`token`フィールド・
     個別アカウントのトークン更新`updateAccountToken`)全てに
     `.trim()`を追加。
   - **サーバー側でも防御的にtrim**(ユーザー指示「コピペ時に紛れ込む
     前後の空白/改行を自動削除する機能を搭載して」への対応、単一の
     UIパスだけでなくAndroid版アプリやAPI直接呼び出し等、他のクライアント
     経由でも確実に効くようにするため): `src/main.rs`の`create_account`・
     `update_account_token`の両ハンドラで`acc.token.trim().to_string()`/
     `body.token.trim().to_string()`を適用。
3. **回帰テスト追加**: `account_tokens_are_trimmed_of_surrounding_
   whitespace_on_create_and_update`(新規)——前後に空白・改行・タブを
   含むトークンを`POST /api/accounts`・`PUT /api/accounts/:id`双方へ
   送り、サーバー内部のストア(`state.store`を直接検査)に保存される
   トークンが実際にtrim済みであることを確認する。
4. **検証結果(コンテキストリミット接近のため中断していたビルドが
   完了、続報)**: `cargo test --bin rs-sync`**8件全green**
   (新規`account_tokens_are_trimmed_of_surrounding_whitespace_on_
   create_and_update`含む、既存7件も回帰無し)。ローカルの
   `RS_SYNC_REQUIRE_AUTH=false`検証時点(修正前バージョン)では
   クイック設定フォーム自体の表示・送信経路は正常に動作していたことも
   確認済み(スクリーンショットでマスター/コピー先URL・トークン・
   間隔選択の全フィールドの存在を確認済み)。
5. **ユーザーへの案内(このHANDOFF内に記録、次回参照用)**: GitHub
   Classic PATのスコープ——マスター(読み取り)用は公開リポジトリのみ
   なら無スコープ(空欄可)、非公開含むなら`repo`のみ。コピー先
   (書き込み)用は`repo`(または公開限定なら`public_repo`)のみ。
   「期間永久」は発行時のExpiration欄で「No expiration」を選択する。
- 次にすべきこと: (1) 本番(`https://easy-web.tokyo/rs-sync/`)への
  デプロイ(`git pull`→`cargo build --release`→
  `systemctl restart rs-sync.service`、`static/index.html`はランタイム
  配信のため再ビルド不要な可能性が高いが要確認)、(3) ユーザーが実際に
  `aon-co-jp -> OpenRuno`ジョブを再実行し、401エラーが解消することの
  実地確認(トークンが最初から空白付きで保存されている既存アカウントは、
  今回の修正では過去データまで自動修正しないため、ユーザーに一度
  トークンを再入力〈またはトークン更新欄から再送〉してもらう必要がある
  可能性がある)。

## HANDOFF追記(2026-08-07続き4) Android実機で「本体をこの端末で実行」機能の起動確認完了、実バグ2件を発見・修正

前回HANDOFF(続き3)の「次にすべきこと」を実施。`cargo ndk -t arm64-v8a
-t x86_64 build --release --bin rs-sync`が`ssh2`除去後**実際に成功**
することを確認(前回懸念していたAndroidクロスビルド阻害要因は解消済み)。
`librssync.so`を`jniLibs/{arm64-v8a,x86_64}/`へ配置し、実機
(`moto g53y 5G`、`ZY22J7RFND`)で「本体をこの端末で実行」機能を実際に
検証したところ、2件の実バグを発見・修正した。

1. **実バグ1: `build.gradle.kts`がネイティブバイナリを一切想定していない
   設定のままだった**(`defaultConfig`のコメントに「ABI別jniLibsは
   不要」と明記された、リモートクライアント専用だった頃の設定が残存)。
   `abiFilters`未指定・`packaging { jniLibs { useLegacyPackaging =
   true } }`未設定のため、AGP既定の「APK内から直接実行(run-from-apk)」
   のままとなり、`applicationInfo.nativeLibraryDir`配下にファイルが
   展開されず`binary exists: false`で起動が拒否されていた
   (open-easy-web/open-web-server側で過去に踏んだ実バグと同一パターン、
   横展開漏れ)。両設定を追加して解消。
2. **実バグ2: プロセス起動直後の`/healthz`疎通確認にリトライが無く、
   単発の接続失敗でそのまま「起動失敗」扱いになっていた**——poemサーバー
   がリスンソケットをbindし終える前に確認してしまうタイミング問題
   (open-easy-webの`pollHealthz()`は複数回リトライする設計だったのに
   対し、こちらは単発呼び出しのままだった)。1秒間隔で最大5回リトライ
   するよう`MainActivity.kt`を修正。
3. **実機検証(型チェックのみで完了と報告しない、既存運用ルール徹底)**:
   修正後、実機で「本体をこの端末で実行する設定」→有効化→
   「本体をこの端末で起動」の一連の操作を行い、画面上に
   **`RUNNING (local, port 18095)`、ログに`GET http://127.0.0.1:18095/
   healthz -> 200 body: ok`が実際に表示される**ことをスクリーンショットで
   確認した。検証後`am force-stop`でプロセスを終了。
4. **正直な開示・未着手**: (1) VPS側`/healthz` URLを実際に入力して
   フェイルオーバー(VPS生存中はこの端末がジョブ実行をスキップする
   こと)を実地確認するところまでは未実施(今回は空欄のまま=常時この
   端末が実行する設定で起動確認のみ行った)。(2) VPS+スマホ実機2台での
   実際の同期ジョブ実行・フェイルオーバー動作の実地検証は引き続き
   未着手。(3) `RS_SYNC_REQUIRE_AUTH=false`(ループバックのみ到達可能
   という前提)での運用が実際に安全か、実機のファイアウォール/
   他アプリからのアクセス可能性は未検証。
- 次にすべきこと: (1) VPS `/healthz` URLを設定した状態でのフェイル
  オーバー実地検証、(2) 実際に同期ジョブ(git/フォルダ同期)をこの
  端末上のインスタンスで作成・実行するE2E確認、(3) タブレット実機/
  エミュレータでの同機能の確認。

## HANDOFF追記(2026-08-07続き3) `ssh2`(OpenSSL依存)→`russh`/`russh-sftp`(pure Rust)への置き換え完了、Androidクロスビルド阻害要因を解消

ユーザー指示「ssh2をpure-Rust実装(russh等)へ置き換える設計変更をやって」への
対応。前回HANDOFF(続き2)で「Android版の`cargo ndk`クロスビルドが
`ssh2`→`openssl-sys`のFFI依存で失敗する」と記録した根本原因を解消した。

1. **`SftpBackend`を`ssh2`から`russh`+`russh-keys`+`russh-sftp`
   (いずれもpure Rust、`open-web-server`側`sftp.rs`が既に実機検証済みの
   同一バージョン組み合わせ〈0.45系/2系〉を再利用)へ全面書き換え**
   (`src/folder_sync.rs`)。`SmbBackend`と同じ「使い捨てtokio
   ランタイム(`new_current_thread`)を保持しblock_onで同期traitへ
   変換する」パターンを踏襲。ホスト鍵検証は行わない
   (`TrustAnyServerKey`、旧`ssh2::Session::handshake()`も同様に検証
   していなかったため後退ではない、正直な開示としてコード内docに明記)。
2. **実装中に発見・修正した実バグ**: `russh_sftp::client::SftpSession::
   write()`は`OpenFlags::WRITE`のみでファイルを開くため、**新規ファイル
   の作成ができない**(既存ファイルの上書きのみ可能)——`write_file`で
   これを直接使うと新規アップロードが常に`No such file`で失敗する。
   `create()`(`CREATE|TRUNCATE|WRITE`)経由の`File`(`AsyncWrite`実装)へ
   `write_all`+`shutdown`する方式に修正して解消。
3. **デバッグで踏んだ環境固有の罠(教訓として明記)**: 実VPS
   (conoha、`160.251.237.162`)に対する`#[ignore]`統合テストを
   Git Bash経由で実行した際、`RS_SYNC_TEST_SFTP_REMOTE_PATH=/tmp/...`
   という環境変数値がMSYSの自動パス変換で
   `C:/Users/.../AppData/Local/Temp/...`のようなWindowsパスへ書き換え
   られ、一見コードのバグに見える別の失敗(`No such file`)を引き起こした
   ——`MSYS_NO_PATHCONV=1`を付けて解消(このエコシステムで過去にも
   繰り返し記録されている既知の罠パターンと同種)。
4. **検証(実測)**: `cargo test --lib`45件全green(回帰無し)。
   実VPS(conoha)に対する`local_to_sftp_and_back_round_trips_against_a_
   real_vps`(`--ignored`)を`MSYS_NO_PATHCONV=1`付きで実行し、
   **実際に新しいrusshバックエンド経由でlocal→VPS(SFTP新規アップ
   ロード)→別ローカルディレクトリ(SFTP読み取り)の往復が成功する
   ことを実機で確認**(修正前は新規アップロードが上記2.のバグで
   必ず失敗していた)。検証用の一時ファイル・ディレクトリは
   `ssh conoha "rm -rf /tmp/rs-sync-russh-test"`で後片付け済み。
5. **`cargo ndk`でのAndroidクロスビルド**: `ssh2`除去により
   `openssl-sys`がAndroidターゲットの依存グラフから消えたはずのため、
   `cargo ndk -t arm64-v8a -t x86_64 build --release --bin rs-sync`を
   再実行(結果は本エントリ執筆時点で実行中、次のHANDOFF追記で結果を
   記録する)。
- 次にすべきこと: (1) `cargo ndk`クロスビルドの成功確認、(2) 成功したら
  `librssync.so`を`jniLibs/{arm64-v8a,x86_64}/`へ配置しAPKビルド・
  実機インストール・起動確認、(3) VPS+スマホ実機2台でのフェイル
  オーバー実地検証。

## HANDOFF追記(2026-08-07続き2) Android版を「リモートクライアント」から「本体をこの端末で実行」方式へ拡張(open-easy-web方式のProcessBuilder起動)

前回HANDOFF(続き)の「次にすべきこと(1)」に対応。ユーザーから実際の
WireGuard固定IP用`.conf`ファイル(LOLIPOP!固定IPアクセス)を受け取り、
`PersistentKeepalive`が実際に欠落していることを確認・追記した
(ユーザー側でWireGuardアプリへの再インポートが必要、この修正だけでは
端末側には反映されない旨を案内済み)。これとは独立に、本項の本体
(Android版RS-Sync)の拡張を実施。

1. **新規`LocalServerConfig.kt`**: 「本体をこの端末で実行する」機能の
   有効/無効フラグ(既定無効、後方互換)・VPS側`/healthz`URL
   (`primaryHealthzUrl`、`RS_SYNC_PRIMARY_HEALTHZ_URL`環境変数として
   ネイティブプロセスへ渡す)・ローカルポート(既定`18095`)を
   `SharedPreferences`で保持。
2. **`MainActivity.kt`拡張**: 新規ボタン「⚙️ この端末で本体を実行する
   設定」(有効化+VPS `/healthz` URL入力ダイアログ)・「🖥️ 本体をこの
   端末で起動」を追加。`startLocalServerProcess()`
   (`open-easy-web/android::startServerProcess()`と同じ
   `ProcessBuilder`+`jniLibs`同梱パターン、バイナリ名`librssync.so`
   ——`cargo ndk`でのクロスビルド成果物をこの名前で`jniLibs/<abi>/`へ
   配置する想定)が、`RS_SYNC_DATA`(端末内`filesDir/rs-sync-data/
   store.json`)・`RS_SYNC_PORT`(既定18095)・`RS_SYNC_REQUIRE_AUTH=false`
   (ループバックのみ到達可能なため認証不要、既存の`rs-sync-demo`運用と
   同じ判断)・`RS_SYNC_PRIMARY_HEALTHZ_URL`(設定されていれば、
   前回実装した`scheduler.rs`のフェイルオーバーロジックがVPS生存中は
   この端末の同期ジョブ実行をスキップする)を環境変数として渡して起動する。
   起動後は自動で`/healthz`疎通確認→成功なら`serverUrlInput`をローカル
   URLへ切り替えて既存の`startPeriodicPolling()`をそのまま再利用。
   `onDestroy()`でプロセスを道連れに終了(フォアグラウンドサービス化は
   今回スコープ外、既存のバックグラウンド常駐化の課題と同じ)。
3. **既定は無効のまま**(後方互換): 有効化しない限り、従来通り
   「リモートクライアント」として動作し続ける(既存の`connectButton`/
   `openBrowserButton`のロジックは無変更)。
4. **検証**: `gradle :app:compileDebugKotlin`・`:app:assembleDebug`
   ともに**BUILD SUCCESSFUL**(`--offline`、キャッシュ済みGradle
   8.11.1使用)。`librssync.so`は未同梱のため`mergeDebugNativeLibs`は
   `NO-SOURCE`(想定通り)——`binaryPath.exists()`チェックにより、
   未ビルド状態で起動を試みても「ERROR: native binary not found」と
   ログへ明示し、黙って失敗しない設計にしてある。
5. **正直な開示・未着手**: (1) `cargo ndk -t arm64-v8a -t x86_64 build
   --release --bin rs-sync`での実クロスビルド・`jniLibs`への実配置・
   実機/エミュレータでの実際の起動確認はいずれも今回未実施
   (Kotlin側の実装・ビルド成功の確認までに留まる)。(2) VPS+スマホ
   実機2台での実際のフェイルオーバー動作(VPS停止時にスマホ側が
   代行開始すること)の実地検証も未実施。(3) `open-easy-web`と異なり
   RS-Syncは固定アカウント制の認証を持たないため`OPEN_EASYWEB_
   FIXED_ACCOUNT_EMAIL`相当の必須環境変数チェックは不要——代わりに
   `RS_SYNC_REQUIRE_AUTH=false`で認証自体を無効化する設計とした
   (ループバックのみ到達可能なため実害は低いと判断、正直な開示として
   明記)。
- 次にすべきこと: (1) `cargo ndk`での実クロスビルド+`librssync.so`を
  `jniLibs/{arm64-v8a,x86_64}/`へ配置、(2) 実機/エミュレータでの
  「本体をこの端末で起動」ボタンの実タップ確認、(3) VPS+スマホ実機
  2台でのフェイルオーバー実地検証、(4) WireGuard `.conf`修正後、
  実際に外部からアクセス可能になったかのユーザー確認待ち。

## HANDOFF追記(2026-08-07続き) VPS/スマホ二重稼働時の重複実行回避(フェイルオーバー方式)+テスト強化

ユーザー指示「RS-SyncはVPSとスマホの二箇所にインストール予定。どちらかが
生きていれば、重複しないで稼働させたい」+「Androidスマホにも本体を
インストールしたい(従来のリモートクライアント方式から変更)」+
「rs-syncのテスト強化をして」への対応。

1. **排他方式の確認(ユーザー選択)**: VPSを常に優先(primary)、スマホ側
   インスタンスはVPSの`/healthz`への死活監視で「VPSが不通の間だけ」
   同期ジョブを代行する片方向フェイルオーバー方式を採用(共有ロック
   ファイル方式ではなく、追加インフラ不要でシンプルな方を選択)。
2. **実装**(`src/model.rs`/`src/scheduler.rs`): `AppState`に
   `primary_healthz_url: Option<String>`
   (`RS_SYNC_PRIMARY_HEALTHZ_URL`環境変数、VPS側には設定しない・
   スマホ側インスタンスにのみ設定する運用)を追加。
   `run_scheduler_loop`の毎分tickの冒頭で、この値が設定されている
   場合のみ`check_primary_alive()`(3秒タイムアウトの`reqwest::blocking`
   GET、`spawn_blocking`経由)でVPS側`/healthz`への到達性を確認し、
   到達できれば`continue`でこのtickのジョブ実行(gitジョブ・フォルダ
   同期ジョブとも)をまるごとスキップする。VPS不通時のみ通常通り実行する
   ——ネットワークエラー・非200応答はいずれも「primary不通」(=実行すべき)
   として安全側(実行する側)に倒す設計。
3. **Android版の位置づけ変更(今回はサーバー側の土台のみ、Android実装は
   未着手)**: 従来の「リモートクライアント専用」設計(`open-easy-web`と
   同様の`ProcessBuilder`起動)から、`open-easy-web`方式(スマホ上で
   本体〈`cargo ndk`クロスビルド〉を`ProcessBuilder`起動、
   `RS_SYNC_PRIMARY_HEALTHZ_URL`にVPS側の公開URLを設定)へ変更する方針を
   ユーザーと確認した。**今回のパスではAndroidアプリ側(`android/`)の
   改修は未着手**——サーバー側の排他ロジック(上記2.)のみ実装した。
4. **テスト強化**: `scheduler.rs`に新規`failover_tests`モジュール
   (実TCPモックサーバーで200/非200/接続不可の3パターンを検証、
   `check_primary_alive`の回帰テスト3件)。`cargo test --lib`は
   42→**45件全green**(新規3件、既存42件は無回帰)。
5. **正直な開示・未着手**: (1) Android側`android/`の「リモート
   クライアント」から「本体インストール」への設計変更自体(UI・
   `ProcessBuilder`起動ロジック・`RS_SYNC_PRIMARY_HEALTHZ_URL`環境変数の
   設定導線)はまだ実装していない——次回セッションでの着手事項。
   (2) 実際にVPS+スマホの2台構成で、VPS停止時にスマホ側が実際に
   同期を代行し始めることの実機検証は未実施(ロジック単体のテストのみ)。
- 次にすべきこと: (1) `android/`をopen-easy-web方式(本体埋め込み・
  `ProcessBuilder`起動)へ改修、(2) `RS_SYNC_PRIMARY_HEALTHZ_URL`を
  Android側の設定画面から入力できるようにする、(3) 実機2台
  (VPS+スマホ)でのフェイルオーバー実地検証。

## HANDOFF追記(2026-08-07) タブレットエミュレータでsw600dpレイアウト実機検証+実バグ1件発見・修正

前回HANDOFF(2026-08-05)の「次にすべきこと(1) タブレット実機/エミュレータ
での`sw600dp`レイアウトの見た目確認」に対応。

1. **タブレットAVD新規作成**: この開発機にAndroid SDK
   (`%LOCALAPPDATA%\Android\Sdk`)・emulator・system-image
   (`android-37.0/google_apis_playstore_ps16k/x86_64`)が導入済み
   だったが、`avdmanager`コマンド自体は同梱されておらず(cmdline-tools
   未導入)、AVD定義が1つ(`Pixel_9_Pro`、電話サイズ)しか無かった。
   `avdmanager`を使わず`~/.android/avd/rs_sync_tablet.avd/config.ini`を
   直接作成する方式で、10.1インチ相当タブレット
   (`hw.lcd.width=2560`/`height=1600`/`density=213`、
   smallest-width計算で約1922dp相当、sw600dp/sw720dpどちらの
   リソースバケットにも該当)のAVDを新規作成し、実際に起動できる
   ことを確認した。
2. **実機(エミュレータ)起動+APKインストール+画面遷移確認**:
   `%USERPROFILE%\.gradle\wrapper\dists`に既存のGradle 8.11.1
   配布物が見つかったため(`gradle`コマンド自体はPATH上に無い環境
   だった)、そのパスから直接`gradle.bat :app:assembleDebug`を実行し
   `BUILD SUCCESSFUL`。生成された`app-debug.apk`をタブレットAVD
   (`emulator-5554`)へ`adb install`、`ProfileSelectActivity`を起動して
   実際にスクリーンショットで画面を確認した(起動直後にSwiftShader
   ソフトウェアレンダリングの影響とみられるSystemUIの一時的なANR
   が発生したが、待機で自然に回復・実害なし)。
3. **発見した実バグ**: `layout-sw600dp/activity_main.xml`・
   `layout-sw600dp/activity_profile_select.xml`の両方で、内側の
   `LinearLayout`が`android:layout_width="match_parent"`のまま
   `android:maxWidth="720dp"`を指定していた。Android仕様上
   `android:maxWidth`は`layout_width="wrap_content"`の場合のみ有効
   ("幅720dp上限+中央寄せ"というレイアウト意図が実際には機能せず)、
   実機スクリーンショットで実際に画面全幅(2560px)へ左寄せで
   伸びきって表示されることを確認した(前回HANDOFFで「ビルド成功の
   確認まで」と書いた際は、この見た目の破綻を見逃していたことになる)。
   `layout_width`を`wrap_content`に変更して再ビルド・再インストール・
   再スクリーンショットし、中央寄せ+720dp上限が実際に機能する
   ことを確認した(`ProfileSelectActivity`・`MainActivity`の両画面で
   確認済み)。open-easy-web/open-web-server側の同一パターンを踏襲した
   実装だったため、同種のバグが他リポジトリにも存在する可能性がある
   (今回はrs-sync内の修正のみ実施、横展開の要否は未判断)。
4. **正直な開示・未着手事項**:
   - 今回検証したのはタブレット**エミュレータ**であり、実機タブレット
     (物理デバイス)での確認はまだ行っていない。
   - macOS版launchd・Linux版systemd --user実機検証は、依然として
     この開発環境(Windows)では実施不可能(未着手のまま)。
   - Gitea/Gitbucket/GitLab/Bitbucketの実サーバー確保時の実機検証は
     引き続き未着手(実インフラが無い)。
   - VPSデプロイ手順の独立ドキュメント化は今回も未着手。
   - `cargo build --release`を今回のセッションでも実行しようとしたが、
     タイムアウトのため完走確認まではできなかった(Androidエミュレータ
     関連の作業に時間を要したため。コード変更はAndroidの`.xml`のみで
     Rust側に変更は無いため、直近のHANDOFF(2026-08-05)で確認済みの
     `cargo test --lib`green状態からの回帰は無いと考えられるが、
     今回のセッションでの再実行確認はできていない)。
   - 他プロジェクト(open-easy-web/open-web-server等)の同一パターンへの
     横展開要否は未判断。
  - 次にすべきこと: (1) 実機タブレット(物理デバイス)での見た目確認、
    (2) open-easy-web/open-web-server等、同一の`maxWidth`+
    `layout_width="match_parent"`パターンを使っている他リポジトリに
    同種のバグが無いか横展開確認、(3) 実macOS/Linux環境でのlaunchd/
    systemd --user実機検証、(4) Gitea/Gitbucket/GitLab/Bitbucketの
    実サーバー確保時の実機検証、(5) VPSデプロイ手順の独立ドキュメント化
    の要否判断、(6) 次回セッションで`cargo build --release`/
    `cargo test --lib`の完走を再確認。

## HANDOFF追記(2026-08-05) PC/VPS/スマホ/タブレット全対応の棚卸し+実機検証+実バグ1件発見・修正、プロバイダ対応は既に完備と確認

ユーザー指示「RS-SyncをPCにもVPSにもスマホにも(追ってタブレットも)適用
可能にしたい」+「同期先プロバイダをGitHub・Gitbucket・Bitbucket・Gitea・
open-giteaの全てに対応させて」への対応。

1. **棚卸し結果**:
   - **デスクトップ(PC)**: `install.sh`(Linux/macOS、cargoビルド+
     systemd --user/launchd登録)・`install.ps1`(Windows、cargoビルド+
     Task Scheduler登録)とも既存。前回HANDOFFの「Windows Task Scheduler
     登録は管理者PCで実機成功済み」の記載通り。
   - **VPS**: `https://easy-web.tokyo/rs-sync/`で本番稼働中
     (`rs-sync.service`、systemd)。デプロイ手順自体は各HANDOFFに
     散在する形で記録済みだが、まとまった「VPSデプロイ手順書」は
     無い(今回はドキュメント整備までは着手せず、既存の運用実績で
     代替可能と判断——次回まとまった手順化の要否を再検討)。
   - **Android(スマホ)**: `ProfileSelectActivity`→`MainActivity`は
     設計通り**リモートクライアント**(別ホストで動くRS-Syncインスタンスの
     `/healthz`へポーリング疎通確認+「ブラウザで開く」で既存WebUIへ
     委ねる)であることをソース(`MainActivity.kt`/`PowerProfile.kt`)を
     読んで確認した。RS-Sync本体(gitクローン・poemサーバー)をAndroid上で
     直接実行する経路は無い。
   - **タブレット**: `layout-sw600dp/activity_main.xml`は既存だったが、
     初期画面`activity_profile_select.xml`にはsw600dp版が無かった
     (見落とし)。`layout-sw600dp/activity_profile_select.xml`を新規追加
     (幅720dp上限+中央寄せ、他リポジトリ〈open-easy-web/
     open-web-server〉と同じ簡素なパターン)。
   - **同期先プロバイダ**: `src/provider.rs`を確認したところ、
     **GitHub・OpenGitea・Gitea・Gitbucket・GitLab・Bitbucketの6種類が
     全て既に実装済み**(`provider_for()`の`match`に全バリアント有り、
     `static/index.html`の`<select>`にも全選択肢が既に配線済み)。
     過去のHANDOFF通り、GitHub・OpenGiteaは実機検証済み、
     Gitea/Gitbucket/GitLab/Bitbucketは公開API仕様に基づく実装のみで
     実サーバーが無く未検証、という状態は変わっていない——**「対応させて
     ほしい」という要望自体は既に満たされていた**(新規プロバイダの
     追加実装は不要だった)。
2. **新規実施: モックHTTPサーバーでのプロバイダ単体テスト追加**:
   実アカウント/実サーバーが無いGitea/Gitbucket/GitLab/Bitbucket/
   open-giteaについて、外部crate(wiremock等)を追加せず`std::net::
   TcpListener`のみで最小限のモックサーバーを実装し、`list_repos`が
   実際に期待するパス・認証ヘッダー形式(`token`/`Bearer`/
   `PRIVATE-TOKEN`)でリクエストを送っていることを検証する回帰テストを
   6件追加(`src/provider.rs`)。**実サーバーとの互換性までは保証しない
   (正直な開示は変えていない)**が、実装が意図通りのリクエストを
   組み立てていることは実際のTCP通信で固定化された。
3. **Windows実機での実インストール検証**: `RS_SYNC_HOME`をスクラッチ
   ディレクトリに向けて`install.ps1`を実際に実行し、git clone→
   `cargo build --release`→起動スクリプト生成まで完走することを確認
   (Task Schedulerの対話質問には`N`で応答、既に前回HANDOFFで登録自体は
   実機確認済みのため今回はスキップ)。ビルド中、並行して走らせていた
   別のcargoプロセスとの資源競合とみられる`rustc`の一過性クラッシュ
   (`STATUS_STACK_BUFFER_OVERRUN`)が発生したが、cargoの再試行で最終的に
   `rs-sync.exe`の生成まで成功した(コード側の不具合ではなく、この
   検証セッション固有の並行実行の影響と判断)。
4. **`cargo build --release`/`cargo test --lib`実施**: 本体リポジトリ
   (`F:\runo\rs-sync`)で単独実行し、いずれも成功(`cargo test --lib`は
   44件中42件green・2件`#[ignore]`〈実VPS/実ルーター用〉、新規6件含む)。
5. **Android実機ビルド+インストール+起動+疎通確認まで完全実施**
   (今回、初めてこの制約〈ネットワーク分離〉を回避できた): 実機
   `moto g53y 5G`(`ZY22J7RFND`)がこのセッションでは`adb devices`に
   正常に出現し(この開発機にAndroid SDK platform-toolsが既に導入済み
   だったため、前回セッションで詰まっていたUSBドライバ/ネットワーク
   分離の問題を今回は踏まずに済んだ——環境差によるものと考えられる)、
   `gradle :app:assembleDebug`→**BUILD SUCCESSFUL**→
   `adb install`→実機で起動→スクリーンショットで画面遷移
   (プロファイル選択→通常モード→メイン画面)を実際に確認、「接続/
   疎通確認」ボタンをタップして**実際に本番VPS
   (`https://easy-web.tokyo/rs-sync/healthz`)への実HTTPリクエストが
   200 okを返すところまで実機で確認できた**(モックではない、実際の
   スマホ→実際のインターネット→実際のVPSの往復)。
6. **上記の過程で発見・修正した実バグ**: `PowerProfile.kt`の
   `loadServerUrl()`のデフォルトURLが`https://easy-web.tokyo/RS-Sync`
   (大文字)になっており、`strings.xml`の`server_url_hint`
   (`https://easy-web.tokyo/rs-sync`、小文字)と食い違っていた。
   nginxの`location`マッチは大文字小文字を区別するため、初回起動時に
   ユーザーがヒントを見ずにそのまま「接続/疎通確認」を押すと**大文字
   パスは実際には存在せず404になっていたはず**(実機で修正前の
   デフォルト値のまま接続を試して初めて気づいた)。小文字
   `https://easy-web.tokyo/rs-sync/`へ修正し、修正後に実機で200 okを
   確認済み。地味だが、まさに「PCにもVPSにもスマホにも」という
   今回の目的に直結する導線上の実障害だった。
7. **正直な開示・未検証事項**:
   - macOS版launchd登録・Linux版systemd --user登録は、依然としてこの
     開発環境(Windows)では実機検証できていない(コードレビューのみ)。
   - タブレット実機/タブレットエミュレータでの`layout-sw600dp`の
     見た目確認は今回未実施(スマホ実機での確認のみ、sw600dp
     リソースが正しくビルドに含まれることは`assembleDebug`成功で
     確認済みだが、実際の大画面での表示崩れの有無は未確認)。
   - Gitea/Gitbucket/GitLab/Bitbucketの4プロバイダは、今回追加した
     モックサーバーテストによりリクエスト形式の正しさは固定化された
     ものの、引き続き実サーバーでの応答互換性は未検証(実インフラ
     構築は本タスクのスコープ外と判断、従来の判断を維持)。
   - VPSへのデプロイ手順を独立したドキュメントとしてはまとめていない
     (各HANDOFFに散在したまま)。
  - 次にすべきこと: (1) タブレット実機/エミュレータでの`sw600dp`
    レイアウトの見た目確認、(2) 実macOS/Linux環境でのlaunchd/
    systemd --user実機検証、(3) Gitea/Gitbucket/GitLab/Bitbucketの
    実サーバー確保時の実機検証、(4) VPSデプロイ手順の独立ドキュメント化
    の要否判断。

## テスト

`tests/sync_integration.rs`——ローカルのbareリポジトリ2つ(モックではなく
実際の`git init --bare`/`clone`/`push`)を使い、一方向・双方向それぞれの
同期が実際にコミットを反映することを検証。`ProviderKind::Local`という
テスト/開発専用の擬似プロバイダ(実在のホスティングサービスではない、
ファイルパスを直接扱うだけ)を使用。

```
cargo test --test sync_integration -- --test-threads=1
```

(cwdをテスト内で変更するため`--test-threads=1`必須。)

## HANDOFF追記(2026-08-03続き2) デスクトップ向けインストーラーmacOS/Windows対応+Android版アプリシェル新規実装

ユーザー指示「デスクトップ向けインストーラー(Windows/Linux/Mac)の整備して
Androidスマホとタブレットも一緒に整備して、iPhoneは後回しで良いです」。

1. **`install.sh`にmacOS対応を追加**: 従来Linux専用(systemd --user
   決め打ち)だったのを`uname -s`でOS判定し、macOSでは`launchd`の
   ユーザーagent(`~/Library/LaunchAgents/tokyo.aon.rs-sync.plist`、
   `RunAtLoad`+`KeepAlive`でsystemdの`enable --now`+`Restart=on-failure`
   相当を実現)を登録するようにした。
2. **`install.ps1`にWindows常駐化を追加**: 従来は手動起動スクリプトの
   生成のみで「サービス登録はしない」と明記されていたが、Task Scheduler
   タスク(ログオントリガー+`RestartCount 999`で自動再起動)を対話的に
   登録できるようにし、Linux/macOSの自動起動機能と揃えた。
3. **Android版アプリシェルを新規実装**(`android/`、
   `open-redmine/android`のリモートクライアント設計をそのまま移植・
   RS-Sync向けに文言調整): RS-Sync本体をAndroid上で実行するのではなく、
   リモートインスタンスの`GET /healthz`へ疎通確認し、「ブラウザで開く」で
   既存のWebUIへ委ねる設計。3電源プロファイル(省電力/通常/常時電源接続)・
   スマホ/タブレット両レイアウト(`layout`/`layout-sw600dp`)は参照実装と
   同一パターン。
4. **検証(実測)**: `cargo test --lib`36件全green(回帰無し)。
   `gradle :app:assembleDebug`→**BUILD SUCCESSFUL**、
   `app-debug.apk`(約3.24MB)を実際に生成することを確認。
   `bash -n install.sh`・PowerShellの`Parser::ParseInput`でinstall.ps1の
   構文検証済み。
5. **正直な開示**: (1) macOS版launchd・Windows版Task Scheduler登録は
   いずれもこの開発環境(Windows)では実機検証できていない(スクリプトの
   コードレビュー+構文検証のみ)。(2) Android実機/エミュレータでの
   起動・`/healthz`実疎通確認は今回未実施(ビルド成功の確認まで)。
   (3) iPhone/iPad対応はユーザー指示により後回し
   (`open-easy-web/IOS_FEASIBILITY_MEMO.md`に実現可能性調査を記録済み)。
  - 次にすべきこと: (1) 実macOS環境でのlaunchd登録実地確認、
    (2) 実Windows環境でのTask Scheduler登録実地確認、(3) Android実機/
    エミュレータでの起動確認、(4) これらのインストーラー整備を
    他リポジトリ(open-easy-web等)へも横展開するか判断。

## HANDOFF追記(2026-08-03続き5) 別のWiFiルーター(TP-Link)でSMB実機検証成功+実バグ1件を発見・修正

直前エントリでASUS RT-AC65U(SMB1専用)への接続に失敗した後、ユーザーが
別のルーター(TP-Link AX6600 Wi-Fi 6、USBストレージ+Samba共有
「TP-Share」)を用意してくれたため、そちらで再検証した。

1. **接続・認証・共有一覧取得に成功**: `smb2::connect`→
   `list_shares()`で実際にSMB 2.0.2でネゴシエートし、共有`G`を検出。
   ASUS機がSMB1専用だったのとは異なり、TP-Link機はSMB2/3に対応して
   おり、`smb2`crateと問題なく通信できることを確認した(=`SmbBackend`
   実装自体は正しく、前回の失敗は特定ルーターのSMB1限定という個体差
   だったことが裏付けられた)。
2. **発見・修正した実バグ**: 共有ルート(既存の`.minidlna`/`.TPDLNA`
   フォルダ含む)を一覧・読み取りしたところ、`.minidlna/files.db`
   (77824バイト)の読み取りで
   `file is 77824 bytes, larger than the server's 65536-byte
   single-read limit; use read_file_pipelined for files this size`
   というエラーが発生した。原因は`SmbBackend::read_file`が単発
   (non-pipelined)の`read_file`を使っており、サーバーがネゴシエート
   した最大読み取りサイズ(このルーターでは64KB)を超えるファイルを
   一切読めなかったこと(`write_file`側は元々`write_file_pipelined`を
   使用済みで、`read_file`側だけ対称性が崩れていた)。
   `client.read_file_pipelined`へ変更して解消。
3. **`SmbBackend`経由の実機テストを新規追加**: `run_folder_sync()`
   (プロダクションコードと同じ経路)でlocal→remote(実SMB書き込み)→
   remote→local(共有ルート全体、大きい既存ファイル含む一覧+読み取り)を
   実施し、アップロードしたテストファイルの内容が正しく往復することを
   確認した(`local_to_smb_and_back_round_trips_against_a_real_router`、
   `#[ignore]`付き)。修正後、実際にこのテストがpassすることを確認
   (修正前は`.minidlna/files.db`の読み取りで失敗していた)。
4. **検証(実測)**: `cargo test --lib`36件全green(回帰無し)+実機
   テスト2件(SFTP・SMB)を`--ignored`で個別実行しいずれもpass。
   実機上に残ったテストファイル(`rs-sync-smb-realdevice-test.txt`・
   `smb-roundtrip-<pid>.txt`)は検証用の一時スクリプトで削除済み
   (実機を汚さないよう後片付け)。VPS本番(`rs-sync`・
   `rs-sync-demo`)へも反映・再起動、両サービスとも`active`を確認。
5. **正直な開示・結論**: 「WiFiルーターのUSB共有」と一括りにしても
   機種によってSMB1専用/SMB2対応が分かれる(ASUS RT-AC65U vs TP-Link
   AX6600の実例)。今回の`SmbBackend`(SMB2/3専用の`smb2`crateベース)は
   **SMB2/3対応ルーター/NASでは実際に正しく動作する**ことを実機で
   確認できたが、SMB1専用の旧いルーターは引き続きサポート対象外
   (直前エントリの「次にすべきこと」に記載の設計判断は保留のまま)。
  - 次にすべきこと: (1) SMB1対応の要否再検討(引き続き保留、直前
    エントリ参照)、(2) Android実機検証(ネットワーク分離により保留中、
    別環境での再挑戦を検討)、(3) 他のNAS/ルーター機種でのさらなる
    実機検証(任意)。

## HANDOFF追記(2026-08-03続き4) 実機検証まとめ: Task Scheduler成功、Android実機はネットワーク分離で保留、SMBは実ルーターがSMB1のみ対応と判明

ユーザーが実際に管理者権限のWindows PC・Android実機(FCNT WE2 Plus)・
WiFiルーター(ASUS RT-AC65U、USBストレージ+Samba共有)を用意し、
順に実機検証を行った(2026-08-03、同日中の続きセッション)。

1. **Windows Task Scheduler登録: 実機で成功を確認**。ユーザーに管理者
   PowerShellで実際に`Register-ScheduledTask`→`Start-ScheduledTask`を
   実行してもらい、`http://127.0.0.1:18095/healthz`が実際に`200 ok`を
   返すことを確認した(=タスクが実際にログオントリガーで起動し、
   `rs-sync.exe`が正しく立ち上がった証拠)。**`install.ps1`のWindows
   常駐化機能は実環境で動作確認済みとなった**。
2. **Android実機(USB経由)**: FCNT製「WE2 Plus」を用意してもらい
   USB接続を試みたが、PC側では単純な「USB大容量記憶装置」としてのみ
   認識され、MTPモード切替後も`adb devices`に一切出現しなかった。
   Google公式USBドライバの手動インストールも試したが変化なし
   ——キャリア/メーカー側でADB自体を制限している可能性が高いと判断。
3. **Android実機(WiFiワイヤレスデバッグ経由)**: ペアリングコード+
   IP:ポートを複数回取得し`adb pair`を試したが
   `protocol fault(couldn't read status message)`で失敗。
   `Test-NetConnection`で生TCP接続自体が`False`だったことから、
   **アプリ層以前のネットワークレベルでの遮断**と判明——このPCが
   参加する企業ネットワーク(`aon`ドメイン、SSID`aon.tokyo AP AS 5G 2`)の
   クライアント分離(AP アイソレーション)が原因である可能性が高い。
   Android実機検証はこの制約により保留とした。
4. **SMB(WiFiルーターのUSBストレージ共有)**: ASUS RT-AC65Uの管理画面で
   Samba共有を確認・有効化(「Samba 共有」タブ、共有名
   `RT-AC65U-3FD8`)し、ポート445への実TCP到達を確認した上で、
   `smb2`crateによる実接続を試みた——**SMB2 Negotiateリクエスト送信
   直後にサーバー側から切断される**という結果になった。念のため
   Windows標準のSMBクライアント(`net use`)でも同じ共有への接続を
   試したところ、こちらも`System error 64`(接続不可)で失敗——
   **同じ症状が異なる2つのSMB2/3クライアント実装で再現した**ため、
   コード側の不具合ではなく、**このルーターのSamba実装がSMB1
   (旧世代プロトコル)のみに対応しており、SMB2/3専用の`smb2`crateとは
   そもそもプロトコルレベルで互換性が無い**と判断した(Windows 11は
   既定でSMB1クライアントが無効化されているため、Windows自身の
   `net use`も同じ理由で失敗したと推測される、こちらは管理者権限が
   必要な`Get-WindowsOptionalFeature`で最終確認までは至っていない)。
5. **正直な開示・今後の対応方針**: SMB1のみ対応の家庭用ルーターは
   相当数現存すると考えられるため、`SmbBackend`をSMB1(CIFS)にも
   対応させるか(`smb2`crateはSMB2/3専用のため、SMB1対応には別crateまたは
   `pavao`〈libsmbclient FFIバインディング、SMB1/2/3全対応〉への切り替えが
   必要)、あるいは「SMB2/3対応ルーター/NASのみサポート」と明確に
   スコープを絞るかは次回判断すること。今回検証した実機(ASUS
   RT-AC65U)はSMB1専用だったため、少なくとも現状の実装ではこの
   ルーターを使えないという実害が確認された。
  - 次にすべきこと: (1) `SmbBackend`のSMB1対応要否の判断(`pavao`crateへの
    切り替え検討、ただしlibsmbclientネイティブ依存が入るためクロス
    プラットフォームビルドへの影響を要確認)、(2) SMB2/3対応の別の
    ルーター/NAS実機があれば再検証、(3) Android実機検証はネットワーク
    分離の制約が無い環境(モバイルルーター等)で再挑戦、(4) Windows
    SMB1クライアント状態の管理者権限での最終確認。

## HANDOFF追記(2026-08-03続き3) Windows Task Scheduler登録を実際に試行、この開発環境固有の権限制約を発見(正直な開示)

この開発環境自体がWindowsであるため、`install.ps1`のTask Scheduler
登録部分を実際に動かして検証を試みた。

1. **実施**: `whoami`で現在のユーザーが`aon\norukia`(ドメインアカウント、
   非管理者、`IsInRole(Administrator)`が`False`)であることを確認した
   上で、`Register-ScheduledTask`を実際に呼び出した。
2. **結果**: `Access is denied`(HRESULT 0x80070005)で失敗。ログオン
   トリガーのみを使う per-user タスク登録は通常、管理者権限を要求しない
   Windows標準機能だが、このドメイン参加済みマシンにはグループポリシー等で
   Task Scheduler書き込みが追加制限されている可能性が高い(スクリプト側の
   実装不備によるものではなく、この特定の開発環境固有の権限制約と判断)。
3. **代替検証**: 生成されるlaunchd plist(macOS向け)のXML構文が正しい
   ことは`python -c "xml.dom.minidom.parse(...)"`で別途確認した(整形式
   であることの裏付け、実際のlaunchd登録自体はmacOS実機が必要)。
4. **正直な開示**: 上記により、`install.ps1`のTask Scheduler登録機能・
   `install.sh`のlaunchd登録機能とも、**このセッションでは実環境での
   最終確認(実際にタスクが起動しrs-syncプロセスが立ち上がること)が
   できていない**——コードレビュー+部分的な構文検証までに留まる。
   次回、管理者権限のある個人所有Windows機・実macOS環境で改めて確認
   すること。
  - 次にすべきこと: (1) 管理者権限のあるWindows環境でのTask Scheduler
    実地確認、(2) 実macOS環境でのlaunchd実地確認、(3) Android実機/
    エミュレータでの起動確認(未着手のまま継続)。

## HANDOFF追記(2026-08-03続き) SMBバックエンドを追加(WiFiルーターUSB共有・市販NAS対応)

ユーザー指示「端末間ドライブ同期+自動バックアップに、WiFiルーターに
接続のUSBメモリーや外付けHDDやNASなども対応...に着手して」への対応
(デスクトップ優先+WiFiルーターUSB/HDD対応を同時に進める方針、ユーザー
選択済み)。

1. **背景**: 家庭用WiFiルーター(バッファロー・NECアテルモ等)のUSB
   ストレージ共有機能・市販NASの大半はSSH/SFTPではなく**SMB
   (Windowsファイル共有、CIFS)**でのみアクセス可能。既存の
   `FolderEndpointKind`(`Local`/`Sftp`)では対応できなかった。
2. **実装**: `smb2`crate(Pure-Rust SMB2/3クライアント、`libsmbclient`等の
   ネイティブ依存無し)を追加、`FolderEndpointKind::Smb`+`SmbBackend`
   (既存の`FolderBackend`トレイトへ統一実装)を新設。`smb2`crateは
   tokio非同期APIのみのため、接続ごとに専用の使い捨てtokioランタイムを
   保持し`block_on`する設計(`open-easy-web`の`dist_sync.rs`が
   `SftpBackupTarget`で採用している「使い捨てランタイム」パターンと同じ)。
   `FolderEndpoint`に`share: String`フィールド(`#[serde(default)]`で
   既存データとの後方互換維持)を追加。UI(`static/index.html`)にも
   種類選択肢・共有名入力欄・日英ラベルを追加。
3. **検証(実測)**: `cargo build`/`cargo test --lib`36件全green
   (回帰無し)。VPS本番(`rs-sync`・`rs-sync-demo`両サービス)へも
   `git pull`→`cargo build --release`→`systemctl restart`まで実施、
   両サービスとも`active`、`https://easy-web.tokyo/rs-sync/`・
   `/rs-sync/demo/`とも200を確認。
4. **正直な開示**: この開発環境には実際のWiFiルーターUSB共有・市販NAS
   実機が無く、**SMB接続自体の実機検証はできていない**(`smb2`crateの
   公開APIどおりに実装したのみ、SFTPの時と違い実機での往復確認が
   まだ済んでいない)。次回、実際のルーター/NAS機器で接続確認を行うこと。
  - 次にすべきこと: (1) 実ルーター/NAS実機でのSMB接続確認、
    (2) デスクトップ(Windows/Linux/Mac)向けのインストーラー付き
    同期クライアント本体の設計・実装(今回はバックエンドのプロトコル
    対応のみ、常駐型クライアントアプリ自体は別途)、(3) iOS/iPadOS対応は
    `open-easy-web/IOS_FEASIBILITY_MEMO.md`に実現可能性調査を記録済み
    (今回は実装未着手、ユーザー指示により次回持ち越し)。

## HANDOFF追記(2026-08-03) フォルダ同期(SFTP)を実VPSで初検証、実バグ1件を発見・修正

ユーザー指示「RSyncのVPSやレンタルサーバーのフォルダーやGithub...
などの連携対応動作確認」の続き。これまで「実SFTPサーバーが無く未検証」
と記載していたフォルダ同期(`folder_sync.rs`)を、実際にconoha VPS
(SSH鍵認証、`~/.ssh/conoha-vps.pem`)へ接続して検証した。

1. **発見した実バグ**: `SftpBackend`の`read_file`/`write_file`/`stat`が
   `self.base.join(rel_path)`(`std::path::Path::join`)でリモートパスを
   組み立てていたが、**Windows開発機では`Path::join`/`push`がホストOSの
   セパレータ(バックスラッシュ)を挿入する**ため、既存の文字列が
   `/`区切りでも、結合点だけ`\`が混入したパス(例:
   `/root/dest\file.txt`)を生成していた。SFTPは常にUnix系のリモート
   パスを期待するため、これがそのままリモートサーバーへ送られると
   `no such file`(SFTP(2))で失敗する。ローカル↔ローカル同期
   (`LocalBackend`)はネイティブOSパスのままでよいため影響を受けず、
   これまでのテストで検出されなかった。
2. **修正**: `join_unix_path()`ヘルパーを新設し、`SftpBackend`側の全ての
   リモートパス組み立て(`read_file`/`write_file`/`stat`+親ディレクトリ
   作成ループ)をこの関数経由に統一。ホストOSに関わらず常に`/`区切りの
   文字列として結合してから`Path`化する。
3. **実機検証(実測、モックではない)**: 新規`#[ignore]`テスト
   `local_to_sftp_and_back_round_trips_against_a_real_vps`
   (open-redmineのGitLab/Bitbucket実ネットワークテストと同じパターン、
   `RS_SYNC_TEST_SFTP_*`環境変数で実VPSの接続情報を渡す)を追加し、
   実際に(a) ローカル→VPS(SFTP書き込み)、(b) VPS→別のローカル
   ディレクトリ(SFTP読み取り)の往復で内容が一致することを確認した。
   **ハマった点(正直な開示)**: Git Bash(MSYS)環境で`/root/...`形式の
   環境変数をそのまま渡すと、MSYSのパス自動変換機能が
   `C:/Program Files/Git/root/...`のようなWindowsパスへ勝手に書き換えて
   しまい、一見コードのバグのように見える別の失敗を引き起こした
   (`MSYS_NO_PATHCONV=1`で回避、今回の本当のバグ〈上記1〉とは別の
   テスト環境固有の罠として切り分けて記録)。`cargo test --lib`
   36件全green(回帰無し)。
4. **正直な開示・残る範囲**: (1) Gitea(OSS)・GitBucket・GitLab・
   Bitbucketの各プロバイダは引き続き実サーバーが無く未検証のまま
   (このリポジトリのスコープでは新規インフラ構築は行わない判断)。
   (2) フォルダ同期の双方向マージ・差分転送(rsync的なブロック単位
   転送)は引き続き対象外(モジュールdocの既存の正直な開示通り)。
  - 次にすべきこと: (1) 実際のSFTP folder syncジョブをUI経由で作成し、
    スケジューラ実行での実地確認(今回は`run_folder_sync()`を直接
    呼ぶ形の検証、UI/スケジューラ経由のE2Eは未実施)、(2) 他の
    プロバイダ(Gitea/GitBucket/GitLab/Bitbucket)の実サーバー確保。

## HANDOFF追記(2026-08-01) OpenGiteaプロバイダの実機再検証+空トークン時の実装統一(ユーザー指示「RSyncのVPSやレンタルサーバーのフォルダーやGithub、Gitbucket、Bitbucket、Gitlab、Gitea同士などの連携対応動作確認」)

同時並行タスクとして、各プロバイダの実際の疎通状態を再点検した。

1. **OpenGitea(実機で再検証)**: 本セッションで新規に本番稼働させた
   `https://easy-web.tokyo/open-gitea/`に対し、実際に`list_repos`
   (`GET /api/repos`)・`ensure_repo`(`PUT /repos/:name`)相当のHTTP
   リクエストを実行して確認した(モックではなく実サーバー)。
   - `GET /api/repos`(空Bearerトークン)→実際に`200 []`。
   - `PUT /repos/rs-sync-verification-test`(空Bearerトークン)→実際に
     `403 repository creation not permitted for this account`
     (`ensure_repo`の401/403判定ロジックが正しくエラーとして拾う
     ことを実際のレスポンスで確認)。
   - **発見**: `OpenGiteaProvider`は`GitHubProvider`が2026-07-29に
     修正済みの「空トークン時は`Authorization`ヘッダー自体を送らない」
     パターン(`maybe_auth_header`)を使っておらず、常に
     `Authorization: Bearer <token>`(空でも)を送っていた。open-gitea
     自身は現状これを許容する実装だが、GitHubで実際に踏んだのと同種の
     罠を将来再現するリスクがあるため、`list_repos`/`ensure_repo`とも
     `maybe_auth_header`経由に統一した。`cargo test --lib`36件全green
     (回帰無し)、VPS本番(`rs-sync`・`rs-sync-demo`)へデプロイ・
     再起動後も`/rs-sync/`・`/rs-sync/demo/`とも200のまま。
2. **Gitea/GitBucket/GitLab/Bitbucket(引き続き未検証、正直な開示)**:
   これら4プロバイダの実サーバーがこのセッションの環境には存在せず
   (実際にGitea/GitBucket/GitLab/Bitbucketサーバーを新規に構築する
   ことは本タスクのスコープを大きく超える別プロジェクト規模の
   インフラ整備が必要)、公開APIドキュメントに基づく実装のみで
   引き続き実機検証できていない。
3. **フォルダ同期(SFTP、VPS/レンタルサーバー間)**: 2026-07-29(続き5)の
   実装以降、実SFTPサーバーでの実機検証は依然として未実施のまま
   (ローカル↔ローカルの実I/O検証のみ済み、上記HANDOFF参照)。
- 次にすべきこと: (1) 実Gitea/GitBucket/GitLab/Bitbucketサーバーでの
  実機検証(インフラ整備が前提、別途優先度判断が必要)、(2) 実SFTP
  サーバーでのフォルダ同期実機検証。

## HANDOFF

- **2026-07-23(続き) `.github/workflows/release.yml`を新規追加、
  3点セット完備・v0.1.0タグでCI成功・GitHub Release実在確認まで完了**:
  エコシステム全体インストーラー整備計画(正本: `open-raid-z/CLAUDE.md`
  「エコシステム全体インストーラー整備計画」節)の一環。`install.sh`/
  `install.ps1`は既存(ソースからのcargoビルド方式、変更無し)だった
  ため、`release.yml`のみ新規追加した。Linux x86_64・Windows x86_64
  向けにプリビルド済みバイナリをビルドし、`install.sh`/`install.ps1`と
  一緒にtar.gz/zipへ同梱、GitHub Releasesへ`softprops/action-gh-release@v2`
  で添付する構成(sibling path依存は無し、確認済み)。`v0.1.0`タグを
  実際にpushし、`gh run list`で2ジョブ(Linux/Windows)とも
  `completed success`、`gh release view v0.1.0`で
  `rs-sync-linux-x86_64.tar.gz`/`rs-sync-windows-x86_64.zip`の両方が
  実在することを確認した(型チェックのみでの完了報告ではない、
  上記「未実装」節のクロスコンパイル制約とは別に、CI環境
  〈ubuntu-latest/windows-latest ネイティブ〉では両OSとも問題なく
  ビルドできることも確認できた)。READMEにもプリビルド済みバイナリの
  入手先を追記(日英両方)。
  - 次にすべきこと: Android版インストーラー(未着手、他リポジトリと
    共通のバックログ)。

- **2026-07-22 初版実装・実機検証・VPSデプロイ完了**:
  1. **実装**: プロバイダ抽象化(`Provider`トレイト)+GitHub実装フル、
     open-gitea/Gitea/Gitbucketは公開API仕様に基づく実装(未検証)。アカウント
     登録・同期ジョブ設定(一方向/双方向)・スケジュール(何時間ごと/
     曜日+時刻/リアルタイムポーリング)・手動実行(「今すぐ同期」)・
     日英UIを実装。双方向同期はデフォルトブランチHEAD shaの前回同期時
     との比較で「両側変更=コンフリクト」を検知し、該当リポジトリの
     自動実行を止める(force pushでの上書きはしない)。
  2. **実機検証**: `cargo test --test sync_integration -- --test-threads=1`
     で一方向・双方向とも green(2 passed)。ローカルのbareリポジトリへ
     実際に`git`コマンドでcommit→同期実行→destに反映されることを確認。
  3. **クロスコンパイル確認**: Windows開発機での`cargo build --release`
     (ネイティブmsvc)は成功。Linux(`x86_64-unknown-linux-gnu`)への
     クロスコンパイルはこのWindows機にクロスリンカーが無く失敗
     (`x86_64-linux-gnu-gcc`が見つからない)——正直に未対応と記録。
     代わりにVPS(`ssh conoha`)上で直接`cargo build --release`し成功
     (rustc/cargoは`/root/.cargo/bin/`に既存)。
  4. **インストーラー**: `install.sh`(Linux、rustup自動導入+
     `cargo build --release`+`systemctl --user`サービス登録の対話式)、
     `install.ps1`(Windows、winget経由のrustup導入+`cargo build
     --release`+起動用PowerShellスクリプト生成、常駐サービス化は
     Task Schedulerへの手動登録が必要と明記)。コード署名・msi/deb
     パッケージングは未実施と正直に開示。
  5. **VPSデプロイ**: `/root/runo.tokyo/rs-sync`にclone→
     `cargo build --release`成功→`rs-sync.service`(systemd、
     ポート8096)を作成・起動。`curl http://127.0.0.1:8096/healthz`→`ok`
     を確認。
  6. **nginx**: `/etc/nginx/conf.d/runo-tokyo-tls.conf`の443番SSL
     server blockに`location /rs-sync/ { proxy_pass
     http://127.0.0.1:8096/; ... }`+`/rs-sync`→`/rs-sync/`の301
     リダイレクトを追加(変更前の設定は`.bak-before-rs-sync`として
     退避済み)。UIのAPIフェッチを絶対パスから相対パス(`api/...`)へ
     変更済みなので、プレフィックス配下でも壊れない。
  7. **実機到達確認**: `curl https://runo.tokyo/rs-sync`→`301`、
     `https://runo.tokyo/rs-sync/`→`200`、
     `https://runo.tokyo/rs-sync/api/accounts`→`200 []`を確認。
  8. **runo.tokyo TOPページ**: `SUB_SERVICES`に`/rs-sync`エントリを
     追加(`F:\runo\runo.tokyo\src\lib.rs`)、`cargo test`20件green、
     VPS本番反映・`curl https://runo.tokyo/`のHTML内に"RS-Sync"文字列
     が含まれることを確認。
  9. **RGitのCLAUDE.md更新**: 「保留中の外部バックアップ同期スクリプト
     へのRGit組み込み」の記述を、RS-Syncが実際にRGitをプロバイダとして
     (未検証ながら)サポートしている旨に更新。
  10. **既存資産との関係**: VPS上の`/root/sync-repos.sh`(cron)は今回
      停止・削除せず、RS-Syncと並行稼働のままにしている。

  - 次にすべきこと: (1) open-gitea/Gitea/Gitbucketプロバイダの実機検証
    (特にRGitは自前サーバーがあるため優先度高)、(2) ブラウザでの
    実UI確認(Claude Browser paneでのクリック操作検証は未実施、
    curlでのHTML/JSON確認のみ)、(3) Webhookベースのリアルタイム検知、
    (4) ブランチ単位の双方向コンフリクト検知、(5) コード署名済み
    インストーラー・deb/msiパッケージング、(6)
    `/root/sync-repos.sh`のcronをRS-Syncへ最終的に一本化するかの判断。

## HANDOFF追記(2026-07-30続き) 【重大】トークン平文表示の実セキュリティ障害・デモの完全読み取り専用化・GitHubのhidden ref拒否エラー・OTPメールのフォントサイズ、計4件を対応

ユーザーが本番環境(`https://easy-web.tokyo/rs-sync/`)を実際に操作した
結果の画面出力から、**実際のGitHub PATが平文で本番UIに表示される
セキュリティインシデント**を含む複数の実障害が発覚した。

1. **【最優先・重大】同期ジョブ失敗時にトークンが平文表示される実障害**:
   `run_git()`が失敗時、gitコマンドの引数(`https://<token>@github.com/...`
   形式のリモートURL)と`git`の標準エラー出力(こちらもURLをそのまま
   エコーする)を無加工でエラーメッセージに含めており、ユーザーが実際に
   実行した同期ジョブの失敗ログに実GitHub PATがそのまま表示されていた
   (このセッションのチャットにも実トークンが貼り付けられる結果と
   なったため、**ユーザーには当該トークンをGitHub側で即座に失効させる
   よう案内済み**)。`redact_credentials()`(単体テスト5件)を新設し、
   `scheme://user:pass@`/`scheme://token@`形式の認証情報部分を`***`へ
   置換してから返すよう修正。本番・デモ両方に影響する修正のため、
   両サービスへ最優先でデプロイ・再起動した。
2. **デモ環境の完全読み取り専用化**(ユーザー指示「このデモでは実際には
   ログインもログアウトも登録も保存も出来ないようにして」): 新規
   `AuthState::read_only`+`ReadOnlyGuard`ミドルウェアを追加。
   `RS_SYNC_READ_ONLY=true`のとき、`/api/*`配下のGET以外の全リクエスト
   (ログイン/ログアウト自体を含む)をサーバー側で403拒否する——UIの
   見た目だけを制限するのではなく、直接APIを叩かれても実際に何も
   変更・保存できないことを保証する設計。`rs-sync-demo.service`に
   `Environment=RS_SYNC_READ_ONLY=true`を追加し、実際に
   `curl -X POST .../demo/api/accounts`が403で拒否されることを確認済み。
3. **`git push --mirror`がGitHubの「hidden ref」拒否で毎回失敗していた
   実障害**: `--mirror`は`mirror_fetch`が`+refs/*:refs/*`で取得した
   GitHub自身が管理する`refs/pull/*`(PR参照)まで送信先へpushしようと
   しており、GitHub側は`deny updating a hidden ref`で必ず拒否していた
   (ユーザーの本番実行結果で、多数のリポジトリがこのエラーで
   FAILEDになっているのを確認)。`refs/heads/*`・`refs/tags/*`のみを
   明示的に対象にする(`--prune`で宛先限定の古いブランチ/タグ削除は
   維持)よう`mirror_push()`を修正——`refs/pull/*`はそもそも外部から
   書き込めるものではなく、対象から除外するのが正しい設計。
4. **OTPログインメールのフォントサイズ拡大**(ユーザー指示「文字サイズは
   もっと二周り大きくして」): 従来プレーンテキストのみだった
   `send_otp`を、HTML+プレーンテキストの`multipart/alternative`
   (`build_otp_message`)へ変更。コード部分を地の文(15px想定)の
   約2.5倍(40px・太字・背景色付き)で表示、HTML非対応クライアント
   向けの従来通りのプレーンテキストも必ず併記。
- **検証**: `cargo test --lib`36件全green(新規7件: redact_credentials
  5件+build_otp_message 2件)、`cargo test --test sync_integration --
  --test-threads=1`4件全green(mirror_push変更後も回帰無し)。VPS本番
  (`rs-sync`・`rs-sync-demo`両サービス)へ`git pull`→
  `cargo build --release`→`systemctl restart`まで実施、デモの
  読み取り専用化・GET応答継続を実機確認済み。
- 次にすべきこと: 特になし(今回報告された4件はすべて対応・デプロイ・
  実機確認まで完了)。ユーザーには引き続き、チャットに貼り付けられた
  GitHub PATの失効を強く推奨する。

## HANDOFF追記(2026-07-30) デモ環境(認証不要)が実際には一切開けなかった実バグ2件を発見・修正・実機確認

ユーザー指示「easy-web.tokyo/rs-sync などで実際に確認したい」に対応して
実際にブラウザで開いたところ、`https://easy-web.tokyo/rs-sync/demo`
(デモ、`RS_SYNC_REQUIRE_AUTH=false`のはず)が**ログイン画面から一切
先に進めない**という実障害を発見した。

1. **実バグ1: UIがサーバーの認証要否を一切見ていなかった**:
   `syncAuthVisibility()`が`sessionToken()`(ローカルOTPトークン)の
   有無だけでログイン画面の表示/非表示を判定しており、サーバー側API
   (`GET api/accounts`)が実際にはトークン無しで200を返す(デモは
   認証不要)場合でも、UIは常にログインフォームのまま止まっていた。
   起動時にトークン無しで`api/accounts`を1回叩き、200が返れば
   ログイン画面をスキップする`probeAuthRequirement()`を追加。
2. **実バグ2(根本原因): 末尾スラッシュ無しパスでの相対API解決ミス**:
   バグ1を直した直後、`https://easy-web.tokyo/rs-sync/demo`
   (末尾スラッシュ**無し**)ではまだ直らず、`/rs-sync/demo/`
   (末尾スラッシュ**あり**)でのみ直ることが実際のブラウザ検証で判明。
   原因はブラウザの相対URL解決の標準仕様——`fetch("api/accounts")`が
   末尾スラッシュ無しの`/rs-sync/demo`から解決されると、"demo"が
   ファイル名扱いされ`/rs-sync/api/accounts`(本番、認証必須)に
   誤解決されていた。`<head>`の最初(他のスクリプトが動く前)で、
   末尾スラッシュが無ければ即座に補ってリダイレクトする処理を追加し
   解消。
3. **検証**: Claude Browser paneで実際に本番URL・デモURL(末尾スラッシュ
   あり/なし両方)を開き、(a) 本番はOTPログイン画面のまま(想定通り)、
   (b) デモは末尾スラッシュの有無に関わらず自動的にアプリ本体(クイック
   設定・アカウント一覧・ジョブ一覧・フォルダ同期セクション+「これは
   デモ環境で実トークンを入力しないでください」の警告文)まで到達する
   ことを実際に確認した。VPS本番(`/root/rs-sync`、`rs-sync`/
   `rs-sync-demo`両サービスが同じ`WorkingDirectory`を共有するため
   1回のデプロイで両方に反映)へ`git pull`→`cargo build --release`→
   両サービス`systemctl restart`まで実施済み。
- 次にすべきこと: 特になし(この2件は完全に解消——ユーザーからの
  「実際に確認したい」という要望が、修正後の実地検証まで含めて
  達成された)。

## HANDOFF追記(2026-07-29続き7) `sync_integration.rs`完成、双方向同期の実バグ2件を発見・修正・VPS本番反映

ユーザー指示「sync_integration.rsを完成させて」への対応。ビルド破損の
修正(続き6)だけでは不十分だったため、既存テストが実際にはカバーして
いなかった双方向同期の2シナリオ(dest→source方向の変更伝播、両側変更時の
コンフリクト検知)のテストを新規に書いたところ、**いずれも実際に失敗し、
2件の本物のバグを発見した**——テストを書いたこと自体が実際に価値を
生んだ実例。

1. **`head_sha()`の実バグ(コンフリクト検知が実質機能していなかった)**:
   `git rev-parse HEAD`をそのまま使っていたが、bareリポジトリの`HEAD`
   symrefは`git init --bare`実行環境の`init.defaultBranch`(伝統的には
   `master`)を指したままになりやすく、このコードベースが実際に
   push/pullするブランチ(`main`)と一致しない場合、`git rev-parse HEAD`は
   **エラーにならず(exit 0)、未解決の文字列`"HEAD"`をそのまま返す**
   というgitの既知の挙動を踏んでいた。この結果、`src_sha`が常に
   同じ固定文字列`"HEAD"`になり、`last_synced`との比較(変更検知・
   コンフリクト検知の根幹)が事実上無意味になっていた——**2回以上
   実行される双方向ジョブでは、コンフリクト検知機能そのものが
   ずっと動いていなかった可能性がある**。dest側の比較では既に
   `refs/heads/main`→`refs/heads/master`のフォールバックが実装
   されていたが、src側の`head_sha()`には同じ配慮が無かったという
   非対称なバグ。dest側と同じフォールバックパターンをsrc側にも適用し
   修正。
2. **dest→source方向の伝播が無言のno-opだった実バグ**: `dst_changed`
   分岐が、`mirror_push(&cache, &src_url)`を呼ぶ前に**dest側の実際の
   変更を`cache`へ取り込んでいなかった**。`cache`はループ冒頭の
   `mirror_fetch(&cache, &src_url)`によって常にsource側の状態を
   ミラーしたままであり、dest比較用の`refs/dest/*`名前空間への
   フェッチは比較にしか使われず、実際にpushされる`cache`の通常の
   refには一切反映されていなかった。そのため「distだけを変更→
   同期実行」は**エラーも出さずに何も起きない**(sourceの古い状態を
   source自身へpushし直すだけの実質no-op)という気づきにくい実障害
   だった。`mirror_push`の直前に`mirror_fetch(&cache, &dst_url)`
   (destを本当の意味でミラー取得し直す)を追加して修正。
3. **新規テスト2件**(実git bareリポジトリでの実I/O、モック無し):
   `two_way_sync_propagates_dest_only_change_back_to_source`・
   `two_way_sync_detects_conflict_when_both_sides_diverge_and_then_skips_it`
   (両側変更→`conflicted_repos`へ記録・force pushで上書きしない・
   以後のrunでスキップされる、という安全性の核心を実証)。
4. **検証・デプロイ**: `cargo test --lib`29件+
   `cargo test --test sync_integration -- --test-threads=1`4件、
   全green。VPS本番(`/root/rs-sync`)・デモ(`/root/rs-sync-demo`、
   同一バイナリを共有)の両方へ`git pull`→`cargo build --release`→
   `systemctl restart`まで実施し、`/healthz`が`ok`を返すことを確認。
   この修正は既存の双方向同期ジョブの挙動に直接影響するため、本番
   反映まで完了させた。
- 次にすべきこと: 本番で実際に稼働中の双方向ジョブがあれば、次回の
  実行タイミングで(コンフリクト検知が正しく働くようになったことで)
  これまで見過ごされていた本物のコンフリクトが新たに検出される
  可能性がある——挙動が変わったことをユーザーに周知しておくとよい。

## HANDOFF追記(2026-07-29続き6) mail.rsへの単体テスト追加+`tests/sync_integration.rs`のビルド破損を発見・修正

未着手・未完成項目の巡回開発の一環。

1. **`mail.rs`にテストが1件も無かった問題に対応**: 実SMTP資格情報が
   無い環境では`build_and_send`(実送信)自体は検証できないが、
   メッセージ組み立てロジックを`build_message`として純粋関数に切り出し、
   単体テスト5件を追加(正常系・`from`/`to`不正値での`MailError::Build`・
   `MailError`のDisplay文言・`SmtpConfig::from_env`が必須環境変数欠如時
   に`None`を返すこと)。
2. **`tests/sync_integration.rs`が実際にビルドできなくなっていた実バグを
   発見・修正**: 過去のパスで`Account`構造体に`token_expires_at`/
   `expiry_warning_sent`フィールドが追加された際、この統合テストの
   フィクスチャ(`make_account`)が追従しておらず、`cargo test --test
   sync_integration`自体が`E0063`(フィールド不足)でコンパイルエラーに
   なっていた(今回の変更とは無関係な既存バグ、この巡回で発見)。
   フィールドを追加して修正、`cargo test --test sync_integration --
   --test-threads=1`2件green(実git bareリポジトリでの一方向/双方向
   同期を実際に検証)に復帰。
3. **検証**: `cargo test --lib`29件全green(新規5件含む)、統合テスト
   2件green、リグレッション無し。
- 次にすべきこと: 前回HANDOFF(続き5)記載の(1)実SFTPサーバーでの実機
  検証、(2)実トークン期限切れシナリオでの通知メール実地確認、は
  いずれもユーザー操作(実サーバー・実受信確認)を要するため未着手の
  まま。

## HANDOFF追記(2026-07-29続き5) フォルダ同期(SFTP)+通知機能(同期開始・認証エラー・トークン期限)+ハートビート横展開

リミット接近のため簡潔に記録。

1. **フォルダ同期を新規実装**(`src/folder_sync.rs`、ユーザー指示
   「レンタルサーバーやVPSやローカルドライブやスマホやNASドライブなど
   同士でCOPYして同期を取れるシステムも搭載して」): gitリポジトリ非依存の
   一方向フォルダコピー。接続方式はSFTP(ユーザー確認済み)+ローカル
   ファイルシステム。既存のスケジューラ・認証・トークン非公開パターンを
   踏襲。SFTP自体はこの環境に実サーバーが無く未検証(ローカル↔ローカルは
   実I/Oで検証済み)。
2. **通知機能を新規実装**(`scheduler.rs`、ユーザー指示「同期を取り始める
   時とパスワードが違ったり変わったりやトークン切れのタイミングで
   サイト上でもe-mailにもお知らせ機能」): 初回同期開始・認証エラー
   (401/403等のヒューリスティック検出)・トークン期限7日前(ユーザーが
   任意入力する期限日、GitHub等はAPIで期限を返さないため自動取得不可と
   正直に開示)でメール通知。サイト上は既存のエラー表示(`auth_error`
   ステータスを新設し`error`と区別)がそのまま通知として機能する。
3. **open-web-server/open-easy-webへのハートビート横展開**(RS-Sync発の
   スケジューラ無言停止バグの教訓): 両リポジトリの主要バックグラウンド
   ループにタイムアウト+ハートビート+`/healthz/*`エンドポイントを追加
   済み(詳細は各リポジトリのCLAUDE.md参照)。
4. **open-easy-webの`dist_sync`がVPS専用ではなく元々PC/タブレット/
   スマホ/NAS等の汎用SFTP接続先に対応済みと判明**——UI文言をそのように
   修正(新規実装ではなく既存機能の正確な説明への修正)。
5. **open-easy-webにインストール/アンインストール時のデータ移行機能を
   追加**(`scripts/data-portability.sh`+`install.sh`/新設`uninstall.sh`):
   ローカルtar.gz・GitHubリポジトリ・rclone(Googleドライブ等、OAuth代行
   はしない既存方針通り)の3方式。
  - 次にすべきこと: (1) 実SFTPサーバーでのフォルダ同期の実機検証、
    (2) 実トークン期限切れシナリオでの通知メール実地確認、(3) open-easy-web
    のuninstall.ps1(Windows版)は未作成(install.ps1のみ既存、今回は
    .sh版のみ新設)。

## HANDOFF追記(2026-07-29続き4) 実バグ修正: 空トークンアカウントで401 + RustJSONへの移行

ユーザーが実際にクイック設定GUIで`aon-co-jp`(公開リポジトリのみ、トークン
未入力)→`OpenRuno`のジョブを作成したところ`error`ステータスになり、
本番の`data/store.json`を直接確認した上での質問「RJSONを使って開発した
のではないのですか?」への対応(RustJSON移行+ちょうど見つかった実バグの
修正を同じパスで対応)。

1. **実バグの原因**: `store.json`を直接読んだところ`master-aon-co-jp`
   アカウントの`token`が空文字列(UIの「公開リポジトリのみなら空欄可」
   ヒント通りの入力)。しかし`GitHubProvider`は空トークンでも
   `Authorization: token `(空値)ヘッダーを常に送信しており、GitHub API
   はこれを匿名アクセスへフォールバックさせず`401 Unauthorized`で
   拒否していた(ヘッダー自体を送らなければ匿名アクセスとして扱われる
   ことを`curl`で実際に確認: `GET /users/aon-co-jp/repos`は無認証で
   `200`)。
2. **修正**: `maybe_auth_header()`ヘルパーを新設し、トークンが空の場合は
   `Authorization`ヘッダー自体を付与しないよう`GitHubProvider`の
   `list_repos`/`ensure_repo`全呼び出し箇所を修正。`remote_url()`も
   空トークン時は`https://<token>@`のプレフィックス自体を省略するよう
   修正(空ユーザー名+`@`が一部のgit/HTTPクライアントの組み合わせで
   混乱を招くため)。新規テスト4件(`provider::tests`)で回帰確認。
3. **RustJSONへの移行**(ユーザー指示、他リポジトリとの一貫性のため):
   `open-redmine`の`src/rustjson.rs`(緩い構文のJSONパーサー、パース
   結果は標準`serde_json::Value`)をそのまま移植。`model::AppState::new`
   の読み込みを`serde_json::from_str`から`rustjson::parse_typed`へ変更
   (書き込みは引き続き`serde_json::to_string_pretty`、可読性維持)。
   `thiserror`依存を追加。新規テスト3件(`model::tests`、既存の標準JSON
   ファイルの後方互換読み込み・緩い構文での読み込み・ファイル未存在時の
   既定値フォールバックを確認)。
4. **検証(実測)**: `cargo test --lib`17件全green(新規7件)、
   `cargo test --test sync_integration -- --test-threads=1`2件green
   (回帰無し)。ネットワークレベルでも`curl`で
   `https://api.github.com/orgs/aon-co-jp/repos`→`404`(aon-co-jpは
   Organizationではなく通常のUserアカウント、既知の事実の再確認)・
   `https://api.github.com/users/aon-co-jp/repos`→`200`(無認証)を確認。
   VPS本番・デモ両方へデプロイ済み。
5. **正直な開示**: 実際に本番で作成された`aon-co-jp -> OpenRuno`
   ジョブを、この修正後に再実行して成功することの確認はユーザー自身の
   操作(「今すぐ同期」クリック)が必要——本番はログイン必須のため
   エージェント側からは実行できない。
  - 次にすべきこと: ユーザーが本番で該当ジョブを再実行し、成功する
    ことを確認すること。

## HANDOFF追記(2026-07-29続き2) クイック設定GUI+ダークテーマの可読性修正(ユーザー指摘対応)

1. **クイック設定パネルを新規追加**(ユーザー指示「aon-co-jpをマスターとして
   OpenRunoにCOPYしながら同期、などの指定を複数でも可能にする簡単なGUI」):
   マスター組織のURL/名前+任意の読み取りトークン、コピー先を複数行
   追加可能(各行URL/名前+書き込みトークン)、チェック間隔(15/30/60分/
   手動のみ)を1つのフォームで指定すると、既存の`/api/accounts`・
   `/api/jobs`をそのまま使って(バックエンド変更無し)マスター用アカウント
   1件・コピー先ごとのアカウント・一方向/全リポジトリの同期ジョブを
   まとめて作成する。「マスターに変化があれば自動でコピー」という
   ユーザー要件通り、既定でチェック間隔30分の自動実行付きで作成される。
2. **ダークテーマの可読性修正**(ユーザー指摘「文字が灰色/紺色で読みにくい」):
   `<a>`タグに明るい青(`#5fb3ff`)の明示色を追加(従来はブラウザ既定色
   〈暗い青〉のまま、暗い背景色`#0b0e14`との組み合わせで読みにくかった)。
   デモ環境案内文・ログインフォームの説明文/ラベルは`.bright`
   (白色)クラスへ変更。**同種の問題がopen-easy-web側にも実在すると気づき
   横展開で修正**(`index.html`に`a { color: var(--accent); }`を追加、
   テーマ変数`--accent`は元々light/dark両対応で定義済みだったが`<a>`タグに
   一度も適用されていなかった)。
3. **検証**: `cargo build`/`cargo test`回帰無し(静的HTML/CSSのみの変更)。
   実ブラウザ(デモ環境、ログイン不要)でクイック設定フォームのDOM存在・
   コピー先行追加ボタン・スケジュール選択肢を確認、色修正後は
   `getComputedStyle`で実際に`rgb(255,255,255)`(白)・
   `rgb(95,179,255)`(明るい青)になっていることを確認済み。
  - 次にすべきこと: クイック設定パネルを実際にユーザー自身のGitHub
    トークンで使い、`aon-co-jp`→`OpenRuno`のような実際のorg間コピー同期を
    フルE2Eで確認すること(ユーザー操作が必要)。

## HANDOFF追記(2026-07-29) 実バグ発見・修正: RS-Syncに認証が一切無く、トークンがAPI応答に生で漏れていた

ユーザー報告「https://easy-web.tokyo/rs-sync/ この画面は管理者用ではありませんか?
本来e-mailのワンタイムパスワードでログインしてからの画面ではありませんか?」
への対応。指摘は完全に正しく、実際に本番相当のセキュリティ欠陥だった。

1. **発見した実際の欠陥**: `src/main.rs`には認証機構が一切存在せず、
   `https://easy-web.tokyo/rs-sync/`へ到達できる誰でもGitHubアカウントの
   閲覧・追加、同期ジョブの作成・実行ができた。さらに`GET
   /api/accounts`は`Account`構造体をそのまま`Json`シリアライズしており、
   `token`フィールド(実際のGitHub PAT等)が平文でレスポンスに含まれて
   いた——実トークンを登録した瞬間、誰でもそれを読み取れる状態だった。
2. **修正(open-gitea/open-redmine/open-easy-webと同じOTPパターンを移植)**:
   `src/auth.rs`(OTP発行・検証・セッション)・`src/mail.rs`(Gmail SMTP)
   を新規追加。`/api/*`(`/api/auth/*`自身を除く)を`RequireAuth`
   ミドルウェアで保護し、有効な`Authorization: Bearer <session-token>`
   が無ければ`401`。`AccountView`(トークンを含まない、`token_set: bool`
   のみのビュー)を新設し、`GET`/`POST /api/accounts`のレスポンスは
   常にこちらを返すよう変更(生トークンはサーバー内部の同期実行時にしか
   触れない)。
3. **本番/デモの真の分離(直前まで正直な開示として残っていた「デモは
   本番と同一バックエンドのエイリアス」を解消)**: OTP認証を本番に
   必須化したことで、デモ環境(ログイン不要で誰でも触れる想定)を
   同じバックエンド・同じデータのまま共存させることは不可能になった
   (本番の実データがデモ経由でログイン無しに見えてしまう)。そのため
   **`rs-sync-demo.service`を別プロセスとして新設**(port 8099、
   `RS_SYNC_DATA=/root/rs-sync-demo/data/store.json`〈本番とは別ファイル〉、
   `RS_SYNC_REQUIRE_AUTH=false`)、`easy-web.tokyo/rs-sync/demo`テナントを
   本番と同じ8096ポートから8099ポートへ張り替えた。これでデモは正真正銘
   独立したデータセット・認証不要のインスタンスになった。
4. **UI刷新**: `static/index.html`にOTPログインフォーム(未ログイン時は
   アカウント/ジョブ/ログ管理パネル自体を非表示)を追加。ユーザー指摘
   「これも分かりづらく使いづらいです」(アカウント登録フォームが
   placeholderのみで意味が読み取りにくい)に対応し、全フィールドに
   日英併記の`<label>`+補足説明(hint)を追加(例:「API base
   URL(プロバイダのREST API入口)/ GitHubなら通常そのまま
   https://api.github.com でOK」)。
5. **検証(実測)**: `cargo test`(ワークスペース全体)9件全green
   (新規: `auth`モジュール5件、`main.rs`の`tests`モジュール4件——
   未ログイン時401・有効セッションでの200・**作成/一覧いずれのレスポンス
   本文にも生トークン文字列が含まれないことを直接アサート**・
   `RS_SYNC_REQUIRE_AUTH=false`時は認証チェックを素通りすることを
   確認)。実機: `https://easy-web.tokyo/rs-sync/api/accounts`→`401`
   (本番)、`https://easy-web.tokyo/rs-sync/demo/api/accounts`→`200`
   `[]`(デモ、独立データ)を確認済み。
6. **正直な開示**: (1) 実際のOTPログイン→アカウント登録→同期ジョブ実行
   というフルE2Eは、ユーザー自身の管理者メール受信操作が必要なため
   今回も未実施。(2) デモ環境は認証不要のため、デモ上で登録した
   アカウント情報(実トークンを間違って入力してしまった場合含む)は
   誰でも閲覧できる——デモ環境には**絶対に実トークンを入力しないこと**
   をUI上でも明示すべきか、次回の検討課題として残す。
  - 次にすべきこと: (1) デモ環境のUIに「実トークンを入力しないでください」
    という明示的な警告を追加、(2) 実OTPログインでのフルE2E(ユーザー
    操作が必要)。

## 関連作業・横串メモ(2026-07-28、どのリポジトリから再開しても迷わないための相互参照)

2026-07-28のセッションでは、RS-Sync・open-redmine・runo.tokyo・
open-easy-webの4リポジトリにまたがる作業を行った。**このセッションの
続きをどこから再開しても良いように**、各リポジトリのCLAUDE.mdに同じ日付の
HANDOFFエントリを置いてある: [open-redmine](https://github.com/aon-co-jp/open-redmine/blob/main/CLAUDE.md)
(runo.tokyoテナント削除+デモリンク追加)・
[runo.tokyo](https://github.com/aon-co-jp/runo.tokyo/blob/main/CLAUDE.md)
(rs-syncデモ廃止に伴う参照削除)・
[open-easy-web](https://github.com/aon-co-jp/open-easy-web/blob/main/CLAUDE.md)
(外部ツールリンクのURL更新、VPS側WASM未反映が既知の残課題)。
未着手事項の全体像は下の各HANDOFFエントリの「次にすべきこと」を参照。

## HANDOFF追記(2026-07-28) OpenGiteaプロバイダの認証欠落バグ修正 + 本番をeasy-web.tokyoへ移設

ユーザー指示「複数のGITHUBアカウントとopen-giteaとの同期をopen-easy-webに
登録のopen-giteaで簡単同期管理したい」のRS-Sync実E2E検証への対応
(前回のプロバイダ改名・API疎通確認の続き)。

1. **発見・修正した実バグ**: `src/provider.rs`の`OpenGiteaProvider`が
   `list_repos`/`ensure_repo`/`remote_url`のいずれでも一切認証情報を
   送っていなかった——open-gitea側は`PUT /repos/:name`(リポジトリ作成)に
   `Authorization: Bearer <session-token>`を必須化済みのため、このままでは
   実際のミラー同期(リポジトリ作成・git push)が確実に401で失敗する状態
   だった。`account.owner`をopen-giteaのログインメール、`account.token`を
   OTPセッショントークンとして扱い、JSON APIへは`Bearer`ヘッダ、git
   push URLへは`https://<email>:<token>@<host>/<repo>.git`形式のBasic認証
   埋め込みを追加した(open-gitea側CLAUDE.mdが文書化する認証方式と一致)。
2. **runo.tokyo/rs-syncデモインスタンスを完全廃止**(ユーザー指示
   「デモ用はやめて削除して」): systemdサービス停止・unit削除・
   `domains.toml`からテナントエントリ削除・`/root/runo.tokyo/rs-sync`
   ディレクトリ(ソース・`data/store.json`含む)を削除。`https://runo.tokyo/
   rs-sync/`は404を返すことを確認済み。
3. **本番を`https://easy-web.tokyo/rs-sync/`へ新規デプロイ**:
   `/root/rs-sync`にクリーンclone(上記1の修正込み)→`cargo build
   --release`→`rs-sync.service`新設(`RestartSec=2`・
   `StartLimitIntervalSec=0`)→`easy-web.tokyo`の`/rs-sync`
   (本番/管理者用)・`/rs-sync/demo`(デモ、現状は同一バックエンドへの
   エイリアス)の2テナントを`POST /admin/tenants`で登録。両方200を確認。
4. **本番ページ自体にデモへの案内リンクを追加**(ユーザー指示
   「その中に以下のデモ用にリンクも貼って」): `static/index.html`の
   イントロ直下に、日本語・英語併記で`/rs-sync/demo`へのリンクを追加。
5. **正直な開示・未着手**: (1) 実GitHubアカウント登録→open-giteaへの
   実ミラー同期という完全なE2Eは、実GitHub PAT(トークン)の入力が必要な
   ためこのセッションでは未実施——ユーザー自身がRS-SyncのフォームにPATを
   入力する必要がある(エージェントが認証情報をフォームへ入力することは
   ポリシー上行わない)。次回、ユーザーが本番`https://easy-web.tokyo/
   rs-sync/`でGitHubアカウント+open-giteaアカウント(ログインメール+
   OTPセッショントークン)を登録し、同期ジョブを作成・実行するところ
   まで確認すること。(2) `/rs-sync/demo`は本番と同一バックエンド・
   同一データを指すエイリアスに過ぎず、独立したデモ専用データセットでは
   ない——将来的に本当の意味でのデモ分離が必要なら別プロセス/別
   `RS_SYNC_DATA`が必要。
  - 次にすべきこと: (1) 実GitHub PAT+open-giteaセッショントークンでの
    フルE2E(ユーザー操作が必要)、(2) `/rs-sync/demo`の真のデータ分離
    (現状はエイリアスのみ)、(3) 上記のsync実行後、実際にopen-gitea側に
    リポジトリが作成されミラーされることの実機確認。

## HANDOFF追記(2026-07-27) `RGit`プロバイダを`OpenGitea`へリネーム

ユーザー指示「複数のGITHUBアカウントとopen-giteaとの同期をopen-easy-webに
登録のopen-giteaで簡単同期管理」への対応。前提として`RS-Git`(旧`RGit`)
リポジトリ自体が同日`open-gitea`へ改名されたため、RS-Sync側のプロバイダ
実装・UIも追従させた。

1. **`src/model.rs`**: `ProviderKind::RGit`→`ProviderKind::OpenGitea`。
2. **`src/provider.rs`**: `RGitProvider`/`RGitRepoEntry`→
   `OpenGiteaProvider`/`OpenGiteaRepoEntry`。実装自体(`GET /api/repos`・
   `PUT /repos/:name`を叩く)は無変更——**open-gitea側のAPIエンドポイントは
   改名の前後で変わっていないことをソースで確認済み**
   (`open-gitea/src/main.rs`の`.at("/api/repos", get(list_repos))`・
   `.at("/repos/:name", put(create_repo))`)。
3. **`static/index.html`**: プロバイダ選択`<select>`の`<option>RGit`を
   `<option>OpenGitea</option>`へ変更(このフォームは選択テキストを
   そのまま`provider`フィールドとしてPOSTし、serdeが`ProviderKind`の
   バリアント名文字列と照合するため、HTML側も必ず追従させる必要が
   あった——ここを見落とすと「表示は直ったがフォーム送信時に
   デシリアライズ失敗」という静かな不具合になる)。
4. **検証**: `cargo build`/`cargo test`成功(既存の2件の実git統合テスト
   green、回帰なし)。実際に本番稼働中の
   `https://easy-web.tokyo/open-gitea/api/repos`へ`curl`し、200・
   有効なJSON(`[]`)が返ることを確認——open-gitea側のAPIが実際に
   到達可能でRS-Syncが期待する形式と一致することを実機で確認した。
5. **正直な開示・未着手**: (1) RS-Sync UI上で実際にopen-giteaアカウントを
   登録→同期ジョブを作成→実際に1リポジトリをミラー同期するE2Eは
   今回未実施(API疎通確認止まり)。(2) open-easy-webの「外部ツール」
   セクションにはRS-Sync・open-gitea双方へのリンクは既に登録済みだが、
   「open-giteaへのGitHub複数アカウント同期をワンクリックで設定する」
   専用の統合UI(RS-Syncを起動せず、open-easy-web上で直接アカウント
   登録できるような)は存在しない——現状は「open-easy-webからRS-Syncを
   起動し、RS-Sync自身のUIでアカウント登録・同期ジョブ作成を行う」
   という2段階の運用フローのまま。
  - 次にすべきこと: (1) RS-Sync UIでの実アカウント登録→同期ジョブ作成→
    実ミラー同期のE2E確認、(2) 「open-easy-webから直接open-giteaの
    同期設定ができる」というユーザー要望により深く応える場合、
    open-easy-web側に专用の埋め込みUI/リダイレクト付きディープリンクを
    追加するかの設計検討(現状の「別タブでRS-Syncを開く」体験で
    十分かの確認を含む)。

## 関連プロジェクト

- [open-gitea](https://github.com/aon-co-jp/open-gitea) — 自前Git forge
  (旧名RGit→2026-07-22にRS-Gitへ改名→2026-07-27にopen-giteaへ再改名)、
  RS-Syncのプロバイダの1つ
- [open-raid-z](https://github.com/aon-co-jp/open-raid-z) — 開発ルールの正本

## HANDOFF追記(2026-07-27続き) VPS上でRS-Syncが削除済みディレクトリから実行され続けていた問題を発見・修正

`OpenGitea`リネーム反映のため`systemctl cat rs-sync.service`で
`WorkingDirectory=/root/runo.tokyo/rs-sync`を確認したところ、
実際にはそのディレクトリが**存在しなかった**(`ls`で見えない)。
`/proc/<pid>/exe`・`/proc/<pid>/cwd`を確認したところ、稼働中の
プロセスは`(deleted)`マーク付きのファイルハンドルを保持したまま
動き続けているゾンビ状態だったと判明(何らかの理由で作業ディレクトリ
自体が削除されたが、既に起動していたプロセスはメモリ上のバイナリ
イメージで動き続けていたため、外形上は`systemctl status`が
`active (running)`のまま正常に見えていた)。

**修正**: `git clone https://github.com/aon-co-jp/RS-Sync.git`で
`/root/runo.tokyo/rs-sync`を再作成し、`cargo build --release`で
再ビルド、`systemctl restart rs-sync.service`で新しいバイナリへ
切り替え。`curl https://runo.tokyo/rs-sync/`で`OpenGitea`が
選択肢に含まれることを実際に確認済み。

**正直な開示**: このディレクトリがいつ・なぜ削除されたかは不明
(このセッションで削除した記憶はなく、別セッションの作業や
手動オペレーションが原因の可能性がある)。今後、同様の「ゾンビ
プロセス」状態(`ls`にディレクトリが見えないのに`systemctl status`は
正常)を早期発見するため、デプロイ前に`/proc/<pid>/exe`の
`(deleted)`マークを確認する習慣を推奨する。

## HANDOFF追記(2026-07-31) インストーラーの電源プロファイル選択機能(未実装、エコシステム標準方針として記録)

`open-raid-z`のCLAUDE.md(全リポジトリ共通の設計思想セクション)に、
インストーラー(`install.sh`/`install.ps1`等)実行時に以下3つの電源
プロファイルを選択させる標準方針を追記した(ユーザー指示、2026-07-31):

1. **省電力(Power-saving)**: CPU使用率・ポーリング間隔を抑えた低負荷設定。
2. **省メモリ(Low-memory)**: メモリ確保量・キャッシュサイズを抑えた設定。
3. **常時電源接続(Always-on)**: 上記の抑制を行わないフル性能設定。
   **この場合のみ**ハードウェアアクセラレータ(NPU/GPU)のサポートを
   自動検出・自動有効化する(`open-cuda`の`GpuDevice`抽象化を利用)。

**正直な開示**: このリポジトリのインストーラーへの実装はまだ未着手。
実装時は`open-raid-z/CLAUDE.md`の該当節、および先行実装予定の
`open-redmine/CLAUDE.md`を参照し、`open-cuda`側のGPU/NPUベンダー検出
ロジックを再利用すること(車輪の再発明を避ける)。
- 次にすべきこと: このリポジトリの`install.sh`/`install.ps1`に上記3
  プロファイルの選択機能を追加する。

- **2026-10-26 公開準備**: 履歴からGitHubトークン文字列を除去(filter-branchで置換、旧履歴は`F:\_anon\backup\RS-Sync-before-token-scrub.bundle`、トークン自体はユーザーが失効済み)、main・v0.1.1を強制push。`docs/github-actions-backup/`(GitHub Actionsだけで GitHub→GitLab を自動バックアップするスクリプトと日英の使い方)とLICENSE(Apache-2.0)を追加。**VPSの`/root/repository/rs-sync`では`git pull`せず**`git fetch`+`git reset --hard origin/main`(旧履歴が戻るため)。

## API 方針: REST 全廃・gRPC / Connect へ (2026-11-04)

### 日本語
- **REST は全廃する。新しい API は REST で作らない。** ブラウザや `curl` から呼ぶ API は **Connect の単純呼び出し**(`POST /<パッケージ>.<Service>/<Method>`、`content-type: application/json`、本文は JSON)、サービス間は **gRPC / gRPC-web**(RPoem の管理API `open_runo.admin.v1.Admin` と同じ流儀)。ストリーミングは、必要になってから。
- **既存の REST は、触るときに順に移す。** 移したら旧 REST の経路は消す。移行が終わるまで残るが、**新規には追加しない**。
- **JSON は RJSON に統一**する(読み込みは `from_str_secure` / `parse_secure` でサイズ・深さ・重複キーの上限つき、書き出しは `rjson::fast`)。ブラウザの WASM に `prost` は入れない(サイズが増えるため)。
- **例外(自分たちの API ではなく、相手の規格が決めているもの)**: ACME、OAuth/OIDC のコールバック、第三者(GitHub など)からの Webhook、ヘルスチェック、静的ファイル配信、OTLP など。これらは規格どおりの HTTP を受ける。
- 参考実装: `RPoem`(`open_runo.admin.v1.Admin`)、`open-easy-web`(`server/src/connect.rs`、`proto/open_easy_web/admin/v1/admin.proto`)。
- ※ このリポジトリのコードが既に方針どおりかどうかは、各リポジトリの現状による。この節は方針の記録であり、コードの変更を意味しない。

### English
- **REST is being abolished. New APIs are not built as REST.** APIs called from browsers or `curl` use **Connect unary calls** (`POST /<package>.<Service>/<Method>`, `content-type: application/json`, JSON body); service-to-service calls use **gRPC / gRPC-web** (the same style as RPoem's admin API `open_runo.admin.v1.Admin`). Streaming only when it is actually needed.
- **Existing REST endpoints are migrated one by one, when they are touched.** The old REST route is removed once migrated. Until migration is finished they remain, but **no new ones are added**.
- **JSON is unified on RJSON**: reading with `from_str_secure` / `parse_secure` (size, depth and duplicate-key limits), writing with `rjson::fast`. `prost` is not put into browser WASM (it would grow the binary).
- **Exceptions (shapes dictated by someone else's standard, not our own API)**: ACME, OAuth/OIDC callbacks, webhooks from third parties (e.g. GitHub), health checks, static file serving, OTLP, and so on. These accept plain HTTP as the standard requires.
- Reference implementations: `RPoem` (`open_runo.admin.v1.Admin`) and `open-easy-web` (`server/src/connect.rs`, `proto/open_easy_web/admin/v1/admin.proto`).
- Note: whether the code in a given repository already follows this policy depends on that repository. This section records the policy; it does not mean the code has been changed.

### Deutsch (KI-Übersetzung, redaktionell überarbeitet; noch nicht von Muttersprachlern geprüft)
- **REST wird vollständig abgeschafft; neue APIs entstehen nicht mehr als REST.** APIs, die aus dem Browser oder per `curl` aufgerufen werden, verwenden **unäre Connect-Aufrufe** (`POST /<Paket>.<Service>/<Methode>`, `content-type: application/json`, JSON-Body). Zwischen Diensten kommen **gRPC bzw. gRPC-web** zum Einsatz, im selben Stil wie die Admin-API von RPoem (`open_runo.admin.v1.Admin`). Streaming wird erst ergänzt, wenn es tatsächlich gebraucht wird.
- **Bestehende REST-Endpunkte werden schrittweise umgestellt, und zwar immer dann, wenn man ohnehin an ihnen arbeitet.** Sobald ein Endpunkt umgestellt ist, wird die alte REST-Route entfernt. Bis zum Abschluss der Migration bleiben die übrigen bestehen, es werden aber **keine neuen mehr hinzugefügt**.
- **JSON wird einheitlich über RJSON verarbeitet**: Gelesen wird mit `from_str_secure` bzw. `parse_secure` (mit Obergrenzen für Größe, Verschachtelungstiefe und doppelte Schlüssel), geschrieben mit `rjson::fast`. `prost` wird nicht in das Browser-WASM aufgenommen, da es die Datei vergrößern würde.
- **Ausnahmen (Schnittstellen, deren Form ein fremder Standard vorgibt und die nicht zu unserer eigenen API gehören)**: ACME, OAuth/OIDC-Callbacks, Webhooks von Drittanbietern (z. B. GitHub), Health-Checks, die Auslieferung statischer Dateien, OTLP und Ähnliches. Diese nehmen, wie vom jeweiligen Standard verlangt, gewöhnliches HTTP entgegen.
- Referenzimplementierungen: `RPoem` (`open_runo.admin.v1.Admin`) und `open-easy-web` (`server/src/connect.rs`, `proto/open_easy_web/admin/v1/admin.proto`).
- Hinweis: Ob der Code eines einzelnen Repositorys diese Richtlinie bereits erfüllt, hängt vom jeweiligen Repository ab. Dieser Abschnitt dokumentiert lediglich die Richtlinie; er besagt nicht, dass der Code schon angepasst wurde.

### Русский (перевод выполнен с помощью ИИ и отредактирован; носителями языка пока не проверен)
- **От REST мы полностью отказываемся; новые API больше не создаются в стиле REST.** API, к которым обращаются из браузера или через `curl`, используют **унарные вызовы Connect** (`POST /<пакет>.<Service>/<Method>`, `content-type: application/json`, тело запроса — JSON). Для взаимодействия между сервисами применяются **gRPC и gRPC-web** — в том же стиле, что и административный API RPoem (`open_runo.admin.v1.Admin`). Потоковая передача данных добавляется лишь тогда, когда в ней действительно возникает необходимость.
- **Существующие REST-эндпоинты переводятся поэтапно — по мере того, как с ними приходится работать.** После перевода старый REST-маршрут удаляется. Пока миграция не завершена, оставшиеся эндпоинты сохраняются, но **новые не добавляются**.
- **Работа с JSON унифицирована на основе RJSON**: чтение — через `from_str_secure` или `parse_secure` (с ограничениями на размер, глубину вложенности и повторяющиеся ключи), запись — через `rjson::fast`. `prost` в браузерный WASM не включается, поскольку это увеличило бы размер файла.
- **Исключения (интерфейсы, форму которых определяет чужой стандарт, а не наш собственный API)**: ACME, обратные вызовы OAuth/OIDC, вебхуки сторонних сервисов (например, GitHub), проверки работоспособности, раздача статических файлов, OTLP и тому подобное. Такие интерфейсы принимают обычный HTTP, как того требует соответствующий стандарт.
- Эталонные реализации: `RPoem` (`open_runo.admin.v1.Admin`) и `open-easy-web` (`server/src/connect.rs`, `proto/open_easy_web/admin/v1/admin.proto`).
- Примечание: соответствует ли код конкретного репозитория этой политике, зависит от самого репозитория. Данный раздел лишь фиксирует политику и не означает, что код уже изменён.

## HANDOFF 2026-11-05 REST全廃→Connect(ブランチ `rest-to-connect`)
- 公開APIは `POST /rs_sync.Sync/<Method>`(JSON、44メソッド、`id`/`repo`は本文、エラーは`{"code","message"}`、本文はサイズ・深さ・重複キーの上限つき)。実装は`src/connect.rs`、内部ルーターは非公開。旧`/api/*`のRESTは削除。画面(`static/index.html`)は`connectCall`で追従(ブラウザで主要操作・200/404を確認済み)。
- 例外(規格どおり): `/healthz`、`/healthz/scheduler`、`/`(静的画面)、`/api/auth/google/callback`(GoogleのOAuthリダイレクト)。
- 未了: `tests/sync_integration.rs`の双方向同期2件が失敗(移行前から失敗かは未確認)、認証あり正常系のcurl確認、VPS反映(WSLでリリースビルド→入れ替え)、mainへのマージ。
## API 方針の補足: 用語の整理と使い分け (2026-11-04)

### 日本語
**1つに統一するものではなく、別の層の話です。** 「REST の代わり」になるのは Connect・gRPC・GraphQL だけで、WASM は画面を作る技術です。

| 用語 | 何か | REST の代わりか |
|---|---|---|
| REST | URL と HTTP メソッドで操作を表す API の作り方 | 全廃する側 |
| **Connect** | `POST /サービス名/メソッド名` に JSON を送る形式。`curl` でもブラウザの `fetch` でも呼べる | はい(**採用**) |
| **gRPC** | 同じ「サービス/メソッド」の考え方を、バイナリ(protobuf)と HTTP/2 で行う形式。速く、ストリーミングも得意 | はい(**サービス同士に採用**) |
| gRPC-web | gRPC のブラウザ向けの変形版 | はい(必要なら) |
| GraphQL | 欲しい項目を問い合わせる形式 | 一部だけ(**問い合わせ(読み取り)専用**) |
| WASM | Rust をブラウザの中で動かす仕組み | いいえ(画面を作る技術) |

- **ブラウザの画面や `curl` から呼ぶ API は Connect**(POST、JSON を RJSON で読み書き)。ブラウザの WASM は素の gRPC を話せず、Connect なら `fetch` のままで、`prost` を足さずに済む(画面のサイズも増えない)。
- **サービス同士の通信(サーバー間、重い処理、ストリーミング)は gRPC。** 多くは Connect で足りるので、ストリーミングが必要になった所だけ gRPC に上げる。
- **GraphQL は、まとめて問い合わせたいときの読み取り専用。** 書き込み(操作)には使わない。
- **WASM は画面を作る技術として、そのまま使う。** 画面から呼ぶ API が Connect になっただけ。
- 外部の規格が形を決めるもの(ACME、OAuth のコールバック、第三者の Webhook、ヘルスチェック、静的ファイル、OTLP)は、規格どおりの HTTP のまま。
- **迷ったら Connect。**

### English
**These are not alternatives to unify; they sit at different layers.** Only Connect, gRPC and GraphQL can replace REST; WASM is a way to build the UI.

| Term | What it is | Replaces REST? |
|---|---|---|
| REST | API style that expresses operations through URLs and HTTP methods | The thing being abolished |
| **Connect** | `POST /Service/Method` with a JSON body; callable from `curl` and from a browser `fetch` | Yes (**adopted**) |
| **gRPC** | The same service/method idea over binary (protobuf) and HTTP/2; fast, good at streaming | Yes (**for service-to-service**) |
| gRPC-web | A browser-friendly variant of gRPC | Yes (if needed) |
| GraphQL | A query language: ask for exactly the fields you want | Partly (**read-only queries**) |
| WASM | Runs Rust inside the browser | No (a UI technology) |

- **APIs called from browser screens or `curl` use Connect** (POST, JSON read and written with RJSON). Browser WASM cannot speak plain gRPC; with Connect it stays a `fetch`, and `prost` is not needed (the binary does not grow).
- **Service-to-service calls (server to server, heavy work, streaming) use gRPC.** Connect is enough in most places; move a call to gRPC only where streaming is actually needed.
- **GraphQL is read-only**, for queries that gather several pieces of data. It is not used for writes (operations).
- **WASM stays as the way to build the UI.** The API it calls simply became Connect.
- Interfaces whose shape an outside standard dictates (ACME, OAuth callbacks, third-party webhooks, health checks, static files, OTLP) stay plain HTTP.
- **When in doubt, use Connect.**

### Deutsch (KI-Übersetzung, sprachlich überarbeitet; noch nicht von Muttersprachlern geprüft)
**Es geht nicht darum, eine einzige Technik auszuwählen – die Begriffe liegen auf unterschiedlichen Ebenen.** Als Ersatz für REST kommen nur Connect, gRPC und GraphQL in Frage; WASM dagegen ist eine Technik, mit der die Benutzeroberfläche gebaut wird.

| Begriff | Was ist das? | Ersatz für REST? |
|---|---|---|
| REST | Ein API-Stil, bei dem Operationen über URLs und HTTP-Methoden ausgedrückt werden | wird abgeschafft |
| **Connect** | `POST /Dienst/Methode` mit JSON im Body; aufrufbar mit `curl` ebenso wie mit `fetch` im Browser | ja (**gewählt**) |
| **gRPC** | Dasselbe Prinzip aus Dienst und Methode, aber über binäres protobuf und HTTP/2; schnell und gut für Streaming geeignet | ja (**zwischen Diensten**) |
| gRPC-web | Eine für den Browser angepasste Variante von gRPC | ja (bei Bedarf) |
| GraphQL | Abfragesprache, mit der man genau die benötigten Felder anfordert | teilweise (**nur für lesende Abfragen**) |
| WASM | Führt Rust-Code direkt im Browser aus | nein (Technik für die Oberfläche) |

- **APIs, die von Browseroberflächen oder per `curl` aufgerufen werden, verwenden Connect** (POST; JSON wird mit RJSON gelesen und geschrieben). WASM im Browser kann kein reines gRPC sprechen. Mit Connect bleibt es bei einem gewöhnlichen `fetch`, und `prost` ist nicht nötig – die WASM-Datei wird dadurch nicht größer.
- **Für die Kommunikation zwischen Diensten (Server zu Server, rechenintensive Aufgaben, Streaming) wird gRPC eingesetzt.** In den meisten Fällen reicht Connect aus; auf gRPC wird nur dort umgestellt, wo Streaming tatsächlich gebraucht wird.
- **GraphQL dient ausschließlich lesenden Abfragen**, wenn mehrere Informationen gebündelt abgefragt werden sollen. Für Schreibzugriffe (Operationen) wird es nicht verwendet.
- **WASM bleibt die Technik für die Oberfläche.** Geändert hat sich lediglich, dass die aufgerufene API nun auf Connect beruht.
- Schnittstellen, deren Form durch einen externen Standard festgelegt ist (ACME, OAuth-Callbacks, Webhooks von Drittanbietern, Health-Checks, statische Dateien, OTLP), bleiben gewöhnliches HTTP.
- **Im Zweifel: Connect.**

### Русский (перевод выполнен с помощью ИИ и литературно отредактирован; носителями языка пока не проверен)
**Это не варианты, из которых нужно выбрать один, а технологии разных уровней.** Заменить REST могут только Connect, gRPC и GraphQL; WASM же — это способ создания пользовательского интерфейса.

| Термин | Что это | Заменяет REST? |
|---|---|---|
| REST | Стиль построения API, при котором операции выражаются через URL и HTTP-методы | отменяется |
| **Connect** | `POST /Сервис/Метод` с телом в формате JSON; вызывается как из `curl`, так и из браузерного `fetch` | да (**выбран**) |
| **gRPC** | Тот же принцип «сервис — метод», но поверх двоичного формата protobuf и HTTP/2; работает быстро и хорошо подходит для потоковой передачи | да (**для связи между сервисами**) |
| gRPC-web | Адаптированный для браузера вариант gRPC | да (при необходимости) |
| GraphQL | Язык запросов: клиент запрашивает ровно те поля, которые ему нужны | частично (**только запросы на чтение**) |
| WASM | Позволяет выполнять код на Rust прямо в браузере | нет (технология для интерфейса) |

- **API, которые вызываются из браузерных интерфейсов или через `curl`, строятся на Connect** (POST; JSON читается и записывается через RJSON). Браузерный WASM не умеет работать с «чистым» gRPC. С Connect достаточно обычного `fetch`, а `prost` не требуется — размер WASM-файла не увеличивается.
- **Для обмена между сервисами (сервер — сервер, ресурсоёмкие задачи, потоковая передача) применяется gRPC.** В большинстве случаев достаточно Connect; на gRPC переходят только там, где потоковая передача действительно необходима.
- **GraphQL используется только для чтения**, когда нужно получить сразу несколько связанных данных. Для записи (операций) он не применяется.
- **WASM по-прежнему остаётся технологией для интерфейса.** Изменилось лишь то, что вызываемый им API теперь построен на Connect.
- Интерфейсы, форма которых задана внешним стандартом (ACME, обратные вызовы OAuth, вебхуки сторонних сервисов, проверки работоспособности, статические файлы, OTLP), остаются обычным HTTP.
- **Если есть сомнения — выбирайте Connect.**

## HANDOFF追記(2026-11-08) 依存を最新の主要版へ更新

- 更新: rand 0.10 / sha2 0.11 / hmac 0.13 / sha1 0.11 / thiserror 2 / reqwest 0.13 / russh 0.65 / russh-sftp 3 / smb2 0.43(`cargo update`でロックも更新)。
- 新APIへの修正: `rand::random`/`random_range`(thread_rng廃止)、sha2の出力は自前で16進化、hmacは`KeyInit`をimport、reqwestのTLS機能は`rustls`(aws-lc-rs)・`form`を明示。
- 確認済み: `cargo test --no-fail-fast`全通過(83+15+4)、`cargo ndk`でarm64-v8a/x86_64のreleaseビルド成功(aws-lc-rsでも通る)。Android実機の起動確認は未実施。
- 実バグではなくテスト側の食い違い: `open_gitea_list_repos_sends_expected_path_and_bearer_header`はConnect化(2aa17fb)に追従しておらず`POST /open_gitea.v1.Gitea/ListRepos`へ修正した。
- 既知: 双方向同期の結合テスト`two_way_sync_propagates_dest_only_change_back_to_source`が、全テストを一括実行した直後に稀に落ちることがあった(単独5回・全体複数回では再現せず、更新前のロックでも1回発生)。原因は未特定。

## 追記(2026-11-16) スケジュール拡充・Googleカレンダー連携・アカウント設定・認証アプリログイン

- **スケジュール**: 毎週(曜日ごとに時刻)、毎月カレンダー(今月/来月・24時間表記・「毎日」チェック)、1年分の特定日(`specific_dates`、後から変更可)に対応。判定は`is_due_schedule`、テスト追加済み。
- **Googleカレンダー連携**: OAuth2(scope `calendar.events`、非公開予定)。同期予定の登録と、スケジュール解除時の「解除しました」予定(日英・日時つき)を自動作成。Googleドライブは中止。**利用者自身のGoogle CloudのClient ID/Secretが必要**で、実OAuthの通し動作は資格情報が無く未検証(状態応答の形のみ確認)。
- **アカウント設定**: 管理者メールの変更、予備メール(OTPを受け取れる2つ目)、電話番号(参照用のみ。SMS・ログインには未使用)。電話番号未登録でメールログイン中の利用者には登録を促す案内(日英)。
- **認証アプリでのログイン**(TOTP、RFC 6238自前実装): 「2段階認証」ではなく、**メールOTPまたは認証アプリのコードの"どちらか"でログインできる別経路**。UI表記を訂正済み(旧「2段階認証/2FA」→「認証アプリでのログイン」)。
- **UI/キャッシュ**: `Cache-Control: no-cache, must-revalidate`+一度だけの強制再読込、ブラウザ自動入力の抑止、間隔の「変更を保存」ボタン、データ量に応じたプリセットの灰色表示、タイムゾーン/国表示。
- **既知の制限**: 一度も実行していないジョブは次回同期予定を推定できない、旧キャッシュの画面は一度だけ手動の強制再読込が要る、`monthly_days`はバックエンドに残るがUIは`specific_dates`を書く。
- **未了**: Google OAuthの実機確認(資格情報待ち)、本節の表記訂正のVPS反映(別途デプロイ)。


## 再開用メモ(2026-11-15、別アカウントでの再開用) / Resume notes (for resuming on another account)

### 日本語

**到達点**: 依存を最新の主要版へ更新済み(`3b144cd`)。open-giteaテストの期待値をConnectへ追従(`177d68c`)。いずれもpush済み。`cargo test --no-fail-fast`全通過(83+15+4)、`cargo ndk`でarm64-v8a/x86_64のreleaseビルド成功。

**未了・未確認**:
1. 双方向同期の結合テスト`two_way_sync_propagates_dest_only_change_back_to_source`が稀に落ちる件の原因(未特定)。単独5回・全体複数回では再現せず。調査(日英のWeb検索+GitHub)で見つかった候補: (a) Windowsでウイルス対策/indexerが一時ファイルを掴み、git操作や削除が時々失敗する、(b) `DATA_DIR="data"`が相対パスで、動作が`set_current_dir`に左右される(結合テスト4件は`CWD_LOCK`で直列化済みだが、tempdir破棄後にカレントが消える形は残る)。次の手: `DATA_DIR`を注入可能にして`set_current_dir`を廃止、失敗時に`handle.exe`で掴んでいるプロセスを確認、失敗メッセージ(`second.message`)を必ず出力。
2. Android実機での起動確認(`cargo ndk`のビルドは成功、実機は未実施。`reqwest` 0.13の`rustls`はaws-lc-rs)。
3. `reqwest`のTLSをringに揃えるか(`rustls-no-provider`+手動設定)の判断は未実施。

**注意**: cargoはPATH前置きが要る(`/c/Users/noruk/.cargo/bin`)。全テストの初回は10分近くかかるので、前面で連続実行せず`run_in_background`を使う。Androidは`ANDROID_NDK_HOME=C:\Users\noruk\AppData\Local\Android\Sdk\ndk\27.1.12297006`。`git pull --rebase`で`Cargo.lock`が衝突したら、`git checkout --ours Cargo.lock`→`cargo update`→テスト→`git add`→`git rebase --continue`。モックのテストはAPI形式が変わると静かに古くなるので、形式変更(Connect化など)のたびに期待値を実サーバー呼び出しと合わせて確認する。

**そのまま貼り付ける再開用メッセージ**:
> `F:\RS-Sync`(aon-co-jp/RS-Sync、main)の`PORTING.md`末尾「再開用メモ(2026-11-15)」を読み、(1)不安定な結合テスト`two_way_sync_propagates_dest_only_change_back_to_source`の原因特定と修正(`DATA_DIR`の注入化、失敗時のログ出力)、(2)Android実機での起動確認、の順に進めてください。長いテストは`run_in_background`で。完了したらCLAUDE.md/PORTING.mdを日英で更新してpushしてください。

### English

**Where things stand**: dependencies were updated to the latest major versions (`3b144cd`) and the open-gitea test expectation was aligned with Connect (`177d68c`); both are pushed. `cargo test --no-fail-fast` passes (83+15+4) and `cargo ndk` release builds succeed for arm64-v8a and x86_64.

**Open / unverified**:
1. The cause of the occasional failure of the two-way sync integration test `two_way_sync_propagates_dest_only_change_back_to_source` is unknown. It did not reproduce in 5 single runs or several full runs. Candidates from the research (English/Japanese web search + GitHub): (a) on Windows, antivirus/indexers briefly hold temp files so git operations or deletions fail now and then; (b) `DATA_DIR="data"` is a relative path, so behaviour depends on `set_current_dir` (the four integration tests are serialised with `CWD_LOCK`, but the cwd can still point into a dropped tempdir). Next: make `DATA_DIR` injectable and drop `set_current_dir`; use `handle.exe` to find the process holding files at failure time; always print `second.message` on failure.
2. Launching on a real Android device is not checked (the `cargo ndk` build succeeds; `reqwest` 0.13 `rustls` uses aws-lc-rs).
3. Whether to align reqwest's TLS with ring (`rustls-no-provider` + manual setup) is undecided.

**Pitfalls**: cargo needs PATH (`/c/Users/noruk/.cargo/bin`). A cold full test run takes close to 10 minutes, so use `run_in_background` instead of looping in the foreground. Android: `ANDROID_NDK_HOME=C:\Users\noruk\AppData\Local\Android\Sdk\ndk\27.1.12297006`. If `git pull --rebase` conflicts on `Cargo.lock`: `git checkout --ours Cargo.lock`, `cargo update`, run the tests, `git add`, `git rebase --continue`. Mock-based tests go stale silently when an API shape changes (e.g. the Connect migration), so re-check expectations against a real server call whenever a shape changes.

**Paste-ready resume message**:
> Read "Resume notes (2026-11-15)" at the end of `PORTING.md` in `F:\RS-Sync` (aon-co-jp/RS-Sync, main). Then (1) find and fix the cause of the flaky integration test `two_way_sync_propagates_dest_only_change_back_to_source` (make `DATA_DIR` injectable, log failures), and (2) verify the app starts on a real Android device. Use `run_in_background` for long tests. When done, update CLAUDE.md / PORTING.md in Japanese and English and push.


## 2026-11-18 追記: ログイン方式3択(otp / otp_qr / qr)とQR確認ログイン / Login modes and QR-confirm login

**日本語**: 4択ログイン方式の横展開(RS-Sync分)を実装した。`otp`(既定、メールOTPのみ)・`otp_qr`(メールOTP+QR撮影=2段階認証)・`qr`(QR撮影のみ)。「パスワード無し」は、同期先の資格情報を扱う管理アプリのため**意図的に実装しない**。QRは秘密鍵・公開鍵を使わず、3分・1回限りのランダムトークンを含むURLだけを埋め込む(撮影端末でページが開くと自動で確認され、ボタン操作は不要)。
- 変更: `src/auth.rs`(QRセッション・`login_mode`、既定は再起動でotpへ戻る安全側)、`src/main.rs`(`VerifyOtp`は`otp_qr`でトークンでなくQRを返す、`QrLoginStart/Confirm/Status/Whoami/Finish`、`GetLoginMode`、`SetLoginMode`、`/qr-confirm.html`)、`src/connect.rs`(メソッド表に7件追加)、`src/totp.rs`(`text_qr_svg`)、`static/index.html`(ログイン画面のQR表示・ポーリング、設定パネルの方式選択)、`static/qr-confirm.html`(新規)。公開は引き続きConnect(`POST /rs_sync.Sync/<Method>`)のみで、RESTは追加していない。
- 締め出し防止: `qr`はメールOTPを無効にするため、認証アプリ(TOTP)が有効なときだけ選べ、`QrLoginStart`も登録メールを名乗り、かつTOTP有効のときだけQRを出す。`SetLoginMode`はログイン必須。
- **正直な開示**: `qr`単独は秘密を持たないため弱い(画面を見た人が確認URLを開ければ通る)。通常は`otp_qr`を推奨(画面にも明記)。
- 確認済み: `cargo test --locked`全通過(auth 2件・結合4件を追加、既存含め失敗0)。実ブラウザで`qr`モードを通し(QR表示→別タブで確認URLを開く→元のタブが自動でログイン状態)。
- **未了**: 実スマホのカメラで撮影した通し試験、実SMTPでの`otp_qr`通し(メールOTPは本人が受信)、本番VPSへの反映(rs-sync・rs-sync-demoの再ビルドと再起動、旧バイナリ退避)、`login_mode`の永続化(現状は再起動でotpへ戻る)。
- 注意: ローカルの`F:\runo\repository\RS-Sync`は`origin/main`と履歴が分岐している(ahead 57 / behind 78)ため、`git pull`せず、`F:\runo\repository\_work\RS-Sync`(`origin/main`の新規clone)で作業した。

**English**: The login-mode rollout reached RS-Sync: `otp` (default, email OTP only), `otp_qr` (email OTP + QR scan = real 2-step) and `qr` (QR scan only). "No password" is **intentionally not implemented** because this admin app holds sync credentials. The QR uses no public/private keys; it only encodes a URL with a random token that lives 3 minutes and works once (the scanning device confirms automatically when the page opens, no button press).
- Changed: `src/auth.rs` (QR sessions, `login_mode`; resets to `otp` on restart, the safe side), `src/main.rs` (`VerifyOtp` returns a QR instead of a token in `otp_qr`; `QrLoginStart/Confirm/Status/Whoami/Finish`, `GetLoginMode`, `SetLoginMode`, `/qr-confirm.html`), `src/connect.rs` (7 methods added), `src/totp.rs` (`text_qr_svg`), `static/index.html` (QR display and polling on the login screen, mode selector in settings), `static/qr-confirm.html` (new). Still Connect-only (`POST /rs_sync.Sync/<Method>`); no REST added.
- Lock-out guard: `qr` disables email OTP, so it can be selected only while the authenticator app (TOTP) is enabled, and `QrLoginStart` shows a QR only for a registered email with TOTP enabled. `SetLoginMode` requires login.
- **Honest disclosure**: `qr` alone holds no secret and is weak (anyone who sees the screen and opens the URL gets in). `otp_qr` is recommended (also stated in the UI).
- Verified: `cargo test --locked` all green (2 auth + 4 integration tests added, 0 failures). In a real browser the `qr` mode worked end to end (QR shown, confirm URL opened in another tab, the first tab logged in by itself).
- **Open**: a real phone-camera scan, `otp_qr` with real SMTP (the owner receives the OTP), deployment to the production VPS (rebuild and restart rs-sync / rs-sync-demo, keep the old binary), persisting `login_mode` (it currently resets to `otp` on restart).
- Note: the local `F:\runo\repository\RS-Sync` has diverged from `origin/main` (ahead 57 / behind 78), so do not `git pull` there; the work was done in `F:\runo\repository\_work\RS-Sync` (a fresh clone of `origin/main`).

**Paste-ready resume message / 再開用メッセージ**:
> RS-Syncの「2026-11-18 追記: ログイン方式3択」を読んでください(`PORTING.md`末尾、正本はRUNO `PORTING.md`の「2026-11-18 ログイン方式の横展開」)。(1) 実スマホでQR撮影の通し試験、(2) 本番VPSへ反映(rs-sync・rs-sync-demoを再ビルド・再起動、旧バイナリ退避)、(3) 残りの横展開: RS-Ops(全面REST、先にConnect化が必要)・open-gitea・open-redmine。作業は`origin/main`の新規cloneで行い、分岐した手元クローンで`git pull`しない。/ Read "2026-11-18 Addendum: login modes" at the end of `PORTING.md`. (1) Real phone-camera QR test, (2) deploy to the production VPS (rebuild/restart rs-sync and rs-sync-demo, keep the old binary), (3) remaining rollout: RS-Ops (all REST, needs Connect first), open-gitea, open-redmine. Work in a fresh clone of `origin/main`; never `git pull` in the diverged local clone.

## 2026-11-20 v0.2.0 リリース / Release v0.2.0
- **日本語**: v0.1.1 以降の33コミット(ログイン方式3択・QR確認ログイン・`login_mode` の永続化・open-gitea連携のConnect化・依存更新)を v0.2.0 として公開。版は `Cargo.toml` の `version`。タグ `v0.2.0` の push で `release.yml` が Linux/Windows の添付を作る。試験108件成功。本番VPSは `b204fdb` 相当で稼働中(バイナリの入れ替えは不要)。
- **English**: The 33 commits since v0.1.1 (three login modes, QR confirm login, persisted `login_mode`, open-gitea over Connect, dependency updates) are released as v0.2.0. The version lives in `Cargo.toml`; pushing tag `v0.2.0` makes `release.yml` build the Linux/Windows assets. 108 tests pass. Production already runs the `b204fdb` build (no swap needed).

## 2026-11-20 依存の更新(version-control通知) / Dependency update
- **日本語**: lettre 0.11.23→0.11.24(RUSTSEC-2026-0560〜0565: STARTTLS応答の注入・SMTPコマンド注入・EHLOでのpanic・宛先の取り違え・表示名のCR/LFでのpanic・応答の無制限バッファ)、qrcode 0.14→0.15。コードの変更は不要、`cargo test` 108件成功。
- **English**: lettre 0.11.23 -> 0.11.24 (RUSTSEC-2026-0560..0565: STARTTLS reply injection, SMTP command injection, EHLO panic, wrong recipient for quoted local parts, CR/LF display-name panic, unbounded reply buffering), qrcode 0.14 -> 0.15. No code changes needed; `cargo test` 108 passed.

## 2026-11-20 同期状態の保存を確実に(ときどき落ちる試験への対策) / Reliable sync-state saving (fix for the occasionally failing test)

### 日本語
**現状(できたこと)**
- 双方向同期では、前回そろえたときのコミット番号を `data/state/<job>.json` に保存し、次の回は「どちらが変わったか」をこの番号と比べて決めます。
- これまでは、保存に失敗しても**何も言わずに無視**していました(`let _ = fs::write(..)`)。Windows ではウイルス対策などが一瞬ファイルをつかむことがあり、保存や読み込みに失敗すると、次の回は「前回の記録なし」と見なされます。すると、送信先だけを変えたのに「両方が変わった=衝突(CONFLICT)」と誤って判断していました。これが、ときどき落ちていた試験 `two_way_sync_propagates_dest_only_change_back_to_source` の、いちばん考えられる原因です。
- 直したこと: 保存は「一時ファイルに書く → 名前を変えて置き換える」方式にし、失敗したら最大10回まで少し待ってやり直します。それでも保存できなければ、同期の結果を**失敗として報告**します(黙って記録を失わない)。読み込みも、ファイルがあるのに一時的に読めないときはやり直します(ファイルが無いときは初回として扱う)。
- 試験: 新しい単体試験(保存→読み込みが一致し、一時ファイルが残らない)を追加。全109件(86+19+4)が成功。問題の試験は25回続けて実行して25回とも成功しました。
- **正直な注意**: この PC では、修正前のコードでも失敗を再現できませんでした。そのため「原因を確定した」とは言えません。いちばん疑わしい所を直した、という状態です。

**完成予定(これから)**
- 実スマホのカメラで QR を撮るログインの通し試験(人の操作が必要)。
- 実際の SMTP で `otp_qr` の通し試験。
- 本番 VPS への今回の修正の反映は、次のリリースで行います(本番は Linux なので、この不具合は起きにくい)。

### English
**Current state (done)**
- Two-way sync stores the commit id from the last successful sync in `data/state/<job>.json`. The next run compares against it to decide which side changed.
- Until now, a failed save was **silently ignored** (`let _ = fs::write(..)`). On Windows, antivirus or indexing can hold a file for a moment. When a save or read failed, the next run saw "no previous record" and wrongly reported a dest-only change as a CONFLICT (both sides changed). This is the most likely cause of the occasionally failing test `two_way_sync_propagates_dest_only_change_back_to_source`.
- The fix: the state is written to a temp file and then renamed into place, with up to 10 retries and short waits. If it still cannot be saved, the run is **reported as failed** instead of silently losing the baseline. Reads are retried too when the file exists but cannot be read for a moment (a missing file still means "first run").
- Tests: a new unit test checks that save and load round-trip and that no temp file is left behind. All 109 tests pass (86 + 19 + 4). The flaky test passed 25 out of 25 repeated runs.
- **Honest note**: on this PC the failure could not be reproduced even with the old code, so the cause is not proven. We fixed the most likely culprit.

**Planned (next)**
- An end-to-end QR login test with a real phone camera (needs a person).
- An `otp_qr` run with real SMTP.
- Deploying this fix to the production VPS with the next release (production runs on Linux, where this problem is unlikely).

## 2026-11-20 追記: RS-Sync の同期状態の修正を本番へ反映 / Update: RS-Sync state fix deployed to production

### 日本語
- `d73c2c1`(同期の記録を確実に保存する修正)を、VPS と同じ glibc 2.39 の WSL `Ubuntu-24.04` で作り(`vps-build.sh`、検査OK)、VPS の `rs-sync`(本番)と `rs-sync-demo`(デモ)を入れ替えました。2つは同じプログラムを使っています。
- 旧版は `/root/rs-sync/target/release/rs-sync.before-state-20261120` に残しました。失敗したら自動で元に戻す手順付きで、戻す必要はありませんでした。
- 確認したこと:
  - 本番: `GetLoginMode` 200、認証なしの `ListAccounts` 401。
  - デモ: `GetLoginMode` 200、`ListAccounts` 200。
  - 旧 `/api/accounts` は 404。公開URL 200、`/healthz` 200、エラーログ0、足りないライブラリ0。
- これで「本番への反映」は完了です。残りは、実スマホのカメラでの QR ログインと、実際のメールでの `otp_qr` の通し試験(人の操作が必要)です。

### English
- `d73c2c1` (reliable sync-state saving) was built in WSL `Ubuntu-24.04` with glibc 2.39, the same as the VPS (`vps-build.sh`, check OK). It was swapped into `rs-sync` (production) and `rs-sync-demo` (demo) on the VPS; both use the same binary.
- The old binary is kept at `/root/rs-sync/target/release/rs-sync.before-state-20261120`. The swap had automatic rollback on failure, and no rollback was needed.
- Verified:
  - Production: `GetLoginMode` 200; unauthenticated `ListAccounts` 401.
  - Demo: `GetLoginMode` 200; `ListAccounts` 200.
  - Old `/api/accounts` 404; public URL 200; `/healthz` 200; error log 0; no missing libraries.
- The production deploy is done. Still open: a QR login with a real phone camera and an `otp_qr` run with real mail (both need a person).

## Versionless API の方針 / Versionless API policy (2026-11-25)
**日本語**: このリポジトリのAPIは **Versionless**(URL・パッケージ名に `v1` 等を付けず、互換性を壊さず足すだけで進化させる)。欄は足すだけ・足す欄は省略可能・知らない欄は無視・名前変更は新名を足して旧を非推奨に(期限は既定で6か月以上、使用0を確認してから削除)・enumは未知の値を許容・安全上の緊急修正は例外。既存の `.v1` は呼び出し側を壊さないよう当面残し、版なしの別名を追加して段階的に畳む。詳細・出典は [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md) 末尾。適用はこれから順に行う。
**English**: This repository's APIs are **Versionless**: no `v1` in URLs or package names; evolve by adding only, without breaking compatibility. Only add fields, new fields are optional, ignore unknown fields, rename by adding the new name and deprecating the old (default deadline 6 months or more, remove only after confirming zero use), tolerate unknown enum values, emergency security fixes are the exception. Existing `.v1` names stay for now so callers do not break; a versionless alias is added and `.v1` is retired in stages. Details and sources: the end of [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md). Rollout is step by step.


## 2026-11-26 `.v1` 即削除・版なし名へ統一 / `.v1` removed immediately, versionless names only

### 日本語
- ユーザー指示(2026-11-26)により、自前APIの版つき名(`rs_sync.v1.…`)は**猶予なしで削除**し、版なし名(`rs_sync.Sync/<Method>`)だけにした。旧名は404を返す(試験 `v1_names_are_gone_versionless_works` で確認)。画面・試験・文書・メール文面の呼び出しも版なし名へ書き換え済み。
- 第三者の規格名(`grpc.health.v1` 等)は対象外で触っていない。
- 本番(VPS)への反映・実測は、このコミットの後の記録(下の「本番反映」行)を参照。反映前は旧名が本番で動いている。
- **再開用メッセージ(別アカウントでそのまま貼り付け)**: 前の続きです。`RS-Sync` の README/CLAUDE/PORTING の「2026-11-26 `.v1` 即削除」を読み、(1)`vps-build.sh`(Ubuntu-24.04)でビルドし `check-glibc.sh` を通す、(2)VPSの該当サービスを `*.before-v1del-20261126` にバックアップして入れ替える、(3)新名200/401・旧名404・`/healthz` 200・エラーログ0を実測、(4)結果をこの節に追記してpush。VPSのcloneは `git pull` せず fetch+reset。関連リポジトリ: RS-EC・RS-Blog・RS-Sync(RS-Opsは必要なら)・`runo`。秘密は出さない、VPSでビルドしない、新しいRESTは作らない。

### English
- Per the user's instruction (2026-11-26), the versioned names of our own API (`rs_sync.v1.…`) were **deleted immediately with no grace period**; only the versionless names (`rs_sync.Sync/<Method>`) remain. Old names return 404 (test `v1_names_are_gone_versionless_works`). Callers in the UI, tests, docs and mail text were rewritten to the versionless names.
- Third-party standard names (`grpc.health.v1` etc.) are out of scope and untouched.
- For the production swap and measurements see the later "production" note below; before that, production still serves the old names.
- **Resume message (paste as is on another account)**: Continuing from before. Read "2026-11-26 `.v1` removed immediately" in the README/CLAUDE/PORTING of `RS-Sync`, then (1) build with `vps-build.sh` (Ubuntu-24.04) and pass `check-glibc.sh`, (2) back up the VPS service as `*.before-v1del-20261126` and swap it, (3) measure new names 200/401, old names 404, `/healthz` 200, error log 0, (4) append the result to this section and push. Never `git pull` VPS clones (fetch+reset). Related repos: RS-EC, RS-Blog, RS-Sync (RS-Ops if needed), `runo`. Never print secrets, never build on the VPS, no new REST.

### 本番反映(2026-11-26) / Production (2026-11-26)
- **日本語**: `vps-build.sh`(Ubuntu-24.04、glibc検査OK)でビルドし、`*.before-v1del-20261126` にバックアップして入れ替え・再起動。実測: 新名 本番 ListAccounts 401(認証なし)・GetLoginMode 200、デモ 200、旧名(`.v1`) 404、`/healthz` 200、エラーログ0。ロールバックはバックアップを元の名前へ戻して再起動。上の「反映前は旧名が本番で動いている」は反映済みのため無効。
- **English**: Built with `vps-build.sh` (Ubuntu-24.04, glibc check OK), backed up as `*.before-v1del-20261126`, swapped and restarted. Measured: new names production ListAccounts 401 without auth and GetLoginMode 200, demo 200, old (`.v1`) names 404, `/healthz` 200, error log 0. Roll back by restoring the backup under the original name and restarting. The "production still serves the old names" remark above is obsolete now.

## 完成まで作り切る方針 / Finish everything policy (2026-11-27)
**日本語**: 全リポジトリで、**未確認は自動で確認し、未実施は実施し、未了は完成させる**(確認を求めず進める)。使用頻度が低いと判断される機能や、**1から作り直す大規模開発になる内容でも、やめずに最後まで開発・TEST・DEBUGする**(別の方式で済ませない、後回しにしない)。進め方: 調査(英語・日本語の検索とGitHub) → 設計 → 実装 → 実機/実データで確認 → 失敗は原因を直して再試験 → README・CLAUDE・PORTING・POLICY を日英で更新 → push。「できた」と書くのは実測した範囲だけ、確認できなかった所は「未確認」と正直に書く。例外(確認を取る): 元に戻せない削除、秘密の公開、所有者の認証・決済・実機操作が要るもの、利用者のシステム設定の変更。
**English**: In every repository, **verify what is unverified, do what is not yet done, and finish what is unfinished** automatically, without asking. Even features that look rarely used, or work that means **a large rewrite from scratch, are developed, tested and debugged to the end** (no substituting another approach, no postponing). Method: research (English and Japanese search plus GitHub) -> design -> implement -> verify on real devices or data -> fix causes and retest on failure -> update README, CLAUDE, PORTING and POLICY in Japanese and English -> push. Write "done" only for what was measured, and say "unverified" honestly for the rest. Exceptions that still need confirmation: irreversible deletions, publishing secrets, anything needing the owner's authentication, payment or real-device actions, and changes to the user's system settings.

## 2026-12-05 Windows インストーラー / Windows installer

**日本語**: アンインストールは `{app}` フォルダーごと消さず、利用者のデータと設定を残します。(実機の試験は未実施)

**English**: Uninstall no longer deletes the whole app folder, so user data and settings are kept. (not tested on a machine)

## 2026-12-11 SFTP を russh から rstd-ssh へ / SFTP moved from russh to rstd-ssh

**日本語**: フォルダ同期の SFTP を `russh`+`russh-sftp` から、依存なしの同期実装 [`rstd-ssh`](https://github.com/aon-co-jp/RStd)(aon-co-jp/RStd)へ置き換えた。`cargo tree -e normal` に russh は出ない。
- 鍵交換は mlkem768x25519-sha256(ポスト量子ハイブリッド、OpenSSH 10.0 以降の既定)を最優先、だめなら curve25519-sha256(strict KEX、Terrapin 対策)。
- ホスト鍵: 旧版は全ての鍵を受け入れていた。今回 TOFU にした: 初回の鍵を `data/sftp_known_hosts`(`RS_SYNC_SFTP_KNOWN_HOSTS` で変更可、OpenSSH 形式)に記録し、以後は違う鍵を拒否する。
- 認証: パスワード、または鍵(ssh-ed25519、RSA 2048 ビット以上の PEM / openssh-key-v1。暗号化された鍵は未対応)。
- 修正: 基底フォルダ自体が無いと書き込みが `No such file` で失敗していたので、先頭から順に作るようにした。
- 実測: 実 VPS(OpenSSH 9.9p1、RSA PEM 鍵)で `--ignored` の SFTP 試験3件(往復・削除・ミラー削除)が成功。記録と違う鍵を置くと「changed; refusing」で接続を拒否することも確認。`cargo test` 116件成功。
- 未対応・未確認: ECDSA 鍵・RSA ホスト鍵(rstd-ssh 側が未対応)、Android 実機での SFTP。
- 調査と採否は RStd の PORTING.md に記録(OpenSSH 10 の既定鍵交換、draft-ietf-sshm-mlkem-hybrid-kex、Terrapin)。

**English**: Folder-sync SFTP moved from `russh` + `russh-sftp` to the dependency-free synchronous [`rstd-ssh`](https://github.com/aon-co-jp/RStd). russh no longer appears in `cargo tree -e normal`.
- Key exchange prefers mlkem768x25519-sha256 (post-quantum hybrid, OpenSSH 10.0+ default) and falls back to curve25519-sha256 (strict KEX against Terrapin).
- Host keys: the old code accepted every key. Now TOFU: the first key is recorded in `data/sftp_known_hosts` (OpenSSH format; override with `RS_SYNC_SFTP_KNOWN_HOSTS`) and a different key later is refused.
- Auth: password, or a key (ssh-ed25519, RSA 2048+ in PEM or openssh-key-v1; encrypted keys not supported).
- Fix: writes failed with `No such file` when the base folder itself did not exist; folders are now created from the top.
- Measured: the 3 `--ignored` SFTP tests (round trip, remove, mirror delete) pass against the real VPS (OpenSSH 9.9p1, RSA PEM key). A mismatching recorded key makes the connection fail with "changed; refusing". `cargo test`: 116 pass.
- Not supported / unverified: ECDSA keys and RSA host keys (not in rstd-ssh yet), SFTP on a real Android device.
- Research and adopt/reject notes are in RStd's PORTING.md (OpenSSH 10 default KEX, draft-ietf-sshm-mlkem-hybrid-kex, Terrapin).

## 2026-12-11 パスフレーズ付き秘密鍵 / Passphrase-protected private keys
**日本語**: SFTP の秘密鍵がパスフレーズ付き(ssh-keygen の既定 aes256-ctr、または aes128-ctr)でも使えるようになった。パスフレーズは `RS_SYNC_SFTP_KEY_PASSPHRASE_FILE`(ファイルの中身、末尾の改行は除く。こちらを優先)か `RS_SYNC_SFTP_KEY_PASSPHRASE`(値)から読む。値はログや誤りの文言に出さない。誤ったパスフレーズは「wrong passphrase」で失敗する。実測: 暗号化した鍵で実 VPS への ローカル→SFTP→ローカルの往復 が成功し、誤ったパスフレーズは拒否された。aes256-gcm で暗号化した鍵と暗号化 PEM は未対応(`ssh-keygen -p` で作り直せば aes256-ctr になる)。
**English**: SFTP private keys protected with a passphrase (ssh-keygen's default aes256-ctr, or aes128-ctr) now work. The passphrase is read from `RS_SYNC_SFTP_KEY_PASSPHRASE_FILE` (file contents without the trailing newline; takes precedence) or `RS_SYNC_SFTP_KEY_PASSPHRASE` (the value). It never appears in logs or error messages; a wrong passphrase fails with "wrong passphrase". Measured: the local→SFTP→local round trip against the real VPS succeeded with an encrypted key, and a wrong passphrase was refused. aes256-gcm-encrypted keys and encrypted PEM are not supported (`ssh-keygen -p` re-encrypts to aes256-ctr).
