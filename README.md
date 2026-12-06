# shikizaki-gitops

ShikiZakiのk8sクラスタに、Argo CDでデプロイするための設定を置くリポジトリです。  
アプリのHelm chartとvaluesは、各々ご自身のリポジトリに置いてください。  
トークンやパスワードなどの秘匿情報は、Secret Managerに入れてください。

以下の例では、AppProjectを `<p>`、アプリを `<a>` としてます。

## 参加者を追加する（管理者）

1. このリポジトリで、`projects/example.yaml` を `projects/<p>.yaml` にコピーし、`example` をすべて `<p>` に変えてpushする。  
AppProjectの `sourceRepos` には、参加者のリポジトリのURLを入れる。  
共有のPostgreSQLを使わない参加者は、Namespaceのラベル `shikizaki/postgres-client` と、NetworkPolicy `egress-postgres` を消す
2. namespace `<p>` ができたら、shikizaki-infra の `shikizaki-k8s-lab/members/terraform.tfvars` に参加者を足して apply する（`namespaces = ["<p>"]`）
3. shikizaki-infra の `shikizaki-k8s-lab/terraform/` で、次を足して apply する
   - `artifact_registry.tf` の `image_repositories` に `<p>`
   - アプリのリポジトリを参加者のGitHubアカウントに置く場合は、`github_actions.tf` の `github_owner_ids` に、そのアカウントの数字のID
4. このリポジトリにPRを出してもらう場合は、collaboratorに招待する

## アプリを追加する

### 参加者

1. 自分のリポジトリに、このリポジトリの `apps/example/hello/` から `application.yaml` 以外をコピーする（例：`deploy/`）
2. `Chart.yaml` の `name`、`values.yaml` の `image.repository` と `secretEnv.keys` を書き換える
   - `image.repository`：`asia-northeast1-docker.pkg.dev/shikizaki-k8s-lab/<p>/<a>`
   - `secretEnv.keys`：`<p>-<a>-env`。DBを使う場合は、管理者が接続情報を入れたあとに `<p>-<a>-db` も足す
3. 管理者に、リポジトリのURLと、chartを置いたフォルダを伝える。  
リポジトリを非公開にする場合は、Argo CDが読むための設定が別に必要になるため、あわせて伝える

### 管理者

1. shikizaki-infra の `shikizaki-k8s-lab/terraform/` で、次を足して apply する
   - `secret_manager.tf` の `apps` に `<p>-<a>`、`secret_readers` に `"<p>-<a>" = { namespace = "<p>", service_account = "<a>" }`
   - `artifact_registry.tf` の `image_pushers` に `"<p>-<a>" = { repository = "<p>", github_repository_id = "<リポジトリの数字のID>" }`
2. `shikizaki-k8s-lab/members/terraform.tfvars` で、参加者の `secrets` に `<p>-<a>-env` を足して apply する
3. このリポジトリに `apps/<p>/<a>/application.yaml` を作る。`apps/example/hello/application.yaml` をコピーし、次のように書き換える。参加者にPRを出してもらってもよい
   - `metadata.name`：`<p>-<a>`
   - `spec.project` と `spec.destination.namespace`：`<p>`
   - `spec.source.repoURL` と `spec.source.path`：参加者のリポジトリと、chartを置いたフォルダ
   - `spec.source.helm.releaseName`：`<a>`（chartはServiceAccountにリリース名を使い、Secret Managerの読み取り権限はそのServiceAccountに付くため）
4. DBを使う場合は、`secret_manager.tf` の `databases` に `<p>-<a>` を足して apply し、下の「データベースを作る」を行う。  
そのあと、参加者に `secretEnv.keys` へ `<p>-<a>-db` を足してもらう

### その後（参加者）

1. 下の手順で、Secret Manager `<p>-<a>-env` に値を入れる
2. GitHub Actionsでイメージを作って push し、`values.yaml` の `image.tag` をコミットのSHAに書き換える

## シークレットの値を入れる（参加者）

値はJSONにまとめて、1つの箱に入れます。箱の値は読めないため、キーを1つ変えるときも、JSON全体を入れ直します。

```sh
read -rs DISCORD_TOKEN
jq -n --arg t "$DISCORD_TOKEN" '{DISCORD_TOKEN: $t}' \
  | gcloud secrets versions add <p>-<a>-env --project shikizaki-k8s-lab --data-file=-
unset DISCORD_TOKEN
```

- クラスタのSecretに反映されるのは、`values.yaml` の `secretEnv.refreshInterval` の間隔ごとです。反映されたあとにPodを削除すると、新しい値で作り直されます
- 古いバージョンは、`gcloud secrets versions list <p>-<a>-env --project shikizaki-k8s-lab` で番号を確かめ、`gcloud secrets versions destroy <番号> --secret <p>-<a>-env --project shikizaki-k8s-lab` で破棄してください

## データベースを作る（管理者）

共有のPostgreSQL（`postgres.postgres.svc.cluster.local:5432`）に、アプリごとのデータベースとロールを作ります。名前は `<p>_<a>` です（`-` は `_` にする）。

```sh
APP=<p>-<a>
DB=${APP//-/_}
PW=$(openssl rand -hex 24)
kubectl -n postgres exec -i postgres-0 -- psql -U postgres -v ON_ERROR_STOP=1 <<SQL
CREATE ROLE $DB LOGIN PASSWORD '$PW' CONNECTION LIMIT 10;
CREATE DATABASE $DB OWNER $DB;
REVOKE ALL ON DATABASE $DB FROM PUBLIC;
SQL
```

エラーが出なかった場合だけ、続けて接続情報を箱 `<p>-<a>-db` に入れます。

```sh
jq -n --arg url "postgresql://$DB:$PW@postgres.postgres.svc.cluster.local:5432/$DB" '{DATABASE_URL: $url}' \
  | gcloud secrets versions add $APP-db --project shikizaki-k8s-lab --data-file=-
unset PW
```

消すときは、次を実行します。

```sh
kubectl -n postgres exec -i postgres-0 -- psql -U postgres -v ON_ERROR_STOP=1 <<SQL
DROP DATABASE $DB WITH (FORCE);
DROP ROLE $DB;
SQL
```

## kubectlやk9sで見る（参加者）

Google Cloud CLI、gke-gcloud-auth-plugin、kubectl、k9sを入れ、管理者に登録してもらったGoogleアカウントでログインしてから、次を実行します。

```sh
gcloud container clusters get-credentials lab --zone asia-northeast1-a --project shikizaki-k8s-lab --dns-endpoint
k9s -n <p>
```

自分のnamespaceでは、Secret以外の閲覧、ログの確認、Podの削除、execができます。
