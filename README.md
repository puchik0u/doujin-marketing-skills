# doujin-marketing-skills

ぷちぷち工房による、FANZA、DLsite、BOOTHなどで同人作品を販売するクリエイター向けの、AIエージェント用スキル集です。

タイトル、サムネイル文字、商品説明、タグ、サンプル選び、発売前チェックに加え、発売直後の新作観測までを、作品の内容と一致する形で整えるための手順をまとめています。

> 本リポジトリは成人向け作品を扱うクリエイター向けの販売・編集支援を目的としています。露骨な画像や文章を収録するものではありません。登場人物は成人であることを前提とし、各販売先の現在の規約と審査基準を確認して使ってください。

## 収録スキル

| スキル | 用途 |
|---|---|
| `doujin-title-psychology` | 心理学の型18項目から、作品に合うものだけを選んでタイトルとサムネ文字を作る |
| `doujin-product-page` | タイトル、サムネ、説明文、タグ、サンプル、価格表示を一つの商品ページとして整える |
| `doujin-release-checklist` | 権利、年齢設定、AI生成の表示、ファイル、メタデータ、告知、発売後記録を発売前に確認する |
| `doujin-new-release-radar` | 発売直後の新作を同日コホートで比べ、紹介候補、競合調査、次回作の企画材料を選ぶ |
| `doujin-sns-attraction-funnel` | 集客投稿と販売告知を分け、プロフィール、固定投稿、自己返信リンクから販売先へつなぐ |

## こんな時に使う

- 一次創作で、タイトルだけでは属性や関係性が伝わらない
- タイトルが長くなりすぎて、冒頭で何の作品か分からない
- サムネ文字がタイトルの繰り返しになっている
- 説明文、タグ、サンプル画像の訴求がばらばらになっている
- セール、限定、人気、監修などの表現が事実と合っているか確認したい
- 発売後に、どのタイトルとサムネが効いたか記録して次回へ活かしたい
- ランキングに載る前に、発売直後で動いている新作を見つけたい
- 紹介候補や競合作品を、発売日と経過時間をそろえて比べたい

## インストール

リポジトリ公開後は、対応するスキルインストーラーで追加できます。

```bash
npx skills add <owner>/doujin-marketing-skills --list
npx skills add <owner>/doujin-marketing-skills --skill doujin-title-psychology
```

GitHub CLIを使う場合:

```bash
gh skill install <owner>/doujin-marketing-skills doujin-title-psychology
```

手動で使う場合は、`skills/<skill-name>/` フォルダを、利用するエージェントのスキル配置先へコピーしてください。

- Claude Code: `.claude/skills/` または `~/.claude/skills/`
- Codex: `.agents/skills/` または `~/.agents/skills/`
- GitHub Copilot: `.github/skills/`、`.claude/skills/`、`.agents/skills/` のいずれか

## 使い方の例

```text
この作品のタイトル案を doujin-title-psychology で作って。
属性は大学生ギャル、関係性は彼氏持ちで元いじめっ子、
きっかけは再会した夜、変化は主人公に夢中になること。
形式はセリフ付き200枚。サムネ文字も分けて出して。
```

出力では、本命案、角度の違う別案、サムネ文字、タグと説明文で補う検索語、使わなかった表現の理由を分けて提示します。

## 設計方針

- 心理効果の名前を並べるのではなく、関係性、場面、変化として読めるタイトルにする
- 18項目すべてを詰め込まず、作品に合う3項目から5項目だけを選ぶ
- 人気、実績、監修、限定、セール、収録数、内容は、事実と一致するものだけを書く
- 一次創作では、タイトルだけで「誰が、誰に、どう変わったか」が分かる形を優先する
- 販売先の規約、文字数、禁止表現、表示方法は変わるため、確定前に現在の画面と規約を確認する
- 売上や反応を比べる時は、期間、販売先、セール有無、形式をそろえて記録する

## English summary

Agent skills for doujin creators and promoters working with platforms such as FANZA, DLsite, and BOOTH. The skills help draft product titles, thumbnail text, product descriptions, tags, sample selections, and release checklists, and observe new releases by same-day cohort while keeping claims accurate and consistent with the work itself.

## 商標と出典について

FANZA、DLsite、BOOTHなどの名称は、各権利者の商標または登録商標です。本リポジトリは各販売先の公式プロジェクトではありません。

タイトル心理学スキルの作成にあたり、けるべろす（@ker6eros）のX投稿を着想のきっかけとして参照しました。新作観測スキルの作成にあたり、わにやま（@waniyama_affi）のX投稿も着想のきっかけとして参照しました。本文と例文は本リポジトリ向けに独自に整理したものです。

- https://x.com/ker6eros/status/2137453770212831289
- https://x.com/waniyama_affi/status/2137506368265286118

## ライセンス

MIT Licenseです。
