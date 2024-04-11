# 目次:
- [**Modのプレイ**](#playing-mods)
  - [**何から始めればいいですか?**](#where-do-i-start)
  - [**どこでModを入手できますか?**](#where-do-i-get-mods)
  - [**Nintendo SwitchでModをプレイできますか?**](#can-i-mod-a-nintendo-switch)
  - [**Steam DeckでModをプレイできますか?**](#can-i-mod-a-steam-deck)
  - [**どのPCバージョンでModをプレイすることが可能ですか?**](#which-pc-versions-can-be-modded)
  - [**どうやってセーブデータをバックアップしますか?**](#how-can-i-backup-my-savedata)
  - [**.NET Core Everestとは何ですか?**](#whats-net-core-everest)

- [**マップの作成**](#making-maps)
  - [**マップ作成に必要なものは?**](#what-do-you-use-to-make-maps)
  - [**カスタムマップをプレイするには?**](#how-do-i-play-my-custom-map)
  - [**ファイル拡張子を表示する方法は?**](#how-do-i-see-file-extensions)
  - [**なぜフォルダーにニックネームとMod名を含める必要がありますか?**](#why-do-i-have-to-include-my-nickname-and-modname-in-my-folders)
  - [**マップの特定の構成を変更/追加する方法は?**](#how-do-i-changeaddconfigure-for-my-map)
  - [**Lönnは何と呼ばれますか?**](#what-is-called-in-lönn)
  - [**マップに背景を追加する方法は?**](#how-do-i-add-a-background-to-my-map)
  - [**カスタムオブジェクトをマップに追加する方法は?**](#how-do-i-add-custom-to-my-map)
  - [**「Flags」は何ですか?**](#what-are-flags)

- [**コードModの作成**](#making-code-mods)
  - [**Celesteのコードを見るために何を使えばいいですか?**](#what-are-you-using-to-look-at-celestes-code)
  - [**Celesteのコードを変更するために何を使えばいいですか?**](#what-are-you-using-to-modify-celestes-code)
  - [**コードModの作成はどのように始めればいいですか?**](#how-do-i-start-making-code-mods)
  - [**Coreのアップデート後にコードModをビルドできないのはなぜですか?**](#why-cant-i-build-my-code-mod-after-an-update-to-core)


# Modのプレイ

## 何から始めればいいですか?
[Olympus :link:](https://everestapi.github.io/#installing-everest)（インストーラーおよびModマネージャー）と [Everest :link:](https://everestapi.github.io/)（Modローダー）をインストールします。

## どこでModを入手できますか?
ほとんどの人々は自分のModを[GameBanana :link:](https://gamebanana.com/games/6460)にアップロードしていますが、他にも`#modding_showcase`および`#modding_wip`チャンネルで完成および進行中のModを見つけることができます [Celeste Discord :link:](https://discord.gg/6qjaePQ)。

## Nintendo SwitchでModをプレイできますか?
<a id="switch"></a>
いいえ。詳細は[こちら](Nintendo-Switch-Modding)を参照してください。

## Steam DeckでModをプレイできますか?
はい、[Linuxのインストール手順 :link:](https://everestapi.github.io)に従ってください。

## どのPCバージョンでModをプレイすることが可能ですか?
<a id="pc"></a>
執筆時点では：

:heavy_check_mark: Steam、Epic Games、およびitch.ioのバージョンでModを**プレイ可能**です。

:x: Microsoft / Xbox StoreバージョンはModをプレイ**できません**。  
詳細は、[こちらの投稿 :link:](https://discord.com/channels/403698615446536203/683777712115941407/774671383828496514)を参照してください [Celeste Discord :link:](https://discord.gg/6qjaePQ) (以下、要約):
>- ゲームは、ユーザーごとのライセンスベースに暗号化されているため、**ゲームをクラックせずにマップやテキストを置き換えることもできません**。
>- [Universal Windows Platform :link:](https://docs.microsoft.com/en-us/windows/uwp/get-started/universal-application-platform-guide)および[.NET Native :link:](https://docs.microsoft.com/en-us/dotnet/framework/net-native/net-native-and-compilation)を使用して構築されており、**Modローダーは完全に再作成する必要があります**。
>- 要するに、**UWP CelesteはXboxバージョンと同じくらいロックされています。Celeste開発者やModdingコミュニティはこれを変更できません**。

Windowsでは、XNAとFNAの2つのバージョンが利用できます。Steamでは、FNAバージョンに切り替えることができます。「opengl」ベータを選択してください。

セーブデータをバックアップする方法は?
-------------------

`Saves`フォルダーのコピーを作成します。  
このフォルダーのプラットフォーム固有の場所については、[こちら :link:](https://www.pcgamingwiki.com/wiki/Celeste#Save_game_data_location)を参照してください。

.NET Core Everestとは何ですか?
------------------------

一部の読者は既に知っているかもしれませんが、CelesteはC#で書かれており、これは.NETシステムの1つの言語です。 それに加えて、以前のEverestのバージョンは古い.NETランタイムである.NET Framework上で実行されていました。 .NET Core Everestは、その名前が示すように、より現代的なランタイムである".NET"（以前は.NET Coreと呼ばれていましたが、MSが適切な名前をつけられないのでしょう）で実行されます。

ランタイムを切り替えると、以下のような多数の利点が得られます。初回の発表からの（要約された）利点のリストを参照してください。

> **プレイヤー向け:**
> 
> *   Modの完全な後方互換性
> *   `core`ブランチのWindowsインストールは32ビットプロセスではなく64ビットプロセスとして実行される。**これにより、システムのすべてのRAMをCelesteが利用できるようになりました！**
> *   **全プラットフォームで大幅なパフォーマンス向上: ロード時間は半分になることが報告されています**（最初の起動は、Everestがリンカーキャッシュを再構築する必要があるため、時間がかかる場合があります）
> 
> **Mod開発者向け:**
> 
> *   デバッガーを含む、Modのための最新のクロスプラットフォームツールの使用が可能
> *   高速な`Span`などのモダンな.NET API改善へのアクセス
> *   古いレガシーMonoModの代わりに、`reorg` MonoModが使用されており、フックのパフォーマンスと安定性が向上しています
> *   すべてのプラットフォームでの完全な技術的一貫性。1つのプラットフォームで作成されたModは、他のすべてのプラットフォームで常に問題なく動作するはずです。APIの違いやその他の互換性の問題に遭遇することはないはずです

Everestのバージョン4465以上は.NET Core Everestで実行されており、4449以下はレガシーと見なされます。しばらくプレイしていない場合は、Everestを更新してください。

問題が発生した場合は、[公式Celeste Discordサーバー :link:](https://discord.gg/celeste)の`#modding_help`チャンネルでお知らせください！

マップの作成
======

マップ作成に必要なものは?
-------------

コミュニティ製のマップ作成プログラム[Lönn :link:](https://github.com/CelestialCartographers/Loenn/blob/master/README.md)です。これはビジュアルエディターで、Moddedエンティティの完全なサポートを備えています。  
Lönnは[Olympus :link:](https://everestapi.github.io/#olympus)（推奨）を介してインストールするか、[READMEページ :link:](https://github.com/CelestialCartographers/Loenn/blob/master/README.md)の手順に従って手動でインストールできます。

カスタムマップをプレイするには?
----------------

Everestをインストールしたら、単にLönnから`.bin`ファイルをCelesteのインストールフォルダー内のModsフォルダーに保存するだけでカスタムマップをプレイできます。  
しかし、[Modの構造物](Mod-Structure)ガイドに従うことをお勧めします。これにより、カスタムアセットの追加、ゲーム内のマップ名の変更など、さまざまな機能が利用できます。

ファイル拡張子を表示する方法は?
----------------

![エクスプローラーで「ファイル名の拡張子」を有効にする](https://github.com/EverestAPI/Resources/assets/52103563/c3952fd0-ba87-4ce8-828d-ded455265940)

なぜフォルダーにニックネームとMod名を含める必要がありますか?
--------------------------------

<a id="conflicts"></a> Celesteはロードするとき、Everestはすべてのカスタムアセットとベースゲームのアセットと統合します。 その際、**マージしたアセットがどのModから来たかは追跡しません**。  
つまり、2つのModが同じパスにファイルを持っている場合（**Modフォルダーを基準とした相対的な場所**）、どちらかがどちらかを上書きします。これはバニラのアセットにも適用されるため、バニラのアセット（テクスチャ、マップ、ダイアログなど）を上書きすることは非常に推奨されません。なぜなら、上書きしているModがわかりにくくなるためです。 :information\_source: 一部のファイルはEverestによって特別に処理され、競合するものは上書きされず、統合されます。これにはダイアログファイルやスプライトが含まれます。

マップの特定の構成を変更/追加する方法は?
---------------------

[Mod Structure](Mod-Structure)と[Map Metadata](Map-Metadata)ページをチェックしてください。おそらく質問の答はここに載っているでしょう

Lönnは何と呼ばれますか?
--------------

一般的に使用される名前（Celeste Fandom wikiは信頼できません）のための[ベースゲームエンティティ :link:](Entity-and-Trigger-Documentation)のリストをご覧ください。

マップに背景を追加する方法は?
---------------

[Stylegrounds](Adding-Stylegrounds)ガイドを参照してください。

カスタムオブジェクトをマップに追加する方法は?
---------------------------

1.  それについて記載されているウィキページがあるかどうかを確認してください（サイドバーもチェックしてね）:  
    [ダイアログ](Adding-Custom-Dialogue)、[タイル](Custom-Tilesets)、[顔](Custom-Portraits)、[ミュージック/オーディオ](Adding-Custom-Audio)
2.  [Mod 構造物](Mod-Structure)と[Map メタデータ](Map-Metadata)ページも確認してください。
3.  既存の[カスタムエンティティ :link:](https://maddie480.ovh/celeste/custom-entity-catalog)を探してください。
4.  [Celeste Discord :link:](https://discord.gg/6qjaePQ)の`#modding_help`チャンネルで質問してください。

「Flags」は何ですか?
-------------

<a id="flags"></a> 簡単に言うと、セッションフラグは有効または無効にでき、ゲームの挙動を変更できるものです。  
ステージを開始すると、すべてのフラグは無効になり、フラグトリガーや一部のカスタムエンティティ、[Luaカットシーン :link:](https://gamebanana.com/mods/53678)内で有効または無効にできます。
フラグは特に次の2つのことに役立ちます。

1.  フラグを有効にすると、プレイヤーがレベルを終了または再開するまで有効のままになるため、何かを1回だけ起きるようなギミックを配置できるようになります。
2.  バニラや既存のModの多くのものが、フラグが有効または無効になることに反応します、フラグスイッチゲートやスタイルグラウンドなど、さまざまなギミックを簡単に作成できるようになります。

フラグを遊び回すのに最も簡単な方法は、Pandora's Box Modのレバーとランプです。両方のエンティティのフラグプロパティを同じものに設定することで、レバーを引くことでフラグを切り替え、ランプはそれに応じて反応します。

コードModの作成
=========

Celesteのコードを見るために何を使用していますか?
----------------------------

Celesteのコードを見るためには、[dnSpy :link:](https://github.com/dnSpyEx/dnSpy)や[ILSpy :link:](https://github.com/icsharpcode/ILSpy)など、多くの異なる[デコンパイラ :link:](https://en.wikipedia.org/wiki/Decompiler)があります。

Celesteのコードを変更するために何を使用していますか?
------------------------------

dnSpyはCelesteのコードを直接変更できますが、他の人にModを配布するにはあまり現実的ではありません。  
Everestは[Modding Communityにパッチを適用するためのもの](https://github.com/MonoMod/MonoMod)であり、これによりランタイムでメソッドを"hook"または途中で変更できます。Everestによってパッチが必要なものがあれば、[Celeste Discord :link:](https://discord.gg/6qjaePQ)の`#modding_help`チャンネルで助けを求めてください。

コードModの作成はどのように始めればいいですか?
-------------------------

[Code Modのセットアップ](Code-Mod-Setup)を行い、バニラのコードの[変更](Making-Code-Mods)、[カスタムエンティティ](Custom-Entities-and-Triggers)の作成、または[独自のカットシーンの作成](Creating-Custom-Events)を試してみてください。このwikiはC#プログラミング言語の既存の知識を前提としています。

Coreのアップデート後にコードModをビルドできないのはなぜですか?
-----------------------------------

古いコードModを正しく動作させるには、.NET CoreバージョンのEverestに移行する必要があります。詳細については、[移行ガイド](Code-Mod-Core-Migration-Guide)を参照してください。