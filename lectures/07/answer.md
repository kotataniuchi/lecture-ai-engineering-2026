# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：

Plan: 36 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + api_gateway_url            = (known after apply)
  + aws_account_id             = "<ACCOUNT_ID>"
  + aws_region                 = "us-east-1"
  + chat_api_endpoint          = (known after apply)
  + chat_lambda_function_name  = "simplechat-chat"
  + cloudfront_distribution_id = (known after apply)
  + cloudfront_url             = (known after apply)
  + model_id                   = "us.amazon.nova-lite-v1:0"
  + user_pool_client_id        = (known after apply)
  + user_pool_id               = (known after apply)
  + website_bucket_name        = (known after apply)

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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

- STEP 4 の apply の最後の行：

Releasing state lock. This may take a few moments...
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：

cloudfront_distribution_id = "E2T6D8C2YS7E3Z"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：

HTTP/2 401

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

2026-12-06T03:11:08.306000+00:00 2026/12/06/[$LATEST]797d372a58fa4357ad12a9ae3afdc763 Using model: us.amazon.nova-lite-v1:0
2026-12-06T03:11:11.103000+00:00 2026/12/06/[$LATEST]797d372a58fa4357ad12a9ae3afdc763 Bedrock response: {"output": {"message": {"content": [{"text": "「あかさたな」は、日本語の五十音図における最初の10文字を表しています。これらの文字は、ひらがなとカタカナの両方で存在します。\n\nひらがな：\n- あ (a)\n- か (ka)\n- さ (sa)\n- た (ta)\n- な (na)\n\nカタカナ：\n- ア (a)\n- カ (ka)\n- サ (sa)\n- タ (ta)\n- ナ (na)\n\nこの順番は日本語の学習者にとって基本的な学習の入り口となります。ひらがなとカタカナは日本語の表記に使われ、それぞれ異なる用途があります。ひらがなは主に日本語の単語や文章を書くのに用いられ、カタカナは外来語や固有名詞を表すのに用いられます。\n\n例えば：\n- あ (ひらがな)：食べる（たべる、食べる、食べる）\n- ア (カタカナ)：アニメ（アニメ）\n\nこのように、日本語の学習を始める上で「あかさたな」はとても重要な役割を果たします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 258, "totalTokens": 263, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T03:11:11.107000+00:00 2026/12/06/[$LATEST]797d372a58fa4357ad12a9ae3afdc763 REPORT RequestId: 6c86ea51-956b-4141-847a-2ef04fc4e984       Duration: 4512.57 ms    Billed Duration: 4866 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 352.56 ms

- 気づき・疑問：
コマンドだけでAWS上にシステムを構築できてしまうことに驚いた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：

基礎 まで

- やったこと：

デプロイして、動作・公開範囲・構成・月額試算をした。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

・動作
時刻：2026-12-06T03:37:13.275000+00:00　※GNT基準
使ったモデル：us.amazon.nova-lite-v1:0
トークン数："usage": {"inputTokens": 506, "outputTokens": 512, "totalTokens": 1018, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}
実行時間：Duration: 2761.19 ms

・公開範囲
画面のURLは誰でもアクセス可能。
サインアップ等は、simplechat/terraform/terraform.tfvarsに登録した、allowed_account_ids、allowed_emailsしかアクセスできない。CLI上でも、サインアップしないとchaAPIのエンドポイントにアクセスできない。

・構成

ー画面の配信
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website

ー画面ファイル保存
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html

ー利用者の認証
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot

ートークンを検証
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod

ーアプリの処理
aws_lambda_function.chat
aws_lambda_permission.api_gateway

ー回答の生成
aws_iam_role_policy.chat_lambda_bedrock ※認証の箇所のみ？

ーログ
aws_cloudwatch_log_group.chat_lambda

・月額試算
1回あたりのトークン数　Input：506 Output：512　とすると

月額推論コスト
= 質問数 ×（入力トークン数 × 入力単価 + 出力トークン数 × 出力単価）
= 20,000 ×（506 × $0.06 / 1M + 512 × $0.24 / 1M）
= 約 $0.06 + $2.46?

したがって、月額推論コストの概算は 約 $3.06/月（約 480円）となる。

- AI ツールを使った箇所と、自分で確かめた範囲：

・月額試算の箇所でgithub copilotを使用。計算式を自分で確かめた。

- 気づき・疑問：

・terraform state list　で出たリソースがどの役割を持っているか、名称からはわかりにくかった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-***********-us-east-1 を削除しました。
