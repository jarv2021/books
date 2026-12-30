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

## 13. 什么是变量提升和暂时性死区？

**先答**

变量提升指进入作用域时，声明会先被登记。`var` 声明会提升并初始化为 `undefined`，所以声明前读取得到 `undefined`。`let` 和 `const` 也会提升，但在声明语句执行前处于暂时性死区，读取或赋值都会抛 `ReferenceError`。函数声明提升后可以直接调用。

**深入**

引擎执行一段代码前，会先为当前作用域创建绑定。不同声明的初始化时机不同：

- `var`：绑定创建后立刻初始化为 `undefined`，赋值仍留在原来那一行
- `let` / `const`：绑定已创建，但未初始化，从作用域开始到声明语句执行为止是暂时性死区
- 函数声明：整个函数体一起提升，声明前调用也能拿到函数

```js
console.log(a); // undefined
var a = 1;

console.log(b); // ReferenceError
let b = 2;
```

暂时性死区看的是执行顺序，不是书写位置。只要声明语句还没跑到，访问就失败：

```js
function demo() {
  console.log(value);
  let value = 1;
}
demo(); // ReferenceError
```

`typeof` 对未声明变量返回 `'undefined'`，对处于死区的 `let` / `const` 仍会抛错。`const` 还必须在声明时给出初始值，不能先声明再赋值。

函数声明和 `var` 同名时，提升阶段函数声明优先，后面的 `var` 赋值会覆盖它。块级作用域里，`let` 不会变成 `window` 属性；浏览器里的全局 `var` 会。

**追问**

- 为什么说 `let` 也提升：绑定在进入作用域时已经存在，只是还不能用。外层同名变量会被内层 `let` 挡住，即使此时还在死区里。
- `class` 声明有没有死区：有。`class` 声明和 `let` 一样，声明语句执行前不能访问。

## 14. 函数声明和函数表达式有何不同？

**先答**

函数声明是 `function foo() {}` 这种语句，会整体提升，声明前就能调用。函数表达式是把函数当作值赋给变量，变量按 `var` / `let` / `const` 的规则初始化，表达式执行前不能调用。箭头函数属于表达式，没有自己的 `this`、`arguments`，也不能 `new`。

**深入**

```js
fn(); // 1
function fn() { return 1; }

// expr(); // TypeError: expr is not a function
var expr = function () { return 2; };
```

`var expr` 提升后是 `undefined`，这时调用会报“不是函数”。如果改成 `let expr`，声明前调用会因为暂时性死区抛 `ReferenceError`。

命名函数表达式的名字只在函数内部可见，适合递归，不会泄漏到外层：

```js
const factorial = function fact(n) {
  return n <= 1 ? 1 : n * fact(n - 1);
};
// fact 在外部不存在
```

函数声明必须有名字，并且作为语句出现。写成 `function foo() {}` 再立刻调用，如果前面是赋值语境，解析方式会变。IIFE 要写成表达式，例如 `(function () {})()`。

箭头函数是表达式，没有 `prototype`，也没有自己的 `arguments`。对象方法和需要动态 `this` 的回调，不要随手改成箭头函数。模块和严格模式里，块中的函数声明按块级作用域处理；旧的非严格脚本对块内函数声明有历史兼容行为，新代码不要依赖。

**追问**

- 函数表达式能否省略名字：能。匿名函数在堆栈里可读性较差，调试和递归时给名字更稳。
- 默认导出的函数声明：`export default function foo() {}` 仍是声明，模块内可以在初始化完成后按绑定规则使用。

## 15. `call`、`apply`、`bind` 有什么区别？

**先答**

三者都能指定函数的 `this`。`call` 立刻调用，参数逐个传入。`apply` 立刻调用，参数放在数组或类数组里。`bind` 不立刻执行，而是返回一个绑定了 `this` 和部分参数的新函数。箭头函数的 `this` 由词法决定，这三者改不了它。

**深入**

```js
function intro(city, role) {
  return `${this.name}-${city}-${role}`;
}
const user = { name: 'Lin' };

intro.call(user, 'Shanghai', 'FE');
intro.apply(user, ['Shanghai', 'FE']);
const bound = intro.bind(user, 'Shanghai');
bound('FE');
```

严格模式下，`call` / `apply` / `bind` 传入的 `this` 会原样使用，`null` 和 `undefined` 不会被替换成全局对象。非严格模式下，`null` 或 `undefined` 会变成全局对象，原始值会被装箱。

`bind` 的细节：

- 返回新函数，原函数不变
- 可以先绑定部分参数，调用时再补其余参数
- 绑定函数再被 `call` / `apply` 调用时，先前绑定的 `this` 仍然有效
- 用 `new` 调用绑定函数时，`new` 优先，`this` 指向新实例，绑定的对象不再生效

`apply` 适合参数个数不确定、已经是数组的场景。现在更常见的写法是 `fn.call(thisArg, ...args)`。借用数组方法时，`Array.prototype.slice.call(arrayLike)` 就是改 `this`。

**追问**

- `bind` 后再 `bind`：第二次绑定改不了已经绑定的 `this`，只能继续追加参数。
- 为什么丢失的方法要先 `bind`：方法被取出来单独调用后，隐式绑定消失，`bind` 能把 `this` 固定回原对象。

## 16. JavaScript 是传值还是传引用？

**先答**

函数传参一律是传值。原始值传入的是值的副本，函数里改形参不影响外面。对象传入的是引用的副本，函数里改对象内容，外面能看到；如果把形参重新赋成另一个对象，外面的变量仍指向原对象。所以常说“原始类型按值传递，对象按共享传递”。

**深入**

```js
function change(num, obj) {
  num = 2;
  obj.name = 'changed';
  obj = { name: 'new' };
}

let n = 1;
let user = { name: 'Lin' };
change(n, user);
n;         // 1
user.name; // changed
```

`num = 2` 只改了副本。`obj.name = 'changed'` 改的是同一个对象。`obj = { name: 'new' }` 让形参改指向新对象，调用方的 `user` 不受影响。

赋值也是同一套规则。`const a = { x: 1 }; const b = a;` 之后，`a` 和 `b` 保存的是同一个引用。`b.x = 2` 时 `a.x` 也变。`b = { x: 3 }` 只让 `b` 改指向。

浅拷贝复制的是第一层值：原始字段互不影响，嵌套对象仍共享引用。要切断嵌套共享，需要深拷贝或按路径做不可变更新。

**追问**

- 数组 `push` 为什么外面能看到：数组是对象，`push` 改的是对象内容，不是形参绑定。
- 把对象放进 `Map` 当键：比较的是引用。两个内容相同的字面量对象是两个键。

## 17. `0.1 + 0.2` 为什么不等于 `0.3`？`NaN` 有什么特点？

**先答**

`number` 使用 IEEE 754 双精度，`0.1` 和 `0.2` 在二进制里都是无限循环小数，存进内存时已经近似，相加得到 `0.30000000000000004`。比较时用误差范围，金额用整数分，或用十进制库。`NaN` 表示无效数字，它不等于任何值，包括自己，要用 `Number.isNaN` 判断。

**深入**

```js
0.1 + 0.2 === 0.3; // false
0.1 + 0.2;         // 0.30000000000000004

Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON; // true
```

`Number.EPSILON` 适合接近 `1` 的数量级。数值很大或很小时，要按相对误差比较，不能到处套这一个常数。`toFixed` 得到的是字符串，适合展示，不适合继续当精确计算的中间结果。

`NaN` 的特点：

- `typeof NaN === 'number'`
- `NaN === NaN` 为 false，`Object.is(NaN, NaN)` 为 true
- `Number.isNaN(NaN)` 为 true；全局 `isNaN('abc')` 会先转数字，结果也是 true
- `Number('abc')`、`0 / 0`、`Math.sqrt(-1)` 都会得到 `NaN`
- 任何包含 `NaN` 的算术结果通常仍是 `NaN`

`Number.isNaN` 只在值本身就是 `NaN` 时为 true，不会做类型转换。业务里优先用它。数组的 `includes`、`indexOf` 对 `NaN` 的处理不同：`[NaN].includes(NaN)` 为 true，`[NaN].indexOf(NaN)` 为 `-1`。

超过 `Number.MAX_SAFE_INTEGER` 的整数也会丢精度。这类值用 `bigint` 或字符串保存，不要先转成 `number`。

**追问**

- 为什么不能用 `toFixed(1)` 判断 `0.1 + 0.2` 是否等于 `0.3`：`toFixed` 会四舍五入成字符串，看起来像 `'0.3'`，并不能说明原数值相等。
- `NaN` 能放进 `Set` 吗：能。`Set` 和 `Map` 用 SameValueZero，认为 `NaN` 等于自身。

## 18. 什么是隐式类型转换？

**先答**

隐式类型转换是运算或比较时，引擎按规则自动把值转成另一种类型。常见目标是布尔、数字、字符串或原始值。`+`、`==`、`if` 条件、模板字符串都会触发。转换规则不直观，业务代码应显式用 `Number`、`String`、`Boolean`，比较默认用 `===`。

**深入**

转布尔时，假值只有这些：`false`、`0`、`-0`、`0n`、`''`、`null`、`undefined`、`NaN`。其余都是真值，包括 `'0'`、`'false'`、`[]`、`{}`。

`+` 的规则：先把两边转成原始值。只要有一边是字符串，就做字符串拼接；否则按数字相加。

```js
1 + '2';    // '12'
1 + true;   // 2
1 + null;   // 1
1 + undefined; // NaN
[] + [];    // ''
[] + {};    // '[object Object]'
```

对象转原始值时，会按 hint 调用 `Symbol.toPrimitive`、`valueOf`、`toString`。普通对象默认 `toString` 得到 `'[object Object]'`，数组默认 `toString` 会把元素用逗号连接。

`==` 会继续转换：`null == undefined` 为 true；数字和字符串比较时字符串转数字；对象和原始值比较时对象先转原始值。所以 `[] == false` 为 true，这类结果不适合靠记忆。

实用例外是 `value == null`，它同时判断 `null` 和 `undefined`。除此之外优先 `===`，需要数字时先 `Number(value)` 并检查 `Number.isNaN`。

**追问**

- 为什么 `[]` 是真值，`[] == false` 却是 true：前者走布尔转换，后者走 `==` 的数字转换，`Number([])` 是 `0`。
- 一元加号：`+'3'` 得到数字 `3`，`+true` 得到 `1`。它会触发数字转换，失败时得到 `NaN`。

## 19. `map`、`filter`、`reduce` 和 `forEach` 分别做什么？

**先答**

`map` 把每个元素映射成新值，返回等长新数组。`filter` 留下判断为真的元素，返回新数组。`reduce` 把数组收成一个累积值。`forEach` 只遍历做副作用，返回 `undefined`。前三个适合生成新数据，改原数组或中断循环不要指望它们。

**深入**

```js
const nums = [1, 2, 3, 4];
nums.map((n) => n * 2);            // [2, 4, 6, 8]
nums.filter((n) => n % 2 === 0);   // [2, 4]
nums.reduce((sum, n) => sum + n, 0); // 10
nums.forEach((n) => console.log(n));
```

回调参数都是 `(element, index, array)`。`map`、`filter`、`forEach` 还能传第二个参数作为回调里的 `this`。这几个方法遇到空槽会跳过，不会调用回调。

`reduce` 的初始值很重要。有初始值时，累积从初始值开始；没有初始值时，第一个实际存在的元素当初始值。空数组、或只有空槽的数组，又没给初始值，会抛 `TypeError`。累加、分组、拍平都可以用 `reduce`，但可读性差时拆成普通循环更清楚。

这些方法都不会因为回调里 `return` 而中断整个遍历。需要中途停止时，用 `for`、`for...of`、`some`、`every` 或 `find`。`map` 不要只拿来做副作用，没有用到返回值时用 `forEach` 或 `for...of`。

`map` / `filter` 返回浅拷贝意义上的新数组，元素如果是对象，对象本身仍是原引用。稀疏数组上 `map` 会保留空槽。

**追问**

- 为什么 `forEach` 里 `break` 无效：`break` 只能用在循环语句里，回调函数不是循环体。
- `reduce` 做对象分组时初始值写什么：写成 `{}`，并在回调里返回同一个累积对象。

## 20. 类数组和数组有什么区别？

**先答**

数组是真正的 `Array` 实例，有数组方法和随元素变化的 `length`。类数组有 `length` 和索引属性，但原型不是 `Array.prototype`，不能直接 `map`、`push`。常见类数组有 `arguments`、`NodeList`，以及带 `length` 和索引的普通对象。转成数组可用 `Array.from` 或在可迭代时用展开运算符。

**深入**

```js
const arrayLike = { 0: 'a', 1: 'b', length: 2 };
Array.isArray(arrayLike);          // false
Array.from(arrayLike);             // ['a', 'b']
Array.prototype.map.call(arrayLike, (x) => x.toUpperCase());
```

判断数组用 `Array.isArray`。`typeof` 对数组返回 `'object'`。跨 iframe 时 `instanceof Array` 可能失败。

类数组转数组的边界：

- `Array.from` 既能处理可迭代对象，也能处理带 `length` 的类数组
- 展开运算符 `...` 要求对象可迭代。`NodeList` 和 `arguments` 可以展开；普通 `{ length: 2, 0: 'a', 1: 'b' }` 不能展开
- `Array.from({ length: 3 }, (_, i) => i)` 可以生成 `[0, 1, 2]`

`NodeList` 在现代浏览器里有 `forEach`，但没有 `map`。DOM 查询结果如果还要链式数组方法，先转成数组。`HTMLCollection` 和部分 `NodeList` 是动态的，DOM 变了集合也变，遍历前转成静态数组更安全。

`arguments` 是类数组，严格模式下它和具名参数不再双向映射。新代码优先用剩余参数，得到的是真数组。

**追问**

- 字符串算类数组吗：字符串有 `length` 和索引，可以按类数组读取，但它是原始值，也是可迭代对象。
- 为什么不能给类数组直接 `.map`：`map` 在 `Array.prototype` 上，类数组默认不在这条原型链上。

## 21. 剩余参数和 `arguments` 有何不同？

**先答**

`arguments` 是函数内部的类数组对象，包含本次调用传入的全部参数，箭头函数没有自己的 `arguments`。剩余参数写成 `...args`，只收集指定位置之后的参数，得到真正的数组，箭头函数也能用。新代码用剩余参数，少用 `arguments`。

**深入**

```js
function oldStyle() {
  return arguments;
}
function sum(first, ...rest) {
  return rest.reduce((total, n) => total + n, first);
}
```

两者差别：

- `arguments` 包含全部实参；剩余参数不包含已经写在前面的形参
- `arguments` 不是数组，没有 `map`；剩余参数是数组
- 非严格模式下，改 `arguments[0]` 可能同步改到具名参数，改具名参数也可能反映到 `arguments`；严格模式没有这种映射
- 箭头函数没有自己的 `arguments`。它若访问 `arguments`，会沿用外层普通函数的；外层也没有时会抛错
- 剩余参数必须放在参数列表最后，且只能有一个

```js
const fn = (...args) => args;
fn(1, 2, 3); // [1, 2, 3]
```

`arguments.length` 是实际传入个数。函数的 `length` 统计到第一个默认参数或剩余参数之前，所以 `function (a, b = 1, c) {}` 的 `length` 是 `1`。需要把参数原样转交时，用剩余参数加展开：`fn(...args)`。

**追问**

- 为什么箭头函数里有时能打印 `arguments`：它访问的是外层普通函数的 `arguments`。如果外层也没有普通函数，访问会抛 `ReferenceError`。
- 剩余参数和展开运算符：前者出现在函数定义的参数位置，用来收集；后者出现在调用或字面量里，用来展开。

## 22. 事件冒泡和捕获是什么？`preventDefault` 和 `stopPropagation` 有何不同？

**先答**

一次点击默认会依次经过捕获、目标和冒泡三个阶段。捕获从 `window` 向下传到目标，冒泡再从目标向上传回。中途调用 `stopPropagation` 会截断后续传播。`addEventListener` 默认听冒泡，把第三个参数设为 `true` 或 `{ capture: true }` 才听捕获。`preventDefault` 取消默认行为，比如链接跳转、表单提交。`stopPropagation` 阻止事件继续传播，默认行为仍可能发生。

**深入**

```js
parent.addEventListener('click', () => console.log('parent capture'), true);
child.addEventListener('click', (event) => {
  event.preventDefault();
  event.stopPropagation();
});
parent.addEventListener('click', () => console.log('parent bubble'));
```

目标节点上的监听器按注册顺序执行，这一阶段不再区分捕获和冒泡开关。`event.target` 是实际触发节点，`event.currentTarget` 是当前正在执行监听器的节点。

两个方法互不影响：

- 只 `preventDefault`：页面不跳转、不勾选，事件仍会冒泡
- 只 `stopPropagation`：父节点收不到，默认行为仍会发生
- `stopImmediatePropagation`：连当前节点上后续监听器也停掉

不是所有事件都能取消默认行为。要用 `event.cancelable` 判断。`touchstart`、`wheel` 等监听如果写成 `{ passive: true }`，浏览器认定你不会 `preventDefault`，这时再调用通常无效。滚动相关优化里常见这种写法。

`focus`、`blur`、`mouseenter` 不冒泡，委托时改用捕获，或改听 `focusin`、`focusout`、`mouseover`。组件内部随意 `stopPropagation`，外层事件委托会失效。

**追问**

- 捕获和冒泡谁先执行：同一条传播路径上，先捕获到目标，再从目标冒泡回去。
- 原生监听里 `return false` 有没有用：`addEventListener` 的回调里 `return false` 不会取消默认行为，也不会阻止冒泡。

## 23. `setTimeout(fn, 0)` 为什么不是立刻执行？

**先答**

`setTimeout` 把回调放进任务队列，不会插进当前同步代码。当前调用栈清空后，引擎先清空微任务，例如 `Promise.then`、`queueMicrotask`，然后才取下一个宏任务。所以 `setTimeout(fn, 0)` 表示尽快安排，仍要等同步代码和本轮微任务结束。浏览器对延迟还有最小值和嵌套钳制。

**深入**

```js
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
// 1 4 3 2
```

执行顺序是：同步代码、微任务、再轮到定时器任务。`0` 毫秒不是“立刻”，只是“尽快进入定时器队列”。HTML 规范里，超时小于 `0` 会按 `0` 处理；嵌套超过 5 层后，最小延迟会被钳到 `4ms`。后台标签页还会进一步节流。

和它相近的调度：

- `queueMicrotask` / `Promise.then`：当前栈结束后、渲染前执行
- `requestAnimationFrame`：下一次重绘前执行，适合改视觉
- `setTimeout(fn, 0)`：放到后续任务，适合把重活拆出当前栈

`setTimeout` 的实际等待时间只能保证“不少于”，页面繁忙时会更晚。需要可取消时保存返回的 id，用 `clearTimeout` 清掉。组件卸载后还在跑的定时器，是常见泄漏来源。

**例子**

把大数据渲染拆开时，不要指望 `setTimeout(fn, 0)` 立刻让出后马上回来。它只是让当前栈先结束，浏览器有机会处理输入和渲染。

**追问**

- 为什么微任务太多会卡住渲染：本轮微任务会一直执行到队列空，期间渲染和后续任务都进不来。
- `setInterval` 和递归 `setTimeout`：前者按固定间隔排队，回调执行过久会堆积；后者等当前回调完成再约下一次，间隔更可控。

## 24. `Object.freeze`、`Object.seal` 和 `const` 有何不同？

**先答**

`const` 锁的是变量绑定，不能再把这个变量指向别的值，对象内容仍可改。`Object.seal` 禁止增删自身属性，已有可写属性还能改。`Object.freeze` 在密封基础上再把自身数据属性变成只读。后两者都是浅层的，嵌套对象默认还能改。

**深入**

```js
const user = { name: 'Lin', profile: { city: 'SH' } };
user.name = 'Wu';     // 可以
// user = {};         // TypeError

Object.seal(user);
user.age = 18;        // 失败，严格模式抛错
user.name = 'Wu';     // 仍可以

Object.freeze(user);
user.name = 'Zhao';   // 失败
user.profile.city = 'BJ'; // 仍然成功，因为 freeze 是浅的
```

约束从松到紧：

- `Object.preventExtensions`：不能新增，仍可删、可改
- `Object.seal`：不能新增、不能删除，可写属性仍可改，属性变成不可配置
- `Object.freeze`：不能新增、不能删除、不能改值，也不能改访问器

严格模式下，改冻结对象会抛 `TypeError`；非严格模式常常静默失败。数组被冻结后，`push`、改下标都会失败。

要深层冻结，需要递归处理嵌套对象，并注意循环引用。`Object.isFrozen`、`Object.isSealed` 用来检查当前层状态。冻结适合配置对象、防止意外修改，不适合需要频繁更新的状态树。状态更新更常见的做法是浅拷贝后替换引用。

**追问**

- `const` 对象为什么还能改属性：`const` 限制的是绑定重新赋值，不限制对象内部写入。
- 冻结后原型上的属性还能改吗：能。`freeze` 只限制这个对象自己；原型对象如果没被冻，改原型属性仍会影响实例。冻结对象不可扩展，所以不能再改它的 `[[Prototype]]`。

## 25. `for...in` 和 `for...of` 有何不同？如何安全遍历对象自身属性？

**先答**

`for...in` 遍历可枚举属性名，会走到原型链上的可枚举属性，适合对象时要再过滤自身属性。`for...of` 遍历可迭代对象的值，数组、字符串、`Map`、`Set` 可以用，普通对象默认不能用。安全遍历对象自身属性，用 `Object.keys`、`Object.entries`，或 `for...in` 配合 `Object.hasOwn`。

**深入**

```js
const arr = ['a', 'b'];
arr.extra = 'x';

for (const key in arr) console.log(key);   // 0, 1, extra，还可能包含原型上的可枚举键
for (const value of arr) console.log(value); // a, b
```

数组用 `for...in` 不合适：顺序按属性键规则，还会带上额外属性和原型属性。数组取值用 `for...of`、`forEach` 或普通 `for`。

对象自身属性的常用写法：

```js
for (const key of Object.keys(obj)) {}
for (const [key, value] of Object.entries(obj)) {}
for (const key in obj) {
  if (Object.hasOwn(obj, key)) {
    // 只处理自身可枚举属性
  }
}
```

`Object.keys` 只返回自身可枚举的字符串键。`Object.getOwnPropertyNames` 还能拿到不可枚举的字符串键。`Symbol` 键要用 `Object.getOwnPropertySymbols`。`Reflect.ownKeys` 返回自身全部键，包括不可枚举和 `Symbol`。

`Object.create(null)` 没有 `Object.prototype`，不能直接 `obj.hasOwnProperty(key)`。`Object.hasOwn(obj, key)` 更稳。`JSON.stringify` 和 `Object.keys` 都忽略 `Symbol` 键。

**追问**

- 普通对象为什么不能 `for...of`：它默认没有 `Symbol.iterator`。要遍历键值，先 `Object.entries(obj)`。
- `for...in` 会不会遍历到数组下标：会。数组下标本身就是可枚举属性名，所以不建议用它遍历数组。

## 26. 什么是 Proxy？为什么常和 Reflect 一起用？

**先答**

`Proxy` 用来包装目标对象，拦截读取、赋值、删除、函数调用、`new` 等操作。拦截器里可以做校验、默认值、日志或响应式更新。`Reflect` 提供与这些操作对应的默认实现，返回值也更规范。在陷阱里用 `Reflect` 转发，能保留正确的 `this` 和默认语义，Vue 3 的响应式就是基于这套机制。

**深入**

```js
const target = {
  name: 'Lin',
  get label() {
    return this.name;
  },
};

const proxy = new Proxy(target, {
  get(obj, key, receiver) {
    return Reflect.get(obj, key, receiver);
  },
  set(obj, key, value, receiver) {
    if (key === 'age' && typeof value !== 'number') {
      throw new TypeError('age must be a number');
    }
    return Reflect.set(obj, key, value, receiver);
  },
});
```

为什么不用直接 `obj[key] = value`：

- `Reflect.set` 返回布尔值，失败时是 `false`，陷阱可以据此决定是否抛错
- `Reflect.get(obj, key, receiver)` 能把 getter 里的 `this` 绑到 `receiver`，也就是代理本身，嵌套代理才不会丢
- `Reflect` 的方法名和陷阱一一对应，默认转发不容易漏

`Proxy` 的边界：

- 它拦截的是对象操作，不能把原始值本身变成代理
- 目标属性如果不可配置且不可写，陷阱不能谎报与真实描述符冲突的结果
- `Map`、`Set`、`Date` 依赖内部槽，方法里的 `this` 如果变成代理，可能报错，需要在 `get` 里把方法绑回原对象
- 撤销代理用 `Proxy.revocable`，撤销后再访问会抛错

**追问**

- `in` 操作符会被谁拦截：`has` 陷阱。`for...in` 和 `Object.keys` 还会走到 `ownKeys`、`getOwnPropertyDescriptor`。
- 代理对象和原对象是同一个吗：不是。`proxy !== target`。把原对象存进只认引用的集合时，要统一用其中一侧。

## 27. `JSON.stringify` 有哪些局限？如何安全解析 JSON？

**先答**

`JSON.stringify` 只能处理 JSON 能表达的数据。对象里的 `undefined`、函数、`Symbol` 会被丢掉，数组里的这些值会变成 `null`。`Date` 会变成字符串，`NaN` 和 `Infinity` 会变成 `null`，`bigint` 会直接抛错，循环引用也会抛错。解析用 `JSON.parse`，外面加 `try/catch`，不要用 `eval` 解析。

**深入**

```js
JSON.stringify({ a: undefined, b: function () {}, c: 1 }); // '{"c":1}'
JSON.stringify([undefined, function () {}, 1]);           // '[null,null,1]'
JSON.stringify({ n: NaN, d: new Date() });
// Date 变成 ISO 字符串，NaN 变成 null
JSON.stringify(1n); // TypeError
```

其他边界：

- `Map`、`Set` 通常会变成 `{}`。它们默认没有可枚举的自有数据属性；如果后来手动加了可枚举属性，那些属性仍会被序列化
- `toJSON` 会先被调用，`Date.prototype.toJSON` 就是这样把日期变成字符串的
- `replacer` 可以是函数或键名数组，用来过滤或改写
- 第二个参数是函数时，第三个参数 `space` 用来美化缩进

安全解析：

```js
function parseJSON(text, fallback = null) {
  try {
    return JSON.parse(text);
  } catch {
    return fallback;
  }
}
```

`JSON.parse` 只接受合法 JSON 文本。单引号、末尾逗号、注释都会失败。解析结果如果来自不可信输入，后续不要直接拿它做危险的合并；例如把 `__proto__` 当普通键处理时，要按项目约定过滤。需要还原 `Date`、`Map` 时，用 `reviver` 或自己写转换，不要假设 stringify 能原样回来。

**追问**

- `JSON.stringify(undefined)` 得到什么：得到的是 `undefined`，不是字符串 `"undefined"`。它不能直接拿去 `JSON.parse`。
- 循环引用怎么处理：先用 `WeakSet` 记录见过的对象，遇到重复就替换成标记，或改用 `structuredClone` 做深拷贝。

## 28. `encodeURI` 和 `encodeURIComponent` 有何不同？

**先答**

两者都按 UTF-8 做百分号编码。`encodeURI` 面向完整 URL，会保留 `:`、`/`、`?`、`#`、`&`、`=` 这些结构字符。`encodeURIComponent` 面向 URL 里的一段数据，比如查询参数值，会把这些结构字符也编码掉。拼查询字符串时，对键和值分别用 `encodeURIComponent`，或直接用 `URL` 和 `URLSearchParams`。

**深入**

```js
const url = 'https://example.com/search?q=前端 面试';
encodeURI(url);
// 空格变成 %20，:// 和 ? 保留

encodeURIComponent('https://example.com/?q=a&b=1');
// 整段被当成普通文本，/ ? & = 都会被编码
```

`encodeURI` 不编码字母、数字，以及 `-_.!~*'()`、`$` 和 `;/?:@&=+$,#`。`encodeURIComponent` 不编码的更少，`$` 和 `;/?:@&=+$,#` 都会被编码。

使用边界：

- 已经是完整合法 URL 时，不要再对整串 `encodeURIComponent`，否则协议和路径都会坏掉
- 参数值本身含有 `&`、`=`、`?` 时，必须用 `encodeURIComponent`，否则会被当成新的参数
- 空格编码后是 `%20`。`application/x-www-form-urlencoded` 里空格常写成 `+`，这和 `encodeURIComponent` 不完全相同，表单编码优先用 `URLSearchParams`
- 对应的解码是 `decodeURI` 和 `decodeURIComponent`。非法序列会抛 `URIError`，例如单独一个 `%`

不要再用 `escape` / `unescape`，它们不是标准的 UTF-8 URL 编码。

**追问**

- 为什么中文会被编成多个 `%`：先转成 UTF-8 字节，再把每个非保留字节写成 `%` 加两位十六进制。
- `URLSearchParams` 有什么好处：它会按表单规则编码，也能正确处理重复键和解析查询字符串。

## 29. `sort` 为什么要传比较函数？什么是稳定排序？

**先答**

`Array.prototype.sort` 默认把元素转成字符串，再按 UTF-16 码元比较，所以 `[10, 2, 1]` 会排成 `[1, 10, 2]`。数字、对象字段、本地化字符串都要传比较函数。比较函数在 `a` 应排在 `b` 前面时返回负数，相等返回 `0`，否则返回正数。稳定排序指比较结果相等时，元素保持原来的相对顺序。ES2019 起，语言要求 `sort` 是稳定的。

**深入**

```js
[10, 2, 1].sort();           // [1, 10, 2]
[10, 2, 1].sort((a, b) => a - b); // [1, 2, 10]

const users = [
  { name: 'Lin', age: 18 },
  { name: 'Wu', age: 18 },
  { name: 'Zhao', age: 17 },
];
users.sort((a, b) => a.age - b.age);
// 两个 18 岁的人仍保持 Lin 在 Wu 前面
```

`sort` 会原地修改数组，并返回这个数组本身。不想改原数组时，先 `slice` 再排，或使用 `toSorted`。比较函数应保持一致：`a` 和 `b` 交换后，正负号也应对调。返回 `NaN` 时，规范会把它当成 `0`，排序结果容易不符合预期，所以比较前先处理非法值。

字符串不要直接用 `>` 比较业务文案，中文、大小写、重音更适合 `localeCompare`。多字段排序时，先比主关键字，相等再比次关键字，这样才能在稳定排序下得到可预期的最终顺序。

`sort` 的默认字符串规则对数字、日期都不适用。日期应先转成时间戳再减。

**追问**

- 为什么 `(a, b) => a > b` 不够：比较函数要返回数字。布尔值会被转成 `1` 或 `0`，小于的情况丢失，结果不稳定也不可靠。
- 稳定排序有什么用：先按次要条件排，再按主要条件排时，相等项仍能保留上一次的次序。

## 30. 为什么说不要扩展原生原型？

**先答**

原生原型是页面上所有同类对象共享的。你加上的方法会出现在每个数组、对象或字符串上，第三方库和未来的语言特性都可能撞名。可枚举的扩展还会污染 `for...in`。除非在做受控的 polyfill，否则不要改 `Array.prototype`、`Object.prototype` 这类内置原型。需要复用时，写成普通函数或工具模块。

**深入**

```js
Array.prototype.first = function () {
  return this[0];
};

for (const key in [1, 2, 3]) {
  console.log(key); // 可能多出 first
}
```

主要风险：

- 全局共享：一个脚本扩展后，所有代码都会看到
- 命名冲突：以后标准库或依赖库加了同名方法，行为会被覆盖或互相覆盖
- 枚举污染：直接赋值得到的方法默认可枚举，`for...in` 会扫到
- 调试和类型：对象形状变得不可预期，阅读代码的人不知道方法从哪来

历史上有库扩展数组原型，导致新语法或新方法无法按原计划落地，只能改名。这说明冲突是真实发生过的。

如果必须提供兼容实现，应先判断方法是否已存在，再用 `Object.defineProperty` 定义成不可枚举，并且只补缺失能力，不要改已有方法的语义。`Object.prototype` 尤其危险，几乎所有普通对象都会受影响。

**追问**

- 为什么 polyfill 有时仍要改原型：旧环境没有该方法时，只能把实现补到原型上，调用方才能继续写 `[].includes()`。
- 自己封装 `first(arr)` 和扩展原型比：函数调用更明显，不会影响别的数组，也不会干扰 `for...in`。

## 31. `instanceof` 的原理是什么？

**先答**

`instanceof` 检查构造函数的 `prototype` 是否出现在对象的原型链上。它看的是原型关系，不是对象里有哪些字段。右边必须是对象，通常是构造函数。左边是原始值时结果为 false；左边是对象、右边却是没有 `prototype` 的箭头函数时会抛错。跨 iframe、改写 `prototype`、以及 `Object.create(null)` 都会让结果和直觉不一致。需要自定义判断时，可以实现 `Symbol.hasInstance`。

**深入**

```js
function User() {}
const user = new User();
user instanceof User;   // true
user instanceof Object; // true
```

大致过程是：取出右边构造函数的 `prototype`，然后沿左边对象的原型链向上找，找到同一个对象就返回 true，走到 `null` 还没有就返回 false。原始值直接是 false，所以 `1 instanceof Number` 为 false。

失效场景：

```js
function C() {}
const obj = new C();
C.prototype = {};
obj instanceof C; // false，实例还连着旧原型

[] instanceof Array;  // 当前窗口通常为 true
// 跨 iframe 的数组，instanceof Array 可能为 false
```

`Object.create(null)` 没有 `Object.prototype`，所以 `instanceof Object` 为 false。判断数组优先 `Array.isArray`，跨窗口也可靠。

如果构造函数实现了 `Symbol.hasInstance`，`instanceof` 会改走这个方法。`class` 的 `instanceof` 同样沿原型链检查。绑定函数本身仍是函数，`fn.bind(null) instanceof Function` 为 true。

**追问**

- 为什么不要用 `instanceof` 判断普通对象字面量：很多对象都在 `Object` 的原型链上，数组、日期也会得到 true。
- `prototype` 被换成另一个对象后，旧实例怎么办：旧实例仍指向原来的原型对象，所以对新的 `Ctor.prototype` 做 `instanceof` 会失败。

## 32. `WeakMap` 和 `Map` 有何不同？

**先答**

`Map` 可以用任意值当键，能拿到 `size`，也能遍历。`WeakMap` 的键必须是对象，现代规范也允许未注册的 `Symbol`；它对键是弱引用，键没有别的引用后可以被回收。`WeakMap` 不能遍历，也没有 `size`，适合给对象挂私有数据、缓存和 DOM 元信息，又不会把对象强行留在内存里。

**深入**

```js
const map = new Map();
map.set({ id: 1 }, 'a');
map.size; // 1，这个对象键如果别处没有引用，仍会被 Map 留住

const weak = new WeakMap();
let node = document.querySelector('#app');
weak.set(node, { clicks: 0 });
node = null; // 如果 DOM 也被移除，这条记录可以随节点一起回收
```

对比：

- `Map` 键可以是原始值或对象，`NaN` 可以当键
- `WeakMap` 键必须是对象；现代规范还允许未注册的 `Symbol`，`Symbol.for` 得到的注册符号不行
- `Map` 强引用键和值，键还在，值就不会被回收
- `WeakMap` 只弱引用键，值仍是普通引用。如果值又反过来引用键，这条记录也可能暂时收不掉
- `WeakMap` 没有 `keys`、`values`、`forEach`、`size`，避免暴露垃圾回收时机

常见用途是把额外状态绑到对象上，而不改对象本身。对象销毁后，状态应跟着消失。`WeakSet` 类似，只保存对象集合，用来做“是否处理过”的标记。

不能用 `WeakMap` 替代所有 `Map`。需要按原始值查找、需要知道数量、需要遍历时，仍用 `Map`。

**追问**

- 为什么 `WeakMap` 不能遍历：如果能列出全部键，就能观察到哪些键已经被回收，行为会变得不可预测。
- `Map` 当缓存有什么问题：键是对象时，缓存本身会阻止键被回收，页面长时间运行会越积越多。

## 33. 什么是柯里化？

**先答**

柯里化是把接收多个参数的函数，变成每次只接收一个参数并返回新函数的形式，直到参数够了再算出结果。它常用来固定部分参数、复用配置，或把函数组合成管道。`bind` 也能先传入部分参数，但它不是严格的逐个参数柯里化。实现时靠闭包保存已经收到的参数。

**深入**

```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return (...next) => curried.apply(this, args.concat(next));
  };
}

const add = (a, b, c) => a + b + c;
const curriedAdd = curry(add);
curriedAdd(1)(2)(3); // 6
curriedAdd(1, 2)(3); // 6
```

闭包把先前的参数留下来，所以外层函数返回后，内层仍能拿到这些值。`fn.length` 只统计到第一个默认参数或剩余参数之前，这时不能只靠它判断参数是否收齐，要按业务约定决定何时执行。

和部分应用的区别：部分应用是先固定若干参数，返回一个接收剩余参数的函数，不要求每次只传一个。`add.bind(null, 1)` 属于部分应用。

使用时注意：

- 需要动态 `this` 的方法，柯里化包装要正确转发 `this`
- 参数还没收齐时得到的是函数，不能当最终结果用
- 过度柯里化会让调用链变长，调试成本上升

**例子**

```js
const request = (baseURL) => (path) => fetch(baseURL + path);
const api = request('https://example.com');
api('/users');
```

先固定 `baseURL`，后面只关心路径。

**追问**

- 柯里化和闭包是什么关系：柯里化靠闭包记住已经传入的参数。
- 为什么说 `bind` 不是完整柯里化：`bind` 可以一次固定多个参数，返回的函数仍能一次接收剩下的全部参数。

## 34. `eval` 为什么危险？

**先答**

`eval` 会把字符串当代码执行，如果字符串里拼进了不可信输入，就可能变成脚本注入。它还能访问当前作用域，破坏局部变量的可预测性。引擎也很难优化含 `eval` 的代码。内容安全策略常常禁止 `eval`。解析 JSON 用 `JSON.parse`，动态计算用函数或明确的映射，不要把用户输入交给 `eval`。

**深入**

```js
const code = '1 + 2';
eval(code); // 3，这里只是演示，业务里不要这样算用户输入

JSON.parse('{"a":1}'); // 安全的数据解析
```

直接调用和间接调用不一样：

- 直接 `eval(code)`：在当前作用域执行，能读写局部变量
- 间接调用，例如 `(0, eval)(code)` 或把 `eval` 赋给变量再调用：在全局作用域执行
- 非严格模式下，直接 `eval` 里的 `var` 可能泄漏到外层；严格模式下，直接 `eval` 有自己的作用域，里面的 `var` 不会泄漏到外面

`new Function(code)` 也会把字符串编译成函数，作用域是全局，不是当前局部作用域，但同样能执行任意代码。`setTimeout('alert(1)', 0)` 这种传字符串的写法也会走类似路径，应该传函数。

危险点可以归纳成：

- 安全：字符串来源不可控时等于执行别人的代码
- 作用域：局部变量可能被意外读取或改写
- 性能：引擎难以提前确定变量绑定，优化会变差
- 工程：代码以字符串存在，调试、类型检查和静态分析都更难

只有在明确的沙箱、构建工具或受控模板场景里，才考虑受限制的动态执行，并且仍然不能执行不可信输入。

**追问**

- 为什么 `JSON.parse` 不能换成 `eval`：`eval` 会执行代码，`JSON.parse` 只解析数据，遇到函数调用或表达式会失败。
- CSP 为什么禁 `eval`：即使业务代码自己不用，第三方脚本或注入点一旦能调用 `eval`，策略也很难拦住字符串执行。

## 35. 什么是垃圾回收？前端如何减少泄漏？

**先答**

垃圾回收是引擎自动找出不再被引用的内存并释放。主流实现按可达性判断：从全局、当前执行栈等根出发，走不到的对象就可以回收。闭包、定时器、事件监听、分离的 DOM 节点如果还被意外引用，对象就回收不了，这就是泄漏。前端要主动清定时器、解绑事件、断开无用引用，缓存优先用弱引用结构。

**深入**

引擎按可达性判断对象是否还能留下：只要还能从根沿着引用链找到，就会留下。循环引用的一组对象如果都从根不可达，现代标记清除可以一起回收。早期引用计数遇到循环引用时，计数可能一直不为零。

常见泄漏来源：

- 忘记 `clearTimeout`、`clearInterval`，回调继续拿着闭包里的数据
- 组件销毁后还留着 `window`、`document` 或事件总线上的监听
- 页面节点已经移除，JavaScript 变量仍指向这个分离节点
- 全局数组、`Map` 一直往里追加，从不删除
- 未取消的请求、未断开的 `IntersectionObserver`、`ResizeObserver`

```js
function bind() {
  const onResize = () => {};
  window.addEventListener('resize', onResize);
  return () => window.removeEventListener('resize', onResize);
}
```

减少泄漏的做法：

- 谁注册，谁在生命周期结束时释放
- 缓存对象键时，用 `WeakMap`，不要用普通 `Map` 强留 DOM 或组件实例
- 避免意外的全局变量，模块里的顶层状态也要有清理策略
- 大列表只保留当前需要的数据，离开页面时清空
- 用内存面板看堆快照，对比操作前后哪些对象没有掉下去

闭包本身不是泄漏。泄漏发生在“本该结束的引用还活着”。

**追问**

- 为什么分离 DOM 仍会泄漏：节点虽然不在文档树里，JavaScript 还拿着它，它关联的数据和子树都可能一起留下。
- `WeakMap` 为什么有助于缓存：键对象没有其他引用后，记录可以随键一起被回收，缓存不会单独把对象吊住。

## 36. 立即执行函数 IIFE 有什么用？

**先答**

IIFE 是定义完立刻调用的函数表达式，常见写法是 `(function () { ... })()`。它会形成独立的函数作用域，内部的 `var`、函数声明不会泄漏到外层。过去常用它隔离脚本、做一次性初始化，并配合闭包保存私有状态。模块、块级作用域和 `let` / `const` 普及后，日常隔离代码更少依赖 IIFE，但打包产物、旧脚本和需要立刻跑一段私有逻辑时仍会见到。

**深入**

函数声明后面不能直接跟 `()` 调用。IIFE 必须先把函数变成表达式，再立刻执行：

```js
(function () {
  const secret = 1;
  console.log(secret);
})();

(() => {
  const secret = 2;
})();
```

外层拿不到 `secret`。如果函数自己有名字，这个名字也只在函数内部可见，适合递归，不会污染外层。

常见用途可以归纳成几类：

- 隔离作用域：多个脚本共享全局时，用 IIFE 把局部变量关起来
- 一次性初始化：配置、兼容性探测只跑一次，结果通过返回值或闭包留下
- 模块模式：返回一组公开方法，内部状态对外不可见
- 循环里捕获当时的值：`for (var i = 0; i < 3; i++)` 时，用 IIFE 给每次迭代单独保存 `i`

```js
for (var i = 0; i < 3; i++) {
  (function (n) {
    setTimeout(() => console.log(n), 0);
  })(i);
}
// 0 1 2
```

现在同样的循环用 `let` 就能让每次迭代有独立绑定，不必再套 IIFE。

书写时要注意自动分号插入。上一行如果没有分号，开头的 `(function () {})()` 可能被解析成对上一行结果的调用。旧代码常写成 `;(function () {})()`。箭头函数也能当 IIFE，但它没有自己的 `this`，需要动态 `this` 时仍用普通函数。

打包工具输出的 IIFE 格式，是把整个模块包进一个立即执行函数，避免内部名字跑到全局。浏览器里直接引入这类文件时，常见这种形态。

**追问**

- IIFE 和块级作用域：`{ let a = 1; }` 也能隔离 `let` / `const`，但不能隔离里面的 `var`。IIFE 是函数作用域，连 `var` 也关得住。
- IIFE 的返回值：立刻调用会得到函数的返回值，可以写成 `const api = (function () { return { start() {} }; })()`。

## 37. 箭头函数为什么不能当构造函数？

**先答**

`new` 要求函数能创建对象、把新对象当作 `this`，并把自己的 `prototype` 连到这个对象上。箭头函数没有 `[[Construct]]` 能力，也没有自己的 `prototype`。它的 `this` 来自定义时的外层词法环境，不能在构造时改成新实例。对箭头函数使用 `new` 会直接抛 `TypeError`。

**深入**

多数用 `function` 写出来的普通函数，既可以普通调用，也可以当构造器。方法、生成器和箭头函数不能这样用。箭头函数只能普通调用：

```js
const Person = (name) => {
  this.name = name;
};
// new Person('Lin'); // TypeError: Person is not a constructor
Person.prototype; // undefined
```

`new` 大致会做这些事：创建新对象、把原型指到构造函数的 `prototype`、用新对象作为 `this` 执行函数、按返回值决定最终结果。箭头函数缺了前几步所需的内部方法，所以引擎在构造一开始就拒绝。

箭头函数还有一组相关限制，面试时可以一起说清楚：

- 没有自己的 `this`，`call` / `apply` / `bind` 改不了它的 `this`
- 没有自己的 `arguments`，需要参数列表时用剩余参数
- 没有 `prototype`，不能拿它当构造器给实例挂方法
- 没有自己的 `new.target`；它若读取 `new.target`，拿到的是外层普通函数或构造过程里的值
- 不能当生成器，也不能写成 `async` 生成器箭头函数

对象方法和原型方法需要根据调用者决定 `this`，这里应写成普通函数或方法简写。回调里希望沿用外层 `this` 时，箭头函数更合适，例如类字段里的事件处理。

```js
class Counter {
  count = 0;
  inc = () => {
    this.count += 1;
  };
}
const c = new Counter();
const fn = c.inc;
fn(); // this 仍是 c
```

这里 `inc` 是实例上的箭头函数，靠词法 `this` 保住实例。它本身仍然不能 `new`。

**追问**

- `bind` 过的普通函数能不能 `new`：能。`new` 的优先级高于 `bind` 绑定的 `this`，构造时 `this` 仍指向新实例，但绑进去的参数还在。
- 箭头函数能不能写在 `class` 里当方法：能写成类字段，每个实例一份函数。原型上的方法仍应使用普通方法，这样实例可以共享同一份函数。

## 38. 什么是严格模式？

**先答**

严格模式是用 `'use strict'` 打开的一套更严的执行规则。它把一些过去被悄悄忽略的错误改成直接抛出，并禁止部分容易出错的写法。函数默认调用时，`this` 变成 `undefined`，不会再指向全局对象。ES 模块和 `class` 内部默认就是严格模式。

**深入**

可以在整个脚本顶部打开，也可以只在某个函数里打开。指令必须出现在脚本或函数体的最前面，前面最多只有其他指令或注释。

```js
'use strict';

function demo() {
  // undeclared = 1; // ReferenceError
}
```

和宽松模式相比，常见变化有：

- 给未声明变量赋值会抛 `ReferenceError`，不会再意外变成全局属性
- 给只读属性赋值、删除不可配置属性，会抛 `TypeError`
- 普通函数默认调用时 `this` 是 `undefined`，读 `this.xxx` 会报错，能暴露漏写 `new` 或方法被单独取走的问题
- 参数名不能重复
- 禁止 `with`
- 禁止八进制字面量，例如 `010`
- `delete` 变量、函数名会变成语法错误
- `eval` 有自己的作用域，里面的 `var` 不会泄漏到外层
- 非严格模式下，简单参数列表里 `arguments` 和具名参数会联动；严格模式取消这种映射

`class` 体和模块即使没写指令，也按严格模式执行。模块里的顶层 `this` 是 `undefined`。带默认参数、剩余参数或解构参数的函数，并不会因此自动进入严格模式；它们只是额外禁止重复参数名，并且 `arguments` 不再和形参联动。

严格模式不能在同一段执行上下文里关掉。旧代码和新代码混用时，把严格模式限制在函数内部，比整份脚本突然变严更稳妥。新项目用模块即可，不必再手动写指令。

**例子**

```js
function sloppy() {
  this.leaked = true;
}
function strict() {
  'use strict';
  this.leaked = true; // TypeError
}
```

构造函数如果忘了 `new`，严格模式会立刻暴露问题；宽松模式则可能把属性写到全局。

**追问**

- 为什么模块默认严格：模块有独立作用域，顶层变量不会自动变成全局属性，和严格模式的目标一致。
- `'use strict'` 写在普通字符串位置有没有用：没有。它必须作为指令序言出现，写在函数中间只是普通字符串。

## 39. 什么是包装对象？

**先答**

字符串、数字、布尔、符号、BigInt 这些原始值本身没有属性和方法。读取 `'abc'.length` 时，引擎会临时把原始值装箱成对应的包装对象，调用完成后再丢掉。包装类型分别是 `String`、`Number`、`Boolean`、`Symbol`、`BigInt`。不要手动 `new String()` 这类写法，装箱出来的是对象，比较和真假判断都会和原始值不一样。

**深入**

原始值按值使用，本身不能挂属性。下面这行能跑，是因为访问时发生了临时装箱：

```js
'hello'.toUpperCase(); // 'HELLO'
(123).toFixed(2);      // '123.00'
```

过程可以理解成：先得到一个临时的 `String` 或 `Number` 对象，再在这个对象上找方法，语句结束后临时对象就可以回收。给原始值写属性留不下来：

```js
const s = 'hi';
s.extra = 1;
// 非严格模式：赋值被忽略，再读 s.extra 仍是 undefined
// 严格模式：直接抛 TypeError
```

手动装箱得到的是真正的对象：

```js
typeof '1';            // 'string'
typeof new String('1'); // 'object'
new String('1') === '1'; // false
Boolean(new Boolean(false)); // true
```

`new Boolean(false)` 是对象，对象一律为真，所以 `if (new Boolean(false))` 会走进分支。`Boolean(false)` 才是原始值 `false`。`new Number(0)` 同理，也不能拿来当普通数字用。

`null` 和 `undefined` 不能装箱。读取 `null.foo` 或 `undefined.foo` 会抛 `TypeError`。`Object(null)` 得到的是空对象，这和访问属性时的装箱不是一回事。

显式得到包装对象，用 `Object(value)`，或对 `String`、`Number`、`Boolean` 使用 `new`。不加 `new` 时，`String(1)` 得到原始值 `'1'`，`Number('1')` 得到原始值 `1`，`Boolean(0)` 得到原始值 `false`。

**追问**

- 为什么 `typeof new String('a')` 是 `'object'`：这时得到的是包装对象，原始字符串的 `typeof` 才是 `'string'`。
- 包装对象会改原值吗：原始值不可变。方法返回的是新值，临时包装对象也不会写回原来的变量。

## 40. 如何把值转成布尔值？

**先答**

显式转换用 `Boolean(value)` 或 `!!value`。`if`、`while`、逻辑运算的条件判断会做同样的隐式转换，规则叫 `ToBoolean`。假值只有这些：`false`、`0`、`-0`、`0n`、`''`、`null`、`undefined`、`NaN`。其余值都为真，包括 `'0'`、`'false'`、`[]`、`{}` 和函数。

**深入**

```js
Boolean(0);        // false
Boolean('0');      // true
Boolean([]);       // true
Boolean({});       // true
Boolean(null);     // false
!!'hello';         // true
```

`!!` 做了两次逻辑非：第一次得到布尔值的相反结果，第二次再扳回来，最终得到真正的 `true` 或 `false`。`Boolean(value)` 语义更直观，两者结果相同。

条件语句里不要把“有没有值”和“是不是空值”混在一起：

- 判断 `null` 或 `undefined`：用 `value == null`
- 判断空字符串、数字 `0` 是否合法：先想清楚业务，再决定用 `===` 还是 `== null`
- `if (list.length)` 适合数组长度；`if (list)` 在 `list` 为 `[]` 时仍为真

`&&`、`||` 返回的是操作数本身，不一定是布尔值。需要明确布尔结果时，再包一层 `Boolean` 或 `!!`。

不要用 `new Boolean(value)` 做转换。它得到包装对象，包装对象永远为真。`document.all` 在浏览器里是历史特例，`ToBoolean` 结果为假，业务代码不要依赖。

从其他类型转过来时，只有上面列出的假值会变成 `false`。字符串只要有长度就为真，空格字符串 `' '` 也为真。

**追问**

- 为什么 `[] == false` 为真，但 `if ([])` 为真：`==` 会做类型转换；`if` 只做 `ToBoolean`，空数组是对象，对象为真。
- `Boolean` 和 `new Boolean`：前者返回原始布尔值，后者返回包装对象，两者不能互换。

## 41. 什么是短路求值？

**先答**

短路求值指逻辑运算在已经能确定结果时，不再计算后面的操作数。`&&` 在左侧为假时直接返回左侧，`||` 在左侧为真时直接返回左侧。`??` 在左侧既不是 `null` 也不是 `undefined` 时返回左侧。它们返回的是操作数的值，结果不一定是布尔值。

**深入**

```js
false && expensive(); // false，expensive 不会执行
true || expensive();  // true，expensive 不会执行
0 && 2;               // 0
0 || 2;               // 2
'' || '默认';         // '默认'
```

`&&` 看左侧的 `ToBoolean`：为假就返回左侧原值，为真才计算并返回右侧。`||` 相反：左侧为真就返回左侧原值，为假才返回右侧。所以 `0 || 2` 得到 `2`，`0 && 2` 得到 `0`。

常见用法：

- 条件执行：`user && show(user)`，用户不存在时不调用
- 旧式默认值：`name || '匿名'`。左侧是 `0`、`''`、`false` 时也会落到右侧
- 保护属性访问：`user && user.profile && user.profile.name`

后面的操作数如果是函数调用、赋值或会抛错的表达式，短路能避免多余计算和报错。这也意味着右侧的副作用只有在没被短路时才会发生。

`??` 也短路，但判断条件是空值，不是真假：

```js
0 ?? 2;  // 0
0 || 2;  // 2
```

`&&`、`||`、`??` 的优先级和混用规则不同。`??` 不能和 `||`、`&&` 直接写在一起，必须加括号。三元运算符 `cond ? a : b` 只会计算被选中的那一支，这也是一种短路。

**例子**

```js
function load(list) {
  const data = list || [];
  return data.length && data[0];
}
load();        // 0，因为空数组的 length 是 0，0 && data[0] 得到 0
load(['a']);   // 'a'
```

`list || []` 在 `list` 为 `null`、`undefined` 时能兜底，但 `list` 若是合法空数组，左侧 `[]` 为真，仍返回这个空数组。

**追问**

- 短路和 `if` 有何差别：`if` 只决定走哪条语句；`&&` / `||` 是表达式，会把某个操作数的值交出去，可以嵌在赋值和返回里。
- 为什么默认值更常用 `??`：`||` 会把 `0`、`''`、`false` 当成缺失，数量和开关字段容易被误替换。

## 42. 可选链和空值合并和短路有何不同？

**先答**

`&&` / `||` 按真假短路，左侧是 `0`、`''`、`false` 也会停下来或改走右侧。可选链 `?.` 只在中间值是 `null` 或 `undefined` 时短路，返回 `undefined`，不会把其他假值当成空。空值合并 `??` 也只在左侧是 `null` 或 `undefined` 时取右侧。读深层属性用 `?.`，补默认值用 `??`，按真假决定是否继续执行才用 `&&` / `||`。

**深入**

```js
const user = { name: '', age: 0 };

user && user.name;     // ''
user?.name;            // ''
user?.age || 18;       // 18，因为 0 为假
user?.age ?? 18;       // 0
user?.profile?.city;   // undefined，不会抛错
```

`?.` 的规则是：左侧是 `null` 或 `undefined` 时，整个可选访问结束，后面的 `.`、`[]`、`()` 都不再执行。左侧是其他值时，即使它为假，也继续访问。所以 `0?.toFixed(1)` 能得到 `'0.0'`，`''?.length` 得到 `0`。

可选链有三种常用形式：

- 属性：`obj?.a`
- 索引：`arr?.[0]`、`obj?.[key]`
- 调用：`obj.method?.()`。被调用的值是 `null` 或 `undefined` 时返回 `undefined`；它若是其他不能调用的值，仍然会抛错

`obj?.a.b` 只保护了 `obj`。如果 `obj` 存在但 `a` 是 `null`，读取 `.b` 仍会抛错，深层路径要写成 `obj?.a?.b`。

`&&` 旧写法 `user && user.name` 在 `user` 为 `0` 或 `''` 时会直接返回这个假值，不会再读 `name`。可选链不会这样误伤。`||` 补默认值会把 `0`、`''` 换掉，`??` 会保留它们。

还有几条硬规则：

- `?.` 不能用在赋值左边，`obj?.a = 1` 是语法错误
- `??` 不能和 `||`、`&&` 直接混写，例如 `a ?? b || c` 必须改成 `(a ?? b) || c` 或 `a ?? (b || c)`
- 可选链短路后，右侧用于索引或调用的表达式不会求值，例如 `obj?.[compute()]` 在 `obj` 为空时不会执行 `compute`

**追问**

- `obj.method?.()` 和方法不存在时直接调用有何差别：前者在方法为 `null` 或 `undefined` 时安静返回 `undefined`；后者会抛“不是函数”。方法名写错时，可选调用会把错误藏起来。
- 为什么不要处处写 `?.`：它会把结构本该暴露的错误变成 `undefined`。确定存在的数据应直接访问，缺数据的边界再用可选链。

## 43. 什么是纯函数？

**先答**

纯函数满足两点：相同输入始终得到相同输出；执行过程不产生副作用。它的结果只由参数决定，不读会变的外部状态，也不改外部状态。`Math.max`、字符串的 `slice`、不改原数组的 `map` 回调，都是常见例子。纯函数更好测试、更好缓存，也更容易推断一段代码会做什么。

**深入**

```js
function add(a, b) {
  return a + b;
}

let tax = 0.1;
function addTax(price) {
  return price * (1 + tax);
}
```

`add` 是纯函数。`addTax` 依赖外部变量 `tax`，`tax` 一变，同样的 `price` 就会得到不同结果，这就不纯了。

纯函数通常还要求：

- 不修改传入的对象或数组
- 不改全局变量、模块级可变状态
- 不发请求、不写 DOM、不打日志、不写存储
- 不用 `Date.now()`、`Math.random()` 这类每次都可能不同的来源

```js
function appendPure(list, item) {
  return list.concat(item);
}
function appendImpure(list, item) {
  list.push(item);
  return list;
}
```

`appendPure` 返回新数组，原数组保持不变。`appendImpure` 改了调用方的数据，同样的调用再执行一次，外部看到的结果已经不同。

前端里，工具函数、数据转换、Redux reducer、React 渲染计算都适合写成纯函数。副作用集中放到请求、订阅、事件处理和 `useEffect` 这类边界上。纯函数可以做记忆化：输入相同就复用上次结果。输入是对象时，缓存键要按内容或不可变引用设计，否则命中会乱。

并非所有代码都该追求纯粹。程序最终要读写页面和网络，关键是把不纯的部分收窄、标清楚。

**追问**

- 纯函数能不能读常量：可以读真正不变的常量。一旦读的是会变的外部状态，输出就不再只由参数决定。
- 纯函数和不可变数据：纯函数常常返回新对象，避免改入参。入参若被内部改掉，调用方再拿同一份数据计算，结果就无法复现。

## 44. 什么是副作用？

**先答**

副作用是函数在返回结果之外，对外部世界造成的可观察影响。改全局变量、改入参、读写 DOM、发请求、写本地存储、打印日志、抛出未处理的异常，都属于副作用。有副作用的函数更难测试，调用顺序一变，结果就可能变。业务里副作用不可避免，做法是把它们集中到明确的边界，计算过程尽量保持纯粹。

**深入**

```js
let total = 0;
function addToTotal(n) {
  total += n; // 改了外部状态
  return total;
}

function render(user) {
  document.title = user.name; // 改了页面
}
```

`addToTotal` 的返回值依赖之前调用过几次。`render` 即使返回 `undefined`，页面也已经变了。这类函数都不能只看入参来推断完整效果。

常见副作用包括：

- 修改入参对象、数组，或修改闭包、模块里的可变变量
- 操作 DOM、CSS、焦点、滚动位置
- 网络请求、定时器、事件监听
- `localStorage`、`cookie`、文件读写
- `console.log`、埋点
- 使用当前时间、随机数，让结果无法复现

React 要求渲染过程保持纯粹：同样的 props 和 state，应算出同样的界面描述。请求、订阅、手动改 DOM 放到 `useEffect` 或事件处理里，并在清理函数中取消。Redux 的 reducer 也必须无副作用，异步放中间件。

副作用本身是程序和外界交互的方式，页面没有副作用就无法响应用户。问题出在副作用藏在普通计算函数里，调用方以为只是拿一个返回值，实际数据和界面已经被改掉。

**例子**

```js
function formatPrice(n) {
  return n.toFixed(2); // 无副作用
}

function savePrice(n) {
  localStorage.setItem('price', String(n)); // 有副作用
}
```

格式化可以在渲染中反复调用。保存必须由明确的操作触发，并考虑失败和重复写入。

**追问**

- 抛错算不算副作用：对调用方来说，抛错会改变控制流，通常按副作用处理。纯函数约定用返回值表达失败时，调用关系更直。
- 为什么测试讨厌隐藏副作用：测试要准备外部环境，还要按顺序执行，失败时也难判断是计算错了还是状态被别处改了。

## 45. 高阶函数是什么？

**先答**

高阶函数是接收函数作为参数、或者返回一个函数的函数，两者兼有也可以。它把“做什么”作为值传来传去，用来抽象重复流程。数组的 `map`、`filter`、`reduce`，以及 `addEventListener`、防抖、节流、柯里化，都是高阶函数。回调是被传进去的函数，接收回调的那一层才是高阶函数。

**深入**

```js
function map(list, iteratee) {
  const result = [];
  for (const item of list) {
    result.push(iteratee(item));
  }
  return result;
}

function once(fn) {
  let called = false;
  let value;
  return function (...args) {
    if (called) return value;
    called = true;
    value = fn.apply(this, args);
    return value;
  };
}
```

`map` 接收函数参数。`once` 返回新函数。两者都是高阶函数。

前端里常见的几类：

- 遍历和转换：`map`、`filter`、`reduce`、`sort` 的比较函数
- 事件和异步：`addEventListener`、`setTimeout`、`Promise.then`
- 函数包装：防抖、节流、`once`、记忆化、权限校验后再调用原函数
- 函数生成：柯里化、函数组合、根据配置返回不同处理器

高阶函数的价值是把稳定的流程留下，把变化的那一步交给调用方。`map` 负责怎么走数组，调用方只提供每个元素怎么变。包装函数还能在原函数前后插入计时、日志、缓存，而不改原函数本身。

使用时要注意 `this` 和参数。包装层如果写成普通函数，应把 `this` 和参数原样转给原函数，通常用 `fn.apply(this, args)` 或 `fn(...args)`。箭头函数包装会丢掉调用时的 `this`。另外，返回的新函数如果一直被引用，闭包里的状态也会留下来，组件卸载时该取消的定时器仍要取消。

**例子**

```js
function withLog(fn) {
  return function (...args) {
    console.log('call', fn.name, args);
    return fn.apply(this, args);
  };
}
```

调用方继续按原函数的方式使用返回值，日志逻辑只写一次。

**追问**

- 高阶函数和回调：回调是“稍后被别人调用的函数”；高阶函数是“操作其他函数的函数”。`setTimeout(fn, 0)` 里，`fn` 是回调，`setTimeout` 是高阶函数。
- 高阶函数是不是一定更慢：多一层调用通常可以忽略。真正要避免的是在热循环里反复创建新函数，或包装层里做了很重的工作。

## 46. 如何判断数组？为什么不用 typeof？

**先答**

判断数组用 `Array.isArray(value)`。`typeof []` 得到 `'object'`，和普通对象、日期、正则一样，分不出数组。`instanceof Array` 在多数同页场景可用，跨 iframe 或跨窗口时，数组的原型链可能对不上，结果会变成 `false`。还要区分真正的数组和类数组，`arguments`、`NodeList` 都不是数组。

**深入**

```js
typeof [];                    // 'object'
typeof {};                    // 'object'
Array.isArray([]);            // true
Array.isArray({ length: 0 }); // false
```

`typeof` 的职责是区分原始类型和对象，外加把函数标成 `'function'`。数组在语言里就是对象，所以 `typeof` 只能给出 `'object'`。`typeof null` 也是 `'object'`，更说明它不能承担细分类判断。

几种写法的差别：

- `Array.isArray(value)`：规范方法，跨全局环境也可靠，优先使用
- `Object.prototype.toString.call(value) === '[object Array]'`：能识别内置类型，写法较长
- `value instanceof Array`：沿原型链查找。iframe 里的数组用的是另一套 `Array.prototype`，当前页的 `instanceof Array` 可能失败
- `value.constructor === Array`：`constructor` 可被改写，跨环境同样不可靠

`Array.isArray` 看的是值本身是不是数组 exotic 对象，不依赖当前页面的 `Array` 原型，所以跨 iframe 仍正确。

类数组有 `length` 和索引，但没有数组方法。判断通过后，若只是要遍历或调用 `map`，可以用 `Array.from(arrayLike)` 或 `[...iterable]` 转成真正的数组。`Array.from` 能处理类数组；展开运算符要求对象可迭代，普通的 `{ 0: 'a', length: 1 }` 不能直接展开。

TypeScript 里 `Array.isArray` 还能收窄类型。编译后的 JavaScript 仍然要靠这些运行时判断。

**例子**

```js
Array.isArray([]); // true
Array.isArray({ length: 0 }); // false
Array.from({ 0: 'a', length: 1 }); // ['a']
```

**追问**

- 为什么 `Object.prototype.toString` 能判断数组：数组的内部 `ToStringTag` 是 `Array`，调用后得到 `'[object Array]'`。改 `Symbol.toStringTag` 可以伪装这个结果，所以仍优先 `Array.isArray`。
- `Array.isArray` 能识别子类数组吗：能。只要值本身是数组，即使它是 `Array` 的子类实例，结果仍为 `true`。

## 47. 什么是展开运算符？

**先答**

展开运算符写作 `...`，用来把可迭代对象拆成一个个元素，或把对象的可枚举自身属性拷到新对象里。数组可以写成 `[...arr]`，函数调用可以写成 `fn(...args)`，对象可以写成 `{ ...obj }`。它只展开一层，嵌套对象仍共享引用。数组展开要求值可迭代；对象展开遇到 `null`、`undefined` 会当成没有属性。

**深入**

```js
const a = [1, 2];
const b = [0, ...a, 3]; // [0, 1, 2, 3]

const user = { name: 'Lin', age: 18 };
const next = { ...user, age: 19 }; // { name: 'Lin', age: 19 }

Math.max(...[3, 1, 5]); // 5
```

数组和字符串走的是迭代协议。字符串按 Unicode 码点拆开，`[...'hi']` 得到 `['h', 'i']`；多数表情符号会保持成一个元素。`Map`、`Set`、`arguments`、现代浏览器里的 `NodeList` 也可以数组展开。普通对象默认不可迭代，不能写成 `[...obj]`。

对象展开拷的是可枚举的自身属性，包括字符串键；符号键若可枚举也会被拷到。原型上的属性不会拷过来。后面的属性覆盖前面的同名属性，所以默认值常写成 `{ size: 10, ...options }`。

和剩余参数要分开：

- 展开出现在调用、数组字面量、对象字面量里，用来拆开
- 剩余出现在函数参数或解构里，用来收集，得到数组或新对象

```js
function sum(...nums) { // 剩余参数
  return nums.reduce((total, n) => total + n, 0);
}
sum(...[1, 2, 3]); // 展开实参
```

浅拷贝场景里，`{ ...obj }`、`[...arr]` 和 `Object.assign`、`slice` 一样只复制第一层。展开不能替代深拷贝。数组展开会把空位变成 `undefined`：`[...[1, , 3]]` 得到 `[1, undefined, 3]`。

函数参数个数特别多时，`fn(...hugeArray)` 可能超出引擎对参数个数的限制，这时改用循环或 `reduce`。

**追问**

- 对象展开是深拷贝吗：只拷第一层。`const copy = { ...obj }` 之后改 `copy.nested.x`，原对象的嵌套属性也会变。
- `{ ...null }` 和 `[...null]`：对象展开得到 `{}`；数组展开会抛 `TypeError`，因为 `null` 不可迭代。

## 48. 什么是解构赋值？

**先答**

解构赋值是按数组位置或对象属性名，把里面的值一次性取到变量上。数组解构看顺序，对象解构看键名，都可以改名、设默认值、收集剩余项。默认值只在取到的结果是 `undefined` 时生效，取到 `null` 会保留 `null`。对 `null` 或 `undefined` 做解构会抛 `TypeError`。

**深入**

```js
const [first, second = 'b', ...rest] = ['a'];
// first = 'a', second = 'b', rest = []

const { name, age: years = 18 } = { name: 'Lin' };
// name = 'Lin', years = 18
```

数组解构按迭代器取值，可以跳过空位：`const [, second] = ['a', 'b']`。对象解构按属性名取值，和书写顺序无关。`age: years` 表示取出 `age`，变量名叫 `years`。

默认值和剩余项：

- `const { host = 'localhost' } = {}` 得到 `'localhost'`
- `const { host = 'localhost' } = { host: undefined }` 也得到 `'localhost'`
- `const { host = 'localhost' } = { host: null }` 得到 `null`
- 数组剩余得到新数组，对象剩余得到新对象，且只收集尚未被取出的可枚举自身属性

函数参数里经常直接解构：

```js
function connect({ host = 'localhost', port = 8080 } = {}) {
  return `${host}:${port}`;
}
connect(); // localhost:8080
```

外层 `= {}` 是为了在调用方不传参时，先把整个参数补成空对象。只写 `{ host = 'localhost' }` 时，`connect()` 相当于解构 `undefined`，会抛错。

嵌套解构时，外层缺失也会在进入内层前失败。深层配置可以给中间层补默认对象：

```js
const { db: { host = 'localhost' } = {} } = config;
```

已经声明过的变量再解构对象时，要加括号，否则 `{ a } = obj` 会被当成块语句：`({ a } = obj)`。交换变量可以写成 `[a, b] = [b, a]`。

解构失败的常见原因：值是 `null` / `undefined`，或者数组解构时值不可迭代。中间层如果可能是 `null`，默认对象补不上，因为默认值只处理 `undefined`。接口数据先判空，再解构。

**追问**

- 解构会不会深拷贝：不会。取出的嵌套对象仍是原引用，改它就是改原数据。
- 字符串能不能数组解构：能。字符串可迭代，`const [a, b] = 'hi'` 得到 `'h'` 和 `'i'`。

## 49. 模板字符串有什么好处？

**先答**

模板字符串用反引号包裹，里面可以用 `${}` 插入表达式，也可以直接换行。它比用 `+` 拼接更容易读，空白和换行会按原样保留。`${}` 里的值会转成字符串再拼进去。标签模板还能在拼接前加工字符串和插值，适合做转义或小型 DSL。往 HTML 里插用户内容时，模板字符串本身不会自动防 XSS。

**深入**

```js
const name = 'Lin';
const text = `你好，${name}
当前有 ${1 + 2} 条消息`;
```

好处主要有三点：

- 插值：变量和表达式直接写在字符串里，少写引号和加号
- 多行：换行和缩进会留在结果中，写 HTML 片段、SQL 草稿时更直观
- 标签模板：函数可以拿到静态片段和各个插值，自行决定怎么拼

```js
function highlight(strings, ...values) {
  return strings.reduce((out, str, i) => {
    const value = i < values.length ? `<em>${values[i]}</em>` : '';
    return out + str + value;
  }, '');
}
highlight`hello ${name}`;
```

标签函数的第一个参数是静态字符串数组，这个数组还有 `raw` 属性，保存未处理转义的原文。`String.raw` 就是内置标签，适合写正则或 Windows 路径，少写反斜杠。

插值会走字符串转换。普通对象会变成 `'[object Object]'`，需要先 `JSON.stringify` 或自己格式化。`null`、`undefined` 会分别变成 `'null'`、`'undefined'`。符号不能直接放进 `${}`，会抛 `TypeError`，要先 `String(sym)` 或读 `sym.description`。

反引号字符串里如果本身有 `` ` ``、`${` 或 `\`，需要转义。嵌套模板可以写，但层数一多可读性会下降。

安全上要单独强调：`` `<div>${userInput}</div>` `` 只是拼出字符串。把它赋给 `innerHTML` 时，用户内容里的标签仍可能被执行。插入文本用 `textContent`，或先做转义。

**追问**

- 模板字符串和普通字符串性能：现代引擎通常都能优化简单拼接。选择模板字符串主要是为了可读性和多行，不为了微优化。
- 标签模板的 `strings` 为什么有时比 `values` 多一项：插值夹在静态片段中间，片段数量通常是插值数量加一。

## 50. 什么是 Symbol？

**先答**

`Symbol` 是一种原始类型，每次 `Symbol()` 都会得到唯一值，即使描述文字相同也不相等。它适合当对象键，用来放不会和普通字符串键撞车的元信息。`Symbol.for(key)` 走全局注册表，相同 `key` 会拿到同一个符号。符号键不会出现在 `Object.keys`、`for...in` 和 `JSON.stringify` 的结果里，但仍能被 `Object.getOwnPropertySymbols` 找到。

**深入**

```js
const a = Symbol('id');
const b = Symbol('id');
a === b; // false

const c = Symbol.for('id');
const d = Symbol.for('id');
c === d; // true
Symbol.keyFor(c); // 'id'
Symbol.keyFor(a); // undefined
```

`typeof Symbol()` 是 `'symbol'`。`Symbol` 不能 `new`。描述只用于调试打印，不参与唯一性。`String(sym)` 得到 `'Symbol(id)'`，隐式转成字符串或放进模板插值会抛 `TypeError`。

当对象键时：

```js
const KEY = Symbol('key');
const obj = { [KEY]: 1, name: 'Lin' };
Object.keys(obj); // ['name']
obj[KEY];         // 1
```

这只是“不容易被普通遍历扫到”，并非真正私有。知道这个符号的代码仍能读写。模块里把符号藏起来，外面拿不到键，才接近私有字段。

语言内部用了一批知名符号，用来定制内置行为：

- `Symbol.iterator`：让对象能被 `for...of` 和展开运算符使用
- `Symbol.toStringTag`：影响 `Object.prototype.toString` 的结果
- `Symbol.hasInstance`：定制 `instanceof`
- `Symbol.toPrimitive`：定制对象转原始值

`Symbol.for` 适合跨 iframe、跨脚本共享同一个标记。普通 `Symbol()` 适合模块内部的唯一键。已经用 `Symbol.for` 注册的符号，在现代规范里不能当作 `WeakMap` 的键；未注册的符号可以。

**追问**

- 符号键能被 `Object.assign` 或对象展开拷走吗：能。它们会拷贝可枚举的自身符号键，只是 `Object.keys` 列不出来。
- 为什么 JSON 看不到符号键：`JSON.stringify` 只处理可枚举的字符串键，符号键会被忽略。

## 51. 什么是 BigInt？

**先答**

`BigInt` 用来表示任意精度的整数，写法是在数字后面加 `n`，或调用 `BigInt(value)`。它能精确保存超出 `Number` 安全整数范围的整数。`BigInt` 不能和 `Number` 直接做四则运算，混算会抛 `TypeError`。它适合处理大整数 ID、高精度计数，不适合替代普通小数运算。

**深入**

```js
typeof 10n;           // 'bigint'
10n + 20n;            // 30n
// 10n + 20;          // TypeError
10n == 10;            // true
10n === 10;           // false
10n > 9;              // true
```

`==` 和比较运算允许 `BigInt` 与 `Number` 比较，`===` 仍要求类型相同。四则运算、位运算要求两边都是 `BigInt`，需要时先显式转换：`BigInt(10) + 20n`。

和 `Number` 的差别：

- 除法向零取整：`5n / 2n` 得到 `2n`，小数部分被丢掉
- 没有对应的 `Math` 方法，`Math.max(1n, 2n)` 会报错
- `JSON.stringify` 遇到 `BigInt` 会抛错，接口里通常先转成字符串
- `BigInt(1.5)`、`BigInt('1.5')` 会失败，它只接受整数值
- 一元 `+` 不能用在 `BigInt` 上

`BigInt(Number.MAX_SAFE_INTEGER) + 1n` 能得到精确结果；同样的加法若留在 `Number` 里，超过安全范围后就可能丢精度。后端若用 64 位整数当 ID，前端更稳妥的做法是按字符串收，需要计算时再转 `BigInt`。

`0n` 是假值。`Boolean(0n)` 为 `false`，`Boolean(1n)` 为 `true`。`Object.is(0n, -0n)` 为 true，`BigInt` 没有独立的负零。

**例子**

```js
function addIds(a, b) {
  return (BigInt(a) + BigInt(b)).toString();
}
addIds('9007199254740993', '1'); // '9007199254740994'
```

**追问**

- 为什么不能默认全用 `BigInt`：日常计数、下标、小数都更适合 `Number`。`BigInt` 运算更重，还不能和现有数字 API 混用。
- `parseInt` 得到的大整数可靠吗：不可靠。`parseInt` 返回 `Number`，超出安全范围后同样可能丢精度，大整数字符串应转 `BigInt`。

## 52. `Number.MAX_SAFE_INTEGER` 是什么？

**先答**

`Number.MAX_SAFE_INTEGER` 是 `2^53 - 1`，也就是 `9007199254740991`。JavaScript 的 `Number` 是 IEEE 754 双精度，安全整数指能精确表示、并且加减 1 后仍能和相邻整数区分开的整数。超过这个范围后，不是每个整数都能存下来，`9007199254740992 + 1` 可能仍等于原值。对应的下界是 `Number.MIN_SAFE_INTEGER`，值为 `-(2^53 - 1)`。

**深入**

双精度用 53 位二进制有效数字表示整数精度，其中 52 位显式存储，还有 1 位隐含位。所以从 `-(2^53 - 1)` 到 `2^53 - 1` 之间的整数都能一一对应。再往外，只能表示其中一部分偶数间距的值。

```js
Number.MAX_SAFE_INTEGER;           // 9007199254740991
Number.MAX_SAFE_INTEGER + 1;       // 9007199254740992
Number.MAX_SAFE_INTEGER + 2;       // 9007199254740992
Number.isSafeInteger(9007199254740991); // true
Number.isSafeInteger(9007199254740992); // false
```

`Number.isSafeInteger(value)` 会同时检查类型是 `Number`、是整数、并且落在安全范围内。`'9007199254740991'` 这种字符串会得到 `false`。

它和 `Number.MAX_VALUE` 不是一回事。`MAX_VALUE` 大约是 `1.8 × 10^308`，表示能表示的最大有限数；超过安全整数后，很多更大的数仍能存成 `Number`，只是已经对不齐每一个整数。

前端最常见的坑是接口把 64 位整数 ID 当成 JSON 数字返回。`JSON.parse` 会把它收成 `Number`，精度可能已经丢了，再转字符串也救不回来。约定上应让这类 ID 以字符串传输；确实要做整数运算时再用 `BigInt`。

时间戳、金额分、自增主键如果可能超过 `2^53 - 1`，也要同样检查。普通页面计数、数组下标远远到不了这个范围，用 `Number` 即可。

**追问**

- 为什么 `2^53` 还能精确表示，`2^53 + 1` 不能：`2^53` 本身是 2 的整数次幂，双精度能存；它的下一个整数已经没有多余有效位去区分。
- 比较两个可能丢精度的 ID：不要先 `Number()` 再比。保持字符串，或在确认未丢精度后转 `BigInt` 再比。

## 53. 事件循环里同步代码和点击回调谁先？

**先答**

当前正在执行的同步代码先跑完。点击回调属于任务，会先进入队列，等调用栈清空、本轮微任务也执行完，才会轮到它。所以一段长时间同步计算会推迟点击处理，页面看起来像卡住。如果点击回调已经开始执行，它内部的同步代码同样会先跑完，新的点击还要继续排队。

**深入**

浏览器主线程一次只做一件事。事件循环大致按这个顺序转：

1. 执行当前任务里的同步代码，直到调用栈清空
2. 清空微任务队列，例如 `Promise.then`、`queueMicrotask`、`MutationObserver`
3. 必要时更新渲染
4. 取出下一个任务，点击回调、定时器、网络事件都可能在这一层

```js
button.addEventListener('click', () => {
  console.log('click');
  Promise.resolve().then(() => console.log('micro'));
  console.log('sync in handler');
});

console.log('script');
// 若此时脚本仍在跑，即使已经点了按钮，也要等脚本和本轮微任务结束后才可能看到 click
```

用户点击时，如果主线程还在跑脚本，点击不会打断这段同步代码。回调被放进任务队列，前面的同步代码和随后清空的微任务都结束后，才会执行监听函数。监听函数一旦开始，里面的 `console.log('sync in handler')` 仍属于同步代码，会先于它自己登记的微任务，更先于下一次点击或其他定时器。

因此“谁先”要看提问时处在哪一层：

- 脚本还没跑完，点击已经发生：同步脚本先，点击回调后
- 当前已经在点击回调里：这个回调里的同步代码先，随后才是微任务和下一个任务
- 同步代码里写了 `setTimeout(fn, 0)`：定时器回调也要排队，同样不能插到当前同步代码中间

长时间同步循环、同步解析超大 JSON、在主线程做重计算，都会推迟点击、输入和渲染。拆分任务时，把重活放到后续任务或 Worker，让事件循环有机会处理输入。微任务如果递归地不停追加，同样会挡住渲染和点击。

**例子**

```js
console.log('1');
button.click(); // 假设同步派发点击，监听器立刻执行
Promise.resolve().then(() => console.log('3'));
console.log('2');
// 若 click 监听器里打印 click，顺序是 1、监听器同步日志、2、3
```

真实用户点击不会像 `button.click()` 这样同步插入。用户点击一定走任务队列。`element.click()` 则会在当前同步流程里直接调用监听器。

**追问**

- 点击回调和 `Promise.then` 谁先：如果 `then` 是在当前任务里登记的，微任务先于下一个点击任务。如果 `then` 是在点击回调里登记的，要等这个回调的同步部分结束。
- 为什么狂点按钮会感觉延迟：每次点击都是一个任务。主线程忙时，这些任务只能排队，不会并行执行监听器。

## 54. `WeakSet` 适合做什么？

**先答**

`WeakSet` 用来保存一组对象，并且对这些对象是弱引用。对象如果别处已经没有引用，就可以被回收，`WeakSet` 不会把它强行留在内存里。它不能遍历，没有 `size`，也不能放入数字、字符串这类原始值。适合做“这个对象处理过没有”的标记、给 DOM 或实例做存在性记录，对象消失后标记也跟着消失。

**深入**

```js
const seen = new WeakSet();

function walk(node) {
  if (seen.has(node)) return;
  seen.add(node);
  // 继续处理 node 的子节点
}
```

图或树里用对象做访问标记时，`WeakSet` 只回答“在不在集合里”。节点从业务结构里拿掉后，标记不必手动删除。

和 `Set` 相比：

- `Set` 可以放任意值，能遍历，有 `size`，对成员是强引用
- `WeakSet` 的成员必须是对象；现代规范也允许未注册的 `Symbol`，`Symbol.for` 得到的注册符号不行
- `WeakSet` 只有 `add`、`has`、`delete`
- `WeakSet` 不能 `forEach`，也不能列出当前还活着的成员，避免暴露垃圾回收时机

常见用途：

- 防止重复处理同一个对象
- 标记已经绑定过事件的 DOM 节点，节点销毁后记录自动失效
- 配合构造函数记录“由我创建的实例”，做简单的品牌检查

```js
const instances = new WeakSet();
class Model {
  constructor() {
    instances.add(this);
  }
  static isModel(value) {
    return instances.has(value);
  }
}
```

`WeakSet` 不能替代所有 `Set`。需要按字符串 ID 去重、需要知道数量、需要遍历成员时，仍用 `Set`。原始值只能放进 `Set`。`WeakMap` 则是在弱引用键之外再挂一份数据，`WeakSet` 只关心成员在不在。

对象被放进 `WeakSet` 后，只要还有其他地方引用它，它就继续留在集合里。弱引用解除的是集合本身对成员的挽留，不是立刻删除。

**追问**

- 为什么 `WeakSet` 不能遍历：一旦能列出成员，就能观察到哪些对象已经被回收，程序行为会依赖回收时机。
- `WeakSet` 和 `WeakMap` 怎么选：只判断对象是否出现过用 `WeakSet`；要给对象关联额外数据用 `WeakMap`。

## 55. 什么是尾调用？JS 里一定优化吗？

**先答**

尾调用指一个函数的最后一步是调用另一个函数，并把这个调用的结果直接返回。这时当前函数已经没有后续计算，理论上可以复用当前栈帧，避免每层递归都新增一层栈。ES6 把这种优化规定为 Proper Tail Calls，且只针对严格模式。Safari 曾经实现过，Chrome、Firefox、Node 没有把它做成可依赖行为，JavaScript 里不能指望尾调用一定被优化。深递归仍可能栈溢出。

**深入**

```js
function factorial(n, acc = 1) {
  if (n <= 1) return acc;
  return factorial(n - 1, n * acc); // 尾调用
}

function factorialNotTail(n) {
  if (n <= 1) return 1;
  return n * factorialNotTail(n - 1); // 返回前还要乘 n
}
```

`factorial` 在递归回来后没有剩余运算，属于尾位置。`factorialNotTail` 拿到内层结果后还要乘以 `n`，当前栈帧必须留着，不能算尾调用。

判断时看调用结束后还有没有事要做：

- `return foo()`：尾调用
- `return foo() + 1`：还有加法
- `return bar(foo())`：`foo()` 的结果还要交给 `bar`，`foo()` 不在尾位置；`bar(...)` 才是
- `foo(); return;`：调用结果没有被返回，也不算规范里的尾调用

规范要求 Proper Tail Calls 只在严格模式生效。宽松模式下，`arguments`、`caller` 还能观察到调用栈，复用栈帧会破坏这些旧行为。即便如此，Safari 以外的主流引擎并没有把这套优化做成可依赖的行为。写递归时按“每次调用都会增加栈深度”来估计。

所以面试里应分开两层：

- 概念：尾调用是什么，怎样把递归改写成尾递归
- 现实：引擎不一定做尾调用优化，数据规模一大，仍应改成循环，或改成显式栈

尾递归把“下一步的全部状态”放进参数，例如累加器。这能让代码更接近循环，但在没有优化的引擎上，栈深度仍然跟着递归次数涨。

**追问**

- 尾调用优化和普通函数调用：普通调用会保留当前栈帧，等被调函数返回后再继续。尾调用若被优化，当前栈帧可以先释放。
- 为什么现在还问尾调用：它能检查是否真懂调用栈和递归。同时要补一句：JS 里不要依赖这项优化来避免溢出。

## 56. 递归和循环怎么选？

**先答**

问题能按同一套步骤重复推进，并且深度容易变大时，优先循环。数据本身是树、嵌套结构或分治时，递归通常更贴近问题，代码也更好写。JavaScript 没有可依赖的尾调用优化，递归深度和数据规模一起涨时可能栈溢出。深度不确定时，可以把递归改成循环加显式栈。

**深入**

循环复用同一个栈帧，空间更稳，适合数组遍历、累加、线性查找：

```js
function sumLoop(list) {
  let total = 0;
  for (const n of list) total += n;
  return total;
}
```

递归把“当前层做什么、剩余问题是什么”写清楚，适合树遍历、深拷贝、解析嵌套结构：

```js
function walk(node, visit) {
  visit(node);
  for (const child of node.children ?? []) {
    walk(child, visit);
  }
}
```

选择时看这几件事：

- 深度：层数可能到成千上万，用循环或显式栈
- 结构：线性数据用循环更直接；树形数据递归更自然
- 可读性：递归要有明确终止条件，否则会一直调用自己
- 性能：每次递归都有调用开销；热点路径上的深递归更明显
- 调试：循环的状态集中，递归要顺着调用栈看每一层的参数

递归改循环时，用数组模拟调用栈，手动推进“还没处理完的节点”。广度优先常用队列，深度优先常用栈。这样既能处理很深的结构，也不会把引擎调用栈撑爆。

有些递归可以改写成尾递归，但在当前主流 JS 引擎里，这并不能代替循环。面试里先承认递归的表达力，再补上栈深度限制和改写办法。

**例子**

遍历很深的评论树时，页面数据层数不可控，用递归写法容易爆栈。可以先用栈保存待访问节点，循环取出、访问、再把子节点压回去。

**追问**

- 递归一定比循环慢吗：层数浅、结构又匹配时，差别通常不大。真正要避免的是无终止条件和与数据深度绑定的栈增长。
- 什么时候必须保留递归：团队更看重和问题结构一致的写法，并且能保证深度很浅，例如固定层级的配置树。即便如此，也要设深度上限。

## 57. 什么是函数组合？

**先答**

函数组合是把多个函数串成一个新函数，前一个的输出交给后一个当输入。`compose(f, g)(x)` 等于 `f(g(x))`，从右向左执行；`pipe` 则从左向右执行。每个函数最好只接收一个主要参数，类型或数据结构能对上。它常用来拆开数据处理步骤，让每一步只做一件事。

**深入**

```js
const compose = (...fns) => (value) =>
  fns.reduceRight((acc, fn) => fn(acc), value);

const pipe = (...fns) => (value) =>
  fns.reduce((acc, fn) => fn(acc), value);

const add1 = (n) => n + 1;
const double = (n) => n * 2;

compose(double, add1)(3); // 8，先加再乘
pipe(add1, double)(3);    // 8
```

`compose` 的阅读顺序和数学里的复合函数一致，靠近参数的函数先执行。业务代码里很多人更习惯 `pipe`，因为书写顺序就是执行顺序。

组合能成立，前提是相邻函数的输入输出接得上。前一步返回数组，后一步就应按数组处理。中间某步返回 `null`，后面要先约定是短路还是继续。每一步如果都是纯函数，整条管道也更容易测试：可以单独测 `add1`、`double`，再测组合结果。

和柯里化经常一起出现。先把多参数函数收成单参数函数，再放进组合：

```js
const map = (fn) => (list) => list.map(fn);
const filter = (fn) => (list) => list.filter(fn);

const getNames = pipe(
  filter((user) => user.active),
  map((user) => user.name)
);
```

Redux 的 `compose` 用来把中间件从右向左包起来，本质也是函数组合。日常业务不必强行写成很抽象的管道。步骤少、还要处理错误和异步时，普通的逐步调用更直观。异步组合要约定每一步返回 Promise，并用 `then` 或 `async` 函数串起来。

**追问**

- 组合和链式调用：链式调用依赖对象自己返回 `this` 或新对象，例如数组的 `map().filter()`。函数组合不要求数据带方法，普通函数就能串。
- 组合时函数是多参数怎么办：先柯里化或固定部分参数，让它变成接收一个值的函数，再放进 `compose` 或 `pipe`。

## 58. 防抖和节流和闭包有什么关系？

**先答**

防抖和节流都要在多次触发之间记住状态：定时器编号、上次执行时间、最后一次参数。这些状态放在外层函数的局部变量里，返回的新函数通过闭包一直拿着它们。外层执行完后，这些变量不会丢，所以连续点击、滚动、输入才能共享同一套计时。每次调用防抖工厂，都会得到一份独立闭包，互不影响。

**深入**

防抖是连续触发时先不执行，等停止一段时间后再执行一次。节流是一段时间内最多执行一次。两者都返回一个新函数，真正被事件调用的是这个新函数。

```js
function debounce(fn, wait) {
  let timer = null;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = null;
      fn.apply(this, args);
    }, wait);
  };
}

function throttle(fn, wait) {
  let last = 0;
  return function (...args) {
    const now = Date.now();
    if (now - last >= wait) {
      last = now;
      fn.apply(this, args);
    }
  };
}
```

闭包在这里保存的是会变的绑定，不是某一次调用的快照：

- `timer`：每次触发都清掉上一次定时器，再重新计时
- `last`：记录上次真正执行的时间，用来判断间隔够不够
- `fn` 和 `wait`：返回的函数每次都能拿到原函数和等待时长
- 立即执行版还会再记一个冷却标记或最后一次参数，用来补上开头或结尾

如果不用闭包，这些状态只能放到全局或模块顶层。两个输入框共用一个 `timer` 时，A 的输入会清掉 B 的定时器。工厂函数每调用一次就创建新环境，每个控件拿到自己的 `timer`。

返回的函数如果一直被事件监听、组件实例或全局变量引用，闭包里的 `fn` 和尚未触发的定时器也会留下来。组件卸载时要 `clearTimeout`，并移除监听，否则回调仍可能在页面离开后执行。

**追问**

- 闭包里保存的是定时器还是回调：两者都可能在。`timer` 用来取消或覆盖上一次计划，回调 `fn` 则在时间到了之后才真正执行。
- 为什么防抖函数要写成 `fn.apply(this, args)`：事件监听里 `this` 和参数来自当前触发。包装层要把它们转给原函数，原函数才能读到正确的上下文。

## 59. 如何实现 once，让函数只执行一次？

**先答**

`once` 接收一个函数，返回新函数。第一次调用时执行原函数并记下结果，之后再调用就直接返回第一次的结果。实现靠闭包保存“是否已经执行过”和第一次的返回值。包装层要转发 `this` 和参数，这样原函数当方法用时行为不变。第一次如果抛错，是允许重试还是视为已经执行过，要事先约定。

**深入**

```js
function once(fn) {
  let called = false;
  let result;
  return function (...args) {
    if (called) return result;
    called = true;
    result = fn.apply(this, args);
    fn = null;
    return result;
  };
}

const init = once(() => {
  console.log('run');
  return 1;
});
init(); // run，1
init(); // 1
```

执行顺序是：先看 `called`，没执行过才调用原函数，然后把标记设为已执行。把 `fn = null` 是为了在只执行一次之后，让闭包少抓住原函数，方便回收。

几个实现细节：

- 用 `fn.apply(this, args)`，保留调用时的 `this` 和全部参数
- 缓存 `result`，后续调用即使不再执行，也能拿到第一次的返回值
- 如果业务只是“忽略后续点击”，也可以不返回旧结果，但要在文档里说清楚
- 第一次抛错时，上面这份实现已经把 `called` 设成 `true`，后续不会重试。若希望失败后还能再试，应在调用成功后再改标记

```js
function onceRetryOnThrow(fn) {
  let called = false;
  let result;
  return function (...args) {
    if (called) return result;
    result = fn.apply(this, args);
    called = true;
    fn = null;
    return result;
  };
}
```

按钮初始化、埋点脚本注入、只允许出现一次的弹窗，都适合 `once`。它和防抖不同：防抖关心时间窗口，`once` 关心整个生命周期里是否已经调用过。原函数若是异步的，`once` 缓存的是第一次返回的 Promise，失败的 Promise 也会被留下。后续调用应拿到同一个 Promise，不要再次发起请求。

**例子**

```js
const loadConfig = once(() => fetch('/api/config').then((res) => res.json()));
loadConfig();
loadConfig(); // 复用第一次的 Promise，不会打第二次请求
```

**追问**

- `once` 和模块级布尔变量：模块变量也能做到只执行一次，但所有调用方共享同一份状态。`once` 可以为不同函数分别生成独立开关。
- 原函数执行到一半又调用了包装函数怎么办：如果标记在调用前就设为 `true`，重入会直接返回尚未写好的 `result`。需要防重入时，调用前就上锁，并约定重入时的返回值。

## 60. 什么是惰性函数？

**先答**

惰性函数是第一次调用时才完成真正准备工作的函数。常见写法是在首次执行里做能力检测或昂贵初始化，再把函数改写成后续可直接走的实现，或把结果缓存起来。之后再调用，就不必重复判断和计算。它适合“第一次才知道走哪条路，后面路径固定”的场景。

**深入**

能力检测是最典型的用法。第一次调用时确认当前环境支持哪套 API，然后替换函数自身：

```js
let addEvent = function (el, type, handler) {
  if (el.addEventListener) {
    addEvent = function (el, type, handler) {
      el.addEventListener(type, handler, false);
    };
  } else {
    addEvent = function (el, type, handler) {
      el.attachEvent('on' + type, handler);
    };
  }
  return addEvent(el, type, handler);
};
```

首次进入时做分支，并立刻用改写后的函数完成这一次调用。后面每次都直接进已经选定的实现。这里用 `let` 保存函数，是为了能在运行中重新赋值。`const` 锁住绑定后，这种自我改写会失败。`attachEvent` 是旧版 IE 的接口，这个例子主要用来说明“首次检测、随后改写”的写法。

另一种惰性是只计算一次并记住结果：

```js
function createConfigLoader() {
  let cached;
  let loaded = false;
  return function loadConfig() {
    if (!loaded) {
      cached = readHeavyConfig();
      loaded = true;
    }
    return cached;
  };
}
```

闭包记住 `loaded` 和 `cached`。即使配置值本身是 `undefined`，也靠 `loaded` 区分“还没算过”和“算过了但结果为空”。

使用时注意几件事。对外导出时，给调用方一个始终指向同一包装函数的入口，把自我改写藏在闭包里，避免调用方手里还拿着改写前的旧函数。自我改写后，原来函数上的自定义属性还在不在，取决于你是替换函数对象，还是只改内部实现。调试时栈里的函数名也可能变化，必要时给改写后的函数起同样的名字。首次初始化如果失败，不要把“已经准备好”的标记设上，否则后续调用会一直走到半成品状态。

现代浏览器里，很多历史兼容分支已经不需要。惰性初始化仍然有用：读取一次用户环境、编译一次模板、按语言缓存 `Intl` 格式化器，都可以放到第一次真正用到的时候再做。需要按参数区分缓存时，用 `Map` 按键保存，不要只用一个全局槽位。

**例子**

```js
const formatters = new Map();

function getDateFormatter(locale = 'zh-CN') {
  if (!formatters.has(locale)) {
    formatters.set(
      locale,
      new Intl.DateTimeFormat(locale, { dateStyle: 'medium' }),
    );
  }
  return formatters.get(locale);
}
```

**追问**

- 惰性函数和普通缓存有什么差别：普通缓存每次仍走同一函数，只是命中缓存；经典惰性函数会在首次调用后换成另一份实现，连分支判断也一起省掉。
- 首次初始化抛错后怎么办：保持未初始化状态，让下一次调用还能重试。如果失败后仍把结果缓存下来，后续会一直返回错误结果。

## 61. `bind` 返回的函数还能改 `this` 吗？

**先答**

普通调用时，`bind` 已经把 `this` 固定住，再用 `call`、`apply` 或再次 `bind`，都改不掉第一次绑定的 `this`。参数还可以继续传。用 `new` 调用绑定函数时，`new` 优先，`this` 指向新实例，原来绑定的对象不再生效。箭头函数没有自己的 `this`，对它做 `bind` 不会改变词法 `this`。

**深入**

```js
function show(prefix) {
  return prefix + this.name;
}
const user = { name: 'Lin' };
const bound = show.bind(user, 'Hi ');

bound();                 // Hi Lin
bound.call({ name: 'Wu' }); // 仍是 Hi Lin
const again = bound.bind({ name: 'Zhao' });
again();                 // 仍是 Hi Lin
```

规范里的绑定函数会记住目标函数、绑定的 `this` 和预先填入的参数。后续调用先用这些固定值，再拼接新参数。第二次 `bind` 只能追加参数，改不了已经记住的 `this`。

`new` 是单独的一条路：

```js
function Point(x) {
  this.x = x;
}
const BoundPoint = Point.bind({ x: 0 });
const point = new BoundPoint(1);
point.x;                 // 1
point instanceof Point;  // true
```

用 `new` 时，引擎忽略绑定的 `this`，改用新创建的实例。绑定函数自己没有 `prototype` 属性；`instanceof BoundPoint` 会转到原来的 `Point` 再判断，所以 `point instanceof BoundPoint` 和 `point instanceof Point` 都为 true。如果原函数不能当构造器，对绑定函数执行 `new` 也会失败。

绑定 `null` 或 `undefined` 时，行为跟调用模式有关。严格模式或模块里，`this` 保持为 `null` 或 `undefined`。非严格脚本里，`call` / `apply` 传入 `null` 时，普通函数的 `this` 会落到全局对象；`bind` 同样遵守这套规则。业务代码按严格模式理解更稳。

还要注意：`bind` 返回的是新函数，原函数不变。绑定函数的 `name` 通常是 `'bound '` 加上原名，`length` 会扣掉已经预填的参数个数。把方法取出来再 `bind`，适合解决回调里丢失隐式 `this` 的问题；对象方法如果每次渲染都重新 `bind`，会得到新的函数引用，依赖引用相等的监听和记忆化会受影响。

**追问**

- 绑定函数再被对象拿去当方法调用：隐式绑定也改不了已经 `bind` 的 `this`，对象调用看到的仍是绑定值。
- 为什么有人用 `fn.bind(null, arg)` 做偏函数：这里关心的是预填参数。若函数内部不用 `this`，把 `this` 绑成 `null` 即可。

## 62. `Object.create` 做什么？

**先答**

`Object.create(proto, descriptors)` 创建一个新对象，把它的内部原型设为 `proto`，并可按描述符定义自身属性。`proto` 必须是对象或 `null`。传入 `null` 会得到没有原型的纯字典对象。它只负责造对象、接原型，不会执行构造函数里的初始化逻辑。

**深入**

```js
const person = {
  greet() {
    return this.name;
  },
};

const user = Object.create(person, {
  name: { value: 'Lin', enumerable: true },
});

user.greet(); // Lin
Object.getPrototypeOf(user) === person; // true
```

第二个参数的写法和 `Object.defineProperties` 一样。描述符里没写的 `writable`、`enumerable`、`configurable` 默认都是 `false`。所以上面的 `name` 可读、可枚举，但默认不可写、不可重新配置。如果只是想要一个普通可改字段，创建时就要显式打开这些开关；属性已经不可写之后，再赋值改不了它的值。

`Object.create(null)` 常被当作字典：

```js
const dict = Object.create(null);
dict['toString'] = 1;
dict.toString; // 1
```

普通对象会从 `Object.prototype` 继承 `toString`、`valueOf`。把这些名字当键时，可能撞上继承属性。无原型对象没有这些默认方法，也没有 `hasOwnProperty`，判断自有属性用 `Object.hasOwn(dict, key)`。打印或序列化前，也不要假设它能直接调用 `toString`。

和 `new` 比较：`new User()` 会创建对象、接上 `User.prototype`，并执行构造函数。`Object.create(User.prototype)` 只完成前两步。手写 `new`、做纯原型继承时，常用 `Object.create` 先把实例原型接好。ES5 的寄生组合继承也是这个思路。

`Object.create` 不会复制 `proto` 上的属性。新对象通过原型链读取它们。改 `proto` 会影响所有以它为原型的对象。如果 `proto` 不是对象也不是 `null`，调用会抛 `TypeError`。

**追问**

- `Object.create(proto)` 和 `{ __proto__: proto }`：前者是标准写法；后者依赖历史访问器，新代码用 `Object.create` 或 `Object.setPrototypeOf`。
- 无原型对象能放进 `for...in` 吗：可以，它只是没有继承来的可枚举属性。序列化时 `JSON.stringify` 仍只处理自身可枚举字符串键。

## 63. 什么是属性描述符？

**先答**

属性描述符描述一个属性如何被读写、遍历和重新定义。数据描述符包含 `value`、`writable`、`enumerable`、`configurable`。访问器描述符包含 `get`、`set`、`enumerable`、`configurable`。普通赋值得到的属性默认全部打开。`Object.defineProperty` 里没写的开关默认关闭。

**深入**

```js
const user = {};
user.name = 'Lin';
Object.getOwnPropertyDescriptor(user, 'name');
// { value: 'Lin', writable: true, enumerable: true, configurable: true }

Object.defineProperty(user, 'id', { value: 1 });
Object.getOwnPropertyDescriptor(user, 'id');
// { value: 1, writable: false, enumerable: false, configurable: false }
```

这是两组容易混的默认值。字面量和普通赋值走“全开”。`defineProperty` 走“没写就关”。所以只写 `{ value: 1 }` 时，这个属性既不能改，也不会出现在 `Object.keys` 和 `JSON.stringify` 里。

几个开关的含义：

- `writable`：数据属性能否改值
- `enumerable`：能否被 `Object.keys`、`for...in`、展开和 `JSON.stringify` 看到
- `configurable`：能否删除，以及能否把描述符改成另一种形状

`configurable` 为 `false` 后，不能再改回可配置，也不能在数据属性和访问器之间切换。若此时 `writable` 仍是 `true`，还允许把 `writable` 改成 `false`，值本身也还能改；一旦 `writable` 也变成 `false`，值就锁死了。

数据描述符和访问器描述符不能混用。同时写 `value` 和 `get` 会抛错。读取描述符用 `Object.getOwnPropertyDescriptor`，一次拿全部自有键用 `Object.getOwnPropertyDescriptors`。它们只看自身属性，不会沿原型链找。

对象层面的开关和属性描述符是配套的。`Object.preventExtensions` 禁止新增属性。`Object.seal` 再把现有属性变成不可配置。`Object.freeze` 还会把数据属性变成不可写。判断时分别用 `isExtensible`、`isSealed`、`isFrozen`。这些限制都是浅层的，嵌套对象要单独处理。

**例子**

```js
const account = {};
Object.defineProperty(account, 'balance', {
  value: 0,
  writable: true,
  enumerable: true,
  configurable: false,
});
```

**追问**

- 为什么隐藏字段常把 `enumerable` 设为 `false`：这样遍历、拷贝和 `JSON.stringify` 默认带不走它，内部状态可以留在对象上。
- `getOwnPropertyDescriptor` 找不到属性时返回什么：返回 `undefined`。它不会因为原型上有同名属性就返回原型上的描述符。

## 64. getter 和 setter 有什么用？

**先答**

getter 和 setter 让属性在读取、写入时执行函数，对外仍像普通字段。适合做派生值、写入校验、把内部存储和对外接口分开。getter 应保持轻量、结果可预期。网络请求、改别的状态这类重副作用，放到明确的方法里。

**深入**

```js
const user = {
  firstName: 'Lin',
  lastName: 'Wu',
  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  },
  set fullName(value) {
    const [firstName, lastName] = String(value).split(' ');
    this.firstName = firstName;
    this.lastName = lastName ?? '';
  },
};

user.fullName; // Lin Wu
user.fullName = 'Zhao Qian';
```

读取 `fullName` 时调用 getter，赋值时调用 setter。这里的 `this` 是当前对象，方法被取走后如果丢失接收者，访问器里的 `this` 也会跟着错。

访问器的描述符没有 `value` 和 `writable`。只有 getter、没有 setter 时，普通赋值在严格模式下会抛 `TypeError`，非严格模式常常静默失败。只有 setter、没有 getter 时，读取得到 `undefined`。

拷贝和序列化经常让人意外。`JSON.stringify` 会调用可枚举 getter，把当时的返回值写进去。`Object.assign` 和对象展开也会先读源对象的可枚举属性，得到的是值，目标对象上不会保留原来的 getter。要连描述符一起复制，用 `Object.getOwnPropertyDescriptors` 再 `Object.defineProperties`。

```js
const source = {
  n: 1,
  get double() {
    return this.n * 2;
  },
};
JSON.stringify(source); // '{"n":1,"double":2}'
Object.assign({}, source); // { n: 1, double: 2 }
```

getter 每次读取都会重新计算。依赖不变时，可以在内部缓存，但要保证依赖变化后缓存失效。把 getter 写成每次都遍历大数组、读布局或发请求，调用方会以为自己只是在读字段，成本和副作用都被藏起来了。

类、对象字面量和 `Object.defineProperty` 都能定义访问器。Vue 2 的响应式就是给已有属性换成 getter / setter，读取时收集依赖，写入时通知更新。它拦不到后来新增的属性，所以当时需要 `Vue.set` 这类补丁。

**追问**

- 如何判断属性是访问器：看 `Object.getOwnPropertyDescriptor(obj, key)`，有 `get` 或 `set` 就是访问器。`obj.hasOwnProperty('key')` 只能说明自身有这个键。
- getter 里的 `this` 遇到解构会怎样：`const { fullName } = user` 会立刻调用 getter，取出的是当时的值，后面改 `firstName` 不会让这个局部变量跟着变。

## 65. 什么是可选的错误处理模式？

**先答**

可选的错误处理指：出错后由当前层决定是接住、转换，还是继续往上抛。`try/catch` 能处理同步抛错，`Promise` 用 `catch` 或 `await` 外包一层。当前层处理不了时，应继续抛出，让上层或监控看到。把错误吞掉再假装成功，会让后续逻辑在错误数据上继续跑。

**深入**

同步代码里，错误会沿调用栈往外走，直到遇到最近的 `catch`。没有人接住时，会变成未捕获异常。

```js
function parseCount(text) {
  const value = Number(text);
  if (!Number.isFinite(value)) {
    throw new TypeError('count must be a finite number');
  }
  return value;
}

try {
  parseCount('x');
} catch (error) {
  if (error instanceof TypeError) {
    return 0;
  }
  throw error;
}
```

这里只处理自己认识的校验错误，其余原样抛出。这就是“可选”：能恢复才接住，不能恢复就交给更清楚上下文的一层。

异步有几条常见路径：

- `await` 的函数用 `try/catch` 包住
- `promise.catch(handler)` 处理这条链上的失败
- `async` 函数里抛错或返回拒绝的 Promise，都会让外层 `await` 走进 `catch`

```js
async function loadUser(id) {
  try {
    return await fetchUser(id);
  } catch (error) {
    if (error.name === 'AbortError') return null;
    throw error;
  }
}
```

请求被取消可以在这里收成空结果，网络失败和编程错误继续往上走。

还有一种显式风格：函数不抛错，改返回 `{ ok: true, value }` 或 `{ ok: false, error }`。调用方必须检查 `ok`，错误变成普通控制流。它适合校验、解析这类预期内失败。意外错误仍然抛出，避免每个底层函数都返回一套结果对象。

ES2019 起可以写可选捕获绑定：`catch { ... }`。只关心“失败了”，不使用错误对象时，不必声明一个用不到的变量。全局兜底用 `window.addEventListener('error')` 和 `unhandledrejection`，它们负责上报和提示，替代不了业务路径上的处理。

**追问**

- `try/catch` 能抓住 `setTimeout` 回调里的抛错吗：抓不住。定时器回调执行时，原来的 `try` 已经结束，要在回调内部处理，或改用 Promise。
- 为什么 `catch` 之后还要考虑 `finally`：`finally` 无论成功失败都会走，适合关连接、清 loading。`finally` 里再抛错，会盖住前面的结果或错误。

## 66. `throw` 可以抛出任意值吗？

**先答**

可以。`throw` 后面能跟任意表达式，字符串、数字、`null`、普通对象都可以被抛出。`catch` 接到的就是这个值本身。实践中应抛 `Error` 或其子类，因为它们带有 `message`、`name` 和 `stack`，日志、监控和 `instanceof` 判断都更可靠。

**深入**

```js
throw 'failed';
throw 404;
throw { code: 'E_AUTH', message: 'expired' };
throw new Error('expired');
```

这四种都会中断当前执行，并寻找最近的 `catch`。差别在接住之后：只有 `Error` 对象能稳定提供堆栈。抛字符串时，`error.stack` 是 `undefined`，线上只能看到一个孤零零的文本。

所以捕获处不要假设 `error` 一定是 `Error`：

```js
function toError(value) {
  if (value instanceof Error) return value;
  return new Error(typeof value === 'string' ? value : 'Unknown error', {
    cause: value,
  });
}
```

`instanceof Error` 在跨 iframe、跨 Worker 时可能失败，因为每个执行环境有自己的 `Error`。这时再看 `value && typeof value.message === 'string'`，或直接交给统一的归一化函数。

`throw` 后面的表达式会先求值。`throw new Error('x')` 先创建对象再抛出。`throw` 是语句，不能写在只允许表达式的位置，例如不能直接写进普通三元表达式里充当值；需要中断时，用函数包一层。

异步函数也一样：`async` 函数里 `throw` 任意值，结果都是让返回的 Promise 变为 rejected，拒绝原因就是那个值。`Promise.reject('x')` 同样可以拒绝任意原因。调用方 `await` 时走进 `catch`，拿到的仍可能是字符串。库的公开接口应以 `Error` 作为拒绝原因，方便使用方判断。

`Error` 的构造还可以传 `{ cause }`，把底层失败挂在 `error.cause` 上。重新抛出时，优先保留原始错误，避免只剩一层新的字符串。

**追问**

- `throw null` 之后 `catch (error)` 里如何判断：`error === null`。不要写 `error.message`，那会再抛一次 `TypeError`。
- 自定义对象能否当错误：能被抛出，但没有堆栈，也不被默认当成 `Error`。给业务失败建模时，继承 `Error` 更合适。

## 67. 自定义错误有什么用？

**先答**

自定义错误用来区分失败种类，让上层按类型决定提示、重试或上报。表单校验失败、登录过期、网络超时，处理方式不同，不该只靠 `message` 字符串分支。常见写法是继承 `Error`，补上稳定的 `name` 和业务字段，例如错误码、字段名、是否可重试。

**深入**

```js
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = 'ValidationError';
    this.field = field;
  }
}

class AuthError extends Error {
  constructor(message) {
    super(message);
    this.name = 'AuthError';
  }
}

try {
  throw new ValidationError('邮箱格式不对', 'email');
} catch (error) {
  if (error instanceof ValidationError) {
    showFieldError(error.field, error.message);
  } else if (error instanceof AuthError) {
    redirectToLogin();
  } else {
    throw error;
  }
}
```

`super(message)` 会初始化标准错误信息。显式设置 `this.name`，日志和控制台里才能看到自定义名字，默认的 `name` 仍是 `'Error'`。需要保留底层原因时，用 `super(message, { cause })`。

原生继承在现代引擎里，`class ValidationError extends Error` 就能让 `instanceof ValidationError` 和 `instanceof Error` 都成立。如果构建工具把 class 降到 ES5，子类原型可能接不上 `Error`，`instanceof` 会失效。这时要在构造后补 `Object.setPrototypeOf(this, new.target.prototype)`，或确认编译目标已经包含原生 class。

自定义错误适合这些边界：

- 输入不合法，提示用户改字段
- 权限不足，引导重新登录
- 依赖失败，按 `retryable` 决定是否重试
- 程序自身的不变量被破坏，记录后中断

不要用抛错代替普通的空结果。列表为空、用户取消选择，通常返回空值或明确状态即可。错误类型也不宜过细，按“调用方要采取的不同动作”来分，比按每一句文案建一个类更稳。

跨层传递时，保留 `cause`，在最外层再转成对用户安全的提示。把内部堆栈和接口细节直接弹给用户，既难读，也可能泄漏实现信息。

**追问**

- 为什么还要保留 `instanceof Error`：统一的错误上报、`try/catch` 后的归一化，都默认按 `Error` 处理。自定义类应能被识别为错误。
- 只判断 `error.name` 行不行：可以当作补充，尤其在跨环境 `instanceof` 不可靠时。`name` 是字符串，可能被改写，关键分支仍应同时看类型或稳定错误码。

## 68. `localStorage` 存对象要注意什么？

**先答**

`localStorage` 只能存字符串。对象要先 `JSON.stringify`，读取后再 `JSON.parse`。解析必须处理失败。它按源隔离，容量大约几 MB，读写是同步的，脚本都能读到，所以适合放偏好和草稿，不适合放令牌、密码和大体量数据。写入还要接住配额超限。

**深入**

```js
function saveJSON(key, value) {
  try {
    localStorage.setItem(key, JSON.stringify(value));
    return true;
  } catch (error) {
    return false;
  }
}

function loadJSON(key, fallback = null) {
  const text = localStorage.getItem(key);
  if (text === null) return fallback;
  try {
    return JSON.parse(text);
  } catch {
    return fallback;
  }
}
```

`getItem` 在键不存在时返回 `null`。`JSON.stringify` 遇到循环引用、`bigint` 会抛错；`undefined`、函数、`Symbol` 会被丢掉；`Date` 会变成字符串。存进去之前就要确认数据结构能被 JSON 表达。读出来后还要校验字段，不能把本地缓存当成可信输入。

其他边界：

- 同源才能访问。协议、域名、端口任一不同，就是另一份存储
- 同步读写会占用主线程。大对象频繁 `setItem` 会造成卡顿，应合并写入或改到 IndexedDB
- 容量超限抛 `QuotaExceededError`。无痕模式、存储被禁用时，访问 `localStorage` 本身也可能抛错
- 它没有过期时间。需要过期就自己存 `{ value, expiresAt }`，读取时判断
- 同源的其他标签页改了数据，会触发 `storage` 事件。当前页自己写入不会触发这个事件
- 页面脚本都能读。一旦出现 XSS，这里的内容就会暴露。会话令牌更适合放在 `HttpOnly` Cookie 里

`sessionStorage` 的 API 相同，但只活在当前标签页，关闭即消失。两者都不是数据库：没有查询能力，也不适合存文件和大列表。需要结构化查询、更大容量或异步读写时，用 IndexedDB。

存对象时带上版本号很实用。结构升级后，旧缓存可能缺字段。读到旧版本就丢弃或迁移，避免页面按新结构取值时报错。

**追问**

- 为什么 `JSON.parse(localStorage.user)` 这种写法不稳：点号访问可能和 `Storage` 自身方法撞名，键名含特殊字符时也不方便。一律用 `getItem` / `setItem`，并处理 `null` 和解析失败。
- 多标签页同时改同一份缓存怎么避免互相覆盖：先约定合并策略，必要时用 `storage` 事件同步；更复杂的并发用 IndexedDB 或服务端状态。

## 69. 什么是同源策略对 JS 的影响？

**先答**

同源要求协议、主机和端口都相同。页面里的脚本默认只能读写自己源的 DOM、存储和部分网络响应。跨源的 iframe 文档、未获 CORS 许可的接口正文，JavaScript 都读不到。跨源通信要用浏览器允许的通道，例如 CORS、`postMessage`，或把资源当脚本、图片加载，但那些通道通常拿不到对方的完整响应内容。

**深入**

源的判断很具体：`https://example.com` 和 `http://example.com` 不同源，`https://example.com` 和 `https://api.example.com` 也不同源，`https://example.com` 和 `https://example.com:8443` 同样不同源。路径不同不影响同源。

对前端脚本的直接影响：

- 不能读取跨源 iframe 的 `contentDocument` 和其中的变量
- `XMLHttpRequest`、`fetch` 默认不能读取跨源响应。服务器通过 `Access-Control-Allow-Origin` 等 CORS 头明确允许后，浏览器才把正文交给页面
- `localStorage`、`IndexedDB`、Cookie 的可见范围都受源或站点规则限制
- Canvas 如果画了未授权的跨源图片，再读像素会被拦截
- 跨源窗口之间不能直接调对方的 DOM API，要用 `window.postMessage`，并校验 `event.origin`

有些标签可以发出跨源请求，但不等于脚本能读到内容。`<img src>`、`<script src>`、`<link rel="stylesheet">` 本来就能加载跨源资源。脚本被执行，样式被应用，页面代码仍然读不到对方响应文本。JSONP 正是利用了跨源脚本能执行这一点，同时也把执行权交给了对方脚本。

CORS 是浏览器执行的读取许可，请求仍可能已经到达服务器。简单请求直接带 `Origin`。带自定义头、或使用 `PUT` 等方法时，浏览器先发预检 `OPTIONS`。前端报 CORS 错，常见原因是响应头缺失、源不在允许列表，或凭据请求却写了 `Access-Control-Allow-Origin: *`。带 Cookie 时，前端要设 `credentials`，服务端要明确允许具体源，并打开 `Access-Control-Allow-Credentials`。

开发时用代理把接口转到同域，是为了绕开浏览器的读取限制，生产环境仍应让接口正确返回 CORS，或由同域网关转发。`document.domain` 改写源的做法已经过时，新代码不要依赖。

**追问**

- 为什么表单提交可以跨源，`fetch` 读响应却不行：浏览器允许页面把数据发到别的源，限制的是脚本读取跨源响应。读结果才需要 CORS。
- `postMessage` 为什么必须校验来源：任何窗口都可能向你发消息。只处理白名单 `origin`，并且不要把消息内容当 HTML 插入页面。

## 70. 什么是单线程？为什么还要异步？

**先答**

浏览器里运行页面脚本的主线程一次只执行一段 JavaScript。同步代码会一直跑到当前调用栈清空。异步是把等待中的工作交给宿主：定时、网络、用户输入完成后，再把回调排进任务队列，等主线程空闲后执行。这样页面在等结果时仍能响应点击和绘制。

**深入**

单线程说的是 JavaScript 的执行模型：同一时刻只有一个调用栈在跑脚本，不会有两段页面脚本同时改同一份变量。这避免了锁，也带来一个后果：当前这段代码不结束，后面的渲染、事件和其他回调都要等。

```js
console.log('A');
setTimeout(() => console.log('C'), 0);
Promise.resolve().then(() => console.log('B'));
console.log('D');
// A D B C
```

`setTimeout` 和 Promise 都没有在当前栈里立刻执行。同步代码先跑完，微任务 `B` 先于宏任务 `C`。`setTimeout(fn, 0)` 的含义是“尽快在后续任务里执行”，它仍然要排队。

异步存在的原因是大量工作本身就要等：

- 网络往返可能要几百毫秒
- 定时器要等到时间到
- 用户可能很久都不点击
- 磁盘和数据库操作也不该堵住界面

宿主在后台完成这些等待，主线程继续处理别的事。结果就绪后，事件循环按规则把回调送回主线程。所以“异步”并不表示这段 JavaScript 在另一个线程里跑页面逻辑，回调回来后仍然占用主线程。

如果回调里再做很重的同步计算，页面照样会卡住。耗时计算要拆成小段，或放到 Web Worker。Worker 是真正的后台线程，但不能直接操作 DOM，算完后用消息把结果交回主线程。

单线程也让代码更容易推理：一个函数运行期间，不用担心另一段脚本把对象改到一半。共享状态的竞态，更多来自异步回调交错，例如两次请求后返回的顺序和发出顺序不同。这时要靠取消、序号或忽略过期结果来保证一致性。

**追问**

- 单线程为什么还会有竞态：竞态来自任务交错，不是来自两段代码真正并行。先发出的请求后返回，就可能用旧结果覆盖新结果。
- 异步回调会不会打断正在执行的函数：不会。必须等当前栈清空。长时间同步循环期间，点击和定时器回调都进不来。

## 71. 什么是事件驱动？

**先答**

事件驱动是程序围着“发生了什么”来组织执行。点击、输入、请求完成、定时器到期，都会形成事件或任务，对应的处理函数再被调用。前端页面很少从上到下一次跑完所有逻辑，而是先注册监听，等事件到来后再改状态、更新界面。事件循环负责在合适的时机把这些处理函数送上主线程。

**深入**

一个页面启动后，通常只做初始化和注册：

```js
button.addEventListener('click', async () => {
  const data = await loadList();
  render(data);
});
```

用户点击之前，这段处理函数不会执行。点击发生后，浏览器把事件派发到目标节点，再按捕获和冒泡调用监听器。处理函数里又可能发出请求，请求结束后 Promise 回调继续跑。整条链路都是事件把下一步推起来。

事件驱动有几层含义：

- DOM 事件：用户和浏览器界面产生的事件
- 宿主回调：定时器、网络、`postMessage`、观察者
- 语言层调度：Promise 微任务、`queueMicrotask`
- 自定义事件总线：模块之间用订阅发布解耦

和事件驱动配套的是控制反转。业务代码把函数交给系统，由系统在事件发生时调用，页面代码不必自己写一个死循环去轮询“按钮被点了没有”。轮询浪费，也难以及时。

写这类代码时，要明确注册和释放成对出现。组件销毁后还留着监听，下一次事件仍会进来，并且闭包里的旧状态可能已经过期。同一个事件上挂太多逻辑时，按职责拆开，避免一个回调里既改 DOM、又发请求、又写存储。

事件驱动还要求处理函数尽快结束。监听器里做大规模同步计算，会堵住后续事件和渲染。重活拆开，或交给 Worker。自定义事件适合表达“某件事已经发生”，数据细节仍建议走明确的函数调用或状态层，避免满页都是难以追踪的事件名。

**例子**

```js
const bus = new EventTarget();
bus.addEventListener('cart:updated', (event) => {
  renderCart(event.detail);
});
bus.dispatchEvent(new CustomEvent('cart:updated', { detail: { count: 2 } }));
```

**追问**

- 事件驱动和事件循环是什么关系：事件驱动描述程序如何组织；事件循环是浏览器落实这套模型的调度机制，决定回调何时回到主线程。
- 为什么不在循环里轮询状态：事件由浏览器在发生时通知，响应更及时，也更省电。轮询只适合少数没有事件源的场景，并且要控制间隔。

## 72. 如何理解阻塞渲染？

**先答**

阻塞渲染指主线程或关键资源把页面的解析、样式计算和绘制卡住。没有 `defer`、`async` 的经典脚本会暂停 HTML 解析；样式表会推迟首次渲染；一段很长的同步 JavaScript 会占住主线程，点击、滚动和下一帧绘制都要等它结束。处理办法是减少关键路径上的同步脚本和样式，并把长任务拆开。

**深入**

阻塞可以分成两类。

第一类发生在加载和解析阶段。浏览器解析 HTML 时遇到普通 `<script>`，会停下来下载并执行，然后再继续解析。脚本如果放在前面，后面的 DOM 还没出来，查询节点就会失败。`defer` 让脚本并行下载，等文档解析完再按顺序执行。`async` 也并行下载，但谁先下完谁先执行，不保证顺序。CSS 通常不直接挡住 HTML 解析，但会阻塞渲染：浏览器要等样式就绪，才能画出正确的首屏。样式表后面如果紧跟脚本，脚本执行还可能要等样式算完，解析也会被连带拖住。

第二类发生在运行阶段。JavaScript、样式计算、布局和绘制共享主线程。一次任务如果连续跑了几十毫秒，这一帧就来不及画，用户会感到卡顿。常见来源是大循环、同步解析超大 JSON、强制同步布局，以及在输入回调里做重计算。

```js
button.addEventListener('click', () => {
  const start = performance.now();
  while (performance.now() - start < 200) {
    // 主线程被占住，这段时间页面无法及时响应
  }
});
```

长任务期间，浏览器没法插入渲染机会。把工作拆成多段，每段结束后把控制权交回事件循环，页面才有机会处理输入和绘制：

```js
function processChunk(items, index = 0) {
  const end = Math.min(index + 500, items.length);
  for (; index < end; index += 1) handle(items[index]);
  if (index < items.length) {
    setTimeout(() => processChunk(items, index), 0);
  }
}
```

`requestAnimationFrame` 适合把视觉更新放到下一帧之前。纯计算如果不需要 DOM，可以放到 Web Worker。还要避免在同一帧里交替读布局、写样式，这会逼浏览器反复同步布局。

开发时用性能面板看长任务和主线程火焰图。超过 50ms 的任务通常就值得拆。首屏则优先保证关键 CSS 尽快到达，非关键脚本延后，图片和字体不要无故堵住文字出现。

**追问**

- `async` 和 `defer` 都能减少解析阻塞吗：都能让下载离开解析主路径。`defer` 仍等到文档解析完成并保持顺序；`async` 下载完就执行，可能插在解析中间，也可能打乱依赖顺序。
- 为什么改了 DOM 再立刻读 `offsetHeight` 会更卡：读取布局信息时，浏览器可能先把积压的样式和布局算完，这次强制同步布局会拉长当前任务。

## 73. Web Worker 能做什么？

**先答**

Web Worker 在后台线程运行脚本，适合做不碰界面的重计算、大数据解析和压缩。它不能直接访问 DOM、`window` 和页面上的大多数对象。主线程和 Worker 通过 `postMessage` 通信，数据默认走结构化克隆。算完后把结果发回主线程，再由页面更新界面。

**深入**

```js
const worker = new Worker('/workers/parse.js', { type: 'module' });

worker.postMessage({ text: hugeCSV });
worker.addEventListener('message', (event) => {
  renderTable(event.data.rows);
});
worker.addEventListener('error', (event) => {
  console.error(event.message);
});
```

Worker 里可以做的事：

- CPU 密集计算，例如排序、检索、图像像素处理
- 解析大型 JSON、CSV、Markdown
- 使用 `fetch`、`IndexedDB`、定时器
- 经典 Worker 用 `importScripts` 加载脚本，模块 Worker 用 `import`

Worker 里不能做的事：直接改 DOM、读页面节点、调用依赖界面的 API。需要改界面时，只能把结果发回主线程。

通信默认复制数据。大的 `ArrayBuffer` 可以放进转移列表，所有权交给对方，原线程里这块缓冲会失效：

```js
worker.postMessage(buffer, [buffer]);
```

结构化克隆传不了函数和 DOM 节点。循环引用、`Date`、`Map`、`ArrayBuffer` 可以传。双方约定清楚消息结构，主线程按消息类型和字段做校验，忽略不认识的命令，避免把不可信内容直接当指令执行。专用 Worker 的 `message` 事件里 `origin` 通常是空字符串，不能拿窗口通信那套 `origin` 校验直接套过来。

还要主动结束 Worker。任务完成后 `worker.terminate()`，或让 Worker 自己 `close()`。页面卸载后如果还留着 Worker 和监听，后台计算会继续占资源。错误用 `error` 事件或 Worker 内的捕获上报，主线程不要假设每条消息都会成功返回。

Worker 分几种：专用 Worker 只服务创建它的页面；共享 Worker 可被同源多个页面连接；Service Worker 是另一套机制，负责拦截请求和离线缓存，不拿来做页面里的并行计算。需要更高性能且共享内存时，可以用 `SharedArrayBuffer`，但它要求页面处于跨源隔离环境，普通业务先用消息传递即可。

**追问**

- Worker 能让页面脚本变成多线程随便共享对象吗：不能按共享内存随意改页面对象。默认模型是各跑各的，靠消息交换拷贝后的数据。
- 为什么把小计算也丢进 Worker 不一定更快：创建线程、序列化和来回通信都有成本。数据很小、计算很短时，主线程直接算更合适。

## 74. 什么是结构化克隆？

**先答**

结构化克隆是浏览器按结构化克隆算法复制值的机制。`structuredClone(value)`、`Worker.postMessage`、`history.pushState` 和 IndexedDB 都会用到它。它能复制循环引用，以及 `Date`、`Map`、`Set`、`ArrayBuffer`、`Blob` 等一批内置类型。函数、DOM 节点、`WeakMap` 和 `Promise` 不能克隆。克隆结果是深拷贝，但类实例会丢掉原来的原型。

**深入**

```js
const source = {
  date: new Date('2024-01-01T00:00:00Z'),
  map: new Map([['a', 1]]),
};
source.self = source;

const copy = structuredClone(source);
copy.date instanceof Date; // true
copy.map.get('a');         // 1
copy.self === copy;        // true
copy === source;           // false
```

和 JSON 来回转相比，结构化克隆能保住更多类型，也不会在循环引用上直接失败。它仍然有明确边界：

- 函数、`Symbol` 作为值时抛 `DataCloneError`
- 对象上的 `Symbol` 键会被丢掉
- getter 会被求值，结果变成普通数据属性
- 类实例克隆后变成普通对象，方法还在不在取决于方法是否作为可枚举自身属性存在；原型方法不会跟过来
- `undefined` 在对象字段里可以留下，这一点和 `JSON.stringify` 丢掉字段不同
- 不能克隆 DOM 节点、`WeakMap`、`WeakSet`、`Promise`

```js
class User {
  constructor() {
    this.name = 'Lin';
  }
}
const cloned = structuredClone(new User());
cloned instanceof User; // false
```

所以结构化克隆适合复制数据，不适合复制带行为的实例。需要保留方法时，克隆数据后再自己 `new` 一次，或手写拷贝。

`postMessage` 也走同一套算法，额外支持转移 `ArrayBuffer`、`MessagePort` 等可转移对象。转移后原端不能再使用这块资源。`structuredClone` 本身可用 `transfer` 选项做同样的事。

算法只复制可枚举的自身属性。不可枚举属性、访问器的函数本身、原型链，都不会按原样出现在结果里。面试里先问清数据里有哪些类型，再决定用 `structuredClone`、手写深拷贝，还是只做浅拷贝。

**追问**

- 为什么 `structuredClone` 之后 `instanceof` 常常失败：克隆算法重建的是数据，对象原型会回到对应内置类型或普通对象，自定义类的原型链不会保留。
- 它能替代所有深拷贝场景吗：函数、DOM、类实例和部分宿主对象都不行。这些情况仍要手写拷贝，或只复制可序列化的数据部分。

## 75. URL 和查询参数怎么安全处理？

**先答**

解析和拼装 URL 用 `URL` 与 `URLSearchParams`，把用户输入当数据处理，交给 API 做编码。读取地址栏参数后，渲染到页面时按文本插入，避免把参数当 HTML 执行。跳转前校验目标是不是允许的地址。令牌、密码这类敏感信息不要放进查询字符串，因为它们会出现在历史记录、日志和 `Referer` 里。

**深入**

```js
const url = new URL(location.href);
const keyword = url.searchParams.get('q') ?? '';
title.textContent = keyword;

url.searchParams.set('q', keyword);
url.searchParams.set('page', '2');
history.replaceState(null, '', url);
```

`URL` 会拆出 `origin`、`pathname`、`search`、`hash`。`searchParams.get` 取第一个值，重复键用 `getAll`。`URLSearchParams` 会按表单规则编码，空格常变成 `+`。不要自己用字符串拼接把未编码的 `&`、`=`、`#` 塞进查询，否则参数边界会乱。

相对地址要用基址解析：`new URL(input, location.origin)`。解析失败会抛 `TypeError`，可用 `URL.canParse` 先判断。`decodeURIComponent` 遇到单独的 `%` 这类非法序列会抛 `URIError`，解码用户输入时要接住。

安全上常见的坑：

- 把 `location.search` 或 hash 写进 `innerHTML`，会形成 DOM XSS。文本内容用 `textContent`，属性值走对应的 DOM 属性
- 用查询参数决定 `location.href = next` 时，要防止开放重定向。只允许同站相对路径，或校验解析后的 `origin` 在白名单里，并拒绝 `javascript:` 这类危险协议
- `new URL(userInput)` 得到的 `href` 仍可能指向外部站点，校验应发生在跳转或 `fetch` 之前
- 查询参数会出现在访问日志、分析工具和分享出去的链接里，不适合放访问令牌
- 服务端如果按查询参数拼 SQL 或命令，那是后端注入问题；前端仍要做输入约束，但不能把前端校验当成唯一防线

```js
function safeNext(raw) {
  const url = new URL(raw, location.origin);
  if (url.origin !== location.origin) return '/';
  return url.pathname + url.search + url.hash;
}
```

hash 不会发给服务器，但它同样能被脚本读到，也一样可能被写进页面，处理方式和查询参数相同。需要编码单个参数值时，用 `encodeURIComponent` 或直接交给 `URLSearchParams`；已经是完整 URL 时，不要再对整串做组件编码。

**追问**

- 为什么 `get('q')` 之后还要限制长度：超长参数会撑爆展示和后续请求。读取后按业务规则裁剪和校验格式。
- 前端路由里的参数能当权限依据吗：不能。地址栏谁都可以改。权限以服务端会话和接口鉴权为准，前端参数只影响展示和请求内容。

## 76. 什么是正则的贪婪和懒惰？

**先答**

贪婪量词会先尽量多吃字符，后面匹配不上再往回吐。懒惰量词会先尽量少吃，后面需要时再继续吃。`*`、`+`、`?`、`{n,}` 默认贪婪，后面加 `?` 就变成懒惰，例如 `*?`、`+?`、`??`、`{n,}?`。提取成对标记之间的内容时，常用懒惰匹配，避免一次吞到最后一个结束符。

**深入**

```js
const html = '<a><b>';
html.match(/<.*>/)[0];  // <a><b>
html.match(/<.*?>/)[0]; // <a>
```

`.*` 先吃到字符串末尾，再回退到最后一个 `>`，所以贪婪结果是整段。`.*?` 先不吃，遇到第一个 `>` 就停，得到第一对尖括号。

懒惰改变的是“优先吃多少”，最终仍要让整个模式匹配成功。如果后面的部分永远匹配不上，懒惰量词也会继续扩展。它加快不了所有正则，也不能替代正确的边界设计。

几个量词对照：

- `a*` 与 `a*?`：前者尽量多，后者尽量少，都可以匹配零次
- `a+` 与 `a+?`：至少一次
- `a?` 与 `a??`：零次或一次
- `a{2,5}` 与 `a{2,5}?`：先拿两次，不够再加

全局匹配时，引擎从左到右找下一个位置。`/<.*?>/g` 能依次取出多个短标签。若结束符可能缺失，懒惰模式仍可能吞到很远的地方，这时应把中间内容写成更具体的字符类，例如 `/<[^>]*>/`，直接禁止跨过 `>`。

```js
'<a><b>'.match(/<[^>]*>/g); // ['<a>', '<b>']
```

字符类把边界写死，比依赖回溯更稳，也更容易读。贪婪和懒惰解决的是“同一规则下先尝试哪种长度”，边界本身清楚时，优先把规则写清楚。

还要注意点号默认不匹配换行。多行文本要加 `s` 标志，或改用能覆盖换行的写法。用户内容里如果夹着未闭合标记，任何宽松的 `.*` 都可能匹配过头。

**例子**

```js
const text = 'name="Lin" age="18"';
text.match(/".*"/)[0];  // "Lin" age="18"
text.match(/".*?"/)[0]; // "Lin"
```

**追问**

- 懒惰匹配为什么有时仍然很慢：它只是换了尝试顺序。模式存在大量歧义时，引擎仍可能反复回退，长文本上一样会卡。
- `[^"]*` 和 `".*?"` 怎么选：前者直接规定引号中间不能再出现引号，边界更硬；后者靠懒惰在遇到下一个引号时停下，规则更绕。

## 77. 如何避免正则引发性能问题？

**先答**

正则性能问题多半来自灾难性回溯：模式有歧义，失败路径呈指数增长，主线程被长时间占住。写法上避免嵌套量词和互相重叠的分支，能用字符串方法或更具体的字符类时就不要上宽泛的 `.*`。对用户输入先限制长度。不要把用户提供的字符串直接编译成正则。

**深入**

典型危险模式是“量词套量词”，并且内外都能匹配同一类字符：

```js
const risky = /(a+)+$/;
risky.test('aaaaaaaaaaaaaaaaaaaa!'); // 失败前可能回溯很久
```

末尾的 `!` 让匹配失败。引擎会不断重新分配前面那些 `a` 该归哪一层量词，输入稍长，耗时就会陡增。类似风险还有 `(a|aa)+`、`(.*a){20}` 这类重叠结构。

降低风险的做法：

- 把 `.*` 换成更窄的字符类，例如 `[^"]*`、`\d+`
- 去掉不必要的嵌套量词，能写成扁平结构就扁平写
- 给输入设上限，超长文本先拒绝或截断再匹配
- 优先用 `startsWith`、`includes`、`split` 处理简单判断
- 复杂文本用专门解析器，HTML、JSON、URL 都不要靠一条大正则硬拆
- 正则字面量或复用的 `RegExp` 放到函数外，避免热路径里反复编译
- 用户可控的模式要拒绝，或放到有超时的隔离环境里执行。前端主线程没有可靠的正则超时，卡住就是整页卡住

还有一个常见坑：带 `g` 或 `y` 的正则会记住 `lastIndex`。

```js
const re = /a/g;
re.test('a'); // true
re.test('a'); // false，因为 lastIndex 已经走到末尾
```

同一个全局正则反复 `test` 或 `exec` 时，匹配成功会把 `lastIndex` 推到本次匹配结束的位置。下一次调用从这里继续找，所以对同一字符串连续 `test('a')`，可能交替得到 `true` 和 `false`。`test` 失败后 `lastIndex` 会回到 `0`，更容易让人误判它每次都从头开始。稳妥做法是每次使用前把 `lastIndex` 归零，或者不要复用带 `g` / `y` 的同一个正则实例。

性能排查时，用固定样例和逐渐加长的失败输入测耗时。成功匹配很快、失败匹配突然变慢，通常就是回溯问题。线上如果出现输入框一输入就卡死，先看是不是校验正则在长文本上爆炸。

**追问**

- 为什么成功匹配很快，失败匹配却很慢：失败时引擎要把各种切分方式都试过才能宣布不匹配，歧义模式的失败路径最多。
- 能不能靠把量词改成懒惰来消除回溯爆炸：懒惰只改变尝试顺序，重叠结构还在时，最坏情况仍然可能指数增长。要从模式本身去掉歧义。

## 78. `Date` 处理要注意什么？

**先答**

`Date` 表示的是一个时间戳，展示时却依赖运行环境的时区。解析字符串时，只有明确的 ISO 格式比较可靠：只写日期的 `YYYY-MM-DD` 按 UTC 理解，带时间但不带时区的形式按本地时区理解，带 `Z` 或偏移量的才是确定时刻。月份从 0 开始。存储和传输优先用时间戳或带时区的 ISO 字符串，展示再转成用户本地格式。

**深入**

```js
new Date('2024-01-01').toISOString();
// 2024-01-01T00:00:00.000Z

new Date('2024-01-01T00:00:00').toString();
// 按本地时区把这个钟面时间解释成一个时刻

new Date(2024, 0, 1).getMonth(); // 0，表示一月
```

这三行已经覆盖大部分事故来源。接口如果返回 `'2024-01-01'`，在东八区用本地 getter 读取，可能看到前一天的晚上。反过来，把本地零点 `toISOString()`，日期部分也可能变成前一天。

其他注意点：

- `new Date('2024/01/01')` 这类非标准字符串，各环境解析规则不一致，不要依赖
- 无效日期得到 `Invalid Date`，它的 `getTime()` 是 `NaN`。判断用 `Number.isNaN(date.getTime())`
- `Date` 对象可变。`setMonth`、`setDate` 会改自身，计算新日期时先拷贝：`new Date(date.getTime())`
- 月底加减月份会溢出。一月 31 日 `setMonth(1)` 可能落到三月，因为二月没有 31 日
- `getTimezoneOffset()` 返回的是本地相对 UTC 要减去的分钟数，东八区是 `-480`
- 夏令时地区同一天可能不是 24 小时。跨时区的“加一天”不要简单加 `24 * 60 * 60 * 1000` 后当成本地日历日
- `Date.now()` 和 `getTime()` 都是毫秒时间戳，比较先后用数字即可

```js
function addDays(date, days) {
  const next = new Date(date.getTime());
  next.setDate(next.getDate() + days);
  return next;
}
```

接口约定要写清楚：字段到底是毫秒、秒，还是 ISO 字符串。秒级时间戳如果按毫秒传给 `Date`，会落到 1970 年附近。展示给用户时，用 `Intl.DateTimeFormat` 并显式传入 `timeZone`，避免把服务器时区的格式直接当作用户本地时间。

`Date` 能覆盖大多数业务，但时区算术和日历规则仍然绕。环境支持时，可以用更新的日期时间 API 处理日历计算；存量代码里先把“存储用 UTC 时刻、展示用明确时区”这条纪律立住。

**追问**

- 为什么不要用 `date.toString()` 当接口字段：它带本地时区文本，换一台机器、换一个语言环境，格式和含义都会变。
- 两个日期怎么比较是否同一天：先统一到同一时区，再比年、月、日。直接比 `toISOString().slice(0, 10)` 得到的是 UTC 日期。

## 79. 什么是国际化里的本地化格式？

**先答**

本地化格式指按用户的语言和地区，展示日期、数字、货币、列表和相对时间。中文用户习惯 `2024年1月1日` 和 `¥1,234.50`，换一个地区，年月日顺序、小数点、千分位和货币符号都可能变。前端用 `Intl.DateTimeFormat`、`Intl.NumberFormat`、`Intl.Collator` 这类 API 格式化，避免把某一种写法写死成全球通用格式。

**深入**

```js
const date = new Date('2024-01-01T00:00:00Z');

new Intl.DateTimeFormat('zh-CN', {
  dateStyle: 'medium',
  timeZone: 'Asia/Shanghai',
}).format(date);
// 2024年1月1日

new Intl.NumberFormat('zh-CN', {
  style: 'currency',
  currency: 'CNY',
}).format(1234.5);
// ¥1,234.50
```

`Intl` 的第一个参数是 locale，例如 `zh-CN`、`en-US`。日期格式化时最好同时给出 `timeZone`，否则会用运行环境的默认时区，服务器渲染和用户浏览器可能得到不同结果。

常用能力：

- `Intl.DateTimeFormat`：日期、时间、星期
- `Intl.NumberFormat`：小数、百分比、货币、单位
- `Intl.Collator`：按语言排序人名、地名
- `Intl.RelativeTimeFormat`：`昨天`、`3 days ago`
- `Intl.ListFormat`：`A、B和C` 这类列表连接
- `Intl.PluralRules`：按语言选择单复数文案

```js
['张', '阿', '波'].sort(new Intl.Collator('zh-CN').compare);
new Intl.RelativeTimeFormat('zh-CN', { numeric: 'auto' }).format(-1, 'day');
// 昨天
```

业务里常见错误是自己拼字符串：`year + '-' + month + '-' + day`，或金额写成 `'$' + value.toFixed(2)`。前者忽略了地区顺序，后者忽略了货币符号位置和小数位。货币代码要跟金额一起传，`style: 'currency'` 时 `currency` 必填。

格式化对象创建有成本。同一 locale 和选项会反复用时，把 formatter 缓存起来。`formatToParts` 能拆出年、月、日、货币符号等片段，方便再拼自定义排版，同时仍遵守本地化规则。

本地化格式只管“怎么显示”。文案翻译、时区选择、币种换算是另外的问题。用户切换语言后，日期和数字也要跟着换 formatter，不能只替换按钮文字。

**追问**

- 为什么服务器渲染也要传入 locale 和 timeZone：Node 或服务器的默认地区、时区可能和用户不同，不传就会把服务器格式发给用户。
- `toLocaleString` 和 `Intl` 是什么关系：`Date`、`Number` 上的 `toLocaleString` 内部就会走 `Intl`。需要复用同一套选项时，直接创建 formatter 更清晰，也方便缓存。

## 80. 什么是模块作用域？

**先答**

ES 模块有自己的顶层作用域。模块里的 `var`、`let`、`function` 默认只在该模块内可见，不会自动变成全局变量。模块默认运行在严格模式下，顶层 `this` 是 `undefined`。对外暴露靠 `export`，使用方靠 `import` 拿到活绑定。这比传统脚本更不容易污染全局，也让依赖关系写在代码里。

**深入**

```js
// counter.js
export let count = 0;
export function inc() {
  count += 1;
}

// main.js
import { count, inc } from './counter.js';
inc();
console.log(count); // 1
```

导入的是活绑定。模块内部改了 `count`，使用方再读能看到新值。使用方不能给导入的绑定重新赋值。传统脚本没有这层隔离：顶层 `var` 和函数声明会挂到全局对象上，多个脚本按引入顺序共享同一份全局环境。

模块作用域还带来这些规则：

- 必须显式 `export` 才能被别的模块使用
- 默认严格模式，静默失败的赋值更容易变成报错
- 顶层 `this` 是 `undefined`，模块里的普通函数默认调用时 `this` 也是 `undefined`
- 浏览器里用 `<script type="module">` 加载，默认延迟执行，并且按模块规则解析
- 同一模块只求值一次，多次导入共享同一份模块实例
- 支持顶层 `await`，循环依赖时绑定仍然存在，但初始化顺序要小心

```html
<script type="module" src="./main.js"></script>
```

模块脚本里的变量不会出现在 `window` 上。调试或和老脚本互操作时，如果确实需要挂到全局，应明确写成 `globalThis.xxx = ...`，并且当作例外。

循环依赖时，模块会先建立导出绑定，再按依赖图求值。如果在对方尚未完成初始化时就读取还未赋值的 `let` 导出，可能碰到暂时性死区。把真正执行的逻辑放到函数里，等双方都初始化完再调用，通常更稳。

CommonJS 的 `require` 是另一套模块系统，作用域同样是文件级，但导出是值的拷贝语义，和 ES 模块的活绑定不同。前端打包工具可能同时处理两种写法，面试时先说清自己指的是哪一种。新代码优先用 ES 模块。

**追问**

- 模块里的变量为什么在控制台直接敲名字可能找不到：页面控制台默认处在全局或当前调试作用域，模块顶层变量本来就不可见。要在模块源码断点里查看。
- `export default` 和具名导出在作用域上有差别吗：都只在模块内声明，差别在导入语法和名字绑定。默认导出同样不会泄漏到全局。

## 81. 前端如何生成唯一 id？

**先答**

页面临时标识优先用 `crypto.randomUUID()`，它生成标准 UUID，碰撞概率极低，也比 `Math.random` 更适合当唯一键。没有这个 API 时，用 `crypto.getRandomValues` 自己拼。列表渲染和落库关联应优先使用后端给出的稳定 id。随机 id 适合组件实例、请求追踪和本地草稿，不适合当长期业务主键。

**深入**

```js
const id = crypto.randomUUID();
// 例如 7dce8b06-bc18-43b8-a3f0-1711b5014dd7
```

`crypto.randomUUID()` 在安全上下文可用，例如 HTTPS 和 localhost。它走的是密码学随机源，生成的是 UUID v4 形态的字符串。只做界面 key 时，这也足够。

没有 `randomUUID` 时：

```js
function createId() {
  const bytes = crypto.getRandomValues(new Uint8Array(16));
  bytes[6] = (bytes[6] & 0x0f) | 0x40;
  bytes[8] = (bytes[8] & 0x3f) | 0x80;
  const hex = [...bytes].map((b) => b.toString(16).padStart(2, '0')).join('');
  return `${hex.slice(0, 8)}-${hex.slice(8, 12)}-${hex.slice(12, 16)}-${hex.slice(16, 20)}-${hex.slice(20)}`;
}
```

`Math.random` 能生成看起来分散的字符串，但它不是密码学随机数，也不保证足够的唯一性约定。临时调试可以用，正式唯一标识不要靠它。

不同场景对 id 的要求不同：

- React、Vue 列表的 `key`：稳定、可预期。数据来自后端时用业务 id。数组下标只适合静态且不重排的列表
- 一次会话里的临时节点：UUID 或自增计数都可以。自增只在当前页面内唯一
- 请求追踪、埋点：用 UUID，方便和日志对齐
- 数据库主键、订单号：由服务端生成，前端不要先造一个再当最终 id
- 安全相关令牌：必须用密码学随机源，并且由服务端签发和校验

还要注意展示和存储。把 id 写进 DOM `id` 时，避免以数字开头或含有 CSS 选择器特殊字符。随机 id 每次刷新都会变，不能拿来做缓存键或恢复滚动位置，除非同时把它存下来。前端生成的 id 在提交前可以当客户端临时键，服务端落库后应换成服务端 id，并在后续请求里使用后者。

**例子**

```js
function createLocalKey(prefix = 'row') {
  return `${prefix}-${crypto.randomUUID()}`;
}
```

**追问**

- 为什么列表不要用随机 id 当 `key`：每次渲染都变的话，框架会销毁重建节点，输入框失焦，动画也会断。`key` 要在数据身份不变时保持稳定。
- UUID 会不会碰撞：实际业务规模下可以视为唯一。真要做强约束，最终仍以服务端存储的唯一索引为准。

## 82. 什么是位运算在前端的用途？

**先答**

位运算把数字先转成 32 位整数，再按二进制位计算。前端里它适合做权限掩码、多开关组合、快速取整和颜色通道拆分。普通业务判断优先用布尔值和明确字段，位运算留给“一个整数里塞多个开关”这类确实按位表达的数据。阅读时要把每一位的含义写成常量，避免出现看不懂的裸数字。

**深入**

权限掩码是最常见的用法：

```js
const READ = 1 << 0;  // 1
const WRITE = 1 << 1; // 2
const ADMIN = 1 << 2; // 4

let perm = READ | WRITE;
const canWrite = (perm & WRITE) !== 0;
perm = perm & ~WRITE; // 去掉写权限
perm = perm ^ READ;   // 翻转读权限
```

`|` 用来合并开关，`&` 用来检查某一位，`~` 配合 `&` 用来清除某一位，`^` 用来翻转。后端如果用一个整数下发权限，前端按同样的位约定解析即可。

其他还算常见的用法：

- `n | 0`、`~~n`：转成 32 位有符号整数，效果接近向零截断
- `n >>> 0`：转成 32 位无符号整数
- `(value >> 8) & 0xff`：取出某个字节，图像和二进制协议里会用到
- 用位标记保存表格列是否显示、引导步骤是否完成

```js
1.9 | 0;   // 1
-1.9 | 0;  // -1
-1 >>> 0;  // 4294967295
```

位运算会先做 `ToInt32` 或 `ToUint32`。超出 32 位的数字会被截断，小数部分丢掉。它不能拿来处理 `bigint`，也不能替代精确的金额计算。`~~` 看起来像取整，可读性差，业务代码直接写 `Math.trunc` 更清楚。

不要为了“显得底层”把普通条件改成位运算。多个布尔字段各自命名，调试和接口文档都更好读。只有数据本身就是掩码，或性能分析证明这里是热点时，再保留位运算。涉及权限时，前端位运算只负责展示和交互禁用，真正的鉴权仍由服务端完成。

**追问**

- 为什么检查某一位后要写 `!== 0`：`perm & WRITE` 的结果是数字，可能是 `0` 或 `2` 这类值。条件判断里非零为真，显式比较能让意图更清楚。
- 位运算能处理超过 32 个开关吗：标准 32 位位运算不够。更多标志改用数组、`Set`，或 `bigint` 按位操作。

## 83. 如何理解 JavaScript 的相等比较表格？

**先答**

JavaScript 有几套相等规则，不能混成一张靠直觉记忆的表。`===` 要求类型和值都相同，`NaN` 不等于自身，`+0` 等于 `-0`。`==` 会先按规则转换再比，`null == undefined` 为 true。`Object.is` 认为 `NaN` 等于自身，并区分 `+0` 和 `-0`。`Map`、`Set`、`Array.includes` 使用 SameValueZero：`NaN` 能找到，两个零视为相同。业务代码默认用 `===`，需要区分零或判断 `NaN` 时再用对应 API。

**深入**

先分清“谁在用哪套规则”：

| 场景 | 规则 | 关键差别 |
| --- | --- | --- |
| `===`、`!==` | 严格相等 | 类型不同直接 false |
| `==`、`!=` | 抽象相等 | 会做类型转换 |
| `Object.is` | SameValue | `NaN` 等于自身，`+0` 不等于 `-0` |
| `Map` / `Set` 键、`includes` | SameValueZero | `NaN` 等于自身，`+0` 等于 `-0` |
| `indexOf`、`lastIndexOf` | 严格相等 | 找不到 `NaN` |
| `switch` 的 `case` | 严格相等 | `case NaN` 永远走不中 |

`===` 的结果相对好记：类型不同为 false；`NaN === NaN` 为 false；`+0 === -0` 为 true；对象比的是引用。

`==` 按下面步骤理解，不必背完整表格：

1. 类型相同，就按接近 `===` 的方式比。`null == null`、`undefined == undefined` 为 true
2. `null == undefined` 为 true。它们和其他任何值用 `==` 比较都是 false
3. 数字和字符串比较时，字符串转成数字
4. 只要有一边是布尔值，先把布尔值转成数字，再继续比
5. 对象和原始值比较时，对象先转成原始值
6. `bigint` 可以和数字、数字字符串在 `==` 下比较内容，`===` 仍然要求类型相同

```js
null == undefined; // true
'' == 0;           // true
'0' == 0;          // true
false == 0;        // true
[] == false;       // true
[0] == false;      // true
1n == 1;           // true
1n === 1;          // false
```

`[] == false` 能成立，是因为 `false` 先变成 `0`，`[]` 再转成 `''`，`''` 再变成 `0`。这类结果不适合当业务判断。一个实用例外是 `value == null`，它同时覆盖 `null` 和 `undefined`。

对象比较永远看引用。`{} === {}` 为 false。内容相等要自己比字段，或先约定稳定的序列化规则。`NaN` 的判断用 `Number.isNaN`，不要用 `==` 或 `===`。需要区分 `+0` 和 `-0` 时用 `Object.is`，或看 `1 / value` 是 `Infinity` 还是 `-Infinity`。

把表格当排查工具：先看这次比较实际调用的是哪套规则，再按该规则推导。日常编码把规则收窄到 `===`、`Object.is` 和明确的类型转换，表格里的特例就不会进入业务分支。

**追问**

- 为什么 `[NaN].includes(NaN)` 为 true，`indexOf` 却得到 `-1`：前者用 SameValueZero，后者用严格相等，而 `NaN === NaN` 为 false。
- 文档对象 `document.all == null` 为什么在浏览器里可能为 true：这是历史遗留的特殊对象行为，规范为兼容保留。新代码不要依赖这种比较。

## 84. 什么是装箱后的布尔陷阱？

**先答**

装箱是把原始值临时包成对象。`new Boolean(false)` 得到的是对象，对象在条件判断里一律为真，所以 `if (new Boolean(false))` 会走进分支。这就是装箱后的布尔陷阱。业务里直接用 `true` / `false`，需要转换时用 `Boolean(value)`，不要 `new` 包装构造函数。

**深入**

读取原始值的属性时，引擎会临时装箱，例如 `'hi'.length`。这次装箱用完就丢掉。手动 `new Boolean(false)` 则会留下真正的 `Boolean` 对象。

```js
const flag = new Boolean(false);

Boolean(flag);  // true，对象转布尔为真
if (flag) {}    // 会进入
flag == false;  // true，对象先转成原始值 false
flag === false; // false，一边是对象，一边是布尔
flag.valueOf(); // false
typeof flag;    // 'object'
```

`Boolean(value)` 不带 `new` 时返回原始布尔。对象转布尔的规则很简单：对象都为真。所以 `new Number(0)`、`new String('')` 也会骗过 `if`。`new Number(0) == 0` 为 true，`new Number(0) === 0` 为 false。

还有一个容易混的现象：`JSON.stringify({ a: new Boolean(false) })` 得到 `{"a":false}`，因为序列化会取出原始值。内存里的包装对象在 `if` 里仍是真值。判断类型用 `typeof value === 'boolean'`，不要看包装对象。

**追问**

- 为什么 `'abc'.length` 能用：访问属性时引擎临时装箱成 String 对象，读完就丢弃，原字符串本身没有这个对象身份。
- `==` 为什么看起来正常：`new Boolean(false) == false` 会先把对象转成原始值。条件判断和 `===` 不会走这一步，问题才会暴露。

## 85. `void 0` 为什么常被用来表示 `undefined`？

**先答**

`void` 是一元运算符，会对后面的表达式求值，然后一律返回 `undefined`。`void 0` 因此稳定得到 `undefined`。早期 JavaScript 里，全局 `undefined` 能被改写，也容易被局部变量遮蔽，库代码就用 `void 0` 当作可靠空值。现代环境里全局 `undefined` 已不可写，模块和业务代码直接写 `undefined` 即可。

**深入**

ES5 之前，非严格全局作用域可以执行 `undefined = 1`。现在全局 `undefined` 不可写：非严格赋值通常静默失败，严格模式抛 `TypeError`。它仍不是保留字，局部还能遮蔽：

```js
function demo() {
  var undefined = 1;
  return undefined; // 1
}

void 0;            // undefined
void 0 === undefined; // true
```

`void` 仍会执行操作数。`void fetchData()` 会调用函数，只是整个表达式的结果变成 `undefined`。书签脚本里常见 `javascript:void(0)`，用来跑一段代码，又不让返回值替换当前页面。压缩工具也爱写 `void 0`，因为它比 `undefined` 更短，也不依赖这个标识符有没有被缩短或遮蔽。

`void` 的优先级高于 `===`，所以 `void 0 === undefined` 会按预期比较。和其他运算混写时，加上括号更清楚。

**追问**

- 现在还能改全局 `undefined` 吗：不能。局部用 `var undefined`、参数名或赋值遮蔽仍然可能，这时直接读 `undefined` 就不可靠。
- 为什么压缩结果里常见 `void 0`：字符更少，并且始终得到真正的 `undefined`。

## 86. 什么是标签语句和 `break` 标签？

**先答**

标签语句是给某条语句起名，写法是 `名字: 语句`。`break 标签` 会跳出这条被标记的语句，`continue 标签` 会进入被标记循环的下一轮。多层循环要一次退出外层时，可以用它。更复杂的流程更适合拆成函数后直接 `return`。

**深入**

普通 `break` 只离开最近一层循环或 `switch`。嵌套循环里如果内层满足条件后外层也该停，就可以给外层循环加标签：

```js
outer: for (let i = 0; i < 3; i += 1) {
  for (let j = 0; j < 3; j += 1) {
    if (i === 1 && j === 1) break outer;
  }
}
```

`continue outer` 会跳过外层当前这一轮，内层剩下的迭代不再执行。`continue` 的标签必须指向循环；`break` 的标签可以指向任意被标记的语句，例如用 `block: { break block; }` 提前离开一段代码块。

标签不创建作用域，也不能跳到函数外面。它和对象字面量里的标签、以及模板字符串前的标签函数都不是一回事。标签名只在对应语句内部可见。

可读性上，两层循环用一个外层标签通常还能接受。循环再套条件、再套回调时，标签跳转很难跟踪。这时把查找逻辑放进函数，找到结果就 `return`，调用方更好读。

**追问**

- `continue` 能配任意标签吗：不能。`continue` 的目标必须是循环语句；`break` 才能跳出普通代码块这类标签语句。
- 标签和 `goto` 一样吗：不一样。标签只能配合 `break` / `continue` 离开或重来当前这些结构化语句，不能随意跳到函数里的任意一行。

## 87. `with` 语句为什么不推荐？

**先答**

`with (obj)` 会把 `obj` 临时加到作用域链最前面。后面写到的标识符，可能是这个对象的属性，也可能是外层变量，要等运行时才能确定。代码难读，引擎也难优化。严格模式直接禁止 `with`，会抛语法错误。新代码用普通属性访问、解构或临时变量。

**深入**

```js
const x = 1;
with ({ x: 2 }) {
  console.log(x); // 2，来自对象
}
with ({}) {
  console.log(x); // 1，对象上没有，再向外找
}
```

`with` 里的赋值也一样危险。对象上已有该属性时，会改对象；没有时，非严格模式可能一路找到外层，甚至在全局上新建变量。同一段代码换一个对象，行为就变了。

静态分析几乎帮不上忙。压缩、类型检查、打包工具都很难判断 `with` 块里的名字到底绑到哪里。引擎也往往因此放弃优化。严格模式、ES 模块以及 `class` 内部都是严格的，写 `with` 会直接语法失败。

替代写法很直接：先把对象存进变量，再读 `obj.x`；或者 `const { x, y } = obj`。需要默认值时用解构默认值或空值合并，作用域仍然清楚。

**追问**

- 严格模式里 `with` 会怎样：解析阶段就报 `SyntaxError`，代码根本不会执行。
- 为什么说它让作用域链变成动态的：普通词法作用域在写代码时就能确定名字绑到哪；`with` 把对象插到链首，查找结果取决于运行时这个对象上有哪些属性。

## 88. 什么是标签函数？

**先答**

标签函数是写在模板字符串前面的函数调用，例如 `` tag`hello ${name}` ``。引擎会把静态片段和插值分开交给这个函数，由它决定最终返回什么。常见用途是按规则处理插值，比如转义 HTML、拼装样式、保留原始反斜杠。普通文案拼接继续用常规模板字符串即可。

**深入**

```js
function tag(strings, ...values) {
  return { strings: [...strings], raw: [...strings.raw], values };
}

tag`a${1}b${2}c`;
// strings: ['a', 'b', 'c']
// values: [1, 2]
```

第一个参数是静态片段数组，长度比插值个数多 1。片段数组带有 `raw` 属性，保存未处理转义的原文。`` `\n` `` 的 cooked 片段是真正的换行，`raw` 里则是反斜杠加 `n`。内置的 `String.raw` 就是标签函数，它按 `raw` 拼接，适合写正则或 Windows 路径。

标签函数可以返回任意值，不一定是字符串。样式库常用它收集 CSS 片段，查询构造器可以用它把插值收成参数，避免把用户输入直接拼进语句。插值默认不会自动转义，安全处理要由标签函数自己做。

这些片段数组是冻结的，标签函数改不了模板本身。连续两个插值之间会出现空字符串片段。模板字符串本身仍会先算出插值，再把结果交给标签函数。

**例子**

```js
function html(strings, ...values) {
  return strings.reduce((out, part, i) => {
    const value = i < values.length ? escapeHtml(String(values[i])) : '';
    return out + part + value;
  }, '');
}

function escapeHtml(text) {
  return text
    .replaceAll('&', '&amp;')
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;');
}

html`<p>${userInput}</p>`;
```

标签函数先转义插值，再拼回静态 HTML 片段。

**追问**

- `String.raw` 做什么：按模板的原始文本拼接，反斜杠不会先被当成转义。
- 标签函数和普通函数调用差在哪：普通调用传入的是已经拼好的一个字符串；标签调用能分别拿到静态片段和每个插值。

## 89. `Array.from` 和展开运算符转数组有何不同？

**先答**

两者都能把可迭代对象转成新数组，例如 `Set`、`Map`、字符串。展开运算符要求对象可迭代，也就是有 `Symbol.iterator`。`Array.from` 还能处理只有 `length` 和下标的类数组，并且可以顺便传入映射函数。`NodeList`、`arguments` 这类对象，两种写法在现代环境里通常都能用；纯类数组优先 `Array.from`。

**深入**

```js
Array.from({ length: 2, 0: 'a', 1: 'b' }); // ['a', 'b']
// [...{ length: 2, 0: 'a', 1: 'b' }];     // TypeError，对象不可迭代

Array.from({ length: 3 }, (_, i) => i);    // [0, 1, 2]
Array.from([1, 2], function (x) {
  return x + this.n;
}, { n: 10 });                            // [11, 12]
```

`Array.from` 的第二个参数是映射函数，第三个参数指定映射时的 `this`。它会先按迭代器或类数组取出元素，再映射，所以稀疏数组里的空洞会先变成 `undefined`，再交给映射函数。`Array.prototype.map` 则会跳过空洞。

字符串上，`Array.from` 和展开都按 Unicode 码点迭代，`'👍'` 会得到一个元素；`'👍'.split('')` 会拆成两个 UTF-16 码元。`Set`、`Map` 两种写法都可以，`Map` 展开后得到键值对数组。

选择时可以这样记：已经是可迭代对象、只想摊成数组，用展开更短。来源是类数组、或转完还要立刻映射，用 `Array.from`。`Array.from` 不能代替 `Array.isArray` 做类型判断。

**追问**

- 为什么纯类数组不能展开：展开走的是迭代器协议。只有 `length` 和下标、没有 `Symbol.iterator` 的对象，展开会抛错。
- `Array.from` 和 `map` 处理空洞有何不同：`Array.from([1, , 3])` 得到 `[1, undefined, 3]`；`[1, , 3].map(x => x)` 仍保留空洞。

## 90. 什么是稀疏数组？

**先答**

稀疏数组是有空洞的数组：某些下标没有被赋值，`length` 却把这些位置算进去了。`[1, , 3]` 和 `new Array(3)` 都是稀疏数组。空洞和值为 `undefined` 的位置不是一回事。遍历方法对空洞的处理并不一致，业务里应保持下标连续，缺值时显式写入 `undefined` 或 `null`。

**深入**

```js
const sparse = [1, , 3];
const dense = [1, undefined, 3];

1 in sparse;              // false
1 in dense;               // true
Object.hasOwn(sparse, 1); // false
Object.keys(sparse);      // ['0', '2']
```

常见制造空洞的写法：`new Array(3)`、把 `length` 改大、给越界下标赋值、`delete arr[1]`。删除元素应使用 `splice`，否则原位置会留下空洞。

方法差异要分开记：

- `forEach`、`map`、`filter`、`some`、`every`、`find` 会跳过空洞；`map` 的结果里空洞还在
- `for...of`、展开、`Array.from` 把空洞当成 `undefined`
- `includes` 把空洞当成 `undefined`；`indexOf` 会跳过空洞，所以 `[1, , 3].indexOf(undefined)` 是 `-1`
- `JSON.stringify` 把空洞写成 `null`；`join` 把空洞当成空串
- `for...in` 只枚举实际存在的下标

引擎对连续数组的优化更好。空洞数组更容易退化成按字典存元素的形态，访问也更慢。展示层如果直接 `map` 渲染，空洞会被跳过，页面上的条目数会和 `length` 对不上。

**追问**

- 空洞和 `undefined` 元素如何区分：看 `in` 或 `Object.hasOwn`。位置上没有这个下标，才是空洞。
- 为什么不要用 `delete arr[i]` 删元素：它去掉的是这个下标，数组变稀，后面的元素也不会前移。

## 91. 如何实现数组扁平化的递归思路？

**先答**

递归扁平化的核心是：遍历当前数组，遇到数组就继续拆，遇到普通值就收集。可以用深度参数控制拆几层，对应 `Array.prototype.flat` 的用法。`flat` 默认只拆一层，完全拆开要传 `Infinity`。嵌套很深时改用循环加栈，避免调用栈溢出。

**深入**

```js
function flatten(input, depth = 1) {
  const result = [];
  for (const item of input) {
    if (Array.isArray(item) && depth > 0) {
      const nested = flatten(item, depth - 1);
      for (const value of nested) result.push(value);
    } else {
      result.push(item);
    }
  }
  return result;
}

flatten([1, [2, [3, [4]]]], 1);        // [1, 2, [3, [4]]]
flatten([1, [2, [3, [4]]]], Infinity); // [1, 2, 3, 4]
```

`for...of` 会把空洞读成 `undefined`。如果要和 `flat` 一样跳过空洞，遍历时先判断这个下标是否存在。判断数组用 `Array.isArray`，不要用 `instanceof Array`。

递归每深入一层就多占一层调用栈。用户传入的树如果又深又宽，可能溢出。循环做法是维护一个栈，弹出数组就把它的元素压回去，弹出普通值就收集，这样深度由堆上的栈保存。一次展开很多层时，也不要用 `push(...nested)`，参数过多同样可能溢出。

`flat` 会返回新数组，不改原数组。它也能处理稀疏数组，空洞会被丢掉。不要用 `toString` 再 `split` 做扁平化，数字、布尔、对象都会被转成字符串。

**例子**

```js
function flattenDeep(input) {
  const stack = [...input];
  const result = [];
  while (stack.length) {
    const item = stack.pop();
    if (Array.isArray(item)) {
      for (let i = 0; i < item.length; i += 1) {
        stack.push(item[i]);
      }
    } else {
      result.push(item);
    }
  }
  return result.reverse();
}
```

**追问**

- `flat()` 不传参会拆几层：只拆一层。`[1, [2, [3]]].flat()` 得到 `[1, 2, [3]]`。
- 为什么深度很大时不用递归：每次递归都新增栈帧，嵌套深度接近引擎上限时会栈溢出。循环加显式栈不受这个限制。

## 92. 什么是函数的 `length` 和 `name`？

**先答**

函数的 `length` 是形参个数，统计到第一个默认参数或剩余参数之前。`name` 是函数名字，声明、赋值推断、方法名、`bind` 前缀都会影响它。调试、堆栈和部分框架推断会读这两个属性。业务分支不要依赖它们，压缩后名字还可能被改掉。

**深入**

```js
((a, b) => {}).length;         // 2
((a, b = 1) => {}).length;     // 1
((a, b = 1, c) => {}).length;  // 1，默认参数后面的形参不再计入
((a, ...rest) => {}).length;   // 1
((...rest) => {}).length;      // 0
```

`bind` 之后的 `length` 会减去已经绑上的参数，最少为 0。`class` 构造函数的 `length` 同样按形参规则计算，有默认值时也会提前停下。

`name` 的常见结果：

- `function foo() {}` 的名字是 `'foo'`
- 匿名函数表达式如果赋给变量、属性，通常能推断出 `'f'`、`'method'` 这类名字
- 箭头函数本身没有名字，赋值后同样可以推断
- 对象方法用方法名；getter / setter 分别是 `'get x'`、`'set x'`
- `Symbol` 键方法的名字是符号描述，例如 `'[s]'`
- `fn.bind(obj)` 的名字是 `'bound fn'`，再 `bind` 一次会变成 `'bound bound fn'`
- 完全匿名、也没有可推断位置时，名字是空字符串

`name` 和 `length` 都不可写，但可以配置，所以能用 `Object.defineProperty` 改掉。柯里化工具有时用 `fn.length` 判断参数是否收齐；一旦出现默认参数或剩余参数，这个判断就会偏小。调试时给函数起名，堆栈更清楚。

**追问**

- 为什么有默认参数后 `length` 变小：规范只统计必须传入、且位于第一个默认参数或剩余参数之前的形参。
- 压缩后还能用 `name` 做业务判断吗：通常不能。未保留函数名时，名字会被缩短或清空。

## 93. 为什么说 `structuredClone` 不能完全替代手写深拷贝？

**先答**

`structuredClone` 按结构化克隆算法做深拷贝，能处理循环引用、`Date`、`RegExp`、`Map`、`Set`、`ArrayBuffer` 等，比 JSON 法完整。它克隆不了函数、DOM 节点、`WeakMap`、`Proxy` 等值，自定义类实例通常会丢掉原型，getter 会被求值成普通数据，不可枚举属性也不会按原描述符保留。需要保留类行为、跳过字段或自定义转换时，仍要手写或使用专门库。它在 Chrome 98、Firefox 94、Safari 15.4、Node 17 起可用。

**深入**

JSON 法处理不了循环引用，也会丢掉函数、改写 `Date`。`structuredClone` 补上了循环引用和一批内置类型，拷贝结果与原对象断开引用：

```js
const source = { when: new Date(), map: new Map([['k', { v: 1 }]]) };
source.self = source;
const copy = structuredClone(source);
copy.self === copy; // true
copy.map.get('k') === source.map.get('k'); // false
```

它仍然替代不了所有手写场景：

- 函数、`Symbol`、DOM 节点会抛 `DataCloneError`
- 自定义类实例会变成普通对象，方法不在拷贝结果上
- getter 会被执行，拷贝里只留下当时的值
- 不可枚举属性、访问器描述符不会按原样复制
- `WeakMap`、`WeakSet`、`Promise`、`Proxy` 不能克隆
- 业务若要忽略某些键、把 `Date` 收成时间戳、或保留方法，算法不会按你的规则来

第二个参数 `{ transfer: [buffer] }` 可以把 `ArrayBuffer` 的所有权转走，原缓冲长度会变成 0。这是转移，不是普通拷贝。旧环境没有这个 API 时，简单 JSON 数据仍可用 JSON 法，复杂结构用手写递归加 `WeakMap` 处理循环引用。

**追问**

- 类实例拷贝后 `instanceof` 还成立吗：通常不成立。结构化克隆保留的是可枚举数据，不保留自定义原型和方法。
- 它和 `postMessage` 是什么关系：两者都走结构化克隆。能 `postMessage` 的数据，大体上也能被 `structuredClone` 处理。

## 94. `Error cause` 和 `AggregateError` 分别适合什么场景？

**先答**

`Error cause` 用来把底层原因挂到新错误上，适合包装后再抛出，调用方仍能顺着 `cause` 找到根因。`AggregateError` 用来一次带回多个错误，适合“一组操作都失败了”或 `Promise.any` 全部拒绝这类场景。前者是一条因果链，后者是一组并列失败。`cause` 是 ES2022 能力，大约从 Chrome 93、Firefox 91、Safari 15 起可用。`AggregateError` 是 ES2021 能力，大约从 Chrome 85、Firefox 79、Safari 14 起可用。旧环境要确认运行时是否支持。

**深入**

```js
try {
  await readConfig();
} catch (error) {
  throw new Error('配置加载失败', { cause: error });
}

const err = new AggregateError(
  [new Error('主库失败'), new Error('备库失败')],
  '读取用户失败',
);
err.errors; // 两个底层错误
```

`new Error(message, { cause })` 会把 `cause` 写成自身属性，默认不可枚举。它可以是另一个 `Error`，也可以是任意值。`TypeError`、`RangeError` 这些子类同样支持第二个参数。有的控制台会把 `cause` 链一起打印，Safari 等环境默认不一定展示，排查时直接读 `error.cause`。`JSON.stringify(error)` 仍常常得到 `{}`，因为 `message`、`stack`、`cause` 都不可枚举。上报时要自己取出这些字段。

`AggregateError` 继承自 `Error`，除了 `message` 之外还有 `errors`。`Promise.any` 在全部 Promise 都拒绝时，拒绝原因就是 `AggregateError`。并行请求里，如果希望主流程失败时仍带上每一路原因，也可以自己收集后抛出它。它的构造函数还可以再传 `{ cause }`，把“整组失败”继续挂到更外层原因上。

包装错误时保留 `cause`，比只把底层 `message` 拼进新字符串更有用，堆栈和原始类型都还在。展示给用户时用外层文案，排查时再展开 `cause` 或 `errors`。

**追问**

- `cause` 会自动出现在 `error.stack` 里吗：`stack` 仍是当前错误自己的调用栈。原因对象在 `error.cause` 上，需要读取或依赖运行时的错误打印。
- `Promise.any` 和 `Promise.all` 失败时有何不同：`all` 在第一处拒绝时就失败，原因是那个拒绝值；`any` 要等全部拒绝，原因是带 `errors` 数组的 `AggregateError`。

## 95. `AbortSignal.any` 和 `AbortSignal.timeout` 做什么？

**先答**

`AbortSignal.timeout(ms)` 返回一个信号，到点后自动中止，适合给请求加超时。`AbortSignal.any(signals)` 把多个信号合成一个，其中任意一个中止，合成信号就中止，适合同时响应“用户取消、页面离开、超时”这类条件。两者都是较新的平台 API：`timeout` 大约从 Chrome 103、Firefox 100、Safari 16 起可用，但 Chrome 103 到 123 超时时给的是 `AbortError`，从 Chrome 124 起才是规范中的 `TimeoutError`。`any` 更晚，大约从 Chrome 116、Firefox 124、Safari 17.4 起可用。旧环境要用 `AbortController` 自己组合。

**深入**

```js
const timeoutSignal = AbortSignal.timeout(3000);
const controller = new AbortController();
const signal = AbortSignal.any([controller.signal, timeoutSignal]);

fetch('/api/user', { signal });
```

按现行规范，`AbortSignal.timeout` 的中止原因是名为 `TimeoutError` 的 `DOMException`。手动 `controller.abort()` 时，如果没传原因，常见结果是 `AbortError`。部分旧版 Chrome 超时也会给出 `AbortError`，所以判断超时不要只认一种名字，最好同时看这次请求用的是不是 timeout 信号。超时时间按毫秒计，非法值会抛错。

`AbortSignal.any` 的规则：

- 传入的信号里只要有一个已经中止，合成信号立刻中止，原因沿用那个信号的 `reason`
- 之后哪个源信号先中止，合成信号就跟随它的原因
- 传入空列表时，合成信号会一直保持未中止

`fetch` 本身没有内置超时，把 `timeout` 信号传进去，到点后请求会被取消。组件卸载时再准备一个 `AbortController`，和超时信号一起交给 `any`，离开页面和等待过久都能停掉同一次请求。已经中止的信号不能恢复，下一次请求要换新的 controller 或新的 timeout 信号。

兼容旧环境时，可以继续 `setTimeout(() => controller.abort(), ms)`，并在请求结束后 `clearTimeout`。多个条件则监听每个信号的 `abort` 事件，任一触发就调用自己的 `abort`。

**追问**

- 超时中止和手动中止如何区分：看 `signal.reason`。现行实现里，`AbortSignal.timeout` 的原因名通常是 `TimeoutError`，手动 `abort()` 未给原因时通常是 `AbortError`。旧版 Chrome 超时也可能是 `AbortError`，兼容时要一起考虑。
- 为什么还要 `AbortController`：`timeout` 只负责到点取消；用户点击取消、组件卸载这些主动停止，仍由自己的 controller 发出信号。

## 96. `Object.groupBy` 和 `Map.groupBy` 适合什么？

**先答**

这两个方法都按回调给出的键，把可迭代数据分成若干组，每组是一个数组。`Object.groupBy` 返回普通对象形态的分组结果，适合键是字符串、后面还要按字段名取组的场景。`Map.groupBy` 返回 `Map`，键可以是对象、数字、`NaN`，适合键本身不能安全转成属性名的场景。它们是 ES2024 能力，大约从 Chrome 117、Firefox 119、Safari 17.4、Node 21 起可用。旧环境用手写 `reduce` 或先判断方法是否存在。

**深入**

```js
const users = [
  { name: 'Lin', role: 'dev' },
  { name: 'Wu', role: 'qa' },
  { name: 'Zhao', role: 'dev' },
];

const byRole = Object.groupBy(users, (user) => user.role);
byRole.dev; // [{ name: 'Lin', ... }, { name: 'Zhao', ... }]

const byTeam = Map.groupBy(users, (user) => teamOf(user));
```

回调接收 `(元素, 下标)`，返回值会当作分组键。`Object.groupBy` 的键可以是字符串或 `Symbol`；其他值会先转成字符串，所以数字 `1` 和字符串 `'1'` 会进同一组，`null` 会变成 `'null'`。返回的对象原型是 `null`，没有 `Object.prototype` 上的方法，不能直接调用 `hasOwnProperty`；取组用 `result[key]` 或 `Object.hasOwn`。`__proto__` 这类名字也会被当成普通键，不会改到原型。分组结果里的元素和原数据是同一个引用，改对象内部字段会两边一起变。

`Map.groupBy` 用 SameValueZero 比较键，`NaN` 可以当键，两个内容相同的对象字面量仍是两个键。需要按对象身份分组，或者后面还要遍历、取 `size` 时，用 `Map` 更合适。

两者都要求输入可迭代，纯类数组不能直接传入。分组结果里的数组按原顺序收集元素。它们只做分组，不会改原数组本身。不支持该方法时，可以：

```js
function groupBy(list, getKey) {
  return list.reduce((map, item) => {
    const key = getKey(item);
    const bucket = map.get(key) ?? [];
    bucket.push(item);
    map.set(key, bucket);
    return map;
  }, new Map());
}
```

**追问**

- 为什么 `Object.groupBy` 的结果原型是 `null`：避免和 `Object.prototype` 上的名字冲突，分组键可以更放心地当普通属性用。读取时按字典处理即可。
- 什么时候不要用 `Object.groupBy`：键是对象、或者必须区分数字 `1` 和字符串 `'1'` 时，改用 `Map.groupBy`。

## 97. 为什么说不要用 `for-in` 遍历数组？

**先答**

`for...in` 遍历的是可枚举属性名，数组下标只是其中一种属性名。它会带上额外属性，也可能带上原型链上的可枚举属性，键还是字符串。空洞会被跳过，顺序也按属性枚举规则来。遍历数组的值，用 `for...of`、普通 `for`、`forEach` 或 `map`。

**深入**

```js
const arr = ['a', 'b'];
arr.extra = 'x';

for (const key in arr) {
  console.log(key); // '0'、'1'、'extra'，还可能出现原型上的可枚举键
}

for (const value of arr) {
  console.log(value); // 'a'、'b'
}
```

数组是对象，所以它可以有 `extra` 这种非下标属性。`for...in` 会把这些键一起枚举出来。如果有人给 `Array.prototype` 加了可枚举属性，循环里也会看到。`for...of` 走的是数组迭代器，只按 `0` 到 `length - 1` 取值，额外属性不会进来。

下标在 `for...in` 里是字符串。拿它去做 `key + 1` 这类运算时，可能先发生字符串拼接。稀疏数组里，没有赋值的下标不会被 `for...in` 访问，循环次数会小于 `length`。

如果确实要看数组对象上的全部可枚举键，可以先 `Object.keys(arr)`，它只返回自身可枚举属性，不会走到原型。只关心元素时，直接按下标或迭代器遍历。对象自身属性才是 `for...in` 更常见的用途，而且还要配合 `Object.hasOwn` 过滤原型属性。

**追问**

- `for...in` 会不会遍历到数组下标：会。下标本身就是可枚举属性名，所以它看起来像在扫数组，实际扫的是属性。
- 稀疏数组用 `for...of` 会怎样：空洞位置会得到 `undefined`，循环次数等于 `length`。这和 `for...in` 跳过空洞不同。

## 98. 如何安全比较两个浮点数？

**先答**

浮点数比较要看业务允许的误差，不宜直接用 `===` 判断计算结果。接近 `1` 的数量级，可以用绝对误差是否小于 `Number.EPSILON`。数值很大或很小时，要同时考虑相对误差。金额用整数分，或十进制库。`NaN` 和任何值都不相等，比较前先处理非法数字。

**深入**

```js
0.1 + 0.2 === 0.3; // false

Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON; // true
```

`Number.EPSILON` 是 `1` 和大于 `1` 的下一个可表示数之间的差，大约 `2.22e-16`。它适合结果就在 `1` 附近的比较。两个很大的数，差值本身就可能远大于 `Number.EPSILON`，即使用这个常数当门槛也会判成不相等；两个很小的数，即使用 `Number.EPSILON` 当门槛，也可能把明显不同的值判成相等。

更稳妥的写法是同时设相对误差和绝对误差：

```js
function nearlyEqual(a, b, rel = Number.EPSILON, abs = Number.EPSILON) {
  if (a === b) return true; // +0 和 -0、以及两个 Infinity 在这里视为相等
  if (!Number.isFinite(a) || !Number.isFinite(b)) return false;
  const diff = Math.abs(a - b);
  return diff <= Math.max(abs, rel * Math.max(Math.abs(a), Math.abs(b)));
}
```

先比较 `a === b`，这样 `+0` 和 `-0`、以及两个同号 `Infinity` 都能判为相等。随后用 `Number.isFinite` 挡掉 `NaN` 和一边是 `Infinity` 的情况。相对误差按两个数里较大的绝对值缩放。具体门槛要按业务定，测量误差、像素、金额不能共用同一个常数。

`toFixed` 得到的是四舍五入后的字符串，适合展示，不适合拿来证明两个原数值相等。需要精确十进制时，用整数表示最小单位，或者使用专门的小数库，算完再比较。

**追问**

- 为什么不能到处套 `Number.EPSILON`：它描述的是 `1` 附近的精度。数量级变了，可表示数之间的间隔也跟着变。
- 金额为什么先转成分：`0.1` 这类十进制小数在二进制里往往存不精确。用整数分做加减，最后再格式化成元，能避开大部分累计误差。

## 99. 什么是尾后逗号，它和 ASI 有什么关系？

**先答**

尾后逗号是列表最后一项后面多写的那个逗号，例如 `[1, 2, 3,]`、`{ a: 1, b: 2, }`。数组、对象、函数参数和调用参数里都可以写，它不增加元素个数。ASI 是自动分号插入，按换行补的是分号，不会补逗号。两者都让多行书写更方便，规则彼此独立。JSON 不允许尾后逗号。

**深入**

```js
const list = [
  'a',
  'b',
]; // length 仍是 2

const user = {
  name: 'Lin',
  age: 18,
};

function create(host, port,) {
  return `${host}:${port}`;
}
```

尾后逗号让你调整最后一行时，不必回头给上一行补逗号，版本对比也更干净。数组里如果写成 `[1, 2, ,]`，中间那个空位会变成空洞，`length` 变成 3。只有最后一项后面的逗号才是尾后逗号。剩余参数后面不能再写逗号，`(...args,)` 是语法错误。

ASI 处理的是语句结束。下面这段会因为 `return` 后面换行而插入分号，函数返回 `undefined`：

```js
function getUser() {
  return
  {
    name: 'Lin',
  };
}
```

对象字面量里的尾后逗号改变不了这条 ASI 规则。多行数组也一样：

```js
const nums = [
  1
  2
]; // SyntaxError，换行不会自动变成逗号
```

所以可以这样记：换行处缺分号时，ASI 有机会补上；元素之间缺逗号时，必须自己写逗号。尾后逗号只是允许最后一项后面再跟一个逗号。`JSON.parse('[1, 2,]')` 会失败，接口和配置文件仍按 JSON 规则写。

尾后逗号在数组和对象字面量里很早就有。函数参数和调用参数的尾后逗号是 ES2017 加上的，极旧环境要留意。

**追问**

- `[1, 2,]` 和 `[1, 2, ,]` 有何不同：前者 `length` 为 2；后者最后一个逗号前面是空位，形成空洞，`length` 为 3。
- ASI 会不会在两行数组元素之间插入逗号：不会。ASI 只插入分号。元素之间必须保留逗号。

## 100. `queueMicrotask` 在业务代码里适合做什么？

**先答**

`queueMicrotask` 把回调放进微任务队列，等当前同步代码结束后、下一次渲染前执行。业务里适合做“当前调用栈清空后立刻补一小步”：统一同步和异步返回时机、合并同一轮里的多次触发、在状态改完后立刻做收尾。它不适合长计算、循环请求或等待页面绘制。需要把结果交给调用方时，用 Promise 更合适。这个 API 在 Chrome 71、Firefox 69、Safari 12.1、Node 11 起可用。

**深入**

```js
function loadUser(id) {
  const cached = cache.get(id);
  if (cached) {
    return new Promise((resolve) => {
      queueMicrotask(() => resolve(cached));
    });
  }
  return fetchUser(id);
}
```

调用方无论命中缓存还是走网络，都能按异步结果处理，避免有时同步返回、有时异步返回。`Promise.resolve(cached)` 也能达到相近效果。`queueMicrotask` 不创建 Promise，抛错会按普通未捕获异常上报。

同一轮事件里多次触发时，可以用微任务做合并：第一次调用先记下“已经排队”，后续调用只更新数据，等微任务跑起来再真正刷新一次。Vue 里等 DOM 更新后的 `nextTick`，思路也是等当前同步更新结束再执行回调。

使用时注意边界：

- 微任务会在渲染前清空。回调里如果再不断 `queueMicrotask`，页面会卡住，点击和绘制都进不来
- 它不会等到布局完成。要读最新尺寸或做动画，用 `requestAnimationFrame`，或在渲染后再测
- 定时器、用户事件属于后面的任务，微任务一定排在它们前面
- 库代码如果不想引入 Promise 分配，可以用 `queueMicrotask`；应用代码里，`async` / `await` 通常更直观

浏览器里按微任务模型理解即可。Node 还有更靠前的 `process.nextTick`，前端业务一般用不到。

**追问**

- 为什么不要用 `queueMicrotask` 等待页面渲染：微任务在渲染前执行。要等浏览器完成布局和绘制，应使用 `requestAnimationFrame` 或把任务放到后续宏任务。
- 它和 `Promise.then` 怎么选：只要延后一小步、不需要返回值时，两者时机接近。要把成功或失败继续传给调用方，用 Promise。
