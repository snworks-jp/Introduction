# 016 GA4で、自分のアクセスを除外できるようにする

- 対象: 全ページの `<head>` にあるGA4のタグ（`index.html`、`pages/*.html`、`blog/*.html`、`blog/index.html`）、`scripts/release.py`（`INDEX_TMPL` の `<head>`）、`scripts/template-curation.html`
- 優先度: 中（数字を信じられるようにするため。013のアフィリエイトの効果測定にも必要）
- 作成日: 2026-11-27
- 番号について: 015は、ScoreMateの独自ドメイン（app.snworks.jp）の依頼書として、空けてある（まだ未作成）。
- 関連: 014（独自ドメイン。同じ `<head>` を触る）、013、011。実施の順番は、他の依頼と同じファイルを触るので調整する。

## 背景（GA4で分かったこと）
- 過去28日（10/30〜11/26）の表示回数376のうち、旧トップ `/Introduction/` の230回は、4ユーザーによるもの（1人あたり約58回）。
  二階堂さん本人の確認作業とみられ、実際の読者の数字を、押し上げている。
- 大阪・神戸の人間らしいアクセスの大半も、二階堂さん本人の端末・ブラウザとみられる。
- 本人のアクセスと、他人のアクセスが、区別できない。このままでは、検索からの訪問や、アフィリエイトの効果を判断できない。
- 海外のデータセンターからのロボットのアクセス（Ashburn、Warsaw、Boardman など）も、一部が数に入っている。これは本依頼の対象外（下の「範囲に含めないもの」）。

## 方針
- **IPアドレスでの除外は使わない。** 自宅・職場・スマホで、IPが変わるため、漏れが出やすい。
- **ブラウザごとの目印で、除外する。** 二階堂さんが、一度だけ特定のURLを開くと、そのブラウザに目印（`localStorage`）が付く。
  目印があるブラウザからのアクセスには、GA4のイベントに `traffic_type: internal` を付け、GA4の「データフィルタ」で除外する。
- 目印は、個人を特定する情報ではない（「自分のブラウザです」という印だけ）。外部には送らない。

## 管理者への依頼（サイトの変更）

### 1. 目印の付け外し
- どのページでも、URLに `?internal=1` が付いていたら、`localStorage` に `sn_internal` = `1` を保存する。
  `?internal=0` が付いていたら、削除する。
- 保存・削除のあと、アドレスバーから、`internal` のパラメータを消す（`history.replaceState`）。ページの転送や再読み込みは、しない。
- `localStorage` が使えない場合（プライベートブラウズなど）でも、エラーを出さずに動く（`try/catch`）。

### 2. GA4のタグに、`traffic_type` を付ける
- 既存のGA4のタグ（測定ID `G-BRLV8TND0G`、変更しない）の `gtag('config', ...)` の**直前**で、目印を読む。
  目印がある場合だけ、`traffic_type: 'internal'` を、設定に含める。
  ```html
  <script>
    (function () {
      var internal = false;
      try {
        var q = new URLSearchParams(location.search).get('internal');
        if (q === '1') localStorage.setItem('sn_internal', '1');
        if (q === '0') localStorage.removeItem('sn_internal');
        internal = localStorage.getItem('sn_internal') === '1';
        if (q !== null) {
          var u = new URL(location.href);
          u.searchParams.delete('internal');
          history.replaceState(null, '', u.pathname + u.search + u.hash);
        }
      } catch (e) {}
      window.__snInternal = internal;
    })();
  </script>
  ```
  そのうえで、既存の `gtag('config', 'G-BRLV8TND0G')` を、次の形に変える（既存の書き方に合わせて調整）。
  ```js
  gtag('config', 'G-BRLV8TND0G', window.__snInternal ? { traffic_type: 'internal' } : {});
  ```
- 既存のタグが、他の設定（`anonymize_ip` など）を持っている場合は、それらを残したまま、追加する。
- 全ページ（`index.html`、`pages/*.html`、`blog/*.html`、`blog/index.html`）と、`release.py` の `INDEX_TMPL`、`scripts/template-curation.html` に、同じ内容を入れる。
  今後の新しい記事にも、自動で入るようにする。
- `googleb39988c901ff592a.html` は、触らない。
- ページの見た目、JSON-LD、canonical、フッターは、変更しない。

### 3. 管理者の確認
- `release.py --no-release` を2回続けて実行し、冪等（2回目に差分が出ない）なことを確認する。
- 目印が付いていないブラウザで、これまでどおりGA4にイベントが送られること（リアルタイムで確認）。

## 二階堂さんがやること（GA4側。管理者はやらない）
サイトの変更が公開されたあとに、行う。
1. **目印を付ける**: 自分が使う、すべてのブラウザ・端末で、一度ずつ `https://snworks.jp/?internal=1` を開く。
   （PC、スマホ、インストールしたアプリの画面、確認用のブラウザ。ブラウザごとに必要。ドメインが変わったので、新しいドメインでやり直す。）
2. **GA4の内部トラフィックの定義**: 管理 → データストリーム → 該当のストリーム → タグ設定を行う → 内部トラフィックの定義 → 新規作成。
   ルール名 `internal`、`traffic_type` の値 `internal`、IPの条件は、空欄でよい（目印だけで判定する）。
   （画面の構成は、GAの更新で変わることがある。）
3. **データフィルタ**: 管理 → データの設定 → データフィルタ → 「Internal Traffic」のフィルタ。状態は、**最初は「テスト」**にする。
   - 「有効」にすると、除外されたデータは、あとから取り戻せない。数日後にテストの結果を確認してから、有効にする。
4. 数日後に、探索またはレポートで、`テストデータのフィルタ名` を見て、自分のアクセスが、除外対象になっていることを確認し、「有効」にする。

## 確認項目
1. `?internal=1` を開くと、アドレスの `internal` が消え、ページは通常どおり表示される。
2. 目印のあるブラウザで、GA4のDebugViewまたはリアルタイムに、`traffic_type = internal` のイベントが出る。
3. 目印のないブラウザでは、`traffic_type` が付かない。
4. `?internal=0` で、目印が外れる。
5. 全ページに、同じ内容が入っている。`release.py` が冪等。
6. 演奏会カレンダーの動作（予定の読み込み、投稿フォーム）に、影響がない。
7. GA4の測定IDが、変わっていない。

## 範囲に含めないもの
- **ロボットのアクセスの除外。** 海外のデータセンターからのアクセスは、GA4側で完全には除外できない。
  別の方法（国・市区町村のレポートで確認する）で扱う。
- 計測の追加（アフィリエイトのリンクのクリックなど。013の範囲）。
- Search Consoleの設定、サイトの文言の変更。

## 理由・根拠
- 今のGA4の数字は、本人のアクセスが多くを占め、検索から来る少数の読者の動きが、見えにくい。
- 静的なサイト（GitHub Pages）では、サーバー側で除外できないため、ブラウザの目印で判断する。
- 013（アフィリエイト）の効果測定や、記事の効果の判断に、使える数字が必要になる。
