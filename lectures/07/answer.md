# 第7回 解答

## 演習

\<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。\`aws sts get-caller-identity\` の \`Arn\` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（\`terraform show -no-color day7.tfplan | sed ...\`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EAR1G86HBL82E`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-11T14:48:33.648000+00:00 2026/12/11/[$LATEST]bfa5e163e3024361b8dfbbc325bc8626 Using model: us.amazon.nova-lite-v1:0
2026-12-11T14:48:34.732000+00:00 2026/12/11/[$LATEST]bfa5e163e3024361b8dfbbc325bc8626 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドコンピューティングは、インターネットを通じて計算リソースやデータストレージを提供するサービスです。これにより、ユーザーは必要な時に必要なリソースを即座に利用でき、ハードウェアの維持・管理の負担が減ります。柔軟性と拡張性が高く、コスト効率も向上します。企業や個人が効率的にITリソースを利用できるようになりました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 21, "outputTokens": 94, "totalTokens": 115, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-11T14:48:34.748000+00:00 2026/12/11/[$LATEST]bfa5e163e3024361b8dfbbc325bc8626 REPORT RequestId: 82df6859-497d-4537-b640-7cfc4bb28983    Duration: 3073.97 ms    Billed Duration: 3435 ms   Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 360.35 ms
```

- 気づき・疑問：Terraformを使うことで、複数のAWSサービスから構成されるアプリケーションを、事前に変更計画を確認したうえで構築できることが分かった。また、デプロイ後はアプリケーションの動作だけでなく、認証やアクセス権限についても確認する必要があることがわかった。

## 宿題

\<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
Terraformを用いてチャットアプリケーションをAWSにデプロイし、ログイン、回答生成、未認証アクセスの拒否、Lambdaのログ、リソース構成を確認した。
実測したトークン数をもとに推論の月額費用を試算した。
生成トークン数の上限を変更し、差分デプロイによる回答への影響と、設定を元に戻した後の動作を確認した。（実装）

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

#### 1. 動作

- 実行日時：2026年12月11日 23時48分（日本時間）
- 使用モデル：Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）
- 入力トークン数：21
- 出力トークン数：94
- 合計トークン数：115
- Lambda実行時間：3073.97 ms
- 課金対象時間：3435 ms
- 割当メモリ：128 MB
- 最大使用メモリ：90 MB

ブラウザからログインし、クラウドコンピューティングに関する質問を送信したところ、正常に回答が返った。
Lambdaのログから、指定したモデルが使用されていることと、トークン数、実行時間を確認した。

#### 2. 公開範囲

- 画面：CloudFrontのURLを知っている人はログイン画面にアクセスできる。
- API：Cognitoによる認証が必要であり、未認証の状態でAPIを直接呼び出したところ、HTTP/2 401が返ることを確認した。
- サインアップ：講義資料で指定された構成では、利用者自身による新規登録はできず、あらかじめ登録された利用者がログインできる。
- S3：パブリックアクセスをブロックする4項目が有効であることをplanで確認した。画面はCloudFrontを経由して配信される構成になっている。

#### 3. 構成

`terraform state list` の実行結果から以下の構成を確認した。

| 役割         | AWSサービス         | 主なリソース                                       |
| ---------- | --------------- | -------------------------------------------- |
| 画面配信       | CloudFront      | aws_cloudfront_distribution.website          |
| S3へのアクセス制御 | CloudFront OAC  | aws_cloudfront_origin_access_control.website |
| 画面ファイルの保存  | S3              | aws_s3_bucket.website                        |
| 利用者認証      | Cognito         | aws_cognito_user_pool.chatbot                |
| APIの受付     | API Gateway     | aws_api_gateway_rest_api.chatbot             |
| APIの認証     | API Gateway     | aws_api_gateway_authorizer.cognito           |
| アプリケーション処理 | Lambda          | aws_lambda_function.chat                     |
| AIによる回答生成  | Bedrock         | Amazon Nova Lite                             |
| ログの記録      | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda         |
| 権限管理       | IAM             | aws_iam_role.chat_lambda                     |

BedrockはLambdaから呼び出すマネージドサービスであり、今回のTerraformでモデルそのものを新規作成するわけではない。

#### 4. 月額試算

前提条件：

- 利用リージョン：us-east-1
- 使用モデル：Amazon Nova Lite
- 利用者数：100人
- 1人あたりの質問数：1日10回
- 月間利用日数：20日
- 月間質問数：100 × 10 × 20 = 20,000回
- 1回あたりの入力トークン数：21
- 1回あたりの出力トークン数：94
- 入力単価：100万トークンあたり0.06 USD
- 出力単価：100万トークンあたり0.24 USD

計算：

- 入力費用：20,000 × 21 × 0.06 ÷ 1,000,000 = 0.0252 USD
- 出力費用：20,000 × 94 × 0.24 ÷ 1,000,000 = 0.4512 USD
- 推論の月額費用：0.4764 USD（約0.48 USD）

参照：

- [https://aws.amazon.com/bedrock/pricing/](https://aws.amazon.com/bedrock/pricing/)
- [https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)

AWS公式ブログに掲載されている米国東部のオンデマンド料金を参考単価として試算（実際に適用される最新の料金は別途確認が必要である）
無料利用枠を差し引く前の推論費用であり、Lambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの料金は含まない。会話を続けると過去の会話も入力に含まれるため、実際の費用は利用状況によって増加する可能性がある。

- AIツールを使った箇所と、自分で確かめた範囲：ChatGPTを利用して演習手順の確認、コマンドの意味の理解、エラーの原因調査、実行結果の整理、月額費用の試算を行った。
コマンドの実行、planの確認、デプロイ、ブラウザでのログインと質問、未認証アクセスの確認、ログの取得は自分で実施した。招待メールが再送後も届かなかったため、AIの提案を参考にCognitoの管理機能で仮パスワードを設定した。（講義資料に記載されていない追加対応であり、その後ログインできることを確認した。）
- 気づき・疑問：
クラウドのマネージドサービスを組み合わせることで、個々のサーバーを管理することなく、認証機能を備えたAIアプリケーションを構築できることを実感した。
各サービスの役割やつながり、権限設定、公開範囲、利用量に応じた費用についても理解しておく必要があると感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `maxTokens` を512から50に変更した。出力トークン数の上限を変更することで、回答の長さや生成の終了条件にどのような影響があるかを確認するためである。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`
  `aws_lambda_function.chat` の `source_code_hash` が変更され、既存のLambdaのみが更新されることを確認した。リソースの追加・削除はなかった。
- 変更の前後の結果（同じ質問での違い）：
  質問：「クラウドコンピューティングとは何ですか？100文字程度で説明してください。」

  | 確認項目 | 変更前 | 変更後 | 復元後 |
  |---|---|---|---|
  | maxTokens | 512 | 50 | 512 |
  | inputTokens | 21 | 21 | 96 |
  | outputTokens | 94 | 50 | 87 |
  | stopReason | end_turn | max_tokens | end_turn |
  | 回答の状態 | 完結 | 途中終了 | 完結 |

  変更後は回答が途中で途切れた。ログからも出力トークン数が50となり、生成上限に達して停止したことを確認できた。

- 戻し方と、戻した結果：
  `git restore` で `index.py` を元の状態に戻し、`git diff` で差分がないことを確認した。
  再度 `terraform plan` を実行し、Lambdaの `source_code_hash` が初回デプロイ時の値に戻ることを確認した。
  `Plan: 0 to add, 1 to change, 0 to destroy.`
  `terraform apply day7.tfplan` を実行後、同じ質問を送信し、回答が最後まで生成されることと、ログの `stopReason` が `end_turn` に戻ったことを確認した。
  なお、復元後の確認では会話履歴が残っていたため、入力トークン数が増加しており、厳密には変更前と同一の入力条件ではない。

### 発展1 の記録

\<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

\<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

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

\<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
&#x20;    期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026年12月12日）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除：バケット simplechat-tfstate-XXXXXX-us-east-1 を削除しました。

AWSマネジメントコンソールで、S3、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logsの6サービスを確認し、今回作成したリソースが残っていないことを確認。
