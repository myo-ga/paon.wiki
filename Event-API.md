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
     {msg:'xxx', value:'xxx', param:'xxx', location:'xxx'},
      :
  ]
}
```
|プロパティ|値|説明|備考|
|-|-|-|-|
|ok||APIの成功/失敗を表す||
||true|APIの成功||
||false|APIの失敗||
|id||DBレコードのidを表す|API成功時のみ|
|rev||DBレコードのリビジョンを表す|API成功時のみ|
|type||APIの失敗理由の種別を表す|API失敗時のみ|
||validation error|パラメータの値が正しくない||
||record create error|DBレコード作成に失敗||
|errors||エラーの理由のObjectの配列で表す|API失敗時のみ|
|msg||エラー理由のメッセージ|API失敗時のみ|
||Invalid value|入力された値が正しくない||
||Undefined parameter|APIに必要なパラメータがない||
|value||エラーになったパラメータ(param)の値|API失敗時のみ。validation errorのみ|
|param||エラーになったパラメータ名|API失敗時のみ。validation errorのみ|
|location||エラーが発生した区分|API失敗時のみ。validation errorのみ|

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
エラー時は下記を返す。
```
{
  ok: false,
  type: 'xxxxxxxxxxxxx',
  erros: [
     {msg:'xxx', value:'xxx', param:'xxx', location:'xxx'},
      :
  ]
}
```
|プロパティ|値|説明|備考|
|-|-|-|-|
|ok||APIの成功/失敗を表す||
||true|APIの成功||
||false|APIの失敗||
|id||DBレコードのidを表す|API成功時のみ|
|rev||DBレコードのリビジョンを表す|API成功時のみ|
|type||APIの失敗理由の種別を表す|API失敗時のみ|
||validation error|パラメータの値が正しくない||
||record update error|DBレコード更新に失敗||
|errors||エラーの理由のObjectの配列で表す|API失敗時のみ|
|msg||エラー理由のメッセージ|API失敗時のみ|
||Invalid value|入力された値が正しくない||
||Undefined parameter|APIに必要なパラメータがない||
||Empty id|idの指定が空である||
||Invalid rev format|revの指定が正しくない||
||Document update conflict.|過去のリビジョンで更新を試みている||
||missing|指定されたidのレコードが存在しない||
|value||エラーになったパラメータ(param)の値|API失敗時のみ。validation errorのみ|
|param||エラーになったパラメータ名|API失敗時のみ。validation errorのみ|
|location||エラーが発生した区分|API失敗時のみ。validation errorのみ|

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
エラー時は下記を返す。
```
{
  ok: false,
  type: 'xxxxxxxxxxxxx',
  erros: [
     {msg:'xxx', value:'xxx', param:'xxx', location:'xxx'},
      :
  ]
}
```
|プロパティ|値|説明|備考|
|-|-|-|-|
|ok||APIの成功/失敗を表す||
||true|APIの成功||
||false|APIの失敗||
|id||DBレコードのidを表す|API成功時のみ|
|rev||DBレコードのリビジョンを表す|API成功時のみ|
|type||APIの失敗理由の種別を表す|API失敗時のみ|
||validation error|パラメータの値が正しくない||
||record delete error|DBレコード削除に失敗||
|errors||エラーの理由のObjectの配列で表す|API失敗時のみ|
|msg||エラー理由のメッセージ|API失敗時のみ|
||Invalid value|入力された値が正しくない||
||Invalid doc id|指定されたidが正しくない||
||Invalid rev format|revの指定が正しくない||
||missing|指定されたidのレコードが存在しない||
|value||エラーになったパラメータ(param)の値|API失敗時のみ。validation errorのみ|
|param||エラーになったパラメータ名|API失敗時のみ。validation errorのみ|
|location||エラーが発生した区分|API失敗時のみ。validation errorのみ|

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
      memberComment: 'comment',
      memberDays: {
        day0: "OK",
        day1: "NG",
        day2: "None",
        day3: "UnKnown,
      }
    },
    member1: {
      memberName: 'name1',
      memberComment: 'comment',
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
エラー時は下記を返す。
```
{
  ok: false,
  type: 'xxxxxxxxxxxxx',
  erros: [
     {msg:'xxx', value:'xxx', param:'xxx', location:'xxx'},
      :
  ]
}
```
|プロパティ|値|説明|備考|
|-|-|-|-|
|ok||APIの成功/失敗を表す||
||true|APIの成功||
||false|APIの失敗||
|id||DBレコードのidを表す|API成功時のみ|
|rev||DBレコードのリビジョンを表す|API成功時のみ|
|type||APIの失敗理由の種別を表す|API失敗時のみ|
||validation error|パラメータの値が正しくない||
||record refer error|DBレコード参照に失敗||
|errors||エラーの理由のObjectの配列で表す|API失敗時のみ|
|msg||エラー理由のメッセージ|API失敗時のみ|
||Document update conflict.|過去に存在したid/revを削除した||
||Empty id|idの指定が空である||
||missing|指定されたidのレコードが存在しない||
|value||エラーになったパラメータ(param)の値|API失敗時のみ。validation errorのみ|
|param||エラーになったパラメータ名|API失敗時のみ。validation errorのみ|
|location||エラーが発生した区分|API失敗時のみ。validation errorのみ|
