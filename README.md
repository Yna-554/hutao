# 胡桃 · 角色展示页 v3

单角色展示页：封面大图 + 官方角色故事（左右翻页卡片）+ 全部语音台词（左右翻页卡片，可播放原声）+ 图册。
主题色取胡桃的墨褐 / 绯红 / 纸符米黄 / 鎏金。

## 目录结构

```
v3/
├─ index.html            主页面（单文件，CSS/JS 全内联，数据内嵌）
├─ README.md             本文件
└─ assets/
   ├─ img/               18 张图片（用途见下表）
   └─ voice/             77 条中文原声 mp3（编号见文末）
```

## 图片用途

| 文件 | 用途 | 原图 |
|---|---|---|
| `img/cover.jpg` | 封面大图（首屏满屏） | Image_1797394694849_489 |
| `img/cat.jpg` | 「角色故事 · 其三」卡片插图（石狮子与猫） | Image_1797394694413_145 |
| `img/sunset.jpg` | 故事区与台词区之间的横幅 | Image_1797394694650_135 |
| `img/fridge.jpg` | 台词区与图册之间的横幅 | Image_1797394695004_239 |
| `img/avatar.jpg` | 台词卡圆形头像 | Image_1797394694369_499 |
| `img/g01.jpg` ~ `g13.jpg` | 图册（点击放大，可左右滑动） | 其余 13 张 |

想换封面：把新图覆盖 `assets/img/cover.jpg` 即可，页面会自动适应（竖图效果最好）。

## 内容说明

- **她的故事**：游戏内角色面板的全部故事条目，共 8 则——角色详细、角色故事其一至其五、乾坤泰卦帽、神之眼。
  文本取自公开百科的官方原文，每张卡片顶部引句为该条目原文摘句；卡片内文字可上下滚动。
- **听她说**：游戏内全部 77 条语音台词，按 8 个分类筛选；点击卡片上的播放键播放对应原声。
  台词文本与原声均来自游戏内语音。
- **图册**：其余图片的瀑布流展示。

## 加载幕（图片就绪后再显示页面）

- 页面打开时先显示全屏加载幕（`胡桃` / `HU TAO`、印章字「梅」、进度条与百分比），等**所有图片**下载并解码完成后再淡出显示正文，避免正文先出现而图片空白。
- 需要预载的图片自动从页面 `<img>`、`STORIES` 插图、`GALLERY` 图册与头像收集（当前 18 张）；语音不预载，仍在点击播放时按需加载。
- 单张图片失败不会卡住加载；弱网兜底最长等 **20 秒**，超时后先显示页面，剩余图片继续在后台加载。
- 加载幕的文案与中心字在 `index.html` 开头的 `<div class="loader">` 里，配色沿用 `:root` 主题变量，无需单独改。

## 修改内容

- 故事文本、台词文本、分类、图册列表都内嵌在 `index.html` 末尾的 `STORIES` / `VOICES` / `GALLERY` 三个数组里，直接改数组即可。
- 配色在 `<style>` 开头的 `:root` 变量里（`--ink` `--crimson` `--verm` `--paper` `--gold`）。
- 换原声：覆盖 `assets/voice/NN.mp3`；删除某个文件后，该句的播放键会自动变为不可用。

## 上线（GitHub Pages）

> **已部署**：<https://yna-554.github.io/hutao/> ｜ 仓库：<https://github.com/Yna-554/hutao>（Public，`main` 分支根目录，含 `.nojekyll`，已强制 HTTPS）。
> **写入 NFC 的 URL**：`https://yna-554.github.io/hutao/`（末尾斜杠保留）

如需重新部署到其他账号或新仓库，步骤如下：

1. 新建 Public 仓库（英文小写短名）。
2. 上传 `index.html` 与整个 `assets` 文件夹（保持目录结构）。
3. Settings → Pages → Deploy from a branch，分支选 `main`、目录选 `/ (root)`，保存。
4. 等 1–2 分钟，得到 `https://<用户名>.github.io/<仓库名>/`（末尾斜杠保留）。
5. 手机浏览器打开确认后，把这个网址写进 NFC 标签（推荐 NTAG215；贴金属周边需选抗金属标签）。

## 版权提示

- 角色、故事文本、语音原声与立绘的版权归米哈游所有；图册为个人收藏素材。
- 本页仅供个人自用展示。若仓库公开，原声与图片会随页面一起公开分发，请自行评估；如需规避，可不上传 `assets/voice` 与 `assets/img`，页面仍可正常浏览文字内容。

## 语音编号对照

| 编号 | 分类 | 台词标题 | 文件 |
|---|---|---|---|
| 01 | 问候 | 初次见面… | `assets/voice/01.mp3` |
| 02 | 闲聊 | 闲聊·往生堂 | `assets/voice/02.mp3` |
| 03 | 闲聊 | 闲聊·客户 | `assets/voice/03.mp3` |
| 04 | 闲聊 | 闲聊·偷懒 | `assets/voice/04.mp3` |
| 05 | 天气 | 下雨的时候… | `assets/voice/05.mp3` |
| 06 | 天气 | 打雷的时候… | `assets/voice/06.mp3` |
| 07 | 天气 | 下雪的时候… | `assets/voice/07.mp3` |
| 08 | 天气 | 起风的时候… | `assets/voice/08.mp3` |
| 09 | 天气 | 刮大风了… | `assets/voice/09.mp3` |
| 10 | 问候 | 早上好… | `assets/voice/10.mp3` |
| 11 | 问候 | 中午好… | `assets/voice/11.mp3` |
| 12 | 问候 | 晚上好… | `assets/voice/12.mp3` |
| 13 | 问候 | 晚安… | `assets/voice/13.mp3` |
| 14 | 关于自己 | 关于胡桃自己·名字 | `assets/voice/14.mp3` |
| 15 | 关于自己 | 关于胡桃自己·拿手好戏 | `assets/voice/15.mp3` |
| 16 | 关于我们 | 关于我们·好奇心 | `assets/voice/16.mp3` |
| 17 | 关于我们 | 关于我们·夜晚 | `assets/voice/17.mp3` |
| 18 | 关于我们 | 关于我们·帮手 | `assets/voice/18.mp3` |
| 19 | 关于我们 | 关于我们·战斗 | `assets/voice/19.mp3` |
| 20 | 闲聊 | 关于「神之眼」… | `assets/voice/20.mp3` |
| 21 | 闲聊 | 有什么想要分享… | `assets/voice/21.mp3` |
| 22 | 闲聊 | 感兴趣的见闻… | `assets/voice/22.mp3` |
| 23 | 关于同伴 | 关于钟离… | `assets/voice/23.mp3` |
| 24 | 关于同伴 | 关于七七… | `assets/voice/24.mp3` |
| 25 | 关于同伴 | 关于白术… | `assets/voice/25.mp3` |
| 26 | 关于同伴 | 关于凝光… | `assets/voice/26.mp3` |
| 27 | 关于同伴 | 关于北斗… | `assets/voice/27.mp3` |
| 28 | 关于同伴 | 关于行秋… | `assets/voice/28.mp3` |
| 29 | 关于同伴 | 关于重云… | `assets/voice/29.mp3` |
| 30 | 关于同伴 | 关于魈… | `assets/voice/30.mp3` |
| 31 | 关于同伴 | 关于刻晴… | `assets/voice/31.mp3` |
| 32 | 关于同伴 | 关于香菱… | `assets/voice/32.mp3` |
| 33 | 关于同伴 | 关于云堇… | `assets/voice/33.mp3` |
| 34 | 关于同伴 | 关于申鹤… | `assets/voice/34.mp3` |
| 35 | 关于同伴 | 关于蓝砚… | `assets/voice/35.mp3` |
| 36 | 关于自己 | 想要了解胡桃·其一 | `assets/voice/36.mp3` |
| 37 | 关于自己 | 想要了解胡桃·其二 | `assets/voice/37.mp3` |
| 38 | 关于自己 | 想要了解胡桃·其三 | `assets/voice/38.mp3` |
| 39 | 关于自己 | 想要了解胡桃·其四 | `assets/voice/39.mp3` |
| 40 | 关于自己 | 想要了解胡桃·其五 | `assets/voice/40.mp3` |
| 41 | 关于自己 | 胡桃的爱好… | `assets/voice/41.mp3` |
| 42 | 关于自己 | 胡桃的烦恼… | `assets/voice/42.mp3` |
| 43 | 关于自己 | 喜欢的食物… | `assets/voice/43.mp3` |
| 44 | 关于自己 | 讨厌的食物… | `assets/voice/44.mp3` |
| 45 | 成长 | 收到赠礼·其一 | `assets/voice/45.mp3` |
| 46 | 成长 | 收到赠礼·其二 | `assets/voice/46.mp3` |
| 47 | 成长 | 收到赠礼·其三 | `assets/voice/47.mp3` |
| 48 | 成长 | 生日… | `assets/voice/48.mp3` |
| 49 | 成长 | 突破的感受·起 | `assets/voice/49.mp3` |
| 50 | 成长 | 突破的感受·承 | `assets/voice/50.mp3` |
| 51 | 成长 | 突破的感受·转 | `assets/voice/51.mp3` |
| 52 | 成长 | 突破的感受·合 | `assets/voice/52.mp3` |
| 53 | 战斗 | 元素战技·其一 | `assets/voice/53.mp3` |
| 54 | 战斗 | 元素战技·其二 | `assets/voice/54.mp3` |
| 55 | 战斗 | 元素战技·其三 | `assets/voice/55.mp3` |
| 56 | 战斗 | 元素爆发·其一 | `assets/voice/56.mp3` |
| 57 | 战斗 | 元素爆发·其二 | `assets/voice/57.mp3` |
| 58 | 战斗 | 元素爆发·其三 | `assets/voice/58.mp3` |
| 59 | 战斗 | 打开宝箱·其一 | `assets/voice/59.mp3` |
| 60 | 战斗 | 打开宝箱·其二 | `assets/voice/60.mp3` |
| 61 | 战斗 | 打开宝箱·其三 | `assets/voice/61.mp3` |
| 62 | 战斗 | 生命值低·其一 | `assets/voice/62.mp3` |
| 63 | 战斗 | 生命值低·其二 | `assets/voice/63.mp3` |
| 64 | 战斗 | 生命值低·其三 | `assets/voice/64.mp3` |
| 65 | 战斗 | 同伴生命值低·其一 | `assets/voice/65.mp3` |
| 66 | 战斗 | 同伴生命值低·其二 | `assets/voice/66.mp3` |
| 67 | 战斗 | 倒下·其一 | `assets/voice/67.mp3` |
| 68 | 战斗 | 倒下·其二 | `assets/voice/68.mp3` |
| 69 | 战斗 | 倒下·其三 | `assets/voice/69.mp3` |
| 70 | 战斗 | 重受击·其一 | `assets/voice/70.mp3` |
| 71 | 战斗 | 加入队伍·其一 | `assets/voice/71.mp3` |
| 72 | 战斗 | 加入队伍·其二 | `assets/voice/72.mp3` |
| 73 | 战斗 | 加入队伍·其三 | `assets/voice/73.mp3` |
| 74 | 战斗 | 冲刺开始·其一 | `assets/voice/74.mp3` |
| 75 | 战斗 | 冲刺开始·其二 | `assets/voice/75.mp3` |
| 76 | 战斗 | 冲刺开始·其三 | `assets/voice/76.mp3` |
| 77 | 战斗 | 打开风之翼·其一 | `assets/voice/77.mp3` |
