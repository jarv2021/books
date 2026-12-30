# Vue 面试题

## 1. Vue2 和 Vue3 的核心差异有哪些？

**先答**

Vue2 用 `Object.defineProperty` 做响应式，Vue3 用 `Proxy`。Vue3 支持 Composition API，逻辑可以按功能聚合，对 TypeScript 也更友好。迁移时要关注生命周期名称、`v-model`、事件 API 和过滤器移除等变化。

**深入**

响应式差异会直接影响写法。Vue2 初始化时只能把已经存在的属性变成响应式，新增属性和直接改数组下标要靠 `Vue.set`。Vue3 的 Proxy 能拦截新增、删除和更多数组操作。

代码组织上，Vue2 主要靠 Options API，同一个功能的状态、计算和请求会散落在 `data`、`computed`、`methods` 里。Vue3 的 Composition API 可以把一块功能收在同一个组合函数里。Options API 在 Vue3 里仍然能用。

其他常见差异：

- Vue3 可以有多个根节点
- 事件不再用 `$on`、`$off`、`$once` 这一套实例事件总线
- `v-model` 的参数和修饰符写法变了
- 过滤器被移除，改用计算属性或方法
- 生命周期在组合式写法里变成 `onMounted`、`onUnmounted` 等

性能上，Vue3 的编译优化会标记静态节点，减少不必要的比对。具体收益取决于页面写法，不能只说“Vue3 一定更快”。

老项目如果 Vue2 已经稳定，可以按模块渐进升级，先处理构建、依赖库和第三方组件是否支持 Vue3。

**追问**

- Vue3 为什么还要 `ref`：Proxy 只能代理对象，基本类型需要一层对象包装。
- 迁移最大的成本在哪：通常不在语法本身，而在 UI 库、构建链和大量 Options API 页面的回归。

## 2. 请说明 Vue 的响应式原理。

**先答**

核心是依赖收集和派发更新。读取数据时，把当前副作用记下来；数据变化时，再通知相关视图或计算属性更新。Vue2 通过 getter / setter 实现，Vue3 通过 Proxy 实现。

**深入**

Vue2 初始化 `data` 时，会递归地把已有属性改成 getter 和 setter。组件渲染或计算属性求值时触发 getter，当前 watcher 被收集起来。赋值时触发 setter，再通知这些 watcher 更新。

Vue2 的限制：

- 对象新增或删除属性，默认监听不到
- 直接用下标改数组、直接改数组长度，默认监听不到
- 数组的 `push`、`splice` 等方法被重写过，所以这些方法能触发更新

Vue3 用 Proxy 代理整个对象，读取、设置、删除、`has` 等操作都能拦截。数组下标和 `length` 也能被监听到。嵌套对象通常在读取时再变成响应式，而不是初始化时一次递归完。

依赖收集的粒度是副作用。组件渲染函数、`computed`、`watch` 都可以成为副作用。更新不是改一个字段就立刻重绘整个页面，而是先进入队列，在微任务阶段批量刷新，避免同一轮里重复渲染。

`reactive` 解构后会丢响应式，因为解构拿到的是当时的值。需要保持响应式时用 `toRefs`。

**追问**

- 为什么 Vue3 修改数组下标能更新：Proxy 能拦截索引赋值。
- `computed` 为什么有缓存：它也是响应式副作用，依赖不变时直接返回上次结果。

## 3. `computed` 和 `watch` 怎么选？

**先答**

`computed` 适合根据已有状态算出新值，并且有缓存。`watch` 适合数据变化后做副作用，例如请求、写存储、操作 DOM。能用计算属性表达的派生值，优先 `computed`。

**深入**

计算属性的价值是声明式和缓存。模板里多次用到同一个派生值时，依赖不变就不会重复计算。计算属性默认只读，需要读写时再提供 setter。

`watch` 关注的是“变化之后做什么”。它能拿到新值和旧值，也可以配置：

- `immediate`：创建时先执行一次
- `deep`：深层监听对象内部变化
- `flush`：控制回调在组件更新前还是更新后执行

不要用 `watch` 去同步另一个本地状态，如果那个状态完全能由现有数据算出来。这种同步很容易漏更新，也更难追踪。

```js
const fullName = computed(() => `${firstName.value} ${lastName.value}`);

watch(keyword, (value) => {
  fetchList(value);
});
```

深度监听的成本更高，对象很大时要谨慎。能明确知道哪个字段变化，就监听那个字段。

**追问**

- `watchEffect` 和 `watch` 怎么选：`watchEffect` 会自动收集回调里用到的依赖，适合依赖较多、逻辑简单的副作用；需要精确控制监听源和旧值时用 `watch`。
- 为什么计算属性里不要发请求：计算属性应保持纯净，请求属于副作用，应放在 `watch` 或事件处理里。

## 4. `ref` 和 `reactive` 怎么选？

**先答**

`ref` 适合基本类型，也适合可能被整体替换的值。`reactive` 适合一组相关、主要改内部字段的对象。模板里 `ref` 会自动解包，脚本里要写 `.value`。`reactive` 解构会丢响应式，可用 `toRefs`。

**深入**

`ref` 本质是带 `.value` 的对象。这样即使值是数字或字符串，也能被追踪。模板和 `reactive` 对象里访问 `ref` 时会自动解包，所以模板中通常不用写 `.value`。

```js
const count = ref(0);
const form = reactive({ name: '', age: 0 });

count.value += 1;
form.name = 'Lin';
```

`reactive` 不能直接替换整个对象还保持原来的代理引用。`form = { name: 'A' }` 如果 `form` 是普通变量，会丢掉原来的响应式对象。需要整体替换时，用 `ref` 更稳。

解构 `reactive` 对象时：

```js
const { name } = form; // name 不再是响应式
const { name: nameRef } = toRefs(form); // 保持关联
```

`shallowRef` 和 `shallowReactive` 只做浅层响应，适合大对象或外部实例，避免深层代理。

拿不准时用 `ref` 更省心，因为整体替换和基本类型都覆盖得到。

**追问**

- 为什么模板里 `count` 不用 `.value`：模板编译时做了解包。
- `reactive` 包一层 `ref` 会怎样：`ref` 放进 `reactive` 对象后，访问时也会解包。

## 5. 组件通信有哪些方式？

**先答**

父传子用 `props`，子传父用事件。跨层级用 `provide` / `inject`。跨页面的共享状态用 Vuex 或 Pinia。通信方式按距离和共享范围选，避免什么都放进全局。

**深入**

父子通信是默认方案。`props` 向下传数据，子组件通过事件把变化告诉父组件。不要在子组件里直接改 props 对象的引用约定；如果 props 是对象，改内部字段虽然技术上可能改到父级数据，但会让数据流变乱。

跨多层时，`provide` / `inject` 比一层层透传 props 更合适，例如表单容器向下提供校验方法。它不适合拿来替代所有全局状态，因为来源不如 store 直观。

全局状态适合登录用户、权限、跨页缓存这类真正共享的数据。弹窗开关如果只服务一个页面，放组件内部即可。

其他方式：

- `attrs`：接收未声明的属性
- 模板 `ref`：父组件直接拿子组件实例，耦合更高，少用
- 事件总线：Vue3 不再推荐用实例事件总线，跨组件通知更适合明确的 store 或 mitt 一类工具

**追问**

- 为什么不建议子组件直接改 props：父组件很难追踪数据是谁改的。
- 兄弟组件怎么通信：共同状态提升到父组件，或放到 store，不要互相直接找实例。

## 6. `v-if` 和 `v-show` 有什么区别？

**先答**

`v-if` 是真正的条件渲染，条件为假时不创建节点，切换时会销毁或重建。`v-show` 只切换 `display`，节点一直在。频繁切换用 `v-show`，条件很少成立用 `v-if`。

**深入**

`v-if` 为假时，组件不会挂载，内部请求、定时器也不会开始。切回真时会重新走创建和挂载。适合权限块、按状态完全不同的两套界面。

`v-show` 初始渲染成本更高，因为不管显示与否都会渲染。之后切换只改 CSS，适合弹层、标签页这种经常开关的内容。

`v-if` 可以和 `v-else-if`、`v-else` 组成分支。`v-show` 没有对应的 else 语法。

两者都不要和 `v-for` 写在同一个节点上。`v-if` 的优先级在 Vue2 和 Vue3 里不同，写在一起容易产生难读的判断。更稳的是外层包一个 `template`，或先用计算属性过滤列表。

**追问**

- `v-if` 切换后输入框内容为什么没了：节点被销毁重建了。要保留状态，用 `v-show`，或把状态提升出去。
- `v-show` 隐藏后还能聚焦吗：节点还在，必要时要自己处理焦点和可访问性。

## 7. 为什么 `v-for` 要加 `key`？

**先答**

`key` 用来标识节点身份，帮助 Vue 复用和重排。应使用稳定唯一的业务 id。用 index 做 key，在插入、删除、排序时容易让状态错乱。

**深入**

没有稳定 key 时，Vue 只能按位置尽量复用节点。列表第一项被删掉后，原来第二项的 DOM 可能被复用给新的第一项。如果这一项里有输入框、组件内部状态或非受控内容，就会出现“数据换了，界面状态还留着”的错位。

```html
<li v-for="item in list" :key="item.id">
  <input v-model="item.name">
</li>
```

`key` 要满足：

- 同一列表里唯一
- 在排序、筛选、插入后仍然代表同一条业务数据
- 不要用随机数，否则每次渲染都会重建

index 只适合静态列表，而且列表项没有内部状态。只要列表会增删改排，就用业务 id。

`key` 也用在普通元素上，用来强制重建。例如切换用户后，给详情组件换一个 `key`，让它丢弃上一个用户的内部状态。

**追问**

- 为什么不能用随机 key 强制刷新：每次都变，组件会反复销毁重建，性能和状态都会出问题。要重建时应使用和业务相关的稳定 key。
- Vue 和 React 的 key 作用一样吗：都是帮助识别同一项，避免错误复用。

## 8. Vue 的生命周期有哪些常用钩子？

**先答**

创建后可以访问数据，挂载后可以访问 DOM。更新钩子在数据变化并完成 DOM 更新后触发。卸载时要清理定时器、事件监听和未完成请求。Vue3 组合式 API 对应 `onMounted`、`onUnmounted` 等。

**深入**

Options API 里常用的是：

- `created`：实例已创建，可以访问 `data`，还没有 DOM
- `mounted`：已经挂载，可以访问 DOM、发首屏请求
- `updated`：数据变化导致的 DOM 更新完成
- `beforeUnmount` / `unmounted`：清理副作用

Vue2 对应的卸载钩子是 `beforeDestroy` 和 `destroyed`。

请求放在 `mounted` 还是 `created`，取决于是否需要 DOM。纯数据请求两边都能做，但要注意服务端渲染场景里没有 `mounted` 的浏览器 DOM。

清理很重要。页面切走后，如果定时器、全局监听、未取消的请求还在，就会继续改状态，甚至造成泄漏。

Composition API 里，这些钩子要写在 `setup` 同步执行过程中，才能绑定到当前组件实例。写在异步回调里会丢上下文。

`keep-alive` 缓存的组件不会每次都走完整卸载，而是 `activated` 和 `deactivated`。从缓存页回来要刷新的数据，放在 `activated`。

**追问**

- 为什么不要在 `updated` 里改自己依赖的数据：容易造成循环更新。
- 父子组件挂载顺序：父 `beforeMount`，子挂载完成，父再 `mounted`。卸载时父先开始，子先卸完。

## 9. Vue Router 的 hash 模式和 history 模式有何区别？

**先答**

hash 模式带 `#`，兼容性好，服务器不用为子路由额外回退。history 模式路径更干净，但刷新或直接打开子路由时，服务器要回退到 `index.html`。登录校验通常放在路由守卫里。

**深入**

hash 模式的路径在 `#` 后面，例如 `/#/orders/1`。`#` 后面的变化不会发给服务器，所以刷新时服务器仍然返回同一个页面，再由前端路由接管。缺点是地址不够干净，某些统计和分享场景也不方便。

history 模式使用 `history.pushState`，地址像 `/orders/1`。用户直接刷新时，浏览器会向服务器请求这个路径。如果服务器没有配回退，就会 404。Nginx 常见写法是找不到文件时回退到 `index.html`。

路由守卫用来做登录和权限：

- 全局前置守卫检查登录态
- 没有登录就跳转登录页，并记下原地址
- 有登录但没权限，进入无权限页

前端守卫只提升体验，接口仍要鉴权。动态路由可以按权限生成，但刷新后要能重新拿到权限并恢复路由。

**追问**

- history 模式部署到子路径怎么办：路由 `base` 和静态资源公共路径都要和部署路径一致。
- 为什么守卫里要用 `next` 或直接返回：Vue Router 4 更推荐返回值写法，旧项目里仍常见 `next()`。同一导航里不要重复调用 `next`。

## 10. Vuex 和 Pinia 有什么区别？

**先答**

Vuex 通过 state、getters、mutations、actions 管理状态，同步修改走 mutation。Pinia 去掉了 mutation，API 更简单，TypeScript 支持更好。新项目优先 Pinia，老 Vuex 项目可以按模块迁移。

**深入**

Vuex 的约束是为了让状态变更可追踪。严格模式下，直接改 state 会报错。异步逻辑放在 action 里，完成后再 commit mutation。模块一多，样板代码会比较重，TypeScript 推断也不如 Pinia 直接。

Pinia 里一个 store 就是一个模块：

```js
export const useUserStore = defineStore('user', {
  state: () => ({ name: '' }),
  getters: {
    isLogin: (state) => Boolean(state.name),
  },
  actions: {
    setName(name) { this.name = name; },
  },
});
```

组件里直接调用 action，不必再区分 mutation 和 action。Pinia 也支持组合式写法。开发者工具仍能追踪状态变化。

状态该不该进 store，看共享范围。单个页面的筛选条件，优先留在页面里。登录用户、权限、跨页草稿，再进全局 store。

迁移时不必一次推翻。新模块用 Pinia，旧模块继续留在 Vuex，等页面改到时再迁。

**追问**

- Pinia 为什么还要 actions：它用来放异步逻辑和一组状态修改，不是强制门槛。简单修改也可以直接改 state，但复杂流程收口到 action 更清楚。
- 刷新后状态丢失：内存 store 会重置。需要持久化的字段再显式写入本地存储，并处理过期和版本。

## 11. `keep-alive` 是做什么的？

**先答**

`keep-alive` 用来缓存动态组件实例，切换时保留状态。可以用 `include`、`exclude`、`max` 控制缓存范围。激活和失活对应 `activated` 和 `deactivated`。适合列表页返回后保留筛选和滚动位置。

**深入**

普通组件切走后会卸载，回来时重新创建。`keep-alive` 包住的组件切走时进入缓存，DOM 和内部状态都还在。

```html
<keep-alive include="OrderList" :max="5">
  <component :is="currentView" />
</keep-alive>
```

`include` 和 `exclude` 匹配的是组件 `name`。`max` 限制缓存数量，超出后按最近最少使用淘汰。后台页很多时一定要设上限，否则缓存会越积越多。

缓存页里的副作用要重新考虑：

- 定时器在 `deactivated` 时暂停，在 `activated` 时恢复
- 需要每次回来都刷新的数据，放在 `activated`
- 完全不该缓存的页面，用 `exclude` 排除

Vue Router 里通常把 `keep-alive` 包在 `router-view` 外，再配合路由 `meta` 决定哪些页面缓存。

**追问**

- 缓存后数据过期怎么办：在 `activated` 里按时间或脏标记重新请求。
- 为什么 `mounted` 没有再次触发：组件没有重新挂载，走的是 `activated`。

## 12. Vue3 中如何做逻辑复用？

**先答**

优先自定义组合函数，例如 `useAuth`、`useTable`。组合函数返回明确的状态和方法。它比 mixin 更容易追踪来源，也更利于类型推断。

**深入**

组合函数就是使用 Composition API 的函数。它把状态、计算和副作用收在一起，页面按需取用。

```js
function useTable(fetcher) {
  const list = ref([]);
  const loading = ref(false);

  async function load() {
    loading.value = true;
    try {
      list.value = await fetcher();
    } finally {
      loading.value = false;
    }
  }

  onMounted(load);
  return { list, loading, load };
}
```

约定通常是：

- 名字以 `use` 开头
- 返回 `ref`，方便解构后仍保持响应式
- 内部自己处理挂载和卸载清理

mixin 的问题是来源不清，多个 mixin 同名会互相覆盖，类型也不好推。组合函数的来源就是 import，冲突一眼能看见。

不是所有复用都要做成组合函数。纯计算用普通函数，跨页面共享状态用 store，展示结构复用用组件。组合函数解决的是“带状态的逻辑复用”。

**追问**

- 组合函数和组件怎么分工：组件负责结构和展示，组合函数负责可复用的状态逻辑。
- 为什么组合函数里能用生命周期：它在 `setup` 期间被调用，此时当前组件实例是明确的。
