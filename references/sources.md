# 來源、版本與使用邊界

## 上游版本

本 skill 的通用 AI 寫作模式參考以下 MIT 專案，並針對香港粵語重新設計語域、用字、語法、code-mixing、保真和輸出流程：

- `blader/humanizer` main `1b48564898e999219882660237fde01bf4843a0f`（2026-06-29）：https://github.com/blader/humanizer/tree/1b48564898e999219882660237fde01bf4843a0f
- `op7418/Humanizer-zh` main `91f3d394db8419c20d67ebe22a96cf8fee0a404b`（2026-01-19）：https://github.com/op7418/Humanizer-zh/tree/91f3d394db8419c20d67ebe22a96cf8fee0a404b
- `kevintsai1202/Humanizer-zh-TW` main `ef82d8c8eba3509d0830e8793ceb641b0fd8a174`（2026-05-18）：https://github.com/kevintsai1202/Humanizer-zh-TW/tree/ef82d8c8eba3509d0830e8793ceb641b0fd8a174
- Wikipedia / WikiProject AI Cleanup, `Signs of AI writing`：https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing

查核日期：2026-07-16。完整 MIT notice 見 skill 根目錄的 `LICENSE`。

## 香港粵語資源

### 字符與用字

- 香港特區政府，《香港增補字符集》：https://www.ccli.gov.hk/tc/hkscs/what_is_hkscs.html
  - HKSCS 收錄本地特有字符，包括粵方言用字；它處理字符可用性，不代表存在唯一官方粵語正字法。
- 香港中文大學，《粵語審音配詞字庫》：https://humanum.arts.cuhk.edu.hk/Lexis/lexi-can/main.php
  - 用於核對字音、配詞和香港口語讀音。
- 粵典 `words.hk`，關於粵典：https://words.hk/base/about/
  - 描述香港實際用法和多種寫法；用於變體與現代慣用法參考，不當成規範法令。

### 拼音與語料

- 香港語言學學會，Jyutping：https://lshk.org/jyutping-scheme/
  - 只有用戶要求發音、教學或羅馬字時才輸出 Jyutping。
- CUHK，Hong Kong Cantonese Child Language Corpus：https://www.arts.cuhk.edu.hk/~lal/corpora.html
- PyCantonese，Hong Kong Cantonese Corpus：https://docs.pycantonese.org/stable/data.html
- `Cifu`，香港粵語頻率詞典：https://aclanthology.org/2020.lrec-1.375/

### 語法與語域

- CUHK / HKU，Cantonese Grammar：https://www.cuhk.edu.hk/lin/cbrc/CantoneseGrammar/home.htm
- CUHK，Aspects of Cantonese Grammar：https://research.cuhk.edu.hk/en/publications/aspects-of-cantonese-grammar-2/
- 香港立法會，Official Record 語體轉換說明：https://www.legco.gov.hk/en/education/understand/brief/factsheet19.html
  - 正式會議紀錄會把口語粵語轉成書面中文並避免扭曲原意，證明正式書面用途和逐字口語是兩個目標。
- 香港教育局，第二語言學習架構下的中文寫作：https://www.edb.gov.hk/attachment/tc/curriculum-development/kla/chi-edu/second-lang/SL_writing.pdf
  - 粵語有不同正式程度，同篇文字無意混合語體會影響表達。

### 粵英 code-mixing

- CUHK，Cantonese Express：https://www.ilc.cuhk.edu.hk/workshop/Chinese/Cantonese/CantoneseExpress/characteristics/p2.aspx
  - 展示香港口語中 English 名詞、動詞和形容詞的實例，也指出替換不能任意類推。
- CUHK，CUMIX Cantonese-English corpus：https://research.cuhk.edu.hk/en/publications/development-of-a-cantonese-english-code-mixing-speech-corpus-4/
  - 支持「code-mixing 常見但受場景限制」的設計。

## 邊界

- 本 skill 不是粵語正字認證工具，也不宣稱某個常見變體是唯一正確寫法。
- HKSCS 證明字符可用，不等於政府為每個粵語詞指定唯一字形。
- 語料描述實際語言，不代表所有口語寫法都適合公文、法律或教育文本。
- AI 寫作模式只供編輯判斷，不可用來確定作者身份或承諾繞過偵測器。
