# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1CQDOPOKZUJMP
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T15:52:32.272000+00:00 2026/12/13/[$LATEST]46f81e708ba14814b14fab90405bda2c Using model: us.amazon.nova-lite-v1:0
2026-12-13T15:52:33.330000+00:00 2026/12/13/[$LATEST]46f81e708ba14814b14fab90405bda2c Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いが必要ですか？何か質問があれば、お気軽に聞いてくださいね。元気に過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 37, "totalTokens": 39, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T15:52:33.333000+00:00 2026/12/13/[$LATEST]46f81e708ba14814b14fab90405bda2c REPORT RequestId: 8e09fdad-83ee-451f-b764-b7d654d30914       Duration: 2974.42 ms    Billed Duration: 3372 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 397.42 ms
```

- 気づき・疑問：
  - `terraform plan` で作成される 36 リソースと、Lambda の設定（`runtime = "python3.14"`、`memory_size = 128`、`timeout = 30`、`MODEL_ID = "us.amazon.nova-lite-v1:0"` 等）および権限を事前に目視確認したうえで `apply` できた。
  - ログイン前の API 呼び出しに対して API Gateway が Cognito 認証で `HTTP/2 401` を返して遮断しており、未認証リクエストでは Lambda が実行されない（ログにも出ない）ことを確認できた。
  - Lambda の初回実行では `Init Duration: 397.42 ms`（コールドスタート）を含め `Duration: 2974.42 ms`（`Billed Duration: 3372 ms`）、メモリ使用量は `90 MB / 128 MB` であった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  演習の STEP 1〜5 を通してチャットアプリを自分の専用 AWS アカウントへ Terraform で初回デプロイし、公開 URL からのログイン・チャット応答、未認証時の 401 拒否、CloudWatch Logs の記録、`terraform state list` による構成確認、および実測トークン数に基づく月額コスト試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：
    - 実行時刻：`2026-12-13T15:52:32〜33 UTC`（2026-12-14 00:52 JST）
    - 使用モデル：`us.amazon.nova-lite-v1:0`（自分のアカウントの Bedrock で応答、`Switching` ログなし）
    - トークン数：`inputTokens: 2`、`outputTokens: 37`、`totalTokens: 39`
    - 実行時間・メモリ：`Duration: 2974.42 ms`、`Billed Duration: 3372 ms`、`Init Duration: 397.42 ms`、`Max Memory Used: 90 MB / 128 MB`
  - **公開範囲**：
    - 画面 URL（CloudFront）自体はブラウザから開けるが、サインアップ機能（Create Account）は無効化されており、`terraform.tfvars` の `allowed_emails` に登録したユーザー（`aws_cognito_user.allowed[0]`）しかログインできない。
    - ログインせずに API Gateway のエンドポイントへ直接 POST すると `HTTP/2 401`（`UnauthorizedException`）が返り、チャット機能・Bedrock 呼び出しは利用できない。
  - **構成（`terraform state list` の各リソースと役割の対応）**：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.*`、`aws_api_gateway_integration.*`、`aws_api_gateway_method_response.*`、`aws_api_gateway_integration_response.*`、`aws_api_gateway_gateway_response.cors[...]`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、`aws_lambda_permission.api_gateway`
    - アプリの処理：`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - 回答の生成（Bedrock 接続権限）：`aws_iam_role_policy.chat_lambda_bedrock`（呼び出し先は Amazon Bedrock の `us.amazon.nova-lite-v1:0`）
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
  - **月額試算（Amazon Nova Lite・米国内 Standard 従量単価：入力 `$0.06` / 100万tokens、出力 `$0.24` / 100万tokens、無料枠控除前）**：
    - 質問数の仮定：利用者 100人 × 1日 10回 × 20営業日 ＝ **20,000回/月**
    - ① 今回の実測 1 ターン（入力 2 tokens・出力 37 tokens）で試算した場合：
      - 入力：20,000 × 2 = 40,000 tokens（0.04M） → `0.04 × $0.06 = $0.0024`
      - 出力：20,000 × 37 = 740,000 tokens（0.74M） → `0.74 × $0.24 = $0.1776`
      - 推論月額合計：**`$0.18 / 月`**
    - ② 実務の複数ターン会話（会話履歴の蓄積を見込み、1 回あたり平均 入力 2,000 tokens・出力 500 tokens）で試算した場合：
      - 入力：20,000 × 2,000 = 40M tokens → `40 × $0.06 = $2.40`
      - 出力：20,000 × 500 = 10M tokens → `10 × $0.24 = $2.40`
      - 推論月額合計：**`$4.80 / 月`**
    - 上記の推論費用に加え、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用量に応じた従量課金（無料利用枠の条件は別途確認が必要）が加算される。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：実行手順の整理、月額試算の検算、`answer.md` の構成整理。
  - 自分で確かめた範囲：AWS SSO ログインとアカウント確認、`terraform plan` / `apply` の実行と結果確認、ブラウザでのログイン・パスワード変更・チャット応答確認、`curl` による未認証 `401` の確認、CloudWatch Logs および `terraform state list` の取得・照合、リソースおよび state 用バケットの削除確認。
- 気づき・疑問：
  - 単発の短い挨拶（入力 2・出力 37 tokens）では推論コストが非常に小さいが、実運用では会話履歴が毎ターン入力トークンとして積み上がるため、入力長や履歴の上限管理がコスト制御に直結すると実感した。
  - IaC（Terraform）とマネージドサービスの組み合わせにより、認証・CDN・API・ログ監視まで含めた安全な構成を再現性高く構築・削除できるメリットを体感した。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。