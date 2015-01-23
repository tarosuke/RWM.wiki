### wOCE(codename RWM) - A case of virtual-existence by bringing real computers into the virtual world.
# What it will be
- A computing environment.
- A communication tool on virtual world.

Project has moved to [here](https://bitbucket.org/tarosuke/wodm).

***
仮想世界に現実のコンピュータを持ち込むことで仮想世界でコンピュータを使えるようにしてリアルワールドにさよならしてしまおうというプロジェクト。類似コンセプトのプロジェクトはあるが、あっちは画面をそのまま持ち込んでいるが本プロジェクトでは窓単位で持ち込むという違いがある。

- バーチャルイグジステンスの実装。
- wOCE用フレームワークを使ったアプリを仮想空間上へ出現させることでコンピュータを「あっち」へ持ち込む。
- Xのwindow managerを実装して下位互換性を確保することでXの窓も「あっち」へ持ち込む。
- プライマリな画面としてOculus Riftを想定している
<p>他のVRHMDも順次使えるようにしていきたいが普通の画面はサポートしたところで実用的ではないだろう。というのはVRHMDの高くはない解像度で広い領域を使えるように設計していたらヘッドトラックなしでは使い物にならないものになったから。よって普通の画面はサポートしない。描画領域広いと処理重いし。</p>

このプロジェクトは [こちら](https://bitbucket.org/tarosuke/wodm) に移動しました。

***
Real window appears!
![表示されている窓っぽいものは本物のXの窓](http://fbcdn-sphotos-b-a.akamaihd.net/hphotos-ak-prn2/1093804_375413499253294_714008017_o.jpg)

[動画は埋め込めないのでこの先に(and there're screencasts)](http://www.youtube.com/channel/UCdhs_1SueR1cF9ca_jK1mlg/videos)