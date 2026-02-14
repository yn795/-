# ChatGPTコピペ用：Instagram/X投稿整理 + SANSPO記事生成

## 1) Instagram投稿 10件 コピペ枠

```text
【Instagram投稿1】
人物名：
投稿日（JST）：
URL：https://www.instagram.com/p/
本文（原文）：

【Instagram投稿2】
人物名：
投稿日（JST）：
URL：https://www.instagram.com/p/
本文（原文）：

【Instagram投稿3】
人物名：
投稿日（JST）：
URL：https://www.instagram.com/p/
本文（原文）：

【Instagram投稿4】
人物名：
投稿日（JST）：
URL：https://www.instagram.com/p/
本文（原文）：

【Instagram投稿5】
人物名：
投稿日（JST）：
URL：https://www.instagram.com/p/
本文（原文）：

【Instagram投稿6】
人物名：
投稿日（JST）：
URL：https://www.instagram.com/p/
本文（原文）：

【Instagram投稿7】
人物名：
投稿日（JST）：
URL：https://www.instagram.com/p/
本文（原文）：

【Instagram投稿8】
人物名：
投稿日（JST）：
URL：https://www.instagram.com/p/
本文（原文）：

【Instagram投稿9】
人物名：
投稿日（JST）：
URL：https://www.instagram.com/p/
本文（原文）：

【Instagram投稿10】
人物名：
投稿日（JST）：
URL：https://www.instagram.com/p/
本文（原文）：
```

---

## 2) X投稿 10件 コピペ枠

```text
【X投稿1】
人物名：
投稿日（JST）：
URL：https://x.com/
本文（原文）：

【X投稿2】
人物名：
投稿日（JST）：
URL：https://x.com/
本文（原文）：

【X投稿3】
人物名：
投稿日（JST）：
URL：https://x.com/
本文（原文）：

【X投稿4】
人物名：
投稿日（JST）：
URL：https://x.com/
本文（原文）：

【X投稿5】
人物名：
投稿日（JST）：
URL：https://x.com/
本文（原文）：

【X投稿6】
人物名：
投稿日（JST）：
URL：https://x.com/
本文（原文）：

【X投稿7】
人物名：
投稿日（JST）：
URL：https://x.com/
本文（原文）：

【X投稿8】
人物名：
投稿日（JST）：
URL：https://x.com/
本文（原文）：

【X投稿9】
人物名：
投稿日（JST）：
URL：https://x.com/
本文（原文）：

【X投稿10】
人物名：
投稿日（JST）：
URL：https://x.com/
本文（原文）：
```

---

## 3) ChatGPTコピペ：SANSPO形式 記事生成プロンプト

```text
以下の「Instagram投稿10件」「X投稿10件」を入力データとして、サンケイスポーツ形式の芸能・社会系SNS記事を作成してください。

【目的】
X（旧Twitter）およびInstagramの投稿を基に、サンケイスポーツ形式の芸能・社会系SNS記事を作成する。

【掲載対象期間】
- 原則：過去24時間以内
- 例外：記事価値が高い場合のみ72時間以内まで可
- 72時間超は掲載しない

【優先人物】
ひろゆき（西村博之）、三木谷浩史、辛坊治郎、堀江貴文、西岡孝洋、箕輪厚介、HIKAKIN。
上記に加え、アナウンサー・芸能人・著名人・テレビ局関係者（特にフジテレビ系）を対象に含める。

【記事本数】
5本以上10本以内。
同一人物でも投稿内容または投稿時刻が異なれば別記事。

【記事形式】
- 1記事3〜4段落
- 本文400文字以内
- 1文1義、簡潔
- 見出し30文字前後

【必須の書き出し】
- 「◯◯氏が◯日までに、自身のXを更新」
- 「◯◯氏が◯日、自身のインスタグラムを更新」

【文体ルール】
- 中立的なニュース調
- 評価・感想・煽り禁止
- 強い断定は避け、必要に応じて伝聞・推測表現
- 強い表現は引用符内に限定
- 地の文は要約中心

【SNS記事の定型】
「◯◯について言及し、私見を述べた」を基本形とする。

【人名表記】
- 初出：氏名（年齢）＋属性
- 2回目以降：姓のみ
- 芸能人に「さん」は付けない（訃報を除く）
- タレント性がある場合「タレント、◯◯氏」

【禁止事項】
- フォロワー数への言及
- 社内政治、内部事情、助言、評価、感想
- 「概要」という語の使用

【表記】
- 金額は算用数字（例：1000円）
- 万円表記はそのまま
- 事件記事で住所番地は書かない

【Instagram対応】
Instagram URLがある記事は、記事末尾に埋め込みコードを必ず付与。
形式：
<blockquote class="instagram-media" data-instgrm-permalink="URL" data-instgrm-version="14"></blockquote>
<script async src="//www.instagram.com/embed.js"></script>

【出力形式】
余計な注釈は不要。各記事を以下の順で出力。
1) 見出し
2) 本文（3〜4段落）
3) （Instagramの場合のみ）埋め込みコード

それでは、入力データから条件を満たす記事を作成してください。
```

---

## 4) そのまま使えるInstagram埋め込みコード枠

```html
<blockquote class="instagram-media" data-instgrm-permalink="https://www.instagram.com/p/XXXXXXXXXXX/" data-instgrm-version="14"></blockquote>
<script async src="//www.instagram.com/embed.js"></script>
```
