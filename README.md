<p align="center">
  <img src="assets/banner.svg" width="100%" alt="kaichan1224 — Game Programmer · Unity / Kaichan Studio">
</p>

<p align="center">
  <b>現役ゲームプログラマ。</b>Unity でゲームを作りながら、個人レーベル <b>Kaichan Studio</b> で iPhone アプリを開発しています。<br>
  ゲーム AI の OSS <a href="https://github.com/kaichan1224/GameMind"><b>GameMind</b></a> も公開中です。
</p>

<p align="center">
  <a href="https://kaichan1224.github.io/"><img src="https://img.shields.io/badge/Portfolio-23255A?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://unityroom.com/users/mle3t1ga6ows0qfpxbh7"><img src="https://img.shields.io/badge/unityroom-12_games-FF6B57?style=for-the-badge&logo=unity&logoColor=white" alt="unityroom"></a>
  <a href="https://kaichan1224.github.io/support/"><img src="https://img.shields.io/badge/Kaichan_Studio-iOS_apps-23255A?style=for-the-badge&logo=apple&logoColor=white" alt="Kaichan Studio"></a>
  <a href="https://qiita.com/kosakana1224"><img src="https://img.shields.io/badge/Qiita-kosakana1224-55C500?style=for-the-badge&logo=qiita&logoColor=white" alt="Qiita"></a>
  <a href="https://atcoder.jp/users/kosakana1224"><img src="https://img.shields.io/badge/AtCoder-Green_840-008000?style=for-the-badge" alt="AtCoder"></a>
</p>

---

## 📱 Kaichan Studio — リリース予定の iOS アプリ

個人レーベル **Kaichan Studio** で App Store 公開に向けて準備中のアプリです。サポートページ・プライバシーポリシー・利用規約は [support サイト](https://kaichan1224.github.io/support/) にまとめています。

<table>
<tr>
<td align="center" width="25%" valign="top">
<a href="https://kaichan1224.github.io/support/hackOn/"><img src="https://kaichan1224.github.io/support/hackOn/icon.png" width="96" alt="HACK ON! KAWARU のアイコン"></a><br>
<b>HACK ON! KAWARU</b><br>
<sub>触れた機械を書き換える、ドット絵ステルスアクション</sub><br>
<sub>🎮 Game · 課金・広告なし</sub><br>
<a href="https://kaichan1224.github.io/support/hackOn/">サポート</a>
</td>
<td align="center" width="25%" valign="top">
<a href="https://kaichan1224.github.io/support/umareGacha/"><img src="https://kaichan1224.github.io/support/umareGacha/icon.png" width="96" alt="ウマレガチャ のアイコン"></a><br>
<b>ウマレガチャ</b><br>
<sub>ガチャで生まれ、人生を選ぶカードゲーム</sub><br>
<sub>🎮 Game · 日本語 / English</sub><br>
<a href="https://kaichan1224.github.io/support/umareGacha/">サポート</a>
</td>
<td align="center" width="25%" valign="top">
<a href="https://kaichan1224.github.io/support/dopagakiTennis/"><img src="https://kaichan1224.github.io/support/dopagakiTennis/icon.png" width="96" alt="ドパガキテニス のアイコン"></a><br>
<b>ドパガキテニス</b><br>
<sub>タイミングで打ち返す iPhone 向けテニスゲーム</sub><br>
<sub>🎮 Game · 裏ステージあり</sub><br>
<a href="https://kaichan1224.github.io/support/dopagakiTennis/">サポート</a>
</td>
<td align="center" width="25%" valign="top">
<a href="https://kaichan1224.github.io/support/shizukacamera/"><img src="https://kaichan1224.github.io/support/shizukacamera/icon.png" width="96" alt="しずかカメラ のアイコン"></a><br>
<b>しずかカメラ</b><br>
<sub>シャッター音を抑えた、シンプルな写真カメラ</sub><br>
<sub>📷 Utility · Swift</sub><br>
<a href="https://kaichan1224.github.io/support/shizukacamera/">サポート</a>
</td>
</tr>
</table>

<p align="center"><sub>🍎 App Store 近日公開 · お問い合わせ: support サイトの各ページから</sub></p>

---

## 🧠 OSS — GameMind

<table>
<tr>
<td width="120" align="center" valign="top">
<a href="https://github.com/kaichan1224/GameMind"><img src="https://raw.githubusercontent.com/kaichan1224/GameMind/main/docs/assets/logo.svg" width="96" alt="GameMind のロゴ"></a>
</td>
<td valign="top">

### [GameMind](https://github.com/kaichan1224/GameMind) &nbsp;<img src="https://img.shields.io/badge/version-0.1.0-orange" alt="v0.1.0"> <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT"> <img src="https://img.shields.io/badge/Unity-2021.3%2B-black?logo=unity" alt="Unity 2021.3+">

**ルールを書けば、強くて理由を説明できる AI が手に入る。**<br>
Unity と .NET のための pure C# ゲーム AI 基盤。外部依存ゼロ。

- 🎯 **探索** — MCTS (PUCT) / Gumbel AlphaZero / MCTS-Solver、WebGL 向けのフレーム分割探索
- 🎲 **不確実性** — サイコロ・隠れ情報 (ISMCTS)・同時手番・MCCFR
- 🔁 **学習** — AlphaZero 方式の自己対戦学習。学習済み `.gmm` を Editor・IL2CPP・WebGL でそのまま推論
- 💬 **説明可能 AI** — 「なぜその手か」を日本語 / 英語の文章と数値で返す

[README (日本語)](https://github.com/kaichan1224/GameMind/blob/main/README.ja.md) · [Guide](https://github.com/kaichan1224/GameMind/blob/main/docs/guide/README.md) · [API](https://github.com/kaichan1224/GameMind/blob/main/docs/api/README.md)

</td>
</tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/kaichan1224/GameMind/main/docs/assets/gomoku-hint.png" width="640" alt="GameMind の五目並べサンプル。AI のヒントと、その手を選んだ理由がパネルに表示されている">
</p>

---

## 🎮 制作したゲーム

### Pickup

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/kaichan1224/garimuki"><img src="https://github.com/kaichan1224/garimuki/assets/110444300/b59338c2-5e8c-4843-888b-8db92a1de0bf" alt="GARIMUKI のゲーム画面" width="47%"></a>
<a href="https://github.com/kaichan1224/garimuki"><img src="https://github.com/kaichan1224/garimuki/assets/110444300/db11a297-6bab-4574-98e9-744d44fd73df" alt="GARIMUKI のマップ画面" width="47%"></a>
<h3>GARIMUKI</h3>
<p>歩いた道が地図に残り、移動距離でキャラクターが成長する位置情報ゲーム。チームでの共同制作。</p>
<a href="https://github.com/kaichan1224/garimuki">制作内容を見る ↗</a> · 同じく位置情報ゲームの <a href="https://github.com/kaichan1224/tame_master">Tame Master</a>
</td>
<td width="50%" valign="top">
<p align="center"><a href="https://unityroom.com/games/hackon"><img src="https://os-worker.unityroom.com/unityroom_production/icon/82453/icon_20240329_130342.gif?h=1711685022" alt="HACK ON! のゲーム画面" width="200"></a></p>
<h3>HACK ON!</h3>
<p>unity1week「かわる」参加作品。ハックモードを切り替えてギミックを攻略する高難易度 2D アドベンチャー（全 8 ステージ）。iOS 版 <b>HACK ON! KAWARU</b> の原点。</p>
<a href="https://unityroom.com/games/hackon">ゲームを遊ぶ ↗</a> · <a href="https://github.com/kaichan1224/kawaru_code">ソースコード</a>
</td>
</tr>
</table>

### unityroom で遊べる作品

<table>
<tr>
<td align="center" width="25%"><a href="https://unityroom.com/games/guard_arrow"><img src="https://os-worker.unityroom.com/unityroom_production/icon/283168/icon_20260405_162553.gif?h=1775373953" width="100%" alt="Guard Arrow"></a><br><b>Guard Arrow</b><br><sub>2026 · レトロ風 2D 回避</sub></td>
<td align="center" width="25%"><a href="https://unityroom.com/games/one_for_all"><img src="https://os-worker.unityroom.com/unityroom_production/icon/275473/icon_20260319_081743.png?h=1773875863" width="100%" alt="とある3人の冒険"></a><br><b>とある3人の冒険</b><br><sub>2026 · アドベンチャー</sub></td>
<td align="center" width="25%"><a href="https://unityroom.com/games/photo_dash"><img src="https://os-worker.unityroom.com/unityroom_production/icon/132888/icon_20250116_163646.png?h=1737013006" width="100%" alt="写真で激走！フォトダッシュ！"></a><br><b>フォトダッシュ！</b><br><sub>2025 · 好きな写真で走るランゲーム</sub></td>
<td align="center" width="25%"><a href="https://unityroom.com/games/hikaritokage2"><img src="https://os-worker.unityroom.com/unityroom_production/icon/127592/icon_20241230_233230.png?h=1735569150" width="100%" alt="光と影"></a><br><b>光と影</b><br><sub>2024 · unity1week「ない」</sub></td>
</tr>
<tr>
<td align="center"><a href="https://unityroom.com/games/ultimate_3row"><img src="https://os-worker.unityroom.com/unityroom_production/icon/105285/icon_20240905_111805.png?h=1725502685" width="100%" alt="アルティメット３目並べ"></a><br><b>アルティメット３目並べ</b><br><sub>2024 · 4 人対戦 + AI</sub></td>
<td align="center"><a href="https://unityroom.com/games/spinconnect4"><img src="https://os-worker.unityroom.com/unityroom_production/icon/80641/icon_20240312_172044.gif?h=1710231644" width="100%" alt="Spin Connect4"></a><br><b>Spin Connect4</b><br><sub>2024 · 回転する四目並べ + AI</sub></td>
<td align="center"><a href="https://unityroom.com/games/bousyokustop"><img src="https://os-worker.unityroom.com/unityroom_production/icon/71955/icon_20240103_211417.png?h=1704284057" width="100%" alt="暴食ストッパー"></a><br><b>暴食ストッパー</b><br><sub>2024 · 回避アクション · <a href="https://github.com/kaichan1224/bousyoku-stop">code</a></sub></td>
<td align="center"><a href="https://unityroom.com/games/indie-surviver"><img src="https://os-worker.unityroom.com/unityroom_production/icon/71803/icon_20240102_120433.png?h=1704164673" width="100%" alt="インディーサバイバー"></a><br><b>インディーサバイバー</b><br><sub>2024 · ゲーム会社経営</sub></td>
</tr>
<tr>
<td align="center"><a href="https://unityroom.com/games/kaichan_earthsaver"><img src="https://os-worker.unityroom.com/unityroom_production/icon/54692/icon_20230930_154854.jpg?h=1696056534" width="100%" alt="EARTH SAVER"></a><br><b>EARTH SAVER</b><br><sub>2023 · unity1week「1ボタン」 · <a href="https://github.com/kaichan1224/earth_saver">code</a></sub></td>
<td align="center"><a href="https://unityroom.com/games/human_or_skelton"><img src="https://os-worker.unityroom.com/unityroom_production/icon/48470/icon_20230625_174746.png?h=1687682866" width="100%" alt="Human or Skeleton"></a><br><b>Human or Skeleton</b><br><sub>2023 · 骸骨を見分ける · <a href="https://github.com/kaichan1224/human_or_skelton">code</a></sub></td>
<td align="center"><a href="https://unityroom.com/games/eacape_zombie_kaichan"><img src="https://os-worker.unityroom.com/unityroom_production/icon/47166/icon_20230531_180527.png?h=1685523927" width="100%" alt="Escape Zombie's City"></a><br><b>Escape Zombie's City</b><br><sub>2023 · サバイバル · <a href="https://github.com/kaichan1224/escape-zombie-s-city">code</a></sub></td>
<td align="center"><a href="https://unityroom.com/users/mle3t1ga6ows0qfpxbh7"><b>すべての作品 →</b></a><br><sub>unityroom</sub></td>
</tr>
</table>

---

## ✍️ Qiita · 🏁 競技プログラミング

| | |
| --- | --- |
| **Qiita** | [凡人でも入緑できました!（初投稿）](https://qiita.com/kosakana1224/items/db2916692b42abca3f93) — AtCoder 緑到達までの記録 |
| **AtCoder** | [kosakana1224](https://atcoder.jp/users/kosakana1224) · 最高レート **840（緑）** · 53 コンテスト参加 |
| **解答コード** | [atcoder_csharp](https://github.com/kaichan1224/atcoder_csharp)（C#）· [Atcoder](https://github.com/kaichan1224/Atcoder)（Python） |

---

## 🛠 Tech

<p>
  <img src="https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white" alt="Unity">
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET">
  <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white" alt="SwiftUI">
  <img src="https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white" alt="iOS">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Unity_WebGL-222C37?style=flat-square&logo=webgl&logoColor=white" alt="WebGL">
</p>

<sub>ゲーム AI（MCTS・自己対戦学習）、Unity の iOS リリース基盤、SwiftUI ネイティブアプリなどを個人で開発しています。</sub>

---

<p align="center">
  <a href="https://kaichan1224.github.io/">Portfolio</a> ·
  <a href="https://kaichan1224.github.io/support/">Kaichan Studio Support</a> ·
  <a href="https://unityroom.com/users/mle3t1ga6ows0qfpxbh7">unityroom</a> ·
  <a href="https://qiita.com/kosakana1224">Qiita</a> ·
  <a href="https://atcoder.jp/users/kosakana1224">AtCoder</a>
</p>
