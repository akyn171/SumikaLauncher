# すみか Android ランチャー

WindowsでBliss OSのAndroid端末を起動し、ホームとゲームをタブで切り替えられるランチャーです。画面サイズ・音量の調整、物理キーボード、日本語入力、コピーと貼り付けに対応します。

## ダウンロード

[GitHub Releases](https://github.com/akyn171/SumikaLauncher/releases) で新規端末向けの公開候補を選び、Windows x64用ZIPをダウンロードしてください。版ごとの変更点・検証結果・SHA-256は各リリースにあります。ソースコードは同じリリースのソースZIPで取得できます。

## 初めて使うとき

1. Windows x64で「Windows ハイパーバイザー プラットフォーム」を有効にし、64ビット版7-Zipを用意します。初期設定はCPU 4コア、端末用メモリ4 GiBです。Windows分を含め、起動前に6 GiB以上のメモリを空けてください。
2. ZIPを新しいフォルダーにすべて展開し、同梱の「はじめに.txt」と利用規約を確認してください。`SumikaLauncher.exe` を開くと初回準備の案内が表示されます。
3. 同梱ガイドで指定されたQEMU・Bliss OS・Mesaを各配布元から取得します。指定のファイルをEXEの横の「準備素材」に置き、再度EXEを開いてください。端末が起動したら「ホーム」タブでAndroidの操作を始められます。

既存の端末を更新するときは右上の×で通常終了し、旧版フォルダー一式をバックアップしてください。引き継げる版と「実行環境」のコピー手順は、取得した版のガイドに記載しています。日本語の変換入力用キーボード「スミレ」は任意です。[スミレ配布元](https://github.com/KazumaProject/JapaneseKeyboard/releases/tag/v1.7.170)

利用条件と第三者ライセンスは配布ZIPに同梱しています。動作報告には、お使いのすみかの版、Windowsの版、症状を添えてください。[不具合報告・相談](https://github.com/akyn171/SumikaLauncher/issues)
