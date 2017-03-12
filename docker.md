# Docker環境構築

## Dockerfileをダウンロード
1. 脆弱サイト  
  `Docker/TBK-HM/Dockerfile`
2. 悪い人サイト  
  まだ作ってません…  
  Coming soon…  

## 任意のフォルダで以下のコマンドを実行
1. 脆弱サイト
  - Dockerイメージ作成
  ```
  docker build -t tbk-hm .
  ```
  ※ tbk-hmはイメージ名なので任意変更可能です。

  - Dockerコンテナ作成
  ```
  docker run -d --name tbk-hm-01 -p 8081:80 tbk-hm
  ```

  - ブラウザで表示可能か確認
  ```
  http://localhost:8081/TBK-HM/login.html
  ```

  - Dockerコンテナにログイン
  ```
  docker exec -it tbk-hm-01 /bin/bash
  ```

### Docker for Windowsの注意点
- Docker for WindowsはHyper-Vベースで起動するため、Virtual Boxと併用は出来ない。=> Vagrantとの併用は出来ない
- ディレクトリにDockerfile以外のファイルがある場合、エラーになる…
