このチュートリアルでは、非常にシンプルなカスタムマップを作成し、modの配布の準備を整える方法について説明します。

このページでは、すでに [Everest :link:](https://everestapi.github.io) をセットアップ済みであることを前提としています。

# 目次:

<details>
<summary>クリックして目次を展開</summary>

*    [必要なソフトウェア](#必要なソフトウェア)
*    [Modのセットアップ](#modのセットアップ)
*    [Lönnのセットアップ](#Lönnのセットアップ)
*    [マップの作成](#マップの作成)
*    [マップの保存](#マップの保存)
*    [マップのプレイ](#マップのプレイ)
*    [部屋の追加](#部屋の追加)
*    [名前の変更](#名前の変更)
*    [Modのパッケージ化](#Modのパッケージ化)
*    [ヒントとテクニック](#ヒントとテクニック)

</details>

# 必要なソフトウェア
[Lönn :link:](https://github.com/CelestialCartographers/Loenn) を [Olympus :link:](https://everestapi.github.io/#installing-everest) を通じてインストールするか、最新の [GitHubリリース :link:](https://github.com/CelestialCartographers/Loenn/releases) をダウンロードして解凍してください。

# Modのセットアップ
[Modセットアップチュートリアル](Mod-Setup)に従って、Modをセットアップしてください。

Modフォルダー内に次のフォルダーを作成してください。 `Maps` フォルダーは `everest.yaml` ファイルと同じ階層に配置されているべきです:
```
Celeste
- Mods
  - MyExampleMod
    - Maps
      - MyName
        - MyExampleMod
```

# Lönnのセットアップ
Lönnを起動し、Celesteのインストールフォルダー内の `Celeste.exe` ファイル（コアブランチの場合は `Celeste.dll` ）を選択してください。

デフォルトではバニラのマップが開きます。 **決して編集しないでください** 、メニューから `File` -> `New` を選択し、新しいマップを作成してください

![New File Menu](https://user-images.githubusercontent.com/53288101/211238443-1833a471-1362-4f1e-a477-aa2777c08950.png)

# マップの作成

## 部屋の作成
`Room` -> `Add` を選択して部屋を作成します。表示されるウィンドウで、部屋の名前を入力してください（例： "a-00"） 、その後 `Save changes`、 `Close window` をクリックしてください。
![Create Room Window](https://user-images.githubusercontent.com/53288101/211238445-2bfa5978-1534-4183-9c6c-2e085cc43f04.png)

ズームインとアウトはスクロールで行い、部屋をドラッグすることで動かせます

## タイルの追加
次に、いくつかのタイルを追加します。画面右側のメニューで `Brush` -> `Foreground Tiles` -> `Stone` を選択し、部屋内でいくつかのタイルを塗りつぶします。
![Tile Placement](https://user-images.githubusercontent.com/53288101/211238446-4c9fe0e0-e97e-49cb-9a22-186c0ff26d38.png)

## スポーンポイントの追加
最後に、`Placements` -> `Entities` -> `Player (Spawn Point)` を選択してスポーンポイントを追加します。選択メニューの下部にある検索バーに注意してください。一般的な間違いは、何も入力せずに残しておくことで、配置やタイルが表示されなくなることです。
![Player Spawn Point Placement](https://user-images.githubusercontent.com/53288101/211238447-69bafd79-b3ea-45f4-aea1-154ed313426a.png)

**:warning: すべてのプレイ可能なルームには、少なくとも*1つ*のプレイヤー スポーン ポイント エンティティが含まれている必要があります。**


# マップの保存
メニューの `File` -> `Save` を選択して保存ウィンドウを開きます。ウィンドウ内で、[Mod Setup](#modのセットアップ) で作成したフォルダーに移動してください。 `Celeste/Mods/MyExampleMod/Maps/MyName/MyExampleMod/` に `MyMap.bin` という名前でマップを保存してください。


# マップのプレイ
[DEBUGモード :link:](Debug-Mode#the-debug-save) を使用してEverestを起動し、マップ選択画面に移動します。ここでは、上下の矢印を使用してキャンペーン（レベルセット）を切り替えるか、ジャーナルボタンを押して検索できます。

それらを使用してマップを探し、開いてください。現時点では、`MyName_MyExampleMod_MyMap` として表示されます。これらの問題は、[このチュートリアルの後で](#名前の変更) 解決されます。

マップを読み込む際にエラーが発生した場合は、その旨を [Celeste Discord :link:](https://discord.gg/celeste) の `#modding_help` チャンネルに投稿してください。


# 部屋の追加
Lönnに戻り、再度 `Room` -> `Add` メニューを開きます。新しい名前を付けてください（例： "a-01"） 、その後、`Save changes`、 `Close window` を押してください。

:information_source: 新しく作成された部屋は、既存の部屋の上に作成される場合があります。これにより、部屋が作成されていないかのように見えます

新しく作成された部屋は `Alt` キーを押しながら矢印キーを使用して移動できます。既存の部屋の隣に移動し、接触しているが重なっていないようにします。

そして、タイルと `Player (Spawn Point)` エンティティを追加するプロセスを繰り返します。
![Adding more rooms](https://user-images.githubusercontent.com/53288101/211241911-b9b43850-9ce2-44da-87e2-70497d538488.png)

マップを保存すると、Everestで変更が自動的にロードされるはずです


# 名前の変更
先述の通り、マップに表示される名前は現在 `MyName_MyExampleMod_MyMap` となっており、これは .bin ファイルの場所を反映しています。

適切な [ダイアログキー](Generated-Dialog-Keys) をゲームに追加することで、任意の名前に設定できます。

まず、`Maps`の隣に `Dialog` という名前のフォルダーを追加し、その中に `English.txt` という名前のテキストファイルを作成してください。Modの構造は次のようになります:

:information_source: **これはceleste(あるいはEvelest)内で設定された言語によって、読み込まれるテキストファイルが異なります、
もし日本語のModを作成したい場合は、`English.txt`を`Japanese.txt`に読み替えてください**

ただ、`English.txt`しかない場合はそれが読み込まれますが、それに日本語を書かないべきです
```
Celeste
- Mods
  - MyExampleMod
    - Dialog
      - English.txt
    - Maps
      - MyName
        - MyExampleMod
          - MyMap.bin
    - everest.yaml
```

`English.txt` ファイルを開き、次のテキストを追加してください:
```sh
MyName_MyExampleMod= A Cool Campaign
MyName_MyExampleMod_MyMap= My First Map
```

これにより、レベル選択メニューでのマップ名とキャンペーン名が設定されます。

# Modのパッケージ化
すでにModの `everest.yaml` をセットアップしているため、パッケージ化にはそれをzipアーカイブに圧縮するだけです。

:warning: フォルダー自体**ではなく**、Modフォルダーの **内容** を圧縮してください
![Archive the mod folder](https://maddie480.ovh/img/zip.png)

:warning: フォルダーとzip形式のModのどちらともを読み込ませないでください、これはアセットの競合に問題を引き起こします。もしzipファイルを配布する場合、解凍せずにそのままフォルダーにいれるように指示してください

# ヒントとテクニック
## レベルの終了
`Complete Area` トリガーを使用するか、マップのメタデータで `End Level on Heart` が有効になっている場合は、 `Crystal Heart` を使用してレベルを終了できます。

## 戻れないようにする
前の部屋に戻れないようにする標準的な方法は、希望する部屋の少し画面外に `Invisible Barrier` を配置することです。このバリアは、プレイヤーが部屋に入るときにのみ読み込まれるため、前の部屋を出るのを妨げることはありません。

## エンティティの名前がわかりません
エンティティの名前がわからない場合は、バニラの [エンティティとトリガーリスト :link:](https://github.com/EverestAPI/Resources/wiki/Entity-and-Trigger-Documentation) と [カスタムエンティティリスト :link:](https://maddie480.ovh/celeste/custom-entity-catalog) を確認してください。