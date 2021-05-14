## 概要

todo-with-ktor-vueは[ktor](https://ktor.io/)を勉強するために作成したリポジトリで、開発環境で動くtodoアプリがコンセプト。

## アーキテクチャ

- MVC + UseCase層 + Domain層

## 仕様書

- ICONIXをベースにアプリの仕様書は残すつもり
- なおBDDはしない

## 単体/結合テスト

- テストファイル名は対象クラス名 + Spek
- 関数の返り値、副作用を検証する
- テスト対象は主にロジックなど、authやpersistenceのパッケージに含まれるものはロジックではないのでテストしない

## Httpテスト

- テストファイル名は対象API論理名 + Test
- APIの返り値、副作用を検証する
- routingとcontrollerをテストする感覚で

## メモ

開発の終わりにはformat + lint + test + coverage reportをしよう  
mainコンポーネントに属するもの、Controllerなどは下位のモジュールをモック化する  
なお、モック化したものは必ず呼び出し（ものによっては引数や回数を）を検証し、他のテストに影響が出ないように解除をする