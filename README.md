# SID Finder — Japan Departure Assistant

**[▶ SID Finderを開く](https://zeas0608.github.io/SID/)**

VATSIM専用の出発管制支援ツール。出発空港・航法方式・滑走路を選択し、最初のWaypointを入力してSID、Transition、Initial ALT候補を検索できます。

## 最初の設定

1. 上のリンクを開き「データ管理 / AIRAC」を選択。
2. SWIMの `AD2_Separate.zip` を選択。適用日を確認して「チャート解析」を押す。PC推奨。まず対象空港に `RJFK RJSS RJGG` を入力して試すこともできます。
3. 空港別移管高度表の対象タブのGoogle Sheets URLを貼り付け、「シートから取得を試す」を押す。直接取得できない場合は「CSVを開く」で保存したCSVを選択し、「CSV解析」を押す。
4. 検索タブへ移動。空港、RNAV/CONV、必要に応じ滑走路を選び、Waypointを入力します。経路条件があるときは後続の航空路も入力できます。
5. 更新時は新しいZIPと高度表を読み込み直してください。データは端末のブラウザ内に保存されます。JSONバックアップで別端末に移行可能です。

## 公開設定（管理者・初回のみ）

GitHub の [Settings → Pages](https://github.com/zeas0608/SID/settings/pages) を開き、Source を **Deploy from a branch**、Branch を **main**、Folder を **/(root)** にして Save。公開が完了すると冒頭のリンクから起動できます。

## 実装と制約

- JSZip / PDF.js でSID PDFの先頭ページのテキストを解析。画像のみのPDF、複雑な複数SID・滑走路別経路は未対応の場合があります。
- 同一空港の複数スナップショットから指定日以前の新しい版を選択。
- 移管高度表の出発欄（G〜L列）から経路ごとの最初の高度候補を抽出。移管高度は必ずしもInitial ALTではありません。複数条件、未抽出、SOP未確認を区別して使用してください。
- 原本・抽出データは公開リポジトリに収録しません。読み込みはブラウザ内で行います。解析ライブラリの取得にはインターネットが必要です。
- Google Sheetsへの直接アクセスは権限・CORSに依存します。自動同期やSWIMへの自動ログインは未実装です。
- VATSIMのみ。実際の航空管制・航法には使用禁止。正式なVATJPN SOPおよびチャートを確認してください。
- 開発段階の候補検索ツールであり、全空港・全手順の正確性は未検証です。

