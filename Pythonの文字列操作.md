[startswith and endswith](https://zenn.dev/hovinci/articles/00474e67d9f3db)<br>
[json.load and loads, json.dump and dumps](https://note.com/meiburg/n/n4b27f6658fa0)<br>
[json.load and loads, json.dump and dumps](https://note.nkmk.me/python-json-load-dump/)<br>
[dictionary](https://techplay.jp/column/582)<br>
[if elif else](https://ai-inter1.com/python-if/)<br><br>
[Pythonの真偽値 True・False](https://www.tech-teacher.jp/blog/pythonstandard6_comparisonoperator/)<br>


```
flag1=False
flag2=True

if flag1 and flag2:
  print("True and True")
elif flag1 and not flag2:
  print("True and False")
elif not flag1 and flag2:
  print("False and True")
else:
  print("False and False")
```

```
flag1=False
flag2=True

if flag3 and flag4:
  print("True and True")
elif flag3 or flag4:
  print("True and False")
elif flag3 or flag4:
  print("False and True")
else:
  print("False and False")
```
[ifで条件分岐したリスト内包表記](https://ushitora.net/archives/3341)<br>
```
[式 for 任意の変数名 in イテラブルオブジェクト if 条件式]

式: 各要素に対して適用する処理（この結果がリストに入る）
for 変数 in イテラブル: 繰り返し処理の対象
if 条件: 必要に応じて要素を絞り込み（フィルタリング）

条件式がTrueとなるイテラブルオブジェクトの要素のみ式で評価され、その結果が要素となる新たなリストが返される。
Falseとなる要素は要素は無視される。

[item for item in data["other_parameter"] if item["name"] == target_name]
※条件に一致した要素そのものをリスト(item)に追加

```
[Pythonのnext()関数](https://qiita.com/yoshiringorilla/items/0ab888856d4e5372583b)
```
リスト、タプル、ディクショナリ形式の複数の要素を持ったデータ型といった「イテレータ」の要素を順番に取り出すことができます。

target_name = "Apple"
apple_info = next((item for item in data["other_parameter"] if item["name"] == target_name), None)
print(apple_info)

next() は最初に見つかった1件を返す。
該当するものがなければ None を返すので安全。
```
[if __name__ == "__main__":](https://www.python.digibeatrix.com/faq-tips/python-if-name-main-structure-guide/)<br>
「ライブラリとしても、スクリプトとしても使える設計」にするためのお約束です。これを付けておくと、他コードから安心して import でき、必要な時だけ実行入口として動かせます。

[VScode インデントの追加、削減の「Ctrl + ]」、「Ctrl + [」は複数行選択時にも有効なショートカットキー](https://1-notes.com/visual-studio-code-shortcut-key-add-or-reduce-indentation/)<br>
・インデントを深くする: 複数行を選択し、Tab キーを押す。
・インデントを浅くする: 複数行を選択し、Shift + Tab キーを押す。 


[名前にハイフンがある場合とない場合が混在していても、正しく数字を取り出せるように正規化]
```
import re

for router in skbs_server_routers:
     router_tmp = re.sub(r'(?<!-)(\d+)$', r'-\1', router)
     index = router_tmp.split('-')[-1]
```
* 全体の流れ
1. リストからホスト名（router）を1つずつ取り出します。
2. 正規表現 (re.sub) を使い、末尾の数字の前にハイフンがない場合のみ、強制的にハイフンを挿入します（フォーマットの統一）。
3. ハイフンで分割し、最後の要素（数字部分）を index として取得します。