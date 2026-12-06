# shikizaki-gitops

ShikiZakiのk8sクラスタに、Argo CDでデプロイするアプリの設定を置くリポジトリです。

## アプリの追加

1. `apps/example/hello/` を `apps/<AppProject>/<アプリ>/` にコピーする
2. `application.yaml` の名前、`path`、`releaseName`、`Chart.yaml` の `name`、`values.yaml` のイメージを書き換える
3. 管理者に、AppProjectとApplicationの登録を頼む

シークレットキーなど、秘匿情報はこのリポジトリに書かないでください。
