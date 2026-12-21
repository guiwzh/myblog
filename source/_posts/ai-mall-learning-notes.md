---
title: AI 写完商城之后的补课笔记：Tailwind、响应式布局、React Query 与「滚走后常驻」
date: 2026-12-04 10:00:00
categories:
  - 前端
tags:
  - 前端
  - React
  - CSS
  - Tailwind CSS
  - React Query
  - 布局
  - AI
description: 用 AI 写完一个 PC 端商城之后，我能讲清「做了什么」，却讲不清「为什么这么做」。这篇是回头补课的整理：AI 写代码的时代，样式方案为什么首选 Tailwind；PC 商城的响应式究竟该适配哪段宽度；商城为什么要从第一天就上 React Query；以及元素滚出视口后，怎么在页面别处「常驻」。
cover: https://picsum.photos/seed/ai-mall-learning-notes/800/450
---

> 最近我用 AI 写完了一个 PC 端商城的买家端：商品列表、详情、下单、订单，页面跑得很顺，代码也像模像样。可回头整理项目亮点时才发现，Tailwind 的类名是 AI 写的，React Query 的缓存策略是 AI 配的，吸顶搜索栏也是 AI 搭的——我能说出它们「是什么」，却说不清「为什么是它」。本文是一份补课笔记，围绕项目里用得最多的四个问题展开：样式方案怎么选、PC 端的响应式怎么做、数据层为什么用 React Query、元素滚走之后怎么在别处常驻。

---

## 缘起

这个商城的大部分代码由 AI 写出，我负责描述需求、审查和调整。交付很快，问题出在复盘。

整理项目亮点时，我写下过这样两句话：

- 「滚动监听使用 `passive: true`，降低性能开销。」
- 「IntersectionObserver 由浏览器合成器线程异步计算，不占用主线程。」

读起来都很专业，可一查文档，两句都不对：`scroll` 事件本身不可取消，`passive` 对它没有任何作用；IntersectionObserver 也不是在合成器线程上算的。**代码能跑，不代表我对原理的理解是对的。** 而用 AI 写代码越快，这种「能跑，但讲不清」的地方只会越多。

于是我挑了项目里用得最多、也最容易被追问的四个点，逐个补课：

1. **样式方案**：AI 写代码的时代，为什么首选 Tailwind？
2. **响应式布局**：PC 商城到底要适配哪些宽度？
3. **数据层**：React Query 什么时候该上，商城里怎么用才对？
4. **滚走后常驻**：元素滚出视口后，怎么在页面别处继续显示？

---

## 先画一张地图：四门课落在同一个页面上

四个问题看起来各管一摊，其实都落在同一个页面上。以商城最常见的商品列表页为例：

![商品列表页上的四门课：样式方案、响应式布局、React Query、滚走后常驻](fig-01-map.svg)

- **样式方案**贯穿整页，每一个类名都和它有关；
- **响应式布局**决定了页面外壳、类目侧栏、商品网格和卡片怎么随宽度变化；
- **React Query** 管着商品列表的数据，也管着顶栏的购物车角标；
- **滚走后常驻**负责在首页的大搜索框滚出视口后，让顶栏出现一个紧凑搜索。

下面按「样式 → 布局 → 数据 → 交互」的顺序展开。

---

## 一、样式方案：AI 写代码时，为什么首选 Tailwind

### 先看候选

React + Vite 项目里，主流的样式方案大致有四类：

| 方案 | 代表 | 运行时开销 | 适合 |
| --- | --- | --- | --- |
| 原子类 | Tailwind CSS v4、UnoCSS | 无 | 新项目首选 |
| CSS Modules | `*.module.css` + 原生 CSS 嵌套 | 无 | 复杂动画、覆盖第三方组件 |
| 运行时 CSS-in-JS | styled-components、Emotion | 有 | 存量项目，不建议新上 |
| 零运行时 CSS-in-TS | vanilla-extract、Panda、StyleX | 无 | 大型设计系统、强类型诉求 |

运行时 CSS-in-JS 是这几年退潮最明显的一类：样式要在运行时生成、注入，有额外开销。styled-components 在 2025 年 3 月宣布进入维护模式，后来虽然恢复了开发（6.3 版补上了 React Server Components 支持），但到 2026 年 3 月，项目只剩 Evan Jacobs 一位维护者。新项目没必要再押注它。

UnoCSS 的写法和 Tailwind 几乎一样，但 AI 的语料和组件生态都以 Tailwind 为准，React 项目没有换的理由。

### Tailwind 赢在哪：三个对 AI 友好的特性

Tailwind 不是新东西，但到了 AI 写代码的阶段，它的几个特点被放大成了优势。

**1. 模型最熟。** 据 2026 年初的报道，Tailwind 每月下载量约 7500 万次，比以往任何时候都多，很大程度上是因为 AI 工具默认就生成 Tailwind 代码。语料越多，模型写得越稳。

**2. 样式和结构在同一个文件里。** 这一点对人来说见仁见智，对 AI 却是实打实的好处：

- AI 改一个组件，只需要读写一个文件，不用在 TSX 和 CSS 之间来回对齐类名；
- review AI 的 diff 时，样式改动就在 JSX 旁边，一眼能看出改了什么；
- 组件删掉，样式跟着一起消失，不会留下一堆「不知道还有没有人用、谁也不敢删」的 CSS。

**3. 能把 AI 关进设计令牌里。** 颜色、间距、圆角、字号都来自 `@theme` 里定义的令牌，`p-4`、`text-brand` 背后是同一套设计规范。只要禁止 AI 随手写 `bg-[#1a2b3c]` 这类任意值，它写出来的样式就不会越出设计规范。

此外，Tailwind 没有运行时开销，Vite 有官方插件 `@tailwindcss/vite`。一个挺有说服力的信号是：Ant Design Pro 在 v6 里删掉了全部 Less，换成 Tailwind CSS v4 + antd-style + CSS Modules。连 antd 生态自己，也在往这边走。

### 代价和风险

选 Tailwind 也有几件事要提前想清楚。

- **类名会很长。** 解法是「抽组件，不抽类名」：重复的样式封装成 React 组件，而不是用 `@apply` 再造一层 CSS 类；条件类名交给 `cn()`，组件变体交给 cva。
- **浏览器有下限。** v4 的核心功能依赖 Chrome 111、Safari 16.4（都是 2023 年 3 月发布）和 Firefox 128（2024 年 7 月发布）。v4.1 起给老浏览器补了降级，页面至少能正常显示和使用，但设计目标仍是现代浏览器。国内 PC 端的双核浏览器内核版本参差不齐，上线前最好先看一眼埋点里的浏览器分布；确实要兼容老环境，官方的建议是继续用 v3.4。
- **背后的公司很小。** 2026 年 1 月，Tailwind Labs 因收入下滑约 80%，裁掉了 4 名工程师中的 3 名。讽刺的是，原因恰恰是 AI：大家不再去翻文档，文档页上的付费产品也就没人看到了。好在框架本身是 MIT 协议开源的，之后也一直在发版，作为技术选型可以接受。

### 给 AI 立规矩

Tailwind 的问题是「什么都能写」：同一个间距，AI 这次写 `mt-4`，下次可能写成 `mt-[17px]`。所以真正要做的，是把约定写成 AI 每次都会读的规则。我现在在项目的 AGENTS.md（或者 AI 工具的规则文件、skill）里放这样一段：

```md
## 样式约定（Tailwind CSS v4）
- 本项目使用 Tailwind v4：主题配置写在 src/index.css 的 @theme 里，不要生成 tailwind.config.js
- 颜色、间距、圆角、字号只用 @theme 中的令牌，禁止 bg-[#xxxxxx]、text-[13px] 这类任意值
- 布局尺寸（如侧栏宽度）可以写任意值，但只出现在页面骨架组件里
- 条件类名统一用 cn()（clsx + tailwind-merge），组件变体用 cva，不要手拼字符串
- 断点只用 xl / 2xl / 3xl 三档
- 复杂动画、伪元素、深层选择器写进同名的 *.module.css
```

第一条看似多余，其实最重要。模型见过的 v3 代码远比 v4 多，不提醒的话，它会熟练地生成一个 `tailwind.config.js`，或者用上 v4 已经改过名的类：v3 的 `shadow-sm` 在 v4 里叫 `shadow-xs`，v3 的 `outline-none` 在 v4 里对应 `outline-hidden`。

再配上 prettier-plugin-tailwindcss 固定类名顺序，AI 的 diff 会稳定很多：同样的类，不会因为顺序不同而显示成「改动」。

### 和 antd 共存：用 @layer 排好座次

不少页面还离不开 antd。两者混用时，最先遇到的问题往往是：**Tailwind 的工具类盖不过 antd 的样式**。给 antd 的按钮写 `px-6`，怎么都不生效。

原因在 CSS 的级联层（cascade layers）规则里。Tailwind v4 把自己的样式放进了原生的 `@layer`（theme、base、components、utilities），而 antd 的 CSS-in-JS 默认注入的样式**不在任何层里**。按规范，对普通声明来说，不在层里的样式优先级高于所有层里的样式，和选择器权重无关。所以 antd 稳赢，只能靠 `!important` 硬顶。

解法是把 antd 也放进一个层，并排在 utilities 前面。antd 从 5.17 起支持这个能力：

```tsx
// main.tsx
import { createRoot } from 'react-dom/client';
import { StyleProvider } from '@ant-design/cssinjs';
import { ConfigProvider } from 'antd';
import App from './App';
import { tokens } from './theme/tokens'; // 品牌色等设计令牌，和 @theme 共用一份

createRoot(document.getElementById('root')!).render(
  <StyleProvider layer>
    <ConfigProvider theme={{ token: { colorPrimary: tokens.brand } }}>
      <App />
    </ConfigProvider>
  </StyleProvider>,
);
```

```css
/* src/index.css */
@layer theme, base, antd, components, utilities;   /* 后声明的层优先级更高 */
@import "tailwindcss";

@theme {
  --color-brand: #1677ff;     /* 与 antd 的 colorPrimary 同值，最好由同一份 tokens 生成 */
  --breakpoint-3xl: 120rem;   /* 1920px，第二节会用到 */
}
```

这样 antd 落在 base 之后、utilities 之前：它能盖过 Tailwind 的基础重置，又会被工具类覆盖。品牌色这类令牌两边都要用，建议只维护一份，同时喂给 antd 的 `ConfigProvider` 和 Tailwind 的 `@theme`，免得 AI 写 antd 组件时用一个颜色、写 Tailwind 类名时又用另一个。

另外，antd v6 给所有组件都补上了语义化的 DOM 结构，可以通过 `classNames` 把 Tailwind 类直接加到组件内部的某个部位，比写深层选择器去覆盖干净得多。

---

## 二、响应式布局：PC 商城到底要适配哪些宽度

### PC 商城不是「全端适配」

一提响应式，很多人（包括 AI）的第一反应是 `sm:`、`md:`、`lg:` 一路写下去，从手机适配到大屏。但 PC 商城的情况不一样：主流电商的移动端大多是独立的 H5 站或 App，PC 站要面对的，其实只是 1200～1920 CSS 像素这一段。

这一段里，有个容易被忽略的事实：**Windows 笔记本普遍开着 125% 或 150% 的系统缩放**。一块 1920 宽的屏幕，开 125% 缩放后，浏览器里只有 1536 个 CSS 像素；开 150% 只剩 1280。再加上 1366、1440 这些常见的笔记本分辨率，真正的主战场是 1280～1536，而不是设计稿上的 1920。

![PC 商城的宽度区间：1280～1536 是主战场，1600 以上内容区封顶](fig-02-pc-widths.svg)

所以 PC 商城做响应式，第一步不是写断点，而是**先定边界**：

- **最小宽度**：页面外壳设 `min-width`（比如 1200px），再窄就出横向滚动条，不再往下适配；
- **最大宽度**：内容区居中并限制 `max-width`（比如 1600px），超宽屏两侧留白，免得一行排出十几个商品。

### 断点：只设两三个，对齐真实设备

边界定好后，断点只需要两三个，而且要对齐真实的设备宽度，而不是照搬默认的 sm、md、lg。巧的是，Tailwind 默认的 `xl`（1280px）和 `2xl`（1536px）正好对上前面说的两档缩放，再补一个 1920 就够了：

```css
@theme {
  --breakpoint-3xl: 120rem;  /* 1920px：外接显示器、100% 缩放 */
}
```

写法上依然是「移动优先」，只不过起点从手机换成了**最小支持宽度**：基础样式按 1200～1280 的布局写，再用 `2xl:`、`3xl:` 往更宽的屏幕上加东西。

### 页面骨架：Grid 加两道边界

```tsx
<div className="min-w-[1200px]">
  <Header />  {/* sticky top-0，高 72px */}
  <main className="mx-auto grid max-w-[1600px] grid-cols-[220px_minmax(0,1fr)] gap-6 px-6 3xl:grid-cols-[260px_minmax(0,1fr)]">
    <aside className="sticky top-[72px] self-start">{/* 类目导航 */}</aside>
    <ProductGrid products={products} />
  </main>
</div>
```

这几行里有两个细节值得单独说：

- **为什么是 `minmax(0, 1fr)`，而不是 `1fr`？** `1fr` 的最小值默认是 `auto`，内容区里一段不换行的长文本、一张宽表格，就能把这一列顶破。原理我在[运维工作台的卡片布局](/posts/ops-dashboard-layouts/)里展开讲过，这里不再重复。
- **侧栏为什么要加 `self-start`？** Grid 子项默认会被拉伸到和整行一样高（表现同 `align-self: stretch`）。而 sticky 元素只能在自己的包含块里移动，被拉满之后就没有可以移动的空间，吸顶也就失效了。`self-start` 让侧栏回到内容高度，sticky 才有用武之地。

### 商品网格：让浏览器自己算列数

商品网格最容易写成一串断点：`grid-cols-4 2xl:grid-cols-5 3xl:grid-cols-6`。问题是，视口断点并不知道侧栏占了多少宽度，侧栏一变，列数就不对了。

更省心的写法，是只告诉浏览器「每张卡片至少多宽」，列数让它自己算：

```tsx
<ul className="grid grid-cols-[repeat(auto-fill,minmax(220px,1fr))] gap-5">
  {products.map((p) => <ProductCard key={p.id} product={p} />)}
</ul>
```

按上面骨架的数值算一下：1280 宽时，内容区约 990px，排 4 列；1536 宽时约 1240px，排 5 列；到了 1920，`max-w-[1600px]` 把内容区封顶，依然是 5 列，多出来的宽度变成两侧留白。全程没有写一个断点。

### 卡片：按自己的宽度响应，而不是视口

同一张商品卡片，可能出现在主网格里，也可能出现在侧栏的「猜你喜欢」里，或者购物车抽屉里。用视口断点写卡片内部的样式，等于让卡片去猜自己被放在了哪。这正是容器查询（container queries）要解决的问题。

Tailwind v4 内置了容器查询，不用再装插件：

```tsx
import { Link } from 'react-router';

function ProductCard({ product: p }: { product: Product }) {
  return (
    <li className="@container">{/* 声明为容器 */}
      <Link to={`/product/${p.id}`} className="block">
        <img className="aspect-square w-full object-cover" src={p.cover} alt={p.title} loading="lazy" />
        <h3 className="line-clamp-2 text-sm @min-[260px]:text-base">{p.title}</h3>
        {/* 卡片够宽，才显示规格 */}
        <p className="hidden text-gray-500 @min-[260px]:block">{p.spec}</p>
      </Link>
    </li>
  );
}
```

`@min-[260px]:` 的意思是「当最近的容器宽度不小于 260px 时」。卡片放在哪都能自己调整，网格的列数怎么变也不用回头改它。分工原则一句话：**页面骨架看视口，组件内部看容器**。

顺带一提，卡片用的是真正的链接（路由库的 `<Link>`，渲染出来就是 `<a href>`），而不是 `<div onClick>`。逛商城时按住 Ctrl 一口气点开好几个商品对比，是很常见的操作；在 `onClick` 里调用路由跳转做不到这一点，键盘也聚焦不到它。但也别直接写原生的 `<a href>`：在单页应用里，点它会整页刷新，内存里的 React Query 缓存也跟着清空，第三节讲的缓存和预取就白做了。

### 其他细节

- **图片**：用 `aspect-ratio` 固定比例占位，避免图片加载完把布局顶开；用 `srcset` / `sizes` 配合 CDN 的缩放参数，按实际显示宽度出图；首屏主图加 `fetchpriority="high"`，其余用 `loading="lazy"`。
- **宽表**：订单列表这类表格不要硬压列宽，用 antd Table 的 `scroll.x` 横向滚动，再把订单号、操作列设成固定列。
- **测试**：DevTools 里自定义 1280、1366、1440、1536、1920、2560 几档宽度，再找一台 Windows 笔记本，实际开 125%、150% 缩放看一遍。

---

## 三、React Query：商城为什么要从第一天就上

### 先分清两种状态

React 项目里的状态，可以分成两类：

- **客户端状态**：只存在于浏览器里、由前端说了算，比如弹窗开没开、当前选中的 Tab、登录 token。
- **服务端状态**：真正的「主人」在服务端，前端拿到的只是某个时刻的快照，比如商品列表、购物车、订单状态。它会过期、会被别人改，需要缓存，也需要同步。

[Zustand](/posts/zustand-guide/) 这类状态库擅长前者；后者的难点不在「存」，而在「什么时候重新拿」。React Query（TanStack Query）就是专门管服务端状态的。

### 手写 useEffect 会踩的坑

不用它，最常见的写法是这样：

```tsx
const [list, setList] = useState<Product[]>([]);
const [loading, setLoading] = useState(false);

useEffect(() => {
  setLoading(true);
  api.getProducts(filters).then((res) => {
    setList(res.items);   // ⚠️ 旧请求如果晚返回，会覆盖新结果
    setLoading(false);
  });
}, [filters]);
```

这段代码演示时毫无问题，上线后会慢慢暴露出几类毛病：

1. **竞态**：用户快速切换筛选条件，先发出的请求如果后返回，就会把新结果覆盖掉，页面上的数据和筛选条件对不上。这是手写请求最常见的 bug。
2. **重复请求**：顶栏的购物车角标、购物车页、结算页，各自请求一遍购物车。
3. **没有缓存**：从详情页返回列表，又是一轮骨架屏。
4. **刷新靠传函数**：删掉一个商品后，要把「刷新列表」的函数一层层传下去，或者塞进全局 store。

React Query 对这几件事的回答很统一：**每份数据有一个 key，相同 key 共享一份缓存**。不同的筛选条件是不同的 key，旧请求返回的数据只会写进旧 key 的缓存，不会污染当前页面；多个组件用同一个 key，只发一次请求；写操作之后按 key 让缓存失效，所有用到它的组件会自动刷新。

### 一份数据的一生：staleTime 与 gcTime

React Query 里最容易配错的是两个时间：

![一份查询数据的一生：staleTime 管何时重新拿，gcTime 管没人用时留多久](fig-03-query-lifecycle.svg)

- **staleTime**（默认 0）：数据拿到后，多久之内算「新鲜」。新鲜的数据直接用，不发请求；过期之后，组件重新挂载、窗口重新聚焦、网络重连时，会先展示旧数据，同时在后台刷新。
- **gcTime**（默认 5 分钟）：当没有任何组件再用这份数据后，缓存还保留多久。过了这个时间，缓存被回收，下次只能重新请求，还得再出一次 loading。

两者管的是不同的事：staleTime 管「什么时候该重新拿」，gcTime 管「没人用时留多久」。一个常见的误配，是给字典数据设了 30 分钟的 staleTime，却没改 gcTime：用户在用不到字典的页面待上 5 分钟，缓存就已经被回收，「30 分钟内不重复请求」也就落空了。真正的静态数据，可以把两者都设成 `Infinity`。

### 什么时候该上，什么时候不必

商城几乎是 React Query 最典型的使用场景：读多写少，同一份数据多处使用，列表和详情来回跳，还有分页和轮询。我的建议是**从第一天就上**，别等手写的请求多到失控了再迁移。前面提到的 Ant Design Pro v6，也是用 React Query 换掉了原来的 useRequest，看重的就是缓存、去重、乐观更新、无限滚动都开箱即用。

也有不必上的情况：只有几个接口的活动页，或者纯展示的官网；团队已经在用 Redux Toolkit，那就用配套的 RTK Query。另外，如果商品详情页需要 SEO，要解决的是渲染方式（SSR），而不是换数据层。

### 商城里的五个实践

以下用 v5 的 API。

**1. 按业务域组织查询，筛选条件以 URL 为准。**

```ts
// features/product/queries.ts
import { keepPreviousData, queryOptions } from '@tanstack/react-query';

export const productQueries = {
  all: ['product'] as const,
  list: (f: ProductFilters) =>
    queryOptions({
      queryKey: [...productQueries.all, 'list', f],
      queryFn: ({ signal }) => api.getProducts(f, { signal }), // 传入 signal，请求过时可自动取消
      placeholderData: keepPreviousData,                        // 翻页时保留上一页，不闪骨架屏
    }),
  detail: (id: string) =>
    queryOptions({
      queryKey: [...productQueries.all, 'detail', id],
      queryFn: ({ signal }) => api.getProduct(id, { signal }),
      staleTime: 60_000,
    }),
};
```

key 有了层级，失效时就能按需选择范围：`['product', 'detail', id]` 只刷一个商品，`['product']` 刷掉所有商品相关的缓存。筛选、排序、页码则放进 URL 的查询参数，再从 URL 推导出 `f`：刷新页面、分享链接、浏览器返回，都能还原到同一个列表。

**2. 悬停时预取详情。** 列表项上加一个 `onMouseEnter`：

```tsx
<Link
  to={`/product/${p.id}`}
  onMouseEnter={() => queryClient.prefetchQuery(productQueries.detail(p.id))}
>
  {/* 卡片内容 */}
</Link>
```

从鼠标悬停到真正点击，中间往往有一小段空档，足够把详情先拉回来，点进去基本是秒开。详情查询设了 60 秒的 staleTime，预取回来的数据进页面时还算新鲜，不会再请求一遍。

**3. 购物车：数量用乐观更新，金额以服务端为准。**

```ts
const cartQuery = queryOptions({ queryKey: ['cart'], queryFn: api.getCart });
const { queryKey } = cartQuery;

const updateQty = useMutation({
  mutationFn: api.updateCartItem,
  onMutate: async ({ skuId, qty }) => {
    await queryClient.cancelQueries({ queryKey });   // 防止进行中的请求覆盖乐观值
    const prev = queryClient.getQueryData(queryKey);
    queryClient.setQueryData(queryKey, (old) =>
      old && { ...old, items: old.items.map((i) => (i.skuId === skuId ? { ...i, qty } : i)) },
    );
    return { prev };
  },
  onError: (_err, _vars, ctx) => queryClient.setQueryData(queryKey, ctx?.prev), // 失败回滚
  onSettled: () => queryClient.invalidateQueries({ queryKey }),                 // 满减、库存、总价以服务端为准
});

// 顶栏的购物车角标，复用同一份缓存
const { data: count } = useQuery({ ...cartQuery, select: (c) => c.items.length });
```

数量是用户刚刚亲手改的，立刻反映到界面上体验最好；但满减、运费、库存这些都由服务端计算，所以无论成功还是失败，最后都以一次 `invalidateQueries` 拿回来的服务端结果为准。

**4. 支付结果：只在「支付中」时轮询。**

```ts
const { data: order } = useQuery({
  ...orderQueries.detail(orderId),
  refetchInterval: (query) => (query.state.data?.status === 'PAYING' ? 2000 : false),
});
```

状态一变，轮询自动停止。再配合默认开启的 `refetchOnWindowFocus`：用户在新标签页里付完款切回来，订单状态会自动刷新。

很多项目习惯全局关掉聚焦重拉，理由是「会打断正在填的表单」。其实 React Query 默认开启结构共享，数据没变时，拿到的还是同一个引用，重拉本身不会重置表单。真正会打断表单的是两种写法：一是拿 `isFetching` 判断加载态，后台重拉时把整个表单换成了 loading；二是用 useEffect 把查询结果持续灌进表单，服务端数据一有变化，就会覆盖用户正在输入的内容。对交易类页面来说，聚焦重拉恰恰是想要的。

**5. 全局默认按数据分档，切换账号时清空缓存。**

```ts
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30_000,                                    // 商品、列表：30 秒内视为新鲜
      retry: (count, err) => isRetryable(err) && count < 2, // 只重试网络错误和 5xx，业务错误重试也没用
    },
  },
});

// 字典：staleTime 和 gcTime 都设 Infinity；购物车、订单：单独设 staleTime: 0

// 退出或切换账号时清空，否则下一个账号会先看到上一个人的购物车和订单
export function onLogout() {
  queryClient.clear();
}
```

最后，有一个反模式值得单独记住：**不要把查询结果再拷贝进 useState 或 Zustand**。一拷贝就有了两份数据源，React Query 的刷新和失效全都白做。编辑表单需要初始值时，用查询结果初始化一次（用 id 作 key，让表单重新挂载），而不是用 useEffect 持续同步。

---

## 四、滚走后常驻：元素滚出视口后，怎么在别处继续显示

### 先分清三种需求

「滚动时让某个东西一直可见」，其实是三种不同的需求，最优解各不相同：

![让元素一直可见的三种需求：原地吸住、换个位置出现、纯视觉变化](fig-04-scroll-cases.svg)

| 需求 | 例子 | 方案 |
| --- | --- | --- |
| 在原来那一列里吸住 | 类目侧栏、表头、Tab 栏 | `position: sticky`，零 JS |
| 原元素滚走后，换个位置或形态出现 | 首页大搜索框滚走后，顶栏出现紧凑搜索；详情页的「加入购物车」滚走后，底部出现购买条；视频滚走后，变成右下角小窗 | IntersectionObserver + 独立的 fixed 组件 |
| 吸住或滚动时的纯视觉变化 | 吸顶后加阴影、Logo 缩小、随滚动渐显 | CSS 新特性做渐进增强，IO 切 class 兜底 |

第一种能用 sticky 就别写 JS。sticky 不生效，最常见的原因有两个：祖先元素设了 `overflow`（hidden、auto、scroll 都算），或者元素在 flex / grid 里被拉伸了（前面讲过的 `self-start`）。

官网和商城里最常见、也最值得讲的，是第二种。

### 为什么是 IntersectionObserver，而不是 scroll 事件

最直觉的实现，是监听 `scroll`，每次用 `getBoundingClientRect()` 算一下搜索框滚出去没有。它能工作，但每次滚动都要跑一遍 JS，而我们真正需要的信息只有一个布尔值：滚出去了没有。

IntersectionObserver 就是为这类需求设计的：你告诉浏览器要观察哪个元素，浏览器在每一帧的渲染流程里、布局完成之后，批量算出它和视口是否相交，**只在状态跨过阈值时**才回调你。你的代码不用每帧执行，也不用自己读布局。

这里要纠正我之前的两个误解，它们在网上流传得很广：

- **IntersectionObserver 不在合成器线程上计算。** 主流浏览器里，它和布局一样在主线程上完成，只是被安排进了渲染流程，复用已经算好的布局结果。它省掉的是「每次滚动都执行一遍你的 JS」，而不是把计算挪到了别的线程。
- **给 scroll 监听加 `{ passive: true }` 没有任何效果。** passive 是在告诉浏览器「我不会调用 `preventDefault()`」，只对 touch、wheel 这类能阻止滚动的事件有意义。scroll 事件本身就不可取消，Chrome 的官方文章专门说明过它不需要设 passive。

所以，用 IntersectionObserver 替代 scroll 监听，理由是**写法更简洁、语义更直接、不必每帧执行 JS**。至于「滚动更流畅」，只观察一个元素时差距很小，没有实测数据，就别这么写。

### React 实现

把判断逻辑封装成一个 Hook：

```ts
// useScrolledPast.ts：目标元素是否已经滚过判定线（判定线 = 视口顶部往下 navHeight）
import { useEffect, useRef, useState } from 'react';

export function useScrolledPast<T extends Element>(navHeight = 0) {
  const ref = useRef<T>(null);
  const [past, setPast] = useState(false);

  useEffect(() => {
    const el = ref.current;
    if (!el) return;
    const io = new IntersectionObserver(
      (entries) => {
        const entry = entries[entries.length - 1]; // 同一元素一次可能回调多条，以最后一条为准
        const line = entry.rootBounds?.top ?? navHeight;
        // 只有「不相交且在判定线上方」才算滚过；在视口下方的不相交不算
        setPast(!entry.isIntersecting && entry.boundingClientRect.top < line);
      },
      { rootMargin: `-${navHeight}px 0px 0px 0px` },
    );
    io.observe(el);
    return () => io.disconnect();
  }, [navHeight]);

  return [ref, past] as const;
}
```

页面里这样用：

```tsx
function HomePage() {
  const [heroRef, showCompact] = useScrolledPast<HTMLDivElement>(72); // 72 = 顶栏高度

  return (
    <>
      <header className="fixed inset-x-0 top-0 z-40 h-[72px]">
        <CompactSearch
          inert={!showCompact}
          className={cn(
            'transition duration-200 motion-reduce:transition-none',
            showCompact ? 'opacity-100' : '-translate-y-2 opacity-0',
          )}
        />
      </header>

      <div ref={heroRef}>
        <HeroSearch />
      </div>
    </>
  );
}
```

这几十行代码里，藏着几个容易踩的坑：

1. **判断「滚过」，而不只是「不相交」。** 元素在视口**下方**时同样是不相交。比如在小屏上，详情页的「加入购物车」按钮首屏就在视口下面，只看 `isIntersecting` 的话，购买条一进页面就会冒出来。所以还要看一眼 `boundingClientRect.top`，确认元素在判定线**上方**。
2. **`rootMargin` 的负值，等于吸顶导航的高度。** `-72px` 把判定区域的上边缘往里收了 72px。默认阈值是 0，所以要等搜索框被顶栏完全挡住时才切换，这才和视觉一致。顶栏高度变了，这里要同步改。
3. **触发点不是某个元素时，放一个哨兵。** 比如要「滚过首屏 Banner 的底部」才显示，就在那里放一个 1px 高的空元素去观察，比观察一个大元素更精确。
4. **不要移动原元素。** 浮层用 `position: fixed` 叠在页面上，不改变文档流，下方内容就不会突然跳一下。如果非要把同一个元素切成 fixed，原位置必须留一个等高的占位。
5. **两个入口共享同一份状态。** 大搜索框和顶栏搜索框的关键词放在 URL 或 store 里，而不是各自维护一份，否则在一个里输入了，另一个里还是空的。
6. **隐藏的那份加 `inert`。** 透明度为 0 的输入框，依然能被 Tab 键聚焦、被读屏软件读到；`inert` 让它彻底不可交互（React 19 起可以直接传布尔值）。动画只动 `transform` 和 `opacity`，再用 `motion-reduce:` 照顾开了「减少动态效果」的用户。

如果不想自己维护 Hook，`react-intersection-observer` 的 `useInView` 是很成熟的选择，它返回的 `entry` 一样能做第 1 点的方向判断。另外，`observe()` 之后，浏览器会在下一次渲染时先回调一次初始状态，所以不需要像 scroll 方案那样手动同步首帧。

### 纯视觉变化：交给 CSS 新特性

第三种需求，CSS 已经可以不写一行 JS。比如让吸顶工具栏在「吸住」之后加上阴影：

```css
.toolbar {
  position: sticky;
  top: 0;
  container-type: scroll-state;   /* 让它成为可以查询「吸住状态」的容器 */
}

@container scroll-state(stuck: top) {
  .toolbar > .inner {             /* 只能改容器的后代，不能改容器自身 */
    box-shadow: 0 2px 8px rgb(0 0 0 / 0.08);
  }
}
```

「随滚动渐显」这类效果，则可以用 scroll-driven animations（`animation-timeline: scroll()` / `view()`）实现。

问题在于支持度：scroll-state 查询目前只有 Chromium 系浏览器支持（Chrome / Edge 从 133 起支持 `stuck`），Firefox、Safari 都还没有；scroll-driven animations 好一些，Safari 26 和 Firefox 159 相继默认开启，2026 年 10 月进入了 Baseline，但用户手里还没升级的老版本依然不支持。所以在商城这种要照顾所有用户的场景里，它们只适合**锦上添花**：不支持的浏览器少了一个阴影，不影响使用。功能性的出现和消失，仍然交给 IntersectionObserver。

如果是品牌官网的首屏，想做「大搜索框飞进顶栏」这种形变动画，可以考虑 Motion 的共享布局动画（`layoutId`）或者 View Transitions。效果很惊艳，但会增加依赖和复杂度，商城的日常页面用不上。

---

## 怎么选

四个问题的结论放在一起：

| 问题 | 结论 |
| --- | --- |
| 样式方案 | Tailwind v4 为主、CSS Modules 兜底；和 antd 共存时用 `@layer` 排好座次；约定写进 AGENTS.md |
| PC 响应式 | 先定 1200 最小宽、1600 最大宽；断点只设 xl / 2xl / 3xl；网格用 auto-fill，卡片用容器查询 |
| 数据层 | 从第一天就上 React Query；`queryOptions` 组织 key，URL 存筛选；乐观更新、轮询、切换账号清缓存 |
| 滚走后常驻 | 原地吸住用 sticky；换位置出现用 IntersectionObserver + fixed 组件；纯视觉效果交给 CSS 新特性 |

回头看，这四块知识 AI 都「会」：让它写，它都能写出能跑的代码。但写出 `minmax(0, 1fr)` 的是它，能讲清为什么不能只写 `1fr` 的，得是我自己。用 AI 写得越快，越需要回头把这些「为什么」补上。

---

## 附：五个高频问题

读完可以拿这几个问题自测一下。

**1. Tailwind 的类名那么长，项目大了还能维护吗？**

能，前提是「抽组件，不抽类名」。重复的样式封装成组件，条件类名交给 `cn()`，变体交给 cva，再用 Prettier 插件固定顺序。`@apply` 要少用：它等于在 Tailwind 之上又造了一层 CSS 类，绕回了老路。

**2. 给 scroll 监听加 `passive: true`，能提升性能吗？**

不能。passive 承诺的是「不会调用 `preventDefault()`」，只对能阻止滚动的 touch、wheel 事件有意义；scroll 事件本身不可取消，加不加都一样。

**3. React Query 和 Zustand 怎么分工？**

React Query 管服务端状态（列表、详情、购物车、订单），Zustand 管客户端状态（token、用户偏好、UI 开关）。判断标准只有一个：这份数据的「主人」在不在服务端。

**4. staleTime 和 gcTime 有什么区别？**

staleTime 决定数据多久之内算新鲜、不必重新请求；gcTime 决定没有组件使用之后，缓存还保留多久。前者默认 0，后者默认 5 分钟。

**5. 什么时候用媒体查询，什么时候用容器查询？**

页面骨架（有没有侧栏、内容区多宽）看视口，用媒体查询；组件内部（卡片里显示哪些信息）看容器，用容器查询。

---

## 参考资料

- [Tailwind CSS：浏览器兼容性](https://tailwindcss.com/docs/compatibility)
- [Tailwind CSS v4.1 发布说明（老浏览器降级）](https://tailwindcss.com/blog/tailwindcss-v4-1)
- [Tailwind CSS 升级指南（需兼容老浏览器时建议留在 v3.4）](https://tailwindcss.com/docs/upgrade-guide)
- [Tailwind 裁员 75%：AI 让收入下滑 80%（Analytics India Magazine）](https://analyticsindiamag.com/ai-news-updates/tailwind-cuts-75-jobs-as-ai-destroys-80-revenue/)
- [styled-components：A Whole New World（2026 年 3 月）](https://opencollective.com/styled-components/updates/a-whole-new-world)
- [Ant Design：样式兼容（@layer 与 Tailwind CSS）](https://ant.design/docs/react/compatible-style-cn)
- [Ant Design Pro v6 发布与升级说明](https://github.com/ant-design/ant-design-pro/issues/11735)
- [TanStack Query 文档](https://tanstack.com/query/latest)
- [MDN：Intersection Observer API](https://developer.mozilla.org/zh-CN/docs/Web/API/Intersection_Observer_API)
- [Improving scroll performance with passive event listeners（Chrome for Developers）](https://developer.chrome.com/blog/passive-event-listeners)
- [CSS scroll-state queries（Chrome for Developers）](https://developer.chrome.com/blog/css-scroll-state-queries)
- [Can I use：Container scroll-state queries](https://caniuse.com/wf-container-scroll-state-queries)
- [WebKit Features in Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/)
- [MDN：animation-timeline](https://developer.mozilla.org/zh-CN/docs/Web/CSS/animation-timeline)
