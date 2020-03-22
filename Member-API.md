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
エラー時は未定。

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
エラー時は未定。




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
エラー時は未定。
