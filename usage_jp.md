* 最近のリリース
[v0.1.0](https://github.com/kam1610/isv2/releases/tag/v0.1.0)

# 各種説明

以下では、まずはじめにisv2が扱うデータ構造について説明した後、  
各操作方法について記載します．

## データ構造

* **Scene**         同じ画像を持つPage/Pmatのまとまり
    * **Page**      クリック単位(画像の出力時に，以下のMat/Pmatをまとめて1枚の画像とします)
        * **Mat**   1つのセリフとその背景(mat)
        * **Ovimg** 将来拡張用，立ち絵や吹き出しなど，pageに追加する画像の配置
    * **Pmat**      Matを一つしか持たないPage
* **Group**         Sceneをまとめて管理するためのノード

<img src="https://github.com/kam1610/isv2/assets/936120/6fcdbef4-f1e8-43a6-8ae0-c94b76cd90c6" width="600px">

## ノードの追加/削除

<img src="https://github.com/kam1610/isv2/assets/936120/3531a30a-8d32-4d89-bd61-aec232d75a76" width="600px">

* **undo/redo** ノードの操作(生成，移動，削除)の取り消し，やり直しをします．入力値などの変更には未対応の実験的な機能です．
* **dump** ツリーを標準出力に出力します(デバッグ用)
* **update** ツリーを再描画します(デバッグ用)

## ノード属性

以下では，SceneとMat/Pmatの属性について記載します  
(その他のノードは名前などの単純な属性しか持たないため省略します)．

### Scene

<img src="https://github.com/kam1610/isv2/assets/936120/2a7a1824-44c5-4d6e-ad5c-be460f9cb836" width="800px">


cropは、以下のように対象の画像を切り抜きます．

<img src="https://github.com/kam1610/isv2/assets/936120/65700e2f-58e0-4572-bc06-32a4d343394c" width="400px">

### Mat/Pmat

**label type**に**Ref**を設定すると，同じ名前の**Def**を持つMat/Pmatと同じ設定になります．
同名のノードがない場合は**None**と同じ動作になります．

**label type**に**RefNoRect**を設定すると，テキスト，位置，サイズ以外が**Def**ノードと同じ設定になります．

## プロジェクトの保存/読み込み

**File**->**Save as**/**Open**でプロジェクトをjsonファイルに保存/読み込みします．

T.B.W.: jsonファイルを直接編集する際のガイド

## 出力設定

出力先のディレクトリは，プロジェクトファイルからの相対パスになります．起動直後はカレントディレクトリです．  
なお，直下より深い指定には対応していません．

![preferences_2](https://github.com/kam1610/isv2/assets/936120/0a67fce5-d40a-45fd-9b83-2fac0f181c3d)

## 画像ファイル出力

**File**->**Export images**で，出力設定で指定したディレクトリにPage/Pmageの画像(.png)を出力します．

## その他

### 画像の非表示

画像の表示，非表示を切り替えてテキストの編集に集中することができます．

![disable_img](https://github.com/kam1610/isv2/assets/936120/52c59a5a-8aec-4c43-acf3-e4125633a8a2)

## ショートカットキー

9709239(2024/04/03)以降のバージョンでショートカットキーを設定できます．
バイナリと同じディレクトリに [`keybind.conf`](https://github.com/kam1610/isv2/blob/main/keybind.conf) を格納してください．
また，特殊なキー表記(`bracketright`など)をする場合は，[`gdkkeysyms.h`](https://gitlab.gnome.org/GNOME/gtk/-/blob/main/gdk/gdkkeysyms.h)を参照してください．
デフォルトの設定は下記のとおりです．

| Keyword          | Displayed on menu    | Keybind      |
|------------------|----------------------|--------------|
| **tree view**    |                      |              |
| FwdNode          | forward node         | Alt+n        |
| BackNode         | backward node        | Alt+p        |
| FwdPage          | forward page         | Alt+Shift+n  |
| BackPage         | backward page        | Alt+Shift+p  |
| CollapseNode     | collapse node        | Alt+c        |
| ExpandNode       | expand node          | Alt+e        |
| CloseAllPage     | CloseAll_Page        | Ctrl+]       |
| CloseAllScene    | CloseAll_Scene       | Alt+]        |
| ToggleBgimg      | _ToggleBgimg         | Ctrl+b       |
| **tree edit**    |                      |              |
| AddTreeNodeGroup | add group            | Ctrl+Shift+g |
| AddTreeNodeScene | add scene            | Ctrl+Shift+s |
| AddTreeNodePage  | add page             | Ctrl+Shift+p |
| AddTreeNodeMat   | add mat              | Ctrl+Shift+m |
| AddTreeNodePmat  | add pmat             | Ctrl+Shift+t |
| RemoveTreeNode   | remove node          | Ctrl+Shift+r |
| **text edit**    |                      |              |
| CursorFwdChar    | forward char         | Alt+;        |
| CursorBackChar   | backward char        | Alt+j        |
| CursorFwdWord    | forward word         | Alt+o        |
| CursorBackWord   | backword word        | Alt+i        |
| CursorNextLine   | next line            | Alt+k        |
| CursorPrevLine   | prev line            | Alt+l        |
| CursorNextLine3  | next line 3          | Alt+9        |
| CursorPrevLine3  | prev line 3          | Alt+0        |
| CursorBegLine    | beginning line       | Ctrl+a       |
| CursorEndLine    | end line             | Ctrl+e       |
| CursorBegBuff    | beginning buffer     | Alt+<        |
| CursorEndBuff    | end buffer           | Alt+\>       |
| DelBackChar      | delete backward char | Ctrl+h       |
| DelChar          | delete char          | Ctrl+d       |
| KillLine         | kill line            | Ctrl+k       |
| BackKillWord     | backward kill word   | Alt+h        |
| KillWord         | kill word            | Alt+d        |
| NewLine          | new line             | Ctrl+m       |
| OpenLine         | open line            | Ctrl+o       |
| Dakuten          | dakuten              | Ctrl+"       |
| TextCopy         | copy text            | Alt+w        |
| TextCut          | cut text             | Ctrl+w       |
| TextPaste        | paste text           | Ctrl+y       |
| **focus pane**   |                      |              |
| FocusText        | focus text view      | F2           |
| FocusTree        | focus tree           | F3           |
| FocusAttr        | focus attribute      | F4           |

## 不具合/要望の連絡先

(できれば)現象，再現手順，ログなどを添えてIssuesからご連絡ください．

- Windowsの場合のエラーログ: コンソールから**isv2_debug.exe**を起動してください．

githubのアカウントがない場合， http://fwing.net/ の左下フォームからも受け付けできます．
ただ，スパムが多いため見落したらすみません．



