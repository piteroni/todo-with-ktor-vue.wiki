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

## フロントエンドの実装方針

- スタイルはコンポーネントに閉じること、かつ基本はUtility-First
- セレクタ名はスタイルはケバブケース、テスト時などに使用する埋め込みのセレクタはキャメルケース

## フロントエンドのDI方針

- DIはVuexとかAPIとか色々混ざって密接
- なので極力、VuexはContext型でbindする、サービスは抽象でbindするなど
- そしてせっかく抽象化してもbind時に具象クラスをbindして、コンポーネントからそれが見えてしまうと循環参照になる
- なのでdi containerはまず空でbindして、例外を発生させるようにする
- 実装時には具象クラスをbindするようにし、テスト時はmockをbindするようにする

## Httpテスト

- テストファイル名は対象API論理名 + Spec
- APIの返り値、副作用を検証する
- routingとcontrollerをテストする感覚で、まぁ主にControllerの振る舞い
- controllerのテストは下位のモジュールの振る舞いを知っている必要があって、振る舞いを一つ取り出してテストする

## メモ

開発の終わりにはformat + lint + test + coverage reportをしよう  
mainコンポーネントに属するもの、Controllerなどは下位のモジュールをモック化する  
なお、モック化したものは必ず呼び出し（ものによっては引数や回数を）を検証し、他のテストに影響が出ないように解除をする
Repository Patternは使わない、一旦比較的慣れてるActive RecordsでDBアクセスを書いて、Repository Patternでどうかくかを意識するようにする