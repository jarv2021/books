# HTML 与 CSS 面试题

## 1. 什么是语义化 HTML？为什么要用？

**先答**

语义化就是用标签表达内容角色，而不是只拿 `div` 堆结构。常用 `header`、`nav`、`main`、`article`、`section`、`footer`。表单控件配 `label`，图片配有意义的 `alt`。

**深入**

浏览器、屏幕阅读器和搜索引擎并不理解“这块看起来像导航”，它们看的是标签和可访问性信息。`nav` 会被识别为导航地标，`main` 标出页面主体，`button` 自带键盘激活和按钮角色。把可点击区域写成 `div` 再绑点击，鼠标能用，键盘和读屏往往不能用。

语义化也不等于标签越多越好。一段独立完整的内容用 `article`，主题分组用 `section`，纯布局容器继续用 `div`。标题层级应按 `h1` 到 `h6` 递进，不要为了字号跳级。

表单里，`label` 的 `for` 要对应控件 `id`，或者把控件包在 `label` 里。只写 placeholder 不够，因为输入后提示会消失，读屏也不把它当标签。装饰图用空 `alt=""`，信息图的 `alt` 要写出图片传达的内容。

**例子**

```html
<main>
  <article>
    <h1>订单详情</h1>
    <form>
      <label for="remark">备注</label>
      <textarea id="remark" name="remark"></textarea>
      <button type="submit">保存</button>
    </form>
  </article>
</main>
```

**追问**

- `section` 和 `div` 怎么选：有独立标题、能单独拿出来理解的内容块用 `section`，否则用 `div`。
- 为什么按钮不要用 `div`：`button` 默认可聚焦，回车和空格能激活；`div` 要自己补 `tabindex`、键盘事件和角色，容易漏。

## 2. 标准盒模型与 IE 盒模型有什么区别？

**先答**

`content-box` 的 `width` / `height` 只算内容区。`border-box` 把内容、`padding` 和 `border` 都算进设定宽高。工程里通常全局使用 `border-box`。

**深入**

默认值是 `content-box`。一个 `width: 200px; padding: 20px; border: 1px` 的元素，实际占位宽度是 `200 + 40 + 2 = 242px`。这就是很多“明明写了 100%，却把父级撑破”的原因。

`border-box` 下，同样写 `width: 200px`，内容区会缩小，给 padding 和 border 让位。布局计算更接近“这个盒子最终占多宽”。

`margin` 始终加在盒子外面，两种盒模型都不把 margin 算进 `width`。百分比 padding、百分比 margin 都相对于包含块的宽度，垂直方向也是如此。

`box-sizing` 不继承的说法不准确：它本身不继承，但项目里通常这样写：

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

这样第三方组件如果自己改回 `content-box`，也不会悄悄影响全局计算。

**追问**

- `width: 100%` 再加 padding 为什么溢出：`content-box` 下 padding 额外加上去。
- `min-width` / `max-width` 算哪一段：同样受 `box-sizing` 影响。

## 3. 如何实现水平垂直居中？

**先答**

优先 Flex 或 Grid。父级不知道子元素宽高时，也可以绝对定位后用 `transform: translate(-50%, -50%)`。单行文本可用行高等于高度。

**深入**

Flex 居中依赖主轴和交叉轴：

```css
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

Grid 更短：`display: grid; place-items: center;`。这两种都要求父级有可计算的高度，否则垂直方向没有空间可居中。

绝对定位方案里，`top: 50%; left: 50%` 对齐的是子元素左上角，所以还要反向位移自身宽高的一半。`transform` 不触发大范围重排，适合弹层。

`margin: auto` 能在块级盒子水平居中，但垂直居中需要父级是 Flex/Grid，或绝对定位四边为 0 再加 `margin: auto`。

行内内容还可以用 `line-height`，但多行文本、替换元素不要靠这个，高度一变就会偏。

**追问**

- 子元素比父元素更高怎么办：居中后可能溢出，要决定是允许滚动还是改成顶部对齐。
- `transform` 居中的副作用：会创建新的层叠上下文，也可能让内部 `position: fixed` 改参照。

## 4. Flex 和 Grid 分别适合什么场景？

**先答**

Flex 做一维排列，适合导航、工具栏、一组按钮的对齐。Grid 同时管行和列，适合整页骨架和卡片墙。两者经常嵌套。

**深入**

Flex 的核心是“先按内容分配，再按剩余空间伸缩”。`flex: 1` 等价于 `flex: 1 1 0%` 的常见写法，表示可伸可缩，基准接近 0。默认 `min-width: auto`，子项内容很长时可能不肯缩小，把布局撑破，这时要给子项 `min-width: 0`。

Grid 先划轨道，再把项目放进去。`1fr` 分配的是剩余空间。`repeat(auto-fill, minmax(200px, 1fr))` 适合宽度变化的卡片墙。Grid 项目默认 `min-width: auto`，同样可能被长内容撑开。

选择时看约束来自哪一边：约束主要在一条轴上，用 Flex；行高、列宽要一起对齐，用 Grid。不要用 Flex 硬拼二维表格，换行后的对齐会很难控。

**例子**

```css
.page {
  display: grid;
  grid-template-columns: 220px 1fr;
  grid-template-rows: 56px 1fr;
}
.toolbar {
  display: flex;
  align-items: center;
  gap: 8px;
}
```

**追问**

- `space-between` 和 `gap`：前者把剩余空间放到项目之间，后者是固定间距，项目变少时表现不同。
- 为什么 Flex 子项文字不换行、把按钮挤出去：先查 `min-width: auto`，再查有没有给文本容器 `overflow`。

## 5. `position` 各取值有什么区别？

**先答**

`static` 按文档流。`relative` 相对自身偏移但仍占位。`absolute` 相对最近的非 `static` 祖先，脱离文档流。`fixed` 通常相对视口。`sticky` 在阈值前像 `relative`，之后像固定定位。

**深入**

绝对定位的参照不是“任意父元素”，而是最近的 positioned 祖先，也就是 `position` 不是 `static` 的祖先。找不到时，参照初始包含块。

`fixed` 多数时候相对视口。但祖先如果有 `transform`、`filter`、`perspective`、`will-change: transform`，或 `contain: paint`，固定定位会改成相对这个祖先。移动端键盘弹起时，视口变化也会让底部 `fixed` 按钮错位。

`sticky` 生效要同时满足：自己设置了 `top` / `bottom` 等阈值，祖先滚动容器没有把 overflow 裁成无法粘住的状态。祖先 `overflow: hidden` 是 sticky 失效的常见原因。

`relative` 常用来做定位参照，也用来微调位置。它不脱离文档流，原来的空间还在。

**追问**

- 弹层被裁切：查祖先有没有 `overflow: hidden`，以及层叠上下文是否把 `z-index` 关在局部。
- `z-index` 为什么不生效：`z-index` 只在定位元素或 Flex/Grid 子项等场景参与比较，而且只在同一个层叠上下文里比较。

## 6. 什么是 BFC？能解决什么问题？

**先答**

BFC 是一块独立的块级格式化区域，内部布局不影响外部。它可以包住浮动、隔开外边距合并，并避免文字环绕浮动。

**深入**

块级盒子默认在同一个格式化上下文里排列。触发 BFC 后，这个盒子内部重新成为独立环境。常见触发方式：

- `overflow` 不是 `visible`
- `display: flow-root`
- 浮动、绝对定位
- `display: inline-block`
- Flex / Grid 子项

父子外边距合并：父元素没有 border、padding，也没有形成 BFC 时，子元素的 `margin-top` 可能跑到父元素外面。给父级 `display: flow-root` 或一点 padding，就能把 margin 关在里面。

浮动元素脱离普通流，父元素高度可能塌成 0。父级形成 BFC 后会把浮动子元素的高度算进去。这是清除浮动的一种办法，另一种是专门的 clear 元素。

`overflow: hidden` 能触发 BFC，但会裁切溢出内容，还可能让 sticky 失效。只想创建 BFC 时，优先 `flow-root`。

**追问**

- BFC 和层叠上下文不是一回事：前者管布局，后者管谁画在谁上面。
- 两个相邻兄弟的 margin 合并：给其中一个包一层 BFC，或改用 padding / gap。

## 7. CSS 优先级怎么计算？

**先答**

先看是否 `!important`，再比选择器权重，最后比出现顺序。权重大致是：行内样式 > ID > 类、属性、伪类 > 标签、伪元素。工程上优先用类选择器。

**深入**

更准确的比较是三组数字：`(ID 数, 类/属性/伪类数, 标签/伪元素数)`。从左到右比，高位更大就赢。`#app .item` 是 `(1, 1, 0)`，`.list .item.active` 是 `(0, 3, 0)`，前者更大。

行内样式高于普通选择器。`!important` 会进入另一层比较：重要声明压过普通声明；都是重要声明时，再按同样的权重规则比。

下面这些不按普通选择器加权：

- `*`、组合器本身不加权重
- `:where()` 权重为 0
- `:is()`、`:not()` 取参数里最高的那份权重
- `:nth-child()` 算一个伪类

`@layer` 会再加一层：未分层的样式通常高于分层样式；同一层里再比权重。继承来的值没有选择器权重，只有在没有任何规则命中时才用到。

工程上少用 ID 和 `!important`，是为了让覆盖关系可预期。组件样式用单一类名，状态用额外类名叠加。

**追问**

- 两个类选择器谁生效：权重相同看谁后出现，还要看是否在同一个 cascade layer。
- 为什么改了样式没效果：先查选择器有没有写错、有没有被更高权重或后加载的文件盖掉，再查是不是写到了未生效的媒体查询里。

## 8. 伪类和伪元素有什么区别？

**先答**

伪类描述元素的状态或位置，例如 `:hover`、`:focus`、`:nth-child()`。伪元素选出元素的某一部分，或生成额外的装饰盒子，例如 `::before`、`::after`、`::placeholder`。

**深入**

伪类不会创造新节点。`:nth-child(2)` 选中的是父元素的第 2 个子元素；`:nth-of-type(2)` 选中的是同类型标签里的第 2 个。两者在中间夹了别的标签时结果不同。

伪元素在 CSS 里写成双冒号。`::before` 和 `::after` 必须有 `content`，哪怕是 `content: ""`，否则不会生成。它们默认是行内盒子，做装饰时常常再设 `display`。生成内容和真实 DOM 文本不同，读屏和复制行为要单独评估，重要信息不要只放在伪元素里。

`:focus-visible` 适合做键盘焦点样式，避免鼠标点击也出现很重的描边。`:disabled`、`:checked`、`:invalid` 适合表单状态。

**追问**

- `::first-line` 能改哪些属性：主要是字体、颜色等，不能随意改布局。
- 为什么 `::before` 不显示：先查有没有 `content`，再查宽高、定位和父级是否裁切。

## 9. 如何做移动端适配？

**先答**

先设置正确的 viewport，再用 Flex / Grid 和相对单位做布局。需要按设计稿缩放时，再用 `rem`、`vw` 或构建插件。真机上还要处理 1px 边框、安全区和点击热区。

**深入**

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

没有这句，移动浏览器会按较宽的布局视口缩小页面，字会显得很小。

适配不是把整页按屏幕宽度等比缩放就结束。文字有最小可读尺寸，按钮要有足够热区，常见建议不小于 44px 左右。`rem` 方案通常把根字体和屏幕宽度挂钩，但桌面宽屏要设上限，否则字会过大。`vw` 适合少量和视口强相关的尺寸，大面积用 `vw` 做字体时，缩放浏览器会让文字剧烈变化。

1px 边框在高清屏上会显得粗，可以用伪元素缩放，或 `0.5px` 在支持的设备上使用，并准备回退。刘海屏用：

```css
padding-bottom: env(safe-area-inset-bottom);
```

同时 viewport 要允许 `viewport-fit=cover`，安全区变量才会生效。

横竖屏、软键盘、微信内置浏览器的工具栏都会改变可视高度。底部固定栏不要只按 `100vh` 计算。

**追问**

- 为什么开发者工具正常、真机错位：查字体缩放、安全区、100vh 和点击延迟，不要只看模拟器宽度。
- 图片模糊：按设备像素比提供 2x 图，或用 `srcset`。

## 10. `display: none`、`visibility: hidden`、`opacity: 0` 有何不同？

**先答**

`display: none` 不渲染、不占位、不响应事件。`visibility: hidden` 看不见但仍占位，不响应事件。`opacity: 0` 看不见但仍占位，默认还能点到。

**深入**

`display: none` 会把元素及其子树从渲染树拿掉。再显示时要重新布局，频繁切换成本更高。它也不能做过渡。

`visibility: hidden` 的子元素如果自己设了 `visibility: visible`，仍然可以显示出来。事件方面，隐藏元素本身不接收指针事件。

`opacity: 0` 只是看不见，布局、点击、焦点都还在。做淡入淡出时常用它，但隐藏后若不能点，要加 `pointer-events: none`，并考虑 `aria-hidden` 或把可聚焦元素移出 Tab 顺序。

读屏和 SEO 的处理也不同。重要内容不要只靠透明隐藏。切换动画时，`opacity` 和 `transform` 更容易只走合成，不必每次重排。

**追问**

- 弹层关闭后还能 Tab 进去：除了视觉隐藏，还要把焦点移走，并避免隐藏节点继续可聚焦。
- `display: none` 和 `v-if`：前者多半还留在 DOM 里，后者在 Vue 里会销毁节点。

## 11. 什么是重排和重绘？如何减少？

**先答**

重排是几何信息变化后重新计算布局。重绘是外观变化后重新画像素，但不改布局。改宽高、字体、增删节点通常会重排；改颜色多半只重绘。动画优先用 `transform` 和 `opacity`。

**深入**

浏览器渲染大致是：样式计算、布局、绘制、合成。重排几乎总会带着后续重绘。读取 `offsetHeight`、`getBoundingClientRect()` 这类布局信息时，如果前面刚改过样式，浏览器可能被迫立刻同步布局，这叫强制同步布局。

循环里交替“读布局、写样式”最伤性能：

```js
// 不好：每次循环都可能强制布局
items.forEach((el) => {
  el.style.width = el.parentElement.offsetWidth + 'px';
});
```

更好的做法是先批量读，再批量写，或者直接用 CSS 布局让浏览器自己算。

`transform` 和 `opacity` 在满足条件时可以只更新合成层，跳过布局和整页重绘。但层太多会占内存，不要给所有元素都加 `will-change`。

减少重排的具体做法：用 class 一次切换多种样式；动画元素脱离文档流；避免在滚动回调里频繁改布局属性；长列表不要一次插入大量节点。

**追问**

- 重排一定比合成贵：是的，通常如此，但仍要用性能面板确认瓶颈，不要凭感觉优化。
- 为什么改 `left` 动画更卡：`left` 影响布局，`transform` 通常不影响周围元素的几何位置。

## 12. 如何实现常见的三栏布局？

**先答**

左右固定、中间自适应，现在优先 Grid 或 Flex。传统方案还有浮动加 margin、绝对定位，维护成本更高。

**深入**

Grid 写法最直接：

```css
.layout {
  display: grid;
  grid-template-columns: 200px 1fr 200px;
  min-height: 100vh;
}
```

Flex 写法：

```css
.layout { display: flex; }
.left, .right { width: 200px; flex: none; }
.main { flex: 1; min-width: 0; }
```

中间栏要加 `min-width: 0`，否则内部长内容可能把中间栏撑开，左右栏被挤出屏幕。

窄屏时用媒体查询改成单列，或让侧栏变成抽屉。不要在小屏继续硬留 200px 侧栏。

浮动方案里，左右先浮动，中间用 margin 留空。它依赖 DOM 顺序和清除浮动，内容高度不一致时更容易出问题。绝对定位方案要把中间栏的左右边距写死，侧栏宽度一变就要跟着改。

圣杯和双飞翼是浮动时代的中间栏优先方案，面试可以提一句历史背景，实际项目仍用 Flex / Grid。

**追问**

- 中间内容过长：页面整体滚动，还是中间栏内部滚动，要先定滚动容器。
- 左右栏高度不一致：Grid 默认同行拉伸；Flex 默认 `align-items: stretch`，也能拉齐。

## 13. DOCTYPE 的作用是什么？标准模式和怪异模式有什么区别？

**先答**

`DOCTYPE` 不是 HTML 标签，而是文档开头的文档类型声明，用来告诉浏览器按哪套规则解析。现代页面写 `<!DOCTYPE html>`，会进入标准模式。缺了它，或写成无法识别的旧声明，浏览器可能进入怪异模式，盒模型、百分比高度和部分布局行为都会和预期不一致。

**深入**

浏览器解析 HTML 时，会先看文档最前面有没有可识别的 `DOCTYPE`。HTML5 的写法很短，大小写不敏感。它出现在 `<html>` 之前；如果前面先出现了普通标签，声明就算失效。

`document.compatMode` 可以确认当前模式：标准模式是 `CSS1Compat`，怪异模式是 `BackCompat`。开发者工具里也能看到 Quirks Mode 提示。

标准模式按现行 CSS 规范计算布局。怪异模式是为兼容没有 `DOCTYPE` 的旧页面保留的：不少元素的 `width` / `height` 会按类似 `border-box` 的方式把 `padding` 和 `border` 算进去；百分比高度的参照、表格单元格里图片下方的空隙等，也会和标准模式不同。同一份 CSS，两种模式下量出来的盒子可能差一圈。

还有一种接近标准的有限怪异模式（limited-quirks），常见于部分旧的过渡型 `DOCTYPE`。它大体按标准模式走，但表格单元格里行内替换元素的行高等细节仍可能不同。新项目只写 HTML5 声明，不要靠这些历史模式。

`DOCTYPE` 必须出现在 `<html>` 之前。前面如果先输出了普通标签，声明就会失效。现代浏览器允许声明前有空白和注释；更早的 IE 对注释更挑剔。iframe 里的文档也要自己带声明，不能指望父页面替它声明。

**例子**

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8">
    <title>页面</title>
  </head>
  <body></body>
</html>
```

**追问**

- 页面已经写了 `box-sizing: border-box`，没有 `DOCTYPE` 还有问题吗：有。怪异模式不只改盒模型，百分比、表格和行内替换元素等也会偏。先保证标准模式，再谈全局 `border-box`。
- 怎么快速判断当前是不是怪异模式：看 `document.compatMode` 是否为 `BackCompat`，并检查文档开头是不是标准的 `<!DOCTYPE html>`。

## 14. meta viewport 里常见属性有哪些？

**先答**

移动端最常见的是 `<meta name="viewport" content="width=device-width, initial-scale=1">`。`width=device-width` 让布局视口等于设备宽度，`initial-scale=1` 设定初始缩放。全面屏还常加 `viewport-fit=cover`，安全区变量才会生效。一般不要写 `user-scalable=no` 或把 `maximum-scale` 锁成 1。

**深入**

没有这句 viewport 时，移动浏览器会按较宽的布局视口排版，再整体缩小到屏幕里，字会显得很小，点击区域也会跟着变。`width` 也可以写成具体像素，但响应式页面应使用 `device-width`。

其他常见键：

- `initial-scale`：初始缩放比，通常是 1
- `minimum-scale` / `maximum-scale`：允许的缩放范围
- `user-scalable`：是否允许用户缩放
- `viewport-fit`：`auto`、`contain`、`cover`。要铺满刘海屏并用 `env(safe-area-inset-*)` 时用 `cover`
- `interactive-widget`：软键盘弹出时视口怎么变，取值包括 `resizes-visual`、`resizes-content`、`overlays-content`。这是较新的能力，不能当成所有浏览器都支持

禁止缩放能暂时减少“点完输入框页面被放大”，但视力不好的用户会很难用，也不符合可访问性要求。输入框字体不小于 16px，往往比锁缩放更稳。

viewport 只决定布局视口和缩放，不会自动完成适配。后面仍要用弹性布局、相对单位，并处理 1px 线、安全区和真机高度。

**例子**

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

**追问**

- `width=device-width` 和 `initial-scale=1` 能不能只写一个：两者一起写最稳。只写缩放、不声明宽度时，部分浏览器的布局宽度仍可能不符合预期。
- 为什么不建议 `maximum-scale=1`：用户无法放大页面。需要防 iOS 输入框聚焦放大时，优先把表单字号做到 16px 以上。

## 15. 行内元素、块级元素、inline-block 有何不同？

**先答**

块级元素独占一行，可以设宽高。行内元素不独占一行，宽高通常由内容决定；非替换行内盒的 `width` / `height` 基本不起作用。`inline-block` 能设宽高，但仍跟文本一起排。`img` 是替换元素，即使默认是行内级，也可以设宽高。

**深入**

块级盒子在普通流里从上到下排，默认宽度吃满包含块。常见的有 `div`、`p`、`h1`、`section`。`display: flow-root` 也是块级，同时创建 BFC。

行内盒子跟文本一起排。对 `span`、`a`、`em` 这类非替换行内元素：

- `width`、`height` 基本无效
- 水平 `margin`、`padding` 有效
- 垂直 `margin` 不参与行盒高度计算；垂直 `padding`、`border` 能画出来，但不按块级方式撑开行高

`inline-block` 对外像行内，对内像块级，所以能设宽高和垂直边距。它按基线对齐，下方常留出空隙；相邻 `inline-block` 之间的空白符也会变成可见间隙。要消掉空隙，可以改父级字体策略、用 Flex，或改成块级布局，不要只靠负 margin 碰运气。

`img`、`video` 是替换元素，默认多为行内级，但可以设宽高，垂直边距也生效。多数表单控件在浏览器默认样式里是 `inline-block`。图片底部那条缝，常常是基线对齐留下的，给图片 `display: block` 或改 `vertical-align` 就能去掉。

现在做排列优先 Flex / Grid。理解这三类，是为了看懂旧代码、行内文字混排，以及为什么某个宽高“写了却没效果”。

**例子**

```html
<p>文字里夹一个 <span class="tag">标签</span> 和一张 <img src="icon.png" alt=""></p>
<div class="row">
  <div class="item">块级</div>
</div>
```

```css
.tag {
  display: inline-block;
  padding: 0 6px;
  vertical-align: middle;
}
.item {
  display: block;
  width: 200px;
}
```

**追问**

- 为什么 `span` 设了 `width: 100px` 没变化：非替换行内元素的宽高由内容决定。要固定尺寸，改成 `inline-block`、`block`，或放进 Flex / Grid。
- `inline-block` 之间为什么多出几像素：HTML 里的换行和空格会生成空白文本节点。去掉空白，或改用 Flex 的 `gap`。

## 16. img 的 alt、title、srcset 和 loading=lazy 分别做什么？

**先答**

`alt` 是替代文本：图裂了要能读，读屏也靠它。`title` 只是补充提示，不能代替 `alt`。`srcset` 配合 `sizes` 或密度描述，让浏览器按分辨率和显示宽度选图。`loading="lazy"` 让视口外的图晚点再下。首屏主图不要懒加载。

**深入**

信息图的 `alt` 要写出图片传达的内容。装饰图写空 `alt=""`，读屏会跳过。漏写 `alt` 时，部分读屏会改读文件名，体验更差。`title` 在桌面悬停时才容易出现，触屏和键盘用户经常看不到，重要信息不要只放在这里。

`srcset` 有两种常见写法。密度描述如 `a.jpg 1x, b.jpg 2x`，按设备像素比选。宽度描述如 `a.jpg 480w, b.jpg 960w`，必须再配 `sizes`，告诉浏览器这张图在布局里大概占多宽。没写 `sizes` 时，浏览器按 `100vw` 估算，手机也可能下到偏大的图。

艺术指导和格式回退用 `picture`：里面可以放多个 `source`，最后仍要有带 `alt` 的 `img`。`srcset` 只负责选资源，不负责裁切构图。

`loading="lazy"` 是原生懒加载。它适合长列表、文章配图。首屏 LCP 图、Logo、必须立刻出现的主视觉应保持默认立即加载，必要时再加 `fetchpriority="high"`。懒加载的图仍建议写宽高或 `aspect-ratio`，避免图到了才把布局顶开。

`srcset` 不能替代压缩和合适的文件格式。选对尺寸之后，再用 WebP、AVIF 或 JPEG 把体积压下来。

**例子**

```html
<!-- 文章配图，非首屏 -->
<img
  src="photo-800.jpg"
  srcset="photo-400.jpg 400w, photo-800.jpg 800w, photo-1600.jpg 1600w"
  sizes="(max-width: 600px) 100vw, 800px"
  alt="发布会现场"
  width="800"
  height="450"
  loading="lazy"
>
```

**追问**

- 装饰图标要不要写 `alt`：装饰图写 `alt=""`。如果图标本身就是按钮含义，要把含义写进按钮的可访问名称，而不是指望旁边再猜。
- 为什么加了 `srcset` 还是下了大图：先查有没有漏 `sizes`，再查 CSS 把图拉到了比预期更大的显示宽度。

## 17. iframe 有哪些使用注意点？

**先答**

iframe 能嵌入另一份文档，适合第三方页、支付页、文档预览，但有性能、安全和体验成本。必须用时，给它 `title`，按需加 `sandbox`、`allow`、`referrerpolicy`，并确认对方允许被嵌。自己的站点也要用响应头防止被恶意嵌套。

**深入**

每个 iframe 都是独立文档：多一次导航、多一套样式和脚本，还可能带上第三方 Cookie。能用接口和组件完成的，不必先上 iframe。真要嵌，可以给非首屏 iframe 加 `loading="lazy"`，并预留宽高，减少布局跳动。

`sandbox` 默认关掉脚本、表单、弹窗、顶层跳转等能力，再用令牌按需打开，例如 `allow-scripts`、`allow-forms`。不要同时打开 `allow-scripts` 和 `allow-same-origin`，除非你清楚后果：同源且允许脚本时，被嵌页面可能自己去掉沙箱。跨域嵌入更常见，这时同源脚本本来就碰不到父页面 DOM。

权限用 `allow` 控制，例如摄像头、全屏、剪贴板。只打开业务真正需要的能力。`referrerpolicy` 用来限制带出去的来源信息。

对方站点可以用 `X-Frame-Options` 或 CSP 的 `frame-ancestors` 拒绝被嵌。你这边如果发现 iframe 空白，先看是不是被这些头拦住，而不是先改宽高。反过来，自己的登录页、支付页也应禁止被陌生站点嵌套，降低点击劫持风险。

可访问性上，iframe 要有能说明用途的 `title`。内部文档的键盘焦点、滚动条和高度自适应都要单独处理；跨域时父页面读不到内部高度，不能假设一定能自动撑开。

**例子**

```html
<iframe
  src="https://example.com/preview"
  title="文档预览"
  sandbox="allow-scripts allow-forms"
  referrerpolicy="no-referrer"
  loading="lazy"
></iframe>
```

**追问**

- `sandbox` 空属性和不写有什么区别：不写就没有沙箱限制。写成 `sandbox` 且不给令牌，限制最严，脚本和表单默认都不能用。
- 为什么跨域 iframe 里的高度父页面拿不到：同源策略禁止读取跨域文档。只能靠对方 `postMessage` 报高度，或改成固定高度加内部滚动。

## 18. Canvas 和 SVG 怎么选？

**先答**

SVG 是矢量节点，适合图标、插画、地图和需要单独交互的图形，缩放清晰，也更容易做可访问性。Canvas 是像素画布，适合游戏、粒子、频繁重绘和节点特别多的场景。节点一多，SVG 的 DOM 成本会上去；Canvas 则要自己处理命中检测和读屏。

**深入**

SVG 里每个形状都是 DOM 节点，能绑事件、用 CSS 改颜色、用开发者工具检查。图标系统、流程图、可点击的行政区划，优先 SVG。放大不会糊。代价是节点成百上千后，样式计算和重绘都会变贵。

Canvas 用 JS 往一块位图上画。它不管场景图，画完就只剩像素。适合每帧都要重画的动画。要响应点击，得自己把坐标换算回图形。默认也没有语义，重要信息要在 Canvas 标签里写回退内容，或旁边提供等价文本。

分辨率上，Canvas 要按设备像素比放大后备存储，再把 CSS 尺寸设回布局大小，否则高清屏会糊。SVG 作为矢量，一般不用为 DPR 单独出多套。

两者可以一起用：页面骨架和图标用 SVG，中间一块高频可视化用 Canvas。不要为了“看起来更底层”把普通图标都改成 Canvas。

**例子**

```html
<!-- 可交互、可缩放的图形 -->
<svg viewBox="0 0 24 24" aria-hidden="true">
  <circle cx="12" cy="12" r="10"></circle>
</svg>

<!-- 高频绘制 -->
<canvas id="stage" width="800" height="400"></canvas>
```

**追问**

- SVG 当 `img` 引入和内联有何不同：`img` 引入时，外部 CSS 很难改内部颜色，脚本也碰不到内部节点。要换色或交互，用内联 SVG 或组件化 SVG。
- Canvas 动画卡顿先查什么：先查有没有按 DPR 适配、是不是每帧都在改无关 DOM，以及绘制区域是不是远大于可见区域。

## 19. ARIA 是什么？什么时候用？

**先答**

ARIA 是一组属性和角色，用来补充辅助技术能读到的语义。原生 HTML 能表达时，优先用原生标签。只有自定义下拉、选项卡、弹层这类组件，才需要 `role`、`aria-expanded`、`aria-controls` 等。写错的 ARIA 比不写更糟。

**深入**

屏幕阅读器看的是可访问性树，不是视觉样式。`button`、`a`、`nav`、`label` 会自动带上角色和状态。把可点击区域做成 `div`，再补 `role="button"` 和键盘事件，等于把浏览器已经做好的事重做一遍，还容易漏。

ARIA 常见用途是同步状态：折叠面板是否展开用 `aria-expanded`；输入错误用 `aria-invalid`；弹层标题用 `aria-labelledby`；动态插入的提示用 `aria-live`。图标按钮没有可见文字时，要用 `aria-label` 或 `aria-labelledby` 给出名称。

几条硬边界：

- 能用原生元素就不要先上 ARIA
- 不要改原生语义去迁就样式，例如给 `h1` 加 `role="button"`
- 可交互控件必须能键盘操作，ARIA 不负责自动补键盘行为
- 状态要和真实 UI 同步，展开了却仍写 `aria-expanded="false"`，读屏会读错
- `aria-hidden="true"` 会把节点从可访问树拿掉，里面不能再留可聚焦控件

`tabindex` 常和 ARIA 一起出现：`0` 进入正常 Tab 顺序，`-1` 允许脚本聚焦但不进 Tab 顺序。正数会打乱顺序，尽量不用。

**例子**

```html
<button type="button" aria-expanded="false" aria-controls="panel">
  筛选
</button>
<div id="panel" hidden>筛选条件</div>
```

**追问**

- 为什么不要给所有 `div` 都加 `role`：多余角色会干扰读屏的默认导航。没有交互、也没有地标含义的容器，保持普通 `div` 即可。
- 弹层打开后焦点怎么处理：把焦点移进弹层，限制 Tab 在弹层内循环；关闭后把焦点还回打开它的按钮。

## 20. em、rem、px、vw 怎么选？

**先答**

`px` 是 CSS 像素，适合边框、阴影和确实不该跟着字号变的尺寸。`rem` 相对根元素字体，适合字号和页面级间距。`em` 相对当前元素字体，适合跟字号走的内边距。`vw` 相对视口宽度，适合少量和屏幕强相关的尺寸，不适合大面积拿来做正文字号。

**深入**

`px` 直观，设计稿也常按像素标注。它不随用户改浏览器默认字号自动放大。正文和主要间距如果全锁死 `px`，用户放大字体时，布局更容易挤在一起。边框 1px、图标 16px 这类细节继续用 `px` 没问题。

`rem` 看的是 `html` 的字体大小。根字体保持默认或只做有上限的调整，用户改默认字号时，整页更容易一起缩放。组件内部如果层层用 `em`，字号和内边距会叠乘，后面很难算。`em` 更适合“这个按钮的左右留白跟自己的字号走”。

`vw` 的 1 单位等于布局视口宽度的 1%。它能做流体标题，但窗口一拉，字号变化会很猛。更稳的写法是用 `clamp()` 设上下限，例如 `clamp(16px, 2.5vw, 20px)`。`100vw` 在桌面还可能把滚动条宽度算进去，造成横向溢出。

移动端适配里，`rem` 方案常把根字体和屏幕宽度挂钩，宽屏必须封顶。正文优先保证可读，不要为了“铺满设计稿”把字缩得过小。行高继续用无单位数字，让它跟着当前字号走。

**例子**

```css
html {
  font-size: 100%;
}
body {
  font-size: 1rem;
  line-height: 1.5;
}
h1 {
  font-size: clamp(1.5rem, 2vw + 1rem, 2.25rem);
}
.button {
  padding: 0.5em 1em;
  border: 1px solid currentColor;
}
```

**追问**

- 为什么组件内边距有时用 `em`：字号变大时，内边距一起变，按钮不会显得字大、框却没跟上。
- `rem` 适配为什么宽屏要封顶：根字体如果一直跟屏幕变宽，平板和桌面上字会过大。到某个宽度后应停止继续放大。

## 21. 什么是外边距合并？

**先答**

外边距合并是普通流里，垂直方向相邻的 `margin` 合成一个，而不是相加。常见于相邻兄弟、没有隔开的父子，以及空块自己的上下边距。水平边距不会这样合并。Flex、Grid、浮动、绝对定位和形成了 BFC 的盒子，通常不参与这种合并。

**深入**

两个都是正边距时，合并结果取较大值。一个标题 `margin-bottom: 24px`，下一个段落 `margin-top: 16px`，中间空隙是 24px，不是 40px。一正一负时，用正值加上负值。两个都是负值时，取更负的那个。

父子合并发生在父级没有 `border`、`padding`，也没有形成 BFC，并且父子之间没有行内内容隔开时。子元素的 `margin-top` 会“跑”到父元素外面，看起来像父级自己往下掉。给父级一点 `padding`、`border`，或 `display: flow-root`，就能隔开。

空块如果自身没有 `padding`、`border`、高度和内容，它的上下边距也可能互相合并，高度看起来是 0，空隙却按合并后的边距出现。

BFC 的典型作用之一就是隔开这类合并。但 `overflow: hidden` 虽然能触发 BFC，也可能裁切内容和让 sticky 失效。只想隔开边距时，优先 `flow-root`，或直接改用 `padding`、`gap`。

Flex 和 Grid 的子项边距不合并。所以现代布局里，列表间距更常交给 `gap`，少依赖相邻块的垂直 `margin`。

**例子**

```css
h2 { margin-bottom: 24px; }
p { margin-top: 16px; } /* 中间实际空隙是 24px，不是 40px */

.parent {
  display: flow-root; /* 避免子元素 margin-top 跑到父级外面 */
}
```

**追问**

- 为什么两个卡片中间空隙比设计稿小：先查是不是垂直 margin 合并了。需要固定间距时，改用父级 `gap` 或只给一侧写 margin。
- 水平方向会不会合并：普通水平书写模式下，左右 margin 不合并。合并谈的是块轴方向，也就是常见页面里的上下边距。

## 22. 什么是层叠上下文？z-index 为什么有时不生效？

**先答**

层叠上下文是一块独立的绘制层级环境。元素先在自己的上下文里比上下，再作为一个整体和外面比。`z-index` 只在定位元素、Flex / Grid 子项等场景参与比较，而且只在同一个层叠上下文里有效。父级如果已经创建了更低的上下文，子级把 `z-index` 加到再大，也盖不住外面更高的层。

**深入**

页面默认有一个根层叠上下文。下面这些情况会再创建新的：

- 定位元素且 `z-index` 不是 `auto`
- `position: fixed` 或 `sticky`
- Flex / Grid 子项且 `z-index` 不是 `auto`
- `opacity` 小于 1
- `transform`、`filter`、`perspective`、`clip-path`、`mask` 不是默认值
- `isolation: isolate`
- `mix-blend-mode` 不是 `normal`
- `will-change` 指向上述会创建上下文的属性
- `contain: paint` 等包含属性

`z-index` 不生效，常见不是数字不够大，而是比较对象错了。一个弹层 `z-index: 9999`，如果它的祖先因为 `transform` 或 `opacity: 0.99` 建了上下文，而这层祖先又被旁边 `z-index: 1` 的元素盖住，弹层仍然出不去。

`position: static` 的普通块，写了 `z-index` 通常也没用。要让它参与层级比较，需要定位，或者让它成为 Flex / Grid 子项。同一上下文里，`z-index` 相同则看文档顺序，后来的在上面。

BFC 和层叠上下文不是一回事。前者管布局，后者管谁画在谁上面。一个元素可以只创建其中一种，也可以两种都有。

**例子**

```css
.modal-parent {
  transform: translateZ(0); /* 创建层叠上下文，内部 z-index 出不去 */
}
.modal {
  position: fixed;
  z-index: 9999;
}
.sidebar {
  position: relative;
  z-index: 1; /* 可能把整个 modal-parent 盖住 */
}
```

**追问**

- 弹窗被挡住时先查什么：先查祖先有没有 `transform`、`filter`、`opacity` 小于 1，以及这些祖先自己的层级，而不是先把数字改成更大。
- 为什么有时把弹层挂到 `body` 就好了：挂到 `body` 后，它离开了原来那个把层级关住的祖先上下文。

## 23. `flex: 1` 代表什么？

**先答**

`flex` 是 `flex-grow`、`flex-shrink`、`flex-basis` 的简写。规范里 `flex: 1` 展开为 `flex: 1 1 0`，工程上常记成 `1 1 0%`，表示可伸可缩，分配剩余空间时基准接近 0。默认的 `min-width: auto` 会让长内容不肯缩小，这时要给子项 `min-width: 0`。

**深入**

三个子属性分别管：剩余空间怎么分、空间不够怎么缩、伸缩前的基准尺寸。常见简写：

- `flex: none` 等于 `0 0 auto`，不伸不缩，按自身尺寸
- `flex: auto` 等于 `1 1 auto`，可伸可缩，基准看内容或已设宽高
- `flex: 1` 等于 `1 1 0`，可伸可缩，基准按 0 来分剩余空间。主轴尺寸确定时，`0` 和 `0%` 效果接近
- 默认值是 `0 1 auto`，不主动伸，但允许缩

所以 `flex: 1` 和 `flex: auto` 不一样。前者更接近“几列均分剩余空间”，后者会先照顾内容本身的宽度。两列都写 `flex: 1`，内容多少不同，最终宽度仍通常接近均分。

Flex 子项默认 `min-width: auto`。主轴是横向时，这个最小值往往按内容的最小宽度算。里面如果有很长的不换行文本、表格或图片，子项可能不肯缩到比内容更窄，把整行撑破。给中间栏 `min-width: 0`，并让文本容器自己省略或换行，是常见补法。交叉轴方向对应的是 `min-height: auto`。

只写 `flex-grow: 1`、不改 shrink 和 basis，行为和 `flex: 1` 也不同。面试时要把简写展开，并说明基准是 0 还是 `auto`。

**例子**

```css
.layout { display: flex; }
.side { width: 200px; flex: none; }
.main { flex: 1; min-width: 0; }
```

**追问**

- 为什么两列都写了 `flex: 1` 还是不一样宽：先看有没有同时写死 `width`，再看是不是用了 `flex: auto`，以及 `min-width: auto` 有没有被长内容卡住。
- `flex: 1` 和 `width: 100%` 怎么选：在 Flex 行里占满剩余空间用 `flex: 1`。`width: 100%` 是相对包含块，不一定等于“吃掉剩下的空位”。

## 24. CSS 变量有什么好处？

**先答**

CSS 变量就是自定义属性，用来集中管理颜色、间距、字体这些会重复出现的值。它会继承，能在媒体查询、主题类名和 JS 里改，换肤时改几个变量就够。它不是预处理器变量：预处理器变量在构建时就被替换掉，运行时改不了。

**深入**

写法是 `--name: value`，使用时写 `var(--name)`。可以给回退值：`var(--gap, 8px)`。变量名区分大小写。

继承是它适合做主题的原因。在 `:root` 或某个容器上改变量，内部用到这个变量的属性会一起更新。组件也可以只覆盖自己那一层的变量，不必复制整份选择器。

运行时能力包括：

- 用类名或 `data-theme` 切换主题
- 用 JS 的 `style.setProperty('--color', value)` 改值
- 在 `@media` 或容器查询里给同一变量赋不同值

也有边界。`var()` 不能用在属性名上。媒体查询条件里目前不能直接写 `var()`，断点数字还是要写成具体值。变量值如果对当前属性不合法，整条声明会在计算值阶段失效，这时回退值不一定还能救回来。需要类型检查和过渡动画时，可以用 `@property` 注册。

变量不自动等于设计令牌系统，但很适合当令牌的落地方式。颜色、间距、圆角、阴影分层命名，比在业务选择器里散落具体色值更好维护。

**例子**

```css
:root {
  --color-text: #1f2328;
  --color-bg: #ffffff;
  --space-2: 8px;
}
[data-theme="dark"] {
  --color-text: #e6edf3;
  --color-bg: #0d1117;
}
body {
  color: var(--color-text);
  background: var(--color-bg);
  padding: var(--space-2);
}
```

**追问**

- CSS 变量和 Sass 变量怎么选：构建期常量、循环生成选择器，Sass 更合适。主题切换、组件级覆盖、运行时改值，用 CSS 变量。
- 改变量为什么有的属性没跟着变：先查变量有没有被更近的祖先覆盖，再查属性值是否合法，以及选择器有没有真正用到 `var()`。

## 25. 如何实现单行和多行文本省略？

**先答**

单行省略要同时有宽度限制、`overflow: hidden`、`white-space: nowrap` 和 `text-overflow: ellipsis`。多行常用 `line-clamp`，或兼容写法 `-webkit-line-clamp` 配合 `-webkit-box`。父级在 Flex 里还常常要 `min-width: 0`。省略后仍应能看到全文，例如详情页或展开，不要只靠 `title`。

**深入**

单行三件套缺一不可。没有宽度约束，文本会一直撑开，谈不上溢出。`text-overflow` 只负责怎么显示溢出标记，真正裁切靠 `overflow`。表格单元格里还常要 `table-layout: fixed`，否则列宽被内容撑开，省略不会出现。

Flex / Grid 子项默认最小尺寸可能按内容计算，单行不换行的长文本会把容器撑破。给文本所在子项 `min-width: 0`，省略才会发生。

多行的现代写法是：

```css
.clamp {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  overflow: hidden;
}
```

当前主流浏览器已支持标准 `line-clamp`，但生产里仍常见同时保留 `-webkit-line-clamp` 这套兼容写法。多行省略依赖固定行数和裁切，容器高度最好不要再写死成和行数冲突的值。

省略只解决“显示不下”。标题、商品名、通知这类关键信息，不能只剩省略号。可以保留完整文本在可访问名称里，或提供展开。不要用省略去掩盖布局已经被撑破的问题。

**例子**

```css
.single {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.multi {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  line-clamp: 3;
  overflow: hidden;
}
```

**追问**

- 单行省略写了却不出现：先查元素有没有确定宽度，再查 Flex 子项是不是缺 `min-width: 0`。
- 多行省略在旧环境不生效怎么办：保留 `-webkit-line-clamp` 兼容写法，并在目标浏览器验证。不要假设只写一个 `line-clamp` 到处都一样。

## 26. sticky 失效、fixed 定位异常常见原因有哪些？

**先答**

`sticky` 要自己设 `top`、`bottom` 这类阈值，并且祖先不能把它粘在错误的滚动容器里。祖先 `overflow` 为 `hidden`、`auto`、`scroll`，父级高度不够，或没写阈值，都是失效常见原因。`fixed` 通常相对视口，但祖先有 `transform`、`filter`、`backdrop-filter`、`perspective`、`will-change: transform`、`contain: paint` 时，会改成相对这个祖先。

**深入**

`sticky` 在到达阈值前留在文档流里，到达后才粘住。它不会自己创造滚动，必须能找到那个真正滚动的祖先。下面几种情况最常见：

- 没写 `top` / `bottom` / `left` / `right`，没有粘住的位置
- 某个祖先 `overflow` 是 `hidden`、`auto` 或 `scroll`，sticky 被限制在这个祖先形成的滚动容器里。祖先自己如果不滚，看起来就像完全没粘住。`overflow: clip` 也会裁切，表现要单独验证
- 父级高度和 sticky 元素差不多，没有可滑动的距离
- 自己或祖先被裁切，或者表格布局里的特殊结构
- 把 sticky 用在错误的滚动层：页面在滚，阈值却相对另一个容器

`fixed` 错位时，先查祖先，而不是先改 `z-index`。带 `transform` 的轮播容器、加了 `filter` 的父级、为了动画加的 `will-change: transform`，都会让固定定位改参照。这时全屏遮罩会跟着那个祖先走，而不是跟着窗口走。处理办法是去掉祖先上这些属性，或把弹层挂到 `body`。

移动端还有视口问题。地址栏伸缩、软键盘弹起、底部安全区，都会让“贴底的 fixed 按钮”看起来漂了。底部栏不要只按 `100vh` 计算，还要加上 `env(safe-area-inset-bottom)`。

弹层被裁切时，再查祖先 `overflow: hidden`，以及层叠上下文有没有把层级关在局部。

**追问**

- sticky 在页面滚动时完全不动：先看自己有没有 `top`，再从父级一路往上查 `overflow`，确认真正的滚动容器是谁。
- 为什么加了 `transform: translateZ(0)` 后，里面的 fixed 遮罩跟着卡片跑：这个 transform 让该祖先成为 fixed 的包含块。遮罩应移出该祖先。

## 27. 如何实现 1px 细线？安全区怎么处理？

**先答**

高清屏上 1 个 CSS 像素往往对应多个设备像素，直接写 `1px` 边框会显得偏粗。常见做法是伪元素画线再 `scaleY(0.5)`，或在支持的设备上用 `0.5px` 并准备回退。安全区用 `env(safe-area-inset-*)`，同时 viewport 要带 `viewport-fit=cover`。

**深入**

CSS 像素不是设备像素。`devicePixelRatio` 为 2 或 3 时，设计师说的“1 物理像素细线”，对应的是 `0.5px` 或约 `0.33px`。部分浏览器能画出 `0.5px` 边框，部分会四舍五入。所以移动端列表分割线要在真机看，不要只信桌面模拟器。

伪元素缩放的思路是：先画一条 1px 的线，再在垂直或水平方向缩到一半，并用伪元素定位贴边。父级通常要 `position: relative`。这种办法兼容性更稳，但要注意缩放原点，以及父级有没有 `overflow: hidden` 把线裁掉。

也可以用 `box-shadow`、`linear-gradient` 做 1 设备像素线。无论哪种，颜色对比要够，暗色主题里线太淡会看不见。

安全区处理的是刘海、圆角和底部横条，不是细线本身。全面屏上，底部按钮、吸底导航、全屏弹层要避开系统区域：

```css
.bar {
  padding-bottom: calc(12px + env(safe-area-inset-bottom, 0px));
}
```

`env()` 在不支持时整条声明可能失效，所以先写普通 padding，再写带 `env()` 的覆盖。没有 `viewport-fit=cover` 时，这些 inset 变量常常是 0，加了也像没加。横屏时左右 inset 也可能不为 0。

**例子**

```css
.hairline {
  position: relative;
}
.hairline::after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 1px;
  background: #e5e7eb;
  transform: scaleY(0.5);
  transform-origin: 0 100%;
}

.bottom-bar {
  padding-bottom: 12px;
  padding-bottom: calc(12px + env(safe-area-inset-bottom, 0px));
}
```

**追问**

- 为什么模拟器里 1px 正常、真机偏粗：模拟器不一定按真机 DPR 渲染细线。以真机和实际 DPR 为准。
- 安全区变量一直是 0：先查 viewport 有没有 `viewport-fit=cover`，再查是不是在不支持这些变量的环境，以及有没有写回退 padding。

## 28. 百分比高度为什么有时不生效？`min-height: 100vh` 在移动端有什么坑？

**先答**

百分比高度相对包含块的高度计算。父级高度由内容撑开、没有明确高度时，子级 `height: 100%` 往往会失效。这时更常用 Flex / Grid 把剩余高度分下去。`100vh` 在移动端通常按大视口计算，地址栏收起展开时，底部内容可能被挡住或突然空出一截。能用时优先 `100dvh`，并继续处理安全区。

**深入**

包含块高度如果是 `auto`，子元素的百分比高度通常算不出来，结果表现得像 `auto`。所以只给内部盒子写 `height: 100%`，父级却没写高度，看起来就像没生效。常见补法是让 `html`、`body` 和中间层都有明确高度，或根本不用百分比，改成：

```css
.page {
  min-height: 100dvh;
  display: flex;
  flex-direction: column;
}
.main {
  flex: 1;
  min-height: 0;
}
```

`min-height: 100%` 同样要求父级有明确高度。父级只写了 `min-height`、没有 `height` 时，子级百分比高度仍可能失败。

`vh` 相对视口高度。移动浏览器的地址栏、底部工具栏会让可见区域变化。当前主流浏览器里，`vh` 多半等于大视口 `lvh`，按地址栏收起后的较大高度算。页面按 `100vh` 铺满时，地址栏还在，底部按钮就可能被挡住；地址栏收起后，又可能多出一截空白。

更合适的单位：

- `svh`：小视口，地址栏展开时的可见高度
- `lvh`：大视口，地址栏收起后的高度
- `dvh`：动态视口，跟随当前可见高度变化

全屏首屏可用 `min-height: 100dvh`。旧环境要保留 `100vh` 回退。底部固定栏还要加安全区，不能只改视口单位。`100vw` 在桌面还可能引出横向滚动条，全屏宽度更稳的是 `100%`。

**追问**

- 为什么 `html, body { height: 100%; }` 之后子级百分比才生效：百分比要一层层有明确高度。只给深层子元素写 100%，中间任何一层高度是 auto，都会断掉。
- `100dvh` 有没有代价：地址栏伸缩时高度会跟着变，页面可能轻微跳动。需要稳定首屏时，可以评估 `svh`，或只让背景铺满，不把关键按钮钉在 `vh` 底部。

## 29. 字体加载的 FOIT 和 FOUT 是什么？

**先答**

FOIT 是字体还没到时文字先隐身，到了再突然出现。FOUT 是先用后备字体把字显示出来，目标字体到了再换。可以用 `font-display` 控制这段策略。正文更常接受短暂的 FOUT，避免首屏长时间空白。

**深入**

网页字体是额外资源。`@font-face` 声明后，浏览器要下载字体文件，才会用它绘制对应文字。这段等待里，不同策略表现不同：

- FOIT：Flash of Invisible Text，看不见字
- FOUT：Flash of Unstyled Text，先看到后备字体
- 还有 FOFT：Flash of Faux Text，真字体未到时先用合成的粗体、斜体顶上

`font-display` 常用值：

- `auto`：交给浏览器，常见表现接近先短暂停一下再换
- `block`：短暂阻塞，更容易出现 FOIT
- `swap`：立刻用后备字体，到了再换，典型 FOUT
- `fallback`：极短阻塞后用后备字体；如果目标字体来得太晚，就不再换，减少中途跳动
- `optional`：网络差时可以干脆不用目标字体

换字体时字宽、行高往往不同，可能造成布局偏移。后备字体应尽量接近目标字体，必要时用 `size-adjust`、`ascent-override` 这类描述把度量拉近。关键字体可以 `preload`，但不要把所有字重都预加载。中文字体文件很大，更要做子集，只加载页面真正用到的字形。

`font-family` 列表末尾一定要有系统后备字体。目标字体失败时，页面仍应可读。

**例子**

```css
@font-face {
  font-family: "Brand Sans";
  src: url("/fonts/brand-sans.woff2") format("woff2");
  font-display: swap;
}
body {
  font-family: "Brand Sans", "PingFang SC", "Microsoft YaHei", sans-serif;
}
```

**追问**

- 为什么设了 `swap` 还会闪一下：字体到达后仍会从后备字体换成目标字体。要减少闪动，就让两者度量更接近，或对非关键文字改用 `optional`。
- 中文站为什么更要谨慎用自定义字体：完整中文字库体积大，下载期间更容易出现长时间 FOIT 或明显回流。优先子集化和系统字体。

## 30. container query 和 media query 有何不同？

**先答**

媒体查询看的是视口、系统偏好这类环境条件。容器查询看的是某个祖先容器的尺寸。同一个卡片放进窄侧栏或宽主栏时，按容器宽度切换布局更准确。用之前要先把祖先声明成查询容器，例如 `container-type: inline-size`。

**深入**

`@media (max-width: 600px)` 只知道屏幕窄了，不知道这个组件此刻被放在多宽的槽里。组件复用时，侧栏里的卡片即使在宽屏，也可能只有 280px。这时继续按视口断点，布局会错。

容器查询的基本写法：

```css
.card-slot {
  container-type: inline-size;
  container-name: card;
}
@container card (min-width: 400px) {
  .card { display: grid; grid-template-columns: 160px 1fr; }
}
```

`container-type: inline-size` 只按行内方向尺寸查询，这是最常用的。`size` 会同时看宽和高，对容器自身尺寸约束更强。查询的是祖先容器，不是元素自己；想根据卡片宽度改卡片内部，要把卡片外面包一层容器，或让合适的祖先成为容器。

媒体查询仍然必要：整页骨架、打印、`prefers-color-scheme`、`prefers-reduced-motion` 这些是环境问题，不是某个盒子的宽度问题。两者常一起用：页面级用媒体查询，组件内部用容器查询。

容器查询要求容器在被查询的方向上有可确定尺寸。如果容器宽度反过来依赖内部内容，查询就失去依据。当前主流浏览器已支持尺寸容器查询；样式查询支持面更窄，不要默认所有环境都能用。

**追问**

- 写了 `@container` 却从不生效：先查祖先有没有 `container-type`，再查查询的名字和宽度条件是否对得上。
- 能不能查询元素自己的宽度：尺寸容器查询看的是祖先容器。要让组件“根据自己宽度变化”，给组件根节点或它的包裹层设为容器。

## 31. 如何隐藏元素但仍保留可访问性？

**先答**

如果只是视觉上藏起来，读屏仍要读到，就不能用 `display: none`、`visibility: hidden` 或 `aria-hidden="true"`。常用视觉隐藏：把元素裁成几乎看不见，但仍留在可访问树里。跳到主要内容这类链接，还应在获得焦点时重新显示出来。

**深入**

先分清三种需求：

- 所有人都不应感知：用 `display: none`，或从 DOM 移除
- 看得见，但不该被读屏读：装饰图空 `alt`，或装饰节点 `aria-hidden="true"`
- 看不见，但读屏和键盘仍要能用：视觉隐藏

视觉隐藏的可靠写法是把盒子缩到 1px、裁切、绝对定位移出，并避免撑出滚动条：

```css
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}
```

`opacity: 0` 只是透明，元素还占位，默认还能点到、还能 Tab 进去，不适合当“隐藏但仍给读屏”的方案。`text-indent: -9999px` 是旧办法，容易引出横向滚动，也不如裁切方案稳。

“跳到主要内容”在页面顶部视觉隐藏，用户按 Tab 获得焦点时应显示出来，否则键盘用户不知道焦点去了哪里。可聚焦元素如果被视觉隐藏，焦点样式也要能看见。

反过来，弹层关闭后如果只是透明或移出屏幕，却还能 Tab 进去，这是另一种错误。那时要真正不可聚焦，而不是只做视觉隐藏。

**追问**

- 为什么 `display: none` 不能用来藏“仅供读屏”的说明：它通常会把节点从渲染和可访问树一起拿掉，读屏也读不到。
- 图标按钮没有文字怎么办：不要把按钮藏掉。给按钮提供 `aria-label`，图标本身可以 `aria-hidden="true"`。

## 32. 如何做一套暗色主题？

**先答**

用 CSS 变量集中管理颜色，再按系统偏好或用户选择切换变量值。不要把暗色做成简单反相。文字对比度、分割线、阴影、图片和表单控件都要单独检查。可以用 `color-scheme` 让原生控件和滚动条跟上主题。

**深入**

先把颜色收成语义变量，例如背景、正文、次要文字、边框、主色、危险色，而不是在业务里写死 `#fff`、`#000`。切换主题时只改变量：

```css
:root {
  color-scheme: light;
  --bg: #ffffff;
  --text: #1f2328;
  --muted: #656d76;
  --border: #d0d7de;
}
@media (prefers-color-scheme: dark) {
  :root {
    color-scheme: dark;
    --bg: #0d1117;
    --text: #e6edf3;
    --muted: #9198a1;
    --border: #30363d;
  }
}
```

如果产品还提供手动开关，用 `data-theme` 或类名覆盖系统偏好，并把选择记下来。为了避免先闪一下亮色，可以在首屏尽早根据存储值给 `html` 打上主题标记。

暗色不是把亮色反过来。纯黑背景配纯白字有时刺眼；阴影在暗底上会消失，边界更常靠表面层级和细边框。图片里的深色 Logo、透明 PNG、图表配色都要有暗色资源或滤镜策略。代码高亮、地图、第三方 iframe 也可能仍是亮色，要单独处理。

对比度要按正文、次要文字、禁用态分别看，不能只保证标题能看清。焦点环在暗底上也要足够明显。`prefers-color-scheme` 只反映系统偏好，用户手动选择应能覆盖它。

**追问**

- 为什么不直接 `filter: invert(1)`：反相会把图片、视频、品牌色一起翻掉，对比和语义都会乱。主题应改颜色变量，而不是整页反色。
- 原生 `input`、滚动条还是亮色怎么办：在根节点设 `color-scheme: dark` 或 `light dark`，让浏览器按主题绘制原生控件。

## 33. link 和 @import 引入 CSS 有什么区别？

**先答**

`link` 是 HTML 标签，解析到就能开始下载，多个样式表可以并行。`@import` 写在 CSS 里，要等这份 CSS 下载并解析到该语句后，才去拉下一份，容易把渲染往后推。页面主样式用 `link`。`@import` 只适合样式内部的次要拆分，而且必须写在其他规则前面。

**深入**

浏览器构建渲染树时，CSS 会阻塞首次渲染。`link rel="stylesheet"` 出现在 HTML 里，预加载扫描器通常能较早发现它。多个 `link` 可以同时下载，谁先到谁先参与后续流程。

`@import url("more.css");` 藏在样式表内部。浏览器必须先拿到外层 CSS，才知道还有下一份，形成串行等待。即使 HTTP/2 能多路复用，这份发现延迟仍在。首屏关键样式不要靠 `@import` 串起来。

其他差别：

- `@import` 要放在样式表靠前位置，前面通常只能有 `@charset`、`@layer` 这类语句
- `link` 可以写 `media`、`disabled`，也方便做预加载、按需启用
- JS 可以动态插入 `link`，操作 `@import` 不方便
- 两者最终都进入 CSS 层叠。谁覆盖谁，仍看层级、权重和顺序，不看“是 link 还是 import”这个名字本身

HTML 里引入样式表用 `<link rel="stylesheet">`。如果只是想提前拿到字体或关键 CSS，用对应的 `preload`，这和 `@import` 不是一回事。

**例子**

```html
<link rel="stylesheet" href="/css/reset.css">
<link rel="stylesheet" href="/css/app.css">
```

```css
/* 不推荐作为首屏主路径 */
@import url("/css/legacy.css");
```

**追问**

- 开发时用 `@import` 拆文件可以吗：构建阶段可以拆，上线前最好合成或改成 `link`，避免线上串行加载。
- 为什么样式已经返回了，页面还是晚一点才有样式：查是不是主 CSS 里又 `@import` 了下一份，渲染要等后续文件。

## 34. reset、normalize、BEM、CSS Modules 分别解决什么？

**先答**

reset 和 normalize 处理的是浏览器默认样式：前者倾向清零，后者倾向保留有用默认并抹平差异。BEM 是类名约定，用块、元素、修饰符降低选择器嵌套和权重战争。CSS Modules 在构建时把类名变成局部唯一值，解决全局污染。它们不在同一层，常常一起用。

**深入**

浏览器会给 `h1`、`p`、`ul`、`button` 带默认边距、字体和外观。reset 的思路是先把这些差异抹平，很多间距和列表样式都清掉，再由业务重新定义。normalize 更保守：保留标题层级、表单控件的可用性，只修正各浏览器不一致的地方。现在也常见现代 reset，或框架自带的基础样式，目标都是先有一套可预期的起点。

BEM 解决的是命名和权重。`card`、`card__title`、`card--featured` 让类名能看出结构和状态。选择器尽量保持单类名，避免 `.page .list .item span` 这种又深又脆的写法。名字会偏长，但多人改同一套页面时，覆盖关系更清楚。组件化项目里，BEM 仍然有用，只是块的边界最好和组件边界对齐。

CSS Modules 解决的是作用域。源码里都叫 `title`，构建后变成带哈希的局部类名，两个页面互不影响。需要全局时再显式写成全局。它不负责默认样式，也不自动等于好的设计令牌。和 BEM 可以共存：Modules 管局部，BEM 管可读命名。

不要用其中一种去替代另外几种。有了 CSS Modules，仍然需要基础样式；做了 reset，类名照样可能冲突。团队要统一一套基础样式、命名和局部作用域方案，避免同一页面多种体系互相打架。

**例子**

```css
/* BEM */
.card {}
.card__title {}
.card--featured {}
```

```js
// CSS Modules：构建后类名局部化
import styles from './Card.module.css';
element.className = styles.title;
```

**追问**

- 新项目还要不要上经典 reset：要有基础样式，但不一定用最老的那份 reset。关键是团队统一，并且表单控件、标题层级仍可用。
- 有了 CSS Modules 还要 BEM 吗：Modules 解决冲突，不解决“这个类名是什么意思”。类名仍应可读，BEM 或其他约定都可以。

## 35. transition 和 animation 有何不同？为什么动画更推荐 transform？

**先答**

`transition` 需要状态变化，例如悬停前后、类名切换，在两个值之间插值。`animation` 用 `@keyframes` 定义多段，可以自动播放、循环、控制方向和填充模式。做位移、缩放、旋转时，优先改 `transform` 和 `opacity`，因为它们通常不改周围布局，更容易只走合成。

**深入**

`transition` 适合简单的 A 到 B：颜色、透明度、尺寸、位移。它要写清过渡属性和时长，并且前后值确实发生了变化。`display: none` 不能过渡；要从“没有”到“出现”，通常改 `opacity`、`visibility`，或用允许离散过渡的新能力，并单独验证。

`animation` 适合加载转圈、引导闪烁、多段关键帧。它可以不依赖 hover，页面打开就播。常用属性包括 `animation-duration`、`iteration-count`、`direction`、`fill-mode`、`play-state`。循环动画要克制，并尊重 `prefers-reduced-motion`。

更推荐 `transform`，是因为它通常不影响文档流里其他元素的几何位置。改 `left`、`top`、`width`、`height` 会走布局，周围内容可能跟着重排。`transform` 和 `opacity` 在满足条件时可以只更新合成层，动画更稳。这不是说它们零成本：元素可能被提升到独立层，层太多会占内存，不要到处加 `will-change`。

`transform` 还有副作用：它会创建层叠上下文，也可能让内部 `position: fixed` 改参照。动画做完如果还留着 transform，弹层定位可能继续异常。

**例子**

```css
.btn {
  transition: transform 0.2s ease, opacity 0.2s ease;
}
.btn:hover {
  transform: translateY(-1px);
}

.spinner {
  animation: spin 0.8s linear infinite;
}
@keyframes spin {
  to { transform: rotate(360deg); }
}

@media (prefers-reduced-motion: reduce) {
  .btn,
  .spinner {
    animation: none;
    transition: none;
  }
}
```

**追问**

- 为什么改了 class，transition 没动：先查是不是改了 `display`，或前后值相同，再查过渡属性有没有写对。
- 为什么动画结束后弹层位置不对：查动画元素或祖先是否留下了 `transform`。它可能还在创建新的包含块。

## 36. script 放在 head 和 body 底部有什么差别？

**先答**

经典脚本在解析 HTML 时默认会挡住后续解析：浏览器要先下载并执行完，才继续往下读文档。放在 `head` 且不加 `async`、`defer` 时，阻塞发生得早，主体结构还没出来，页面更容易白屏。放到 `body` 底部时，前面的结构已经解析完，阻塞来得更晚，脚本里也更容易拿到上面的节点。这两种放法的差别主要是“什么时候挡住解析”，不是脚本能不能运行。现在更稳的做法是脚本仍放 `head`，给经典脚本加 `defer`，或直接用默认延迟执行的 `type="module"`。

**深入**

HTML 解析器遇到不带 `async`、`defer` 的经典 `script` 时，会暂停构建 DOM。外部脚本还要先等网络，内部脚本则立刻执行。执行期间如果调用 `document.write()`，内容会插进当前解析位置；文档解析结束后再写，部分浏览器会把整页替换掉。所以旧项目把脚本挪到 `body` 底部，是为了让首屏结构先出来，也为了避免脚本执行时节点还不存在。

放在底部仍然有代价。解析器要读到文件末尾才开始下载脚本，发现时机比写在 `head` 更晚。脚本执行完之前，`DOMContentLoaded` 也不能触发。底部脚本如果依赖某个还没出现的节点，一样会报空。`head` 里的阻塞脚本还会推迟后面 `link`、图片的发现，首屏样式和关键资源都会跟着晚。

带 `defer` 的经典脚本可以写在 `head`：下载与解析并行，文档解析完成后再按出现顺序执行，并且赶在 `DOMContentLoaded` 之前。`type="module"` 默认就是这种延迟时机。这样既能尽早下载，又不必把脚本堆到页面底部。`async` 下载完就执行，时机不确定，不适合依赖 DOM 顺序的页面主脚本。

动态插入的脚本和写在 HTML 里的脚本行为不同。用 `document.createElement('script')` 插入时，经典脚本默认按异步处理，不保证顺序。要恢复顺序，需要显式设 `script.async = false`。较新的 HTML 还有 `blocking="render"`，用来声明脚本是否挡住渲染；支持情况以当前文档为准。

排查时先看三件事：脚本是经典脚本还是模块，有没有 `async` / `defer`，执行时目标节点在不在。开发者工具的网络面板能看到脚本是解析早期就开始下载，还是拖到文档末尾才请求。

**例子**

```html
<!-- 现在更常见：放在 head，尽早下载，解析完再执行 -->
<script src="/app.js" defer></script>
<script type="module" src="/app.mjs"></script>

<!-- 旧写法：结构出来后再执行，但脚本发现得更晚 -->
<body>
  <main id="app"></main>
  <script src="/legacy.js"></script>
</body>
```

**追问**

- 为什么现在还建议把脚本放在 `head`：配合 `defer` 或模块脚本后，解析不再被挡住，下载还能更早开始。放到 `body` 底部只是推迟了阻塞，并没有让下载提前。
- 脚本里 `document.querySelector('#app')` 得到 `null`：先看脚本执行时这个节点解析出来没有。阻塞脚本如果写在节点前面，就会拿到空；改成 `defer`、模块脚本，或把操作放到 `DOMContentLoaded` 之后。

## 37. async 和 defer 在 HTML 里怎么选？

**先答**

`async` 和 `defer` 都只对带 `src` 的外部经典脚本有意义，都能让下载和 HTML 解析并行。`defer` 会等文档解析完再执行，多个 `defer` 按标签出现顺序跑，并且会推迟 `DOMContentLoaded`。`async` 一下载完就执行，谁先下完谁先跑，顺序不保证，还可能打断解析。页面主逻辑、互相依赖的脚本用 `defer` 或模块；统计、广告这类独立脚本用 `async`。行内经典脚本写这两个属性没有效果。

**深入**

不带这两个属性时，外部经典脚本会挡住解析。加上之后，浏览器可以边解析边下载，差别出在“何时执行”。

`defer` 的执行点固定：文档解析完成之后、`DOMContentLoaded` 之前。多个 `defer` 脚本保持文档顺序，所以 `jquery.js` 在前、插件在后时，这种写法是安全的。脚本里可以假设 DOM 已经建完，但仍可能早于图片等资源全部加载完成。

`async` 的执行点不固定。文件一下载完，浏览器就会暂停解析去执行它。后写的脚本可能先跑完，前面的节点也可能还没解析到。`DOMContentLoaded` 也不保证等它。两个 `async` 脚本互相调用时，竞态很常见。`async` 适合“有它更好、没有也能看页面”的脚本，并且脚本内部不要假定别的 `async` 脚本已经就绪。

两个属性同时出现时，按 `async` 处理。`defer` 对模块脚本没有额外作用，因为模块默认延迟执行。给模块加 `async` 后，模块及其依赖一下载完就执行，不再等待整份文档解析完，顺序也不再按标签排列。跨域模块脚本还要满足 CORS。

选择时可以按依赖来切：

- 要操作 DOM，或依赖前一个脚本：用 `defer`，或 `type="module"`
- 完全独立，失败也不影响主流程：用 `async`
- 必须在后续解析前拿到结果的极少场景：才保留阻塞脚本，并清楚它会拖慢首屏

失败案例通常很具体。给基础库加了 `async`，业务脚本却按顺序写在后面，插件会偶发找不到全局变量。把 `defer` 写在行内脚本上，属性被忽略，脚本仍立刻执行。动态插入的脚本默认 `async` 为 true，插入多个时要自己管顺序。

**例子**

```html
<script src="/vendor.js" defer></script>
<script src="/app.js" defer></script>
<script src="https://example.com/analytics.js" async></script>
<script type="module" src="/app.mjs"></script>
```

**追问**

- 多个 `async` 脚本如何保证先加载基础库：不要靠 `async` 碰运气。改成 `defer` 并按依赖顺序书写，或把依赖收进模块的 `import`。
- `DOMContentLoaded` 会不会等 `async` 脚本：不等。要在所有关键脚本就绪后再跑逻辑，应使用 `defer`、模块，或在脚本自己的加载完成回调里衔接。

## 38. 哪些元素默认是替换元素？

**先答**

替换元素的内容不由 CSS 排版模型直接画出来，而是由外部资源或浏览器自己的控件来呈现，所以常常带有固有宽度、固有高度和固有比例。当前 HTML 渲染规范把 `audio`、`canvas`、`embed`、`iframe`、`img`、`input`、`object`、`video` 列为可以成为替换元素。`div`、`span`、`p` 是非替换元素。行内的非替换元素通常设不了宽高，替换元素即使默认是行内级，也可以设宽高。`textarea`、`select`、`button` 在规范里更多按原生控件描述，但仍有固有尺寸；具体归类以当前文档为准。

**深入**

CSS 把替换元素当成“盒子尺寸由样式决定，盒子里面画什么不归普通 CSS 排版管”。页面样式可以改它的宽高、边距和位置，一般改不了图片像素或 iframe 里面另一份文档的内部样式。`iframe` 甚至可以有自己的样式表，它不会继承父页面的样式。

因为有固有尺寸，替换元素和普通行内盒子不一样。`img`、`video` 默认参与行内排版，但 `width`、`height`、垂直 `margin` 都能生效。图片加载完成后，没写尺寸时通常按图片自身的固有宽高来排。`iframe`、`canvas` 在没有指定尺寸时，常见默认内容盒是 `300×150`。图片在尚未加载、又没写宽高时，占位可能接近 0，加载完成后再把布局顶开。这也是图片要写宽高或 `aspect-ratio` 的原因：先占住位置，减少布局跳动。

并不是标签一写上就永远按替换元素渲染。当前规范里的边界包括：

- `canvas` 在表示位图内容时按替换元素处理，内容是它的位图
- `object` 在表示图片、插件或嵌套文档时按替换元素处理，否则按普通元素
- `audio` 露出控件时按替换元素处理；不露控件时，浏览器会把它的 `display` 算成 `none`
- `img` 成功表示图片时是替换元素；加载失败且浏览器认为图片不会再变时，可能改按非替换行内元素来排替代文本

`picture` 本身不是替换元素，里面的 `img` 才是。内联 `svg` 也不是替换元素，它按 SVG 自己的盒子参与布局；把 SVG 当作 `img` 的 `src` 引入时，那个 `img` 仍是替换元素。

只有替换元素能稳定使用 `object-fit`、`object-position`，用来决定内容怎么填进内容盒。普通 `div` 里的背景图走的是背景绘制，不走这套替换内容规则。面试时先报规范里的名单，再补固有尺寸、行内可设宽高、`object-fit` 这三条特征，会比死记一份过时列表更稳。

**例子**

```html
<p>
  文字
  <img src="cover.jpg" alt="封面" width="320" height="180">
  <span class="tag">标签</span>
</p>
```

```css
img {
  width: 320px;
  height: 180px;
  object-fit: cover;
}
.tag {
  width: 80px; /* 非替换行内元素，这个宽度基本不起作用 */
}
```

**追问**

- 为什么 `span` 设了宽高没变化，`img` 却可以：`span` 是非替换行内元素，尺寸由内容决定；`img` 是替换元素，可以有固有尺寸，也能被 CSS 指定宽高。
- `iframe` 里的文字为什么吃不到父页面的 `body { font-size: 16px }`：替换元素的内容不继承父文档样式。要改 iframe 内部外观，得改那份被嵌入的文档，或确认双方同源后由脚本注入。

## 39. HTML5 新增了哪些常用表单能力？

**先答**

HTML5 给 `input` 增加了 `email`、`url`、`tel`、`number`、`range`、`search`、`color`，以及 `date`、`time`、`datetime-local`、`month`、`week` 等类型。常用属性包括 `placeholder`、`required`、`pattern`、`min`、`max`、`step`、`autocomplete`、`autofocus`、`multiple`，以及配合 `datalist` 的 `list`。还增加了 `datalist`、`output`、`progress`、`meter` 这些表单相关元素。浏览器可以做基础约束校验，页面能用 `:valid`、`:invalid` 反映状态。日期和颜色控件的外观因浏览器而异，真正入库前仍要在服务端再校验一遍。

**深入**

新类型首先改变的是输入体验和提交格式，不是另做一套控件。`email`、`tel`、`url` 在手机上通常会唤起更合适的键盘，并对格式做宽松检查。`number` 适合可计算的数字，不适合手机号、验证码这种“看起来像数字、其实是标识”的值，这类更宜用 `tel` 或 `text` 加 `inputmode`。`range` 是滑动条。`date` 一类控件的值按规范格式读写，例如日期是 `YYYY-MM-DD`，界面怎么展示由浏览器和地区设置决定。

约束校验是浏览器内建能力。`required`、`pattern`、`minlength`、`maxlength`、`min`、`max`、`step` 不通过时，提交会被拦住，并用 `checkValidity()`、`reportValidity()` 让脚本读取或弹出提示。`novalidate` 写在 `form` 上可关掉整表校验，提交按钮上的 `formnovalidate` 只让这一次提交跳过校验。校验失败只说明“不符合当前 HTML 规则”，改请求、改隐藏字段都能绕过，所以它不能替代服务端校验。

几个容易用错的点：

- `placeholder` 是输入提示，不能代替 `label`
- `datalist` 提供建议选项，默认仍允许输入列表外的值
- `output` 用来展示计算结果，常配合 `for` 指向相关控件
- `progress` 表示任务完成度，`meter` 表示已知范围内的测量值，两者语义不同
- `autocomplete` 应写成规范令牌，例如 `username`、`current-password`、`email`，方便浏览器安全填充
- 控件不必非得包在 `form` 里，可以用 `form="表单id"` 关联到页面别处的表单
- 提交按钮还能用 `formaction`、`formmethod`、`formenctype`、`formtarget` 覆盖表单本身的提交设置

原生控件能满足时，优先用原生的。自定义下拉、日期选择可以做得更统一，但要自己补键盘操作、焦点和可访问名称。日期控件在部分旧环境或内置浏览器里可能退化成普通文本框，页面不能把“一定会弹出日历”当成唯一交互。

**例子**

```html
<form>
  <label for="email">邮箱</label>
  <input id="email" name="email" type="email" required autocomplete="email">

  <label for="city">城市</label>
  <input id="city" name="city" list="city-list" autocomplete="address-level2">
  <datalist id="city-list">
    <option value="上海"></option>
    <option value="杭州"></option>
  </datalist>

  <label for="count">数量</label>
  <input id="count" name="count" type="number" min="1" max="10" step="1" value="1">

  <button type="submit">提交</button>
</form>
```

**追问**

- 前端已经用了 `required` 和 `type="email"`，后端还要校验吗：要。浏览器校验可以被关掉或绕过，服务端必须再检查类型、范围和权限。
- 手机号为什么不建议用 `type="number"`：数字框会去掉前导零，也不方便输入 `+`、空格，滚轮还可能误改数值。电话用 `type="tel"`，必要时再加 `inputmode="tel"`。

## 40. label 的 for 和包裹写法有什么用？

**先答**

`label` 用来给表单控件提供可访问名称，并把点击热区扩大到这段文字。显式写法是 `label` 的 `for` 指向控件的 `id`，两者必须一致。隐式写法是把控件包在 `label` 里面，这时可以不写 `for`。点标签时，浏览器会把焦点交给对应控件；复选框和单选框还会被切换。只有 `placeholder`、没有 `label` 时，一开始输入提示就消失，读屏也不会把它当成标签。

**深入**

标签和控件的关联是程序化的，不只是看起来挨在一起。读屏用户把焦点移到输入框时，会听到对应 `label` 的文本。鼠标和触屏用户点文字也能聚焦或激活控件，小开关、小单选会好点很多。

两种写法不要混着用错：

- 显式关联：`<label for="email">` 配 `<input id="email">`。控件可以放在别处，适合标签在左、输入在右的布局
- 隐式关联：控件作为 `label` 的后代。适合结构和样式都希望包在一起的场景

一个控件可以对应多个 `label`，读屏会把这些标签串起来。一个 `label` 只应关联一个控件。`for` 写错、`id` 重复、或者控件根本不可标签化时，点击标签就不会落到预期控件上。能被 `label` 关联的包括 `button`、非 `hidden` 的 `input`、`meter`、`output`、`progress`、`select`、`textarea`。

包裹写法有一条常见坑：`label` 里面再放按钮、链接等可交互元素，点击目标会变得含糊，规范也不鼓励这种嵌套。文字和控件需要分开排时，改用 `for` 和 `id`。禁用的控件点标签通常不会再获得焦点。隐藏域本身不展示，一般也不靠可见标签；真正要填的控件才需要看得见的名称。

`placeholder`、旁边的一段普通 `span`、或者只靠 `title`，都不能替代 `label`。图标按钮没有可见文字时，要用 `aria-label` 或 `aria-labelledby` 补名称，那是另一类问题，不是把图标旁边的字省略掉。

**例子**

```html
<!-- 显式关联 -->
<label for="remark">备注</label>
<textarea id="remark" name="remark"></textarea>

<!-- 隐式关联 -->
<label>
  <input type="checkbox" name="agree">
  我已阅读并同意协议
</label>
```

**追问**

- 点了文字，复选框没反应：先查 `for` 和 `id` 是否一致、`id` 是否重复，再查复选框是不是被别的节点挡住，或控件是否 `disabled`。
- 包裹写法和 `for` 能不能一起用：可以。同时写时，以 `for` 指向的控件为准。更清楚的做法是只保留一种，避免 `for` 指到另一个控件。

## 41. button 的 type 为什么要写清楚？

**先答**

表单里的 `button` 如果不写 `type`，或者 `type` 为空、非法，默认就是 `submit`。点击“取消”“展开”“选日期”时，浏览器会按提交按钮处理，表单可能直接提交或整页刷新。普通操作按钮要写 `type="button"`，真正提交用 `type="submit"`。`type="reset"` 会把控件恢复成初始值，容易误触，一般少用。按钮如果放在 `form` 外面，还要用 `form` 属性关联到目标表单，否则提交找不到表单。

**深入**

默认提交是 HTML 的历史行为：早期表单里的按钮主要就是为了提交。现在页面里大量按钮只负责开关面板、增删一行、触发脚本，如果继续省略 `type`，这些按钮一旦落在 `form` 内部，就会变成提交按钮。单页应用里常见的现象是：点保存旁边的“添加一项”，地址栏一闪，前端状态丢了，或者触发了原生校验气泡。

三种标准类型：

- `submit`：提交所属表单。可以再用 `formaction`、`formmethod`、`formenctype`、`formtarget`、`formnovalidate` 覆盖这一次提交
- `reset`：恢复初始值，不是清空成空白。用户很难预期，确认框也救不了误点
- `button`：没有默认提交行为，交给点击事件处理

在输入框里按回车，浏览器通常会激活表单里的默认提交按钮，也就是文档顺序里第一个提交按钮。没写 `type` 的 `button` 会被算进提交按钮，所以它如果排在真正的保存按钮前面，回车就会先激活它。脚本里 `preventDefault()` 能拦住某一次提交，但漏绑事件、脚本报错、或按钮被键盘激活时，默认提交仍可能发生。把 `type` 写清楚，是更靠前的防线。

按钮不一定要放在 `form` 标签内部。`form="order-form"` 可以把它关联到页面别处的表单。没有表单所有者时，`submit` 不会提交任何东西，但按钮仍应写明类型，避免以后被挪进表单后行为突变。

较新的 HTML 还给按钮增加了 `command`、`commandfor`，用来声明打开对话框、切换弹出层这类动作；`button` 出现在部分新式 `select` 结构里时，默认行为也可能和传统表单不同。这些能力以当前 HTML 文档为准。经典面试先抓住一条：表单里的操作按钮显式写 `type="button"`。

**例子**

```html
<form id="order-form">
  <label for="name">收货人</label>
  <input id="name" name="name" required>

  <button type="button" id="add-item">添加商品</button>
  <button type="submit">提交订单</button>
</form>
```

**追问**

- Vue 或 React 里已经写了 `@click` / `onClick`，还要写 `type` 吗：要。框架的点击处理不会自动改掉原生默认类型。表单内的非提交按钮仍应写 `type="button"`。
- 为什么按回车会提交表单：输入框里的回车会激活表单的默认提交按钮。检查是否有未写 `type` 的 `button`，以及是否真的需要这次提交。

## 42. disabled 和 readonly 有什么区别？

**先答**

`disabled` 表示控件当前不可用：通常不能聚焦，键盘和鼠标都操作不了，值也不会随表单提交。`readonly` 表示只读：控件仍能聚焦，能选中和复制，值会提交，只是用户改不了。`readonly` 只对文本类 `input` 和 `textarea` 有意义，`select`、`checkbox`、`radio`、`button` 不适用。需要展示并提交时用 `readonly`，需要彻底禁止交互时用 `disabled`。

**深入**

两者都是布尔属性，但进入表单提交和可访问性树的方式不同。提交时，成功控件要有 `name`。`disabled` 的控件不是成功控件，字段不会出现在提交数据里。`readonly` 的控件仍会提交当前值。所以“订单号给用户看，也要交给后端”时，用 `readonly` 比 `disabled` 合适。若用了 `disabled` 又希望提交，只能另放隐藏域，或在提交前临时启用，这两种都更容易漏。

焦点和校验也不一样。禁用控件默认退出 Tab 顺序，读屏会读到不可用状态。只读控件还能被聚焦，用户可以查看长文本。只读字段不参与约束校验，也不该再靠 `required` 要求用户去改一个改不了的值。脚本仍然可以改 `readonly` 或 `disabled` 控件的值，这两个属性限制的是用户交互，不是把数据锁死。

`readonly` 的适用范围要记清。当前文档里，它支持 `textarea`，以及 `text`、`search`、`tel`、`url`、`email`、`password`、`date`、`month`、`week`、`time`、`datetime-local`、`number` 这些 `input`。`select` 没有只读，只有禁用；若必须提交当前选项，常见做法是禁用 `select`，再用隐藏域带上相同的 `name` 和值。`checkbox`、`radio`、`file`、`range`、`color` 也不走 `readonly`。

`fieldset` 上的 `disabled` 会禁用里面大部分控件，第一个 `legend` 里的控件除外。这适合整组“暂不可填”。样式上，禁用控件通常呈灰色；只读控件在部分浏览器里外观变化更弱，页面应再用文案或边框说明“不可编辑”，避免用户以为点了没反应是坏了。

还有一对容易混的概念：`disabled` 是真正的禁用；`aria-disabled="true"` 只告诉辅助技术“看起来不可用”，元素仍可能被聚焦和点击，脚本必须自己拦住操作。能使用原生 `disabled` 时，不要只改 ARIA。

**例子**

```html
<label for="order-id">订单号</label>
<input id="order-id" name="orderId" value="A10086" readonly>

<label for="coupon">优惠码</label>
<input id="coupon" name="coupon" disabled>

<label for="city">城市</label>
<select id="city" name="city" disabled>
  <option>上海</option>
</select>
<input type="hidden" name="city" value="上海">
```

**追问**

- 禁用的输入框为什么提交后服务端收不到：`disabled` 控件不会作为成功控件提交。要提交就不要禁用，或另用隐藏域传递同一份值。
- 下拉框怎样做成只读还能提交：`select` 不支持 `readonly`。展示可用禁用加隐藏域，或改成只读文本并把值放进隐藏域。

## 43. data-* 属性适合做什么？

**先答**

`data-*` 用来在 HTML 上挂自定义数据，给脚本或样式读取，它不改变元素本身的语义。脚本通过 `dataset` 访问，`data-user-id` 对应 `dataset.userId`。适合存放组件状态钩子、埋点参数和少量配置。密钥、权限结论和大段业务数据不要只放在 `data-*` 里。这些值写在 DOM 上，页面脚本和开发者工具都能看到。

**深入**

HTML 规定自定义数据属性以 `data-` 开头。名字里的其余部分在 HTML 中按小写处理，读到 `dataset` 时再转成驼峰：`data-order-id="A1"` 读作 `dataset.orderId`。取值一律是字符串。属性不存在时，`dataset.xxx` 是 `undefined`；属性存在但值为空时，得到空字符串。用 `dataset` 赋值时，浏览器会把值转成字符串写回属性。

它适合做“标记”，不适合做“数据库”：

- 给点击委托提供钩子，例如 `data-action="remove"`、`data-id="42"`
- 给 CSS 提供状态，例如 `[data-state="open"]`
- 给埋点带上少量业务字段
- 把服务端渲染出的短配置交给页面脚本

不适合的情况也很明确。权限、价格、是否可退款如果只写在 `data-*` 上，用户改一下 DOM 就能伪造，真正判断必须在服务端做。大对象更适合放进 `<script type="application/json">`，或由接口返回后留在内存里。把整段 HTML 拼进 `data-*` 再取出来当页面插入，还会把转义问题带回来。

`getAttribute('data-user-id')` 和 `dataset.userId` 都能读，但前者用的是原始属性名。CSS 可以用属性选择器匹配 `data-*`。`attr()` 取属性值做内容或其它值时，能力和支持范围有限，关键样式不要只靠它。`data-*` 也不会自动变成可访问名称；按钮叫什么，仍取决于可见文本、`label` 或 `aria-label`。

状态如果已经能用类名、原生属性或 `aria-*` 表达，就优先用那些。`data-*` 留给“这是业务自定义数据，标准属性没有对应项”的情况。这样读代码的人能分清：这个属性是给样式和脚本挂钩，还是元素自己的语义。

**例子**

```html
<button type="button" data-action="remove" data-order-id="A10086">
  删除
</button>
```

```js
document.body.addEventListener('click', (event) => {
  const button = event.target.closest('[data-action="remove"]');
  if (!button) return;
  const orderId = button.dataset.orderId;
  // 真正删除前仍要走接口和权限校验
});
```

**追问**

- `dataset` 读出来为什么总是字符串：自定义数据属性在 DOM 里就是字符串。需要数字或布尔值时要自己转换。`"0"` 是非空字符串，直接放进 `if` 会当成真。
- 能不能把用户角色写在 `data-role` 上做按钮显隐：可以用来控制展示，不能当作授权依据。隐藏按钮拦不住直接调接口，权限必须由服务端判定。

## 44. 什么是 SRI？

**先答**

SRI 是子资源完整性校验。给 `script` 或 `link` 写上 `integrity` 哈希后，浏览器下载完会先核对文件内容，对不上就拒绝执行脚本或应用样式。它主要防止 CDN 或第三方文件被换成另一份内容。跨域资源做 SRI 时必须走 CORS，所以通常还要加 `crossorigin`。SRI 防不了页面 HTML 本身被改掉，它也不能替代 HTTPS 和 CSP。

**深入**

页面引用第三方脚本时，浏览器默认信任这次响应。CDN 被入侵、缓存被污染、或者文件被替换后，页面会执行攻击者提供的代码。SRI 把“我期望的文件内容”写成密码学哈希，浏览器实际下载到的字节必须对得上。当前可用的算法前缀是 `sha256`、`sha384`、`sha512`，强度依次升高。`integrity` 里如果同时写了多种算法，浏览器只采用最强的那一组；这一组里命中任意一个哈希即可通过。

按当前文档，SRI 用在这些地方：

- `script` 元素
- `rel` 为 `stylesheet`、`preload`、`modulepreload` 的 `link`

校验失败时，浏览器按网络错误处理，脚本不会执行，样式不会生效。页面要能接受“这个第三方资源没加载上”，尤其是它承担了关键功能时。自己站点的核心脚本，更稳妥的做法仍是同源托管，或至少把哈希更新流程固定下来。

跨域是最容易配错的一点。普通跨域 `script` 默认按不透明请求去取，页面读不到响应体。SRI 却必须读取内容才能算哈希，所以跨域校验强制走 CORS。页面要写 `crossorigin="anonymous"`，资源服务器要返回匹配的 `Access-Control-Allow-Origin`。缺 CORS 头时，即使文件没被改，SRI 也会失败。同源资源不需要为了 SRI 再开 CORS。

SRI 的边界也要说清。攻击者如果能改 HTML，就能把 `integrity` 一起改掉，这时要靠 HTTPS、CSP、以及页面本身不被注入。内联脚本没有外部文件可哈希，不走 SRI。文件一发布新版本，哈希必须同步更新，否则线上会突然全部加载失败。可以用多个哈希做过渡，让新旧文件在切换窗口里都能通过。较新的 `Integrity-Policy` 响应头可以要求某类资源必须带完整性校验，支持情况以当前文档为准。

**例子**

```html
<link
  rel="stylesheet"
  href="https://cdn.example.com/ui.css"
  integrity="sha384-REPLACE_WITH_REAL_CSS_HASH"
  crossorigin="anonymous"
>
<script
  src="https://cdn.example.com/ui.js"
  integrity="sha384-REPLACE_WITH_REAL_JS_HASH"
  crossorigin="anonymous"
  defer
></script>
```

上面的 `integrity` 只示范格式，上线时必须按真实文件重新计算，CSS 和 JS 各自一份哈希。

**追问**

- 加了 `integrity` 后脚本全部失败：先核对哈希是不是按当前文件算的，再查跨域响应有没有 CORS 头，以及标签上有没有 `crossorigin`。
- SRI 能不能防 XSS：它防的是外部文件被换成另一份。页面里插入的恶意内联脚本、被改掉的 HTML，要靠输出转义、CSP 和避免危险的 HTML 注入来防。

## 45. SEO 相关的基础 HTML 要注意什么？

**先答**

每个页面先给一个能说清主题的独立 `title`，并写好 `meta description`。标题层级和语义标签要能反映内容结构，重要内容放在真实文本里。图片写有意义的 `alt`，跳转用带 `href` 的 `a`，让爬虫能顺着链接走。页面声明 `lang`，重复地址用 `canonical` 指向规范网址。这些是收录和理解页面的基础，排名还取决于内容质量和站点整体情况。

**深入**

搜索引擎先拿到 HTML，再决定如何理解这一页。`title` 会成为结果里最显眼的标题来源之一，站点内不要几十页共用同一句。`description` 不一定原样展示，但写清楚页面摘要，有助于生成更准确的摘要。`html` 上的 `lang` 告诉对方页面主要语言，中文站常用 `zh-CN`。

结构和链接决定内容能不能被抓到。标题按内容层级使用 `h1` 到 `h6`，不要只为了字号跳级。`main`、`nav`、`article` 能帮助区分主体和导航。站内跳转应是真正的链接，`href` 指向可访问地址。只绑点击的 `div`、用脚本 `window.location` 拼出来的入口，爬虫经常走不到。图片如果承载了信息，`alt` 写图片传达的内容；装饰图用空 `alt=""`。把关键词堆进 `alt` 没有帮助。

重复内容和索引开关也要在 HTML 或响应头里交代。同一篇文章有多个参数地址时，用 `link rel="canonical"` 指向希望被收录的那一个。不希望出现在结果里的页面，用 `meta name="robots" content="noindex"`，或对应的 `X-Robots-Tag`。这和 `robots.txt` 不同：后者主要限制抓取，已经被外链发现的地址仍可能以很简略的形式出现。分页、筛选页要避免制造大量几乎相同的可索引副本。

前端渲染方式会影响“第一份 HTML 里有没有正文”。Google 等引擎可以执行不少 JavaScript，但执行有成本，其它引擎和各类预览爬虫的能力差得更多。标题、描述、主体文本和主要链接，尽量出现在服务器返回的 HTML 里。社交分享卡片还要另写 Open Graph，那是给聊天和社交平台看的，不替代 `title`。结构化数据可以帮助理解页面类型，它建立在页面内容真实可见的前提上。移动端还要有正确的 viewport，否则页面可能被判为不适合手机浏览。具体抓取和展示规则会变，以当前搜索引擎文档为准。

**例子**

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>无线键盘选购说明 - 示例商店</title>
    <meta name="description" content="说明键程、连接方式和适用系统，帮助选择适合办公的无线键盘。">
    <link rel="canonical" href="https://example.com/guides/wireless-keyboard">
  </head>
  <body>
    <main>
      <article>
        <h1>无线键盘选购说明</h1>
        <p>先确认连接方式，再比较键程和配列。</p>
        <img src="keyboard.jpg" alt="一把带独立方向键的无线键盘" width="800" height="450">
        <a href="/guides/keyboard-switch">查看轴体说明</a>
      </article>
    </main>
  </body>
</html>
```

**追问**

- `robots.txt` 禁止抓取后，页面还会出现在搜索结果里吗：有可能。禁止抓取不等于禁止索引。确定不想被收录时，应允许爬虫读到 `noindex`，或按当前搜索引擎文档选择对应做法。
- 单页应用只在前端渲染标题和正文，对 SEO 有什么影响：部分引擎能渲染后再索引，但更慢，也更不稳定。首屏 HTML 里应直接带上标题、描述、主体和可抓取链接。

## 46. 什么是 Open Graph 标签？

**先答**

Open Graph 是一组 `meta` 标签，用来描述“这条链接被分享出去时，卡片上显示什么”。常用的有 `og:title`、`og:description`、`og:image`、`og:url`、`og:type`。它们写在 `head` 里，属性名用 `property`，图片和地址用绝对 URL。这些标签主要影响社交平台和部分聊天工具的预览，不替代页面自己的 `title` 和 `description`。抓取预览的一方经常不执行页面脚本，标签应直接出现在返回的 HTML 里。

**深入**

用户把链接发到聊天或社交平台时，对方的爬虫会来读页面，抽出标题、摘要和配图，生成预览卡片。Open Graph 就是为这件事准备的公共字段。没有这些字段时，平台会退回去猜 `title`、描述或页面上的某张图，结果经常是标题被截断、配图变成无关图标。

常用字段：

- `og:title`：分享标题
- `og:description`：分享摘要
- `og:image`：预览图，最好再补宽度、高度和替代文本
- `og:url`：这条内容的规范地址
- `og:type`：内容类型，普通页面常用 `website`，文章常用 `article`
- `og:site_name`、`og:locale`：站点名和语言地区

预览图最容易出问题。地址必须是爬虫能直接下载的绝对 HTTPS URL，不能是相对路径，也不能依赖登录后才看得到的页面。图太小、比例太怪、或者被防盗链拦住时，卡片会没有图。平台往往有自己的推荐尺寸，发布前应按目标平台的当前说明准备。多个 `og:image` 可以提供备选，但最终用哪一张由对方决定。

Open Graph 和搜索引擎摘要是两套消费者。页面仍要写好自己的 `title`、`description` 和 `canonical`。`og:url` 最好和规范地址一致，避免分享出去的是带追踪参数的副本。Twitter / X 一类平台还有自己的 `twitter:card` 等标签，缺省时常常回退到 Open Graph。微信、部分国内应用可能读取 Open Graph，也可能另有规则，以对方当前文档为准。

这些平台会缓存预览。你改了标签，旧卡片不一定马上变，通常要走对方的调试或重新抓取入口。预览里不要放手机号、未公开价格、内部文档标题这类不该被转发扩散的信息。Open Graph 解决的是“链接长什么样”，页面能不能被搜索到，仍要回到上一题那些基础 HTML。

**例子**

```html
<meta property="og:type" content="article">
<meta property="og:title" content="无线键盘选购说明">
<meta property="og:description" content="说明键程、连接方式和适用系统。">
<meta property="og:url" content="https://example.com/guides/wireless-keyboard">
<meta property="og:image" content="https://example.com/images/keyboard-og.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="无线键盘放在桌面上">
<meta property="og:locale" content="zh_CN">
```

**追问**

- 页面 `title` 已经写了，为什么还要写 `og:title`：搜索结果和分享卡片不是同一个消费者。平台生成预览时优先看 Open Graph，缺了才会去猜页面标题。
- 分享出去没有图：先查 `og:image` 是不是绝对地址、爬虫能不能下载、尺寸是否过小，再查对方是否缓存了旧预览。

## 47. tabindex 怎么用才安全？

**先答**

`tabindex` 控制元素能不能获得焦点，以及会不会进入 Tab 键的顺序焦点导航。安全用法基本只有 `0` 和 `-1`：`0` 表示按文档顺序加入 Tab 序列，`-1` 表示可以用脚本 `focus()`，但不进入 Tab 序列。正数会把元素提前，顺序很快和视觉顺序脱节，不要用。能用 `button`、`a`、`input` 这些原生可聚焦控件时，不要靠给 `div` 加 `tabindex` 去模拟。当前文档还写明，不要在 `dialog` 上使用 `tabindex`。

**深入**

浏览器里本来就能被 Tab 走到的元素，包括带 `href` 的 `a`、`button`、未禁用的表单控件、`iframe`，以及 `details` 里提供摘要的 `summary` 等。它们默认就在顺序焦点导航里，不必再补 `tabindex="0"`。`tabindex` 真正要解决的是：这个节点原本不能聚焦，但现在确实需要成为焦点目标。

三个取值的含义：

- 负数，通常写 `-1`：脚本可以聚焦，键盘用户按 Tab 时会跳过它。适合弹层打开后把焦点移进去、校验失败后聚焦错误摘要、或者跳过导航的目标标题
- `0`：进入 Tab 序列，位置由文档顺序决定，排在所有正数 `tabindex` 后面
- 正数：按数值从小到大先走完，再轮到 `0` 和原生控件。中间插入一个新控件，整页顺序都要重排

正数的问题是它制造了一套和 DOM、视觉都可能不一致的导航。读屏和键盘用户会突然跳到页面另一处，后面再跳回来。用 Flex 的 `order`、Grid 的摆放去改视觉顺序，却不改 DOM 顺序，也会造成同样的错位。正确做法是让文档顺序本身就合理。

给非交互元素加 `tabindex="0"` 只解决了“能聚焦”。如果它承担按钮职责，还要能用回车和空格激活，并有正确角色和名称。这些事情 `button` 已经做好了。自定义列表、选项卡里可以用“流动 tabindex”：当前项为 `0`，其余项为 `-1`，再用方向键切换；这是组件模式，不是给满页 `div` 都加上 `0`。

还要注意焦点和隐藏的关系。`display: none`、`visibility: hidden`、`disabled`、`inert` 都会让元素无法按普通方式获得焦点。弹层关掉后，应把焦点送回打开它的按钮，并避免隐藏区域里仍有 `tabindex="0"` 的节点。焦点样式要用 `:focus-visible` 做清楚，键盘用户才能看见自己停在哪里。`tabindex` 的最大值是 `32767`，实际项目里用不到这个上限，因为正数本身就应避免。

**例子**

```html
<a href="#main">跳到主要内容</a>
<main id="main" tabindex="-1">
  <h1>订单列表</h1>
</main>

<button type="button" id="open-filter">筛选</button>
<div id="filter-panel" hidden>
  <h2 id="filter-title" tabindex="-1">筛选条件</h2>
  <button type="button">应用</button>
</div>
```

打开筛选面板后，可以把焦点移到 `#filter-title`；关闭后再送回 `#open-filter`。标题用 `-1`，是为了能被脚本聚焦，又不会多出一个 Tab 停靠点。

**追问**

- 为什么不要用 `tabindex="1"`、`tabindex="2"` 去“纠正”顺序：正数会抢在普通控件前面，后续增删节点后顺序更乱。应调整 DOM 顺序，让 Tab 顺序和阅读顺序一致。
- 弹层关闭后焦点丢了：关闭时把焦点送回触发按钮。打开时把焦点移入弹层，并用 `inert` 或等价手段让背景不可聚焦，避免 Tab 走到遮罩后面。

## 48. 什么是渐进增强和优雅降级？

**先答**

渐进增强先保证核心内容和操作在基础 HTML 里就能完成，再按浏览器能力加上 CSS 和 JavaScript，能力不足时页面仍能用。优雅降级先按能力更完整的环境做出完整体验，再给能力不足的环境补回退。两者都承认运行环境有差异，只是起点相反。现在更常从渐进增强出发，再用特性检测和 `@supports` 决定要不要启用增强，而不是先维护一份浏览器黑名单。

**深入**

渐进增强把页面分成几层。最底下是内容和语义：标题、正文、表单、真正的链接和按钮。没有 CSS 时，页面难看，但还能读、还能提交。没有 JavaScript 时，搜索、下单这类主路径仍应走原生表单或普通跳转。CSS 负责布局和视觉，脚本负责少刷新、即时校验、局部更新。增强失败时，用户退回到上一层，而不是对着空白页。

优雅降级的思路是先服务主力环境。新浏览器看到完整交互，旧环境再通过回退样式、替代组件或提示回到可用状态。它在“必须先做出高保真体验”的项目里仍然常见，例如先按现代浏览器做动画，再给 `prefers-reduced-motion` 关掉位移。问题在于回退往往后补，主路径如果一开始就绑死在脚本上，旧环境或脚本失败时会整页失效。

今天落地时，关键是检测能力，而不是猜测浏览器名字：

- CSS 用 `@supports` 判断 Grid、`clamp()`、容器查询等是否可用
- 脚本用特性检测，例如看某个 API 在不在，再决定加载增强逻辑
- 图片用 `srcset`、`picture`，最里面仍留一张普通 `img` 作为回退
- 动效尊重 `prefers-reduced-motion`，这是对用户偏好的增强开关

失败案例通常出在“口头上说增强，实际上核心操作只写在点击事件里”。例如提交按钮是 `div`，没有脚本就不能下单；导航全靠前端路由，禁用脚本后没有 `href`。另一种失败是把 `<noscript>` 当成完整方案：它只能补一段提示或备用内容，替代不了可访问的主结构。

渐进增强也不等于拒绝现代特性。该用 Grid、模块脚本、原生懒加载时尽管用，只要底层内容和主操作不依赖这些特性才能完成。优雅降级里那些有价值的回退，例如字体加载失败仍用系统字体、图片格式不支持时落到 JPEG，也可以收进同一套策略里。

**例子**

```html
<form action="/search" method="get">
  <label for="q">关键词</label>
  <input id="q" name="q" type="search">
  <button type="submit">搜索</button>
</form>
```

```css
.gallery {
  display: block;
}
@supports (display: grid) {
  .gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 16px;
  }
}
```

没有 Grid 时，图库仍按文档流排列；支持后再增强成卡片墙。搜索表单不依赖脚本也能提交。

**追问**

- 单页应用还谈得上渐进增强吗：主路径仍应有可访问的链接和可提交的表单。脚本负责加速和局部更新；脚本失败时，至少核心阅读和下一步入口还在。
- `@supports` 和看浏览器版本有什么不同：前者问的是“这个特性能不能用”，后者问的是“它叫什么名字”。同名浏览器能力不一致时，特性检测更准。

## 49. 如何清除浮动？

**先答**

浮动元素会离开普通文档流，父元素如果没有形成独立的格式化环境，高度可能塌成接近 0，后面的内容会顶上来，背景和边框也包不住浮动子元素。清除浮动就是让父级重新把这些浮动子元素的高度算进去。现在优先给父级 `display: flow-root`。老代码里常见 clearfix 伪元素、给父级设 `overflow: hidden` 或 `auto`，或在末尾加一个 `clear: both` 的空元素。页面骨架优先用 Flex 和 Grid，浮动更多留给文字环绕图片。

**深入**

普通块级盒子的高度由正常流里的内容撑开。子元素一旦 `float: left` 或 `float: right`，它就不再参与父级的普通流高度计算。父级如果只有浮动子元素，看起来就像没内容。后续兄弟会往上排，文字则可能围着浮动盒转。这就是“父级高度塌陷”。

清除有两类目标，不要混：

- 让后面的兄弟不再往上钻：给这个兄弟 `clear: both`，它会排到浮动元素下面
- 让父级重新包住浮动子元素：要让父级形成 BFC，或在父级内部放一个能 `clear` 的盒子

只给父级后面的内容加 `clear`，父级自己的背景仍可能包不住里面的浮动图。父级要包住子元素，常用这些办法：

- `display: flow-root`：专门用来创建块级格式化上下文，不额外裁切内容
- clearfix：父级 `::after` 设 `content: ""`、`display: block`、`clear: both`，用一个看不见的块去清浮动
- `overflow: hidden` 或 `auto`：也能创建 BFC，但会裁切溢出，或在溢出时冒出滚动条
- 父级自己也浮动、绝对定位，或成为 Flex / Grid 子项：这些也会形成独立格式化环境，副作用要一起评估

`overflow: hidden` 能“顺便”清浮动，所以旧代码里很多。它的代价是下拉菜单、焦点描边、阴影可能被裁掉，`position: sticky` 也可能受影响。只想包住浮动时，`flow-root` 更干净。空的 `<div style="clear:both">` 能工作，但会在结构里留下无意义节点。

浮动今天仍有正当用途：文章里图片靠左、文字环绕。整页两栏、三栏不要再靠浮动加 `clear` 去拼。新布局用 Flex / Grid 后，通常根本不会遇到高度塌陷。维护旧页面时，先确认塌陷是不是浮动引起的，再选 `flow-root` 或现成的 clearfix，避免随手 `overflow: hidden`。

**例子**

```html
<section class="media">
  <img src="cover.jpg" alt="封面">
  <p>这段文字会环绕封面图。</p>
</section>
```

```css
.media {
  display: flow-root;
}
.media img {
  float: left;
  margin-right: 12px;
}
```

**追问**

- 为什么给父级写了 `height` 也能看起来“好了”：固定高度只是把盒子撑开，内容一变高就会溢出或被裁。清除浮动是让高度跟着内容走。
- `overflow: hidden` 清浮动后下拉菜单被裁掉：BFC 确实形成了，但溢出也被裁了。改用 `flow-root`，把“包住浮动”和“裁切内容”分开。

## 50. overflow 各取值有什么用？

**先答**

`overflow` 决定内容超出元素 padding 盒之后怎么显示，默认值 `visible` 允许内容画到盒子外面。`hidden` 会裁切溢出，并让元素成为滚动容器，只是不显示滚动条。`clip` 也裁切，但不成为滚动容器，也不能用脚本滚动。`scroll` 即使内容没有溢出，也会显示或预留滚动条；`auto` 只在确实溢出时出现滚动条。`hidden` 和 `clip` 看起来都是藏起来，能不能滚动、会不会创建 BFC，差别很大。

**深入**

`overflow` 是 `overflow-x` 和 `overflow-y` 的简写。只写一个值时，两个方向相同；写两个值时，先横后纵。内容溢出的前提是容器尺寸被限制住，例如写了 `height`、`max-height`，或行内方向上 `white-space: nowrap` 配了宽度。

各值的实际差别：

- `visible`：不裁切，不是滚动容器。内容可以画到边框外面
- `hidden`：在 padding 盒边缘裁切。溢出时成为滚动容器，但不显示滚动条。用户仍可能通过 Tab 走到被裁掉的可聚焦元素，脚本也可以改 `scrollTop`
- `clip`：按溢出裁切边裁切，可用 `overflow-clip-margin` 把裁切边往外扩一点。它不是滚动容器，禁止包括脚本在内的滚动。按当前 MDN 说明，单独的 `clip` 也不创建新的格式化上下文；需要时再加 `display: flow-root`
- `scroll`：成为滚动容器。即使内容没溢出，很多系统也会留出滚动条槽，布局宽度可能因此抖动
- `auto`：成为滚动容器，只在溢出时显示滚动条，最常用

两个方向取值不一致时，有一条容易踩坑的计算规则。按当前文档，如果纵向已经是 `hidden`、`scroll` 或 `auto`，横向却还是默认的 `visible`，横向会被算成 `auto`。反过来也一样。所以只写 `overflow-y: auto`、指望横向内容还能露出来，结果常常是横向也被收成可滚动。`clip` 和其它值混用时的计算细节，以当前 CSS Overflow 文档为准。

`hidden`、`scroll`、`auto` 会创建 BFC，也能形成滚动容器。祖先一旦成为滚动容器，里面的 `position: sticky` 就改以这个祖先为参照；祖先自己如果不滚，sticky 看起来就像失效。`overflow: hidden` 还常用来清浮动、裁圆角里的子元素，但下拉层、阴影、焦点环也可能被裁掉。只想建立格式化上下文时，优先 `flow-root`。

`overlay` 是旧的非标准值，现在按兼容需要被当成 `auto` 的别名，新代码不要用。页面根滚动通常发生在视口上，给 `html`、`body` 乱设 `overflow` 可能出现双滚动条，或让 `position: sticky`、锚点滚动找错容器。

**例子**

```css
.panel {
  max-height: 240px;
  overflow: auto;
}

.avatar {
  width: 48px;
  height: 48px;
  overflow: clip;
  border-radius: 50%;
}

.card {
  overflow: hidden; /* 会裁切，也会形成滚动容器，可能影响内部 sticky */
}
```

**追问**

- `overflow: hidden` 和 `overflow: clip` 都能藏住溢出，怎么选：允许脚本或焦点把内容滚进可视区时，用 `hidden`。明确禁止任何滚动、也不想形成滚动容器时，用 `clip`。
- 只想让纵向滚动，结果横向也出了滚动条：检查另一轴是不是还是 `visible`。一轴成为滚动相关取值后，另一轴的 `visible` 可能被算成 `auto`。长内容再查有没有子元素把宽度撑破。

## 51. align-items 和 align-content 有何不同？

**先答**

`align-items` 管的是项目在交叉轴上怎么对齐，看的是单个项目和它所在的那一行或那一块区域。`align-content` 管的是多行、多条轨道作为一组，在容器交叉轴上怎么分配剩余空间。Flex 只有一行时，通常只有 `align-items` 看得到效果。要让 `align-content` 明显生效，Flex 需要换行，并且交叉轴上还有剩余空间。Grid 里 `align-items` 对齐格子里的项目，`align-content` 对齐的是整组轨道。

**深入**

先分清两条轴。Flex 容器里，`flex-direction` 决定主轴，另一条就是交叉轴。默认主轴是横向，交叉轴就是纵向，所以 `align-items` 常常被理解成“垂直对齐”。Grid 里默认行轴对应 `align-*`，列轴对应 `justify-*`。`align-items` 的默认值是 `stretch`，所以同一行里较矮的项目会被拉高，除非项目自己有确定高度，或改成 `center`、`start`、`end`。

`align-content` 处理的是“行与行之间、轨道与轨道之间”的空位。Flex 容器默认 `nowrap`，所有项目挤在一行里，交叉轴上没有多行可分配，这时改 `align-content` 通常看不到变化。加上 `flex-wrap: wrap`，并且容器高度大于各行高度之和，`align-content: center` 才会把整组行移到中间，`space-between` 才会把多余高度分到行与行之间。

Grid 更容易同时看到这两个属性。`align-items` 决定每个格子里的项目靠上、居中还是拉伸。如果网格轨道本身没有铺满容器高度，`align-content` 再决定这组轨道在容器里靠上、居中，还是把空位分到轨道之间。容器高度刚好被轨道吃满时，`align-content` 同样没有空位可分。

常用对照：

- 单行工具栏里图标垂直居中：用 `align-items: center`
- 多行标签换行后，整组行在容器里居中：用 `align-content: center`
- Grid 卡片在格子里居中：用 `align-items`
- Grid 整体轨道在更高的容器里居中：用 `align-content`

`align-items` 还能被单个项目的 `align-self` 覆盖。`place-items` 是 `align-items` 和 `justify-items` 的简写，`place-content` 是 `align-content` 和 `justify-content` 的简写。排查“设了没效果”时，先问自己改的是项目对齐，还是行/轨道整体对齐，再看交叉轴上有没有剩余空间。

**例子**

```css
.toolbar {
  display: flex;
  align-items: center; /* 单行，交叉轴上把项目居中 */
  height: 56px;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  align-content: flex-start; /* 多行时，整组行靠交叉轴起点 */
  height: 160px;
  gap: 8px;
}

.board {
  display: grid;
  grid-template-columns: repeat(3, 80px);
  grid-auto-rows: 80px;
  height: 320px;
  align-items: center;
  align-content: center;
}
```

**追问**

- Flex 里写了 `align-content: center` 却没变化：先看有没有 `flex-wrap: wrap`，再看容器高度是否真的大于内容行高。单行 Flex 应改 `align-items`。
- Grid 里项目已经 `align-items: center`，整组网格仍贴在容器顶部：项目在格子里居中了，轨道本身还停在起点。给容器足够高度后，再用 `align-content` 移动整组轨道。

## 52. justify-content 和 space-between 怎么理解？

**先答**

`justify-content` 决定主轴上多出来的空间怎么分配。Flex 里主轴由 `flex-direction` 决定，默认是横向；Grid 里它分配的是轨道在行内方向上的剩余空间。`space-between` 是其中一种分配方式：第一个项目靠主轴起点，最后一个项目靠主轴终点，中间空隙均分。它不管交叉轴，交叉轴对齐看 `align-items`。如果项目已经把主轴占满，或者只剩一个项目，`space-between` 几乎看不出“两端拉开”。

**深入**

`justify-content` 生效的前提是主轴上还有剩余空间。Flex 项目如果写了 `flex-grow: 1`，剩余空间会先被项目吃掉，再谈分配就没有空位了。所以导航想“左右贴边、中间留空”，项目应保持自身宽度，不要再让它们伸长。Grid 里则是轨道总宽度小于容器时，`justify-content` 才会移动整组轨道。

`space-between` 的分配规则是：两端不留边，空隙只出现在项目之间。三个按钮时，左边按钮贴左，右边按钮贴右，中间两段空隙相等。它和另外两个值容易混：

- `space-around`：每个项目两侧空隙相等，所以两端的空隙是中间空隙的一半
- `space-evenly`：两端空隙和中间空隙全部相等
- `gap`：写死的间距。容器变宽时，`gap` 不变，多出来的空间仍按 `justify-content` 处理

只有一个项目时，`space-between` 没有“之间”可分，这个项目会停在主轴起点，看起来像 `flex-start`。两个项目时，一个靠起点，一个靠终点。项目多到换行后，每一行各自分配，最后一行如果项目很少，会被拉得很开，这是 `space-between` 在标签云、卡片列表里常见的难看结果。最后一行更稳的做法是用 `gap` 保持固定间距，让项目从起点排。

`flex-direction: column` 时，主轴变成纵向，`justify-content: space-between` 会把项目在竖直方向两端拉开。这时容器必须有确定高度，否则没有剩余空间。书写方向变化后，起点和终点也会跟着变，`start` / `end` 比死记 `left` / `right` 更稳。

Grid 里还要区分 `justify-content` 和 `justify-items`。前者移动整组轨道，后者移动格子里的项目。轨道已经用 `1fr` 铺满容器时，改 `justify-content` 通常没有可见效果。

**例子**

```css
.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px; /* 固定间距，项目从末端往回排时更好控 */
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px; /* 换行列表优先 gap，避免最后一行被 space-between 拉散 */
}
```

**追问**

- 写了 `space-between` 却没有左右贴边：先看项目是否 `flex-grow` 把空间吃掉了，再看容器主轴尺寸是否大于项目总宽。只有一个子元素时，它会停在起点。
- `gap` 和 `space-between` 能一起用吗：能。`gap` 先留下最小间距，还有剩余空间时再按 `justify-content` 分配。换行后仍希望间距稳定时，通常只保留 `gap`。

## 53. Grid 的 fr 单位是什么？

**先答**

`fr` 是网格轨道里的弹性份额，用来把剩余空间按份数切开。`1fr 1fr` 是两列平分剩余空间，`1fr 2fr` 是按 1 比 2 来分。它只用在 Grid 的轨道尺寸上，不能拿去当普通的 `width`。默认情况下，`fr` 轨道的最小尺寸还会受内容影响，很长的单词或很宽的图片可能把列撑破。需要允许列缩到比内容更窄时，常用 `minmax(0, 1fr)`。

**深入**

Grid 先放下固定尺寸的轨道、间距和必要的内容尺寸，再把剩下的空间交给 `fr`。所以 `fr` 分的是“剩余”，不是容器的全部宽度。`200px 1fr` 表示第一列固定 200px，第二列拿走剩下的部分。`1fr 1fr` 在没有其它约束时看起来像对半分，但两列内容的最小宽度不同时，最终宽度也可能不同。

`1fr` 并不等于“最小可以到 0”。轨道的自动最小值通常按内容的最小尺寸来算，效果接近 `minmax(auto, 1fr)`。单元格里如果有不换行长文本、表格或定宽图片，列可能不肯缩到容器以内，整个网格就会溢出。这和 Flex 子项的 `min-width: auto` 是同一类问题。给轨道写 `minmax(0, 1fr)`，或给项目 `min-width: 0`，才能让内容在格子里省略或换行。

`fr` 和百分比也不同。百分比轨道按网格容器的明确尺寸计算；容器宽度不确定时，百分比轨道可能失效或表现不稳定。`fr` 按剩余空间分配，不要求先把容器宽度拆成百分之多少。`auto` 轨道则按内容尺寸来，内容多它就宽。三列写成 `auto 1fr auto`，很适合“两侧随内容、中间吃剩余”。

使用时还有几条边界。`fr` 只能出现在网格轨道列表里，例如 `grid-template-columns`、`grid-template-rows`，以及 `repeat()` 的轨道参数。它不是通用长度，不能写进普通 `width`、`margin`。`gap` 会先占掉间距，再分配剩余空间。嵌套网格时，内层的 `fr` 参照的是内层容器分到的宽度，不是整页宽度。小数 `fr` 合法，例如 `2.5fr`。

**例子**

```css
.page {
  display: grid;
  grid-template-columns: 220px 1fr 160px;
  gap: 16px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
}

.card-title {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
```

**追问**

- `1fr 1fr` 为什么两列还是不一样宽：先看内容最小宽度有没有把其中一列撑住。长文本列改成 `minmax(0, 1fr)`，并让文本自己换行或省略。
- `fr` 能不能用在 Flex 里：不能。Flex 分配剩余空间靠 `flex-grow`。`fr` 是 Grid 轨道单位。

## 54. minmax、auto-fit、auto-fill 怎么用？

**先答**

`minmax(min, max)` 给一条轨道设下限和上限，例如 `minmax(200px, 1fr)` 表示至少 200px，还有剩余空间再拉宽。`auto-fill` 和 `auto-fit` 都会按容器宽度尽量多排出轨道。项目不够铺满一行时，`auto-fill` 仍保留空轨道，`auto-fit` 会把空轨道收成 0，剩下的项目可以继续拉宽。卡片墙常用 `repeat(auto-fit, minmax(200px, 1fr))`。容器如果比单列下限还窄，轨道可能溢出，这时下限要允许跟着容器变小。

**深入**

`minmax()` 的第一个参数是下限，第二个是上限。上限可以是 `1fr`、`max-content` 这类轨道尺寸。若上限比下限还小，规范会把上限当成下限来用。`minmax(200px, 1fr)` 在宽容器里会先保证每列 200px，再把剩余空间分给这些 `1fr`。它比单纯写 `200px` 更灵活，也比单纯写 `1fr` 更能守住最小可读宽度。

`repeat()` 的第一个参数除了整数，还可以是 `auto-fill` 或 `auto-fit`。它们会根据容器尺寸计算能放下多少次后面的轨道列表。按当前文档：容器有最大尺寸时，取不会造成溢出的最大重复次数；只有最小尺寸时，取能满足这个最小尺寸的最少次数；两者都没有时，重复次数按 1 处理。所以网格容器通常要有明确宽度，例如块级盒子吃满父级，自动重复才有计算依据。

`auto-fill` 和 `auto-fit` 的差别出在“空轨道”：

- `auto-fill`：能放几列就创建几列。只有两个卡片时，后面仍留着空列，卡片宽度停在自己那一列的尺寸上
- `auto-fit`：放下项目后，把没有项目的重复轨道折叠掉。两个卡片会分掉整行剩余空间，看起来更满

卡片数量经常变化时，`auto-fit` 更常见。若设计明确要求“即使只有一张卡，也保持多列网格的列宽”，用 `auto-fill`。两种写法都要考虑窄屏：容器只有 160px 时，`minmax(200px, 1fr)` 的下限仍是 200px，可能横向溢出。更稳的下限是 `minmax(min(200px, 100%), 1fr)`，窄屏时允许列宽回到容器宽度。

`minmax(0, 1fr)` 和 `minmax(auto, 1fr)` 也不一样。前者允许轨道缩到 0，适合防止内容撑破；后者保留内容最小尺寸。自动重复再配合 `gap` 时，计算列数要把间距算进去。列数算出来以后，项目仍按自动放置规则依次填入。

**例子**

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(200px, 100%), 1fr));
  gap: 16px;
}

.fixed-slots {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
}
```

宽屏下，`auto-fit` 在卡片很少时会把现有卡片拉宽；`auto-fill` 会留下空列，卡片宽度更接近 200px 那一档再加剩余分配。

**追问**

- 只有一张卡片时，为什么 `auto-fit` 会拉得很宽：空轨道被折叠后，这一张卡所在的 `1fr` 会吃掉整行剩余空间。若要保持卡片最大宽度，给项目加 `max-width`，或改用 `auto-fill`。
- 小屏出现横向滚动：先查 `minmax` 下限是否大于容器宽度，再查项目里有没有定宽内容把轨道撑开。

## 55. 什么是媒体查询？

**先答**

媒体查询按视口、设备能力或系统偏好决定要不要应用一段样式。最常见的是按视口宽度切换布局，也可以针对打印、横竖屏、悬停能力、系统深色模式和减少动态效果。写法可以是 CSS 里的 `@media`，也可以是 `link` 上的 `media` 属性。它看的是页面环境和视口，不是某个组件此刻有多宽。组件被放进窄侧栏时，更准确的是容器查询。

**深入**

一条媒体查询由媒体类型和媒体特征组成。类型常见的是 `all`、`screen`、`print`。特征常见的是 `width`、`height`、`orientation`、`hover`、`pointer`、`prefers-color-scheme`、`prefers-reduced-motion`。条件成立时，里面的规则才进入层叠；条件不成立时，这些规则相当于没写。`link` 上的 `media` 只决定这份样式表当前用不用，不匹配时规则不生效。浏览器是否仍下载这份文件、以什么优先级下载，以当前浏览器实现为准。

宽度查询现在既可以写 `min-width` / `max-width`，也可以写范围语法，例如 `(width >= 600px)`。多个条件用 `and` 连接，逗号表示“或者”，`not` 用来取反。媒体查询里的 `em` 相对初始字体，用户把浏览器默认字号放大后，用 `em` 写的断点会跟着变，这比写死像素更尊重阅读设置。

媒体查询解决的是环境问题：

- 窄屏改单列，宽屏改多列
- 打印时去掉导航、展开链接地址
- 系统深色模式切换配色
- 用户要求减少动态效果时关掉大位移
- 触屏设备上避免只靠悬停才出现的操作

它解决不了“同一个卡片在侧栏里很窄、在主栏里很宽”。视口很宽时，侧栏里的卡片仍可能只有 280px，这时按视口断点改卡片内部布局会错。页面骨架、打印和系统偏好继续用媒体查询；组件根据自己所在容器的宽度变化时，用容器查询，并先给祖先设 `container-type`。

媒体查询也不会自动完成移动端适配。没有正确的 viewport 时，移动浏览器可能按很宽的布局视口排版，宽度查询看到的尺寸会和手机屏幕直觉不一致。断点应从内容何时挤坏来定，不要按某几款手机型号的宽度去背。

**例子**

```html
<link rel="stylesheet" href="/print.css" media="print">
```

```css
.layout {
  display: grid;
  gap: 16px;
}

@media (width >= 768px) {
  .layout {
    grid-template-columns: 220px 1fr;
  }
}

@media (prefers-reduced-motion: reduce) {
  .banner {
    animation: none;
  }
}
```

**追问**

- 媒体查询写了却不生效：先查条件是否真的成立，再查规则有没有被更高权重或后加载的样式盖掉。移动端还要确认 viewport 是否按设备宽度布局。
- 卡片在宽屏侧栏里仍然挤：视口媒体查询看不到侧栏宽度。给卡片外层做容器查询，或让侧栏布局本身改结构。

## 56. 移动优先和桌面优先有何不同？

**先答**

移动优先先写窄屏下的默认样式，再用 `min-width` 一层层往宽屏增强。桌面优先先写宽屏布局，再用 `max-width` 往窄屏改写。两种都能做出响应式页面，差别在默认样式先服务谁、覆盖方向怎么走。移动优先让小屏先保证内容和基本布局，宽屏再增加栏数和装饰；桌面优先常见于从旧桌面站改过来的项目。一个项目里应选定主方向，避免两套断点互相覆盖。

**深入**

响应式样式最终仍靠层叠决定。移动优先的默认规则不写媒体查询，窄屏直接生效；屏幕变宽后，`min-width` 条件成立，再用后面的规则改成多列、显示侧栏。桌面优先反过来：默认就是多列，窄屏时 `max-width` 再改回单列、把侧栏收起来。

移动优先的好处是默认规则先保证窄屏可用，宽屏样式作为增强叠加上去，不必先写一套桌面布局再整段推翻。同一份 CSS 仍会被完整解析，差别在覆盖方向。导航、字号、间距先按窄屏可读来定，宽屏有余量时再增加信息密度。它也更贴合“内容先在小屏成立”的检查方式。桌面优先在已有桌面稿、宽屏规则已经很完整时改起来更快，但窄屏规则会变成一长串覆盖，漏写一条，小屏就会露出桌面布局。

断点不要按“手机、平板、桌面”三个名字硬套。正确做法是把窗口慢慢拉宽，看布局在哪一档挤坏，再在那里加断点。同一项目里，宽度断点的方向要一致。如果有的组件用 `max-width: 768px`，有的用 `min-width: 768px`，视口正好 768px 时两边会同时命中，覆盖结果取决于书写顺序。需要一段区间时，可以把 `min-width` 和 `max-width` 配成范围，或改用 `(width >= 768px) and (width < 1024px)` 这类写法，并先想清楚边界值归哪一侧。

移动优先不等于只做手机，也不等于放弃桌面。宽屏仍要处理行长、多列和悬停。桌面优先也不等于桌面体验更好，它只是默认样式从宽屏写起。图片、导航和点击热区要按当前视口单独检查：小屏热区不能太小，大屏行宽不能长到难以阅读。系统偏好、打印样式和宽度方向无关，继续用各自的媒体查询即可。

**例子**

```css
/* 移动优先：默认单列，宽屏再变两列 */
.page {
  display: grid;
  gap: 16px;
}
@media (width >= 768px) {
  .page {
    grid-template-columns: 220px 1fr;
  }
}

/* 桌面优先：默认两列，窄屏再改回单列 */
.legacy-page {
  display: grid;
  grid-template-columns: 220px 1fr;
  gap: 16px;
}
@media (width < 768px) {
  .legacy-page {
    grid-template-columns: 1fr;
  }
}
```

**追问**

- 断点为什么不要直接写成某款手机的宽度：设备宽度年年变，布局真正出问题的位置取决于内容。应以内容挤坏的宽度为断点。
- 移动优先是不是小屏就不加载桌面样式：默认规则仍在同一份 CSS 里，浏览器会解析整份文件。移动优先减少的是“小屏先套用再覆盖”的复杂度，并不自动等于按设备拆文件。真要按条件加载，再用 `media` 属性或构建拆分，并以当前工程方案为准。

## 57. calc、min、max、clamp 分别适合什么？

**先答**

`calc()` 用来把不同单位算在一起，例如容器宽度减去固定侧栏。`min()` 取几个值里最小的那个，常用来设上限，例如宽度不超过 `60ch`，也不超过 `100%`。`max()` 取最大的那个，常用来设下限，例如字号不小于 `16px`。`clamp(最小值, 理想值, 最大值)` 把一个值限制在区间里，流式字号和间距最常用。`calc()` 里的加号、减号两边要留空格。

**深入**

`calc()` 的价值是单位可以混用。`width: calc(100% - 220px)` 能在百分比布局里扣掉固定栏。乘除不要求空格，加减必须写成 `100% - 220px`，写成 `100%-220px` 会无效。括号可以嵌套，里面还能再放 `min()`、`max()`、`clamp()`。百分比的参照仍按当前属性原来的规则走，例如宽度百分比相对包含块宽度。

`min()` 和 `max()` 的名字容易和“最小值、最大值属性”搅在一起，记住它们是在几个候选值里当场挑选：

- `width: min(60ch, 100%)`：在 `60ch` 和 `100%` 里取更小的，所以宽屏时行长停在 `60ch`，窄屏时跟着容器收缩，这是上限
- `font-size: max(16px, 1.2vw)`：在 `16px` 和 `1.2vw` 里取更大的，所以视口再窄，字号也不低于 `16px`，这是下限
- `width: max(200px, 30%)`：至少 200px，宽屏时可以到容器的 30%

`clamp(MIN, VAL, MAX)` 等价于把理想值夹在两端之间，也可记成 `max(MIN, min(VAL, MAX))`。`font-size: clamp(1rem, 2.5vw, 1.5rem)` 表示字号跟着视口变，但不小于 `1rem`、不大于 `1.5rem`。理想值常用 `vw` 或 `vw` 加 `rem` 的 `calc()`，这样既有流式变化，又保留用户缩放字体的能力。只用 `vw` 做字号，用户放大页面时文字可能几乎不跟着变，可读性会变差。下限和上限建议尽量带上 `rem`。

这四个函数现在在主流浏览器里已经能用。写给很老的环境时，仍要准备回退，例如先写一条普通 `font-size`，再写 `clamp()`。`clamp()` 的最小值如果大于最大值，规范会按最小值处理，结果会失去“夹住”的意义，写的时候要保证区间方向正确。它们也能用在间距、宽度、定位上，不只是字号。能用普通百分比或 Flex / Grid 解决的，不必先上 `calc()`；只有出现“两种单位必须当场加减”或“必须夹在区间里”时，这几个函数才最合适。

**例子**

```css
.main {
  width: calc(100% - 220px);
}

.article {
  width: min(65ch, 100%);
  font-size: clamp(1rem, 0.9rem + 0.4vw, 1.25rem);
  padding-inline: clamp(16px, 4vw, 40px);
}

.tap {
  min-height: max(44px, 2.75rem);
}
```

**追问**

- `calc(100%-20px)` 为什么无效：加减号两边必须有空格。写成 `calc(100% - 20px)`。
- 为什么流式字号不建议只写 `vw`：纯视口单位跟屏幕走，对用户字体缩放不友好。用 `clamp()` 把上下限收住，理想值里保留 `rem`。

## 58. 继承和非继承属性怎么区分？

**先答**

继承属性在元素自己没有指定值时，会沿用父元素的计算值，常见的有 `color`、`font-family`、`font-size`、`line-height`、`visibility`。非继承属性没有指定值时，用的是这个属性自己的初始值，常见的有 `margin`、`padding`、`border`、`background`、`width`、`display`。拿不准时，查属性文档里的 Inherited 是 yes 还是 no。需要改写继承结果时，可以用 `inherit`、`initial`、`unset`、`revert`。

**深入**

继承发生在“这个元素没有自己的声明”时。父元素 `color: green`，里面的 `em` 如果没再设颜色，就会继承成绿色。非继承属性没有这条默认通道：父元素有边框，子元素不会自动再画一圈边框，因为 `border-style` 的初始值是 `none`。根元素没有父元素可继承时，继承属性也回到初始值。

常见继承属性还包括 `font-weight`、`letter-spacing`、`text-align`、`text-indent`、`white-space`、`cursor`、`list-style`、`quotes`。常见非继承属性还包括 `height`、`overflow`、`position`、`top`、`z-index`、盒模型相关的宽高和边距。有的属性要单独记：`border-collapse`、`caption-side` 会继承，表格相关样式才会在单元格上表现一致；`visibility` 会继承，所以父级 `visibility: hidden` 后，子级还能再用 `visibility: visible` 显示出来。

浏览器默认样式会干扰直觉。链接颜色常常不是从父级继承来的，而是用户代理样式表单独给 `a` 设了颜色。`button`、`input`、`select`、`textarea` 在多数浏览器里也不继承页面字体，这是默认控件样式造成的，所以 reset 里经常写：

```css
button,
input,
select,
textarea {
  font: inherit;
}
```

几个全局关键字的差别：

- `inherit`：强制继承父元素的值，非继承属性也能这样写
- `initial`：回到该属性的初始值
- `unset`：继承属性按继承处理，非继承属性按初始值处理
- `revert`：回到用户代理样式，若有用户样式表则按用户样式
- `revert-layer`：回到上一层叠层的值

`all` 可以把这些关键字一次应用到大多数属性上，但它不影响 `direction`、`unicode-bidi` 和自定义属性。自定义属性默认会继承，所以主题变量能从根节点传到组件内部。判断“这个值从哪来”时，先看元素自己有没有声明，再看它是继承来的，还是初始值，还是被默认控件样式改过。

**例子**

```css
body {
  color: #1f2328;
  font-family: "Segoe UI", sans-serif;
  line-height: 1.6;
}

.card {
  border: 1px solid #d0d7de; /* 子元素不会自动继承这圈边框 */
}

.card .title {
  color: inherit; /* 显式沿用卡片文字颜色 */
}

button {
  font: inherit;
}
```

**追问**

- 为什么 `button` 的字体和页面不一致：多数浏览器的默认样式给表单控件单独设了字体，没有走继承。给控件写 `font: inherit`。
- `unset` 和 `initial` 有什么差别：继承属性上，`unset` 会去拿父元素的值，`initial` 会回到属性初始值。非继承属性上，两者通常都回到初始值。

## 59. CSS 选择器优先级相同怎么办？

**先答**

选择器权重完全相同时，再比较的是出现顺序：后出现的声明覆盖先出现的。走到这一步之前，还要先看来源和是否 `!important`，再看有没有 `@layer`。行内样式、ID、类名这些权重本来就不同，不会只靠顺序决定胜负。继承来的值没有选择器权重，只有元素自己没有任何相关声明时才会用到。排查“后写的样式没生效”时，先确认两条规则是不是真的同一档权重。

**深入**

层叠的比较顺序可以记成：先看来源和重要性，再看层，再看权重，最后看顺序。作者样式里，普通声明压不过 `!important`；都是普通声明时，再比选择器权重。权重按 ID、类/属性/伪类、标签/伪元素这三档从左到右比。只有这几档都相同，顺序才出来做裁判。

顺序相同的常见情况：

- 同一个文件里，两条权重相同的规则，后面那条赢
- 两份样式表权重相同，后加载的那份赢
- 同一条规则里，后面的声明覆盖前面的同名声明
- 媒体查询只有在条件成立时才参加比较；条件不成立的规则不参与覆盖

`@layer` 会插在权重前面。对普通作者声明来说，未分层的样式通常高于分层样式；同一层里再比权重和顺序。所以“我这条写在后面却没生效”，有时是因为它在某一层里，被外面未分层的规则压住了，并不是顺序失效。行内 `style` 的权重大于普通选择器。继承值排在更后面：子元素自己只要有一条命中的颜色声明，就不会再用父元素继承来的颜色。

开发者工具的样式面板会把最终生效的规则排在前面，被覆盖的规则划掉。看到划掉时，先看是权重更高，还是同权重但出现更晚，还是进了不同的层，或写了 `!important`。不要靠继续加 `!important` 或把选择器写得更长来抢顺序，这样后面只会更难覆盖。组件默认样式可以用单一类名，或者用 `:where()` 把默认规则的权重降到 0，业务类名就容易盖上去。

还有一种“看起来像优先级相同”的误判：两条规则一个是 `.item`，一个是 `div.item`，后者多了一个标签，权重已经更大。`:is()` 会取参数里最高的权重，也可能把本来同档的规则突然抬高。先把权重算清楚，再谈谁后出现。

**例子**

```css
.button {
  background: #0969da;
}

.button {
  background: #1f883d; /* 权重相同，后出现，最终是绿色 */
}

#app .button {
  background: #0969da; /* 有 ID，权重大于上面两条 */
}
```

```html
<link rel="stylesheet" href="/base.css">
<link rel="stylesheet" href="/theme.css">
```

两份文件里如果都有 `.button { background: ... }`，且权重相同，通常是后加载的 `theme.css` 生效。

**追问**

- 后写的类名为什么还是没生效：先确认权重是否真的相同。选择器里多了标签、属性或 ID，或者前面那条在未分层、带了 `!important`，都会让“后写”失效。
- 两个类选择器冲突时，怎样改才稳：保持权重同级，靠加载顺序和书写顺序决定；默认样式用单类名或 `:where()`，不要靠叠 ID 和 `!important` 抢结果。

## 60. `:nth-child` 和 `:nth-of-type` 有何不同？

**先答**

`:nth-child()` 按父元素下所有元素子节点计数，再检查这个位置上的元素是否匹配选择器。`:nth-of-type()` 只在同一种标签里计数。中间夹了别的标签时，两者选中的节点经常不同。注释和文本节点都不计入序号。选择器 Level 4 还允许 `:nth-child(An+B of S)`，先按 `S` 过滤再计数。

**深入**

两个伪类都可以写成 `odd`、`even`，或 `An+B`。真正容易混的是“数谁”。`:nth-child()` 看的是兄弟列表里的位置：`p:nth-child(2)` 要求第二个元素子节点恰好是 `p`。前面如果先来了一个 `h2`，第一条 `p` 实际是第 3 个子元素，这条规则就不会命中。`:nth-of-type()` 先把同标签收成一组，`p:nth-of-type(2)` 就是第二段 `p`，不管中间插了标题还是别的块。

表格、列表这种子节点类型整齐的结构里，两者结果常常一样。卡片列表里夹了标题、广告位、空状态时，斑马纹要用对选择器。想给“所有卡片里的偶数项”上色，优先类名配合 `:nth-child(even of .card)`，或者 `:nth-of-type()`，不要随手写 `.card:nth-child(even)`。

`:first-child` 等于 `:nth-child(1)`，`:nth-child(-n+1)` 也只命中第一个。`:last-child` 等于 `:nth-last-child(1)`。`:first-of-type`、`:last-of-type` 则按标签分组。动态插入、删除节点后，序号会重算，样式跟着变。读屏和文档大纲看的是真实结构，关键步骤信息应写在真实文本里。

这两个伪类的权重都按一个伪类计算，和类选择器同级。它们只匹配元素，选不中伪元素。Shadow DOM 里的节点也不会被外面的 `:nth-child()` 数进去。

**例子**

```html
<section>
  <h2>通知</h2>
  <p>第一条</p>
  <p>第二条</p>
</section>
```

```css
p:nth-child(2) { }      /* 命中“第一条”，因为它是第 2 个子元素 */
p:nth-of-type(2) { }    /* 命中“第二条” */
p:nth-child(1) { }      /* 不命中，第 1 个子元素是 h2 */
p:nth-child(1 of .item) { } /* Level 4：在匹配 .item 的兄弟里取第 1 个 */
```

**追问**

- 斑马纹写成 `tr:nth-child(even)` 在带表头的表里会不会错：`:nth-child` 只在同一个父元素里计数。表头在 `thead`、数据在 `tbody` 时，`tbody tr:nth-child(even)` 不会把表头算进去。如果表头行和数据行是同一个父级下的兄弟，表头会占掉第 1 号。
- `:nth-child(2 of .card)` 和 `.card:nth-of-type(2)` 一样吗：前者在匹配 `.card` 的兄弟里取第 2 个，类名可以跨标签；后者要求标签相同。列表项全是 `div.card` 时结果接近，结构一混就分开了。

## 61. `:is()`、`:where()`、`:has()` 有什么用？

**先答**

`:is()` 和 `:where()` 用来合并一组选择器，减少重复书写。`:is()` 的权重取参数里最高的那一项，`:where()` 的权重恒为 0，适合写容易被覆盖的默认样式。`:has()` 按子孙、兄弟或后续状态去选当前元素，常被叫做“父选择器”。三个都支持宽容选择器列表：列表里某一项写坏了，其余项仍可生效。

**深入**

旧写法要把 `h1 a, h2 a, h3 a` 拆成三条。现在可以写成 `:is(h1, h2, h3) a`。权重按最具体的参数算：`:is(#nav, .menu) a` 会带上 ID 那一档，覆盖关系可能突然变强。只是想合并标签、又不想抬权重时，用 `:where(h1, h2, h3) a`。做 reset、主题默认值时，`:where()` 很合适，业务类名更容易盖上去。

`:has()` 看的是相对关系。`article:has(img)` 选中内部有图的文章；`label:has(+ input:invalid)` 可以在校验失败时改标签颜色；`li:has(+ .active)` 能碰到“后面那个兄弟处于某状态”的前一项。这补上了 CSS 长期只能向后选、不能回头看父级的缺口。参数里可以用 `>`、`+`、`~` 等组合器，默认是后代关系。

边界要记住。`:is()`、`:where()`、`:has()` 都不能包伪元素。`:has()` 不能再套一层 `:has()`。`:has()` 的权重同样取参数里最高的那份。匹配时浏览器可能要向子树或后续兄弟张望，选择器写得太宽，例如 `body:has(.open)` 再叠加大量节点，样式计算会更重。结构状态更稳的做法仍是给组件加类名；`:has()` 适合标记、表单、少量布局联动。

现代浏览器对这三个选择器的支持已经很完整。要兼容很老的环境时，合并选择器继续拆开写，父级状态改用类名。

**例子**

```css
:where(h1, h2, h3) {
  line-height: 1.3;
}

.card:has(img) {
  padding-top: 0;
}

.field:has(input:invalid) .hint {
  color: #b42318;
}
```

**追问**

- 为什么写了 `:is(#app, .page) .title` 之后，业务类名盖不住：`:is()` 把整条规则的权重抬到了 ID 级。默认样式改用 `:where()`，或避免把 ID 放进 `:is()`。
- `:has()` 能不能替代给父组件加 `is-open`：少量展示联动可以。状态还要给脚本、埋点和无障碍属性用时，类名或 `aria-*` 更清楚，样式只是消费这份状态。

## 62. 属性选择器有哪些常见写法？

**先答**

`[attr]` 表示带有该属性，`[attr=value]` 要求属性值完全相等。`^=`、`$=`、`*=` 分别匹配开头、结尾和包含一段字符；`~=` 按空白分隔的单词匹配，`|=` 匹配整值或“整值加连字符前缀”。还可以加 `i` 做不区分大小写，加 `s` 做区分大小写。属性选择器的权重和类选择器相同。

**深入**

表单和链接是最常见的使用场景。`input[type="checkbox"]`、`[disabled]`、`[aria-expanded="true"]`、`a[href^="https://"]`、`a[href$=".pdf"]` 都能少加一层类名。`[class~="card"]` 匹配 class 列表里的独立单词 `card`，这和 `.card` 接近，但 `.card` 更短，也更常见。`[lang|="zh"]` 能同时命中 `zh`、`zh-CN`、`zh-Hans`。

HTML 里属性名不区分大小写。部分属性值按 HTML 规则本来就不区分大小写，例如 `input` 的 `type`；`id`、类名和多数自定义值仍区分大小写。需要强制时写 `[data-state="Open" i]` 或 `[data-state="Open" s]`。值不是简单标识符时要加引号，例如 `[href*="?"]`。

属性选择器适合“结构和语义已经写在 HTML 上”的情况，例如根据 `type`、`disabled`、`aria-*`、`data-*` 上色。页面皮肤、组件变体更适合类名：结构微调时，`a[href^="http"]` 这类规则容易漏掉协议相对地址、站内下载链，也说不清“这是外链”的业务含义。选择器写太泛，还可能误伤同一页面里的第三方内容。

**例子**

```css
a[href^="https://"][target="_blank"]::after {
  content: "（新窗口）";
}

input[type="email"]:invalid {
  border-color: #b42318;
}

[lang|="zh"] {
  font-family: "Source Han Sans SC", sans-serif;
}
```

**追问**

- `[class~="btn"]` 和 `.btn` 有何差别：多数情况下都能命中带 `btn` 这个单词的元素。`.btn` 是类选择器的常规写法；`[class~="btn"]` 在需要和别的属性条件写在一起时更直观。
- 为什么 `a[href^="http"]` 没标出所有外链：站内也可能用绝对地址，协议相对地址 `//example.com` 也不是以 `http` 开头。外链标记更稳的是模板里直接加类名或 `rel`。

## 63. 相邻兄弟和普通兄弟选择器有何不同？

**先答**

`A + B` 选中紧跟在 `A` 后面的那个兄弟 `B`。`A ~ B` 选中 `A` 之后出现的所有兄弟 `B`。两者都要求同一父元素，并且只向后看。中间的注释和空白文本不影响匹配。它们选不中父级，也选不中前面的兄弟。

**深入**

组合器本身不加权重。`h2 + p` 的意思是：某个 `p` 的前一个元素兄弟必须是 `h2`。标题后的第一段说明、复选框后面的标签，都适合这种“紧挨着”的关系。`h2 ~ p` 会把这个标题后面所有同级 `p` 都选上，适合“从这里开始，后面的同类节点都改样式”。

只能向后看，是这两个选择器的硬边界。想在后面的校验信息出现时改前面的输入框，单靠 `+`、`~` 做不到，这时用 `:has(+ .error)`，或把状态类名加在共同父级上。结构一旦变成输入框外包一层 `div`，原先的 `input + .hint` 就会失效。组件化之后，状态类名通常比兄弟组合器更耐改。

空白文本节点不会把“相邻”拆开。真正拆开相邻关系的，是中间插入了别的元素。`A + B` 只看紧挨着的下一个元素兄弟；`A ~ B` 可以跳过中间其他元素，但那些 `B` 仍须是 `A` 的后续兄弟。

**例子**

```css
/* 标题后的第一段 */
h2 + p {
  margin-top: 8px;
}

/* 标题后的所有同级段落 */
h2 ~ p {
  color: #344054;
}

/* 勾选后改紧随的标签 */
input:checked + label {
  font-weight: 600;
}
```

**追问**

- `input:invalid + .error` 为什么有时一进页就亮：部分浏览器在用户交互前也会按当前值计算 `:invalid`。提示时机通常再叠 `:user-invalid`，或等提交后再加状态类。
- 后面的兄弟出现时，如何改前面的节点：用 `A:has(+ B)` 或 `A:has(~ B)`，或者把 `is-active` 加在父级，再从父级往下写。

## 64. `white-space`、`word-break`、`overflow-wrap` 怎么区分？

**先答**

`white-space` 管空白怎么合并、换行是否保留、文本能不能折行。`word-break` 管单词或汉字内部允许从哪里断开。`overflow-wrap` 管一个本来不断开的长串在即将溢出时能不能拆开。长 URL 撑破卡片时，先保证容器有宽度限制，再考虑 `overflow-wrap`。单行省略还要同时处理 `overflow` 和 `text-overflow`。

**深入**

`white-space` 的常见值：

- `normal`：合并空白，允许折行
- `nowrap`：合并空白，不折行
- `pre`：保留空白和换行，不折行
- `pre-wrap`：保留空白和换行，允许折行
- `pre-line`：合并多余空格，但保留换行符，允许折行
- `break-spaces`：接近 `pre-wrap`，行尾空格也会占位，并可以成为折行点

现在的规范里，`white-space` 还可以看成 `white-space-collapse` 和 `text-wrap` 的简写。面试先把上面六个值讲清楚就够用。

`word-break` 常见值是 `normal`、`break-all`、`keep-all`。`break-all` 允许在任意两个字符之间断开，英文单词也会被拦腰切开。`keep-all` 会尽量不在汉字之间断开，中文更像按词或标点寻找断点；容器很窄时，长句可能溢出。`word-break: break-word` 已经废弃，历史上各浏览器的实现也不完全一致，新代码改用 `overflow-wrap`。

`overflow-wrap` 以前叫 `word-wrap`。`break-word` 只在一行放不下时才拆长串，计算最小内容宽度时，仍可能按“整个长词”来算，Flex 子项因此继续撑破布局。`anywhere` 引入的断点会参与最小宽度计算，长串更容易被收进容器。两者都不会像 `break-all` 那样，在一行明明放得下时也把单词切开。

中文默认就可以在字与字之间折行。把英文那套 `break-all` 套到中文正文上，标点和中英混排更容易难看。需要连字符时，另看 `hyphens`，它和“溢出时强制拆开”不是同一件事。

**例子**

```css
.article {
  overflow-wrap: break-word;
}

.url {
  overflow-wrap: anywhere;
}

.token {
  white-space: nowrap;
}

.log {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}
```

**追问**

- 单行省略为什么三句都要写：`overflow: hidden` 裁切，`white-space: nowrap` 禁止折行，`text-overflow: ellipsis` 才有省略号。容器还要有确定宽度。
- 长链接把 Flex 卡片撑破，只加 `overflow-wrap: break-word` 够不够：先给文本容器 `min-width: 0`，再视情况改用 `anywhere`。`break-word` 不一定改变最小内容宽度。

## 65. `object-fit` 有哪些常用值？

**先答**

`object-fit` 用在 `img`、`video` 这类替换元素上，决定内容怎样放进已经给定的宽高盒子。`fill` 是默认值，会拉伸铺满，可能变形；`contain` 保持比例完整放入，可能留边；`cover` 保持比例铺满盒子，多出来的部分裁掉。`none` 用内容原本大小，`scale-down` 在 `none` 和 `contain` 里取更小的那种。裁切位置用 `object-position` 调。

**深入**

`object-fit` 生效的前提是元素自己有确定的宽和高。只写 `width: 100%`、高度仍由图片撑开时，盒子跟着内容走，看不出 `cover` 或 `contain` 的差别。头像、封面、视频封面位通常先固定盒子，再让图片填进去。

`fill` 会改宽高比，人脸和商品图容易被拉扁。`contain` 适合必须看全貌的图，例如证件、图表、商品细节；留边颜色跟盒子背景走。`cover` 适合头像和卡片封面，要配合 `object-position` 保住人脸或主体，默认居中。`none` 可能溢出盒子，通常再加 `overflow: hidden`。`scale-down` 不会把小图放大，适合尺寸不一的图标列表。

它和 `background-size` 很像，但对象不同：`object-fit` 管替换元素的内容，`background-size` 管背景图。内容图继续用 `img`，才能保留 `alt`、`srcset` 和懒加载。`object-fit` 不改变图片的固有比例信息，布局上仍建议写 `width`、`height` 或 `aspect-ratio`，减少图片到达前后的跳动。

**例子**

```css
.avatar {
  width: 64px;
  height: 64px;
  object-fit: cover;
  object-position: center 20%;
  border-radius: 50%;
}

.diagram {
  width: 100%;
  height: 240px;
  object-fit: contain;
  background: #f2f4f7;
}
```

**追问**

- 写了 `object-fit: cover` 却看不出裁切：先查元素有没有同时具备宽和高。替换元素的盒子如果仍由内容决定，裁切没有参照。
- 背景图能不能用 `object-fit`：背景图用 `background-size: cover / contain`。`object-fit` 留给 `img`、`video` 这类替换内容。

## 66. 背景图和 `img` 怎么选？

**先答**

传达信息的图用 `img`，或放进 `picture`。装饰纹理、氛围底图用 CSS 背景。`img` 能写 `alt`，能进文档语义，也能用 `srcset`、`sizes`、`loading="lazy"`。背景图默认不占内容语义，适合叠多层、控制裁切和定位。打印、读屏和搜索引擎对这两种图的处理也不一样。

**深入**

判断标准是：这张图拿掉以后，用户是否丢失信息。商品主图、头像、图表、说明截图都属于内容，应该用 `img`，并写有意义的 `alt`。纯装饰图如果必须用 `img`，写空 `alt=""`，让读屏跳过。背景图不会生成可访问名称，读屏也不会把它当成图片朗读，所以不能把关键文字做进背景图里。

`img` 的工程能力更完整。响应式可以用 `srcset` 和 `sizes`，艺术指导用 `picture` 换图。宽高属性或 `aspect-ratio` 能先占位，减轻布局偏移。浏览器也更容易按内容图去做懒加载和优先级提示。背景图的加载跟样式走，首屏大背景更容易拖慢绘制；需要时用预加载，并准备尺寸合适的图。

背景图擅长表现层：`background-size`、`background-position`、多层叠加、渐变和颜色叠在一起。它不参与替换元素那套 `object-fit`。打印时，浏览器常常默认不输出背景图和背景色，合同、工单如果依赖底色分区，要在打印样式里单独打开，或改成边框和文字。

空 `div` 只靠背景图当主图，对键盘、读屏和图片搜索都不友好。内容图用 HTML，装饰图用 CSS，边界最清楚。

**例子**

```html
<img
  src="cover-800.jpg"
  srcset="cover-800.jpg 800w, cover-1600.jpg 1600w"
  sizes="(max-width: 600px) 100vw, 800px"
  alt="春季新品封面：亚麻衬衫与草编包"
  width="800"
  height="450"
>
```

```css
.hero {
  background:
    linear-gradient(rgb(15 23 42 / 45%), rgb(15 23 42 / 45%)),
    url("hero-texture.jpg") center / cover;
}
```

**追问**

- 装饰性插画用 `img alt=""` 还是背景图：两种都可以。需要懒加载、固定宽高占位时，空 `alt` 的 `img` 更省事；需要多层叠加和复杂定位时，背景图更合适。
- 背景图为什么打印出来是空白：先查打印对话框有没有勾选背景，再在 `@media print` 里设 `print-color-adjust: exact`，关键信息仍应落在真实文本或 `img` 上。

## 67. 线性渐变和径向渐变怎么写？

**先答**

渐变在 CSS 里是一种图像，常用在 `background`、`mask` 上。`linear-gradient()` 沿一条直线过渡颜色，方向可以写 `to right`、角度或默认向下。`radial-gradient()` 从一点向外扩散，形状可以是圆或椭圆。还可以写色标位置、重复渐变，以及 `conic-gradient()`。透明过渡时，尽量让透明色带着目标色的色相，避免中间发灰。

**深入**

线性渐变的方向：不写时默认 `to bottom`。`to top right` 指向右上角。角度 `0deg` 指向上方，顺时针增加，`90deg` 指向右侧。色标可以只写颜色，也可以写百分比或长度。两个色标落在同一位置时，会出现硬边，适合做条纹和分割，不必再切图。

```css
background: linear-gradient(135deg, #0f172a 0%, #1d4ed8 55%, #38bdf8 100%);
background: linear-gradient(to right, #111 0 40%, #eee 40% 100%);
```

径向渐变默认形状跟盒子走，盒子不是正方形时常常是椭圆。要正圆就写 `circle`。位置用 `at`：`radial-gradient(circle at 20% 30%, #fff, transparent 60%)`。尺寸关键字有 `closest-side`、`farthest-corner` 等，用来决定渐变在碰到盒子哪条边时结束。

`repeating-linear-gradient()`、`repeating-radial-gradient()` 适合纹理。`conic-gradient()` 按角度扫一圈，适合饼图、色环、加载指示。渐变可以和普通背景图叠在同一条 `background` 里，先写的层在上面。

插值空间会影响过渡是否发脏。传统 sRGB 里，`red` 到 `transparent` 可能经过半透明黑，中间发灰。更稳的写法是 `rgb(255 0 0 / 0%)` 这种带着原色的透明。支持较好的环境还可以写 `linear-gradient(in oklab, ...)`，让中间色更均匀。渐变不能拿来当 `color` 的值；文字渐变通常靠背景裁切到字形，并准备纯色回退。

**例子**

```css
.banner {
  background:
    radial-gradient(circle at 80% 20%, rgb(56 189 248 / 45%), transparent 40%),
    linear-gradient(120deg, #0f172a, #1e3a8a);
}

.stripe {
  background: repeating-linear-gradient(
    -45deg,
    #f8fafc 0 8px,
    #e2e8f0 8px 16px
  );
}
```

**追问**

- `90deg` 和 `to right` 是否一样：在默认角度体系里，`90deg` 就是向右。`to right` 在书写方向变化时仍表示“向右”，角度则按当前渐变角度规则计算。常规横排页面里两者看起来相同。
- 文字怎么做渐变色：常见写法是背景渐变再 `background-clip: text`，并把文字填充设成透明。要保留纯色回退，并检查选中文本、高对比模式是否还能读。

## 68. 什么是 `will-change`？为什么不能滥用？

**先答**

`will-change` 用来提示浏览器：这个元素接下来很可能改哪些属性，方便提前做优化准备。对 `transform`、`opacity` 这类属性，浏览器常常会提前把元素提升到独立合成层。层会占内存，数量一多，准备成本和合成成本都会上去。它适合短时间、确有连续变化的元素，用完应恢复。不要把它当成“全局加速开关”。

**深入**

浏览器平时按需决定要不要分层。`will-change: transform` 等于提前打招呼，减少动画第一帧才临时建层造成的顿挫。这对即将拖动的面板、马上要播的位移有效。如果元素其实很少动，这层就一直留着，内存和合成都要付账。

滥用的常见后果：

- 很多元素同时提升，显存上涨，低端手机更容易掉帧
- 层的纹理要按尺寸和设备像素比分配，大面积元素更贵
- `will-change: transform` 可能让该元素成为固定定位的包含块，内部 `position: fixed` 改参照
- 它也会创建层叠上下文，原先正常的 `z-index` 比较可能突然变样

规范里的建议是把它当最后手段：已经观察到动画卡顿，并且知道接下来会变什么，再加。更稳的写法是交互前用脚本加上，结束或 `transitionend` 后去掉。样式表里长期写在大量 `.card` 上，收益通常很小。

`will-change: auto` 是默认值。`will-change: contents`、一次声明很多属性，都会让浏览器做更重的准备。只写出真正会变的属性。`transform`、`opacity` 之外的属性，即使提示了，也不保证能避开布局。

**例子**

```css
.drawer {
  transform: translateX(100%);
  transition: transform 0.25s ease;
}

.drawer.is-ready {
  will-change: transform;
}

.drawer.is-open {
  transform: translateX(0);
}
```

```js
drawer.classList.add('is-ready');
drawer.classList.add('is-open');
drawer.addEventListener('transitionend', () => {
  drawer.classList.remove('is-ready');
});
```

**追问**

- 给所有卡片加 `will-change: transform` 会更流畅吗：通常不会。静止卡片白白占层，滚动时合成负担更大。只给正在动或即将动的那一层加。
- 加了 `will-change: transform` 之后弹层错位：查这个元素是不是成了 `fixed` 的包含块。弹层挂到 `body`，或动画结束后清掉 `will-change` 和残留的 `transform`。

## 69. 什么是硬件加速？有什么代价？

**先答**

前端说的硬件加速，通常指浏览器把某些元素提升到独立合成层，交给 GPU 做位移、透明度这类合成，减少每帧重绘整页。`transform`、`opacity` 动画更容易走到这条路径。层要按尺寸占用内存，层太多会增加合成和上传成本，移动端更明显。它能改善部分动画，也会带来模糊、层级和定位上的副作用。

**深入**

一帧画面大致经过样式、布局、绘制、合成。改 `left`、`width` 常常要重新布局。元素如果已经在独立层上，只改 `transform` 或 `opacity` 时，浏览器有机会只更新这一层的位置和透明度，周围内容不用跟着重画。这就是大家说“开了加速所以更顺”的来源。

提升成层的常见原因包括：正在运行的 `transform` / `opacity` 动画、`will-change`、`video`、`canvas`、部分 3D 变换，以及浏览器自己的判断。老办法 `translateZ(0)`、`translate3d(0,0,0)` 是在逼浏览器建层，现在不必默认这么写。浏览器已经能把不少 2D 变换动画直接合成。

代价要算清楚。每一层的纹理大约跟宽、高、设备像素比的平方成正比，全屏大层很贵。层多了以后，GPU 要合成的次数上升，滚动和动画都可能更慢，这叫层爆炸。文字如果在不合适的时机被栅格化，再被非整数缩放，会发虚。层还会创建层叠上下文；祖先一旦有了 `transform`，内部 `fixed` 不再相对视口。

所以优化顺序通常是：先减少布局抖动，动画优先 `transform` 和 `opacity`，用性能面板看是绘制慢还是合成慢，再决定要不要短暂提升某一层。把“硬件加速”理解成永远更快，会在中低端机器上得到相反结果。

**例子**

```css
.toast {
  opacity: 0;
  transform: translateY(8px);
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.toast.is-in {
  opacity: 1;
  transform: translateY(0);
}
```

**追问**

- 为什么动画已经用了 `transform`，页面还是卡：可能同时在改布局属性，或者一次动了太多大层，也可能主线程被脚本占满。先看性能面板里的 Layout、Paint、Composite，不要只加 `translateZ(0)`。
- 文字动画后发虚怎么办：检查层是否被非整数缩放，动画结束是否还留着 `transform`，以及字号和设备像素比。能不提升的静止文字，就让它留在普通绘制里。

## 70. CSS 如何画三角形？

**先答**

最常见的办法是把宽高设为 0，四边边框做透明，只给其中一边上色，利用边框斜接形成三角。方向由着色的那一边决定。需要任意角度、缺角或可拉伸的形状时，用 `clip-path: polygon()` 更直观。图标、箭头如果还要考虑清晰度和无障碍，优先 SVG。伪元素常用来把三角挂在气泡、提示框旁边。

**深入**

边框法依赖的是：相邻边框交界处是斜线。宽高为 0 时，盒子只剩下边框，一条边着色、其余透明，看起来就是等腰三角。想做直角三角，可以只保留相邻两边的宽度组合。`box-sizing` 在宽高为 0 时影响不大，但给元素再加 padding 会把形状撑歪。

```css
.arrow-down {
  width: 0;
  height: 0;
  border-left: 8px solid transparent;
  border-right: 8px solid transparent;
  border-top: 8px solid #344054;
}
```

上面这段是朝下的三角：左右透明边决定底边宽度，上边实色决定高度。朝上就改成给 `border-bottom` 上色。三角的可点击区域是边框围成的盒子，往往比视觉尖角更大或更怪，交互控件不要只靠这个尖角当热区。

`clip-path` 按坐标裁出多边形，宽高可以按正常盒子来设，旋转、缩放也更好控。它会裁掉轮廓外的阴影和点击，焦点环如果画在元素自己身上，也可能被裁掉。渐变也能拼出三角，适合装饰，维护成本通常高于 `clip-path`。

气泡箭头常用 `::before` / `::after`：一个做实色三角，一个做略大的描边三角叠在后面。重要信息不要只靠伪元素传达。需要跟随主题色、支持高分屏缩放的箭头，SVG 或图标字体更稳，也更容易做 `aria-hidden`。

**例子**

```css
.tooltip::after {
  content: "";
  position: absolute;
  left: 16px;
  bottom: -6px;
  width: 12px;
  height: 12px;
  background: #fff;
  clip-path: polygon(0 0, 100% 0, 50% 100%);
}
```

**追问**

- 边框三角怎样改大小：同时改透明边的左右宽度和着色边的厚度。只改其中一组，角度会变。
- `clip-path` 裁掉阴影怎么办：阴影画在父级或外包一层未裁切的元素上，或者改用 `filter: drop-shadow()`，并在目标浏览器看裁切后的效果。

## 71. 什么是 CSS 包含块？

**先答**

包含块是用来计算元素尺寸、百分比和定位偏移的那块参照矩形。普通流里的盒子，包含块通常是最近块容器祖先的内容区。绝对定位元素的包含块，是最近一个能成为绝对定位参照的祖先的内边距边。固定定位多数时候相对视口，祖先一旦带上 `transform`、`filter` 等属性，就会改成相对那个祖先。百分比宽高、`top` / `left` 算错，多半是包含块找错了。

**深入**

先分清元素怎么定位。

普通流、相对定位、浮动：包含块一般由最近的块容器祖先建立，参照它的内容边。`width: 50%` 就是这块内容宽度的一半。垂直方向的百分比高度，还要求包含块高度是明确的；父级高度由内容撑开时，`height: 100%` 常常失效。

绝对定位：浏览器向上找第一个“合格”祖先。常见条件包括 `position` 不是 `static`，以及 `transform`、`perspective`、`filter`、`backdrop-filter` 不是 `none`，`contain: layout`、`paint`、`strict`、`content`，还有 `will-change` 声明了 `transform` 这类属性。`container-type` 不为 `normal` 时，也会带来布局包含。找到后，包含块是该祖先的内边距边，也就是 padding edge，边框不算进去。一个祖先都找不到时，参照初始包含块，通常就是视口相关的那块区域。

固定定位：默认包含块是视口。祖先如果带上变换、滤镜，或 `contain: layout` / `paint` 这类包含，固定元素会改以该祖先为包含块，看起来就像跟着卡片跑。`position: relative` 本身通常不改变 `fixed` 的参照，这是它和绝对定位的关键差别。

还有几条容易漏的计算规则。`margin`、`padding` 的百分比，即使是上下方向，也相对包含块的宽度。绝对定位里 `top`、`bottom` 的百分比相对包含块高度，`left`、`right` 相对宽度。`sticky` 的偏移相对它的滚动容器和阈值，不要把它的包含块规则直接套成 `absolute`。

排查“元素跑偏”时，先在开发者工具里看它的定位方式和祖先链：谁写了 `relative`，谁留下了 `transform`，百分比的父级高度是否明确。数值本身往往没有写错。

**例子**

```css
.card {
  position: relative; /* 成为内部 absolute 的包含块 */
}

.card .badge {
  position: absolute;
  top: 8px;
  right: 8px;
}

.panel {
  transform: translateZ(0); /* 内部 fixed 可能改相对 .panel */
}
```

**追问**

- 绝对定位的 `top: 50%` 为什么没到父级中线：先确认包含块是谁。定位祖先如果没有在流内容，高度可能被算成 0，这时 50% 也是 0。普通流里的 `height: 100%` 则更严，包含块高度是 `auto` 时常常直接失效。
- `fixed` 遮罩跟着轮播滑动：查轮播或祖先有没有 `transform`、`filter`、`will-change`。有的话，把遮罩移出该祖先。

## 72. 什么是逻辑属性？

**先答**

逻辑属性按书写方向和行进方向来描述间距、尺寸和位置，例如 `margin-inline`、`padding-block`、`inset-inline-start`、`inline-size`。物理属性把边写死成 `left`、`top`、`width`。横排从左到右的页面里，两者常常看起来一样；页面改成从右到左，或改成竖排时，逻辑属性会跟着轴走。做国际化和可复用组件时，间距和定位优先用逻辑属性。

**深入**

CSS 把方向拆成两条轴。行内轴沿着文字前进，块轴沿着行往下堆。再区分 start 和 end：行内起点是一行文字开始的地方，块起点是一块内容开始的地方。

常见横排、`direction: ltr` 时：

- `inline-start` 对应左边，`inline-end` 对应右边
- `block-start` 对应上边，`block-end` 对应下边
- `inline-size` 对应宽度，`block-size` 对应高度

`direction: rtl` 时，行内起点改到右边，`margin-inline-start` 会自动变成右边距。`writing-mode: vertical-rl` 时，行内轴和块轴对调，原来的“左右 padding”不再等于行内方向的 padding。组件如果写死 `padding-left`，换语言或换排版就要再写一套覆盖。

常用对应关系：

- `margin-left` → `margin-inline-start`
- `padding: 8px 12px` 这种物理简写，可改成 `padding-block` / `padding-inline`
- `top` / `left` → `inset-block-start` / `inset-inline-start`，四边可用 `inset`
- `width` / `height` → `inline-size` / `block-size`
- `text-align: left` → `text-align: start`
- `border-left` → `border-inline-start`

逻辑属性解决的是“跟着书写模式走的盒模型边”。背景图位置、`transform: translateX()`、阴影偏移、图标朝向，不会自动镜像，这些仍要单独处理。`float: left` 也有对应的 `inline-start` 值。Flex 和 Grid 的 `start` / `end` 已经是逻辑方向，和逻辑属性是同一套思路。

现代浏览器对常用逻辑属性支持已经完整。团队可以在新组件里默认写逻辑属性，旧代码按页面是否真的要做 RTL 或竖排再逐步替换。

**例子**

```css
.nav-item {
  padding-inline: 12px;
  margin-inline-end: 8px;
  border-inline-start: 3px solid transparent;
}

.badge {
  position: absolute;
  inset-block-start: 8px;
  inset-inline-end: 8px;
}

.sidebar {
  inline-size: 240px;
}
```

**追问**

- 只把 margin 改成逻辑属性，RTL 页面就完成了吗：间距会对，但图标方向、阴影、`translateX`、绝对定位如果仍写物理值，还会反。切到 `dir="rtl"` 后要整页看一遍。
- `margin-inline: auto` 能做什么：在当前行内方向上把剩余空间分到两侧，横排页面里就是水平居中，RTL 下同样成立。

## 73. CSS 计数器能做什么？

**先答**

CSS 计数器可以按文档结构自动生成编号，适合标题序号、步骤条、图表编号这类展示型序号。常用 `counter-reset` 开一个计数器，`counter-increment` 递增，再用 `counter()` 或 `counters()` 写进 `content`。嵌套列表可以用 `counters()` 拼出 `1.2.3` 这种层级号。真正的有序列表仍优先用 `ol`，计数器负责样式，语义交给 HTML。

**深入**

计数器活在元素树上，按文档顺序走。父级 `counter-reset: step` 会在这个作用域里把 `step` 置 0，或置成指定值。子元素每执行一次 `counter-increment: step`，序号加一。伪元素里写 `content: counter(step)`，就能把当前值显示出来。`counter()` 还可以指定列表样式，例如 `counter(step, cjk-decimal)`。

嵌套时，每个 `ol` 或每个章节容器都可以重新 `counter-reset`。`counters(section, ".")` 会把祖先上同名计数器的值用点号连起来，适合多级列表。标题层级不同时，也可以像例子那样用两个计数器拼出 `1.2`。标题编号如果只靠 CSS，目录跳转和复制出来的纯文本不一定带上这些生成数字，重要序号最好同时出现在真实文本里，或确认产品能接受“仅视觉编号”。

`@counter-style` 可以自定义符号、前缀、后缀，扩展 `list-style-type`。`counter-set` 能把计数器设成某个值，适合中途改号。这些能力比手写死 `1、2、3` 更耐增删：中间插入一节，后面的序号会跟着变。

边界也明确。计数器生成的内容默认不进入无障碍名称的可靠来源，读屏对 `::before` 的处理也不完全一致。步骤的“第 2 步，共 5 步”如果影响操作，应写在可见文本或 `aria` 信息里。计数器只能显示数字或自定义符号，不能替代业务状态。打印和阅读模式里，也要确认生成序号还在。

**例子**

```css
.steps {
  counter-reset: step;
}

.steps > li {
  counter-increment: step;
}

.steps > li::before {
  content: counter(step);
}

.outline {
  counter-reset: section;
}

.outline h2 {
  counter-increment: section;
  counter-reset: subsection;
}

.outline h2::before {
  content: counter(section) " ";
}

.outline h3 {
  counter-increment: subsection;
}

.outline h3::before {
  content: counter(section) "." counter(subsection) " ";
}
```

**追问**

- 有了 CSS 计数器，还要不要用 `ol`：要。`ol` 表达“这是有序列表”，计数器只改外观。`list-style: none` 之后用计数器重绘序号时，列表语义仍在。
- 中间插入一项后序号乱了：查有没有在正确的祖先上 `counter-reset`，以及递增是写在项目上还是写在伪元素上。伪元素可以 `counter-increment`，但作用域要和重置对得上。

## 74. 如何自定义滚动条样式？

**先答**

标准写法是 `scrollbar-width` 和 `scrollbar-color`，分别控制粗细和滑块、轨道颜色。WebKit 体系还可以用 `::-webkit-scrollbar` 一族伪元素做更细的造型。滚动条可以弱化，但要让人看出这里还能滚。完全隐藏前，先确认还有别的滚动提示。布局跳动可以用 `scrollbar-gutter: stable` 预留槽位。

**深入**

现在 Chrome、Edge、Firefox、Safari 都已经支持标准属性，优先写它们，兼容面更整齐：

```css
.panel {
  overflow: auto;
  scrollbar-width: thin; /* auto | thin | none */
  scrollbar-color: #98a2b3 #f2f4f7; /* 滑块 轨道 */
}
```

`scrollbar-width: none` 会把滚动条藏起来，触控板和滚轮仍可能滚动，但鼠标用户不容易发现溢出。后台表格、代码块如果隐藏滚动条，至少保留边缘渐隐、箭头或“可滚动”文案。移动端很多系统本来就是覆盖式细滚动条，强行画一条很宽的轨道，会和系统习惯打架。

需要圆角滑块、轨道边距、悬停变色时，再补 WebKit 伪元素：`::-webkit-scrollbar`、`::-webkit-scrollbar-thumb`、`::-webkit-scrollbar-track`、`::-webkit-scrollbar-button`。这些不是标准选择器。Chrome 里一旦同时写了 `scrollbar-width` 或 `scrollbar-color`，WebKit 伪元素可能被忽略，两套不要指望叠出更细的效果。需要精细造型时，按目标浏览器选一套主方案。

`overflow: overlay` 已经废弃，不要再用它追求“滚动条不占宽度”。经典滚动条会占布局宽度，macOS 覆盖式滚动条往往不占。同一套 `width: 100%` 在两种系统上，内容区可能差出一条滚动条。`scrollbar-gutter: stable` 可以始终留出槽，减少滚动条出现时的左右跳动。

自定义样式还要照顾对比度。滑块和轨道颜色太接近，弱视用户很难拖。高对比模式、强制色彩模式下，系统可能改写滚动条外观，不要把“能不能滚”只建立在自定义颜色上。

**例子**

```css
.panel {
  overflow: auto;
  scrollbar-gutter: stable;
  scrollbar-width: thin;
  scrollbar-color: #667085 #f2f4f7;
}

.panel::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

.panel::-webkit-scrollbar-thumb {
  background: #667085;
  border-radius: 999px;
}

.panel::-webkit-scrollbar-track {
  background: #f2f4f7;
}
```

**追问**

- 只写了 `::-webkit-scrollbar`，Firefox 里没变化：先补 `scrollbar-width` 和 `scrollbar-color`。WebKit 伪元素不能当成全浏览器方案。
- 滚动条一出现，页面左右抖一下：给滚动容器加 `scrollbar-gutter: stable`，或接受覆盖式滚动条在不同系统上的差异，避免按某一种系统把宽度写死。

## 75. `print` 样式有什么用？

**先答**

`@media print` 用来控制打印和“另存为 PDF”时的版面。常见做法是隐藏导航、按钮、广告，调整颜色和字号，避免关键块被拆到两页。`@page` 可以设纸张边距和尺寸。浏览器默认常常不打印背景图和背景色，链接地址也不会自动出现在纸上。合同、发票、工单、成绩单这类页面，值得单独写一份打印样式。

**深入**

屏幕上有用的东西，纸上往往是干扰。打印样式里先藏掉 `nav`、工具栏、页脚链接、弹层和“打印”按钮自己。正文改成适合阅读的字号和行高，颜色尽量深字浅底。需要保留分区底色时，写 `print-color-adjust: exact`，并提醒用户在打印对话框里打开背景图形；更稳的办法是用边框和标题把结构写清楚，少依赖底色。

链接在纸上点不了。对外部链接，可以用 `a[href]::after { content: " (" attr(href) ")"; }` 把地址打出来。站内锚点和 `javascript:` 链接不要原样打出一长串无意义地址。表单控件打印效果因浏览器而异，关键数据应同时有纯文本展示。

分页用 `break-before`、`break-after`、`break-inside`。标题和随后的第一段不要拆开，卡片、表格行、图片说明尽量 `break-inside: avoid`。长表可以让 `thead { display: table-header-group; }`，部分浏览器会在每页重复表头。`position: fixed` 的页眉页脚在打印时可能每页重复出现，也可能位置错乱，打印样式里通常改回普通流。

`@page { size: A4; margin: 16mm; }` 控制纸面。屏幕上的 `px` 到纸上会再经过浏览器缩放，打印预览里要看实际分页，不能只看开发者工具的窄屏模拟。背景、阴影、动画在打印中应关掉或简化。`print` 样式不影响屏幕布局，但同一份 HTML 要能在两种媒介里都读得通。

**例子**

```css
@media print {
  nav,
  .toolbar,
  .no-print {
    display: none;
  }

  body {
    color: #000;
    background: #fff;
  }

  a[href^="http"]::after {
    content: " (" attr(href) ")";
    font-size: 12px;
  }

  h2,
  h3,
  table,
  img {
    break-inside: avoid;
  }

  thead {
    display: table-header-group;
  }
}

@page {
  size: A4;
  margin: 16mm;
}
```

**追问**

- 打印预览里背景色没了：先查用户是否关闭了背景打印，再加 `print-color-adjust: exact`。关键分区仍建议用边框，避免信息只靠底色。
- 为什么表格打到一半被切断：给行或整块加 `break-inside: avoid`，并在预览里看纸张宽度。列太多时，打印样式里可以缩小字号、隐藏次要列，或改横向纸张。

## 76. CSS-in-JS 的优缺点是什么？

**先答**

CSS-in-JS 把样式写进组件脚本，用 JS 生成或绑定类名。好处是样式和组件放在一起，动态值、主题和删除组件时带走样式都比较顺。运行时方案会在浏览器里算样式、插样式表，有额外的执行和体积成本。编译期方案能在构建时抽出 CSS，开销更接近普通样式文件。选哪一种，要看渲染方式、动态主题需求和团队对 CSS 的掌握程度。

**深入**

运行时库，例如传统的 styled-components、Emotion，会在组件渲染时根据 props 算出样式，再插入页面。动态按钮颜色、根据状态切换的复杂规则写起来直接，TypeScript 也能给样式 props 做类型。代价是首屏要执行这些逻辑，服务端渲染还要把关键 CSS 抽出来，否则容易闪一下无样式内容。样式插入顺序一乱，覆盖关系就难查。包体积里也会带上运行时。

编译期或零运行时方案，例如 Linaria、vanilla-extract，以及一些新的 React 样式方案，在构建阶段生成静态 CSS。浏览器拿到的仍是普通样式表，缓存和性能更接近 CSS Modules。动态部分通常收成 CSS 变量，或少量内联样式。写法上不如“任意 JS 表达式都能进样式”那么自由。

优点可以概括成：局部作用域、和组件同文件、主题令牌好传递、删组件时不容易留下死样式。缺点也集中：运行时成本、调试时类名和源码对不上、服务端渲染和流式渲染更绕、同一页面混用多套方案时权重和主题变量会打架。React Server Components 这类默认在服务端跑组件的模式，对依赖浏览器端插入样式的运行时库尤其不友好。

CSS Modules、工具类、原生 CSS 嵌套和 `@layer`，已经能解决很多局部作用域问题。项目如果主要是静态样式，不必为了“跟组件走”上运行时 CSS-in-JS。已经在用的项目，先统一一种方案，动态值尽量走 CSS 变量，避免每个渲染都生成一份新的全局样式。

**例子**

```jsx
// 运行时：样式跟 props 走，渲染时生成类名
const Button = styled.button`
  background: ${(p) => (p.primary ? "#1d4ed8" : "#e2e8f0")};
`;
```

```css
/* 更常见的折中：组件类名 + CSS 变量 */
.button {
  background: var(--button-bg, #e2e8f0);
}
.button--primary {
  --button-bg: #1d4ed8;
}
```

**追问**

- 新项目还要不要上运行时 CSS-in-JS：先看有没有必须在渲染期用 JS 算出整段样式的需求。静态样式用 CSS Modules、原生 CSS 或工具类通常更轻。已有团队规范时，跟现有方案走。
- CSS-in-JS 如何避免主题切换时整页重算：把颜色、间距收成 CSS 变量，切换主题只改变量，少根据 props 重新生成大量类名。

## 77. `line-height` 为什么常写无单位数字？

**先答**

无单位的 `line-height` 是相对当前元素字体大小的倍数。子元素继承的是这个倍数，字号变了，行高会跟着变。写成 `px`、`em` 或百分比时，子元素继承的是已经算死的长度，子级字号更大时，行距可能不够，文字还会挤到一起。正文常用 `1.5` 左右，标题可以略紧。无单位写法让继承更符合排版直觉。

**深入**

假设父级 `font-size: 16px; line-height: 1.5`，父级用到的行高是 `24px`。子级如果是 `12px` 的说明文字，继承倍数 `1.5`，行高变成 `18px`。如果父级写的是 `line-height: 24px`、`1.5em` 或 `150%`，计算值都是长度，子级往往直接继承 `24px`。子级字号若变成 `20px`，`24px` 的行高只剩一点点空隙，多行文字会显得挤，甚至重叠。

这就是“常写无单位数字”的原因：继承的是比例，行盒跟着各自的字号走。`em` 会先按当前元素的字号算出长度，再把这个长度传给后代，和 `px` 是一类问题。百分比同样先算成长度再继承。

`line-height` 还决定行内盒子的高度基础。单行按钮、图标对齐、多行文本的行距，都受它影响。字体的 `normal` 行高因字体而异，常见大约在 1.2 附近，正文如果直接用 `normal`，不同系统字体下疏密会不一致，所以正文更常写明确倍数。

可访问性上，正文行高建议至少到 1.5，段间距也要够，方便阅读障碍用户跟行。行高过大，段落会散；过小，汉字的上下结构容易显得挤。标题字号大，行高可以降到 1.2 到 1.3。无单位数字只解决继承，具体数值仍要按字体和字号看。

**例子**

```css
body {
  font-size: 16px;
  line-height: 1.5; /* 子元素继承倍数 */
}

h1 {
  font-size: 32px;
  line-height: 1.25;
}

.note {
  font-size: 12px; /* 行高约为 18px，不用再写死 */
}
```

**追问**

- `line-height: 1.5em` 和 `1.5` 差在哪：当前元素上，两者用到的行高常常相同。差别在继承：`1.5em` 传下去的是长度，`1.5` 传下去的是倍数。
- 按钮文字看起来偏上或偏下：先查行高、字体和 `padding` 是否对称，再查是不是混进了图标的基线对齐。单行控件也可以用 Flex 居中，少和行高较劲。

## 78. `vertical-align` 为什么对 `inline` 元素更明显？

**先答**

`vertical-align` 作用在行内级盒子和表格单元格上，用来决定它们在一行里怎样对齐。普通块级盒子不走这套行内排版，所以给 `div` 写 `vertical-align` 通常看不出效果。图片、图标、`inline-block` 和旁边的文字，最容易暴露基线、中线对不齐。默认值是 `baseline`，图片下方那条空隙也多半来自这里。现在做一组控件对齐，更常用 Flex 或 Grid。

**深入**

一行文字会形成行盒。行内元素默认按基线对齐，也就是字母坐落的那条线。汉字、图标、输入框和文字混排时，各自的基线位置不同，看起来就会高低不齐。`vertical-align: middle` 并不是“相对行盒垂直居中”，它把元素的中线对准父级基线加上半个 x 高度，所以常常还是略偏。`top`、`bottom`、`text-top`、`text-bottom` 对齐的参照也不一样，改一个值要看整行。

替换元素 `img` 默认也是行内级，基线落在图片底边，行盒还要给文字的下伸部分留空，于是图片底下出现几像素缝。处理办法包括：`img { vertical-align: middle; }` 或 `bottom`，`img { display: block; }`，或者父级用 Flex。`line-height: 0` 也能去掉缝，但父级里如果还有文字，行高会被一起压掉。

`inline-block` 可以设宽高，仍然参与行内对齐，所以一排按钮、标签对不齐时，`vertical-align` 会突然变得很明显。表格单元格里，`vertical-align` 管的是单元格内容在格子中的上下位置，这是另一套常见用法。

块级布局、Flex、Grid 里，交叉轴对齐交给 `align-items`、`align-self`。继续给 Flex 子项写 `vertical-align`，通常无效，因为子项已经不是按行内基线排的。面试时把这句话讲清楚：`vertical-align` 显眼，是因为目标本来就在一行里；元素一旦改成块级或 Flex 子项，这套规则就换掉了。

**例子**

```css
.icon {
  width: 16px;
  height: 16px;
  vertical-align: -0.15em;
}

.thumb {
  display: block; /* 去掉图片下方基线空隙 */
}

.row {
  display: flex;
  align-items: center;
  gap: 8px;
}
```

**追问**

- `vertical-align: middle` 为什么还是不居中：它把元素中线对准父级基线加上半个 x 高度。图标和文字要严格居中时，用 Flex 的 `align-items: center` 更直接。
- 为什么给父级 `div` 写 `vertical-align` 没用：这个属性不负责块级盒子在父级里的上下位置。要居中块级盒子，用 Flex、Grid、绝对定位，或表格单元格。

## 79. 表格布局里 `border-collapse` 做什么？

**先答**

`border-collapse` 决定相邻单元格的边框是分开画，还是合成一条。默认值 `separate` 下，每个格子有自己的边框，可以用 `border-spacing` 留缝。`collapse` 会把相邻边框合并，后台数据表看起来更干净。合并之后，`border-spacing` 不再生效，表格圆角、空单元格边框和部分 sticky 表头的表现也会变。数据表常用 `collapse`，需要格子间距时留在 `separate`。

**深入**

`separate` 时，单元格边框和表格边框各自独立。`border-spacing: 8px` 能拉开格子，`empty-cells: hide` 可以藏起空单元格的边框和背景。这种模式更像“一格一张卡片”，圆角也更好做。缝隙里露出的是表格背景，设计稿如果要的是密表，就会显得松。

`collapse` 时，相邻格子共用一条边。边框冲突有一套裁决规则：更宽的优先，宽度相同再比样式，再按来源决定。所以只给 `td` 写 `1px` 边框，表格外框可能看起来和内部线粗细不一致，需要给 `table` 自己也补边框。合并边框画在格子边界上，有时会超出表格背景，圆角裁切也不稳定。

`border-collapse` 会继承，写在 `table` 上即可。它不改变列宽算法；列宽仍受 `table-layout`、内容和 `width` 影响。`collapse` 下想做斑马纹、悬停行，背景画在 `tr` 或 `td` 上都可以，但合并边框可能盖住部分背景边缘，要在目标浏览器看一眼。

`position: sticky` 用在 `th` 上时，`collapse` 可能让边框在滚动中断开或重影。常见处理是改回 `separate` 并把 `border-spacing` 设为 0，再用单元格阴影或单边边框模拟细线。这是打印和后台表里都值得单独验证的点。

表格仍然应该用来表达二维数据。布局已经交给 Flex 和 Grid，`border-collapse` 讨论的是数据表的格子线，它不负责整页骨架。

**例子**

```css
.table {
  width: 100%;
  border-collapse: collapse;
}

.table th,
.table td {
  border: 1px solid #d0d5dd;
  padding: 8px 12px;
}

.table--sticky th {
  position: sticky;
  top: 0;
  background: #fff;
}

.table--sticky {
  border-collapse: separate;
  border-spacing: 0;
}
```

**追问**

- `collapse` 之后格子之间还能留缝吗：`border-spacing` 会被忽略。需要缝就用 `separate`，或改成卡片列表。
- 表头 sticky 时边框跟着滚丢了：试 `border-collapse: separate; border-spacing: 0`，边框改画在单元格上，并给 sticky 表头不透明背景。

## 80. 如何让长表格在小屏可用？

**先答**

先保住表格语义，再处理小屏。字段多时，外层加横向滚动，必要时把首列粘住，方便对照行标题；次要列也可以按优先级隐藏。更窄的屏幕上，可以把每一行改成键值卡片，用 `data-label` 补上列名。表头、行标题和操作按钮在滚动或改排后都还要找得到。

**深入**

二维数据在小屏上的核心矛盾是：列还在，视口不够。最稳的第一步是外包一层 `overflow-x: auto`，表格本身设 `min-width`，避免列被挤成一团无法阅读。滚动容器要能被键盘聚焦，或保证内部控件仍可 Tab 到。提示用户可以横滑，例如露出下一列的一部分。

首列 sticky 适合“左边是姓名或订单号，右边是一串指标”的表：

```css
.table-wrap { overflow-x: auto; }
.table th:first-child,
.table td:first-child {
  position: sticky;
  left: 0;
  background: #fff;
}
```

sticky 首列要有不透明背景，否则后面的格子会透出来。同时检查 `border-collapse` 和滚动容器，避免边框错位。

列优先级适合后台：小屏只留主字段和操作，其余列 `display: none`，并提供“查看全部”进入详情。隐藏列时，确认这些信息在详情页还能拿到。

卡片化适合手机阅读一条记录：小屏把 `table`、`thead`、`tr`、`td` 改成块级，隐藏视觉表头，每个 `td` 前面用 `attr(data-label)` 显示列名。`data-label` 要和真实表头一致。部分浏览器里，表格元素改了 `display` 后，辅助技术可能不再按表格朗读，上线前要用读屏走一遍；不放心时，小屏可以改成真正的列表结构。列特别多时，卡片会很长，详情页往往更合适。

不要用表格做整页布局。也不要把整个表缩放到 `transform: scale()`，文字和点击热区会一起坏掉。打印和横屏是另外两种宽度，改排规则最好用容器宽度或媒体查询分开写。

**例子**

```css
.table-wrap {
  overflow-x: auto;
}

.table {
  min-width: 720px;
  border-collapse: collapse;
}

@media (max-width: 640px) {
  .table--cards,
  .table--cards tbody,
  .table--cards tr,
  .table--cards td {
    display: block;
    width: 100%;
  }

  .table--cards thead {
    display: none;
  }

  .table--cards td::before {
    content: attr(data-label);
    display: inline-block;
    min-width: 6em;
    color: #667085;
  }
}
```

**追问**

- 横滑表格怎样不让用户找不到操作列：操作列可以 sticky 在右侧，或把主操作留在首列附近。只靠用户自己发现横滑，漏操作的概率很高。
- 改成卡片后还算表格吗：DOM 可以继续用 `table`，但不少浏览器在单元格改成块级后，辅助技术不再按表格朗读。表头被藏起来时，每个单元格都要带上可见列名，并实测读屏。

## 81. 什么是 `aspect-ratio`？

**先答**

`aspect-ratio` 用来规定盒子的宽高比，例如 `16 / 9`、`1 / 1`。宽度确定后，高度可以按比例自动算出来。它常用来给图片、视频、封面位先占位，减少资源到达前后的布局跳动。元素如果已经同时有明确的宽和高，比例通常不再改写最终尺寸。替换元素本身还有固有比例，`aspect-ratio` 可以和这些固有尺寸一起参与计算。

**深入**

旧写法常用 `padding-top` 百分比撑出比例，因为垂直 padding 的百分比相对包含块宽度。现在可以直接写：

```css
.cover {
  width: 100%;
  aspect-ratio: 16 / 9;
}
```

`aspect-ratio: 1` 等于 `1 / 1`。也可以写 `auto 16 / 9`：有固有比例时优先用固有比例，没有时再用 `16 / 9`。这对“图片可能加载失败、盒子仍要占位”的场景有用。

计算规则里有几条边界。宽高都已经是确定值时，`aspect-ratio` 不再强行改尺寸，多出来的内容靠 `object-fit` 处理。只定了宽度、高度是 `auto` 时，高度按比例算。只定了高度，宽度也可以按比例反推。`min-height`、`max-height` 仍可能把算出来的高度夹住，这时实际比例会偏离设定值。

图片和视频是替换元素，有自己的固有宽高。给 `img` 写 HTML 的 `width`、`height` 属性，浏览器就能提前知道比例。CSS 里再写 `width: 100%; height: auto;`，或加上 `aspect-ratio`，都能减轻 CLS。封面裁切时，盒子用 `aspect-ratio` 固定比例，图片再 `object-fit: cover`。

Flex 和 Grid 子项默认 `min-width: auto`、`min-height: auto`，内容比例有时会把轨道撑开。需要严格守住比例时，给子项 `min-width: 0` 或 `overflow: hidden`，并在目标布局里量一次实际宽高。`aspect-ratio` 管的是盒子比例，它不负责图片是否变形；变形仍看 `object-fit` 或背景的 `background-size`。

**例子**

```css
.video-frame {
  width: 100%;
  aspect-ratio: 16 / 9;
  background: #0f172a;
}

.video-frame img,
.video-frame video {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.avatar {
  width: 48px;
  aspect-ratio: 1;
  object-fit: cover;
  border-radius: 50%;
}
```

**追问**

- 写了 `aspect-ratio`，高度还是被图片撑开：查高度是不是 `auto` 以外的确定值，以及图片是不是把父级撑开。封面位应先定盒子比例，再让图片填满盒子。
- 和 `padding-top` 比例占位比，现在怎么选：新代码优先 `aspect-ratio`。它更直观，也不依赖“垂直 padding 相对宽度”这条规则。旧浏览器才需要 padding 回退。

## 82. `content-visibility` 有什么用？

**先答**

`content-visibility` 让浏览器跳过暂时不需要的内容渲染。`auto` 会在内容远离视口时推迟布局和绘制，靠近后再补上。`hidden` 会一直跳过子树渲染，同时尽量保留状态，接近“先藏起来以后再显示”。跳过期间盒子尺寸可能塌掉，所以 `auto` 通常要配 `contain-intrinsic-height` 或 `contain-intrinsic-size`，避免滚动条乱跳。它减少的是渲染工作，页面上的 DOM 节点还在。

**深入**

长文章、多段评论、页脚上方的大块说明，首屏用不到后面几屏的布局和绘制。给这些区块加：

```css
.lazy-section {
  content-visibility: auto;
  contain-intrinsic-height: auto 480px;
}
```

浏览器可以把它当成带尺寸估算的占位，先不去排里面的细节。用户滚近时再真正渲染。区块宽度通常已经由父级决定，优先估算高度。`contain-intrinsic-height` 里的 `auto` 表示：渲染过一次后，记住上次的实际高度，下次估算更准。高度估得太离谱，滚动条仍可能跳动。`contain-intrinsic-size` 可以同时写宽高，但不要把整块宽度误估成一个很小的固定值。

`content-visibility: auto` 会带来样式、布局和绘制方面的包含，内部变化不容易跑出去影响外面。这对性能有利，也可能改变溢出、层叠和百分比的表现，复杂组件要实测。锚点跳转、`scrollIntoView`、浏览器查找，现在的主流浏览器已经能把 `auto` 的内容重新渲染出来；仍要在目标浏览器里点一遍目录和 Ctrl+F。

`content-visibility: hidden` 适合选项卡里暂时不看的大面板：子树先不渲染，再显示时比从零创建更便宜。它和 `display: none` 不一样：元素自己的盒子还在，隐藏策略也不同。无障碍树和焦点要单独处理，不能假设“看不见就等于读屏也跳过”。

它替代不了虚拟列表。一万行表格如果都留在 DOM 里，内存和样式计算还在，`content-visibility` 只能少做一部分渲染。超长列表仍要窗口化。首屏关键内容、很小的节点，也不值得加；估算高度不准时，滚动条反而更抖。

**例子**

```css
.comments,
.related,
.footer-extra {
  content-visibility: auto;
  contain-intrinsic-height: auto 600px;
}

.tab-panel.is-inactive {
  content-visibility: hidden;
  contain-intrinsic-height: auto 240px;
}
```

**追问**

- 加了 `content-visibility: auto` 之后滚动条狂跳：先补 `contain-intrinsic-height`，高度尽量接近真实渲染后的尺寸。区块高度差很多时，不要所有区块共用一个估算值。
- 它和懒加载图片是一回事吗：图片懒加载推迟的是资源请求。`content-visibility` 推迟的是这块子树的布局和绘制。两者可以一起用，职责不同。

## 83. `prefers-color-scheme` 和 `prefers-reduced-motion` 做什么？

**先答**

它们都是媒体查询里的用户偏好。`prefers-color-scheme` 反映系统当前是浅色还是深色，页面可以据此切换主题。`prefers-reduced-motion` 反映用户是否要求减少动态效果，页面应关掉或减弱大幅位移、视差和循环动画。两者都只是偏好信号，页面还可以提供手动开关。表单控件和滚动条的深色外观，还可以配合 `color-scheme` 一起设。

**深入**

系统深色模式打开后，`@media (prefers-color-scheme: dark)` 命中。主题实现通常把颜色收成 CSS 变量，在这条查询里改一组变量，组件继续用变量。只在媒体查询里写死颜色，后续做站内切换会很痛苦。用户也可能在系统里选浅色，却在网站里选手动深色，所以常见策略是：默认跟随系统，同时允许页面自己的 `data-theme` 覆盖。

`color-scheme: light dark` 告诉浏览器，这个页面支持两种配色，原生控件、滚动条、默认背景可以按当前方案来。它和 `prefers-color-scheme` 分工不同：前者声明页面能适应哪些方案，后者用来写自己的样式分支。只改变量、不设 `color-scheme` 时，输入框和滚动条可能仍是浅色皮肤。

`prefers-reduced-motion: reduce` 针对的是前庭功能障碍等用户对运动的敏感。应优先去掉大范围移动、缩放、视差、自动播放的装饰动画。短的透明度变化通常比满屏滑动更容易接受。不要用一句全局 `* { animation: none !important; transition: none !important; }` 粗暴清掉所有过渡，有的组件靠 `transitionend` 收尾，清掉后状态机会卡住。更稳的做法是给装饰动画单独降级，并保留必要的状态反馈。

相关偏好还有 `prefers-contrast`、`forced-colors`、`prefers-reduced-transparency`。做主题和动效时，先保证正文对比度和可操作性，再谈跟随系统。媒体查询变化时，页面应能即时切换，不必刷新。

**例子**

```css
:root {
  color-scheme: light dark;
  --bg: #fff;
  --text: #101828;
}

body {
  background: var(--bg);
  color: var(--text);
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0b1220;
    --text: #f2f4f7;
  }
}

@media (prefers-reduced-motion: reduce) {
  .hero-parallax,
  .banner-slide {
    animation: none;
    transform: none;
  }
}
```

**追问**

- 页面已经做了深色开关，还要听 `prefers-color-scheme` 吗：要。没选手动主题时跟随系统，能少一次刺眼的白屏或黑屏。手动选择应能覆盖系统偏好，并记住用户的决定。
- 用户开了减少动态效果，加载转圈还要不要：表示“正在加载”的反馈要保留，可以改成静态文案、进度文字或很弱的透明度变化。装饰性旋转可以停。

## 84. 什么是 pointer-events？

**先答**

`pointer-events` 决定元素能不能成为鼠标、触摸、笔这类指针事件的目标。HTML 里最常用的是 `auto` 和 `none`：`none` 时指针会穿透到下面的元素，元素自己收不到点击、悬停这类事件。装饰遮罩、禁用态按钮的外壳、地图上的透明层，常用它避免挡住真正可点的内容。它只管指针，不管键盘焦点，也不能代替 `disabled` 或把元素从可访问树里拿掉。

**深入**

默认值对 HTML 元素来说相当于 `auto`，按普通命中测试处理。写成 `pointer-events: none` 后，这个盒子在命中测试里像不存在，事件落到它下面那个元素上。子元素如果再写成 `pointer-events: auto`，子元素仍可被点到。所以常见结构是：外层透明遮罩关掉指针，里面真正的按钮再打开。

几条容易混的边界：

- 它不改变布局，也不改变可见性。元素还在原处，只是点不到
- 键盘 Tab 仍可能停在可聚焦控件上。想让整块都不能操作，还要处理 `tabindex`、`disabled` 或 `inert`
- `opacity: 0` 看不见但默认可点，隐藏后若不能点，通常再加 `pointer-events: none`
- `visibility: hidden` 本身就不接收指针事件；`display: none` 则连布局和命中都没有
- 父级 `none`、子级 `auto` 时，点在子元素上可以命中子元素；点在子元素外面、仍落在父级盒子里的位置，会继续穿透

SVG 还有 `visiblePainted`、`visibleFill`、`visibleStroke`、`painted`、`fill`、`stroke`、`all` 这类只对 SVG 图形有意义的值，用来规定点在描边、填充还是包围盒上才算命中。普通页面布局几乎用不到这些值。

`pointer-events` 会继承。给容器设 `none` 后，如果忘了给内部按钮设回 `auto`，按钮也会一起点不到。禁用链接时不要只靠它：链接仍可能被读屏当成可激活控件，真正禁用应换元素、去掉 `href`，或按组件规范处理。

它适合解决“这一层看得见，但不该抢点击”。弹层背后的页面要整页不可点时，更完整的做法是模态 `dialog` 或给背景加 `inert`，而不是只盖一层 `pointer-events: none` 的装饰。这个属性在现代浏览器里已经普遍可用。

**例子**

```css
.hero-mask {
  position: absolute;
  inset: 0;
  pointer-events: none; /* 渐变遮罩不挡按钮 */
}

.hero-mask .cta {
  pointer-events: auto;
}

.btn.is-busy {
  pointer-events: none;
  opacity: 0.6;
}
```

**追问**

- `pointer-events: none` 能不能代替 `disabled`：不能。它只挡住指针，键盘、读屏和表单提交语义都还在。按钮禁用应使用 `disabled`，并保留可见的禁用态。
- 为什么遮罩设了 `none`，里面的按钮也点不到：先查按钮有没有把 `pointer-events` 设回 `auto`。父级的 `none` 会继承下来。

## 85. `user-select` 有什么用？

**先答**

`user-select` 控制用户能不能选中元素里的文本。按钮、拖拽手柄、工具栏上写成 `none`，可以减少拖选时误选一片字。正文、协议、验证码说明这类需要复制的内容应保持可选。它只影响选择手势，拦不住查看源码或脚本读取，不能当防复制方案。

**深入**

常见取值：

- `auto`：按浏览器默认规则决定，多数正文可选
- `text`：允许选择文本
- `none`：不能开始一次新的选择；若选择从别处开始，仍可能扩进这块区域
- `all`：一点选就整段选中，适合短代码、优惠码这类希望一次复制的片段

按规范，`user-select` 本身不继承，只是初始值 `auto` 让它在多数时候看起来像会跟着父级走。历史上 WebKit / Chromium 曾按继承实现，和规范不完全一致。给容器关掉选择后，子级若仍可选，或反过来表现和预期不一致，要在目标浏览器里点一次，不要只凭“会继承”来推断。

它解决的是交互噪声，不是权限。用户仍可用开发者工具、阅读模式或系统辅助功能拿到文本。协议正文、订单号、报错信息如果禁选，客服和用户都无法复制，这是产品问题。

移动端长按选词、桌面双击选词，都会受它影响。拖拽排序、滑块拖动时，可以在拖动过程中临时设 `none`，松手后恢复，避免拖出高亮。表单输入框内部的选择由控件自己处理，不要指望用外层 `user-select` 精细控制光标。

桌面最新浏览器已经能用无前缀写法。iOS Safari 目前仍可能要写 `-webkit-user-select`，更旧的 Safari 也一样。需要兼容时，前缀和无前缀可以一起写，老设备不要默认无前缀一定生效。

**例子**

```css
.toolbar,
.drag-handle {
  user-select: none;
  -webkit-user-select: none;
}

.invite-code {
  user-select: all;
  -webkit-user-select: all;
}

.article-body {
  user-select: text;
}
```

**追问**

- 全站 `user-select: none` 行不行：不行。正文和表单结果都难以复制，辅助技术用户也会受影响。只关按钮、拖拽热区这类控件。
- `user-select: none` 能防止别人复制内容吗：不能。它只减少普通选择手势，内容仍在页面和网络响应里。

## 86. 如何实现多列瀑布流的基础思路？

**先答**

瀑布流要在多列里排高度不一的卡片，并尽量填满空隙。基础做法有三类：CSS 多列布局写起来最快，但阅读顺序是先竖后横；脚本按列高把下一项放进当前最矮的一列，顺序更接近从左到右；原生 Grid 砖石或 `grid-lanes` 还没有在各主流浏览器里普遍可用，生产环境要先查兼容。无论哪种，图片都要先占位，避免加载后整列乱跳。

**深入**

先定三件事：列宽怎么算、下一项进哪一列、DOM 顺序和视觉顺序是否要一致。列宽可以用固定列数，也可以按最小宽度自动折列。间距用 `gap` 或卡片 `margin`，但多列布局对 `gap` 的支持和 Grid 不完全一样，量一下最终空隙。

CSS 多列的典型写法：

```css
.masonry {
  column-count: 3;
  column-gap: 16px;
}
.masonry > .card {
  break-inside: avoid;
  margin-bottom: 16px;
}
```

卡片不会被拆到两列，实现成本最低。内容按列往下排，先填一列再进入下一列，视觉顺序就变成先竖后横。键盘 Tab、读屏朗读如果按 DOM 走，列表语义会别扭。内容有先后关系的动态流、新闻列表，优先不要只用多列。

脚本方案维护一组列高。遍历卡片时，把下一项放进当前高度最小的那一列，并更新该列高度。这样视觉顺序更接近先左后右。高度要在图片占位确定后再量，否则图一到，最短列判断就过时。窗口变宽变窄时要重排；重排时尽量保留滚动锚点，避免用户正在看的卡片跳走。长列表还要虚拟化，不能把上千张图的真实节点一次铺满。

Grid 可以先做等高行的卡片墙：`repeat(auto-fill, minmax(200px, 1fr))`。卡片高度差很大时，同一行会被最高的那张撑开，下面出现大块空白。`grid-auto-flow: dense` 只是尽量填空，仍然受行轨道约束，做不出真正按列堆叠的瀑布流。

规范里的砖石能力目前支持面不齐。MDN 上的 Grid lanes / masonry 仍是有限可用，Safari 一侧更靠前，Chrome 和 Firefox 还没有普遍铺开。可以把它当增强：支持时用原生布局，不支持时回退到多列或脚本分列。上线前按目标浏览器实测，不要把实验写法当默认方案。

图片用 `width` / `height` 或 `aspect-ratio` 先留出比例。懒加载可以做，但占位高度要稳定。加载更多时，新卡片按同一套规则追加，不要每次把已渲染卡片全部卸掉重排。

**例子**

```js
function placeIntoShortestColumn(cards, columns) {
  const heights = columns.map(() => 0);
  cards.forEach((card) => {
    const i = heights.indexOf(Math.min(...heights));
    columns[i].appendChild(card);
    heights[i] += card.offsetHeight + 16; // 把间距算进列高
  });
}
```

**追问**

- 为什么多列瀑布流读起来顺序很怪：多列是先填满一列再换列。若业务要求从左到右、从上到下，改用最短列脚本，或接受多列的阅读顺序。
- 原生 CSS masonry 现在能当默认方案吗：还不能普遍依赖。先确认目标浏览器，并准备多列或脚本回退。

## 87. CSS 如何实现圣杯或双飞翼的现代写法？

**先答**

圣杯和双飞翼都是左右固定、中间自适应的三栏，中间栏还希望优先出现在文档里。现在用 Grid 或 Flex 就能直接写，不必再靠浮动、负边距和额外包裹层。面试里可以补一句历史写法，实际项目以现代布局为准，并处理窄屏折行和中间栏被长内容撑破的问题。

**深入**

两种经典方案要解决的是同一件事：中间栏宽度随剩余空间变，左右栏宽度固定，并且旧浏览器里希望主体 HTML 先出现。圣杯给外层左右 padding，三栏都浮动，再用负 margin 把侧栏拉进 padding。双飞翼让中间栏先占满一行，内部再套一层，用左右 margin 给侧栏留空，侧栏用负 margin 回到两侧。两者都依赖清除浮动，侧栏一变宽，负边距和 padding 都要跟着改。

现代写法把约束交给轨道，DOM 也可以按左、中、右的阅读顺序排列：

```css
.page {
  display: grid;
  grid-template-columns: 200px minmax(0, 1fr) 200px;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}
.header,
.footer {
  grid-column: 1 / -1;
}
```

自动放置时，DOM 顺序要和格子顺序一致。源码顺序和视觉顺序不一致时，改用 `grid-template-areas` 更稳。

Flex 同样直接：侧栏 `flex: none` 并写死宽度，中间 `flex: 1; min-width: 0`。`min-width: 0` 很关键，否则中间的长表格、长单词可能把主栏撑开，把侧栏挤出屏幕。

如果产品仍要求“中间内容在源码里更靠前”，可以用 Grid 的 `grid-template-areas` 或 Flex 的视觉顺序调整。键盘顺序和读屏顺序跟的是 DOM，视觉重排后要确认 Tab 顺序仍合理。新页面更建议 DOM 与视觉一致，把“中间优先”留给服务端真正输出的主体内容，而不是再靠负边距。

窄屏用媒体查询改成单列，或把侧栏收成抽屉。小屏继续留两个 200px 栏，主内容会被挤没。头尾若要始终横跨三栏，Grid 更省事；只有一条工具条、没有二维对齐时，Flex 也够。

页脚贴底、中间独立滚动这类需求，先定滚动容器。整页滚动时给布局 `min-height: 100vh`；中间栏自己滚时，给主栏 `overflow: auto`，并保证父级有确定高度。

**例子**

```html
<div class="page">
  <header class="header">顶栏</header>
  <aside class="left">左栏</aside>
  <main class="main">主体</main>
  <aside class="right">右栏</aside>
  <footer class="footer">底栏</footer>
</div>
```

```css
.page {
  display: grid;
  grid-template-columns: 200px minmax(0, 1fr) 200px;
  grid-template-areas:
    "header header header"
    "left   main   right"
    "footer footer footer";
  min-height: 100vh;
}
.header { grid-area: header; }
.left { grid-area: left; }
.main { grid-area: main; }
.right { grid-area: right; }
.footer { grid-area: footer; }

@media (max-width: 800px) {
  .page {
    grid-template-columns: 1fr;
    grid-template-areas:
      "header"
      "main"
      "left"
      "right"
      "footer";
  }
}
```

**追问**

- 现在还要默写圣杯负边距吗：能讲清它为什么出现即可。落地用 Grid 或 Flex，负边距方案难维护，也更容易在侧栏变宽时算错。
- 中间栏内容把布局撑破怎么查：先看主栏有没有 `minmax(0, 1fr)` 或 `min-width: 0`，再看内部有没有不换行的长内容。

## 88. 什么是回流风暴或布局抖动？

**先答**

回流风暴、布局抖动，指的是脚本在短时间里反复强迫浏览器同步计算布局。典型写法是循环里先改样式，马上读 `offsetHeight`、`getBoundingClientRect()` 这类几何信息，再改下一个节点。浏览器没法把布局攒到下一帧，只能一次次当场重算，主线程被占满，动画和滚动就会抖、会卡。处理原则是先批量读，再批量写，能交给 CSS 的布局不要用脚本逐项量。

**深入**

浏览器通常会把多次样式修改合并，等到需要绘制时再布局。一旦脚本读取了依赖布局的值，而前面又刚改过 DOM 或样式，浏览器就必须立刻把最新几何算出来，这叫强制同步布局。单次读取问题不大；循环里“写一次、读一次”会把本可合并的一次布局，放大成成百上千次。

常见读取包括：`offsetWidth` / `offsetHeight`、`clientWidth`、`scrollTop`、`getBoundingClientRect()`，以及某些依赖几何结果的 `getComputedStyle()`。改 `width`、插入节点、改字体、读完再写回去，都容易踩中。

坏例子：

```js
items.forEach((el) => {
  el.style.width = el.parentElement.offsetWidth + 'px';
});
```

每次循环都先读父级宽度，再写子级宽度，下一次读取又变成脏布局。更好的做法是先读一次父级宽度，再统一写；或者直接用 CSS 的百分比、Flex、Grid，让浏览器自己分配。

减少抖动的具体办法：

- 把读和写分成两批，中间不要穿插
- 动画放进 `requestAnimationFrame`，同一帧里先读后写
- 用 class 一次切换多种样式，避免逐条改 `style`
- 尺寸变化优先 `ResizeObserver`，不要在滚动事件里反复量整页
- 测量后如果只是做位移，优先改 `transform`，少改会推动周围元素的几何属性

`transform` 和 `opacity` 能减少布局，但量尺寸这件事本身仍可能触发强制布局。虚拟列表根据滚动位置改 `transform` 前，若先改了行高再立刻读高度，照样会抖。Performance 面板里如果看到连续的紫色 Layout 条，并且和脚本读取叠在一起，就优先查这类读写交错。

“回流”描述的是布局重算本身；“风暴”强调频率和同步时机。页面上图片到达后内容被挤开，也常被叫做布局抖动，那更接近 CLS。这题里的回流风暴，特指脚本反复强制同步布局。优化时先减少强制同步布局的次数，再考虑单次布局的范围。能少动的祖先、能用包含（`contain`）限制影响范围的，布局成本会更可控。

**例子**

```js
// 先读完
const width = list.offsetWidth;
const heights = items.map((el) => el.offsetHeight);

// 再写完
items.forEach((el, i) => {
  el.style.height = heights[i] + 'px';
  el.style.width = width + 'px';
});
```

**追问**

- 为什么只改颜色有时也会卡：单次改颜色多半只重绘。如果改完立刻读布局，或同一段脚本里还夹着几何读写，卡顿可能来自布局，不要只看改的是哪个属性。
- `requestAnimationFrame` 能不能自动消除抖动：它只是把工作放到合适的帧里。回调里如果仍然边读边写，这一帧内照样会强制布局。

## 89. 图片设置宽高有什么性能意义？

**先答**

给图片写上 `width`、`height`，或用 CSS 先固定比例，浏览器就能在图片下载完成前留出正确空间。文字和按钮不会等图到了才被挤下去，这能明显降低 CLS。它不减小文件体积，也不代替压缩和 `srcset`。响应式布局里，属性宽高主要用来提供比例，显示尺寸仍由 CSS 控制。

**深入**

图片是替换元素，没给尺寸时，浏览器往往要等资源到达才知道固有宽高。长文章里几张配图陆续到达，下面的段落就会一段段下移，用户正要点的按钮也可能被挤走。提前占位后，布局在首屏阶段就稳定下来，这对阅读和点击都更友好。

现代浏览器会用 HTML 的 `width`、`height` 算出宽高比。常见写法是属性里保留真实比例，CSS 再写成：

```css
img {
  max-width: 100%;
  height: auto;
}
```

这样图随容器变窄，高度按比例走，也不会被属性里的像素值撑出横向滚动。如果 CSS 只改了宽度、高度仍用属性像素，图可能被拉变形。封面裁切则先给盒子定比例，图片再 `object-fit: cover`。

性能上要分清几件不同的事：

- 占位：减少布局偏移，属于体验和 CLS
- 选对资源：`srcset`、`sizes` 决定下载哪一张，影响流量和 LCP
- 解码和绘制：超大原图即使显示得很小，仍可能解码很重
- 懒加载：视口外的图可以晚点下，但占位尺寸仍要先有

首屏 LCP 图不要懒加载，但仍要写宽高或比例。懒加载图更要占位，否则滑到附近时布局会突然撑开，滚动位置也会跳。CSS 背景图不会走 `img` 的宽高属性，背景位同样要用 `aspect-ratio` 或固定高度留空。

`width`、`height` 应接近图片真实比例。随便写 `width="100" height="100"`，比例错了，占位阶段和真实图片阶段仍会跳一次。同一张图既写了冲突的 CSS 宽高，又写了属性，要以最终计算后的盒子是否稳定为准，在 Performance 或 Lighthouse 里看 CLS，而不是只看属性在不在。

**例子**

```html
<img
  src="cover-800.jpg"
  srcset="cover-400.jpg 400w, cover-800.jpg 800w"
  sizes="(max-width: 600px) 100vw, 800px"
  width="800"
  height="450"
  alt="产品外观"
>
```

```css
img {
  max-width: 100%;
  height: auto;
}
```

**追问**

- 有了 CSS `width: 100%`，还要不要写 HTML 宽高：要。属性提供比例，CSS 负责在布局里怎么缩放。两者一起用，加载前后更不容易跳。
- 设置宽高能让图片下载更快吗：不能。它改善的是布局稳定性。体积和清晰度仍靠合适尺寸、格式和压缩。

## 90. 什么是关键 CSS？

**先答**

关键 CSS 是首屏画出可见内容之前必须用到的那部分样式。CSS 默认阻塞渲染，浏览器要等样式可用才稳妥地画页面，所以首屏规则到得越晚，白屏或无样式内容就越久。做法是尽快让首屏真正需要的布局、字体和主色生效，其余样式延后。抽得太宽就失去意义，抽漏了又会出现先乱后齐的闪动。

**深入**

关键渲染路径里，HTML 到达还不够。外部样式表没就绪时，首次绘制通常会被推迟。关键 CSS 针对的就是这一段：用户第一眼看到的骨架、导航、主标题、主图周围的必要规则，应尽早可用。折叠面板、弹窗、页脚深处、其他路由的样式，不属于第一批。

落地常见两种：把短小的首屏规则内联进 HTML，省掉一次样式往返；或者让关键文件尽早、高优先级下载，非关键样式改为异步加载。内联能缩短等待，但会增大 HTML，也不能像独立文件那样被长期强缓存，所以只适合真正短的首屏片段。剩余样式可用 `preload` 再切回 `stylesheet`，并准备 `noscript` 回退。

要注意：

- 关键 CSS 必须盖住首屏，否则会先画出无样式内容，再突然套上样式
- 范围一大，内联和提取都会把首包重新变重
- 组件化项目里样式分散，提取要跟着构建走，不能长期手维护一份容易过期的片段
- 异步加载剩余 CSS 时，要处理加载失败，以及样式到达后的跳动
- HTTP/2 降低了多个小文件的排队成本，但渲染阻塞还在，关键路径上的 CSS 仍要尽快可用

判断有没有做好，看首屏样式是否更早正确生效，以及完整样式到达后有没有明显重排。Coverage 能看出首屏用不到的规则，比凭感觉删更可靠。关键 CSS 解决的是“先画对”，完整主题、暗色和交互态仍要随后到达。

**例子**

```html
<style>
  body { margin: 0; font: 16px/1.5 sans-serif; color: #101828; }
  .header { height: 56px; display: flex; align-items: center; }
  .hero { min-height: 240px; }
</style>
<link rel="preload" href="/css/app.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="/css/app.css"></noscript>
```

**追问**

- 为什么不能把全部 CSS 都内联：HTML 会失去样式文件的缓存优势，体积也会变大，后续页面还要重复下载本可复用的规则。
- 关键 CSS 漏了会怎样：首屏可能先无样式或布局错乱，再跳回正确样子。FCP 即使提前，体验也不稳定。

## 91. 如何避免 CSS 全局污染？

**先答**

全局污染指一条规则误伤到不该管的节点，或者后来的页面把前面的样式悄悄改掉。避免的办法是收窄选择器作用域：少写标签选择器和深层嵌套，用约定类名、CSS Modules、组件作用域或 Shadow DOM，把样式默认关在组件边界里。第三方样式单独分层或隔离，不要靠提高权重去压。`@scope` 可以按子树限制样式，但它较新，旧环境仍要靠类名和构建方案。

**深入**

污染常见来源有三类。第一类是过宽选择器，例如 `div span`、`ul li a`，页面结构一变就扫到别处。第二类是大家都用 `.title`、`.active` 这种短类名，两个业务撞车。第三类是引入 UI 库、reset、编辑器样式后，标签默认外观和组件类名被改掉。

工程上通常叠几层防护：

- 基础样式单独一份，选择器尽量轻
- 业务类名带组件前缀，或用 BEM 表达块和元素
- CSS Modules 在构建时把类名变成局部唯一值
- Vue `scoped`、部分 CSS-in-JS 把选择器限制在当前组件
- Web Components 用 Shadow DOM 做更强的样式隔离
- 用 `@layer` 规定 reset、第三方、组件、工具类的覆盖顺序，减少互相抢权重

`@scope (.card) to (.card-body)` 这类写法能把规则限制在某棵子树，并设置下限，避免钻进嵌套卡片。它从 2026 年起才在最新浏览器里齐套，老设备可能没有。新项目可以关注，兼容要求高的页面仍以类名作用域为主，并准备构建降级或未使用 `@scope` 的回退样式，不能只写 `@scope`。

还要管“漏出去”和“打进来”。组件内部不要用无前缀的标签选择器改 `button`、`a`；主题差异优先走 CSS 变量，而不是在全局再堆一层覆盖。微前端或多应用同页时，类名前缀和根节点隔离更重要，否则子应用的 `h1` 会改到主应用。

全局污染和优先级战争经常一起出现。先把作用域收住，再谈谁覆盖谁。已经局部化之后，仍不要写很长的选择器链，否则组件内部一样难改。

**例子**

```css
/* 过宽，容易误伤 */
.page div span { color: #667085; }

/* 收在组件里 */
.order-card__meta { color: #667085; }
```

```js
import styles from './OrderCard.module.css';
meta.className = styles.meta;
```

**追问**

- 有了 CSS Modules 还会污染吗：会。全局样式、第三方库、`:global` 和漏写的标签选择器仍可能扫到外面。Modules 解决的是本文件类名冲突。
- `@scope` 能替代 BEM 和 Modules 吗：目前还不能当唯一方案。它限制的是选择器生效范围，兼容面也还不是所有旧设备都具备。类名约定和构建隔离仍然要有。

## 92. 深度选择器或样式穿透什么时候用？

**先答**

深度选择器用来让当前组件的样式走进子组件或第三方控件的内部节点。Vue 的 `scoped` 默认只给当前组件模板里的元素加属性，子组件内部默认改不到，这时才需要 `:deep()`。能通过组件 props、主题变量或官方 CSS 变量改外观时，优先走正式接口。必须穿透时，把范围收在当前组件根节点内，避免写成全局覆盖。

**深入**

Vue 给 `scoped` 样式加上类似 `[data-v-xxxx]` 的属性选择器。父组件写 `.title { color: red; }`，编译后大致只命中带同一属性的节点。子组件内部的 `.el-input__inner` 没有这个属性，所以父级样式进不去。`:deep(.el-input__inner)` 会把后面那段选择器放开，让它能命中更深的节点。旧代码里还能看到 `/deep/`、`>>>`、`::v-deep`，新代码跟当前 Vue 版本的官方写法走。

CSS Modules 默认局部化，要改到未局部化的第三方类名时，才用 `:global`。Shadow DOM 默认挡住外部选择器，组件若暴露了 `part`，外部用 `::part()` 定制；插槽内容可用 `::slotted()`。这些都是“有意打开的口子”，和随便写全局选择器不是一类事。

适合穿透的情况：

- UI 库没有提供对应的主题变量或尺寸接口，但业务必须微调间距、字体
- 富文本、编辑器、日期面板这类内部结构复杂的控件
- 设计系统允许在约定节点上覆盖

不适合一上来就穿透的情况：组件已经提供 `size`、`status`、token；只是图省事改第三方内部类名；想一次改全站所有同类控件。内部类名是实现细节，升一次级就可能失效。

穿透后仍要控制权重和范围。写成 `.page :deep(.btn)` 往往还算可控；写成 `:deep(button)` 就接近全局污染。多个页面都穿透同一处时，把覆盖收到一层主题样式里，不要每个业务文件复制一份。改完用目标版本的组件库回归，避免升级后选择器落空，页面悄悄回到默认外观。

**例子**

```vue
<style scoped>
.field :deep(.el-input__inner) {
  height: 40px;
}
</style>
```

```css
/* Shadow DOM 组件若暴露了 part */
user-card::part(name) {
  font-weight: 600;
}
```

**追问**

- 为什么父组件写了 `scoped` 样式，子组件根节点变了、内部没变：`scoped` 会作用到子组件根节点，内部节点默认进不去。内部要改，先看官方接口，再考虑 `:deep()`。
- 穿透失效先查什么：先查目标节点真实类名和层级有没有变，再查有没有漏写 `:deep()`，以及对方样式权重是否更高。

## 93. 什么是焦点可见样式？

**先答**

焦点可见样式用来标出当前键盘焦点在哪个控件上。鼠标用户看得见指针，键盘用户主要靠这圈高亮知道下一步会激活谁。常见做法是保留或重做清晰的 `outline`，并用 `:focus-visible` 区分“键盘走过来的焦点”和“鼠标点上去的焦点”。去掉默认描边却不补替代样式，键盘用户会迷路，也不符合可访问性要求。

**深入**

`:focus` 在元素获得焦点时匹配，鼠标点击输入框、按钮后往往也会出现。`:focus-visible` 由浏览器按交互方式判断：键盘导航、部分脚本聚焦时更倾向于显示；鼠标点击按钮时常常不显示。这样可以保留键盘所需的高亮，又避免每次鼠标点击都留下很重的框。`:focus-visible` 在现代浏览器里已经普遍可用。

不要写没有替代的 `outline: none`。浏览器默认描边在不同系统上样子不同，可以改成自己的样式，但必须仍然看得见。如果先在 `:focus` 上去掉描边，就要确认 `:focus-visible` 的替代样式一定能生效，否则键盘焦点会消失。推荐同时考虑：

- 与背景有足够对比，浅色底上不要用浅灰细线
- `outline-offset` 留一点空隙，避免和按钮边框糊在一起
- 焦点样式不要只靠颜色变化，色弱用户可能分不出
- 被 `overflow: hidden` 裁掉的 outline 等于没画，必要时改用内部描边或 `box-shadow`

焦点管理和样式是两件事。弹层打开后要把焦点移进去，关闭后回到触发按钮；隐藏元素不应继续留在 Tab 顺序里。样式再好看，焦点丢了也没用。`tabindex="0"` 让自定义控件可聚焦后，必须同时提供可见焦点和键盘激活。

`:focus-within` 表示自己或子孙里有焦点，适合给整块表单或卡片加边框。它不能替代控件自己的焦点圈。高对比模式、强制色彩模式下，系统可能改写颜色，焦点指示仍要能被辨认。设计稿如果只给了 hover 态，开发时要补键盘焦点态，两者可以接近，但不能假设鼠标悬停等于键盘焦点。

**例子**

```css
button:focus {
  outline: none;
}

button:focus-visible {
  outline: 2px solid #175cd3;
  outline-offset: 2px;
}

.card:focus-within {
  border-color: #175cd3;
}
```

**追问**

- 为什么要点了按钮还出现一圈框：查写的是 `:focus` 还是 `:focus-visible`。有的浏览器在鼠标点击后仍可能匹配 `:focus`。键盘路径要用可见样式兜住。
- `outline` 被裁切怎么办：查祖先有没有 `overflow: hidden`。可以给控件留内边距，或改用不会画到盒子外面的焦点样式。

## 94. HTML 的 `dialog` 元素能做什么？

**先答**

`dialog` 是原生对话框。`show()` 打开非模态框，页面其余部分仍可操作；`showModal()` 打开模态框，背景会变成不可交互，并带上 `::backdrop`。它提供对话框语义、Esc 关闭和一部分焦点管理，适合确认框、简单表单弹层。复杂后台弹层仍可用组件库，但打开方式、关闭、回焦和样式这些事不能省。`dialog` 在现代浏览器里已经普遍可用。

**深入**

推荐用脚本调用 `show()` 或 `showModal()`，不要只靠写 `open` 属性当模态框。只写 `open` 时，对话框按非模态显示，背景不会自动惰性。模态打开后，焦点通常落到里面第一个可聚焦元素；需要时用 `autofocus` 指定初始焦点，对话框本身也可以作为落点。关闭用 `close()`，或在对话框内部用 `method="dialog"` 的表单提交关闭。浏览器通常会把焦点还回打开前的元素，仍要验证；没有回到触发按钮时，再手动补上。

模态框的默认能力包括：

- 其余页面 `inert`，点不到、Tab 不进去
- Esc 关闭当前最上面的模态框
- `::backdrop` 可做变暗、模糊
- 暴露给辅助技术的对话框角色；`showModal()` 对应模态

非模态适合不打断阅读的辅助面板。它默认不能靠 Esc 关闭，若产品需要，要自己补，并想清楚失焦后焦点去哪。多个模态叠开时，Esc 只关最上面一层。

样式上，`dialog` 默认在视口中间，可用普通 CSS 改尺寸、边距。`::backdrop` 只在模态打开时出现。模态框默认不会因为点击遮罩而关闭。较新的 `closedby` 可以声明关闭策略，例如允许点遮罩关闭，但它不是所有旧浏览器都有。需要点遮罩关闭时，先做能力检测，或自己处理遮罩点击并调用 `close()`，同时保证键盘和关闭按钮始终可用。

`dialog` 不等于所有浮层。工具提示、下拉菜单更常考虑 Popover；轻量展开用 `details`。确认、填写、必须先处理完才能继续的流程，才更适合模态对话框。打开后如果内容很长，对话框内部要能滚动，页面背景则保持锁定。读屏标题用可见标题加 `aria-labelledby`，不要只靠无文字的图标按钮。

**例子**

```html
<button type="button" id="open">删除</button>
<dialog id="confirm" aria-labelledby="confirm-title">
  <h2 id="confirm-title">确认删除？</h2>
  <form method="dialog">
    <button value="cancel">取消</button>
    <button value="ok">删除</button>
  </form>
</dialog>
```

```js
const dialog = document.getElementById('confirm');
document.getElementById('open').addEventListener('click', () => {
  dialog.showModal();
});
dialog.addEventListener('close', () => {
  document.getElementById('open').focus();
});
```

**追问**

- `show()` 和 `showModal()` 怎么选：不需要锁住背景、也不打断页面其他操作时用 `show()`。必须先完成或取消的确认、编辑，用 `showModal()`。
- 为什么打开后还能点到背后的按钮：先查是不是只用了 `open` 或 `show()`。模态效果要用 `showModal()`，并确认没有被别的层叠或脚本把 inert 破坏掉。

## 95. `details` 和 `summary` 适合什么场景？

**先答**

`details` 和 `summary` 用来做原生的展开收起。`summary` 是始终可见的标题，点它或用键盘激活后，其余内容显示或隐藏。FAQ、补充说明、可选高级选项很适合。它不依赖额外脚本就能用，也自带基本的键盘操作。需要和复杂状态强联动、要做精细动画，或本质上是菜单、选项卡时，再考虑自己做或换更合适的控件。

**深入**

默认收起时只看到 `summary`。没有 `summary` 时，浏览器会给一个默认标签，但产品里应自己写清楚标题。`open` 是布尔属性：有它就展开，要收起必须把属性整个拿掉；写成 `open="false"` 仍然是展开。脚本可以改 `open`，也可以听 `toggle` 事件。

适合的场景：

- 帮助中心、FAQ，一次看一条说明
- 表单里的“高级选项”，默认收起以免干扰主流程
- 文章里的脚注、术语解释、非关键附录

不太适合的场景：

- 主导航。导航更需要明确的链接结构和当前页状态
- 必须第一眼看到的错误信息和关键条款
- 选项卡。选项卡是在几个面板里选一个，交互和语义都不同
- 需要严格受控、并和远程数据强绑定的后台面板

同一组 `details` 写上相同的 `name`，可以做成“同时只开一个”的手风琴，不必写脚本。这个属性比元素本身更新，用之前核对本期要支持的浏览器；不支持时，多个面板可以同时打开，功能应仍能阅读。`::details-content` 方便给展开内容做样式和过渡，同样偏新，旧环境不要把动画当成展开的前提。

样式上，`summary` 默认接近列表项，标记可以用 `list-style`、`::marker` 改。自定义箭头后，仍要保留展开状态的可见差异，不能只靠颜色。标题用真实文本，不要把关键问题只放在图标里。收起后的内容仍在 DOM 中，搜索引擎和页内查找的处理因浏览器而异，重要结论不要只藏在默认收起的块里。

**例子**

```html
<details>
  <summary>发票什么时候开？</summary>
  <p>订单完成后，可在订单详情里申请电子发票。</p>
</details>

<details name="faq">
  <summary>如何修改收货地址？</summary>
  <p>未发货前，可在订单页修改。</p>
</details>
<details name="faq">
  <summary>能否取消订单？</summary>
  <p>仓库出库前可以取消。</p>
</details>
```

**追问**

- `details` 和自己用按钮加 `hidden` 比有什么好处：原生实现已经处理展开语义、键盘和默认开合，脚本更少。复杂受控状态再换成自定义组件。
- 为什么写了 `open="false"` 还是展开：`open` 是布尔属性，只要属性在就是打开。收起时删掉整个属性。

## 96. 什么是懒加载之外的资源提示？

**先答**

懒加载是把暂时用不到的图片、iframe 推迟下载。资源提示则是反过来，让浏览器提前做稍后可能要做的事。常见的有 `preconnect`、`dns-prefetch`、`preload`、`modulepreload` 和 `prefetch`。当前页马上要用的关键资源用 `preload`，后续导航才可能用到的用 `prefetch`。提示用多了会抢带宽，而且浏览器可以忽略，页面功能不能建立在“已经提示过”之上。

**深入**

浏览器按自己的顺序发现资源：先解析 HTML，再发现 CSS，再从 CSS 里发现字体和背景图。有些关键文件藏得深，等发现时已经偏晚。资源提示把这段发现时间往前挪，本身不负责把文件变小。

几类提示目标不同：

- `preconnect`：针对源。提前做 DNS、TCP，HTTPS 下还包括 TLS。适合马上要请求的字体域、静态资源 CDN、关键接口域
- `dns-prefetch`：只提前解析域名，比 `preconnect` 轻，适合“可能会连、但还不确定”的源。它在较旧设备上也可能没有，且浏览器同样可以忽略
- `preload`：针对当前导航立刻要用的具体资源。适合晚发现的首屏字体、LCP 图、关键 CSS 或关键脚本。优先级高
- `modulepreload`：提前拉取模块脚本及其依赖，缩短模块发现链
- `prefetch`：针对未来可能用到的资源，优先级低。适合用户很可能会进入的下一页脚本或数据

`preload` 必须写对 `as`，字体还要加 `crossorigin`，否则可能下载两次，或预加载根本用不上。预加载了却没有真正使用，控制台会警告，带宽也浪费。把下一页包写成 `preload`，会和当前 LCP 资源抢网；把首屏字体写成 `prefetch`，又可能不够快。

`prefetch` 目前并不是所有主流浏览器都普遍支持，Safari 一侧仍不完整。文档级预取在支持的环境里，也可以看 Speculation Rules；它比普通 `link rel="prefetch"` 更新，更不能当成所有浏览器都有。页面在没有预取时仍须能正常打开，只是下一跳可能稍慢。

`fetchpriority="high"` 用来抬高当前页关键图或关键脚本的优先级，它和 `preload` 经常一起讨论，但不是同一种提示。`loading="lazy"` 仍然只管推迟，不负责提前。判断提示有没有用，看瀑布图里关键资源是否更早开始，以及有没有把非关键下载挤到前面。

**例子**

```html
<link rel="preconnect" href="https://cdn.example.com" crossorigin>
<link rel="preload" href="/fonts/title.woff2" as="font" type="font/woff2" crossorigin>
<link rel="modulepreload" href="/js/app.js">
<link rel="prefetch" href="/js/dashboard.js">
```

**追问**

- `preload` 和懒加载会不会打架：职责不同。首屏关键图应尽早加载，必要时 `preload`；视口外的图才懒加载。不要给 LCP 图加 `loading="lazy"`，又指望提示把它救回来。
- 为什么加了很多 `preconnect` 反而变慢：每个源都要提前建连，连接和电量都有成本。只给首屏确实会请求的少量源。

## 97. iframe 的 `sandbox` 和 `srcdoc` 分别解决什么问题？

**先答**

`sandbox` 用来限制被嵌页面能做什么，默认关掉脚本、表单、弹窗、顶层跳转等能力，再按需用令牌打开。`srcdoc` 用来把一段 HTML 直接写进 iframe，不必再请求一个独立地址。前者管安全边界，后者管内容从哪来。展示不完全可信的 HTML 时，两者常常一起用：内容内联进去，同时加上严格沙箱。

**深入**

不写 `sandbox` 时，被嵌页面按普通文档运行。写成空的 `sandbox`，限制最严：脚本不执行，表单不能提交，不能弹窗，也不能改顶层地址。业务需要时再加令牌，例如 `allow-scripts`、`allow-forms`、`allow-popups`、`allow-same-origin`。只打开真正用到的能力。

同源嵌入时，不要同时给 `allow-scripts` 和 `allow-same-origin`，除非你清楚后果：被嵌页面若能跑脚本，又仍被当成同源，就可能自己去掉沙箱，限制等于没加。跨域嵌入更常见，这时父页面本来就读不到对方 DOM。没有 `allow-same-origin` 时，被嵌文档会被当成特殊的不透明源，Cookie 和部分存储也会受影响。

`sandbox` 不是万能隔离。攻击者若能把内容放到新标签直接打开，沙箱 iframe 就挡不住那次访问，所以不可信内容最好仍放在独立源上。沙箱还可能挡住浏览器内置 PDF 预览，预览 PDF 不要指望靠它加一层通用限制。iframe 仍要有能说明用途的 `title`。

`srcdoc` 解决的是“内容已经在当前页，不必再发一次文档请求”。适合预览一段生成的 HTML、文档片段、邮件正文。同时写了 `src` 和 `srcdoc` 时，支持 `srcdoc` 的浏览器会用内联内容；不支持时才退回 `src`。内联文档的地址是 `about:srcdoc`，相对 URL 默认按父页面地址解析。内部如果有锚点跳转，往往要显式处理基准地址。

不写 `sandbox` 时，`srcdoc` 文档默认与父页面同源，里面若能跑脚本，就可能碰到父页面。`srcdoc` 会按 HTML 解析，字符串如果来自用户输入，就是注入点，可能造成 XSS。应先消毒，或只放入可信模板，并配合严格 `sandbox`。用脚本设置 `srcdoc` 时，同样不要把未处理的用户 HTML 直接赋进去。

`srcdoc` 和 `sandbox` 在现代浏览器里已经普遍可用。它们不解决高度自适应：跨域或沙箱导致无法读内部文档时，仍要约定 `postMessage`，或给固定高度加内部滚动。

**例子**

```html
<iframe
  title="邮件预览"
  sandbox=""
  srcdoc="<!DOCTYPE html><html><body><p>您好，订单已发货。</p></body></html>"
></iframe>

<iframe
  title="可交互预览"
  sandbox="allow-scripts"
  srcdoc="<!DOCTYPE html><html><body><button>下一步</button></body></html>"
></iframe>
```

**追问**

- 只加 `srcdoc`、不加 `sandbox` 够不够：内容完全可信时可以。内容来自用户或第三方时，至少加上不含 `allow-scripts` 的沙箱，并先做 HTML 消毒。
- 为什么沙箱里的按钮点了没反应：先查有没有 `allow-scripts`。空沙箱会禁掉脚本，按钮若依赖脚本就不会工作。

## 98. CSS cascade layers（`@layer`）解决什么问题？

**先答**

`@layer` 把样式分进不同的层叠层，先按层的顺序决定谁覆盖谁，再在同一层里比权重和先后。它解决的是“第三方库、reset、业务组件互相抢优先级”的问题。未分层的普通样式通常高于分层样式；后声明的层高于先声明的层。这样可以让工具类稳定盖过组件，而不必靠 ID 或 `!important`。`@layer` 在现代浏览器里已经普遍可用。

**深入**

没有分层时，覆盖关系主要看 `!important`、选择器权重和出现顺序。组件库写了 `.btn.primary`，业务想改颜色，只好写成 `.page .btn.primary`，或者直接上 `!important`。层叠层在权重之前加了一档：先看属于哪一层，再在层内按老规则比。

推荐先声明层序，再往各层里写规则：

```css
@layer reset, vendor, components, utilities;
```

后出现的层更强，所以上面这句表示工具类可以盖过组件，组件可以盖过第三方，第三方可以盖过 reset。同一层里，仍然是权重大的赢，权重相同则后写的赢。

几条容易记反的规则：

- 普通声明里，未分层样式高于任何分层样式。第三方 CSS 如果没进层，可能压过你已经分层的业务样式
- `!important` 会把层序反过来：分层的重要声明可以压过未分层的重要声明，先声明的层反而更强
- 继承来的值没有选择器权重，层也改变不了“没有规则命中时才用继承值”这件事
- `@import url("vendor.css") layer(vendor);` 可以把整份第三方文件放进指定层

层名可以嵌套，例如 `components.card`。嵌套层的比较按层叠层规则走，业务里先把顶层顺序定清楚就够用。`revert-layer` 可以把某个属性滚回上一层的结果，适合在组件里局部撤销工具类。

`@layer` 管的是覆盖顺序，不管类名冲不冲突，也不自动隔离组件。全局污染仍要靠命名、Modules 或作用域。层分得太碎，团队也记不住谁该盖谁。常见分法是 reset、第三方、基础元素、组件、工具类，按项目增减。

引入旧浏览器时，不认识 `@layer` 的环境会忽略这些块里的规则，页面可能丢样式。需要兼容很老的 WebView 时，先确认支持面，或准备未分层的回退文件。当前主流桌面和移动浏览器已经能用分层。

**例子**

```css
@layer reset, vendor, components, utilities;
@import url("ui-lib.css") layer(vendor);

@layer components {
  .btn { background: #175cd3; color: #fff; }
}

@layer utilities {
  .bg-danger { background: #d92d20; }
}
```

**追问**

- 为什么业务样式进了 `@layer`，反而盖不过没分层的旧代码：普通声明里，未分层样式更高。把旧代码也收进更低的层，或暂时让需要覆盖的规则保持未分层。
- `@layer` 能不能替代降低选择器权重：它让覆盖先看层，但同一层里权重仍然有效。组件内部继续保持单类名，层解决的是跨来源的顺序。

## 99. anchor positioning 适合什么布局场景？

**先答**

锚点定位用来让一个浮层跟着另一个元素走，例如按钮旁边的菜单、输入框下方的提示、选中文本附近的工具条。锚点元素提供参照，浮层用 `anchor()`、`position-area` 这类能力贴到指定边。它适合“相对某个控件对齐”的局部界面，不适合拿来做整页三栏或普通文档流布局。这套能力从 2026 年起才在最新浏览器里齐套。Chrome、Firefox、Safari 的新版本已经可用，Samsung Internet 目前仍是部分支持，旧设备也可能没有。生产环境要准备脚本定位或其他回退。

**深入**

传统做法是给触发器 `position: relative`，浮层 `absolute`，再手写 `top`、`left`。触发器一旦滚动、换行、靠近视口边缘，浮层就容易被裁切或错位，只好用脚本量 `getBoundingClientRect()` 再改坐标。锚点定位把“跟着谁、贴哪一边、放不下时往哪翻”收进 CSS。

基本关系是：锚点声明名字，浮层指定自己跟着哪个锚点，再按锚点的边来放。浮层通常要脱离普通流，例如 `absolute` 或 `fixed`。Popover、顶层对话框和锚点定位经常一起用，浮层可以离开祖先的 `overflow: hidden`，避免菜单被卡片裁掉。

适合的场景：

- 下拉菜单、选择器面板，贴在按钮下方或上方
- 表单校验提示、图标说明，贴在控件一侧
- 工具栏溢出后的“更多”菜单
- 需要在空间不够时翻转到另一侧的浮层

不适合的场景：页面主骨架、卡片墙、普通的左右分栏。这些仍用 Grid、Flex 和常规 `position`。锚点也替代不了焦点管理、Esc 关闭和点击外部关闭，那些仍是组件行为。

空间不足时，可以用 `position-try` 一类回退，让浮层改贴到上方或内侧。具体属性名和写法还在演进，落地时以当前规范和目标浏览器为准。先做能力检测，不支持时回退到库或自己测量定位。浮层位置变了，键盘顺序和读屏阅读顺序仍要合理，不要让菜单在视觉上跑到很远，焦点却留在原地。

因为它还不是所有旧浏览器都具备，面试里应主动说清兼容边界。可以把它当增强：支持时用 CSS 对齐，不支持时保持原来的定位方案。上线前在不支持的环境里点一遍菜单是否还能打开、是否被裁切。

**例子**

```css
.menu-wrap {
  position: relative;
}

.menu-btn {
  anchor-name: --menu-btn;
}

.menu {
  position: absolute;
  top: 100%;
  left: 0;
}

@supports (anchor-name: --menu-btn) {
  .menu {
    position: fixed;
    position-anchor: --menu-btn;
    top: anchor(bottom);
    left: anchor(left);
    margin-top: 4px;
  }
}
```

不支持锚点定位时，菜单仍按普通绝对定位出现在按钮附近，功能不依赖这套新能力。回退写法要求菜单的父级是定位元素，所以外层加了 `position: relative`。

**追问**

- 锚点定位能替代 Popper 一类脚本库吗：在目标浏览器都支持时，简单贴边可以少写测量代码。翻转、滚动跟随和旧浏览器回退仍要单独验证，不能假设已经全面可替。
- 浮层跟着按钮，但被父级裁掉了：先查祖先的 `overflow` 和层叠上下文。能进顶层的 Popover 或把浮层挂到更外层，通常比继续加大 `z-index` 有效。

## 100. View Transition 能做什么，使用时要注意什么？

**先答**

View Transition 用来在视图切换时做过渡动画。单页应用里，可以用 `document.startViewTransition()` 包住一次 DOM 更新，浏览器会记下新旧画面，再做交叉淡入或共享元素动画。多页应用可以在文档间用 `@view-transition` 做导航过渡。它改善的是切换观感，页面在不支持或用户要求减少动态效果时，仍须能直接完成更新。同文档过渡从 2025 年起在最新浏览器里较齐，跨文档过渡更晚，旧设备都可能没有。

**深入**

没有这套 API 时，要自己复制节点、算位置、写绝对定位动画，列表重排和路由切换很容易做得很重。View Transition 的基本过程是：先捕获当前画面，再执行你提供的更新回调，等新视图准备好后，用伪元素把旧画面和新画面做动画。回调里应真正完成 DOM 更新。更新如果是异步的，回调应返回 Promise，让浏览器等新内容就绪后再拍新画面，否则可能拍到空白或旧列表。

共享元素靠 `view-transition-name`。列表缩略图和详情大图如果起了同一个名字，切换时可以 morph 过去。同一时刻，一个名字只能对应一个可见元素，重复命名会让过渡失败或跳过。名字应稳定、可读，离开页面后及时去掉，避免下一次切换误匹配。

使用时要注意：

- 先做能力检测。不支持时直接更新 DOM，不要让导航依赖动画
- 尊重 `prefers-reduced-motion: reduce`，关掉或改成很短的透明度变化
- 过渡期间避免长时间锁住交互。动画是增强，点击和键盘操作应尽快恢复
- 更新完成后处理好焦点。路由切换后，焦点应落到主标题或主内容，而不是丢回 `body`
- 跨文档过渡要求新旧文档都声明参与，并且导航类型符合规则。不是所有跳转都会自动动画
- 大面积动画、复杂滤镜可能掉帧。先保证切换正确，再加共享元素

同文档 `startViewTransition` 目前标为最新设备可用，旧浏览器仍要降级。跨文档的 `@view-transition` 支持更晚：Firefox 到较新版本才完整支持，Samsung Internet 目前仍没有，不能默认所有用户都能看到页面间动画。元素级、作用域更小的过渡还在继续演进，用之前单独查兼容。

它也不替代路由和数据加载。内容还没回来就做过渡，用户只会看到空壳在动。正确顺序是先保证新视图能稳定出现，再决定要不要加过渡。调试时看动画是否被重名、更新回调是否抛错，以及减少动态效果开启后是否还能完成切换。

**例子**

```js
function render(view) {
  const update = () => {
    app.replaceChildren(view);
  };

  if (!document.startViewTransition) {
    update();
    return;
  }

  document.startViewTransition(update);
}
```

```css
.thumb,
.hero {
  view-transition-name: cover;
}

@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*),
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none !important;
  }
}
```

```css
/* 跨文档过渡时，离开页和进入页都要声明 */
@view-transition {
  navigation: auto;
}
```

**追问**

- 不支持 View Transition 的浏览器会怎样：没有动画，但只要降级路径直接更新了 DOM，功能仍在。所以更新逻辑不能只写在过渡回调成立的前提下。
- 为什么共享元素动画没生效：先查新旧视图里 `view-transition-name` 是否相同且唯一，再查过渡是否被跳过，以及浏览器是否支持这套 API。
