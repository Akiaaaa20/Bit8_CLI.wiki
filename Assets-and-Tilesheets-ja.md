# Asset と Tilesheet

[[English|Assets-and-Tilesheets]] | [[繁體中文|Assets-and-Tilesheets-zh-TW]] | **日本語** | [[한국어|Assets-and-Tilesheets-ko]]

BIT8_CLI は、登録された PNG Tilesheet を使用してゲームのグラフィック素材を管理します。

各 Tilesheet は 8×8 ピクセルの Tile に分割されます。登録された Tile には安定した Asset ID が割り当てられ、Script、Map、Sprite、Collision の各システムから参照できます。

このガイドでは、**BIT8_CLI 0.1.0** の Asset システムについて説明します。

## 1. Tilesheet

Tilesheet は複数の Tile を含む PNG 画像です。

BIT8_CLI の Tile サイズは固定されています。

**8 × 8 ピクセル**

例えば、32×16 ピクセルの PNG には以下が含まれます。

- 4 列
- 2 行
- 8 個の Tile

Tile は左から右、上から下の順番で番号が割り当てられます。

```text
32 × 16 PNG

+------+------+------+------+
|  A1  |  A2  |  A3  |  A4  |
+------+------+------+------+
|  A5  |  A6  |  A7  |  A8  |
+------+------+------+------+
```

各 Tile は正確に 8×8 ピクセルです。

## 2. Asset Registry

BIT8_CLI は Asset Registry を使用して登録済み Tilesheet を管理します。

Registry は次のファイルに保存されます。

```text
bit8.assets.toml
```

Registry は Tilesheet と安定した Group ID を関連付けます。

例えば、ある Tilesheet に Group `A` が割り当てられている場合、その Tile は次のように参照できます。

```text
A1
A2
A3
A4
```

Asset Registry は Asset の識別情報に関する唯一の正式な情報源です。

PNG をプロジェクト内に配置するだけで、自動的に登録されるとは限りません。

プロジェクトが提供する Asset 登録機能を使用して、Registry の項目を作成または更新してください。

## 3. Stable Asset IDs

BIT8_CLI は次の形式の安定した識別子を使用します。

```text
Group + Tile Number
```

例：

```text
A1
A4
B12
C3
```

Group は登録済み Tilesheet を識別します。

数字はその Tilesheet 内の Tile を識別します。

この仕組みにより、Script や Map はグローバルな数値順序に依存せずに Tile を参照できます。

例えば：

```lua
spr(A4, 16, 16)
```

は指定した座標に Tile `A4` を描画します。

### Stable ID が重要な理由

複数の Tilesheet を持つプロジェクトを考えてみましょう。

Asset がグローバルなリストの位置だけに依存している場合、Tilesheet の追加や並べ替えによって既存の参照が変わる可能性があります。

Stable Asset ID は、この問題を防ぐために設計されています。

BIT8_CLI は使用終了となった Group ID も記録し、誤って再利用されることを防ぎます。

## 4. 登録済み PNG のファイル名

登録済み Tilesheet は、次の標準的なファイル名形式を使用します。

```text
<name> (<GROUP>).png
```

例：

```text
terrain (A).png
characters (B).png
items (C).png
```

Group ID は登録済み Asset の識別情報の一部です。

ただし、最終的な情報源は Asset Registry です。

Registry を更新せずに登録済み PNG の名前を手動変更すると、Asset の参照が失われる可能性があります。

## 5. Tile の描画

登録済み Tile の描画には `spr()` を使用します。

```lua
func draw()
    cls(0)
    spr(A4, 16, 16)
end
```

このコードは画面をクリアし、Tile `A4` を描画します。

参照する Tile は、プロジェクトの Asset Registry に存在している必要があります。

BIT8_CLI は旧バージョンとの互換性のため、従来の数値 Sprite 参照も引き続きサポートしています。

新しいプロジェクトでは Stable Asset ID の使用を推奨します。

## 6. 透明度とパレット

BIT8_CLI は登録済み PNG Tilesheet の透明ピクセルに対応しています。

透明ピクセルは、Tile の描画時にも透明として扱われます。

PNG の色は Runtime のパレット表現に変換されます。

Asset 処理は、Runtime の描画結果と Editor のプレビューが一致するように設計されています。

予測可能な結果を得るために、色と透明度が明確な Pixel Art 画像の使用を推奨します。

## 7. Solid Tile

Tile は Collision に使用するため、Solid として設定できます。

Solid Tile の情報は Asset Registry に保存されます。

例えば、Tilesheet の 6 番目の Tile を Solid に設定する場合：

```toml
solid = [6]
```

これは登録済み Tilesheet Group 内の 6 番目の Tile を意味します。

Solid Tile は Collision 判定において、8×8 ピクセル全体を占有します。

Node は次のメソッドで Solid Tile との Collision を処理できます。

```lua
self:collide(dx, dy)
```

および：

```lua
self:move(dx, dy)
```

`solid` は `bit8.assets.toml` の対応する Asset 登録項目内に設定する必要があります。無関係なトップレベル設定として配置しないでください。

詳しくは [[Collision|Collision-ja]] を参照してください。

## 8. Asset と Map

Map は登録済み Asset ID を参照します。

Map Cell には、例えば次の Tile ID を設定できます。

```text
A1
A2
A3
```

これにより、1 つの Map で異なる Group の Tile を使用できます。

Map Workspace には、登録済み Tile の選択や Map Cell の描画を行うツールがあります。

詳しくは [[Map|Maps-ja]] を参照してください。

## 9. Asset と Sprite

Sprite Definition も登録済み Tile を使用します。

Sprite は Tile を参照して、次の要素を定義できます。

- 静的プレビュー
- Animation Frame
- 名前付き Animation

Sprite Definition は次のファイルに保存されます。

```text
bit8.sprites.toml
```

例えば、`Player` という Sprite は複数の登録済み Tile を Animation Frame として使用できます。

Node Script では次のコードで Animation を制御できます。

```lua
self:play("walk")
```

現在の Frame を描画するには：

```lua
self:spr()
```

詳しくは [[Sprite と Animation|Sprites-and-Animation-ja]] を参照してください。

## 10. Asset 管理のガイドライン

Asset を管理する際は、次の点に注意してください。

1. サポートされている Asset 登録機能を使用して PNG Tilesheet を登録します。
2. 登録済み Group ID を安定させます。
3. 既存の Asset ID を手動で再割り当てしないでください。
4. 登録済み Asset ファイルを変更する際は Registry も更新します。
5. Asset を削除する前に、Map と Sprite の参照を確認します。
6. 使用終了となった Group ID を再利用しないようにします。

Stable ID は参照関係を保護するための仕組みですが、Asset の変更後も同じグラフィックが参照されることを自動的に保証するものではありません。

例えば、登録済み PNG 内の Tile の配置を変更すると、既存の Asset ID が別の画像を指す可能性があります。

## 11. プロジェクト構成の例

Tilesheet を使用するプロジェクトには、次のようなファイルが含まれます。

```text
my-bit8-game/
├── main.b8
├── bit8.assets.toml
├── bit8.sprites.toml
└── assets/
    ├── terrain (A).png
    └── characters (B).png
```

これは構成例です。実際の Asset パスは Asset Registry の登録情報と一致している必要があります。

## 次へ

次のページ：

**[[Map|Maps-ja]]**

関連ドキュメント：

- [[Sprite と Animation|Sprites-and-Animation-ja]]
- [[Collision|Collision-ja]]
- [[Runtime API|Runtime-API-ja]]
- [[Map Workspace|Map-Workspace-ja]]

> Stable Asset ID により、Script、Map、Sprite は登録済み Tile を一貫して参照できます。