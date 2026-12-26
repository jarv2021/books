# HTML 与 CSS 面试题

## 1. 什么是语义化 HTML？为什么要用？

**要点**

- 用合适的标签表达结构：`header`、`nav`、`main`、`article`、`section`、`footer`。
- 好处：可读性、可访问性、SEO、样式与结构分离。
- 表单控件要配 `label`，图片要配有意义的 `alt`。

**口述**

语义化就是让标签本身说明这块内容是什么。读代码的人、屏幕阅读器和搜索引擎都能更快理解页面。我写页面时会先把结构标签放对，再补样式，表单和图片也会把可访问性属性补齐。

## 2. 标准盒模型与 IE 盒模型有什么区别？

**要点**

- `content-box`：`width` / `height` 只包含内容。
- `border-box`：`width` / `height` 包含内容、内边距和边框。
- 工程里通常全局设 `box-sizing: border-box`，尺寸更好算。

**口述**

标准盒模型的宽高只算内容区，加上 padding 和 border 后元素会变大。`border-box` 把这些都算进设定宽高，布局更稳。现在项目里我默认用 `border-box`。

## 3. 如何实现水平垂直居中？

**要点**

- Flex：`display: flex; justify-content: center; align-items: center;`
- Grid：`place-items: center;`
- 绝对定位：`top/left: 50%` 再 `transform: translate(-50%, -50%)`
- 单行文本可用 `line-height` 等于高度。

**口述**

现在最常用 Flex 或 Grid，父级一设就能居中。不知道宽高时，绝对定位加位移也很稳。按场景选，不必只记一种写法。

## 4. Flex 和 Grid 分别适合什么场景？

**要点**

- Flex：一维布局，适合导航、工具栏、对齐一组项目。
- Grid：二维布局，适合整页骨架、卡片墙、复杂区域划分。
- 两者可以嵌套：外层 Grid 分区，内层 Flex 排按钮。

**口述**

一条轴上的排列我优先 Flex，比如顶栏左右分布。整页要同时管行和列时用 Grid。实际项目经常外层 Grid、里面再用 Flex 做细节对齐。

## 5. `position` 各取值有什么区别？

**要点**

- `static`：默认，按文档流。
- `relative`：相对自身原位置偏移，仍占位。
- `absolute`：相对最近的非 static 祖先定位，脱离文档流。
- `fixed`：相对视口，滚动时通常不动。
- `sticky`：滚动到阈值前像 relative，之后像 fixed。

**口述**

`relative` 常用来给子元素当定位参照。弹层、角标用 `absolute`。吸顶导航用 `sticky`，比自己听滚动更省事。`fixed` 要注意移动端键盘和祖先 `transform` 带来的参照变化。

## 6. 什么是 BFC？能解决什么问题？

**要点**

- BFC 是独立渲染区域，内部布局不影响外部。
- 触发：`overflow` 非 visible、浮动、绝对定位、`display: flow-root` 等。
- 用途：清除浮动、阻止外边距合并、避免文字环绕浮动。

**口述**

BFC 可以理解成一块独立排版区域。父元素触发 BFC 后，能包住内部浮动子元素。两个相邻块的 margin 合并，也可以通过让其中一个形成 BFC 隔开。

## 7. CSS 优先级怎么计算？

**要点**

- 比较顺序：重要性（`!important`）> 行内样式 > ID > 类 / 属性 / 伪类 > 标签 / 伪元素。
- 同级看出现顺序，后者覆盖前者。
- 继承属性没有选择器命中时，才用继承值。
- 工程上优先用类选择器，少用 ID 和 `!important`。

**口述**

先看有没有 `!important`，再比选择器权重，最后比书写顺序。项目里我会把样式收在类名上，避免后面只能靠更高权重去覆盖。

## 8. 伪类和伪元素有什么区别？

**要点**

- 伪类描述状态：`:hover`、`:focus`、`:nth-child()`。
- 伪元素创建虚拟节点：`::before`、`::after`、`::placeholder`。
- 伪元素常用来做装饰、清除浮动、自定义标记。

**口述**

伪类是元素在某种状态下的样子，伪元素是额外画出来的一部分。写选择器时我按这个区分，装饰性内容放到 `::before` / `::after`，交互状态用伪类。

## 9. 如何做移动端适配？

**要点**

- 使用 viewport：`width=device-width, initial-scale=1`。
- 布局优先 Flex / Grid 和相对单位。
- 可用 `rem`、`vw`、媒体查询。
- 注意 1px 边框、安全区 `env(safe-area-inset-*)`、点击热区。

**口述**

先保证 viewport 正确，再用弹性和相对单位做布局。设计稿换算可以用 rem 或构建插件。真机上我会再看刘海屏安全区和按钮是否够大。

## 10. `display: none`、`visibility: hidden`、`opacity: 0` 有何不同？

**要点**

- `display: none`：不渲染，不占位，不响应事件。
- `visibility: hidden`：看不见，仍占位，不响应事件。
- `opacity: 0`：看不见，仍占位，默认可响应事件。
- 动画显隐要按是否占位、是否可点来选。

**口述**

彻底拿掉用 `display: none`。要保留布局位置用另外两个。如果透明后还不能点，要再加 `pointer-events: none`。做过渡时 `opacity` 更合适，因为 `display` 不能平滑过渡。

## 11. 什么是重排和重绘？如何减少？

**要点**

- 重排：几何信息变化，成本更高。
- 重绘：外观变化，不影响布局。
- 减少：合并 DOM 读写、用 class 批量改样式、动画尽量用 `transform` / `opacity`。

**口述**

改宽高位置会重排，改颜色多半只重绘。我会避免在循环里交替读布局又写样式。动画优先走合成层属性，减少主线程布局压力。

## 12. 如何实现常见的三栏布局？

**要点**

- 左右固定、中间自适应：Flex 或 Grid 最直接。
- Grid：`grid-template-columns: 200px 1fr 200px`。
- 传统方案还有浮动加 margin、绝对定位。

**口述**

现在我会直接用 Grid 或 Flex。左右给固定宽度，中间 `1fr` 或 `flex: 1`。这样比浮动清浮动更直观，也更好做响应式折行。
