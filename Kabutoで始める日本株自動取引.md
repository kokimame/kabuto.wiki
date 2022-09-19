kabutoはauカブコム証券が提供するkabu STATIONに依存します。kabu STATIONはWindowsのデスクトップアプリなので、Windowsマシンが必須です。botの開発やデプロイする環境はWindows以外にも対応可能です。開発環境がWindows出ない場合、LAN経由でWindowsマシンと通信します。

1. Windowsマシンを用意
2. auカブコム証券で口座開設（1営業日〜1週間以内で完了）

口座開設を待っている間、freqtradeの環境を用意する

3. kokimame/kabutoとkokimame/ccxt-kabutoを開発環境に用意する

時間があれば、上の2つのプロジェクトを用いてfreqtradeの動作確認をしましょう。すなわち、仮想通貨の自動取引をシミュレーション（資産を使わない）で行います。

4. Telegramのbotを作成する
5. Binanceで自動取引のシミュレーション (dry-run) をする

auカブコム証券で口座ができたら

6. kabu STATION APIのセットアップ（らくらく電子申請）
7. kabu STATIONを起動し、アプリのウィンドウにある </> が緑色に点灯していることを確認

開発環境がWindows出ない場合

8. nginxでリバースプロキシーを設定する
9. Windowsのファイアウォールの設定を更新する
10. 開発環境でccxt-kabutoが利用できることを確認する

戦略の実装からデプロイまで

11. 
