# FaceCensus｜両面チップの棚卸し

[配布ZIPをダウンロード](./FaceCensus-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

English（配布ZIP内: `README.en.md`） · 一次資料・計算・検証（配布ZIP内: `docs/evidence.md`） · [MIT](LICENSE)

ボードゲーム試作で、出航にも夜市にも4個のアイコンが必要。箱には両面チップが4枚なのに、どちらの盤面も作れません。「表：潮／裏：帆」のチップは、潮と帆を同時には見せられないからです。

**まず 架空の港の作業票（配布ZIP内: `examples/harbor.html`） を開いてください。** 片面ずつ別の専用チップを追加する代わりに「帆／貝」1枚を追加すると、出航では帆、夜市では貝として使えます。作業票は各場面で出す表・裏・使わない数まで示します。

## 自分の試作を調べる
ZIPをすべて展開し、READMEと同じ場所で実行（Python 3.10以降、外部ライブラリ・ネット接続不要）。Windowsでは `python3` の代わりに `py -3` が使えます。日本語のHTML/JSONをファイルに保存する場合、UTF-8出力とUTF-8対応の端末を使ってください。Windowsでシェルの文字コード変換を避けるには、後述のPythonコマンドで直接保存できます。

1. `examples/harbor.json` をコピーして編集します。`symbols` は記号、`stock` はチップのデザイン別の表・裏・現在枚数・追加可能か。`cases` の `need` は1場面で同時に必要な数。書かなかった記号は0。現在0枚の候補デザインも登録できます。
2. `python3 facecensus.py examples/harbor.json` で結果を表示します。`current_shortage` は、合わせて数える必要がある記号と、それらを出せる実物の枚数。表裏の合計ではありません。
3. 自作のJSONに置き換えて `python3 -X utf8 facecensus.py --html examples/harbor.json > my-sheet.html`。結果はブラウザーで開き、そのまま印刷できます。既存ファイルへのリダイレクトは上書きするので、新しい名前を使ってください。シェルの出力変換を避ける保存方法（同じフォルダーで、新しい出力名を指定）：
   `python3 -X utf8 -c "from pathlib import Path; import json,facecensus as f; d=json.loads(Path('examples/harbor.json').read_text(encoding='utf-8-sig')); open('new-sheet.html','x',encoding='utf-8').write(f.sheet(d,f.solve(d)))"`

## 読み方と限界
- `ready`：すべての登録場面を同じ在庫で、別々に準備できます。表示するのは追加枚数が最少の一案です。同じ最少枚数なら入力順による一案を返します。
- `over-limit`：追加上限以内では解けません。設定した上限より先の正確な枚数は未計算です。`unfillable`：現在の追加候補を何枚印刷しても、少なくとも一つの不足記号集合を補えません。
- 操作できるのは各場面をゼロから準備するときだけ。前の場面の盤上配置を維持する・手札の裏面を隠す・途中でめくって状態を変える・各駒の固有名や模様向きを守る・版面への節付け・費用の最小化には対応していません。
- 記号1–7種、チップ1–9型（現在数0–32枚／型）、場面1–24、必要数0–40枚／記号／場面、追加上限0–7枚。入力は64 KiB以下のUTF-8 JSON。作例は架空。顧客や製造現場での検証は未実施です。
