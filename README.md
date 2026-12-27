# 昇寰 EarthRise · 团队网站

一个纯静态的三页式团队官网：无需构建、无第三方运行时依赖，直接打开或用任意静态服务器托管即可。

## 页面

| 页面 | 文件 | 内容 |
| --- | --- | --- |
| 主页 | `index.html` | 大尺寸官方叠版标志、两句格言自动轮播、品牌「回望 · 猎隼」来处、ArkSanity 作品引子 |
| 团队 | `team.html` | ZeroMountain 与午马的人物档案、共同职位与格言、团队工作方式 |
| 作品 | `works.html` | ArkSanity 产品档案：产品名片、7 个功能章节、技术栈、16 页宣传页画廊与完整声明 |

三个页面共用 `assets/styles.css` 与 `assets/site.js`，导航可互相直达。

## 本地预览

在项目目录运行任意静态服务器，例如：

```powershell
python -m http.server 4173 --bind 127.0.0.1
```

然后访问 <http://127.0.0.1:4173/>。也可以直接双击 `index.html` 在浏览器中打开。

## 目录结构

```text
earthrise-site/
├─ index.html
├─ team.html
├─ works.html
├─ README.md
├─ preview/                   # 桌面与移动端效果预览图（不参与页面加载）
└─ assets/
   ├─ styles.css             # 设计系统、三页样式与响应式规则
   ├─ site.js                # 滚动显隐、导航、格言轮播、功能分章、画廊灯箱
   ├─ fonts/                 # 自托管字体 + SIL OFL 授权文本
   ├─ logos/                 # 昇寰官方标志（来自品牌素材包）
   ├─ images/                # 两枚头像与 ArkSanity 图标
   ├─ screens/               # 从旧宣传页中裁出的 7 张界面实机截图
   └─ slides/                # 16 页旧宣传页的大图与缩略图（WebP）
```

## 之后如何补充两人的详细档案

团队页刻意只写了已确认的信息：姓名、共同职位（Co-Founder / Developer）与两句格言。详细内容留成了「完整档案 / 撰写中」。

1. 打开 `team.html`，搜索 `<!-- Profile 01 -->` 与 `<!-- Profile 02 -->`。
2. 每个人物卡片的 `.dossier` 区块是预留的详细档案位，可替换成多段正文、时间线或标签。
3. 个人介绍就绪后，可以移除 `.profiles-note` 里的 `editing-tag`（「档案持续书写中」）以及卡片中的 `.dossier-status`。
4. 如新增较长的中文内容，建议重新生成中文字体子集（见下），或直接让浏览器回退到系统字体。

## 内容与素材来源

- **品牌系统**：沿用用户提供的 EarthRise 品牌素材包。按规范使用官方「回望 · 猎隼」猎隼版纯标志与双语锁定字标（页头/页脚用横版 C1，主页主视觉用叠版 C2）；小屏页头使用纯标志。没有重排或改写官方字标。
- **配色**：近黑 `#0a0c09`、骨白 `#f3eee2`、酸性黄绿 `#d8f252`（品牌提案强调色，仅作页面强调）、暖金 `#e6a14b`；作品页采用 ArkSanity 自身的青色 `#6ae7eb` 作为章节强调色。
- **ArkSanity 信息**：取自 `C:\Users\maxou\DevEcoStudioProjects\ArknightSanity\README.md`，版本、平台、功能与隐私声明均以该 README 为准。
- **ArkSanity 截图与宣传页**：由 `C:\Users\maxou\Desktop\ArkSanity\演示文稿1_预览图` 中的旧宣传页加工而来；界面内的游戏数据与角色素材版权归其原权利人所有。
- **头像**：ZeroMountain 与午马提供的两张头像。
- **字体**（均以 SIL Open Font License 1.1 授权，许可全文在 `assets/fonts/licenses/`）：
  - Manrope（拉丁正文与数字）
  - Instrument Serif（英文格言与斜体点缀）
  - JetBrains Mono（编号、标签、元信息）
  - Noto Sans SC（中文无衬线，子集自 Windows 自带可变字体）
  - Noto Serif SC（中文衬线，子集自 Windows 自带可变字体）

> 中文两款字体现为只包含站内已出现字符的 WOFF2 子集（约 217 KB / 278 KB），以便快速加载。若后续新增较多中文内容，可用 `fontTools` 的 `pyftsubset` 按新的页面文案重新生成子集；缺失字形会自动回退到系统字体，不会显示为方框。

## 交互与可访问性

- 主页格言约每 5.8 秒自动轮播，支持点击切换、方向键切换、暂停/继续；开启「减少动态效果」时自动关闭轮播，仍可手动切换。
- 作品页 7 个功能章节支持鼠标点击与方向键切换，并保留 `role="tablist"` / `role="tabpanel"` 语义。
- 宣传页画廊支持横向滚动、前后按钮和键盘操作；点击任意一页打开灯箱，可用 `←` / `→` 翻页、`Esc` 关闭，关闭后焦点回到原卡片。
- 移动端导航打开后焦点移入菜单、`Esc` 关闭并回到按钮；背景滚动锁定。
- 全站已通过 axe-core 自动审计（桌面与移动视口，含 7 个功能章节与灯箱状态），无违规项。
- 尊重 `prefers-reduced-motion`；提供跳到主要内容链接、可见焦点样式与图片替代文本。

## 部署

把整个 `earthrise-site/` 目录上传到任意静态托管服务即可（Gitee Pages、GitHub Pages、Cloudflare Pages、Netlify、Vercel 或自建 Nginx）。站点全部使用相对路径，不依赖后端。

部署到正式域名后，建议把三页 `<head>` 中的 `og:image` 从相对路径改成完整的绝对 URL，这样社交平台抓取封面图会更稳定；分享封面位于 `assets/images/og-cover.jpg`（1200 × 630）。

---

© 2026 昇寰 EarthRise
