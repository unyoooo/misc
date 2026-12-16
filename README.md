# 汎用ブラウザツール置き場

ブラウザだけで動く軽量ツールを集めたリポジトリ。外部ライブラリ・ビルド不要、HTML1枚で完結。

## 🛠 ツール一覧

| ツール | 概要 | 起動 |
|---|---|---|
| **キー入力イベントチェッカー** (`keyInputTest.html`) | キーボード・マウス・ホイール・ゲームパッド等の入力イベントを可視化・記録 | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/keyInputTest.html) |
| **テキストエンコード/デコード** (`textCodecTool.html`) | URLエンコード・Base64・Hex・コードポイントへ一括変換(UTF-8/Shift_JIS両対応)・自動判定デコード・文字インスペクタ・文字化けの再現と修復・ファイルの文字コード変換 | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/textCodecTool.html) |
| **単位変換ツール** (`unitConverter.html`) | inch⇔cm等の長さ・重さ(ポンド)・面積(坪/畳)・容量・温度・速度をリアルタイム連動変換。cm/inch対比ものさし・ディスプレイのインチ実寸図(比較機能付き)・電線の太さ(AWG⇔mm)も | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/unitConverter.html) |
| **人生の現在地** (`lifeRemaining.html`) | 生年月日から「食事・睡眠・散髪があと何回できるか」と残り時間をリアルタイム表示。学校・元号・ゲーム機/アーケード/ゲームソフト/漫画/IT史を重ねられる人生年表(学年表記・マイイベント追加対応)、大切な人とあと何回会えるか計算も | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/lifeRemaining.html) |
| **BLE心拍モニター** (`heartRateMonitor.html`) | BLE心拍センサーに接続して、リアルタイム表示、外部ウィンドウで簡易表示もできます。 | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/heartRateMonitor.html) |

### ⚡ 電子工作系

| ツール | 概要 | 起動 |
|---|---|---|
| **オームの法則：抵抗アニメーション** (`ohmGuide.html`) | V/I/Rの計算機・電流の流れアニメ(ショート時は爆発)・直列/並列/分圧回路・抵抗の定格(W)チェック | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/ohmGuide.html) |
| **ダイオード早見表** (`diodeGuide.html`) | ダイオードの種類・用途・入手しやすい型番・違いをまとめた早見表。LED抵抗値計算機・ESP32向け項目・用語解説つき | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/diodeGuide.html) |
| **理想ダイオードのしくみと使い方** (`idealDiodeGuide.html`) | 順/逆アニメ・実物との損失比較・MOSFET実装・専用IC(CH213K/XC8111)・ORing/電池バックアップ・ホットスワップとの違い | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/idealDiodeGuide.html) |
| **トランジスタ(BJT)の使い方** (`bjtGuide.html`) | 電流増幅・動作領域(遮断/活性/飽和)のアニメ・型番プリセット付きベース抵抗計算機(アニメ連動)・基本回路・定番型番・トラブルシューティング | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/bjtGuide.html) |
| **MOSFETの使い方** (`mosfetGuide.html`) | MOSFETの端子・N/P-ch・ロー/ハイサイド・省電力化・発熱計算機・ESP32向け注意点・トラブルシューティング | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/mosfetGuide.html) |
| **NE555タイマー早見表** (`ne555Guide.html`) | NE555の仕様・ピン配置・内部構造・3つの動作モード(非安定/単安定/双安定)・コンパレータ用途・周波数/時間の計算機(逆算・プリセット付き) | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/ne555Guide.html) |
| **LEDチカチカ回路** (`ledBlinkGuide.html`) | マルチバイブレータの作り方(トランジスタ/MOSFET/555/74HC14)・ホタル点滅・LEDチェイサー・点滅頻度の計算機(プリセット・早見表付き) | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/ledBlinkGuide.html) |
| **NFC 13.56MHz コイル共振計算機** (`nfcCoilCalc.html`) | NFCで電池レスLEDを光らせるLC共振タグの設計用。コイル直径・巻き数・線径・コンデンサから共振周波数をリアルタイム計算、13.56MHz一致判定・逆算C・定番レシピ・作り方ガイドつき | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/nfcCoilCalc.html) |
| **リチウム電源降圧設計シミュレータ** (`lipoPowerSim.html`) | MCP73831(リニア充電)＋TLV62569(同期整流降圧)で1セルLi-Poの電源を設計する。Rprogから充電電流・充電カーブ・IC発熱、R1/R2から出力電圧(E24最適組み合わせ探索つき)・リップル・ドロップアウト・ランタイムを計算。充電4フェーズの解説図・部品リスト(BOM)出力・保護回路の注意つき。(自作基板UU06の説明用) | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/lipoPowerSim.html) |
| **昇圧回路 設計シミュレータ** (`boostPowerSim.html`) | TPS61023(同期整流ブースト・0.5〜5.5V入力/最大3.7A)で電池より高い電圧を作る回路の設計用。R1/R2から出力電圧(E24最適組み合わせ探索・逆算計算機)、L/Coutからリップルとピーク電流、電流制限で取り出せる最大出力、効率・発熱(Tj)を計算。EN分圧による起動電圧設定とON/OFFスイッチ配線・CFFの要否判定・部品リスト(BOM)出力つき | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/boostPowerSim.html) |
| **充電しながら使える電源シミュレータ** (`powerPathSim.html`) | MP2636(パワーパス充電＋昇圧・最大3A)で「USB接続中は入力から給電しながら充電、抜いたら電池から昇圧」する電源を設計する。RISET/RILIM/ROLIM/R1R2をデータシートの式から計算(E24・E96近似)、入力電流の取り合い(負荷優先で充電が絞られる挙動)をグラフ化。充電カーブ・ランタイム・発熱、ステータスLEDとNTC温度窓の抵抗計算、電源スイッチの入れ方、保護回路(過放電は非対応)の解説つき | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/powerPathSim.html) |
| **電池の内部抵抗チェッカー** (`batteryIrCalc.html`) | マルチメータと手持ちの抵抗だけで電池のへたり具合を調べる。無負荷電圧と抵抗をつないだときの電圧の2つを入力すると、内部抵抗・劣化判定(新品目安との倍率)・測定誤差の範囲を計算。18650/21700/18500/LIR2032/Li-Po/ニッケル水素/アルカリなど16種類に対応し、電池と抵抗の定格に合わせた負荷抵抗の候補(セメント抵抗つき)を提案。使用時の電圧降下グラフ、用途別の「何に使えるか」一覧、残量の目安、複数の電池を比べる測定記録(CSV保存)つき | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/batteryIrCalc.html) |
| **激安マイコン/CH32V003 / V006 / V305について** (`ch32v003f4p6.html`) | WCHの32bit RISC-Vマイコン3機種(入門V003・強化版V006・高機能V305)の仕様比較表。得意/不得意、TSSOP-20のピンアサイン(V003とV006は同一配置)、消費電力とI/Oの電気的な上限、WCH-LinkEでの書き込み手順とハマりどころ、開発環境(PlatformIO/ch32fun)、自作ブレークアウト基板のピン割当、WCH新製品一覧つき | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/ch32v003f4p6.html) |
| **マイコン比較表** (`mcuCompare.html`) | ESP32・CH32・AVR(ATtiny/ATmega)・PIC・STM32・Raspberry Pi Pico(RP2040/RP2350)・nRF52840など38機種のスペックを横並びで比較。機種名を押して最大4機種を並べると、違う項目に印が付き、有利な値が色で分かる。CPU・メモリ・動作電圧・消費電流・GPIO・ADC・USB・無線・技適・開発環境・書き込み方法・パッケージ・代表的な開発ボード・1個売りの価格の目安を収録。Wi-Fi/USB/5V動作/DIP品/Arduino対応/1.8V動作など16種類の機能で絞り込み、一覧表は見出しで並べ替え。ESP系はフラッシュ・PSRAM違いの品種(N16R8など)の一覧と型番の読み方つき。DIP・SOP・QFN・モジュールなどパッケージの図解と大きさ比べ、出典リンクつき | [起動](https://htmlpreview.github.io/?https://github.com/unyoooo/misc/blob/master/mcuCompare.html) |

---

## ライセンス

MIT  
@unyoooo