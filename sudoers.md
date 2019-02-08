sudo権限はすべてのユーザに付与しないので、sudoersの設定をする。  
sudoを許可するユーザは[ここ参照](https://github.com/poeenn/SHIFT-stady/wiki/%E3%83%A6%E3%83%BC%E3%82%B6%E4%B8%80%E8%A6%A7)

## wheel
sudoを許可するグループはデフォルトのwheelにする。  
`%wheel  ALL=(ALL)       ALL`  

## ansible実行ユーザ制限
ansible実行ユーザは対話形式での入力をさせないためにsudoでのパスワードは不要にする。  
`ansible ALL=(ALL) NOPASSWD:ALL`  

sudoユーザ以外からスイッチさせないようにwheelグループに許可するコマンドを指定する。  
`%wheel  ALL=(ALL) /usr/bin/su - ansible`  

