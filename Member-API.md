## /member/create
参加者の登録を行う

### リクエスト
`POST http://hogehoge.hoge/member/create`

### パラメータ
|パラメータ名|説明|例|
|-|-|-|
|id|イベントID||
|rev|リビジョン番号||
|memberName|参加者名||
|memberComment|参加者コメント||
|dayN|候補日に対して、候補なし("None"),○("OK"),△("UnKnown"),×("NG")を指定する.N=0以上の整数.候補日の数だけ指定する||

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
||Empty id|idの指定が空である||
||missing|指定されたidは存在しない||
|value||エラーになったパラメータ(param)の値|API失敗時のみ。validation errorのみ|
|param||エラーになったパラメータ名|API失敗時のみ。validation errorのみ|
|location||エラーが発生した区分|API失敗時のみ。validation errorのみ|

## /member/update
参加者の更新を行う

### リクエスト
`POST http://hogehoge.hoge/member/update`

### パラメータ
|パラメータ名|説明|例|
|-|-|-|
|id|イベントID|id123|
|rev|リビジョン番号|rev123|
|memberId|メンバーID|member0|
|memberName|参加者名|やはぎ|
|memberComment|参加者コメント|楽しみにしてます|
|dayN|候補日に対して、候補なし("None"),○("OK"),△("UnKnown"),×("NG")を指定する.N=0以上の整数.候補日の数だけ指定する||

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
||Empty id|idの指定が空である||
||missing|指定されたidは存在しない||
||memberId does not exist|指定されたmemberIdが存在しない||
|value||エラーになったパラメータ(param)の値|API失敗時のみ。validation errorのみ|
|param||エラーになったパラメータ名|API失敗時のみ。validation errorのみ|
|location||エラーが発生した区分|API失敗時のみ。validation errorのみ|


## /member/delete
参加者の削除を行う

### リクエスト
`POST http://hogehoge.hoge/member/delete`

### パラメータ
|パラメータ名|説明|例|
|-|-|-|
|id|イベントID.||
|rev|イベントのリビジョン||
|memberId|参加者ID|member0|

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
||Empty id|idの指定が空である||
||missing|指定されたidは存在しない||
||memberId does not exist|指定されたmemberIdが存在しない||
|value||エラーになったパラメータ(param)の値|API失敗時のみ。validation errorのみ|
|param||エラーになったパラメータ名|API失敗時のみ。validation errorのみ|
|location||エラーが発生した区分|API失敗時のみ。validation errorのみ|

