# 記事中に注意点などをハイライトしたい場合

## 記法

[こちら](https://mmistakes.github.io/minimal-mistakes/docs/utility-classes/)の**Notice**の記法を使うことで、記事の文章をハイライトできます。

1. 文を書く
2. 文を\*\*で囲む
3. 文の最後に{: .notiece--XXXX}を書く

タイプ | Class | ハイライト色
--- | --- | ---
Default |	.notice | 薄いグレー
Primary |	.notice--primary |　濃いグレー
Info |	.notice--info | 水色
Warning |	.notice--warning | オレンジ
Success |	.notice--success | 緑
Danger |	.notice--danger |　赤

## 書き方

```
- **ここはハイライトされます**{: .notice-primary}
```

上記クラスを、どのケースで、どう使い分けるかは、ガイドラインが必要だと思います。

## サンプル

[救援物資のページ](https://cheerup-ehime.github.io/rescuesupply/)にサンプルとしてハイライトさせてます。

## 色味の例

![](https://i.gyazo.com/3da3020f9bdb6cd2b986821184619f76.png)