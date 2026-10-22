# 追加機能・各バージョン修正部
## AppleExtended-2.0.0
- fixRTMとの統合
## AppleExtended-2.1.0
- A/Dでのノッチ操作(cfgにて速度を変更可能)
- UP/DOWNでのレバーサ操作("操作設定"にてキーを変更可能)
- `/rtm <door,pan,speed> <value>` コマンド
- `/rtm drf` コマンド(自分が乗っている編成を削除する)
- mcDir/AppleLib/log/blockchange-xxx.log(ブロック設置,破壊時、player,pos,timeをログ出力する、MCTE,cfgにも対応)
- 一部ES6構文のサポート
## AppleExtended-2.1.1
- 台車がレールからズレるバグを修正
## AppleExtended-2.1.2
- テキストフィールドが表示されないバグを修正
## AppleExtended-2.2.0
- リプレイModとの互換ロジックを追加
- PackReloader
- Rail not found(その場で静止)
- `/rtm flySpeed <value>`
- cfg:ジョイント,ノッチ音のBool
## AppleExtended-2.3.0
- flyspeedコマンドをマルチプレイでも使えるように修正した(つもり)
- 車両設定画面内、車内放送,方向幕,カスタムボタンの一覧リスト表示をマウスホイールでのスクロールに対応
- 碍子モデルをShift+右クリックで変更できるように
- 碍子,踏切,照明,信号機モデル等のオフセット画面にx,z軸の角度設定,スケールを追加([KaizPatch X](https://github.com/Kai-Z-JP/KaizPatchX)より参考にさせていただきました)
- 台車の常時ロード
## AppleExtended-2.4.0
- 紫ハテナの削除ロジックを改善
- configにて踏切,走行音,警笛の聞こえる範囲を設定可能に
- ARTPEのスポーンロジックを大幅改善 ※Addedのみ
- 車両モデルをTileEntityでも配置できるように ※Addedのみ
- Chimeをキーで選択した際にその時のChime名も同時にチャットするように変更
- Chimeをキーで選択した際に設定されていないChimeの値に変更されChimeがnullにならないように変更
- 台車をShift+右クリック時にも車両選択画面が出るように変更
- レールの描画範囲を広げたつもりですよ、ﾊﾊﾊ
- 主に照明,碍子,ミニチュアモデルを所持した際にそれぞれのブロックがハイライトで表示される機能を追加
## AppleExtended-2.4.1
- soundScript等でのサウンドの音量を制御できない問題を修正
## AppleExtended-2.4.2
- ARTPEによる編成の呼び出しを外部からできるよう変更
- 車両の挙動を改善
- [KaizPatchX](https://github.com/Kai-Z-JP/KaizPatchX) よりRAM効率化をポート(したつもりです)
## AppleExtended-2.4.3
- ARTPEでの車両選択画面で気動車も選択できるように変更
- パックのロード処理を改善
## AppleExtended-2.4.4
- FPSの大幅な低下を修正
- 設置式車両モデルブロックの設置処理を改善
- 編成データの管理を改善
- 車両の描画が残るバグを修正
- GroovyによるScriptに対応
## AppleExtended-2.5.0
- 主にMacOSにおいてMCTEのimportボタンのウィンドウが2回目以降開かなくなり固まるバグを修正
- MCTEのブロック配置処理の速度を改善
- 電車内で立ち乗りができる機能を追加
- 車両の動作を修正（遅延バッファ方式で車両が動くようにした）
## AppleExtended-2.5.1
- W/S長押しでノッチ操作
- BlockTrainModelのYawが変更できないバグを修正
- BlockTrainModelをlangファイルに追加
- ブロックハイライト機能にBlockTrainModelを追加
- customIconTextureをKaizPatchXからポート
## AppleExtended-2.5.2
- マーカーのLINE1をZ軸で使用した際に固まることがある問題を修正
- サーバーサイドでクラッシュする問題を修正
## AppleExtended-2.5.3
- 車両が近くを通った際に視点追従が付与されてしまう問題を修正
- 車両が描画範囲外から内に入った際に連続的にリスポーンが発生する問題を修正
- 開発環境をForgeDevEnvに変更
- 開発環境にfixrtmのソースを含めるように変更
- 開発環境の依存関係をcurseMavenを使用するように変更
- GitHubActionsにて自動ビルドされるように変更
- KaizPatchXよりレールの端点自由化を移植
- KaizPatchXよりレールの自動分割を移植
- ポイント転換のApiを追加
## AppleExtended-2.5.4
- Ats-Aeの追加
- 自由端点のレールで正常に遷移できない問題を修正
- include 展開で '$' や '\' を含むスクリプトが壊れる問題を修正
- 台車2回クリックで自動連結する機能の追加(移植)
- オフセットのGuiを"適用"と"適用して閉じる"に分割(移植)
- レールをコピーして設置した際に逆になる問題を修正
- 踏切アンロード時にサウンドを停止するように
- パッケージを変更:jp.apple => jp.apple.appleextended