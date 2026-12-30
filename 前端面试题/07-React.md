# React 面试题

## 1. React 的核心思想是什么？

**先答**

React 用声明式方式描述界面：状态变了，界面跟着变。组件把界面拆成可复用单元。数据通过 props 向下传，事件通过回调向上传。React 负责把状态变化同步到 DOM。

**深入**

声明式的意思是，你描述“当前状态对应什么界面”，而不是一步步命令浏览器改哪个节点。计数从 0 变成 1 时，你更新状态，React 再决定哪些 DOM 需要变。

组件是函数或类，输入是 props 和 state，输出是界面描述。单向数据流让问题更好定位：数据从哪里来、谁改了它，通常能顺着 props 和回调找到。

React 更新大致分两段：

1. 渲染阶段：根据新状态算出新的界面描述，并比较前后差异
2. 提交阶段：把真正需要的变更写到 DOM

渲染阶段在并发特性下可以中断，提交阶段不能随意中断。理解这一点，就能解释为什么渲染函数必须尽量纯：它可能被执行多次，不应该在里面发请求或直接改 DOM。

**追问**

- 为什么说 UI 是状态的函数：同一份状态应得到同一份界面，副作用放到事件或 effect 里。
- React 和直接操作 DOM 的差别：直接操作要自己记住旧状态和新状态的差异，页面一复杂就容易漏改。

## 2. 函数组件和类组件有什么区别？

**先答**

类组件靠生命周期和 `this.state`。函数组件配合 Hooks 管理状态和副作用。新代码以函数组件为主。Hooks 让逻辑复用不必依赖高阶组件层层包裹。

**深入**

类组件的状态在 `this.state`，更新用 `setState`。生命周期把挂载、更新、卸载拆开，相关逻辑容易散落。方法还要处理 `this` 绑定。

函数组件每次渲染都是一次函数执行。`useState` 保存状态，`useEffect` 处理副作用。同一块功能的请求、订阅和清理可以写在一起。

Hooks 必须在函数组件顶层调用，不能放进条件、循环或嵌套函数。这是因为 React 靠调用顺序对应每一份 Hook 状态。条件调用会让顺序错位。

老项目里的类组件可以继续维护。错误边界目前仍常用类组件实现，因为函数组件还没有等价的错误边界 Hook。新增业务功能优先用函数组件。

**追问**

- 为什么 Hooks 不能写在条件里：React 按顺序读取 Hook 链表，顺序变了就会对错状态。
- 函数组件有没有生命周期名字：没有同名方法，但挂载、更新、卸载都能用 effect 表达。

## 3. `useState` 和 `useEffect` 使用时要注意什么？

**先答**

`useState` 的更新是批量的，依赖旧值时用函数式更新。`useEffect` 在渲染后执行，依赖数组决定何时重跑。副作用要返回清理函数。不要在 effect 里无依赖地重复请求或订阅。

**深入**

```js
setCount(count + 1);
setCount(count + 1);
```

同一轮事件里，两次都可能读到同一个旧 `count`，结果只加了一次。正确写法是：

```js
setCount((c) => c + 1);
setCount((c) => c + 1);
```

React 18 之后，Promise、定时器里的更新也会自动批量处理。不要再假设每次 `setState` 都会立刻同步重渲染。

`useEffect` 的依赖数组：

- 不传：每次渲染后都执行
- `[]`：挂载后执行一次，卸载时清理
- `[id]`：`id` 变化后重新执行

依赖要写全。漏掉 `id`，切换详情时可能还在用旧数据请求。对象和函数如果每次渲染都是新引用，也会导致 effect 反复执行。能放到 effect 内部的函数，就不要放进依赖；确实需要稳定引用时，再考虑 `useCallback`。

清理函数在下一次 effect 执行前和卸载时都会跑。请求类 effect 要处理竞态：依赖变了以后，旧请求回来不能覆盖新结果。

**追问**

- 为什么 effect 里直接写 `async` 函数不行：effect 要么不返回，要么返回清理函数。`async` 函数返回的是 Promise。应在内部再定义异步函数并调用。
- 开发环境 effect 执行两次：这是严格模式的检查，用来暴露缺少清理的副作用，不是生产环境也会挂载两次。

## 4. 为什么列表渲染需要 `key`？

**先答**

`key` 用来标识元素身份，帮助 React 判断哪些节点可以复用。应使用稳定唯一值。用 index 做 key，在列表重排时容易复用错状态。

**深入**

React 比较列表时，靠 `key` 判断“这还是不是原来那一项”。`key` 稳定时，插入、删除、排序后，已有项的状态可以跟着数据走。

如果用 index，删除第一项后，原来第二项会变成新的第一项，index 仍然是 0。React 可能复用旧的第一项节点，输入框内容、内部 state 就会错位。

合格的 key：

- 来自数据本身，例如后端 id
- 在兄弟节点之间唯一
- 不随渲染重新生成

`key` 只在兄弟之间比较，不是全局唯一。它也不会作为 props 传给组件。如果组件内部需要这个 id，要另外传。

**追问**

- 随机 key 为什么不好：每次渲染都变，列表项会反复销毁重建，状态丢失，性能也差。
- 没有稳定 id 怎么办：先向接口要稳定标识。实在没有，也要评估列表会不会重排；会重排就不能用 index。

## 5. 受控组件和非受控组件有什么区别？

**先答**

受控组件的表单值由 React state 驱动。非受控组件的值留在 DOM 里，通过 ref 读取。需要即时校验、联动或回填时，受控更合适。简单的一次性取值可以用非受控。

**深入**

受控输入：

```jsx
<input value={name} onChange={(e) => setName(e.target.value)} />
```

值的唯一来源是 state。这样可以随时校验、格式化、禁用提交，也能把接口数据回填进去。

非受控输入用 `defaultValue` 给初始值，之后由 DOM 自己保存，提交时再用 ref 读取。它写法更短，但不方便做联动。文件输入通常是非受控的，因为文件值不适合随便写回。

受控组件常见错误是 `value` 设了，却没有 `onChange`，输入框会变成只读。从 `undefined` 再切到有值，也会触发受控和非受控切换警告。初始值应明确给空字符串。

**追问**

- 表单很复杂时怎么办：继续用受控，或使用表单库管理值和校验。关键是状态来源要单一。
- 非受控能不能做校验：能，但校验时机通常拖到提交时，即时反馈更麻烦。

## 6. 说说 React 中常见的状态管理方式。

**先答**

局部状态用 `useState` 或 `useReducer`。跨层传递用 Context。复杂全局状态用 Redux、Zustand 等。服务端状态适合用 React Query 一类工具，负责缓存、重试和失效。

**深入**

状态先按归属放：

- 只服务一个组件：留在组件内部
- 父子共享：提升到最近的共同父组件
- 跨很多层的主题、语言、当前用户：用 Context
- 复杂客户端状态、需要中间件或严格追踪：用专门状态库
- 接口数据：单独做服务端缓存，不要和弹窗开关混在一个 store 里

Context 的问题是，Provider 的值一变，消费它的组件都会重渲染。值要拆分，或者把变化频繁的状态不要放进同一个 Context。

`useReducer` 适合状态字段多、更新规则明确的场景。它和 Redux 的思想接近，但范围只在当前组件树。

服务端状态和客户端状态分开后，加载中、失败、缓存过期这些问题有专门工具处理，页面不必自己维护一整套请求状态。

**追问**

- 为什么不把所有状态都放全局：全局状态一变，影响面大，排查也更难。
- Context 和 Redux 怎么选：只是少量跨层传递用 Context；状态变化频繁、模块多、需要严格约束时再上专门库。

## 7. Redux 的数据流是怎样的？

**先答**

界面派发 action。reducer 根据旧 state 和 action 计算新 state。store 保存状态并通知订阅者。异步逻辑通过中间件处理。现在用 Redux 时，优先 Redux Toolkit。

**深入**

单向数据流是：

1. 用户操作触发 `dispatch(action)`
2. reducer 接收旧状态和 action，返回新状态
3. store 更新后通知订阅组件
4. 组件根据新状态重新渲染

reducer 必须是纯函数，不能直接改旧 state，也不能在里面发请求。异步请求放中间件，例如 thunk。请求完成后再 dispatch 成功或失败的 action。

Redux Toolkit 用 `createSlice` 减少样板代码，内部用 Immer，所以可以写看起来像直接修改的代码，实际仍会生成新状态。请求状态可以用 RTK Query 处理缓存和失效。

Redux 适合状态来源复杂、需要明确追踪每次变更的应用。如果只是几个页面共享用户信息，未必需要上 Redux。

**追问**

- 为什么不能直接改 state：直接修改后引用可能不变，订阅者不知道要更新，时间旅行和调试也会失效。
- action 和 reducer 怎么分工：action 描述发生了什么，reducer 决定状态怎么变。

## 8. 什么是虚拟 DOM？它一定更快吗？

**先答**

虚拟 DOM 是用 JavaScript 对象描述真实 DOM 结构。更新时比较新旧描述，尽量减少不必要的真实 DOM 操作。它带来的是可维护的编程模型，不保证任何场景都更快。

**深入**

直接操作 DOM 很贵，尤其是频繁读写布局。虚拟 DOM 让开发者按状态重渲染，框架再比较前后差异，把变更提交到真实 DOM。

它不一定更快，原因是：

- 比较本身也有成本
- 如果每次都大面积重渲染，虚拟 DOM 也救不了
- 手写精细的 DOM 更新，在局部场景可能更快，但难维护

React 选择虚拟 DOM，主要是为了声明式编程、跨平台渲染和可预期的更新模型。性能优化仍然要靠减少渲染范围、稳定 key、懒加载和虚拟列表。

不要把“用了 React”直接等同于“性能更好”。页面卡顿时，先用 Profiler 看是谁在重复渲染。

**追问**

- 虚拟 DOM 和 Fiber 是什么关系：虚拟 DOM 是界面描述，Fiber 是 React 用来协调和调度这些更新的内部架构。
- 为什么列表要稳定 key：没有稳定身份，比较时就更容易错误复用或重建节点。

## 9. React 如何做性能优化？

**先答**

先减少不必要渲染：合理拆分组件，必要时再用 `memo`、`useMemo`、`useCallback`。把状态放在真正需要它的地方。路由和组件做懒加载，长列表做虚拟化。优化前先测量。

**深入**

最常见的问题是父组件一更新，整棵子树都跟着渲染。处理顺序通常是：

1. 用 Profiler 找到重复渲染的组件
2. 把状态下降到真正使用它的子组件
3. 把昂贵子树拆出去，避免被无关状态带动
4. 确认子组件确实因为引用变化而重渲染，再加 `memo`
5. 传给 memo 子组件的回调和对象，再考虑稳定引用

懒加载解决的是首屏包体积。`React.lazy` 配合 `Suspense`，按路由或按组件拆分。长列表不要一次渲染上千个节点，用虚拟列表只渲染可视区域附近的项。

不要一上来就给所有组件包 `memo`。比较 props 也有成本，而且 props 每次都是新引用时，`memo` 根本不起作用。

**追问**

- 为什么状态下沉有效：状态变化只会触发持有它的组件及其子树更新，不会带动无关兄弟节点。
- 优化完成的标准：关键交互的渲染次数和耗时下降，而不是代码里出现了多少个 `memo`。

## 10. `useMemo` 和 `useCallback` 有什么用？

**先答**

`useMemo` 缓存计算结果。`useCallback` 缓存函数引用。它们本身也有成本，只在依赖稳定、并且下游确实需要时使用。传给 memo 子组件的回调，常常需要稳定引用。

**深入**

```js
const total = useMemo(() => calcTotal(list), [list]);
const handleSave = useCallback(() => save(id), [id]);
```

`useMemo` 适合计算明显昂贵、并且依赖不常变的场景。普通的小计算直接写就行。

`useCallback(fn, deps)` 等价于 `useMemo(() => fn, deps)`。它缓存的是函数引用，不是函数执行结果。子组件如果用 `memo` 包过，并且 props 比较依赖函数引用，稳定回调才有意义。

依赖数组必须写对。漏依赖会拿到旧值；依赖每次都变，缓存就失效。

这两个 Hook 都不是语义保证。React 在某些情况下仍可能丢掉缓存重新计算。所以不要把必须执行的副作用放进 `useMemo`。

**追问**

- 为什么到处包 `useCallback` 反而更慢：每次渲染都要比较依赖，收益却可能为零。
- 子组件没包 `memo` 时，稳定回调有用吗：通常没用，因为父组件一渲染，子组件本来就会渲染。

## 11. 什么是 React Fiber？

**先答**

Fiber 是 React 16 之后的协调架构。它把渲染工作拆成可中断的单元，让紧急更新可以先处理。并发特性、优先级调度都建立在这套架构上。

**深入**

旧的协调过程一旦开始，就要把整棵树比较完，页面在这段时间里可能卡住。Fiber 把每个组件对应成一个工作单元，单元之间可以暂停、恢复，也可以丢掉过期的工作。

这样带来几个结果：

- 输入、点击这类高优先级更新可以打断低优先级渲染
- 渲染阶段可以做一部分、停一下，再继续
- 过期的渲染结果可以放弃，避免把旧界面提交上去

Fiber 节点里会保存组件类型、props、state、副作用标记，以及指向父节点、子节点和兄弟节点的链接。面试时讲清“可中断、可恢复、按优先级更新”即可，不必背内部字段名。

并发不等于多线程。JavaScript 仍在主线程执行，Fiber 解决的是把长任务拆开，给浏览器响应留出机会。

**追问**

- 为什么渲染函数必须纯：渲染阶段可能被中断后重来，副作用如果写在渲染里，就可能执行多次。
- Fiber 和虚拟 DOM：虚拟 DOM 描述界面，Fiber 负责如何安排和提交这些更新。

## 12. 类组件生命周期如何对应到 Hooks？

**先答**

挂载后对应 `useEffect(..., [])`。依赖更新对应带依赖数组的 `useEffect`。卸载清理对应 effect 返回的函数。`useLayoutEffect` 在绘制前同步执行，适合测量布局。

**深入**

对应关系可以这样记：

- `componentDidMount`：`useEffect(() => { ... }, [])`
- `componentDidUpdate`：依赖变化后重新执行的 `useEffect`
- `componentWillUnmount`：effect 返回的清理函数
- `shouldComponentUpdate`：`memo`，或自己比较 props
- `componentDidCatch`：目前仍用类组件做错误边界

`useEffect` 在浏览器绘制之后执行，不会挡住首屏绘制。`useLayoutEffect` 在 DOM 更新后、浏览器绘制前同步执行。如果要先测量尺寸再改样式，用 `useLayoutEffect`，否则用户可能看到闪烁。它会阻塞绘制，不要把请求和重计算放进去。

类组件的 `componentDidUpdate` 能拿到 `prevProps`。Hooks 里如果需要上一次的值，可以用 ref 自己保存，不要误以为 effect 天然提供旧值。

**追问**

- 为什么请求不放进 `useLayoutEffect`：它会拖慢绘制，而且请求本来就不需要在绘制前完成布局测量。
- 严格模式为什么让 effect 看起来执行两次：开发环境会故意挂载、清理、再挂载，用来检查清理逻辑是否完整。

## 13. JSX 本质是什么？为什么组件名必须大写？

**先答**

JSX 是 JavaScript 的语法扩展，用来在代码里描述界面结构。编译后会变成创建 React 元素的函数调用。组件名必须大写，是因为编译器和 React 靠首字母区分“这是内置标签”还是“这是自定义组件”。小写会被当成 HTML 标签字符串。

**深入**

浏览器不认识 JSX，需要 Babel、SWC 这类工具先做转换。旧的经典转换会把 JSX 编成 `React.createElement`：

```js
// JSX
<Button color="red">保存</Button>

// 经典转换
React.createElement(Button, { color: "red" }, "保存");
```

React 17 引入了新的 JSX 转换，现在的脚手架通常默认启用。业务代码不必再为了 JSX 显式引入 `React`，编译结果改为从 `react/jsx-runtime` 引入 `jsx` / `jsxs`：

```js
import { jsx as _jsx } from "react/jsx-runtime";

_jsx(Button, { color: "red", children: "保存" });
```

两种转换的终点一样：得到描述界面的 React 元素对象。元素里会记下 `type`、`props` 和 `key`。真正挂到页面上，还要经过渲染和提交。

JSX 不是 HTML，写法也跟 HTML 不完全相同：

- 属性用驼峰，例如 `className`、`htmlFor`、`onClick`
- 必须闭合，多个节点要有一个父节点，或用 Fragment `<>...</>`
- `{}` 里写 JavaScript 表达式，不能写 `if` 语句

组件名大写，对应的是编译规则。`<div />`、`<span />` 这类以小写字母开头的标签，会被编译成字符串类型，React 按宿主环境的 DOM 节点处理。`<Button />` 以大写开头，会被编译成对变量 `Button` 的引用，React 再去调用这个函数或类。

如果把自定义组件写成 `<button />` 没问题，因为 `button` 本来就是 HTML 标签。如果把 `function greeting()` 写成 `<greeting />`，编译器会生成字符串 `"greeting"`，React 会去找一个叫 `greeting` 的 DOM 标签，而不会调用你的函数。页面上通常只会看到一个未知标签，组件逻辑根本不会执行。

带点的写法例外一些。`<Form.Item />` 这种成员表达式，即使开头是大写命名空间，也会按组件处理，因为编译结果引用的是 `Form.Item` 这个值，不是字符串。

**例子**

```jsx
function Welcome() {
  return <h1>你好</h1>;
}

function App() {
  return (
    <>
      <div>这是内置标签</div>
      <Welcome />
    </>
  );
}
```

**追问**

- 为什么 JSX 里能写 `map`，不能写 `if`：`{}` 只接受表达式。条件渲染用三元、`&&`，或提前把结果算好再放进去。
- 新 JSX 转换之后，文件里还要 `import React` 吗：使用新转换时，为了 JSX 本身通常不必。若代码里用了 `useState`、`memo` 这类 API，仍要从 `react` 按需引入。

## 14. props 和 state 有何不同？

**先答**

`props` 是父组件传进来的只读输入，当前组件不能改。`state` 是组件自己持有的数据，更新后会触发重新渲染。界面由这两者共同决定。需要改数据时，要么更新自己的 `state`，要么通过回调请父组件改。

**深入**

`props` 描述“外面希望我现在显示什么”。它可以是字符串、对象、数组，也可以是回调函数。子组件读取 `props`，按约定渲染。父组件下一次传来新的 `props`，子组件就会再渲染一次。

`state` 描述“我自己记住了什么”。例如输入框当前值、弹窗开关、当前选中项。函数组件用 `useState` 或 `useReducer` 保存。调用更新函数后，React 安排一次重新渲染，下一次执行组件函数时拿到新值。

两者的边界可以这样记：

- 来源：`props` 来自父组件，`state` 来自组件内部
- 修改权：`props` 对当前组件只读，`state` 由当前组件更新
- 变化结果：两者变化通常都会让当前组件重新渲染
- 传递方向：`props` 向下流。子组件要改父级数据，调用父组件通过 `props` 传来的回调

不要在子组件里直接改 `props` 对象的字段。即便这次界面碰巧变了，父组件的数据源并没有按单向数据流更新，后续很难排查。对象类型的 `props` 如果被原地修改，还可能因为引用没变，让依赖浅比较的优化失效。

`props` 变化时，如果某份 `state` 需要跟着变，优先考虑渲染期间由 `props` 计算出来，或把状态提升到父组件。在 effect 里无条件“看到 props 变了就 setState”，容易造成二次渲染和不同步。

受控组件就是把表单值放到 `state` 或父级 `props` 里，输入过程通过回调改回去。这样 `props` 和 `state` 的职责仍然清楚：谁持有数据，谁负责更新。

**追问**

- 子组件能不能有自己的 `state`，同时又接收 `props`：能。常见做法是用 `props` 决定展示，用 `state` 管理仅属于自己的交互细节。
- 为什么说 `props` 是只读的：React 按单向数据流更新。子组件改 `props` 等于绕开数据源，父组件下次渲染还可能把值盖回去。

## 15. 为什么更新 state 后不能立刻读到新值？什么是批量更新？

**先答**

`setState` 做的是预约一次更新，当前这次函数执行里的 `state` 仍是旧快照。所以下一行立刻读取，拿到的还是更新前的值。批量更新是指同一轮里的多次 `setState` 合并成一次重新渲染，减少重复计算。React 18 使用 `createRoot` 之后，定时器、Promise 里的更新默认也会批量处理。

**深入**

函数组件每次渲染都有自己的一份 `state`。事件处理函数通过闭包读到的，是这一次渲染对应的值：

```js
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    console.log(count); // 仍是点击前的值
  }
}
```

`setCount` 不会改掉当前闭包里的 `count`。它告诉 React：下一次渲染请用新状态。等 React 重新执行 `Counter` 时，才会出现新的 `count`。类组件里 `this.setState` 之后立刻读 `this.state`，也是同样的模型。

如果下一次更新依赖旧值，用函数式更新，让 React 把最新排队值传进来：

```js
setCount((c) => c + 1);
setCount((c) => c + 1);
```

连续写两次 `setCount(count + 1)`，两次都基于同一个旧 `count`，最终通常只加了一次。函数式更新会按队列依次计算，结果加两次。

批量更新解决的是另一件事：一次点击里改了 `count`、`loading`、`error`，没必要渲染三遍。React 会等当前事件处理函数跑完，再带着所有新状态渲染一次。这样既能保证同一次事件里读到的 `state` 一致，也能少做无用渲染。

React 18 使用 `createRoot` 之后，自动批量处理的范围更大：

- React 事件处理函数里的更新
- `setTimeout`、Promise、`fetch` 回调里的更新
- 原生 DOM 事件里的更新

React 17 及更早版本，通常只在 React 事件处理函数里批量。升级后不要再假设“每次 `setState` 都会立刻同步渲染一遍”。

确实需要立刻把某次更新提交到 DOM 时，可以用 `flushSync`。它会强制同步刷新，打断批量，只适合测量布局这类少数场景。业务代码里更稳妥的做法是：更新状态，让下一次渲染去读新值。

**例子**

```js
function handleSave() {
  setSaving(true);
  setError(null);
  // React 18 中，这两次更新通常合并成一次渲染
}

setTimeout(() => {
  setCount((c) => c + 1);
  setFlag(true);
  // React 18 + createRoot：这里也会批量
}, 1000);
```

**追问**

- 为什么 `console.log(count)` 看不到新值：这次渲染的 `count` 是常量快照。新值要等下一次组件函数执行才会出现。
- 批量更新会不会让界面少更新一次该有的状态：不会。合并的是渲染次数，队列里的更新仍会按顺序算进最终状态。

## 16. `useRef` 有哪些用途？和 `useState` 怎么选？

**先答**

`useRef` 返回一个在多次渲染之间保持不变的对象，通过 `ref.current` 读写。改 `current` 不会触发重新渲染。它常用来拿 DOM 节点，也常用来保存定时器 id、上一次的值、最新回调这类“要记住，但不必驱动界面”的数据。界面需要跟着变时，用 `useState`。

**深入**

`useRef(initialValue)` 的返回值形如 `{ current: initialValue }`。组件重新执行时，React 交回同一个 ref 对象，所以 `current` 能跨渲染存活。这和普通局部变量不同：普通变量每次渲染都会重新开始。

常见用途有三类：

1. 引用 DOM。把 `ref` 交给 `<input ref={inputRef} />`，提交后在事件里 `inputRef.current.focus()`。
2. 保存可变实例值。例如 `timerRef.current` 记下定时器，卸载或依赖变化时清掉。
3. 读取最新值，避开过期闭包。把最新 `count` 或回调写进 ref，异步回调里读 `ref.current`，就不必为了拿新值而重建订阅。

选择标准很直接：这个值变了，界面要不要重画？要，就放 `state`。不要，只是给后续逻辑用，就放 `ref`。把输入框内容放进 ref，页面不会随输入更新；把每次渲染都在变的鼠标坐标放进 `state`，又会造成大量无意义渲染。

不要在渲染过程中为了“顺便改界面”去写 `ref.current`。渲染必须尽量纯，严格模式还可能把渲染函数执行两次。读写 DOM、记定时器，放到事件或 effect 里。

React 18 里，函数组件默认不能把 `ref` 当普通 `props` 接收。父组件要把 ref 传到子组件内部的 DOM 上，子组件需要 `forwardRef`。这和 `useRef` 本身是两件事：一个负责创建容器，一个负责把容器接到子树里。

`useRef` 也不会替代依赖比较。你把回调放进 ref，只是让 effect 能读到新函数；界面上该由 `state` 驱动的部分，仍然要走状态更新。

**例子**

```js
function SearchBox() {
  const inputRef = useRef(null);
  const [keyword, setKeyword] = useState("");

  function focusInput() {
    inputRef.current?.focus();
  }

  return (
    <>
      <input
        ref={inputRef}
        value={keyword}
        onChange={(e) => setKeyword(e.target.value)}
      />
      <button type="button" onClick={focusInput}>
        聚焦
      </button>
    </>
  );
}
```

这里 `keyword` 要显示在输入框里，所以用 `state`。`inputRef` 只是为了拿到节点并调用 `focus`，用 `ref`。

**追问**

- `ref.current` 变了，为什么屏幕没反应：更新 ref 不会安排重新渲染。React 不知道要用新值再画一次。
- 回调用 ref 保存最新值，和把回调写进 effect 依赖，怎么选：订阅只想建立一次、又必须调用到最新回调时，用 ref 更合适。依赖本身就该触发重新订阅时，仍把依赖写全。

## 17. `useEffect` 的依赖数组怎么写？为什么副作用要可清理、可重跑？

**先答**

依赖数组列出 effect 用到的响应式值：`props`、`state`，以及由它们算出来的变量。不传数组，每次渲染后都执行。传 `[]`，表示不依赖任何会变的值。漏写依赖会读到旧闭包，多写不稳定引用会让副作用反复执行。清理函数用来撤销上一次副作用，这样依赖变化和卸载时都能安全重跑。

**深入**

`useEffect` 用来把组件和外部系统同步起来：请求数据、订阅事件、操作非 React 控件、设置定时器。它在浏览器绘制之后执行，不会挡住这一帧的画面。

依赖数组的三种写法：

- 不传第二个参数：每次渲染提交后都执行 effect
- `[]`：挂载后执行，卸载时执行清理
- `[id, enabled]`：这两个值按 `Object.is` 比较，有变化就先清理再执行

依赖要写全，判断标准是：effect 里读到的、并且会随渲染变化的值，都应该出现在数组里。漏掉 `userId`，从用户 A 切到用户 B 时，effect 可能不重跑，页面继续展示 A 的数据。

对象、数组、函数如果在组件函数里现写，每次渲染都是新引用。把它们放进依赖，effect 就会每次都重跑。处理顺序通常是：

1. 能在 effect 内部创建的函数，就写在 effect 里面
2. 能由原始值算出来的，依赖原始值，例如 `user.id`，不要依赖整个 `user` 对象
3. 确实要传给 memo 子组件或作为依赖时，再用 `useMemo`、`useCallback` 稳定引用
4. 和渲染无关的最新值，可以放进 ref

副作用要可清理，是因为同一次 effect 可能执行多次。依赖变了，上一次订阅还在，就必须先取消，再按新依赖重新订阅。组件卸载时也要取消，否则定时器、WebSocket、全局监听会留在页面上。

副作用要可重跑，是因为 React 把 effect 看成“当前依赖下，外部系统应处于什么状态”，而不是“只准做一次的初始化”。开发环境的严格模式会故意挂载、清理、再挂载，用来暴露“只订阅、不取消”这类问题。生产环境每个真实挂载周期仍只对应一套订阅，前提是清理函数写对了。

请求类 effect 还要处理过期结果。`id` 从 1 变成 2 之后，请求 1 可能后回来。清理时要忽略旧请求，或用 `AbortController` 中断它，避免旧数据覆盖新页面。

**例子**

```js
useEffect(() => {
  const controller = new AbortController();

  fetch(`/api/users/${userId}`, { signal: controller.signal })
    .then((res) => res.json())
    .then((data) => setUser(data))
    .catch((err) => {
      if (err.name !== "AbortError") setError(err);
    });

  return () => controller.abort();
}, [userId]);
```

`userId` 变化时，先中断上一次请求，再按新 id 重新请求。卸载时同样中断。

**追问**

- 为什么不能靠省略依赖来“只跑一次”：省略后，effect 会一直拿着某次渲染的旧值。现在看起来省事，条件一变就会错。
- 清理函数什么时候执行：下一次该 effect 重新执行之前，以及组件卸载时。严格模式的开发检查里，首次挂载后也会走一遍清理再重跑。

## 18. `useLayoutEffect` 和 `useEffect` 有何不同？

**先答**

两者都会在 DOM 更新后执行，并且都能返回清理函数。`useLayoutEffect` 在浏览器绘制前同步执行，适合先测量尺寸再改布局，避免闪烁。`useEffect` 在绘制后执行，适合请求、订阅、日志这类不必挡住画面的工作。默认优先用 `useEffect`。

**深入**

一次更新提交到 DOM 之后，时间顺序大致是：

1. React 更新 DOM
2. `useLayoutEffect` 同步执行，此时可以读到最新布局，用户还看不到这一帧
3. 浏览器绘制
4. `useEffect` 执行

`useLayoutEffect` 里如果读 `getBoundingClientRect`，再同步 `setState` 调整位置，用户通常看不到中间那一帧错误布局。工具提示定位、根据内容高度展开面板，属于这类需求。

代价是它会阻塞绘制。里面如果做重计算、同步请求或大范围改 DOM，页面会卡住，输入也会迟滞。数据请求、事件订阅、埋点，放到 `useEffect`。

服务端渲染时没有布局，也没有 `window`。`useLayoutEffect` 在服务端不会执行，React 还会给出警告。同构页面里，能放到 `useEffect` 的逻辑就不要放进 `useLayoutEffect`。确实要在客户端首屏避免闪烁时，再单独处理服务端和客户端的差异。

清理时机也不同步：`useLayoutEffect` 的清理发生在下一次布局 effect 之前，仍然赶在绘制前。`useEffect` 的清理发生在绘制之后。切换依赖时，两种 Hook 都会先清理上一次，再执行下一次。

和类组件对照时，可以粗记：`useLayoutEffect` 更接近 `componentDidMount` / `componentDidUpdate` 里同步读布局的时机，`useEffect` 更接近绘制后的副作用。新代码按“会不会闪、会不会挡绘制”来选即可。

**例子**

```js
function Tooltip({ targetRef }) {
  const tipRef = useRef(null);
  const [top, setTop] = useState(0);

  useLayoutEffect(() => {
    const rect = targetRef.current.getBoundingClientRect();
    const height = tipRef.current.offsetHeight;
    setTop(rect.top - height);
  }, [targetRef]);

  return (
    <div ref={tipRef} style={{ position: "fixed", top }}>
      提示
    </div>
  );
}
```

先测量再定位，放在 `useLayoutEffect`，避免提示先出现在错误位置再跳一下。

**追问**

- 什么时候必须用 `useLayoutEffect`：绘制前必须根据最新 DOM 改样式或滚动位置，否则用户会看到闪烁。
- 为什么请求不要放进 `useLayoutEffect`：请求不需要布局信息，却会推迟绘制。它属于 `useEffect` 的职责。

## 19. Hooks 的调用规则是什么？为什么不能写在条件里？

**先答**

Hooks 只能在函数组件或自定义 Hook 的顶层调用，不能放进条件、循环、嵌套函数，也不能在普通函数里调用。React 按调用顺序把每一份 Hook 状态对上号。某次渲染少调用或多调用一次，后面的状态就会错位。

**深入**

规则可以记成两条：

1. 只在最顶层调用 Hooks。每次渲染的调用顺序必须一致。
2. 只在 React 函数里调用 Hooks。也就是函数组件，或以 `use` 开头的自定义 Hook。

React 并不靠 Hook 的变量名区分状态。函数组件第一次执行时，`useState`、`useEffect`、`useRef` 按出现顺序排成一条链表。后续渲染再按同样顺序取出对应的那一份。名字只是给人看的。

所以下面这种写法会出问题：

```js
function Profile({ enabled }) {
  if (enabled) {
    const [name, setName] = useState("");
  }
  const [age, setAge] = useState(0);
}
```

`enabled` 为 `true` 时，第一个 Hook 是 `name`，第二个是 `age`。下一次 `enabled` 变成 `false`，第一个 Hook 变成了 `age`，React 仍把原来 `name` 的状态交给它。界面会错乱，开发环境通常还会直接报错。

循环和条件是同一类问题：次数或路径随渲染变化，顺序就不稳定。提前 `return` 也一样，如果 `return` 后面还有 Hook，有的渲染路径会少执行几个 Hook。正确做法是 Hooks 全部写在前面，条件只决定要不要渲染某段界面，或决定 effect 内部做什么。

自定义 Hook 可以调用其他 Hooks，因为它最终仍是在组件渲染期间按固定顺序执行。普通工具函数没有这份调用顺序，里面不能写 `useState`。

工程上靠 `eslint-plugin-react-hooks` 检查这两条规则，以及 effect 依赖是否写全。面试时把“顺序对应状态”讲清楚，比背规则条文更重要。

**追问**

- 条件里能不能调用普通函数：能。受限的是 Hooks。可以把条件逻辑留在渲染里，把必须存在的状态始终声明在顶层。
- 自定义 Hook 为什么必须以 `use` 开头：这是约定，方便人和 lint 识别“这里面有 Hooks，调用方也必须遵守 Hooks 规则”。

## 20. `React.memo` 做什么？什么时候不该用？

**先答**

`React.memo` 给函数组件做一层浅比较。父组件重新渲染时，如果 props 浅比较相等，就可以跳过这次子组件渲染。它适合渲染成本高、并且经常被无关父状态带着更新的组件。props 每次都是新引用、组件本身很轻、或者它几乎每次都要更新时，不必用。

**深入**

默认情况下，父组件一渲染，子组件就会跟着渲染，即使传下去的 props 内容没变。`memo` 在渲染前比较新旧 props：

```js
const UserCard = memo(function UserCard({ user, onSelect }) {
  return <button onClick={() => onSelect(user.id)}>{user.name}</button>;
});
```

浅比较用 `Object.is` 看每个 prop。数字、字符串没变就能命中。对象、数组、函数比的是引用。父组件每次渲染都执行 `onSelect={() => ...}`，或传入 `{ id: user.id }` 这种新对象，`memo` 就会认为 props 变了，优化失效。

所以 `memo` 通常要和稳定的 props 一起看：

- 传给 memo 子组件的回调，必要时用 `useCallback`
- 传下去的对象，必要时用 `useMemo`
- 能把状态下沉、把昂贵子树拆开时，先做结构调整

`memo` 只挡住“父组件传来的 props 没变”这一类更新。子组件自己的 `state` 变了，或者它读取的 Context 变了，仍然会重新渲染。

不该用的情况也很具体：

- 组件渲染很便宜，比较 props 的成本接近甚至超过重新渲染
- 父组件每次都传入新的对象或函数，比较永远失败
- 组件几乎每次都要更新，例如跟随鼠标位置
- 还没有用 Profiler 确认它在重复渲染

`memo` 的第二个参数可以自定义比较函数 `(prevProps, nextProps) => boolean`。返回 `true` 表示 props 相等、跳过渲染。这和类组件 `shouldComponentUpdate` 的返回值含义相反。自定义比较如果漏比字段，界面会不更新，风险比默认浅比较更高。

**追问**

- 子组件包了 `memo`，父组件传入匿名函数会怎样：函数引用每次都变，浅比较失败，子组件仍会渲染。
- `memo` 和 `useMemo` 有什么差别：`memo` 缓存的是组件渲染结果，`useMemo` 缓存的是某个计算值。

## 21. Context 有什么缺点？如何减少多余渲染？

**先答**

Context 适合主题、语言、当前用户这类跨层共享。缺点是 Provider 的 `value` 一变，所有消费该 Context 的组件都会重新渲染；中间层就算自己不读这份数据，也拦不住下面的消费者更新。要减少多余渲染，就把 Context 拆细，把 `value` 稳定住，并避免把变化频繁的状态塞进同一个大 Context。

**深入**

`useContext` 读取的是最近一层 Provider 的值。这个值按 `Object.is` 比较。Context 变化时，真正重新渲染的是消费者；中间组件如果自己不读 Context，并不会因为这次 Context 更新而单独再渲染一遍。常见写法会在每次渲染新建对象：

```jsx
<ThemeContext.Provider value={{ theme, setTheme }}>
  {children}
</ThemeContext.Provider>
```

即便 `theme` 没变，`value` 也是新引用，所有消费者都会更新。第一处优化是把值缓存起来：

```jsx
const value = useMemo(() => ({ theme, setTheme }), [theme]);
```

第二处是拆分。一个 Context 同时放用户信息、主题、弹窗开关，任何一个字段变化都会通知全部消费者。按变化频率和读取范围拆开，例如 `UserContext`、`ThemeContext`。只关心主题的按钮，就不会被用户资料刷新带着走。

状态和更新函数也可以拆开。`dispatch` 或 `setState` 的引用通常是稳定的。把它们放到单独的 Context 里，只负责触发更新的组件就不必订阅那份经常变化的 state。

组件组合也能缩小影响面。如果中间层只是把 `children` 传下去，自己并不消费 Context，那么父级因 Context 重渲染时，可以把已经创建好的 `children` 继续传下去，避免无关子树跟着重算。这要求这些 `children` 不是在消费了 Context 的组件内部重新创建的。

Context 也不擅长高频变化。输入过程中的每个字符、鼠标移动、滚动位置，更适合留在局部 `state`，或交给专门的状态库做选择订阅。Context 负责“很多层都要读、但更新不那么频繁”的数据。

默认值只在找不到 Provider 时生效。给 `createContext` 一个默认对象，并不能阻止 Provider 更新时的重渲染。

**例子**

```jsx
const CountStateContext = createContext(0);
const CountDispatchContext = createContext(null);

function CountProvider({ children }) {
  const [count, setCount] = useState(0);
  return (
    <CountDispatchContext.Provider value={setCount}>
      <CountStateContext.Provider value={count}>
        {children}
      </CountStateContext.Provider>
    </CountDispatchContext.Provider>
  );
}
```

只调用 `setCount` 的按钮订阅 dispatch，不必因为 `count` 变化而渲染。

**追问**

- 消费了 Context 的组件包上 `memo` 还有用吗：父组件传来的 props 没变时，`memo` 仍可能挡住父级带来的渲染。Context 的值变了，这个消费者自己还是会更新。
- Context 和 Redux 一类库怎么分工：少量跨层传递用 Context。需要按字段订阅、中间件、严格追踪时，再用专门状态库。

## 22. 错误边界是什么？捕获不了哪些错误？

**先答**

错误边界是能捕获子树渲染错误的组件，用来展示降级界面，避免整页白屏。React 18 里仍用类组件实现，通过 `static getDerivedStateFromError` 更新降级状态，用 `componentDidCatch` 打日志。它捕获的是渲染过程中的错误，事件处理和异步回调里的错误要自己 `try/catch`。

**深入**

错误边界包在可能出错的子树外面。子组件渲染、生命周期或构造函数里抛错时，React 会沿着组件树向上找最近的错误边界，改用它的降级 UI。错误边界自己的渲染如果再抛错，会继续向外找更上层的边界。

一个最小实现是：

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error, info) {
    report(error, info.componentStack);
  }

  render() {
    if (this.state.hasError) return this.props.fallback;
    return this.props.children;
  }
}
```

`getDerivedStateFromError` 在渲染阶段根据错误得到新 state，必须是纯的。`componentDidCatch` 在提交阶段执行，适合上报。函数组件目前没有对等的官方 Hook，业务里可以继续写类组件，或使用基于类组件封装的现成库。

错误边界捕获不了这些错误：

- 事件处理函数里的错误，例如点击回调
- `setTimeout`、Promise、`async` 函数等异步代码里的错误
- 服务端渲染过程中的错误
- 错误边界自身抛出的错误

这些场景要在出错的地方处理。事件里请求失败，用 `try/catch` 后 `setState` 展示错误信息。异步任务同样先捕获，再把结果写回状态。错误边界负责的是“渲染已经坏了，至少保住周围页面”。

粒度也要合适。整个应用只包一层，任何局部错误都会换成一张大的失败页。路由级、卡片级各放边界，一块图表出错时，导航和其它模块还能用。恢复时通常要重置边界内部的 `hasError`，并更换子树的 `key`，让坏掉的组件重新挂载。

开发环境里，未捕获的渲染错误会先被开发覆盖层展示，这和错误边界是否生效是两层机制。生产环境才真正依赖降级 UI。

**追问**

- 为什么点击报错不会走进错误边界：错误边界只处理 React 渲染子树时的异常。事件回调已经离开了那次渲染，需要回调自己捕获。
- 错误边界能捕获子组件 effect 里的错误吗：effect 在提交后执行，抛错不会按渲染错误那样被边界接住，应在 effect 内部处理。

## 23. React 的严格模式做什么？

**先答**

`StrictMode` 是开发环境的检查工具，用来提前发现不安全的写法和缺失的清理。它会额外执行渲染，并在 React 18 开发环境里对组件做挂载、卸载、再挂载。生产环境不会启用这些重复行为。它帮助你把渲染写成纯函数，把副作用写成可清理、可重跑。

**深入**

用法是包在需要检查的树上：

```jsx
createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

开发环境里，严格模式主要做这些事：

- 对组件函数、部分 Hook 的初始化函数额外执行一次，暴露渲染阶段的副作用
- React 18 起，开发环境会模拟挂载后立刻卸载再挂载，并尽量恢复原有状态，用来检查 effect 清理是否完整
- 提示过时 API，例如字符串 ref、旧的 `findDOMNode`
- 提示不安全的生命周期，以及部分遗留 Context API 的问题

所以你会看到：`console.log` 在组件函数里打了两次，`useEffect` 请求也发了两次。这通常说明正在接受检查。先看清理函数有没有取消请求、移除监听、清掉定时器。清理写对之后，多出来的那一次执行应当能被撤销，页面结果仍正确。

严格模式不会替你修复问题，也不会改变生产构建的执行次数。不要为了让日志只出现一次，就在代码里判断环境后跳过 effect。那会把检查关掉，真正的泄漏还在。

它检查的范围取决于包裹位置。只包某个子树，就只检查这棵子树。新项目建议在根节点打开。旧项目可以分模块打开，先修渲染不纯和缺少清理的组件。

严格模式和并发特性是配合关系：将来如果组件被隐藏后再显示，状态可能被复用，effect 必须能重新同步。现在开发环境的反复挂载，就是在提前按这个标准要求代码。

**追问**

- 生产环境 effect 会执行两次吗：按正常挂载和依赖变化执行。开发环境多出来的那一次，是严格模式的检查。
- 为什么渲染函数里不能发请求：严格模式和并发渲染都可能让渲染执行多次。请求应放在事件或 effect 里，并且可以取消或忽略过期结果。

## 24. `useReducer` 适合什么场景？

**先答**

`useReducer` 用 reducer 根据旧 state 和 action 算出新 state。它适合字段较多、更新规则明确、下一次状态依赖上一次状态的场景。状态很简单时，`useState` 更直接。`dispatch` 的引用是稳定的，方便向下传递。

**深入**

基本写法是：

```js
const [state, dispatch] = useReducer(reducer, initialState);
```

`reducer(state, action)` 必须是纯函数，返回新状态，不改旧对象，不发请求。组件通过 `dispatch({ type: "increment" })` 描述发生了什么，具体怎么变集中在 reducer 里。

适合用它的情况：

- 一个对象里有多个相关字段，例如 `{ status, data, error }`
- 更新分支多，用一堆 `setState` 容易漏改某个字段
- 下一次值依赖当前值，更新逻辑希望集中测试
- 要把稳定的 `dispatch` 传给深层子组件，避免层层传递多个回调

请求过程就是典型例子。开始时变成 loading，成功时写入 data 并结束 loading，失败时写入 error。这些字段要一起变，放在 reducer 里比分散的 `useState` 更不容易只改一半。

`useState` 更适合开关、输入值、当前 tab 这类独立而简单的状态。如果只是一个数字加一，上 `useReducer` 会把代码写重。

还可以传入第三个参数做惰性初始化：

```js
useReducer(reducer, initialArg, init);
```

`init(initialArg)` 只在首次渲染计算初始状态，适合初始值需要从 `props` 做一次较重计算的情况。

`useReducer` 的状态属于调用它的那个组件，不会自动变成全局 store。多个组件要共享同一份复杂状态时，可以把 `state` 和 `dispatch` 放进 Context，或者再交给 Redux、Zustand 这类库。它和 Redux 的思想接近，但没有中间件、devtools 约定和模块拆分这些配套。

**例子**

```js
function reducer(state, action) {
  switch (action.type) {
    case "load":
      return { status: "loading", data: null, error: null };
    case "success":
      return { status: "success", data: action.data, error: null };
    case "fail":
      return { status: "error", data: null, error: action.error };
    default:
      return state;
  }
}
```

**追问**

- `dispatch` 为什么适合往下传：它在组件生命周期内引用稳定，memo 子组件不会因为回调引用变化而反复渲染。
- reducer 里能不能直接改 `state`：按 React 的约定应返回新对象。直接修改可能让 React 以为状态没变，后续更新也会互相干扰。

## 25. Redux Toolkit 解决了什么？

**先答**

Redux Toolkit 是现在写 Redux 的官方推荐方式。它减少手写 action type、action creator 和 switch reducer 的样板代码，内置 Immer，让你用看似直接修改的写法得到不可变更新。`configureStore` 默认接好 DevTools 和常用中间件。接口缓存可以用 RTK Query，不必自己在 store 里维护一整套请求状态。

**深入**

传统 Redux 的单向数据流本身清楚，但落地时重复劳动很多：每个功能都要定义常量、写 action 对象、在 reducer 里展开旧状态。漏写一次展开，就可能直接改到旧 state。异步还要再选中间件、约定 pending / fulfilled / rejected 三种 action。

Redux Toolkit 针对这些痛点给了固定用法：

- `configureStore`：创建 store，默认启用 Redux DevTools、`redux-thunk`，并做可序列化检查
- `createSlice`：把 name、初始状态、reducers 写在一起，自动生成 action creator
- Immer：在 slice reducer 里可以写 `state.value += 1`，内部仍生成新状态
- `createAsyncThunk`：约定一次异步任务的三种状态
- RTK Query：按接口定义做缓存、失效、轮询和请求去重

`createSlice` 之后，组件只关心 `dispatch(increment())` 和用 selector 读状态。action 类型字符串由 slice 名和 reducer 名拼出来，减少手写常量不一致的问题。

它没有改变 Redux 的核心约束：store 里的状态仍应可预测，更新仍通过 action 和 reducer。Toolkit 只是让正确写法变成默认写法。直接改从 `useSelector` 拿出来的对象，照样会破坏更新检测。

什么时候值得上 Redux Toolkit：多个页面共享客户端状态、更新来源多、需要时间旅行调试、团队需要统一模块边界。如果只是主题和登录用户，Context 或更轻的状态库往往够用。接口列表、详情缓存这类服务端状态，优先 RTK Query 或 React Query，避免把过期策略全部手写进 slice。

和早期 Redux 相比，面试时可以强调：现在讨论 Redux，默认指 Toolkit 这套写法，而不是手写 `switch` 和 `ACTION_TYPES`。

**例子**

```js
const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment(state) {
      state.value += 1;
    },
  },
});

export const { increment } = counterSlice.actions;
export default counterSlice.reducer;
```

**追问**

- 为什么 slice 里能写“直接修改”：Immer 会基于草稿生成新状态，真正放进 store 的仍是新引用。离开 Toolkit 后，不要把这种写法带到普通 reducer。
- RTK Query 和普通 slice 怎么分工：接口数据的缓存和失效交给 RTK Query。弹窗、筛选条件、向导步骤这类客户端状态留在 slice。

## 26. 为什么服务端状态不该全塞进 Redux？React Query 这类库解决什么？

**先答**

服务端状态的所有权在服务器，客户端拿到的只是一份会过期的缓存。把它和弹窗开关一起塞进 Redux，就要自己处理加载中、失败、去重、过期、重试和失效。React Query 这类库专门管理服务端缓存：按 query key 存数据，自动处理请求状态，并在合适的时机重新验证。

**深入**

客户端状态和服务端状态的差别在于：

- 客户端状态：当前 tab、向导步骤、主题。前端说了算，不必和服务器对账
- 服务端状态：用户资料、订单列表、搜索结果。前端只能暂存，别人可能已经改过，数据会过期

如果把所有接口结果都放进 Redux，页面通常还要再维护 `loading`、`error`、`lastFetched`。两个组件同时要同一份详情时，还要自己做请求去重。窗口重新聚焦、网络恢复、修改成功之后，又要决定哪些列表该重新拉。这些都是缓存问题，Redux 本身不提供现成策略。

React Query，现在也叫 TanStack Query，把这些问题收成一套模型：

- 用 query key 标识一份服务端数据，例如 `["user", userId]`
- 组件通过 `useQuery` 读取缓存，没有数据或数据过期时再请求
- 相同 key 的并发请求会合并
- 提供 `isLoading`、`isError`、`data`、`refetch`
- `staleTime` 决定多久内把数据视为新鲜
- 修改成功后用 `invalidateQueries` 让相关查询失效
- `useMutation` 处理提交，并衔接缓存更新

这样 Redux 或其它客户端 store 可以变瘦，只留真正的前端状态。页面也不必在每个 `useEffect` 里手写一套请求状态机。

React Query 不会取代所有全局状态。筛选条件如果要写进 URL 或跨页保留，仍是客户端状态。它解决的是“这份数据来自服务器，并且会被多个组件读取”。

即便不用这个库，原则仍然成立：服务端状态单独管理，给它缓存和过期策略；客户端状态按组件归属存放。两者混在一个 store 里，过期和同步会越来越难维护。

**追问**

- 已经用了 Redux，还要不要上 React Query：如果痛点是接口缓存、重复请求和失效，可以上。RTK Query 也是同一类方案，和现有 Redux 集成更近。
- query key 为什么重要：它既是缓存身份，也是失效范围。key 设计乱了，就会出现该刷新的没刷新，或不该共用的数据被共用。

## 27. 什么是 reconciliation？组件类型变化为什么会丢状态？

**先答**

reconciliation 是 React 比较新旧界面描述、决定如何更新的过程。它会尽量复用已有组件实例和 DOM 节点。判断能否复用时，先看位置上的组件类型和 `key`。同一位置从一种组件换成另一种组件，React 会卸载旧的、挂载新的，旧组件的 `state` 随之丢掉。

**深入**

每次状态更新后，React 会得到一棵新的元素树，再和上一次的树比较。完整比较任意两棵树代价很高，所以 React 采用启发式规则：

1. 不同类型的元素，会生成不同的树
2. 开发者可以用 `key` 提示哪些子节点在多次渲染中是稳定身份

对 DOM 标签来说，`<div>` 变成 `<span>`，旧节点拆掉，新节点重建。对组件来说，同一位置 `<Counter />` 变成 `<Profile />`，`Counter` 卸载，它的 `useState`、内部 DOM、effect 清理都会走完，然后才挂载 `Profile`。

同一位置、同一类型时，React 会复用组件实例，只更新 props。`state` 会保留：

```jsx
{isFancy ? <Counter /> : <Counter />}
```

这里两边都是 `Counter`，切换 `isFancy` 不会清掉计数。如果写成：

```jsx
{isFancy ? <FancyCounter /> : <Counter />}
```

类型变了，计数会回到初始值。

这也解释了几个常见现象：

- 在组件中间插入一层新的父节点，原来的子组件位置变了，状态可能重置
- 列表没有稳定 `key` 时，身份对错，输入框状态会跟着位置跑
- 给组件换 `key`，等于告诉 React 这是一个新身份，旧状态丢弃，组件重新挂载

`key` 只在兄弟节点之间比较。列表项用数据 id 做 `key`，排序后状态跟着数据走。组件类型相同但 `key` 不同，也会被当成不同实例。

理解 reconciliation 之后，就知道状态存在哪里：它跟组件实例走，组件实例跟“父节点下的位置 + 类型 + key”走。想保留状态，就要让这三者在更新前后保持稳定。

**追问**

- 同一个组件换了 props，状态会丢吗：类型和 key 不变时，实例会复用，状态保留，只是用新 props 重新渲染。
- 为什么随机 `key` 会丢状态：每次渲染身份都变，React 每次都卸载重建。

## 28. `useTransition` 和 `useDeferredValue` 做什么？

**先答**

它们都是 React 18 的并发特性，用来把紧急更新和非紧急更新分开，避免输入、点击被沉重渲染卡住。`useTransition` 把某次状态更新标成可中断的过渡，并给出 `isPending`。`useDeferredValue` 接收一个已经变化的值，先继续用旧值渲染不急的部分，等空闲后再跟上新值。

**深入**

默认情况下，`setState` 都按紧急更新处理。搜索框每敲一个字，如果立刻用新关键字过滤一张很大的列表，主线程可能一直忙着渲染，输入框会感觉迟滞。

`useTransition` 的用法是：输入值本身立刻更新，把过滤条件或 tab 切换放进 `startTransition`：

```js
const [isPending, startTransition] = useTransition();
const [query, setQuery] = useState("");
const [filter, setFilter] = useState("");

function handleChange(e) {
  const next = e.target.value;
  setQuery(next);
  startTransition(() => {
    setFilter(next);
  });
}
```

`query` 保证输入框即时响应。`filter` 的更新优先级更低，可以被下一次输入打断。`isPending` 为 `true` 时，可以给列表一块减弱的加载提示，旧列表仍留在屏幕上。

`useDeferredValue` 适合“值已经变了，但某个昂贵子树可以晚一点再用新值”：

```js
const deferredQuery = useDeferredValue(query);
const list = useMemo(() => filterList(all, deferredQuery), [deferredQuery]);
```

`query` 先变，`deferredQuery` 稍后才跟上。昂贵过滤基于延后值计算，输入过程保持顺畅。它和防抖类似，但延后时长由 React 按当前渲染压力决定，没有固定毫秒数。

两者怎么选：

- 你能决定哪一次 `setState` 不紧急，用 `useTransition`
- 值来自父组件或已经存在，你只想让下游慢半拍，用 `useDeferredValue`

它们改善的是交互是否跟手，不会让过滤算法本身变快。列表极大时，仍然要配合虚拟列表、分页或更便宜的计算。也不要把受控输入自己的 `value` 更新放进 transition，否则输入框会跟着变慢。

这两个 Hook 需要 React 18 的 `createRoot`。在旧的 `ReactDOM.render` 下，并发能力不完整。

**追问**

- `isPending` 和普通 `loading` 有什么不同：它表示低优先级渲染还没提交，数据可能已经在本地。接口请求中的 loading 仍要自己根据请求状态处理。
- `useDeferredValue` 能代替防抖发请求吗：它延后的是渲染用的值。请求仍要自己决定何时发，并处理竞态。需要减少请求次数时，继续用防抖或专门的数据请求库。

## 29. 什么是 hydration？SSR 和 CSR 怎么选？

**先答**

hydration 是服务端已经输出 HTML 之后，客户端 React 在这些现成节点上绑定事件、接上客户端渲染的过程。SSR 在服务器生成首屏 HTML，有利于尽快看到内容和搜索引擎抓取。CSR 在浏览器里下载 JS 后再渲染，实现更简单，适合登录后的后台和强交互工具。选择看首屏、SEO、交互复杂度和服务器成本。

**深入**

CSR 的路径是：浏览器拿到几乎空的 HTML 和 JS 包，执行后才创建 DOM。实现直接，部署也简单。缺点是 JS 下载和执行完成前，用户可能只看到空白，爬虫拿到的内容也少。

SSR 的路径是：服务器先跑一遍组件，把 HTML 发给浏览器，用户能较快看到内容。随后客户端加载 JS，调用 React 18 的 `hydrateRoot`，在已有 HTML 上接上事件。这一步就是 hydration。接好之前，页面看起来已经有内容，但按钮可能还不能点，这段时间有时叫可交互延迟。

hydration 要求客户端第一次渲染结果和服务器 HTML 对得上。对不上时，开发环境会警告，React 可能丢掉不匹配的部分改用客户端结果，造成闪烁或多余工作。常见原因包括：

- 渲染期间使用 `Date.now()`、`Math.random()`
- 直接读 `window`、`localStorage`，服务器上没有这些值
- 非法的 HTML 嵌套，浏览器解析时改了结构
- 服务器和客户端时区、语言环境不一致

处理办法是：首屏渲染只用两边都有的数据。浏览器专有逻辑放到 `useEffect`，或先按占位渲染，客户端挂载后再补上。

怎么选可以按页面性质判断：

- 内容站、活动页、需要 SEO 和快速首屏：优先 SSR，或构建时预渲染
- 管理后台、编辑器、登录后的工作台：CSR 往往够用
- 首屏要快、后续交互又重：可以 SSR 首屏，之后的路由切换走客户端渲染

SSR 会增加服务器计算和缓存策略的复杂度，也要求组件能在 Node 环境执行。并不是所有页面都要从纯 CSR 迁过去。能预渲染的静态页，也不必每次请求都做 SSR。

React 18 还支持流式 SSR 和选择性 hydration，服务器可以分块输出 HTML，客户端优先给已经就绪的部分加水合。面试先把“先有 HTML，再绑定事件，两边第一次渲染必须一致”讲清楚。

**追问**

- hydration 失败最常见的表现是什么：控制台报文本或结构不匹配，页面闪一下，或者局部被客户端重绘。
- 为什么不能在首屏渲染里读 `localStorage`：服务器没有这份数据，客户端第一次渲染却读到了，两边 HTML 就会不一致。

## 30. 为什么不建议用 index 当 key，尤其是可输入列表？

**先答**

`key` 表示兄弟节点里的身份。index 表示的是当前位置，列表一旦插入、删除或排序，身份就会错位。React 可能复用错节点，输入框内容、焦点、组件内部 `state` 跟着位置走，看起来就像数据串行。可输入列表尤其明显，应使用稳定的数据 id。

**深入**

React 比较列表时，用 `key` 判断“这一项还是不是原来那一项”。`key` 稳定时，删除第一项，后面各项带着自己的状态往前移。

用 index 时，身份等于下标：

- 原来的第 0 项被删掉后，原来的第 1 项变成新的第 0 项
- 新的第 0 项 `key` 仍是 `0`
- React 认为这个位置上还是原来那个组件实例，于是复用旧节点

如果这一项里有非受控输入，DOM 自己记着用户刚才打的字。复用之后，屏幕上还是旧文字，下面的数据却已经换成另一条。受控输入如果值完全由父级按数据驱动，显示内容可能看起来还能对上，但子组件内部的展开状态、校验状态、光标位置仍可能错位。

在列表头插入一行，问题同样出现：后面所有 index 都加一，React 会按新下标重新配对，输入状态整体错开。只在列表末尾追加、从不插入删除、也没有内部状态时，index 暂时看不出问题。可输入列表几乎总会改顺序或删行，所以不能把这种侥幸当成默认方案。

合格的 `key` 来自数据本身，例如后端 id，并且在当前兄弟列表里唯一。它要在多次渲染之间保持稳定，不能写成 `Math.random()`。`key` 不会作为 props 传进组件，组件内部需要这个 id 时要另外传。

没有现成 id 时，应向数据源要稳定标识。临时前端生成的 id 也可以，但要在创建该项时生成一次，并跟着数据保存，不能每次渲染重新生成。实在只能用 index，就要确认列表是静态展示、没有输入、不会重排。

**例子**

```jsx
{
  todos.map((todo) => (
    <li key={todo.id}>
      <input
        value={todo.text}
        onChange={(e) => updateTodo(todo.id, e.target.value)}
      />
    </li>
  ));
}
```

删除或排序后，输入框跟着 `todo.id` 走，不会留在旧下标上。

**追问**

- 受控输入用了 index 当 key，是不是一定立刻显示错字：父级如果按新数据回填 `value`，文字可能暂时正确。焦点、未提交的内部状态和子组件 `state` 仍可能复用错。
- `key` 相同、组件类型不同会怎样：React 仍会按类型变化处理，旧实例卸载，新实例挂载。

## 31. Portal 做什么？

**先答**

Portal 把子节点渲染到父组件 DOM 层级之外的某个节点上，常见目标是 `document.body`。它用来做弹窗、下拉层、提示气泡，避免被父级的 `overflow: hidden` 或层叠上下文裁切。节点虽然挂到了别处，事件仍按 React 组件树冒泡，原来的父组件还能收到。

**深入**

默认情况下，组件渲染出的 DOM 就在父组件对应的 DOM 里面。弹窗如果继续待在这个层级，常见问题是：

- 祖先设置了 `overflow: hidden` 或 `overflow: auto`，弹窗被裁掉
- 祖先有 `transform`、`filter`、`opacity`，形成新的层叠上下文，`z-index` 再高也盖不住外面
- 祖先宽度很窄，固定定位的参照或布局受到限制

`createPortal(children, domNode)` 让子节点的 DOM 出现在 `domNode` 里，组件关系仍留在原来的 React 树中：

```js
import { createPortal } from "react-dom";

function Modal({ children }) {
  return createPortal(
    <div className="modal">{children}</div>,
    document.body
  );
}
```

这样弹窗的 DOM 成为 `body` 的子节点，布局和裁切按新位置计算。Context、事件冒泡、错误边界仍按 React 树工作。在弹窗里点击，外面某个 React 父节点的 `onClick` 仍可能收到冒泡。这和“DOM 已经搬走了”并不矛盾：React 处理的是组件树，浏览器默认冒泡走的是 DOM 树。Portal 场景下，要以 React 的事件传播为准来理解。

Portal 不会自动处理无障碍和交互细节。弹窗仍要自己做这些事：打开后把焦点移进去，关闭后把焦点还回去，用 Escape 关闭，必要时锁住背景滚动，并给对话框合适的角色和标题。

服务端渲染时通常没有 `document.body`。Portal 应在客户端挂载后再创建，或确保目标节点在两边都存在。目标节点被外部脚本删掉时，Portal 也会失效，所以目标容器要稳定。

**追问**

- Portal 里的点击为什么还能被 React 父组件监听到：事件沿 React 树冒泡，不沿搬迁后的 DOM 树重新选择父组件。
- 有了 Portal，还要不要管 `z-index`：要。Portal 解决的是挂载位置和裁切，同一层里谁盖住谁，仍取决于层叠上下文和 `z-index`。

## 32. 自定义 Hook 怎么抽？

**先答**

自定义 Hook 是以 `use` 开头的函数，内部可以调用其他 Hooks，用来复用带状态的逻辑。它复用的是状态逻辑，每次调用都有自己独立的一份状态，界面结构仍留在组件里。抽取时机是：同一段请求、订阅、表单或事件逻辑，已经在多个组件里重复出现。

**深入**

组件里常见的重复不是某段 JSX，而是“一份状态 + 一段 effect + 几个操作函数”。例如窗口宽度、在线状态、分页请求、倒计时。把这些收进自定义 Hook，组件只负责读取结果并渲染。

```js
function useWindowWidth() {
  const [width, setWidth] = useState(0);

  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }
    handleResize();
    window.addEventListener("resize", handleResize);
    return () => window.removeEventListener("resize", handleResize);
  }, []);

  return width;
}
```

这里把读 `window` 放进 effect，避免服务端渲染时没有 `window`。首屏第一次渲染宽度可能是 `0`，挂载后再写成真实值。

抽取时遵守这些约定：

- 名字以 `use` 开头，让人和 lint 知道它遵守 Hooks 规则
- 只在函数组件或其它自定义 Hook 的顶层调用
- 返回组件真正需要的数据和操作，不要把内部实现细节全漏出去
- 副作用仍然要清理，依赖仍然要写全
- 参数里的对象、回调用法要稳定，避免让内部 effect 无意义重跑

自定义 Hook 不会在调用它的组件之间共享状态。`A` 和 `B` 都调用 `useWindowWidth()`，各自有一份 `width`，只是订阅逻辑相同。如果两个组件要看到同一份数据，那是状态提升、Context 或外部 store 的问题，不能靠把 Hook 抽出去自动共享。

也不要把无关逻辑硬塞进一个万能 Hook。`useUserPage` 如果同时管请求、权限、弹窗和表格排序，复用面反而变窄。按一件完整的事来抽：一个订阅、一类请求、一种交互。

和普通工具函数的差别在于：工具函数只做计算，自定义 Hook 可以持有 `state`、`ref`，并在渲染周期里同步外部系统。纯计算继续留在普通函数里，不必为了“看起来像 React”而改成 Hook。

**追问**

- 自定义 Hook 里能不能返回 JSX：技术上能，但通常不这么做。复用界面用组件，复用状态逻辑用 Hook。
- 两个组件调用同一个 Hook，为什么状态不会串：每次调用都会按各自组件的 Hooks 链表保存独立状态。共享的只是函数代码。

## 33. 请求竞态在 React 里怎么避免？

**先答**

竞态是指后发出的请求先返回，先发出的请求后返回，旧结果把新页面盖掉。用户快速切换 id、连续输入搜索词时最常见。做法是：依赖变化或卸载时取消上一次请求，或给每次请求编号，回来时只接受最新一次。请求库通常已经按 query 身份处理了这件事。

**深入**

一个典型错误是：

```js
useEffect(() => {
  fetch(`/api/users/${userId}`)
    .then((res) => res.json())
    .then((data) => setUser(data));
}, [userId]);
```

先看用户 1，再马上切到用户 2。如果请求 1 更慢，它后回来，`setUser` 会把用户 1 写进当前页面，标题却已经是用户 2。

常见的避免方式有三种。

第一种，清理时打标记，忽略过期结果：

```js
useEffect(() => {
  let ignore = false;

  fetch(`/api/users/${userId}`)
    .then((res) => res.json())
    .then((data) => {
      if (!ignore) setUser(data);
    });

  return () => {
    ignore = true;
  };
}, [userId]);
```

`userId` 变化时，上一次 effect 的清理先把 `ignore` 设为 `true`，旧请求即使回来也不能再 `setUser`。

第二种，用 `AbortController` 真正中断请求。清理时调用 `abort()`，`fetch` 会以 `AbortError` 结束。这能节省带宽，也避免无用 JSON 解析。忽略标记和中断可以一起用。

第三种，给请求递增序号。每次发出前 `seq += 1`，回来时只有 `seq` 仍等于最新值才写入状态。搜索框连续触发时，这个办法很直观。

还要注意这些细节：

- 只在 effect 里请求、却不写清理，严格模式开发环境的重跑会让竞态更容易出现
- 把结果写进状态前，确认当前依赖仍是这次请求对应的那一份
- 组件已卸载后不要再 `setState`
- 防抖只能减少请求次数，不能单独保证后发先至时的正确性

如果已经用 React Query、SWR、RTK Query，同一份数据的请求会按 key 管理，过期结果通常不会覆盖当前视图。自己手写 `useEffect` 请求时，清理和忽略过期结果就是必做项。

**例子**

```js
useEffect(() => {
  const controller = new AbortController();

  async function load() {
    try {
      const res = await fetch(
        `/api/search?q=${encodeURIComponent(keyword)}`,
        { signal: controller.signal }
      );
      const data = await res.json();
      if (!controller.signal.aborted) setResults(data);
    } catch (err) {
      if (err.name !== "AbortError") setError(err);
    }
  }

  load();
  return () => controller.abort();
}, [keyword]);
```

**追问**

- 忽略结果和 `abort` 有什么差别：忽略只是回来后不用。`abort` 会尽量让浏览器停止这次请求。两者都能避免旧数据覆盖新数据。
- 为什么请求回来后还要判断组件是否仍关心这次结果：异步结束时，依赖可能已经变了，当前页面要的已经是另一次请求。

## 34. React 18 的 `createRoot` 和自动批处理有什么变化？

**先答**

React 18 用 `createRoot` 创建根节点，替代旧的 `ReactDOM.render`。客户端并发特性，例如过渡更新，建立在新根 API 上；服务端渲染后的水合则改用 `hydrateRoot`。自动批处理的范围也扩大了：在 `createRoot` 下，定时器、Promise、原生事件里的多次状态更新，默认也会合并成一次渲染。继续用旧的 `render`，这些新行为不会完整生效。

**深入**

React 18 的客户端入口是：

```js
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));
root.render(<App />);
```

服务端渲染后的水合对应 `hydrateRoot`：

```js
import { hydrateRoot } from "react-dom/client";

hydrateRoot(document.getElementById("root"), <App />);
```

卸载用 `root.unmount()`。旧代码里的 `ReactDOM.render`、`hydrate`、`unmountComponentAtNode` 在 React 18 仍可能暂时可用，但会提示升级，并且应用会留在接近 React 17 的行为里。

`createRoot` 带来的核心变化是启用并发渲染。渲染工作可以按优先级安排，紧急的输入更新可以打断不紧急的渲染。`useTransition`、`useDeferredValue` 这些 API 要在新根上才能按预期工作。并发仍然跑在主线程上，它解决的是把长渲染拆开、给交互让路，并不是把 React 变成多线程。

自动批处理是另一处容易感知的变化。批处理指多次 `setState` 合成一次重新渲染。React 17 通常只在 React 事件处理函数里这样做。下面这种代码在 React 17 里往往会渲染两次：

```js
setTimeout(() => {
  setCount((c) => c + 1);
  setFlag(true);
}, 1000);
```

React 18 配合 `createRoot` 后，超时回调、Promise 的 `then`、`fetch` 回调、原生事件监听里的更新，默认也会批量处理。界面仍然得到最终状态，只是中间少渲染几次。

如果某次更新必须立刻同步反映到 DOM，例如先改状态再马上测量新布局，可以用 `flushSync` 退出批处理。它会强制同步提交，成本高，只留给少数测量场景。

升级时不要只改入口一行就结束。要确认：

- 根节点由 `createRoot` 或 `hydrateRoot` 创建
- 依赖“每次 setState 都立刻渲染”的旧代码已经改掉
- 严格模式在开发环境打开，用来检查 effect 是否可重跑
- 第三方库如果还在用旧的渲染 API，需要一起评估

自动批处理不会改变状态更新的结果顺序，也不会让你在同一函数里立刻读到新 `state`。它改变的是渲染次数和默认合并范围。

**例子**

```js
button.addEventListener("click", () => {
  setCount((c) => c + 1);
  setOpen(true);
});
```

在 React 18 的 `createRoot` 下，这个原生点击回调里的两次更新通常只会触发一次重新渲染。

**追问**

- 为什么升级到 React 18 后，有的 `setTimeout` 更新次数变少了：自动批处理生效后，同一次回调里的多次更新会合并渲染。功能结果应保持不变，变化的是渲染次数。
- 还在用 `ReactDOM.render` 会怎样：应用会走旧根行为，自动批处理和并发特性不完整，控制台通常也会给出升级提示。

## 35. 什么是单向数据流在 React 中的体现？

**先答**

单向数据流指数据沿着固定方向流动：状态由持有它的组件或仓库向下传递，界面变化后再通过事件或回调把“发生了什么”报回去，由数据的所有者决定怎么更新。React 里最直观的体现是 props 向下、事件向上。子组件读取 props 并渲染，用户操作时调用父组件传来的函数，父组件更新 state 后再把新 props 传下去。界面因此始终是当前状态的投影，数据从哪里来、谁改了它，都能顺着这条路径找到。

**深入**

React 把界面看成状态的函数。同一份 props 和 state，应当得到同一份界面描述。数据如果可以在任意方向被改写，排查时就要同时追“谁读了它”和“谁偷偷写了它”。单向数据流把这两件事拆开：读走 props 或订阅，写走明确的更新入口。

最常见的形态是父子协作：

1. 父组件用 `useState` 或仓库持有状态
2. 父组件把数据和回调一起传给子组件
3. 子组件展示数据，在点击、输入时调用回调
4. 父组件根据回调更新状态，再向下传递新值

子组件把 props 当成只读输入。直接改 `props.user.name`，父组件的状态不会按约定更新，界面和数据也会对不上。需要改数据时，子组件只负责通知，真正的写入留在状态所有者那里。

受控输入是单向数据流在表单上的具体写法。输入框显示什么，由 `value` 决定；用户打字时，`onChange` 把新字符串交回 state，React 再把新的 `value` 设回去。看起来像双向绑定，实际仍是“状态决定界面，事件请求更新”。

跨层传递也遵守同一方向。Context 把值从 Provider 向下传，消费组件通过 `useContext` 读取。需要修改时，Provider 同时把更新函数放进 Context，由下层调用。Redux、Zustand 这类仓库同样是单向的：界面派发动作或调用更新函数，仓库算出新状态，订阅组件再按新状态渲染。中间件可以处理异步，但状态变更仍然回到仓库这一处入口。

单向数据流带来几处直接收益：

- 状态来源清楚。一份数据只在一个地方被改，兄弟组件不会各存一份很快分叉
- 更新可追踪。每次界面变化都能对应到某次状态更新
- 组件更容易复用。展示组件只依赖传入的数据和回调，不必知道上层怎么存
- 调试更直接。React DevTools 里顺着 props、Context、store 就能看到当前值

它也有使用边界。跨很多层只为了传一个回调时，props 会显得繁琐，这时可以用 Context 或状态库，方向仍然是向下提供、向上请求更新。局部草稿、输入框焦点这类只服务当前组件的状态，留在组件内部即可，不必为了“全局单向”把所有数据都提到根上。

和“状态提升”放在一起看会更清楚。多个组件要共享同一份数据时，把状态提升到最近的共同父级，再分别向下传递。共享靠提升，更新靠回调，这就是单向数据流在组件树上的落地方式。

**例子**

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <Counter
      value={count}
      onIncrement={() => setCount((c) => c + 1)}
    />
  );
}

function Counter({ value, onIncrement }) {
  return (
    <button type="button" onClick={onIncrement}>
      {value}
    </button>
  );
}
```

`Counter` 只读取 `value`，点击时调用 `onIncrement`。数字真正加一发生在 `Parent`。

**追问**

- 子组件直接修改 props 里的对象字段会怎样：对象是引用传递，字段可能被改掉，父组件却不一定触发更新。数据所有权被打乱后，界面和状态会对不上。写入应回到持有这份状态的地方。
- 用了 Redux 或 Zustand，还算单向数据流吗：算。组件读取仓库、发起更新，仓库产出新状态后再通知订阅者。方向仍然是状态流向界面，事件回到更新入口。

## 36. React 事件和原生事件有何不同？

**先答**

React 事件写在 JSX 上，例如 `onClick`、`onChange`，处理函数收到的是 React 的合成事件对象。它包了一层跨浏览器的统一接口，内部仍能通过 `nativeEvent` 拿到原生事件。React 17 起，委托监听挂在应用根容器上，不再挂到 `document`。React 17 起合成事件也不再复用对象池，异步里可以直接读事件字段。要阻止默认行为，调用 `event.preventDefault()`；在处理函数里 `return false` 不会生效。

**深入**

原生写法是给 DOM 节点 `addEventListener("click", handler)`。React 写法是：

```jsx
<button type="button" onClick={handleClick}>保存</button>
```

事件名用驼峰。处理函数的第一个参数是合成事件。常用字段和方法与原生接近，例如 `target`、`currentTarget`、`stopPropagation`、`preventDefault`。需要浏览器原始对象时，读 `event.nativeEvent`。

委托方式是两边最大的实现差别。React 不会给每个按钮单独挂监听，而是在根容器上统一接收，再按组件树把事件派发给对应的 `onClick`。React 16 及更早版本把这层委托放在 `document` 上。React 17 起改挂到应用的根容器，例如 `createRoot` 传入的那个节点。页面上如果还有 jQuery、原生脚本也在 `document` 上听事件，React 17 之后两边的执行顺序会和旧项目不同：事件先经过 React 根容器上的处理，再继续冒泡到 `document`。排查“点了按钮，外面的监听没按预期拦住”时，要先确认 React 版本。

合成事件在早期版本里来自对象池。事件回调一结束，对象字段会被清空，所以异步里读 `event.target` 会得到 `null`，需要先调用 `event.persist()`。React 17 去掉了这套复用，现在可以在 `setTimeout`、请求回调里继续使用同一个事件对象。维护旧代码时如果还看到 `persist()`，那是兼容写法。

还有几处和原生容易混的细节：

- 原生 `onclick` 里 `return false` 可以阻止默认行为。React 里必须显式 `preventDefault()`
- 捕获阶段用 `onClickCapture`，对应原生的 capture 监听
- `onChange` 在文本输入上接近原生 `input`，每次输入都会触发。原生 `change` 往往要等失焦才触发
- 组件自己用 `addEventListener` 订阅时，要在 effect 清理函数里移除，避免重复绑定
- 需要精确控制滚动、触摸这类浏览器默认行为时，有时仍要直接挂原生监听，并按需要声明是否被动

事件处理函数本身可以有副作用，这和渲染函数不同。点击后发请求、改 state、读 DOM，都适合放在这里。处理函数拿到的 state 仍是本次渲染的快照。连续更新时，依赖旧值要用函数式更新。

和原生事件混用时，分清监听挂在哪一层。React 的 `stopPropagation()` 会阻止事件继续沿 React 树向上，也会调用原生的停止冒泡，因此事件通常不会再冒泡到 `document`。如果 React 处理函数没有停止冒泡，React 17 之后挂在 `document` 上的原生监听仍会收到这次事件，因为 React 的处理发生在根容器，事件随后还会继续向上。

**例子**

```jsx
function SearchForm() {
  function handleSubmit(event) {
    event.preventDefault();
    const form = event.currentTarget;
    const query = new FormData(form).get("q");
    console.log(query);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="q" />
      <button type="submit">搜索</button>
    </form>
  );
}
```

提交走 React 的 `onSubmit`。先 `preventDefault()`，页面不会按浏览器默认行为刷新。

**追问**

- 为什么现在异步里读事件不用先 `persist()`：React 17 起合成事件不再放回对象池清空。旧项目如果还在 React 16，异步读取前仍要 `persist()`，或先把需要的字段取出来。
- React 的 `onChange` 和原生 `change` 一样吗：文本输入上，React 的 `onChange` 会在每次输入时触发，更接近原生 `input`。按“失焦才触发”去理解，会误判校验和请求时机。

## 37. 为什么不要在渲染过程中发请求？

**先答**

渲染函数的职责是根据当前 props、state 和 Context 算出界面。请求是副作用，结果会写回状态，还可能失败、重复、被后一次请求覆盖。React 可能为了检查纯度、并发调度或严格模式，把同一次渲染执行多次；渲染结果也可能算完后被丢弃。请求如果写在渲染里，就可能发出多次，或者发出了却没有对应的界面提交。请求应放在事件处理函数里，或放在提交之后的 effect、路由 loader、数据请求库里。

**深入**

组件函数每次执行，都应当只做计算并返回 JSX。请求会访问网络、改外部缓存、随后调用 `setState`。这些动作一旦发生，就无法假装“这次渲染没做过”。

渲染期间发请求，常见后果是：

- 开发环境严格模式把组件渲染两次，同一份详情会打出两个请求
- 并发渲染中断后重来，旧请求和新请求叠在一起，后返回的旧数据可能盖住新页面
- 请求成功后 `setState`，又触发新一轮渲染；如果渲染里继续请求，就会循环更新
- 服务端渲染和客户端第一次渲染对不上，出现 hydration 警告
- 渲染被丢弃时，请求已经发出，用户看到的界面却还是上一份

所以“组件函数跑了”不等于“这次更新已经提交”。把网络请求绑在函数执行次数上，次数本身就不可靠。

正确入口取决于“谁触发了这次需要数据”：

- 用户点击、提交、切换筛选：放在对应事件处理函数里
- 进入页面、路由参数变化后需要同步外部数据：放在 `useEffect` 里，并按参数写好依赖
- 使用带 loader 的路由：让路由在渲染页面前取数，页面读取 loader 结果
- 列表、详情这类可缓存的服务端数据：交给 React Query、RTK Query 这类工具，由它们处理缓存、重试和竞态

effect 里请求时，还要处理过期响应。`id` 从 1 变成 2 之后，id 为 1 的响应如果晚到，不能再写进当前页面。常见做法是在清理函数里设忽略标记，或使用 `AbortController` 取消上一次请求。

有一种容易混淆的写法是：渲染时发现没有数据，就立刻请求并更新 state。这会把“计算界面”和“启动请求”绑在一起，请求次数跟着渲染次数走。需要在渲染期间根据 props 修正本组件 state 时，React 允许的是纯的、可重复的状态调整，例如切换用户后清空评论草稿。发请求不属于这类调整。

数据请求库和框架 loader 能工作，是因为它们把“何时取数、如何缓存、如何把结果交给渲染”收在渲染之外。组件渲染时只读取已经约定好的结果。自己手写时，也按这个分工：渲染负责显示，副作用负责取数。

**例子**

```jsx
function UserPage({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    let ignore = false;

    fetch(`/api/users/${userId}`)
      .then((res) => res.json())
      .then((data) => {
        if (!ignore) setUser(data);
      });

    return () => {
      ignore = true;
    };
  }, [userId]);

  if (!user) return <p>加载中…</p>;
  return <h1>{user.name}</h1>;
}
```

请求发生在提交之后。`userId` 变化时，上一次 effect 先清理，旧响应不会写进新页面。

**追问**

- 渲染里根据 props 调用 `setState` 可以，为什么请求不行：根据输入修正本组件 state 是纯计算，重复执行仍得到同一结果。请求会访问外部系统，重复执行就会重复发出。
- 请求放进 `useEffect` 就一定安全吗：还要写对依赖，并处理竞态和卸载后的回写。依赖漏了会用旧参数请求；旧响应不丢弃，会盖住新数据。

## 38. useContext 怎么用？

**先答**

`useContext` 用来读取并订阅上层提供的 Context。先用 `createContext` 创建上下文，再用 Provider 包住需要这份数据的子树，并传入 `value`。组件里调用 `useContext(SomeContext)`，拿到的是离它最近的那一层 Provider 的值。Provider 的 `value` 变化后，读取这份 Context 的组件会重新渲染。当前文档里，函数组件可以直接写 `<SomeContext value={...}>`；旧代码里常见的 `<SomeContext.Provider>` 仍然可用。没有匹配的 Provider 时，得到的是 `createContext` 时传入的默认值。

**深入**

完整用法分三步。

创建：

```js
const ThemeContext = createContext("light");
```

提供：

```jsx
function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext value={theme}>
      <Page />
    </ThemeContext>
  );
}
```

读取：

```jsx
function Button() {
  const theme = useContext(ThemeContext);
  return <button className={theme}>保存</button>;
}
```

`useContext` 必须在函数组件或自定义 Hook 的顶层调用。它会向上查找，只看当前组件上方的 Provider，看不到当前组件自己返回的 Provider。所以要把 Provider 放到读取组件的外面，通常再往上一层。

默认值只在整条祖先链上都没有这个 Context 的 Provider 时生效。Provider 如果写了 `value={undefined}`，消费组件拿到的就是 `undefined`，不会退回 `createContext` 的默认值。漏传 `value` 时，React 会按 `undefined` 处理，并给出警告。

Context 适合放变化不那么频繁、又确实要跨很多层读取的数据，例如主题、语言、当前登录用户、路由提供的位置信息。它解决的是传递，本身不负责复杂更新规则。需要修改时，把 state 放在 Provider 所在的父组件，再把更新函数一起传下去。更大的应用里，也常把 `useReducer` 和 Context 组合：一个 Context 传状态，另一个 Context 传 `dispatch`，避免只为了拿到派发函数的组件被状态变化带着刷新。

使用时有几处性能和正确性上的注意点：

- Provider 的 `value` 用 `Object.is` 比较。每次渲染都传入新对象 `{ user, login }`，下面所有消费者都会更新。用户数据没变时，用 `useMemo` 稳住这个对象，更新函数用 `useCallback` 稳住引用
- `memo` 挡不住 Context 更新。子组件即使 props 没变，只要它读取的 Context 变了，仍会重渲染
- 变化频率不同的数据拆成多个 Context。主题和鼠标位置放在同一个值里，位置一动，只关心主题的组件也会刷新
- 读取范围尽量收窄。把 `useContext` 放进真正用这份数据的小组件，避免一个大页面读完整份 Context
- 提供 Context 的模块如果被打包成两份，Provider 和消费者拿到的不是同一个对象，读取会落到默认值。遇到这种情况，先查构建是否重复打包了同一模块

React 19 还可以用 `use(ThemeContext)` 读取 Context。`use` 能写在条件和循环里，`useContext` 仍要遵守 Hook 的顶层调用规则。面试时把创建、提供、读取、更新和默认值讲清楚即可。自定义 Hook 例如 `useTheme()` 可以把 Context 对象藏起来，并在缺少 Provider 时给出更明确的错误。

**例子**

```jsx
const AuthContext = createContext(null);

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const value = useMemo(() => ({ user, setUser }), [user]);

  return <AuthContext value={value}>{children}</AuthContext>;
}

function UserName() {
  const auth = useContext(AuthContext);
  if (!auth) return <p>未登录</p>;
  return <span>{auth.user?.name ?? "访客"}</span>;
}
```

`UserName` 不必经过中间层 props，就能读到登录用户。`value` 在 `user` 不变时保持同一引用。

**追问**

- 组件自己返回了 Provider，为什么内部的 `useContext` 读不到：`useContext` 只向上查找。Provider 必须位于调用它的组件上方。
- 为什么 Context 一更新，没读这份数据的子组件也可能刷新：读取 Context 的那个组件会重渲染，它的子树默认跟着渲染。把读取下沉到小组件，或拆分 Context，能缩小这次更新的范围。

## 39. 什么是状态提升？

**先答**

状态提升是把状态从子组件移到它们最近的共同父组件，由父组件保存唯一一份数据，再通过 props 传给需要读取的子组件，通过回调接收修改。两个兄弟组件要显示同一份选中项、同一份筛选条件时，各自保存一份很快就会不同步。提升之后，数据只有一个来源，界面都从这份来源计算。提升的高度以刚好覆盖所有使用者为准，不必一路提到应用根组件。

**深入**

先看一个会分叉的写法：左侧列表自己记 `selectedId`，右侧详情也自己记一份。用户在左边点了另一项，右边如果没接到通知，两边就会显示不同对象。把 `selectedId` 提升到父组件后，列表负责通知“选了谁”，详情只根据传入的 id 渲染。

典型结构是：

```jsx
function Dashboard() {
  const [selectedId, setSelectedId] = useState(null);

  return (
    <>
      <UserList selectedId={selectedId} onSelect={setSelectedId} />
      <UserDetail userId={selectedId} />
    </>
  );
}
```

父组件成为这份状态的所有者。子组件继续保持展示职责：列表高亮当前项，详情按 id 取内容。任何一侧要改选中项，都调用父组件给的回调。

判断要不要提升，可以按这个顺序问：

1. 这份数据能不能由现有 props 或其他 state 直接算出来。能算出来就用派生值，不必再存
2. 是不是只有当前组件使用。是，就留在内部，这是状态下沉
3. 是不是少数兄弟组件要共享，或一方修改、另一方展示。是，就提升到最近共同父级
4. 是不是很多层、很多页面都要读。再考虑 Context 或外部状态库

提升解决的是共享，也会扩大渲染范围。父组件的状态一变，父组件及其子树默认都会重新执行。所以提升要刚好够用：两个面板共享筛选条件，提升到这两个面板的父级即可。输入框里尚未提交的草稿通常只服务当前表单，继续留在表单内部。

实践中还有几条容易踩的线：

- 提升之后，子组件里不要再留一份镜像 state。需要显示父组件的值时，直接用 props
- 子组件如果必须根据 props 重置内部草稿，优先在渲染期间比较新旧 props 并调整 state，或给组件换 `key` 让它重新挂载
- 回调要表达“发生了什么”，例如 `onSelect(id)`。父组件决定选中后列表怎么变、详情怎么切
- 多个字段总是一起变时，可以一起提升；彼此无关的开关不要为了省事塞进同一个父级大对象

状态提升和单向数据流是配套的。提升确定数据放在哪一层，单向流动确定怎么读、怎么改。共享需求消失后，还可以把状态再降回去，让更新重新收回到更小的树上。

**例子**

温度换算里，摄氏和华氏两个输入框要保持同步。各自保存温度时，改一边另一边不会动。把摄氏温度提升到父组件，两个输入都从这一份值算出显示内容，任意一边修改都回调给父组件。

**追问**

- 为什么不把所有状态都提升到根组件：根组件一更新，下面大片界面都会重渲染，状态来源也更难追。只提升到真正需要共享的那一层。
- 提升之后子组件还要不要本地 state：展示用的数据直接读 props。只有纯属该子组件的交互状态，例如某行是否展开编辑，才继续留在本地。

## 40. 什么是组合优于继承？

**先答**

组合优于继承，是指用组件嵌套、`children`、插槽式 props 和自定义 Hook 来复用界面与逻辑，让一个组件包含另一个组件，或把一部分渲染职责交给调用方。继承是让子类接过父类的字段和方法。React 官方建议用组合搭建组件树。界面复用、布局包裹、横切能力，都更适合组合。类组件时代也不把继承当成主要复用手段。错误边界目前仍常用类组件实现，这是利用类的错误捕获能力，和“靠继承扩展业务组件”是两件事。

**深入**

继承在 UI 里容易变硬。一个 `Dialog` 如果靠继承扩展出 `ConfirmDialog`、`FormDialog`，标题、底部按钮、关闭逻辑很快缠在父类里。新需求往往是“左边放筛选、右边放表格”，这种结构用嵌套更直接。

组合在 React 里有几层常见形态：

- 包含关系：`Page` 里面渲染 `Header`、`Sidebar`、`Content`，各自负责一块
- `children`：`Card` 不关心里面是文字、表单还是按钮组，只提供边框和间距
- 具名插槽：同时传入 `header`、`footer`、`actions`，布局组件把它们放到固定位置
- 特殊 props：`left`、`right` 接收元素，适合左右分栏
- 自定义 Hook：复用状态逻辑，界面仍由各个组件自己渲染

一个布局例子：

```jsx
function Dialog({ title, children, footer }) {
  return (
    <div className="dialog">
      <h2>{title}</h2>
      <div className="dialog-body">{children}</div>
      <div className="dialog-footer">{footer}</div>
    </div>
  );
}

function DeleteConfirm({ onCancel, onConfirm }) {
  return (
    <Dialog
      title="确认删除"
      footer={
        <>
          <button type="button" onClick={onCancel}>取消</button>
          <button type="button" onClick={onConfirm}>删除</button>
        </>
      }
    >
      删除后不能恢复。
    </Dialog>
  );
}
```

`Dialog` 不知道删除文案，`DeleteConfirm` 也不用继承对话框。两者通过组合接在一起。

逻辑复用同样优先组合。以前常用高阶组件或 render props 把“订阅窗口宽度”“读取当前用户”包到组件外面。现在更常见的是自定义 Hook：`useWindowWidth()`、`useAuth()`。组件调用 Hook 拿到数据，再决定怎么渲染。需要统一外观时，再外包一层展示组件。

组合也有边界。多个组件如果只是复制同一段 JSX，先抽成子组件。多个组件如果共享的是状态变化过程，抽成 Hook。不要为了复用去造很深的继承树，也不要把所有差异都做成几十个布尔 props。差异能用 `children` 或插槽表达时，调用方会更自由。

面试时可以把这句话落到选型上：新组件默认用函数组件和组合；看到类继承扩展 UI 时，通常可以改成包裹和 props。跨组件复用行为时，先看自定义 Hook 是否足够。

**例子**

后台页都需要顶栏和侧栏。与其让每个页面继承 `AdminPage`，不如写一个 `AdminLayout`，页面作为 `children` 放进内容区。权限不足时，布局里直接渲染无权限提示，页面组件本身不用改父类。

**追问**

- React 为什么不推荐用继承复用组件：界面结构变化多，继承层次一深，父子职责就缠在一起。组合让每个组件保持单一职责，再用嵌套拼出页面。
- 自定义 Hook 算组合吗：算逻辑层面的组合。组件把 Hook 返回的状态和操作组合进自己的渲染结果，不必通过父类继承这些行为。

## 41. children 和 render props 有什么用？

**先答**

`children` 是组件的默认插槽。调用方把一段 JSX 放进组件标签中间，组件通过 `props.children` 把它渲染到指定位置，适合布局、卡片、弹窗这类“外壳固定、内容由外面决定”的场景。render props 是把一个函数当作 prop 传进去，由子组件在合适的时机调用这个函数，并传入内部数据，让调用方决定怎么渲染。两者都是组合手段。`children` 更常见、更直观；render props 适合子组件掌握数据或状态、外观要留给调用方的情况。Hooks 出现后，很多原先靠 render props 共享的逻辑改成了自定义 Hook，但这两种写法在组件库里仍然常见。

**深入**

`children` 的基本用法：

```jsx
function Panel({ title, children }) {
  return (
    <section>
      <h2>{title}</h2>
      <div>{children}</div>
    </section>
  );
}

<Panel title="订单">
  <OrderTable />
</Panel>
```

`Panel` 负责标题和容器，表格由调用方传入。`children` 可以是单个元素、数组、字符串，也可以是 `null`。需要多个插槽时，除了 `children`，再增加 `footer`、`extra` 这类 props，分别接收元素。

render props 把“怎么渲染”也变成参数：

```jsx
function MouseTracker({ render }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });

  return (
    <div onMouseMove={(e) => setPos({ x: e.clientX, y: e.clientY })}>
      {render(pos)}
    </div>
  );
}

<MouseTracker render={({ x, y }) => <p>{x}, {y}</p>} />
```

`MouseTracker` 负责采集坐标，调用方负责把坐标画成什么样。函数也可以约定成 `children`：

```jsx
<MouseTracker>
  {({ x, y }) => <p>{x}, {y}</p>}
</MouseTracker>
```

这时 `children` 本身就是 render prop。组件内部要判断 `typeof children === "function"`，再把数据传进去。

两者怎么选，看控制权在谁手里：

- 调用方已经有现成界面，只是要放进外壳：用 `children`
- 外壳运行后才知道数据，调用方要按这份数据决定界面：用 render props
- 多个区域都要定制：用具名元素 props，或用具名 render props
- 只是复用状态和订阅，各处界面差很多：优先自定义 Hook，组件自己渲染

render props 有一个性能注意点。每次渲染都写新的箭头函数，子组件如果按 props 浅比较，会认为函数变了。多数展示型组件不必为此过度优化。确实昂贵时，再考虑把渲染函数提到外面，或改成普通 `children`。

现在很多列表、表格、选择器仍提供 render props，例如 `renderItem`、`rowRender`。这让组件库保持行为，把单元格长什么样交给业务。读这些 API 时，把它理解成“库把数据交给你，你返回要显示的元素”即可。

**例子**

```jsx
function Toggle({ children }) {
  const [on, setOn] = useState(false);
  return children({
    on,
    toggle: () => setOn((value) => !value),
  });
}

<Toggle>
  {({ on, toggle }) => (
    <button type="button" onClick={toggle}>
      {on ? "开" : "关"}
    </button>
  )}
</Toggle>
```

开关状态留在 `Toggle` 里，按钮文案和样式由调用方决定。同样的逻辑今天也可以写成 `useToggle()`。

**追问**

- `children` 为函数时，组件里直接 `{children}` 为什么不行：函数本身不能当 React 子节点渲染。要先调用它，把返回的元素放进界面。
- 有了 Hooks，render props 还有必要吗：共享订阅和状态时，Hook 通常更直接。组件库要把内部数据交给调用方决定外观时，render props 仍然合适。

## 42. 高阶组件 HOC 是什么？

**先答**

高阶组件是一个函数：接收一个组件，返回一个新组件。它用来复用横切逻辑，例如读取登录态、注入埋点、订阅窗口尺寸，再把结果通过 props 交给被包裹的组件。名字通常以 `with` 开头，例如 `withAuth`。HOC 不修改传入的原组件，而是组合出一个增强后的组件。类组件项目里它很常见。新的函数组件更常用自定义 Hook 做同样的逻辑复用；维护旧代码、对接仍以 HOC 暴露能力的库时，还需要读懂这套写法。

**深入**

一个最小的 HOC 长这样：

```jsx
function withWindowWidth(Wrapped) {
  function WithWindowWidth(props) {
    const [width, setWidth] = useState(window.innerWidth);

    useEffect(() => {
      function handleResize() {
        setWidth(window.innerWidth);
      }
      window.addEventListener("resize", handleResize);
      return () => window.removeEventListener("resize", handleResize);
    }, []);

    return <Wrapped {...props} width={width} />;
  }

  WithWindowWidth.displayName = `withWindowWidth(${Wrapped.displayName || Wrapped.name || "Component"})`;
  return WithWindowWidth;
}

const Page = withWindowWidth(function Page({ width }) {
  return <p>当前宽度 {width}</p>;
});
```

`withWindowWidth` 返回的新组件负责订阅尺寸，原 `Page` 只消费 `width`。原组件的其他 props 要原样传下去，避免把 `className`、事件回调吞掉。

使用 HOC 时有几条约定：

- 不要修改传入的组件，也不要改它的原型。增强通过包裹完成
- 透传无关 props，只增加或覆盖自己负责的那几个
- 设置 `displayName`，方便 DevTools 里看出包裹关系
- 静态方法如果外部还要用，需要额外拷贝到新组件上
- 不要在渲染函数里调用 HOC。每次渲染都会得到新的组件类型，内部 state 会丢
- 多个 HOC 叠加时，顺序会影响 props 来源，排查时要一层层看

HOC 的代价主要在结构上。包裹多层之后，组件树变深，props 来源变得隐蔽，还可能出现命名冲突：两个 HOC 都注入 `data`，后面的会盖住前面的。TypeScript 里，推断被层层包裹后的 props 也更绕。调试时看到的节点名字如果没设 `displayName`，会变成一串匿名组件。

和 render props、Hook 对比，可以这样理解分工：

- HOC 在组件定义处完成增强，适合“这个组件整体需要某项能力”
- render props 把渲染控制权留在调用处
- Hook 在函数组件内部复用逻辑，组件树不会因此多出一层

React Redux 早期的 `connect` 就是典型 HOC：订阅 store，把状态和 `dispatch` 映射成 props。现在函数组件里更常见 `useSelector` 和 `useDispatch`。旧项目继续用 `connect` 没有问题，新代码不必为了复用再包一层 HOC。

权限、日志、错误兜底这类需求，也可以用 HOC 实现。如果只是某个按钮要读权限，自定义 Hook 或小组件通常更轻。HOC 更适合整页、整块组件都要套上同一层能力的情况。

**例子**

```jsx
function withAuth(Wrapped) {
  function WithAuth(props) {
    const user = useAuthUser();
    if (!user) return <p>请先登录</p>;
    return <Wrapped {...props} user={user} />;
  }

  WithAuth.displayName = `withAuth(${Wrapped.displayName || Wrapped.name || "Component"})`;
  return WithAuth;
}
```

页面组件声明时包上 `withAuth`，内部就可以假定 `user` 已经存在。

**追问**

- 为什么不能在组件渲染里写 `withAuth(Page)`：每次渲染都会生成新的组件类型。React 会卸载旧树再挂载新树，输入框状态、请求结果都会丢。
- HOC 和自定义 Hook 都能复用逻辑，差别在哪：HOC 通过包裹组件注入 props，会增加树的层级。Hook 在组件内部调用，界面结构保持原样，props 来源也更好追踪。

## 43. Hooks 相比 HOC 有什么优势？

**先答**

Hooks 让函数组件在内部声明状态、订阅和副作用，复用逻辑时调用自定义 Hook 即可，组件树不必再套一层层包装。相比 HOC，它更少出现 props 来源不清、命名冲突和层层嵌套。同一块功能的请求、订阅和清理可以写在一起。类型推断也更直接。HOC 仍然能用，也适合继续维护旧代码；新的函数组件优先用 Hooks 组织复用。

**深入**

先看同一需求的两种写法。页面要显示当前用户，未登录时提示登录。

HOC：

```jsx
const Profile = withAuth(function Profile({ user }) {
  return <h1>{user.name}</h1>;
});
```

Hook：

```jsx
function Profile() {
  const user = useAuthUser();
  if (!user) return <p>请先登录</p>;
  return <h1>{user.name}</h1>;
}
```

Hook 写法里，`user` 从哪里来，打开函数就能看见。HOC 写法里，要先找到 `withAuth` 的实现，才知道 `user` 是注入进来的。

Hooks 相对 HOC 的具体优势有这些：

- 组件树更平。自定义 Hook 不增加 DOM 层级，也不增加无意义的包装组件
- 数据来源清楚。状态和订阅写在组件内部，减少“这个 prop 是谁传的”
- 避免命名冲突。两个 Hook 可以返回不同名字；两个 HOC 若都注入 `data`，后写入的会覆盖先写入的
- 逻辑按功能聚合。挂载时订阅、卸载时清理，可以放在同一个 Hook 里。类组件加 HOC 时，相关代码更容易拆到生命周期各处
- 组合更自然。一个组件可以同时调用 `useAuthUser`、`useQuery`、`useToggle`，顺序由调用处决定
- TypeScript 更顺。Hook 的参数和返回值可以直接标注；多层 HOC 的 props 合并更容易丢失信息

Hooks 也有自己的规则。只能在函数组件或自定义 Hook 顶层调用，不能放进条件、循环或普通函数。自定义 Hook 必须以 `use` 开头，方便检查规则。这些约束换来的是：React 能按调用顺序把状态对上。

这并不表示 HOC 失去全部用途。下面这些情况仍可能看到它：

- 老项目的 `connect`、权限包裹、埋点包裹还在稳定运行
- 某些库继续以 HOC 作为接入方式
- 需要在组件定义阶段统一替换展示，并且调用方就是按“增强后的组件”来使用

即便如此，新写的复用逻辑仍优先抽成 Hook。如果还需要统一的未登录占位 UI，可以再做一个小组件 `<RequireAuth>`，内部调用 `useAuthUser`，用组合包住页面。这样既复用了判断，又不必引入 HOC 的 props 注入。

还有一个对比点是性能和渲染范围。HOC 和 Hook 本身都不自动减少重渲染。真正影响渲染的是状态放在哪、订阅了哪一段数据。Hooks 的好处是让你更容易把订阅写在真正需要数据的组件里，而不是让外层包装组件因为注入了整份数据而扩大更新范围。

**例子**

窗口宽度如果用 HOC，每个需要宽度的组件都要被包一层，DevTools 里多出 `withWindowWidth`。改成 `useWindowWidth()` 后，只有真正读取宽度的组件订阅 resize，页面结构保持原样。

**追问**

- 自定义 Hook 会让使用它的组件共享同一份 state 吗：每次调用 Hook，都会得到一份独立的 state。要共享，仍需把状态提升，或放进 Context、外部仓库。
- 旧的 `connect` 要不要立刻全部改成 Hooks：能稳定运行可以先留着。新组件用 `useSelector` 和 `useDispatch`。改动频繁、类型难维护的包裹层，再逐步替换。

## 44. Fragment 有什么用？

**先答**

Fragment 让组件返回多个并列节点，同时不额外插入一层真实 DOM。常见写法是 `<>...</>`，需要 `key` 或显式属性时写成 `<Fragment>...</Fragment>`。列表、表格、定义列表里，多出来的包裹节点会破坏原有结构；Fragment 能保住合法的 HTML 层级。它不渲染成真实元素，所以不能靠它挂 class、样式或事件。需要节点承接样式或测量时，再使用真实的 DOM 元素。

**深入**

React 组件必须返回一个根。过去常写成：

```jsx
return (
  <div>
    <Header />
    <Main />
  </div>
);
```

这个 `div` 会进入真实 DOM。放在 `table`、`tr`、`ul`、`dl` 里时，多余节点会让结构失效，CSS 选择器和无障碍树也会受影响。Fragment 解决的就是“逻辑上要返回一组节点，结构上又不能多包一层”：

```jsx
return (
  <>
    <Header />
    <Main />
  </>
);
```

短语法 `<>...</>` 不能写 `key`。在列表里为每一项返回多个节点时，要用完整写法：

```jsx
{items.map((item) => (
  <Fragment key={item.id}>
    <dt>{item.term}</dt>
    <dd>{item.detail}</dd>
  </Fragment>
))}
```

`key` 仍然表示这一组兄弟节点的身份。Fragment 自己不会出现在 DOM 里，`key` 是给 React 协调用的。

适合用 Fragment 的场景包括：

- 表格的一行需要由组件返回多个 `td`
- 定义列表里成对返回 `dt` 和 `dd`
- 组件只是逻辑分组，外层已经有布局容器
- 条件渲染一组相邻节点，又不想多包一层

不适合的情况也要清楚。Fragment 上写 `className`、`style`、`onClick` 不会生效，因为它没有对应的真实节点。需要点击区域、背景色、ref 测量时，改用 `div`、`span` 或其他语义标签。CSS Grid、Flex 的直接子元素如果依赖那一层容器，也不能随便换成 Fragment，否则子项会提升到更外层，布局会变。

Fragment 还可以减少无意义嵌套，页面结构更接近语义 HTML。排查样式时，DevTools 里不会看到多余包裹。它也不提供状态，不能替代组件。一组节点如果有自己的状态和生命周期，仍然抽成组件；组件内部再用 Fragment 返回多个节点。

和数组返回多个元素相比，Fragment 更明确。组件可以直接 `return [<A key="a" />, <B key="b" />]`，但可读性较差，也更容易漏 `key`。日常代码优先用 Fragment。

**例子**

```jsx
function UserRow({ user }) {
  return (
    <>
      <td>{user.name}</td>
      <td>{user.email}</td>
    </>
  );
}

function Table({ users }) {
  return (
    <table>
      <tbody>
        {users.map((user) => (
          <tr key={user.id}>
            <UserRow user={user} />
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

`UserRow` 返回两个单元格，`tr` 的结构保持合法。

**追问**

- 短语法为什么不能加 `key`：`<>...</>` 没有位置写属性。列表里需要标识身份时，改用 `<Fragment key={...}>`。
- Fragment 能当布局容器吗：不能。它不会生成真实节点，样式和测量都落不到它上面。需要容器时使用真实元素。

## 45. React Router 的基本用法？

**先答**

React Router 根据 URL 决定渲染哪一段界面。单页应用里，它拦住内部跳转，更新地址栏，再切换对应路由组件，页面通常不必整页刷新。声明式用法是：用 `BrowserRouter` 或 `HashRouter` 包住应用，用 `Routes` 和 `Route` 把路径映射到组件，用 `Link` 或 `NavLink` 做导航，用 `useParams`、`useSearchParams`、`useNavigate` 读取参数或在代码里跳转。当前文档从 `react-router` 引入这些 API。不少现有项目仍从 `react-router-dom` 引入，名字基本一致，以项目实际依赖为准。需要在进入页面前取数、提交表单时，再用 `createBrowserRouter` 配合 `RouterProvider` 的数据路由写法。

**深入**

最小可运行结构如下：

```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router";

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">首页</Link>
        <Link to="/orders">订单</Link>
      </nav>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/orders" element={<OrderPage />} />
        <Route path="/orders/:orderId" element={<OrderDetail />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

`BrowserRouter` 使用 History API，地址栏是 `/orders` 这种路径。`Routes` 负责从子路由里选出当前匹配的那一条。`Route` 的 `path` 描述路径，`element` 是匹配成功后要渲染的组件。动态段写成 `:orderId`，详情页里用 `useParams()` 读取。没有任何路由匹配时，用 `path="*"` 做兜底。

导航优先用 `Link`。它渲染成可访问的锚点，支持新标签打开、复制链接，点击后由路由接管，避免整页刷新。需要高亮当前菜单时用 `NavLink`，它可以根据是否激活切换样式。代码里跳转，例如登录成功后进入后台，再用 `useNavigate()`。

读取 URL 上的信息时，按数据所在位置选 API：

- 路径参数：`useParams`，例如 `/orders/18` 里的 `18`
- 查询串：`useSearchParams`，例如 `?status=paid&page=2`
- 完整位置对象：`useLocation`，包含 `pathname`、`search`、`hash`、`state`

嵌套路由用父子 `Route` 表达布局。父路由渲染公共外壳，并在内容区放 `<Outlet />`，子路由渲染进这个出口。后台的侧栏加内容区、设置页的二级菜单，都适合这种结构。`index` 路由用来表示父路径自己的默认子页面。

当前 React Router 把用法分成几种模式，面试时知道边界即可：

- 声明式：`BrowserRouter` + `Routes`，适合以页面切换为主的单页应用
- 数据路由：`createBrowserRouter` + `RouterProvider`，路由上可以挂 `loader`、`action`，进入页面前取数，提交后更新
- 框架模式：在数据路由之上增加文件路由、服务端渲染等约定，接近全栈框架的用法

基本用法题先把声明式讲清楚：配路由、做链接、读参数、处理 404。项目如果已经上了数据路由，再补充 loader 如何在渲染前准备数据。History 模式下，服务端要把前端路由回退到 `index.html`，否则用户刷新 `/orders/18` 时，服务器可能按真实路径查找文件并返回 404。Hash 模式把路径放在 `#` 后面，对静态托管更宽容，选择方式见下一题。

还有几处实践细节。路由组件保持轻量，重页面配合懒加载。受保护页面在布局路由或 loader 里检查登录态。链接地址尽量用应用内路径，外链继续用普通 `<a>`。`basename` 用于应用部署在子路径时，例如 `/admin`。

**例子**

```jsx
function OrderDetail() {
  const { orderId } = useParams();
  const [searchParams] = useSearchParams();
  const tab = searchParams.get("tab") ?? "info";

  return (
    <section>
      <h1>订单 {orderId}</h1>
      <p>当前页签：{tab}</p>
    </section>
  );
}
```

访问 `/orders/18?tab=logistics` 时，页面读到订单号和页签。

**追问**

- `Link` 和普通 `<a href>` 有什么差别：普通锚点会让浏览器按新地址重新加载页面。`Link` 在应用内切换路由，保留单页应用的状态和已加载资源。指向外部站点时仍用 `<a>`。
- 刷新深层路由出现 404，通常是什么原因：History 模式下，浏览器会向服务器请求 `/orders/18` 这个路径。服务器如果没有回退到前端入口页，就会按静态文件查找并失败。

## 46. 前端路由的 history 和 hash 怎么选？

**先答**

History 模式用 `BrowserRouter` 或 `createBrowserRouter`，地址是 `/orders/18`，依赖 HTML5 History API。Hash 模式用 `HashRouter` 或 `createHashRouter`，地址是 `/#/orders/18`，`#` 后面的变化不会作为新路径发给服务器。能控制服务器或网关、希望地址干净、并可能做服务端渲染时，选 History。只能把文件丢到静态空间、无法配置回退时，Hash 更省事。两种模式都要先定好 `basename` 和静态资源路径，避免部署到子目录后刷新失败。

**深入**

两种模式解决的是同一件事：让前端根据 URL 切换页面。差别在 URL 怎么写、刷新时服务器看不看得见这段路径。

History 模式的特点：

- 地址和普通网站路径一样，便于分享、统计和 SEO
- `pushState`、`replaceState` 只改地址栏，不重新请求页面
- 用户刷新或直接打开 `/orders/18` 时，浏览器会向服务器请求这个路径
- 服务器必须把未知前端路径回退到 `index.html`，再由客户端路由接管
- 可以配合服务端渲染、预渲染，让首屏 HTML 和路径一致

Hash 模式的特点：

- `#` 及其后面的内容属于片段，默认不会发给服务器
- 刷新 `/#/orders/18` 时，服务器收到的仍是 `/` 或当前真实文件路径，静态托管更容易直接工作
- 地址里始终带着 `#`，观感和部分统计工具不如 History 干净
- 片段本身不参与 HTTP 请求，搜索引擎对 Hash 路由的收录通常更弱
- 页面里如果还要用 `#section` 做锚点跳转，会和 Hash 路由抢同一种写法，需要额外约定

选择时可以按部署条件判断：

1. 自己能配 Nginx、网关或平台的 SPA 回退：优先 History
2. 应用要做 SSR、需要路径和首屏对应：用 History
3. 只能上传静态文件，不能改服务器：用 Hash，或确认托管平台是否已支持 History 回退
4. 内部后台、不关心地址美观和收录：两种都能用，仍优先选团队部署方式支持的那一种
5. 应用挂在 `/admin` 这类子路径：两种模式都要设置 `basename`，History 还要让服务器回退规则覆盖这个前缀

History 模式上线前，至少核对这几处：

- 直接访问深层链接能打开应用
- 刷新当前页不会变成服务器 404
- 静态资源用绝对路径或正确的 `base`，避免在 `/orders/18` 下把 `./assets/app.js` 解析错
- 登录回调、第三方跳转写回的是 History 路径
- CDN 对 `index.html` 和带哈希的静态资源采用不同缓存策略

Hash 模式也不是“完全不用管服务器”。真实入口文件、静态资源和缓存头仍然要配对。只是前端路由那一段路径不会变成服务器上的查找路径。

从产品体验看，History 更接近用户对网址的预期。从接入成本看，Hash 对受限托管更宽容。面试时把“刷新时服务器能不能看到路径”讲清楚，选择理由就站得住。

**例子**

官网商品详情希望地址是 `https://example.com/products/42`，并且服务端能按这个路径输出首屏，选 History，并配置回退。一个只能放到对象存储静态网站、又改不了错误页规则的内部工具，可以选 Hash，地址写成 `https://tools.example.com/#/reports/42`。

**追问**

- 为什么 History 模式刷新会 404，本地开发却正常：开发服务器通常已经把未知路径回退到入口页。生产静态服务器如果按文件查找，找不到 `/products/42` 就会返回 404。
- Hash 模式还要不要配 `basename`：应用部署在子路径时仍然要配。Hash 只解决 `#` 后面的前端路径，入口 HTML 自己所在的目录还要和资源路径对齐。

## 47. 路由懒加载怎么做？

**先答**

路由懒加载是按页面拆包：用户进入某个路由时，再下载并执行这个页面的代码。React 里常用 `React.lazy` 配合动态 `import()`，外层用 `Suspense` 显示加载中。React Router 也可以在路由配置里写 `lazy`，让匹配和加载连在一起。懒组件要声明在组件外部，并保证模块有默认导出。加载失败时，`Suspense` 接不住错误，还要配错误边界，给出重试或刷新。首屏路由和登录页通常保持即时加载，其余业务页再按需拆。

**深入**

单页应用如果把所有页面打进一个包，打开首页也要下载后台、报表和编辑器。路由懒加载把“这次导航用不到的页面”留到真正进入时再取。

声明式路由里的常见写法：

```jsx
import { lazy, Suspense } from "react";
import { BrowserRouter, Routes, Route } from "react-router";

const HomePage = lazy(() => import("./pages/HomePage"));
const OrderPage = lazy(() => import("./pages/OrderPage"));

function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<p>页面加载中…</p>}>
        <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/orders" element={<OrderPage />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

`lazy` 的加载函数必须返回 Promise，解析结果里要有 `default` 导出。页面如果是具名导出，改成：

```js
const ChartPage = lazy(() =>
  import("./pages/ChartPage").then((mod) => ({ default: mod.ChartPage }))
);
```

有几条实现上的约束：

- `lazy()` 写在组件外面。写进渲染函数时，每次渲染都是新的组件类型，状态会丢，加载也会反复开始
- 懒组件外层要有 `Suspense`。没有兜底时，加载过程没有可显示的界面
- 同一层 `Suspense` 可以包住多条路由。想让侧栏保持稳定、只让内容区显示加载中时，把 `Suspense` 包在布局的 `<Outlet />` 外层
- 失败要交给错误边界。分包 404、弱网超时、发版后旧哈希失效，都会让 `import()` 拒绝。只写 `fallback` 时，失败后可能一直空白或把错误继续向上抛

React Router 的数据路由可以在路由对象上写 `lazy`：

```js
const router = createBrowserRouter([
  {
    path: "/orders",
    lazy: () => import("./pages/OrderPage"),
  },
]);
```

路由的 `lazy` 读取的是模块导出，页面组件通常写成具名导出 `Component`，同一文件里还可以导出 `loader`、`action`：

```jsx
export function Component() {
  return <h1>订单列表</h1>;
}

export async function loader() {
  return fetch("/api/orders").then((res) => res.json());
}
```

这种写法由路由在匹配后加载模块。进入路由前就能开始取数，减少“先下载页面，再发请求”的串行等待。声明式 `Routes` 项目继续用 `React.lazy` 即可，页面保持默认导出。框架模式的路由文件通常也是默认导出页面组件。数据路由的 `lazy`、`React.lazy`、框架模式路由文件，导出约定并不相同，按当前项目模式来写。

拆分粒度按收益来定：

- 优先按路由拆，每个业务页一个异步包
- 图表、地图、富文本这类重模块，等页面真正用到时再拆一层
- 很小的展示组件不必单独懒加载，请求和解析的固定成本可能超过收益
- 首页、登录页、布局壳通常留在首屏包，避免一进来就先看到加载中

还可以做克制的预加载。用户悬停菜单、或焦点落到某个入口时，提前 `import()` 对应页面。真正点击时，代码可能已经在缓存里。预加载不要在首屏把所有路由都提前拉完，否则懒加载省下的流量会再被用掉。

发布后如果用户还开着旧页面，旧分包地址可能已经不存在。这时按加载失败处理，提示刷新。错误边界重置时，同一个 `lazy` 不会自动再次调用加载函数，重试往往需要重建懒组件，或直接刷新页面。

**例子**

后台布局立即加载，内容区按路由懒加载：

```jsx
function AdminLayout() {
  return (
    <div className="admin">
      <Sidebar />
      <Suspense fallback={<PageSkeleton />}>
        <Outlet />
      </Suspense>
    </div>
  );
}
```

切换订单页、客户页时，侧栏保持不动，只有内容区显示骨架屏。

**追问**

- 懒加载页面为什么还要错误边界：`Suspense` 只处理等待。`import()` 失败会抛错，没有错误边界时，用户可能看到空白页。
- 为什么不把所有组件都改成 `lazy`：每个异步包都有请求和执行成本。先拆路由和重模块，再用包分析看首屏体积是否真的下降。

## 48. 嵌套路由适合什么？

**先答**

嵌套路由适合“外层布局保持不变，内层区域随子路径切换”的界面。父路由渲染公共外壳，例如顶栏、侧栏、页签，并在内容位置放 `Outlet`；子路由渲染进这个出口。后台管理系统、设置中心、带二级导航的详情页，都是典型场景。父路径会自动拼到子路径前面，`/settings` 和 `/settings/profile` 可以共用同一套布局。只有单页切换、彼此没有共享外壳时，平铺路由就够用。

**深入**

嵌套路由把 URL 层级和界面层级对齐。地址从 `/dashboard` 走到 `/dashboard/settings` 时，仪表盘外壳可以继续留在屏幕上，只替换中间的内容区。如果每个页面都各自复制一遍侧栏，菜单状态、滚动位置和权限入口会很快分叉。

声明式写法如下：

```jsx
<Routes>
  <Route path="/dashboard" element={<DashboardLayout />}>
    <Route index element={<DashboardHome />} />
    <Route path="settings" element={<Settings />} />
    <Route path="users/:userId" element={<UserDetail />} />
  </Route>
</Routes>
```

`DashboardLayout` 里要渲染 `<Outlet />`，子路由才会出现：

```jsx
function DashboardLayout() {
  return (
    <div>
      <DashboardNav />
      <Outlet />
    </div>
  );
}
```

几个配套概念要一起讲清：

- 子路径相对父路径。上面的 `settings` 实际匹配 `/dashboard/settings`
- `index` 路由表示父路径自己的默认内容，访问 `/dashboard` 时渲染 `DashboardHome`
- 没有 `path`、只有 `element` 的路由是布局路由，只增加一层外壳，不往 URL 里加片段
- 只有 `path`、没有 `element` 的路由可以给子路由加前缀，自己不渲染布局
- 多层嵌套时，每一层布局都渲染自己的 `Outlet`，子页面逐层填进去

适合嵌套的信号包括：

- 多个页面共享导航、面包屑、权限壳或页头操作
- URL 本身就有层级，例如 `/projects/:pid/edit`
- 切换子页时，希望外层状态保留，例如侧栏展开项、筛选条件
- 需要在父级统一处理登录、加载中和错误展示

不太适合硬套嵌套的情况是：两个页面只是碰巧都能从首页进入，布局完全不同。这时平铺成两条顶级路由更清楚。嵌套层数也不宜过深，三四层以上时，先检查是不是把本可平铺的页面硬折进了布局。

嵌套路由还常和这些能力配合：

- 布局路由上做登录校验，未登录时整组子页都进不去
- 父级 loader 准备公共数据，子页通过出口上下文或自己的 loader 读取
- 子页懒加载，外层布局保持已渲染
- `NavLink` 做二级菜单高亮，注意 `end` 属性，避免父路径一直处于激活态

状态放置也要跟着层级走。只影响当前子页的草稿，留在子页。多个子页共享的筛选条件，可以提升到布局，或放进 URL 查询串。布局组件卸载的时机取决于父路由是否还匹配，子路径之间切换时，布局通常会保留。

**例子**

设置中心左侧是“资料 / 安全 / 通知”，右侧是对应表单。父路由 `/settings` 渲染左侧菜单和 `<Outlet />`，三个子路由分别渲染表单。用户在资料页改到一半再切走，如果草稿只存在子页 state 里，就会丢失；需要保留时，把草稿提升到布局，或离开前做未保存提示。

**追问**

- 配了子路由，页面却是空白，先查什么：父布局有没有渲染 `<Outlet />`。没有出口时，子路由匹配成功也不会显示。
- `index` 路由和 `path=""` 是一回事吗：`index` 明确表示父路径的默认子页面。空路径在不同版本和写法里容易和布局路由混淆，当前文档用 `index` 表达默认子页。

## 49. 路由守卫在 React 里怎么做？

**先答**

React Router 没有 Vue Router 那种单独的全局守卫 API。React 里通常用布局路由、包装组件、`Navigate`、loader 或 middleware，在进入页面前检查登录态和权限。未登录跳到登录页，并带上原来的地址；已登录但权限不够，进入无权限页。前端守卫只改善访问体验，接口仍要由后端鉴权。登录态还在加载时，先显示等待，避免先闪出受保护页面再被踢走。

**深入**

守卫要回答两件事：你是谁，以及你能不能进这个页面。实现上按项目使用的路由模式来写。

声明式路由里，最常见的是做一个受保护布局：

```jsx
function RequireAuth() {
  const user = useAuthUser();
  const location = useLocation();

  if (user === undefined) return <p>正在确认登录状态…</p>;
  if (!user) {
    return <Navigate to="/login" replace state={{ from: location }} />;
  }

  return <Outlet />;
}

<Route element={<RequireAuth />}>
  <Route path="/orders" element={<OrderPage />} />
  <Route path="/settings" element={<Settings />} />
</Route>
```

所有需要登录的页面都挂在这层下面。`replace` 用来避免用户按返回键又回到被拦截的地址。登录成功后，从 `location.state.from` 取回原路径。

权限不够时，不要和未登录走同一条跳转。未登录去登录页；已登录但没有角色，去 403 页或留在当前页提示。角色信息应来自登录后的用户数据，本地存储里的标记可以被改，不能当成最终依据。

数据路由可以把检查放进 `loader`：

```js
async function requireAuthLoader({ request }) {
  const user = await getCurrentUser();
  if (!user) {
    const url = new URL(request.url);
    throw redirect(`/login?from=${encodeURIComponent(url.pathname)}`);
  }
  return user;
}
```

loader 在页面渲染前执行，未登录时可以直接重定向，受保护页面不会先画出来。框架模式还可以在中间件里做同类检查。无论哪种写法，loader 和中间件都运行在路由层，页面组件里仍要按返回的用户数据决定按钮是否出现。

实践中还要处理这些细节：

- 登录态请求未完成时，守卫返回加载中，不要先当成未登录跳走
- token 过期后，接口返回 401，由请求层统一清会话并跳转登录，避免每个页面各写一套
- 登录页本身要排除在守卫外，否则会循环跳转
- 菜单隐藏和路由守卫一起做。只藏菜单时，用户仍可手动输入地址进入
- 前端放行后，详情、提交接口继续鉴权。守卫挡的是页面入口

离开页面前的未保存提示，是另一类守卫。数据路由可用 `useBlocker` 拦住站内跳转；关闭或刷新标签页时，再配合 `beforeunload`。声明式项目如果没有 blocker，至少在关键表单的返回按钮上做确认。

守卫逻辑集中放，不要在每个页面开头复制一段 `if (!user) navigate("/login")`。集中之后，登录回跳、加载态和 403 才能保持一致。

**例子**

用户未登录访问 `/orders/18`，`RequireAuth` 渲染 `<Navigate to="/login" state={{ from: currentLocation }} />`。登录成功后读取 `from`，回到 `/orders/18`。如果该用户没有订单权限，守卫改为进入无权限页，订单详情不会渲染。

**追问**

- 只在页面 `useEffect` 里判断登录并跳转，有什么问题：页面会先渲染一帧受保护内容，再跳走。把检查放到布局路由或 loader，能在进入前拦住。
- 前端已经做了路由守卫，接口为什么还要鉴权：地址和前端代码都可以被绕过。授权必须以服务端校验为准。

## 50. useNavigate 和 Link 怎么选？

**先答**

能做成链接的跳转，优先用 `Link` 或 `NavLink`。它们渲染成真正的锚点，支持新标签打开、复制地址、键盘访问，也能被路由接管，避免整页刷新。`useNavigate` 用在代码里必须主动跳转的时候，例如表单提交成功、登录完成、请求失败后离开当前页。菜单、列表项、文字入口用链接；事件处理结束后的流程跳转用 `navigate`。不要用按钮加 `navigate` 去模拟本可以分享的页面入口。

**深入**

`Link` 的职责是“这里有一个可去的地址”：

```jsx
<Link to="/orders/18">查看订单</Link>
<NavLink to="/orders" end>订单</NavLink>
```

用户看到的是链接。右键可以在新标签打开，搜索引擎和辅助技术也能识别。`NavLink` 额外提供当前是否匹配的状态，适合导航高亮。`to` 可以是字符串，也可以带 `search`、`hash`、`state`。

`useNavigate` 返回一个函数，适合“某件事做完之后去哪里”：

```jsx
const navigate = useNavigate();

async function handleSubmit(event) {
  event.preventDefault();
  const order = await createOrder(form);
  navigate(`/orders/${order.id}`);
}
```

提交成功前，页面上并没有一个稳定的详情地址，这时由代码决定下一步。登录成功后回到原页面、向导走完后进入结果页，也属于这类。

选择时可以按交互形态判断：

- 用户要点一个入口去某个已知页面：`Link`
- 当前导航项需要高亮：`NavLink`
- 提交、删除、登录等流程结束后跳转：`useNavigate`
- 未登录时在渲染阶段重定向：`<Navigate to="/login" replace />`
- 外部网站、下载地址、邮箱链接：普通 `<a>`

渲染阶段发现必须离开当前页时，用 `Navigate` 组件，不要在渲染函数里直接调用 `navigate()`。渲染必须保持可重复，导航属于副作用。事件处理函数里调用 `navigate` 没有这个问题。

还有几处细节：

- `navigate(-1)` 表示回退历史，适合“返回上一页”；如果进入路径不稳定，返回目标也不可靠，这时写成明确地址更稳
- `navigate(path, { replace: true })` 替换当前历史记录，登录跳转、无权限跳转常用它，避免返回键回到拦截前的页面
- `Link` 默认会保留可分享性。用 `div` 加点击再 `navigate`，会丢掉新标签打开和复制链接
- 需要在跳转时带一次性状态，可用 `state`。刷新后这份 state 通常还在当前历史记录里，但它不适合当持久数据源
- 查询条件、页码这类应可分享的状态，放进 URL，不要只放在 `navigate` 的 `state` 里

如果项目用了数据路由的表单 `action`，提交后的跳转也可以由路由在 action 返回 `redirect` 完成。组件里的 `Link` 和 `useNavigate` 仍然按上面的分工使用。

**例子**

订单列表每一行是 `<Link to={`/orders/${order.id}`}>`。用户可以复制详情地址。新建订单提交成功后，页面还不知道最终入口该怎么被分享，这时 `navigate(`/orders/${id}`)` 进入刚创建的详情。

**追问**

- 为什么导航菜单不要写成按钮再 `navigate`：按钮没有地址，无法新标签打开，也无法直接复制链接。菜单入口用 `NavLink` 更合适。
- 什么时候用 `<Navigate>`，什么时候用 `navigate()`：渲染过程中根据条件决定“这个页面不该停留”时，返回 `<Navigate>`。点击、提交这类事件之后的跳转，调用 `navigate()`。

## 51. Immer 在状态更新里做什么？

**先答**

Immer 让你用看起来像直接修改的写法更新嵌套状态，同时产出新的不可变结果。你在 `produce` 或集成了 Immer 的更新函数里改 draft，Immer 根据改动生成新对象；原始 state 保持不变。层级很深时，手写展开容易漏层，Immer 能减少这类样板。Redux Toolkit 的 `createSlice` 默认就用 Immer，所以 reducer 里可以写 `state.items.push(item)`。它改变的是更新代码的写法，React 和 Redux 仍然要求最终交给它们的是新引用。

**深入**

React 用引用比较判断对象和数组 state 有没有变。正确更新要返回新对象。浅层还好写，嵌套一深就会变成：

```js
setUser((prev) => ({
  ...prev,
  address: {
    ...prev.address,
    city: "Shanghai",
  },
}));
```

漏掉任何一层展开，就会改到旧对象。Immer 把这件事收成：

```js
import { produce } from "immer";

setUser((prev) =>
  produce(prev, (draft) => {
    draft.address.city = "Shanghai";
  })
);
```

`draft` 是草稿。你对草稿的修改会被记录，`produce` 返回新状态。没改到的分支继续复用旧引用，这一点和手写“按路径复制”的目标一致。

Immer 在常见库里的位置：

- 单独使用 `produce(state, recipe)`，适合 `useState`、`useReducer`
- Redux Toolkit 的 reducer 和 `createSlice` 内置 Immer，可以直接改 `state`
- Zustand 提供 `immer` 中间件，更新函数里可以改 draft
- `useImmer` 这类 Hook 把 `produce` 接到组件状态上

使用时要守住边界：

- 只在 Immer 提供的草稿上“直接修改”。对普通 state 变量调用 `push`、改字段，仍然是在破坏旧快照
- recipe 里要么修改 draft，要么返回一个全新值。修改之后又返回另一个对象，容易让结果不符合预期
- 不要把 draft 存到外部变量，也不要在 recipe 结束后继续改它
- 更新仍然要走 `setState`、`dispatch` 或 store 的 `set`。Immer 只负责算出下一份状态
- 简单的一层对象、短数组，手写展开更直观，不必为了用 Immer 而用 Immer

`createSlice` 里看起来像可变的代码，最终仍会得到新 state。Redux 的订阅、时间旅行、DevTools，依赖的都是这份新引用。如果 reducer 没有走 Toolkit 的 Immer，却直接改了传入的 state，订阅者可能看不到变化，旧快照也会被改掉。

和“直接修改 state”对比，差别在有没有草稿层。没有 Immer 时，`state.count += 1` 改的是当前那份数据。有 Immer 时，同样的语句改的是草稿，原始对象不会被写穿。面试时把这层机制讲清楚，比只说“Immer 可以偷懒”更准确。

性能上，Immer 会追踪改动并复制变更路径，普通表单和中等嵌套足够用。超大列表如果每次都在草稿上做很重的遍历，仍然要先看算法和数据规模。不可变更新的原则没有变：写入状态的那份数据必须是新的。

**例子**

```js
const nextTodos = produce(todos, (draft) => {
  const todo = draft.find((item) => item.id === id);
  if (todo) todo.done = true;
});
setTodos(nextTodos);
```

`todos` 本身不被修改。被改到的那一项和数组都会换成新引用，列表可以按新数据渲染。

**追问**

- 用了 Immer，为什么还不能直接改 `useState` 返回的对象：草稿只存在于 `produce` 或集成了 Immer 的更新过程里。组件拿到的 state 仍然是只读快照。
- Redux Toolkit 的 reducer 里 `push` 为什么可以：`createSlice` 用 Immer 包住了 reducer。你改的是 draft，Toolkit 再把生成的新状态交给 store。

## 52. redux-thunk 做什么？

**先答**

`redux-thunk` 是 Redux 中间件。默认情况下，`dispatch` 只接受普通 action 对象。装上 thunk 之后，还可以 dispatch 一个函数。这个函数会拿到 `dispatch` 和 `getState`，于是可以先发请求、读当前状态，再决定派发成功或失败的 action。它解决的是“异步流程怎么接入 Redux 单向数据流”：请求留在 thunk 里，真正改 state 的仍然是 reducer。现在用 Redux Toolkit 时，`configureStore` 默认已经加入 thunk，大多数请求也可以直接写 `createAsyncThunk`。

**深入**

没有中间件时，下面这样写会失败，因为 reducer 和 store 不认识函数：

```js
dispatch((dispatch, getState) => {
  // ...
});
```

thunk 中间件看到被 dispatch 的值是函数，就调用它，并把 `dispatch`、`getState` 传进去。函数内部可以：

1. 读取当前状态，判断要不要发请求
2. 派发“开始加载”
3. 等待请求结束
4. 成功时派发数据，失败时派发错误

一个手写 thunk：

```js
function fetchUser(userId) {
  return async (dispatch, getState) => {
    if (getState().user.entities[userId]) return;

    dispatch({ type: "user/loading" });
    try {
      const user = await api.getUser(userId);
      dispatch({ type: "user/loaded", payload: user });
    } catch (error) {
      dispatch({ type: "user/failed", payload: error.message });
    }
  };
}
```

组件里 `dispatch(fetchUser(id))`。界面仍然只和 action、state 打交道。

thunk 的特点是简单、直接，适合大多数“点一下、请求一次、写回结果”的流程。它也有边界：复杂的取消、竞态、任务编排要自己写；多个 thunk 互相调用时，流程会散落在函数里。请求序号、忽略过期响应、组件卸载后的处理，都需要在 thunk 或调用处补上。

Redux Toolkit 把常用路径收得更短：

- `configureStore` 默认启用 thunk，不必再手动 `applyMiddleware(thunk)`
- `createAsyncThunk` 按参数自动派发 `pending`、`fulfilled`、`rejected`
- 组件里用 `createAsyncThunk` 生成的函数，再交给 `dispatch`
- 需要缓存、失效、轮询的服务端数据，优先看 RTK Query

`createAsyncThunk` 本质上仍是 thunk。它少写了三种 action 类型和重复的 try/catch 骨架，异步函数的返回值会进入 `fulfilled` 的 payload。条件请求、读取 `getState`、取消信号，都可以在它的配置里继续写。

thunk 里不要直接改 state。异步结束后必须再 dispatch 普通 action，由 reducer 产出新状态。也不要把不可序列化的值随便塞进 action，开发环境的检查会提示；请求过程中的 Promise、错误对象要先整理成可记录的字段。

和组件里直接 `fetch` 再 `setState` 相比，thunk 的价值在于：多个页面共享同一段请求流程，加载态和结果进入统一 store，DevTools 能看到 pending 到成功的过程。如果数据只服务当前页，局部 state 或专门的请求缓存库往往更轻。

**例子**

进入用户页时 `dispatch(fetchUser(userId))`。thunk 发现缓存里已有该用户就直接返回；没有则先把状态标成加载中，请求成功后再写入用户数据。页面用选择器读取 `status` 和 `user`，不必自己保存同一份请求结果。

**追问**

- 为什么 reducer 里不能发请求：reducer 必须是纯函数，只根据旧 state 和 action 计算新 state。请求有副作用，放进 thunk 或其他中间件，完成后再派发 action。
- 有了 `createAsyncThunk`，还要理解 thunk 吗：要。`createAsyncThunk` 返回的就是可被 dispatch 的函数。取消、条件请求、读取当前状态，仍然建立在 thunk 能拿到 `dispatch` 和 `getState` 这一点上。

## 53. redux-saga 和 thunk 怎么选？

**先答**

两者都把副作用放到 reducer 外面。thunk 让你 dispatch 一个函数，在函数里写异步流程，直观，适合大多数请求。`redux-saga` 用 generator 监听 action，再用 `call`、`put`、`takeLatest` 这类效果描述请求、派发和取消，适合流程长、要取消上一次任务、要做竞态和防抖的场景。现在新项目优先 Redux Toolkit：默认 thunk，异步请求用 `createAsyncThunk`，服务端缓存用 RTK Query。只有现有代码已经是 saga，或确实需要很强的流程编排时，再继续用 saga。

**深入**

先看同一件事的两种形状。

thunk：

```js
const fetchUser = (id) => async (dispatch) => {
  dispatch(userLoading());
  const user = await api.getUser(id);
  dispatch(userLoaded(user));
};
```

saga：

```js
function* fetchUserSaga(action) {
  try {
    const user = yield call(api.getUser, action.payload);
    yield put(userLoaded(user));
  } catch (error) {
    yield put(userFailed(error.message));
  }
}

function* watchFetchUser() {
  yield takeLatest("user/fetch", fetchUserSaga);
}
```

thunk 读起来像普通异步函数。saga 把“调用接口”“发出 action”“只保留最后一次任务”拆成可测试的效果描述。`takeLatest` 会在新的 `user/fetch` 到来时取消上一次还没结束的任务，搜索联想、快速切换详情时很有用。thunk 要实现同样效果，需要自己做请求序号或 `AbortController`。

可以按需求选型：

- 登录、拉详情、提交表单这类一次请求一次写回：thunk 或 `createAsyncThunk`
- 列表缓存、失效、轮询、按参数复用数据：RTK Query
- 快速连续触发、只采纳最后一次结果：saga 的 `takeLatest` 很合适；thunk 也能做，但要手写取消
- 多个步骤互相等待、后台长期任务、复杂竞态：saga 的表达力更强
- 团队已经有大量 saga，并且流程稳定：继续维护，不必为了换而换
- 新仓库、新模块：先用 Toolkit 默认能力，避免同时引入两套副作用模型

saga 的成本也要算进去。团队要理解 generator 和 effect。流程被拆到 watcher 和 worker 之后，顺着代码阅读会比 thunk 绕。测试时要按 yield 出来的效果断言。简单请求如果也写成 saga，样板会明显变多。

thunk 的成本在另一侧。取消、重试、任务队列都要自己组织。请求一多，组件和 thunk 之间的约定如果没写清楚，加载态和错误态会散落。Toolkit 的 `createAsyncThunk` 能补上标准的 pending 状态，但补不上完整的流程编排。

RTK 还提供 listener middleware，可以在 action 发生后执行副作用，覆盖一部分“监听再请求”的需求。选型时先问现有栈：已经全面使用 RTK Query 的项目，不必再为普通列表请求上 saga。面试里给出判断标准即可：默认 thunk，复杂编排再考虑 saga，缓存型服务端数据交给专门的请求层。

**例子**

搜索框每输入一个字就请求联想。用 saga 时，`takeLatest` 会取消上一次未完成的联想请求，只把最后一次结果写进 store。用 thunk 时，要在请求前后记录当前关键字，响应回来时如果关键字已经变了，就丢弃这次结果。

**追问**

- 为什么说新项目不必默认上 saga：多数业务请求用 thunk 或 `createAsyncThunk` 就能写清。saga 的优势集中在取消和复杂流程，简单场景会增加阅读成本。
- thunk 能不能做取消：能。可以传入 `AbortController`，或在响应回来时比对请求序号。saga 的价值是把这类控制做成现成的 `takeLatest`、`race` 等效果。

## 54. Zustand 有什么特点？

**先答**

Zustand 是一个轻量的 React 状态库。用 `create` 创建 store，store 本身就是 Hook，组件里按选择器读取状态。默认不必包 Provider。`set` 会浅合并状态，更新函数和数据可以放在同一个 store 里。组件只订阅自己选中的那一段，没选中的字段变化时不必重渲染。它的样板比 Redux 少，适合中小型客户端全局状态，例如会话、主题、跨页的界面开关。复杂约束、时间旅行、成熟中间件生态要求很高时，Redux Toolkit 仍然更合适。服务端列表和缓存，继续交给请求库处理。

**深入**

最小用法：

```js
import { create } from "zustand";

const useBearStore = create((set) => ({
  bears: 0,
  increase: () => set((state) => ({ bears: state.bears + 1 })),
  reset: () => set({ bears: 0 }),
}));

function BearCount() {
  const bears = useBearStore((state) => state.bears);
  return <p>{bears}</p>;
}
```

`BearCount` 只订阅 `bears`。store 里其他字段变化时，只要选择器结果按严格相等没变，这个组件就不会更新。这是 Zustand 相对“把整份状态放进一个 Context”的主要优势。

它的特点可以归纳成这些：

- API 短。一个 `create` 就能同时放下状态和更新函数
- 默认无 Provider。组件在任意层级调用 store Hook 即可。需要多实例、或跟组件树绑定的场景，再用 Context 包一层自建 store
- 选择器订阅。读取原始字段最稳。一次取出多个字段并返回新对象时，要用 `useShallow`，否则每次都是新引用，订阅优化会失效
- `set` 默认浅合并。`set({ bears: 0 })` 会保留其他字段。嵌套对象仍要自己展开，或使用 Immer 中间件
- 能在 React 之外读写真值。`useBearStore.getState()`、`subscribe` 可用于请求层、路由回调
- 中间件按需加。常见的有 `persist` 做本地持久化、`devtools` 对接调试、`immer` 简化嵌套更新
- 体积小，约束少。它不强制 action 类型，也不强制单一 store。团队要自己约定模块怎么拆、异步写在哪里

和常见方案对比时，可以这样讲：

- 对比 `useState`：局部状态继续留在组件里。Zustand 用在确实要跨页面、跨层共享的客户端状态
- 对比 Context：Context 适合低频、跨层传递。高频更新、只想订阅其中一个字段时，Zustand 的选择器更省渲染
- 对比 Redux Toolkit：Redux 的 action、reducer、DevTools、中间件约定更严，适合大型协作。Zustand 上手快，规范要靠项目自己补

使用中最常见的问题有三个。第一，组件写成 `useStore()` 不传选择器，等于订阅整个 store，任何更新都会重渲染。第二，选择器返回 `{ bears, increase }` 这样的新对象，却没有浅比较。第三，把接口列表、缓存、加载态全部塞进 Zustand，页面自己维护一套过期和重试。客户端全局状态和服务端状态分开后，store 会小很多。

异步可以直接写在 store 的函数里：

```js
fetchUser: async (id) => {
  const user = await api.getUser(id);
  set({ user });
}
```

请求竞态、缓存失效如果变复杂，仍建议交给请求库，Zustand 只保留当前用户、主题、购物车抽屉开关这类客户端状态。

**例子**

```js
const useCartStore = create((set) => ({
  items: [],
  add: (item) => set((state) => ({ items: [...state.items, item] })),
}));

function CartCount() {
  const count = useCartStore((state) => state.items.length);
  return <span>{count}</span>;
}
```

商品详情页调用 `add`。头部的 `CartCount` 只在数量变化时更新。

**追问**

- 为什么不推荐 `const state = useStore()`：这样会订阅全部状态。任何一个字段更新，组件都会重渲染。应传入选择器，只取当前用到的值。
- Zustand 的 `set` 会自动深合并吗：默认只浅合并第一层。改嵌套字段时要展开旧对象，或加上 Immer 中间件。

## 55. 什么是派生状态？

**先答**

派生状态是能由现有 props、state 或其他已有数据直接计算出来的值。过滤后的列表、购物车总价、表单是否可提交、全名，都属于这一类。这类值在渲染时当场计算即可，不必再存一份到 `useState` 或仓库里。多存一份之后，源数据一变就要同步，漏同步就会出现两份数据对不上。只有计算明显昂贵、并且依赖不常变时，才用 `useMemo` 缓存计算结果。能算出来的，就不要再做成独立状态。

**深入**

先看一个多余的写法：

```jsx
const [items, setItems] = useState([]);
const [visibleItems, setVisibleItems] = useState([]);

useEffect(() => {
  setVisibleItems(items.filter((item) => item.done));
}, [items]);
```

`visibleItems` 完全由 `items` 决定。effect 里再同步一次，页面会先按旧的可见列表渲染，然后再更新。正确写法是：

```jsx
const visibleItems = items.filter((item) => item.done);
```

渲染时计算，源列表一变，结果立刻跟上。这就是派生。

常见的派生值包括：

- 由姓和名拼出的显示名
- 由关键字和原列表得到的过滤结果
- 由购物车条目算出的总价、件数
- 由表单字段算出的“是否可提交”“错误文案”
- 由开始日期和结束日期算出的天数
- 由权限列表算出的“能不能导出”

判断一个值该不该进 state，可以问：如果现在把它删掉，能不能只靠剩下的数据在渲染时重新得到？能得到，它就是派生值。不能得到，例如用户刚刚输入的关键字、请求回来的原始列表、弹窗开没开，才需要真正存起来。

把派生值存成 state，常见后果是：

- 源数据更新了，派生值还是旧的
- 为了同步又加 effect，出现多余渲染
- 两个来源都能改同一份结果，排查时不知道以谁为准
- 重置、回填、撤销时要同时恢复两份数据

也有看起来像派生、其实该存的情况。用户正在编辑的草稿，初始值可以来自 props，但编辑过程中的内容是独立状态，不能每次都从 props 算回去，否则输入会被冲掉。服务端返回的原始数据要存；由它算出的展示字段可以派生。URL 上的筛选条件以地址为准，页面里的过滤结果由这些条件派生。

计算成本高时，再用 `useMemo`：

```js
const visibleItems = useMemo(
  () => items.filter((item) => match(item, keyword)),
  [items, keyword]
);
```

`useMemo` 缓存的是计算结果，源数据仍然只有 `items` 和 `keyword`。不要为了“这是派生值”就给每个小计算都包一层记忆化。

Redux、Zustand 里同样适用。store 保存原始数据，总价、过滤列表放到选择器或组件渲染里计算。选择器如果每次返回新数组，要配合记忆化，避免订阅组件无意义刷新。把派生结果再写回 store，通常会把同步问题带进全局状态。

**例子**

```jsx
function CartSummary({ items }) {
  const total = items.reduce((sum, item) => sum + item.price * item.count, 0);
  const canCheckout = items.length > 0 && total > 0;

  return (
    <footer>
      <p>合计 {total}</p>
      <button type="button" disabled={!canCheckout}>去结算</button>
    </footer>
  );
}
```

总价和按钮是否可点，都由 `items` 当场算出。

**追问**

- props 变了要重置输入框，这算派生状态吗：编辑中的输入值是独立状态。props 只是初始来源。切换编辑对象时，再按新 props 重置这份草稿。
- 派生值要不要放进 Redux：原始数据进 store。能由原始数据算出的展示结果，用选择器或组件内计算。写回 store 会多出一份需要同步的状态。

## 56. 受控表单如何做校验？

**先答**

受控表单的值存在 React state 里，输入时通过 `onChange` 写回。校验就是根据当前值算出错误信息，再显示在对应字段旁边。常见时机有三种：提交时校验、失焦时校验、输入过程中校验。提交时先跑完整套规则，失败就阻止请求，并把焦点放到第一个错误字段。字段规则可以用函数手写，也可以用 Zod、Yup 这类 schema。前端校验用来即时反馈，服务端仍要再校验一遍。

**深入**

受控输入的值来源是单一的：

```jsx
<input
  value={email}
  onChange={(e) => setEmail(e.target.value)}
  onBlur={() => setEmailError(validateEmail(email))}
/>
```

校验函数只根据值返回错误文案或空字符串。组件再根据错误文案决定是否显示提示、是否禁用提交。

一套完整的受控校验通常包含这些状态：

- 字段值：`email`、`password`
- 字段错误：`emailError`、`passwordError`
- 是否触碰过：`emailTouched`，用来避免用户还没输入就先报错
- 提交中：`pending`，防止重复提交

时机可以按体验来选：

- 提交时校验：实现最简单，适合字段少、规则轻的表单。用户点提交后才看到全部问题
- 失焦时校验：用户离开字段后再提示，打断较少，后台表单常用
- 输入时校验：适合密码强度、确认密码这类需要即时反馈的字段。每键都提示时，文案要克制
- 提交过后改为即时复验：第一次提交失败后，用户修改字段时立刻更新错误，这是很多表单库的默认策略

提交处理的骨架是：

```jsx
function handleSubmit(event) {
  event.preventDefault();
  const nextErrors = validate(values);
  setErrors(nextErrors);
  if (hasError(nextErrors)) {
    focusFirstError(nextErrors);
    return;
  }
  save(values);
}
```

`preventDefault` 拦住浏览器默认提交。校验失败时不要发请求。成功发出请求后，按钮进入 pending，失败则保留用户已填内容，只展示错误。

规则编写上有几条经验：

- 必填、格式、长度、两次密码是否一致，都属于同步校验，渲染或提交时就能算
- 用户名是否被占用这类规则要请求接口，做成异步校验，并处理过期响应
- 错误文案靠近字段，同时用文字说明原因，不要只靠颜色
- 关联字段一起校验。修改密码后，确认密码的错误也要重算
- 初始值用空字符串，避免受控和非受控切换
- 服务端返回的字段错误，合并进同一套 `errors` 展示

字段一多，手写 `errors` 和 touched 会迅速膨胀。这时可以继续保持受控，但把校验规则抽成 `validate(values)`，或换 React Hook Form 这类库。无论是否用库，值、错误、提交这三件事的来源都要清楚。

HTML 自带的 `required`、`type="email"` 可以做一层基础约束，提示样式和文案可控性较弱。产品表单通常仍以自己的校验结果为准，原生约束作为补充。

**例子**

```jsx
function validateEmail(email) {
  if (!email.trim()) return "请填写邮箱";
  if (!email.includes("@")) return "邮箱格式不正确";
  return "";
}

function EmailField() {
  const [email, setEmail] = useState("");
  const [error, setError] = useState("");
  const [touched, setTouched] = useState(false);

  return (
    <label>
      邮箱
      <input
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        onBlur={() => {
          setTouched(true);
          setError(validateEmail(email));
        }}
      />
      {touched && error ? <p>{error}</p> : null}
    </label>
  );
}
```

用户离开输入框后才看到错误。之后每次提交仍会再跑一遍 `validateEmail`。

**追问**

- 为什么不在用户刚聚焦、还没输入时就显示必填错误：过早报错会干扰填写。先在失焦或提交时提示，提交失败后再对修改即时复验，体验通常更稳。
- 前端校验通过后，后端为什么还要校验：请求可以被绕过页面直接发出。格式、权限、唯一性这些规则必须以服务端结果为准。

## 57. React Hook Form 这类库解决什么？

**先答**

React Hook Form 这类库解决的是复杂表单里重复出现的工程问题：字段值怎么收集，校验何时触发，错误怎么展示，提交过程如何标记，哪些输入会引起整表重渲染。它默认偏向非受控，通过 `register` 把输入交给库管理，减少每次按键都让整页重渲染。提交用 `handleSubmit` 包一层，校验通过才进入业务函数。和 Zod 等 schema 配合时，用 resolver 把规则集中起来。字段少、联动少的表单，继续手写受控即可；字段多、规则多、性能敏感时，这类库收益更明显。

**深入**

手写受控表单在字段少时很清楚。字段到二三十个，再加失焦校验、异步查重、动态增减行，就会出现三类成本：

- 每个字段都要 `value`、`onChange`、错误和 touched
- 任意一个字段变化，持有整份表单 state 的组件都会重渲染
- 提交、重置、回填、服务端错误映射要自己串起来

React Hook Form 把这些收成一套 Hook。典型用法是：

```jsx
const {
  register,
  handleSubmit,
  formState: { errors, isSubmitting },
} = useForm({
  defaultValues: { email: "", password: "" },
});

<form
  onSubmit={handleSubmit(async (values) => {
    await login(values);
  })}
>
  <input {...register("email", { required: "请填写邮箱" })} />
  {errors.email ? <p>{errors.email.message}</p> : null}
  <button type="submit" disabled={isSubmitting}>登录</button>
</form>
```

`register` 返回 `name`、`onChange`、`onBlur`、`ref`，输入值主要由库和非受控输入维护，页面不必为每个按键把整表 state 更新一遍。`handleSubmit` 先校验，失败时把错误写入 `formState`，成功才调用你的提交函数。`isSubmitting` 可直接用来禁用按钮。

它主要解决这些问题：

- 收集：按字段名注册，提交时得到一份 values
- 校验：支持内置规则、自定义 `validate`，以及 Zod、Yup 的 resolver
- 时机：可用 `mode` 配置提交时、失焦时或变化时校验
- 性能：默认减少无关重渲染。需要订阅某个字段时，用 `watch` 或 `useWatch`，并尽量把订阅范围收窄
- 提交态：`isSubmitting`、`isValid`、`errors` 集中可读
- 回填和重置：`reset`、`setValue` 处理接口数据回填、关闭弹窗后清空

和其他方案对比：

- 手写受控：状态完全在 React 里，联动和即时展示最直接。表单一大，重渲染和样板会上升
- Formik 一类偏受控的库：模型直观，字段变化时更容易带动较大范围更新
- React Hook Form：默认非受控，性能更好。接入 UI 组件库时，要用 `Controller` 或 `useController` 把受控组件包进来
- 只靠 schema 库：Zod 能描述规则，但不负责输入注册、错误展示和提交态。通常和表单库一起用

接入时有几处容易踩的线：

- 自定义 Select、DatePicker 往往不转发原生 ref，需要 `Controller`
- 不要在渲染里无约束地 `watch()` 整表，这会把性能优势吃掉
- 默认值要在 `useForm` 里给齐。异步详情回来后，用 `reset(data)` 回填
- 文件输入继续按非受控处理，提交时再读文件列表
- 前端 schema 和服务端规则尽量同源或至少对齐，避免页面放行、接口再拒绝时文案不一致

React 19 的表单 Action 也能协助 pending 和提交，但它不替代字段注册和复杂校验。项目如果已经用 React Hook Form，可以继续用它管理字段，把提交函数接到现有流程里。

**例子**

```jsx
const schema = z.object({
  email: z.string().email("邮箱格式不正确"),
  password: z.string().min(8, "密码至少 8 位"),
});

const { register, handleSubmit, formState } = useForm({
  resolver: zodResolver(schema),
});
```

规则集中在 schema 里。页面只负责注册字段、显示 `formState.errors`，提交函数只处理校验通过后的值。

**追问**

- 为什么 React Hook Form 默认能减少重渲染：它默认不把每次输入都写回 React state。字段值由库和非受控输入维护，提交或订阅时再读取。
- 自定义选择器为什么常常要 `Controller`：这类组件通常自己管理显示值，也不接原生 `ref`。`register` 绑不上时，用 `Controller` 把值和 `onChange` 转给它。

## 58. key 变化会发生什么？

**先答**

`key` 是 React 识别兄弟节点身份的标记。同一个位置上，组件类型不变但 `key` 变了，React 会把旧节点卸载，再挂载一个新节点。旧组件的 state、输入框里的草稿、内部请求标记都会丢掉，effect 会先清理再重新执行。这个行为可以故意用来重置组件，例如切换用户后清空详情页的本地状态。列表里如果 `key` 不稳定，每次渲染都变，就会反复销毁重建，状态丢失，性能也会变差。

**深入**

React 协调时，会按组件类型和 `key` 判断“这还是不是原来那个节点”。类型相同、`key` 相同，就复用现有实例，只更新 props。类型变了，或者 `key` 变了，就销毁旧的，创建新的。

所以 `key` 变化的直接结果是重新挂载：

- 函数组件重新执行，`useState` 回到初始值
- 非受控输入恢复到 `defaultValue`
- `useEffect` 先跑上一次的清理函数，再按新挂载执行
- DOM 节点换新，焦点、滚动位置、播放进度通常会丢
- 子树一起重建，不只是当前这一个节点

一个常见用法是用 `key` 重置内部状态：

```jsx
<ProfileEditor key={userId} userId={userId} />
```

`userId` 从 1 变成 2 时，编辑器整棵子树重新挂载。里面的草稿、展开状态、未保存标记都会清掉，不必在 effect 里逐项同步。这比“收到新 props 后再手动 setState 清空”更干净，前提是你确实希望旧状态全部作废。

列表场景里，`key` 要稳定且来自数据本身：

```jsx
{users.map((user) => (
  <UserRow key={user.id} user={user} />
))}
```

如果用 index 当 `key`，删除第一项后，原来的第二项会变成新的第一项。React 看到的 `key` 仍是 `0`，可能复用旧的第一项实例，输入内容和勾选状态就会错位。如果用随机数当 `key`，每次渲染身份都变，列表项会全部重挂载。

`key` 还有几条边界：

- 只在兄弟之间比较，不要求全局唯一
- 不会作为 props 传进组件。组件内部需要这个 id 时，另外传 `id`
- 改 `key` 会重置状态，改普通 props 只会更新现有实例
- Fragment 列表需要 `key` 时，用 `<Fragment key={...}>`
- 不要把 `key` 写在展开后的内层节点上却漏在真正的列表项上

什么时候该换 `key`，什么时候不该换，可以这样判断。切换的是另一个实体，旧界面状态不应带过去，换 `key` 合适。同一实体只是部分字段更新，保持 `key` 不变，让组件继续复用。为了强制刷新而每次传入 `Math.random()`，会把复用和性能一起丢掉。

和“没有写 key”相比，缺 `key` 时 React 只能按顺序复用兄弟节点。静态列表有时看不出问题，一旦插入、删除、重排，状态就容易跟错数据。面试时把“身份变化导致卸载再挂载”讲清楚，`key` 的用途和风险就连上了。

**例子**

```jsx
function ChatPage({ chatId }) {
  return <ChatRoom key={chatId} chatId={chatId} />;
}
```

切换会话后，`ChatRoom` 重新挂载。上一间聊天室的输入草稿、滚动位置和订阅都会清掉，新房间从初始状态开始。

**追问**

- 只改 props、不改 `key`，组件 state 会自动重置吗：不会。同一身份的组件会继续复用，state 保持原样。要按新 props 调整时，需要自己重置，或改用新的 `key`。
- 为什么随机 `key` 能让界面“看起来刷新了”：每次渲染都被当成新节点，旧状态被丢掉。代价是焦点、性能和进行中的请求都会被打断，不能当作常规更新手段。

## 59. 什么是渲染阶段和提交阶段？

**先答**

一次更新大致分成两段。渲染阶段调用组件函数，算出下一份界面描述，并和上一份比较，决定哪些节点要改。提交阶段才把这些改动写到真实 DOM，随后浏览器再把结果画到屏幕上。渲染阶段在并发模式下可以暂停、丢掉、重来；提交阶段必须一次做完，中途不能把半成品界面露给用户。`useLayoutEffect` 在提交之后、浏览器绘制之前同步执行，`useEffect` 在绘制之后执行。

**深入**

React 官方把一次更新拆成触发、渲染、提交三步。状态更新、父组件重渲染、Context 变化，都会触发后续工作。真正算界面的是渲染阶段：React 调用组件，得到新的元素树，再和上一次提交的结果比较。初次渲染时，这一步会创建对应的 DOM 节点；再次渲染时，它只记录差异，这一刻屏幕上的 DOM 还不会变。

提交阶段根据渲染阶段算好的差异改 DOM。初次挂载时把节点插入页面；更新时只动真正变化的部分。例如标题文字变了，React 只改那个文本节点，旁边没变的输入框会留着，用户已经打进去的字也不会被清掉。

两段的时间特性不同：

- 渲染阶段必须是纯计算。它可以很长，并发模式下还可以拆开做，紧急更新来了就先放下
- 提交阶段会改真实 DOM，必须连续做完，否则用户会看到残缺界面
- 提交结束后，先跑 `useLayoutEffect` 和类组件的 `componentDidMount` / `componentDidUpdate`，这时可以同步读布局
- 浏览器绘制之后，再跑 `useEffect`

所以“组件函数执行了”不等于“页面已经更新”。渲染阶段可能执行两次，甚至算完又被丢弃。去读 DOM、改外部变量、发请求，都应该离开渲染阶段。严格模式在开发环境故意把渲染做两遍，就是为了把不纯的渲染尽早暴露出来。

并发渲染并没有把提交也变成可中断。面试时把“算差异”和“改 DOM”分开，很多后续问题都能接上：为什么渲染要纯，为什么 `flushSync` 能立刻看到 DOM，为什么测量布局不能放在渲染函数里。

**例子**

```jsx
function Clock({ time }) {
  return (
    <>
      <h1>{time}</h1>
      <input />
    </>
  );
}
```

`time` 每秒变化时，渲染阶段发现只有标题文字变了。提交阶段只更新 `h1`，输入框保持原样。

**追问**

- 渲染阶段执行了，页面为什么可能还没变：差异还停留在内存里。要等提交阶段写进 DOM，浏览器绘制后用户才看得到。
- `useEffect` 为什么不能用来同步读最新布局：它在绘制之后才跑。需要在绘制前测量时，用 `useLayoutEffect`。

## 60. 为什么渲染必须是纯的？

**先答**

React 把组件当成纯函数：同样的 props、state 和 Context，应当得到同样的 JSX。渲染过程中不要修改渲染前就存在的对象、变量或 DOM，也不要发请求、设定时器。原因是渲染可能执行多次，并发模式下还可能算完后丢弃。副作用如果写在渲染里，就可能重复发生，或者发生了却没有对应的界面提交。事件处理和 effect 才是放副作用的地方。

**深入**

纯函数有两条要求。第一，相同输入得到相同输出。第二，它只根据输入计算返回值，不去改外面已经存在的数据。组件可以在本次渲染里新建局部数组、局部对象，再往里面推数据；不能去改 props、state、模块级变量，也不能直接改页面上的 DOM。

渲染不纯时，常见后果是：

- 严格模式把组件函数调用两次，计数、列表项被多加一遍
- 并发渲染中断后重来，请求发了两次，订阅挂了两份
- 同一次输入，两次渲染得到不同界面，协调结果变得不可预期
- 服务端渲染和客户端第一次渲染对不上，出现 hydration 警告

副作用通常先放进事件处理函数。点击、提交、输入这些动作本来就发生在渲染之后，处理函数不需要是纯的。确实没有合适事件可挂时，再用 `useEffect`，让 React 在提交并绘制之后去同步外部系统。effect 自己也要能清理、能重跑，因为严格模式会在开发环境挂载、清理、再挂载。

有一个容易混淆的例外：渲染期间可以根据当前 props 调整本组件的 state，这是 React 允许的“根据输入修正输出”，仍然要求这次更新是纯的、可重复的。它和“渲染时改外部变量”不是一类事情。也不要把 `Date.now()`、`Math.random()` 这类每次都变的值写进渲染结果，否则同一份 props 会画出不同界面。

纯渲染还支撑了性能优化。`memo`、跳过子树，都建立在“输入没变，输出就不变”这个前提上。渲染如果不纯，缓存和跳过都会变成隐患。

**例子**

```jsx
let count = 0;

function BadItem({ name }) {
  count += 1;
  return <li>{count}. {name}</li>;
}

function GoodItem({ name, index }) {
  return <li>{index + 1}. {name}</li>;
}
```

`BadItem` 在渲染时改了外部变量。严格模式重跑后，序号会错。`GoodItem` 的结果只由 props 决定。

**追问**

- 渲染里可以创建新数组再 `push` 吗：可以。这些对象是本次渲染新建的，没有改渲染前就存在的数据。
- 严格模式为什么要调用组件两次：开发环境用重复渲染检查组件是否保持纯净。生产环境不会为了这次检查再额外执行一遍组件函数。

## 61. Concurrent Features 直观上是什么？

**先答**

Concurrent Features 是建立在并发渲染上的一组能力：渲染可以按优先级安排，紧急更新可以打断不那么急的渲染，界面尽量保持跟手。直观感受是，输入框继续立刻响应，背后的大列表、切 tab、等异步内容，可以稍后再跟上。它解决的是主线程上的长渲染怎么给交互让路。JavaScript 仍然在主线程执行。这些能力要在 `createRoot` 创建的根上才能按预期工作。

**深入**

旧的同步渲染一旦开始，就要把这一轮组件树算完。树很大时，这段时间里输入、点击都可能卡住。并发渲染把工作拆成可暂停的单元。高优先级更新到来时，React 可以先放下未完成的低优先级渲染，处理完紧急更新后再继续，必要时丢掉已经过期的计算结果。

开发者最常碰到的并发特性有这些：

- `useTransition` / `startTransition`：把某次状态更新标成可延后的过渡，并提供 `isPending`
- `useDeferredValue`：值已经变了，先让昂贵子树继续用旧值，稍后再跟上新值
- `Suspense`：子树还没就绪时显示兜底，就绪后再揭示内容
- 流式服务端渲染和选择性水合：页面可以分块就绪，先给已经出来的部分绑定事件

使用时有几条边界。受控输入自己的值要保持紧急更新，否则打字也会变慢。过渡更新改善的是响应是否及时，过滤算法、超长列表本身仍然要优化。`Suspense` 只在懒加载、读取 Promise、以及框架提供的 Suspense 数据源上生效；在 `useEffect` 里 `fetch` 不会自动触发兜底。并发也要求渲染保持纯净，因为同一段渲染可能被重做。

并发特性和“多开几个 Web Worker”不是一回事。组件函数、Hooks、状态更新仍在主线程。它的价值是调度：先保证用户正在做的事，再完成后台那份更重的界面更新。

**例子**

搜索时，输入值立刻写入 state，把列表过滤放进 `startTransition`。用户连续打字时，输入框不卡顿，列表可以显示稍旧一点的结果，并用 `isPending` 提示正在更新。

**追问**

- 并发是不是多线程：渲染仍在主线程。并发指的是可中断、可按优先级安排的更新，不是把 React 拆到多个线程里跑。
- 旧的 `ReactDOM.render` 能用这些特性吗：应用会留在旧根行为里。`useTransition` 这类 API 需要 `createRoot`。

## 62. Suspense 在 React 里做什么？

**先答**

`Suspense` 用来声明一块还没准备好的界面：子树在渲染时挂起，就先显示 `fallback`，准备好后再换成真正内容。它最常见的用途是配合 `React.lazy` 做代码分割。React 19 里，用 `use` 读取 Promise、服务端组件传来的数据，以及支持 Suspense 的框架，也可以走同一套等待机制。在 `useEffect` 或事件处理里发请求，不会自动触发 `Suspense`。加载失败要交给错误边界，`Suspense` 本身不负责展示错误。

**深入**

一个边界长这样：

```jsx
<Suspense fallback={<Loading />}>
  <Albums artistId={id} />
</Suspense>
```

子组件挂起时，React 找到最近的上层 `Suspense`，改渲染 `fallback`。数据或代码就绪后，再渲染真正的子树。`fallback` 自己如果也挂起，会继续向上找更外层的边界。

会让边界进入等待的情况包括：

- `lazy` 组件的代码还在加载
- 用 `use` 读取一个尚未完成的 Promise
- 框架或服务端组件按 Suspense 约定提供数据
- 流式 SSR 时，一块较大的 HTML 还没传到

下面这些情况默认不会激活边界：在 effect 里请求、在点击回调里请求、图片或字体自己慢慢加载。普通的 `useEffect` + `useState` 请求，加载中、失败、成功都要自己管。

边界怎么摆，会影响体验。整页一个边界，任何一块慢都会把整页换成转圈。按路由、按面板拆开，用户可以先看到已经就绪的部分。如果内容已经显示过，后来又因为更新再次挂起，默认会重新露出 `fallback`。想保留旧内容、同时提示正在更新，可以把这次更新放进 `startTransition`，或让子树读取 `useDeferredValue` 延后的值。

还有两个实现细节。第一次挂起前如果组件还没成功挂载，React 不会保留这次半成品渲染的状态，就绪后会从头再渲染这棵子树。懒加载失败时，`lazy` 会把拒绝原因抛给最近的错误边界，所以路由级组件通常同时包 `Suspense` 和错误边界。`fallback` 应保持轻量，避免它自己再变成一段沉重渲染。

**例子**

```jsx
const Settings = lazy(() => import("./Settings"));

<ErrorBoundary fallback={<p>设置页加载失败</p>}>
  <Suspense fallback={<p>加载中…</p>}>
    <Settings />
  </Suspense>
</ErrorBoundary>
```

`ErrorBoundary` 需要自己用类组件实现，或使用现成库。React 本身不提供这个现成组件。

**追问**

- 为什么 effect 里请求看不到 `Suspense` 兜底：`Suspense` 只处理渲染期间的挂起。effect 在提交之后才跑，那时界面已经按“没有数据”渲染过了。
- 已显示的内容再次加载时，怎样避免整块变成转圈：把触发更新的操作放进过渡，让旧界面先留着，再用轻量的 pending 提示。

## 63. `flushSync` 什么时候用？

**先答**

`flushSync` 来自 `react-dom`，用来让回调里的状态更新立刻同步渲染并提交到 DOM。回调返回后，页面已经是新状态。它适合少数必须马上读到最新 DOM 的场景，例如对接浏览器打印、部分第三方控件，或更新后立刻滚动到新节点。平时应让 React 自己批处理。频繁使用会明显拖慢性能，还可能让已经显示的 `Suspense` 内容退回兜底。

**深入**

React 默认把状态更新放进队列，稍后再渲染。这让连续多次 `setState` 可以合并成一次提交。有些外部 API 却要求：当前回调结束前，DOM 必须已经改完。`flushSync` 就是这个出口：

```js
import { flushSync } from "react-dom";

flushSync(() => {
  setSomething(123);
});
// 执行到这里时，DOM 已经更新
```

官方文档里的典型例子是打印。`beforeprint` 触发时如果只 `setState`，打印对话框可能在 React 提交之前就打开，纸面上还是旧界面。把更新包进 `flushSync` 后，对话框出现前 DOM 已经换成打印态。

适合考虑它的场景通常是：

- 浏览器回调要求同步看到最新 DOM
- 状态更新后马上调用 `scrollIntoView`、测量尺寸、或把焦点移到新出现的节点
- 第三方库在同一时刻读取 DOM，读到旧节点就会出错

使用时要知道它的代价。`flushSync` 可能顺带刷新其他待处理更新，也可能同步执行尚未跑完的 effect。更新如果导致挂起，已经展示的内容可能重新变成 `fallback`。它返回 `undefined`。不要在渲染阶段调用它。应用如果只使用 React API，通常不需要它。

和它容易混淆的是“更新后读 state”。`setCount(1)` 之后立刻读 `count`，拿到的仍是旧值，因为 state 是本次渲染的快照。`flushSync` 能保证 DOM 已更新，也不能让当前闭包里的 `count` 变量变成新值。要在提交后处理新界面，优先把逻辑放到事件后的下一步、`useLayoutEffect`，或直接根据即将写入的新值计算。

**例子**

```js
flushSync(() => {
  setItems((list) => [...list, newItem]);
});
listRef.current.lastElementChild?.scrollIntoView();
```

先同步提交新列表，再滚动到刚插入的节点。

**追问**

- 为什么不能靠 `flushSync` 读取新的 state 变量：当前函数里的 state 仍是这次渲染的值。它刷新的是 DOM 和后续渲染，不会改写已经拿到的那个常量。
- 列表更新后要滚到底，有没有更常见的写法：在依赖列表的 `useLayoutEffect` 里滚动。只有外部 API 强制要求当前调用栈里 DOM 已就绪时，才用 `flushSync`。

## 64. 什么是选择器订阅？

**先答**

选择器订阅是指组件只订阅自己用到的那一小块状态。仓库里其他字段变了，只要选出来的结果没变，这个组件就不用重渲染。Redux 的 `useSelector`、Zustand 的选择器函数，都是这个思路。React 自带的 Context 默认做不到这么细：Provider 的值一变，读取它的组件都会更新。选择器要返回稳定结果，每次都返回新对象时，订阅优化会失效。

**深入**

一个页面可能同时用到用户名、主题、未读数。如果组件订阅整个 store，任何字段变化都会让它重渲染。选择器把订阅收窄：

```js
const userName = useSelector((state) => state.user.name);
```

store 更新后，选择器重新计算。默认用 `===` 比较新旧结果。名字没变，组件就跳过这次更新。Zustand 也是同类写法：

```js
const name = useStore((state) => state.user.name);
```

React 18 起，自己对接外部仓库时，底层常用 `useSyncExternalStore`：提供订阅函数和读取快照的函数，并保证并发渲染下读到的快照一致。选择器库帮你把“选哪一段、怎么比较”封装好了。

选择器最常见的失效写法是每次返回新对象：

```js
const { name, age } = useSelector((state) => ({
  name: state.user.name,
  age: state.user.age,
}));
```

即使 `name` 和 `age` 都没变，每次得到的也是新对象，`===` 判定为变化，组件仍会重渲染。可以拆成两次订阅，或传入浅比较函数，例如 React Redux 的 `shallowEqual`。Zustand 里遇到必须返回对象时，要用它提供的浅比较辅助，避免默认的引用比较把优化吃掉。

选择器也不能在里面做昂贵过滤，却每次都生成新数组，否则“订阅变窄”救不了计算成本。派生数据应基于选中的原始字段再算，必要时再缓存。Context 场景下，没有内置选择器时，可以把变化频率不同的值拆成多个 Provider，或把消费范围缩到真正读这个值的小组件。

**例子**

```js
function UserName() {
  const name = useSelector((state) => state.user.name);
  return <span>{name}</span>;
}
```

购物车数量变化时，只要 `state.user.name` 没变，这个组件就不会因为整库更新而重渲染。

**追问**

- 选择器返回 `{ name }` 为什么还会频繁渲染：每次都是新对象，默认引用比较认为结果变了。应返回原始字段，或使用浅比较。
- Context 能不能直接当选择器订阅：`useContext` 会在 Provider 值变化时更新。要接近选择器的粒度，需要拆分 Context，或改用带选择器的外部 store。

## 65. 不可变更新为什么重要？

**先答**

React 用 `Object.is` 比较新旧 state。数字、字符串这类基本类型按值比较；对象和数组按引用比较。直接改原对象或原数组，引用往往不变，界面可能不更新；即使别处碰巧触发了重渲染，内存里的旧状态也已经被改掉，前后对比、撤销、调试都会失真。正确做法是创建新的对象或数组，再交给更新函数。只改其中一层时，没变的部分可以继续复用旧引用。

**深入**

`useState` 的更新大致是：新值和旧值 `Object.is` 相等，就跳过这次渲染。对对象和数组来说，比较的是引用。下面这样写，数组内容变了，引用还是原来那个：

```js
items.push(newItem);
setItems(items);
```

React 可能认为状态没变，列表不刷新。类组件的 `PureComponent`、函数组件的 `memo`，以及很多状态库的订阅比较，也都建立在“变了就换新引用”这个约定上。

不可变更新的收益不只是“能刷新”：

- 没改动的子树可以继续用旧引用，比较成本更低
- 时间旅行、撤销重做可以安全地拿着旧快照
- 并发渲染时，React 可能拿着上一份已提交状态继续显示，旧快照不能被偷偷改掉
- 排查问题时，能分清哪一次更新产生了哪一份数据

局部更新时，不必把整棵数据深拷贝一遍。改数组里的某一项，用 `map` 返回新数组，没改到的项仍指向原来的对象。改嵌套对象时，从根到被改字段的那条路径换成新对象，旁边没动的分支继续复用。Immer 允许写起来像直接修改，产出的仍是新状态，适合层级很深的结构。Redux Toolkit 的 `createSlice` 内部就用了 Immer。

也要避免另一个极端：每次渲染都无意义地展开一份新对象，传给子组件。状态更新时必须换引用；渲染过程中随手新建的 props 对象，则会让依赖浅比较的子组件白白重渲染。不可变更新约束的是“写入状态的那份数据”，渲染里的临时计算另说。

**追问**

- 改了数组内容，为什么有时界面还是会变：别的状态更新、父组件重渲染，都可能让当前组件再执行一次。这时读到的是已经被改过的旧数组，问题更难查。
- 不可变是不是每次都要深拷贝：按变更路径复制即可。没改到的节点保持原引用。

## 66. 直接修改 state 会怎样？

**先答**

state 对组件来说应当只读。直接 `push`、改字段、或 `sort` 原数组，常见结果是界面不刷新，因为引用没变，React 跳过了更新。就算后来因为别的原因重渲染了，你看到的也是被悄悄改过的数据，旧快照已经不可信。严格模式、并发渲染、`memo` 都会放大这类问题。更新时先得到一份新值，再调用 `setState` 或对应的更新函数。

**深入**

函数组件里，`useState` 返回的数组、对象就是当前那份状态。这样写会直接改它：

```js
user.name = "Ada";
setUser(user);
```

`user` 还是原来的对象。React 用 `Object.is` 比较后，可能认为没有更新。页面上的名字继续显示旧值。类组件里直接改 `this.state` 再 `forceUpdate`，虽然能强迫刷新，却绕开了正常的更新路径，后续很难维护。

直接修改还会带来更隐蔽的问题：

- 同一次事件里先改原数据，再基于它计算，逻辑和界面各走各的
- 旧 state 被改掉后，无法准确比较“更新前”和“更新后”
- 多个组件如果拿到同一份引用，一处修改会污染别处
- 开发环境重复渲染时，渲染里的修改可能执行多次

数组上的 `push`、`pop`、`splice`、`sort`、`reverse` 都会改原数组。对象上的直接赋值会改原对象。即使随后调用了更新函数，只要传进去的还是那个被改过的旧引用，风险仍在。

正确路径是：算出新数组或新对象，再更新。依赖旧值时用函数式更新，避免闭包里的旧快照互相覆盖：

```js
setItems((prev) => [...prev, newItem]);
setUser((prev) => ({ ...prev, name: "Ada" }));
```

如果项目用了 Immer，可以在 `produce` 或 Toolkit 的 reducer 里写“看起来像修改”的代码。那是工具根据草稿生成了新状态，当前这份 state 本身仍然没有被直接改掉。

**例子**

```js
// 错误：改了原数组，引用不变
todos[0].done = true;
setTodos(todos);

// 正确：map 出新数组，被改的那一项也是新对象
setTodos((prev) =>
  prev.map((todo) =>
    todo.id === id ? { ...todo, done: true } : todo
  )
);
```

**追问**

- 已经直接改了 state，再 `setState` 一份拷贝，可以吗：如果改的是旧引用，旧快照已经坏了。应基于修改前的数据生成新值，过程中保持旧 state 不动。
- `const` 声明的 state 为什么还能改内容：`const` 锁的是变量绑定，对象内部字段仍可写。只读靠的是约定和更新方式。

## 67. 数组状态更新常用哪些写法？

**先答**

数组状态的增删改都要返回新数组。添加用展开或 `concat`，删除用 `filter`，修改用 `map`，插入用 `slice` 拼出新数组。排序、反转先复制再操作，因为 `sort`、`reverse` 会改原数组。不要对 state 数组调用 `push`、`pop`、`splice`。更新某一项时，那一项通常也要换成新对象，列表才能按新数据正确渲染。

**深入**

设当前状态是 `items`，常见写法如下。

添加：

```js
setItems((prev) => [...prev, newItem]);
setItems((prev) => prev.concat(newItem));
```

删除：

```js
setItems((prev) => prev.filter((item) => item.id !== id));
```

修改某一项：

```js
setItems((prev) =>
  prev.map((item) =>
    item.id === id ? { ...item, done: true } : item
  )
);
```

在指定位置插入：

```js
setItems((prev) => [
  ...prev.slice(0, index),
  newItem,
  ...prev.slice(index),
]);
```

替换整段、清空，也是返回新数组：`setItems([])`，或 `setItems(nextList)`。如果新列表来自接口，直接设成接口返回的新数组即可，不要先改旧数组再设回去。

需要避开的原地方法：

- `push` / `pop` / `shift` / `unshift` / `splice`：改长度或内容
- `sort` / `reverse`：改顺序
- 按下标直接赋值：`items[0] = next`

排序的正确写法：

```js
setItems((prev) => [...prev].sort((a, b) => a.score - b.score));
```

`map`、`filter`、`slice`、`concat` 会返回新数组，可以放心用在更新里。列表项如果是对象，只换数组、不换被修改的那一项，子组件若按引用比较，可能看不到这项的变化。所以改一项时，数组和该项都换成新的。

依赖当前数组时，优先函数式更新。连续添加两项，如果都写成 `setItems([...items, x])`，第二次可能仍基于同一份旧数组，结果只加上后一次。

**例子**

```js
function toggle(id) {
  setTodos((prev) =>
    prev.map((todo) =>
      todo.id === id ? { ...todo, done: !todo.done } : todo
    )
  );
}
```

**追问**

- `items.sort()` 之后再 `setItems(items)` 为什么不对：`sort` 已经改了原数组，引用还是旧的，React 可能跳过渲染，顺序也已经在原地被改掉。
- 只改数组中一项的字段，为什么还要换掉整个数组：state 更新比较的是数组引用。数组不换，React 看不到这次更新。

## 68. 对象状态更新怎么写？

**先答**

对象状态用展开语法复制旧对象，再覆盖要改的字段，保留其余字段。嵌套对象要逐层展开，只复制被改路径上的节点。多个字段一起改时，一次更新写完，或用函数式更新基于上一份结果继续改。层级很深时，可以拆平状态，或用 Immer 生成新对象。不要直接改 `state.xxx` 再把原对象设回去。

**深入**

浅层对象最常见：

```js
setUser((prev) => ({
  ...prev,
  name: "Ada",
}));
```

展开会复制第一层。`prev` 里没被覆盖的字段还在。一次改多个字段，也放进同一个新对象，避免连续两次都基于旧快照：

```js
setForm((prev) => ({
  ...prev,
  name: nextName,
  email: nextEmail,
}));
```

嵌套时，外层和被改的那一层都要换新引用：

```js
setUser((prev) => ({
  ...prev,
  address: {
    ...prev.address,
    city: "Shanghai",
  },
}));
```

如果只展开外层，却直接写 `prev.address.city = "Shanghai"`，内层对象仍被原地改掉，其他引用这份地址的地方也会跟着变。

对象里如果某字段是数组，按数组规则更新那个字段：

```js
setUser((prev) => ({
  ...prev,
  tags: prev.tags.filter((tag) => tag !== "draft"),
}));
```

实践上还有几条经验：

- 能拆成多个 `useState` 的，就不要堆成一个巨大对象
- 表单字段很多、彼此独立时，按字段拆开，更新更直观
- 嵌套三四层还在手写展开时，优先考虑 Immer，或把结构压平
- 从接口回填时，用新对象整体替换，或按字段合并，保持来源单一

类组件的 `this.setState({ name })` 会浅合并第一层。函数组件的 `useState` 不会自动合并对象，必须自己展开。把类组件的习惯直接搬过来，写成 `setUser({ name })`，会把其他字段丢掉。

**例子**

```js
setProfile((prev) => ({
  ...prev,
  settings: {
    ...prev.settings,
    theme: "dark",
  },
}));
```

**追问**

- `setUser({ name: "Ada" })` 为什么会丢字段：`useState` 的对象更新是整份替换。新对象里没有的字段就没了，需要先展开旧对象。
- 嵌套更新能不能只展开最外层：被改动的每一层都要是新对象。只换外层、内层仍原地修改，引用关系会被破坏。

## 69. 什么是状态下沉和状态提升的平衡？

**先答**

状态应放在真正需要它的最近位置。只有一个组件用，就留在它内部，这是状态下沉。多个兄弟组件要共享，再提升到它们最近的共同父组件。需要跨很多层、很多页面时，再考虑 Context 或外部 store。平衡点是：共享所必需的范围刚好够用，变化时被带动重渲染的树也尽量小。一开始就放进全局，排查和性能都会变差。

**深入**

默认策略是就近存放。输入框的草稿、某个面板是否展开、当前 hover 的行，通常只有局部关心。状态留在这里，更新只重渲染这一小棵树。这就是状态下沉，也常叫状态就近。

当两个兄弟都要读同一份数据，或一个要改、另一个要显示时，局部状态就不够了。把状态提升到共同父组件，父组件通过 props 下发，通过回调接收修改。这是状态提升。提升的高度以“刚好能覆盖所有消费者”为准，不必一路提到根组件。

判断时可以按这个顺序问：

1. 这份数据是不是能由现有 props 或其他 state 直接算出来。能算出来就不要再存一份
2. 是不是只有当前组件使用。是，就留在内部
3. 是不是少数兄弟共享。是，就提升到最近共同父级
4. 是不是很多层都要读，而且变化不频繁。可以考虑 Context
5. 是不是复杂的客户端全局状态，或需要缓存的服务端数据。再引入对应的库

失衡常见于两种方向。一种是过早提升：根组件堆满开关和输入值，任何一处改动都让整页重渲染。另一种是该提升却不提升：两个组件各存一份选中项，很快出现不同步。还有一种是把可计算的值也存成 state，例如列表过滤结果，源列表和关键字一变就要额外同步。

性能上，状态下沉往往比到处包 `memo` 更直接。状态离使用者越近，无关兄弟越不容易被牵动。共享需求出现后，再提升，并只把必要字段传下去。跨层传递如果只是为了少写几层 props，先评估 Context 的更新范围，不要把高频变化的值塞进一个很大的全局对象。

**例子**

搜索框关键字只影响当前列表时，状态放在这个列表页。两个页签都要显示同一份筛选条件时，再提升到页签的父组件。主题色全站都要读，才放进上层 Context。

**追问**

- 为什么不把所有状态都提升到最外层：外层一更新，下面大片组件都会重渲染，状态来源也更难追。
- 兄弟组件通信一定要提升吗：共享同一份可变数据时，提升是常规做法。如果只是一次性通知，也可以由父组件协调，避免两边各存一份。

## 70. React 如何获取上一轮的 props 或 state？

**先答**

类组件可以在 `componentDidUpdate(prevProps, prevState)` 里直接拿到上一轮的 props 和 state。函数组件没有这个参数，常用 `useRef` 自己保存：渲染时读取 `ref.current` 作为上一轮的值，在 `useEffect` 里再把它更新成当前值。如果目的是“props 变了就调整某份 state”，更合适的是在渲染期间比较新旧 props 并立刻更新 state，或者在渲染阶段直接计算派生值。不要为了拿旧值去滥用实例字段。

**深入**

函数组件每次渲染都是一次新的执行，局部变量不会自动记住上一轮。`useRef` 能跨渲染保存可变值，而且改 `ref.current` 不会触发重渲染，适合记“上一份 props / state”：

```js
function usePrevious(value) {
  const ref = useRef();

  useEffect(() => {
    ref.current = value;
  });

  return ref.current;
}
```

第一次渲染时 `ref.current` 还是 `undefined`。之后每次渲染先返回上一次 effect 写进去的值，渲染完成后再把 ref 更新成这一轮的值。所以在本次渲染里读到的是上一轮结果。

类组件对应的是：

```js
componentDidUpdate(prevProps, prevState) {
  if (prevProps.userId !== this.props.userId) {
    this.load(this.props.userId);
  }
}
```

函数组件里，依赖变化后重新请求，通常直接写 `useEffect(..., [userId])`，不必先取出旧值。只有确实要比较前后差异时，才需要 `usePrevious`，例如判断计数是升了还是降了，或用户 id 切换时重置局部状态。

如果只是根据新 props 修正 state，React 文档推荐在渲染期间比较：

```js
const [prevUserId, setPrevUserId] = useState(userId);
if (userId !== prevUserId) {
  setPrevUserId(userId);
  setComment("");
}
```

这次渲染会立刻用新 state 重来，比先画一遍旧评论、再在 effect 里清空更干净。能从 props 直接算出来的值，继续用派生值，不必存旧值再同步。

还有两条边界。渲染期间读写 ref 要克制，官方建议把“保存上一轮”放在 effect 里完成。`getDerivedStateFromProps` 也能根据新 props 调整 state，但它是类组件 API，函数组件用上面的渲染期调整即可。需要“始终拿到最新回调”时，那是另一类问题，可用 ref 保存最新函数，或在支持的版本里用 `useEffectEvent`，和“读取上一轮 props”分开处理。

**例子**

```js
function Trend({ count }) {
  const prevCount = usePrevious(count);
  if (prevCount === undefined) return <p>{count}</p>;
  const dir = count > prevCount ? "上升" : count < prevCount ? "下降" : "持平";
  return <p>{dir}</p>;
}
```

**追问**

- 为什么在渲染里直接 `ref.current = value` 再读取，拿不到上一轮：同一轮渲染里 ref 已经被改成当前值了。要在 effect 里更新，渲染阶段才能读到旧值。
- props 变化后要清空输入，为什么不优先用 effect：effect 会先按旧 state 提交一次，再清空。渲染期间发现 props 变了就更新 state，可以避免多画一次过期界面。

## 71. `useImperativeHandle` 做什么？

**先答**

`useImperativeHandle` 用来自定义父组件通过 ref 拿到的实例能力。默认情况下，ref 挂到 DOM 上会得到真实节点；挂到组件上时，可以只暴露少量命令式方法，例如 `focus`、`scrollIntoView`、`reset`。React 18 及更早版本要配合 `forwardRef`；React 19 起函数组件可以把 `ref` 当作普通 prop 接收。能用 props 和 state 声明式完成的事情，优先不要暴露命令式接口。

**深入**

父组件有时必须调用子组件的某个动作：打开弹窗后聚焦输入框，表单校验失败后滚到第一个错误项，视频组件对外提供 `play`。这些动作发生在具体 DOM 或内部实现上，父组件不该直接摸内部节点。`useImperativeHandle` 让子组件决定“外面能调用什么”：

```jsx
function TextInput({ ref }) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() {
      inputRef.current?.focus();
    },
    clear() {
      if (inputRef.current) inputRef.current.value = "";
    },
  }), []);

  return <input ref={inputRef} />;
}
```

React 19 里，`ref` 作为 prop 传入即可。维护 React 18 项目时，还要写成 `forwardRef(function TextInput(props, ref) { ... })`。

它接收三个参数：传进来的 `ref`，创建句柄的函数，以及依赖数组。依赖变化时会重新生成句柄。句柄里的方法应尽量稳定，避免父组件每次都拿到一套新对象，却又误以为实例能力变了。

使用时守住这些边界：

- 只暴露必要方法，把内部 DOM 结构继续藏起来
- 能改成 `isOpen`、`value` 这类 props 的，继续走声明式
- 不要在渲染期间调用这些方法，放到事件处理或布局 effect 里
- 和 `forwardRef` 或 React 19 的 `ref` prop 一起用，单独拿不到父组件的 ref

`useImperativeHandle` 不会自动把 DOM 节点交给父组件。如果父组件需要的就是内部 `input` 本身，也可以直接把 `ref` 转到那个节点上，不必再包一层自定义句柄。只有在需要隐藏节点、组合多个动作、或对外提供非 DOM API 时，自定义句柄才更合适。

**例子**

```jsx
function Form() {
  const nameRef = useRef(null);

  function handleFocus() {
    if (!nameRef.current) return;
    nameRef.current.focus();
  }

  return (
    <>
      <TextInput ref={nameRef} />
      <button type="button" onClick={handleFocus}>聚焦姓名</button>
    </>
  );
}
```

**追问**

- 什么时候不必用 `useImperativeHandle`：父组件只是要把 ref 指到子组件里的某个 DOM 节点时，直接转发 ref 即可。
- 暴露 `focus` 和把 `autoFocus` 做成 prop，怎么选：能用状态或 props 表达的，优先声明式。只有父组件在某个事件后必须主动调用时，再暴露命令式方法。

## 72. `forwardRef` 解决什么问题？

**先答**

在 React 18 及更早版本里，函数组件默认收不到 `ref`。父组件把 ref 写在自定义组件上时，需要用 `forwardRef` 把第二个参数接下来，再转给内部 DOM 或其他组件。它解决的是封装后的组件仍然能把焦点、测量、滚动这些节点能力交给外面。React 19 起，函数组件可以直接把 `ref` 当作 prop，`forwardRef` 不再是必需写法，官方也说明它将在未来版本废弃。类组件的 ref 指向实例，本来就不走这套函数组件限制。

**深入**

原生标签可以直接接 ref：

```jsx
const inputRef = useRef(null);
<input ref={inputRef} />
```

换成自己的 `Input` 后，React 18 里这样写，ref 到不了内部的 `input`：

```jsx
function Input(props) {
  return <input {...props} />;
}

<Input ref={inputRef} />
```

在 React 18 里，`ref` 是特殊属性，不会出现在函数组件的 `props` 里。`forwardRef` 把它作为第二个参数交给渲染函数：

```jsx
const Input = forwardRef(function Input(props, ref) {
  return <input {...props} ref={ref} />;
});
```

这样父组件就能调用 `inputRef.current.focus()`，封装组件的样式和默认属性也还在。

React 19 的等价写法更直接：

```jsx
function Input({ ref, ...props }) {
  return <input {...props} ref={ref} />;
}
```

面试时要先问清项目版本。老代码、组件库、以及还在维护 React 18 的项目，`forwardRef` 仍然常见。新代码如果已经是 React 19，按 `ref` prop 写即可。无论哪种写法，都可以再配合 `useImperativeHandle`，只向外暴露有限方法。

还有几个容易错的点：

- React 18 里给函数组件传 ref，开发环境会警告；组件要用 `forwardRef` 接住
- React 19 里 ref 会作为 prop 传入，组件需要自己接收并继续转发
- 把 `ref` 继续往下传时，中间每一层封装都要接住
- 业务数据仍走 props 和回调，ref 留给节点和命令式操作
- `forwardRef` 包过的组件，外面用 `memo` 时要注意导出的是包装后的组件

它和回调 ref、`useRef` 是配合关系。`useRef` 负责保存节点，`forwardRef` 或 `ref` prop 负责把这个保存位置传到真正的 DOM 上。

**例子**

```jsx
const FancyInput = forwardRef(function FancyInput({ label, ...props }, ref) {
  return (
    <label>
      {label}
      <input ref={ref} {...props} />
    </label>
  );
});
```

**追问**

- React 19 还要不要学 `forwardRef`：新代码可以直接收 `ref` prop。读旧项目和组件库时，仍会大量见到 `forwardRef`。
- 为什么 React 18 里普通 props 拿不到 ref：当时 `ref` 和 `key` 由 React 自己处理，不会进入函数组件的 `props`。React 19 起 `ref` 会作为 prop 传入，`key` 仍然不会。

## 73. 什么是受控与非受控切换的警告？

**先答**

一个输入框在生命周期里应保持同一种模式：要么一直由 `value` 控制，要么一直由 DOM 自己保存值。如果第一次渲染时 `value` 是 `undefined` 或 `null`，React 会把它当成非受控；后来又传入字符串，就会从非受控切到受控，开发环境给出警告。反过来，先有 `value`，后来变成 `undefined`，也会警告。受控输入的初始值应明确写成空字符串，不要用 `undefined` 表示“还没有值”。

**深入**

React 根据 `value` 是否为 `null` 或 `undefined` 判断模式。受控模式里，显示内容以 `value` 为准，用户输入要靠 `onChange` 写回 state。非受控模式里，初始内容可以来自 `defaultValue`，之后由 DOM 保存。

典型踩坑是接口还没回来：

```jsx
const [name, setName] = useState();

<input value={name} onChange={(e) => setName(e.target.value)} />
```

`useState()` 的初始值是 `undefined`，第一次按非受控处理。请求回来后 `setName("Ada")`，`value` 变成字符串，模式切换，控制台出现警告。改成 `useState("")`，从一开始就是受控，警告消失。

另一种情况是条件渲染写乱了：

```jsx
<input value={ready ? text : undefined} onChange={...} />
```

`ready` 从 false 变成 true 时，同样会切换模式。加载中也要给受控输入一个确定的字符串，或在未就绪时干脆不渲染这个受控输入。

这个警告的意义是：切换模式后，React 无法同时尊重“DOM 里已经有的值”和“新传入的 value”，输入内容和组件状态容易各说各话。修复时检查这些地方：

- state 初始值是不是 `""`，选择框是不是有明确的初始选中值
- 接口字段缺失时，有没有把 `undefined` 直接传给 `value`
- 有没有混用 `value` 和 `defaultValue`
- 从只读展示切到编辑时，有没有突然开始传 `value`

`checkbox`、`select`、`textarea` 同样适用。复选框看的是 `checked`，初始值应是 `true` 或 `false`。文件输入的值不能由 React 写成任意路径，它通常保持非受控。

**例子**

```jsx
const [email, setEmail] = useState("");

<input
  value={email}
  onChange={(e) => setEmail(e.target.value)}
/>
```

即使稍后才从接口填入邮箱，中间也一直是受控输入。

**追问**

- `value={null}` 会怎样：React 同样把它视为非受控。受控输入应传字符串，空值用 `""`。
- 警告出现后功能一定坏了吗：不一定立刻坏，但后续更新可能和 DOM 当前值不一致。应把模式固定下来。

## 74. `defaultValue` 和 `value` 怎么选？

**先答**

`value` 用于受控组件，输入框显示什么由 React state 决定，每次变化都要在 `onChange` 里更新。`defaultValue` 用于非受控组件，只在初次挂载时提供初始值，之后用户输入留在 DOM 里，需要时再用 ref 读取。需要即时校验、联动、格式化或回填时，选 `value`。一次性表单、或只关心提交瞬间的值时，可以选 `defaultValue`。同一个输入上不要把两者当成可以随时切换的开关。

**深入**

受控写法：

```jsx
<input value={name} onChange={(e) => setName(e.target.value)} />
```

state 是唯一来源。你可以随时把输入改成大写、限制长度、根据别的字段禁用提交，也可以在详情返回后把接口数据写进去。代价是每次按键都会走一遍状态更新。

非受控写法：

```jsx
<input defaultValue="Ada" ref={inputRef} />
```

`defaultValue` 只影响第一次挂载。之后再改 `defaultValue`，输入框内容不会跟着变。提交时读 `inputRef.current.value`。这种写法代码更短，联动和即时错误提示更难做。

选择时可以看这几件事：

- 输入过程中就要根据当前值更新别的界面：用 `value`
- 要把外部数据填回表单，并且之后还可能再次回填：用 `value`
- 表单很简单，提交时一次性取值：可以用 `defaultValue`
- 文件选择：通常非受控，用 ref 读 `files`

`textarea` 同样区分 `value` 和 `defaultValue`。`select` 用 `value` 或 `defaultValue` 表示选中项。复选框对应的是 `checked` 和 `defaultChecked`。不要给受控输入再写一个 `defaultValue` 指望它当兜底，初始显示仍由 `value` 决定。

从接口异步回填时，受控表单直接 `setName(data.name)`。非受控表单如果已经挂载，改 `defaultValue` 不会生效，需要改 `key` 让输入框重新挂载，或改用 ref 手动写入。这也是后台编辑页更常选受控的原因。

**例子**

```jsx
// 受控：搜索词要立刻驱动列表
<input value={query} onChange={(e) => setQuery(e.target.value)} />

// 非受控：简单留言，提交时再读
<textarea defaultValue="" ref={messageRef} />
```

**追问**

- 改了 `defaultValue`，输入框为什么没变：它只在挂载时生效。要重置非受控输入，可以换 `key` 重新挂载，或通过 ref 改 DOM 值。
- 受控输入只写了 `value`、没写 `onChange`，会怎样：输入框会变成只读，用户打字看不到变化。

## 75. React 中如何处理表单提交？

**先答**

提交应走 `form` 的 `onSubmit`，并在处理函数里调用 `preventDefault`，避免浏览器按默认行为刷新页面或跳转。这样点击提交按钮和在输入框里按回车，都会进入同一套逻辑。提交前先校验，失败就提示并停止；通过后再发请求。请求期间禁用按钮，防止重复提交。受控表单从 state 取值，非受控表单从 ref 或 `FormData` 取值。

**深入**

基本结构：

```jsx
function ProfileForm() {
  const [name, setName] = useState("");
  const [error, setError] = useState("");
  const [pending, setPending] = useState(false);

  async function handleSubmit(event) {
    event.preventDefault();
    if (!name.trim()) {
      setError("请填写姓名");
      return;
    }

    setPending(true);
    setError("");
    try {
      await saveProfile({ name: name.trim() });
    } catch (err) {
      setError("保存失败，请重试");
    } finally {
      setPending(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      {error ? <p>{error}</p> : null}
      <button type="submit" disabled={pending}>
        {pending ? "保存中…" : "保存"}
      </button>
    </form>
  );
}
```

这样做有几处关键：

- 监听 `submit`，回车和按钮走同一入口
- `preventDefault` 拦住默认导航
- 提交按钮使用 `type="submit"`。表单里的普通按钮要写成 `type="button"`，否则可能误触发提交
- 校验失败时把焦点和错误信息放到对应字段，方便修改
- `pending` 期间禁用提交，避免连点发出多次请求

非受控表单可以在提交时构造 `FormData`：

```js
function handleSubmit(event) {
  event.preventDefault();
  const data = new FormData(event.currentTarget);
  const name = data.get("name");
}
```

字段较多时，React Hook Form 这类库可以减少重渲染，并集中管理校验和提交。React 19 还提供了表单 Action，可以把提交函数交给 `form` 的 `action`，由框架协助处理 pending 状态。无论用哪一种，校验、错误展示、防重复提交这些职责都还在。

前端校验提升体验，服务端仍要再校验一遍。密码、权限、金额这些规则不能只写在页面上。提交成功后，按产品需要清空表单、跳转详情，或保留数据并提示已保存。

**追问**

- 为什么不把提交只绑在按钮的 `onClick` 上：用户在输入框按回车时，浏览器触发表单提交。只听点击会漏掉这条路径。
- 请求失败后表单要不要清空：保留用户已填内容，只展示错误。清空会让人重新输入一遍。

## 76. 防抖搜索在 React 里怎么写？

**先答**

输入框的值要立刻更新，保证打字跟手。真正发请求的关键字用防抖：连续输入时不断推迟，停下来一段时间后再搜。在 React 里，通常用 effect 监听即时关键字，设置定时器，清理函数里取消上一次定时器。请求回来时还要处理竞态，避免旧结果盖住新结果。防抖减少的是请求次数；输入展示和列表渲染是否卡顿，要分开处理。

**深入**

先分清两份值。`query` 是输入框正在显示的内容，每次 `onChange` 都更新。`debouncedQuery` 是防抖后的搜索词，只有它变化时才请求：

```jsx
function SearchBox() {
  const [query, setQuery] = useState("");
  const [debouncedQuery, setDebouncedQuery] = useState("");
  const [results, setResults] = useState([]);
  const [error, setError] = useState(null);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedQuery(query);
    }, 300);
    return () => clearTimeout(timer);
  }, [query]);

  useEffect(() => {
    if (!debouncedQuery) {
      setResults([]);
      return;
    }

    const controller = new AbortController();

    fetch(`/api/search?q=${encodeURIComponent(debouncedQuery)}`, {
      signal: controller.signal,
    })
      .then((res) => res.json())
      .then((data) => {
        setResults(data);
        setError(null);
      })
      .catch((err) => {
        if (err.name !== "AbortError") setError(err);
      });

    return () => controller.abort();
  }, [debouncedQuery]);

  return (
    <>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
      />
      {error ? <p>搜索失败</p> : null}
      <ul>
        {results.map((item) => (
          <li key={item.id}>{item.title}</li>
        ))}
      </ul>
    </>
  );
}
```

第一个 effect 负责防抖：`query` 一变就清掉旧定时器，重新等 300 毫秒。用户停手后，才更新 `debouncedQuery`。第二个 effect 负责请求，并在依赖变化或卸载时中断旧请求。示例假定接口直接返回数组；真实项目按接口结构取字段。

实现时注意这些点：

- 不要防抖输入框自己的 `value`，否则字会延迟出现
- 定时器必须在清理函数里取消，严格模式重跑 effect 时也不会叠多个定时器
- 空关键字要定义清楚：是清空结果，还是展示默认列表
- 防抖之后仍可能出现后发先至，需要 abort 或忽略过期响应
- 也可以用 lodash 的 `debounce`，但要在卸载时 `cancel`，并保证函数引用稳定

`useDeferredValue` 延后的是渲染用的值，适合本地过滤很重的列表。它没有固定毫秒数，也不能直接替代“少发几次请求”的网络防抖。搜索建议如果还要分页、缓存、失败重试，交给请求库会更省事。列表本身很长时，再配合虚拟列表或分页。

**例子**

用户连续输入“rea”“reac”“react”，输入框每次都立刻显示当前文字。只有停顿约 300 毫秒后，才按 `react` 发一次请求。中途切到别的页面时，未完成的定时器和请求都被清掉。

**追问**

- 防抖和节流在搜索里怎么选：搜索更常用防抖，等用户停手再查。滚动加载更多这类连续事件，更常用节流。
- 为什么防抖之后还要处理竞态：停手后发出的请求仍可能比下一次更慢返回。没有竞态处理，旧结果会覆盖新关键字对应的列表。

## 77. React 列表性能差怎么查？

**先答**

先测量，再改代码。用 React DevTools 的 Profiler 看是哪次交互触发了大范围重渲染，用浏览器性能面板看是不是一次挂了太多 DOM。常见原因包括：列表太长却一次渲染全部节点、父组件频繁更新带动整表重绘、行组件收到不稳定的 props、`key` 不稳定导致反复销毁重建，以及每一行都做了昂贵计算。处理顺序通常是缩小渲染范围、稳定 props、分页或虚拟列表，最后才考虑给行组件加 `memo`。

**深入**

列表卡顿可以先分成两类。一类是节点太多：成百上千行同时挂在页面上，布局和绘制本身就贵。另一类是更新太勤：输入一个字、父级一个无关状态变化，整表都重新渲染。两类经常叠在一起。

排查步骤可以固定下来：

1. 打开 Profiler，录一次滚动、输入或筛选
2. 看哪一棵子树耗时长、渲染次数多
3. 确认列表是不是一次渲染了全部数据
4. 检查行组件的 props 是否每次都是新的对象、数组或函数
5. 检查 `key` 是否稳定，有没有用随机值
6. 看行内有没有在渲染时做过滤、排序、格式化大对象

对应的改法：

- 数据很多：分页、无限滚动，或虚拟列表只渲染可视区域附近的行
- 父组件无关状态带动列表：把状态下降，或把列表拆出去
- 行组件确实因为引用变化而重渲染：再给行加 `memo`，并稳定回调
- 行内计算贵：把计算移出渲染，或按行缓存
- 图片和复杂单元格：懒加载、缩小单元格内容

不要一上来给每个节点包 `memo`。父组件每次都传入新的 `style={{}}` 或匿名函数时，`memo` 比较失败，列表照样重渲染。也不要把“用了虚拟列表”当成唯一答案：行组件本身很重、或者一次更新改了所有行的数据时，仍要减少每行的工作量。

开发环境的严格模式会让渲染看起来更多，比较性能时要以接近生产的构建为准。优化完成的标准是：关键交互的渲染次数和耗时下降，滚动和输入保持顺畅。

**例子**

搜索框和一张千行表格放在同一个组件里。每敲一个字，表格全部重渲染。先把输入状态留在搜索框，表格只接收防抖后的结果；行数仍然很大时，再换成虚拟列表。

**追问**

- 为什么先看 Profiler，不先加 `memo`：没有测量时，很难判断瓶颈是节点数量、父级重渲染，还是行内计算。`memo` 只能解决其中一部分。
- 列表用了稳定 `key`，为什么还会整表刷新：父组件每次渲染都会重新执行列表 JSX。行组件没被跳过时，整表仍会跟着渲染。

## 78. 虚拟列表原理是什么？

**先答**

虚拟列表只渲染当前可视区域，以及上下少量缓冲行，其余数据不创建对应 DOM。它根据滚动位置和行高，算出当前该显示哪一段，再用上下占位把滚动条撑到完整列表应有的高度。这样无论数据有一万行还是十万行，页面上的节点数量都大致稳定。行高固定时计算最简单；行高不固定时，要在渲染后测量真实高度并修正位置。它解决的是 DOM 数量，过滤、排序、请求这些成本还要另外处理。

**深入**

普通列表把每一项都渲染出来。虚拟列表维护一个窗口：

1. 读取容器的 `scrollTop` 和可视高度
2. 用行高算出起始下标和结束下标
3. 只渲染这一段，并在前后留几行缓冲，减少快速滚动时的空白
4. 用总高度占位，让滚动条长度和“全部数据都在”时接近
5. 把当前窗口里的行定位到正确的偏移上

固定行高时，起始下标约等于 `scrollTop / itemHeight`。总高度是 `count * itemHeight`。行节点常用绝对定位，`top` 等于 `index * itemHeight`。

动态行高时，先用估计高度算出窗口，行渲染后再测量，把真实高度写入缓存，再修正后续行的偏移。测量必须发生在 DOM 更新之后，常用布局 effect。如果估计值和真实值差太多，滚动时会出现跳动，所以估计值要尽量接近。

实现上还要处理这些细节：

- 缓冲行数太少，快速滚动会闪白；太多，节点数又上去了
- 列表项仍要使用稳定 `key`，窗口移动时才能复用对的行
- 行内如果有输入框、展开状态，状态应放在行数据或上层，避免节点回收后丢失
- 键盘查找、无障碍阅读、锚点跳转，虚拟列表都更难做，必要时提供分页或“跳到某一项”的能力
- 横向虚拟列表、表格固定列，原理相同，只是窗口改成按列或按二维区域计算

常见库有 `react-window`、TanStack Virtual 等。自己实现时，先做固定行高版本，确认滚动、占位、缓冲都正确，再扩展到动态高度。数据量只有几十行时，普通列表更简单，虚拟化的收益很小。

**例子**

容器高度 400 像素，每行 40 像素，大约同时看见 10 行。即使总共有 10000 行，也只渲染当前窗口加上下缓冲，例如二十多行。滚动时替换窗口内容，并更新这些行的偏移。

**追问**

- 虚拟列表为什么还要稳定 `key`：窗口滑动时，React 仍靠 `key` 判断哪些行可以复用。`key` 不稳，行内状态会错位。
- 动态行高为什么容易跳动：初始只能按估计值占位，真实高度测出来后总高度和偏移会修正。估计越准，跳动越小。

## 79. `React.lazy` 失败怎么处理？

**先答**

`React.lazy` 在真正渲染时才去加载组件代码。加载过程由 `Suspense` 显示兜底；加载失败时，Promise 的拒绝原因会抛给最近的错误边界。React 没有内置现成的错误边界组件，需要自己用类组件实现，或使用现成库。懒加载页面通常同时包一层 `Suspense` 和一层错误边界，失败时给出重试或刷新，避免一直停在空白或转圈。React 对同一个 `lazy` 组件只调用一次 `load`，失败结果也会留在这次加载里。只重新渲染往往不会自动再请求。重试需要重新创建懒组件，或直接刷新页面。发布后旧页面去拉已经不存在的分包时，也按失败处理。

**深入**

基本结构：

```jsx
const Settings = lazy(() => import("./Settings"));

<ErrorBoundary fallback={<p>页面加载失败，请刷新重试</p>}>
  <Suspense fallback={<p>加载中…</p>}>
    <Settings />
  </Suspense>
</ErrorBoundary>
```

这里的 `ErrorBoundary` 是项目自己实现的类组件，或来自错误边界库。

`lazy` 的 `load` 函数要返回 Promise，并且模块需要默认导出组件。React 在第一次渲染这个懒组件时才调用 `load`。加载成功后，Promise 和解析出的组件都会被缓存，再次进入同一页面时通常不再重新下载。加载失败时，React 把拒绝原因抛出，由错误边界接住。`Suspense` 只管等待，不管失败。

失败常见来源：

- 网络中断或超时
- 发布后文件名带了新哈希，用户还开着旧页面，旧分包地址 404
- `import()` 路径写错，或目标模块没有默认导出
- 懒组件自己在渲染时抛错，这和加载失败一样，也要靠错误边界

重试不能只把错误状态清掉就结束。React 不会对同一个 `lazy` 再次调用 `load`，失败的 Promise 还会继续把错误抛出来。可行做法包括：整页刷新；在错误边界重置时换一个新的 `lazy(() => import(...))`；或者在 `load` 里自己做有限次数重试，最终仍失败再抛出。路由级失败时，给用户明确的“刷新”入口，通常比静默重试更稳。

还要把懒组件声明在组件外部。如果写在渲染函数里面，每次渲染都会得到新的懒组件，缓存失效，状态也会丢。加载中的 `fallback` 保持轻量。错误边界要能区分“还在加载”和“已经失败”，不要让用户对着转圈却没有任何操作。

**例子**

用户打开设置页时网络断开，`import("./Settings")` 失败。错误边界显示“加载失败”，并提供刷新。网络恢复后刷新页面，重新拉取分包，设置页才能出来。

**追问**

- 只有 `Suspense`、没有错误边界会怎样：加载中能看到兜底。一旦失败，错误会继续向上抛，页面可能直接空白。
- 为什么失败后点“重试”有时没反应：同一个 `lazy` 不会再次调用 `load`。需要重建懒组件，或刷新页面重新加载。

## 80. 环境变量在 React 项目里怎么用？

**先答**

前端项目里的环境变量，通常在构建时被写进打包结果，用来区分接口地址、功能开关、运行模式。不同脚手架的前缀和读取方式不同：Create React App 使用 `REACT_APP_` 前缀和 `process.env`，Vite 使用 `VITE_` 前缀和 `import.meta.env`，Next.js 里要暴露给浏览器的变量使用 `NEXT_PUBLIC_`。只有带约定前缀的变量才会进入客户端代码。密钥、数据库密码不能放进前端环境变量，因为用户打开开发者工具就能看到打包后的值。

**深入**

环境变量解决的是“同一套代码，在开发、测试、生产连不同后端”。常见做法是准备 `.env`、`.env.development`、`.env.production`，由构建工具按当前模式加载。

Vite 项目：

```js
const apiBase = import.meta.env.VITE_API_BASE;
```

Create React App：

```js
const apiBase = process.env.REACT_APP_API_BASE;
```

使用时记住这些规则：

- 变量在构建时替换，改完 `.env` 需要重新启动开发服务或重新打包
- 没有约定前缀的变量，默认不会暴露给浏览器端代码
- `import.meta.env.MODE`、`DEV`、`PROD` 这类值由工具提供，用来区分当前模式
- 不要在客户端代码里读取服务器私密配置
- 不同环境的接口地址可以进前端，真正的鉴权仍靠登录态和服务端校验

前端能读到的环境变量，最终都会出现在 JS 包里。把第三方私钥、管理端 token 写进去，等于公开发布。需要保密的调用应放在自己的后端，由后端再去请求外部服务。

本地开发如果要用代理避开跨域，可以把开发接口指到本地代理路径，生产再换成正式域名。功能开关可以做成环境变量，但开关逻辑仍要写清楚：关闭时界面和请求都要真正停掉。TypeScript 项目里，给 `ImportMetaEnv` 或对应的 `process.env` 补上类型，能避免把变量名写错后得到 `undefined`。

部署时还要确认托管平台上的变量已经配置。只在本地 `.env` 里写了生产地址，CI 构建时如果没注入，线上包仍会带着空值或开发地址。

**例子**

```js
async function fetchUser() {
  const res = await fetch(`${import.meta.env.VITE_API_BASE}/me`);
  return res.json();
}
```

开发环境 `VITE_API_BASE` 指向测试服，生产构建换成正式地址。浏览器里能看到这个地址，这是预期行为。

**追问**

- 为什么改了 `.env` 页面还是旧地址：这些值在启动或构建时注入。开发服务需要重启，生产包需要重新构建。
- 前端环境变量能不能放 API 密钥：面向浏览器的包无法保密。密钥留在服务端，前端只拿短期登录凭证。

## 81. Create React App 有什么局限？

**先答**

Create React App 曾经让人可以几乎零配置启动一个 React 单页应用，内置开发服务器、JSX 编译、基础 lint 和生产构建。它的局限也很清楚：底层长期基于 webpack，项目一大开发和构建容易变慢；配置被封装在 `react-scripts` 里，想改就要 eject 或额外覆盖；它本身不提供路由、数据请求、服务端渲染这些生产应用常见能力。React 官方已在 2025 年 2 月宣布弃用 Create React App，新应用应改用框架，或改用 Vite、Parcel、Rsbuild 这类构建工具。已有项目可以继续维护，但不宜再作为新项目起点。

**深入**

Create React App 解决过真实问题。早期搭 React 项目要自己拼接编译、热更新和 lint，配置成本高。它把这些收成一套默认方案，升级 `react-scripts` 就能跟上一部分工具变化。很多存量后台项目仍然跑在这套脚手架上。

随着应用变复杂，几处局限会越来越明显：

- 开发启动和热更新偏慢，依赖预构建和按需编译不如后来的工具直接
- 想改 webpack、Babel、代理、路径别名时，默认配置不够用
- `eject` 之后配置文件全部暴露，后续升级脚手架变得困难
- 官方模板不包含路由方案，代码分割也要自己接 `React.lazy` 和打包配置
- 不提供服务端渲染、静态生成、按路由拆数据这些能力
- 生产性能优化、包体积分析，往往还要再加一层工具

React 官方弃用说明里写到，Create React App 当时已经没有活跃维护者，并且纯构建工具很难单独覆盖路由、请求、代码分割、加载态和错误处理这些完整问题。官方建议新应用优先使用支持客户端渲染的 React 框架；如果项目约束特殊，或只是想自己搭，再用 Vite、Parcel、Rsbuild。Create React App 进入维护模式，并发布过兼容 React 19 的版本，存量项目不会立刻无法运行。

维护老项目时，先保证能稳定构建和发布。是否迁移，看构建耗时、依赖是否还能升级、以及是否已经不得不大量覆盖默认配置。迁移到 Vite 时，要处理入口 HTML、环境变量前缀、静态资源路径和 Jest 一类测试配置。如果应用本来就需要路由和数据层，也可以评估直接迁到带路由能力的框架。

面试时把两层意思讲清即可：它当年降低了起步成本；现在作为默认脚手架已经过时，局限主要在构建效率、配置封闭，以及缺少完整应用层能力。

**追问**

- 老的 Create React App 项目还能继续用吗：能维护就先维护。它已进入弃用和维持状态，新功能和工具链升级会越来越被动。
- 不用框架、只换构建工具可以吗：可以。官方也给出了迁到 Vite、Parcel、Rsbuild 的路径。需要完整路由和数据方案时，框架会更省事。

## 82. Vite + React 有什么特点？

**先答**

Vite 是面向现代浏览器的前端构建工具。开发阶段利用浏览器原生 ES 模块，按需编译当前用到的文件，所以启动快、热更新快。React 项目通常加上 `@vitejs/plugin-react`，处理 JSX 和 Fast Refresh。生产构建会把代码打包、压缩、拆包，生成可部署的静态资源。环境变量用 `VITE_` 前缀，通过 `import.meta.env` 读取。它负责开发和打包，路由、请求、渲染模式仍要自己选，或交给上层框架。

**深入**

Vite 把开发和生产分成两套策略。开发时，浏览器直接请求源码模块，Vite 按需把 JSX、TypeScript 转成浏览器能执行的代码。改一个组件，通常只让相关模块失效，页面能较快看到结果。依赖包会预先处理，避免每次启动都重新分析整份 `node_modules`。

React 项目的最小组合是：

- `vite` 提供开发服务器和生产构建
- `@vitejs/plugin-react` 处理 React 的 JSX 转换和热更新
- 入口一般是 `index.html` 加上 `src/main.jsx`，由 `createRoot` 挂载应用

和 Create React App 比，Vite 项目里常见的差异有：

- 开发启动更快，大项目体感更明显
- 配置文件是 `vite.config.js`，代理、别名、插件可以直接改
- 环境变量前缀从 `REACT_APP_` 换成 `VITE_`
- 静态资源放在 `public`，或作为模块导入
- 生产环境输出到 `dist`，需要正确配置 `base`，否则部署到子路径时资源会 404

Vite 本身是构建工具。它不内置路由守卫、服务端渲染、数据缓存。单页后台可以在 Vite 上再加 React Router 和请求库。需要 SSR、按路由拆数据、或约定式路由时，通常改用建立在 Vite 或其他打包器之上的框架。

使用时还要注意：开发服务器和生产包的行为并不完全相同，上线前要跑一次生产构建并预览；动态 `import()` 会形成分包，正好配合 `React.lazy`；只在服务端存在的 Node API 不能直接写进浏览器代码。生产打包器的具体实现可能随 Vite 版本演进，面试抓住“开发按需、生产打包”这两点就够。

**例子**

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  server: {
    proxy: {
      "/api": "http://localhost:3000",
    },
  },
});
```

开发时把 `/api` 代理到本地后端，前端代码里继续请求相对路径。

**追问**

- Vite 开发很快，生产是不是也不打包：生产仍会打包、压缩和拆包，目标是更小的请求和更好的缓存。开发阶段的原生模块方式主要用于提速。
- 有了 Vite，还要不要上框架：只做客户端单页、团队愿意自己组路由和请求时，Vite 足够。需要 SSR 或完整应用约定时，再选框架。

## 83. React 项目如何做代码分割？

**先答**

代码分割是把应用拆成按需加载的包，减小首屏体积。React 项目里最常用的是路由懒加载：`React.lazy` 配合动态 `import()`，再用 `Suspense` 显示加载中。图表、编辑器这类重模块可以在真正打开时再拉。第三方库交给打包工具按入口和缓存策略拆包。分割之后还要处理加载失败，避免白屏。

**深入**

单页应用如果把所有页面打进一个 JS 文件，用户打开首页也要下载后台页、图表库和富文本。首屏会明显变慢。代码分割解决的是“这次渲染用不到的代码，先不要下载、先不要解析”。

React 侧的标准写法是：

```jsx
import { lazy, Suspense } from "react";

const OrderPage = lazy(() => import("./pages/OrderPage"));

function App() {
  return (
    <Suspense fallback={<div>加载中...</div>}>
      <OrderPage />
    </Suspense>
  );
}
```

`lazy` 的加载函数必须返回一个 Promise，结果里要有 `default` 导出。页面组件如果是具名导出，要改写成：

```js
const Chart = lazy(() =>
  import("./Chart").then((mod) => ({ default: mod.Chart }))
);
```

`lazy` 组件在代码还没就绪时会挂起。外层必须有 `Suspense`，否则加载过程没有兜底。`lazy()` 应写在组件外面，不要写进渲染函数。写进函数里时，每次渲染都会得到新的懒组件类型，状态会丢，请求也会反复发出。

项目里通常按这几层拆：

1. 路由边界：每个页面一个异步包。用户进哪个路由，就加载哪个页面。
2. 重交互模块：图表、地图、Markdown 编辑器、仅某弹窗用到的向导，等打开时再加载。
3. 大依赖：React、路由、工具库可以单独成包。业务代码更新时，这些库文件还能走浏览器缓存。
4. 条件功能：权限很少打开的报表、仅管理员可见的设置，不要进公共首屏包。

打包工具会根据动态 `import()` 自动切出异步 chunk。Vite 生产构建走 Rollup，Webpack 也支持同样的动态导入。静态 `import` 会进入当前依赖图，页面一加载就带上；只有动态导入才会形成新的分割点。

React Router 也可以在路由配置里写 `lazy`，让路由匹配和代码加载连在一起。无论用哪一种，路由级兜底都建议再配错误边界。异步包 404、发版后旧 chunk 失效、弱网超时，都会让懒加载失败。只写 `Suspense` 的 fallback，失败时仍可能一直转圈或空白。

分割也有成本。每个异步包都有请求、解析和执行开销。很小的工具函数、每个按钮对应的几行代码，不必单独拆。比较稳妥的顺序是：先按路由拆，再把体积大、变更少的依赖拆出去，最后用包分析看首屏和异步包的真实大小。

开发时还可以配合预加载。用户鼠标悬停到某个菜单、或路由即将进入时，提前 `import()` 对应模块，真正点击时等待会更短。预加载要克制，避免把刚省下的首屏流量又提前用掉。

**例子**

按路由拆分时，页面组件保持默认导出，路由表只负责懒加载和兜底：

```jsx
const HomePage = lazy(() => import("./pages/HomePage"));
const OrderPage = lazy(() => import("./pages/OrderPage"));

<Routes>
  <Route
    path="/"
    element={
      <Suspense fallback={<PageSkeleton />}>
        <HomePage />
      </Suspense>
    }
  />
  <Route
    path="/orders"
    element={
      <Suspense fallback={<PageSkeleton />}>
        <OrderPage />
      </Suspense>
    }
  />
</Routes>
```

图表这种重模块，放进打开动作里再加载：

```jsx
const ChartPanel = lazy(() => import("./ChartPanel"));

function ReportCard({ open }) {
  return open ? (
    <Suspense fallback={<div>图表加载中...</div>}>
      <ChartPanel />
    </Suspense>
  ) : null;
}
```

**追问**

- `lazy` 组件为什么要默认导出：`lazy` 读取的是加载结果里的 `default`。具名导出要先 `then` 成 `{ default: Component }`，否则运行时拿不到组件。
- 怎么判断拆得合不合理：看首屏包体积、异步包数量和真实打开时间。包很多但首屏仍然很大，说明公共依赖或首屏路由还没拆干净。

## 84. Next.js 解决了什么？

**先答**

Next.js 是建立在 React 上的应用框架。它把路由、渲染方式、数据获取和构建约定收在一起，减少从零拼装的成本。页面可以按需要选择服务端渲染、静态生成、流式输出或客户端渲染。公开内容页因此更容易做好首屏和 SEO。内部后台如果只需要客户端渲染，也可以继续用更轻的 React 脚手架，不必为了用框架而上 Next.js。

**深入**

只用 React 时，你通常还要自己决定：用哪套路由、首屏 HTML 怎么来、接口数据在哪一层取、图片怎么优化、服务端代码和客户端代码怎么分开。Next.js 把这些做成默认约定，业务代码主要写页面、布局和数据逻辑。

它主要解决这几件事：

- 路由：按文件系统生成路由，布局可以嵌套，加载中和错误页有对应文件约定
- 渲染：同一应用里，不同页面可以采用不同渲染策略
- 数据：服务端组件可以直接在服务端取数，密钥和数据库访问留在服务端
- 首屏：服务端先输出 HTML，用户更快看到内容，爬虫也能抓到主要文本
- 构建：自动代码分割、图片和字体优化、生产打包

当前新项目默认走 App Router。页面放在 `app` 目录，组件默认是服务端组件。需要状态、事件或浏览器 API 时，再把交互部分标成客户端组件。旧项目里还能看到 Pages Router，页面在 `pages` 目录，数据获取常用 `getServerSideProps`、`getStaticProps`。面试时先问清对方用的是哪一套，两套的文件约定和数据写法并不通用。

渲染方式可以按页面性质理解：

- 静态生成：构建时出 HTML，适合文档、营销页，部署后访问快
- 服务端渲染：每次请求在服务器出 HTML，适合内容经常变、又要首屏和 SEO 的页面
- 流式输出：页面可以分块到达，慢查询不必堵住整页
- 客户端渲染：登录后的强交互区域，继续在浏览器里更新

Next.js 并没有取消 React 的规则。组件仍然要保持渲染纯粹，客户端状态仍然用 Hooks，列表仍然要稳定 `key`。它增加的是运行位置：有的组件在服务端执行，有的组件会送到浏览器水合。写代码时要分清这段逻辑跑在哪一边。

选型时也要看到成本。服务端渲染会增加服务器计算、缓存和发布复杂度。组件要能在 Node 环境执行，不能在首屏渲染里随便读 `window`。团队如果只做登录后的管理系统，Vite + React 往往更简单。岗位明确要求 Next.js，或产品需要 SEO、首屏 HTML、服务端取数时，再把它作为主框架更合适。

**追问**

- Next.js 和 React 是什么关系：React 负责组件和渲染模型。Next.js 在这之上提供路由、服务端能力和构建约定。
- App Router 和 Pages Router 能不能按同一套 API 讲：文件位置、数据获取和默认组件类型都不同。回答前先确认项目用的是哪一套。

## 85. 客户端组件和服务端组件直观差别？

**先答**

服务端组件在服务器上执行，可以把取数、拼数据和重计算留在服务端，并且默认不把这份组件代码打进浏览器包。客户端组件带有 `"use client"`，可以在浏览器里用状态、事件和浏览器 API。直观差别是：有没有交互、要不要浏览器能力。需要点击、输入、`useState`、`useEffect` 的，做成客户端组件；只负责展示和取数的，优先留在服务端。

**深入**

先分清两件容易混在一起的事。服务端渲染（SSR）指服务器先出 HTML。服务端组件（Server Components）指某类组件只在服务端运行，渲染结果以一种描述发给客户端。客户端组件仍然可以先在服务端预渲染 HTML，再在浏览器里水合。所以“在服务器上出现过 HTML”并不能说明它是服务端组件。

服务端组件适合做这些事：

- 在服务端直接读数据库、文件系统或内部服务
- 使用密钥、访问令牌等不能进浏览器的信息
- 把大体积的展示依赖留在服务端，减小客户端 JS
- 作为异步组件等待数据，再把结果交给页面

服务端组件不能使用 `useState`、`useReducer`、`useEffect`，也不能绑 `onClick` 这类事件。它没有浏览器里的组件实例生命周期，每次请求或每次服务端重新渲染，都按当前输入重新执行。

客户端组件适合做这些事：

- 输入、弹窗、选项卡、本地筛选
- 读 `window`、`localStorage`、订阅浏览器事件
- 使用绝大多数现有的 React Hooks 和浏览器向的第三方组件

`"use client"` 标记的是模块边界。这个文件以及它引入的、没有再标边界的模块，都会进入客户端包。所以交互组件应尽量收窄：页面外壳继续做服务端组件，只把按钮、表单、图表容器标成客户端组件。

两边如何组合，有固定规则：

- 服务端组件可以渲染客户端组件
- 客户端组件不能直接 `import` 服务端组件
- 服务端组件可以把服务端组件作为 `children` 或其它节点传给客户端组件
- 从服务端传到客户端的 props 必须能序列化。普通函数、类实例、部分复杂对象不能直接当 props 传过去。服务端动作是例外，带 `"use server"` 的函数可以传给客户端组件，供表单提交或事件里调用

数据也按这个边界走。列表数据在服务端取好，把可序列化的结果传给客户端的筛选框。筛选框自己维护输入值，需要再请求时走接口或服务端动作，而不是把数据库客户端传进浏览器。

在 Next.js App Router 里，组件默认是服务端组件。你不写 `"use client"`，就不能在这个文件里用 Hooks 和事件。写上 `"use client"` 之后，这个文件会进入客户端包，体积和可访问的 API 都会变化。

**例子**

```jsx
// app/orders/page.jsx  服务端组件
import { OrderFilters } from "./OrderFilters";

export default async function OrdersPage() {
  const orders = await getOrders();
  return (
    <section>
      <h1>订单</h1>
      <OrderFilters />
      <OrderTable orders={orders} />
    </section>
  );
}
```

```jsx
// app/orders/OrderFilters.jsx  客户端组件
"use client";

import { useState } from "react";

export function OrderFilters() {
  const [keyword, setKeyword] = useState("");
  return (
    <input
      value={keyword}
      onChange={(e) => setKeyword(e.target.value)}
      placeholder="筛选订单"
    />
  );
}
```

页面负责取数和排版。输入框自己持有交互状态。

**追问**

- 客户端组件会不会完全不在服务器执行：不会。框架仍可能先为它生成 HTML，浏览器再水合。差别在于它的代码会进入客户端包，并且可以在浏览器里继续更新。
- 为什么客户端组件不能直接导入服务端组件：服务端组件的执行环境在服务器。客户端包一旦导入它，就会把它以及它的服务端依赖拉进浏览器，这个边界会被破坏。需要组合时，由服务端父组件把服务端节点作为 children 传下去。

## 86. React 中如何做权限控制？

**先答**

前端权限控制分三层：路由能不能进，按钮和菜单要不要出现，接口返回后页面怎么表现。登录态和权限码通常在登录后拉下来，放进 Context 或状态库。没有权限的入口可以隐藏或禁用。真正能不能改数据，必须由后端再校验一次。前端隐藏按钮只改善体验，不能当成安全边界。

**深入**

先把两个概念分开。认证回答“你是谁”，授权回答“你能做什么”。未登录应去登录页。已登录但权限不够，应去无权限页，或留在当前页并提示。这两种失败不要混成同一种跳转。

常见做法可以按粒度来做。

路由级：包一层受保护路由。进入前检查登录态；需要特定角色的页面，再检查权限码。未登录跳转登录页，并带上原来的地址，登录成功后回到原页面。权限不足进入 403 页。路由守卫只能挡住页面入口，挡不住有人直接请求接口。

菜单和按钮级：根据权限码决定入口是否渲染。读权限、写权限、导出权限分开判断。没有权限时，可以不渲染按钮，也可以渲染成禁用并说明原因。后台系统里，菜单通常由后端返回的权限树生成，前端再映射到路由表，避免前端写死一套和后端不一致的可见范围。

组件级：把判断收进自定义 Hook 或小组件，例如 `usePermission("order:export")`、`<Can code="order:export">`。页面里不要到处写 `user.roles.includes(...)`。权限码变更时，只改一处映射。

接口级：列表、详情、提交都以后端结果为准。前端即使画出了按钮，提交仍可能返回 403。这时要提示无权限，并避免把失败当成普通网络错误。页面初始化时如果详情接口返回 403，应走无权限展示，而不是空白页。

状态放置也要清楚。当前用户、角色、权限码属于全局会话信息，适合放 Context 或专门的会话模块。某个弹窗开没开，仍留在页面内部。权限数据变化频率低，适合在登录后拉取，并在退出、切换账号、权限刷新时整体更新。

还有几条容易踩的线：

- 权限码以后端返回为准，前端本地写死的角色表容易和后台配置脱节
- 本地存储里的角色信息可以被改，不能只靠它做最终判断
- 按钮隐藏之后，对应接口仍要鉴权
- 权限数据还没返回时，先显示加载，避免先闪出全部菜单再收起来

**例子**

```jsx
function Can({ code, children }) {
  const permissions = usePermissions();
  if (!permissions.includes(code)) return null;
  return children;
}

function OrderToolbar() {
  return (
    <div>
      <Can code="order:export">
        <button type="button">导出</button>
      </Can>
    </div>
  );
}
```

路由进入时再做一次页面级判断。导出请求发出后，如果后端返回 403，仍然按无权限处理。

**追问**

- 前端已经隐藏了按钮，后端为什么还要鉴权：隐藏只影响界面。任何人都可以自己构造请求，授权必须在服务端完成。
- 权限还在加载时页面怎么处理：先显示骨架或加载中，不要先按“有全部权限”渲染菜单。加载失败时给出重试，避免把失败当成无权限或已登录。

## 87. 登录过期在 React 里怎么统一处理？

**先答**

登录过期应在请求层统一处理，页面只关心业务数据。请求封装发现未认证，就清掉本地会话，通知应用更新登录态，并跳到登录页。多个请求同时过期时，只处理一次跳转，避免连弹多次或反复重定向。刷新令牌如果存在，也放在这一层排队重试，成功后再把原请求发出去。

**深入**

页面各自判断过期，会出现几种乱象：有的页面跳登录，有的页面只弹错误；一个列表页同时发出五个请求，五个 401 把登录页推进历史栈五次；用户正在填表，某个后台轮询过期，表单被直接卸掉却没有提示。统一入口能把这些行为收成一套。

常见流程是：

1. 请求带上访问令牌
2. 响应表示未认证，例如 HTTP 401，或业务码明确表示登录失效
3. 清理内存里的用户信息和本地令牌
4. 把全局登录态设为未登录
5. 跳转登录页，并记下当前地址，登录后回来

HTTP 状态要分清。401 表示当前请求没有有效身份，通常要重新登录。403 表示已经识别出身份，但没有权限，这时应提示无权限，保持登录态。把 403 也当成过期，会让有权限问题的用户被反复踢去登录。

React 应用里，请求层本身拿不到 `navigate`。常见接法有两种：请求模块只负责发事件或调用注入的回调，由根组件里的会话守卫执行跳转和清状态；或者请求模块读取路由实例，但会话清理仍集中在一处。无论哪种，页面组件都不必在每个 `catch` 里写 `navigate("/login")`。

并发过期要加锁：

- 第一个发现过期的请求负责刷新或跳转
- 其它同时失败的请求进入等待队列
- 刷新成功后，队列里的请求带上新令牌重放
- 刷新失败后，队列一起失败，并且只跳转一次登录页

如果系统没有刷新令牌，就不要假装静默续期。直接清会话并跳转，同时给用户一句“登录已过期，请重新登录”。

本地存储和内存状态要一起清。只删 token、不改 React 状态，界面还会显示已登录，后续请求继续失败。只改状态、不删 token，刷新页面后又会带上失效凭证。退出登录和过期处理应走同一套清理函数。

还要注意这些边界：

- 登录接口、刷新接口自己返回失败时，不要再触发“过期跳转”，否则可能循环
- 跳转用 `replace`，避免用户按返回又回到已经失效的页面
- 公开页面的请求即使 401，也未必需要整页踢走，按接口是否要求登录来判断
- 过期发生在表单提交时，先保住用户已填内容或明确提示，再去登录

**例子**

```js
let handlingExpire = false;

function onAuthExpired() {
  if (handlingExpire) return;
  handlingExpire = true;
  clearSession();
  authStore.logout();
  navigate("/login", { replace: true, state: { from: location.pathname } });
}

function onLoginSuccess() {
  handlingExpire = false;
}
```

请求封装里，只有确认是登录失效时才调用 `onAuthExpired`。登录成功后再把锁打开，下一次过期才能重新处理。业务页面继续处理自己的数据错误。

**追问**

- 为什么过期处理不要写在每个页面的请求回调里：页面一多就会漏处理，跳转和清状态也会不一致。请求层统一处理后，页面只处理业务成功和业务失败。
- 多个接口同时 401 怎么办：用锁或队列合并成一次刷新或一次跳转。否则会出现重复提示、重复重定向，以及刷新令牌被打出多次。

## 88. React 项目白屏怎么排查？

**先答**

白屏先分成三类看：HTML 和 JS 根本没跑起来，React 跑起来了但渲染抛错，页面渲染了但被样式或空数据藏住。打开控制台看报错，再看网络面板里文档、JS、CSS 和关键接口是否成功。然后确认根节点在不在、路由有没有匹配、首屏是不是读了空值。按“资源 -> 运行时错误 -> 渲染结果”往下查，比盲目改业务代码更快。

**深入**

排查时先固定环境：是所有人都白屏，还是某个浏览器、某次发版、某个路由才出现。同时打开无痕窗口，排除缓存和插件干扰。

第一步看网络和入口：

- 文档请求是不是 200，返回的是不是预期 HTML
- 打包后的 JS、CSS 路径对不对，有没有 404、MIME 类型错误
- 部署在子路径时，资源前缀和路由 `basename` 是否一致
- 刷新深层路由时，服务器有没有回退到 `index.html`，history 模式尤其常见
- 接口域名、跨域、环境变量指向的地址是否正确

资源没加载到时，React 根本不会执行。这时控制台常见脚本加载失败，页面只剩空白的根节点。

第二步看运行时错误：

- 控制台有没有红色报错，第一处异常通常最有用
- 生产环境有没有 source map，报错能不能还原到源码
- 是不是读了 `undefined` 的属性，例如接口还没回来就写 `data.list.map`
- 是不是路由组件导出方式不对，懒加载结果缺少默认导出
- 错误边界有没有接住渲染错误，降级 UI 是不是被写成了空节点

开发环境的报错覆盖层很明显。生产环境如果既没有错误边界，也没有监控，白屏时控制台可能只留下压缩后的堆栈，需要结合发布版本一起看。

第三步看“其实渲染了，但看起来是白的”：

- 根节点高度为 0，或者内容颜色和背景相同
- 全局样式把 `body` 设成透明，页面容器没有背景
- 权限或开关把主要内容渲染成了 `null`，又没有空状态
- 路由没有命中任何页面，也没有 404 页
- 水合失败后局部被清掉，首屏和客户端第一次渲染不一致
- 懒加载一直停在 fallback，或者 fallback 本身就是空白

React 应用还有一些特有检查点。`createRoot` 的容器 id 要和 HTML 里的节点一致。路由切换后白屏，优先看新页面组件有没有在渲染阶段抛错。只有登录后白屏，优先看用户信息接口和权限初始化。只有生产白屏、本地正常，优先看环境变量、资源路径和接口地址。

比较稳的修复顺序是：先让页面至少能显示错误或加载中，再修根因。路由级错误边界、懒加载失败重试、接口失败提示，都能避免“什么信息都没有的白屏”。修复后用同一条路径再走一遍：直接打开地址、刷新、从其它页跳转进来。

**追问**

- 本地正常、上线白屏，优先查什么：资源路径、`publicPath` 或 `base`、路由回退、生产环境变量，以及构建后 chunk 是否完整上传。
- 白屏时控制台没有报错怎么办：看网络是否有失败请求，检查根节点里有没有 DOM，再查 CSS 是否把内容藏住，以及路由是否渲染了空节点。

## 89. 为什么 useEffect 里的异步函数不能直接写成 async？

**先答**

`useEffect` 的回调要么不返回值，要么返回一个清理函数。`async` 函数一定会返回 Promise。React 拿到的就不是清理函数，清理逻辑接不上。正确写法是在 effect 里再定义异步函数并调用它，清理函数仍然由 effect 同步返回。请求类副作用还要处理组件卸载和依赖变化后的过期结果。

**深入**

`useEffect` 用来把组件和外部系统同步起来。React 对回调的约定很明确：

- 返回 `undefined`：这次副作用没有清理
- 返回一个函数：依赖变化或卸载时，React 调用这个函数做清理
- 返回其它值：不符合约定

`async function` 在调用后立刻返回 Promise。即使函数体最后 `return () => {}`，调用方拿到的也是 Promise，原来的清理函数包在 Promise 的结果里，React 不会去等待再取出来。于是订阅取消、定时器清除、请求中断这些清理都不会执行。

错误写法：

```js
useEffect(async () => {
  const res = await fetch(`/api/users/${userId}`);
  const data = await res.json();
  setUser(data);
  return () => {};
}, [userId]);
```

这段代码还有第二个问题：依赖很快变化时，旧请求可能后回来，把新页面的数据盖掉。

正确写法是把异步过程留在内部，把清理留在 effect 这一层：

```js
useEffect(() => {
  let ignore = false;

  async function load() {
    try {
      const res = await fetch(`/api/users/${userId}`);
      const data = await res.json();
      if (!ignore) setUser(data);
    } catch (err) {
      if (!ignore) setError(err);
    }
  }

  load();

  return () => {
    ignore = true;
  };
}, [userId]);
```

`userId` 变化或组件卸载时，清理函数先执行，旧请求回来后不再 `setUser`。如果请求支持取消，清理时还可以 `abort()`。

开发环境的严格模式会让 effect 挂载、清理、再挂载。异步函数如果写在 effect 外层，缺少清理的问题会更容易暴露：同一次进入页面可能发出两次请求，旧结果也可能在清理后继续回写。生产环境每个真实挂载周期仍按一次来跑，前提是清理和忽略过期结果写对了。

还有两个相关点。effect 回调如果真的返回了 Promise，开发环境可能给出警告，提醒你清理函数无效。另外，数据获取并不只能写在 effect 里。框架的服务端取数、React Query 这类缓存库，都能减少手写异步 effect。一旦自己写，就要同时处理：异步调用方式、依赖数组、清理和竞态。

**例子**

需要真正取消请求时，把 `AbortController` 和内部异步函数放在一起：

```js
useEffect(() => {
  const controller = new AbortController();

  async function load() {
    try {
      const res = await fetch(`/api/users/${userId}`, {
        signal: controller.signal,
      });
      const data = await res.json();
      if (!controller.signal.aborted) setUser(data);
    } catch (err) {
      if (err.name !== "AbortError") setError(err);
    }
  }

  load();
  return () => controller.abort();
}, [userId]);
```

**追问**

- 在 effect 里先定义 `async` 函数再调用，为什么就可以：effect 本身仍然同步返回清理函数。异步过程发生在内部函数里，React 不需要把它的返回值当成清理函数。
- 已经忽略过期结果，还要不要处理加载失败：要。失败时更新错误状态，并确认这次失败仍属于当前依赖。取消请求产生的 `AbortError` 通常直接忽略，避免把正常中断显示成业务错误。

## 90. React 和 TypeScript 配合要注意什么？

**先答**

组件对外的 props 就是合同，字段、可选性和回调参数都要写清。事件用 React 的事件类型，DOM ref 标出具体元素。`useState` 初始值是 `null` 或空数组时，补上泛型。第三方库优先用官方类型。项目里尽量少用 `any`，类型对不上时先收窄，再交给组件渲染。

**深入**

TypeScript 在 React 项目里的价值，是把组件边界和数据边界提前暴露出来。页面能编译通过，并不等于运行时一定有数据；但 props 传错、事件对象用错、可空数据没判断，很多都能在编译期拦住。

组件 props 建议单独声明，再用函数参数接收：

```tsx
type UserCardProps = {
  id: string;
  name: string;
  age?: number;
  onSelect: (id: string) => void;
};

function UserCard({ id, name, age, onSelect }: UserCardProps) {
  return (
    <button type="button" onClick={() => onSelect(id)}>
      {name}
      {age != null ? `（${age}）` : null}
    </button>
  );
}
```

`children` 需要显式写进 props，类型常用 `React.ReactNode`。不要默认 `React.FC` 会帮你处理所有情况。显式函数签名对泛型组件、默认值和重构都更直接。

Hooks 上常见这些写法：

- `useState<User | null>(null)`：初始还没有用户
- `useState<User[]>([])`：空数组如果没有泛型，后面很难放进带类型的元素
- `useRef<HTMLInputElement>(null)`：给 DOM 节点用，读取前判断 `ref.current`
- `useRef<number | null>(null)`：保存定时器 id 这类可变值
- `useReducer`：把 state 和 action 做成判别联合，避免 action 字段对不上

事件类型按元素选。输入框变化用 `React.ChangeEvent<HTMLInputElement>`，表单提交用 `React.FormEvent<HTMLFormElement>`，按钮点击用 `React.MouseEvent<HTMLButtonElement>`。这些类型能提示 `currentTarget` 上真实存在的字段。

可空数据要在渲染前收窄。接口回来之前，`user` 可能是 `null`。先判断再读 `user.name`。列表数据先确认是数组，再 `map`。TypeScript 不能替代运行时校验，后端字段缺失时，边界处仍要做基本判断。

列表组件、表格组件很适合泛型。行数据类型由调用方传入，组件内部只约束“至少有 id”这类公共字段：

```tsx
type ListProps<T extends { id: string }> = {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
};
```

其它实践包括：

- 第三方组件用维护中的官方类型，避免自己复制一份过期声明
- CSS Modules 打开类型提示，减少类名写错
- 路径别名在 `tsconfig` 和打包工具里同时配置
- 不要用类型断言掩盖真实的空值问题
- 环境变量在类型里声明，避免把 `string | undefined` 直接当确定值用

升级 `@types/react` 时，要跟着 React 大版本走。事件、ref、`children` 的类型在大版本之间可能调整。编译报错先看类型包版本，再改业务代码。

**追问**

- `useState` 什么时候必须写泛型：初始值推不出后续完整类型时，例如 `null`、空数组、空对象。初始值已经是完整对象时，通常可以靠推断。
- 为什么不建议到处写 `as`：断言会让编译器停止检查。字段为空、类型不符的问题会留到运行时，页面上才暴露。

## 91. 什么是 React 的最佳实践一句话？

**先答**

状态放在真正需要它的位置，渲染保持纯粹，副作用可以清理、可以重跑，性能优化放在测量之后。

**深入**

这句话覆盖了 React 里最常见的四类问题：数据流混乱、渲染里藏副作用、effect 不能重跑、以及没有依据的性能优化。面试时先把这一句说完整，再按项目经验展开。

状态放对位置，意思是：

- 只服务一个组件的开关、输入值，留在组件内部
- 多个子组件要一起用的数据，提升到最近的共同父组件
- 主题、语言、当前用户这类跨层信息，再用 Context
- 接口列表和详情交给服务端状态工具，弹窗开关留在客户端状态里

状态放得太高，无关组件会被带着渲染，排查时也很难看出是谁改了数据。状态放得太低，兄弟组件又会各存一份，出现不同步。

渲染保持纯粹，意思是组件函数只根据当前 `props` 和 `state` 计算界面。请求、订阅、改 DOM、写本地存储，都放到事件处理或 effect 里。并发渲染下，渲染函数可能执行多次，也可能被中断后重来。渲染里一旦夹带副作用，结果就会不稳定。

副作用可清理、可重跑，意思是：effect 建立的订阅、定时器、请求，都要能撤销。依赖变了先清理再按新依赖执行，卸载时也清理。开发环境的严格模式会故意重跑 effect，用来检查你有没有把“只做一次”的假设写进副作用。请求还要忽略过期结果，避免旧数据覆盖新页面。

性能先测量，意思是先用 Profiler 看谁在重复渲染、首屏包是不是过大、长列表是不是一次挂了太多节点。确认问题后，再做状态下沉、组件拆分、懒加载、虚拟列表。`memo`、`useMemo`、`useCallback` 只留给确实需要稳定引用或昂贵计算的地方。没有测量就到处加缓存，代码更难读，收益也常常接近零。

把这四句话落到日常改动上，就是：新增一个状态前先问它属于谁；写组件时只描述当前界面；写 effect 时同时写出清理；准备优化前先拿出渲染次数或包体积的证据。

**追问**

- 这四句话里最容易被忽略的是哪一句：副作用可重跑。很多人按“挂载时请求一次”来写 effect，依赖一变或严格模式一检查，就会重复请求或写回旧数据。
- 最佳实践会不会等于必须上某个状态库：不会。先把状态归属和数据流理清。跨页面、更新来源很多时，再引入专门的状态库。

## 92. React 和 Vue、Angular 的核心差异是什么？

**先答**

React 更接近视图库，用 JSX 描述界面，更新靠比较和调度，路由、状态、请求通常按项目组合生态。Vue 是渐进式框架，模板和单文件组件更接近传统前端，官方也提供路由和状态方案，上手路径更完整。Angular 是完整框架，TypeScript、依赖注入、路由和表单约定更重，适合需要统一规范的大型团队。选型主要看团队熟悉度、项目规模和已有代码，框架名字本身决定不了交付质量。

**深入**

三者都能做组件化单页应用，核心差异在编程模型和配套完整度。

React 的特点：

- 界面用 JavaScript 写，JSX 是主流写法
- 数据单向流动，状态更新后重新执行组件函数，再协调到 DOM
- Hooks 负责状态和副作用，逻辑复用靠普通函数
- 官方聚焦渲染，路由常用 React Router，全局状态按需选择
- 并发特性、服务端组件等能力，通常要配合支持它们的框架才能完整落地

Vue 的特点：

- 单文件组件把模板、脚本和样式放在一起
- 模板语法对做过 HTML 的人更直观，也可以使用 JSX
- 响应式系统会追踪依赖，数据变了再精确更新用到它的地方
- Vue 3 的 Composition API 按功能组织逻辑，和 Hooks 的目标接近，但组件 `setup` 的执行模型和 React 函数组件每次渲染都执行并不相同
- 官方配套里常见 Vue Router 和 Pinia，项目初期要自己拼的部分更少

Angular 的特点：

- 默认使用 TypeScript，工程结构和依赖注入从一开始就在
- 模板、模块或独立组件、服务、路由、表单都有官方方案
- 变更检测和 RxJS 在老项目里很常见，新版本已经提供 Signals
- 约定多，个人随意发挥的空间更小，多人协作时边界更清楚
- 学习和包体积成本通常更高，小页面用它会显得重

从更新机制看，React 的思路是状态变了就重新渲染这棵子树，再用协调找出 DOM 差异。Vue 会在编译和响应式追踪的帮助下，把更新范围收得更窄。Angular 传统上依赖变更检测跑过组件树，Signals 则让更新可以更精确。面试时讲清“React 偏运行时重新渲染，Vue 偏响应式追踪，Angular 偏完整框架和约定”就够用，不必把内部实现讲成源码课。

从团队协作看：

- 已有大量 React 代码、招聘也以 React 为主，继续用 React 的迁移成本最低
- 团队前端基础偏模板和选项式写法，Vue 的学习曲线通常更平
- 需要强规范、长周期、多人同时维护的中后台或大型前端，Angular 的完整约定有价值

同一业务也可以混用生态，但一个应用的主框架应保持单一。跨框架比较时，把“会不会写某个 API”放到后面，先讲数据怎么流、组件怎么拆、官方管到哪一层。

**追问**

- React 为什么常被说成库：它核心解决组件和渲染。路由、状态管理、数据请求经常由社区库补齐，组合自由，也要求团队自己定规范。
- Vue 的 Composition API 是不是就等于 Hooks：两者都把逻辑按功能收拢。Vue 的组合函数通常在 `setup` 里执行一次并建立响应式依赖；React 函数组件每次渲染都会重新执行，Hooks 靠调用顺序对应状态。写法和心智模型要分开讲。

## 93. 为什么类组件构造函数里常写 super(props)？

**先答**

类组件如果自己写了构造函数，就必须先调用 `super(props)`。`super` 会执行父类 `React.Component` 的构造过程，之后才能在构造函数里使用 `this`。把 `props` 传进去，是为了在构造函数内部也能读到 `this.props`。如果只写 `super()` 不传 `props`，构造函数里的 `this.props` 会是 `undefined`。现在很多类组件用类字段初始化状态和方法，可以不写构造函数。

**深入**

ES6 的派生类有一条硬规则：构造函数里访问 `this` 之前，必须先 `super()`。React 类组件继承自 `React.Component`，所以只要你声明了 `constructor`，第一句就应是 `super(props)`。漏写 `super`，构造函数执行时会直接报错。

React 文档还单独要求把 `props` 传给 `super`。原因是：在构造函数执行期间，`this.props` 是否可用，取决于你有没有把 `props` 交给父类。常见错误是：

```jsx
constructor(props) {
  super();
  console.log(this.props); // 这里是 undefined
  this.state = { name: props.name };
}
```

`this.props` 在构造函数里是 `undefined`，继续读它的字段就会出错。构造函数结束后，React 仍会把 props 赋给实例，所以 `render`、生命周期里往往还能读到 `this.props`。这个差异很隐蔽：页面大部分时候正常，只有构造函数里用到 props 时才坏。

正确写法：

```jsx
constructor(props) {
  super(props);
  this.state = { name: props.name };
  this.handleClick = this.handleClick.bind(this);
}
```

构造函数在类组件里通常只做两件事：根据 props 初始化 `state`，以及绑定事件方法。状态初始值如果写成类字段 `state = { count: 0 }`，方法如果写成箭头函数类字段，构造函数就可以省略。省略之后，React 会替你完成实例初始化，也就不必再手写 `super(props)`。

还有几条配套规则：

- 构造函数里不要调用 `this.setState`，初始状态直接赋给 `this.state`
- 不要把 props 复制进 state 后就再也不更新。props 变了，这份拷贝不会自动跟着变
- 需要根据 props 派生状态时，优先在渲染里计算；确实要存一份时，也要处理后续 props 变化
- 函数组件没有构造函数，也没有 `super(props)` 这个问题

维护老代码时，看到 `constructor` 先检查三件事：有没有 `super(props)`，有没有在构造函数里读 `this.props`，事件方法有没有绑定 `this`。新功能优先用函数组件，这些构造细节就不会再成为日常负担。

**追问**

- 只写 `super()` 不写 `super(props)`，页面为什么有时还能跑：构造函数结束后，React 仍会设置实例上的 props。出问题的是构造函数内部读取 `this.props` 的代码。
- 现在还要不要手写构造函数：状态和方法能用类字段表达时，可以不写。一旦写了构造函数，就必须调用 `super(props)`。

## 94. 类组件事件里 this 为什么会丢失？如何处理？

**先答**

类组件的普通方法不会自动绑定实例。把 `this.handleClick` 当作事件回调传出去之后，调用时的 `this` 就不再指向组件实例。严格模式下它通常是 `undefined`，再读 `this.setState` 就会报错。处理办法是在构造函数里 `bind`，或者把方法写成箭头函数类字段。函数组件没有这层 `this` 问题，事件处理函数通过闭包读取当前渲染的 props 和 state。

**深入**

这是 JavaScript 的 `this` 规则，叠加上 React 的事件调用方式。类的方法默认挂在原型上。下面两种写法并不等价：

```js
obj.handleClick(); // this 指向 obj
const fn = obj.handleClick;
fn(); // this 丢失
```

React 拿到的正是后者：你把方法引用交给 `onClick`，点击时由事件系统去调用这个函数，调用时不会自动带上组件实例。于是方法里的 `this` 丢失。

典型报错是点击后无法读取 `setState`。有的旧环境在非严格模式下，`this` 可能落到全局对象，表现成静默失败或改到错误的对象上，更难查。

三种常见处理方式。

第一种，在构造函数里绑定：

```jsx
constructor(props) {
  super(props);
  this.handleClick = this.handleClick.bind(this);
}

handleClick() {
  this.setState({ open: true });
}

render() {
  return <button onClick={this.handleClick}>打开</button>;
}
```

绑定后的函数引用在构造时确定，传给子组件时引用稳定，适合配合 `PureComponent`。

第二种，方法写成箭头函数类字段：

```jsx
handleClick = () => {
  this.setState({ open: true });
};
```

箭头函数的 `this` 来自定义时的实例，不依赖调用方式。这是现在维护类组件时更常见的写法。

第三种，在 JSX 里包一层箭头函数：

```jsx
<button onClick={() => this.handleClick()}>打开</button>
```

这样能保证调用时 `this` 正确，但每次渲染都会生成新函数。如果子组件靠引用相等来避免更新，这个新函数会让优化失效。它也容易在行内逻辑变复杂后难以阅读。需要传参时，可以写成 `() => this.handleClick(id)`，同时评估子组件是否在做浅比较。

不推荐在 `render` 里写 `this.handleClick.bind(this)`。这也是每次渲染新建函数，效果和行内箭头函数类似。

函数组件里，事件处理函数直接读当前这次渲染的状态：

```jsx
function Toggle() {
  const [open, setOpen] = useState(false);
  return <button onClick={() => setOpen(true)}>打开</button>;
}
```

这里没有实例 `this`，也就没有绑定问题。闭包读到的是这一次渲染的值，下一次渲染会得到新的处理函数和新的状态。

维护类组件时，看到点击无响应或 `Cannot read properties of undefined`，先查方法有没有绑定。新代码优先函数组件，从源头避开这类问题。

**追问**

- 为什么构造函数里 bind 一次就够：绑定后的函数成为实例上的稳定方法，之后每次渲染传出去的都是同一个引用。
- 函数组件会不会也读到旧状态：会，如果回调拿到的是某次渲染的闭包，又被长期保存下来。这和类组件的 `this` 丢失是两类问题。类组件丢的是实例，函数组件要小心的是闭包里的旧值。

## 95. setState 的第二个参数回调有什么用？

**先答**

类组件的 `setState` 可以接收第二个参数，它会在这次状态更新完成、组件重新渲染并且 DOM 提交之后执行。适合在更新后立刻读取最新布局，例如量高度、滚到新节点、让输入框获得焦点。它针对的是这一次 `setState`，范围比 `componentDidUpdate` 更窄。函数组件的 `useState` 没有这个回调，更新后的 DOM 读取通常放到 `useLayoutEffect` 或 `useEffect`。

**深入**

`setState` 的完整形态是：

```js
this.setState(updater, callback);
```

第一个参数可以是对象，也可以是根据旧状态计算新状态的函数。第二个参数是可选回调。React 会先合并这次更新，触发重新渲染，把变更提交到 DOM，然后再调用 `callback`。所以在回调里读 `this.state`，拿到的是更新后的值；读相关 DOM 尺寸，拿到的也是这次更新后的布局。

一个典型场景是列表追加一项后滚到底部：

```jsx
this.setState(
  (prev) => ({ items: prev.items.concat(nextItem) }),
  () => {
    this.listRef.current.scrollTop = this.listRef.current.scrollHeight;
  }
);
```

如果把滚动写在 `setState` 后面紧接着执行，DOM 往往还是旧的，滚动位置会对不上。

它和 `componentDidUpdate` 的分工是：

- `setState` 回调：只在这一次更新完成后执行，适合“我刚改了这个状态，接着做一件依赖新 DOM 的事”
- `componentDidUpdate`：只要组件完成更新就会执行，适合根据 `prevProps`、`prevState` 判断要不要同步外部系统

回调里可以再次 `setState`，但这会再触发一轮更新。能在同一次更新里算完的新状态，应直接写进第一个参数，避免连环更新。

React 18 之后，更多场景会自动批处理。多个 `setState` 可能合并成一次渲染。每个 `setState` 自己的回调仍会在这次更新落地后执行；如果业务依赖“每次 setState 都立刻单独渲染”，这个假设在新根 API 下不再成立。需要立刻同步刷新 DOM 的少数测量场景，可以用 `flushSync`，它会强制同步提交，成本高，只留给确有必要的地方。

函数组件里对应关系是：

- 更新后读 DOM、改滚动位置：`useLayoutEffect`，它在绘制前执行，能减少闪烁
- 更新后发请求、打日志：`useEffect`
- 必须在同一次事件里同步读到新 DOM：少数情况用 `flushSync`

不要把 `setState` 回调理解成“异步请求完成回调”。它只保证 React 状态和 DOM 已经按这次更新提交，不负责等待网络。

**例子**

```jsx
class SearchBox extends React.Component {
  state = { editing: false };
  inputRef = React.createRef();

  openAndFocus = () => {
    this.setState({ editing: true }, () => {
      this.inputRef.current.focus();
    });
  };

  render() {
    return this.state.editing ? (
      <input ref={this.inputRef} />
    ) : (
      <button type="button" onClick={this.openAndFocus}>
        编辑
      </button>
    );
  }
}
```

输入框要等 `editing` 变成 `true` 并提交到 DOM 之后才存在，所以聚焦放在 `setState` 回调里。

**追问**

- 为什么 `setState` 后面立刻读 DOM 可能还是旧的：状态更新默认是调度执行的，当前函数结束前，React 未必已经完成这次渲染和提交。
- 函数组件为什么没有同样的第二个参数：`useState` 的更新函数只负责登记新状态。更新后的副作用由 effect 表达，布局相关的放 `useLayoutEffect`，普通副作用放 `useEffect`。

## 96. forceUpdate 适合什么场景？有什么风险？

**先答**

`forceUpdate` 会让当前类组件跳过 `shouldComponentUpdate`，强制再走一遍渲染和提交。它适合 React 感知不到的外部可变数据已经变化、又必须立刻反映到界面的少数场景。风险是绕开了正常的 props 和 state 更新路径，问题更难追踪，也容易把本该建模成状态的数据藏起来。新代码应优先让数据进入 React 能看见的状态流。

**深入**

类组件默认在 props 或 state 变化时重新渲染。`forceUpdate` 的意思是：即使这两者的引用和内容看起来都没变，也请再渲染一次。

```js
this.forceUpdate(callback);
```

可选回调会在这次强制更新提交后执行，用法接近 `setState` 的第二个参数。调用后，`render` 会执行，`shouldComponentUpdate` 会被跳过，子组件仍按正常规则决定要不要更新。

它存在的历史原因是：有些数据放在 React 体系之外，例如：

- 某个第三方控件自己改了内部值，没有通过 React 回调通知
- 老代码直接改了实例字段 `this.xxx`，界面却依赖这个字段
- 外部缓存对象被原地修改，引用没有变

这些情况下，React 不知道该更新，`forceUpdate` 能把界面强行拉到最新。它是补救手段，说明数据源和渲染之间缺了一座桥。

风险主要有这些：

- 数据流断开：别人看组件时，找不到是谁触发了更新
- 掩盖原地修改：可变对象被直接改掉后，靠强制刷新续命，后续更难改回不可变更新
- 性能不可控：本可跳过的渲染被强制执行，父组件如果频繁调用，子树成本会上去
- 和纯组件预期冲突：`PureComponent`、`memo` 依赖 props 和 state 的比较，外部强刷会打乱“数据没变就不渲染”的判断
- 测试和调试变难：DevTools 里看不到一次正常的 state 变更，只能看到组件又渲染了一次

更稳妥的替代方式：

- 把界面依赖的值放进 `state` 或 `props`
- 外部存储用订阅模型，变化时通过回调 `setState`
- 函数组件对接外部 store 时，用 `useSyncExternalStore`，让 React 按订阅结果更新
- 第三方控件通过事件把新值交回 React，再由状态驱动界面

函数组件没有 `this.forceUpdate`。用空状态加一、或 `useReducer` 制造一次无意义更新，本质上仍是在模拟强制刷新，问题一样存在。只有当你明确知道外部源变了，并且暂时无法把它收进状态时，才把强制更新当作过渡方案，同时记下后续要改成订阅。

**追问**

- `forceUpdate` 会不会让子组件也一定更新：当前组件会重新渲染。子组件如果是 `PureComponent` 或 `memo`，并且 props 浅比较没变，仍然可能跳过。
- 外部数据变了，正确接法是什么：订阅它的变化，在回调里更新 React 状态。界面继续只根据 props 和 state 渲染。

## 97. PureComponent 和 shouldComponentUpdate 怎么配合性能优化？

**先答**

`PureComponent` 会用浅比较决定这次要不要渲染：props 和 state 的每个字段都按引用或值比较，全部没变就跳过。`shouldComponentUpdate` 让你自己写比较规则，返回 `false` 表示跳过这次更新。两者都适合渲染成本高、并且经常被父组件带着更新的类组件。父级如果每次都传入新对象、新数组或新函数，浅比较会失败；如果直接改了深层数据却保持原引用，浅比较又可能错误地跳过更新。

**深入**

普通类组件只要父组件渲染，自己通常也会跟着渲染。`PureComponent` 在更新前插入一次浅比较，相当于自动实现了：

```js
shouldComponentUpdate(nextProps, nextState) {
  return !shallowEqual(this.props, nextProps) || !shallowEqual(this.state, nextState);
}
```

浅比较只看第一层。数字、字符串、布尔值比的是值；对象、数组、函数比的是引用。`this.props.user === nextProps.user` 为真时，才认为 `user` 没变。

`shouldComponentUpdate(nextProps, nextState)` 的返回值含义是：

- `true`：继续渲染
- `false`：跳过这次渲染，界面保持原样

它可以做比浅比较更细的判断，例如只关心 `id` 和 `status`。比较函数必须保持纯粹，里面不要 `setState`，也不要发请求。漏比一个会影响界面的字段，页面就会停在旧数据上，这类 bug 很难从 UI 上立刻看出来。

配合时注意这些规则：

- 继承 `PureComponent` 后又自己实现 `shouldComponentUpdate`，以你写的方法为准，默认浅比较不再生效
- 已经手写了可靠的 `shouldComponentUpdate`，就不必再叠一层 `PureComponent`
- 比较成本和渲染成本要放在一起看。组件本身很轻时，省下的渲染可能还不如比较花费的时间
- 子树里如果还有普通组件，父级跳过渲染后，子树也会一起跳过。这是它能省事的原因

浅比较失效的常见原因：

- 父组件每次渲染都写 `style={{ margin: 8 }}`、`onClick={() => ...}`、`items={list.filter(...)}`
- 把新的 `children` 元素每次都传进去，`children` 也是 props 的一部分
- 在 React 18 里，`PureComponent` 的浅比较只看 props 和 state。类组件通过 `contextType` 读取 Context 时，如果只有 Context 变了，更新可能被跳过。React 19 对这个问题做了修正，Context 变化会推动消费它的类组件更新。维护时更稳妥的做法是把 Context 值作为 props 传入，或改用函数组件配合 `useContext`

浅比较漏更新的常见原因：

- 直接 `this.state.list.push(item)`，再 `setState({ list: this.state.list })`，引用没变
- 父组件原地修改对象字段，再把同一个对象传下来
- 深层字段变了，但外层引用保持不变，而你又只做了浅比较

所以优化顺序通常是：

1. 先保证状态不可变更新，每次变化都产生新引用
2. 把无关状态留在真正需要它的组件里
3. 再给渲染昂贵的展示组件加上 `PureComponent` 或 `memo`
4. 传给这些组件的回调和对象，保持引用稳定
5. 只有浅比较不够、并且你能列出全部相关字段时，才手写 `shouldComponentUpdate`

函数组件对应的是 `memo`。`memo` 默认也是浅比较 props，自定义比较函数返回 `true` 表示 props 相等、跳过渲染，这和 `shouldComponentUpdate` 的返回值含义相反。维护老项目时，这两套返回值不要记混。`memo` 挡不住组件内部的 `useContext` 更新：Context 值变了，消费它的函数组件仍会重新渲染。

**例子**

```jsx
class UserRow extends React.PureComponent {
  render() {
    const { user, onSelect } = this.props;
    return (
      <button type="button" onClick={() => onSelect(user.id)}>
        {user.name}
      </button>
    );
  }
}
```

父组件应传入稳定的 `user` 引用和稳定的 `onSelect`。如果父组件每次都写 `onSelect={(id) => ...}`，`PureComponent` 每次都会认为 props 变了。

**追问**

- `PureComponent` 为什么有时界面不更新：浅比较发现引用没变就跳过了渲染。深层数据如果被原地改掉，界面就会停在旧结果上。
- 什么时候该手写 `shouldComponentUpdate`：浅比较会误判，并且你能明确列出影响渲染的字段。比较逻辑要简单，漏字段的风险高于多渲染一次。

## 98. React 里常见的 CSS 方案有哪些？

**先答**

常见方案有全局 CSS、CSS Modules、工具类方案如 Tailwind、CSS-in-JS，以及行内样式。全局 CSS 适合重置和主题变量，组件样式更适合局部作用域。一个项目最好选定一种主方案，组件库、主题色和动态样式都按这套约定走。方案本身解决的是作用域、复用和维护成本，页面性能仍然取决于选择器复杂度和样式体积。

**深入**

React 不绑定某一种样式写法。组件只负责把 `className` 或 `style` 交给 DOM，具体用哪套 CSS 工程方案，由项目约定。

全局 CSS：

- 直接 `import "./app.css"`，类名在整个应用生效
- 适合 reset、字体、颜色变量、第三方库覆盖
- 类名一多就容易冲突，多人协作时后写的规则可能盖掉前面的

CSS Modules：

- 文件名通常是 `*.module.css`
- 导入后通过对象取类名，构建时生成本地化类名
- 保留普通 CSS 写法，作用域默认限制在当前模块
- 适合大多数业务组件

工具类方案，例如 Tailwind：

- 在 JSX 里组合原子类，少写自定义选择器
- 设计约束强，间距、颜色更容易统一
- 类名较长，团队需要约定组合方式和抽取规则
- 动态类名要完整出现在源码里，拼接字符串可能导致构建扫描不到

CSS-in-JS，例如 styled-components、Emotion：

- 样式和组件写在一起，props 很容易映射到样式
- 动态主题、按状态切换样式比较直接
- 运行时方案会有额外计算成本，也要处理服务端渲染时的样式收集
- 服务端组件场景下，依赖运行时上下文的写法往往要放到客户端边界里

行内样式：

- `style={{ width: percent + "%" }}` 适合真正动态的数值
- 无法写伪类、媒体查询和复杂选择器
- 大面积用行内样式，复用和覆盖都会变差

预处理语言如 Sass、Less 可以和上面几类叠用，它们解决的是变量、嵌套和混入，作用域问题仍要靠 Modules 或命名约定处理。

选型时可以按项目形态判断：

- 中后台业务：CSS Modules 或 Tailwind 都很常见，全局只留变量和重置
- 强主题、样式强依赖 props 的组件库：可以评估 CSS-in-JS 或 CSS 变量加 Modules
- 已有大量全局 CSS 的老项目：先冻结新增全局类名，新组件改用局部方案

无论选哪种，都建议：

- 颜色、间距、字号走主题变量，组件里少写一次性色值
- 组件样式默认局部生效，覆盖第三方样式时把范围写窄
- 动态样式优先改变量或切换类名，少在渲染里拼很长的样式字符串
- 删除组件时一起检查对应样式，避免无用 CSS 越积越多

**追问**

- 行内样式和 class 怎么分工：静态结构和复用样式用 class。宽高、进度、位移这类由数据算出来的值，再用行内样式或 CSS 变量传入。
- 为什么不建议一个项目并行很多套主方案：类名优先级、主题变量和打包结果会互相打架。主方案统一后，特殊场景再局部例外，维护成本更低。

## 99. CSS Modules 解决什么问题？

**先答**

CSS Modules 把类名限制在当前模块里，构建后生成带哈希的本地类名，减少全局样式互相覆盖。你仍然按普通 CSS 写选择器，组件里通过导入的对象取类名。它解决的是作用域和命名冲突，主题切换、跨组件复用还要另外约定公共类或变量。

**深入**

全局 CSS 里，`.title`、`.active`、`.button` 这种名字很容易在两个页面里各写一份。后加载的规则覆盖先加载的规则，页面表现取决于打包顺序，问题很难稳定复现。CSS Modules 让每个模块拥有自己的类名空间。

写法通常是：

```css
/* UserCard.module.css */
.card {
  padding: 12px;
  border: 1px solid #ddd;
}

.title {
  font-size: 16px;
}
```

```jsx
import styles from "./UserCard.module.css";

function UserCard({ name }) {
  return (
    <div className={styles.card}>
      <h2 className={styles.title}>{name}</h2>
    </div>
  );
}
```

构建后，`styles.card` 会变成类似 `UserCard_card_x7k2a` 的字符串。其它文件即使也写了 `.card`，生成的类名不同，规则就不会互相覆盖。

它带来的直接好处是：

- 组件可以放心使用短类名，不必靠很长的 BEM 前缀防冲突
- 样式跟着组件文件走，删除或移动组件时更容易一起处理
- 仍然能使用伪类、媒体查询、动画这些完整 CSS 能力
- 和 TypeScript 配合时，可以给模块生成类型，减少类名写错

使用时有几处约定要先定下来：

- 类名含连字符时，用 `styles["card-title"]` 读取，或者打开驼峰映射后写 `styles.cardTitle`
- 多个类名组合时，用数组过滤或 `classnames` 这类小工具，避免拼出 `"undefined"`
- 确实需要全局选择器时，用 `:global` 明确标出，并限制使用范围
- 需要复用的样式，抽到公共模块或用 `composes`，避免复制粘贴

CSS Modules 管不到所有样式问题。主题色如果写死在各个模块里，换肤仍然麻烦，更好的做法是把颜色放到 CSS 变量。第三方组件的内部类名不归你的模块管，覆盖时仍要写更具体的选择器，或者使用对方提供的主题接口。动态样式如果只是切换状态，用不同类名即可；如果是连续数值，再用行内样式或 CSS 变量。

和 CSS-in-JS 相比，CSS Modules 的运行时成本更低，样式能力也更接近普通 CSS。代价是 props 映射到样式时，通常要靠切换类名或 CSS 变量，写法不如“样式函数直接读 props”那么短。业务项目里，这个代价通常可以接受。

**例子**

根据状态切换类名：

```jsx
import styles from "./Tab.module.css";

function Tab({ active, children }) {
  const className = active
    ? `${styles.tab} ${styles.active}`
    : styles.tab;
  return <button type="button" className={className}>{children}</button>;
}
```

**追问**

- CSS Modules 生成的类名为什么能避免冲突：构建工具会把模块路径和原类名一起做成唯一局部名，不同文件里的同名 class 会变成不同的最终类名。
- 跨组件复用样式怎么办：公共样式放到共享模块，或抽成主题变量和基础类。业务组件继续只导入自己需要的那一份。

## 100. connect 和 useSelector / useDispatch 有什么区别？

**先答**

`connect` 是 React Redux 的高阶组件，把 store 里的数据和 `dispatch` 映射成 props，再交给被包裹的组件。`useSelector` 和 `useDispatch` 是 Hooks，函数组件里直接订阅状态、直接拿到 `dispatch`。新的函数组件优先用 Hooks。老类组件还会继续看到 `connect`。两种写法都要求只取当前需要的状态，选择器返回新对象或新数组时，要处理相等比较，避免多余渲染。

**深入**

两者连的是同一个 Redux store，差别在接入组件的方式。

`connect` 的典型写法：

```jsx
function UserName({ name, onRefresh }) {
  return <button onClick={onRefresh}>{name}</button>;
}

const mapStateToProps = (state) => ({
  name: state.user.name,
});

const mapDispatchToProps = {
  onRefresh: refreshUser,
};

export default connect(mapStateToProps, mapDispatchToProps)(UserName);
```

`connect` 会订阅 store。状态变化后，它重新计算映射结果。默认情况下，映射出来的 props 如果浅比较没变，被包裹的组件可以跳过更新。类组件、以及还不方便改成 Hooks 的旧代码，继续用 `connect` 没有问题。

Hooks 写法：

```jsx
function UserName() {
  const name = useSelector((state) => state.user.name);
  const dispatch = useDispatch();

  return (
    <button type="button" onClick={() => dispatch(refreshUser())}>
      {name}
    </button>
  );
}
```

`useSelector` 在组件里声明“我依赖哪一段状态”。这段结果按相等比较，默认是严格相等 `===`。`useDispatch` 返回稳定的 `dispatch` 函数，组件不必再为了派发 action 去包一层高阶组件。

两者的直观差别：

- 接入方式：`connect` 包在组件外面，Hooks 写在组件里面
- 适用组件：类组件用 `connect`；函数组件两种都能用，Hooks 更直接
- 数据来源：`connect` 把数据变成 props，组件签名上能看到外部注入；Hooks 在组件内部读取，来源要打开函数才能看见
- 渲染控制：`connect` 默认按映射 props 做浅比较；`useSelector` 默认比较选择器的返回值
- 类型：TypeScript 项目里，Hooks 通常配合预先定义好的 `useAppSelector`、`useAppDispatch`，推断更顺

`useSelector` 最常见的坑是返回新引用：

```js
const { name, age } = useSelector((state) => ({
  name: state.user.name,
  age: state.user.age,
}));
```

每次调用都返回新对象，严格相等永远失败，store 里其它字段变化时，这个组件也可能跟着渲染。处理办法有三种：拆成多次 `useSelector`，每次只取原始值；使用记忆化选择器，例如 Reselect / RTK 的 `createSelector`；确实需要返回对象时，传入浅比较函数。

选择器本身要保持纯粹，只根据 state 计算返回值。不要在选择器里发请求，也不要返回每次都新建、又没有记忆化的大数组，除非这个数组真的每次都该让组件更新。

`connect` 也有类似问题。`mapStateToProps` 如果每次都 `filter` 出新数组，浅比较同样失败。需要派生列表时，把计算放进记忆化选择器，再交给 `connect` 或 `useSelector`。

现在维护 Redux 项目，可以按这个顺序选：

- 新函数组件：`useSelector` + `useDispatch`
- 老的 `connect` 类组件：能稳定运行就先留着，改动时再逐步替换
- 多个组件共用的派生数据：抽成选择器，避免每个组件各写一遍
- 接口缓存：交给 RTK Query 一类工具，组件里继续用对应的 Hooks 读取

**例子**

TypeScript 项目里，先固定带类型的 Hooks，再在组件中使用：

```ts
import { useDispatch, useSelector, type TypedUseSelectorHook } from "react-redux";

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

```tsx
function TodoCount() {
  const count = useAppSelector((state) => state.todos.items.length);
  const dispatch = useAppDispatch();
  return (
    <button type="button" onClick={() => dispatch(clearDone())}>
      清除已完成，当前共 {count} 条
    </button>
  );
}
```

**追问**

- `useSelector` 为什么不能每次返回新对象：默认用 `===` 比较前后结果。新对象的引用每次都不同，组件会认为自己订阅的数据变了。
- 已经用了 Hooks，还要不要保留 `connect`：新代码不必再包 `connect`。仓库里旧的 `connect` 组件可以继续工作，两种 API 可以在同一应用里共存。
