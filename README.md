# untitled-title-screen-anniversary-3rd-bg

プロジェクトセカイのタイトル画面（title_screen/anniversary_3rd_bg）アセットを配置するリポジトリ。

## 中身

公式アセット（アセットバージョン7.1.0.95時点、全9バンドル）から抽出した画像を、バンドル単位のフォルダに配置しています。

- バンドル名のフォルダへ、そのバンドルに含まれる画像をそのままの名前で置いています
- `bundles/`フォルダに、バンドル本体（復号済みのファイル）もそのまま置いています
- `index.json`に、全ファイルのパス・SHA-256・サイズ・寸法の一覧があります
- `repo.json`に、このリポジトリの種別とURLの組み立て方が書いてあります
- 100MBを超えるファイルは、元の名前＋`.part-000`のような連番の部品に分割して置いています。戻すときは部品を連番順に連結し、全体が`index.json`に記録されたSHA-256と一致するか確認してください
配信はGitHub Pages経由です（https://untitled-world.github.io/untitled-title-screen-anniversary-3rd-bg/）。
