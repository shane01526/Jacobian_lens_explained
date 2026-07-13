# Jacobian Lens Explained

Anthropic 論文《Verbalizable Representations Form a Global Workspace in Language Models》
(Gurnee, Sofroniew, …, Lindsey, 2026-07-06) 的繁體中文解析網站，純靜態單頁、無需 build。

## 頁面

| 檔案 | 內容 |
|------|------|
| `index.html` | **站會技術分享版**（首頁）— 4 段敘事、約 10 分鐘：背景 → 與過去技術差異 → 運算方式 → 實驗與結果 |
| `full.html`  | **完整深度解析版** — 9 節，含結構驗證、名詞速查表、哲學留白 |

兩頁互相連結（footer）。CSS inline、字體走 Google Fonts CDN、圖為 inline SVG，開檔即可看。

## 本地預覽

```bash
python -m http.server 8000
# 開 http://localhost:8000/
```

## 部署到 Render

本 repo 已含 `render.yaml`（static site blueprint）。

**方式一 · Blueprint（一鍵，建議）**
Render Dashboard → **New → Blueprint** → 授權 GitHub 並選此 repo → 偵測到 `render.yaml` → **Apply**。

**方式二 · 手動 Static Site**
Render Dashboard → **New → Static Site** → 連此 repo，欄位填：
- **Build Command**：留空
- **Publish Directory**：`.`

部署完成後可得 `https://jacobian-lens-explained.onrender.com`（名稱依 Render 分配）。

## 來源

原文與互動圖表：<https://transformer-circuits.pub/2026/workspace/index.html>
（本站所有圖表為依論文描述重繪之示意圖，非原文圖檔。）
