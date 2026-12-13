# Transformer 自注意力視覺化

互動式拆解 Transformer 的 self-attention 運算流程，單一 `index.html`、零外部相依。

## 功能

- 4 組預設句子（中英文）＋自訂句子（空白分隔 token，最多 12 個）
- 點任一 token 查看它的注意力分布（長條圖、熵、最注意的 token）
- 注意力熱力圖：列為查詢 token、欄為被注意的 token，每列總和為 1
- 多頭注意力：4 個頭各自的熱力圖並列，可切換放大檢視
- 溫度（temperature）滑桿：觀察 softmax 分布如何變尖銳或變平均
- 位置編碼開關與 sinusoidal positional encoding 熱力圖
- 因果遮罩（causal mask）開關，模擬 GPT 式只能看左邊的注意力
- 顯示所選 token 的 Q / K / V 向量、單頭輸出與多頭合併（concat → W^O）輸出
- 可換一組隨機種子權重

## 運作原理

`d_model = 16`，4 個頭、每頭 `d_k = 4`。每個 token 的 embedding 由固定種子產生的隨機向量加上詞性類別向量組成（同類別 token 共享一個方向），可選擇加上縮放後的位置編碼。接著以真實矩陣乘法算出 Q/K/V，執行 scaled dot-product attention：`softmax(Q·Kᵀ / (√d_k · T)) · V`，最後合併四個頭並乘上 W^O。所有數學皆在瀏覽器中即時真實計算。

## 注意事項（誠實標示）

- Embedding 與投影權重是**玩具規模的示範值**，**不是訓練過的語言模型**；注意力圖案僅示範運算流程，不代表真實語意理解。
- 真實 Transformer 還包含殘差連接、LayerNorm、前饋網路與多層堆疊，本頁未呈現。
- 本頁為教育／示範用途，請勿用於正式分析或決策。
