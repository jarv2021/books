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
