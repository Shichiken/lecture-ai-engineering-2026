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

```
  # aws_lambda_permission.api_gateway will be created
  + resource "aws_lambda_permission" "api_gateway" {
      + action              = "lambda:InvokeFunction"
      + function_name       = "simplechat-chat"
      + id                  = (known after apply)
      + principal           = "apigateway.amazonaws.com"
      + region              = "us-east-1"
      + source_arn          = (known after apply)
      + statement_id        = "AllowAPIGatewayInvoke"
      + statement_id_prefix = (known after apply)
    }

  # aws_s3_bucket.website will be created



- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

Outputs:

api_gateway_url = "https://mwl0fldrpb.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "113983761335"
aws_region = "us-east-1"
chat_api_endpoint = "https://mwl0fldrpb.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E284K3XTW8UTZX"
cloudfront_url = "https://d3e4ghw3ogcaty.cloudfront.net"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "53hkn5nccihbjf2ps4r0aumdkg"
user_pool_id = "us-east-1_NavO9MnoS"
website_bucket_name = "simplechat-web-f8e952809a96c64e3be42772aa"
api_gateway_url = "https://mwl0fldrpb.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "113983761335"
aws_region = "us-east-1"
chat_api_endpoint = "https://mwl0fldrpb.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E284K3XTW8UTZX"
cloudfront_url = "https://d3e4ghw3ogcaty.cloudfront.net"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "53hkn5nccihbjf2ps4r0aumdkg"
user_pool_id = "us-east-1_NavO9MnoS"
website_bucket_name = "simplechat-web-f8e952809a96c64e3be42772aa"


- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E284K3XTW8UTZX"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 
content-type: application/json
content-length: 26
date: Sun, 06 Dec 2026 14:18:55 GMT
x-amz-apigw-id: H95AiEvWoAMEBAw=
x-amzn-requestid: 706e79f0-e2c3-4d34-b8ef-c92228c744b7
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1 c1c312bf7514620980a926e8a6359b16.cloudfront.net (CloudFront)
x-amz-cf-pop: SIN2-P9
x-amz-cf-id: lLElvBP0UaB6mfkhgjHJqU_vaJbPmvENy62n20z-7HwVQ3RXobUNDw==
{"message":"Unauthorized"}

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
--filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
```

- 気づき・疑問：
TerraformのPlanを利用することにより簡単にLLMチャットツールを作成することができた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
simplechat/lambda/index.py の maxTokens、temperatureを以下のように変更した

        # invoke_model用のリクエストペイロード
        request_payload = {
            "messages": bedrock_messages,
            "inferenceConfig": {
                "maxTokens": 1024,
                "stopSequences": [],
                "temperature": 2.0,
                "topP": 0.9
            }





- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
          request_payload = {
            "messages": bedrock_messages,
            "inferenceConfig": {
                "maxTokens": 1024,
                "stopSequences": [],
                "temperature": 1.0,
                "topP": 0.9
            }


- plan の差分（最後の行と、変わるリソース）：
Plan: 0 to add, 1 to change, 0 to destroy.

─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Saved the plan to: day7.tfplan

To perform exactly these actions, run the following command to apply:
    terraform apply "day7.tfplan"
Releasing state lock. This may take a few moments...
aws_lambda_function.chat: Modifying... [id=simplechat-chat]
aws_lambda_function.chat: Modifications complete after 7s [id=simplechat-chat]
Releasing state lock. This may take a few moments...

Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

Outputs:

api_gateway_url = "https://mwl0fldrpb.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "113983761335"
aws_region = "us-east-1"
chat_api_endpoint = "https://mwl0fldrpb.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E284K3XTW8UTZX"
cloudfront_url = "https://d3e4ghw3ogcaty.cloudfront.net"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "53hkn5nccihbjf2ps4r0aumdkg"
user_pool_id = "us-east-1_NavO9MnoS"
website_bucket_name = "simplechat-web-f8e952809a96c64e3be42772aa"

- 変更の前後の結果（同じ質問での違い）：
変更前は回答の途中でトークン制限により回答が途中で切れていたが、変更後は最後まで回答することができた。

＜質問＞「世界モデルについて教えて」と質問
＜回答＞
世界モデル（World Model）とは、人工知能や機械学習分野で使われる概念の一つで、環境やシステムの状態を数学的または符号的に表現する方法を指します。世界モデルは、エージェント（ロボットやコンピュータプログラムなど）がその環境を理解し、予測し、意思決定するための重要なツールとなります。以下は世界モデルの主な特徴とその応用例です。

### 世界モデルの特徴

1. **状態表現**:

- 環境の状態やシステムの状態を数値やシンボルで表現します。状態変数には位置、速度、温度、物体の形状などが含まれます。

2. **ダイナミクスモデル**:

- 時間の経過とともに状態がどのように変化するかをモデル化します。これには物理法則や因果関係を含みます。

3. **観測モデル**:

- センサーや他の情報源から得られる観測データを世界モデルにマッピングするプロセスです。観測ノイズや不確実性も考慮されます。

4. **予測**:

- 現在の状態と過去の観測データに基づいて、将来の状態やイベントを予測します。

5. **意思決定**:

- 予測に基づいて最適な行動を選択します。これには最適制御理論や強化学習などが含まれます。

### 応用例

1. **ロボット工学**:

- 自動運転車やロボットアームが障害物を避けたり、物体を掴んだりするには、その環境を正確に理解し、動的変化を予測する必要があります。

2. **ゲームAI**:

- コンピュータがプレイヤーの行動を予測し、最適な戦略を立てるのに世界モデルが使われます。例えば、囲碁やチェスなど複雑な戦略ゲームのAI開発で活用されます。

3. **ナビゲーション**:

- 自動ナビゲーションシステムは世界モデルを使用して、ユーザーがどこにいるか、どこに向かっているかを理解し、最適な経路を提供します。

4. **バーチャルリアリティとシミュレーション**:

- バーチャルリアリティの仮想世界やシミュレーションゲームは、プレイヤーが物理法則や環境のダイナミクスを体験できるよう、詳細な世界モデルが必要です。

5. **自動制御システム**:

- 工場の生産ラインや無人飛行機の操縦システムなど、自動制御を行うには、環境やシステムの状態を継続的に監視・制御するために世界モデルが使用されます。

### 技術的側面

1. **確率的モデル**:

- 確率的世界モデルでは、不確実性をベイズ推論やマークovモデルなどを使って表現します。

2. **ディープラーニング**:

- 深層学習を使った世界モデルは、大量のデータから自動的に特徴を学習し、複雑な環境の状態やダイナミクスを捕捉することができます。

3. **グラフモデル**:

- グラフ理論を使って状態やイベントの因果関係を表現する方法もあります。

世界モデルは、AIや機械学習の多くの分野で基礎となる重要な概念です。理解と応用を深めることで、より高度な自動化やインテリジェントシステムの実現につながります。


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
