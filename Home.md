# hanLP API

header 均帶入 Content-Type: application/json

## 分詞/文法工具

* ###繁中
>http://<serverIP>/tcSegment

* ###簡中
>http://<serverIP>/segment

* ###名稱優先
>http://<serverIP>/translatedName

* ###日本名稱優先
>http://<serverIP>/jpName

* ###單一字詞詞性
>http://<serverIP>/indexTokenizer

* ###NLP 分詞
>http://<serverIP>/nlpTokenizer

* ###優先分出url
>http://<serverIP>/urlTokenizer

* ###優先分出量詞
>http://<serverIP>/quantifier

* ###優先分出組織
>http://<serverIP>/org

* ###優先分出地名
>http://<serverIP>/place


使用方式:

送出
```
{
  "content":"要分析的內文"
}
```

  回傳
```
{
  "response": [
    "要/v",
    "分析/vn",
    "的/ude1",
    "內文/n"
  ]
}
```

- - - -
* ## 文章關鍵字
>http://<serverIP>/keyword

使用方式:
  帶入文章(content)及關鍵字數量(num)

送出
```
{
    "content":"小學的時候老師教過，寫作文要有重點。現代人在網路上講重點時會講三次，因為很重要，所以講三次",
    "num": 4
}
```

  回傳
```
{
  "response": ["重點", "現代", "網路", "寫作文"]
}
```
- - - -

* ##分析並回傳片語
>http://<serverIP>/phrase

    使用方式:
      帶入文章(content)及片語數量(num)，格式同上
- - - -

* ## 文章總結
>http://<serverIP>/summary

    使用方式:
      帶入文章(content)及結語數量(num)，格式同上
- - - -

* ## 文字轉換
>http://<serverIP>/convert/2tc
>
>http://<serverIP>/convert/2sc
>
>http://<serverIP>/convert/tw2s
>
>http://<serverIP>/convert/s2tw
>
>http://<serverIP>/convert/hk2s
>
>http://<serverIP>/convert/s2hk
>
>http://<serverIP>/convert/hk2tw
>
>http://<serverIP>/convert/tw2hk
>
>http://<serverIP>/convert/t2tw
>
>http://<serverIP>/convert/t2hk
>
>http://<serverIP>/convert/tw2t
>
>http://<serverIP>/convert/hk2t

