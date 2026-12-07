# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：
ENECGAK7ZQF66
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T07:44:56.718000+00:00 2026/12/07/[$LATEST]4d35f564a6734f638bc19aa720442e65 Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:44:57.464000+00:00 2026/12/07/[$LATEST]4d35f564a6734f638bc19aa720442e65 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？何か質問や話したいことがあれば、ぜひ教えてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 29, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:44:57.479000+00:00 2026/12/07/[$LATEST]4d35f564a6734f638bc19aa720442e65 REPORT RequestId: 33651e7e-40ae-433a-9f7f-18fa5159a588	Duration: 2528.29 ms	Billed Duration: 2868 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 339.18 ms
```

- 気づき・疑問：AWS使いこなすのはなかなか時間がかかりそうだが、AIの助けで何とかなっている。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 で simplechat を自分の AWS アカウントにデプロイし、画面からログインして会話した。Lambda のログ、`terraform state list`、Terraform のファイルを見て、動作・公開範囲・構成を確かめ、Bedrock の単価から推論の月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。）：

#### 動作

`aws logs tail /aws/lambda/simplechat-chat` で見た 3 回の質問（2026-12-07、時刻は UTC）：

| 時刻 | モデル | 入力 tokens | 出力 tokens | 実行時間（Duration） |
|---|---|---|---|---|
| 07:44:56 | us.amazon.nova-lite-v1:0 | 7 | 29 | 2528 ms（コールドスタート、Init 339 ms） |
| 07:46:09 | us.amazon.nova-lite-v1:0 | 45 | 305 | 1866 ms |
| 07:46:15 | us.amazon.nova-lite-v1:0 | 4 | 51 | 546 ms |

- 平均は入力 約 19 tokens、出力 約 128 tokens。メモリは 128 MB のうち最大 91 MB を使った
- 1 回目だけ Init Duration があり、コールドスタートの分だけ遅い。実行時間の大半は Bedrock の応答待ちで、出力が長いほど時間がかかる

#### 公開範囲

| 対象 | 誰が使えるか | 根拠 |
|---|---|---|
| 画面の URL（CloudFront） | URL を知っていれば誰でも画面（HTML・JS）を開ける。ただしログインしないとチャットはできない | CloudFront 経由で配信。S3 バケット自体は一般公開をブロックし、CloudFront（OAC）からだけ読める |
| API（API Gateway `/chat`） | Cognito でログインした利用者だけ。トークンなしで呼ぶと 401 で、Lambda は呼ばれない | `authorization = "COGNITO_USER_POOLS"`。STEP 5 の `curl` が `HTTP/2 401` |
| サインアップ | 誰もできない。`allowed_emails` に書いたアドレスだけ、管理者（Terraform）がユーザーを作る | `allow_admin_create_user_only = true`。画面に Create Account のタブがない |

ログインしないと、チャットの送信（API の呼び出し）と、Bedrock での回答の生成ができない。

#### 構成

`terraform state list` の 36 個のリソースを、役割ごとに分けた：

| 役割 | サービス | リソース |
|---|---|---|
| 画面の配信（CDN） | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`（JS・CSS の 2 個） |
| 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用の `aws_api_gateway_method/integration/integration_response/method_response.options[...]`、`aws_api_gateway_gateway_response.cors[...]` |
| アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`（API Gateway からの呼び出しを許可） |
| 回答の生成 | Bedrock | Terraform で作るリソースはない。`aws_iam_role.chat_lambda` と `aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel` 等と `sts:AssumeRole`）で、Lambda に呼び出す権限を与えている |
| ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`（ログを書く権限） |

このほかに、state 用の S3 バケットを `setup-state-bucket.sh` で作った（Terraform の管理外）。

#### 月額試算

前提：

- 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月
- 1 回あたりのトークン数：STEP 5 のログの平均で、入力 19 tokens、出力 128 tokens
- 単価：Amazon Nova Lite（us-east-1、オンデマンド）で、入力 $0.00006／1K tokens、出力 $0.00024／1K tokens（AWS Price List API で 2026-12-07 に確認）

推論の月額：

```text
20,000 回 × (19 × 0.00006 / 1000 + 128 × 0.00024 / 1000)
= 20,000 × (0.00000114 + 0.00003072)
= 20,000 × 0.00003186
≈ $0.64／月
```

- 会話を続けると、それまでの会話も入力に含まれるので、入力 tokens は回を重ねるほど増える。長めの会話を想定して 1 回あたり入力 1,000 tokens・出力 300 tokens とすると、20,000 × (0.00006 + 0.000072) ≈ **$2.64／月**
- どちらにしても、推論の料金は月に数ドル以下に収まる

推論以外（無料利用枠を引く前、同じ 20,000 回で概算）：

| サービス | 計算 | 月額 |
|---|---|---|
| Lambda のリクエスト | 20,000 × $0.20／100 万 | 約 $0.004 |
| Lambda の実行時間 | 0.125 GB × 平均 1.76 秒 × 20,000 回 = 4,400 GB 秒 × $0.0000166667 | 約 $0.07 |
| API Gateway（REST） | 20,000 × $3.50／100 万 | 約 $0.07 |
| CloudFront・S3・CloudWatch Logs | 画面のファイルが小さく、ログも 1 回数行なので少額 | 未試算（数セント程度と見込む） |

- 合計はおよそ $0.8〜$2.8／月。推論が大部分を占める
- 無料利用枠：Lambda は毎月 100 万リクエストと 40 万 GB 秒まで無料なので、この利用量なら Lambda はかからない。API Gateway などの無料利用枠は、アカウントの作成時期や契約で条件が違うので、配布されたアカウントでの条件は別に確かめる必要がある

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）を使った箇所：ターミナルで出力が出ないなどのトラブルの調査、`terraform.tfvars` の記入、plan と apply の結果の確認、401 の確認とログの取得、この基礎の記録の下書きの手助け
  - 自分で確かめた範囲：実際の質問、ログの確認、月額試算の確認など
- 気づき・疑問：費用は思ったより安い。画面は誰でも開けるが、使えるのはログインした人のみ。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
