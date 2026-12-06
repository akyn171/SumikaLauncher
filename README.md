# すみか Android ランチャー

Windows上でBliss OSのAndroid仮想端末を起動し、ホームとアプリのタブを切り替えるランチャーです。物理キーボード、テキストのコピー・貼り付け、画面サイズと音量の調整に対応します。

## ダウンロードと利用条件

GitHub Releasesの `SumikaLauncher-v0.1.0-candidate20-public1-win-x64.zip` を展開してください。表示バージョンは `0.1.0-candidate20-public1` です。配布ファイルに同梱した「AKYN_TOOLS_利用規約_v1.0.txt」を確認してご利用ください。Goランタイムについては同梱の「Go-LICENSE.txt」が適用されます。

## Windowsでの初回設定

1. Windows x64、.NET Framework 4.8、OpenGL対応GPU、Windowsハイパーバイザープラットフォーム（WHPX）を用意します。端末の初期設定は4コア・4 GiBです。Windows分を含めて空きメモリ6 GiB以上を用意してください。
2. ZIPを、書き込み可能な新しいローカルフォルダーに展開します。更新前は仮想端末を通常終了し、データのバックアップを取ってください。
3. [QEMUのWindows版配布元](https://qemu.weilnetz.de/w64/2026/)から `qemu-w64-setup-20260811.exe` を入手し、専用の場所へインストールします。そこから実行ファイル・DLL・shareを含むインストール先の一式を、下の図の位置へ配置してください。インストーラーのSHA-256は `f98a8aeb5f7fea9765b6dee28316c266cd179d80354a2fed8e50176f9a2e59f` です。
4. [Bliss OS公式プロジェクトの配布一覧](https://sourceforge.net/projects/blissos-x86/files/Official/BlissOS16/Gapps/Generic/)から下記の名前のISOを取得します。ISOのSHA-256は `17137711fb42236640ac6fe4421fcb3bd15710065fcf75c20807c018f42e3751` です。各配布元の利用条件に従ってください。

```text
Sumika/
  アプリ/SumikaLauncher.exe
  実行環境/
    QEMU-20260811/qemu-system-x86_64.exe
                  （同じ場所にQEMUのDLL・shareなどの一式）
    BlissOS-16.9.7/Bliss-v16.9.7-x86_64-OFFICIAL-gapps-20241011.iso
```

5. 「アプリ」の `SumikaLauncher.exe` を開きます。初回起動時、指定ISOから起動用ファイルを取り出し、`実行環境/BlissOS-16.9.7/device64/userdata.qcow2` に新しい空の端末を作ります。仮想ディスクの上限は64 GiBで、実ファイルの占有量は使い方に応じて増加します。EXEを前の候補版の実行環境や個人端末に重ねず、最初は専用フォルダーを使ってください。
6. Androidホームとアプリはタブで切り替えます。「…」からデバイス設定を開きます。終了は進行を保存してからウィンドウ右端の × を押し、端末が閉じるまで待ちます。端末終了後に展開先を丸ごと保管すると、ディスクと設定を一緒に戻せます。

端末を起動せずにQEMU実行ファイル・ISOの版とWHPXを確認したい場合は、SumikaフォルダーをPowerShellで開き、次を実行します。エラー時は理由と終了コード1、条件を満たす場合は終了コード0です。

```powershell
$result = Start-Process -FilePath ".\アプリ\SumikaLauncher.exe" -ArgumentList "--check-environment" -NoNewWindow -PassThru -Wait
$result.ExitCode
```

## 日本語入力

Windowsの日本語IMEによる入力バーを利用できます。Android側での日本語変換も使う場合は、[スミレ公式 v1.7.170](https://github.com/KazumaProject/JapaneseKeyboard/releases/tag/v1.7.170) の `app-liteFdroid-release.apk` を「アプリ」に配置し、端末起動後に「…」→「日本語入力」から選択します。APKのSHA-256は `6db24928bbbc9db4ac72471a9c8e3a7d09577e24394fee80346aa5df4f78c785` です。スミレを使わない場合は追加のAPKは不要です。

## 候補版について

Akynの候補20から一般配布向けに起動経路を変更し、通常の空の端末を使う構成にしました。Windows実機の隔離したデスクトップで、空の端末の初回起動とウィンドウからの通常終了を確認しています。QEMU、Bliss OS、外部のキーボードAPK、ゲーム、アカウントデータは各自で用意します。EXEは未署名です。Windowsの保護機能で実行が拒否された環境は未対応です。別PCでの表示・音声・日本語入力・個別アプリの互換性は未検証です。

[一般向け候補版のダウンロード](https://github.com/akyn171/SumikaLauncher/releases/tag/v0.1.0-candidate20-public1)
