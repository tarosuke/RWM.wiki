描画制御が役目。属する抽象クラスはDisplay、View、Headtrackerなど。

<p>最初に作られるのはDisplayの子クラス。DisplayがViewのファクトリ(View::New)を呼び、View::Newが各子クラスのファクトリを使ってハードウェアをチェックして適切なクラスを選択してnewして返すことで各種VRHMDに対応する。</p>