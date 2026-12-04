# sharoushi-library

社労士試験の受験生のための、AIのスキルです。公式の資料（試験センターの過去問、e-Gov の法令、厚生労働省の通達、白書と統計）だけを集めた勉強用の資料室を、自分のパソコンに作ります。資料室ができたら、そのフォルダでAIに質問すると、集めた資料を根拠に答えてくれます。

Claude Code と Codex で使えます。

## 用意するもの

- パソコン（Mac か Windows）とインターネット
- Claude Code か Codex。どちらも、使うには有料のプランが要ることがあります。どれを選べばいいかは、いつも使っているチャットのAIに相談してください
- ほかに要る道具（`curl`、`python3` など）は、AIが確かめて、足りなければ入れてよいか聞いてくれます。自分でコマンドを打つ必要はありません

作業の途中で、AIのアプリが「このコマンドを実行してよいか」と聞いてくることがあります。資料室を作る作業のためのものなので、許可して進めてかまいません。何をするものか気になったら、AIにそのまま聞いてください。

## 使い方

Claude Code か Codex に、こう頼んでください。

```
https://github.com/setoyama60jp/sharoushi-library のスキルを入れてください
```

入ったら、AIを開き直して、こう頼みます。

```
社労士の資料室を作ってください
```

分からないところは、AIが1つずつ聞いてくれます。

## このスキルを入れるAIへ

このリポジトリの中身を、次のフォルダにそのまま置いてください。`SKILL.md` がそのフォルダの直下に来るようにします。

| 使っているAI | 置き場所 |
|---|---|
| Claude Code | `~/.claude/skills/sharoushi-library/` |
| Codex | `~/.agents/skills/sharoushi-library/` |

- Windows では `~` は `C:\Users\<ユーザー名>` です
- git が使えるなら `git clone https://github.com/setoyama60jp/sharoushi-library.git <置き場所>` で置けます
- git が無ければ、https://github.com/setoyama60jp/sharoushi-library/archive/refs/heads/main.zip を取って展開し、中の `sharoushi-library-main` フォルダの中身を置き場所に移してください
- 置いたら、本人にAIを開き直してもらってください。開き直すとスキルが読み込まれます

## 消すとき

置き場所のフォルダ（`sharoushi-library`）を消せば、スキルは消えます。作った資料室はそのまま残り、資料室のフォルダでAIに質問すれば、これまでどおり答えてくれます。

## ライセンス

MIT です。直して配ってかまいません。
