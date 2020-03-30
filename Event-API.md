## /event/create
イベントの登録を行う

### リクエスト
`POST http://hogehoge.hoge/event/create`

### パラメータ
|パラメータ名|説明|例|
|-|-|-|
|eventName|イベント名|忘年会|
|eventMemo|イベントのメモ|年末なので飲みましょう|
|eventAddDays|イベントの追加日.複数指定の場合は「,」で区切る.|2019-12-01 19:00,2019-12-02 20:00|
|storeId|店舗ID|abc123|
|storeLatitude|店舗緯度|N12.12|
|storeLongitude|店舗経度|E135.13|
|storeName|店舗名|ほげほげ居酒屋|
|storeAddress|店舗住所|東京都ほげほげ|
|storeUrl|店舗URL|http://hogehoge.hoge|

### レスポンス
登録成功時は下記を返す。  
```
{
  ok: true,
  id: 'xxxxxxxxxxxxxxx',
  rev: 'xxxxxxxxxxxxxx'
}
```
エラー時は下記を返す。
```
{
  ok: false,
  type: 'xxxxxxxxxxxxx',
  erros: [
     {msg: 'xxxxxxxxxx'}
      :
  ]
}
```
typeに入る文字列は下記になる
|文字列|説明|
|-|-|
|validation error|入力チェックのエラー|
|record create error|DBレコードの作成に失敗|

errorsにはエラー内容の詳細をObjectの配列で格納する。エラー内容が複数あれば、Objectも複数になる。  
Objectの内容は下記になる。
|プロパティ|値|説明|備考|
|-|-|-|-|
|msg||エラーの詳細|
||Date format is invalid.|指定された日付のフォーマットが不正である|
||Date is not existed.|指定された現実には存在しない日付である|
||Parameter is undefined.|APIの発行に必要なパラメータが指定されていない|
|value||エラーになったパラメータ(param)の値|validation errorのときのみ存在する|
|param||エラーになったパラメータ名|validation errorのときのみ存在する|
|location||エラーが発生した区分|validatoin errorのときのみ存在する|

## /event/update
イベントの更新を行う

### リクエスト
`POST http://hogehoge.hoge/event/update`

### パラメータ
|パラメータ名|説明|例|
|-|-|-|
|id|イベントID|id123|
|rev|リビジョン番号|rev123|
|eventName|イベント名|忘年会|
|eventMemo|イベントのメモ|年末なので飲みましょう|
|eventAddDays|イベントの追加日.複数指定の場合は「,」で区切る.|2019-12-01 19:00,2019-12-02 20:00|
|eventDelDays|イベントの削除日|day0,day2|
|storeId|店舗ID|abc123|
|storeLatitude|店舗緯度|N12.12|
|storeLongitude|店舗経度|E135.13|
|storeName|店舗名|ほげほげ居酒屋|
|storeAddress|店舗住所|東京都ほげほげ|
|storeUrl|店舗URL|http://hogehoge.hoge|

### レスポンス
更新成功時は下記を返す。  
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
  id: 'id',
  rev: 'rev',
  eventName: 'eventName',
  eventMemo: 'eventMemo',
  eventLatitude: 'eventLocation',
  eventLongitude: 'eventLongitude',
  eventDays: {
    day0: '2019-07-01 19:00',
    day1: '2019-12-05 18:00',
    day2: '2019-10-20 11:00',
    day3: '2019-11-04 20:00'
  },
  eventMembers: {
    member0: {
      memberName: 'name0',
      memberDays: {
        day0: "OK",
        day1: "NG",
        day2: "None",
        day3: "UnKnown,
      }
    },
    member1: {
      memberName: 'name1',
      memberDays: {
        day0: "UnKnown",
        day1: "OK",
        day2: "NG",
        day3: "UnKnown",
      }
    }
  },
  storeId: 'storeId',
  storeLatitude: 'N12.12',
  storeLongitude: 'E123.12',
  storeName: 'storeName',
  storeAddress: 'storeAddress',
  storeUrl: 'storeUrl'
}
```  
エラー時は未定。