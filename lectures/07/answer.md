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
- STEP 4 の `cloudfront_distribution_id`：E19ICZ0NM9OGAL
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T23:04:04.270000+00:00 2026/12/06/[$LATEST]ad62b1f8bb6e49c79ab43f7f1cba276c Using model: us.amazon.nova-lite-v1:0
2026-12-06T23:04:05.138000+00:00 2026/12/06/[$LATEST]ad62b1f8bb6e49c79ab43f7f1cba276c Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はオープンアシスタントという人工知能です。あなたが質問や話題について話したいことがあれば、いつでも質問してください。どんな情報をお探しですか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 40, "totalTokens": 47, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T23:04:05.151000+00:00 2026/12/06/[$LATEST]ad62b1f8bb6e49c79ab43f7f1cba276c REPORT RequestId: b4b68479-c349-449e-aacc-2c6b55fad9e0     Duration: 2740.45 ms    Billed Duration: 3091 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 349.85 ms
```

- 気づき・疑問：plan で「36個作る・0個消す」を確かめてから apply したので、何が作られるか分かった上で進められた
ログインせずに API を呼ぶと 401 になり、Lambda も呼ばれていない（ログに出ない）ことで、入口で守られていると分かった

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 でアプリをデプロイし、ログ・公開範囲・構成を確かめ、月額を試算した
- 基礎の記録：
  - 動作：2026-12-07 8:04（日本時間）に質問。モデルは us.amazon.nova-lite-v1:0（自分のアカウントの Bedrock。共有への切り替えなし）。入力 ○○ トークン・出力 ○○ トークン。実行時間 3091 ms（初回のため起動 350 ms を含まない別計上）、メモリ 90/128 MB
  - 単価：Bedrock の料金ページ（米国東部（バージニア北部）、Standard Tier）で、Amazon Nova Lite は 100 万トークンあたり入力 0.06 ドル・出力 0.24 ドル（2026-12-07 確認）
  - 公開範囲：
    - 画面の URL：知っていれば誰でも開けるが、ログインしないとチャットは使えない
    - ログイン：allowed_emails に書いた自分のアドレスだけ。画面に Create Account がなく、サインアップできない
    - API：ログインせずに呼ぶと 401（API Gateway が Cognito のトークンを確かめて断る。Lambda は呼ばれない）
  - 構成：
    | 役割 | リソース（terraform state list） |
    |---|---|
    | 画面の配信 | aws_cloudfront_distribution.website |
    | 画面ファイルの保存 | aws_s3_bucket.website、aws_s3_object.〜 |
    | 利用者の認証 | aws_cognito_user_pool.〜、aws_cognito_user.〜 |
    | API の入口 | aws_api_gateway_rest_api.〜 など |
    | アプリの処理 | aws_lambda_function.chat |
    | 回答の生成（Bedrock の権限） | aws_iam_role_policy.chat_lambda_bedrock |
    | ログ | aws_cloudwatch_log_group.〜 |
  - 月額試算：（このあと一緒に計算）
- AI ツールを使った箇所と、自分で確かめた範囲：手順の説明と answer.md の書き方は Claude に相談した。コマンドの実行、plan・ログ・401 の確認、画面でのログインと質問は自分で行った
- 気づき・疑問：1 回の質問だと月 0.2 ドルと安いが、会話の履歴を毎回送ると入力トークンが増え、モデルを Claude Opus などに変えると約 100 倍になる（講義のクイズ5）。料金はモデルと使い方で大きく変わるので、上限や予算アラートを先に決めておく必要がある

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

- 片付けの状況：後で行う（予定の時期：12月14日の第9回講義まで）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
