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

## 13. Options API 和 Composition API 怎么选？`script setup` 有什么好处？

**先答**

Options API 按 `data`、`computed`、`methods`、生命周期这些选项组织代码，上手快，简单页面也够用。Composition API 按功能把状态、计算和副作用收在一起，更适合复杂逻辑复用和 TypeScript。`script setup` 是 Composition API 在单文件组件里的编译写法，样板更少，模板也能直接用到顶层绑定。同一项目可以混用，老页面不必为了新写法整页重写。

**深入**

Options API 的优点是结构固定。别人打开文件，能很快找到数据在哪、方法在哪。缺点也来自这种固定：一个搜索、分页、权限判断，会被拆到好几个选项里，页面一大就难顺着一条业务线读下去。`mixin` 复用还会带来来源不清、同名覆盖的问题。

Composition API 把一块功能放进同一个函数或组合函数。`setup` 里可以写响应式状态、计算、侦听和生命周期。逻辑复用靠普通函数导入，来源比 mixin 清楚。Vue2.7 已经内置 Composition API，但面试里通常还是把它和 Vue3 一起讲。Options API 在 Vue3 里仍然完整可用。

怎么选可以按页面复杂度：

- 表单展示、字段不多的页面，Options API 足够
- 一个页面里有多组互相独立的状态，或同一逻辑要在多个页面复用，优先 Composition API
- 团队已有大量 Options API 代码，可以新页面用组合式，旧页面按模块改

`script setup` 的好处主要有这些：

- 顶层声明的变量、函数、导入的组件，模板里都能直接用，不必再 `return` 或登记 `components`
- `defineProps`、`defineEmits`、`defineExpose` 是编译宏，类型推断更直接。Vue 3.4 起还可以用 `defineModel` 简化组件上的 `v-model`
- 默认不把内部绑定暴露给父组件的模板 `ref`，需要对外调用时再用 `defineExpose`
- 编译后模板可以直接访问这些绑定，运行时也更省一层

```vue
<script setup lang="ts">
import { ref, computed } from 'vue';

const keyword = ref('');
const hasKeyword = computed(() => keyword.value.length > 0);
</script>
```

`setup` 和 `script setup` 里都没有 Options API 那种组件实例 `this`。生命周期要写在同步执行过程中，才能绑到当前组件。异步回调里再调用 `onMounted`，会丢上下文。

**追问**

- `script setup` 里怎么声明组件名：Vue 3.3 起可以用 `defineOptions({ name: 'OrderList' })`。更早的写法是再加一段普通 `<script>` 导出 `name`。`keep-alive` 的 `include` 会按这个名字匹配。
- 组合式写法还能用 Options API 的生命周期吗：同一个组件可以同时写 Options API 和 `setup`，这时 `mounted` 和 `onMounted` 会在相近时机都执行。纯 `script setup` 里应写 `onMounted`、`onUnmounted`，不要再按 Options 风格去声明 `mounted()`。

## 14. `toRef`、`toRefs`、`toRaw`、`markRaw` 分别做什么？

**先答**

`toRef` 把响应式对象上的某一个属性变成仍和源对象同步的 `ref`。`toRefs` 把对象上当时已有的可枚举属性都转成这样的 `ref`，方便解构后继续保持响应式。`toRaw` 取出代理背后的原始对象。`markRaw` 标记一个对象，让它以后都不会被变成响应式代理。

**深入**

`reactive` 解构后会丢响应式，因为解构拿到的是当时的值。`toRef` 和 `toRefs` 解决的就是“取出字段后还要跟着源对象变”。

```js
const state = reactive({ count: 0, name: 'Lin' });

const countRef = toRef(state, 'count');
countRef.value += 1; // state.count 也会变成 1

const { name } = toRefs(state); // name 仍和 state.name 同步
```

`toRef(state, 'count')` 和 `ref(state.count)` 不一样。后者只是用当时的数字新建了一个独立 `ref`，之后两边不再关联。

还要注意这些边界：

- `toRefs` 只处理调用时已经存在、并且可枚举的属性。后来才加上的字段，不会自动出现在结果里
- 某个属性现在可能还不存在，又希望先拿到一个关联 `ref`，用 `toRef(obj, 'maybeKey')`
- Vue 3.3 起，`toRef` 还可以接收 getter，例如 `toRef(() => props.title)`，适合把 props 传给组合函数
- 用 `toRef` 取出 props 后，仍然不能直接改 props。要改就发事件，或自己做带 setter 的计算属性

`toRaw` 返回的是原始对象。临时读一下、和外部库对接时有用。改原始对象不会触发 Vue 更新。不要长期拿着 `toRaw` 的结果当响应式数据用。

`markRaw` 适合图表实例、地图实例、第三方类实例、很大又不需要深层追踪的对象。被标记后，即使放进 `reactive` 或 `ref`，Vue 也不会再给它套 Proxy。之后改它的内部字段，视图不会自动更新。

**追问**

- `toRefs` 之后还要不要 `.value`：脚本里要。模板里 `ref` 会自动解包，所以模板中可以直接写字段名。
- 什么时候不该 `markRaw`：这个对象的字段要驱动界面时，不要标记。标记后只能靠整体替换外层 `ref`，或自己手动触发更新。

## 15. `watchEffect` 和 `watch` 有何不同？

**先答**

`watch` 要明确写出监听源，默认懒执行，能拿到新值和旧值。`watchEffect` 会立刻执行回调，并自动收集回调里用到的响应式依赖。需要精确控制监听什么、对比前后值时用 `watch`。依赖就是回调里读到的那些值、逻辑又比较直接时，用 `watchEffect`。

**深入**

第 3 题已经讲过 `computed` 和 `watch` 的分工。这里只比较两种侦听器。

`watch` 适合这些情况：

- 只关心某一个字段，例如 `keyword` 变化后再请求
- 需要 `oldValue`，例如判断是否真的换了用户
- 希望创建时先不要跑，等数据变了再执行
- 监听源是 getter，例如 `() => route.params.id`

`watchEffect` 更像“这段副作用依赖什么，运行时自己看”。回调一创建就会执行，所以做首次请求时不必再写 `immediate: true`。它拿不到旧值，也不适合“只在某个明确来源变化时才跑”的场景。

```js
watch(userId, (id, prevId) => {
  fetchProfile(id);
});

watchEffect(() => {
  document.title = `${route.meta.title || ''} - ${userName.value}`;
});
```

容易踩的点：

- `watchEffect` 只收集同步执行期间读到的依赖。`await` 之后再读的响应式数据，默认不会被追踪
- 直接 `watch` 一个 `reactive` 对象时，Vue3 会隐式做成深层侦听。改内部字段也会触发。getter 返回对象时，默认只在返回值本身变了才触发，深层变化要自己开 `deep`
- 深层侦听成本高。对象很大时，优先监听具体字段
- 两者默认都在组件更新前执行。要等 DOM 更新完再读节点，把 `flush` 设成 `post`，或用 `watchPostEffect`

清理也要考虑。请求还没回来源又变了，应取消上一次请求，或忽略过期结果。侦听器可以返回停止函数，组件卸载时会自动停掉在 `setup` 里创建的侦听。

**追问**

- `watchEffect` 为什么有时会请求两次：它会立刻执行一次，依赖随后又变了就会再跑。接口层要按参数去重，或在回调里处理竞态。
- 什么时候用 `flush: 'sync'`：很少用。同步执行会让每次数据变化都立刻跑回调，容易把一次批量更新拆碎。调试或必须在同一轮里读到中间状态时才考虑。

## 16. `nextTick` 做什么？

**先答**

`nextTick` 用来等待这一轮 DOM 更新完成。Vue 改完数据后不会立刻改页面，而是把更新放进队列，等当前代码跑完再批量刷新。所以赋值之后立刻读 DOM、量高度、聚焦输入框，常常还是旧视图。这时要等 `nextTick`。

**深入**

同一轮事件里连续改多个状态，Vue 会合并成一次组件更新，避免每个字段都重绘一遍。这个设计提高了性能，也带来一个时机差：

```js
count.value += 1;
console.log(el.textContent); // 这里多半还是旧值

await nextTick();
console.log(el.textContent); // 这时才是更新后的 DOM
```

Options API 里常用 `this.$nextTick(callback)`。组合式写法里从 `vue` 导入 `nextTick`，它返回 Promise，也可以传回调。

常见用法：

- `v-if` 刚变成真，马上要拿到新出现的节点
- 列表刚插入一项，要滚到最底部或聚焦新输入框
- 弹层打开后量内容高度，再决定位置

`mounted` 里能访问到组件自己的 DOM，但父组件 `mounted` 时，如果子节点还受 `v-if`、异步组件影响，仍可能要再等一次。`nextTick` 等的是 Vue 的 DOM 更新，第三方动画或图片加载完成要另等对应事件。

不要把 `nextTick` 当成通用延时器。它解决的是“等 Vue 把这一轮视图刷新完”。和渲染无关的等待，用原来的异步方式即可。

**追问**

- 改完数据后读 `ref` 的 `.value`，要不要 `nextTick`：读状态本身不用。状态是同步改掉的，延后发生的是 DOM 更新。
- 连续 `await nextTick()` 两次有什么意义：通常一次就够等到本轮更新。第二次一般是在更新后又触发了新的状态变化，需要再等下一轮。

## 17. 插槽、具名插槽和作用域插槽怎么用？

**先答**

插槽让父组件把一段模板填进子组件预留的位置。默认插槽放主体内容。具名插槽把头部、底部、操作区分开投放。作用域插槽让子组件把当前行、当前项这类数据回传给父组件，由父组件决定怎么渲染。封装表格、列表、弹层时最常用。

**深入**

子组件用 `<slot>` 声明出口，父组件在子组件标签中间写入内容。没有提供内容时，`<slot>` 里可以放默认内容。

```vue
<!-- Panel.vue -->
<template>
  <section>
    <header><slot name="header">默认标题</slot></header>
    <div><slot /></div>
    <footer><slot name="footer" /></footer>
  </section>
</template>
```

```vue
<Panel>
  <template #header>订单详情</template>
  <p>正文</p>
  <template #footer>
    <button>保存</button>
  </template>
</Panel>
```

`#header` 是 `v-slot:header` 的缩写。Vue2.6 起推荐 `v-slot`，更早项目里还能看到 `slot` 和 `slot-scope`。

作用域插槽的数据从子组件流向父组件的插槽内容。表格封装很典型：子组件负责循环行，父组件通过插槽拿到 `row`，决定操作列放什么按钮。

```vue
<!-- 子组件 -->
<slot name="actions" :row="row" :index="index" />

<!-- 父组件 -->
<template #actions="{ row }">
  <button @click="edit(row)">编辑</button>
</template>
```

默认插槽也可以带作用域，父组件用 `#default="{ row }"` 接收。插槽内容的编译作用域在父组件，所以插槽里访问的是父组件数据。子组件内部状态要先通过插槽 props 传出来。

插槽适合“结构位置由子组件定，具体内容由父组件填”。如果只是传一个字符串或开关，用 props 更直接。

**追问**

- 怎么判断某个具名插槽有没有传入：组合式里用 `useSlots()`，Options API 里看 `$slots.header`。Vue3 的 `$slots` 已经包含原来 Vue2 的作用域插槽能力。
- 插槽和动态组件怎么选：插槽解决“同一组件外壳里填不同内容”。动态组件解决“整块换成另一个组件”。两者可以一起用，例如标签页外壳用插槽，内容区用 `<component :is>`。

## 18. `provide` / `inject` 有什么注意点？

**先答**

`provide` / `inject` 适合跨多层传递上下文，例如表单容器向下提供校验方法、主题、当前步骤。它默认不会因为你传了一个普通值就自动变成响应式。字符串 key 容易重名，修改入口也容易散掉。跨页面的登录态、权限这类共享数据，更适合放进 Pinia。

**深入**

父组件 `provide`，任意后代 `inject`。中间层不用再一层层写 props。适合“提供方和消费方隔了很多层，而且这份数据就是这个子树的上下文”。

要注意这些点：

- 要让后代跟着变，提供的应是 `ref`、`reactive` 或 `computed`。Vue2 的 `provide` / `inject` 绑定本身不是响应式的：提供字符串、数字后，提供方再改这个值，注入端不会自动更新。如果提供的是 `data` 里的对象，这个对象内部属性仍可保持响应式；Options API 里更稳的做法是用 `computed` 包一层再提供
- 多个祖先提供了同一个 key，`inject` 拿到的是最近的那个
- 没提供又没写默认值时，开发环境会警告。可选上下文要给默认值；默认值如果是对象或工厂结果，用函数返回，避免多处共享同一份对象
- key 用字符串在大项目里容易撞车。更稳的是 `Symbol`，TypeScript 里再用 `InjectionKey`
- 应用级能力可以用 `app.provide`，组件树里都能注入

修改入口最好留在提供方。后代如果直接改注入进来的对象，数据是谁改的会很难查。需要后代触发更新时，向下提供一个修改函数。只允许读取时，用 `readonly` 包住再提供。

```js
const count = ref(0);
provide('count', readonly(count));
provide('increment', () => { count.value += 1; });
```

`provide` / `inject` 的来源不如 store 直观。别人只看消费组件，不一定马上知道值从哪来。所以它适合局部上下文，不适合替代所有全局状态。

**追问**

- `inject` 的默认值写成对象字面量有什么问题：如果这个对象会被改，多个消费方可能改到同一份默认对象。默认值用工厂函数更稳。
- 组合式里 `inject` 写在哪里：和生命周期一样，写在 `setup` 同步执行过程中。写到异步回调里会拿不到当前实例的注入上下文。

## 19. Vue Router 导航守卫有哪些层级？

**先答**

导航相关钩子分三层：全局、路由独享、组件内。全局层能拦截导航的是 `beforeEach` 和 `beforeResolve`，`afterEach` 是事后钩子。单条路由可以写 `beforeEnter`。页面组件里可以写进入、更新、离开守卫。登录校验放全局，某个页面的特殊限制放路由或组件内，页面标题和埋点放 `afterEach`。

**深入**

一次完整跳转大致是这个顺序：

1. 即将离开的组件执行 `beforeRouteLeave`
2. 全局 `beforeEach`
3. 被复用的组件执行 `beforeRouteUpdate`
4. 路由配置里的 `beforeEnter`
5. 解析异步路由组件
6. 即将进入的组件执行 `beforeRouteEnter`
7. 全局 `beforeResolve`
8. 确认导航，触发 `afterEach`，再更新 DOM。若 `beforeRouteEnter` 给 `next` 传了回调，会在实例创建后执行

各层适合做的事：

- `beforeEach`：登录态、通用权限、动态路由是否已恢复
- `beforeEnter`：只对某一条路由生效的校验。写在父路由上时，子路由之间切换不一定会再触发
- 组件内守卫：未保存离开确认、同一组件因参数变化而复用时重新拉数
- `beforeResolve`：所有组件内守卫和异步组件都完成后再做的确认，适合避免“其实进不去还先请求”
- `afterEach`：改标题、打点。它不能取消导航。导航失败时它仍会执行，Vue Router 4 里第三个参数会带上失败信息

Vue Router 3 里守卫靠 `next()` 放行、中断或改道，同一次导航不要调用多次 `next`。Vue Router 4 更推荐直接返回：不返回或返回 `true` 表示通过，返回 `false` 取消，返回路径或路由对象表示改道。如果守卫参数里还声明了 `next`，就必须调用它，不能再靠返回值混用。

`beforeRouteEnter` 执行时组件还没创建，拿不到 `this`。需要实例时，旧写法是给 `next` 传回调。组合式 API 里常用 `onBeforeRouteUpdate` 和 `onBeforeRouteLeave`；进入守卫没有完全对等的组合式钩子，因为那时实例还不存在。

前端守卫只提升体验。真正的权限仍要接口校验。

**追问**

- 为什么有的跳转会卡住：守卫里某个分支既没有放行，也没有返回结果，导航就会一直挂起。异步守卫也要在每个分支结束导航。
- `afterEach` 里失败了怎么办：它改不了已经结束的这次导航。上报和分析可以放这里，权限拦截要放前面的 `before` 守卫。

## 20. 动态路由和权限菜单怎么配合？刷新后动态路由丢失怎么办？

**先答**

这里的动态路由，指登录后按权限用 `addRoute` 挂上的可访问页面。常见做法是：先注册登录页、无权限页这类固定路由，拿到用户权限后再生成业务路由和侧边菜单，两边用同一份权限数据。通配 404 要等动态路由挂完再加。刷新后内存里的动态路由会丢，所以启动或进入守卫时要重新拉权限、重新 `addRoute`，再继续原来的跳转。

**深入**

中后台通常有两份和权限相关的界面数据：能进哪些页，以及菜单上显示哪些入口。比较稳的配合方式是：

- 后端返回菜单或权限码，前端把它映射成路由配置
- 菜单直接根据这份数据渲染，或根据已经挂上的路由 `meta` 渲染
- 按钮级权限再用指令或组件控制显示，提交时接口仍要鉴权

```js
router.beforeEach(async (to) => {
  if (!token) return to.path === '/login' ? true : '/login';
  if (!routesReady) {
    const menus = await fetchMenus();
    addPermissionRoutes(menus);
    routesReady = true;
    return to.fullPath;
  }
});
```

刷新丢失的原因很具体：`addRoute` 加进去的记录只活在当前页面的路由实例里。浏览器一刷新，Vue 应用重建，动态路由表回到初始状态。这时用户如果停在 `/orders/1`，路由还匹配不到，就可能进 404 或空白页。hash 模式也一样，因为丢的是前端路由表，不是服务器有没有回退。

恢复时要注意：

- 固定路由，如登录页、无权限页，启动时就注册
- 有 token 但动态路由还没恢复时，先拉用户信息和权限，再 `addRoute`
- 加完后要重新进入当前地址。Vue Router 4 里可以 `return to.fullPath`，让这次导航按新路由表再匹配一次
- 通配 404 路由放在动态路由之后再加，避免把尚未挂上的业务路径提前吃掉
- 退出登录时清掉动态路由和权限缓存，避免下一个账号看到上一个账号的页面入口

菜单隐藏不等于安全。用户仍可能手输地址，前端路由和后端接口都要拦。

**追问**

- 动态路由和 `/user/:id` 这种动态路径是一回事吗：不是。后者是路径参数。权限场景里的动态路由，指的是按角色动态注册路由记录。
- 为什么加完路由还要再跳一次：当前这次导航开始时，匹配用的还是旧路由表。不重新进入，新加的路由这次可能匹配不上。

## 21. Pinia 的 `storeToRefs` 为什么有用？什么时候不该把状态放全局？

**先答**

Pinia 的 store 是响应式对象。直接解构 `state` 或 getter，拿到的是当时的值，后面 store 变了，解构出来的变量不会跟着变。`storeToRefs` 会把这些响应式属性转成 `ref`，解构后模板和侦听还能保持关联。action 本身已经绑在 store 上，可以直接解构。状态只服务一个页面、一份表单或一个弹窗时，留在组件里更合适。

**深入**

```js
const store = useUserStore();
const { name, isLogin } = storeToRefs(store);
const { setName } = store;
```

如果写成 `const { name } = store`，`name` 就只是普通值。之后调用 `setName`，这个 `name` 不会更新，模板也可能停在旧数据。`storeToRefs` 的作用和 `toRefs` 类似：保住和源状态的连接。

`storeToRefs` 会处理 state 和 getter。action 不要放进 `storeToRefs`，直接从 store 解构即可。Options API 里也可以用 `mapState`、`mapActions`，原理仍是保持响应式访问。

全局状态适合真正跨页面共享、并且有明确归属的数据：

- 登录用户、权限码、全局字典
- 跨页草稿、需要多个布局一起读的通知

这些情况更适合留在局部：

- 某个弹窗开没开、当前输入到哪一步
- 只属于一个列表页的筛选条件和页码
- 能由现有数据算出来的派生值
- 请求中的临时 loading，如果只有当前按钮用到

什么都放进 store，页面之间会隐式耦合，重置和排查都会变难。刷新后内存状态会丢，需要持久化的字段再显式写入本地存储，并处理过期。组件卸载后还留在全局的页面状态，下次进来可能看到上一次的脏数据。

**追问**

- 为什么模板里直接写 `store.name` 可以，解构就不行：模板访问的是 store 上的属性，每次渲染都会重新读。解构是把值拷到一个新变量上。
- getter 解构后为什么也要用 `storeToRefs`：getter 同样是响应式派生值。普通解构后，它不会再随依赖更新。

## 22. 为什么 data 必须是函数？

**先答**

组件会被复用出多个实例。`data` 如果写成同一个对象，这些实例会共享一份状态，改其中一个，另一个也会跟着变。写成函数后，每创建一个实例就返回一份新对象，实例之间互不影响。根实例可以写成对象，因为页面上通常只有一份；组件定义必须用函数。

**深入**

Vue 的组件选项会被多个地方复用。假设 `data` 是对象：

```js
const shared = { count: 0 };

export default {
  data: shared, // 错误：所有实例指向同一对象
};
```

页面上渲染两个同样的计数器时，点其中一个，另一个的数字也会变。这是引用共享，不是响应式本身的问题。

正确写法是每次返回新对象：

```js
export default {
  data() {
    return { count: 0 };
  },
};
```

Vue2 里如果组件的 `data` 不是函数，开发环境会直接警告。Vue3 的 Options API 仍然要求 `data` 是函数。

还容易混的两点：

- `props` 不存在这个问题，因为每个实例接收的是父组件当次传入的值
- Vue3 组合式写法里，`setup` 或 `script setup` 会按实例执行，`ref`、`reactive` 天然是每个实例一份。所以这个问题主要出现在 Options API 的 `data`

Vue2 根实例 `new Vue({ data: { ... } })` 可以写成对象，因为页面上通常只有一份。组件定义必须用函数。Vue3 的 `data` 文档也要求写成返回对象的函数，根组件同样按这个写法更稳。

**追问**

- `data` 函数里为什么还能用到 `this`：普通函数形式的 `data` 执行时，实例已经创建，可以读 `props`。不要把 `data` 写成箭头函数，否则 `this` 不会指向组件实例。这时也不要依赖尚未准备好的计算属性做复杂初始化。
- 组合式 API 里会不会共享状态：单个组件内部的 `ref` 不会。如果把响应式对象写在模块顶层再到处导入，那份状态就会变成单例，多个组件会共享它。

## 23. `v-model` 在 Vue2 和 Vue3 有何不同？

**先答**

原生表单上，两边都是把值和事件绑在一起。差别主要在自定义组件。Vue2 组件上的 `v-model` 默认是 `value` 加 `input` 事件，其他属性双向同步常用 `.sync`。Vue3 组件上的 `v-model` 默认是 `modelValue` 加 `update:modelValue`，`.sync` 被移除，并且同一个组件可以绑多个 `v-model`。

**深入**

Vue2 里：

```html
<CustomInput v-model="keyword" />
<!-- 相当于 :value="keyword" @input="keyword = $event" -->

<Dialog :visible.sync="open" />
<!-- 相当于 :visible="open" @update:visible="open = $event" -->
```

Vue2 一个组件默认只能有一个 `v-model`。弹窗显示、当前页码这类双向绑定，常常再靠 `.sync`。组件也可以通过 `model` 选项改掉默认的 prop 和事件名。

Vue3 里：

```html
<CustomInput v-model="keyword" />
<!-- 相当于 :modelValue="keyword" @update:modelValue="keyword = $event" -->

<UserForm v-model:name="name" v-model:age="age" />
```

所以迁移时常见改动是：

- 子组件把 `value` / `input` 改成 `modelValue` / `update:modelValue`
- `.sync` 改成对应的 `v-model:prop`
- Vue2 的 `.sync` 修饰符不要原样搬过来

Vue 3.4 起，子组件可以用 `defineModel` 少写一层 props 和 emit。它仍然是同一套约定，只是编译后帮你声明。给 `defineModel` 设默认值时，如果父组件根本没传，可能出现父子不同步。

修饰符也有差别。原生控件上的 `.lazy`、`.number`、`.trim` 两边都常见。Vue3 组件还可以接收 `modelModifiers`，按父组件写的修饰符决定怎么处理更新值。

**追问**

- Vue3 里 `v-model` 还能用在原生输入框上吗：能。原生元素仍然按控件类型走 `value`、`checked` 等绑定，组件才走 `modelValue` 约定。
- 为什么子组件不能直接改 `modelValue`：它是 props。应通过 `update:modelValue` 通知父组件改，保持单向数据流。

## 24. keep-alive 缓存过多有什么问题？`activated` 和 `deactivated` 做什么？

**先答**

`keep-alive` 缓存太多时，组件实例、DOM 和内部状态会一起留在内存里，页面会越来越重，旧数据也更容易过期。要用 `include`、`exclude`、`max` 限制范围。被缓存的组件切走时进入失活，回来时再激活，对应 `deactivated` 和 `activated`。需要回来就刷新的数据，放在 `activated` 里处理。

**深入**

第 11 题讲过 `keep-alive` 用来保留列表筛选和滚动位置。缓存一旦放开，问题会很快出现：

- 内存上涨。后台系统标签页很多时，每个缓存页都可能带着表格数据和组件实例
- 数据过期。用户离开很久再回来，看到的还是旧列表
- 副作用还在跑。定时器、轮询、窗口监听如果只在 `mounted` 里开、在 `unmounted` 里关，缓存页切走后它们可能还活着
- 状态串页。详情类页面如果也被缓存，换了一个 id 仍可能看到上一条记录

控制手段：

- 只缓存真正需要“返回后还在”的列表页
- 设置 `max`，超出后按最近最少使用淘汰
- `include` / `exclude` 匹配组件 `name`。`script setup` 在较新版本会按文件名推断名字，但仍建议需要缓存的页面显式声明
- 路由 `meta.keepAlive` 只决定要不要缓存，过期策略还要页面自己做

`activated` 和 `deactivated` 的分工：

- `activated`：组件被激活时触发。首次挂载时也会走一次。适合恢复滚动、按脏标记重新请求
- `deactivated`：组件被缓存收起时触发。真正卸载时也会走。适合暂停轮询、保存临时草稿

缓存页再次进入时，通常不会再走 `mounted`。如果把“每次进来都要做的事”只写在 `mounted`，第二次回来就不会执行。

**追问**

- 为什么缓存页改了数据，返回列表还是旧的：列表被缓存了，不会自动重新请求。可以在 `activated` 里按时间或标记刷新，也可以在编辑成功后主动清掉列表缓存。
- `deactivated` 里要不要清掉全部状态：看页面目标。要保留筛选就只暂停副作用。这个页面已经不该再被记住时，应从缓存里排除，让它正常卸载。

## 25. Teleport 做什么？

**先答**

`Teleport` 把一段模板渲染到当前组件 DOM 层级之外的指定位置，常见目标是 `body`。弹窗、抽屉、全局提示经常被父级的 `overflow`、`transform`、层叠上下文影响，挪出去后布局更稳。它只改变真实 DOM 的落点，逻辑上仍属于原来的组件树，组件事件、插槽、`provide` / `inject` 都还按原来的父子关系走。

**深入**

```html
<Teleport to="body">
  <div class="modal">...</div>
</Teleport>
```

`to` 可以是 CSS 选择器，也可以是真实 DOM 节点。目标节点在 `Teleport` 挂载时必须已经存在。多个 `Teleport` 指向同一目标时，后挂载的内容排在后面。

适合用它的情况：

- 弹层写在局部组件里，但视觉上要盖住整页
- 祖先节点有 `transform`、`filter`、`perspective`，导致 `position: fixed` 不再相对视口
- 父级 `overflow: hidden` 把下拉层裁掉了

注意点：

- 传送出去后，父组件 scoped 样式如果依赖 DOM 父子选择器，可能选不中。组件自己的 scoped 属性通常还在，但全局布局样式要按新位置检查
- `disabled` 为真时，内容会留在原来的位置渲染，适合按条件决定要不要传送
- Vue 3.5 起可以用 `defer`，等同一轮挂载里稍后再出现的目标节点
- 服务端渲染时，传送目标要和客户端约定一致，否则水合会对不上
- Vue2 没有内置 `Teleport`，老项目常用 portal 类库做同类事情

`Teleport` 解决的是渲染位置，不负责弹层的开关状态、焦点管理和滚动锁定。这些仍要组件自己处理。

**追问**

- 传送到 `body` 后，点击事件还会冒泡到原父组件吗：Vue 的组件事件仍按组件树传递。真实 DOM 事件则按新的 DOM 位置走。两者不要混为一谈。
- 为什么目标节点还不存在会出问题：`Teleport` 挂载时就要找到落点。目标如果也是 Vue 稍后才渲染出来的，要么把目标提前放到页面上，要么在支持的版本里用 `defer`。

## 26. 样式 scoped 原理是什么？

**先答**

`scoped` 会给当前组件生成唯一属性，例如 `data-v-f3f3eg9`，编译后的选择器带上这个属性，模板里的元素也会打上同样标记。这样样式主要作用在本组件内。它靠属性选择器做隔离，子组件内部默认进不去。要改子组件内部结构时，再用深度选择器。

**深入**

一段 scoped 样式：

```css
.example { color: red; }
```

编译后接近：

```css
.example[data-v-f3f3eg9] { color: red; }
```

对应元素会带上 `data-v-f3f3eg9`。别的组件即使也有 `.example`，只要没有这个属性，就不会被这条规则命中。

还要知道这些边界：

- 子组件的根节点会同时带上父组件和子组件的 scoped 属性，所以父组件可以给子组件根节点写布局样式
- 子组件内部节点默认不受父组件 scoped 影响
- 插槽内容由父组件提供，默认算父组件的作用域。子组件如果要给插槽内容写样式，用 `:slotted()`
- `v-html` 插进去的 DOM 没有这些属性，普通 scoped 选择器选不中，必要时用深度选择器
- 只想让某一条规则变成全局，用 `:global()`

深度选择器在 Vue3 里推荐 `:deep(.child)`。Vue2 项目里还能看到 `>>>`、`/deep/`、`::v-deep`。深度选择器一多，scoped 的隔离就被打开了，改第三方组件时要收窄选择范围。

scoped 不会替代类名设计。像 `p { color: red }` 这种元素选择器，加上属性选择器后匹配成本更高。组件样式尽量写类名。递归组件里写 `.a .b` 这类后代选择器时，也可能误伤内部同样结构的节点。

**追问**

- scoped 能防止组件样式被外部全局 CSS 覆盖吗：隔离的是“我的样式少泄漏出去”。外部如果写了更高优先级的全局规则，仍然可能盖进来。
- 为什么改 UI 库内部样式经常要 `:deep`：那些内部节点属于子组件，没有当前组件的属性标记。不加深度选择器，父组件的 scoped 规则进不去。

## 27. Vue2 为什么检测不到对象新增属性？Vue3 为什么不再需要 `$set`？

**先答**

Vue2 用 `Object.defineProperty` 把已经存在的属性改成 getter 和 setter。初始化之后再给对象加一个新字段，这个字段没有被定义成响应式，赋值不会通知视图。所以 Vue2 要用 `Vue.set` 或 `this.$set`。Vue3 用 Proxy 代理整个对象，新增、删除、改数组下标都能拦截，直接赋值即可，一般不再需要 `$set`。

**深入**

Vue2 初始化 `data` 时，只会处理当时已经有的 key。之后这样写：

```js
this.user.age = 18; // user 上原来没有 age，视图可能不更新
this.$set(this.user, 'age', 18); // 补上响应式并触发更新
```

同样的限制还有：

- `delete this.user.age` 默认检测不到，要用 `Vue.delete` 或 `this.$delete`
- 直接改数组下标、直接改 `length`，默认检测不到
- `push`、`splice`、`pop` 这些变异方法被重写过，所以这些方法能触发更新

绕过去的办法还有：先把字段写进 `data`，或者换一个新对象整体赋值。`$set` 适合“这个 key 事先不确定，运行时才出现”。

Vue3 的 Proxy 可以拦截 `set`、`deleteProperty`、`has` 等操作。对象后来新增字段、删除字段，数组按下标修改，都能进入依赖更新。所以 Vue3 去掉了 `$set` / `$delete` 这套补丁 API。

Vue3 里仍会“看起来没更新”的情况，通常已经不是新增属性检测问题：

- 改的是解构后丢失响应式的普通变量
- 改的是 `toRaw` 拿到的原始对象，或 `markRaw` 标记过的对象
- 整个 `reactive` 对象被换成了一个新的普通引用

**追问**

- Vue2 里 `this.list[0] = item` 为什么不行：数组下标没有按普通对象那样逐个做成响应式，直接按下标赋值不会走那套 setter。可用 `splice`，或 `this.$set(this.list, 0, item)`。
- Vue3 还要不要先在 data 里声明所有字段：响应式检测上通常不必。接口字段很多时，仍建议给表单一个清楚的初始结构，方便阅读和类型约束。

## 28. 父子组件生命周期顺序怎么理解？

**先答**

挂载时，父组件先开始创建和挂载，再轮到子组件创建、挂载；子组件挂载完成后，父组件才进入自己的 `mounted`。更新时，父组件先 `beforeUpdate`，子组件更新完，父组件再 `updated`。卸载时，父组件先开始卸载，子组件先卸完，父组件最后卸完。所以父组件 `mounted` 时，同步子组件通常已经在页面上了。

**深入**

以常见的同步父子组件为例，挂载顺序是：

1. 父 `beforeCreate`、父 `created`
2. 父 `beforeMount`
3. 子 `beforeCreate`、子 `created`、子 `beforeMount`、子 `mounted`
4. 父 `mounted`

原因是：父组件要先完成自身创建，渲染函数里才会遇到子组件。子组件挂载完成，父组件的这次挂载才算结束。所以“先有父，后有子”说的是开始阶段；“子先挂完，父再挂完”说的是完成阶段。

更新顺序：

1. 父 `beforeUpdate`
2. 子 `beforeUpdate`、子 `updated`
3. 父 `updated`

卸载顺序：

1. 父 `beforeUnmount`（Vue2 是 `beforeDestroy`）
2. 子 `beforeUnmount`、子 `unmounted`
3. 父 `unmounted`（Vue2 是 `destroyed`）

理解这个顺序，是为了判断什么时候能碰 DOM、什么时候该清理：

- 父组件 `mounted` 里访问子组件 DOM，同步子组件一般已经就绪
- 子组件 `mounted` 里，父组件的 `mounted` 还没执行
- 多个兄弟子组件按模板顺序依次挂载

有几种情况会打乱“父 mounted 时子一定在”：

- 子组件被 `v-if` 挡住，当时根本没创建
- 子组件是异步组件，还在加载
- Vue3 的异步 `setup`、`Suspense` 会让子树更晚完成

`keep-alive` 缓存时，切走不一定卸载，而是 `deactivated`。这时不要按普通卸载顺序去理解。

**追问**

- 为什么不要在父 `created` 里拿子组件 DOM：这时父组件自己都还没挂载，子组件更没有进入页面。
- 卸载时为什么要先清子组件：子组件可能还持有定时器、订阅。父先卸完而子还在，容易出现回调打到已经不该存在的树上。

## 29. 自定义指令适合什么？

**先答**

自定义指令适合复用底层 DOM 操作，例如自动聚焦、点击外部关闭、权限不足时移除按钮、图片懒加载。它直接拿到元素，适合“行为贴在某个节点上”。能用组件、组合函数或普通事件完成的交互，优先用那些方式。指令里加了监听，卸载时一定要拆掉。

**深入**

指令的价值是把 DOM 细节从业务组件里抽出去。一个输入框写上 `v-focus`，挂载后自动聚焦，比每个页面都写一遍 `mounted` 更干净。

```js
app.directive('focus', {
  mounted(el) {
    el.focus();
  },
});
```

适合做成指令的，通常同时满足：

- 逻辑主要是操作 DOM，几乎不产出新的界面结构
- 同一行为会贴到很多不同元素上
- 用组件包裹反而会破坏原来的标签语义或样式

不太适合的：

- 需要自己的模板、状态和子组件，这时应做成组件
- 复杂业务流程、请求、表单校验
- 只在一个页面用一次的临时逻辑

钩子方面，Vue2 是 `bind`、`inserted`、`update`、`componentUpdated`、`unbind`。Vue3 改成和组件生命周期更接近的 `created`、`beforeMount`、`mounted`、`beforeUpdate`、`updated`、`beforeUnmount`、`unmounted`。迁移时不要按旧名字硬套。

权限指令只能改善界面，不能当安全边界。按钮从页面上拿掉后，用户仍可能直接调接口。

指令回调里同样要清理：

- `mounted` 里加的事件，在 `unmounted` 里移除
- 观察器、定时器也要在卸载时断开
- `updated` 里不要无条件重绑，否则会重复监听

**追问**

- 指令和组合函数怎么选：组合函数更适合复用带状态的逻辑。指令更适合“这个 DOM 节点需要某种浏览器行为”。自动聚焦用指令很合适，列表请求复用用组合函数更合适。
- 为什么 Vue3 还要改指令钩子名：为了和组件生命周期对齐，减少两套时机名称。从 Vue2 迁过来时，要把 `inserted` 对到 `mounted`，把 `unbind` 对到 `unmounted`。

## 30. 异步组件和路由懒加载怎么做？

**先答**

异步组件用动态 `import()` 按需加载，Vue3 里通常再包一层 `defineAsyncComponent`。路由懒加载就是把页面组件写成 `() => import('...')`，让打包工具按路由拆包。首屏只加载当前页需要的代码。加载中、失败重试和超时要提前设计，避免用户停在空白页。

**深入**

异步组件适合不常打开的大弹层、按权限才出现的面板：

```js
import { defineAsyncComponent } from 'vue';

const HeavyDialog = defineAsyncComponent(() =>
  import('./HeavyDialog.vue')
);
```

`defineAsyncComponent` 还可以配置加载中组件、失败组件、延迟显示 loading 的时间、超时时间。它会把 props 和插槽传给真正加载完成的内部组件，所以调用方可以先按普通组件用。

路由懒加载是同一思路用在页面上：

```js
const routes = [
  {
    path: '/orders',
    component: () => import('../views/OrderList.vue'),
  },
];
```

这样做的收益是首包更小。后台系统页面多时，尤其明显。注意这些实践：

- 登录后很快就会进的首页，可以不拆，或单独做预加载
- 同一业务下特别碎的小组件，不必每个都懒加载，否则请求次数过多
- 动态 `import()` 的路径要能被打包工具静态分析。路径完全由运行时拼出来时，可能拆包失败
- 发版后旧页面还开着，再去加载已经被替换掉的 chunk，会出现加载失败。路由 `onError` 里可以提示刷新

Vue2 里局部异步组件常见写法是 `() => import('./Comp.vue')`，也可以配 `loading`、`error`、`delay`、`timeout`。Vue3 把这套能力收进了 `defineAsyncComponent`。需要等异步组件时，还可以配合 `Suspense` 显示兜底内容。`Suspense` 负责等待期间的展示，加载失败仍要靠异步组件自己的错误态或路由错误处理。

**追问**

- 路由懒加载后为什么第一次进入会顿一下：当前页的 JS 这时才下载和执行。可以用路由守卫里的进度条，或对下一步很可能会去的页面做预取。
- 异步组件和 `v-if` 一起用有什么好处：组件真正要渲染时才加载。只把组件注册成异步、但一进页面就渲染，拆包收益会小很多。

## 31. Vue 错误处理怎么做？

**先答**

接口错误在请求处或统一拦截器里处理，给用户明确提示。组件渲染和侦听器里的异常，可以用 `errorCaptured` 或 `onErrorCaptured` 就近兜住，再用全局 `errorHandler` 做上报。Vue3 还能接到更多生命周期和事件处理里的错误。错误处理要区分“可恢复的业务失败”和“页面已经坏了”，同时准备降级界面，避免整页白屏。

**深入**

先按错误来源分开：

- 请求失败、校验失败：这是业务流程，`try/catch` 后提示即可
- 某个组件渲染炸了：用错误边界挡住，别让整页一起挂
- 未知异常：全局收集，带上页面、用户、版本信息上报

Vue3 的全局入口是：

```js
app.config.errorHandler = (err, instance, info) => {
  report(err, info);
};
```

Vue2 对应的是 `Vue.config.errorHandler`。Vue2 的全局处理主要覆盖组件渲染函数和侦听器里的未捕获错误；事件方法里的异常，很多时候还要自己 `try/catch`。Vue3 的捕获范围更大，包括渲染、事件处理、生命周期、`setup`、侦听器、自定义指令和过渡钩子。`info` 用来判断错误发生在哪一类钩子里。生产环境这个字段可能是缩短后的代码。

组件级兜底：

```js
export default {
  errorCaptured(err, instance, info) {
    this.hasError = true;
    return false; // 阻止继续向上传
  },
};
```

`errorCaptured` 适合包在布局或高风险模块外。返回 `false` 表示这个错误已经处理，不再继续向上冒泡。返回其他值时，错误还会继续传给父级和全局处理。

还要补上 Vue 不一定能接到的部分：

- `setTimeout`、原生事件、脱离 Vue 调用栈的 Promise，不一定会进 `errorHandler`
- 路由懒加载失败走 `router.onError`
- 接口 401、403 适合在拦截器里统一处理，页面不要各写一套

全局处理负责上报和兜底提示。具体字段错了、库存不足了，仍应在业务代码里给出可理解的反馈。

**追问**

- 为什么有了全局 `errorHandler` 还要 `errorCaptured`：全局处理偏上报和最后兜底。局部错误边界可以只替换坏掉的那一块，页面其余部分继续可用。
- 错误处理里再抛错怎么办：上报逻辑自己要足够稳。上报失败时至少保证控制台和用户提示还在，避免错误处理再制造第二次崩溃。

## 32. 二次封装组件时如何透传属性和事件？

**先答**

二次封装时，自己消化需要统一处理的 props 和事件，其余原样交给内部组件。Vue3 里未声明的属性和监听器都会进 `$attrs`，用 `v-bind="$attrs"` 透传。内部根节点如果不是外壳根节点，要关掉 `inheritAttrs`，再手动绑到真正的目标上。插槽也要一起转下去，否则原组件的扩展点会丢。

**深入**

包一层 `BaseTable` 时，常见目标是统一空状态、分页和加载，同时保留原表格的大部分能力。

Vue3 推荐写法：

```vue
<script setup>
// Vue 3.3+；更早版本需要另写一段普通 script 声明 inheritAttrs
defineOptions({ inheritAttrs: false });
</script>

<template>
  <div class="table-wrap">
    <InnerTable v-bind="$attrs">
      <template v-for="(_, name) in $slots" #[name]="slotProps">
        <slot :name="name" v-bind="slotProps || {}" />
      </template>
    </InnerTable>
  </div>
</template>
```

关键规则：

- 已经在 `defineProps`、`props` 里声明的，不会再出现在 `$attrs`
- 已经在 `emits` 里声明并自己监听的事件，也不会再作为透传监听留下
- Vue3 的 `$attrs` 包含 `class`、`style` 和 `onXxx` 监听。Vue2 的监听器在 `$listeners`，属性和事件要分别 `v-bind="$attrs"`、`v-on="$listeners"`
- 单根组件默认会把 `$attrs` 落到根节点。外壳如果多包了一层 `div`，这些属性和点击监听可能落到外壳上，内部真正的按钮或输入框反而收不到
- 多根组件不会自动继承，必须显式指定落到哪个节点

`class` 和 `style` 会合并，所以外壳和内部节点都可能需要它们。其他属性更适合只落到内部真实控件上。

还要透传这些扩展点：

- 插槽，包括作用域插槽的数据
- 内部组件对外暴露的方法。父组件还要调用时，用模板 `ref` 转出去，`script setup` 里再 `defineExpose`
- `v-model`。封装输入组件时，继续遵守当前版本的 `modelValue` 或 `value` 约定

不要为了省事把所有 props 都重新声明一遍。声明过的属性会被封装层吃掉，调用方再传就进不了内部组件。

**追问**

- 为什么封装后 `placeholder` 不生效：它可能被落到外层 `div` 上了。关掉自动继承，再绑到内部输入框。
- `useAttrs()` 能拿来做侦听吗：`$attrs` 会保持最新，但它本身不是拿来当响应式数据侦听的。要根据某个透传值做逻辑时，把它声明成 props 更合适。

## 33. Vue 和 TypeScript 配合要注意什么？

**先答**

Vue3 本身用 TypeScript 写成，组合式 API 和 `script setup` 的推断也更完整。组件对外合同要写清：props、事件、插槽、暴露方法和 store。模板类型检查靠 `vue-tsc`，不能只靠普通 `tsc`。Vue2 项目要靠 `defineComponent`、`PropType` 这类辅助，推断能力会弱一些。

**深入**

`script setup` 里常见写法：

```vue
<script setup lang="ts">
const props = withDefaults(defineProps<{
  title: string;
  count?: number;
}>(), {
  count: 0,
});

const emit = defineEmits<{
  (e: 'change', value: string): void;
}>();
</script>
```

要注意这些点：

- `defineProps` 的类型写法和运行时声明可以分开。需要默认值、校验时，用 `withDefaults`，或继续写运行时对象
- 对象、数组类型的 props，运行时仍要考虑默认值工厂，避免多实例共享
- 事件用 `defineEmits` 声明后，模板和脚本里的事件名能被检查
- 模板 `ref` 拿到的组件实例，在 `script setup` 下默认拿不到内部绑定。要调用方法，子组件先 `defineExpose`，父组件再给实例写类型
- `ref` 包基本类型时通常能自动推断。空值、联合类型、组件实例要显式写泛型，例如 `ref<HTMLInputElement | null>(null)`
- `reactive` 更适合结构稳定的对象。后续会整体替换时，用 `ref` 更省事
- `provide` / `inject` 用 `InjectionKey`，避免注入结果变成 `unknown` 或任意类型
- Pinia 的 state、getter、action 把类型写在 store 定义里，组件侧就能跟着推断。解构状态时用 `storeToRefs`

工程上还要配齐：

- SFC 使用 `lang="ts"`
- 用 `vue-tsc` 做包含模板的类型检查
- 路径别名、环境变量、`.vue` 模块声明和构建工具保持一致

Vue2 + TypeScript 也能做，但 `this` 上的类型、模板推断都更绕。维护成本高时，优先在 Vue3 组合式写法里把类型补齐。

**追问**

- 为什么编辑器不报模板里的类型错：很多项目只开了脚本检查。模板检查需要 Vue 语言插件和 `vue-tsc`。
- `PropType` 现在还要不要：Vue3 纯类型声明的 `defineProps` 常常可以不用它。仍写运行时 props 对象，或维护 Vue2 项目时，复杂对象类型还是靠 `PropType` 补上。

## 34. Vue3 的静态提升和补丁标记是什么？

**先答**

这是 Vue3 编译器做的更新优化。静态提升把不会变的节点提到渲染函数外，之后复用同一份虚拟节点，跳过重复创建和比对。补丁标记会在动态节点上记下“这里到底什么会变”，例如文本、class、某个属性。运行时按标记只做必要更新。`v-if`、`v-for` 还会形成块，让更新时主要遍历动态后代。

**深入**

Vue2 的更新更接近整棵树按常规方式比对。Vue3 在编译阶段已经能看出模板里哪些是静态的、哪些绑了数据。

静态提升的效果是：

- 纯静态的文本、元素，第一次渲染后缓存起来
- 再次渲染时直接复用，不必重新创建虚拟节点
- 连续足够多的静态节点，还可以收成一块静态结构

补丁标记解决的是动态节点怎么少做功。编译结果里会带上标记，告诉运行时这个节点只需要检查文本，或只需要检查 class。一个节点如果同时有多种动态绑定，标记会合并。运行时用这些信息走更快的更新路径。

块和树展平是配套优化。一个结构稳定的模板会作为块，块里只收集带补丁标记的动态后代。更新时主要看这些动态节点。`v-if`、`v-for` 会切开新的块，因为它们会改变结构。

这些优化解释了 Vue3 为什么在更新阶段常常更省，但不能推出“只要升到 Vue3，页面就一定更快”。实际收益还取决于：

- 模板是否足够静态，动态绑定是否集中
- 列表规模、组件粒度和是否做了分页、虚拟滚动
- 有没有大量运行时才能确定的结构，导致编译器帮不上忙

手写渲染函数、过度使用不稳定的动态结构，会让这些编译优化变弱。业务上仍要控制更新范围，大列表该分页还是分页。

**追问**

- 静态提升和 `v-once` 有什么差别：静态提升是编译器自动做的，针对本来就不会变的节点。`v-once` 是开发者明确告诉 Vue，这块内容渲染一次后就按静态处理。
- 为什么说补丁标记依赖模板编译：标记来自编译器对模板的分析。完全手写渲染函数时，这些提示默认不存在，更新路径会更保守。

## 35. `setup` 里能拿到 `this` 吗？

**先答**

`setup` 和 `<script setup>` 里拿不到组件实例上的 `this`。官方文档写明：`setup()` 执行时，`this` 的值是 `undefined`。需要的数据从 `setup(props, context)` 的参数来，生命周期、侦听和注入则通过组合式 API 绑定到当前组件。Options API 的 `methods`、计算属性和生命周期钩子里，`this` 仍然指向组件实例。

**深入**

`setup` 在组件实例初始化阶段执行，此时 `data`、`computed`、`methods` 还没有挂到实例上。Vue 有意不把实例暴露给 `setup`，避免组合式写法和选项式写法互相缠在一起。所以下面这些写法都不成立：

```js
export default {
  setup() {
    console.log(this); // undefined
    // this.count 会直接报错
  },
};
```

`<script setup>` 会编译成 `setup()`，规则相同。顶层变量靠编译暴露给模板，脚本里直接用这些绑定即可。

`setup` 能用的入口主要有两类：

- 第一个参数 `props`：响应式，父组件更新后这里会跟着变。解构会丢响应式，需要拆字段时用 `toRefs` 或 `toRef`
- 第二个参数 `context`：`attrs`、`slots`、`emit`、`expose`。`context` 本身可以解构；`attrs` 和 `slots` 要按属性访问，它们不是响应式对象

生命周期写成 `onMounted`、`onUnmounted`，在 `setup` 同步执行期间调用，才能挂到当前实例。写进 `setTimeout` 或请求回调里，会丢上下文。

Options API 仍然能和 `setup` 共存：选项式代码可以读到 `setup` 返回的绑定，`setup` 里却读不到 `this.xxx`。混用时，组合式这边只通过参数和返回值交接数据。

库代码偶尔会用 `getCurrentInstance()` 取当前实例。业务组件不要靠它拿 `data`、改 `$refs` 或调方法，来源难追踪，升级也更脆。

面试里还常把两件事和 `this` 搅在一起：

- Options API 的方法如果写成箭头函数，`this` 也不会指向组件实例，因为箭头函数没有自己的 `this`
- `data` 也必须是普通函数。写成箭头函数后，同样拿不到实例

Vue 2.7 内置的 Composition API 里，`setup` 同样没有组件 `this`。从 Vue2 选项式迁过来时，要把 `this.xxx` 改成显式的 `ref`、`props` 和导入函数。

**例子**

```js
export default {
  props: { title: String },
  setup(props, { emit }) {
    function submit() {
      emit('submit', props.title);
    }
    return { submit };
  },
};
```

**追问**

- `setup` 里为什么还能用 `onMounted`：这些钩子会读取当前正在初始化的组件实例，所以必须在 `setup` 同步执行时注册。它们不依赖你手里有没有 `this`。
- 父组件用模板 `ref` 拿到的是什么：那是子组件的公开实例。Options API 和普通 `setup` 会暴露返回值；`<script setup>` 默认不暴露内部绑定，需要时再用 `defineExpose`。

## 36. `defineProps` 和 `defineEmits` 做什么？

**先答**

它们是 `<script setup>` 里的编译宏，用来声明组件接收哪些 props、会发出哪些事件。编译后会变成真正的 `props` 和 `emits` 选项，并且能带上 TypeScript 推断。它们只在 `<script setup>` 里可用，不需要手动 import。普通 `setup()` 函数里仍然写 `props` 选项，并从上下文里拿 `emit`。

**深入**

组件对外合同要写清楚。`<script setup>` 里用这两个宏，模板和脚本都能拿到声明结果：

```vue
<script setup>
const props = defineProps({
  title: { type: String, required: true },
  count: { type: Number, default: 0 },
});

const emit = defineEmits(['change', 'close']);

function onSave() {
  emit('change', props.title);
}
</script>
```

编译宏有几条硬规则：

- 只能写在 `<script setup>` 顶层，不能放进函数或条件分支
- 运行时声明和纯类型声明只能选一种，两种写在一起会编译失败
- 传入的选项会被提升到模块作用域，所以不能引用 `setup` 里的局部变量；可以引用同文件的 import
- `defineProps` 的返回值是响应式的只读 props。子组件里直接改 props 会在开发环境收到警告

TypeScript 项目更常见纯类型写法：

```ts
const props = defineProps<{
  title: string;
  count?: number;
}>();

const emit = defineEmits<{
  change: [value: string];
  close: [];
}>();
```

纯类型声明时，编译器会尽量生成对应的运行时校验。需要默认值时，Vue 3.5 之前常用 `withDefaults`；Vue 3.5 起也可以对 `defineProps` 的解构结果写默认值，并且解构出来的变量会保持响应式。更早的版本里，解构 props 会丢响应式，脚本里应继续写 `props.title`。

`defineEmits` 的价值不只是拿到 `emit` 函数。声明过的事件名能被类型检查，二次封装时也更容易分清哪些事件要自己处理、哪些继续透传。没有在 `emits` 里声明的监听，在 Vue3 里会落到 `$attrs` 上。

普通 `<script>` 加 `setup()` 时，不要调用这两个宏。props 写在组件选项里，事件用 `setup(props, { emit })`。

**例子**

```vue
<script setup lang="ts">
const props = withDefaults(defineProps<{
  modelValue: string;
  disabled?: boolean;
}>(), {
  disabled: false,
});

const emit = defineEmits<{
  'update:modelValue': [value: string];
}>();
</script>
```

**追问**

- 为什么 `defineProps` 不能引用 `setup` 里的变量：编译器要把 props 声明提升出去，局部变量那时还不存在。校验函数如果要复用，先放到模块作用域或单独文件再 import。
- 没写 `defineEmits` 时事件还能发出去吗：运行时往往仍能 `emit`，但类型、文档和透传行为都会变差。组件库和业务封装都应显式声明。

## 37. `defineExpose` 什么时候用？

**先答**

`<script setup>` 组件默认是封闭的。父组件通过模板 `ref` 拿到的实例，看不到子组件内部声明的绑定。只有父组件必须调用子组件方法，例如 `focus`、`validate`、`reset` 时，才用 `defineExpose` 把这些方法公开出去。日常父子通信仍优先 props 和事件。

**深入**

Options API 里，`data`、`computed`、`methods` 默认都会出现在组件实例上，父组件拿 `ref` 就能调用。`<script setup>` 改成默认关闭，是为了避免父组件随手改子组件内部状态，把数据流弄乱。

```vue
<!-- SearchInput.vue -->
<script setup>
import { ref } from 'vue';

const inputRef = ref(null);

function focus() {
  inputRef.value?.focus();
}

defineExpose({ focus });
</script>

<template>
  <input ref="inputRef">
</template>
```

```vue
<script setup>
import { ref } from 'vue';
import SearchInput from './SearchInput.vue';

const searchRef = ref(null);

function focusSearch() {
  searchRef.value?.focus();
}
</script>

<template>
  <SearchInput ref="searchRef" />
  <button @click="focusSearch">聚焦</button>
</template>
```

暴露时注意：

- `defineExpose` 也是编译宏，只在 `<script setup>` 里用
- 暴露出去的 `ref` 会像普通实例一样自动解包，父组件拿到的 `b` 是值，不是 `{ value: ... }`
- 只暴露稳定的命令式方法，少暴露可写状态
- 二次封装时，如果父组件还要调内部组件方法，封装层要再 `defineExpose` 转出去

普通 `setup()` 的行为不同：`setup` 返回的对象默认会暴露给父组件。如果也想收窄公开面，调用上下文里的 `expose({ focus })`。一旦调用了 `expose`，没列进去的返回值就不会再公开。

能用声明式方式完成的，不要改成父组件抓实例。输入值用 `v-model`，提交结果用事件。模板 `ref` 适合处理焦点、滚动、校验这类必须碰实例的动作。

**追问**

- 父组件拿到了子组件 `ref`，为什么调不到内部方法：`<script setup>` 默认不暴露内部绑定。先让子组件 `defineExpose` 公开对应方法，再确认调用发生在子组件挂载之后。
- Options API 子组件要不要 `defineExpose`：不需要。那是 `<script setup>` 的宏。Options API 通过实例本身暴露方法和数据。

## 38. `shallowRef` 和 `shallowReactive` 适合什么？

**先答**

它们都只做浅层响应。`shallowRef` 只追踪 `.value` 有没有被整体替换，里面的属性改了不会自动更新。`shallowReactive` 只让对象第一层属性变成响应式，嵌套对象保持原样。适合很大的列表和按不可变方式整体替换的数据。图表、地图这类外部实例，更常见的做法是再配合 `markRaw`。深层数据如果还要驱动界面，就继续用普通的 `ref` 或 `reactive`。

**深入**

`ref()` 遇到对象时，会把对象做成深层响应式。数据一大，递归代理的成本就会上来。浅层 API 用来主动退出这种深层转换。

`shallowRef` 的规则很具体：

```js
const state = shallowRef({ count: 1 });

state.value.count = 2; // 不会触发更新
state.value = { count: 2 }; // 会触发更新
```

如果业务必须改内部字段，又暂时不能整体替换，可以在改完后调用 `triggerRef(state)`，强制通知依赖这个浅层 `ref` 的副作用。这是补救手段，长期更稳的是约定“这份数据只整体替换”。

`shallowReactive` 只代理根属性：

```js
const state = shallowReactive({
  foo: 1,
  nested: { bar: 2 },
});

state.foo++;          // 能触发更新
state.nested.bar++;   // 不能触发更新
```

还有一个容易漏的细节：`shallowReactive` 不会自动解包属性里的 `ref`。普通 `reactive` 会解包。

适合用浅层响应的情况：

- 接口一次返回很大的只读列表，页面只替换整份数据
- 第三方库自己维护内部状态，Vue 只需要在实例被换掉时更新
- 和外部状态系统对接，避免 Vue 再深挖一层

不适合的情况：

- 表单、可编辑表格这类会频繁改内部字段的数据
- 把浅层对象再塞进深层 `reactive` 里。官方明确提醒，这样会形成深浅混杂的树，更新行为很难推理
- 期望模板直接改嵌套字段后界面立刻变

和 `markRaw` 的分工也要分清。`markRaw` 标记后，对象本身都不会再被代理。`shallowRef` 仍然是响应式引用，只是不追踪内部。图表实例更常 `markRaw`；大列表更常 `shallowRef` 后整体替换。

**例子**

```js
const rows = shallowRef([]);

async function load() {
  rows.value = await fetchRows();
}
```

**追问**

- `shallowRef` 包着数组，`push` 为什么页面没变：`push` 改的是内部数据，没有替换 `.value`。要么改成返回新数组再赋值，要么改用普通 `ref`。
- 浅层数据和 `Object.freeze` 有什么差别：冻结限制的是对象能不能改。浅层 API 限制的是 Vue 追踪到哪一层。冻结对象如果还要替换引用，仍然可以放进 `shallowRef`。

## 39. `readonly` 在 Vue 里做什么？

**先答**

`readonly` 返回原对象的只读代理。读它仍然能收集依赖，源数据变了，只读视图也会更新；通过只读代理去改属性，开发环境会警告，修改也不会按预期生效。它是深层的，嵌套对象同样只读。适合把状态交给只负责展示的子树，或作为 `provide` 出去的只读上下文。

**深入**

`readonly` 解决的是“谁可以改这份状态”。源对象继续由持有方修改，消费方只读。

```js
const original = reactive({ count: 0 });
const copy = readonly(original);

original.count++; // copy.count 也会变成 1
copy.count++;     // 开发环境警告
```

几个实现细节面试里值得讲清楚：

- 只读转换是深层的。只想锁第一层时，用 `shallowReadonly`
- 它和 `reactive` 一样会解包嵌套 `ref`，解包后的值同样只读
- `readonly` 可以包 `reactive` 对象，也可以包普通对象。包普通对象时，源对象自己仍能改，只读代理会跟着变
- props 本身就是只读的。子组件里给 props 赋值，走的是同一类约束

常见用法是 `provide` / `inject`：向下提供 `readonly(state)`，同时再提供修改函数。后代能读到最新值，改数据必须走提供方给出的入口。这样出了问题，能顺着调用栈查到是谁改的。

```js
const count = ref(0);
provide('count', readonly(count));
provide('increment', () => {
  count.value += 1;
});
```

`readonly` 是开发期和约定层面的保护，生产环境主要靠代码纪律。它也拦不住有人拿着源对象继续改。真正的权限控制仍要放在接口和业务层。

`isReadonly()` 可以判断一个值是不是只读代理。调试“为什么这里改了没反应”时，先确认拿到的是不是 `readonly` 或 props。

**例子**

```js
const form = reactive({ name: '', age: 0 });
const view = readonly(form);

// 子组件只能展示 view.name
// 保存时由父组件修改 form
```

**追问**

- `readonly` 之后还能侦听到变化吗：能。只读代理会把读取转回源对象，源对象更新后，依赖这份只读数据的副作用仍会重新执行。
- `readonly(ref)` 和 `readonly(reactive)` 有什么差别：`readonly` 包 `ref` 时，得到的是只读 `ref`，`.value` 不能改。包 `reactive` 对象时，得到的是只读对象代理。模板里两者都能读。

## 40. `watch` 的 `deep` 和 `immediate` 是什么？

**先答**

`immediate: true` 让侦听器在创建时先执行一次，这时旧值是 `undefined`。`deep: true` 会遍历对象内部，嵌套字段变化也会触发回调。初始化就要按当前值跑逻辑，例如进页拉数，用 `immediate`。确实要盯住对象内部变化时再用 `deep`。对象很大时，优先监听具体字段。

**深入**

`watch` 默认是懒执行的：源不变，回调就不跑。也默认尽量按浅层比较，具体行为取决于监听源怎么写。

`immediate` 适合“创建时就要按现有值做一次”的场景：

```js
watch(
  () => route.params.id,
  (id) => {
    fetchDetail(id);
  },
  { immediate: true },
);
```

第一次执行时没有旧值。如果回调里要对比前后 id，先处理 `oldId === undefined` 的情况。`watchEffect` 本身就会立刻执行，所以它不需要再配 `immediate`。

`deep` 的成本和陷阱更多：

- 深层侦听要遍历嵌套属性，对象越大越贵
- 因为深层变化触发时，新值和旧值常常是同一个对象引用，不能靠 `newVal !== oldVal` 判断内容变没变
- Vue 3.5 起，`deep` 还可以写成数字，表示最多向下遍历几层

监听源不同，默认深度也不同：

- 直接 `watch` 一个 `reactive` 对象时，Vue3 会隐式做成深层侦听。改内部字段也会触发
- 监听 getter，例如 `() => state.form`，默认只在 getter 返回值本身变了才触发。内部字段变了要自己加 `{ deep: true }`
- 能明确知道哪个字段会变，就写成 `() => state.form.keyword`，这样既精确又便宜

```js
watch(
  () => form.keyword,
  (keyword) => {
    fetchList(keyword);
  },
);
```

`deep` 和 `immediate` 可以一起开，但要想清楚第一次执行时对象里是不是已经有完整数据。空表单立刻发请求，常常会打出无效参数。

还要处理竞态。`immediate` 先请求一次，随后源又变了，旧请求可能后回来。按请求序号丢弃过期结果，或取消上一次请求。

第 15 题已经比较过 `watch` 和 `watchEffect`。这里记住分工即可：`immediate` 管第一次要不要跑，`deep` 管看到对象的哪一层。

**例子**

```js
watch(
  userId,
  (id, prevId) => {
    if (!id || id === prevId) return;
    fetchProfile(id);
  },
  { immediate: true },
);
```

**追问**

- 直接侦听 `reactive` 对象时，还要写 `deep: true` 吗：通常不用，Vue3 已经隐式深层侦听。真正要小心的是 getter 返回对象的写法，那种默认是浅层的。
- 为什么深层侦听里新旧值一样：回调看到的是同一个对象引用，内部字段已经被改过了。要对比具体字段，就监听那个字段，或自己保存上一次快照。

## 41. Vue 的模板编译大概做什么？

**先答**

模板编译把 Vue 模板变成渲染函数。渲染函数执行后得到虚拟节点树，运行时再据此创建或更新真实 DOM。单文件组件通常在构建阶段完成编译；如果把模板写在 HTML 里，就要带上运行时编译器，在浏览器里现场编译。Vue3 的编译器还会做静态提升、补丁标记这类优化，让后续更新少做无效比对。

**深入**

浏览器不认识 `{{ }}`、`v-if`、`v-for`。Vue 要先把这些语法编译掉。完整链路可以分成三步：

1. **编译**：模板变成渲染函数
2. **挂载**：执行渲染函数，得到虚拟节点，再生成真实 DOM，同时收集这次用到的响应式依赖
3. **更新**：依赖变化后重新执行渲染函数，对比新旧虚拟节点，把差异打到真实 DOM 上

编译器内部大致会做这些事：

- 解析模板，得到抽象语法树
- 处理指令、插值、事件和组件
- 生成渲染函数代码

所以模板里能写的表达式是有范围的，复杂逻辑应回到脚本。编译阶段也能提前发现一部分静态结构，这是模板比随手写渲染函数更利于优化的原因。

构建方式和运行时包要配对：

- 工程化项目用 `.vue` 单文件组件，编译发生在 Vite、webpack 或 Vue CLI 里。生产包通常是 runtime-only，体积更小
- 如果模板写在页面 HTML 里，或运行时才把字符串交给 Vue，就必须使用包含编译器的完整构建版本，否则模板无法变成渲染函数。Vue2 常见 `el: '#app'`，Vue3 常见 `createApp` 后挂载，现场编译的前提一样
- 手写 `h()` 或渲染函数可以跳过模板编译，灵活，但编译器优化会变弱

Vue2 和 Vue3 都走“模板到渲染函数”这条路。差别主要在编译优化力度：Vue3 能标出静态节点和动态绑定类型，运行时按标记走更快的更新路径。第 34 题已经讲过静态提升和补丁标记，这里抓住编译在整条渲染链路里的位置即可。

开发时如果模板报错，先分清是编译失败还是运行失败。标签没闭合、指令写错，常常在编译阶段就会停住。数据为空导致的报错，则发生在渲染函数执行时。

**例子**

模板：

```html
<div>{{ count }}</div>
```

编译后的渲染函数在概念上接近：

```js
function render() {
  return h('div', String(count.value));
}
```

真实产物还会带上补丁标记、缓存等细节，面试时讲清“模板会变成返回虚拟节点的函数”就够。

**追问**

- 为什么生产环境不建议用运行时编译：编译器本身有体积，现场编译也耗时间。单文件组件提前编译后，运行时只负责执行渲染函数。
- 改了模板为什么有时热更新、有时整页刷新：构建工具能替换当前组件的渲染函数时，就可以局部热更新。脚本状态结构变化太大时，才需要整页重载。

## 42. 什么是虚拟 DOM 在 Vue 里的角色？

**先答**

虚拟 DOM 是用普通 JavaScript 对象描述界面结构。Vue 的渲染函数返回这棵虚拟节点树，运行时负责挂载成真实 DOM。数据变化后，再生成新树并和旧树对比，只把必要差异更新到页面上。它让开发者用声明式模板描述结果，把直接操作 DOM 的细节交给框架。它并不保证任意页面都比手写 DOM 更快，大列表仍然要分页或虚拟滚动。

**深入**

一个虚拟节点至少包含类型、属性和子节点，概念上像这样：

```js
const vnode = {
  type: 'div',
  props: { id: 'hello' },
  children: ['你好'],
};
```

虚拟 DOM 在 Vue 里承担三件事：

- **描述结构**：组件、元素、文本、插槽都先变成虚拟节点，方便组合
- **挂载**：第一次渲染时，按这棵树创建真实节点
- **比对更新**：依赖变化后得到新树，运行时找出差异再 patch

这样做的直接好处是编程模型稳定。开发者改状态，框架负责同步视图，同一套描述也能用于服务端渲染等场景。组件更新的范围也和虚拟节点树对应：某个组件的依赖变了，通常重跑这个组件的渲染函数，再在它的子树里比对。

Vue 的实现有自己的特点。官方把它叫做编译器知情的虚拟 DOM：模板编译阶段已经知道哪些节点是静态的、哪些绑定会变，运行时可以少做全量比对。第 34 题的静态提升和补丁标记，就是这一层优化。React 一类纯运行时虚拟 DOM，默认不能依赖这种模板分析结果。

面试里容易说满的几点，建议改成更准确的表述：

- 虚拟 DOM 的核心收益是声明式和可组合，外加批量更新，不是“操作对象一定比操作 DOM 快”
- 真实 DOM 操作仍然会发生。虚拟 DOM 减少的是不必要的更新，避免每次都推倒重来
- 列表项很多时，即使比对再聪明，创建大量节点仍然贵。该分页、该虚拟列表，还是要做
- `key` 帮助识别节点身份。身份乱了，复用就会错，输入框状态也可能错位

Vue2 和 Vue3 都基于虚拟 DOM。Vue3 的运行时和编译器配合更紧，更新路径更短，但业务层的渲染成本仍然取决于节点数量和更新频率。

**例子**

```js
count.value += 1;
```

这次赋值不会立刻改文本节点。组件的渲染副作用重新执行，得到新的虚拟节点，运行时发现只有文本变了，再更新对应 DOM。同一轮里的多次修改会先合并，再一起刷新。

**追问**

- 为什么说 Vue3 的虚拟 DOM 更高效：编译器能给运行时留下静态缓存和补丁标记，更新时跳过更多无关节点。收益取决于模板写法，手写渲染函数时这些提示会变少。
- 虚拟 DOM 和响应式是什么关系：响应式决定“什么时候需要重新渲染”，虚拟 DOM 决定“重新渲染后怎么把差异落到页面上”。少了任何一边，声明式更新都不完整。

## 43. `v-once` 和 `v-memo` 有什么用？

**先答**

`v-once` 让元素或组件只渲染一次，之后更新一律跳过，整棵子树都按静态内容处理。`v-memo` 从 Vue 3.2 起可用，按一组依赖决定要不要重新渲染这块模板：依赖没变就复用上次结果。两者都是性能优化手段，适合确认不会变、或大部分时间不变的局部。依赖写错时，界面会停在旧内容上。

**深入**

普通更新里，即使数据没变，组件仍可能重新走渲染。`v-once` 和 `v-memo` 用来告诉 Vue：这块可以跳过。

`v-once` 的行为很干脆。第一次渲染完成后，这个节点和它的子节点都不再跟着数据更新：

```html
<span v-once>{{ title }}</span>

<MyPanel v-once :user="user" />
```

适合创建后就不再变化的说明文案、协议标题、一次性计算结果。如果 `title` 后来还会变，界面就会一直显示第一次的值。

`v-memo` 更灵活，它接收一个依赖数组：

```html
<div v-memo="[valueA, valueB]">
  {{ valueA }} - {{ valueB }}
</div>
```

`valueA`、`valueB` 都没变时，这块子树跳过更新。空数组 `v-memo="[]"` 的效果等同于 `v-once`。

官方把它定位成微优化，大多数页面用不到。最常见的适用场景是很长的 `v-for` 列表，例如超过一千项，并且每次只有少数项的选中态变化：

```html
<div
  v-for="item in list"
  :key="item.id"
  v-memo="[item.id === selected]"
>
  <ExpensiveRow :item="item" :selected="item.id === selected" />
</div>
```

这样只有“从选中变成未选中”或反过来的那一项需要更新。和 `v-for` 一起用时，`v-memo` 必须写在同一个节点上，写到循环内部的子节点上不会按预期工作。列表项有 `:key` 时，不必再把 `item.id` 塞进依赖数组。

使用时守住这几条：

- 先确认真有性能问题，再考虑这两个指令
- 依赖数组必须写全。漏了会跳过该发生的更新
- 它们优化的是更新阶段，替代不了分页、虚拟列表和合理的组件拆分
- Vue3 编译器已经会自动提升静态节点。`v-once` 是开发者明确指定“以后都当静态”，两者不是同一件事

Vue2 有 `v-once`，没有 `v-memo`。

**追问**

- `v-once` 包住的组件，后面父组件再传新 props 会怎样：这块会被当成静态内容跳过更新，界面停在第一次渲染的结果。需要跟着父级数据变的组件，不要加 `v-once`。
- `v-memo` 和计算属性缓存有什么不同：计算属性缓存的是一个值。`v-memo` 缓存的是一块模板对应的虚拟节点和更新结果。展示派生值用计算属性，跳过一大块模板更新才考虑 `v-memo`。

## 44. 动态组件 `component :is` 做什么？

**先答**

`<component :is="...">` 用来在同一个位置按条件切换组件。`:is` 可以是已注册组件的名字，也可以是导入进来的组件对象。切换时，旧组件默认会卸载，新组件重新挂载。标签页、步骤条、按类型切换的详情面板都适合这样写。需要保留切走页面的状态时，外面再包 `keep-alive`。

**深入**

静态写死多个组件再用 `v-if` 也能切换。动态组件把“当前该显示谁”收成一个值，模板更短，也方便和配置表、权限结果配合。

```vue
<script setup>
import { ref } from 'vue';
import TabProfile from './TabProfile.vue';
import TabOrders from './TabOrders.vue';

const current = ref(TabProfile);
const tabs = {
  profile: TabProfile,
  orders: TabOrders,
};
</script>

<template>
  <button @click="current = tabs.profile">资料</button>
  <button @click="current = tabs.orders">订单</button>
  <component :is="current" />
</template>
```

`:is` 常见取值：

- 组件对象：`<script setup>` 里最直接，导入后放进 `ref` 或普通变量即可
- 已注册组件名字符串：全局注册或 Options API 的 `components` 里能按名字找到
- 原生标签名：也可以渲染成普通 HTML 元素

切换时的生命周期要心里有数。默认情况下，切走就卸载，切回来重新创建，内部输入、滚动位置、未保存表单都会丢。这和 `v-if` 切换组件是同一类行为。

```html
<keep-alive>
  <component :is="current" />
</keep-alive>
```

`keep-alive` 会缓存实例，切回来走 `activated`。后台多页签、向导步骤如果希望保留状态，这样配。缓存要设上限，细节见第 11 题和第 24 题。

动态组件还可以继续接收 props、事件和插槽，写法和普通组件一样。父组件把当前面板需要的数据传进去即可。如果几个面板的数据结构完全不同，更清楚的做法是各自做成独立组件，由 `:is` 只负责选择。

和相近能力的分工：

- `v-if`：条件为假时整块不渲染，适合开关
- 动态组件：同一个出口在多个组件之间切换
- 插槽：外壳固定，内部某一块内容由父组件填
- 路由的 `<router-view>`：按 URL 切换页面组件，本质上也是动态渲染，只是选择权在路由表

Vue2 里动态组件同样用 `<component :is>`。当时还常见用 `is` 解决 DOM 模板解析限制，例如在表格里写自定义组件。Vue3 单文件组件里这类限制少很多，面试时把 `:is` 的主用途讲成“动态切换组件”即可。

**追问**

- `:is` 传字符串却渲染不出来：当前组件作用域里找不到这个名字。`<script setup>` 优先传组件对象；如果坚持传名字，先确认已经注册。
- 动态组件切换后请求为什么又发了一次：默认会卸载重建，`mounted` 或 `onMounted` 会再跑。要保留实例就加 `keep-alive`，并在 `activated` 里决定要不要刷新。

## 45. Vue 自定义指令的钩子有哪些？

**先答**

Vue3 自定义指令的钩子和组件生命周期对齐：`created`、`beforeMount`、`mounted`、`beforeUpdate`、`updated`、`beforeUnmount`、`unmounted`。最常用的是 `mounted` 里操作 DOM、`updated` 里按新值同步、`unmounted` 里拆掉监听。Vue2 对应的是 `bind`、`inserted`、`update`、`componentUpdated`、`unbind`。指令如果写成函数，Vue3 里会在 `mounted` 和 `updated` 时都调用它。

**深入**

第 29 题讲过指令适合做什么。这里把钩子时机和参数讲完整。一个 Vue3 指令对象可以按需提供这些钩子，全部都是可选的：

| 钩子 | 调用时机 |
| --- | --- |
| `created` | 绑定元素的属性或事件监听应用之前 |
| `beforeMount` | 元素即将插入 DOM |
| `mounted` | 绑定元素的父组件及其子节点都已挂载 |
| `beforeUpdate` | 父组件即将更新 |
| `updated` | 父组件及其子节点都已更新 |
| `beforeUnmount` | 父组件即将卸载 |
| `unmounted` | 父组件已经卸载 |

钩子参数依次是 `el`、`binding`、`vnode`，更新阶段还会多一个 `prevVnode`。`binding` 里常用这些字段：

- `value`：指令绑定值，例如 `v-color="theme"`
- `oldValue`：上一次的值，只在 `beforeUpdate` 和 `updated` 里有
- `arg`：参数，例如 `v-pin:top` 里的 `top`
- `modifiers`：修饰符对象，例如 `.prevent` 对应 `{ prevent: true }`
- `instance`：使用该指令的组件实例
- `dir`：指令定义对象本身

除了 `el`，这些参数都应只读。多个钩子之间要共享状态，优先写到元素自己的字段或 `dataset` 上，避免改 `binding`。

```js
const vFocus = {
  mounted(el) {
    el.focus();
  },
};
```

带清理的指令更典型：

```js
const vClickOutside = {
  mounted(el, binding) {
    el._onDocClick = (event) => {
      if (!el.contains(event.target)) binding.value(event);
    };
    document.addEventListener('click', el._onDocClick);
  },
  unmounted(el) {
    document.removeEventListener('click', el._onDocClick);
    delete el._onDocClick;
  },
};
```

函数简写适合 `mounted` 和 `updated` 逻辑相同的情况，例如按绑定值改颜色。需要卸载清理时，必须写对象形式，把拆除逻辑放进 `unmounted`。Vue2 的函数简写对应 `bind` 和 `update`，迁移时不要按旧时机理解。

Vue2 到 Vue3 的钩子对照可以记成：

- `bind` 大致对应 `created` / `beforeMount` 这一段绑定时机
- `inserted` 对应 `mounted`
- `update`、`componentUpdated` 对应更新阶段的 `beforeUpdate`、`updated`
- `unbind` 对应 `unmounted`

`<script setup>` 里，导入名为 `vFocus` 的指令可以直接在模板里用 `v-focus`。全局指令则通过 `app.directive('focus', ...)` 注册。

**追问**

- 为什么 `updated` 里不要无条件重新 `addEventListener`：组件每次更新都会再绑一次，监听会叠加。值变了先拆旧监听，或只在 `mounted` 绑一次、在 `updated` 里只更新回调要用的数据。
- 指令绑在组件上时 `el` 是什么：单根组件时，通常落到组件根元素。多根组件没有单一根节点，指令行为会不稳定，这种情况更适合把指令写在内部真实 DOM 上。

## 46. 插件 `plugin` 怎么写？

**先答**

插件用来给整个应用安装公共能力，例如全局组件、指令、注入和少量全局方法。Vue3 里插件可以是带 `install(app, options)` 的对象，也可以是直接作为安装函数的普通函数。入口里用 `app.use(plugin, options)` 安装。Vue2 则是 `Vue.use`，安装函数第一个参数是 `Vue` 构造器。插件要克制，业务组件仍按需引入。

**深入**

插件解决的是应用级装配，不是页面逻辑复用。页面逻辑复用用组合函数，跨页状态用 Pinia。

Vue3 最小写法：

```js
export default {
  install(app, options) {
    app.component('BaseButton', BaseButton);
    app.directive('focus', focusDirective);
    app.provide('pluginOptions', options);
  },
};
```

```js
import { createApp } from 'vue';
import plugin from './plugin';

const app = createApp(App);
app.use(plugin, { locale: 'zh-CN' });
app.mount('#app');
```

`install` 里常见四类事情：

- `app.component`、`app.directive`：注册全局组件和指令
- `app.provide`：让整棵组件树都能注入插件能力
- `app.config.globalProperties`：挂少量全局方法，Options API 里可通过 `this` 访问
- 组合上面几步，Vue Router、Pinia 本身就是这样装进应用的

组合式写法里，更推荐 `provide` / `inject`，或直接从模块导出函数。`globalProperties` 对 `<script setup>` 不友好，模板里能用，脚本里却要绕路。全局属性一多，也不容易看出某个 `$xxx` 是哪个插件挂上的。

Vue2 插件对照着记：

```js
const plugin = {
  install(Vue, options) {
    Vue.component('BaseButton', BaseButton);
    Vue.prototype.$http = http;
  },
};

Vue.use(plugin, options);
```

Vue2 挂到 `Vue.prototype` 上的方法，所有组件实例都能通过 `this` 访问。迁到 Vue3 后，不要机械地把 `$http` 再挂到 `globalProperties`，请求封装更适合做成独立模块。

安装时注意：

- 同一个插件重复 `use`，Vue 会忽略后续安装，避免装两次
- `app.use` 要在 `mount` 之前完成
- 插件选项如果是对象，文档和类型都写清楚，避免每个项目口头约定
- 组件库的全量安装通常就是一个插件；能按需引入时，优先按需，减少打包体积

自己写业务插件前，先问一句：这个能力是不是每个页面都要、并且必须在应用级只装一次。答案是否定的，就做成普通模块或局部组件。

**例子**

```js
export const i18nPlugin = {
  install(app, messages) {
    app.provide('i18n', messages);
    app.config.globalProperties.$t = (key) => messages[key] ?? key;
  },
};
```

**追问**

- `app.use` 和自己调 `install` 有什么差别：`use` 会记录已安装插件，避免重复安装，并把应用实例传进去。业务入口统一走 `use`。
- 插件里能访问路由和 store 吗：可以，但要注意安装顺序。先 `app.use(pinia)`、`app.use(router)`，再装依赖它们的业务插件。需要在导航期间用 store 时，也要保证 Pinia 已经激活。

## 47. 全局组件和局部注册怎么选？

**先答**

全局注册后，当前应用里任何组件模板都能直接用这个名字。局部注册只在当前组件生效。业务组件和页面组件优先局部引入，依赖关系更清楚，构建时也更容易去掉没用到的代码。按钮、图标这类几乎每个页面都用的基础组件，可以由组件库插件做全局注册。`<script setup>` 里 import 进来的组件可以直接当标签用，这就是局部使用。

**深入**

Vue 必须先知道模板里的自定义标签对应哪份实现，这一步就是注册。两种方式的差别在可见范围。

全局注册写在应用入口：

```js
import { createApp } from 'vue';
import BaseButton from './BaseButton.vue';

const app = createApp(App);
app.component('BaseButton', BaseButton);
```

之后任意子组件都能写 `<BaseButton />`。方便，也有代价：

- 构建工具很难判断这个组件有没有被用到，没用上也可能打进最终包
- 从父组件模板很难看出实现文件在哪，大项目里会像满天飞的全局变量
- 名字冲突时，后注册的会覆盖先注册的，问题暴露得晚

局部注册把范围收回到当前组件。Options API 写在 `components` 选项里：

```js
import OrderTable from './OrderTable.vue';

export default {
  components: { OrderTable },
};
```

`<script setup>` 更省事，导入后模板直接用：

```vue
<script setup>
import OrderTable from './OrderTable.vue';
</script>

<template>
  <OrderTable />
</template>
```

怎么选可以按使用面：

- 只在少数页面出现的业务组件：局部引入
- 设计体系里的基础控件：可以由 UI 库插件全局注册，或继续按需引入
- 弹层、图表这类重模块：局部引入，并且常常再配异步组件

Vue2 的全局注册是 `Vue.component`，局部同样写 `components`。Vue3 把全局注册收到应用实例的 `app.component` 上。单页多应用时，每个 `createApp` 的全局组件表是分开的。

还有一种中间态是自动导入插件：用到某个组件名时再解析和打包。它能减少样板，但也让依赖变得不直观。没有自动导入时，业务代码仍以显式 import 为主。

动态组件如果用名字字符串做 `:is`，这个名字必须能在当前注册表里解析到。局部组件更稳的做法是直接传组件对象。

**例子**

```js
// 基础件可以全局
app.component('AppIcon', AppIcon);

// 页面专用表格保持局部
import OrderTable from './OrderTable.vue';
```

**追问**

- 全局注册的组件为什么还是可能找不到：注册名和模板标签不一致，或注册发生在 `mount` 之后。先核对名字，再确认入口执行顺序。
- 局部组件能在插槽内容里用吗：能。插槽内容在父组件作用域里编译，父组件注册过或导入过的组件，可以写在传给子组件的插槽中。

## 48. Vue Router 的动态路由是什么？

**先答**

面试里这句话通常先指带路径参数的路由，例如 `/users/:id`。同一套组件按不同 id 渲染不同详情，参数从 `route.params` 读取。从 `/users/1` 跳到 `/users/2` 时，组件常常被复用，要监听参数变化再重新拉数。另一层含义是运行时用 `addRoute` 动态挂上路由记录，权限后台常见，那条线在第 20 题已经展开。先分清面试官问的是哪一种。

**深入**

路径参数用冒号声明：

```js
const routes = [
  { path: '/users/:id', name: 'user', component: UserDetail },
];
```

`/users/42` 会匹配这条记录，`route.params.id` 为 `'42'`。一条路径里可以有多个参数，例如 `/users/:username/posts/:postId`。参数值来自 URL，所以读到的通常是字符串，拿去请求前按接口需要转成数字。

组件里读取方式：

- Options API：`this.$route.params.id`
- 组合式：`useRoute().params.id`
- 更利于复用：打开路由 `props`，让组件接收 `id`，见第 54 题

参数变化时，Vue Router 会复用同一个组件实例，因为前后匹配的是同一条记录。`mounted`、`created` 不会再跑一遍。详情页如果只在挂载时请求，页面就会停在上一个用户。正确做法是监听参数，或在 `beforeRouteUpdate` / `onBeforeRouteUpdate` 里重新拉数。

```js
const route = useRoute();

watch(
  () => route.params.id,
  (id) => {
    fetchUser(id);
  },
  { immediate: true },
);
```

通配 404 也是一种动态参数，Vue Router 4 常见写法是 `/:pathMatch(.*)*`。它要放在路由表后面，避免把业务路径提前吃掉。

第二种“动态路由”指应用跑起来之后再增删路由记录：

- `router.addRoute()` 只负责把记录加进路由表
- 如果当前地址正好要靠这条新记录匹配，还需要再导航一次
- 写在守卫里时，官方建议 `return to.fullPath`，让这次跳转按新表重新匹配
- 刷新后内存中的动态记录会丢，启动时要按权限重新加回来

路径参数路由在创建路由时就已经写进表里，只是具体 id 运行时才知道。权限场景的动态注册，是连“有没有这条路由”都要运行时决定。两件事可以同时存在：先按权限 `addRoute` 挂上 `/users/:id`，再靠路径参数打开某个用户。

**例子**

```js
router.push({ name: 'user', params: { id: '42' } });
```

命名路由配合 `params`，由路由器生成 `/users/42`。只写 `path: '/users'` 再塞 `params`，参数会被忽略。

**追问**

- 为什么 `params.id` 有时是数组：路径里用了可重复参数，例如 `/:ids+`。普通 `:id` 读到的是字符串。
- 动态参数页刷新 404：history 模式下服务器要把未知路径回退到 `index.html`。hash 模式的参数在 `#` 后面，服务器通常仍返回同一页。

## 49. `beforeEach` 里为什么要调用 `next` 或返回值？

**先答**

一次导航会按顺序跑完全局守卫、路由守卫和组件内守卫，全部通过后才真正切换页面。`beforeEach` 必须明确告诉路由器：放行、取消，还是改去别的地址。旧写法靠调用 `next`，Vue Router 4 起更推荐直接返回值。某个分支既不调用 `next`、也不返回结果，导航就会一直停在进行中，表现成点击没反应。`afterEach` 是事后钩子，不能用来结束导航。

**深入**

导航是异步流水线。守卫可以是普通函数，也可以是 `async` 函数。路由器会等当前守卫给出结论，再进入下一个守卫。所以“写了校验”还不够，每个分支都要有出口。

Vue Router 4 / 5 的返回值约定：

- 不返回、返回 `undefined` 或 `true`：通过，进入下一个守卫
- 返回 `false`：取消这次导航。如果是浏览器后退导致地址先变了，会回到原来的地址
- 返回路径字符串或路由对象：中断当前导航，改去新地址
- 抛出错误：取消导航，并交给 `router.onError`

```js
router.beforeEach(async (to) => {
  if (to.meta.requiresAuth && !isLogin()) {
    return { name: 'login', query: { redirect: to.fullPath } };
  }
});
```

登录跳转时要避开死循环：目标已经是登录页就放行，否则没登录会反复重定向到登录页。

旧项目里更常见 `next`：

```js
router.beforeEach((to, from, next) => {
  if (to.meta.requiresAuth && !isLogin()) next({ name: 'login' });
  else next();
});
```

使用 `next` 时有几条硬规矩：

- 同一次守卫执行里，`next` 必须恰好调用一次
- 写成 `if (未登录) next('/login')` 之后如果外面再 `next()`，就会调用两次
- 只要守卫参数里声明了 `next`，就必须调用它。即使函数还 `return` 了值，路由器仍在等 `next`
- 新代码不要混用返回值和 `next`

Vue Router 5.0.3 起，开发环境调用 `next` 会给出弃用警告，后续版本会移除。维护旧项目时看懂 `next` 即可，新代码直接返回。

异步守卫同样要在所有分支结束。`await` 之后如果只处理了成功路径，失败路径漏掉 `return false` 或跳转，导航也会挂住。回调式 API 应先包成 Promise 再 `await`。

`beforeEach` 适合登录态、通用权限、动态路由是否已恢复。它不适合改页面标题，标题放到 `afterEach`。前端守卫只改善体验，接口仍要鉴权。第 19 题已经按层级讲过整条守卫链，这里抓住“导航必须被结束”这一点。

**追问**

- `beforeRouteEnter` 为什么还能看到 `next`：进入守卫执行时组件实例还不存在。需要实例时，旧写法是给 `next` 传回调。新项目更常在组件创建后再读路由。
- 返回登录页后原页面怎么办：把 `to.fullPath` 放到登录页的 `query.redirect`，登录成功后再跳回去。不要把未登录访问直接吞掉。

## 50. 路由 `meta` 字段适合放什么？

**先答**

`meta` 用来给路由记录挂附加信息，守卫、布局和菜单都可以读。适合放页面标题、是否需要登录、权限码、是否缓存、面包屑名称、菜单图标这类描述路由本身的标记。列表数据、表单内容和接口结果不要塞进 `meta`。嵌套路由时，`to.meta` 是从父到子合并后的结果，需要区分来源时再看 `to.matched`。

**深入**

路由表除了 `path` 和 `component`，还可以带一个 `meta` 对象：

```js
{
  path: '/orders',
  component: OrderList,
  meta: {
    title: '订单列表',
    requiresAuth: true,
    permission: 'order:view',
    keepAlive: true,
  },
}
```

这些信息跟着路由走，导航守卫里就能统一处理，不必每个页面自己写一遍登录判断。

适合放进 `meta` 的，通常是稳定、短小、和“这个路由是什么页面”有关的标记：

- `title`：文档标题、面包屑
- `requiresAuth`、`roles`、`permission`：给守卫做体验层拦截
- `keepAlive`：布局里决定要不要缓存当前页
- `hidden`、`icon`、`activeMenu`：侧边栏怎么显示
- 过渡动画名、布局类型

不适合放的：

- 接口返回的详情、表格数据
- 会频繁变化的表单草稿
- 密钥、令牌这类敏感信息。前端路由配置对用户是可见的

读取时记住合并规则。一次导航可能匹配多条记录，例如父布局和子页面。`route.matched` 是这些记录组成的数组。`route.meta` 则是把各层 `meta` 从父到子做非递归合并。所以守卫里通常直接写 `to.meta.requiresAuth`。子路由如果要覆盖父路由的同名字段，也写在自己的 `meta` 里。

```js
router.afterEach((to, from, failure) => {
  if (!failure && typeof to.meta.title === 'string') {
    document.title = to.meta.title;
  }
});
```

TypeScript 项目可以扩展 `RouteMeta`，给 `title`、`requiresAuth` 补上类型。这样守卫和菜单读取时不容易写错字段名。

`meta` 只能帮助前端决定展示和跳转。把按钮藏起来、把路由拦下来，都代替不了服务端鉴权。菜单是否显示，也最好和同一份权限数据源对齐，避免 `meta` 和后端权限各写一套。

**例子**

```js
router.beforeEach((to) => {
  if (to.meta.requiresAuth && !token) {
    return { name: 'login', query: { redirect: to.fullPath } };
  }
});
```

**追问**

- 为什么父路由写了 `requiresAuth`，子页面也能读到：`to.meta` 合并了匹配链上各层字段。如果子页面要公开访问，就在子路由 `meta` 里显式覆盖。
- `meta` 和 `props` 怎么分工：`meta` 给路由系统、布局和守卫看。页面组件真正渲染要用的 id、筛选条件，走路径参数、query 或路由 `props`。

## 51. `query` 和 `params` 有何不同？

**先答**

`params` 对应路径里的动态段，例如 `/users/42` 里的 `42`，读取 `route.params`。`query` 对应问号后面的查询字符串，例如 `/users/42?tab=orders`，读取 `route.query`。资源身份通常放路径参数，筛选、分页、页签这类可选条件放 `query`。两者都会出现在地址栏，刷新后一般还能保留。编程式导航时，如果写了 `path`，再传的 `params` 会被忽略。

**深入**

地址可以拆成两段来记：

- `/orders/18`：`18` 是路径的一部分，属于 `params`
- `/orders/18?status=paid&page=2`：问号后面是 `query`

```js
// route.params => { id: '18' }
// route.query  => { status: 'paid', page: '2' }
```

使用上的差别：

- `params` 通常要先在路由 `path` 里声明 `:id`，否则匹配不上对应记录
- `query` 不必预先声明，适合可有可无的条件
- 分享详情页时，路径参数让地址更像资源定位
- 列表筛选放 `query`，用户刷新、复制链接、前进后退都能回到同一组条件

有几处容易写错：

- `query` 和 `params` 读出来基本都是字符串。`page=2` 拿去计算前先转数字。同一个 query 键出现多次时，值可能是数组
- 用对象方式跳转时，`params` 必须搭配命名路由或完整路径。`router.push({ path: '/users', params: { id: 1 } })` 得到的仍是 `/users`
- `query` 可以和 `path` 一起用，结果是 `/register?plan=private` 这种地址

Vue Router 3 和 Vue Router 4 还有一个迁移差别。Router 3 允许传入没有写进路径的 `params`，它们不显示在 URL 里，刷新就丢。Router 4 起，路径里没有声明的 `params` 会被丢掉。需要刷新后还在的状态，放到路径参数或 `query` 里。

组件复用同样适用于两者。只改 `id` 或只改 `query` 时，页面组件往往不会重建。列表页要监听 `route.query`，详情页要监听 `route.params`。

和 hash、history 模式的关系也要分开：`query` 始终在 `?` 后面；hash 模式只是把整段前端路径放在 `#` 后。不要把 `route.hash` 和 `query` 混成一件事。`hash` 是 `#` 后面的锚点，例如 `#team`。

**例子**

```js
router.push({
  name: 'order-detail',
  params: { id: '18' },
  query: { from: 'list' },
});
// 得到 /orders/18?from=list
```

**追问**

- 筛选条件为什么不放 `params`：筛选字段多、又经常为空，全做成路径段会让路由表膨胀。路径参数留给能定位资源的字段。
- `query` 变了页面数据没变：组件被复用了，只在挂载时读了一次 `route.query`。改成监听 query，或把 query 通过路由 `props` 传进组件后再监听 props。

## 52. 编程式导航怎么做？

**先答**

在脚本里跳转，用路由实例的 `push`、`replace`、`go`、`back`、`forward`。`push` 会留下历史记录，`replace` 替换当前记录，登录成功后常用后者。Options API 里用 `this.$router`，组合式里用 `useRouter()`。跳转到带参数的页面时，优先写命名路由加 `params`，让路由器负责拼接和编码。导航方法返回 Promise，需要等跳转完成时可以 `await`。

**深入**

声明式跳转用 `<router-link>`，点击后内部同样走 `router.push`。提交表单成功、权限不足改道、登录后进入原页面，这些动作发生在脚本里，就要编程式导航。

```js
import { useRouter } from 'vue-router';

const router = useRouter();

router.push('/orders');
router.push({ name: 'order-detail', params: { id: '18' } });
router.push({ path: '/orders', query: { status: 'paid' } });
router.replace({ name: 'home' });
router.back();
```

几个方法的差别：

- `push`：新增一条历史，后退能回到当前页
- `replace`：换掉当前历史。登录页、中转页适合它，避免用户一后退又回到不该停留的页面
- `go(n)`：在历史栈里前进或后退 n 步。超出范围时静默失败
- `back`、`forward`：分别等于 `go(-1)` 和 `go(1)`

路径和参数的规则要记牢：

- 提供了 `path` 时，`params` 会被忽略，`query` 仍然有效
- 参数里有 `/`、空格、中文时，自己拼 `path` 就要 `encodeURIComponent`
- 命名路由加 `params` 会自动编码，优先用这种写法
- 普通参数传字符串或数字。可重复参数即使只有一项也要传数组

```js
const id = 'a/b';
router.push({ name: 'user', params: { id } });
```

`push` 和 `replace` 返回 Promise。导航被守卫取消、重复跳到当前地址，都会变成导航失败。需要根据结果提示用户时，先 `await`，再判断失败类型。连续点击提交按钮时，也要防止重复 `push`。

不要用 `window.location.href` 做应用内跳转。整页刷新会丢掉内存状态，也绕开了路由守卫。只有离开当前前端应用、去外部站点时，才需要改 `location`。

hash 模式和 history 模式都可以用同一套 `push`、`replace`。路由器会按创建时的 history 配置改地址。

**例子**

```js
async function onLoginSuccess(redirect) {
  await router.replace(typeof redirect === 'string' ? redirect : '/');
}
```

**追问**

- 为什么 `router.push('/login')` 后页面没变：可能已经在登录页，重复导航会被视为失败；也可能守卫返回了 `false`。先看当前地址和守卫分支。
- 组合式里为什么拿不到 `this.$router`：`<script setup>` 没有组件 `this`。用 `useRouter()` 拿路由器，用 `useRoute()` 拿当前路由。

## 53. 嵌套路由适合什么？

**先答**

嵌套路由适合地址栏层级和界面层级一致的页面，例如后台的“布局 + 内容区”、用户页里再切资料和订单。父路由渲染公共外壳，外壳里放子级 `<router-view>`，子路由通过 `children` 声明。这样切换子页面时，侧栏、页头可以保持不变。只是组件内部拆分、地址并不变化时，用普通子组件即可，不必做成嵌套路由。

**深入**

URL 和界面同时嵌套时，嵌套路由最合适：

```
/user/42/profile
/user/42/posts
```

这两个地址共享用户外壳，只替换内部面板。路由可以写成：

```js
const routes = [
  {
    path: '/user/:id',
    component: UserLayout,
    children: [
      { path: '', component: UserHome },
      { path: 'profile', component: UserProfile },
      { path: 'posts', component: UserPosts },
    ],
  },
];
```

`UserLayout` 里必须有自己的 `<router-view>`，子组件才会渲染进去。子路径默认相对父路径拼接，所以上面的 `profile` 对应 `/user/:id/profile`。如果子路径以 `/` 开头，会被当成根路径，适合“组件嵌套但地址不想跟着嵌套”的少数情况。

空路径子路由用来给父地址一个默认页。访问 `/user/42` 时，如果没有任何子路由匹配，父组件里的出口会是空的。

中后台更常见的是布局路由：

```js
{
  path: '/',
  component: AdminLayout,
  children: [
    { path: 'orders', component: OrderList },
    { path: 'orders/:id', component: OrderDetail },
  ],
}
```

侧栏和顶栏放在 `AdminLayout`，业务页只关心内容区。菜单高亮、面包屑、缓存策略也可以在这一层统一做。

还有一种写法是父路由不写 `component`，只用来共享路径前缀、`meta` 或 `beforeEnter`。这时顶层出口会跳过父记录，直接渲染子组件。它适合分组，不适合需要公共外壳的布局。

嵌套路由的边界：

- 标签页如果只是页内状态，用动态组件更轻，地址不必跟着变
- 需要分享“当前就在订单页签”时，再把页签做成子路由或 `query`
- 子路由切换时，父布局通常会复用。父布局里的请求和滚动要按这个前提设计
- 命名跳转时，通常给真正渲染页面的子路由起名字。只给父路由起名、刷新后仍可能落到默认子路由，这是官方文档特别提醒过的行为

**例子**

```vue
<!-- AdminLayout.vue -->
<template>
  <aside><!-- 菜单 --></aside>
  <main>
    <router-view />
  </main>
</template>
```

**追问**

- 子页面空白，父布局在：多半是父组件忘了写 `<router-view>`，或子路径写错导致没匹配上。先看路由配置和父模板出口。
- 嵌套路由和嵌套组件有什么差别：嵌套组件只解决界面包含关系。嵌套路由还把这种关系同步到地址栏，刷新和分享都能回到同一层页面。

## 54. 路由 `props` 解耦有什么好处？

**先答**

路由配置里打开 `props` 后，路径参数会作为组件 props 传进去。页面组件只声明自己需要的 `id`，不必到处写 `$route.params` 或 `useRoute()`。这样组件可以在路由页之外复用，单测也能直接传 props。布尔模式只映射 `params`，`query` 要用函数模式自己挑出来。参数变化时组件仍可能被复用，该监听的 props 还是要监听。

**深入**

详情页如果直接依赖路由对象，它就和某一种 URL 绑死了：

```vue
<template>
  <div>User {{ $route.params.id }}</div>
</template>
```

这个组件只能在带 `id` 参数的路由里正常工作。改成 props 后，组件合同更清楚：

```vue
<script setup>
defineProps({
  id: String,
});
</script>

<template>
  <div>User {{ id }}</div>
</template>
```

路由侧负责把参数送进去：

```js
{ path: '/users/:id', component: UserDetail, props: true }
```

`props` 有三种常用写法：

- **布尔模式** `props: true`：把 `route.params` 全部映射成同名 props。适合参数和 props 一一对应的详情页
- **对象模式** `props: { preview: true }`：传入固定值。适合同一组件在不同路由下的静态开关
- **函数模式** `props: (route) => ({ id: route.params.id, tab: route.query.tab })`：可以改名、做类型转换，也可以把 `query` 一并传入

命名视图要给每个视图分别配置，例如 `props: { default: true, sidebar: false }`。

解耦带来的好处很具体：

- 组件可以放到弹层、抽屉或 Story 里，只要传入 `id`
- 单测不必先安装整套路由
- 页面代码读的是 props，来源变化时改路由配置即可
- 二次封装时，容器负责读路由，展示组件保持纯净

函数模式有一条限制：这个函数只在路由变化时求值。如果 props 还依赖组件状态，官方建议再包一层包装组件，让 Vue 自己响应状态变化。

解耦之后，数据请求仍要跟着参数走。`/users/1` 切到 `/users/2` 时，`id` 这个 prop 会更新，组件实例常常还在。在 `watch(() => props.id, ...)` 或 `onBeforeRouteUpdate` 里重新拉数。

布尔模式不会自动把 `query` 变成 props。列表页依赖筛选条件时，用函数模式，或继续在页面里读 `route.query`。

**例子**

```js
{
  path: '/search',
  component: SearchPage,
  props: (route) => ({
    keyword: String(route.query.q || ''),
    page: Number(route.query.page || 1),
  }),
}
```

**追问**

- 开了 `props: true` 为什么组件还是拿不到 `id`：组件没有声明这个 prop，或路由参数名和 prop 名不一致。布尔模式按同名映射，对不上就要改成函数模式。
- 为什么有人说路由 props 更利于测试：测试里直接 `mount(UserDetail, { props: { id: '1' } })` 即可，不必 mock 整个 `route` 对象。

## 55. Pinia 的 `store` 怎么定义？

**先答**

Pinia 用 `defineStore` 定义仓库。第一个参数是全局唯一的 store id，第二个参数可以是选项对象，也可以是 setup 函数。选项式写法包含 `state`、`getters`、`actions`，其中 `state` 必须是返回初始对象的函数。组件里调用 `useXxxStore()` 拿到实例。应用入口要先 `createPinia()` 并 `app.use(pinia)`。一个 store 就是一个模块，不必再套 Vuex 那种嵌套 modules。

**深入**

先把 Pinia 装进应用，再定义和使用 store：

```js
import { createApp } from 'vue';
import { createPinia } from 'pinia';
import App from './App.vue';

const app = createApp(App);
app.use(createPinia());
app.mount('#app');
```

选项式 store 和 Vuex 的阅读习惯比较接近：

```js
import { defineStore } from 'pinia';

export const useUserStore = defineStore('user', {
  state: () => ({
    name: '',
    permissions: [],
  }),
  getters: {
    isLogin: (state) => Boolean(state.name),
  },
  actions: {
    setName(name) {
      this.name = name;
    },
  },
});
```

几条定义规则：

- store id 必须唯一，开发者工具靠它区分仓库
- `state` 写成函数，避免服务端渲染时多个请求共享同一份状态。每个字段都要先声明出来，哪怕初始值是空字符串或 `undefined`
- getter 适合派生值，可以读 `state`，也可以读 `this`
- action 里通过 `this` 访问整个 store，同步修改和异步流程都可以放
- TypeScript 下，`state` 推荐写成箭头函数，推断更完整。空数组、空对象有时要手动补类型

组合式 store 更像在写 `setup`：

```js
import { defineStore } from 'pinia';
import { computed, ref } from 'vue';

export const useUserStore = defineStore('user', () => {
  const name = ref('');
  const isLogin = computed(() => Boolean(name.value));

  function setName(value) {
    name.value = value;
  }

  return { name, isLogin, setName };
});
```

setup 写法里，`ref` 相当于 state，`computed` 相当于 getter，函数相当于 action。Pinia 要求把所有 state 都返回出去，漏返回或把 state 做成只读，都会影响服务端渲染和开发者工具追踪。setup store 里也可以直接写侦听器，或调用组合函数。

组件中使用：

```js
const userStore = useUserStore();
userStore.setName('Lin');
```

模板里直接读 `userStore.name` 即可。解构 state 或 getter 时用 `storeToRefs`，否则会丢响应式。这一点第 21 题已经讲过。action 可以直接解构。

`useXxxStore()` 要在 Pinia 激活之后调用。组件 `setup` 里调用没有问题。在路由守卫、请求拦截器里用时，先保证 `app.use(pinia)` 已经执行。服务端渲染时，每个请求都要有自己的 Pinia 实例。

store 按领域拆，例如 user、permission、dict。页面私有状态留在组件里。第 10 题比较过 Vuex 和 Pinia，这里把定义方式和入口装配讲完整。

**例子**

```js
export const useCartStore = defineStore('cart', {
  state: () => ({ items: [] }),
  getters: {
    totalCount: (state) => state.items.reduce((sum, item) => sum + item.count, 0),
  },
  actions: {
    add(item) {
      this.items.push(item);
    },
  },
});
```

**追问**

- 为什么 `state` 必须是函数：和组件 `data` 必须是函数是同一类原因。每次创建 store 或每个服务端请求都要拿到新的初始对象，避免共享引用。
- 选项式和 setup 写法怎么选：团队熟悉 Vuex 时，选项式更好读。store 里要直接用组合函数、侦听或生命周期式逻辑时，setup 写法更顺。同一个项目里可以混用，但单个 store 保持一种风格。

## 56. Pinia 的 `action` 能写异步吗？

**先答**

能。Pinia 的 action 就是 store 上的方法，可以写成 `async`，里面直接 `await` 请求或其他 action。它没有 Vuex 那种“异步只能放 action、同步修改必须走 mutation”的门槛。请求回来后可以直接改 `this.xxx`，也可以 `$patch`。错误要在 action 内部或调用方处理，加载中状态也要有明确归属。

**深入**

Pinia 文档把 action 比作组件里的 methods，并明确写出：和 getter 不同，action 可以异步。

```js
export const useUserStore = defineStore('user', {
  state: () => ({
    profile: null,
    loading: false,
  }),
  actions: {
    async fetchProfile(id) {
      this.loading = true;
      try {
        this.profile = await fetchUser(id);
      } finally {
        this.loading = false;
      }
    },
  },
});
```

组件里可以当普通异步函数调用：

```js
const userStore = useUserStore();

async function onEnter(id) {
  try {
    await userStore.fetchProfile(id);
  } catch (error) {
    message.error('用户信息加载失败');
  }
}
```

异步 action 的实践要点：

- 成功后的状态落点放在 action 里，页面只负责触发和展示结果
- 失败可以继续抛出，让调用方决定提示；也可以在 action 里记下 `error` 字段
- `loading` 用 `try/finally` 复位，避免请求失败后按钮一直转圈
- 连续切换 id 时处理竞态：只接受最后一次请求的结果，或取消上一次请求
- 一个 action 可以调用另一个 store 的 action，用来组合跨模块流程

setup store 里没有特殊的 action 关键字，返回出去的异步函数就是 action：

```js
export const useUserStore = defineStore('user', () => {
  const profile = ref(null);

  async function fetchProfile(id) {
    profile.value = await fetchUser(id);
  }

  return { profile, fetchProfile };
});
```

Pinia 也允许组件直接改 state，例如 `store.profile = data`。简单赋值可以这样做。带请求、带多个字段一起更新、带失败回滚的流程，收口到 action 更清楚，开发者工具里也更好追踪。

需要统一观察 action 时，可以用 `store.$onAction()`。它能在执行前、成功后、失败时插入日志或埋点。这类订阅默认跟着当前组件走，组件卸载后会停掉；要长期保留，再按文档把订阅从组件上拆开。

和 Vuex 对照着记：Vuex 里异步写在 action，改 state 还要 `commit` mutation。Pinia 去掉了这一跳，异步和改状态可以写在同一个 action 里。第 57 题会解释 Vuex 为什么曾经强制 mutation 同步。

**例子**

```js
actions: {
  async submitOrder(payload) {
    const order = await createOrder(payload);
    this.currentOrder = order;
    return order;
  },
}
```

**追问**

- action 里改 state 算不算异步 mutation：Pinia 已经没有 mutation 这个概念。异步流程里直接改 state 是常规写法，开发者工具仍能记录状态变化。
- 页面里直接写请求，不放 action 可以吗：可以，尤其是只有当前页使用的数据。多个页面都要拉同一份用户信息时，再放进 store 的 action。

## 57. Vuex 的 `mutation` 为什么必须同步？

**先答**

Vuex 要求 mutation 必须是同步函数，是为了让每一次状态变更都能被准确追踪。提交 mutation 后，开发者工具会立刻拍下新状态。如果 mutation 里再等请求回来才改 state，快照时机就和真正改动对不上，时间旅行、日志和调试都会失真。异步流程放在 action 里，等结果回来后再 `commit`。这是 Vuex 的设计约束，响应式系统本身并没有禁止异步改数据。

**深入**

Vuex 把状态变更收口到 mutation，图的是可预测：

```js
const store = new Vuex.Store({
  state: { profile: null },
  mutations: {
    setProfile(state, profile) {
      state.profile = profile;
    },
  },
  actions: {
    async fetchProfile({ commit }, id) {
      const profile = await fetchUser(id);
      commit('setProfile', profile);
    },
  },
});
```

如果把请求写进 mutation：

```js
mutations: {
  async setProfile(state, id) {
    state.profile = await fetchUser(id);
  },
}
```

`commit('setProfile')` 返回时，请求往往还没结束，state 也可能还没变。开发者工具此时记录的“提交后状态”是旧的，等一会儿页面却又变了。事后无法判断某次变化对应哪一次提交，回放状态也会错位。

所以 Vuex 约定：

- mutation 只做同步的状态修改
- action 负责请求、定时器、组合多次提交
- 严格模式下，在 mutation 外面直接改 state 会报错
- 组件里通常 `dispatch` action，由 action 再 `commit`

面试里不要说成“异步 mutation 不会更新视图”。视图仍可能更新，坏掉的是追踪和调试模型。官方强调的就是开发者工具无法知道回调什么时候真正改了状态。

还要避免另一种写法：action 里先 `commit`，再在 `setTimeout` 或请求回调里直接改 `state`。严格模式下这同样违规，追踪也会断。异步结束后继续走 mutation。

Pinia 不再区分 mutation 和 action，异步 action 里直接改 state，是因为它换了一套追踪方式，开发者工具按 store 的实际变更记录。维护 Vuex 老项目时，仍要遵守同步 mutation。新项目用 Pinia，就不必为了这条约束再绕一层。

Vuex 3 配 Vue2，Vuex 4 配 Vue3，mutation 必须同步这一点是一样的。

**例子**

```js
actions: {
  async save({ commit, state }) {
    commit('setSaving', true);
    try {
      const result = await saveProfile(state.profile);
      commit('setProfile', result);
    } finally {
      commit('setSaving', false);
    }
  },
}
```

**追问**

- 多个 mutation 连续提交可以吗：可以，而且很常见。每个 mutation 都保持同步，开发者工具就能按提交顺序记录。需要等请求时，把等待留在 action。
- 为什么 Pinia 可以没有 mutation：Pinia 允许直接改 state，也允许在 action 里改，开发者工具按实际变更追踪。Vuex 靠强制 mutation 来制造清晰的变更边界，这是两代状态库的不同设计。

## 58. Vuex `modules` 命名空间有什么用？

**先答**

Vuex 把 store 拆成 modules 后，默认情况下 getter、mutation、action 仍注册在全局命名空间里。不同模块如果都叫 `setList`、`load`，就会互相覆盖或误触发。给模块加上 `namespaced: true` 后，访问路径会带上模块名，例如 `user/setName`、`order/fetchList`。模块一多就应该开命名空间。Pinia 用唯一的 store id 区分仓库，不再需要这套全局开关。

**深入**

modules 解决的是“一个大 store 难维护”。每个模块有自己的 `state`、`getters`、`mutations`、`actions`，还可以继续嵌套。模块的 state 会挂到根 state 的对应键上，例如 `state.user.name`。

默认不加命名空间时：

- 模块里的 getter 会进全局 getters
- `commit('setName')`、`dispatch('login')` 在全局查找
- 两个模块都定义 `reset` 时，行为取决于注册结果，很容易改错模块

```js
const user = {
  namespaced: true,
  state: () => ({ name: '' }),
  mutations: {
    setName(state, name) {
      state.name = name;
    },
  },
  actions: {
    login({ commit }, name) {
      commit('setName', name);
    },
  },
};

const store = new Vuex.Store({
  modules: { user },
});
```

开启后，调用要带路径：

```js
store.commit('user/setName', 'Lin');
store.dispatch('user/login', 'Lin');
store.getters['user/isLogin'];
```

组件里可以用带命名空间的辅助函数：

```js
computed: {
  ...mapState('user', ['name']),
  ...mapGetters('user', ['isLogin']),
},
methods: {
  ...mapActions('user', ['login']),
}
```

命名空间模块内部仍有几条访问规则：

- 模块自己的 getter、action 默认看到的是本模块 state
- 要读根状态或其他模块，用 `rootState`、`rootGetters`
- 在命名空间 action 里提交全局 mutation，或派发其他模块 action，要加 `{ root: true }`
- 模块局部的 `commit('setName')` 会自动补上当前命名空间，不必手写前缀

嵌套模块同样可以各自开命名空间，路径会变成 `account/user/setName` 这种形式。层级不要拆得太深，否则辅助函数和调试路径都会变长。

命名空间的价值是隔离名字、让调用方写清楚改的是哪个模块。它也会带来样板：路径字符串变多，重命名模块时要全局替换。这也是后来 Pinia 改成“一个 store 一个 id，调用时先 `useUserStore()`”的原因之一。维护 Vuex 项目时，新模块默认开 `namespaced: true`，并按业务域划分，不要把所有页面状态塞进同一个未命名模块。

**例子**

```js
// 命名空间 action 里访问根状态，并提交本模块 mutation
actions: {
  async checkout({ rootState, commit }) {
    const userId = rootState.user.id;
    const order = await createOrder({ userId });
    commit('setCurrent', order);
  },
}
```

**追问**

- 开了命名空间后，为什么 `dispatch('login')` 没反应：当前调用还在按全局名字找。改成 `dispatch('user/login')`，或在组件里用 `mapActions('user', ['login'])`。
- 模块 state 为什么必须是函数：和根 state 在服务端渲染时的原因一样。模块会被复用，工厂函数能保证每个 store 实例拿到新的初始状态。

## 59. Vue2 数组哪些操作能触发更新？

**先答**

Vue2 会重写响应式数组上的七个变异方法：`push`、`pop`、`shift`、`unshift`、`splice`、`sort`、`reverse`。调用这些方法会改原数组，也会通知视图更新。`filter`、`concat`、`slice` 会返回新数组，要用新数组替换原来的引用，替换本身会触发更新。直接改下标、直接改 `length`，Vue2 默认检测不到。改某一项用 `Vue.set` / `this.$set`，或改用 `splice`；改长度用 `splice` 截断或清空。

**深入**

Vue2 用 `Object.defineProperty` 观察对象。数组如果按普通对象那样给每个下标做 getter / setter，下标一多成本会很高，所以数组走另一套：把变异方法包一层，在方法执行后再通知依赖更新。这七个方法都会改原数组，调用后列表能刷新。

检测不到的写法主要有两类：

- `this.list[0] = item`：按下标直接赋值
- `this.list.length = 0`：直接改长度

这时可以用：

```js
this.$set(this.list, 0, item);          // 改某一项
this.list.splice(0, 1);                 // 删除一项
this.list.splice(newLen);               // 截断长度
this.list.splice(0, this.list.length);  // 清空
```

整体替换也能触发更新，因为换掉的是数组这个引用本身：

```js
this.list = this.list.filter((item) => item.ok);
```

替换后 Vue 仍会尽量复用已有节点，不会无脑拆掉整表重绘。只是筛选、排序后的展示结果，更适合放进计算属性，让原数组保持不动。

改数组里某一项的内部字段，只要那个对象本身是响应式的，通常能更新。检测不到的是“数组这个结构怎么变”，不是对象字段。对象后来新增属性，也要用 `$set`，这和数组下标是同一类限制。

Vue3 用 Proxy 观察数组，下标赋值和改 `length` 都能拦截，一般不再需要 `$set`。回答 Vue2 这题时，把“能触发的方法”和“检测不到的写法”分开讲。

**例子**

```js
this.items.push({ message: 'Baz' }); // 能更新
this.items.splice(1, 1);            // 能更新
this.items = this.items.filter((item) => item.message.match(/Foo/)); // 替换后能更新

this.items[1] = { message: 'Bar' }; // Vue2 默认不更新
this.$set(this.items, 1, { message: 'Bar' }); // 能更新
```

**追问**

- `sort`、`reverse` 会改原数组吗：会。它们是变异方法，调用后原顺序变了，视图也会更新。只想按某种顺序展示时，用计算属性返回一份排好序的新数组，避免把源数据改乱。
- Vue3 还要记这七个方法吗：变异方法和替换数组在 Vue3 里同样会更新。差别是 Vue3 还能侦听到下标赋值和 `length` 变化。Vue2 改下标用 `$set` 或 `splice`，改长度用 `splice`。

## 60. 什么是单向数据流？

**先答**

单向数据流指数据从父组件经 props 向下传，子组件通过事件把变化告诉父组件，再由父组件改自己的状态。子组件把 props 当只读输入来用，改数据的入口留在拥有这份数据的那一层。这样出了错，能顺着“谁持有、谁修改”查下去。`v-model` 看起来像双向绑定，底层仍然是 props 加更新事件。

**深入**

父组件把值传给子组件，子组件模板里直接展示。用户在子组件里改了输入，子组件发出事件，父组件收到后再改本地状态，新值再流回子组件。状态只有一个主人，界面跟着这份状态走。

子组件直接改 props，会把这个约定打乱：

- props 是基本类型时，Vue 会警告，赋值也不会按预期改到父级
- props 是对象或数组时，改内部字段技术上可能改到父级那份数据，因为传的是同一个引用。父组件很难知道是谁改的，调试和回归都会变难

正确做法是发事件。需要“子组件改、父组件收”的双向同步时，用 `v-model` 或显式的 `update:xxx` 事件，让父组件自己赋值。

单向数据流覆盖的范围比父子 props 更大：

- 兄弟组件通过共同的父组件交换数据
- 跨多层的局部上下文用 `provide` / `inject`，修改入口仍留在提供方
- 跨页面共享状态放进 Vuex 或 Pinia，组件读 store、调 action，避免随手改一份全局对象

`v-model` 没有改成真正的双向数据流。父组件仍然持有状态，子组件只负责展示和上报。子组件内部如果直接给 `modelValue` 赋值，等于又在改 props。

**例子**

```html
<!-- 父组件 -->
<PriceInput :value="price" @update:value="price = $event" />

<!-- 子组件：展示 props，变化时上报 -->
<input :value="value" @input="$emit('update:value', $event.target.value)" />
```

**追问**

- 子组件能不能把 props 拷一份到本地再改：可以。适合“先编辑、确认后再提交”的草稿。本地副本不会自动跟着 props 变，props 更新后要自己同步，提交时再把结果发回父组件。
- 为什么说 `v-model` 仍是单向数据流：它展开后仍是父组件传入值、子组件发更新事件、父组件赋值。数据的主人还在父组件。

## 61. `.sync` 和 Vue3 `v-model` 有何关系？

**先答**

Vue2 的 `.sync` 是 prop 双向更新的语法糖：`:title.sync="pageTitle"` 相当于 `:title="pageTitle"` 加上 `@update:title="pageTitle = $event"`。Vue3 去掉了 `.sync`，改用具名 `v-model` 表达同一件事。`v-model:title="pageTitle"` 展开后，就是 `title` 加 `update:title`。迁移时把 `.sync` 改成对应的 `v-model:prop`，子组件继续发 `update:prop` 即可。

**深入**

Vue2 里，组件默认的 `v-model` 走 `value` 和 `input`。弹窗显隐、当前页码这类第二个、第三个需要回写的字段，通常再写 `.sync`。`.sync` 约定事件名必须是 `update:propName`。

```html
<!-- Vue2 -->
<Dialog :visible.sync="open" />
<!-- 相当于 -->
<Dialog :visible="open" @update:visible="open = $event" />
```

Vue3 把这套约定收进 `v-model` 参数：

```html
<!-- Vue3 -->
<Dialog v-model:visible="open" />
<UserForm v-model:name="name" v-model:age="age" />
```

默认不带参数的 `v-model`，在组件上对应 `modelValue` 和 `update:modelValue`。带参数的 `v-model:visible` 对应 `visible` 和 `update:visible`。同一个组件可以绑多个 `v-model`，这正是 Vue2 要用 `.sync` 补上的缺口。

迁移时常见改动：

- 模板里的 `:visible.sync="open"` 改成 `v-model:visible="open"`
- 子组件如果已经在发 `update:visible`，事件名通常不用改
- Vue2 若用 `model` 选项改过默认 prop / 事件名，迁到 Vue3 后改用 `v-model:自定义名`
- `.sync` 修饰符不要原样留在 Vue3 模板里。编译器迁移构建能提示，正式 Vue3 构建不会按 Vue2 的 `.sync` 工作

子组件仍然不能直接改这个 prop。更新时发 `update:visible`，由父组件改 `open`。Vue 3.4 起可以用 `defineModel('visible')` 少写一层声明，约定还是同一套。

**例子**

```html
<!-- Vue2 -->
<Pager :page.sync="page" :page-size.sync="pageSize" />

<!-- Vue3 -->
<Pager v-model:page="page" v-model:page-size="pageSize" />
```

**追问**

- Vue3 默认 `v-model` 还能写成 `.sync` 吗：不能。Vue3 用 `v-model` 参数替代 `.sync`。看到老代码里的 `.sync`，按 prop 名改成 `v-model:prop`。
- 子组件要不要把事件改成 `update:modelValue`：只有默认那个不带参数的 `v-model` 才用 `modelValue`。`.sync` 迁过来的具名绑定，继续用原来的 prop 名和 `update:prop`。

## 62. 修饰符 `.prevent`、`.stop`、`.once` 做什么？

**先答**

这三个都是 `v-on` 的事件修饰符。`.prevent` 调用 `event.preventDefault()`，拦住默认行为，例如表单提交后整页刷新。`.stop` 调用 `event.stopPropagation()`，拦住事件继续冒泡。`.once` 让这次监听最多触发一次，触发后自动移除。它们把常见的 DOM 事件细节从业务方法里拿出来，方法可以只处理数据逻辑。

**深入**

没有修饰符时，同样的事要写在方法里：

```js
onSubmit(event) {
  event.preventDefault();
  this.save();
}
```

写成 `@submit.prevent="save"` 后，`save` 不必再碰事件对象。弹层内部点击用 `@click.stop`，避免点到内容区时，外层遮罩的关闭逻辑也被触发。只想执行一次的引导点击、一次性曝光，可以用 `@click.once`。

还可以只写修饰符、不写处理函数，例如 `<form @submit.prevent>`。修饰符也能连用，例如 `@click.stop.prevent`。连用时顺序有意义，因为生成代码会按书写顺序执行。`@click.prevent.self` 会阻止元素自身和子元素上点击的默认行为；`@click.self.prevent` 只在事件目标就是该元素自身时才阻止默认行为。

和它们常一起出现的还有：

- `.self`：只有 `event.target` 是当前元素自身时才触发
- `.capture`：在捕获阶段监听
- `.passive`：告诉浏览器监听器不会调用 `preventDefault()`，滚动、触摸场景更顺。不要和 `.prevent` 一起用

`.once` 管的是 DOM 监听次数。组件卸载时，Vue 仍会拆掉这个监听。它和 `v-model` 的修饰符不是一类：`.lazy`、`.number`、`.trim` 改的是表单同步时机和值，不是事件传播。

组件上的事件默认是组件自己 `emit` 出来的。Vue2 要听子组件根节点的原生事件，需要 `.native`。Vue3 去掉了 `.native`，没在 `emits` 里声明的监听会作为透传属性落到根节点。

**例子**

```html
<form @submit.prevent="onSubmit">
  <button type="submit">保存</button>
</form>

<div class="mask" @click="close">
  <div class="dialog" @click.stop>
    <button @click.once="ack">知道了</button>
  </div>
</div>
```

点遮罩会关闭；点对话框内部因为 `.stop`，不会冒泡到遮罩。确认按钮只会响应一次。

**追问**

- `.stop` 能代替 `.self` 吗：两者目标不同。`.stop` 拦住继续传播；`.self` 要求事件目标就是当前元素。点在子节点上时，`.self` 不会触发当前处理函数，事件仍可能继续冒泡。
- `@click.once` 和只执行一次的业务开关有何不同：`.once` 由 Vue 在监听层移除处理函数。业务开关适合还要按状态决定能不能再点，例如提交中禁用按钮。

## 63. `v-model` 的 `lazy`、`number`、`trim` 呢？

**先答**

这三个是原生表单上 `v-model` 的修饰符。`.lazy` 把同步时机从 `input` 改成 `change`，通常是失焦或按回车后才写回数据。`.number` 用 `parseFloat` 把输入转成数字，转不成时保留原来的字符串。`.trim` 去掉首尾空白。它们可以组合，例如 `v-model.lazy.trim`。`type="number"` 的输入框会自动按数字处理，不必再手写 `.number`。

**深入**

默认情况下，文本框和多行文本的 `v-model` 在每次 `input` 后同步。中文、日文这类输入法组字过程中，`v-model` 要等组字结束才更新。需要组字过程中也跟着变，就自己绑 `:value` 和 `@input`。

`.lazy` 适合不想每个按键都触发后续逻辑的场景，例如搜索框等用户停下来再查。它听的是 `change`，所以输入过程中界面上的字已经变了，绑定的数据要等 `change` 才变。

`.number` 的细节容易答漏：

- 能被 `parseFloat` 解析时得到数字
- 解析失败时仍保留用户输入的字符串，避免输入到一半被清空
- 输入框被清空后，得到的是空字符串，这和 DOM 的 `valueAsNumber` 不同
- 数字 `0` 和空字符串要分开处理，表单校验不要把空值当成 `0`

`.trim` 只去首尾空白，中间空格会留下。用户名、验证码这类字段常用。密码字段一般不要 `trim`，首尾空格可能是密码的一部分。

组合时，先按修饰符把值处理完，再写回绑定的数据。自定义组件上的 `v-model` 修饰符不会自动获得这三种行为。Vue3 里父组件写的修饰符会进到 `modelModifiers`，或具名绑定对应的 `xxxModifiers`，由子组件自己决定怎么处理。

**例子**

```html
<input v-model.lazy="keyword" />
<input v-model.number="age" />
<input v-model.trim="username" />
<input v-model.lazy.trim.number="amount" />
```

用户在年龄框里输入 `12a` 时，`parseFloat('12a')` 得到 `12`；输入 `abc` 或清空时，绑定值会保持字符串或空字符串。

**追问**

- `.number` 之后为什么有时还是字符串：转换失败或内容为空时，Vue 会保留原始字符串。提交前仍要做类型校验，不要默认它一定是 `number`。
- 组件上写 `v-model.trim` 会自动去空格吗：原生输入会。自定义组件要自己读修饰符并处理，否则这个 `trim` 不会生效。

## 64. 计算属性的 setter 什么时候用？

**先答**

计算属性默认只有 getter，赋值会在开发环境收到警告。需要把一个派生值当成可写字段来用时，再补 setter。适合展示值和内部状态要互相换算的场景，例如全名拆回姓和名、开关映射到枚举、输入框绑定一个经过格式化的值。setter 里应写回源状态，让 getter 再算出新的展示值。

**深入**

getter 负责“根据现有状态算出展示值”。setter 负责“用户改了这个展示值之后，源状态应怎么变”。两边合在一起，模板里就能继续写 `v-model="fullName"`，不必在事件里手拆字符串。

```js
const fullName = computed({
  get() {
    return `${firstName.value} ${lastName.value}`;
  },
  set(value) {
    const [first, last] = value.split(' ');
    firstName.value = first ?? '';
    lastName.value = last ?? '';
  },
});
```

适合用 setter 的情况：

- 表单控件要 `v-model` 到一个组合值上
- 界面用百分数、内部存小数，读写规则固定
- 勾选“全选”时，根据布尔值回写一组选中项

不适合的情况：

- 只是展示派生结果，没有反向写入
- 反向写入要发请求、弹确认、改很多无关状态。这些是副作用，放事件处理或 `watch`
- 源数据有多种合法拆法，setter 只能猜。这时让用户分别改源字段更清楚

计算属性的返回值是派生快照。即使有 setter，也不要去改 getter 返回的对象或数组内部，而应改它依赖的源状态。getter 本身保持纯计算，请求和 DOM 操作都不要放进去。

Vue 3.4 起，getter 还能拿到上一次的计算结果，用来在条件不满足时沿用旧值。这和 setter 是分开的能力：前者控制“这次返回什么”，后者控制“外部赋值时怎么写回去”。

**例子**

价格内部用分存储，输入框按元编辑：

```js
const priceYuan = computed({
  get: () => (priceCent.value / 100).toFixed(2),
  set: (value) => {
    const yuan = Number(value);
    priceCent.value = Number.isFinite(yuan) ? Math.round(yuan * 100) : 0;
  },
});
```

**追问**

- 给只读计算属性赋值会怎样：开发环境会警告，源状态也不会变。需要可写时，显式提供 setter。
- setter 里能不能直接改 getter 返回的数组：不要。返回值是派生结果，改它既不稳定，也不会正确回到源状态。setter 应更新 getter 所依赖的那些字段。

## 65. 模板里为什么不建议写复杂逻辑？

**先答**

模板适合描述界面上该出现什么，复杂计算、多层分支和数据加工放到计算属性或方法里更清楚。模板表达式写长了，既难读也难测，同一段逻辑还容易复制多份。Vue 风格指南也要求模板只保留简单表达式。计算属性能缓存，名字本身就能说明这段逻辑在算什么。

**深入**

模板表达式最终会编译成渲染函数，语法上可以写不少 JavaScript。能写不等于适合写。下面这种判断要盯一会儿才知道在比什么：

```html
<span>{{ author.books.length > 0 ? 'Yes' : 'No' }}</span>
```

改成 `publishedBooksMessage` 后，模板只关心展示哪个结果。逻辑有了名字，别处也能复用。

模板里堆复杂逻辑，常见问题是：

- 声明式被冲淡，读的人要在标记和计算之间来回切换
- 同一表达式出现多次时，方法每次渲染都会重跑；计算属性在依赖不变时可以复用结果
- 分支一多，漏改一处模板就会出现界面不一致
- 出了错很难单测，因为逻辑粘在模板字符串里

适合留在模板里的，通常是简单取值、简单比较、短的三元，以及把事件交给方法。列表筛选、权限组合、金额格式化、状态文案，放到计算属性。点击后才执行的提交、跳转，放到方法。

计算属性自己也要拆。一个计算属性里又过滤、又排序、又拼文案，继续拆成几个带名字的计算属性，阅读和测试都会轻松一些。模板里调用方法可以，但不要把昂贵计算藏在每次渲染都会执行的方法调用里。

**例子**

```html
<!-- 模板只描述结果 -->
<p>{{ priceText }}</p>
<button :disabled="!canSubmit" @click="submit">提交</button>
```

```js
const priceText = computed(() => formatPrice(order.value.amount));
const canSubmit = computed(() => order.value.items.length > 0 && !submitting.value);
```

**追问**

- 模板里写 `list.filter(...).map(...)` 可以吗：短列表偶尔能跑，逻辑一复杂就应抽到计算属性。过滤结果有了名字，模板也更稳。
- 复杂逻辑放方法里行不行：事件处理和必须每次执行的动作可以放方法。依赖数据、会被模板多次读到的派生值，优先计算属性。

## 66. `methods` 和 `computed` 怎么选？

**先答**

要得到一个由现有状态算出来的值，并且希望依赖不变时复用上次结果，用 `computed`。要响应点击、提交这类动作，或明确需要每次调用都重新执行，用方法。模板里读派生值时，计算属性按属性来用；方法要写成调用。计算属性 getter 保持纯计算，请求和改 DOM 放到方法或侦听器里。

**深入**

两者都能在模板里算出一段展示文字。差别在缓存和用途。

计算属性会追踪 getter 里用到的响应式依赖。依赖没变时，再次读取直接返回上次结果。一个昂贵的列表计算被多个地方用到时，这一点很重要。它不适合依赖 `Date.now()`、`Math.random()` 这类非响应式值：依赖没变，结果就不会刷新。

方法每次调用都会执行。模板重新渲染时，`{{ formatName() }}` 会再跑一遍。事件处理适合方法，因为点击本来就该在发生时执行，而且常常要改状态、发请求。

可以按这几条选：

- 派生展示值、过滤排序结果、按钮能不能点：`computed`
- 点击、输入确认、提交表单：方法
- 值要参与 `v-model` 且需要反写：带 setter 的计算属性
- 依赖变了之后去做副作用：`watch`，不要塞进计算属性

Options API 里方法写在 `methods`，计算属性写在 `computed`。组合式 API 里，计算属性用 `computed()`，事件处理就是普通函数。选择标准一样，只是声明位置不同。

有的逻辑看起来像计算，其实是动作。例如“根据关键字请求列表”，结果来自服务器，应在方法或 `watch` 里请求，再把返回数据存进响应式状态。计算属性只根据已经拿到的状态做本地推导。

**例子**

```js
const visibleList = computed(() =>
  list.value.filter((item) => item.name.includes(keyword.value)),
);

function reload() {
  return fetchList(keyword.value);
}
```

模板里展示 `visibleList`，搜索按钮点击时调用 `reload`。

**追问**

- 计算属性里调用了方法，还有缓存吗：有。缓存看的是响应式依赖变没变。方法如果读了响应式数据，这些数据仍会被收集为依赖；方法如果只读了非响应式值，计算属性就不会因为那些值变化而更新。
- 为什么不把所有模板逻辑都写成方法：方法没有这层依赖缓存，模板每次渲染都可能重跑。纯派生值用计算属性，渲染成本更可控，意图也更清楚。

## 67. `filters` 为什么在 Vue3 移除？

**先答**

过滤器在 Vue3 里已经移除。Vue2 可以写 `{{ price | currency }}`，用管道做文本格式化。这套语法让花括号里的内容不再是普通 JavaScript，学习和实现都要额外处理。同样的格式化，用方法或计算属性就能完成，模板表达式也重新变回普通 JS。迁移时把过滤器改成函数调用，全局过滤器可以挂到 `globalProperties` 上再逐步替换。

**深入**

Vue2 过滤器常见写法：

```html
<p>{{ accountBalance | currencyUSD }}</p>
```

它看起来省事，代价是模板里多了一种专用语法。插值、`v-bind` 里原本都可以按 JS 表达式来理解，过滤器把这个假设打破了。工具链、类型检查和编辑器支持都要为管道单独处理。

Vue3 的替代方式很直接：

```html
<p>{{ accountInUSD }}</p>
<p>{{ formatCurrency(accountBalance) }}</p>
```

能由当前组件状态算出来的展示值，用计算属性。需要传参、或格式化函数要在多处调用，用方法。金额、日期这类函数最好做成普通工具函数，组件里直接导入，来源比全局过滤器清楚。

全局过滤器迁移时，官方建议可以先挂到全局属性：

```js
app.config.globalProperties.$filters = {
  currencyUSD(value) {
    return '$' + value;
  },
};
```

模板改成 `{{ $filters.currencyUSD(accountBalance) }}`。这条路只能挂方法，计算属性必须定义在具体组件里。它适合过渡，长期仍建议改成显式导入的格式化函数，避免模板依赖隐式全局对象。

迁移构建里对应的兼容标记是 `FILTERS` 和 `COMPILER_FILTERS`。新项目不要再引入过滤器写法。Vue2 项目里如果还在用，新增代码也优先走方法和计算属性，减少以后升级成本。

**例子**

```js
// Vue2
filters: {
  currencyUSD(value) {
    return '$' + value;
  },
}

// Vue3
function currencyUSD(value) {
  return '$' + value;
}
const accountInUSD = computed(() => currencyUSD(accountBalance.value));
```

**追问**

- 过滤器链 `{{ value | a | b }}` 怎么迁：改成嵌套调用 `b(a(value))`，或做成一个计算属性，在 getter 里按顺序处理。
- 全局格式化函数会不会又变回过滤器：函数如果显式导入，调用关系看得见。挂到 `globalProperties` 只适合过渡，模板里到处写 `$filters` 时，来源仍然偏隐式。

## 68. 事件总线在 Vue3 为什么不推荐？

**先答**

Vue3 从组件实例上移除了 `$on`、`$off`、`$once`，不能再拿一个空 Vue 实例当事件总线。即便换成 mitt 这类库，全局事件总线也仍然难维护：事件从哪发出、谁在听、卸载时有没有取消，都不容易从代码关系上看出来。父子通信优先 props 和事件，跨层上下文用 `provide` / `inject`，跨页面共享状态用 Pinia。

**深入**

Vue2 里常见写法是 `new Vue()` 得到一个总线，页面 A `$emit`，页面 B `$on`。它上手快，组件之间也不用找共同父级。项目一大，问题会集中出现：

- 事件名是字符串，重名和拼写错误缺少约束
- 发送方不知道有哪些接收方，接收方也不知道数据从哪来
- 组件销毁时如果忘了 `$off`，监听会留下，再次进入页面可能触发多次
- 调试时很难顺着组件树把一次更新走完

Vue3 保留 `$emit`，因为父组件用 `v-on` 声明的监听还要靠它触发。实例级的 `$on`、`$off`、`$once` 被拿掉后，组件内部也不能再用这套 API 听自己发出的事件。官方迁移说明写明：事件总线可以改用实现了事件发射器接口的外部库，例如 mitt 或 tiny-emitter；多数情况下，用全局事件总线做组件通信并不值得推荐。

更稳的替代关系是：

- 父子：props 向下，事件向上
- 兄弟：状态提升到父组件
- 隔了很多层、又同属一个子树：`provide` / `inject`
- 登录用户、权限、跨页缓存：Pinia

事件总线适合的是很窄的通知，例如“某个请求失败了，全局提示一下”，而且发送方和接收方确实没有更自然的从属关系。即便如此，也要把事件名、载荷和取消订阅收口，避免它重新长成什么都能发的全局通道。

**例子**

Vue2 总线：

```js
const bus = new Vue();
bus.$on('cart-updated', reloadCart);
bus.$emit('cart-updated');
bus.$off('cart-updated', reloadCart);
```

Vue3 里购物车数量更适合放进 store，页面直接读 store。只有一次性、跨树的提示，才考虑外部事件库。

**追问**

- Vue3 还能用 `new Vue()` 做总线吗：不能按 Vue2 那套做。Vue3 创建应用用 `createApp`，实例上也没有 `$on`。需要事件发射器时，用外部库，并在卸载时取消订阅。
- `provide` / `inject` 会不会变成另一种总线：它传递的是当前子树的上下文，来源沿着组件树能找到。全局总线没有这层结构，事件可以在任意远处发出。局部上下文用注入，跨页状态用 store。

## 69. mitt 这类库适合什么？

**先答**

mitt 是一个很小的事件订阅发布库，用来在没有直接父子关系的模块之间发通知。适合次数少、含义清楚的信号，例如“登录失效了，请清缓存并跳转”，或某个插件要通知布局层打开面板。共享数据和需要持续同步的状态，仍然放 Pinia。订阅之后必须在组件卸载时取消，否则页面切走后监听还会留着。

**深入**

mitt 的接口很简单：`on` 订阅，`off` 取消，`emit` 发送。它和 Vue 响应式系统没有绑定，任何模块都能导入同一个发射器。这正是它方便、也容易被用滥的地方。

适合用 mitt 的场景：

- 请求层发现登录失效，通知应用层做统一跳转
- 跨布局的轻量通知，例如刷新未读数、关闭所有浮层
- 第三方脚本或非 Vue 模块要通知 Vue 应用里的某一处
- 迁移期临时承接 Vue2 事件总线，随后再收到 store 或注入

不适合的场景：

- 多个页面都要读同一份列表、用户信息、权限码
- 事件发出去后，还要知道当前值是什么。事件只表示“发生过”，不保存状态
- 一条业务链路要靠五六个事件接力才能完成。这时流程会散落在各个订阅回调里

用法上建议把事件名和载荷类型收口到一个模块，组件里不要到处写裸字符串。组合式写法里，订阅放在 `onMounted` 或 `setup` 同步阶段，取消放在 `onUnmounted`。`keep-alive` 页面还要考虑 `onDeactivated` 时要不要暂停监听，避免缓存页在后台继续响应。

```js
import mitt from 'mitt';

export const emitter = mitt();
```

```js
function onUnauthorized() {
  // 清状态、跳登录
}

onMounted(() => emitter.on('unauthorized', onUnauthorized));
onUnmounted(() => emitter.off('unauthorized', onUnauthorized));
```

mitt 不负责组件渲染。收到事件后，如果要改界面，仍然把结果写进响应式状态或 store。

**例子**

接口拦截器里只负责发信号：

```js
if (error.response?.status === 401) {
  emitter.emit('unauthorized');
}
```

应用入口订阅一次，统一清登录态并跳转。各个业务页面不再各自弹窗、各自改路由。

**追问**

- mitt 和 Pinia 怎么分工：Pinia 保存可读取的共享状态，组件按状态渲染。mitt 只传递“发生了一件事”。需要后来者还能读到当前值时，用 store。
- 为什么 `off` 时要传入同一个函数：mitt 按事件名和回调函数移除监听。写成匿名函数再 `off`，对不上当初那个回调，监听会留着。

## 70. `$refs` 使用时要注意什么？

**先答**

`ref` 用来在挂载后拿到 DOM 节点或子组件实例，适合聚焦输入框、滚动到某个位置、启动第三方库这类必须碰真实节点的操作。第一次渲染时节点还不存在，所以要在 `mounted` 或 `onMounted` 之后再访问。`v-if` 把节点卸掉后，引用会变回空。父子传值优先 props 和事件，模板引用耦合更高，只在必要时使用。

**深入**

Options API 里通过 `this.$refs.input` 访问。组合式 API 里，Vue 3.5 起可以用 `useTemplateRef('input')`；更早的写法是声明一个同名 `ref(null)`，模板写 `ref="input"`。脚本里拿到的是包装对象，要读 `.value`。

要注意这些时机和边界：

- 挂载完成前，引用是 `null`。模板表达式里直接用引用，首屏也拿不到节点
- `v-if` 为假时节点销毁，引用变空。用之前先判断还在不在
- 数据变了要等 DOM 更新，再操作节点时配合 `nextTick`
- 组件卸载后，不要继续拿旧引用改 DOM 或调方法
- `v-for` 里的字符串 ref 会得到数组，而且不保证和源数据顺序完全一致。需要稳定对应关系时，用函数 ref 按业务 id 收集
- Vue2 的 `$refs` 本身不是响应式的，不要指望它的变化驱动视图

子组件引用还要看对方暴露了什么。Options API 子组件默认能被父组件摸到内部属性和方法，这很容易把实现细节耦死。`script setup` 默认不对外暴露，父组件要通过模板引用调方法时，子组件先 `defineExpose`。`defineExpose` 要写在任何 `await` 之前，否则后面暴露的内容父组件拿不到。

`$refs` 解决的是“拿到实例之后做什么”。列表数据、表单值、开关状态，继续走响应式数据和单向数据流。用父组件直接改子组件内部字段，短期省事，后面很难看出状态是谁改的。

**例子**

```vue
<script setup>
import { onMounted, useTemplateRef } from 'vue';

const inputRef = useTemplateRef('input');

onMounted(() => {
  inputRef.value?.focus();
});
</script>

<template>
  <input ref="input" />
</template>
```

**追问**

- 为什么 `created` 里拿不到 `$refs`：那时模板还没挂到页面上，节点和子组件实例都还不存在。访问 DOM 或子组件实例，放到 `mounted` / `onMounted`。
- 父组件通过 ref 调子组件方法算不算坏实践：表单校验、滚动到错误项这类命令式动作可以。能用 props 和事件说清的数据流，不要改成父组件摸子组件内部状态。

## 71. 函数式 `ref` 或回调 `ref` 有什么用？

**先答**

模板 `ref` 除了写成字符串，还可以绑一个函数。节点挂载或更新时，Vue 会调用这个函数，并把元素或组件实例传进去；节点卸载时，参数是 `null`。它适合 `v-for` 里收集一组动态节点，也适合按条件把引用存到自己选的位置。回调里如果改了会触发更新的响应式数据，要避免每次更新都无条件写入，否则可能反复触发渲染。

**深入**

字符串 `ref` 由 Vue 按名字存到 `$refs` 或同名模板引用里。函数 `ref` 把“存到哪”交给你自己：

```html
<input :ref="(el) => { inputEl = el }" />
```

这里必须用动态绑定 `:ref`，因为要传入函数。函数也可以是组件方法。Vue3 文档说明，这个函数会在组件更新时被调用。卸载时传入 `null`，这时要把之前存下的引用清掉，避免继续操作已经离开页面的节点。

`v-for` 是最常见的用途。字符串 ref 在列表里会得到一个数组，数组顺序不保证和源数据一致。回调 ref 可以按业务 id 放进 `Map`：

```js
const itemEls = new Map();

function setItemRef(el, id) {
  if (el) itemEls.set(id, el);
  else itemEls.delete(id);
}
```

之后要滚动到某一项，用 id 就能取到节点。列表增删后，卸载回调会把对应项清掉。

还有一些注意点：

- 回调可能在更新时再次执行，先判断节点有没有变，再决定要不要保存
- 不要在回调里做重请求、改大量响应式状态
- 第三方库如果在挂载时初始化、卸载时销毁，回调 ref 正好能对上这两个时机
- 只是拿单个输入框，字符串 ref 更简单，不必上函数 ref

组合式 API 里，Vue 3.5 的 `useTemplateRef` 面向的是字符串 ref。函数 ref 仍然直接写 `:ref="fn"`。拿到节点后，如果要等本轮 DOM 更新结束再量尺寸，继续配合 `nextTick`。

**例子**

```html
<li
  v-for="item in list"
  :key="item.id"
  :ref="(el) => setItemRef(el, item.id)"
>
  {{ item.name }}
</li>
```

需要把第 `activeId` 项滚进可视区时，从 `itemEls.get(activeId)` 取节点，再调用 `scrollIntoView`。

**追问**

- 函数 ref 在卸载时为什么会收到 `null`：节点已经不在了，Vue 用空值通知你清理。不清理的话，`Map` 或变量里会留下失效 DOM 引用。
- `v-for` 里的字符串 ref 数组能按下标对应数据吗：官方说明这个数组不保证和源数组顺序一致。要按业务项取节点时，用函数 ref 按 id 收集更稳。

## 72. `Suspense` 在 Vue 里做什么？

**先答**

`Suspense` 用来协调组件树里的异步依赖。默认插槽里如果有异步 `setup`、顶层 `await`，或尚未完成的异步组件，它会先展示 `fallback` 插槽里的加载内容，等这些依赖都完成后，再把真正内容换上去。它目前仍是实验性功能，API 以后可能还会变。错误处理要靠父级的 `errorCaptured` 或 `onErrorCaptured`，`Suspense` 自己还不负责接住失败。

**深入**

没有 `Suspense` 时，树上每个异步组件都可能自己转圈，页面上会先后冒出好几个加载态。`Suspense` 把这些等待收成一个边界：边界内还没准备好，就显示同一份兜底内容。

它能等待的异步依赖有两类：

- 异步 `setup()`，以及 `script setup` 里的顶层 `await`
- 异步组件。异步组件默认是可被 `Suspense` 接管的；如果写了 `suspensible: false`，就改回组件自己处理加载、失败、延迟和超时

两个插槽都只接受一个直接子节点。初次渲染时，`Suspense` 先在内存里渲染默认内容。遇到异步依赖就进入 pending，页面显示 fallback。全部完成后进入 resolved，再展示默认内容。初次渲染如果根本没有异步依赖，会直接进入 resolved。

已经 resolved 之后，只有默认插槽的根节点被替换，才会再次等待。更深一层后来才出现的异步依赖，不会让整个 `Suspense` 回到 pending。根节点替换时，默认也不会立刻切回 fallback，而是先留着旧内容；可以用 `timeout` 控制等多久再显示 fallback，`0` 表示替换后立刻显示。

还要知道这些边界：

- 它会发出 `pending`、`resolve`、`fallback` 事件
- 和 `Transition`、`KeepAlive`、`RouterView` 一起用时，嵌套顺序会影响行为。官方示例是 `Transition` 包 `KeepAlive`，再包 `Suspense`
- Vue Router 的路由懒加载目前不会触发 `Suspense`。路由组件内部如果还有异步组件，那些后代仍可以触发
- Vue 3.3 起支持嵌套 `Suspense`。内层如果要参与外层的等待，需要加上 `suspensible`

业务里如果只是某个按钮请求中的 loading，用组件自己的 `loading` 状态就够了。`Suspense` 更适合“这一整块界面要等几个异步依赖都齐了再一起出现”。

**例子**

```html
<Suspense>
  <AsyncDashboard />
  <template #fallback>
    <div>加载中...</div>
  </template>
</Suspense>
```

`AsyncDashboard` 内部可以再嵌异步组件或顶层 `await`。这些依赖完成前，用户先看到“加载中...”。

**追问**

- `Suspense` 能处理请求失败吗：它目前不提供组件级错误兜底。失败要在父组件用 `onErrorCaptured` 接住，并决定展示错误页还是重试。
- 路由懒加载为什么有时等不到 fallback：Vue Router 的动态 `import()` 和 Vue 的异步组件不是同一条路径，当前不会触发 `Suspense`。需要统一加载态时，要在路由层自己做，或让页面内部的异步组件去触发。

## 73. Fragment 或 Vue3 多根节点有什么意义？

**先答**

Vue3 允许组件模板有多个根节点，这类结构也叫 Fragment。Vue2 要求单根，很多列表项、表格行、布局片段只能再包一层无意义的 `div`，容易把 HTML 结构和 CSS 布局弄坏。多根节点让组件输出更接近真实结构。代价是透传属性不会自动落到某一个根上，需要显式 `v-bind="$attrs"`，否则运行时会警告。

**深入**

Vue2 里，下面这种组件不合法，因为模板有两个根：

```html
<template>
  <header>...</header>
  <main>...</main>
</template>
```

只好外包一层。外包节点在 `tr`、`li`、flex/grid 子项里特别碍事：表格结构被破坏，选择器多出一层，间距也不好控。Vue3 允许多根后，布局组件、表格行组件可以直接返回并列的节点。

多根节点带来的新规则是属性透传。单根组件上，父组件传入的 `class`、`style`、未声明的属性和监听，会自动落到根元素，`class` 和 `style` 还会合并。多根时 Vue 无法判断该落到哪一个根，所以：

- 父组件如果传了透传属性，而子组件没有显式绑定 `$attrs`，开发环境会警告
- 需要落到 `main` 上时，写成 `<main v-bind="$attrs">`
- 组件自己声明过的 props 和 emits，不会再出现在 `$attrs` 里

其他影响：

- 父组件给子组件写 scoped 布局样式时，单根还能打到子组件根节点；多根后没有唯一根，父级不好直接给“整个组件”加样式
- `Transition` 需要单个元素子节点。多根组件作为过渡对象时，通常要再包一层，或改过渡目标
- 组件实例仍然是一个。多根改的是渲染出来的 DOM 结构，事件、插槽、生命周期还按原来的组件树走

需要单一根时再包。表格、列表、纯布局片段优先用多根，少一层无意义 DOM。

**例子**

```html
<!-- CustomLayout.vue，多根 -->
<template>
  <header>标题</header>
  <main v-bind="$attrs">
    <slot />
  </main>
  <footer>底部</footer>
</template>
```

父组件写 `<CustomLayout class="page" />` 时，`class="page"` 会落到 `main` 上。

**追问**

- 多根组件还能自动继承 `class` 吗：不能。要指定某一个节点 `v-bind="$attrs"`。单根组件才会自动把透传属性加到根元素。
- Fragment 会多出一个真实 DOM 节点吗：不会。它是组件内部用来表示多根的结构，页面上看到的是那些根节点本身。

## 74. CSS Modules 在 Vue 里怎么用？

**先答**

单文件组件里给 `<style>` 加上 `module`，就会按 CSS Modules 编译。类名会被哈希，避免和其他组件撞名，效果是样式只在当前组件内生效。编译结果会以 `$style` 对象注入，模板里用 `:class="$style.red"` 绑定。组合式 API 里用 `useCssModule()` 取这份映射。需要自定义名字时，写成 `<style module="classes">`，再用 `classes.red` 或 `useCssModule('classes')`。

**深入**

普通 `scoped` 靠给元素加属性选择器做隔离。CSS Modules 换了一条路：你在样式里写的 `.red`，编译后变成类似 `.red_1a2b3c` 的唯一类名，模板必须通过映射对象取这个生成名。类名对不上，样式就不会生效，所以它比随手写全局类名更严格。

默认用法：

```vue
<template>
  <p :class="$style.red">这段文字是红色</p>
</template>

<style module>
.red {
  color: red;
}
</style>
```

组合式组件如果要在脚本里根据状态选类名：

```js
import { useCssModule } from 'vue';

const classes = useCssModule();
const titleClass = computed(() =>
  active.value ? classes.active : classes.idle,
);
```

使用时注意：

- 模板里写 `class="red"` 不会自动变成模块类名，必须走 `$style.red` 或 `useCssModule`
- 动态多个类名，用对象或数组绑定，值仍然取自模块对象
- 一个组件可以同时有普通 style、scoped style 和 module style，职责分开
- `:global`、`composes` 这类 CSS Modules 自身能力，按构建工具和 css-loader 的支持情况使用
- 改第三方组件内部结构时，CSS Modules 帮不上父组件去选中子组件内部节点，那种需求仍要深度选择器或对方暴露的类名接口

和 `scoped` 怎么选：业务组件默认 `scoped` 更省事，模板继续写普通类名。需要把类名当数据传来传去、或者团队本来就统一 CSS Modules 时，再用 `module`。两种方案都是局部样式，不要在同一个组件里无规则混用，导致有的类名要映射、有的不用。

**例子**

```vue
<template>
  <button :class="[$style.btn, ok && $style.ok]">保存</button>
</template>

<style module>
.btn { padding: 8px 12px; }
.ok { background: #1677ff; color: #fff; }
</style>
```

**追问**

- `$style` 在 `script setup` 里能直接用吗：脚本里用 `useCssModule()`。`$style` 是给模板注入的。
- CSS Modules 和 `scoped` 能一起开吗：可以分别写在不同的 `<style>` 块里，一块用 `scoped`，一块用 `module`。团队里选定一种主方案，模板里的类名写法会更统一。

## 75. `v-bind` 在 CSS 里怎么用？

**先答**

Vue 单文件组件的 `<style>` 支持 `v-bind()`，把 CSS 值和组件状态连起来。状态变了，对应样式会跟着更新。编译时，`v-bind(color)` 会变成带哈希的 CSS 自定义属性，样式表本身仍是静态的；运行时再把当前值作为行内样式写到组件根元素上。对象路径、拼接单位这类表达式要加引号，例如 `v-bind('theme.color')`。

**深入**

以前要让进度条宽度跟着数据变，通常写 `:style="{ width: percent + '%' }"`。`v-bind` in CSS 让动态值留在样式块里，模板可以更干净：

```vue
<script setup>
import { ref } from 'vue';
const color = ref('red');
</script>

<template>
  <div class="text">hello</div>
</template>

<style scoped>
.text {
  color: v-bind(color);
}
</style>
```

`color` 从 `red` 改成 `blue` 后，文字颜色会更新。实现上并不是把整段 CSS 重新编译一遍，而是更新根元素上的 CSS 变量。

写的时候注意：

- 简单标识符可以直接 `v-bind(color)`。`theme.color`、`width + 'px'` 这类表达式要写成 `v-bind('theme.color')`
- 绑定值如果是数字，很多 CSS 属性还需要单位。宽度更稳的是存 `'40%'`，或在表达式里拼上 `'px'`
- 它适合少量、跟组件状态紧绑的值，例如进度、当前主题色、动态间距
- 大面积换肤、多组件共享的颜色和字号，更适合根节点上的 CSS 变量。`v-bind` 解决的是“这个组件自己的状态要进样式”
- `v-bind` in CSS 可以和 `scoped` 一起用

和行内 `:style` 怎么选：一两个动态属性，两种都能做。动态值已经属于样式规则的一部分，例如 hover、伪元素、媒体查询里也要读同一个颜色时，写在 `<style>` 的 `v-bind` 更合适，因为伪元素吃不到模板上的行内样式。

**例子**

```vue
<script setup>
import { ref } from 'vue';
const percent = ref(40);
</script>

<template>
  <div class="bar"></div>
</template>

<style scoped>
.bar {
  width: v-bind('percent + "%"');
  height: 8px;
  background: #1677ff;
}
</style>
```

**追问**

- 为什么 `v-bind(theme.color)` 会出问题：没加引号时，编译器按简单标识符处理。带路径或运算的表达式要写成 `v-bind('theme.color')`。
- 伪元素能用行内 `style` 绑定吗：行内样式写在元素自己身上，伪元素读不到。伪元素要用的动态值，放进 `<style>` 的 `v-bind`，或改用 CSS 变量。

## 76. Vue 如何做主题切换？

**先答**

常见做法是把颜色、背景、边框收成 CSS 变量，挂在 `html` 或根节点上，切换主题时改根节点的类名或 `data-theme`，变量值整体换掉。用户选择可以放进 Pinia，并持久化到本地存储。组件库优先走官方主题能力，例如覆盖它自己的 CSS 变量。首屏要在页面绘制前就把主题类名写上，减少先亮后暗的闪一下。

**深入**

主题切换的核心是“样式消费变量，变量由当前主题决定”，组件里少写死具体色值。

```css
:root {
  --bg: #ffffff;
  --text: #1f1f1f;
}

html.dark {
  --bg: #141414;
  --text: #f5f5f5;
}

body {
  background: var(--bg);
  color: var(--text);
}
```

```js
function setTheme(theme) {
  document.documentElement.classList.toggle('dark', theme === 'dark');
  localStorage.setItem('theme', theme);
}
```

落地时通常还要处理：

- 跟随系统：用 `prefers-color-scheme` 作为默认值，用户手动选过之后以用户选择为准
- 持久化：刷新后先读本地存储，再应用到根节点
- 首屏闪烁：把主题脚本放到页面尽量靠前的位置，或在入口 HTML 里先写上类名，避免 Vue 挂载后才切换
- 组件库：Element Plus 等提供暗色 CSS 变量和官方暗色样式，按文档引入，不要只改自己业务组件、漏掉库内部颜色
- 图表、编辑器、第三方 DOM 库：它们常常自己管颜色，主题变化后要主动调用对方的 API 重绘
- 图片和图标：深色主题下检查对比度，必要时换一套资源

状态放哪：主题是跨页偏好，适合进 store。真正改 DOM 的动作收口到一个 `setTheme`，页面只调用它。不要每个页面自己 `classList.toggle`。

局部主题，例如某一块卡片强制深色，可以把变量写在这块容器上，不必改整个 `html`。全局主题和局部覆盖同时存在时，先约定变量写在哪一层。

**例子**

用户点击“深色模式”后，store 把 `theme` 设为 `dark`，`setTheme('dark')` 给 `html` 加上 `dark` 类。按钮、表格、页面背景都读 `var(--bg)`、`var(--text)`，一次切换全部生效。

**追问**

- 为什么有的页面切换后组件库颜色没变：业务样式读了自己的变量，组件库还在用默认色。要同时改组件库的主题变量，或引入它的暗色样式。
- 主题存在 localStorage 就够了吗：刷新后能恢复。还要在首屏绘制前应用，否则会出现短暂的默认主题。服务端渲染时，这段前置脚本更要和客户端结果对齐。

## 77. 按需引入组件库为什么重要？

**先答**

组件库如果整包注册，没用到的组件、样式和语言包也会进入打包结果，首屏体积和解析成本都会上去。按需引入只把当前用到的组件和对应样式打进来。现代库如果提供了 ES 模块，构建工具可以做 tree-shaking；再配合自动导入插件，既能少写 import，又能控制体积。样式、图标、 locale 也要按需，只引 JS 组件、却全量引入 CSS，体积还是下不来。

**深入**

后台项目常见写法是：

```js
import ElementPlus from 'element-plus';
import 'element-plus/dist/index.css';
app.use(ElementPlus);
```

这样开发省事，生产包会把整库带上。按需引入的目标是：页面用了 Button、Table，构建结果里就主要只有这些组件及其依赖。

常见做法：

- 手动按需导入组件，并引入对应样式
- 使用库官方推荐的解析器，配合 `unplugin-vue-components` 自动导入
- 确认组件库的包导出是 ESM，这样没用到的模块才有机会被摇掉
- 样式按组件路径引入，或走官方的样式按需方案
- 图标、日期 locale 单独处理，不要默认全量

按需引入能换来的，主要是：

- 首屏 JS / CSS 更小，弱网和低端机器更明显
- 构建更快，缓存也更好拆
- 依赖关系更清楚，能看出这个页面到底用了库里的什么

也有代价。自动按需依赖插件扫描，漏扫动态组件名时会出现运行时找不到组件。全量引入在内部管理系统、组件几乎都会用到、又更看重接入速度时，也不一定不可接受。选型看首屏预算和组件覆盖面：面向公网、首屏敏感，按需更重要；组件几乎全用上，全量的额外成本会下降。

验收不要只看有没有写按需插件。打开构建分析，确认未使用的组件没有进主包，再看 CSS 是否仍是一整份 `index.css`。

**例子**

```js
import { ElButton, ElTable } from 'element-plus';
import 'element-plus/es/components/button/style/css';
import 'element-plus/es/components/table/style/css';

app.component('ElButton', ElButton);
app.component('ElTable', ElTable);
```

页面模板里继续用 `el-button`、`el-table`。再用自动导入后，组件注册可以由插件补上，但样式策略仍要按官方文档配好。

**追问**

- 只按需引入 JS，CSS 全量引入行不行：功能能跑，体积往往还是大。组件库 CSS 常常是大头之一，样式也要按需或走官方推荐的引入方式。
- 开了 tree-shaking 为什么包还是很大：可能仍在全量 `app.use`，或库的入口把所有组件都导出执行了。用构建分析看实际打进去的模块，再查引入方式。

## 78. 自动导入 unplugin 有什么注意点？

**先答**

`unplugin-auto-import` 常用来自动导入 `ref`、`computed`、路由和 store 里的 API，`unplugin-vue-components` 常用来自动注册组件。它们能少写很多 import，但会让依赖从源码表面消失。项目里要生成类型声明，配好 ESLint，并让团队统一用或统一不用。动态组件名、重名导出、测试环境和编辑器跳转，都要提前验证，避免“本地能跑、检查和构建各说各话”。

**深入**

Vite 项目里常见组合是这两个插件，再加组件库 resolver。模板里直接写 `<ElButton />`，脚本里直接用 `ref`，插件在编译时补上导入或注册。

要注意这些点：

- 生成 `auto-imports.d.ts`、`components.d.ts`，并纳入 TypeScript 工程，否则 `vue-tsc` 会报找不到名字
- ESLint 要声明这些全局名字，或使用插件提供的配置，避免满屏 `no-undef`
- 类型文件要提交到仓库，还是本地生成，团队先定下来。CI 里如果没生成，类型检查会失败
- 自动导入的是项目约定的 API。业务组件是否自动注册，最好限定目录，例如只扫 `src/components`
- 组件库自动导入时，确认 resolver 和样式按需方案匹配当前库版本
- 动态组件 `<component :is="name">` 如果 `name` 是运行时字符串，插件可能扫不到，需要显式导入或预先注册
- 两个库导出同名组件时，自动解析可能拿错，这时改回手写 import
- 单测、Storybook、SSR 入口也要能跑到同一套插件，否则只有业务页面能解析这些名字

自动导入减少的是样板代码，没有减少依赖本身。读代码时，新人看不到 `import { ref } from 'vue'`，需要靠文档和类型声明知道这是约定。核心业务模块如果希望依赖一目了然，也可以继续手写 import，只对 Vue API 或组件库开启自动导入。

改了插件配置后要重启开发服务。编辑器如果还拿着旧的类型文件，会出现“页面正常、编辑器报红”。

**例子**

```js
import AutoImport from 'unplugin-auto-import/vite';
import Components from 'unplugin-vue-components/vite';
import { ElementPlusResolver } from 'unplugin-vue-components/resolvers';

export default {
  plugins: [
    AutoImport({
      imports: ['vue', 'vue-router', 'pinia'],
      dts: 'src/auto-imports.d.ts',
      resolvers: [ElementPlusResolver()],
    }),
    Components({
      dts: 'src/components.d.ts',
      resolvers: [ElementPlusResolver()],
    }),
  ],
};
```

**追问**

- 自动导入后还要不要写 `import { ref } from 'vue'`：开了对应约定就可以不写。没开自动导入的目录、脚本或测试文件，仍按普通模块显式导入。
- 为什么模板里组件能显示，`vue-tsc` 却报错：多半是 `components.d.ts` 没生成，或没被 `tsconfig` 包含。先看类型文件在不在，再看插件有没有扫到这个组件。

## 79. Vite 里 Vue 项目常见配置有哪些？

**先答**

Vue3 项目一般用 `@vitejs/plugin-vue` 处理单文件组件，路径别名常用 `@` 指向 `src`，开发时用 `server.proxy` 把接口转到后端，避免本地跨域。环境变量按模式放在 `.env` 文件里，客户端可读的变量要以约定前缀开头。构建侧再按浏览器范围设置目标、是否产出 sourcemap，以及预构建哪些依赖。别名、代理、TypeScript 路径要写成同一套，否则会出现开发服务器和类型检查各认一套路径。

**深入**

一份常见的 `vite.config` 会覆盖这些块：

- `plugins`：`vue()` 是基础。需要 JSX 时再加 `@vitejs/plugin-vue-jsx`。自动导入、组件扫描也挂在这里
- `resolve.alias`：例如 `@` -> `src`。`tsconfig` 的 `paths` 同步改
- `server.port`、`server.proxy`：本地把 `/api` 转到真实后端，并按需改写路径
- `css.preprocessorOptions`：全局注入 SCSS 变量、Less 配置
- `base`：部署在子路径时，静态资源公共路径要一起改
- `build.target`、`build.sourcemap`、`build.rollupOptions`：产物目标、源码映射、分包
- `optimizeDeps`：开发时预构建那些没有正确 ESM 导出的依赖

```js
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import { fileURLToPath, URL } from 'node:url';

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:3000',
        changeOrigin: true,
      },
    },
  },
});
```

开发代理只在本地开发服务器生效。打包后的页面要靠同域部署，或由网关、Nginx 把 `/api` 转走。`base`、路由 `base`、代理前缀如果各写各的，刷新子路由或请求接口时会对不上。

Vue2 项目如果还在用 Vite，插件通常是社区的 `vite-plugin-vue2`，不要直接套 Vue3 的 `@vitejs/plugin-vue`。Vue3 的 SFC、JSX、CSS Modules、`v-bind` in CSS 都依赖官方 Vue 插件这条编译链。

配置改完后，用一次开发启动和一次生产构建确认。别名错误、代理 404、环境变量没注入，这三类问题最常见。

**例子**

本地页面请求 `/api/user`，代理转到 `http://localhost:3000/api/user`。生产环境如果前后端同域，请求仍写 `/api/user`；如果接口在另一个域名，再通过环境变量切换 `baseURL`，不要把开发代理写进生产包。

**追问**

- 为什么配了 `@`，TypeScript 还提示找不到模块：运行时别名在 Vite 里，类型检查看 `tsconfig` 的 `paths`。两处都要配。
- 生产环境还需要 `server.proxy` 吗：不需要。代理是开发服务器的能力。上线后由静态资源服务器或网关处理接口转发和 history 回退。

## 80. 环境变量在 Vite Vue 项目怎么用？

**先答**

Vite 通过 `import.meta.env` 读取环境变量。只有以 `VITE_` 开头的变量会暴露给客户端代码。`.env`、`.env.local`、`.env.[mode]`、`.env.[mode].local` 按优先级加载，改完后要重启开发服务。这些值在构建时会被静态替换，所以不能把真正的密钥放进 `VITE_` 变量。接口地址、应用标题这类前端本来就要公开的配置，才适合放这里。

**深入**

内置常量每个项目都能用：

- `import.meta.env.MODE`：当前模式
- `import.meta.env.BASE_URL`：部署基础路径
- `import.meta.env.PROD` / `DEV`：是否生产、是否开发
- `import.meta.env.SSR`：是否在服务端运行

自定义变量写在 env 文件里：

```bash
VITE_API_BASE=/api
VITE_APP_TITLE=订单中心
```

代码里读 `import.meta.env.VITE_API_BASE`。所有 env 值都是字符串，需要布尔或数字时自己转换。没加 `VITE_` 前缀的变量，例如 `DB_PASSWORD`，不会进入客户端包。

加载优先级从高到低大致是：进程里已有的环境变量、`.env.[mode].local`、`.env.[mode]`、`.env.local`、`.env`。`.local` 只留在本机，应加入 `.gitignore`。默认 `vite` 是 `development` 模式，`vite build` 是 `production` 模式；也可以 `vite build --mode staging`，再准备 `.env.staging`。

还要分清 `NODE_ENV` 和 mode。`vite build --mode development` 时，mode 是 `development`，`NODE_ENV` 仍可以是 `production`。判断代码走开发还是生产压缩逻辑，看 `import.meta.env.PROD` 更直接。

TypeScript 项目可以在 `vite-env.d.ts` 里给 `ImportMetaEnv` 补上自定义字段，编辑器才能提示 `VITE_APP_TITLE`。这个声明文件里不要写 `import`，否则类型扩展可能失效。

HTML 里也可以用 `%VITE_APP_TITLE%` 做常量替换。它适合改标题这类静态文本，复杂条件仍放回 JS。

**例子**

```js
const apiBase = import.meta.env.VITE_API_BASE;
const appTitle = import.meta.env.VITE_APP_TITLE;

if (import.meta.env.DEV) {
  console.log('当前接口地址', apiBase);
}
```

生产构建后，`import.meta.env.DEV` 为假，这段日志可以被摇掉。

**追问**

- 为什么改了 `.env` 页面还是旧值：Vite 启动时读取 env 文件。改完后重启开发服务，再确认当前 mode 加载的是哪一份文件。
- `VITE_` 变量能放接口密钥吗：不能。它会打进前端源码，浏览器里就能看到。密钥留在服务端，前端只拿公开配置。

## 81. Vue 项目如何做接口封装？

**先答**

接口封装的目标是让页面只调用业务函数，例如 `getOrderList(params)`，请求细节集中在一层里处理。通常会建一个 HTTP 实例，统一 `baseURL`、超时、请求头和错误处理。再按业务模块拆 API 文件。token 注入、错误码提示、登录失效，放在拦截器或统一错误处理里。页面负责传参、收数据和展示 loading，不各自复制一套 axios 配置。

**深入**

一层比较清楚的拆法是：

- `request` 实例：创建客户端，挂拦截器
- `api/order.ts`、`api/user.ts`：按模块导出函数，函数里只写 URL、方法和参数
- 页面或组合函数：调用这些函数，处理列表、空态、提交结果

```js
import axios from 'axios';

export const http = axios.create({
  baseURL: import.meta.env.VITE_API_BASE,
  timeout: 15000,
});

http.interceptors.request.use((config) => {
  const token = getToken();
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

封装时建议先定这些约定：

- 成功时返回什么：直接返回业务数据，还是保留完整响应。团队统一一种，页面里不要有的取 `res`、有的取 `res.data.data`
- 失败时谁提示：网络错误、业务错误码，是拦截器统一弹，还是页面自己处理。表单校验失败通常要留给页面展示字段错误
- 重复请求：搜索框快速输入时，取消上一次未完成的请求
- 下载、上传：单独函数处理 `blob` 和进度，不要和普通 JSON 接口混在一个默认配置里
- 类型：入参和返回值写清楚，页面少猜字段

不要把所有业务逻辑都塞进拦截器。拦截器适合做横切的事：带 token、记日志、处理 401、把后端错误结构转成统一形状。某个页面特有的确认框、字段回填，留在页面里。

组合式写法可以把“请求 + loading + error”收成 `useRequest` 一类函数，页面只关心何时调用、结果怎么渲染。列表页的查询参数、分页，也尽量留在页面或页面级组合函数里，不必一上来就进全局 store。

**例子**

```js
export function getOrderList(params) {
  return http.get('/orders', { params });
}

export function createOrder(payload) {
  return http.post('/orders', payload);
}
```

页面里调用 `getOrderList({ page: 1 })`。如果拦截器没有拆包，就从响应里取业务数据；如果已经统一返回 `data`，页面直接用返回值。URL 和请求头拼接不再散落在各个页面。

**追问**

- 拦截器里直接 `alert` 所有错误合适吗：不合适。登录失效、无权限可以统一处理；字段校验、可恢复的业务错误，留给页面决定怎么展示。
- 为什么页面不要直接 `axios.get`：每个页面自己写超时、token 和错误处理，后面改鉴权或换接口前缀时会漏改。收口到实例和模块函数后，横切逻辑只改一处。

## 82. 登录态失效在 Vue 里怎么统一处理？

**先答**

登录态失效要在请求层统一发现，再清掉本地用户状态并跳转登录页，不要每个页面各自判断。响应拦截器里看到 401，或看到后端约定的登录失效错误码，就走同一套退出流程。路由守卫负责拦住未登录访问，接口层负责处理“本来有 token、服务端已经不认了”的情况。多个请求同时失败时，只跳转一次，并记下原地址，登录后能回来。前端处理只提升体验，接口鉴权仍以后端为准。

**深入**

失效通常有两条入口：

- 进入页面前：路由守卫发现没有 token，直接去登录页
- 使用过程中：token 过期、被踢下线、服务端会话失效，接口返回 401

第二条如果散落在页面 `catch` 里，总会有页面漏写。统一流程可以是：

1. 响应拦截器识别未授权
2. 清理 token、用户信息、权限路由等本地状态
3. 如果当前已经在登录页，就不再跳
4. 否则跳到登录页，并把当前路由记到查询参数里
5. 登录成功后回到原地址

并发请求要防抖。列表页同时发出五个请求，五个都 401 时，不能连续 `push` 五次登录页。用一个标记位表示“正在处理失效”，后续 401 直接失败返回即可。

如果项目有刷新令牌：

- 发现访问令牌过期，先尝试刷新
- 刷新成功后，重放刚才失败的请求
- 刷新也失败，再走清状态和跳登录
- 刷新过程中，其他 401 请求先排队，避免同时打出多次刷新

token 放在哪里，会影响前端能不能读到它。`localStorage` 里的 token 可由拦截器取出并写入请求头。`HttpOnly` Cookie 前端脚本读不到，请求要带上凭证，失效同样看 401。无论哪种，都不要把“按钮藏起来了”当成已经安全。

Pinia 里的用户 store 提供 `logout`，拦截器调这个 action，页面上的头像、权限菜单会跟着消失。只清 `localStorage`、不清内存状态，界面上还会显示已登录。

**例子**

```js
let redirecting = false;

http.interceptors.response.use(
  (res) => res,
  async (error) => {
    const current = router.currentRoute.value;
    if (error.response?.status === 401 && !redirecting && current.path !== '/login') {
      redirecting = true;
      const redirect = current.fullPath;
      await userStore.logout();
      await router.replace({ path: '/login', query: { redirect } });
      redirecting = false;
    }
    return Promise.reject(error);
  },
);
```

**追问**

- 为什么路由守卫不能替代 401 处理：守卫只在导航时检查本地是否像已登录。token 在停留页面期间过期，只有后续接口能发现。两边都要做。
- 登录成功后怎么回到原页面：跳登录时带上 `redirect`。登录成功后先恢复用户信息和动态路由，再 `replace` 到这个地址，避免返回键又回到登录页。

## 83. 按钮权限怎么做？

**先答**

按钮权限按权限码控制显示或禁用。登录后把当前用户的权限码放进 store，页面用计算属性、自定义指令或权限组件判断。菜单能进某个页面，不等于页面上每个按钮都能点。前端隐藏只改善界面，提交和导出这类操作，接口仍要再鉴权一次。

**深入**

中后台通常把权限拆成三层：能进哪些路由、菜单上显示哪些入口、页面里哪些按钮可见。按钮层用的是更细的权限码，例如 `order:export`、`user:disable`。

常见落地方式有三种：

- 模板里直接判断。权限点少、页面简单时最直观
- 自定义指令，例如 `v-permission="'order:export'"`。适合大量按钮要统一处理显示或禁用
- 权限组件包一层。需要占位、提示文案或同时处理多个子节点时更合适

```html
<el-button v-if="userStore.hasPermission('order:export')">
  导出
</el-button>
```

显示策略要先和产品约定：

- 没有权限就隐藏。适合“这个人根本不该看到这个能力”
- 没有权限就禁用，并给出原因。适合流程上暂时不能操作，或需要让人知道入口存在

指令如果选择直接移除 DOM，要在权限变化或节点更新时再判断一次，并在卸载时清掉自己加的监听。权限数据刷新后，已经挂上的指令不会自动按新权限重算，除非指令的 `updated` 里重新执行判断。更稳的做法是让按钮的可见性来自响应式权限集合，权限一变，视图跟着变。

权限码集合放在 Pinia 或 Vuex 里，组件不要各自再请求一遍。切换账号或退出登录时清掉旧权限，避免下一个用户短暂看到上一个账号的按钮。超级管理员可以按角色放行，但判断逻辑仍应收口到同一个 `hasPermission`，页面里不要散落多套规则。

前端判断挡不住直接调接口。导出、删除、改状态这些写操作，后端必须按当前登录身份再验一次。前端权限负责体验和误操作防护，真正的安全边界在服务端。

**例子**

```js
export const useUserStore = defineStore('user', {
  state: () => ({ permissions: [] }),
  getters: {
    hasPermission: (state) => (code) => state.permissions.includes(code),
  },
});
```

```js
app.directive('permission', {
  mounted(el, binding) {
    applyPermission(el, binding.value);
  },
  updated(el, binding) {
    applyPermission(el, binding.value);
  },
});

function applyPermission(el, code) {
  const store = useUserStore();
  const allowed = store.hasPermission(code);
  el.toggleAttribute('disabled', !allowed);
  el.classList.toggle('is-disabled', !allowed);
}
```

这个例子按禁用处理，并且要求指令绑在原生按钮上。`el-button` 这类组件应改它自己的 `disabled` 属性，或直接用 `v-if`。若业务要求隐藏，优先 `v-if`；在指令里移除 DOM 时，还要处理权限再次变化后的恢复。

**追问**

- 权限码存在前端会被改吗：会被改。所以它只能决定界面，不能当授权凭证。接口每次都按服务端会话或令牌里的真实权限判断。
- 同一个按钮又看角色又看数据状态怎么做：角色权限和业务状态分开算。没有权限就隐藏或禁用；有权限但当前单据状态不允许，再用业务规则禁用，并提示原因。

## 84. Vue 项目白屏常见原因有哪些？

**先答**

白屏多半是应用没挂上、当前路由没匹配到可渲染页面，或渲染过程中抛了未捕获错误。排查时先看控制台和网络：脚本有没有报错，JS/CSS 有没有 404，当前地址有没有落到路由表。登录后白屏还要单独查动态路由是否已经 `addRoute`，以及挂载节点是否存在。

**深入**

可以按“应用有没有启动起来”和“路由有没有画出页面”两段看。

应用没起来时，常见原因是：

- 入口脚本执行失败。语法错误、依赖没装对、环境变量缺失，都会让 `createApp().mount()` 走不到
- 主包或关键 CSS 加载失败。发版后旧页面还开着，再去拉已经被替换掉的 chunk，控制台常见 chunk load error
- `index.html` 里找不到挂载节点。`mount('#app')` 时节点不存在，页面就是空的
- 公共路径配错。部署到子路径后，JS/CSS 仍按根路径去取，资源 404
- history 模式刷新子路由时，服务器没有回退到 `index.html`，浏览器拿到的是 404 页面

应用起来了但内容区空白时，常见原因是：

- 当前路径匹配不到路由。动态路由还没恢复就进入了业务地址，通配 404 又还没挂上，可能既不进业务页也不进明确的 404
- 路由匹配到了，但异步页面组件加载失败，又没有配置失败态
- 根组件或布局在渲染时读了 `undefined` 的深层字段，整棵树挂掉
- 守卫里反复重定向，页面停在中间态
- 权限接口一直 pending，启动流程把首屏渲染堵住了，又没有骨架或加载态

Vue3 的 `app.config.errorHandler` 能接到渲染、生命周期、`setup` 里的不少错误，但 `setTimeout`、原生事件、部分游离 Promise 不一定进得来。路由懒加载失败走 `router.onError`。这些都要单独兜住，并准备降级界面。

history 模式部署时，Nginx 一类服务器要把找不到的前端路径回退到 `index.html`，否则刷新子路由会直接变成服务器 404。hash 模式刷新通常还能进页面，但动态路由丢了照样可能白屏，因为丢的是前端路由表。

排查顺序可以固定下来：控制台错误、网络面板资源状态、当前路由是否匹配、`#app` 里有没有节点、是不是登录后才出现。先定位在哪一段断了，再改对应层。

**追问**

- 为什么本地正常、部署后白屏：优先查公共路径、history 回退、接口环境变量和静态资源缓存。本地开发服务器会兜住很多路径问题，生产静态托管不会。
- 白屏和进入 404 页怎么区分：404 页说明应用和路由都在工作，只是当前地址没有对应页面。白屏通常是渲染中断、资源失败，或连路由出口都没画出来。

## 85. 什么是 Vue 的异步更新队列？

**先答**

Vue 改完数据后，不会每改一个字段就立刻重绘。同一轮事件循环里的多次变更会进入队列，按组件去重后再批量刷新 DOM。所以赋值是同步完成的，页面更新是异步完成的。要读更新后的 DOM，需要等 `nextTick`。

**深入**

异步队列解决的是重复渲染。一次点击处理函数里如果连续改了姓名、状态、列表三项，同步更新会让同一个组件渲染三遍。Vue 把这些变更记下来，等当前调用栈清空后，在微任务阶段统一刷新。同一个组件在这一轮里通常只更新一次。

更新链路可以记成：

- 数据变化触发相关副作用
- 组件更新任务进入队列，同一个任务会去重
- 当前代码跑完后，调度器刷新队列
- 父组件先更新，再更新需要更新的子组件
- DOM 此时才和最新状态对齐

所以会出现这种时机差：

```js
count.value += 1;
console.log(el.textContent); // 多半还是旧 DOM

await nextTick();
console.log(el.textContent); // 这时才是新 DOM
```

`ref`、`reactive` 上的值本身已经是新的，延后的是视图。不要为了读状态去等 `nextTick`，那是在等 DOM。

队列还解释了几件常见现象：

- `watch` 默认 `flush: 'pre'`，在组件渲染前执行。要在回调里读更新后的 DOM，用 `flush: 'post'`，或直接 `nextTick`
- 在同一轮里反复改同一个字段，视图只体现最后一次结果
- 更新过程中如果又改了会触发渲染的数据，可能再排进下一轮。在 `updated` 里改自己依赖的数据，容易造成循环更新

Vue2 和 Vue3 都是异步批量更新，调度实现不同，使用结论一样。Vue3 还提供 `flushSync`，可以强制同步刷新，只适合极少数必须立刻量 DOM 的场景，日常不要用它绕开队列。

**追问**

- 为什么连续 `await nextTick()` 两次：一次通常就能等到本轮 DOM 更新。如果更新后又触发了新的状态变化，才需要再等下一轮。
- 队列刷新用的是宏任务还是微任务：Vue3 用 Promise 微任务刷新队列，通常会在当前脚本结束后、下一次重绘前完成。Vue2 的 `nextTick` 优先微任务，环境不支持时会退到宏任务。业务上按“当前调用栈结束后再等 DOM 更新”来用即可。

## 86. 为什么不要在模板里直接改复杂对象还不考虑响应？

**先答**

模板负责根据状态渲染，复杂对象的增删改应放到方法或组合函数里。直接在模板表达式里改对象，来源难追踪，也容易改到一份已经失去响应式的副本。能不能更新视图，取决于你改的是不是 Vue 正在追踪的那份数据，以及这种改法会不会触发更新。

**深入**

要分开看两件事：一是修改有没有发生在响应式数据上，二是模板适不适合承担复杂修改。

视图更新的前提是：被改的对象仍是响应式代理，并且这次修改能被拦截。

- Vue2 里，对象后加的字段、直接按下标改数组、直接改数组长度，默认检测不到，需要 `this.$set` 或能触发更新的数组方法
- Vue3 的 Proxy 能拦截新增、删除和下标赋值，直接改字段通常没问题
- `toRaw` 拿出来的原始对象、`markRaw` 标记过的对象、解构后丢掉响应式的普通变量，改了都不会通知视图
- `shallowRef` 只在替换 `.value` 时触发。只改内部字段，页面可能不动

模板插值和计算属性应保持只读。渲染过程中改状态，可能让同一轮更新反复触发。事件处理里写 `@click="user.name = 'Lin'"` 语法上能跑，复杂对象仍应放进方法：

- 别人读模板时看不出数据是谁改的，排查困难
- 容易顺手改到 props 或父组件传入的对象，单向数据流被打乱
- 复杂嵌套一多，很难确认当前改的是响应式数据，还是某次 `JSON.parse`、接口缓存返回的普通对象

更稳的写法是：模板只读状态、只绑定事件；事件处理函数里改响应式数据。要替换整份列表时，给响应式引用赋新数组。要改某一项时，改那一项的字段，并保证列表本身仍是响应式的。

```js
function rename(row, name) {
  row.name = name;
}
```

```html
<input :value="row.name" @input="rename(row, $event.target.value)">
```

接口返回的大对象如果先放进普通变量，再把其中一部分塞进页面，也要确认塞进去的那份后来有没有被做成响应式。看起来“改了没反应”，很多时候是改错了对象。

**追问**

- Vue3 里在模板写 `obj.count++` 可以吗：如果 `obj` 是响应式的，视图通常会更新。复杂修改仍应放进方法，模板保持只读和事件绑定。
- 为什么改了数组里某个对象的字段，有时列表不刷新：先确认数组和该对象都还在响应式链路里。如果列表来自 `toRaw`、普通拷贝，或外层是只追踪替换的 `shallowRef`，改内部字段不会触发更新。

## 87. shallow 数据和普通响应式怎么选？

**先答**

普通 `ref` 和 `reactive` 会深层追踪，内部字段变化也能驱动视图，适合表单、联动和需要改局部字段的状态。`shallowRef` 和 `shallowReactive` 只追踪浅层：前者只在替换 `.value` 时更新，后者只追踪第一层属性。大对象每次都整体替换、或内部结构不该被 Vue 代理时，用浅层更合适。

**深入**

深层响应式的好处是改哪里都能更新。代价是对象越大、嵌套越深，代理和依赖收集的成本越高。浅层响应式把追踪范围收窄，更新条件也变得更明确。

几组 API 的差别：

- `ref`：基本类型靠 `.value`；对象会再做成深层响应式
- `shallowRef`：只追踪 `.value` 的替换。里面的对象保持原样，改内部字段默认不触发更新
- `reactive`：对象深层响应
- `shallowReactive`：只有根属性是响应式的。`state.list = next` 能更新；`state.list.push(item)`、`state.list[0].name = 'A'` 默认不能，因为数组本身没有被做成深层响应式

适合浅层的场景：

- 大表格、长列表每次都用新数组整体替换
- 图表、地图、编辑器这类第三方实例，内部状态很多，也不该被 Proxy 包一层
- 从外部系统拿来的大块不可变数据，页面只关心“这一份有没有换成下一份”

适合普通响应式的场景：

- 表单字段互相联动，改一个输入就要刷新提示
- 树形数据、可编辑表格，会改深层字段
- 计算属性依赖对象内部的多个字段

```js
const tableRows = shallowRef([]);

async function load() {
  tableRows.value = await fetchRows(); // 替换后视图更新
}

const form = reactive({
  name: '',
  address: { city: '' }, // 深层字段也要驱动表单
});
```

`shallowRef` 里如果确实改了内部数据，又必须刷新，可以调用 `triggerRef`。这是补救手段，说明这份数据的更新粒度可能一开始就选错了。图表实例用 `shallowRef` 保存即可，因为浅层 `ref` 不会把内部对象再做成深层响应式。如果这份实例还可能被放进 `reactive` 或普通 `ref`，再补 `markRaw`。

选择时看两件事：视图依赖的是深层字段，还是整份替换；这份数据会不会被频繁深层修改。表单走深层，大块只读或整表替换走浅层。

**追问**

- `shallowRef` 包一个对象后，模板里改它的字段为什么没反应：浅层 `ref` 只在 `.value` 被替换时触发。内部字段不是它的追踪目标。要深层更新就改用普通 `ref`，或改完整份再赋回去。
- `shallowReactive` 和 `shallowRef` 怎么选：一组相关、主要改第一层属性的状态，用 `shallowReactive`。一份可能被整体替换的数据，用 `shallowRef` 更直接。

## 88. `defineModel` 是什么？

**先答**

`defineModel` 是 Vue 3.4 起在 `script setup` 里可用的编译宏，用来简化自定义组件上的 `v-model`。它帮你声明对应的 prop 和 `update:xxx` 事件，并返回一个可写的 `ref`。子组件改这个 `ref` 时，会通知父组件更新。它减少样板代码，背后仍是原来的 `v-model` 约定。

**深入**

Vue3 组件上的 `v-model` 默认对应 `modelValue` 和 `update:modelValue`。以前要自己写 props、emits，再把输入转发出去。`defineModel` 把这套声明收成一行。

```vue
<script setup>
const title = defineModel();
</script>

<template>
  <input v-model="title">
</template>
```

父组件继续写 `<BookTitle v-model="title" />`。多个绑定用参数名：`defineModel('count')` 对应父组件的 `v-model:count`。

它返回的 `ref` 可以在脚本里读写。赋值会触发更新事件。需要修饰符时，可以解构出第二个值：

```js
const [title, modifiers] = defineModel({
  set(value) {
    if (modifiers.trim) return value.trim();
    return value;
  },
});
```

使用时注意这些边界：

- 它是编译宏，只在 `script setup` 里用，不需要从 `vue` 导入
- 复杂校验、多个来源合成一个值、需要精细控制何时同步时，仍可以手写 props 和 emit
- 给 `defineModel` 设了 `default`，父组件又完全没传这个绑定时，子组件改本地值，父组件可能收不到，出现两边不一致。需要默认值时，优先让父组件给出初始值
- 它不改变单向数据流的原则。值仍由父组件持有，子组件通过更新事件请求修改

Vue 3.4 时它还是实验特性，Vue 3.5 起转为稳定。老项目如果还停在 3.3 及更早，继续手写 `modelValue` 即可。

**追问**

- `defineModel` 和普通 `ref` 有何不同：普通 `ref` 只是组件内部状态。`defineModel` 返回的值连着父组件的 `v-model`，改它会向外同步。
- 为什么设了 default 还可能父子不一致：父组件没提供该绑定时，子组件按默认值工作；子组件随后更新，父组件没有对应状态可接，两边就会分开。

## 89. `useSlots` 和 `useAttrs` 做什么？

**先答**

`useSlots` 和 `useAttrs` 是组合式 API，用来在 `setup` 或 `script setup` 里拿到插槽和透传属性，对应 Options API 里的 `$slots` 和 `$attrs`。封装组件时常用它们判断某个插槽在不在、把未声明的属性和事件继续交给内部组件。两者都要在 `setup` 同步阶段调用。

**深入**

`script setup` 里没有 `this`，模板外访问插槽和 attrs 时，用这两个函数。

```js
import { useSlots, useAttrs } from 'vue';

const slots = useSlots();
const attrs = useAttrs();
```

`useSlots` 返回当前插槽对象。可以据此判断父组件有没有提供 `header`、`footer`，再决定要不要渲染对应结构。插槽内容本身仍建议在模板里用 `<slot>` 渲染，脚本里更适合做“有没有、要不要显示容器”这类判断。

`useAttrs` 返回未作为 props 声明的属性，以及 Vue3 里一并放进来的 `class`、`style` 和监听器。封装输入框、按钮、表格时，自己消化要统一处理的 props，其余用 `v-bind="attrs"` 交给内部真实控件。

```vue
<script setup>
defineOptions({ inheritAttrs: false }); // Vue 3.3+
const attrs = useAttrs();
</script>

<template>
  <input class="inner-input" v-bind="attrs">
</template>
```

要注意这些点：

- 已经写进 `defineProps` 的字段不会再出现在 attrs 里。封装层如果把内部组件的 props 全部重新声明一遍，调用方再传就进不了内部
- Vue3 的 attrs 包含监听器。Vue2 的监听器在 `$listeners`，迁移时不要漏
- 单根组件默认会把 attrs 落到根节点。外壳多包一层 `div` 时，要关掉自动继承，再绑到内部节点
- `class` 和 `style` 会合并。其他属性更适合只落到真正接收它们的控件上
- attrs 对象能反映最新透传值，官方并不把它当成可侦听的响应式数据。要根据某个透传值做逻辑时，把它声明成 props 更合适
- 插槽对象不是响应式数据，不要 `watch` 它，也不要指望依赖 `slots.header` 的计算属性一定能跟着插槽变化更新。插槽有无变化，放在渲染和模板里判断

模板里仍然可以直接写 `$slots`、`$attrs`。这两个函数解决的是脚本侧访问，尤其是 `script setup`。

**追问**

- 为什么封装后 `placeholder` 没了：它很可能落到外层节点上了。设置 `inheritAttrs: false`，再把 attrs 绑到内部输入框。
- `useAttrs()` 返回值能不能解构：不要解构后再当响应式用。attrs 会更新，解构出来的是当时的值。需要某个字段时，按 `attrs.placeholder` 这样取，或把它提升为 props。

## 90. 表格二次封装通常统一什么？

**先答**

表格二次封装通常统一分页参数、加载态、空状态、查询和重置、列配置，以及操作列这类重复结构。业务页只传列、查询条件和行数据差异。请求时机、选择行、排序字段也尽量收口，避免每个列表页各写一套。封装层要把原表格的属性和插槽透传出去，留下扩展空间。

**深入**

中后台列表页高度相似：上面筛选，中间表格，下面分页。二次封装的目标是把这些不变部分固定下来，让业务页只描述“这一页有哪些列、怎么查”。

通常会统一这些内容：

- 查询模型：页码、每页条数、排序字段、筛选条件。重置时回到第一页并清空条件
- 请求过程：`loading`、失败重试、空数据、接口错误提示
- 分页组件和表格的同步。切换 pageSize 时页码策略要固定，例如回到第一页
- 列配置：标题、字段、宽度、对齐、是否排序。复杂单元格用插槽或作用域插槽交给业务页
- 工具栏：刷新、密度、列展示开关。有需要再统一，避免一上来做成万能配置器
- 操作列：编辑、删除、更多。权限按钮也在这一层接权限码
- 多选、展开行、合计行。项目里如果大多数列表都用，再收进封装

业务页理想形态接近：

```html
<ProTable
  :columns="columns"
  :request="fetchOrders"
  :query="query"
>
  <template #status="{ row }">
    <StatusTag :value="row.status" />
  </template>
</ProTable>
```

封装时容易做过头。列完全配置化以后，遇到合并单元格、自定义表头、行内编辑，配置会比直接写模板更难读。稳妥的边界是：请求、分页、加载、空状态统一；单元格展示能插槽就插槽；特别个性化的列表允许退回原始表格。

还要守住透传：

- 内部表格需要的原生属性和事件继续传下去
- 原表格的插槽转到封装组件上
- 需要调用 `clearSelection`、`doLayout` 这类方法时，用 `defineExpose` 转出去

分页和查询条件要不要进 URL，按产品决定。要分享或刷新后还在，就把关键查询同步到路由 query。这也可以由封装层统一做，业务页只声明哪些字段进地址栏。

**追问**

- 每个列表接口字段都不一样，封装怎么接：约定一层适配。封装组件收 `request`，由业务页把接口结果转成 `{ list, total }`。不要让封装层去猜每一种后端字段名。
- 为什么不建议把所有列都改成 JSON 配置：展示逻辑一旦变复杂，配置会缺少模板的表达力。配置适合稳定、重复的列；变化多的单元格留给插槽。

## 91. 表单二次封装通常统一什么？

**先答**

表单二次封装通常统一布局、标签宽度、校验触发时机、提交和重置、错误提示位置，以及只读详情态。字段很多且重复时，再用配置描述表单项。封装层负责把值、校验结果和提交动作收口，具体控件仍尽量复用现有 UI 库，并透传原表单能力。

**深入**

后台表单常见重复劳动是：同样的标签对齐、同样的必填规则、同样的提交按钮禁用、同样的失败提示。二次封装先统一这些交互，再考虑要不要配置化。

通常会统一这些内容：

- 布局：横向或纵向、标签宽度、栅格间距。同一产品里表单看起来应是一套
- 数据入口：用 `v-model` 或明确的 `model` 接收表单对象，避免每个字段各自对外同步
- 校验：规则集中定义，提交前统一 `validate`。失败时滚到第一个错误项
- 提交：防重复点击、提交中禁用按钮、成功后的提示和关闭策略
- 重置：恢复初始值，并清掉校验状态。只清空值、留下红字，体验会乱
- 模式：新建、编辑、只读详情共用同一套字段，只读时切换展示方式
- 错误展示：字段下方提示，还是顶部汇总。项目里应固定一种主方式

配置化适合字段类型稳定的表单，例如输入框、选择器、日期、开关：

```js
const fields = [
  { prop: 'name', label: '姓名', type: 'input', required: true },
  { prop: 'status', label: '状态', type: 'select', options: statusOptions },
];
```

配置解决的是“字段清单和基础规则”。联动、动态显隐、跨字段校验，很快就会超出简单配置。这些逻辑放在页面或组合函数里，通过计算后的 fields、rules 交给封装表单，比继续给配置加开关更清楚。

还要注意：

- 初始值要完整。编辑态等接口回来再填充时，先给空结构，避免控件从 `undefined` 跳到有值
- 校验规则和提交数据分开。展示用的临时字段，提交前要去掉
- 弹窗里的表单，关闭时重置，避免下一次打开还留着上一次的值和错误
- 封装后仍要能用 UI 库原来的表单项插槽。某个字段特别定制时，不要逼业务页改封装源码

表单封装的验收标准是：业务页能较快做出一张合格表单，定制字段时也不被封装挡住。

**追问**

- 校验放配置里还是放页面里：通用必填、长度、格式可以进配置。跨字段、依赖接口结果的校验放页面，再交给表单统一执行。
- 编辑页和详情页要不要两套组件：优先同一套表单切模式。字段结构和校验规则只维护一份，详情态关掉编辑能力即可。

## 92. Vue 项目如何做首屏优化？

**先答**

首屏优化先让当前路由真正需要的代码和数据尽快到达。路由懒加载、组件库按需引入、压缩和缓存用来减资源；关键接口并行，非关键模块延后。还要给加载过程明确反馈，避免长时间白屏。优化前后用实际包体积和首屏时间核对，不要只凭感觉拆包。

**深入**

Vue 项目首屏慢，常见是首包太大、请求排成一串、或者页面要等所有权限和配置都回来才开始渲染。

代码侧可以做这些：

- 路由组件写成 `() => import('...')`，按页面拆包
- UI 库按需引入，去掉没用到的语言包、图标和整库样式
- 很大且首屏用不到的弹层、图表、编辑器，做成异步组件，真正渲染时再加载
- 生产构建打开压缩，静态资源用带 hash 的长缓存。HTML 本身不要被长时间强缓存，否则发版后还引用旧入口
- 依赖预构建和合理的拆包策略，避免一个业务页把整站组件都打进首包

数据侧可以做这些：

- 首屏真正阻塞渲染的接口并行发出
- 用户信息、权限路由如果必须先拿到，给启动过程加加载态，不要静默停住
- 列表页先出结构和骨架，表格数据回来再填
- 能延后的字典、埋点、非当前页预取，放到首屏完成之后

体验侧可以做这些：

- 路由切换给进度条或局部 loading
- 内容结构稳定的页面用骨架屏，减少布局跳动
- 图片给尺寸，首屏图控制体积和格式
- 错误时给出可重试界面。chunk 加载失败时提示刷新，避免一直空白

```js
const routes = [
  { path: '/login', component: () => import('../views/Login.vue') },
  { path: '/orders', component: () => import('../views/OrderList.vue') },
];
```

还要避免几种看起来在优化、实际伤害首屏的做法：拆包拆得过碎，请求次数暴涨；所有页面都 `keep-alive`，内存和激活成本上升；为了预取把很多未来页面提前下载，抢了当前页带宽。登录后必进的首页可以少拆或不拆，低频页面再懒加载。

如果业务确实依赖服务端渲染或预渲染，那是另一层方案。普通中后台更常见的收益，仍然来自首包体积、接口时序和加载反馈。

**追问**

- 路由懒加载后第一次进页为什么顿一下：当前页代码这时才下载执行。可以显示切换中状态，并对用户下一步很可能进入的页面做有限预取。
- 怎么判断优化有效：看首包体积、关键接口耗时、首次内容出现时间和可交互时间。只看打包分析、不看真实页面，容易优化错地方。

## 93. Vue 长列表怎么优化？

**先答**

长列表优先减少一次渲染的节点数。能分页就分页，必须连续滚动再上虚拟列表，只渲染可视区域附近的行。每一行保持稳定 `key`，避免深层无意义的响应式开销，行内组件也要克制。数据量和交互方式不同，方案也不同，上千条还全量渲染，滚动和更新都会变慢。

**深入**

列表慢，通常慢在三处：一次创建太多 DOM，每一行都是深层响应式和复杂组件，以及更新时比对范围太大。

按数据使用方式选方案：

- 后台管理列表：分页最直接。每页 20 到 50 条，配合查询条件，大多数场景够用
- 需要连续滚动、总量又很大：虚拟列表。只渲染可视窗口加少量缓冲行，滚动时复用或替换行
- 消息流、日志这类不断追加：分页加载或虚拟滚动，并限制内存里保留的最大条数

虚拟列表要处理行高。行高固定时计算简单。行高不固定时，要测量或预估，否则滚动条会跳动。表格如果既要固定表头又要虚拟滚动，优先用 UI 库已经做好的虚拟化能力，自己拼的成本通常更高。

和 Vue 相关的注意点：

- `key` 用稳定业务 id。用 index 时，插入删除后行内状态容易错位
- 大列表如果每次都是整表替换，可以用 `shallowRef` 保存行数据，减少深层代理
- 行组件保持精简。每一行都挂复杂弹层、编辑器和深层侦听，成本会乘上可见行数
- `v-once`、`v-memo` 适合确认很少变化的行内容。数据会改的单元格不要乱加
- 筛选和排序尽量在数据层完成，再把当前页结果交给列表。不要先渲染全量再靠 CSS 隐藏

```html
<div class="viewport" @scroll="onScroll">
  <div class="phantom" :style="{ height: totalHeight + 'px' }"></div>
  <div class="window" :style="{ transform: `translateY(${offset}px)` }">
    <Row v-for="item in visibleItems" :key="item.id" :item="item" />
  </div>
</div>
```

这是虚拟列表的基本结构：外层撑开总高度，内层只放可见行。生产项目优先用成熟实现，自己写时要补上行高、缓冲和滚动定位。

长列表还要控制更新来源。轮询如果每次都换一整份新数组，即使开了虚拟滚动，可见行也会反复重建。能按 id 复用就复用，能局部改就局部改。

**追问**

- 分页和虚拟列表怎么选：用户按页查询、需要跳页和统计总数时，分页更合适。需要像本地长文档一样连续滚动时，再用虚拟列表。
- 为什么长列表里不要用随机 `key`：每次渲染 `key` 都变，行会被反复销毁重建，输入状态和组件实例都留不住，性能也会明显变差。

## 94. Vue 项目如何避免内存泄漏？

**先答**

内存泄漏通常来自组件卸载后，定时器、全局监听、订阅、第三方实例和未完成请求还握着旧组件。创建副作用的地方就要约定谁来停掉。`onUnmounted` 或 `onBeforeUnmount` 里清理。`keep-alive` 页面还要在 `deactivated` 时暂停，避免“没卸载所以一直跑”。

**深入**

Vue 组件销毁后，如果还有外部引用指向它的状态、DOM 或闭包，这块内存就回收不掉。页面来回切得越多，泄漏越明显。

常见来源和处理：

- `setInterval`、`setTimeout`、`requestAnimationFrame`：卸载时 `clear`
- `window`、`document`、事件总线、`mitt` 订阅：在对应的解绑函数里移除同一个监听
- `IntersectionObserver`、`ResizeObserver`、`MutationObserver`：调用 `disconnect`
- 图表、地图、编辑器实例：调用库自己的 `dispose` 或 `destroy`，再断开 DOM 引用
- WebSocket、EventSource：关闭连接
- 未完成的请求：用 `AbortController` 取消，或至少在回调里判断组件是否还活着，避免回来后继续改已卸载页面的状态
- 自己创建的 `watch`、`effectScope`：组件外创建的要手动 `stop`

```js
onMounted(() => {
  window.addEventListener('resize', onResize);
  timer = setInterval(load, 5000);
});

onUnmounted(() => {
  window.removeEventListener('resize', onResize);
  clearInterval(timer);
  chart?.dispose();
});
```

组合式写法里，能在 `setup` 同步阶段注册的侦听和生命周期，组件卸载时 Vue 会帮你停掉一部分。定时器、原生监听、第三方实例不在这个范围内，必须自己清。

`keep-alive` 要单独看。缓存页切走时不会走卸载，`onUnmounted` 不会执行。轮询和窗口监听如果只写在挂载和卸载里，缓存期间会一直活着。这类副作用放到 `onActivated` 开启、`onDeactivated` 暂停。缓存数量也要用 `max` 限制，否则页面实例和 DOM 会越积越多。

其他容易忽略的点：

- 把组件实例、DOM 节点存进全局变量或模块级数组后忘了删
- 闭包里引用了组件状态，又被外部长期持有
- 控制台为了调试挂到 `window` 上的对象，上线前拿掉
- 自定义指令在 `mounted` 加了监听，却没在 `unmounted` 移除

排查时可以反复进出同一页面，看内存是否阶梯上涨且回不去，再对时间线和堆快照里的 Detached DOM、未关闭的监听下钻。先建立“谁创建谁销毁”的约定，比事后到处补清理更有效。

**追问**

- 请求回来时组件已经切走了怎么办：取消请求，或用标记忽略过期结果。不要让回调继续写这个页面的状态，更不要再操作已经不存在的 DOM。
- 为什么加了 `onUnmounted` 还有泄漏：页面可能被 `keep-alive` 缓存了，卸载钩子不会走。或者监听加在匿名函数上，卸载时移除的不是同一个函数引用。

## 95. 第三方 DOM 库和 Vue 怎么共存？

**先答**

图表、地图、富文本这类库自己操作 DOM。Vue 负责准备容器和业务数据，等节点挂载后再初始化第三方实例，数据变化时调用库的更新方法，组件卸载时销毁实例。实例用 `shallowRef` 保存，必要时再 `markRaw`，避免被做成深层响应式。容器还受 `v-if` 控制时，要等它重新出现后再初始化或刷新。

**深入**

冲突点在于两边都想当 DOM 的主人。Vue 按虚拟 DOM 更新节点，第三方库也可能直接改同一块节点。稳妥的分工是：Vue 渲染一个空容器，库只在这个容器里工作。

```vue
<script setup>
import { onMounted, onUnmounted, ref, shallowRef, watch } from 'vue';
import * as echarts from 'echarts';

const props = defineProps({
  data: { type: Array, default: () => [] },
});

const el = ref(null);
const chart = shallowRef(null);

onMounted(() => {
  chart.value = echarts.init(el.value);
  chart.value.setOption(buildOption(props.data));
});

watch(() => props.data, (data) => {
  chart.value?.setOption(buildOption(data));
});

onUnmounted(() => {
  chart.value?.dispose();
  chart.value = null;
});
</script>

<template>
  <div ref="el" class="chart"></div>
</template>
```

初始化时机：

- 在 `onMounted` 之后做。这时模板 `ref` 才能拿到真实 DOM
- 容器要有明确宽高。高度为 0 时，图表可能初始化成空白
- 容器被 `v-if` 藏起来时，挂载阶段可能拿不到节点。等显示后再初始化
- 弹窗、抽屉打开后才有宽高。打开后如果图表是空白，多半要 `resize` 或重新 `setOption`
- `keep-alive` 页回来时走 `onActivated`，按需 `resize`，不要假设 DOM 尺寸一直没变

更新方式：

- 业务数据变了，调用库的 API 更新。上面的 watch 默认只在数组引用变化时触发；父组件若原地改某一项，需要替换整份数组，或给 watch 打开 `deep`
- 配置很大时，按库的建议决定是合并更新还是整体替换
- 窗口尺寸变化要监听 `resize`，卸载时移除

销毁同样重要。只把组件卸掉、不调用 `dispose`，画布、WebGL 上下文和内部监听可能还在。容器节点如果被第三方挪走或改写，Vue 下次更新也可能对不上。销毁后把实例引用清空。

实例不要放进普通 `reactive` 或普通 `ref`。普通 `ref` 会把对象做成深层响应式，图表内部字段很多，既浪费，也可能干扰库自己的读写。`shallowRef` 不会深层代理内部对象，这就够用。如果实例还可能被塞进响应式对象，再加 `markRaw`。

如果第三方库还依赖全局脚本、CSS 或特定 DOM 位置，在入口按需加载，样式冲突用容器隔离。Vue 组件卸载后，全局只应留下库本身，不应留下上一页的实例。

**追问**

- 为什么图表实例用 `shallowRef`：普通 `ref` 会把对象做成深层响应式。第三方实例不需要这层代理，还可能因为内部字段被拦截而出问题。
- 容器用 `v-show` 和 `v-if` 有何不同：`v-show` 节点还在，实例可以保留，显示后补一次尺寸刷新。`v-if` 会销毁节点，回来时通常要重新初始化。

## 96. Vue2 升 Vue3 要关注哪些点？

**先答**

升级前先盘点构建链、Vue Router、状态库、UI 库和业务里的破坏性写法。运行时从 `new Vue` 换成 `createApp`，响应式、`v-model`、事件 API、过滤器、生命周期名称都有变化。依赖如果还没有 Vue3 版本，页面语法改完也跑不起来。大项目优先渐进迁移，先保证能构建、能登录、核心流程可回归。

**深入**

迁移成本通常不在单个语法，而在生态和大量旧页面。动手前先列清单：

- Vue 自身升到 3
- Vue Router 3 到 4，Vuex 3 到 4，或评估迁到 Pinia
- UI 库是否有对应 Vue3 版本，例如 Element UI 到 Element Plus
- 构建工具是否支持 Vue3 单文件组件。Vue CLI 老项目常一起评估迁到 Vite
- 自定义指令、插件、全局混入、事件总线

代码层常见变化：

- 创建应用改成 `createApp(App).use(router).mount('#app')`，全局 API 挂到 app 实例上
- Vue2 的 `filters` 移除，改用计算属性或方法
- 组件 `v-model` 从 `value` + `input` 改成 `modelValue` + `update:modelValue`，`.sync` 改成 `v-model:prop`
- 实例事件总线 `$on`、`$off`、`$once` 移除，跨组件通知改用明确的 store 或 mitt
- 生命周期 `beforeDestroy`、`destroyed` 改为 `beforeUnmount`、`unmounted`
- `$listeners` 并入 `$attrs`，`$children`、`$scopedSlots` 等旧实例 API 要替换
- 自定义指令钩子改名，`inserted` 对到 `mounted`，`unbind` 对到 `unmounted`
- `v-if` 和 `v-for` 同时使用时的优先级变了，迁移后要复查列表渲染
- 异步组件改为 `defineAsyncComponent`
- 过渡 class 从 `v-enter` 改为 `v-enter-from`

响应式方面，Vue3 用 Proxy，新增属性和改数组下标通常可以直接写。但解构丢失响应、改到原始对象、错误替换整个 `reactive` 引用，仍然会让页面不更新。Options API 在 Vue3 里还能用，不必为了 Composition API 把所有页面重写一遍。

推荐节奏：

- 先升构建和依赖，打开兼容构建或按模块改破坏性 API
- 公共组件、指令、请求层先改，业务页再跟
- 每迁完一块就回归登录、权限、表格、表单这些主路径
- 全部稳定后再关掉兼容模式，并清掉仅为迁移保留的写法

TypeScript、测试和监控能降低回归风险。没有测试时，至少准备核心页面的手工验收清单。IE 不再是 Vue3 的目标环境，如果业务还要求支持旧浏览器，这是升级前就要确认的硬条件。

**追问**

- 能不能只改语法、UI 库暂时不动：通常不行。UI 库深度依赖 Vue 的版本和内部 API，Vue2 组件库不能直接跑在 Vue3 上。
- 迁移时要不要同步改成 `script setup`：不必。先完成能运行的 Vue3 迁移，写法升级可以按页面逐步做。

## 97. 什么是迁移构建或兼容模式？

**先答**

迁移构建指 Vue3 提供的 `@vue/compat`。它让应用先以接近 Vue2 的行为跑在 Vue3 运行时上，遇到不兼容 API 时给出警告。这样可以先完成依赖替换和构建切换，再按警告逐项改掉旧写法。兼容模式是过渡手段，全部改完后应切回普通 Vue3 构建，并关闭兼容行为。

**深入**

大项目很难在一次提交里改完所有破坏性变更。迁移构建的作用，是把“先跑起来”和“改干净”拆开。

典型用法是把 `vue` 别名到 `@vue/compat`，编译器和运行时都按兼容配置工作。默认兼容行为接近 Vue2，也就是常说的 `MODE: 2`。`configureCompat` 只管运行时；模板里的旧语法还要在编译器选项里配 `compatConfig`。某个特性已经改完，可以单独把它配成 Vue3 行为。

```js
import { configureCompat } from 'vue';

configureCompat({
  MODE: 2,
  COMPONENT_V_MODEL: false, // 运行时按 Vue3 的 v-model 处理
});
```

```js
// vite / vue-loader 的编译配置同样要打开兼容
compilerOptions: {
  compatConfig: {
    MODE: 2,
  },
}
```

单文件组件还可以按组件配置 `compatConfig`，适合一个文件一个文件地收口。`@vue/compat` 的版本应和当前 Vue 3 版本对齐。

迁移构建能帮上的忙：

- 识别过滤器、旧 `v-model`、旧生命周期、旧全局 API 等还没改的地方
- 让一部分 Vue2 写法暂时继续工作，给业务回归留时间
- 配合官方迁移说明，按警告类型分批处理

它覆盖不了的部分也要心里有数：

- UI 库、插件如果只支持 Vue2，兼容构建救不了，必须换 Vue3 版本或找替代
- 依赖 Vue2 私有内部实现的库，即使开了兼容也可能失败
- 性能表现不能代表最终的 Vue3 生产表现
- 兼容模式不是新项目的起点，也不适合长期留在线上当常态

实践上可以分三步：先在兼容模式下让现有业务跑通；再按模块消化警告，优先处理公共组件和高频页面；警告清完后去掉 `@vue/compat` 别名，用普通 Vue3 构建再做一轮完整回归。每关掉一类兼容特性，就核对相关页面，避免“本地没警告、某个冷门页还在用旧 API”。

**追问**

- 开了兼容模式还要不要改代码：要改。兼容模式只是降低一次切完的风险，最终仍要换成 Vue3 写法，并移除兼容包。
- 为什么有的页面开了兼容仍然报错：这个页面或它的依赖可能用了兼容层没有覆盖的 Vue2 内部行为，或者 UI 库本身还不支持 Vue3。

## 98. Vue 单文件组件包含什么？

**先答**

单文件组件就是 `.vue` 文件，通常包含 `template`、`script` 和 `style` 三块。`template` 描述结构，`script` 描述逻辑，`style` 描述样式。一个文件对应一个组件。构建工具会把这三块拆开编译，再合成浏览器能运行的模块。还可以按需加 `lang`、`scoped`、`setup` 和自定义块。

**深入**

SFC 把一个组件的结构、逻辑、样式放在同一文件里，阅读和搬迁都更方便。最小形态可以只有脚本和模板。

```vue
<script setup>
import { ref } from 'vue';
const count = ref(0);
</script>

<template>
  <button @click="count += 1">{{ count }}</button>
</template>

<style scoped>
button { padding: 4px 8px; }
</style>
```

各块的职责：

- `template`：声明式模板。一个组件通常只有一个 `template` 块。也可以用渲染函数，但后台业务页更常见模板
- `script`：组件逻辑。可以是 Options API，也可以是 `script setup`。同一个文件里允许普通 `script` 和 `script setup` 同时存在，普通那段常用来补充组件名或额外导出
- `style`：组件样式。可以写多个 `style` 块。`scoped` 做样式隔离，`module` 走 CSS Modules，`lang="scss"` 接预处理器

构建时，`@vue/compiler-sfc` 或对应 loader 会解析这个文件，分别编译模板、脚本和样式。模板会变成渲染函数，所以运行时不一定需要完整编译器。样式会按 `scoped` 或 CSS Modules 处理后再注入。

其他常见能力：

- `src`：把某一块拆到外部文件，适合特别长的模板或样式
- 自定义块：例如 `<i18n>`、`<docs>`，由额外插件处理。没有对应插件时，这些块不会自动生效
- `defineOptions`：在 `script setup` 里补充组件名等选项，`keep-alive` 的 `include` 会用到名字

团队通常还会约定：页面组件用 `script setup`，样式默认 `scoped`，组件名和文件名保持稳定。SFC 本身不强制这些，但约定能减少每个人一种写法。

**追问**

- 一个 `.vue` 文件能写多个组件吗：常规用法是一个文件一个组件。多个组件应拆文件，否则注册、热更新和样式作用域都会变乱。
- 为什么生产环境有时还要带编译器：如果运行时还要编译字符串模板，就需要完整构建。预编译 SFC 的项目，通常用运行时构建即可。

## 99. 为什么说 Vue 适合中后台？

**先答**

中后台页面以表格、表单、筛选、权限和布局为主，交互模式重复。Vue 的模板写法直观，单文件组件便于协作，路由、状态管理和 UI 库也成熟，能较快搭出稳定的业务系统。它适合这类项目，靠的是开发效率和生态完整，页面性能和工程质量仍然取决于具体设计和实现。

**深入**

中后台的特点比较固定：页面多、角色多、表单表格多、发布节奏快、团队人员流动也常见。选型时更看重上手成本、组件复用和长期维护。

Vue 在这些点上比较贴合：

- 模板接近 HTML，后台页面的结构容易读。条件和列表指令能直接表达常见界面
- SFC 把一个页面或组件收在一个文件里，适合按业务模块拆分
- Vue Router 能支撑嵌套布局、动态路由和权限菜单
- Pinia 或 Vuex 能集中放登录用户、权限码、字典这类共享状态
- Element Plus、Ant Design Vue 等组件库覆盖表格、表单、弹窗、树这些后台高频控件
- Options API 和 Composition API 可以共存，老页面和新页面能渐进演进
- `keep-alive`、自定义指令、插槽这些能力，刚好对应缓存列表页、按钮权限、表格单元格定制

这些能力能缩短从需求到可用页面的路径。一个列表页通常是筛选区、表格、分页和操作列；一个编辑页通常是表单、校验和提交。Vue 加组件库可以把这些骨架很快立起来，业务差异再落到列配置、校验规则和接口上。

也要看到边界：

- 中后台同样会遇到首包过大、长列表卡顿、权限只做了前端、组件封装过度等问题。框架选对了，这些问题仍要单独处理
- 强交互、重可视化的页面，一样要控制更新范围，必要时接入虚拟列表和第三方图表
- 团队规范比框架口号更影响后期维护。目录、请求封装、权限模型和表单表格约定，决定了项目能不能持续加页面

所以面试里说 Vue 适合中后台，重点讲交付效率和生态，同时补上工程约束。能讲清楚权限、缓存、封装边界，比只说“上手简单”更有说服力。

**追问**

- 中后台为什么还要关心 Composition API：页面一多，表格查询、权限、字典请求会反复出现。组合函数能把这些带状态的逻辑抽出去，Options API 也能写，只是复杂复用时组合式更清楚。
- Vue 中后台最容易失控的地方是什么：公共组件过度封装、权限只藏按钮、列表页状态不回收。这些会让后续改需求的成本迅速上升。

## 100. `effectScope` 适合什么场景？

**先答**

`effectScope` 用来把一组响应式副作用收成一个作用域，包括 `computed`、`watch`、`watchEffect`。调用 `scope.stop()` 时，里面的副作用会一起停止。组件内部创建的副作用，Vue 会随组件卸载自动停掉。`effectScope` 更适合组件外的逻辑、可独立启停的组合函数，以及需要成组清理的库代码。

**深入**

Vue3 的响应式副作用默认要有主人。写在 `setup` 里的侦听器，组件卸载时会自动停止。如果在组件外创建 `watch`，或者一个组合函数被手动启动、手动销毁，就需要一个明确的停止入口。`effectScope` 提供的就是这个入口。

```js
import { effectScope, computed, ref, watchEffect } from 'vue';

const count = ref(0);
const scope = effectScope();

scope.run(() => {
  const doubled = computed(() => count.value * 2);
  watchEffect(() => console.log(doubled.value));
});

scope.stop();
```

`scope.run()` 里创建的计算属性和侦听器，都会登记到这个作用域。`stop()` 之后，它们不再追踪依赖，也不会继续执行。作用域里还可以再嵌套子作用域，停止父作用域时，子作用域默认一起停。

适合用它的场景：

- 组合函数可能在 `setup` 之外调用，需要调用方决定何时销毁
- 一块功能会反复创建和释放，例如打开工作台时启动一组侦听，关闭时全部停掉
- 插件、状态库或工具函数内部要管理一组副作用，又不想把停止函数一个个往外传
- 需要在作用域销毁时做额外清理，用 `onScopeDispose`

```js
import { effectScope, onScopeDispose, ref } from 'vue';

function useMouse() {
  const x = ref(0);
  const scope = effectScope(true); // 独立作用域，不挂到当前父作用域

  scope.run(() => {
    const onMove = (e) => { x.value = e.clientX; };
    window.addEventListener('mousemove', onMove);
    onScopeDispose(() => window.removeEventListener('mousemove', onMove));
  });

  return { x, stop: () => scope.stop() };
}
```

`effectScope(true)` 会创建独立作用域。它不会被外层作用域自动收集，必须自己 `stop()`。这适合生命周期和当前组件不一致的逻辑，用错了也更容易泄漏，所以停止函数一定要交出去。

组件里普通的 `watch` 不必先包一层 `effectScope`。Vue 已经给组件实例准备了作用域。只有在副作用的存活时间不再等于当前组件时，才需要自己建作用域。`getCurrentScope()` 可以拿到当前活跃作用域，库代码里偶尔用它判断自己是不是跑在某个作用域中。

**追问**

- 组件里的 `watch` 为什么通常不用手动停：`setup` 期间创建的侦听器会登记到当前组件的作用域，卸载时一起停止。组件外创建的才要自己管。
- `onScopeDispose` 和 `onUnmounted` 怎么选：清理逻辑如果属于某个 `effectScope`，用 `onScopeDispose`，作用域停掉时就会执行。只跟组件卸载绑定的 DOM 副作用，继续用 `onUnmounted`。
