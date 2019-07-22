## /event/store
イベントの登録と更新を行う

### リクエスト
`POST http://hogehoge.hoge/event/store`

### パラメータ
|パラメータ名|説明|例|
|-|-|-|
|id|イベントID.登録時は0を指定する.更新時は対象のイベントIDを指定する||
|rev|イベントのリビジョン||
|eventName|イベント名||
|eventMemo|イベントのメモ||
|eventAddDays|イベントの追加日.複数指定の場合は改行で区切る.|2019/12/01 19:00¥n2019/12/02 20:00|
|eventDelDays|削除するイベントのキー名.複数指定の場合は改行で区切る.|day0¥nday1¥nday2|
|eventLocation|イベントの地図情報||

### レスポンス
登録、更新成功時は下記を返す。  
```
{
  ok: true,
  id: 'xxxxxxxxxxxxxxx',
  rev: 'xxxxxxxxxxxxxx'
}
```
エラー時は未定。

## /event/delete
イベントの削除を行う

### リクエスト
`POST http://hogehoge.hoge/event/delete`

### パラメータ
|パラメータ名|説明|例|
|-|-|-|
|id|イベントID.||
|rev|イベントのリビジョン||

### レスポンス
削除成功時は下記を返す。  
```
{
  ok: true,
  id: 'xxxxxxxxxxxxxxx',
  rev: 'xxxxxxxxxxxxxx'
}
```
エラー時は未定。

## /event/get
イベントの参照を行う

### リクエスト
`GET http://hogehoge.hoge/event/get`

### パラメータ
|パラメータ名|説明|例|
|-|-|-|
|id|イベントID.||

### レスポンス
参照成功時は下記を返す 
```
{
  eventName: 'eventName',
  eventMemo: 'eventMemo',
  eventLocation: 'eventLocation',
  eventDays: {
    day0: '2019/07/01 19:00',
    day1: '2019/12/05 18:00',
    day2: '2019/10/20 11:00',
    day3: '2019/11/04 20:00'
  },
  eventMember: {
    member0: {
      memberName: 'name0',
      memberDays: {
        day0: 0,
        day1: 1,
        day2: 0,
        day3: 2,
      }
    },
    member1: {
      memberName: 'name1',
      memberDays: {
        day0: 2,
        day1: 1,
        day2: 2,
        day3: 2,
      }
    },
  }
}
```  
エラー時は未定。