# HOME
## アクセストークンの取得方法
- client_idの発行
`https://console.developers.google.com/apis/credentials`から発行する。

- codeの取得
下記にアクセス。
```
https://accounts.google.com/o/oauth2/auth?client_id=<client_id>&redirect_uri=urn:ietf:wg:oauth:2.0:oob&scope=https://mail.google.com/&response_type=code&approval_prompt=force&access_type=offline
```

許可するとcodeが得られるのでコピー

- access_tokenの取得
```
$ curl -k -d client_id=<client_id> -d client_secret=<client_secret> -d redirect_uri=urn:ietf:wg:oauth:2.0:oob -d grant_type=authorization_code -d code=<code> https://accounts.google.com/o/oauth2/token
```

以下のようなレスポンスが帰ってくるはず。ここのaccess_tokenを使ってAPIにリクエスト。
```
{
  "access_token": "accss_token",
  "expires_in": 3600,
  "refresh_token": "refresh_token",
  "scope": "https://mail.google.com/",
  "token_type": "Bearer"
}
```