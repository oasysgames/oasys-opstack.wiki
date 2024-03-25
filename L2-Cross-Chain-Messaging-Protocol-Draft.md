L2間クロスチェーンメッセージングについて議論を深めることを意図したwiki
クロスチェーンメッセージングの最大用途である「TokenSwapを秒単位で行えること」が最終目標

## 案: Unified BridgeとShared Sequencerの合わせ技
- Shared Sequencerはトランザクションの順序づけだけ行う（実行しない）
- L2トークンの残高はオンチェーンデータから再構成されてオフチェーンで復元可能

## Depositのフロー
1. ユーザAはUnifiedBridgeにOASをデポジット。このときVerseXタグを付与する
2. VerseXはDepoitを検知してユーザAの残高を更新

## L2間Token移転
1. ユーザAはOASをVerseXからVerseYに送金するメッセージを作る
2. メッセージがSequenceされる
3. VerseXはユーザAのOASを減算し、VerseYは加算する
   - 減算した結果、ユーザの残高がマイナスになったら、VerseXは打ち消すメッセージを送る
   - VerseY側が加算するタイミングは自由。VerseXの確定を待つ（1分）or 確定を待たずOptimisticに処理する

## Withdrawのフロー
1. ユーザAはOASをVerseYから引き出す。
2. メッセージがSequenceされる
3. VerseYでユーザAのOASを減算する
4. ValidatorはDepositとL2間メッセージからVerseYの総OASを復元する
5. 総OAS以上の引き出しがあった場合、instant verifyを実施しない
