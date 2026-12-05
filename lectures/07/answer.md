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

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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
