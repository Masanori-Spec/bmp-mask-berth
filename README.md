# BmpMaskBerth 1.0 | 32-bit BMPの独立色レーン互換化

[配布ZIP](./BmpMaskBerth-v1.0.zip) · English（配布ZIP内: README.en.md） · 技術証拠・一次資料（配布ZIP内: docs/evidence.md） · [MIT](LICENSE)

ある32-bit BMPを開けるソフトが別のビューアでは「Unsupported BMP bitfields layout」。RGBAの各成分が8bitずつであっても、4バイトの並び・マスクの違いが原因になることがあります。

BmpMaskBerthは、**既存BI_BITFIELDS BMPのR/G/B/Aまたは未使用Xが4つの独立8bitレーンにある場合に限り、マスクと画素バイトの並びを標準BGRA/BGRXへ可逆変換**するオフラインCLIです。8bit整数値、明示アルファ、未使用X、元の行方向と残りヘッダ全部を保持します。RGBAの数値計算、色量子化、アルファ推測、再描画、色空間変換はしません。

全順列のネイティブ検証とX誤解釈事例（配布ZIP内: examples/mask-proof.png）

## 1分で試す

Python 3.10以上。CLIは標準ライブラリのみ。通信・登録・課金なし。

~~~sh
python3 bmp_mask.py inspect examples/A-01-RGAB.source.bmp --report before.json
python3 bmp_mask.py normalize examples/A-01-RGAB.source.bmp compatible.bmp --report result.json
~~~

- `BYTE_PASS`：元マスク/レーンと変換候補を読み直し、**逆置換で元ファイルの全バイトを完全復元**。個々のファイルが任意アプリで表示可能であるとの認定ではありません
- `UNCHANGED`：既に標準並び。指定した別名パスへ同一バイトを書き出し
- `HOLD`（終了2）：マスク競合、未対応形式、構造不明、指定ターゲットの既知制約。候補なし、理由レシートのみ

入力/出力/レシートは別の新規パスへ。既存ファイルを上書きしません。

### ターゲットの選択

既定 `--target desktop` はPillow/ImageMagickで実測した標準並びです。GIMPでも抽出サンプルを検証。実行時に個々の入力をネイティブアプリで試す機能ではありません。

`--target godot` はGodot 4.8実測から追加の保守的条件を適用します。負の高さ（top-down）をHOLD。明示アルファなしの場合、Xが全255のV4/V5以外はHOLD（INFOHEADERのX全255は単独で未検証のため範囲外）。Xは元データであり、透明度を作るための値ではありません。互換のためにXを255で塗りつぶすことはしません。

## 実測結果

合成91件（全24レーン順を明示A/V4-V5未使用X/INFOHEADER未使用Xの3群、追加境界例6、不正例13）：

- 78 desktop PASS、13構造HOLD。**Pillow13.0.0では入力11/78のみ正解、標準化後78/78**（67件の非対応解消）。ImageMagick7.1.1-43は元/候補すべてRGBA完全一致。各5,930画素を独立RGBA期待値と照合
- GIMP3.0.4の抽出24例、元/候補の1,772画素全一致
- **Godot4.8は対応別**。負高39件で元/候補ともロード非対応。正高かつ未使用Xが混在する24件では標準候補のRGBは全画素一致する一方、アルファが1,848画素不一致。候補の実RGBAハッシュとXをアルファに読み替えた独立データが24/24件一致。正高かつ明示Aの14件およびX全255の1件は計1,155画素完全一致（15件）。
- 78件の候補は23,720レーンバイト保持、未使用X3,850B保持。透明度ありの全0や全255、非正方、top-down/bottom-up、1×1、Windows/sRGB色空間指定などを含みます。

独立1200ケース：602置換、30不変、568 HOLD、全24置換順。399,814画素、全1,599,256レーンバイト・未使用X205,483Bを逆置換/独立ビットマスク計算で保持。

画像の意味を変えずにレーンを交換することと、全ソフトで表示が同じになることは別です。GodotのX誤解釈の例を明示し、該当するターゲットで候補を認定しません。desktop候補としてのビット保存は成立しています。

## 対応範囲

単体Windows BMP、32-bit BI_BITFIELDS（compression=3）、BITMAPINFOHEADER 40B（RGB3 masks、αなし）/V4 108B/V5 124B（明示RGB、αあり/なし）。各マスクが4byte内の完全で独立した8bitレーンであること、幅と高さは各4096px以下、ファイル64MiB以下、負高可。固定sRGB/Windows色空間、埋め込み/リンクICCなし。残りのヘッダは保持。色表、未知のギャップ/末尾、非ゼロ予約領域、対応外色空間/プロファイル、BI_RGB（暗黙アルファ）、非8bit、16/24bit、その他圧縮方式、ICO内DIBなどは保留。V5既知intentのみ。これはBMP全仕様ではなく、可逆8bitレーン変更の限定プロファイルです。

Xは未使用バイトのまま厳密に保持します。A=0の隠れたRGBも保護。ICC色変換、プリマルチプライ済み画像の変換、GPUサンプリング、安全性認証、任意ソフトの相互運用までは保証しません。

## 再現

~~~sh
python3 -B tests/oracle.py
python3 -B tests/test_cli.py
python3 -B tests/native.py new-native-results
python3 -B tests/test_evidence.py new-native-results
python3 -B tests/visual.py new-native-results
~~~

オラクルは標準Pythonのみ。実測/図にはPillow、実アプリ検証ではImageMagick、Godot CLI、GIMP consoleを使用。全て合成パターン、外部画像・音声なし。各結果JSONの証拠と色比較図を同梱しています。
