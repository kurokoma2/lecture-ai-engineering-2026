# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。終わらなかった STEP は、空欄のままでかまいません。 -->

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
      + source_code_hash               = "ViUGuAuVGZr3M5rOjdYeXB0JTR2TFVdsZfFalmfvEOc="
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
              + "MODEL_ID" = "us.amazon.nova-lite-v1:0"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E354GZS614TXL1"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T21:48:02.736000+00:00 2026/12/05/[$LATEST]ce74b1ed749b47f9a2fc64891662da62 Using model: us.amazon.nova-lite-v1:0
2026-12-05T21:48:05.681000+00:00 2026/12/05/[$LATEST]ce74b1ed749b47f9a2fc64891662da62 Bedrock response: {"output": {"message": {"content": [{"text": "「lambda」という言葉は、複数の分野で異なる意味を持っています。以下にいくつかの主要な意味を示します：\n\n1. **数学と計算機科学**：\n   - **ラムダ計算**：ラムダ計算は、関数定義と関数適用に基づく演繹システムです。ラムダ記法（λ記法）で表現されます。ラムダ計算は、計算可能性理論や関数型プログラミング言語の基礎となっています。\n   - **ラムダ式**：ラムダ記法で表現された匿名関数。例えば、Pythonでは次のように表現されます：\n     ```python\n     lambda x, y: x + y\n     ```\n     この式は、引数 `x` と `y` を受け取り、それらを加算した結果を返す匿名関数です。\n\n2. **物理学**：\n   - **ラムダ**（λ）：ギリシャ文字のラムダは、物理学や工学で様々な物理量を表すのに使われます。例えば、波長、減衰定数、その他の物理定数を示すのに使われます。\n\n3. **化学**：\n   - **λ点**：ヘリウムの同位体であるヘリウム-4の超流動転移を表す温度。この温度以下で、ヘリウムは超流動性を示します。\n\n4. **遺伝学**：\n   - **ラムダファジ**：バクテリオファージの一つで、微生物学や分子生物学の研究に使用されます。\n\nこれらの分野で「lambda」という言葉は、特定の概念や式を示すために使用されています。具体的な意味を理解するには、その用語が使用されている文脈に注意を払う必要があります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 413, "totalTokens": 418, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T21:48:05.696000+00:00 2026/12/05/[$LATEST]ce74b1ed749b47f9a2fc64891662da62 REPORT RequestId: 2258a60c-5b45-447a-9e49-5dbfa8eec29c    Duration: 4723.24 ms    Billed Duration: 5093 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 369.68 ms
2026-12-05T21:48:24.364000+00:00 2026/12/05/[$LATEST]ce74b1ed749b47f9a2fc64891662da62 Using model: us.amazon.nova-lite-v1:0
2026-12-05T21:48:27.577000+00:00 2026/12/05/[$LATEST]ce74b1ed749b47f9a2fc64891662da62 Bedrock response: {"output": {"message": {"content": [{"text": "Amazon Lambda は、Amazon Web Services (AWS) が提供するサーバーレスコンピューティングサービスです。ユーザーはコードを実行するだけで、バックエンドサーバーの管理や運用は AWS が行います。以下に Amazon Lambda の主要な機能と特徴を説明します：\n\n### 主要な機能と特徴\n\n1. **サーバーレスコンピューティング**：\n   - サーバーの管理や運用に関連するコストや手間を排除します。ユーザーはコードのみをアップロードし、そのコードがトリガーに応じて実行される仕組みです。\n\n2. **トリガー**：\n   - Amazon Lambda 関数は、様々なイベントによってトリガーされることができます。例えば、S3 バケットへのファイルのアップロード、DynamoDB テーブルの更新、HTTP リクエスト、スケジュールされたイベントなどです。\n\n3. **拡張性**：\n   - Lambda 関数は、自動的にスケーリングされます。必要に応じてインスタンスを増減し、アプリケーションの要求に応じて処理能力を調整します。\n\n4. **マルチプログラミング言語サポート**：\n   - AWS Lambda では、Node.js、Python、Java、C#、Ruby、Go、PowerShell、カスタムランタイム（例えば、Node.js や Python で作成されたランタイム）など、多数のプログラミング言語がサポートされています。\n\n5. **サービス統合**：\n   - 他の AWS サービスとシームレスに統合されます。例えば、Amazon API Gateway、Amazon S3、Amazon DynamoDB、Amazon Kinesis、AWS Step Functions などとの連携が可能です。\n\n6. **セキュリティ**：\n   - IAM ロールを使用して、Lambda 関数の権限を管理します。また、VPC 内で Lambda 関数を実行し、ネットワークの制御を行うこともできます。\n\n7. **デバッグと監視**：\n   - AWS X-Ray や CloudWatch などのサービスを使用して、Lambda 関数のパフォーマンスを監視し、デバッグを行います。\n\n### 使用例\n\n- **API ゲートウェイからの HTTP リクエストに応答する関数**：\n  API を簡単に作成し、HTTP リクエストを処理するために API Gateway と連携させることができます。\n\n- **S3"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 426, "outputTokens": 512, "totalTokens": 938, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T21:48:27.595000+00:00 2026/12/05/[$LATEST]ce74b1ed749b47f9a2fc64891662da62 REPORT RequestId: e3c017e5-bf98-4dfe-a1f4-70f1bc3f1dc4    Duration: 3231.79 ms    Billed Duration: 3232 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：特になし

## 宿題

<!-- 基礎・実装・発展1・発展2のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作
　時刻：2026-12-05 21:48:24(UTC)
　モデル名：us.amazon.nova-lite-v1:0
　入力トークン数：5
　出力トークン数：413
  実行時間：4723.24 ms（4.72秒）
公開範囲
  ログイン前の表示画面：Email、Password入力画面
  質問用API：ログイン後質問すると回答が返ってくる・ログインせずにcurlで直接呼び出すと401エラーとなる。
  サインアップ：管理者が登録する設定
構成
| 役割 |	コンポーネント |	主な役割 |
| Terraformのデータソース・設定生成	| data.archive_file.chat_lambda	| LambdaのソースをZIPにまとめる |
|| data.aws_caller_identity.current、data.aws_region.current | AWSアカウントID・リージョンを取得する |
|| data.aws_cloudfront_cache_policy.caching_optimized、data.aws_cloudfront_response_headers_policy.security_headers	| 既存のCloudFrontキャッシュポリシー・レスポンスヘッダーポリシーを参照する |
|| data.aws_iam_policy_document.chat_lambda_bedrock、data.aws_iam_policy_document.lambda_assume_role、data.aws_iam_policy_document.website_bucket	| IAMロールやS3バケットポリシーのJSONを生成する |
| 認証・ユーザー管理（Cognito） |	aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot	| ユーザープールとアプリクライアントを設定する |
|| aws_cognito_user.allowed[0]	| 許可ユーザーを登録する |
| API（API Gateway）|	aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat	| REST APIと/chatリソースを作成する |
|| aws_api_gateway_authorizer.cognito	| Cognitoを使ったAPI認証を設定する |
|| aws_api_gateway_method.chat_post、aws_api_gateway_integration.chat_post	| /chatのPOSTリクエストをLambdaに接続する |
|| aws_api_gateway_method.options["chat"]、aws_api_gateway_method.options["root"]、aws_api_gateway_integration.options["chat"]、aws_api_gateway_integration.options["root"]	| CORSプリフライト用のOPTIONSメソッドを設定する |
|| aws_api_gateway_method_response.options["chat"]、aws_api_gateway_method_response.options["root"]、aws_api_gateway_integration_response.options["chat"]、aws_api_gateway_integration_response.options["root"]	| OPTIONS応答とCORSヘッダーを設定する |
|| aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]、aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]	| APIエラー応答にもCORSヘッダーを付ける |
|| aws_api_gateway_deployment.chatbot、aws_api_gateway_stage.prod	| APIをデプロイし、本番ステージを公開する |
| Lambda処理	| aws_lambda_function.chat	| チャット処理を実行する関数 |
|| aws_lambda_permission.api_gateway	| API GatewayからLambdaを呼び出す権限を付与する |
| 権限管理（IAM）| 	aws_iam_role.chat_lambda	| Lambdaの実行ロール |
|| aws_iam_role_policy.chat_lambda_bedrock	| LambdaにBedrock利用権限を付与する |
|| aws_iam_role_policy_attachment.chat_lambda_basic	| Lambdaの基本実行権限（ログ出力など）を付与する |
| 静的サイト配信（S3）|	aws_s3_bucket.website	| フロントエンドのファイルを保存するバケット |
|| aws_s3_bucket_public_access_block.website、aws_s3_bucket_policy.website	| 公開アクセスを制御し、必要なアクセスだけ許可する |
|| aws_s3_bucket_cors_configuration.website	| S3のCORSを設定する |
|| aws_s3_object.index_html、aws_s3_object.config_js、aws_s3_object.frontend["assets/index-CcxwEGk7.css"]、aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]	| HTML、設定ファイル、CSS、JavaScriptを配置する |
| CDN（CloudFront）	| aws_cloudfront_distribution.website	| 静的サイトをCDN経由で配信する|
|| aws_cloudfront_origin_access_control.website	| CloudFrontからS3へのアクセスを制御する |
| ログ・監視	| aws_cloudwatch_log_group.chat_lambda	| LambdaのログをCloudWatch Logsに保存する |

月額試算
  月の質問数：1人 x 10回 x 20日 = 200回 とする。
  一問の使用量：入力 5、出力 413 とする。
  モデルと単価：us.amazon.nova-lite-v1:0
    入力：$0.06 / 100万トークン
    出力：$0.24 / 100万トークン
  月額試算：入力 5x200=1000トークン, 出力 413x200=82600トークン
    入力費用 1000x0.06/1000000=0.00006ドル
    出力費用 82600x0.24/1000000=0.019824ドル
    月額費用 0.00006+0.019824=0.019884ドル／月（約2.98円／月）

- AI ツールを使った箇所と、自分で確かめた範囲： AWSの構成を役割別に分類するのと、モデルのBedrockの単価の調査にCopilotを使用した。
- 気づき・疑問：特になし。

### 実装 の記録

<!-- 実装に取り組んだ場合だけ書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方（実際に戻した場合はその結果）：

### 発展1 の記録

<!-- 発展1 に取り組んだ場合だけ書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：

### 発展2 の記録

<!-- 発展2 に取り組んだ場合だけ書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます）。 -->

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-AWS_Account-us-east-1 を削除しました。
