# About this
BIDSsvのコマンドラインインターフェースです。同フォルダにある「mods」フォルダにある通信モジュールを、コマンド指示に基づきBIDSsvで読み込みます。  
コマンドプリセット機能に対応しており、実行時引数あるいは専用ファイルにて、実行するコマンドを予め指示できます。

# How to use
## 通常使用
1. BIDS_Server起動
1. 読み込みたいモジュールのモジュール名を指定して、必要に応じてオプションを指定した上で決定する。

## コマンドプリセット(実行時引数での指定)
例として、TR.BIDSsv.serial.dllを、Bオプションに115200を指定して実行する場合、コマンドプロンプト等で以下のコマンドを実行します。
> BIDS_Server.exe "serial -B:115200"

## コマンドプリセット(専用ファイルでの指定)
1. 拡張子が「bsvcmd」であるファイルを用意します。  
今回は、例としてBIDS_Serverと同じフォルダに「ex.bsvcmd」を用意します。
1. 任意のエディタでex.bsvcmdを開き、BIDS_Serverで実行したいコマンドを、1行に1つずつ記述し、保存します。
1. コマンドプロンプト等で以下のコマンドを実行し、ex.bsvcmdファイルを読み込ませ、BIDS_Serverを起動させます。  
> BIDS_Server.exe ex.bsvcmd

なお、BIDS_Server実行後でも、任意のタイミングでbsvcmdファイルを読み込むことが可能です。その際は、ファイル名をコマンドとして実行してください。
# Options
## 実行時引数
実行したいコマンドを入力することで、起動直後にそのコマンドを実行できます。BIDS_Server実行中に実行できるコマンドは、すべて実行できます。

## コマンド一覧
「*」は任意(制限がつく場合もあります。)の文字列を表します。
|cmd|info|example|
|-|-|-|
|*.bsvcmd|BIDS_Server command preset file を読み込みます。|ex.bsvcmd|
|*.btsetting|Button Assign Setting File を読み込みます。|ex.btsetting|
|man|BIDS_Serverに実装された機能に対する説明を出力します。|man|
|man *|BIDS_Serverに搭載された機能、あるいは通信モジュールに記録されたマニュアルを出力します。|man serial|
|auto *|指定したデータについて、Byte Array Auto Send 機能を有効化します。|auto handle|
|autodel *|指定したデータについて、Byte Array Auto Sene 機能を無効化します。|autodel handle|
|exit|Close all connection and close application|exit|
|ls|print all alive connections|ls|
|lsmods|print module names with those file names that BIDS_Server can load|lsmods|
|close *|close connection that have specified name.  if you don't set option, it will close all connections|close serial|
|delay *|insert delay.|delay 1000|
|debug *|start debug mode|debug serial|
|print * *|send input str.|print serial TRIE1X0|

# About *.bsvcmd file
now writing...

# About *.btsetting file
now writing...