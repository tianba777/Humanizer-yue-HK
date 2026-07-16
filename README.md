# Humanizer 粵語（香港）

將生硬、模板化或帶 AI 腔的中文，改成自然香港粵語，同時保留原文事實、語氣、格式同實質內容。

呢個 skill 參考 Humanizer 系列專案，再針對香港粵語重新設計。佢唔係將繁體中文逐字換成粵字，亦唔會靠堆砌語氣詞、潮語或者 English 扮地道。

## 主要特點

- 保留人名、數字、日期、金額、否定、條件、因果、連結、引用同格式。
- 按整句重寫，避免「的 → 嘅」、「是 → 係」式機械替換。
- 刪走冇實質內容嘅宣傳腔，而唔係換一批近義詞繼續包裝。
- 分辨香港繁體書面語、自然書面粵語同口語，按用途選擇語域。
- 保留自然 code-mixing，但唔會為咗製造「港味」亂加 English。
- 唔會新增調查、用戶回饋、親身經歷、例子或者本地背景。
- 唔承諾避過 AI 偵測器，亦唔會單憑寫作模式判定作者身份。

## 三種語域

| 模式 | 適用情況 | 寫法 |
|---|---|---|
| `light` | 公告、報告、商務、教育、技術、法律 | 香港繁體書面語；去 AI 腔，但唔強行加入粵字同句末助詞 |
| `standard` | 一般「粵語版」、博客、解說、電郵、社交內容 | 自然書面粵語；使用常見香港粵語語法同字詞，語氣詞克制 |
| `spoken` | 私訊、字幕、角色對白、口播稿、輕鬆帖文 | 接近自然口語；可以保留停頓、語氣詞同合乎語境嘅 code-mixing |

未指定模式時，skill 會按用途判斷；一般「粵語版」預設使用 `standard`。

## 安裝

將 repo clone 到 Codex skills 目錄：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/tianba777/Humanizer-yue-HK.git ~/.codex/skills/humanizer-yue-hk
```

重新開啟 Codex，令佢重新載入 skills。

如要更新：

```bash
git -C ~/.codex/skills/humanizer-yue-hk pull
```

## 用法

直接指定 `$humanizer-yue-hk`，貼上原文同要求：

```text
使用 $humanizer-yue-hk 將以下文字改成自然香港粵語，保留事實、語氣同 Markdown 格式：

［原文］
```

亦可以指定語域：

```text
使用 $humanizer-yue-hk，以 light 模式潤色以下服務公告，只去 AI 腔，唔好改動日期、影響範圍同處理方法。
```

```text
使用 $humanizer-yue-hk，以 spoken 模式改寫以下字幕，保留角色語氣同原有 English，但唔好額外加潮語。
```

如果只係想審閱現有粵語，可以要求佢指出「書面中文加粵字」、語域跳變、助詞濫用或者假港式 English 等問題，唔一定要重寫全文。

## 改寫原則

1. 先鎖定原文嘅事實、數字、專名、邏輯、語氣同格式。
2. 判斷用途同讀者，再選擇 `light`、`standard` 或 `spoken`。
3. 找出宣傳腔、模板句、模糊權威、過度排比同粵語失真。
4. 按整句語法、詞序同節奏重寫，唔做逐字替換。
5. 內部核對事實同語域後，預設只輸出最終稿。

完整規則見 [SKILL.md](SKILL.md)。

## 目錄

```text
Humanizer-yue-HK/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── ai-patterns.md
│   ├── sources.md
│   └── yue-hk-style.md
├── LICENSE
└── README.md
```

- [references/yue-hk-style.md](references/yue-hk-style.md)：香港粵語用字、句法、語域、助詞同 code-mixing 指南。
- [references/ai-patterns.md](references/ai-patterns.md)：AI 腔、宣傳腔、模板結構同粵語專屬失真檢查表。
- [references/sources.md](references/sources.md)：上游版本、香港粵語資料來源同使用邊界。

## 邊界

- 呢個 skill 唔係粵語正字認證工具，亦唔會聲稱某個常見變體係唯一正確寫法。
- 法律條文、合約、引文或者需要逐字保留嘅內容，只會改用戶明確授權嘅部分。
- 正式內容如果冇明確要求改成粵語，會採用較克制嘅 `light` 模式。
- HKSCS、語料庫同字典只用作字符、用字同實際語言參考，唔代表存在單一官方粵語正字法。

## 參考專案

- [blader/humanizer](https://github.com/blader/humanizer)
- [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh)
- [kevintsai1202/Humanizer-zh-TW](https://github.com/kevintsai1202/Humanizer-zh-TW)

詳細版本、語言資料同設計依據見 [references/sources.md](references/sources.md)。

## License

[MIT License](LICENSE)
