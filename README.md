# city-history-3d-assets

歴史の3D見学ページで使う素材一式です。`site/` の中身を、スキル `city-history-3d` で作った作品の `site/` に重ねて使います。

| 場所 | 中身 |
|---|---|
| `site/p/` | 人物97種、動き（clips.json）、木（trees.json） |
| `site/t/` | 布・石・木・肌・空の画像 |
| `site/a/` | 曲19曲と、環境の音・効果音 |

```bash
git clone --depth 1 https://github.com/BoxPistols/city-history-3d-assets.git
cp -r city-history-3d-assets/site/. <作業フォルダ>/site/
```

## 石垣の素材

`m_` は色、`n_` は法線（OpenGL形式）です。

| 名前 | 積み方 |
|---|---|
| `nuno` | 布積み（四角い石を横にそろえる） |
| `aikata` | 相方積み（多角形の石を組む）。1枚が3m四方で、継ぎ目なく並ぶ |
| `ishi` | 野面積み（形をほぼ整えない石を積む） |

## 元にした素材

- 人物・服・肌: MakeHuman（CC0）
- 石・木・空など: Poly Haven（CC0）
- 相方積みの石垣（`m_aikata` / `n_aikata`）: 石の形は [Matsynth](https://github.com/xirtus/Matsynth) で生成し、表面に `lime`（Poly Haven、CC0）を貼ったもの
- 木: ez-tree（MIT）
- 動き: CMU Graphics Lab Motion Capture Database
- 楽器の音: Versilian Community Sample Library（CC0）、ganjo（CC0）、Meatbass（CC0）、jRhodes3d（Jeff Learman、[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)、演奏と加工をして使用）

曲は、作品「首里城と琉球の記憶」のために新しく作ったものです。環境の音は計算で作っています。人物は実在の人を写したものではありません。
