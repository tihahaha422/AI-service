# 踩點資料整理器

這是一個輕量的 Python 腳本，用來把社群貼文（多行輸入）解析成結構化的踩點資料（JSON）。腳本透過本機啟動的 Ollama/兼容 OpenAI API 的模型（範例使用 `mistral`）進行語意解析，並用 OpenCC 將輸出轉為台灣繁體中文。

主要功能
- 清洗貼文（移除 hashtag、emoji、特定符號、過多空白）
- 呼叫模型解析貼文，輸出指定格式的 JSON（嚴格欄位與規則）
- 支援多行貼文貼上輸入（遇到空白行結束）

程式檔案
- main script:（範例檔案內容如題主提供的程式）

快速開始（範例）
1. 安裝 Python（建議 3.8+）
2. 安裝相依套件
```bash
pip install openai opencc-python-reimplemented
```

3. 啟動 Ollama（或本機可相容的 OpenAI-like 伺服器），並載入你要使用的模型（範例使用 `mistral`），確保伺服器監聽在 `http://localhost:11434/v1`（或修改程式內 `base_url`）。

4. 編輯程式內的 API 設定（預設程式使用）：
```python
client = OpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama"
)
```
- 你可以改為從環境變數讀取 api_key，或依實際情形調整 `base_url` / `model`。

5. 執行腳本並貼上貼文內容（輸入空白行結束）：
```bash
python your_script.py
```

輸入範例
```
今天去了奇美博物館，真的超美！看到 DK 和 Woozi 在館內拍照😍
#旅行 #台南
```

預期輸出（範例）
```json
{
  "place": "奇美博物館",
  "address": "",
  "city": "Unknown",
  "country": "Unknown",
  "group": [
    "SEVENTEEN"
  ],
  "member_specific": [
    "DK",
    "Woozi"
  ],
  "description": "貼文提到作者曾到奇美博物館並看到 SEVENTEEN 的成員在館內拍照。",
  "visited": true,
  "source_text": "今天去了奇美博物館，真的超美！看到 DK 和 Woozi 在館內拍照"
}
```

JSON 輸出結構（必須欄位，並請勿刪減）
- place: string
  - 若貼文中出現明確地名（例：奇美博物館、涉谷、台北小巨蛋），請直接使用貼文中的名稱。
  - 不要用地址替代地名。
- address: string
  - 若原文沒有明確地址，必須為空字串 `""`。
- city: string
  - 若貼文沒有明確 city 資訊，請填 `"Unknown"`。
- country: string
  - 若貼文沒有明確 country 資訊，請填 `"Unknown"`。
- group: array[string]
  - 若貼文提到團體名稱（但沒提到具體成員），放團體名稱。
  - 若貼文提到成員，group 必須填入該成員所屬團體（例如提到 DK、Woozi → group 將包含 SEVENTEEN）。
- member_specific: array[string]
  - 若貼文提到具體成員（例如 DK、Woozi、Mingyu），把成員名稱放在此欄。
- description: string
  - 1–2 句的中文摘要，描述貼文內容。
- visited: boolean
  - 如果貼文語氣包含「曾去過 / 去過 / 拍攝地 / 出現過」等表示拜訪或曾在該地出現，則為 `true`，否則 `false`。
- source_text: string
  - 經過清洗（移除 hashtag、emoji、額外符號、整理空白等）後的原文文字。

重要解析規則（與程式內 Prompt 保持一致）
1. place 若為地名，請使用原文地名，不可自己產生或杜撰地址當地名。
2. 原文若無 address，address 必須為空字串。
3. city / country 若無明確資訊，填入 "Unknown"（字串）。
4. 成員與團體偵測需精準：
   - 若有具體成員名稱 → 放入 member_specific，並在 group 填入該成員所屬團體。
   - 若只有團體名稱（例如 TWICE）未提成員 → 將團體放入 group。
5. 切勿輸出已廢除或未列入 schema 的欄位（例如 `related_idols`）。
6. description 為 1–2 句中文摘要。
7. visited 規則如上。

清洗規則（clean_post）
- 移除 hashtag（例如 `#旅行`）
- 移除 emoji（大範圍 unicode）
- 移除特定符號：•⭐✨◆▶▷◉🔹🔸📍📌👉➡️💡🔥 等
- 合併多個空白為單一空格並去除收尾空白

錯誤處理
- 程式會嘗試將模型回傳轉成 JSON (使用 OpenCC 轉繁體)。
- 若解析 JSON 失敗，會在終端印出 AI 的原始輸出（便於除錯），並回傳 None。

建議改善（非必要，但推薦）
- 把固定的 `api_key` 改為從環境變數讀取（安全性更高）。
- 加入更完善的成員→團體對應資料（資料庫或字典）以提升準確度。
- 加上 CLI 選項（例如指定 model、base_url、輸入檔案等）。
- 若模型易回傳非合法 JSON，可在 prompt 中要求使用 JSON Schema 或加入多次重試 / 修正機制。
