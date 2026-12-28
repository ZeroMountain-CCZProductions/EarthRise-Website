# 昇寰 EarthRise · 团队网站

一个纯静态的团队官网：三页主站，加上 ZeroMountain 的个人子站 `z.earthrise.cn`。主站无需构建；个人页的 3D 自设使用本地打包的 three.js / three-vrm，不依赖外部 CDN，直接打开或用任意静态服务器托管即可。

- 主站：<https://earthrise.cn/>（GitHub Pages）
- 个人页：<https://z.earthrise.cn/>
- 联系邮箱：<z@cczprods.com>
- ArkSanity 华为应用市场邀请测试：<https://appgallery.huawei.com/link/invite-test-wap?taskId=2c3a3ad886d6afc860f0e992507eb7c5&invitationCode=4iR9zONjib9>

## 页面

| 页面 | 文件 | 内容 |
| --- | --- | --- |
| 主页 | `index.html` | 大尺寸官方叠版标志、两句格言自动轮播、品牌「回望 · 猎隼」来处、ArkSanity 作品引子 |
| 团队 | `team.html` | ZeroMountain 与午马的人物档案、共同职位与格言、团队工作方式 |
| 作品 | `works.html` | ArkSanity 产品档案：产品名片、7 个功能章节、技术栈、16 页宣传页画廊与完整声明 |
| 个人页 | `z/index.html` | ZeroMountain 的个人页：整幅头图、生平、喜好与 B站链接、3D 自设滚动舞台、19 张自设影像 |
| 摄影页 | `z/photography.html` | 13 张摄影作品与卷首拼贴，独立成页、带灯箱 |
| 404 | `404.html`、`z/404.html` | 主站与个人页各自风格的 404 页 |

主站三页共用 `assets/styles.css` 与 `assets/site.js`，导航可互相直达。团队页 ZeroMountain 的名字下方有通往个人页的入口。

个人页位于 `z/`，自带一份同源的设计系统（`base.css`、`site.js`、字体与标志），另有自己的 `z.css` / `z.js` / `z-data.js`，可独立部署为 `z.earthrise.cn`。页面极简：不放额外的说明文案，保留的可见文字只有 ZeroMountain 确认过的内容、导航文字与必要操作提示。

## 本地预览

在项目目录运行任意静态服务器，例如：

```powershell
python -m http.server 4173 --bind 127.0.0.1
```

然后访问 <http://127.0.0.1:4173/>；个人页是 <http://127.0.0.1:4173/z/>。主站可以直接双击 `index.html` 打开；个人页的 3D 模型需要通过 HTTP 访问（浏览器不能用 `file://` 读取 VRM）。

## 目录结构

```text
earthrise-site/
├─ index.html
├─ team.html
├─ works.html
├─ 404.html
├─ robots.txt
├─ sitemap.xml
├─ README.md
├─ preview/                   # 桌面与移动端效果预览图（不参与页面加载）
├─ assets/
   ├─ styles.css             # 设计系统、三页样式与响应式规则
   ├─ site.js                # 滚动显隐、导航、格言轮播、功能分章、画廊灯箱
   ├─ fonts/                 # 自托管字体 + SIL OFL 授权文本
   ├─ logos/                 # 昇寰官方标志（来自品牌素材包）
   ├─ images/                # 两枚头像与 ArkSanity 图标
   ├─ screens/               # 从旧宣传页中裁出的 7 张界面实机截图
   └─ slides/                # 16 页旧宣传页的大图与缩略图（WebP）
└─ z/                         # ZeroMountain 个人页（独立仓库部署为 z.earthrise.cn）
   ├─ index.html
   ├─ photography.html       # 摄影页
   ├─ 404.html
   ├─ robots.txt
   ├─ sitemap.xml
   └─ assets/                 # base.css、z.css、z.js、z-data.js、字体、标志与 WebP 图像
      ├─ vrm/ZeroMountain.vrm # 3D 自设模型（原 19.3 MB，网页版 4.34 MB）
      ├─ vrm/src/             # three-vrm 播放器源码与构建配置
      ├─ z-vrm-viewer.js      # 由 vrm/src 打包生成的 viewer（按需加载）
      └─ images/vrm-poster*.webp # 3D 舞台加载占位与无 WebGL 回退图
```

## 之后如何补充两人的详细档案

团队页刻意只写了已确认的信息：姓名、共同职位（Co-Founder / Developer）与两句格言。详细内容留成了「完整档案 / 撰写中」。

1. 打开 `team.html`，搜索 `<!-- Profile 01 -->` 与 `<!-- Profile 02 -->`。
2. 每个人物卡片的 `.dossier` 区块是预留的详细档案位，可替换成多段正文、时间线或标签。
3. 个人介绍就绪后，可以移除 `.profiles-note` 里的 `editing-tag`（「档案持续书写中」）以及卡片中的 `.dossier-status`。
4. 如新增较长的中文内容，建议重新生成中文字体子集（见下），或直接让浏览器回退到系统字体。

## 个人页（z.earthrise.cn）

- **页面内容**：`z/index.html` 以带井芹仁菜的 `hero-scene.webp` 作整屏头图；生平区带头像（`avatar.webp`，来自主站头像）、生日「三月六日出生」、标有「喜欢的东西：」的独立游戏 / 音乐人 / 主播列表与 B站链接，并收录 ZeroMountain 提供的五段文字（「西郊有密林，助君出重围。」、「以我之身軀為階梯……」、主句「莲瓣入水而不苦根茎，勿执着。」、「是誰來自山川湖海……」与「迷子でもいい、迷子でも進め。」）。这五段文字按主页「两句信条」的节奏自动轮播（5.8s）。摄影移到独立页 `z/photography.html`，头像拼贴 `field-cover.webp` 作卷首，下面是 13 张摄影作品。
- **图的组织**：`z/assets/images/photos/` 13 张摄影；`z/assets/images/persona/` 19 张自设影像（前两张是正方形设定图）；`hero-scene.webp` 是头图。书桌那张已按 ZeroMountain 要求移除，不参与页面与素材清单。
- **数据**：`z/assets/z-data.js` 只保留 alt、缩略图/大图路径和尺寸；旧版的摄影标题、分类、日期与页面说明文案均已删掉。
- **图片加工**：7 张手机摄影原图底部带 XMAGE 相机水印条，已裁掉；大图缩到最长边 2000px（自设 1600px，头图 2400px），缩略图 900px（自设 720px），统一转 WebP。
- **3D 自设**：`ZeroMountain.vrm` 是 VRM 0.x 模型，54 根人形骨骼，表情含 `blink` / `happy` / `relaxed` / `sad` 等。原文件（19,312,388 B）的 28 张纹理已按最大边 1024（缩略图 512）转成 WebP，并移除未使用的大缩略图，得到 8,654,316 B；随后删除 43 组没有任何表情引用的 face morph target（57 → 14），最终为 4,340,476 B（GitHub Pages gzip 后约 1.5 MB）。
- **同步部署**：主仓的 `z/` 是源码；GitHub 的 `ZeroMountain-Personal` 仓库根目录与之对应，Pages 来源 `main` / root，`CNAME` 为 `z.earthrise.cn`。改完 `z/` 后需要把内容同步到那个仓库。

## 自设 3D 舞台

- `z/index.html` 的「自设」先是一段 300svh（手机 280svh）的滚动舞台；`.z-vrm-sticky` 用 `position: sticky` 固定。向下滚过时，四个动作依次切换：**01 静候 → 02 挥手 → 03 扶帽致意 → 04 鞠躬**，HUD 的 `01 / 04` 与四段进度线同步更新。
- 桌面端模型会轻轻呼吸，头部与视线跟随鼠标；`prefers-reduced-motion` 下关闭连续动作与过渡，只保留随滚动的姿态切换。无 WebGL 或加载失败时自动退化为 `vrm-poster*.webp` 静态画面（`.is-fallback`），不会留下空白滚动区。
- 播放器源码在 `z/assets/vrm/src/vrm-entry.js`，依赖 three 0.188.0、`@pixiv/three-vrm` 3.7.0，经 esbuild 打包为 `z/assets/z-vrm-viewer.js`（约 774 KB）。`z.js` 在「自设」进入视口前约 1000px 或页面打开 5 秒后加载脚本，不阻塞首屏；动作定义在 `composePose()` 中，改完用 `z/assets/vrm/src/package.json` 的 build 脚本重新打包。

## 内容与素材来源

- **品牌系统**：沿用用户提供的 EarthRise 品牌素材包。按规范使用官方「回望 · 猎隼」猎隼版纯标志与双语锁定字标（页头/页脚用横版 C1，主页主视觉用叠版 C2）；小屏页头使用纯标志。没有重排或改写官方字标。
- **配色**：近黑 `#0a0c09`、骨白 `#f3eee2`、酸性黄绿 `#d8f252`（品牌提案强调色，仅作页面强调）、暖金 `#e6a14b`；作品页采用 ArkSanity 自身的青色 `#6ae7eb` 作为章节强调色。
- **ArkSanity 信息**：取自 ArkSanity 项目的 README 与页面资料；邀请测试链接、联系邮箱由 ZeroMountain 提供。
- **ArkSanity 截图与宣传页**：由 `C:\Users\maxou\Desktop\ArkSanity\演示文稿1_预览图` 中的旧宣传页加工而来；界面内的游戏数据与角色素材版权归其原权利人所有。
- **头像**：ZeroMountain 与午马提供的两张头像。
- **个人页**：ZeroMountain 提供的「头图」「模型（自设）」「摄影（部分）」三组图片；自设是其本人设计的角色，不是现成角色。页面文案（生平、喜好、B站链接）由 ZeroMountain 提供。
- **3D 自设**：ZeroMountain 本人提供的 `ZeroMountain.vrm`（原文件保留在 `Downloads`），元数据作者为 ZeroMountain；网页版只做纹理压缩与打包，未改动骨骼、表情或外形。
- **字体**（均以 SIL Open Font License 1.1 授权，许可全文在 `assets/fonts/licenses/`）：
  - Manrope（拉丁正文与数字）
  - Instrument Serif（英文格言与斜体点缀）
  - JetBrains Mono（编号、标签、元信息）
  - Noto Sans SC（中文无衬线，子集自 Windows 自带可变字体）
  - Noto Serif SC（中文衬线，子集自 Windows 自带可变字体）

> 主站的中文两款字体是只包含主站已出现字符的 WOFF2 子集（约 213 KB / 274 KB）；个人页另生成了一套包含其新文案的子集（约 161 KB / 215 KB），以便快速加载。若后续新增较多中文内容，可用 `fontTools` 的 `pyftsubset` 按新的页面文案重新生成子集；缺失字形会自动回退到系统字体，不会显示为方框。

## 交互与可访问性

- 主页格言约每 5.8 秒自动轮播，支持点击切换、方向键切换、暂停/继续；开启「减少动态效果」时自动关闭轮播，仍可手动切换。
- 作品页 7 个功能章节支持鼠标点击与方向键切换，并保留 `role="tablist"` / `role="tabpanel"` 语义。
- 宣传页画廊支持横向滚动、前后按钮和键盘操作；点击任意一页打开灯箱，可用 `←` / `→` 翻页、`Esc` 关闭，关闭后焦点回到原卡片。
- 个人页的自设图库与摄影页的 13 张作品共用一个灯箱，支持方向键翻页、`Esc` 关闭与焦点归还。
- 个人页灯箱与生平引文轮播也支持手机左右滑动。
- 「自设」3D 舞台随滚动切换四段姿态：静候、挥手、扶帽致意、鞠躬；桌面端指针会带动头与视线。舞台只在视口内渲染；离开视口、切到后台会停掉动画，模型与 three-vrm 按需加载。
- 生平的五段引文沿用主页「两句信条」的轮播逻辑：约 5.8 秒自动切换，01–05 编号可点选，也支持方向键 / `Home` / `End`、暂停 / 继续与进度条；开启「减少动态效果」时不自动播放，仍可手动切换。
- 移动端导航打开后焦点移入菜单、`Esc` 关闭并回到按钮；背景滚动锁定。
- 全站已通过 axe-core 自动审计（桌面与移动视口，含主站 7 个功能章节、3D 自设舞台、个人页与摄影页的灯箱状态），无违规项。
- 尊重 `prefers-reduced-motion`；提供跳到主要内容链接、可见焦点样式与图片替代文本。
- 两站都提供 `404.html`、`robots.txt` 与 `sitemap.xml`；主站首页与个人页分别带 `Organization` / `Person` 的 JSON-LD。

## 部署

主站与个人页都是纯静态文件，可上传到任意静态托管服务（Cloudflare Pages、Netlify、Vercel 或自建 Nginx）。当前上线方式是 GitHub Pages：

- 主站：`ZeroMountain-CCZProductions/EarthRise-Website`，`main` / root，自定义域名 `earthrise.cn`（阿里云云解析 A 记录指向 GitHub Pages 的 4 个 IP：185.199.108.153、185.199.109.153、185.199.110.153、185.199.111.153）。Gitee 仓库已转为私有，不再作为公开镜像，站内也已撤下所有 Gitee 链接与「开源 MIT」表述。
- 个人页：`ZeroMountain-CCZProductions/ZeroMountain-Personal`，`main` / root，自定义域名 `z.earthrise.cn`（云解析 CNAME `z` → `zeromountain-cczproductions.github.io`）。
- 两个自定义域名的 Let's Encrypt 证书已签发，GitHub Pages 的 Enforce HTTPS 已开启；访问 HTTP 会 301 到 HTTPS。
- 三页主站的 `og:image` 已经是 `https://earthrise.cn/...` 的绝对 URL；个人页的分享封面在 `z/assets/images/og-cover.jpg`（1200 × 630）。主站分享封面仍是 `assets/images/og-cover.jpg`。
- ArkSanity 的公开入口改为华为应用市场邀请测试；反馈与联系邮箱为 `z@cczprods.com`。两处链接都分布在全站页脚以及首页 / 团队页的联络区。

---

© 2026 昇寰 EarthRise
