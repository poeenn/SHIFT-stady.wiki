SSHの設定  
デフォルトから変更する箇所のみ記載  

* PermitRootLogin  
`no`  
デフォルトはYESだが、一般ユーザ作るので普通に考えてnoにしておく  
* Match  
ansible実行ユーザへのSSHログイン時にパスワード認証ではなく、  
鍵で認証させたい＆SSHで直ログインできないようにユーザ指定で設定値を変える  
```
Match User ansible  
 PasswordAuthentication no  
 AuthorizedKeysFile .ssh/authorized_keys  
```

