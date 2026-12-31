<!-- 由轻哩仓库的 Tools/PluginKit/publish_docs.sh 生成，内容和 App 里「复制给 AI 的说明」相同。 -->

# 轻哩插件编写说明

轻哩插件是一个 JavaScript 文件。第一次写插件，可以先安装下面的「复制 BV 号」，再按需求查找 API 和示例。

## 快速上手

复制下面的完整代码，打开轻哩「设置 › 插件」，点右上角「＋ › 从剪贴板安装」，确认安装。长按首页的视频卡片，点「复制 BV 号」，再到备忘录里粘贴，应该能看到以 `BV` 开头的视频编号。

```js
// ==LiLite==
// @id          com.example.copy-bvid
// @name        复制 BV 号
// @versionCode 1
// @version     1.0
// @description 长按视频卡片复制 BV 号
// @icon        doc.on.doc orange
// @permission  clipboard
// ==/LiLite==

lilite.menu.video('复制 BV 号', video => {
  if (!video.bvid) return lilite.toast('这个视频没有 BV 号')
  lilite.copy(video.bvid)
  lilite.toast('已复制 BV 号')
}, { symbol: 'doc.on.doc' })
```

## 交付和更新

- 给用户写插件时，只交付一个完整的 `.js` 代码块，包含头部和实现。用简短的中文写 `@name`，可选填 `@author` 和 `@icon`（SF Symbols 名称，后面可加颜色）。
- 新插件请换成自己的 `@id`。用 3 到 80 个英文字母、数字、点、短横线或下划线，首尾不能是点。App 会把字母转成小写。
- 更新时保留原来的 `@id`，把 `@versionCode` 加大，再安装即可沿用设置。原来没写 `@id` 的插件，看它详情页里源代码的头部，App 保存或发布时会补上。
- 右上角「＋」里也能选「从文件安装」或「从网址安装」。

## 头部：插件信息和权限

头部和安卓的清单一样，写明插件是谁、第几版、要用什么。插件接口现在是 2.0：`@versionCode` 和 `@permission` 必须写，缺一个就装不上。

| 字段 | 作用 |
|---|---|
| `@id` | 插件 ID，定下来就不能改。改了会被当成另一个插件 |
| `@name` | 名称，随时可以改 |
| `@versionCode` | 版本号，正整数。每次更新都要变大，App 只看它判断有没有新版 |
| `@version` | 版本名称，给人看的，例如 `1.2` |
| `@minApi` | 需要的最低接口版本，现在是 `2.0`，一般不用写 |
| `@permission` | 要用的权限，逗号隔开，可以写多行。什么都不需要就写 `none` |
| `@connect` | 要连的网站，只写域名，空格隔开。写 `example.com` 也包含它的子域名；不写就是任何网站 |
| `@changelog` | 这一版改了什么，一行一条，可以写多行 |
| `@description`、`@author`、`@icon` | 介绍、作者、图标 |

权限没声明就用不了：调用会抛异常，注册不生效，日志里会写缺哪一个。用户装的时候能看到全部权限，以后可以逐个关掉，所以只写真正用到的，并且让插件在被关掉一项时还能正常工作。

| `@permission` | 要用到这些时声明 |
|---|---|
| `feed`、`comments`、`dynamics` | `lilite.feed.*`、`lilite.comments.*`、`lilite.dynamics.*` |
| `danmaku` | `lilite.danmaku.*` |
| `player` | `lilite.player.*`、`lilite.listen.*` |
| `network` | `fetch`、`WebSocket`、`lilite.download`、`GM_xmlhttpRequest`，以及显示别的网站的图片和网页 |
| `biliRead` | `lilite.bili.get`、`user`、`request`、`run` |
| `biliWrite` | `lilite.bili.post`、`lilite.live.send`，还有 `request`、`run` 里会改动账号的操作 |
| `cookie` | `lilite.bili.cookie()`，连 B站 的登录服务，或者把登录 Cookie 发给别的网站。**高危** |
| `rewrite` | `lilite.api.*` |
| `actions` | `lilite.actions.*` |
| `app` | 改 App 的设置、布局、主题、图标 |
| `ai` | `lilite.ai` |
| `ui` | `lilite.ui.*` |
| `clipboard` | `lilite.copy`、`lilite.photos.copy` |
| `files`、`photos`、`download` | `lilite.files.*`；`lilite.photos.*` 和 `lilite.download` 存进相册（`to: 'photos'`）；`lilite.cache.*` |
| `device` | `lilite.device.*`、`lilite.notify.*` |
| `live`、`agent`、`plugins`、`toy` | 同名的 `lilite.*` |

设置、`localStorage`、菜单、页面、面板和提示不需要权限。

- `cookie` 等于用户的登录状态。声明了也不会直接给，第一次用到时用户要再点一次「允许」；发到别的网站时，会写明发给谁。能用 `lilite.bili.get`、`post`、`request` 就不要用它。
- 发布到市场：打开插件详情页点「发布到插件市场」，先验证 B站 账号，几分钟内自动审核。市场里显示昵称和 UID；偷登录信息、偷偷操作账号的插件会被下架，并永久禁止投稿。

## 必须遵守

1. 只能用下面「API」里的 `lilite.*` 和网页标准里的 `fetch`、`WebSocket`、`localStorage`、`setTimeout`、`console`、`URL`、`Blob`、`FormData`。没有 `document`、`window`、`require`、`import`、`process`。
2. 过滤函数返回 `false` 才会隐藏，返回 `true` 或什么都不返回都保留。用块状箭头函数时别忘了 `return`。
3. `lilite.bili.get` 返回 B站 接口的完整 JSON：数据在 `res.data` 里（番剧接口在 `res.result` 里）。出错时会抛异常，不用自己检查 `code`。
4. 视频、评论、动态对象的字段都已经填好（没有值时是 0 或 ''），可以直接用 `video.owner.name`、`video.stat.view`。时长和时间都是**秒**。
5. 用户可能想调的数值（关键词、阈值、开关）写成 `lilite.settings`，不要写死在代码里。
6. 给用户看的文字用中文，简短。
7. 能用高层 API 就别用 `lilite.api.*` 改原始数据（换播放地址用 `player.redirect`，改页面布局用 `lilite.ui`）：筛选用 `filter`，改卡片用 `feed.map`，加功能用 `menu`、`player.button`、`page`、`sheet`、`video.section`、`feed.tab`。
8. 所有回调都可以是 `async`；顶层也可以直接 `await`。
9. 不要让用户粘贴 Cookie、密码、API Key；`lilite.bili.get/post` 自动带登录态，`lilite.ai` 自动用用户填好的模型。
10. 弹幕的 `filter` / `map` 和 `feed.map` 会对每一项调用，要快，不要在里面 `await`。要查接口的（成分、粉丝数）用 `comments.badge`，它在后台慢慢算。评论的 `filter` 和 `map` 每页一共只等 2 秒，超时就按原样显示。
11. 只想读内容（比如记下评论里的图片）就不要返回 `false`：`c => c.pictures.length > 0 && 记下(c)` 会把没有图的评论全部隐藏。写成 `c => { if (c.pictures.length) 记下(c); return true }`。
12. 页面函数（render）每次打开、刷新都会调用。打开就该看到的内容（排行、列表、详情）直接在 render 里 `await` 取，用户一打开就有；只有很慢的事（问 AI、几十次请求）才放进按钮或后台，结果存进 render 外面的变量，再 `refresh()`，不要在 render 里每次都做。
13. 同一个用户、视频会反复出现：查接口的结果用 `Map` 缓存，必要时存进 `localStorage`（存对象用 `JSON.stringify`）。

## 需求 → 用哪个 API

| 用户想要 | 用 |
|---|---|
| 首页/搜索/相关推荐里不显示某些视频 | `lilite.feed.filter(video => …)` |
| 隐藏某些评论 / 动态 / 弹幕 | `lilite.comments.filter`、`lilite.dynamics.filter`、`lilite.danmaku.filter` |
| 长按视频多一个选项 | `lilite.menu.video(标题, video => …)` |
| 长按视频标题多一个选项；选中评论文字后多一个选项 | `lilite.menu.title(标题, video => …)`；`lilite.menu.text(标题, ({ text }) => …)` |
| 播放页多一个按钮 | `lilite.player.button(标题, (video, state) => …, { place: 'inlineBottom' })`，`place` 决定它直接出现在画面上的哪里 |
| 按钮亮起、换字、加角标、先藏起来 | `const b = lilite.player.button(…)`，之后 `b.update({ active: true, badge: '3' })` |
| 画面上一直显示点什么（剩余时间、比分、歌词） | `lilite.player.overlay((video, state) => [ …Block ], { place: 'topRight' })` |
| 缩成应用内小窗、小窗里显示弹幕或文字 | `lilite.player.mini()`、`lilite.app.settings.set('play.miniBullets', true)`、`lilite.player.overlay(…, { mini: true })` |
| 立刻飞一条自己看的弹幕 | `lilite.danmaku.show('前方高能', { color: 'yellow' })` |
| 换掉点赞、收藏、分享、关注、发弹幕这些按钮的行为 | `lilite.actions.on('favorite', async video => { …; return true })` |
| 替用户按下 App 的按钮 | `lilite.actions.run('like')` |
| 隐藏、换掉 App 页面里的某一块，或在旁边加内容 | `lilite.ui.hide('video.tags')`、`lilite.ui.replace(位置, …)`、`lilite.ui.insert(位置, …)` |
| 换掉 App 的整个页面（历史、收藏夹、排行…） | `lilite.ui.page('history', () => [ …Block ], { title: '历史' })` |
| 在 App 的页面右上角、视频点赞那一排加按钮 | `lilite.ui.button('favorites', 标题, fn, { symbol })`、`lilite.ui.button('video.actions', …)` |
| 去掉、重排点赞投币收藏那一排 | `lilite.ui.actionBar({ hide: ['dislike'], order: ['favorite', 'like'] })` |
| 双击、长按画面做别的事，键盘快捷键 | `lilite.actions.on('doubleTap' / 'longPress', …)`、`lilite.app.shortcut('cmd+k', 标题, fn)` |
| 给某个 toy（B 站网页小游戏）加功能、画标注、做修改器 | `lilite.toy.mod(toy 链接或 slug, mod => { … })`，见「给 toy 写模块」 |
| 拿到视频的播放地址、下载视频 | `await lilite.player.resolve(bvid, { mp4: true })`，再 `lilite.download` |
| 换 CDN、用自己的代理或别的播放源 | `lilite.player.redirect((video, source) => { source.video.forEach(v => v.url = …) })`（离线缓存也走这里，地址要是 https） |
| 播放别的网站的视频（mp4、m3u8…） | `lilite.player.playURL(网址, { title, headers })` |
| 加自己的字幕、换画质音质、截图、全屏、画中画 | `lilite.player.addSubtitle`、`setQuality`、`capture`、`fullscreen`、`pip` |
| 看完/开始播放时自动做点什么 | `lilite.player.on('end' / 'start', …)` |
| 控制播放（跳转、倍速） | `lilite.player.seek`、`setRate`、`pause`、`play` |
| 改视频卡片的标题、封面，加「已看过」这类小标签 | `lilite.feed.map(video => { video.badge = '…' })` |
| 评论者名字后面加标签（成分、等级、粉丝） | `lilite.comments.badge(async c => '标签')` |
| 改弹幕颜色/文字，或给视频加自己的弹幕 | `lilite.danmaku.map(d => …)`、`lilite.danmaku.add(video => [弹幕])` |
| 自动跳过片头片尾/广告，或在进度条上标出片段 | `lilite.player.segments(video => [{ start, end, title, action }])` |
| 播放时每秒做点什么（字幕、提醒、记录） | `lilite.player.on('time', (video, state) => …)` |
| 一个新页面（统计、工具、仪表盘、列表、小游戏） | `lilite.page(标题, render, { entry: 'mine' })` |
| 弹出结果、选项（点菜单/按钮后） | `await lilite.sheet(标题, () => [ …Block ])` |
| 视频页里多一块信息（数据、分析、AI 总结） | `lilite.video.section(标题, video => [ …Block ])` |
| 让 AI 总结、分类、翻译、打分 | `await lilite.ai(问题)`、`await lilite.ai({ prompt, json: true })` |
| 首页多一个频道 | `lilite.feed.tab(标题, async page => 视频数组)` |
| 首页右上角多一个按钮、底栏多一个栏目 | `lilite.page(标题, render, { entry: 'home' })`、`{ entry: 'tab' }` |
| 打开 App 自己的页面（历史、稍后再看、插件、设置里的某一类…） | `lilite.app.open('plugins')`，全部名字用 `await lilite.app.pages()` 查 |
| 「我的」页或首页右上角加一个按了就做事的入口 | `lilite.ui.entry(标题, () => …, { place: 'mine', symbol })` |
| 听视频（只听声音）、播放列表 | `lilite.listen.play(视频或数组)`、`add`、`next`、`lilite.listen.on('track', state => …)` |
| 改评论、动态的正文 | `lilite.comments.map`、`lilite.dynamics.map` |
| 不看置顶的购物广告评论 | `lilite.comments.filter(c => !(c.pinned && c.goods))` |
| 动态、大图、专栏、私信、直播弹幕、弹幕列表的菜单 | `lilite.menu.dynamic / image / article / message / live / danmaku / season / favorite` |
| 直播间弹幕（记录、筛选、提醒、自动回复） | `lilite.live.on('message', (m, room) => …)`、`lilite.live.filter`、`lilite.live.send` |
| 把图片、视频存进相册，自己起文件名 | `lilite.photos.save(网址, { name, album })` |
| 把图片拷贝到剪贴板（`lilite.copy` 只能复制文字） | `lilite.photos.copy(网址)` |
| 改 App 自带「保存图片」的相簿和文件名 | `lilite.actions.on('saveImage', p => ({ album: 'B站图片', name: … }))` |
| 下载文件、存大数据 | `lilite.download(网址, { name })`、`lilite.files.write / read` |
| 离线缓存视频 | `lilite.cache.add(bvid, { quality })` |
| 改 App 的设置、底栏、首页频道、主题、图标 | `lilite.app.settings.set`、`lilite.app.layout.set`、`lilite.app.themes.apply`、`lilite.app.icons.set` |
| 回到前台、断网、切换深色时做点什么 | `lilite.app.on('foreground' / 'network' / 'appearance', …)` |
| 被快捷指令、别的 App 用链接打开 | `lilite.app.on('url', ({ query }) => …)`，链接是 `lilite://plugin/<插件 id>/run?键=值` |
| 定时提醒 | `lilite.notify.show(标题, { daily: '08:30' })` |
| 震动、朗读、扫码、剪贴板 | `lilite.device.haptic / speak / scan / paste` |
| 让 AI 助手多会一样东西 | `lilite.agent.tool(英文名, 说明, { 参数: '说明' }, async args => …)` |
| 和别的插件配合 | `lilite.plugins.expose(名字, fn)`、`lilite.plugins.call(插件, 名字, …)` |
| 调 B站 接口 | `lilite.bili.get(path, params)`、`lilite.bili.post(path, form)`，其它形式用 `lilite.bili.request(url, { method, json, sign })` |
| 点赞、收藏、关注、发动态等常用操作 | `lilite.bili.run('like', { bvid })`，全部名字用 `await lilite.bili.commands()` 查 |
| 访问别的网站（可带自己的请求头、收字节、流式） | `fetch(url, { headers, onChunk })`、`WebSocket` |
| 记住数据 | `localStorage`（小）、`lilite.files`（大） |
| 改 App 收到的 B站 数据 / 请求参数 | `lilite.api.response(path, json => …)`、`lilite.api.request(path, req => …)` |
| 改 App 内打开的网页 | 写油猴脚本（头部加 `@match`），见最后一节 |

## 把界面做好看

App 会用自己的卡片样式画 Block，你负责把内容组织好：

- 用 `{ header: '…' }` 分组，每组几行，别把几十行堆在一组里。挨着的行会自动合成一张卡片。
- 仪表盘先放 `{ stats: [...] }`（2–4 个大数字），再放 `{ chart }`，最后放明细列表。
- 页面要搜索就写 `lilite.page(标题, render, { search: '占位文字' })`：顶部出现系统样式的搜索框，用户一打字 render 就收到 `{ query }` 重新画。不要自己放一个 `input` 块当搜索框。
- 页面里的分类/时间范围切换用 `{ segments }`，状态存在外面的变量里；下拉选项多用 `{ select }`。
- 列表里一行点开详情：`{ title, avatar, value, action: () => lilite.sheet(…) }`；`{ users }` 只能点开空间。
- 每行配一个 `symbol` 图标、有数值就写在 `value`；人用 `avatar`，视频直接用 `{ videos }`（`style: 'cards'` 是双列大卡片）。
- 一个页面只放一个 `primary: true` 的主按钮；删除、清空用 `destructive: true`。
- 没有数据时返回 `{ empty: '…', symbol: '…' }`，加载中的长任务给 `{ progress }` 或在按钮里 `lilite.toast`。
- 要自由排版、动画、canvas、小游戏，就用 `{ html }`：只有一个 html 块的页面会铺满整屏，颜色用主题变量 `var(--lilite-accent)`、`--lilite-text`、`--lilite-secondary`、`--lilite-card`（深浅色自动切换，别写死颜色），能点的东西至少 44×44，用 `window.lilite.post()` 和插件通信。

## 示例

### 屏蔽短视频和标题党

```js
// ==LiLite==
// @id          com.example.title-filter
// @name        标题党屏蔽
// @versionCode 1
// @version     1.0
// @description 不显示太短的视频和标题里带屏蔽词的视频
// @permission  feed
// ==/LiLite==

const s = lilite.settings({
  words: { title: '屏蔽词（用逗号分隔）', default: '震惊,速看,必看' },
  minSeconds: { title: '最短时长（秒）', default: 30 },
})

lilite.feed.filter(video => {
  if (video.duration > 0 && video.duration < s.minSeconds) return false
  const words = s.words.split(/[,，]/).map(w => w.trim()).filter(Boolean)
  return !words.some(w => video.title.includes(w))
})
```

### 视频菜单：复制链接、加入稍后再看

```js
// ==LiLite==
// @id          com.example.link-copy
// @name        视频小工具
// @versionCode 1
// @version     1.0
// @permission  biliWrite, clipboard
// ==/LiLite==

lilite.menu.video('复制标题和链接', video => {
  lilite.copy(`${video.title} ${video.url}`)
  lilite.toast('已复制')
}, { symbol: 'link' })

lilite.menu.video('加入稍后再看', async video => {
  await lilite.bili.post('/x/v2/history/toview/add', { aid: video.aid })
  lilite.toast('已加入稍后再看')
}, { symbol: 'clock' })
```

### 播放页按钮和播放事件

```js
// ==LiLite==
// @id          com.example.player-tools
// @name        跳过片头
// @versionCode 1
// @version     1.0
// @permission  player
// ==/LiLite==

const s = lilite.settings({ skip: { title: '片头长度（秒）', default: 90 } })

lilite.player.button('跳过片头', (video, state) => lilite.player.seek(state.time + s.skip), { symbol: 'forward.end' })

lilite.player.on('end', video => {
  const n = Number(localStorage.getItem('watched') || 0) + 1
  localStorage.setItem('watched', String(n))
})
```

### 页面：统计和列表

```js
// ==LiLite==
// @id          com.example.stats-page
// @name        每周必看
// @versionCode 1
// @version     1.0
// @permission  biliRead
// ==/LiLite==

lilite.page('每周必看', async () => {
  const res = await lilite.bili.get('/x/web-interface/popular/series/one', { number: 1 })
  return [
    { header: res.data.config.label },
    { text: '本周编辑推荐' },
    { videos: res.data.list },
  ]
})

lilite.feed.tab('每周必看', async page => {
  if (page > 1) return []
  return (await lilite.bili.get('/x/web-interface/popular/series/one', { number: 1 })).data.list
})
```

### 带开关和输入框的页面

```js
// ==LiLite==
// @id          com.example.switch-page
// @name        关键词记录
// @versionCode 1
// @version     1.0
// @permission  feed
// ==/LiLite==

const load = () => JSON.parse(localStorage.getItem('words') || '[]')
const save = list => localStorage.setItem('words', JSON.stringify(list))

lilite.page('关键词', () => [
  { input: '添加关键词', placeholder: '输入后回车', onSubmit: text => save([...load(), text]) },
  { header: '已添加' },
  ...load().map((w, i) => ({ title: w, action: () => save(load().filter((_, j) => j !== i)), subtitle: '点一下删除' })),
  { button: '全部清空', destructive: true, action: () => save([]) },
])

lilite.feed.filter(video => !load().some(w => video.title.includes(w)))
```

### 卡片标签和评论成分

```js
// ==LiLite==
// @id          com.example.card-labels
// @name        看过标记与成分
// @versionCode 1
// @version     1.0
// @permission  feed, comments, player, biliRead
// ==/LiLite==

const seen = new Set(JSON.parse(localStorage.getItem('seen') || '[]'))
lilite.player.on('start', video => {
  seen.add(video.bvid)
  localStorage.setItem('seen', JSON.stringify([...seen].slice(-2000)))
})
lilite.feed.map(video => {
  if (seen.has(video.bvid)) video.badge = '已看过'
  video.title = video.title.replace(/【[^】]{0,8}】/g, '').trim()
})

const cache = new Map()
lilite.comments.badge(async c => {
  if (!cache.has(c.user.mid)) {
    cache.set(c.user.mid, lilite.bili.get('/x/web-interface/card', { mid: c.user.mid }).then(r => r.data.card.fans).catch(() => 0))
  }
  const fans = await cache.get(c.user.mid)
  return fans >= 10000 ? { text: `${Math.round(fans / 1000) / 10} 万粉`, color: 'orange' } : null
})
```

### 片段跳过、自定义弹幕

```js
// ==LiLite==
// @id          com.example.segment-skip
// @name        片头片尾
// @versionCode 1
// @version     1.0
// @permission  danmaku, player
// ==/LiLite==

const s = lilite.settings({ intro: { title: '片头（秒）', default: 90 }, outro: { title: '片尾（秒）', default: 60 } })

lilite.player.segments(video => {
  if (video.duration < 600) return []
  return [
    { start: 0, end: s.intro, title: '片头' },
    { start: video.duration - s.outro, end: video.duration, title: '片尾', action: 'ask' },
  ]
})

lilite.danmaku.add(video => [{ text: '欢迎来到 ' + video.owner.name + ' 的视频', time: 3, color: 'pink', mode: 'top' }])
lilite.danmaku.map(d => { if (/^(哈|h){4,}$/i.test(d.text)) d.text = '哈哈哈' })
```

### 面板和 AI

```js
// ==LiLite==
// @id          com.example.ai-panel
// @name        评论 AI 分析
// @versionCode 1
// @version     1.0
// @permission  biliRead, ai
// ==/LiLite==

lilite.menu.video('AI 分析评论', async video => {
  lilite.toast('正在读评论…')
  const res = await lilite.bili.get('/x/v2/reply/main', { type: 1, oid: video.aid, mode: 3 })
  const texts = (res.data.replies || []).map(r => r.content.message).slice(0, 40)
  const r = await lilite.ai({
    system: '你是 B站 评论分析助手，回答用中文。',
    prompt: '分析下面的评论，返回 {"positive":0-100,"summary":"一句话","topics":["话题"]}：\n' + texts.join('\n'),
    json: true,
  })
  await lilite.sheet('评论分析', () => [
    { stats: [{ title: '好评', value: r.positive + '%', symbol: 'hand.thumbsup.fill', color: 'green' },
              { title: '评论', value: texts.length, symbol: 'text.bubble.fill' }] },
    { chart: 'pie', data: [{ label: '正面', value: r.positive }, { label: '其它', value: 100 - r.positive }] },
    { header: '总结' },
    { text: r.summary },
    { tags: r.topics },
  ])
}, { symbol: 'sparkles' })
```

### 视频页区块

```js
// ==LiLite==
// @id          com.example.video-section
// @name        视频数据
// @versionCode 1
// @version     1.0
// @permission  biliRead
// ==/LiLite==

lilite.video.section('数据', async video => {
  const v = (await lilite.bili.get('/x/web-interface/view', { bvid: video.bvid })).data
  const rate = n => (n / Math.max(v.stat.view, 1) * 100).toFixed(2) + '%'
  return [
    { stats: [
      { title: '点赞率', value: rate(v.stat.like), symbol: 'hand.thumbsup.fill', color: 'pink' },
      { title: '投币率', value: rate(v.stat.coin), symbol: 'bitcoinsign.circle.fill', color: 'orange' },
      { title: '收藏率', value: rate(v.stat.favorite), symbol: 'star.fill', color: 'yellow' },
    ] },
  ]
})
```

### 复杂插件：带仪表盘、搜索、筛选和网页的多功能工具

```js
// ==LiLite==
// @id          com.example.multi-tool
// @name        追更助手
// @versionCode 1
// @version     1.0
// @description 关注 UP 主更新统计、卡片标记、看过记录、我的页入口
// @permission  feed, biliRead
// ==/LiLite==

const store = {
  get: (k, d) => { try { return JSON.parse(localStorage.getItem(k)) ?? d } catch { return d } },
  set: (k, v) => localStorage.setItem(k, JSON.stringify(v)),
}
let range = 'week'            // 页面状态放在外面
let loading = false
let report = store.get('report', null)

async function refresh() {
  loading = true
  dashboard.refresh()
  try {
    const me = await lilite.bili.user()
    if (!me) throw new Error('先登录')
    const ups = (await lilite.bili.get('/x/relation/followings', { vmid: me.mid, ps: 20 })).data.list
    const rows = []
    for (const up of ups.slice(0, 10)) {
      const res = await lilite.bili.get('/x/space/wbi/arc/search', { mid: up.mid, ps: 5 })
      rows.push({ mid: up.mid, name: up.uname, face: up.face, videos: res.data.list.vlist })
    }
    report = { at: Date.now(), rows }
    store.set('report', report)
  } catch (e) {
    lilite.toast('刷新失败：' + e.message)
  } finally {
    loading = false
    dashboard.refresh()
  }
}

const dashboard = lilite.page('追更', ({ query }) => {
  if (!report) return [
    { empty: '还没有数据', symbol: 'person.2.wave.2' },
    { button: loading ? '读取中…' : '读取关注的 UP 主', primary: true, action: refresh },
  ]
  const days = range === 'week' ? 7 : 30
  const since = Date.now() / 1000 - days * 86400
  const rows = report.rows.filter(r => !query || r.name.includes(query))
  const fresh = rows.map(r => ({ ...r, count: r.videos.filter(v => v.created >= since).length }))
  return [
    { segments: [{ title: '近 7 天', value: 'week' }, { title: '近 30 天', value: 'month' }], value: range, onChange: v => { range = v } },
    { stats: [
      { title: 'UP 主', value: rows.length, symbol: 'person.2.fill' },
      { title: '新视频', value: fresh.reduce((a, r) => a + r.count, 0), symbol: 'play.rectangle.fill', color: 'pink' },
    ] },
    { chart: 'bar', title: '更新数', data: fresh.map(r => ({ label: r.name.slice(0, 4), value: r.count })) },
    { header: 'UP 主', note: '更新于 ' + new Date(report.at).toLocaleString() },
    ...fresh.map(r => ({ title: r.name, avatar: r.face, value: r.count + ' 个', url: 'https://space.bilibili.com/' + r.mid })),
    { button: loading ? '刷新中…' : '重新读取', action: refresh, symbol: 'arrow.clockwise' },
  ]
}, { entry: 'mine', symbol: 'person.2.wave.2.fill', color: 'teal', search: '筛选 UP 主' })

lilite.feed.map(video => {
  const up = report?.rows.find(r => r.mid === video.owner.mid)
  if (up) video.badge = '追更'
})
```

### 播放器：摆在画面上的按钮、浮层和自己的收藏

```js
// ==LiLite==
// @id          com.example.player-buttons
// @name        播放器增强
// @versionCode 1
// @version     1.0
// @description 画面上的计时、下载按钮、点收藏先选收藏夹
// @permission  player, network, biliRead, biliWrite, actions
// ==/LiLite==

lilite.player.overlay((video, state) => {
  const left = Math.max(0, state.duration - state.time) / state.rate
  return [{ text: `还剩 ${Math.floor(left / 60)}:${String(Math.floor(left % 60)).padStart(2, '0')}` }]
}, { place: 'topRight' })

const save = lilite.player.button('下载', async video => {
  save.update({ active: true })
  try {
    const source = await lilite.player.resolve(video, { mp4: true })
    await lilite.download(source.files[0], {
      name: video.title + '.mp4', headers: source.headers, to: 'photos',
      onProgress: p => save.update({ badge: Math.round(p.progress * 100) + '%' }),
    })
    lilite.toast('已存进相册')
  } finally { save.update({ active: false, badge: '' }) }
}, { symbol: 'arrow.down.circle', place: ['inlineBottom', 'wideLeft'] })

lilite.actions.on('favorite', async video => {
  const me = await lilite.bili.user()
  if (!me) return
  const folders = (await lilite.bili.get('/x/v3/fav/folder/created/list-all', { up_mid: me.mid, type: 2, rid: video.aid })).data.list || []
  await lilite.sheet('收藏到', () => folders.map(f => ({
    title: f.title, value: f.media_count + ' 个', symbol: f.fav_state ? 'star.fill' : 'star', color: 'yellow',
    action: async () => {
      await lilite.bili.post('/x/v3/fav/resource/deal', { rid: video.aid, type: 2, [f.fav_state ? 'del_media_ids' : 'add_media_ids']: f.id })
      f.fav_state = f.fav_state ? 0 : 1
    },
  })))
  return true   // 已经处理，App 不再执行原来的收藏
})
```

### 改 App 的页面，放进底栏，接快捷指令

```js
// ==LiLite==
// @id          com.example.app-pages
// @name        清爽布局
// @versionCode 1
// @version     1.0
// @permission  biliRead, ui, actions
// ==/LiLite==

const s = lilite.settings({ tags: { title: '隐藏视频标签', default: true }, hot: { title: '隐藏热搜', default: true } })
if (s.tags) lilite.ui.hide('video.tags')
if (s.hot) lilite.ui.hide('search.hot')

lilite.ui.insert('mine.top', async () => {
  const list = (await lilite.bili.get('/x/web-interface/history/cursor', { ps: 30 })).data.list
  const today = new Date().setHours(0, 0, 0, 0) / 1000
  return [{ stats: [{ title: '今天看了', value: list.filter(v => v.view_at >= today).length + ' 个', symbol: 'play.rectangle.fill' }] }]
})

lilite.page('稍后看', async () => [{ videos: (await lilite.bili.get('/x/v2/history/toview')).data.list || [] }], { entry: 'tab', symbol: 'clock' })

// 快捷指令打开 lilite://plugin/<插件 id>/run?word=猫
lilite.app.on('url', ({ query }) => lilite.actions.run('search', query.word))
```

### 加按钮、换掉整页、重排操作栏

```js
// ==LiLite==
// @id          com.example.action-row
// @name        我的历史
// @versionCode 1
// @version     1.0
// @permission  player, network, biliRead, ui, photos
// ==/LiLite==

lilite.ui.actionBar({ hide: ['dislike'], order: ['favorite', '下载', 'like'] })
lilite.ui.button('video.actions', '下载', async video => {
  const source = await lilite.player.resolve(video, { mp4: true })
  await lilite.download(source.files[0], { name: video.title + '.mp4', headers: source.headers, to: 'photos' })
}, { symbol: 'arrow.down.circle' })

lilite.ui.page('history', async ({ query }) => {
  const list = (await lilite.bili.get('/x/web-interface/history/cursor', { ps: 30 })).data.list
  const shown = list.filter(v => v.history.bvid && (!query || v.title.includes(query)))
  return [{ videos: shown.map(v => ({ bvid: v.history.bvid, title: v.title, cover: v.cover, owner: { mid: v.author_mid, name: v.author_name }, duration: v.duration })) }]
}, { title: '历史', search: '搜索历史' })
```

### 给 toy 写模块

模块函数会原样送进 toy 的网页里运行：只能用参数 `mod` 和网页自己的东西，函数外面的 `lilite`、变量、辅助函数（比如格式化时间的）都拿不到，要用就写在模块函数里面。先让用户说出 toy 的链接；不确定游戏里的对象叫什么，就让 App 里的 AI 助手打开这个 toy 查看，或写成能适应的形式。

```js
// ==LiLite==
// @id          com.example.toy-mod
// @name        星夜信使助手
// @versionCode 1
// @version     1.0
// @permission  toy
// ==/LiLite==

const helper = lilite.toy.mod('the-starry-flight', mod => {
  mod.slider('速度', { min: 0.5, max: 4, step: 0.1, value: 1 }, v => mod.speed(v))
  const show = mod.toggle('显示帧率', { value: true })
  let frames = 0, fps = 0, since = performance.now()
  mod.frame(() => {
    frames++
    const now = performance.now()
    if (now - since > 1000) { fps = frames; frames = 0; since = now; if (fps < 30) mod.send({ slow: fps }) }
  })
  mod.draw((ctx, width) => {
    if (!show.value) return
    ctx.font = '600 14px system-ui'
    ctx.fillStyle = '#fff'
    ctx.fillText(fps + ' 帧', width - 70, 28)
  })
  mod.expose('fps', () => fps)
}, { title: '速度和帧率' })

lilite.toy.on('message', data => { if (data.slow) lilite.toast('有点卡：' + data.slow + ' 帧') })
```

`mod` 的全部写法在下面的 LiLiteMods 声明里。

### 直播间

```js
// ==LiLite==
// @id          com.example.live-room
// @name        直播助手
// @versionCode 1
// @version     1.0
// @permission  files, device, live
// ==/LiLite==

const s = lilite.settings({ words: { title: '提醒词（逗号分隔）', default: '抽奖,上车' } })
const has = text => s.words.split(/[,，]/).some(w => w.trim() && text.includes(w.trim()))
lilite.live.filter(m => !/^(1|666+|哈+)$/.test(m.text))
lilite.live.on('message', (m, room) => {
  if (!has(m.text)) return
  lilite.device.haptic('success')
  lilite.toast(m.user.name + '：' + m.text)
})
lilite.live.on('superchat', (c, room) => lilite.files.append('醒目留言.txt', `${room.title}\t${c.user.name}\t¥${c.price}\t${c.text}\n`))
```

### 改接口数据

```js
// ==LiLite==
// @id          com.example.api-rewrite
// @name        显示真实播放量
// @versionCode 1
// @version     1.0
// @permission  rewrite
// ==/LiLite==

lilite.api.response('/x/web-interface/view', json => {
  if (json.code === 0) json.data.title = `${json.data.title}（${json.data.stat.view} 播放）`
})
```

## 常用 B站 接口（`lilite.bili.get` 的 path）

都在 api.bilibili.com 上，返回 `{ code, message, data }`。

| 接口 | 参数 | data 里有 |
|---|---|---|
| `/x/web-interface/view` | `bvid` | 视频详情：`title`、`desc`、`owner`、`stat`、`pages[]`（cid、part） |
| `/x/web-interface/archive/related` | `bvid` | 相关推荐，`data` 本身就是视频数组 |
| `/x/web-interface/popular` | `pn`、`ps` | 热门：`list[]` 视频 |
| `/x/web-interface/popular/series/one` | `number`（第几期） | 每周必看：`config.label`、`list[]` |
| `/x/web-interface/ranking/v2` | `rid`（0 全站）、`type: 'all'` | 排行榜：`list[]` |
| `/x/web-interface/wbi/index/top/feed/rcmd` | `ps` | 首页推荐：`item[]` |
| `/x/web-interface/wbi/search/type` | `search_type: 'video'`、`keyword`、`page` | 搜索视频：`result[]`（`title` 带 `<em>`，`duration` 是 '3:45' 文字，`author`、`mid`、`play`） |
| `/x/web-interface/wbi/search/type` | `search_type: 'bili_user'`（不是 `bi_user`）、`keyword`、`page` | 搜索用户：`result[]`（`mid`、`uname`、`upic` 头像、`fans`、`videos` 投稿数、`usign`） |
| `/x/web-interface/card` | `mid` | 用户：`card.name`、`card.face`、`card.fans`、`card.sign`、`card.level_info.current_level`，`archive_count` 投稿数、`like_num` 获赞 |
| `/x/relation/stat` | `vmid` | 关注数 `following`、粉丝数 `follower` |
| `/x/relation/followings` | `vmid`、`pn`、`ps` | 关注列表：`list[]`（`mid`、`uname`、`face`） |
| `/x/space/wbi/arc/search` | `mid`、`pn`、`ps` | UP 主投稿：`list.vlist[]`（`bvid`、`title`、`pic`、`length` 是 '3:45' 文字、`play`、`created`），可直接放进 `{ videos }` |
| `/x/v2/history/toview` | 无 | 稍后再看：`list[]` 视频 |
| `/x/web-interface/history/cursor` | `ps` | 观看历史：`list[]`（`title`、`history.bvid`、`view_at`、`progress`） |
| `/x/v3/fav/folder/created/list-all` | `up_mid` | 收藏夹：`list[]`（`id`、`title`、`media_count`） |
| `/x/v3/fav/resource/list` | `media_id`、`pn`、`ps` | 收藏夹内容：`medias[]`（`bvid`、`title`、`cover`、`upper`） |
| `/x/v2/reply/main` | `type: 1`、`oid`（视频 aid）、`mode: 3` | 评论：`replies[]`（`content.message`、`member.uname`、`like`） |
| `/x/polymer/web-dynamic/v1/feed/all` | 无 | 关注动态：`items[]` |
| `/x/web-interface/nav` | 无 | 当前账号：`isLogin`、`mid`、`uname`、`money`（硬币） |

常用的 `lilite.bili.post`：点赞 `/x/web-interface/archive/like`（`aid`、`like: 1`），投币 `/x/web-interface/coin/add`（`aid`、`multiply: 1`），关注 `/x/relation/modify`（`fid`、`act: 1`），稍后再看 `/x/v2/history/toview/add`（`aid`）。

## 改 App 内网页（油猴脚本）

App 内浏览器打开的网页（专栏、活动页、B站 网页版等）可以用油猴脚本改。按 Tampermonkey 的写法，头部用 `==UserScript==` 并写 `@match`：

```js
// ==UserScript==
// @name     专栏去广告
// @match    https://www.bilibili.com/read/*
// @run-at   document-end
// ==/UserScript==

GM_addStyle('.ad-report, .right-side-bar { display: none !important; }')
```

这种脚本运行在网页里，有 `document`、`window`，没有 `lilite` 对象。支持 `GM_addStyle`、`GM_getValue`、`GM_setValue`、`GM_deleteValue`、`GM_listValues`、`GM_xmlhttpRequest`、`GM_setClipboard`、`GM_openInTab`、`GM_notification`、`GM_registerMenuCommand`、`GM_info`、`unsafeWindow`，以及 `GM.getValue` 这类 Promise 写法。

## 出错了怎么办

插件出错时，「设置 › 插件 › 这个插件 › 日志」会显示错误和行号，用户可以点「让 AI 助手修好」直接交给 App 里的助手，或点「复制给 AI」把错误、代码和当时的数据发给你。看到 `lilite.xxx 下没有 yyy` 这样的错误，按提示里给的名字改。


## API（lilite.d.ts）

```ts
// 轻哩插件 API（接口 2.0）。插件是一个 .js 文件，运行在 App 内的沙盒里（QuickJS，ES2023）。
// 没有 DOM、没有 Node、不能 import；可以直接用 fetch、WebSocket、localStorage、setTimeout、console、URL、Blob、FormData。
// 每个「注册」类函数（filter、map、button、page、menu…）都返回一个 Handle：handle.remove() 撤掉它，handle.update({ … }) 改它的标题、图标等。
// 所有 B站 数据的字段名都沿用 B站 接口的原名（bvid、aid、mid、owner、stat…）。

/** 视频。首页推荐、热门、排行、相关推荐、搜索、竖屏、菜单、播放事件里都是这个形状。字段一定存在（没有值时是 0 或 ''）。 */
interface Video {
  bvid: string          // 'BV1xx411c7mD'
  aid: number
  cid: number           // 第一个分 P 的 cid，不知道时为 0
  title: string         // 已去掉搜索结果里的 <em> 标签
  cover: string         // 封面图 https 地址（同 pic）
  pic: string
  duration: number      // 时长，秒
  desc: string          // 简介
  pubdate: number       // 发布时间，Unix 秒；不知道时为 0
  tname: string         // 分区名，如 '游戏'；不知道时为 ''
  owner: { mid: number; name: string; face: string }
  stat: { view: number; danmaku: number; like: number; coin: number; favorite: number; share: number; reply: number }
  isPortrait: boolean   // 竖屏视频
  reason: string        // 推荐理由（如 '已关注'），没有时为 ''
  url: string           // 'https://www.bilibili.com/video/BV…'
}

/** 评论。 */
interface Comment {
  rpid: number
  oid: number           // 所在视频/动态的 id
  text: string          // 评论正文
  time: number          // 发表时间，Unix 秒
  like: number
  replyCount: number    // 回复数
  isReply: boolean      // 是楼中楼回复
  pinned: boolean       // 置顶评论
  goods: boolean        // 带购物/带货链接（置顶广告评论就是 pinned && goods）
  location: string      // IP 属地，不知道时为 ''
  likedByUp: boolean    // UP 主觉得很赞
  links: string[]       // 正文里的链接
  pictures: string[]    // 配图地址
  user: { mid: number; name: string; face: string; level: number; vip: boolean }  // level：账号等级 0–6，总有值；0 就是 0 级新号，不表示「不知道」
}

/** 动态。 */
interface Dynamic {
  id: string
  type: string          // 'video' | 'image' | 'text' | 'forward' | 'article' | 'live' | 'other'
  text: string          // 正文（转发时是转发语）
  pictures: string[]    // 配图地址
  liked: boolean        // 我点过赞
  url: string
  time: number          // Unix 秒
  user: { mid: number; name: string; face: string }
  video: Video | null   // 投稿视频动态才有
  stat: { like: number; comment: number; forward: number }
}

/** 弹幕。 */
interface Danmaku {
  text: string
  time: number          // 出现在视频的第几秒
  mode: 'scroll' | 'top' | 'bottom' | 'other'
  color: string         // '#ffffff'
  size: number          // 字号，25 为标准
  weight: number        // 0–10，B站 给的质量分，越高越好
}

/** 用户（用户菜单里收到的）。 */
interface User { mid: number; name: string; face: string; url: string }

/** 当前登录的账号；没登录时 lilite.bili.user() 返回 null。 */
interface Account { mid: number; name: string; face: string; level: number; vip: boolean; coins: number }

/** 播放器此刻的状态。 */
interface PlayerState {
  video: Video
  time: number          // 当前播放到第几秒
  duration: number      // 总时长，秒
  rate: number          // 倍速
  playing: boolean
  quality: number       // 画质代码，如 80 = 1080P，116 = 1080P60，120 = 4K
  page: number          // 第几 P，从 1 开始
  bvid: string
  aid: number
  cid: number
  epId: number          // 番剧、影视的单集 id（ep 号），普通视频为 0
  seasonId: number      // 番剧的季 id，普通视频为 0
  fullscreen: boolean
  mini: boolean         // 缩成了应用内小窗
  danmaku: boolean      // 弹幕开着
  muted: boolean
  ready: boolean        // 画面已经出来
  width: number; height: number   // 画面像素
  error: string         // 播放失败的原因，没有时为 ''
}

/** 注册类函数的返回值。 */
interface Handle {
  remove(): void                                   // 撤掉（按钮、菜单、过滤器…立刻消失）
  update(patch: { title?: string; symbol?: string; active?: boolean; hidden?: boolean; badge?: string }): void  // 改样子
}

/** 视频的一种写法：'BV…'、'av…'、'ep…'，或带 bvid / aid / epId（可再带 cid）的对象。 */
type VideoRef = string | { bvid?: string; aid?: number; cid?: number; epId?: number }

/** 图片、文件的来源：网址、lilite.files 里的路径，或内容本身（ArrayBuffer / Uint8Array / Blob / File）。 */
type Source = string | ArrayBuffer | Uint8Array | Blob | { url: string }

/** 一路画面或声音。url 要带 PlaySource.headers 才能下载。 */
interface Track { id: number; name: string; url: string; backup: string[]; codecs: string; bandwidth: number; width?: number; height?: number; frameRate?: string }

/** 播放地址。B站 的画面和声音是分开的两个地址；mp4 这类单文件放在 files 里。地址约两小时后失效。 */
interface PlaySource {
  bvid: string; aid: number; cid: number; epId: number
  quality: number; qualityName: string
  video: Track | null; audio: Track | null   // 正在用（或最合适）的画面和声音
  videos?: Track[]; audios?: Track[]         // 全部可选的（只有 resolve 有）
  files: string[]                            // 画面声音在一起的文件地址
  preview: boolean                           // 只有试看片段
  headers: Record<string, string>            // 请求这些地址要带的请求头
}

/** 离线缓存里的一个视频。 */
interface Cached { id: string; bvid: string; aid: number; cid: number; title: string; part: string; cover: string
  state: 'queued' | 'downloading' | 'paused' | 'done' | 'failed'; progress: number; size: number; quality: number; audioOnly: boolean; error: string; added: number }

/** 插件文件夹里的一个文件。path 可以传给 lilite.files / photos.save / player.playURL。 */
interface FileInfo { path: string; name: string; size: number; folder: boolean; modified: number; mime: string; url: string }

/** 直播间。 */
interface LiveRoom { id: number; title: string; cover: string; user: { mid: number; name: string }; online: number; watched: number; url: string }
/** 直播弹幕。 */
interface LiveMessage { text: string; time: number; user: { mid: number; name: string; medal: string }; paid: boolean; reply: string }

/** App 当前的页面。tab 是底栏栏目，depth 是往里进了几层。 */
/** 听视频里的一条。id 用来移除，current 是正在听的。 */
interface ListenTrack { id: string; bvid: string; cid: number; title: string; artist: string; cover: string; duration: number; current: boolean }
interface ListenState { track: ListenTrack; time: number; duration: number; rate: number; playing: boolean; loading: boolean; repeat: 'pause' | 'list' | 'one' | 'all' | 'shuffle' }

interface AppPage { tab: string; title: string; depth: number; sheet: boolean; fullscreen: boolean; video: Video | null }

/** App 的一个设置项。locked 的只有用户自己能改。 */
interface AppSetting { key: string; title: string; group: string; value: string; shown: string; default: string; accepts: string; locked: boolean }

/** lilite.feed.map 的返回值：改这几项（不写的不变）。也可以直接改收到的 video 对象（title/cover/badge），不用 return。 */
interface VideoPatch {
  title?: string        // 新标题
  cover?: string        // 新封面 https 地址
  badge?: string        // 卡片上的小标签（最多 12 个字），显示在推荐理由的位置，如 '已看过'、'4K'
}

/** 评论旁边的小标签：一个字符串、{ text, color }，或它们的数组（最多 4 个）。返回 null/undefined/false 就没有标签。 */
type CommentTag = string | { text: string; color?: Color }

/** 颜色：名字或 '#rrggbb'。 */
type Color = 'blue' | 'pink' | 'red' | 'orange' | 'yellow' | 'green' | 'teal' | 'purple' | 'indigo' | 'gray' | string

/** 自己加的弹幕。time 是秒数或 '1:30' 这样的文字。 */
interface NewDanmaku {
  text: string          // 最多 100 字
  time: number | string
  color?: Color         // 默认白色；名字可以是 white/red/orange/yellow/green/cyan/blue/purple/pink/gray
  mode?: 'scroll' | 'top' | 'bottom'  // 默认滚动
  size?: number         // 12–64，标准 25
}

/** 播放时的一个片段（片头、片尾、广告、名场面…）。 */
interface Segment {
  start: number | string   // 秒数或 '1:30'
  end: number | string     // 要大于 start
  title?: string           // 显示的名字，最多 20 字，默认 '片段'
  /** 'skip' 播到这里自动跳过（默认，会提示「已跳过」并可回看）；'ask' 显示「跳过」按钮让用户点；'mark' 只在进度条上标出来。 */
  action?: 'skip' | 'ask' | 'mark'
}

/** 播放器按钮的位置。 */
type ButtonPlace = 'inlineTop' | 'inlineBottom' | 'tallTop' | 'tallLeft' | 'wideTop' | 'wideLeft' | 'story'

/** 页面的入口。 */
type Entry = 'mine' | 'settings' | 'home' | 'tab'

/** App 页面里能隐藏、替换、插入的位置。 */
type SlotName =
  | 'home.search' | 'home.channels' | 'home.top'                                 // 首页：搜索栏、频道标签、推荐列表上方
  | 'dynamics.top' | 'dynamics.creators'                                         // 动态：列表上方、最近更新的 UP 主
  | 'mine.top' | 'mine.header' | 'mine.agent' | 'mine.shelves' | 'mine.links' | 'mine.bottom'  // 我的：顶部、账号卡片、AI 助手、历史收藏栏目、功能入口、底部
  | 'video.top' | 'video.creator' | 'video.title' | 'video.description' | 'video.tags' | 'video.actions'  // 视频页：简介顶部、UP 主、标题、简介、标签、点赞投币收藏
  | 'video.season' | 'video.parts' | 'video.related' | 'video.comments.top' | 'video.danmakuBar'  // 视频页：合集、分P、相关推荐、评论上方、弹幕输入栏
  | 'player.end'                                                                 // 播完页
  | 'live.header' | 'live.chat.top' | 'live.footer'                              // 直播间：主播栏、弹幕上方、底部输入栏
  | 'space.header' | 'space.top'                                                 // 空间：资料卡、内容上方
  | 'search.top' | 'search.history' | 'search.hot'                               // 搜索：顶部、搜索历史、热搜
  | `${PageName}.top` | `${PageName}.bottom`                                      // 下面每个页面的标题栏下面、底部（固定住，不随列表滚动）

/**
 * 能加按钮（ui.button）、能整页换掉（ui.page）的 App 页面，和函数收到的东西：history 历史记录、favorites 我的收藏、favorite 一个收藏夹（{ id, title }）、later 稍后再看、
 * downloads 离线缓存、subscriptions 我的订阅、bangumi 追番追剧、ranking 排行榜、liveHome 直播首页、inbox 消息、chat 私信对话（{ mid, name, face }）、
 * season 番剧详情（{ seasonId, title }）、article 专栏（{ id, opus }）、dynamic 动态详情（{ id }）、topic 话题（{ id, name }）、searchResults 搜索（{ query }）、listen 听视频、
 * myReplies 我的评论、toyHome Toy、settings 设置。
 */
type PageName = 'history' | 'favorites' | 'favorite' | 'later' | 'downloads' | 'subscriptions' | 'bangumi' | 'ranking' | 'liveHome' | 'inbox' | 'chat' | 'season'
  | 'article' | 'dynamic' | 'topic' | 'searchResults' | 'listen' | 'myReplies' | 'toyHome' | 'settings'

/** 正在运行的 toy（B 站网页小游戏）。modded：这一局改过，成绩不会上传。 */
interface ToyState { slug: string; title: string; url: string; ready: boolean; speed: number; modded: boolean }
interface ToyItem { slug: string; title: string; cover: string; author: string; mid: number; plays: number; url: string }
interface ToyHits { total: number; items: { id: number; name: string; value: number; locked: boolean; rule: string }[] }

/** feed.filter 生效的位置。 */
type FeedPlace = 'recommend' | 'popular' | 'following' | 'related' | 'ranking' | 'search' | 'portrait'

/**
 * 页面、面板、视频页区块里的一项。函数返回这样的数组，App 用自己的卡片样式画出来，从上到下排列：
 * 挨着的「行」类（title 行、toggle、select、slider、input）自动合进一张圆角卡片，用分隔线隔开；其余各占一块。
 * 函数（action / onChange / onSubmit / onMessage）可以直接写在里面；执行完后页面会自动重新调用 render 刷新。
 * 数组里的 null / false / 嵌套数组会被忽略或展开，所以可以写 cond && {...}、...list.map(...)。
 * symbol 是 SF Symbols 图标名（如 'star.fill'、'chart.bar.fill'、'flame.fill'）。
 */
type Block =
  | { header: string; note?: string }                                         // 分组标题（卡片上方的小字），note 是这组下面的说明
  | { title: string; subtitle?: string; value?: string; symbol?: string; color?: Color; image?: string; avatar?: string
      badge?: string; url?: string; action?: () => any
      menu?: { title: string; action: () => any; symbol?: string; color?: Color; destructive?: boolean }[] }  // 一行。image 方形缩略图，avatar 圆头像；badge 右侧小胶囊，跟 color 走，默认红；有 url/action 可点；menu 是长按菜单
  | { text: string }                                                          // 一段文字（独立卡片），支持 **粗体**、[链接](https://…)
  | { markdown: string }                                                      // 完整 Markdown：标题、列表、表格、代码块、引用
  | { image: string; ratio?: number; action?: () => any }                     // 大图，ratio = 宽/高，默认 16/9
  | { toggle: string; value: boolean; subtitle?: string; onChange: (on: boolean) => any }        // 开关
  | { button: string; action: () => any; primary?: boolean; destructive?: boolean; symbol?: string }  // 胶囊按钮；primary 是主色实心
  | { buttons: { title: string; action: () => any; primary?: boolean; destructive?: boolean; symbol?: string }[] }  // 一排按钮（最多 4 个）
  | { input: string; value?: string; placeholder?: string; multiline?: boolean; onSubmit: (text: string) => any }  // 输入框，input 是右边按钮的字
  | { select: string; options: (string | number | { title: string; value: string | number })[]; value?: string | number; onChange: (value: any) => any; symbol?: string }  // 下拉选择
  | { segments: (string | { title: string; value: string | number })[]; value?: string | number; onChange: (value: any) => any }  // 一排可选的胶囊（像分段控件）
  | { slider: string; min: number; max: number; step?: number; value: number; unit?: string; onChange: (value: number) => any }  // 滑块，松手时调用
  | { progress: number; title?: string; note?: string }                       // 进度条，0–1（或 0–100）
  | { stats: { title: string; value: string | number; symbol?: string; color?: Color; note?: string }[] }  // 数据卡片网格（大数字），适合仪表盘
  | { chart: 'bar' | 'line' | 'area' | 'pie' | 'donut'; data: ({ label: string; value: number; series?: string } | number)[]; title?: string; unit?: string; color?: Color }  // 图表；series 不同的点画成多条线/多组柱
  | { tags: string[]; onTap?: (tag: string) => any }                          // 一组标签胶囊，可点
  | { video: Video | object }                                                 // 一行视频（封面、标题、UP 主），点开播放
  | { videos: (Video | object)[]; style?: 'rows' | 'cards' }                  // 多个视频；'cards' 是首页那样的双列大卡片
  | { users: { mid: number; name: string; face?: string; subtitle?: string }[] }  // 用户列表（圆头像），点开空间
  | { html: string; height?: number; onMessage?: (data: any) => any }         // 一块网页（见下）
  | { code: string }                                                          // 等宽代码块，带复制按钮
  | { empty: string; symbol?: string }                                        // 空状态：大图标 + 一句话

// html 块：完整的网页（可以有 <style>、<script>、canvas、SVG、CSS 动画），背景透明，自动适应深色模式（用 CSS 的
// prefers-color-scheme）。不写 height 时按内容自动调高；页面里只有这一个 html 块且没写 height 时，它铺满整个页面（适合游戏、可视化）。
// 网页里的脚本可以用：
//   await window.lilite.post(data)   把 data 交给这一块的 onMessage(data)，得到它的返回值（只能是 JSON）
//   window.lilite.open(url)          在 App 里打开链接
//   window.lilite.toast(text)        小提示
// 网页不能联网加载脚本（没有 lilite.bili），要数据就在 onMessage 里用 lilite.bili.get 取了返回给网页。
// 颜色用 App 当前主题的 CSS 变量，深浅色自动切换：var(--lilite-accent) 主题色、--lilite-text 文字、--lilite-secondary 次要文字、
// --lilite-card 卡片底、--lilite-page 页面底、--lilite-separator 分割线。不要写死颜色。

/** 设置项。类型由 default 推断：数字→数字框，true/false→开关，文字→输入框，有 options→选择。 */
interface SettingSpec {
  title?: string        // 显示的名字，不写就用键名
  default?: number | boolean | string | string[]
  options?: (string | number | { title: string; value: string | number })[]
  description?: string  // 设置项下面的一行说明
  min?: number; max?: number; step?: number
  placeholder?: string
  multiline?: boolean   // 多行文字
}

declare const lilite: {
  /** 插件自己的信息。 */
  plugin: { id: string; name: string; version: string }

  app: {
    version: string; build: string; platform: string
    /** 插件接口版本，对应头部的 @minApi。 */
    api: number
    /** 设备和环境：model、system、systemVersion、idiom（phone/pad/mac）、width、height、landscape、safeArea、dark、language、battery、charging、lowPower、network、storageFree、accent（主题色）。 */
    device(): Promise<any>
    /**
     * App 事件：'launch' 启动完、'foreground' 回到前台、'background' 退到后台、'network'（'wifi'|'cellular'|'none'）、'appearance'（'dark'|'light'）、
     * 'theme'（{ id, name }）、'account'（{ mid } 或 null）、'page'（AppPage）、'tab'（栏目名）、'orientation'（'landscape'|'portrait'）、
     * 'url'（{ url, query }：别的 App 或快捷指令打开了 lilite://plugin/<插件 id>/run?键=值）、'notification'（用户点了插件发的通知，{ id, title, url }）、
     * 'settings'（{ key, title, value, before }）、'download'（Cached）、'battery'（{ level, charging }）。
     * @example lilite.app.on('url', ({ query }) => lilite.open(query.bv))
     */
    on(event: 'launch' | 'foreground' | 'background' | 'network' | 'appearance' | 'theme' | 'account' | 'page' | 'tab' | 'orientation' | 'url' | 'notification' | 'settings' | 'download' | 'battery', fn: (info: any) => any): Handle
    /** 实体键盘的快捷键，在 App 里任何地方都能用。 @example lilite.app.shortcut('cmd+shift+k', '跳过片头', () => lilite.player.seek(90)) */
    shortcut(keys: string, title: string, run: () => any): Handle
    /** 现在在哪个页面。 */
    page(): Promise<AppPage>
    /** 切到底栏的一个栏目：'home' | 'dynamics' | 'messages' | 'favorites' | 'search' | 'mine'，或栏目的名字。 */
    go(tab: string): Promise<boolean>
    /**
     * 打开 App 自己的任何一个页面，写 id 或中文名：'history'、'later'、'favorites'、'bangumi'、'subscriptions'、'downloads'、'listen'、'inbox'、'myReplies'、
     * 'searchResults'、'ranking'、'liveHome'、'toyHome'、'agent'、'themes'、'plugins'（插件页）、'settings'、'settings/playback'（设置里的某一类）…，全部用 pages() 查。
     * 快捷指令里可以直接用 lilite://page/<id>。
     * @example lilite.app.open('plugins')
     */
    open(page: string): Promise<boolean>
    pages(): Promise<{ id: string; title: string; url: string }[]>
    /** 返回上一页（或关掉弹出的页面）；没有可返回的是 false。 */
    back(): Promise<boolean>
    /** App 自己的全部设置：先用 list('关键词') 找到 key 和能填的值，再 set。 */
    // 推荐过滤的屏蔽词也在里面：key 是 'feed.filter.titlePattern'，多个词用 | 隔开。
    settings: {
      list(keyword?: string): Promise<AppSetting[]>
      get(key: string): Promise<AppSetting>
      set(key: string, value: string | number | boolean): Promise<{ key: string; title: string; before: string; value: string }>
    }
    /**
     * 布局：底栏栏目和顺序（tabs）、启动页（launch）、首页频道（channels）、首页左上角按钮（homeLead）和右上角按钮（homeButton）、我的页栏目（mine）、
     * 滑动收起等开关，以及播放器各处的按钮（playerButtons）。get() 的 available 里有能填的值；set 只写要改的。
     * @example await lilite.app.layout.set({ tabs: ['home', 'dynamics', 'mine'], channels: ['推荐', '热门'] })
     */
    layout: { get(): Promise<any>; set(patch: Record<string, any>): Promise<any> }
    /** 主题：已安装的列表、换上（id 或名字，'default' 是默认）、从网址/文件安装、删除、导出。export 把主题包放进插件文件夹，再用 lilite.files.export(info.path) 或 share 交给用户。 */
    themes: {
      list(): Promise<{ id: string; name: string; current: boolean; accent: string }[]>
      apply(id: string): Promise<boolean>
      install(source: Source, options?: { apply?: boolean }): Promise<{ id: string; name: string; current: boolean; accent: string }>
      remove(id: string): Promise<boolean>
      export(id: string): Promise<{ path: string; name: string; size: number; url: string }>
    }
    /** App 图标：可选的列表、换图标。 */
    icons: { list(): Promise<{ id: string; title: string; current: boolean }[]>; set(id: string | null): Promise<{ id: string; title: string }> }
  }

  /**
   * 定义设置项，返回一个对象，读它的属性就是当前值（用户改了设置会立刻变）。
   * 简写：lilite.settings({ minSeconds: 60 }) 等于 { minSeconds: { title: 'minSeconds', default: 60 } }。
   * 赋值会保存：s.count = s.count + 1。s.onChange(s => …) 在用户改设置后调用。
   * @example const s = lilite.settings({ minSeconds: { title: '最短时长（秒）', default: 60 } })
   */
  settings<T extends Record<string, SettingSpec | number | boolean | string>>(spec: T): { [K in keyof T]: any } & { onChange(fn: (s: any) => void): void; open(): void }

  feed: {
    /**
     * 筛选视频列表：对每个视频调用 fn，返回 false 就不显示，其余（true、undefined）都保留。
     * 第二个参数可限定位置：'recommend' 或 ['recommend', 'search']；不写就是全部位置。
     * fn 可以是 async 函数。
     * @example lilite.feed.filter(video => video.duration >= 60)
     * @example lilite.feed.filter((video, place) => place !== 'search' || video.stat.view > 1000)
     */
    filter(fn: (video: Video, place: FeedPlace) => boolean | void | Promise<boolean | void>, places?: FeedPlace | FeedPlace[]): Handle
    /**
     * 在首页加一个频道（顶部标签）。load(page) 返回这一页的视频数组，page 从 1 开始；返回空数组表示到底了。
     * 数组里可以直接放 B站 接口返回的视频对象，App 会自己认 bvid/title/pic/owner/stat/duration。
     * @example lilite.feed.tab('全站热门', async page => (await lilite.bili.get('/x/web-interface/popular', { pn: page, ps: 20 })).data.list)
     */
    tab(title: string, load: (page: number) => any[] | Promise<any[]>): Handle
    /**
     * 改视频卡片：对首页、搜索等列表里的每个视频调用 fn。直接改 video.title / video.cover / video.badge，
     * 或 return { title, cover, badge }；return false 不显示这个视频；什么都不返回就不改。places 同 filter。
     * 卡片很多，fn 要快；可以是 async，但整批 4 秒内要完成，否则这一批不改。
     * 收到的 video 是副本，改了 video.title 之后再读就是新标题：要用原标题的（比如取【】里的字），先存到变量里再改。
     * @example lilite.feed.map(video => { video.title = video.title.replace(/【.*?】/g, '') })
     * @example lilite.feed.map(video => video.stat.view > 1e6 ? { badge: '百万播放' } : null)
     */
    map(fn: (video: Video, place: FeedPlace) => VideoPatch | false | void | Promise<VideoPatch | false | void>, places?: FeedPlace | FeedPlace[]): Handle
  }
  comments: {
    /** 筛选评论：返回 false 隐藏这条评论。 @example lilite.comments.filter(c => !/加群|私信/.test(c.text)) */
    filter(fn: (comment: Comment) => boolean | void | Promise<boolean | void>): Handle
    /** 改评论正文：直接改 c.text，或 return 新文字；return false 不显示。 @example lilite.comments.map(c => { c.text = c.text.replace(/哈{3,}/g, '哈哈') }) */
    map(fn: (comment: Comment) => { text: string } | string | false | void | Promise<{ text: string } | string | false | void>): Handle
    /**
     * 在评论者名字后面加小标签（如成分、等级、粉丝）。评论先显示，标签算好了再出现，所以 fn 可以 await 查接口（20 秒内）。
     * 同一个用户会出现很多次，查接口的结果自己用 Map 缓存。标签变了（例如刚写了备注），调用返回值的 refresh() 马上重新显示。
     * @example lilite.comments.badge(c => c.user.level === 6 ? { text: '六级', color: 'pink' } : null)
     */
    badge(fn: (comment: Comment) => CommentTag | CommentTag[] | null | void | Promise<CommentTag | CommentTag[] | null | void>): Handle & { refresh(): void }
  }
  dynamics: {
    /** 筛选动态：返回 false 隐藏。 @example lilite.dynamics.filter(d => d.type !== 'forward') */
    filter(fn: (dynamic: Dynamic) => boolean | void | Promise<boolean | void>): Handle
    /** 改动态正文：直接改 d.text，或 return 新文字；return false 不显示。 */
    map(fn: (dynamic: Dynamic) => { text: string } | string | false | void | Promise<{ text: string } | string | false | void>): Handle
  }
  danmaku: {
    /** 筛选弹幕：返回 false 不显示这条。弹幕量大，函数要快，别在里面 await。 @example lilite.danmaku.filter(d => d.text.length <= 30) */
    filter(fn: (danmaku: Danmaku) => boolean | void): Handle
    /**
     * 改弹幕：直接改 d.text / d.color / d.mode / d.size，或 return 这些字段；return 字符串就是新文字；return false 不显示。要快，别 await。
     * @example lilite.danmaku.map(d => { if (/哈{3,}/.test(d.text)) d.text = '哈哈哈' })
     */
    map(fn: (danmaku: Danmaku) => Partial<NewDanmaku> | string | false | void): Handle
    /**
     * 给视频加自己的弹幕：每个视频（每个分 P）调用一次，返回弹幕数组（最多 5000 条），和原弹幕一起按时间出现。可以 await。
     * @example lilite.danmaku.add(async video => [{ text: '前方高能', time: '1:30', color: 'red', mode: 'top' }])
     */
    add(fn: (video: Video) => NewDanmaku[] | Promise<NewDanmaku[]>): Handle
    /** 现在就在画面上飞一条弹幕，只有自己看得到，不会发出去。 @example lilite.danmaku.show('前方高能', { color: 'yellow', mode: 'top' }) */
    show(text: string, options?: { color?: string; mode?: 'scroll' | 'top' | 'bottom'; size?: number }): Promise<void>
  }

  menu: {
    /**
     * 在视频的长按菜单和视频页「更多」菜单里加一项。symbol 是 SF Symbols 图标名。
     * @example lilite.menu.video('复制 BV 号', video => lilite.copy(video.bvid), { symbol: 'doc.on.doc' })
     */
    video(title: string, run: (video: Video) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 在评论的长按菜单里加一项。 */
    comment(title: string, run: (comment: Comment) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 在 UP 主/用户的菜单里加一项（空间页右上角）。 */
    user(title: string, run: (user: User) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 动态卡片右上角「更多」。 */
    dynamic(title: string, run: (dynamic: Dynamic) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 大图浏览时的菜单：url 是正在看的这张，urls 是全部，index 从 0 开始，motion 是实况视频地址；name 是 App 会用的文件名，author 是发图的人，id 是动态或评论编号。 @example lilite.menu.image('按 UP 名保存', p => lilite.photos.save(p.url, { name: '图' + (p.index + 1) })) */
    image(title: string, run: (picture: { url: string; urls: string[]; index: number; motion: string; name: string; author: string; id: string }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 直播间里点一条弹幕。 */
    live(title: string, run: (message: LiveMessage & { room: LiveRoom }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 弹幕列表里的一条弹幕。 */
    danmaku(title: string, run: (danmaku: Danmaku) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 专栏右上角「更多」。text 是正文，pictures 是配图。 */
    article(title: string, run: (article: { id: number; opus: string; title: string; url: string; text: string; pictures: string[]; user: { mid: number; name: string } }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 私信里的一条消息。mine：是我发的。 */
    message(title: string, run: (message: { text: string; mine: boolean; time: number; user: { mid: number; name: string } }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 长按「收藏」键的菜单（视频页、竖屏、全屏都有）。video 里还有 liked、coins、favorited。 @example lilite.menu.favorite('复制链接', v => lilite.copy('https://b23.tv/' + v.bvid), { symbol: 'link' }) */
    favorite(title: string, run: (video: Video & { liked: boolean; disliked: boolean; coins: number; favorited: boolean }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 长按视频页标题的菜单（复制标题、BV 号那里）。 @example lilite.menu.title('搜这个标题', v => lilite.open('bilibili://search?keyword=' + encodeURIComponent(v.title)), { symbol: 'magnifyingglass' }) */
    title(title: string, run: (video: Video) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 评论「自由复制」里选中文字后弹出的菜单：text 是选中的，whole 是全文。 @example lilite.menu.text('翻译', async s => lilite.alert('翻译', await lilite.ai('翻译成中文：' + s.text))) */
    text(title: string, run: (selection: { text: string; whole: string }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 番剧页的分享菜单。 */
    season(title: string, run: (episode: { epId: number; bvid: string; cid: number; title: string; season: string; cover: string; url: string }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
  }

  player: {
    /**
     * 播放事件：'start' 开始播放一个视频（换 P 也算），'end' 播放结束，'pause' 暂停，'play' 继续，'quality' 画质变了，
     * 'time' 播放中每秒一次（state.time 是当前秒数；要快），'ready' 画面出来了，'seek' 跳转了，'rate' 倍速变了，'buffering' 卡住在缓冲，
     * 'error' 播放失败（state.error 是原因），'fullscreen' / 'exitFullscreen'，'danmaku' 弹幕开关变了，'pip' 进出画中画，'mini' 进出应用内小窗（看 state.mini），'leave' 离开这个视频。
     * @example lilite.player.on('end', video => lilite.toast('看完了：' + video.title))
     */
    on(event: 'start' | 'end' | 'pause' | 'play' | 'quality' | 'time' | 'ready' | 'seek' | 'rate' | 'buffering' | 'error' | 'fullscreen' | 'exitFullscreen' | 'danmaku' | 'pip' | 'mini' | 'leave', fn: (video: Video, state: PlayerState) => any): Handle
    /**
     * 给视频标片段：每个视频（每个分 P）开始播放时调用一次，返回片段数组（最多 50 个）。可以 await（查自己的数据库、问 AI）。
     * 片段和「空降助手」用同一套：自动跳过会提示并可「回看」，'ask' 出「跳过」按钮，'mark' 在进度条上标色。
     * 播放中数据变了（例如刚加了一个标记），调用返回值的 refresh() 重新取。
     * @example lilite.player.segments(video => video.duration > 600 ? [{ start: 0, end: 90, title: '片头' }] : [])
     */
    segments(fn: (video: Video) => Segment[] | Promise<Segment[]>): Handle & { refresh(): void }
    /**
     * 加一个播放器按钮。默认在「更多」面板里，用户也能在「设置 › 播放器按钮」里把它摆到画面上的任何一处；写了 place 就默认出现在那里：
     * 'inlineTop' / 'inlineBottom' 小窗右上 / 底栏，'tallTop' / 'tallLeft' 竖屏全屏右上 / 左下，'wideTop' / 'wideLeft' 横屏全屏右上 / 左下，'story' 竖屏刷视频底栏。
     * active 高亮，badge 角标文字，hidden 先不显示；之后用返回值的 update({ active: true }) 改。
     * @example const b = lilite.player.button('跳过 90 秒', (video, state) => lilite.player.seek(state.time + 90), { symbol: 'goforward.90', place: ['wideLeft', 'inlineBottom'] })
     */
    button(title: string, run: (video: Video, state: PlayerState) => any, options?: { symbol?: string; place?: ButtonPlace | ButtonPlace[]; active?: boolean; badge?: string; hidden?: boolean }): Handle
    /**
     * 画面上的浮层：render(video, state) 返回 Block 数组，直接画在画面上（没有卡片底，适合一两行文字、按钮、进度、html）；返回空数组就不显示。
     * 换视频、暂停、继续时会重画；函数写了 state 参数的，播放中每秒重画一次。其它时候自己调用返回值的 refresh()。
     * mini: true 时，缩成应用内小窗后也显示（地方小，只放一行短文字）；系统画中画里放不了。
     * @example const o = lilite.player.overlay((v, s) => [{ text: `还剩 ${Math.round((s.duration - s.time) / s.rate / 60)} 分钟` }], { place: 'topRight' })
     */
    overlay(render: (video: Video, state: PlayerState) => Block[] | null | Promise<Block[] | null>, options?: { place?: 'topLeft' | 'top' | 'topRight' | 'left' | 'center' | 'right' | 'bottomLeft' | 'bottom' | 'bottomRight'; hidden?: boolean; mini?: boolean }): Handle & { refresh(): void }
    /** 正在播放的状态；没有在播放时是 null。 */
    state(): Promise<PlayerState | null>
    /** 跳到第几秒。 */
    seek(seconds: number): Promise<void>
    /** 设倍速，0.25–4。 */
    setRate(rate: number): Promise<void>
    pause(): Promise<void>
    play(): Promise<void>
    /** 正在播放的画面和声音地址；没有时是 null。 */
    source(): Promise<PlaySource | null>
    /**
     * 任何视频的播放地址，不用打开它。quality 是想要的最高画质（见 PlayerState.quality），mp4: true 要一个画面声音在一起的文件（最高 1080P）。
     * @example const s = await lilite.player.resolve('BV…', { mp4: true }); await lilite.download(s.files[0], { name: '视频.mp4', headers: s.headers, to: 'photos' })
     */
    resolve(video: VideoRef, options?: { quality?: number; page?: number; mp4?: boolean }): Promise<PlaySource>
    /**
     * 改播放器要用的地址（换 CDN、走自己的代理、换成别的源）：直接改 source.video[i].url / source.audio[i].url / source.files[i].url，备用地址在 backup 里。
     * 原来的域名各种各样（*.bilivideo.com、*.bilivideo.cn、*.akamaized.net，有的带端口），换 CDN 时整个换掉，端口也要去掉。
     * @example lilite.player.redirect((video, source) => { for (const t of [...source.video, ...source.audio]) t.url = t.url.replace(/^https?:\/\/[^/]+/, 'https://upos-sz-mirrorali.bilivideo.com') })
     */
    redirect(fn: (video: { bvid: string; aid: number; cid: number; epId: number }, source: { quality: number; video: any[]; audio: any[]; files: any[] }) => any): Handle
    /** 可选的画质 / 音质 / 字幕，current 是正在用的。 */
    qualities(): Promise<{ id: number; name: string; current: boolean }[]>
    setQuality(quality: number): Promise<void>
    audioQualities(): Promise<{ id: number; name: string; current: boolean }[]>
    setAudioQuality(quality: number): Promise<void>
    subtitles(): Promise<{ id: string; name: string; language: string; ai: boolean; current: boolean }[]>
    /** 选字幕（id、语言代码或名字），null 关掉。 */
    setSubtitle(id: string | null): Promise<void>
    /** 给正在播的视频加一条字幕并选中，返回它的 id。cues 或 SRT / VTT / ASS 文字。 @example lilite.player.addSubtitle({ title: '中文', cues: [{ from: 0, to: 2.5, text: '你好' }] }) */
    addSubtitle(subtitle: { title?: string; language?: string; cues?: { from: number; to: number; text: string }[]; text?: string; select?: boolean }): Promise<string>
    setDanmaku(on: boolean): Promise<void>
    /** 0–1。 */
    setVolume(volume: number): Promise<void>
    setMuted(on: boolean): Promise<void>
    /** 左右镜像。 */
    setMirror(on: boolean): Promise<void>
    /** 画面比例。 */
    setFit(fit: 'contain' | 'cover' | '4:3' | '16:9'): Promise<void>
    /** 后台播放。 */
    setBackground(on: boolean): Promise<void>
    /** 播完之后：pause 停下，order 下一个，one 单个循环，cycle 列表循环，related 播推荐。 */
    setRepeat(mode: 'pause' | 'order' | 'one' | 'cycle' | 'related'): Promise<void>
    fullscreen(on?: boolean): Promise<void>
    pip(): Promise<void>
    /** 缩成应用内小窗继续播；false 回到视频页（不在小窗里时得到 false）。小窗里显示弹幕是设置项：lilite.app.settings.set('play.miniBullets', true)。 */
    mini(on?: boolean): Promise<boolean>
    next(): Promise<void>
    previous(): Promise<void>
    /** 重新取地址并接着播。 */
    reload(): Promise<void>
    /** 截下现在的画面。可以直接交给 lilite.photos.save / files.write。 */
    capture(options?: { width?: number; format?: 'jpg' | 'png' }): Promise<ArrayBuffer>
    /** 提前准备好这些视频，点开就能播。 */
    preload(videos: VideoRef | VideoRef[]): Promise<void>
    /** 用 App 的播放器放任何地址：mp4、m3u8、mkv、flv…，或 lilite.files 里的文件。关掉播放页后完成。audio 是另一路声音的地址。 */
    playURL(url: string, options?: { title?: string; headers?: Record<string, string>; audio?: string; start?: number | string; live?: boolean }): Promise<boolean>
  }

  /**
   * 添加一个页面：出现在「设置 › 插件 › 这个插件」里，也可以用 lilite://plugin/<插件 id>/<标题> 打开。
   * render 每次打开、下拉刷新、点了页面里的按钮后都会重新调用（60 秒内要返回），返回 Block 数组。
   * 状态（当前选中的标签、列表、筛选条件）放在 render 外面的变量里，按钮里改变量，页面自动刷新。
   * options.entry（可以写数组）: 'mine' 在「我的」页加一行入口，'settings' 在「设置 › 插件」顶部加入口，'home' 在首页右上角加一个图标按钮，
   * 'tab' 让它能放进底栏（用户在「导航布局」里添加，或 lilite.app.layout.set）；symbol/color 是入口图标。
   * options.search: 页面顶部加搜索框（true 或占位文字），用户打字时 render 收到 { query }。
   * @example lilite.page('今日热门', async () => {
   *   const res = await lilite.bili.get('/x/web-interface/popular', { ps: 20 })
   *   return [{ header: '全站热门' }, { videos: res.data.list }]
   * })
   * @example lilite.page('搜 UP 主', async ({ query }) => query ? [{ users: … }] : [{ empty: '输入名字搜索' }], { search: '名字', entry: 'mine', symbol: 'person.fill' })
   */
  page(title: string, render: (state: { query: string }) => Block[] | Promise<Block[]>,
       options?: { entry?: Entry | Entry[]; symbol?: string; color?: Color; search?: boolean | string }): Handle & { title: string; open(): void; refresh(): void }

  /**
   * 弹出一个面板（从底部升起的半屏卡片，可拖到全屏），内容和页面一样是 Block 数组，里面的按钮执行后面板刷新。
   * 在菜单、播放按钮、页面按钮里用来显示结果、做选择。返回的 Promise 在面板关闭后完成；它的 refresh() 让面板重画（后台加载完数据后）。
   * 可以先弹出面板显示「加载中」，不 await 它，等数据到了改变量再 refresh()。large: true 直接全屏。
   * @example lilite.menu.video('看数据', video => lilite.sheet(video.title, () => [{ stats: [{ title: '播放', value: video.stat.view }] }]))
   */
  sheet(title: string, render: () => Block[] | Promise<Block[]>, options?: { large?: boolean }): Promise<void> & { refresh(): void }

  video: {
    /**
     * 在视频页（简介下面、相关推荐上面）加一个可折叠的区块，每个视频调用一次 render(video)，返回 Block 数组；
     * 返回空数组就不显示。video 一般已经带着 title、owner、stat、duration，直接用；只有 video.stat.view 是 0（从链接打开、还不知道）时，
     * 才用 lilite.bili.get('/x/web-interface/view', { bvid: video.bvid }) 取详情。
     * @example lilite.video.section('数据面板', async video => [{ stats: [{ title: '点赞率', value: (video.stat.like / video.stat.view * 100).toFixed(1) + '%' }] }])
     */
    section(title: string, render: (video: Video) => Block[] | Promise<Block[]>): Handle & { title: string; refresh(): void }
  }

  /**
   * 改 App 自己的页面：把现成的区块隐藏、换掉，或在它前后加内容。name 是位置名（SlotName），render 收到这个页面的对象
   * （视频页是 Video，空间是 User，直播间是 LiveRoom，其它页面是空对象），返回 Block 数组。
   * @example lilite.ui.hide('video.tags', 'search.hot')
   * @example lilite.ui.insert('mine.top', async () => [{ stats: [{ title: '今天看了', value: '12 个' }] }])
   * @example lilite.ui.replace('player.end', video => [{ button: '再看一遍', primary: true, action: () => lilite.player.seek(0) }])
   */
  ui: {
    hide(...names: SlotName[]): Handle
    insert(name: SlotName, render: (context: any) => Block[] | null | Promise<Block[] | null>, options?: { at?: 'before' | 'after' }): Handle & { refresh(): void }
    replace(name: SlotName, render: (context: any) => Block[] | null | Promise<Block[] | null>): Handle & { refresh(): void }
    /**
     * 用自己的页面换掉 App 的整个页面。render 收到页面的对象（有 search 时还有 query），返回 Block 数组；右上角始终有「显示原来的页面」。
     * @example lilite.ui.page('history', async () => [{ videos: (await lilite.bili.get('/x/v2/history')).data }], { title: '历史', search: true })
     */
    page(name: PageName, render: (context: any) => Block[] | Promise<Block[]>, options?: { title?: string; search?: boolean | string; hidden?: boolean }): Handle & { refresh(): void }
    /**
     * 在 App 页面的右上角加按钮，或在视频标题下面点赞投币那一排加按钮（'video.actions'，函数收到 Video）。第一个参数可以是数组。
     * @example lilite.ui.button('history', '导出', async () => { … }, { symbol: 'square.and.arrow.up' })
     * @example lilite.ui.button('video.actions', '下载', video => { … }, { symbol: 'arrow.down.circle' })
     */
    button(places: PageName | 'video.actions' | (PageName | 'video.actions')[], title: string, run: (context: any) => any,
           options?: { symbol?: string; id?: string; active?: boolean; hidden?: boolean; badge?: string }): Handle
    /**
     * 加一个按了就执行函数的入口：place 'mine'（默认）是「我的」页里的一行，'settings' 是「设置 › 插件」顶部的一行，'home' 是首页右上角的图标，可以写数组。
     * 要打开自己的页面用 lilite.page 的 entry。
     * @example lilite.ui.entry('插件', () => lilite.app.open('plugins'), { symbol: 'puzzlepiece.extension', color: 'purple' })
     */
    entry(title: string, run: () => any, options?: { place?: 'mine' | 'settings' | 'home' | ('mine' | 'settings' | 'home')[]; symbol?: string; color?: Color; hidden?: boolean }): Handle
    /**
     * 视频标题下面那一排：hide 去掉哪些，order 排在前面的顺序（可以写自己按钮的 id 或标题），没写到的接在后面。
     * @example lilite.ui.actionBar({ hide: ['dislike'], order: ['favorite', 'like', 'coin'] })
     */
    actionBar(options: { hide?: ('like' | 'dislike' | 'coin' | 'favorite' | 'share')[]; order?: string[] }): Handle
    /** 全部位置。 */
    slots(): Promise<{ id: string; page: string; name: string; context: string }[]>
  }

  /**
   * App 自己的按钮：接管（on）或替用户按下（run）。
   * on 的函数返回 true 表示「我处理了」，App 不再做原来的事；什么都不返回就照常。
   * like/coin/favorite/favoriteHold/triple/dislike/share/later/cache/more 收到 Video；follow 收到 { mid, following }；
   * comment/danmaku/search 收到（文字, 信息），返回新文字就用它发送；open 收到网址。
   * saveImage 在保存原图、保存全部、保存实况、保存封面前触发，收到 { url, name, author, id, index, motion, live, items }（items 是要存的每一张）；
   * 返回 { album, name } 让 App 存进那个相簿、用那个名字（多张时 name 可以是数组），返回 true 表示自己存好了。
   * @example lilite.actions.on('saveImage', () => ({ album: 'B站图片' }))
   * @example lilite.actions.on('saveImage', p => ({ album: p.author || 'B站', name: p.items.map(i => `${i.author} - ${i.id} - ${i.index + 1}`) }))
   * @example lilite.actions.on('favorite', async video => { await lilite.sheet('收藏到', () => [ … ]); return true })
   * doubleTap（双击画面）收到 { x: 0–1, side: 'left' | 'center' | 'right', time, fullscreen }，longPress（长按画面）收到 { time, fullscreen }。
   * @example lilite.actions.on('danmaku', text => text + ' ~')
   * @example lilite.actions.on('doubleTap', p => { if (p.side === 'center') return; lilite.player.seek(p.time + (p.side === 'left' ? -5 : 5)); return true })
   */
  actions: {
    on(name: 'like' | 'coin' | 'favorite' | 'favoriteHold' | 'triple' | 'dislike' | 'share' | 'follow' | 'later' | 'cache' | 'comment' | 'danmaku' | 'search' | 'open' | 'more' | 'saveImage' | 'doubleTap' | 'longPress', fn: (...args: any[]) => any): Handle
    /** 按下当前页面上的按钮；'search' 带关键词、'play' 带 BV 号、'open' 带网址时在哪里都能用。 @example lilite.actions.run('favorite') */
    run(name: 'like' | 'coin' | 'favorite' | 'favoriteHold' | 'triple' | 'dislike' | 'share' | 'follow' | 'later' | 'cache' | 'comment' | 'danmaku' | 'search' | 'open' | 'play' | 'more', ...args: any[]): Promise<boolean>
  }

  /**
   * 用用户在「AI 助手」里填好的模型回答一个问题（花用户自己的额度，第一次会请用户允许）。返回模型的文字。
   * json: true 时要求模型只回 JSON 并解析好返回（解析失败抛错，error.raw 是原文）。没填模型时抛错「先在 AI 助手里填好模型和 API Key」。
   * 一次可能要几秒到几十秒：在按钮里调用，结果存进变量再刷新页面，不要在 render 里每次都问。
   * 多轮对话传 messages（role 是 'user' | 'assistant'）；onText 边生成边收到到目前为止的全文。
   * @example const r = await lilite.ai({ system: '你是视频分析助手', prompt: '把这些评论分成正面和负面：' + texts.join('\n'), json: true })
   */
  ai(prompt: string | { prompt?: string; messages?: { role: string; content: string }[]; system?: string; json?: boolean; onText?: (text: string) => void }, options?: { system?: string; json?: boolean; onText?: (text: string) => void }): Promise<any>

  agent: {
    /** 给 AI 助手加一个工具：用户和助手聊天时，助手会按 description 决定要不要调用。params 是「参数名: 说明」，返回文字或对象。 @example lilite.agent.tool('weather', '查一个城市的天气', { city: '城市名' }, async ({ city }) => (await fetch('https://wttr.in/' + city + '?format=3')).text()) */
    tool(name: string, description: string, params: Record<string, string>, run: (args: Record<string, string>) => any): Handle
    /** 打开 AI 助手并填好一段话；send: true 直接发出去。 */
    ask(text: string, options?: { send?: boolean }): Promise<void>
  }

  api: {
    /**
     * 在 App 发出 B站 请求之前改它。path 是接口路径，可用 * 通配，也可以是正则。
     * 改 req.query（参数都是字符串）或 req.path；App 会重新签名。
     * @example lilite.api.request('/x/player/wbi/playurl', req => { req.query.fnval = '4048' })
     */
    request(path: string | RegExp, fn: (req: { method: string; host: string; path: string; query: Record<string, string>; headers: Record<string, string> }) => any): Handle
    /**
     * 在 App 解析 B站 返回的数据之前改它。fn 收到解析好的 JSON（B站 的 {code, message, data}），
     * 直接改它或者 return 新的对象都行。
     * @example lilite.api.response('/x/web-interface/view', json => { json.data.title = '【已看】' + json.data.title })
     */
    response(path: string | RegExp, fn: (json: any, req: { host: string; path: string; query: Record<string, string> }) => any): Handle
  }

  bili: {
    /**
     * 用当前账号请求 B站 接口（GET），返回完整的 JSON（{code, message, data}）。
     * path 可以是 '/x/…'（api.bilibili.com）或完整的 https 地址。登录态、WBI 签名、Referer 都由 App 处理。
     * code 不为 0 时抛出错误（error.code 是 B站 的错误码）。
     * @example const res = await lilite.bili.get('/x/web-interface/view', { bvid: 'BV1xx411c7mD' }); res.data.title
     */
    get(path: string, params?: Record<string, string | number | boolean>): Promise<any>
    /** 用当前账号 POST（表单）。csrf 会自动加上。第一次使用会请用户确认。 */
    post(path: string, form?: Record<string, string | number | boolean>): Promise<any>
    /** 当前登录的账号，没登录时是 null。 */
    user(): Promise<Account | null>
    /**
     * 当前账号的登录 Cookie：{ SESSDATA, bili_jct, DedeUserID, …, header }，header 是拼好的整行。
     * 高危：头部要声明 // @permission cookie，第一次用还会请用户同意。能用 get / post / request 就不要用它。
     */
    cookie(): Promise<{ header: string; [name: string]: string }>
    /**
     * bilibili.com 的任何地址、任何方法，用当前账号。form 是表单，json 是 JSON 内容，body 可以是字节；sign: 'wbi' | 'app' 指定签名（一般不用写）；
     * as: 'json'（默认）| 'text' | 'bytes' | 'response'。check: false 时 code 不为 0 也不抛错。登录和账号安全的接口不开放。
     */
    request(url: string, options?: { method?: string; params?: Record<string, any>; form?: Record<string, any>; json?: any; body?: string | ArrayBuffer | Blob; headers?: Record<string, string>; sign?: string; as?: 'json' | 'text' | 'bytes' | 'response'; check?: boolean; timeout?: number }): Promise<any>
    /** App 现成的操作（点赞、投币、收藏、关注、发动态、取字幕…），不用自己拼接口。名字和参数用 commands() 查。 @example await lilite.bili.run('like', { bvid: video.bvid }) */
    run(name: string, args?: Record<string, any>): Promise<any>
    commands(): Promise<{ name: string; title: string; params: string; writes: boolean }[]>
  }

  live: {
    /**
     * 直播间事件：'enter' / 'leave' 进出直播间（room）、'message' 弹幕（message, room）、'superchat' 醒目留言（{ text, price, user }, room）、
     * 'title' 标题变了、'online' 人数（数字, room）、'start' / 'end' 开播 / 下播。
     */
    on(event: 'enter' | 'leave' | 'message' | 'superchat' | 'title' | 'online' | 'start' | 'end', fn: (...args: any[]) => any): Handle
    /** 筛选直播弹幕：返回 false 不显示。要快。 @example lilite.live.filter(m => m.text.length < 30) */
    filter(fn: (message: LiveMessage) => boolean | void): Handle
    /** 正在看的直播间，没有时是 null。 */
    state(): Promise<LiveRoom | null>
    /** 发一条直播弹幕（最多 40 字）。 */
    send(text: string): Promise<void>
  }

  /** 听视频：只听声音的播放队列，锁屏和后台也能继续。 */
  listen: {
    /** 'track' 换了一条、'play' / 'pause'、'stop' 听完或关掉（这时 state 是 null）。 */
    on(event: 'track' | 'play' | 'pause' | 'stop', fn: (state: ListenState | null) => any): Handle
    /** 正在听的，没有时是 null。 */
    state(): Promise<ListenState | null>
    queue(): Promise<ListenTrack[]>
    /** 开始听一个视频，或把一组视频（最多 100 个）当播放列表从第 index 个听起。start 是从第几秒开始。 @example lilite.listen.play((await lilite.bili.get('/x/web-interface/popular', { ps: 20 })).data.list) */
    play(videos: VideoRef | VideoRef[], options?: { index?: number; start?: number | string }): Promise<boolean>
    /** 加到播放列表最后。 */
    add(videos: VideoRef | VideoRef[]): Promise<boolean>
    /** 从播放列表移除，写 id 或 BV 号。 */
    remove(id: string): Promise<boolean>
    pause(): Promise<boolean>
    /** 继续；什么都没在听时，接着上次的听。 */
    resume(): Promise<boolean>
    next(): Promise<boolean>
    previous(): Promise<boolean>
    seek(time: number | string): Promise<boolean>
    /** 0.5–2。 */
    setRate(rate: number): Promise<boolean>
    setRepeat(mode: 'pause' | 'list' | 'one' | 'all' | 'shuffle'): Promise<boolean>
    stop(): Promise<boolean>
    /** 打开听视频页面。 */
    open(): Promise<boolean>
  }

  /** 插件自己的文件夹：没有大小限制，比 localStorage 适合放大的数据、图片、下载的文件。路径里可以带子文件夹。 */
  files: {
    /** 读文件；没有这个文件时是 null。as: 'json' 解析好，'bytes' 得到 ArrayBuffer，'blob'。 */
    read(path: string, as?: 'text' | 'json' | 'bytes' | 'blob'): Promise<any>
    write(path: string, data: string | object | ArrayBuffer | Uint8Array | Blob): Promise<FileInfo>
    append(path: string, data: string | ArrayBuffer | Uint8Array | Blob): Promise<FileInfo>
    list(folder?: string): Promise<FileInfo[]>
    info(path: string): Promise<FileInfo | null>
    remove(path: string): Promise<boolean>
    move(from: string, to: string): Promise<FileInfo>
    /** 请用户选文件。types 是扩展名或 MIME，如 ['json', 'image/*']。取消得到空数组。 */
    pick(options?: { types?: string | string[]; multiple?: boolean }): Promise<File[]>
    /** 让用户选个地方存（「文件」App、iCloud）。name 是默认文件名。 */
    export(source: Source, name?: string): Promise<boolean>
    /** 用系统分享面板把文件发出去。 */
    share(source: Source, name?: string): Promise<void>
  }

  photos: {
    /** 把图片或视频存进相册。name 是文件名，album 是相簿名（没有就新建）。 @example await lilite.photos.save(video.cover, { name: video.title, album: 'B站封面' }) */
    save(source: Source, options?: { name?: string; album?: string; video?: boolean } | string): Promise<{ name: string }>
    /**
     * 把图片拷贝到剪贴板，能直接粘贴到微信、备忘录等 App（lilite.copy 只能复制文字）。source 可以是网址、插件文件夹里的路径或 Blob。
     * @example lilite.menu.comment('拷贝图片', async c => { if (!c.pictures.length) return lilite.toast('这条评论没有图片'); await lilite.photos.copy(c.pictures[0]); lilite.toast('已拷贝图片') }, { symbol: 'photo.on.rectangle' })
     */
    copy(source: Source): Promise<void>
    /** 请用户选照片。 */
    pick(options?: { count?: number }): Promise<File[]>
  }

  /**
   * 下载任何网址的文件。to: 'files' 存进插件文件夹（默认，返回 FileInfo）、'photos' 存进相册、'ask' 让用户选位置（取消得到 null）。
   * @example await lilite.download(url, { name: '封面/' + video.bvid + '.jpg', onProgress: p => bar.update({ badge: Math.round(p.progress * 100) + '%' }) })
   */
  download(url: string, options?: { name?: string; to?: 'files' | 'photos' | 'ask'; headers?: Record<string, string>; onProgress?: (p: { received: number; total: number; progress: number }) => void }): Promise<FileInfo | { name: string; size: number; mime: string } | null>

  /** App 的离线缓存。 */
  cache: {
    list(): Promise<Cached[]>
    /** 加进离线缓存。allParts 全部分 P，audioOnly 只要声音，extras 连弹幕字幕一起存（默认是）。 */
    add(video: VideoRef, options?: { quality?: number; page?: number; allParts?: boolean; audioOnly?: boolean; extras?: boolean }): Promise<Cached[]>
    /** 不写 id 就是全部。 */
    pause(id?: string): Promise<boolean>
    resume(id?: string): Promise<boolean>
    /** 删除前会请用户确认。 */
    remove(id: string): Promise<boolean>
    open(): Promise<boolean>
  }

  /**
   * Toy：B 站的网页小游戏和小工具，App 里直接运行。给指定的 toy 加功能、操作它、读它的数值和对象。
   * 参数里的 toy 可以写 slug、链接，或 '*'（全部）。
   */
  toy: {
    /**
     * 给 toy 装一个模块：打开对应的 toy 时自动运行，出现在它的悬浮窗里，用户可以单独关掉。
     * code 是函数（或代码文字），在 toy 的网页里运行，不能用外面的变量和 lilite，只有参数 mod（悬浮窗控件、画面绘制、对象、钩子、数值，写法见下面的 LiLiteMods）。
     * 模块里 mod.send(数据) 会触发 lilite.toy.on('message')；mod.expose('名字', fn) 的函数可以从外面用 handle.call('名字', …) 调用。
     * @example
     * const m = lilite.toy.mod('the-starry-flight', mod => {
     *   mod.slider('速度', { min: 0.5, max: 5, value: 1 }, v => mod.speed(v))
     *   mod.expose('boost', n => { mod.speed(n); return n })
     * }, { title: '加速', note: '调整飞行速度' })
     * lilite.toy.on('ready', async () => { await m.call('boost', 2) })
     */
    mod(toys: string | string[], code: ((mod: any) => any) | string, options?: { title?: string; note?: string; on?: boolean }): Handle & { call(name: string, ...args: any[]): Promise<any> }
    /** 'open' 打开、'ready' 载入完、'close' 离开收到 ToyState；'message' 收到（mod.send 的数据, ToyState）。 */
    on(event: 'open' | 'ready' | 'close' | 'message', fn: (...args: any[]) => any): Handle
    /** 正在运行的 toy，没有是 null。下面的操作都针对它。 */
    state(): Promise<ToyState | null>
    open(toy: string): Promise<ToyState>
    list(kind?: 'recommended' | 'top' | 'weekly' | 'visited' | 'game' | 'play' | 'tool' | 'guide' | 'other', page?: number): Promise<ToyItem[]>
    search(word: string, page?: number): Promise<ToyItem[]>
    /** 在 toy 的网页里运行一段代码，返回结果（要能转成 JSON）。 @example await lilite.toy.run(() => document.title) */
    run(code: string | ((...args: any[]) => any), args?: any[]): Promise<any>
    /** 整个游戏的速度，0 是暂停。 */
    speed(rate: number): Promise<number>
    /** 搜索数值：一个数、[最小, 最大]，或不写（先全部记下，再用 narrow('more' / 'less' / 'changed' / 'same') 筛）。 */
    find(value?: number | [number, number]): Promise<ToyHits>
    narrow(how: 'equal' | 'more' | 'less' | 'changed' | 'same' | 'between', value?: number | [number, number]): Promise<ToyHits>
    /** 改一个搜到的数。lock：true 锁定，'up' 只增不减，'down' 只减不增。 */
    set(id: number, value: number, lock?: boolean | 'up' | 'down'): Promise<true>
    tap(x: number, y: number, ms?: number): Promise<any>
    swipe(x: number, y: number, toX: number, toY: number, ms?: number): Promise<any>
    /** @example await lilite.toy.key('ArrowLeft', 500) */
    key(name: string, ms?: number): Promise<any>
    /** 引擎、相机和画面里的对象（id、类型、名字、屏幕位置）。 */
    scene(options?: { type?: string; name?: string; limit?: number }): Promise<any>
    inspect(target: string, options?: { depth?: number }): Promise<any>
    /** 现在的画面，JPEG。 */
    capture(): Promise<ArrayBuffer | null>
    saves(): Promise<Record<string, string>>
    /** 改一条存档，null 是删掉。 */
    save(key: string, value: any): Promise<true>
    reload(): Promise<ToyState>
  }

  /** 通知。马上弹出，或定时（at 时间、after 秒后、daily '08:30' 每天）；App 没开也会到。点了打开 url，没有 url 时触发 app.on('notification')。 */
  notify: {
    show(title: string, options?: { id?: string; body?: string; at?: Date | number; after?: number; daily?: string; url?: string; sound?: boolean }): Promise<string>
    cancel(id?: string): Promise<void>
    list(): Promise<{ id: string; title: string; body: string }[]>
  }

  device: {
    /** 震一下。 */
    haptic(kind?: 'light' | 'medium' | 'heavy' | 'soft' | 'rigid' | 'success' | 'warning' | 'error' | 'selection'): void
    /** 朗读，读完后完成。 */
    speak(text: string, options?: { language?: string; rate?: number; pitch?: number; volume?: number; interrupt?: boolean }): Promise<boolean>
    stopSpeaking(): void
    /** 读剪贴板。 */
    paste(): Promise<string | null>
    /** 不熄屏。 */
    keepAwake(on?: boolean): void
    /** 屏幕亮度 0–1；带参数就是设置。 */
    brightness(value?: number): Promise<number>
    volume(): Promise<number>
    /** 打开相机扫码，返回内容；取消是 null。 */
    scan(): Promise<string | null>
  }

  /** 加密。data / key / iv 可以是文字或字节。as: 'hex'（默认）| 'base64' | 'bytes'。标准的 crypto.subtle 也能用（digest、HMAC、AES）。 */
  crypto: {
    hash(algorithm: 'md5' | 'sha1' | 'sha256' | 'sha384' | 'sha512', data: string | ArrayBuffer | Uint8Array, as?: 'hex' | 'base64' | 'bytes'): Promise<any>
    hmac(algorithm: 'md5' | 'sha1' | 'sha256' | 'sha384' | 'sha512', key: string | ArrayBuffer | Uint8Array, data: string | ArrayBuffer | Uint8Array, as?: 'hex' | 'base64' | 'bytes'): Promise<any>
    encrypt(options: { mode?: 'cbc' | 'ecb' | 'gcm' | 'ctr'; key: any; iv?: any; data: any; padding?: boolean; as?: 'bytes' | 'base64' }): Promise<any>
    decrypt(options: { mode?: 'cbc' | 'ecb' | 'gcm' | 'ctr'; key: any; iv?: any; data: any; padding?: boolean; as?: 'bytes' | 'base64' | 'text' }): Promise<any>
  }

  /** 插件之间：公开自己的函数，调用别的插件公开的函数，请用户安装另一个插件。 */
  plugins: {
    list(): Promise<{ id: string; name: string; version: string; author: string; description: string; enabled: boolean; exposes: string[] }[]>
    expose(name: string, fn: (...args: any[]) => any): Handle
    call(plugin: string, name: string, ...args: any[]): Promise<any>
    /** source 是代码或网址；安装前总会请用户确认，没同意是 null。 */
    install(source: string): Promise<{ id: string; name: string; version: string } | null>
    /** 打开一个插件的页面，不写就是自己的。 */
    open(plugin?: string): void
  }

  /** 屏幕下方的小提示，自动消失。 */
  toast(text: string): void
  /** 弹窗提示，用户点「好」后继续。 */
  alert(text: string, title?: string): Promise<void>
  /** 确认框，点「确定」返回 true。 */
  confirm(text: string, title?: string): Promise<boolean>
  /** 输入框，返回输入的文字；取消返回 null。 */
  prompt(text: string, value?: string): Promise<string | null>
  /** 把文字复制到剪贴板。拷贝图片用 lilite.photos.copy。 */
  copy(text: string): void
  /** 在 App 里打开：BV 号、av 号、B站 链接、lilite:// 或 bilibili:// 链接、其它网址（App 内浏览器）。 */
  open(url: string): void
  /** 弹出系统分享。 */
  share(text: string): void
}

// 网页标准里能用的（行为与浏览器一致）：
// fetch(url, { method, headers, body, signal, timeout, onChunk }) → { ok, status, url, headers, text(), json(), arrayBuffer(), blob() }。
//   任何网站都行，Cookie、Referer、User-Agent 可以自己写；不带 B站 登录态。body 可以是文字、字节、FormData、URLSearchParams。
//   onChunk(文字) 边下边收（流式接口）。timeout 是毫秒。AbortController 可以取消。
// WebSocket(url, protocols, { headers })。
// localStorage.getItem / setItem / removeItem / clear（每个插件独立，最多 10 MB，只存字符串；更大的用 lilite.files）。
// setTimeout / setInterval（最短 100 毫秒）/ clearTimeout / clearInterval。
// console.log / info / warn / error —— 输出到插件日志。
// URL、URLSearchParams、Headers、Blob、File、FormData、AbortController、TextEncoder、TextDecoder、crypto（randomUUID、getRandomValues、subtle）、structuredClone、atob、btoa。
//
// 改 App 内网页（油猴脚本）：头部写 @match，按油猴的写法即可，支持 GM_addStyle、GM_getValue、GM_setValue、
// GM_deleteValue、GM_listValues、GM_xmlhttpRequest、GM_setClipboard、GM_openInTab、GM_notification、
// GM_registerMenuCommand、GM_info、unsafeWindow 和 GM.* 的 Promise 写法。这种脚本里没有 lilite 对象。

// lilite.toy.mod 的 mod
/** 模块是页面上下文里的 JS 函数体，可直接使用 mod。时间单位为毫秒，坐标为视口 CSS 像素。
 * 注册函数通常返回取消函数。只自动清理通过 mod 登记的资源，额外副作用请用 onUnload 撤销。
 * 回调连续失败 20 次会单独停用。请只运行可信代码。
 */
declare const mod: LiLiteMods.Mod;
declare namespace LiLiteMods {
  type Off = () => void;
  type Value = string | number | boolean;
  type Kind = 'toggle'|'slider'|'number'|'text'|'select'|'button'|'label'|'section'|'group'|'color'|'progress'|'image'|'table';
  type Lock = boolean|'up'|'down';
  type Target = object | string;
  type Change<T> = (value: T) => void;
  interface Options<T> {
    /** 默认用标题，重名追加 #2、#3。例 {key:'hp'} */
    key?: string;
    note?: string;
    /** 原生面板分组标题。例 {group:'显示'} */
    group?: string;
    disabled?: boolean;
    value?: T;
    default?: T;
  }
  interface Range extends Options<number> { min?: number; max?: number; step?: number }
  interface Handle<T> {
    /** 当前值，例如 hp.value。写入等同 set。 */
    value: T;
    /** 例 hp.disabled = true */
    disabled: boolean;
    /** 值改变时通知。例 hp.set(80) */
    set(value: T): void;
    /** 追加监听。例 hp.onChange(mod.log) */
    onChange(fn: Change<T>): this;
  }
  interface Input<T, O = Options<T>> {
    (title: string, fn?: Change<T>): Handle<T>;
    (title: string, opts: O, fn?: Change<T>): Handle<T>;
  }
  interface Hits {
    total: number;
    items: {id: number; name: string; value: number; locked: boolean; rule?: 'hold'|'up'|'down'}[];
  }
  interface Search {
    /** 从 window 或指定对象出发，跳过 DOM、访问器及已访问对象。 */
    roots?: Target[];
    limit?: number;
    depth?: number;
  }
  interface Engine {
    name: string;
    version: string;
    /** 优先为场景或游戏实例，找不到时为引擎入口。 */
    main?: any;
    roots: object[];
  }
  type Hook = (original: (...args: any[]) => any, args: any[], self: any) => any;
  interface Recording {
    readonly recording: boolean;
    readonly playing: boolean;
    /** 事件数。例 mod.log(rec.length) */
    readonly length: number;
    /** 从头回放。例 rec.play({loop:true,speed:2}) */
    play(options?: {loop?: boolean; speed?: number}): this;
    /** 停录或停播，保留本次记录。例 rec.stop() */
    stop(): void;
  }
  interface Controls {
    /** 默认值不触发，恢复已保存值会触发。例 mod.toggle('开启', mod.log) */
    toggle: Input<boolean>;
    /** 例 mod.slider('音量',{min:0,max:1,step:0.1,value:0.5}, mod.log) */
    slider: Input<number,Range>;
    /** 例 const hp=mod.number('血量',{min:0}) */
    number: Input<number,Range>;
    /** 例 mod.text('名字',{value:'星星'}, mod.log) */
    text: Input<string>;
    /** 例 mod.select('颜色',['红','蓝'], mod.log) */
    select(title: string, opts: string[] | (Options<string> & {options: string[]; dynamic?: boolean}),
      fn?: Change<string>): Handle<string> & {setOptions(options: string[]): void};
    /** 按下时传 true，不恢复。例 mod.button('重置',()=>hp.set(100)) */
    button: Input<true | undefined>;
    /** 随原生轮询刷新。例 mod.label('得分',()=>mod.get('game.score')) */
    label(title: string, read: () => unknown): Handle<string>;
    /** 例 mod.section('玩家') */
    section(title: string): Handle<undefined>;
    /** 六位十六进制。例 mod.color('框色','#42E8AD') */
    color: Input<string,Options<string>|string>;
  }

  type Vec = [number,number] | {x:number; y:number};
  type Rect = [number,number,number,number] | {x:number;y:number;w:number;h:number} | DOMRect;
  interface Item<T=any> {
    /** 用 id 做轨迹和 inspect，用 ref 读游戏原对象。Canvas 的 ref 是合成记录。 */
    id: number;
    ref: T;
    type: string;
    name: string;
    x: number; y: number; w: number; h: number;
    /** 3D 为归一化深度，2D 为层级。visible 按屏幕相交判断，不做遮挡检测。 */
    depth: number;
    visible: boolean;
    /** 屏外目标相对可见区域中心的单位方向。 */
    direction?: {x:number;y:number};
    /** 普通对象取短属性。Canvas 含 source、sourceRect、matrix、box、text、color 和 CSS px/s 的 vx、vy。 */
    props: Record<string,any>;
  }
  interface Filter<T=any> {
    /** type 字符串精确匹配，name 字符串为包含。 */
    type?: string|RegExp;
    name?: string|RegExp;
    where?: (obj: Item<T>)=>boolean;
    visible?: boolean;
    limit?: number;
    /** 自定义来源。例 {from:()=>enemies,box:e=>[e.left,e.top,32,32]} */
    from?: ()=>T[];
    box?: (obj:T)=>Rect;
    /** 将包围框两个对角点换算成视口 CSS 像素。例 (x,y)=>[x-scrollX,y-scrollY] */
    worldToScreen?: (x:number,y:number,obj:T)=>Vec;
    /** 省略转换函数时用游戏画布最近的 2D 变换，可指定 canvas。默认 box 已经是 CSS 像素。 */
    auto?: boolean;
    canvas?: HTMLCanvasElement;
  }
  interface Camera {
    engine:string;
    /** 实际相机或 2D 舞台。例 mod.camera().ref?.zoom */
    ref?:any;
    scene?:any;
    renderer?:any;
    canvas?:HTMLCanvasElement;
    viewport:{x:number;y:number;w:number;h:number;width:number;height:number;sx:number;sy:number;
      left:number;right:number;top:number;bottom:number};
    zoom?:number;
    position?:any;
  }
  interface Style {
    color?:string; width?:number; lineWidth?:number; dash?:number[]; opacity?:number; alpha?:number;
    radius?:number; fontSize?:number; shadow?:string|number; size?:number; background?:string;
    outline?:string; fill?:string; margin?:number; length?:number; closed?:boolean; min?:number; max?:number;
  }
  type Paint = Style|string;
  interface Graphics extends CanvasRenderingContext2D {
    /** g.box(o,{color:'cyan',radius:4}) */
    box(rect:Rect,style?:Paint):void;
    /** g.corners(o,{size:8}) */
    corners(rect:Rect,style?:Paint):void;
    /** g.label(o.name,o.x,o.y-10,{background:'#111a'}) */
    label(text:string,x:number,y:number,style?:Paint):void;
    /** g.bar([o.x,o.y-5,o.w,3],hp/maxHp,'lime') */
    bar(rect:Rect,fraction:number,style?:Paint):void;
    /** g.link([w/2,h],o,{dash:[4,3]})，传 Item 取中心。 */
    link(a:Vec,b:Vec,style?:Paint):void;
    /** g.ring(40,30,10,'gold') */
    ring(x:number,y:number,radius:number,style?:Paint):void;
    ring(center:Vec,radius:number,style?:Paint):void;
    /** g.arrow(o.direction)，数字为弧度，0 指向右边。 */
    arrow(direction:Vec|number,style?:Paint):void;
    /** g.trail(o.id,o.x,o.y,{length:25}) */
    trail(id:number|string,x:number,y:number,style?:Paint):void;
    /** g.path([[1,1],[22,50],[55,2]],{closed:true}) */
    path(points:Vec[],style?:Paint):void;
    /** g.image(canvas,[4,4,32,32])，URL 首次异步加载。 */
    image(source:string|CanvasImageSource,rect:Rect):void;
    /** g.graph(fps,[0,0,w,h],{min:0,max:120}) */
    graph(values:number[],rect:Rect,style?:Paint):void;
  }
  type Draw = (g:Graphics,w:number,h:number)=>void;
  /** height 不写就跟着内容走，写了是最小高度；用户拉过右下角之后按用户的。 */
  interface PanelOptions {
    title?:string; x?:number; y?:number; width?:number; height?:number; resizable?:boolean;
    draggable?:boolean; style?:'glass'|'dark'|'light'|'clear'; opacity?:number; radius?:number;
    header?:boolean; collapsible?:boolean; closable?:boolean; snap?:boolean|number;
  }
  /** 控件按 key 与 mod 共用，省略 key 时按标题。位置、尺寸和收起状态保存在模块 store。 */
  interface Panel extends Controls {
    element:HTMLDivElement;
    body:HTMLElement;
    /** 替换正文。例 win.html('<button>清空</button>') */
    html(text:string):void;
    /** 只作用于此窗口。例 win.css('button{color:orange}') */
    css(text:string):HTMLStyleElement;
    /** 返回画布，默认占满窗口里剩下的高度，也可用 CSS 指定高度。例 win.canvas((g,w,h)=>g.graph(data,[0,0,w,h]),{fps:20}) */
    canvas(draw:Draw,opts?:{fps?:number}):HTMLCanvasElement;
    /** 正文内委托。例 win.on('click','button',()=>data.length=0) */
    on(type:string,selector:string,fn:(this:Element,e:Event,hit:Element)=>void):Off;
    /** win.move(20,40) */
    move(x:number,y:number):void;
    /** win.resize(240,160) */
    resize(w:number,h:number):void;
    /** win.show() */
    show():void;
    /** win.hide() */
    hide():void;
    /** win.close() 会移除窗口和窗口画布回调。 */
    close():void;
    /** win.collapsed=true */
    collapsed:boolean;
    /** win.onResize((w,h)=>mod.log(w,h)) */
    onResize(fn:(w:number,h:number)=>void):Off;
    /** win.onClose(stop) */
    onClose(fn:Off):Off;
  }

  interface Mod extends Controls {
    /** mod.group('显示')，也可以在各控件传 group。 */
    group(title:string):Handle<undefined>;
    /** 只读，可传初值或轮询函数。例 mod.progress('生命',()=>player.hp/100) */
    progress(title:string,source:number|Options<number>|(()=>number)):Handle<number>;
    /** data:image 或 https 地址，描述值最多 200 KB。例 mod.image('头像',canvas.toDataURL()) */
    image(title:string,source:string|Options<string>|(()=>string)):Handle<string>;
    /** 例 mod.table('敌人',{columns:['名称'],rows:[['狼']]},i=>mod.log(i))，行号从 0 开始。 */
    table(title:string,opts:Options<number>&{columns:string[];rows:Value[][]},fn?:Change<number>):Handle<number|undefined>;
    table(title:string,columns:string[],rows:Value[][],fn?:Change<number>):Handle<number|undefined>;
    /** mod.layout({native:false}) 给所有控件加 hidden，仍会同步值。 */
    layout(opts:{native:boolean}):void;
    /** const win=mod.window({title:'侦察',snap:true}); win.toggle('显示') */
    window(opts?:PanelOptions):Panel;

    /** DOM 就绪后执行一次。例 mod.ready(()=>mod.log('就绪')) */
    ready(fn: () => void): Off;
    /** 立即尝试，再每 50ms 检查，超时停止。例 mod.waitFor(()=>mod.get('game'),mod.log,{timeout:5000}) */
    waitFor<T>(test: () => T, fn: (value: NonNullable<T>) => void, opts?: {timeout?: number}): Off;
    /** 每帧一次；dt 是上一帧到现在的毫秒数（首帧为 0），帧率是 1000/dt，跟随游戏时钟。例 mod.frame((dt,now)=>{elapsed+=dt}) */
    frame(fn: (dt: number, now: number) => void): Off;
    /** 例 const stop=mod.every(200,()=>mod.tap(20,30)) */
    every(ms: number, fn: () => void): Off;
    /** 例 mod.after(2000,stop) */
    after(ms: number, fn: () => void): Off;

    /** original 已绑定 this。例 mod.hook('Hero.prototype','jump',(orig,args)=>orig(...args)*2)
     * 访问器可分开处理，例如 mod.hook(hero,'hp',{get:orig=>orig()+1}) */
    hook(target: Target, key: PropertyKey, fn: Hook | {get?: Hook; set?: Hook}, side?: 'get'|'set'): Off;
    /** 返回要写入的值。例 mod.watch(hero,'hp',(v,old)=>Math.max(v,old)) */
    watch(target: Target, key: PropertyKey, fn: (value: any, old: any) => any): Off;
    /** 阻止写入，每次读取可重算。例 mod.freeze(hero,'hp',()=>hp.value) */
    freeze(target: Target, key: PropertyKey, value: any): Off;
    /** 搜索结果写入，可锁定。例 mod.set(3,99,true) */
    set(id: number, value: number, lock?: Lock): boolean;
    /** mod.setAll(100,'up') 只升，'down' 只降。只对能从 list 读回全部原值的结果批量写入。 */
    setAll(value:number,lock?:Lock):number;
    /** 按对象写入。例 mod.set(hero,'hp',99) */
    set(target: Target, key: PropertyKey, value: any): boolean;
    /** 按路径写入。例 mod.set('game.hp',99) */
    set(path: string, value: any): boolean;
    /** 启动时同步声明，后加需重载，已执行的脚本需重载才能还原。例 mod.patch('jump=2','jump=3') */
    patch(find: string, replace: string): Off;
    /** 0 暂停，否则为 0.25 至 10 倍。例 mod.speed(1.5) */
    speed(rate: number): number;
    /** 搜索结果由所有模块和原生共享。例 mod.find(100)、mod.find(null) 未知值、mod.find([10,20]) 范围 */
    find(value: number|null|[number,number]): Hits;
    /** 例 mod.narrow('equal',80) */
    narrow(how: 'equal'|'same'|'more'|'less'|'changed', value?: number): Hits;
    /** 例 mod.narrow('between',[20,30]) */
    narrow(how:'between',value:[number,number]):Hits;
    /** 读当前列表。例 mod.values().items */
    values(): Hits;

    /** 取不到返回 undefined。例 mod.get('game.players[0].hp') */
    get(path: string): any;
    /** 有界遍历。例 mod.search(o=>o.hp===80,{roots:['game'],limit:5,depth:4}) */
    search(fn: (o: any) => boolean, opts?: Search): any[];
    /** 例 mod.instances('Player') 或 mod.instances(Player) */
    instances(cls: Function | string, opts?: Search): any[];
    /** 例 mod.engine()?.main */
    engine(): Engine | null;

    /** 自动清屏及缩放。例 mod.draw((c,w,h)=>c.fillRect(w/2,h/2,4,4)) */
    draw(fn:Draw):Off;
    /** 帧内共享只读结果。例 mod.objects({type:'Mesh',visible:true,limit:5}) */
    objects<T=any>(filter?:Filter<T>|((o:Item<T>)=>boolean)):Item<T>[];
    /** 例 mod.screen(enemy)?.direction */
    screen<T=any>(ref:T|Item<T>):Item<T>|undefined|null;
    /** 把游戏自己的坐标换成屏幕坐标，返回 [x,y,w,h]。size 是游戏用的画面大小，省略时用画布像素。
     * 竖屏时游戏常把整个画面转 90 度，自己乘比例会偏。例 g.box(mod.place('#game canvas',[hero.x,hero.y,32,40],[800,450])) */
    place(canvas:Element|string,box:[x:number,y:number,w?:number,h?:number],size?:[w:number,h:number]):[number,number,number,number]|undefined;
    /** 例 mod.camera().viewport */
    camera():Camera;
    /** 例 mod.kinds().map(k=>[k.source||k.type,k.count]) */
    kinds(filter?:Filter):{type:string;source?:string;count:number;sample:Item}[];
    /** 例 mod.mark({name:/enemy/i},(g,o)=>g.box(o)) */
    mark<T=any>(filter:Filter<T>|((o:Item<T>)=>boolean),draw:(g:Graphics,o:Item<T>)=>void):Off;
    /** 挂载新元素。例 const el=mod.dom(document.createElement('div')) */
    dom<T extends Element>(element: T): T;
    /** 例 mod.css('.my-pad{opacity:.7}') */
    css(text: string): HTMLStyleElement;
    /** 自动移除事件监听。例 mod.on(window,'resize',()=>mod.log(innerWidth)) */
    on(target: EventTarget, type: string, fn: (e: any) => void, opts?: boolean | AddEventListenerOptions): Off;
    /** 例 mod.tap(10,20) */
    tap(x: number, y: number): Promise<string | undefined>;
    /** 例 mod.swipe(10,20,100,200,300) */
    swipe(x: number, y: number, x2: number, y2: number, ms?: number): Promise<string | undefined>;
    /** 按键后自动松开。例 mod.press('Space',80) */
    press(key: string, ms?: number): Promise<boolean | undefined>;
    /** 定时长按。例 mod.press(20,30,500) */
    press(x: number, y: number, ms?: number): Promise<string | undefined>;
    /** 例 mod.hold(20,30) */
    hold(x: number, y: number, pointerId?: number): void;
    /** 例 mod.hold('a') */
    hold(key: string): void;
    /** 默认在原处松开。例 mod.release() */
    release(x?: number, y?: number, pointerId?: number): void;
    /** 例 mod.release('a') */
    release(key: string): void;
    /** 例 mod.keyDown('ArrowLeft') */
    keyDown(key: string): void;
    /** 例 mod.keyUp('ArrowLeft') */
    keyUp(key: string): void;
    /** 立即录制真实输入，最多 30000 个事件。例 const rec=mod.record() */
    record(): Recording;
    /** 按物理键码触发，忽略重复和合成事件。例 mod.bind('KeyF',()=>mod.toast('F')) */
    bind(code: string, fn: (event: KeyboardEvent) => void): Off;
    store: {
      /** 例 mod.store.get('配置',{}) */
      get<T=any>(key: string, fallback?: T): T;
      /** 按模块 id 隔离，保存 JSON。例 mod.store.set('配置',{x:5}) */
      set(key: string, value: unknown): void;
    };
    /** 例 mod.log('分数',42) */
    log(...args: unknown[]): void;
    /** 例 mod.toast('已开启') */
    toast(text: string): void;
    /** 例 mod.onUnload(()=>observer.disconnect()) */
    onUnload(fn: () => void): Off;
  }

  interface Control extends Options<Value> {
    key: string;
    kind: Kind;
    title: string;
    min?: number;
    max?: number;
    step?: number;
    options?: string[];
    hidden?: boolean;
    columns?: string[];
    rows?: Value[][];
  }
  interface State {
    id: string;
    controls: Control[];
    error?: string;
    logs: string[];
    needsReload: boolean;
    /** 本模块所有 frame、draw 和窗口绘制回调的平均毫秒/帧。 */
    fps: number;
  }
  interface SceneQuery {
    type?:string; name?:string; limit?:number; props?:boolean|string[];
  }
  interface Snapshot {
    engine:string;
    camera:{type?:string;position?:number[];zoom?:number;fov?:number;viewport:number[]};
    canvas:[number,number];
    kinds:{type:string;source?:string;sample:number;count:number}[];
    objects:{id:number;type:string;name:string;box:number[];visible:boolean;props?:Record<string,unknown>}[];
    /** 未列出的对象数和分组数。首次 Canvas 查询 capturing 表示还在采集。 */
    more:number; moreKinds?:number; capturing?:boolean;
  }
  interface Native {
    /** 例 api.scene({limit:30,props:['hp','maxHp']})，结果可直接 JSON.stringify，最多 12000 字。 */
    scene(opts?:SceneQuery & {wait?:false}):Snapshot;
    /** 纯 Canvas 第一次读用 await api.scene({wait:true})，等游戏绘制后自动撤钩。 */
    scene(opts:SceneQuery & {wait:true}):Promise<Snapshot>;
    /** 例 api.inspect(17,{depth:2})，只读取数据描述符。 */
    inspect(idOrPath:string|number,opts?:{depth?:number}):null|{
      props:Record<string,unknown>;methods:Record<string,{params:string[];source:string}>;prototype:string[]
    };
    /** 例 await api.watch(17,['userData.hp','position.x'],600) */
    watch(idOrPath:string|number,keys:string[],ms?:number):Promise<{ms:number;values:Record<string,unknown>}[]>;
    /** 例 await api.trace('Enemy','hit',800) */
    trace(pathOrClass:string,key:string,ms?:number):Promise<{
      count:number; samples:{args:unknown[];result?:unknown;error?:string}[];error?:string
    }>;
    /** 例 await api.probe("mod.log('观察'); return mod.objects().length",250)，默认 200ms，自动卸载。 */
    probe(code:string,ms?:number):Promise<{value:unknown;logs:string[];error?:string}>;
    /** 例 window.__liliteMods.load('a',"mod.toggle('开关')",{'开关':true}) */
    load(id: string, code: string, values?: Record<string,Value>): {ok: boolean; error?: string; line?: number; controls: Control[]};
    /** 例 window.__liliteMods.unload('a') */
    unload(id: string): void;
    /** 例 window.__liliteMods.change('a','开关',false) */
    change(id: string, key: string, value: Value): {ok: boolean; error?: string};
    /** 例 window.__liliteMods.state()[0]?.controls */
    state(): State[];
  }
}
interface Window {
  __liliteMods: LiLiteMods.Native;
  __liliteModsSaved?: {id: string; code: string; values?: Record<string,LiLiteMods.Value>}[];
}

/**
 * 怎么做一个标注类模块
 *
 * 在 Agent 里先观察类型、名字和属性。以下示例假设 Mesh 的 userData 里有 hp 和 maxHp。
 * const api = window.__liliteMods;
 * const scene = await api.scene({wait:true,limit:40});
 * const enemy = scene.objects.find(o=>o.type==='Mesh' && /enemy/i.test(o.name));
 * if (enemy) {
 *   console.log(api.inspect(enemy.id,{depth:2}));
 *   console.log(await api.watch(enemy.id,['userData.hp','userData.maxHp'],500));
 * }
 *
 * 把下面的函数体用作模块。连线起点是自己，没找到自己时退回屏幕中心。距离取屏幕像素。
 * const code = `
 * const color=mod.color('框色','#50E3B4');
 * let origin;
 * mod.frame(()=>{
 *   const p=mod.objects({name:'Player',visible:true,limit:1})[0];
 *   origin=p?[p.x+p.w/2,p.y+p.h/2]:[innerWidth/2,innerHeight/2];
 * });
 * mod.mark({type:'Mesh',name:/enemy/i},(g,o)=>{
 *   const style={color:color.value,width:2};
 *   if (!o.visible) return g.arrow(o.direction,style);
 *   const x=o.x+o.w/2,y=o.y+o.h/2;
 *   const d=Math.round(Math.hypot(x-origin[0],y-origin[1]));
 *   const {hp,maxHp}=o.props;
 *   g.corners(o,style);
 *   g.link(origin,[x,y],style);
 *   if (maxHp>0) g.bar([o.x,o.y-6,o.w,4],hp/maxHp,style);
 *   g.label(o.name+'  HP '+(hp??'?')+'  '+d+'px',o.x,o.y-18,{background:'#101622d9'});
 * });
 * return mod.objects({type:'Mesh',name:/enemy/i}).length;
 * `;
 * const trial=await api.probe(code,500);
 * if (!trial.error && trial.value) api.load('enemy-labels',code);
 * // 看场景结果后可改筛选条件，重复 load 同一 id。移除用 api.unload('enemy-labels')。
 * // Canvas 只能看到绘制记录，例如按 o.props.source 筛图片，真实血量需另找可达的游戏对象。
 */

```
