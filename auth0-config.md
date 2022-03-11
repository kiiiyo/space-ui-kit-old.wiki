# Auth0 Config

## Applications

- Applications > Applications > 任意のアプリケーションを選択(または新規作成)
- Settingsタブを表示

### Basic Information

- Name
  - 任意のプリケーション名を設定(今回は `Space UI Kit`)
- Domain
  - 環境変数で利用する
- Client ID
  - 環境変数で利用する
- Client Secret
  - 環境変数で利用する

### Application Properties

- Application Logo
  - 任意のアプリケーションのロゴURLを設定
- Application Type
  - Single Page Application を選択


### Application URIs

- Application Login URI
  - アプリをホスティングしたLoginページのURLを指定
  - 例: https://xxxxxxx.io/login
- Allowed Callback URLs
  - コールバック用のURLを指定
  - 例: https://xxxxxxx.io/callback, http://localhost:3000, http://localhost:3000/callback
- Allowed Logout URLs
  - 例: https://xxxxxxx.io, http://localhost:3000
- Allowed Web Origins
  - 例: https://xxxxxxx.io, http://localhost:3000







