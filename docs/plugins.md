<!-- 由轻哩仓库的 Tools/PluginKit/publish_docs.sh 生成，内容和 App 里「复制给 AI 的说明」相同。 -->

# 轻哩插件编写说明

轻哩（iOS 上的第三方 B站 客户端）支持用 JavaScript 写插件。你要根据用户的需求写一个插件。

## 交付格式

只交一个完整的 `.js` 代码块，开头是这样的头部（只有 @name 必填）：

```js
// ==LiLite==
// @name        插件名（短，中文）
// @version     1.0
// @description 一句话说明它做什么
// @author      作者
// ==/LiLite==
```

用户把代码复制到「设置 › 插件 › 从剪贴板安装」就能用。改了代码再装一次，同名插件会被替换，设置保留。

## 必须遵守

1. 只能用下面「API」里的 `lilite.*` 和网页标准里的 `fetch`、`localStorage`、`setTimeout`、`console`、`URL`。没有 `document`、`window`、`require`、`import`、`process`。
2. 过滤函数返回 `false` 才会隐藏，返回 `true` 或什么都不返回都保留。用块状箭头函数时别忘了 `return`。
3. `lilite.bili.get` 返回 B站 接口的完整 JSON：数据在 `res.data` 里（番剧接口在 `res.result` 里）。出错时会抛异常，不用自己检查 `code`。
4. 视频、评论、动态对象的字段都已经填好（没有值时是 0 或 ''），可以直接用 `video.owner.name`、`video.stat.view`。时长和时间都是**秒**。
5. 用户可能想调的数值（关键词、阈值、开关）写成 `lilite.settings`，不要写死在代码里。
6. 给用户看的文字用中文，简短。
7. 能用高层 API 就别用 `lilite.api.*` 改原始数据：筛选用 `filter`，改卡片用 `feed.map`，加功能用 `menu`、`player.button`、`page`、`sheet`、`video.section`、`feed.tab`。
8. 所有回调都可以是 `async`；顶层也可以直接 `await`。
9. 不要读取或要求用户提供 Cookie、密码、API Key；`lilite.bili.get/post` 自动带登录态，`lilite.ai` 自动用用户填好的模型。
10. 弹幕的 `filter` / `map` 和 `feed.map` 会对每一项调用，要快，不要在里面 `await`。要查接口的（成分、粉丝数）用 `comments.badge`，它在后台慢慢算。
11. 页面函数（render）每次打开、刷新都会调用。打开就该看到的内容（排行、列表、详情）直接在 render 里 `await` 取，用户一打开就有；只有很慢的事（问 AI、几十次请求）才放进按钮或后台，结果存进 render 外面的变量，再 `refresh()`，不要在 render 里每次都做。
12. 同一个用户、视频会反复出现：查接口的结果用 `Map` 缓存，必要时存进 `localStorage`（存对象用 `JSON.stringify`）。

## 需求 → 用哪个 API

| 用户想要 | 用 |
|---|---|
| 首页/搜索/相关推荐里不显示某些视频 | `lilite.feed.filter(video => …)` |
| 隐藏某些评论 / 动态 / 弹幕 | `lilite.comments.filter`、`lilite.dynamics.filter`、`lilite.danmaku.filter` |
| 长按视频多一个选项 | `lilite.menu.video(标题, video => …)` |
| 播放页多一个按钮 | `lilite.player.button(标题, (video, state) => …)` |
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
| 调 B站 接口 | `lilite.bili.get(path, params)`、`lilite.bili.post(path, form)` |
| 访问别的网站 | `fetch(url)` |
| 记住数据 | `localStorage` |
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
// @name        标题党屏蔽
// @version     1.0
// @description 不显示太短的视频和标题里带屏蔽词的视频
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
// @name 视频小工具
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
// @name 跳过片头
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
// @name 每周必看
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
// @name 关键词记录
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
// @name 看过标记与成分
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
// @name 片头片尾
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
// @name 评论 AI 分析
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
// @name 视频数据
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
// @name 追更助手
// @description 关注 UP 主更新统计、卡片标记、看过记录、我的页入口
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

### 改接口数据

```js
// ==LiLite==
// @name 显示真实播放量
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

插件出错时，「设置 › 插件 › 这个插件 › 日志」会显示错误和行号，用户可以点「复制给 AI」把错误、代码和当时的数据发给你。看到 `lilite.xxx 下没有 yyy` 这样的错误，按提示里给的名字改。

## API（lilite.d.ts）

```ts
// 轻哩插件 API（apiVersion 1）。插件是一个 .js 文件，运行在 App 内的沙盒里（QuickJS，ES2023）。
// 没有 DOM、没有 Node、不能 import；可以直接用 fetch、localStorage、setTimeout、console、URL。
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
  user: { mid: number; name: string; face: string; level: number; vip: boolean }  // level：账号等级 0–6，总有值；0 就是 0 级新号，不表示「不知道」
}

/** 动态。 */
interface Dynamic {
  id: string
  type: string          // 'video' | 'image' | 'text' | 'forward' | 'article' | 'live' | 'other'
  text: string          // 正文（转发时是转发语）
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
  cid: number
}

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
      menu?: { title: string; action: () => any; symbol?: string; destructive?: boolean }[] }  // 一行。image 方形缩略图，avatar 圆头像；badge 右侧红色小胶囊；有 url/action 可点；menu 是长按菜单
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
  /** App 的版本。 */
  app: { version: string; build: string; platform: string }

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
    filter(fn: (video: Video, place: FeedPlace) => boolean | void | Promise<boolean | void>, places?: FeedPlace | FeedPlace[]): void
    /**
     * 在首页加一个频道（顶部标签）。load(page) 返回这一页的视频数组，page 从 1 开始；返回空数组表示到底了。
     * 数组里可以直接放 B站 接口返回的视频对象，App 会自己认 bvid/title/pic/owner/stat/duration。
     * @example lilite.feed.tab('全站热门', async page => (await lilite.bili.get('/x/web-interface/popular', { pn: page, ps: 20 })).data.list)
     */
    tab(title: string, load: (page: number) => any[] | Promise<any[]>): void
    /**
     * 改视频卡片：对首页、搜索等列表里的每个视频调用 fn。直接改 video.title / video.cover / video.badge，
     * 或 return { title, cover, badge }；return false 不显示这个视频；什么都不返回就不改。places 同 filter。
     * 卡片很多，fn 要快；可以是 async，但整批 4 秒内要完成，否则这一批不改。
     * 收到的 video 是副本，改了 video.title 之后再读就是新标题：要用原标题的（比如取【】里的字），先存到变量里再改。
     * @example lilite.feed.map(video => { video.title = video.title.replace(/【.*?】/g, '') })
     * @example lilite.feed.map(video => video.stat.view > 1e6 ? { badge: '百万播放' } : null)
     */
    map(fn: (video: Video, place: FeedPlace) => VideoPatch | false | void | Promise<VideoPatch | false | void>, places?: FeedPlace | FeedPlace[]): void
  }
  comments: {
    /** 筛选评论：返回 false 隐藏这条评论。 @example lilite.comments.filter(c => !/加群|私信/.test(c.text)) */
    filter(fn: (comment: Comment) => boolean | void | Promise<boolean | void>): void
    /**
     * 在评论者名字后面加小标签（如成分、等级、粉丝）。评论先显示，标签算好了再出现，所以 fn 可以 await 查接口（20 秒内）。
     * 同一个用户会出现很多次，查接口的结果自己用 Map 缓存。
     * @example lilite.comments.badge(c => c.user.level === 6 ? { text: '六级', color: 'pink' } : null)
     */
    badge(fn: (comment: Comment) => CommentTag | CommentTag[] | null | void | Promise<CommentTag | CommentTag[] | null | void>): void
  }
  /** 筛选动态：返回 false 隐藏。 @example lilite.dynamics.filter(d => d.type !== 'forward') */
  dynamics: { filter(fn: (dynamic: Dynamic) => boolean | void | Promise<boolean | void>): void }
  danmaku: {
    /** 筛选弹幕：返回 false 不显示这条。弹幕量大，函数要快，别在里面 await。 @example lilite.danmaku.filter(d => d.text.length <= 30) */
    filter(fn: (danmaku: Danmaku) => boolean | void): void
    /**
     * 改弹幕：直接改 d.text / d.color / d.mode / d.size，或 return 这些字段；return 字符串就是新文字；return false 不显示。要快，别 await。
     * @example lilite.danmaku.map(d => { if (/哈{3,}/.test(d.text)) d.text = '哈哈哈' })
     */
    map(fn: (danmaku: Danmaku) => Partial<NewDanmaku> | string | false | void): void
    /**
     * 给视频加自己的弹幕：每个视频（每个分 P）调用一次，返回弹幕数组（最多 5000 条），和原弹幕一起按时间出现。可以 await。
     * @example lilite.danmaku.add(async video => [{ text: '前方高能', time: '1:30', color: 'red', mode: 'top' }])
     */
    add(fn: (video: Video) => NewDanmaku[] | Promise<NewDanmaku[]>): void
  }

  menu: {
    /**
     * 在视频的长按菜单和视频页「更多」菜单里加一项。symbol 是 SF Symbols 图标名。
     * @example lilite.menu.video('复制 BV 号', video => lilite.copy(video.bvid), { symbol: 'doc.on.doc' })
     */
    video(title: string, run: (video: Video) => any, options?: { symbol?: string; destructive?: boolean }): void
    /** 在评论的长按菜单里加一项。 */
    comment(title: string, run: (comment: Comment) => any, options?: { symbol?: string; destructive?: boolean }): void
    /** 在 UP 主/用户的菜单里加一项（空间页右上角）。 */
    user(title: string, run: (user: User) => any, options?: { symbol?: string; destructive?: boolean }): void
  }

  player: {
    /**
     * 播放事件：'start' 开始播放一个视频（换 P 也算），'end' 播放结束，'pause' 暂停，'play' 继续，'quality' 画质变了，
     * 'time' 播放中每秒一次（state.time 是当前秒数；要快）。
     * @example lilite.player.on('end', video => lilite.toast('看完了：' + video.title))
     */
    on(event: 'start' | 'end' | 'pause' | 'play' | 'quality' | 'time', fn: (video: Video, state: PlayerState) => any): void
    /**
     * 给视频标片段：每个视频（每个分 P）开始播放时调用一次，返回片段数组（最多 50 个）。可以 await（查自己的数据库、问 AI）。
     * 片段和「空降助手」用同一套：自动跳过会提示并可「回看」，'ask' 出「跳过」按钮，'mark' 在进度条上标色。
     * @example lilite.player.segments(video => video.duration > 600 ? [{ start: 0, end: 90, title: '片头' }] : [])
     */
    segments(fn: (video: Video) => Segment[] | Promise<Segment[]>): void
    /** 在播放页「更多」面板里加一个按钮。 @example lilite.player.button('跳过 90 秒', (video, state) => lilite.player.seek(state.time + 90)) */
    button(title: string, run: (video: Video, state: PlayerState) => any, options?: { symbol?: string }): void
    /** 正在播放的状态；没有在播放时是 null。 */
    state(): Promise<PlayerState | null>
    /** 跳到第几秒。 */
    seek(seconds: number): Promise<void>
    /** 设倍速，0.25–4。 */
    setRate(rate: number): Promise<void>
    pause(): Promise<void>
    play(): Promise<void>
  }

  /**
   * 添加一个页面：出现在「设置 › 插件 › 这个插件」里，也可以用 lilite://plugin/<插件 id>/<标题> 打开。
   * render 每次打开、下拉刷新、点了页面里的按钮后都会重新调用（60 秒内要返回），返回 Block 数组。
   * 状态（当前选中的标签、列表、筛选条件）放在 render 外面的变量里，按钮里改变量，页面自动刷新。
   * options.entry: 'mine' 在「我的」页加一行入口，'settings' 在「设置 › 插件」顶部加入口；symbol/color 是入口图标。
   * options.search: 页面顶部加搜索框（true 或占位文字），用户打字时 render 收到 { query }。
   * @example lilite.page('今日热门', async () => {
   *   const res = await lilite.bili.get('/x/web-interface/popular', { ps: 20 })
   *   return [{ header: '全站热门' }, { videos: res.data.list }]
   * })
   * @example lilite.page('搜 UP 主', async ({ query }) => query ? [{ users: … }] : [{ empty: '输入名字搜索' }], { search: '名字', entry: 'mine', symbol: 'person.fill' })
   */
  page(title: string, render: (state: { query: string }) => Block[] | Promise<Block[]>,
       options?: { entry?: 'mine' | 'settings'; symbol?: string; color?: Color; search?: boolean | string }): { title: string; open(): void; refresh(): void }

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
    section(title: string, render: (video: Video) => Block[] | Promise<Block[]>): { title: string; refresh(): void }
  }

  /**
   * 用用户在「AI 助手」里填好的模型回答一个问题（花用户自己的额度，第一次会请用户允许）。返回模型的文字。
   * json: true 时要求模型只回 JSON 并解析好返回（解析失败抛错，error.raw 是原文）。没填模型时抛错「先在 AI 助手里填好模型和 API Key」。
   * 一次可能要几秒到几十秒：在按钮里调用，结果存进变量再刷新页面，不要在 render 里每次都问。
   * @example const r = await lilite.ai({ system: '你是视频分析助手', prompt: '把这些评论分成正面和负面：' + texts.join('\n'), json: true })
   */
  ai(prompt: string | { prompt: string; system?: string; json?: boolean }, options?: { system?: string; json?: boolean }): Promise<any>

  api: {
    /**
     * 在 App 发出 B站 请求之前改它。path 是接口路径，可用 * 通配，也可以是正则。
     * 改 req.query（参数都是字符串）或 req.path；App 会重新签名。
     * @example lilite.api.request('/x/player/wbi/playurl', req => { req.query.fnval = '4048' })
     */
    request(path: string | RegExp, fn: (req: { method: string; host: string; path: string; query: Record<string, string>; headers: Record<string, string> }) => any): void
    /**
     * 在 App 解析 B站 返回的数据之前改它。fn 收到解析好的 JSON（B站 的 {code, message, data}），
     * 直接改它或者 return 新的对象都行。
     * @example lilite.api.response('/x/web-interface/view', json => { json.data.title = '【已看】' + json.data.title })
     */
    response(path: string | RegExp, fn: (json: any, req: { host: string; path: string; query: Record<string, string> }) => any): void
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
  }

  /** 屏幕下方的小提示，自动消失。 */
  toast(text: string): void
  /** 弹窗提示，用户点「好」后继续。 */
  alert(text: string, title?: string): Promise<void>
  /** 确认框，点「确定」返回 true。 */
  confirm(text: string, title?: string): Promise<boolean>
  /** 输入框，返回输入的文字；取消返回 null。 */
  prompt(text: string, value?: string): Promise<string | null>
  /** 复制到剪贴板。 */
  copy(text: string): void
  /** 在 App 里打开：BV 号、av 号、B站 链接、lilite:// 或 bilibili:// 链接、其它网址（App 内浏览器）。 */
  open(url: string): void
  /** 弹出系统分享。 */
  share(text: string): void
}

// 网页标准里能用的（行为与浏览器一致）：
// fetch(url, { method, headers, body }) → { ok, status, headers.get(), text(), json() }。不带 B站 登录态。
// localStorage.getItem / setItem / removeItem / clear（每个插件独立，最多 2 MB，只存字符串）。
// setTimeout / setInterval（最短 100 毫秒）/ clearTimeout / clearInterval。
// console.log / info / warn / error —— 输出到插件日志。
// URL、URLSearchParams、TextEncoder、TextDecoder、crypto.randomUUID、structuredClone、atob、btoa。
//
// 改 App 内网页（油猴脚本）：头部写 @match，按油猴的写法即可，支持 GM_addStyle、GM_getValue、GM_setValue、
// GM_deleteValue、GM_listValues、GM_xmlhttpRequest、GM_setClipboard、GM_openInTab、GM_notification、
// GM_registerMenuCommand、GM_info、unsafeWindow 和 GM.* 的 Promise 写法。这种脚本里没有 lilite 对象。
```
