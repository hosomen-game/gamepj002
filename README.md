# のんびり迷子（試作）

動物の家族を育て、迷子や草食の群れを仲間に連れて歩くゲームの試作版です。Anymal ～イヌまみれ～ の次の作品として作っています。

- 遊ぶ: https://hosomen-game.github.io/gamepj002/
- 1マスだけの試作です。タイトルで「ほそめん版（旧版の保存）」と「Fable版」を選べます
- 進み具合はブラウザに保存されます
- Fable版は、家の名前・種類・色・段階だけを Firebase（Firestore）に登録し、ほかの人の家が「お隣さん」として建ちます

## ファイル
- `index.html` … ゲーム本体（これ1つで動きます）
- `firestore.rules` … Firestore のルール（Anymal のランキングと共用）
