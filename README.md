# ServiceNow 認定資格 無料お試し模擬試験（非公式）

Udemy で公開している日本語オリジナル模擬試験の品質を、購入前に無料で試せる静的Webサイトです。
7つの試験のページを、上部のナビと「あわせて試せる無料ミニ模試」のカードで相互に行き来できます。

作成：安藝 稔（Aki Minoru）

## 無料お試し模試の一覧

| 試験 | ファイル | 公開URL（GitHub Pages） | 収録内容 |
| :--- | :--- | :--- | :--- |
| CIS-Data Foundations（CMDB and CSDM / CIS-DF） | `index.html` | https://aki-minoru.github.io/servicenow-practice-tests/ | 公式ブループリント `KB0012913`（2025年11月更新）の5分野から10問（単一選択7問・複数選択3問） |
| CIS-Discovery | `cis-discovery.html` | https://aki-minoru.github.io/servicenow-practice-tests/cis-discovery.html | 公式ブループリント `KB0011545`（2025年11月更新）の4分野から10問（単一選択7問・複数選択3問） |
| CIS-Event Management（CIS-EM） | `cis-em.html` | https://aki-minoru.github.io/servicenow-practice-tests/cis-em.html | 公式の試験仕様書 `KB0011605`（2026年11月更新）の6分野から10問（単一選択7問・複数選択3問） |
| Certified Application Developer（CAD） | `cad.html` | https://aki-minoru.github.io/servicenow-practice-tests/cad.html | 公式ブループリント `KB0011498`（2026年1月更新）の6分野から10問（単一選択7問・複数選択3問） |
| CIS-IT Service Management（CIS-ITSM） | `cis-itsm.html` | https://aki-minoru.github.io/servicenow-practice-tests/cis-itsm.html | 公式ブループリント `KB0011560`（2026年4月更新）の6分野から10問（単一選択7問・複数選択3問） |
| CIS-Service Mapping（CIS-SM） | `cis-sm.html` | https://aki-minoru.github.io/servicenow-practice-tests/cis-sm.html | 公式ブループリント `KB0011558`（2026年1月更新）の6分野から10問（単一選択7問・複数選択3問） |
| Certified System Administrator（CSA） | `csa.html` | https://aki-minoru.github.io/servicenow-practice-tests/csa.html | 公式ブループリント `KB0011554`（2026年1月更新）の6分野から10問（単一選択7問・複数選択3問） |

7ページ共通の内容：

- すべての選択肢に解説つき
- 画面の確認先（メニューパス）つき（確認先のある問題のみ表示）
- 公式ドキュメント検索語つき（ボタン1つでコピー）
- 分野別の正答率を結果画面に表示
- 登録不要、スマートフォン対応

## 完全版（Udemy）

各ページの結果画面から、本番と同じ問題数の完全版（Udemy の演習テスト）へ進めます。

| 試験 | 完全版の内容 |
| :--- | :--- |
| CIS-Data Foundations | 75問×6回＝全450問 |
| CIS-Discovery | 45問×6回＝全270問 |
| CIS-Event Management | 30問×6回＝全180問 |
| Certified Application Developer | 60問×6回＝全360問 |
| CIS-IT Service Management | 60問×6回＝全360問 |
| CIS-Service Mapping | 60問×6回＝全360問 |
| Certified System Administrator | 60問×6回＝全360問 |

## ファイル構成

```text
index.html           CIS-DF の無料10問（サイトのトップページ）
cis-discovery.html   CIS-Discovery の無料10問
cis-em.html          CIS-EM の無料10問
cad.html             CAD の無料10問
cis-itsm.html        CIS-ITSM の無料10問
cis-sm.html          CIS-SM の無料10問
csa.html             CSA の無料10問
README.md            このファイル
```

- ビルド不要の静的 HTML です。CSS・JavaScript・問題データはすべて各 HTML ファイルの中に入っています。
- ファイルをダブルクリックして開くだけで動きます（7つの HTML ファイルを同じフォルダに置いてください）。
- 外部のライブラリは使っていません。
- 公開サイトでは、アクセス数を把握するために GoatCounter の計測スクリプトだけを読み込みます。Cookie は使わず、個人を特定する情報は保存しません。ファイルを直接開いたときは計測されません。

## 免責事項

本サイトの問題は、ServiceNow の公式ブループリント（試験仕様書）と公式ドキュメントをもとに独自に作成した、非公式のオリジナル模擬試験です。実際の試験問題・過去問の転載や翻訳（いわゆるダンプ）はありません。

問題文・選択肢・解説の作成と見直しに AI ツールを利用し、公開前に作成者自身が確認しています。

本サイトは ServiceNow, Inc. とは提携・承認・後援の関係にありません。ServiceNow および関連する製品名・資格名は ServiceNow, Inc. の商標または登録商標です。

本サイトの点数から合否を保証・予想することはできません。受験前に必ず ServiceNow University と試験配信元（Pearson VUE）の最新案内を確認してください。
