# branchを切ってからmergeするまでの流れ
- ローカルでのコマンド
```bash
git branch ブランチ名    #ブランチを作成
git branch             #ブランチを確認
git checkout ブランチ名  #ブランチに入る
#ファイルを作ったり書き換えたりする
git add -A
git commit -m "メッセージ"
git push origin ブランチ名
```
_**(注)ファイルを書き換えたりするときは,今いるブランチを必ずチェック!!**_
- githubのサイトに行ってPull requestsを作成する
- もう一人にレビューをお願いする
- レビューが終わってapproveされたらMerge pull requestを押してmasterにマージする

# ファイルの変更中にもう一人がmasterにマージした時
```bash
#自分のブランチの中で
git add -A
git commit -m "メッセージ" #コミットしておかないと他のブランチに移動できないから,コミットしておく
git checkout master
git pull origin master
git checkout ブランチ名
git merge master #マスターの内容をブランチに統合する
#コンフリクト(マージ前と後で衝突する部分)を書き直す
git add -A
git commit -m "メッセージ"
```

