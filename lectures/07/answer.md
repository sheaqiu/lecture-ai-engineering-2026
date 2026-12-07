# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```


- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：aie2026-exercises
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
aws logs tail /aws/lambda/simplechat-chat --since 15m --region us-east-1nce 15m --region us-east-1
2026-12-07T05:55:49.771000+00:00 2026/12/07/[$LATEST]358bba85dd574fe3b73870823533c6d9 INIT_START Runtime Version: python:3.14.mainline.v118  Runtime Version ARN: arn:aws:lambda:us-east-1::runtime:eaebdc1115476ede1dce9876df554dcaaae527c20c43bd19bfeaa754e9eafb4d
2026-12-07T05:55:50.129000+00:00 2026/12/07/[$LATEST]358bba85dd574fe3b73870823533c6d9 START RequestId: 07e0b578-ad2a-4685-b679-a1687d25d25b Version: $LATEST
2026-12-07T05:55:52.129000+00:00 2026/12/07/[$LATEST]358bba85dd574fe3b73870823533c6d9 Initialized Bedrock client in region: us-east-1
2026-12-07T05:55:52.129000+00:00 2026/12/07/[$LATEST]358bba85dd574fe3b73870823533c6d9 Processing message: やほー
2026-12-07T05:55:52.129000+00:00 2026/12/07/[$LATEST]358bba85dd574fe3b73870823533c6d9 Using model: us.amazon.nova-lite-v1:0
2026-12-07T05:55:52.129000+00:00 2026/12/07/[$LATEST]358bba85dd574fe3b73870823533c6d9 Calling Bedrock invoke_model API with payload: {"messages": [{"role": "user", "content": [{"text": "やほー"}]}], "inferenceConfig": {"maxTokens": 512, "stopSequences": [], "temperature": 0.7, "topP": 0.9}}
2026-12-07T05:55:53.131000+00:00 2026/12/07/[$LATEST]358bba85dd574fe3b73870823533c6d9 Bedrock response: {"output": {"message": {"content": [{"text": "やほー！こんにちは！今日はどんなことをして過ごしているのかな？何か質問があったら、いつでも聞いてね！😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 31, "totalTokens": 35, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T05:55:53.149000+00:00 2026/12/07/[$LATEST]358bba85dd574fe3b73870823533c6d9 END RequestId: 07e0b578-ad2a-4685-b679-a1687d25d25b
2026-12-07T05:55:53.149000+00:00 2026/12/07/[$LATEST]358bba85dd574fe3b73870823533c6d9 REPORT RequestId: 07e0b578-ad2a-4685-b679-a1687d25d25b Duration: 3019.79 ms    Billed Duration: 3374 ms        Memory Size: 128 MB  Max Memory Used: 91 MB  Init Duration: 353.63 ms

```

- 気づき・疑問：Terraform で 36 個のリソースを一括構築でき、未認証の API アクセスが 401 で遮断される仕組みを実感できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：AWS へのデプロイ結果と CloudWatch Logs をもとに、アプリの動作・公開範囲と権限・AWS リソース構成・月額推論コスト試算を整理した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：CloudFront 経由でログイン後、「やほー」を送信し Amazon Nova Lite (`us.amazon.nova-lite-v1:0`, `us-east-1`) から正常な応答を確認。未認証での `POST /prod/chat` は `HTTP 401`（`Unauthorized`）で遮断。CloudWatch Logs では入力 4 tokens / 出力 31 tokens、Duration `3019.79 ms`（Init `353.63 ms`）、メモリ `91 MB / 128 MB` を確認。
  - **公開範囲と権限**：CloudFront は静的ファイルを HTTPS 配信（S3 は OAC 経由のみ許可し直接公開なし）。API Gateway は Cognito Authorizer で有効な JWT がない通信を 401 で拒否。Cognito は `allowed_emails` 登録者のみログイン可。Lambda の IAM ロールは CloudWatch Logs 出力と Bedrock 推論呼び出しのみに限定。
  - **構成（主な AWS リソース）**：CloudFront / S3（フロントエンド配信・保管）、Cognito（認証・JWT 発行）、API Gateway（API 受付・認証検証）、Lambda（バックエンド処理）、Amazon Bedrock（LLM 推論）、CloudWatch Logs（ログ記録）、IAM（最小権限管理）の計 36 リソース。
  - **月額推論コスト試算**：Amazon Nova Lite（`us-east-1` オンデマンド：入力 `$0.06 / 1M tokens`、出力 `$0.24 / 1M tokens`）で、10 人 × 1 日 10 回 × 30 日 = 月 3,000 回（1 回あたり入力 500 / 出力 300 tokens）と仮定。入力 `1.5M × $0.06 = $0.09` ＋ 出力 `0.9M × $0.24 = $0.216` ＝ **約 $0.31 / 月（約 46 円 / 月）**。Lambda・API Gateway 等はこの規模なら無料枠内または数十円程度。
- AI ツールを使った箇所と、自分で確かめた範囲：Terraform コマンドの進め方や AWS 各サービスの役割・コスト計算式の整理に AI ツールを活用。実際の `aws sso login`、`terraform plan / apply`、チャット画面でのログインと送信、未認証 `curl` の 401 応答、CloudWatch Logs の出力はすべて自分の環境で実行して確認した。
- 気づき・疑問：個人や小規模チーム向けのチャットアプリであれば、サーバーレス構成＋軽量モデル（Nova Lite）により月額数十円レベルで運用できることが分かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の Bedrock 呼び出しペイロード（`request_payload`）に `system` プロンプトを追加した。通常のチャットボットから「朝のパーソナルアシスタント（1. 天気・服装注意、2. 予定・タスク整理、3. 応援メッセージの3項目で返答）」へ振る舞いを変えるため。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`（変更対象は `aws_lambda_function.chat` のみ。コードのハッシュ値更新による in-place 変更で、他の35リソースは変更なし）
- 変更の前後の結果（同じ質問での違い）：
  - **変更前**：通常の自由会話形式で返答（例：「やほー」に対し一般的な挨拶。入力 4 / 出力 31 / 合計 35 tokens、Duration `3019.79 ms`）。
  - **変更後**：「おはよう！今日は午後に授業があって、夜に課題を終わらせたいよー」に対し、指定した 1. 天気・服装、2. 優先度付きタスク（①午後の授業・②課題・③教材準備）、3. 応援メッセージの 3 項目形式で返答。Lambda ログは入力 `120` / 出力 `132` / 合計 `252` tokens、Duration `3033.46 ms`（Init `320.33 ms`）、メモリ `90 MB / 128 MB`。なお、外部天気 API がないためモデルが「晴れ・傘不要」と推測（ハルシネーション）する挙動も確認できた。
- 戻し方と、戻した結果：git checkout -- ../../simplechat/lambda/index.py でコードを元に戻し、terraform apply を実行（Apply complete! Resources: 0 added, 1 changed, 0 destroyed.）。チャット画面でも通常の応答に戻ったことを確認した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Google Gemini API（エンドポイント：`https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`）、使用モデル：`gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：
  - **認証**：HTTP ヘッダー `x-goog-api-key` で API キーを送信。
  - **リクエスト**：`contents` 配列（役割を Bedrock の `user` / `assistant` から `user` / `model` へ変換し、`parts: [{"text": ...}]` に格納）と `generationConfig`（`maxOutputTokens: 512`, `temperature: 0.7`, `topP: 0.9`）を JSON で POST 送信。
  - **レスポンス**：回答本文は `candidates[0].content.parts[0].text`、トークン数は `usageMetadata` から取得。
- API キーの渡し方：Terraform state に平文のキーを残さないため、AWS CLI で AWS Secrets Manager（シークレット名 `simplechat/gemini-api-key`）に保存し、`lambda.tf` で `data "aws_secretsmanager_secret"` の ARN を環境変数 `GEMINI_SECRET_ARN` として Lambda に渡した。`index.py` では起動時に `secretsmanager:GetSecretValue` で取得し、グローバル変数にキャッシュして再利用する構成とした。
- 観測した失敗と、その原因・修正の根拠：
  - `aws secretsmanager create-secret` 実行時に `ResourceExistsException`（同名シークレットが既に存在）が発生したため、新規作成をスキップし既存のシークレット ARN をデータソースで参照した。
  - Lambda に外部パッケージを同梱せずデプロイをシンプルに保つため、Python 標準ライブラリ `urllib.request` を使用し、API Gateway（29秒）／Lambda（30秒）の上限より短い `25` 秒のタイムアウトを設定した。
- 動作の結果（Lambda のログなど）：
  - チャット画面から「やほー桃太郎の話を3行で教えて」と送信し、番号付き 3 行で要約された応答が返ることを確認した。
  - CloudWatch Logs：`Loaded Gemini API key from Secrets Manager`、`Using model: gemini-3.5-flash-lite`、`usageMetadata` は入力 `12` / 出力 `110` / 合計 `122` tokens、Duration `3405.61 ms`（Init `345.05 ms`）、メモリ `92 MB / 128 MB`。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore` で `simplechat/lambda/index.py` と `simplechat/terraform/lambda.tf` を元に戻し、`terraform.tfvars` の `model_id` を `"us.amazon.nova-lite-v1:0"` に戻して `terraform plan` / `terraform apply` を実行した（plan 最後の行は `No changes. Your infrastructure matches the configuration.`、`Apply complete! Resources: 0 added, 0 changed, 0 destroyed.`）。画面上も `Powered by Amazon Bedrock` に戻り、通常の応答を確認した（発展2 には進まず、発展1 までで提出）。


### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<アカウントID>-us-east-1 を削除しました。`（あわせて `simplechat/gemini-api-key` も Secrets Manager から削除済み）
