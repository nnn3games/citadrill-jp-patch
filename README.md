# CitaDrill 非公式日本語化パッチ

- 公式ストア： [CitaDrill（GOG）](https://www.gog.com/game/citadrill)
- 制作者： [nnn3games](https://nnn3games.github.io/)
- 実際に使用した動画： [YouTube](https://youtu.be/Aq-aR7SO0o4)

## ダウンロード

- **[citadrill_jp_full_v2.zip をダウンロード](https://github.com/nnn3games/citadrill-jp-patch/releases/latest/download/citadrill_jp_full_v2.zip)**（必須1：文字列パッチ）
- **[citadrill_jp_dialogue_full.zip をダウンロード](https://github.com/nnn3games/citadrill-jp-patch/releases/latest/download/citadrill_jp_dialogue_full.zip)**（必須2：会話文パッチ）
- **[citadrill_jp_menupatch_v2.zip をダウンロード](https://github.com/nnn3games/citadrill-jp-patch/releases/latest/download/citadrill_jp_menupatch_v2.zip)**（任意：タイトルメニューパッチ）

過去の版やファイルの詳細は [Releases のページ](https://github.com/nnn3games/citadrill-jp-patch/releases/latest) をどうぞ。

ゲーム「CitaDrill」（GOG版）を日本語で遊ぶための非公式ファン翻訳パッチです。
仕組み上、ゲーム内の言語設定で「中文（中国語）」を選ぶと日本語が表示されます（言語名の表示だけは「中文」のままです）。

※「GOG版」と明記しているのは、このパッチが GOG 版のビルドに合わせて作られ、動作確認も GOG 版で行っているためです。他のストア（Steam など）のビルドではファイル構成が異なる場合があり、そのまま適用できるかは未検証です。

パッチは3点あります。**1と2が必須**、3は任意です。

| # | パッチ | 必須？ | 内容 |
|---|---|---|---|
| 1 | 文字列パッチ v2（citadrill_jp_full_v2.zip） | 必須 | UIなど全36テーブル・1,369件のテキスト |
| 2 | 会話文パッチ（citadrill_jp_dialogue_full.zip） | 必須（物語を日本語で読むなら） | 全81会話・4,474件の会話文と話者名25件 |
| 3 | タイトルメニューパッチ v2（citadrill_jp_menupatch_v2.zip） | 任意 | タイトル画面のボタン画像（開始／実績／設定／終了） |

---

## 1. 文字列パッチ v2（必須）

中身は2ファイルです（日本語テキスト本体の bundle ファイルと、catalog.bin）。

1. ゲームを終了しておきます。
2. ゲームのインストールフォルダの中の `StreamingAssets\aa` フォルダを開きます。
3. 初めて導入する場合は、まずバックアップを取ります。
   - `StreamingAssets\aa\catalog.bin` をコピーして、名前を `catalog.bin.bak` に変えておきます。
   - `StreamingAssets\aa\StandaloneWindows64` フォルダの中にある `localization-string-tables-chinese(simplified)(zh-hans)_assets_all.bundle` も、同じようにコピーして `.bak` を付けておきます。
4. zip を解凍し、中の2ファイルを上書きコピーします。
   - bundle ファイル → `StreamingAssets\aa\StandaloneWindows64` フォルダへ
   - catalog.bin → `StreamingAssets\aa` フォルダへ
5. ゲームを起動し、設定の言語で「中文」を選びます。画面のテキストが日本語になっていれば成功です。

**元に戻す：** 手順3で作った .bak ファイルを元の名前に戻し、言語を英語などに戻します。

## 2. 会話文パッチ（必須）

1. ゲームを終了しておきます。
2. zip を解凍し、中身の5ファイルすべてを、ゲームの `CitaDrill_Data` フォルダ（data.unity3d がある場所）に入れます。
3. `citadrill_dialogue_full.bat` を**ダブルクリック**します。
4. 「会話文日本語化パッチの適用が完了しました！」と表示されれば成功です。
5. ゲームを起動し、設定で言語を「中文」にすると、会話文と話者名が日本語になります。

**元に戻す：** `citadrill_dialogue_full_restore.bat` をダブルクリックします（初回適用時に `data.unity3d.bak` が自動で作られます）。
注意：バックアップがメニューパッチより前に作られたものだと、復元するとメニューパッチも一緒に外れます。その場合はメニューパッチをもう一度適用してください。文字列パッチは復元の影響を受けません。

## 3. タイトルメニューパッチ v2（任意）

タイトル画面のボタンは言語ごとの画像だったため、文字列パッチだけでは中国語のまま残ります。このパッチはその画像を日本語（開始／実績／設定／終了）に差し替えます。タイトル画面だけの見た目の話なので、付けなくてもゲーム内容には影響しません。

1. zip を解凍し、中身をゲームの `CitaDrill_Data` フォルダ（data.unity3d がある場所）に入れます。
2. `citadrill_menupatch.bat` を**ダブルクリック**します。「パッチ v2 の適用が完了しました！」と表示されれば成功です。
3. ゲームを起動し、言語を「中文」に設定すると、タイトルメニューのボタンが日本語で表示されます。

**元に戻す：** `citadrill_menupatch_restore.bat` をダブルクリックします。
（適用前にファイルの照合を行い、想定と違うバージョンには自動で中止する仕組みです。二重適用も自動で検出されます。）

---

## クレジット表記

**「CitaDrill 非公式日本語化パッチ（ファン翻訳）」**

動画や配信で使う場合は、この表記で紹介してもらえると助かります。

## 注意事項・既知の仕様

- ゲームのアップデートが入ると、パッチの対象ファイルが公式ファイルで上書きされ、日本語化が外れます。その場合は適用し直してください（会話文パッチは、想定と違う内容だった場合、安全のため自動で中止します）。
- ゲーム本体のアップデートで使えなくなった場合も、修正版を出すかどうかは未定です。あらかじめご了承ください。
- セーブデータには影響しません。
- 言語メニューの表示は「中文」のままです（中身は日本語です）。
- マニュアル（チュートリアルページ）の本文は英語のままです。これはゲーム側の仕様で、言語設定にかかわらず英語が表示される作りになっています（公式の中国語訳も表示されない状態です）。データ側で直す方法は英語そのものを置き換えるしかなく、他の言語で遊ぶ方に影響が出るため、あえて残しています。
- `[REDACTED]`（黒塗り表現）は、他言語版でも英語のままの演出なのでそのままにしています。
- 開発者用のプレースホルダ文字列（PH_ で始まるもの等）は原文のままです。通常のプレイでは表示されません。
