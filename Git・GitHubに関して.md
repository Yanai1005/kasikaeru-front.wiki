# Git・GitHubの決め事
## ブランチの命名規則
- develop/自分の名前/自分が担当するissue番号   
例） develop/yanai/issue5    

## コミットメッセージ
1.何をしたかを書く
* add  機能追加
* modify  機能修正
* wip  わからない場合

2.issue番号を書く  
自分が担当しているissue番号を書く  

3.変更した内容の概要を書く  
コミットメッセージの例  
```bash
[add] #6 ⚪︎⚪︎を実装
```
PRする先は必ずreleaseブランチにすること

![image](https://github.com/user-attachments/assets/1e6f5615-49ab-46f2-8f28-f6b0e90aff31)

### リモート先のブランチを取得
```
git fetch origin
git checkout release
```