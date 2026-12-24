# SocketHarbor｜3D装飾モジュールの接続姿勢を揃える

[配布ZIPをダウンロード](./SocketHarbor-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 実Blender比較PDF（配布ZIP内: `examples/proof.pdf`） · 環状配置の検討票（配布ZIP内: `examples/ring-result/review.html`） · 方式と検証（配布ZIP内: `METHODS.md`） · [MIT](LICENSE)

ゲームの装飾ブロックや展示用モジュールを組むとき、ソケットの位置だけ合わせても、向きが逆だったり、回転がひねられていたり、他の小物と重なったりすることがあります。SocketHarborは作者が指定した整数移動・直交回転の候補から、**ソケット位置の一致・法線反対・上方向一致・明示箱の正体積重複禁止**を同時に満たす案を選び、姿勢変更モジュール数を最少化します。

## 合成例

ZIP展開後、実描画比較PDFか階層票を開いてください。

- 環状4モジュール（配布ZIP内: `examples/ring-result/review.html`）：12組合せ中1成立、2姿勢変更。位置と法線が合うのに上方向が反対の候補を除外して、4接続を揃えます。実Blender（配布ZIP内: `examples/ring-native/assembly.blend`）
- 箱の重複（配布ZIP内: `examples/collision-result/review.html`）：現在の重複を避けて1移動、接触は許可。実Blender（配布ZIP内: `examples/collision-native/assembly.blend`）
- 全体矛盾（配布ZIP内: `examples/cycle-result/review.html`）：各2モジュールの候補は成立するが、3組の接続すべてが同時成立しない例。

## 自分のモジュールで試す

Python 3.10+ 標準ライブラリのみ、出力先は新規フォルダ。

```sh
python3 socket_harbor.py examples/ring.json my_review
```

- modules: 1～10個、id、boxes（局所整数箱 [xmin,ymin,zmin,xmax,ymax,zmax]、0～8個）、sockets（idとp/normal/up、pは局所整数位置、normal/upは互いに直交する±x,y,z）、current（現姿勢ID）、options（1～5候補）。
- options: id、axes（局所X,Y,Zの世界における方向、正しい右手直交基底）、t（整数移動）、cost。座標値-200～200、費用0～1000、候補の組合せは最大10万。
- joins: [[モジュールA,ソケットA],[モジュールB,ソケットB]]、各ソケットは1接続まで。最大24接続。
- allow_overlap: 意図的に箱が重なることを許可するモジュール名の組。指定のないモジュール間はすべての箱について正体積重複禁止。面・辺・点の接触は許可。

目的順は現姿勢からの変更数、費用合計、ID辞書順。出力report.json、review.svg、review.html。成立時は世界ソケット位置と箱を記録。終了コード0成立、2不成立、1入力/処理エラー。既存のBlenderモデルを解析しない手入力の設計票。native生成はtests/check_blender.pyで再現できます。

## 検証と制限

独立NumPy同次行列・整数単位セル占有オラクル280件・4,363割当（167成立、113不成立）、4試験。実Blender 4.3.2のボックス頂点・親変換・ソケットEmptyを保存して再開封し、世界成分252・4接続・7箱組を照合。最大成分誤差2.38e−7。接触相当の浮動小数点上の微小重なり3.58e−7を測定し、実アプリ照合のみ1e−6許容（整数モデルは厳密）。実レンダーを掲載。

軸平行箱と24種類の正回転、整数座標の離散候補のみ。ソケットの記録は作者の意図であり、任意形状の接触・すきま・強度・支持・製造誤差・安全・ゲーム物理を保証しません。物理設計用ではなく仮想装飾物の候補確認です。全体形状が最適という主張ではありません。
