[startswith and endswith](https://zenn.dev/hovinci/articles/00474e67d9f3db)<br>
[json.load and loads, json.dump and dumps](https://note.com/meiburg/n/n4b27f6658fa0)<br>
[json.load and loads, json.dump and dumps](https://note.nkmk.me/python-json-load-dump/)<br>
[dictionary](https://techplay.jp/column/582)<br>
[if elif else](https://ai-inter1.com/python-if/)<br>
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

