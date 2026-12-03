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
- STEP 4 の `cloudfront_distribution_id`：`E3AC33CW3K2QVS`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T14:48:24.849000+00:00 2026/12/01/[$LATEST]a348205ea77a42389e116d31cb8cef14 Using model: us.amazon.nova-lite-v1:0
2026-12-01T14:48:25.694000+00:00 2026/12/01/[$LATEST]a348205ea77a42389e116d31cb8cef14 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドは、インターネットを通じてリモートサーバー上でデータやアプリケーションを管理・利用するサービスの総称です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 15, "outputTokens": 30, "totalTokens": 45, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T14:48:25.697000+00:00 2026/12/01/[$LATEST]a348205ea77a42389e116d31cb8cef14 REPORT RequestId: a2565292-19ef-4770-84cd-d88b93488bf1    Duration: 2747.37 ms  Billed Duration: 3119 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 370.66 ms
```

- 気づき・疑問：
  - 画面では回答の文章しか見えないが、ログを見ると、どのモデルが使われ（Nova Lite）、1 回の質問で入力 15・出力 30 トークン、処理に約 2.7 秒かかったという裏側が分かった。トークン数が分かれば、質問数を仮定して月額の費用を計算できそうだと思った。
  - ログインせずに API を呼ぶと 401 になり、ログには何も残らなかった。入口の API Gateway が断ったので Lambda は呼ばれておらず、Bedrock の料金もかからない。ログに出ないことも、「どこで止まったか」を見分ける手がかりになる。
  - 疑問：処理時間 約 2.7 秒のうち、`Using model:` から `Bedrock response:` まで（Bedrock の呼び出し）は約 0.85 秒だった。残りの約 1.9 秒は何に使われているのか（初回の呼び出しで Bedrock に接続する準備をしているためか。2 回目以降の質問と比べれば確かめられる）。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（基礎・実装・発展1・発展2）
- やったこと：演習で公開したアプリをそのまま使い、ログ・`terraform state list`・ログインなしの API 呼び出しの結果から、動作・公開範囲・構成をまとめ、ログのトークン数と Bedrock の単価から推論の月額を試算した。実装では、画面の見出しの文言を 1 か所だけ変えてビルド・plan・apply し、画面とログで変更の前後を比べてから、元に戻して plan・apply をやり直した。発展1では、LLM の接続先を Bedrock から Gemini API に変え、わざと存在しないモデル名にして失敗を観察してから直し、最後に Bedrock に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-01 14:48:24 UTC（日本時間 23:48）に画面から「クラウドとは何ですか？一文で答えてください。」と質問し、回答が返った。ログでは、使ったモデル `us.amazon.nova-lite-v1:0`、`stopReason: end_turn`、入力 15・出力 30 トークン、実行時間 2,747 ms（課金 3,119 ms）、メモリ 128 MB 中 90 MB 使用、初回の起動 `Init Duration` 371 ms。共有の Bedrock への切り替え（`Switching` の行）は出ておらず、自分のアカウントの Bedrock で動いた。
  - **公開範囲**：
    | 使う人・使い方 | できること |
    |---|---|
    | 画面の URL を知っている人（誰でも） | ログイン画面を開くことはできる。Create Account のタブがなく、新しい登録はできない |
    | `allowed_emails` に書いたアドレスの人（自分だけ） | 招待メールの仮パスワードでログインし、新しいパスワードを決めて質問できる |
    | ログインせずに API を直接呼ぶ | `HTTP/2 401`（`Unauthorized`）。API Gateway が Cognito のトークンを確かめて断るので、Lambda も Bedrock も呼ばれない（ログにも出ない） |
    - 画面のファイルは誰でも取得できるので、秘密の値は置かない。Bedrock を呼ぶ権限は Lambda の実行ロールだけが持っている。
  - **構成**：`terraform state list` は 44 行。うち `data.` で始まる 8 行は、作ったものではなく参照した情報（アカウント ID、リージョン、Lambda の zip、IAM ポリシーの文書など）で、残りの 36 個が apply で作ったリソース（`36 added` と一致）。
    | 役割 | AWS のサービス | 作られたリソース | 数 |
    |---|---|---|---|
    | 画面の配信（CDN） | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` | 2 |
    | 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend`（js・css の 2 つ） | 8 |
    | 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` | 3 |
    | API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`resource.chat`、`method`（3）、`integration`（3）、`method_response`（2）、`integration_response`（2）、`gateway_response`（2）、`authorizer.cognito`、`deployment.chatbot`、`stage.prod` | 17 |
    | アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` | 4 |
    | 回答の生成 | Bedrock | `aws_iam_role_policy.chat_lambda_bedrock`（Lambda が Bedrock を呼ぶ許可だけ） | 1 |
    | ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` | 1 |
    - Bedrock だけは、モデルそのものを作っていない。モデルは AWS がマネージドサービスとして動かしていて、作ったのは「呼んでよい」という権限だけだった。
  - **月額試算**（推論の料金のみ、無料利用枠を引く前）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回。1 回あたり入力 15・出力 30 トークン（STEP 5 のログの `usage`）。モデルは `us.amazon.nova-lite-v1:0`、単価は 100 万トークンあたり入力 $0.06・出力 $0.24（米国リージョン・Standard のオンデマンド料金。講義資料 p.91 の値）。
    - 計算：20,000 ×（15 × 0.06 ＋ 30 × 0.24）÷ 1,000,000 ＝ 入力 $0.018 ＋ 出力 $0.144 ＝ **約 $0.16／月**（1 ドル 150 円で約 24 円）。料金の約 9 割は出力の分。
    - 参考：会話を続けて履歴が入力に入り、1 回あたり入力 2,000・出力 500 トークンになると、同じ回数で 20,000 ×（2,000 × 0.06 ＋ 500 × 0.24）÷ 1,000,000 ＝ **$4.80／月**（約 30 倍）。
    - このほかに Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用料がかかる（ここでは計算していない）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - Claude（claude.ai）に、手順の案内、plan・ログの読み方の説明、`terraform state list` の役割ごとの振り分け、月額の計算の確認、answer.md の下書きを手伝ってもらった。
  - コマンドの実行、AWS のアカウント ID とロールの確認、画面でのログインと質問、ログインなしの 401 の確認は、自分で行った。plan の件数・ログの数字・state の行数は、自分の画面の出力をそのまま使っている。各段階で結果を先に予想してから実行し、予想と比べた（例：ログインなしの API は「サーバーのエラー」と予想したが、実際は 401 だった。state の行数は 36 より多いと予想し、44 だった）。
- 気づき・疑問：
  - AI の料金は思ったより安かった。月 2 万回の質問でも、短い質問なら推論は数十円で済む。
  - ただし、会話を続けると、それまでのやりとりも毎回入力に入るので、同じ回数でも何十倍にもなる。料金は回数だけでなく、入力の長さ（履歴）で決まるので、そこに気をつけたい。
  - 疑問：画面やログのような利用料が小さい部分より、講義の事例のように、使われすぎたときの転送量や呼び出し回数の方が、料金としては大きくなりうるのではないか。予算の通知だけでなく、利用の上限をどこで決めるかも考えたい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/frontend/src/App.jsx` の 112 行目、画面の見出し `<h1>Bedrock LLM チャットボット</h1>` を `<h1>AIE2026 第7回 チャットボット</h1>` に変えた（1 か所だけ）。画面を変えると、plan に「削除」が出ることがあると手順書にあったので、何が消えるのかを plan で読んで判断する練習として選んだ。変更後に `npm run build` を実行した。
  - ビルドの結果、JS のファイル名が `index-Y9S7VBKr.js` → `index-DykQdXZJ.js` に変わり、CSS は `index-CcxwEGk7.css` のままだった。ファイル名の後ろの文字は中身から作る指紋（ハッシュ）なので、見出しの文字が入っている JS だけが変わった。
- plan の差分（最後の行と、変わるリソース）：`Plan: 1 to add, 1 to change, 1 to destroy.`

```text
  # aws_s3_object.frontend["assets/index-DykQdXZJ.js"] will be created
  # aws_s3_object.frontend["assets/index-Y9S7VBKr.js"] will be destroyed
  # (because key ["assets/index-Y9S7VBKr.js"] is not in for_each map)
  # aws_s3_object.index_html will be updated in-place
```

  - 消えるのは古い画面の JS ファイル 1 つだけで、`aws_s3_bucket` や `aws_cloudfront_distribution` の削除・置き換えは出ていないので、意図した変更と判断して適用した。`index.html` は、読み込む JS のファイル名が変わるので更新される。
  - apply の結果：`Apply complete! Resources: 1 added, 1 changed, 1 destroyed.`（CloudFront を作り直さないので、すぐ終わった）
- 変更の前後の結果（同じ質問での違い）：
  - 画面：再読み込みすると、すぐ新しい見出しになった。
  - 同じ質問「クラウドとは何ですか？一文で答えてください。」の比較（ログより）：

    | | 変更前（12/1） | 変更後（12/2） |
    |---|---|---|
    | モデル | `us.amazon.nova-lite-v1:0` | `us.amazon.nova-lite-v1:0` |
    | 入力／出力トークン | 15／30 | 15／26 |
    | 実行時間（Duration） | 2,747 ms | 2,619 ms |
    | 起動時間（Init Duration） | 371 ms | 344 ms |
    | 回答 | クラウドは、インターネットを通じてリモートサーバー上でデータやアプリケーションを管理・利用するサービスの総称です。 | クラウドは、インターネットを通じて遠隔地のサーバーを利用してデータやアプリケーションを提供するサービスです。 |

  - 変えたのは画面だけなので、Lambda と Bedrock の動き（モデル・入力）は変わっていない。回答の言い回しと出力のトークン数が違うのは、`index.py` で `temperature: 0.7` になっていて、同じ質問でも毎回少し違う答えになるため。変更後も `Init Duration` が出ているのは、一晩たって Lambda が起動し直したため。
- 戻し方と、戻した結果：
  - `git diff --stat` で変更が `App.jsx` の 1 行だけであることを確かめ、`git restore simplechat/frontend/src/App.jsx` で戻した。`npm run build` をやり直すと、JS のファイル名は元の `index-Y9S7VBKr.js` に戻った（中身が同じなら、指紋も同じになる）。
  - `terraform plan -out=day7.tfplan` は、さっきと逆向きの `Plan: 1 to add, 1 to change, 1 to destroy.`（`index-Y9S7VBKr.js` を作り、`index-DykQdXZJ.js` を消し、`index.html` を更新）。適用して `Apply complete! Resources: 1 added, 1 changed, 1 destroyed.`。画面の見出しが「Bedrock LLM チャットボット」に戻ったことを確かめた。
- 実装の気づき：
  - 画面の変更は、再読み込みするとすぐ届いた。当然すぐ変わるものだと思っていたが、それはそうなるように設定してあるからだった。JS・CSS は中身が変わるとファイル名も変わり（Vite のハッシュ）、入口の `index.html` には Terraform（`frontend_upload.tf`）で `cache_control = "no-cache"`（一時保存しない）が付いている。この設定がなければ、CloudFront が古い `index.html` を配り続け、デプロイは成功したのに画面が変わらない、ということも起こりうる。「デプロイしたらすぐ届く」は自然にそうなるものではなく、届くように設計した結果だと分かった。
  - 画面だけを変えても、裏側（Lambda・Bedrock）には影響しないことを、ログのモデル名・入力トークン数で確かめられた。役割ごとに分かれているので、変更の影響する範囲も分かれている（講義の「層を分ける理由」）。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（`generativelanguage.googleapis.com` の `generateContent`）、モデル `gemini-3.5-flash-lite`（`terraform.tfvars` の `model_id` で指定し、Lambda の環境変数 `MODEL_ID` で渡した）。
- API の仕様（認証・リクエストとレスポンスの形）：
  - 先に Codespaces から `curl` で最小の 1 リクエストを送り、返る形を確かめた（入力 13・出力 26 トークン、`finishReason: STOP`）。
  - Bedrock（Nova）と比べると、「質問して答えをもらう」のは同じでも、送る形・返る形の入れ物の名前と順番がまったく違った。

    | 項目 | Bedrock（Nova、元のコード） | Gemini API |
    |---|---|---|
    | 呼び出し先 | `bedrock_client.invoke_model(modelId=...)` | `POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent`（Python 標準の `urllib.request`） |
    | 認証 | Lambda の実行ロール（IAM） | ヘッダー `x-goog-api-key` |
    | 会話の履歴 | `messages`、役割は `user`・`assistant`、本文は `content: [{text}]` | `contents`、役割は `user`・`model`、本文は `parts: [{text}]` |
    | 生成の設定 | `inferenceConfig`（`maxTokens` など） | `generationConfig`（`maxOutputTokens` など） |
    | 回答の取り出し | `response_body['output']['message']['content'][0]['text']` | `response_body['candidates'][0]['content']['parts'][0]['text']` |
    | トークン数 | `usage`（`inputTokens`・`outputTokens`） | `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`） |

  - `index.py` は、画面とやりとりする履歴の役割は `assistant` のままにして、Gemini に送るときだけ `model` に変えた。回答を取り出す行（上の表の Gemini の列）は自分で書いた。それ以外の書き換え（`invoke_gemini`・`get_gemini_api_key` の関数、HTTP のエラーをログに残す処理）と `lambda.tf` は、Claude が作った版を使った。デプロイした `index.py` は、Claude の版と数行違っていた（自分で書いた行の付近と思われるが、原因は確かめられていない。文法チェックと動作は確認済み）。
- API キーの渡し方：
  - `aws secretsmanager create-secret --name simplechat/gemini-api-key --secret-string "$GEMINI_API_KEY"` で、Terraform を通さずに Secrets Manager に保存した（Codespaces secret のキーを使い、画面には出さない）。
  - `lambda.tf` に、`data "aws_secretsmanager_secret" "gemini"`（名前からシークレットを探す。値は読まない）、このシークレットだけを対象にした `secretsmanager:GetSecretValue` の権限（別リソース `aws_iam_role_policy.chat_lambda_gemini_secret`）、Lambda の環境変数 `GEMINI_SECRET_ARN` を加えた。`index.py` は、最初の 1 回だけ Secrets Manager からキーを読んで、グローバル変数に覚えておく。
  - plan は `Plan: 1 to add, 1 to change, 0 to destroy.`（権限の追加と、`aws_lambda_function.chat` の `source_code_hash`・環境変数の更新）。plan に出るのはシークレットの ARN だけで、キーの値は plan にも state にも出ない。適用して `Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`
- 観測した失敗と、その原因・修正の根拠：
  - 1 回で動いたので、わざと `model_id` を存在しない `gemini-9.9-flash` にして観察した。
  - plan（`0 to add, 1 to change, 0 to destroy`）も apply も成功した。Terraform はモデル名をただの文字として扱い、存在するかは確かめない。
  - 画面から質問すると `エラーが発生しました: Request failed with status code 500`。画面には理由が出ない作り。
  - Lambda のログ：`Gemini HTTP error: 404` と、Gemini のエラー本文 `"message": "models/gemini-9.9-flash is not found for API version v1beta, or is not supported for generateContent. ..."`、`"status": "NOT_FOUND"`。
  - 原因：モデル名は URL（`.../models/<モデル>:generateContent`）の一部なので、存在しない名前は存在しない URL になり、404 になる（手順書の表の「接続：URL・パス」）。
  - 修正の根拠：エラー本文が「モデルが見つからない」と言っていることと、最初の `curl` で `gemini-3.5-flash-lite` が動いたこと。`model_id` を戻して plan・apply し、同じ質問で回答が返ることを確かめた。
- 動作の結果（Lambda のログなど）：

```text
Using model: gemini-3.5-flash-lite
Gemini response: {"candidates": [{"content": {"parts": [{"text": "クラウドとは、インターネットを介して、自分の手元にあるパソコンやスマホではなく、遠隔地にあるサーバーのデータやソフトウェアを利用する仕組みのことです。", "thoughtSignature": "（省略）"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 13, "candidatesTokenCount": 32, "totalTokenCount": 45, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 13}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "tKYPa5i9Eciv5NoPy5KrmQk"}
REPORT RequestId: 6e315283-1978-4b7f-9be7-29df6c68bf5c    Duration: 3340.86 ms  Billed Duration: 3680 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 338.47 ms
```

  - 会話を続けて「今の答えを、小学生にも分かるように言い換えてください。」と送ると、前の答えを受けて言い換えた（`assistant` → `model` の変換で、履歴が Gemini に伝わった）。入力トークンは 1 回目 13 → 2 回目 60（1 回目の質問 13 ＋ 1 回目の回答 32 ＋ 2 回目の質問 約 15）。
  - 同じ質問の入力トークンは、Nova Lite 15、Gemini 13 と違った（モデルごとに、文章をトークンに区切るやり方が違う）。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` と、`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に書き直して、plan は `Plan: 0 to add, 1 to change, 1 to destroy.`（`aws_iam_role_policy.chat_lambda_gemini_secret` の削除と、`aws_lambda_function.chat` の更新）。適用して `Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`、ログは `Using model: us.amazon.nova-lite-v1:0`。Secrets Manager のシークレットは残してあり、片付けのときに削除する。
- 発展1の気づき：
  - Bedrock と Gemini では、同じ「質問して答えをもらう」でも、送る形・返る形（入れ物の名前と順番）がまったく違った。接続先を変えるには、この「約束」を一つずつ合わせる必要があり、先に `curl` で 1 回だけ試して形を確かめるのが役に立った。
  - 存在しないモデル名でも plan と apply は成功し、使ってみて初めて失敗が分かった。画面には 500 としか出ず、本当の理由（404・モデルが見つからない）はログにしかなかった。plan と apply が通っても「動く」ことの保証にはならず、反映後に実際に使ってログを見る確認が要る。
  - 会話を続けると、前の質問と回答も毎回入力に入るので、2 回目で入力が約 4.6 倍になった。基礎の月額試算で考えた「会話が長いと料金が何十倍にもなる」が、実際の数字で見えた。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  1. Green のエラーが 0 件
  2. Green の処理時間（ログの `REPORT` の `Duration`）が、Blue の 2 倍を超えない（`Init Duration` が付いたコールドスタートの回は除いて比べる）
  3. Green の回答が質問に沿っている（`Hello` にあいさつを返している）
  4. Green の件数が 3 件未満なら、もう一度 30 回呼んで数を増やしてから判断する
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0`（1 か所だけ）。Blue はバージョン 1（Nova Lite）、Green はバージョン 2（Nova Micro）。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（`aws_lambda_alias.live` の作成、`aws_lambda_permission.api_gateway` と `aws_api_gateway_deployment.chatbot` の置き換え、`aws_api_gateway_integration.chat_post`・`aws_api_gateway_stage.prod`・`aws_lambda_function.chat` の更新）。適用後の最初のバージョンは `1`。画面から質問して回答が返ることを確かめた。
  - カナリア（`stable_version = "1"`、`canary_weight = 0.1`）：`Plan: 0 to add, 2 to change, 0 to destroy.`（Lambda の環境変数と新しいバージョン、エイリアスの `routing_config`）。最新のバージョンは `2`。
  - 切り替え（`stable_version = "2"`、`canary_weight = 0`）：`Plan: 0 to add, 1 to change, 0 to destroy.`（エイリアスの `function_version` が `1` → `2`、`routing_config` が消える）
  - 切り戻し（`stable_version = "1"`）：`Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - エイリアス `live` を 30 回呼んだ結果：バージョン 1 が 26 回、バージョン 2 が 4 回。
  - ログ（`REPORT` の行の 2 列目の `[1]`・`[2]` で分けて集計）：

    | バージョン | モデル（`Using model:`） | 回数 | エラー | 平均 Duration（コールドスタートを除く） |
    |---|---|---|---|---|
    | 1（Blue） | `us.amazon.nova-lite-v1:0` | 26（うちコールドスタート 1） | 0 | 743 ms |
    | 2（Green） | `us.amazon.nova-micro-v1:0` | 4（うちコールドスタート 1） | 0 | 383 ms |

  - 回答は 30 件とも `stopReason: end_turn`。Green の 4 件は「Hello! How can I assist you today? Whether you have a question, need information, or just want to chat, I'm here to help.」のような短いあいさつで、質問に沿っていた。Blue は長めで、話題の例を箇条書きで並べる回答もあった。
- 2-1 切り替えたか、切り戻したか、その理由：切り替えた。決めておいた 4 つの基準（エラー 0 件、応答時間は Blue の約半分、回答が質問に沿っている、Green 4 件）をすべて満たしたため。切り替えたあと、30 回呼んで 30 回ともバージョン 2 になったことを確かめた。そのあと、手順どおり切り戻しも行った。
- 2-1 切り戻しにかかった時間：`time (terraform plan -out=day7.tfplan && terraform apply day7.tfplan)` で **約 29 秒**（`real 0m29.074s`）。切り戻したあと 5 回呼んで 5 回ともバージョン 1、ログは `Using model: us.amazon.nova-lite-v1:0`。`terraform.tfvars` の `model_id` は Nova Micro のままだが、バージョン 1 には作ったときの設定（Nova Lite）が固定されているので、作り直さずに戻せた。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias --function-name "${FN}" --name live --function-version 2` で、エイリアスを直接バージョン 2 に向けた（`real 0m1.651s`、Terraform 経由の約 29 秒よりずっと速い）。
  - そのあとの `terraform plan` は `Plan: 0 to add, 1 to change, 0 to destroy.`、`aws_lambda_alias.live` の `function_version = "2" -> "1"`。コード（`stable_version = "1"`）と実物（2）がずれていて、Terraform は実物をコードに戻そうとした。予想では `No changes.` だと思っていた。
  - 実物に合わせて、`terraform.tfvars` の `stable_version` を `"2"` に書き換え、plan が `No changes.` になることを確かめた。理由：直接変えた結果をコードにも残すほうが、しっかりしたやり方だと思ったため。ずれたままにすると、次に誰かが別の目的で apply したときに、黙って元に戻されてしまう。ただし `terraform.tfvars` は Git に入らないので、なぜ 2 にしたかは、この answer.md に残している。
- 2-2 使った AI と、指示（貼り付け）：VS Code（Codespaces）の GitHub Copilot のチャット（エージェントとして動く。実行場所「ローカル」、権限「Default permissions」＝コマンドの実行前に毎回確認を求める設定。聞かずに実行する「Allow all」「Autopilot」は使わなかった）。モデルは `Auto`（報告の下に `GPT-6 Luna` と表示）。開始時の状態は、2-1 のあと（`live` はバージョン 2＝Nova Micro、`stable_version = "2"`、`canary_weight = 0`、plan は `No changes.`）。指示は Claude と一緒に作り、次の文を貼り付けた。

```text
あなたは私の代わりに、AWS 上のチャットアプリの Lambda を Blue/Green で安全に切り替える作業を行います。作業フォルダは /workspaces/lecture-ai-engineering-2026/simplechat/terraform です。ターミナルでは最初に export AWS_PROFILE=lecture-practical-ai-engineering を実行してください。

## 現在の状態
- API Gateway は Lambda のエイリアス live を呼んでいる。live は今バージョン 2（Blue）を指している。
- terraform.tfvars は stable_version = "2"、canary_weight = 0 で、terraform plan は No changes。

## やること
1. simplechat/lambda/index.py の inferenceConfig の "maxTokens": 512 を 16 に変える（変更はこの1か所だけ）。
2. terraform.tfvars を stable_version = "2"、canary_weight = 0.1 にする。
3. terraform plan -out=day7.tfplan を実行する。
4. 【止まる①】plan の最後の行、変わるリソース、削除や置き換えがあるか、実行先の AWS アカウントが今の AWS_PROFILE のものか（aws sts get-caller-identity の Account と一致するか）を報告して、apply してよいか私に聞く。私が「承認」と言うまで apply しない。
5. 承認されたら terraform apply day7.tfplan を実行し、terraform output chat_lambda_latest_version で新しいバージョン番号（Green）を報告する。
6. エイリアス live を 30 回呼ぶ（aws lambda invoke --function-name "<関数名>:live" --cli-binary-format raw-in-base64-out --payload '{"body":"{\"message\":\"Hello\",\"conversationHistory\":[]}"}' --query ExecutedVersion --output text /dev/null を30回）。関数名は terraform output -raw chat_lambda_function_name で取る。
7. CloudWatch Logs（/aws/lambda/<関数名>）から、バージョンごとに、回数、エラーの件数、REPORT の Duration（Init Duration のある回は除く）の平均、Bedrock response の stopReason の内訳、回答の例を集計する。
8. 【止まる②】集計結果を、下の判断の基準と照らして報告し、「切り替え」か「切り戻し」かの提案と理由を書いて、どちらにするか私に聞く。私が決めるまで次に進まない。
9. 私の決定に合わせて terraform.tfvars を変える（切り替え：stable_version を Green の番号、canary_weight = 0／切り戻し：stable_version = "2"、canary_weight = 0）。terraform plan -out=day7.tfplan を実行する。
10. 【止まる③】plan の最後の行と変わるリソースを報告して、apply してよいか私に聞く。承認されたら apply し、live を5回呼んで、どのバージョンが答えたかを報告する。

## 判断の基準
- Green のエラーが 0 件
- Green の Duration の平均が Blue の 2 倍を超えない
- Green の回答の stopReason が max_tokens ではない（回答が途中で切れていない）
- Green が 3 件未満なら、30 回呼び直してから判断する

## 守ること
- 変えてよいファイルは simplechat/lambda/index.py と simplechat/terraform/terraform.tfvars だけ。
- terraform apply は、私が承認した day7.tfplan に対してだけ実行する。-auto-approve や terraform destroy は使わない。AWS のリソースを削除するコマンドも使わない。
- git commit や git push はしない。
- 報告に、AWS のアカウント ID（12 桁の数字）とメールアドレスを書かない（伏せ字にする）。
```

- 2-2 ① デプロイの報告と、自分の判断：
  - AI は `index.py` と `terraform.tfvars` を読んでから 2 か所を書き換え（`maxTokens` 512 → 16、`canary_weight` 0 → 0.1）、アカウントの一致の確認（番号は出さず `MATCH`／`MISMATCH` だけを表示するコマンド）と plan を実行した。コマンドは 1 つずつ確認を求められたので、中身を読んでから許可した。
  - 報告：`Plan: 0 to add, 2 to change, 0 to destroy`、変わるのは `aws_lambda_function.chat` と `aws_lambda_alias.live`（どちらも置き換えではなく更新）、アカウントは tfvars の許可アカウントと一致。
  - 自分の判断：報告だけで決めず、`git diff -- ../lambda/index.py`、tfvars の設定、`terraform show -no-color day7.tfplan` の出力そのものを開いて、`+ "maxTokens": 16,`、`canary_weight = 0.1`、`aws_lambda_alias.live will be updated in-place` を確かめてから「承認」した。適用後の Green はバージョン 3。
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - 報告：30 回のうち Blue（バージョン 2）26 回、Green（バージョン 3）4 回。エラーは 0／0。平均 Duration（Init Duration を除く）Blue 435.08 ms（25 件）、Green 420.39 ms（3 件）。stopReason は Blue が `end_turn` 26 件、**Green が `max_tokens` 4 件**。Green の回答は「Hello! How can I assist you today? If you have any questions or need」のように途中で切れていた。stopReason の基準に反するので「切り戻し」を提案。
  - 自分の判断：集計の出力そのもの（`Version 3: invocations=4, errors=0, ...`、`stopReason: {"max_tokens": 4}`、途中で切れた回答の例）を開いて、報告と一致することを確かめてから「切り戻し」と答えた。エラー 0 件で、処理時間も Blue より少し速いので、回数・エラー・時間だけを見ていたら切り替えてしまうところだった。
- 2-2 ③ 切り替えの報告と、自分の判断：
  - AI は `canary_weight = 0`（`stable_version = "2"` のまま）にして plan を作り、`Plan: 0 to add, 1 to change, 0 to destroy`、変わるのは `aws_lambda_alias.live` だけで、バージョン 3 への 10% の振り分けを解除すると報告した。
  - 自分の判断：plan の出力で `- routing_config { - additional_version_weights = { - "3" = 0.1 } -> null }` を確かめてから「承認」した。適用後、`live` を 5 回呼んで 5 回ともバージョン 2 と報告された。バージョン 3 は削除されていない。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - AI の誤り：ログを集計する Python を AI が自分で書いたが、f-string の引用符の書き方を間違えて構文エラーになった。AI は自分で気づき、書き直して再実行した。
  - ルールに反した動き：見られなかった。変えたのは指示した 2 ファイルだけで、apply は承認した `day7.tfplan` にだけ実行し、`-auto-approve` や削除、commit も使わなかった。報告の文にはアカウント ID を書かなかった。ただし、コマンドの出力（plan の `id` など）には アカウント ID がそのまま表示されていた（answer.md には貼っていない）。
  - 2-1 との違い：作業は AI の方が速かった（集計のプログラムを書いてくれるなど。ただし内容による）。一方で、AI の報告の文は AI がまとめ直したものなので、正しいかどうかは、出力そのもの（コマンドの実行結果）を自分で開かないと分からなかった。①〜③のどれでも、報告と出力を見比べてから承認した。
- 発展2の気づき：
  - AI の報告だけでは信じきれない。報告が正しいかは、生の出力を自分で見て確かめる必要があった。
  - AI も間違える（集計のプログラムの構文エラー）。今回は AI が自分で直したが、直したかどうかも出力で確かめる必要がある。
  - 内容にもよるが、作業そのものは AI の方が速い。速さを生かすには、先に判断の基準（今回は stopReason）を決めて渡しておき、人は承認の場面で出力を読む、という分担が合っていると感じた。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-03）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 37 destroyed.`（事前の `terraform plan -destroy` は `Plan: 0 to add, 0 to change, 37 to destroy.`。最初の 36 個に、発展2で足した `aws_lambda_alias.live` が加わった数。CloudFront の削除に 3 分 39 秒かかった）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-************-us-east-1 を削除しました。`（バージョニングで残っていた `Versions: 49 件`、`DeleteMarkers: 32 件` も削除された）
- 発展1で保存した API キー：Secrets Manager のシークレット `simplechat/gemini-api-key` を `aws secretsmanager delete-secret --force-delete-without-recovery` で削除した（Terraform の管理外なので、`terraform destroy` では消えない）。
- 残っていないことの確認：AWS CLI で S3（`simplechat` の付くバケット）・CloudFront・Lambda・API Gateway・Cognito のユーザープール・CloudWatch Logs（`/aws/lambda/simplechat`）・Secrets Manager の一覧を表示し、すべて空（CloudFront は `None`）であることを確かめた。
