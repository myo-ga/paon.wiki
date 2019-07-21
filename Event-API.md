# Event API

## /events/store
イベントの登録と更新を行う

### リクエスト
`POST http://hogehoge.hoge/events/store`

### パラメータ
|パラメータ名|説明|例|
|-|-|-|
|id|イベントID.登録時は0を指定する.更新時は対象のイベントIDを指定する||
|rev|イベントのリビジョンを指定する||
|eventName|イベント名を指定する||
|eventMemo|イベントのメモを指定する||
|eventAddDays|イベントの追加日を指定する.複数指定の場合は改行で区切る.|2019/12/01 19:00¥n2019/12/02 20:00|
|eventDelDays|削除するイベントのキー名を指定する.複数指定の場合は改行で区切る.|kouho0¥nkouho1¥nkouho2|
|eventLocation|イベントの地図情報を指定する||

### レスポンス
登録、更新成功時は下記を返す。  
`{
ok: true,
id:xxxxxxxxxxxxxxx,
rev:xxxxxxxxxxxxxx
}`  
エラー時は未定。

