---
name: youtube-to-article
description: 把 YouTube 影片變成附截圖與程式碼示範的長文：找影片、抓字幕與影片、依時間點截圖、寫成 Substack 等級文章。給影片連結、標題或 Reel 截圖時使用。
---

# YouTube → 長文

目標：用最少 token 產出一篇附時間碼截圖的長文。照順序做，不要另外探索其他路線。

## 0. 原則
- 在能連上 YouTube 的使用者機器上執行。雲端 IP 常被要求登入驗證：遇到 "Sign in to confirm" 就換到使用者機器，不要換 player client 或用其他方式繞過。
- 所有下載指令都加 `-q --no-progress`，避免進度列灌爆輸出。
- 圖片只看一張 1200px 寬的縮圖總表；原圖最多再看 2 張。
- 引用原話一次最多一句、15 字以內，其餘改寫。截圖標明出處與時間碼。

## 1. 找影片（1 次呼叫）
```bash
yt-dlp --flat-playlist --print "%(id)s | %(title)s | %(duration)s" "ytsearch5:<講者> <主題關鍵字>"
```
給的是 Reel 或二創影片時，用畫面上的「影片來源」和主題找原作者的原片。

## 2. 抓字幕與影片
```bash
mkdir -p yt-<ID> && cd yt-<ID>
yt-dlp -q --no-progress -f "bv*[height<=1080][ext=mp4]" -o "v.%(ext)s" "https://www.youtube.com/watch?v=<ID>"
sleep 5
yt-dlp -q --no-progress --skip-download --write-auto-subs --sub-langs "en-orig,en" --sub-format json3 -o "v.%(ext)s" "https://www.youtube.com/watch?v=<ID>"
```
字幕遇到 429：等 20 秒重試一次，加 `--sleep-subtitles 5`。

## 3. 整理成逐字稿（每 20 秒一段）
```bash
python3 - <<'PY'
import json, glob
f = sorted(glob.glob('v.*.json3'))[0]
out, buf, st = [], '', None
for e in json.load(open(f)).get('events', []):
    if 'segs' not in e: continue
    if st is None: st = e['tStartMs']
    buf += ''.join(s.get('utf8', '') for s in e['segs']).replace('\n', ' ')
    if e['tStartMs'] - st > 20000:
        out.append(f"[{st//60000}:{st//1000%60:02d}] {' '.join(buf.split())}"); buf, st = '', None
if buf: out.append(f"[{st//60000}:{st//1000%60:02d}] {' '.join(buf.split())}")
open('transcript.txt', 'w').write('\n'.join(out))
PY
cat transcript.txt
```

## 4. 選時間點、截圖、一張總表
讀逐字稿，挑 8–10 個「畫面在講重點」的時間點（示意圖、程式碼、終端機、文章頁），比講者說話時晚 3–5 秒。
```bash
mkdir -p shots
for t in 25 90 120 150 200; do  # 換成你挑的秒數
  ffmpeg -loglevel error -y -ss $t -i v.mp4 -frames:v 1 -vf scale=1600:-1 -q:v 3 shots/s$(printf %03d $t).jpg
done
ffmpeg -loglevel error -y -pattern_type glob -i 'shots/*.jpg' -vf "scale=400:-1,tile=3x4" -frames:v 1 sheet.jpg
```
只看 `sheet.jpg`；看不清楚的格子才另外打開原圖。

## 5. 寫文章
1. 標題 + 一段導言（結論先講）
2. 章節列：每節掛影片時間碼，連到 `https://www.youtube.com/watch?v=<ID>&t=<秒>s`
3. 依影片順序分節，每節 1–2 張截圖，圖說寫「這張圖在證明什麼」
4. 有工程內容時：放最小可行的程式碼示範，標明是自己寫的範例
5. 我的觀點：為什麼有效、取捨、什麼情況不適用
6. 來源：原片、作者的原文

輸出：一個 HTML 頁面，圖片放在 `img/`。白底黑字加一個強調色、單欄 ≤ 700px、程式碼區塊附 Copy 按鈕。

## 6. 交付
告訴使用者：原片標題與連結、檔案位置（逐字稿、mp4、shots/）、文章位置。要貼到 Substack 時，圖片需逐張重新上傳，檔名就是秒數。
