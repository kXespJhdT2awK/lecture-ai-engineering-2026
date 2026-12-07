# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：E1GY2F3II3WSR6
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T15:00:50.161000+00:00 2026/11/30/[$LATEST]ac28323d02ef40e0be5840444eb9a68f Using model: us.amazon.nova-lite-v1:0
2026-11-30T15:00:52.200000+00:00 2026/11/30/[$LATEST]ac28323d02ef40e0be5840444eb9a68f Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-11-30T15:00:53.452000+00:00 2026/11/30/[$LATEST]ac28323d02ef40e0be5840444eb9a68f Bedrock response: {"output": {"message": {"content": [{"text": "富士山の高さは3,776メートルです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 17, "outputTokens": 16, "totalTokens": 33, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T15:00:53.459000+00:00 2026/11/30/[$LATEST]ac28323d02ef40e0be5840444eb9a68f REPORT RequestId: e80d3b3a-7d79-4982-b68a-2c91fc2bddea	Duration: 5014.96 ms	Billed Duration: 5302 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 286.68 ms
```

- 気づき・疑問：自分のアカウントの Bedrock は `ThrottlingException`（Too many tokens per day）で、ログに `Switching to the shared Bedrock role` が出て共有のロール経由で回答が返った。実行時間の約5秒のうち、自分のアカウントへの呼び出しが失敗してから切り替えるまでに約2秒かかっている。ログインしない `curl` は API Gateway の Cognito オーソライザーで 401 になり、Lambda のログには出ないことも確かめた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：Codespaces ではなく手元の Mac（AWS CLI 2.42.7、Terraform 1.14.0）で、SSO ログインから plan・apply・動作確認まで行った（基礎）。続けて `model_id` を Nova Micro に変えて plan の差分を読み、再デプロイして同じ質問で比べ、Nova Lite に戻した（実装）。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-11-30 15:00:50 UTC（12/1 00:00 JST）に「富士山の高さは何メートルですか？一文で答えてください。」を送り、「富士山の高さは3,776メートルです。」が返った。モデルは `us.amazon.nova-lite-v1:0`（共有のロールに切り替え）、usage は inputTokens 17・outputTokens 16、Lambda の Duration は 5014.96 ms（Billed 5302 ms、メモリ 128 MB 中 92 MB 使用、Init 286.68 ms）。
  - 公開範囲：画面の URL（CloudFront）は誰でも開けるが、表示されるのはログイン画面だけ。API（API Gateway の `/chat` POST）は Cognito の ID トークンがないと 401 で、Lambda まで届かない。サインアップは無効で、ログインできるのは `allowed_emails` に書いた 1 アドレス（Terraform が作った `aws_cognito_user.allowed[0]`）だけ。ログインしないと、質問の送信と Bedrock の呼び出しが一切できない。S3 のバケットは公開アクセスをブロックし、CloudFront の OAC からだけ読める。
  - 構成（`terraform state list` の 44 行のうち主なもの）：画面の配信は `aws_cloudfront_distribution.website` と `aws_cloudfront_origin_access_control.website`、画面ファイルの保存は `aws_s3_bucket.website`・`aws_s3_bucket_policy.website`・`aws_s3_bucket_public_access_block.website`・`aws_s3_object.frontend[...]`・`aws_s3_object.index_html`・`aws_s3_object.config_js`、認証は `aws_cognito_user_pool.chatbot`・`aws_cognito_user_pool_client.chatbot`・`aws_cognito_user.allowed[0]`、API の入口は `aws_api_gateway_rest_api.chatbot`・`aws_api_gateway_resource.chat`・`aws_api_gateway_method.chat_post`・`aws_api_gateway_authorizer.cognito`・`aws_api_gateway_stage.prod` など、処理は `aws_lambda_function.chat`・`aws_lambda_permission.api_gateway`・`aws_iam_role.chat_lambda`、回答の生成の権限は `aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel`・`bedrock:InvokeModelWithResponseStream`・共有ロールへの `sts:AssumeRole`）、ログは `aws_cloudwatch_log_group.chat_lambda`。
  - 月額試算：前提は利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回、1 回あたり入力 17・出力 16 トークン（STEP 5 のログ）。単価は Price List API（`aws pricing get-products`、us-east-1）で確かめた Nova Lite のオンデマンド単価で、入力 0.00006 USD／1,000 トークン、出力 0.00024 USD／1,000 トークン。推論の月額 = 20,000 ×（17 × 0.00000006 ＋ 16 × 0.00000024）= 20,000 × 0.00000486 ≒ 0.10 USD。会話を続けて履歴が入力に積み上がる場合（仮に入力 500・出力 300 トークン）は 20,000 ×（500 × 0.00000006 ＋ 300 × 0.00000024）≒ 2.04 USD。推論以外（無料利用枠を引く前）は、Lambda が 20,000 回 × 5.3 秒 × 0.125 GB = 13,250 GB 秒 × 0.0000166667 USD ≒ 0.22 USD とリクエスト料 0.004 USD、API Gateway（REST）が 20,000 × 3.5 USD／100 万 ≒ 0.07 USD で、CloudFront・S3・CloudWatch Logs は数 MB 程度の転送と保存なので 0.1 USD 未満の見込み。合計はおよそ 0.5 USD／月（長い会話を想定しても 2.5 USD 程度）。Lambda の 1 か月 40 万 GB 秒・100 万リクエストの無料枠などの適用条件は別に確かめる。
- AI ツールを使った箇所と、自分で確かめた範囲：コマンドの実行と記録の下書きに Claude Code を使った。plan が作成だけの 36 件であること、Lambda の権限が Bedrock の 2 操作と共有ロールの AssumeRole だけであること、ログの usage と実行時間、単価（Price List API の値）、401 の応答は、出力を見て確かめた。
- 気づき・疑問：推論の費用は 1 回 0.000005 USD 程度で、Lambda の実行時間（約5秒のうち多くが Bedrock の待ち）のほうが費用に効く。Bedrock の応答を待つ間も Lambda の課金が続くので、応答が遅いモデルほど Lambda 側の費用が増える。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。単価が入力 0.000035 USD・出力 0.00014 USD／1,000 トークンと Nova Lite より約 4 割安く、短い質問に答えるだけなら十分か確かめるため。共有の Bedrock でも使える Nova のモデルの中から選んだ。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。変わるのは `aws_lambda_function.chat` だけで、update in-place、差分は環境変数 `"MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` の 1 行（出力の `model_id` も同じく変わる）。apply は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 変更の前後の結果（同じ質問での違い）：同じ「富士山の高さは何メートルですか？一文で答えてください。」に対し、Nova Lite は「富士山の高さは3,776メートルです。」（入力 17・出力 16 トークン、Duration 5014.96 ms）、Nova Micro は「富士山の高さは約3,776メートルで、日本最高峰です。」（入力 17・出力 22 トークン、Duration 6537.88 ms）。Micro のほうが一文に情報を足し、出力が 6 トークン多かった。どちらも共有のロールに切り替えており、実行時間の差は切り替えと共有の枠の混み具合の影響が大きく、モデルの速さの差とは言えない。変更後のログ：

```text
2026-11-30T15:01:50.478000+00:00 2026/11/30/[$LATEST]2ed46aa88e244bad86e936e33cc5ab4b Using model: us.amazon.nova-micro-v1:0
2026-11-30T15:01:53.998000+00:00 2026/11/30/[$LATEST]2ed46aa88e244bad86e936e33cc5ab4b Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-11-30T15:01:55.188000+00:00 2026/11/30/[$LATEST]2ed46aa88e244bad86e936e33cc5ab4b Bedrock response: {"output": {"message": {"content": [{"text": "富士山の高さは約3,776メートルで、日本最高峰です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 17, "outputTokens": 22, "totalTokens": 39, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T15:01:55.199000+00:00 2026/11/30/[$LATEST]2ed46aa88e244bad86e936e33cc5ab4b REPORT RequestId: 862e6826-cec6-430e-867c-f2fb9e68bebb	Duration: 6537.88 ms	Billed Duration: 6885 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 346.96 ms
```
- 戻し方と、戻した結果：`terraform.tfvars` は Git に入っていないので、`model_id` を手で `us.amazon.nova-lite-v1:0` に書き直し、plan で `"MODEL_ID" = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"` の `Plan: 0 to add, 1 to change, 0 to destroy.` を確かめてから apply した（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）。そのあとの `terraform plan` は `No changes. Your infrastructure matches the configuration.` で、基礎を終えたときと同じ状態に戻った。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（スクリプトは版の削除で `--query` の書き方が通らず止まったため、同じ手順を手で実行した。`list-object-versions` で 27 件の版と削除マーカーを消し、`delete-bucket` 後の `head-bucket` が 404）
