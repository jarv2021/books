# JavaScript 基础面试题

## 1. JavaScript 有哪些数据类型？

**先答**

原始类型有 `undefined`、`null`、`boolean`、`number`、`bigint`、`string`、`symbol`。其余是对象，包括数组、函数、日期。原始类型按值使用，对象按引用使用。

**深入**

规范里的语言类型就是这 7 种原始类型加 Object。`typeof` 能区分大部分原始类型，但有两个例外：`typeof null === 'object'` 是历史遗留；函数的 `typeof` 是 `'function'`，函数本质上仍是可调用对象。

原始值不可变。字符串方法返回新字符串，不会改原值。对象赋值拷的是引用，两个变量可以指向同一个对象。

`number` 是 IEEE 754 双精度，所以 `0.1 + 0.2 !== 0.3`。超过 `Number.MAX_SAFE_INTEGER` 的整数会丢精度，这时用 `bigint`。`bigint` 不能直接和 `number` 混算。

`symbol` 用作唯一键，适合给对象加不会被普通字符串键撞上的元信息。`Symbol.for` 会走全局注册表，`Symbol()` 每次都是新值。

判断数组用 `Array.isArray`，不要用 `typeof`，也不要只靠 `instanceof Array`，因为跨 iframe 时数组的原型链可能对不上。

**追问**

- 包装对象：`'a'.length` 能用，是因为访问时临时装箱，装箱对象用完就丢，不要手动 `new String()`。
- `typeof` 未声明变量：非严格模式下返回 `'undefined'`，不会直接抛错；已声明但在暂时性死区里的 `let` 会抛错。

## 2. `==` 和 `===` 有什么区别？

**先答**

`===` 比较类型和值，不做隐式转换。`==` 会先转换再比较。业务代码默认用 `===`。`Object.is` 还能区分 `+0` / `-0`，并认为 `NaN` 等于自身。

**深入**

`===` 在类型不同时直接为 false。`NaN === NaN` 为 false，`+0 === -0` 为 true。

`==` 的规则更绕。常见结果：

- `null == undefined` 为 true，它们和其他值用 `==` 比较时不再继续转换
- `'' == 0`、`'0' == 0`、`false == 0` 都为 true
- 对象和原始值比较时，对象会先转成原始值

所以 `[] == false`、`[0] == false` 这类结果不适合靠直觉记，业务里直接避开 `==`。

一个实用例外是 `value == null`，它同时覆盖 `null` 和 `undefined`。除此之外优先 `===`。

`Object.is(NaN, NaN)` 为 true，`Object.is(+0, -0)` 为 false。`Array` 查找、`Map` 键比较用的是接近 `SameValueZero` 的规则：`NaN` 能找到，`+0` 和 `-0` 视为相同。

**追问**

- 为什么 ESLint 常开 `eqeqeq`：减少隐式转换带来的误判。
- 对象比较：`{} === {}` 为 false，因为比的是引用。

## 3. 什么是作用域和作用域链？

**先答**

作用域决定变量在哪里可见，常见有全局、函数和块级。查找变量时从当前作用域向外层找，直到全局，这就是作用域链。JavaScript 是词法作用域，作用域在定义时确定。

**深入**

`var` 是函数作用域，函数里的 `var` 在整个函数可见，哪怕写在 `if` 里面。`let` 和 `const` 是块级作用域，只在最近的 `{}` 里可见。

词法作用域看的是代码写在哪里，不是函数在哪里被调用：

```js
const value = 'outer';
function outer() {
  const value = 'inner';
  function inner() {
    console.log(value);
  }
  return inner;
}
outer()(); // inner
```

`inner` 定义在 `outer` 里，所以它找到的是 `outer` 的 `value`，与调用位置无关。

作用域链在函数创建时就确定，执行时沿着这条链查找。遮蔽是内层同名变量挡住外层变量。块级作用域还带来暂时性死区：进入作用域后、声明语句执行前，访问 `let` / `const` 会抛错。

**追问**

- `for (var i = 0; i < 3; i++)` 里的定时器为什么都打印 3：`var` 只有一个函数级绑定，循环结束后 `i` 已经是 3。改成 `let` 后，每次循环都有新的块级绑定。
- 全局 `var` 和 `let`：浏览器里 `var` 会成为 `window` 属性，`let` 不会。

## 4. 什么是闭包？有哪些使用场景？

**先答**

闭包是函数加上它定义时所在的词法环境。外层函数返回后，内层函数仍能访问外层变量。常见用途是私有状态、函数工厂、防抖节流和回调里保留上下文。

**深入**

```js
function createCounter() {
  let count = 0;
  return function () {
    count += 1;
    return count;
  };
}
const counter = createCounter();
counter(); // 1
counter(); // 2
```

`createCounter` 已经返回，但 `count` 还活着，因为返回的函数仍引用着这个环境。闭包保存的是变量本身，不是调用当时的快照。

循环加 `var` 时，多个回调共享同一个 `i`，所以都会看到最终值。用 `let`、闭包或 `bind` 都能让每次迭代拿到独立的值。

闭包不是免费的。如果闭包一直被全局变量、定时器或 DOM 监听引用，它捕获的大对象就不能回收。页面销毁时要清定时器、解绑事件，并把不再需要的引用断开。

模块模式、柯里化、`once` 函数，底层都是闭包在保存状态。

**追问**

- 闭包和内存泄漏：泄漏的关键是“本该释放的引用还被握着”，不是闭包这个语法本身。
- 闭包能否修改外层变量：能。它拿到的是可写的绑定，不是只读副本。

## 5. 请解释原型和原型链。

**先答**

每个对象都有内部原型，指向另一个对象或 `null`。读取属性时，自身没有就沿原型链向上找。函数的 `prototype` 是给实例用的原型对象。`class` 是原型继承的语法糖。

**深入**

要分清三个东西：

- 函数有 `prototype`，只有函数作为构造器时它才重要
- 实例的内部原型可以通过 `Object.getPrototypeOf(obj)` 看到
- `obj.__proto__` 是历史访问器，新代码不要依赖

```js
function User(name) {
  this.name = name;
}
User.prototype.say = function () {
  return this.name;
};
const user = new User('Lin');
user.say(); // Lin
```

`user.say` 自己没有，就到 `User.prototype` 上找。再往上是 `Object.prototype`，最后是 `null`。

写属性时默认写在对象自身，不会改到原型上，除非这个属性是原型上的 setter。改 `User.prototype` 会影响所有实例。把原型方法写成箭头函数会丢掉动态 `this`。

`instanceof` 检查的是构造函数的 `prototype` 是否出现在对象的原型链上。`Object.create(null)` 做出的对象没有 `Object.prototype`，适合当纯字典，但没有 `toString` 等方法。

**追问**

- `hasOwnProperty` 和 `in`：前者只看自身，后者会查原型链。
- 为什么扩展内置原型危险：会影响所有用到该原型的代码，还可能和未来语言特性冲突。

## 6. `this` 的指向如何确定？

**先答**

普通函数的 `this` 看调用方式。默认调用时，非严格模式指向全局，严格模式是 `undefined`。对象方法指向该对象。`call` / `apply` / `bind` 显式指定。`new` 指向新实例。箭头函数没有自己的 `this`，用外层词法 `this`。

**深入**

优先级可以这样记：`new` 最高，然后是显式绑定，再是隐式的对象调用，最后是默认绑定。

```js
const user = {
  name: 'Lin',
  say() { return this.name; },
  sayArrow: () => this?.name,
};
user.say(); // Lin
const fn = user.say;
fn(); // 严格模式或模块里通常是报错或 undefined
```

方法一旦被取出来单独调用，隐式绑定就丢了。回调、定时器、解构后的方法都常见这个问题。

箭头函数不能靠 `call` 改 `this`，也不能当构造函数。它适合回调，不适合对象方法和原型方法。

`bind` 返回新函数，并且 `new` 调用 bind 后的函数时，`new` 仍然优先，`this` 会指向新实例。

**追问**

- 事件监听里的 `this`：普通函数作为 DOM 监听器时，`this` 通常是当前元素；箭头函数则是外层 `this`。
- 为什么 React 类组件方法要 bind：把方法传出去当回调后，调用方式不再是对象方法。

## 7. `new` 操作符做了什么？

**先答**

`new` 会创建新对象，把新对象的原型连到构造函数的 `prototype`，用新对象作为 `this` 执行构造函数。如果构造函数返回对象，就返回该对象，否则返回新对象。

**深入**

```js
function myNew(Ctor, ...args) {
  if (typeof Ctor !== 'function') {
    throw new TypeError('Ctor must be a function');
  }
  const obj = Object.create(Ctor.prototype);
  const result = Ctor.apply(obj, args);
  return result !== null && (typeof result === 'object' || typeof result === 'function')
    ? result
    : obj;
}
```

构造函数返回数字、字符串时，`new` 仍返回新实例。返回对象或函数时，返回值会取代实例。箭头函数没有 `prototype`，也不能 `new`。

`class` 的构造过程同样走这套机制。派生类里必须先 `super()`，因为 `this` 要等父类构造完成后才能用。

**追问**

- 忘记 `new` 调用构造函数：非严格模式下 `this` 可能指向全局，属性会泄漏到全局；严格模式会报错。ES6 class 调用时必须带 `new`。
- `Object.create` 和 `new`：前者按指定原型创建对象，不会执行构造函数。

## 8. 浅拷贝和深拷贝有什么区别？

**先答**

浅拷贝只复制第一层，嵌套对象仍共享引用。深拷贝会递归复制嵌套结构。`JSON.parse(JSON.stringify())` 只适合简单 JSON 数据。

**深入**

浅拷贝的常见写法：`Object.assign({}, obj)`、`{ ...obj }`、`arr.slice()`、`[...arr]`。第一层改了互不影响，第二层对象还是同一个。

JSON 法的限制：

- 函数、`undefined`、`symbol` 会丢失或变成 `null`
- `Date` 变成字符串
- `NaN`、`Infinity` 变成 `null`
- `Map`、`Set`、`RegExp` 处理不正确
- 循环引用会直接抛错

手写深拷贝至少要处理：原始值、数组、普通对象、循环引用。循环引用用 `WeakMap` 记录“原对象到拷贝对象”的映射。更完整时再处理 `Date`、`RegExp`、`Map`、`Set`。

结构化克隆 `structuredClone` 能处理循环引用、`Date`、`Map`、`Set`，但不能克隆函数和 DOM 节点。面试时先问清数据里有哪些类型，再选方案。

**追问**

- 为什么不可变更新常用浅拷贝：每次只复制变化路径上的对象，其余结构继续共享，成本更低。
- 展开运算符是深拷贝吗：只展开一层。

## 9. `null` 和 `undefined` 有什么区别？

**先答**

`undefined` 表示声明了但还没有值，或属性、参数不存在。`null` 表示主动给出的空值。`typeof undefined` 是 `'undefined'`，`typeof null` 是 `'object'`。

**深入**

这些情况会得到 `undefined`：变量只声明未赋值、函数没有 `return`、对象缺少该属性、数组越界。`null` 通常是代码明确写出来的，用来表示“这里现在没有对象”。

JSON 里没有 `undefined`。`JSON.stringify({ a: undefined })` 会丢掉这个键；数组里的 `undefined` 会变成 `null`。接口约定里要先分清“字段缺失”和“字段值为 null”。

判断时：

- 只判断 `null` 用 `value === null`
- 同时判断两者用 `value == null`
- 不要用 `if (!value)` 判断空值，因为 `0`、`''`、`false` 也会走进去

默认参数只在值是 `undefined` 时生效，传入 `null` 不会触发默认参数。

**追问**

- 可选链遇到 `null`：`obj?.a` 在 `obj` 为 `null` 或 `undefined` 时返回 `undefined`。
- 为什么接口有时返回 `null`：很多后端用 `null` 表示空对象或空字段，前端要按接口约定处理，不要一律当成缺失。

## 10. 如何判断一个变量的类型？

**先答**

原始类型先用 `typeof`。数组用 `Array.isArray`。需要区分普通对象、日期、正则时，用 `Object.prototype.toString.call(value)`。自己的类实例可用 `instanceof`。

**深入**

`typeof` 的结果：

- `'undefined'`、`'boolean'`、`'number'`、`'bigint'`、`'string'`、`'symbol'`、`'function'`
- `null`、数组、普通对象都是 `'object'`

`Object.prototype.toString.call([])` 得到 `'[object Array]'`，日期是 `'[object Date]'`。这是区分内置类型的稳妥办法。

`instanceof` 沿原型链查找。跨 iframe 的数组，`instanceof Array` 可能为 false。`Symbol.hasInstance` 还能自定义 `instanceof` 行为。

判断普通对象时，还要排除 `null`。判断空对象可以看 `Object.keys(obj).length === 0`，但前提是它确实是普通对象。

**例子**

```js
function getType(value) {
  return Object.prototype.toString.call(value).slice(8, -1).toLowerCase();
}
```

**追问**

- 为什么不用 `value.constructor === Array`：`constructor` 可被改写，跨环境也不可靠。
- TypeScript 里的类型判断：编译后的 JavaScript 仍然要靠这些运行时判断，类型本身会被擦除。

## 11. 什么是事件委托？

**先答**

事件委托是把子元素的事件监听放到父元素上，利用冒泡统一处理。这样监听器更少，后插入的子节点也能响应。

**深入**

事件流分捕获、目标和冒泡。委托通常听冒泡阶段。点击子节点后，事件从目标向上冒泡，父节点的监听器通过 `event.target` 判断真实来源。

```js
list.addEventListener('click', (event) => {
  const item = event.target.closest('[data-id]');
  if (!item || !list.contains(item)) return;
  console.log(item.dataset.id);
});
```

`closest` 用来处理点到按钮内部图标的情况。还要确认找到的节点仍在委托容器内。

不是所有事件都适合委托。`focus`、`blur` 不冒泡，要用捕获或 `focusin`、`focusout`。`mouseenter` 也不冒泡。滚动事件是否冒泡要按具体 API 看，常见做法是直接听滚动容器。

委托减少了监听器数量，但父节点回调里要尽快判断目标，避免每次点击都做很重的计算。

**追问**

- `stopPropagation` 会怎样：子节点阻止冒泡后，父节点委托就收不到。组件库内部如果乱停冒泡，外层委托会失效。
- `event.target` 和 `event.currentTarget`：前者是实际点击节点，后者是当前正在执行监听器的节点。

## 12. 解释一下执行上下文和调用栈。

**先答**

执行上下文是一次代码执行时的环境，里面有变量、作用域链和 `this`。函数调用时创建新上下文并入栈，返回后出栈。调用栈溢出通常来自没有终止条件的递归。

**深入**

执行上下文大致分三类：全局上下文、函数上下文、`eval` 上下文。进入函数时，会建立该次调用的变量环境、确定 `this`，并接上定义时的作用域链。

调用栈后进先出。同步代码会一直执行到当前栈清空。异步回调不会插进正在运行的栈中间，而是等栈空后由事件循环送回来。所以 `setTimeout(fn, 0)` 也要等当前同步代码结束。

报错时的 stack 就是调用栈快照。从上往下看，能知道当前函数是被谁一层层调进来的。栈溢出说明调用层数超过引擎上限，常见于无限递归，或递归深度和数据规模一起涨。

执行上下文和闭包的关系：函数执行完后，上下文通常出栈；如果内部函数还引用着其中的变量，相关环境会留下来。

**追问**

- 为什么递归可以改成循环：循环复用同一个栈帧，递归每次调用都新增一层。
- 调用栈和任务队列：栈负责当前同步执行，队列负责稍后要执行的回调。
