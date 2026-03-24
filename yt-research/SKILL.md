---
name: yt-research
description: YouTube视频信息抓取工具，基于yt-dlp。支持抓取基础信息、字幕、格式列表、直链URL，支持单个视频、频道、播放列表批量抓取。触发词：/ytdlp、"抓取视频信息"、"获取YouTube"、"yt-dlp"、"获取视频链接"、"视频直链"
---

# YouTube 视频信息抓取技能 (yt-dlp)

使用 `yt-dlp`（路径：`/opt/homebrew/bin/yt-dlp`）对 YouTube 视频、频道、播放列表进行信息抓取。

## 激活条件

**显式调用：** `/ytdlp`、`使用ytdlp`、`yt-dlp`

**意图识别：**
- "抓取这个视频的信息"
- "获取 YouTube 视频的字幕"
- "列出视频的格式"
- "批量抓取频道/播放列表"
- "这个视频有哪些分辨率"
- "下载字幕"
- "视频元数据"
- "获取视频直链"
- "视频下载链接"
- "获取最高画质链接"

## 自主执行规则

**无需确认直接执行（只读操作）：**
- 所有 `--dump-json` / `--print` 信息查询
- 字幕列表查询 `--list-subs`
- 格式列表查询 `--list-formats`
- 批量信息抓取（不下载媒体文件）
- 获取视频直链 `-g` / `--get-url`

**执行前需确认（写入操作）：**
- `--write-subs` / `--write-auto-subs` 写入字幕文件
- `--write-info-json` 写入 JSON 文件
- 任何实际下载视频/音频的操作

---

## 一、基础信息抓取

### 单个视频
```bash
yt-dlp --dump-json --no-download "<URL>" | python3 -c "
import json, sys
d = json.load(sys.stdin)
print(f'标题：{d[\"title\"]}')
print(f'频道：{d[\"channel\"]} ({d.get(\"channel_url\",\"\")})')
print(f'时长：{d[\"duration_string\"]}')
print(f'发布日期：{d[\"upload_date\"]}')
print(f'观看数：{d.get(\"view_count\",\"N/A\"):,}')
print(f'点赞数：{d.get(\"like_count\",\"N/A\")}')
print(f'描述：{d[\"description\"][:200]}...')
"
```

### 输出为 Markdown 表格
```bash
yt-dlp --print "%(title)s\t%(channel)s\t%(duration_string)s\t%(upload_date)s\t%(view_count)s" \
  --no-download "<URL>"
```

### 批量抓取（播放列表 / 频道）
```bash
# 播放列表全部视频基础信息
yt-dlp --flat-playlist --dump-json --no-download "<播放列表URL>" | \
  python3 -c "
import json, sys
for line in sys.stdin:
    d = json.loads(line)
    print(f'{d[\"title\"]} | {d.get(\"duration_string\",\"?\")} | {d.get(\"view_count\",\"?\")} views')
"

# 频道最新 N 个视频（例如20个）
yt-dlp --flat-playlist --dump-json --playlist-end 20 --no-download "<频道URL>"
```

### 保存为 JSON 文件
```bash
yt-dlp --write-info-json --skip-download -o "%(title)s.%(ext)s" "<URL>"
```

---

## 二、字幕抓取

### 查看可用字幕语言
```bash
yt-dlp --list-subs "<URL>"
```

### 下载指定语言字幕（保存为文件）
```bash
# 下载中文字幕（简体）
yt-dlp --write-subs --sub-lang "zh-Hans" --skip-download -o "%(title)s" "<URL>"

# 下载自动生成字幕
yt-dlp --write-auto-subs --sub-lang "zh-Hans,en" --skip-download -o "%(title)s" "<URL>"

# 下载所有语言字幕
yt-dlp --write-subs --all-subs --skip-download -o "%(title)s" "<URL>"

# 转换为 SRT 格式
yt-dlp --write-subs --sub-lang "zh-Hans" --convert-subs srt --skip-download -o "%(title)s" "<URL>"
```

### 直接输出字幕内容（不保存文件）
```bash
# 方法：下载到临时目录后读取
TMPDIR=$(mktemp -d)
yt-dlp --write-auto-subs --sub-lang "zh-Hans" --convert-subs srt \
  --skip-download -o "$TMPDIR/sub" "<URL>" 2>/dev/null
cat "$TMPDIR"/*.srt 2>/dev/null || echo "无可用字幕"
rm -rf "$TMPDIR"
```

---

## 三、格式列表

### 列出所有可用格式
```bash
yt-dlp --list-formats "<URL>"
```

### 解析格式输出（结构化展示）
```bash
yt-dlp --dump-json --no-download "<URL>" | python3 -c "
import json, sys
d = json.load(sys.stdin)
formats = d.get('formats', [])

print('=== 视频格式 ===')
video = [f for f in formats if f.get('vcodec') != 'none' and f.get('acodec') == 'none']
for f in sorted(video, key=lambda x: x.get('height',0), reverse=True)[:10]:
    print(f'  [{f[\"format_id\"]}] {f.get(\"height\",\"?\")}p | {f.get(\"vcodec\",\"?\")} | {f.get(\"filesize_approx\",0)//1024//1024 or \"?\"}MB')

print()
print('=== 音频格式 ===')
audio = [f for f in formats if f.get('vcodec') == 'none' and f.get('acodec') != 'none']
for f in sorted(audio, key=lambda x: x.get('abr',0) or 0, reverse=True)[:5]:
    print(f'  [{f[\"format_id\"]}] {f.get(\"abr\",\"?\")}kbps | {f.get(\"acodec\",\"?\")} | {f.get(\"filesize_approx\",0)//1024//1024 or \"?\"}MB')

print()
print('=== 合并格式（视频+音频）===')
combined = [f for f in formats if f.get('vcodec') != 'none' and f.get('acodec') != 'none']
for f in sorted(combined, key=lambda x: x.get('height',0), reverse=True)[:5]:
    print(f'  [{f[\"format_id\"]}] {f.get(\"height\",\"?\")}p | {f.get(\"fps\",\"?\")}fps | {f.get(\"filesize_approx\",0)//1024//1024 or \"?\"}MB')
"
```

---

## 四、综合信息报告（一键获取全部）

```bash
yt-dlp --dump-json --no-download "<URL>" | python3 -c "
import json, sys
d = json.load(sys.stdin)

print('## 基础信息')
print(f'- 标题：{d[\"title\"]}')
print(f'- 频道：{d[\"channel\"]}')
print(f'- 时长：{d[\"duration_string\"]}')
print(f'- 发布：{d[\"upload_date\"]}')
print(f'- 观看：{d.get(\"view_count\",\"N/A\"):,}')
print(f'- 点赞：{d.get(\"like_count\",\"N/A\")}')
print(f'- URL：{d[\"webpage_url\"]}')
print()

# 字幕
subs = list(d.get('subtitles', {}).keys())
auto_subs = list(d.get('automatic_captions', {}).keys())
print(f'## 字幕')
print(f'- 人工字幕：{subs if subs else \"无\"}')
print(f'- 自动字幕：{auto_subs[:5]}{\"...\" if len(auto_subs)>5 else \"\"}')
print()

# 格式统计
formats = d.get('formats', [])
video_fmts = [f for f in formats if f.get('height')]
max_res = max((f.get('height',0) for f in video_fmts), default=0)
print(f'## 格式')
print(f'- 最高分辨率：{max_res}p')
print(f'- 格式总数：{len(formats)}')
has_hdr = any('hdr' in str(f.get('dynamic_range','')).lower() for f in formats)
print(f'- HDR：{\"是\" if has_hdr else \"否\"}')
"
```

---

## 五、视频直链获取

直链是 YouTube CDN 的临时签名 URL，有效期约 6 小时，可直接用于播放器或下载工具。

### 获取默认最佳画质直链
```bash
# 输出视频流 + 音频流 URL（分两行）
yt-dlp -g "<URL>"
```

### 指定格式获取直链
```bash
# 最高分辨率视频流
yt-dlp -g -f "bestvideo" "<URL>"

# 最佳音频流
yt-dlp -g -f "bestaudio" "<URL>"

# 最高画质合并流（如有单文件格式）
yt-dlp -g -f "best" "<URL>"

# 指定分辨率（如 1080p）
yt-dlp -g -f "bestvideo[height=1080]" "<URL>"

# 指定格式 ID（从 --list-formats 获取）
yt-dlp -g -f "137" "<URL>"
```

### 结构化输出直链 + 元信息
```bash
yt-dlp --dump-json --no-download "<URL>" | python3 -c "
import json, sys
d = json.load(sys.stdin)
formats = d.get('formats', [])

print(f'标题：{d[\"title\"]}')
print()

# 最佳视频直链
video = [f for f in formats if f.get('vcodec') != 'none' and f.get('acodec') == 'none' and f.get('url')]
if video:
    best = sorted(video, key=lambda x: x.get('height', 0), reverse=True)[0]
    print(f'最佳视频流（{best.get(\"height\",\"?\")}p {best.get(\"vcodec\",\"?\")}）：')
    print(best['url'])
    print()

# 最佳音频直链
audio = [f for f in formats if f.get('vcodec') == 'none' and f.get('acodec') != 'none' and f.get('url')]
if audio:
    best_a = sorted(audio, key=lambda x: x.get('abr', 0) or 0, reverse=True)[0]
    print(f'最佳音频流（{best_a.get(\"abr\",\"?\")}kbps {best_a.get(\"acodec\",\"?\")}）：')
    print(best_a['url'])
"
```

### 批量获取播放列表直链
```bash
yt-dlp -g --flat-playlist "<播放列表URL>" 2>/dev/null
```

> **注意：** 直链含签名参数，约 6 小时过期。需要持久链接请改用下载。

---

## 六、批量抓取工作流

### 频道/播放列表 → JSON 文件
```bash
# 保存每个视频的完整 info.json
yt-dlp --write-info-json --skip-download \
  --playlist-end 50 \
  -o "~/ytdlp-data/%(channel)s/%(upload_date)s_%(title)s.%(ext)s" \
  "<频道或播放列表URL>"
```

### 批量获取字幕（播放列表）
```bash
yt-dlp --write-auto-subs --sub-lang "zh-Hans,en" \
  --convert-subs srt --skip-download \
  --playlist-end 20 \
  -o "~/ytdlp-subs/%(playlist_title)s/%(title)s" \
  "<播放列表URL>"
```

---

## 错误处理

| 错误 | 原因 | 处理 |
|------|------|------|
| `Video unavailable` | 视频已删除/私密 | 跳过，继续批量 |
| `Sign in to confirm` | 需要登录 | 添加 `--cookies-from-browser chrome` |
| `HTTP Error 429` | 速率限制 | 添加 `--sleep-interval 3 --max-sleep-interval 10` |
| `Requested format not available` | 格式不存在 | 用 `--list-formats` 确认可用格式 |
| `No subtitles found` | 无字幕 | 改用 `--write-auto-subs` |

### 限速与礼貌爬取
```bash
# 批量时加入延迟，避免被封
yt-dlp --sleep-interval 2 --max-sleep-interval 5 \
  --flat-playlist --dump-json "<URL>"
```

---

## 输出风格

- 默认以 **Markdown** 格式展示信息
- 批量结果用表格呈现
- 数字加千位分隔符（如 1,234,567）
- 日期格式化为 YYYY-MM-DD
- 文件大小转换为 MB/GB

## 常用参数速查

| 参数 | 作用 |
|------|------|
| `--no-download` / `--skip-download` | 不下载媒体，只获取信息 |
| `--flat-playlist` | 快速列出播放列表（不请求每个视频详情） |
| `--dump-json` | 输出完整 JSON 元数据 |
| `--print "%(field)s"` | 输出指定字段 |
| `--playlist-end N` | 只处理前 N 个视频 |
| `--cookies-from-browser chrome` | 使用 Chrome cookies（处理登录限制） |
| `--proxy socks5://127.0.0.1:7890` | 使用代理 |
| `-g` / `--get-url` | 获取直链 URL（不下载） |
| `-f "bestvideo[height=1080]"` | 指定格式选择器 |
