L2間クロスチェーンメッセージングについて議論を深めることを意図したwiki
クロスチェーンメッセージングの最大用途である「TokenSwapを秒単位で行えること」が最終目標

## 案: Unified BridgeとShared Sequencerの合わせ技
・Shared Sequencerはトランザクションの順序づけだけ行う（実行しない）
・L2トークンの残高はオンチェーンデータから再構成されてオフチェーンで復元可能

## Depositフロー
1.ユーザAはUnifiedBridgeにOASをデポジット。このときVerseXタグを付与する
2.VerseXはDepoitを検知してユーザAの残高を更新

## L2間Token移転
1.ユーザAはOASをVerseXからVerseYに送金するメッセージを作る
2.メッセージがSequenceされる
3.VerseXはユーザAのOASを減算し、VerseYは加算する
　3.1 減算した結果、ユーザの残高がマイナスになったら、それを打ち消すメッセージを送る
4.VerseXとVerseYのレプリカも追従する
5.instant verify




### Unified Bridgeの利点
・L1を介さないことによる、高速化が期待できる
・L2間の残高振替だけ

