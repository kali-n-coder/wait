# 白龍祭 待ち時間ページ

GitHub Pagesで公開するための、待ち時間だけを表示する軽量ページです。

## 公開後のURL

```text
https://kali-n-coder.github.io/wait/
```

## Firebase設定

`firebase_config.sample.json` を参考に、GitHub ActionsのSecret `FIREBASE_WAIT_CONFIG_JSON` に次のようなJSONを入れてください。

```json
{"mode":"firebase-rtdb","databaseUrl":"https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com","path":"publicWaitTimes"}
```

Secretが未設定の場合はサンプルデータで表示されます。

## Firebase Realtime Databaseの読み取りルール例

```json
{
  "rules": {
    "publicWaitTimes": {
      ".read": true,
      ".write": false
    }
  }
}
```
