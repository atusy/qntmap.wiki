
# 編集権限

GitHubアカウントをお持ちの方であれば、誰でも編集できます。

# 書式

書式はGitHub Flavored Markdown記法です。

主な記法は下記を参考にして下さい。

- 非公式（日本語）
    - [翻訳 GitHub Help - GitHub Flavored Markdown - Qiita](http://qiita.com/qurage/items/a2f3f52c60d7c64b2e08)
- 公式（英語）
    - [Basic writing and formatting syntax - User Documentation](https://help.github.com/articles/basic-writing-and-formatting-syntax/)
    - [GitHub Help](https://help.github.com/categories/writing-on-github/)
    - GitHub Wiki独特の記法: [GitHub Help](https://help.github.com/categories/wiki/)

## GitHub Flavored Markdownが未サポートな記法について

HTMLによりマークアップします。

### 上付き・下付き

```html
上付きにする部分は、<sup> と </sup> に挟みます

下付きにする部分は、<sub> と </sub> に挟みます
```

上付きにする部分は、<sup> と </sup> に挟みます

下付きにする部分は、<sub> と </sub> に挟みます

### 注釈をつける<sup name="a1">[1](#f1)</sup>

```html
<sup name="a1">[1](#f1)</sup>
<b name="f1">1</b> 注釈の内容をここに [↩](#a1)
```

# 注釈

<b name="f1">1</b> https://stackoverflow.com/questions/25579868/how-to-add-footnotes-to-github-flavoured-markdown#comment52533226_32119820 [↩](#a1)