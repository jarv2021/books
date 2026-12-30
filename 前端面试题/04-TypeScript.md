# TypeScript 面试题

## 1. TypeScript 相比 JavaScript 解决了什么问题？

**先答**

TypeScript 在开发阶段做静态类型检查，让接口字段、函数入参和返回值在写代码时就能对上。类型会在编译后擦除，运行时仍是 JavaScript。它适合中大型项目和多人协作。

**深入**

JavaScript 的很多错误要到运行时才暴露，例如把 `undefined` 当对象读、接口字段改名后页面还在用旧字段。TypeScript 把这些约定写成类型，编辑器能提示，重构时也能找到引用。

类型擦除意味着：

- 运行时没有 `interface`、泛型参数这些东西
- 不能靠类型做真正的权限或数据校验
- 接口返回值、本地存储、URL 参数，进来后仍要做运行时判断

`strict` 打开后，检查才真正有用。常见关键项包括 `strictNullChecks`、`noImplicitAny`。如果项目为了少报错关掉严格模式，TypeScript 只能挡住一部分问题。

TypeScript 也能使用较新语法，再编译到目标环境。但“类型检查”和“语法转译”是两件事。Vite、esbuild、swc 可以只做转译，类型检查另外跑 `tsc --noEmit`。

**追问**

- TypeScript 能替代单测吗：不能。类型保证的是形状大体正确，业务规则和边界值仍要靠测试和运行时校验。
- 为什么编译通过了线上还会炸：因为类型被擦除了，后端实际返回和类型声明不一致时，运行时不会自动拦住。

## 2. `interface` 和 `type` 有什么区别？

**先答**

两者都能描述对象形状。`interface` 可以声明合并，适合对外扩展的对象结构。`type` 还能表达联合、交叉、元组和映射类型。团队统一风格比纠结差异更重要。

**深入**

`interface` 同名可以多次声明，后一次会合并进去。这对扩展第三方类型有用，例如给全局 `Window` 补字段。`type` 同名重复声明会报错。

`type` 的表达力更完整：

```ts
type Status = 'idle' | 'loading' | 'success';
type Point = [number, number];
type Handler = (value: string) => void;
```

对象类型两者大多能互换。`interface` 可以 `extends`，`type` 可以用交叉类型 `&`。交叉两个对象类型时，同名属性如果类型冲突，可能得到 `never`。

选择建议：

- 组件 props、对外对象结构：用 `interface` 或团队既有风格
- 联合状态、工具类型组合、函数类型：用 `type`

不要在同一个项目里无规则地混用。公共 API 的类型导出要稳定，内部怎么写可以按场景选。

**追问**

- `interface` 能描述函数吗：能，但不如下面这种 `type` 直观：`type Fn = (id: string) => void`。
- 声明合并会不会误伤：会。全局接口被意外合并后，排查成本高，所以全局扩展要集中管理。

## 3. 什么是类型收窄？

**先答**

类型收窄是通过判断，把较宽的类型缩小到更具体的类型。常见手段有 `typeof`、`instanceof`、`in`、相等判断和自定义类型谓词。判别联合适合描述成功、失败、加载中这类状态。

**深入**

```ts
function printId(id: string | number) {
  if (typeof id === 'string') {
    console.log(id.toUpperCase());
  } else {
    console.log(id.toFixed(0));
  }
}
```

进入 `typeof id === 'string'` 的分支后，编译器就按 `string` 处理。

判别联合要有一个共同的字面量字段：

```ts
type Result =
  | { status: 'success'; data: string[] }
  | { status: 'error'; message: string };

function render(result: Result) {
  if (result.status === 'success') return result.data;
  return result.message;
}
```

`switch` 配合 `never` 可以做穷尽检查。以后新增状态时，如果没处理，默认分支会报错。

自定义谓词适合把复杂判断收口：

```ts
function isUser(value: unknown): value is { id: string } {
  return typeof value === 'object' && value !== null && 'id' in value;
}
```

谓词写错时，编译器会相信你，所以谓词内部的判断必须真实可靠。

**追问**

- 为什么赋值之后收窄可能失效：`let` 变量如果在闭包里被改，TypeScript 可能不再保持之前的收窄结果。
- `in` 收窄的注意点：属性存在不代表值的类型一定正确，外部数据仍要继续校验。

## 4. 什么是泛型？举一个前端例子。

**先答**

泛型让类型像参数一样传入，同一套逻辑可以复用到不同数据结构上。前端常见于请求封装、列表组件和工具函数。可以用 `extends` 限制泛型范围。

**深入**

```ts
async function request<T>(url: string): Promise<T> {
  const res = await fetch(url);
  return res.json() as Promise<T>;
}

type User = { id: string; name: string };
const user = await request<User>('/api/user');
```

调用时传入 `User`，返回值就有 `name` 提示。这里的 `as` 只是声明，真正的字段仍取决于接口。更稳的做法是拿到 `unknown` 后再校验。

泛型约束用来保证类型至少具备某些能力：

```ts
function getId<T extends { id: string }>(item: T) {
  return item.id;
}
```

表格组件也可以写成泛型组件，行数据类型由调用方传入，列渲染函数就能拿到正确的行类型。

泛型默认值适合“大多数时候用这个类型，必要时再覆盖”。不要为了炫技把简单函数写成多层泛型，类型报错会变得难读。

**追问**

- 泛型和 `any` 的区别：泛型保留传入类型和返回类型的关系；`any` 把这层关系丢掉了。
- 为什么有时不写泛型参数也能推断：TypeScript 会从实参反推。推断不准时再显式传入。

## 5. `any`、`unknown`、`never` 分别表示什么？

**先答**

`any` 会关闭检查，尽量少用。`unknown` 表示未知类型，使用前必须先收窄。`never` 表示不可能出现的值，常用于穷尽检查。外部输入优先先当 `unknown`。

**深入**

`any` 可以赋给任何类型，也可以被任何类型接住。它会让错误继续往后传，最后在离源头很远的地方爆炸。第三方声明缺失时，短期可以用，但要尽快补类型或收口。

`unknown` 更安全。你必须先判断，才能调用方法：

```ts
function handle(value: unknown) {
  if (typeof value === 'string') return value.trim();
  throw new Error('expected string');
}
```

`never` 出现在两种地方：函数永远不会正常返回，例如总是抛错；或者联合类型已经被判断完。

```ts
function assertNever(value: never): never {
  throw new Error(`unexpected: ${value}`);
}
```

`strictNullChecks` 打开后，`null` 和 `undefined` 不能随便塞进其他类型，这也是 `unknown` 和严格模式一起发挥作用的原因。

**追问**

- `any` 和 `unknown` 谁能直接调用方法：`any` 可以，`unknown` 不行。
- 空数组推断成 `never[]`：这是还不知道元素类型。后续 `push` 可能出问题，应显式写出元素类型。

## 6. 常用工具类型有哪些？

**先答**

常用的有 `Partial`、`Required`、`Pick`、`Omit`、`Record`、`ReturnType`、`Parameters`。它们用来从已有类型裁剪或推导新类型，避免重复手写。

**深入**

- `Partial<T>`：所有字段变成可选，适合更新接口
- `Required<T>`：所有字段变成必填
- `Readonly<T>`：所有字段只读
- `Pick<T, K>`：只保留指定字段
- `Omit<T, K>`：去掉指定字段
- `Record<K, V>`：构造键为 `K`、值为 `V` 的对象
- `Exclude<T, U>` / `Extract<T, U>`：从联合类型里去掉或留下某些成员
- `NonNullable<T>`：去掉 `null` 和 `undefined`
- `ReturnType<T>` / `Parameters<T>`：从函数类型取出返回值和参数

```ts
type User = { id: string; name: string; age: number };
type UserPatch = Partial<Omit<User, 'id'>>;
type UserMap = Record<string, User>;
```

列表页、详情页、编辑表单不要各写一份几乎相同的类型。以主类型为准，再用工具类型裁剪。这样字段改名时，相关类型会一起变。

工具类型是浅层的。`Partial<User>` 不会把嵌套对象也变成可选。深层可选要自己写映射类型。

**追问**

- `Omit` 和 `Pick` 怎么选：去掉的字段少用 `Omit`，留下的字段少用 `Pick`。
- `Record<string, User>` 取值为什么可能是 `undefined`：如果开了更严格的索引检查，读取时要处理缺失。

## 7. 什么是类型断言？什么时候不该用？

**先答**

类型断言是告诉编译器“按这个类型看”。它不做运行时转换。能靠收窄解决时，不要先断言。双重断言 `as unknown as T` 风险很高。

**深入**

```ts
const input = document.querySelector('#name') as HTMLInputElement;
```

这句不会检查节点是不是真的 `input`。如果选错了，运行时照样出错。更稳的是先判断 `instanceof HTMLInputElement`。

断言的常见误用：

- 把接口返回值直接 `as User`，没有校验字段
- 用 `as any` 压掉报错
- 用 `as unknown as T` 强行跨越不相关类型

非空断言 `value!` 表示“这里一定不是 null”。它适合你已经从逻辑上保证有值、但编译器看不出来的情况。滥用后，空值错误会重新回到运行时。

`as const` 不是普通断言。它把值收成最窄的字面量类型，并加上只读。常量配置、联合状态常用它。

**追问**

- 断言和类型守卫怎么选：守卫会在运行时判断，断言只影响编译。外部数据用守卫。
- `satisfies` 有什么用：它检查值是否符合某个类型，同时保留更具体的推断结果，适合配置对象。

## 8. 如何给 React 或 Vue 组件写类型？

**先答**

先把 props、事件回调、插槽或 children 的类型写清楚。可选 props 给默认值时，要确认类型仍然准确。列表类组件用泛型，把行数据类型传进去。第三方库优先用官方类型。

**深入**

React 函数组件常见写法：

```tsx
type Props = {
  title: string;
  count?: number;
  onSave: (value: string) => void;
  children?: React.ReactNode;
};

function Card({ title, count = 0, onSave, children }: Props) {
  return null;
}
```

回调参数不要写成 `Function`，要把入参和返回值写出来。事件处理用 React 提供的事件类型，例如 `ChangeEvent<HTMLInputElement>`。

Vue 3 配合 `<script setup lang="ts">` 时，用 `defineProps`、`defineEmits` 声明对外合同。泛型组件可以用 `generic`。解构 props 时要注意响应式丢失，必要时用 `toRefs`。

默认值会让内部使用更方便，但对外类型仍应区分“调用方必须传”和“可以不传”。可选字段如果代表“未填写”，类型里要保留 `undefined`，不要偷偷改成空字符串，除非业务就是这样约定。

**追问**

- 为什么 children 不写成 `JSX.Element`：实际可能是字符串、数字、数组或 `null`，`ReactNode` 更完整。
- 组件库类型和运行时不一致：类型只描述约定，发布前仍要靠示例和测试确认。

## 9. `enum` 和联合字面量类型怎么选？

**先答**

状态、角色这类固定字符串，优先用 `'success' | 'error'` 这种联合类型，编译后没有额外代码。需要一组运行时也能遍历的常量时，用对象加 `as const`，或者再用枚举。

**深入**

```ts
type Status = 'idle' | 'loading' | 'done';

const StatusMap = {
  Idle: 'idle',
  Loading: 'loading',
  Done: 'done',
} as const;

type StatusValue = typeof StatusMap[keyof typeof StatusMap];
```

联合字面量在编译后会被擦除，打包结果更干净，也能和接口返回的字符串直接对上。

数字枚举有反向映射，`Enum[0]` 能拿到名字，容易写出奇怪的判断。字符串枚举没有反向映射，但仍会生成运行时对象。`const enum` 会内联，但跨文件、隔离编译时有限制，很多工程规范不建议用。

如果前后端共享状态值，联合类型或 `as const` 对象都比数字枚举更直观。页面展示文案再单独做映射，不要把文案写进类型值里。

**追问**

- 为什么接口里不直接传数字枚举：数字对阅读和排查不友好，协议变更也更难看出含义。
- `as const` 对象如何遍历：`Object.values(StatusMap)`，再配合类型收窄。

## 10. 如何逐步把旧 JS 项目迁到 TS？

**先答**

先保证项目还能跑。打开 `allowJs`，新文件用 TypeScript。从公共类型、请求层和工具函数开始补类型，再迁核心页面。然后逐步收紧 `strict`，不要一次改完全库。

**深入**

迁移顺序可以按风险排：

1. 补 `tsconfig`，让 JS 和 TS 能共存
2. 给接口响应、路由参数、全局状态补类型
3. 改公共组件和工具函数
4. 按页面迁移，优先改经常出 bug 的模块
5. 打开 `noImplicitAny`、`strictNullChecks` 等严格项
6. 清掉遗留的 `any` 和明显错误的断言

一开始就开最严格检查，老代码会爆出大量错误，迁移容易停住。更稳的是先让新代码按严格标准写，旧文件逐步收紧。

请求层是最值得先改的地方。页面上的类型再漂亮，接口数据如果还是 `any`，错误仍会漏进来。可以在请求层把返回值定成 `unknown`，再按接口做校验和收窄。

迁移过程中，类型错误要进 CI。否则本地能跑、合并后类型保护又被绕开。第三方库没有类型时，先补最小声明，不要整个模块直接 `any`。

**追问**

- 为什么先改请求层：它是外部数据入口，类型收益最大。
- 迁移完成的标准：不是文件后缀都变成 `.ts`，而是严格检查打开后，关键路径没有靠 `any` 蒙混过关。

## 11. 什么是结构化类型系统？多余属性检查是什么？

**先答**

TypeScript 按形状判断兼容，不按类型名字。目标类型要求的字段都在、且类型对得上，就可以赋值，这叫结构化类型。把对象字面量直接交给某个类型时，多出来的字段会单独报错，这叫多余属性检查，主要用来抓住拼写错误。

**深入**

Java、C# 这类名义类型系统会看声明时的名字：两个类哪怕字段完全一样，名字不同也不能互相赋值。TypeScript 走结构化路线，接口和类都主要看成员是否齐全。类如果带了 `private` 或 `protected` 成员，兼容性会收紧，表现得更接近名义类型。

```ts
interface Point { x: number; y: number }
interface Named { x: number; y: number }

const p: Point = { x: 1, y: 2 };
const n: Named = p; // 可以，形状相同
```

一个值字段更多，也可以赋给字段更少的类型，因为多出来的字段不影响“满足目标形状”：

```ts
const raw = { x: 1, y: 2, z: 3 };
const p: Point = raw; // 可以
```

多余属性检查是另一条规则，只针对刚写出来的对象字面量。直接传字面量时，目标类型没有的字段会报错：

```ts
function move(point: Point) {}

move({ x: 1, y: 2, z: 3 }); // 报错：多了 z
```

先赋给变量再传入，检查就会放开，因为变量已经按结构化规则变成了更宽的对象：

```ts
const extra = { x: 1, y: 2, z: 3 };
move(extra); // 可以
```

这条规则对配置对象、组件 props 很有用。`heigth` 这种拼写错误会在编译期暴露，不会被静默丢掉。目标类型如果带了索引签名，并且多出来的字段类型也对得上，多余属性通常会被放过。

结构化兼容有方向。字段更多的值可以赋给字段更少的类型；反过来不行。函数参数也类似：回调少接收几个参数通常可以，多要目标没给的参数就不行。

**追问**

- 为什么字面量和变量表现不一样：字面量刚写出来时，编译器按“你本来就想写成这个形状”来查多余字段；变量已经有了自己的类型，再赋值只看目标需要的字段在不在。
- 多余属性报错能不能靠断言消掉：能，但断言会把拼写错误一起藏掉。更稳的是改字段名；如果这个多余字段确实要保留，就把它补进目标类型。

## 12. 可选属性和 `undefined` 有何不同？

**先答**

`name?: string` 表示这个键可以不出现。`name: string | undefined` 表示键必须在，值可以是 `undefined`。默认配置下两者读出来都可能是 `undefined`，所以容易混。接口、表单和 `JSON` 里，“没传这个字段”和“传了空值”经常要分开处理。打开 `exactOptionalPropertyTypes` 后，编译器会把这两种写法分得更严。

**深入**

```ts
type OptionalName = { name?: string };
type MaybeName = { name: string | undefined };

const a: OptionalName = {};                 // 可以
const b: OptionalName = { name: undefined }; // 默认也可以
const c: MaybeName = { name: undefined };    // 可以
// const d: MaybeName = {};                 // 报错：缺少 name
```

默认不打开 `exactOptionalPropertyTypes` 时，可选属性赋值允许写成 `undefined`，读取类型是 `string | undefined`。这方便和旧代码相处，但掩盖了“键缺失”和“键在、值为空”的差别。

打开后，`name?: string` 只允许省略或写成 `string`，再写 `{ name: undefined }` 会报错。`Partial` 造出来的可选字段也遵守同一套规则。

业务上这两者经常不等价：

- 更新接口里省略 `nickname`，通常表示“这次不改”
- 显式传 `nickname: undefined` 或 `null`，可能表示“清空”
- `JSON.stringify` 会丢掉值为 `undefined` 的键，接收方看到的是字段缺失
- `'name' in obj` 能判断键在不在；`obj.name === undefined` 分不清缺失和值为 `undefined`

函数参数同样如此。`function f(name?: string)` 可以不传；`function f(name: string | undefined)` 调用时必须写出这个参数，哪怕值是 `undefined`。

设计类型时先问业务要哪一种。可选参数、可选 props 用 `?`。字段每次都要出现、只是值可能为空，就写成 `T | undefined` 或 `T | null`，并和后端约定一致。

**追问**

- 读取可选属性为什么是 `string | undefined`：键可能不存在，读出来就是 `undefined`，所以使用前要判断，或给默认值。
- `exactOptionalPropertyTypes` 适合什么时候开：新项目、并且前后端已经把“缺字段”和“空值”分开时再开。老代码里大量 `{ x: maybeUndefined }` 会一下子报错。

## 13. `readonly` 和 `as const` 有什么用？

**先答**

`readonly` 禁止改属性或改数组元素，主要约束“谁可以写”。`as const` 把值收成最窄的字面量类型，并加上深层只读。配置常量、路由表、状态枚举常用 `as const`，再推导出联合类型。两者都只影响编译检查，运行时对象仍然可以改，除非另外 `Object.freeze`。

**深入**

```ts
type User = {
  readonly id: string;
  name: string;
};

const user: User = { id: '1', name: 'Lin' };
user.name = 'Chen';
// user.id = '2'; // 报错
```

`Readonly<T>` 会把第一层属性都标成只读。只读是浅层的：`Readonly<{ nested: { n: number } }>` 不能替换 `nested`，但 `nested.n` 仍能改。

数组写成 `readonly number[]` 或 `ReadonlyArray<number>` 后，不能 `push`、不能按下标赋值。可变数组可以赋给只读数组，因为只是收紧了用法；只读数组不能赋给可变数组，否则调用方可能改到原数组。

`as const` 做的事更多：

```ts
const StatusMap = {
  Idle: 'idle',
  Loading: 'loading',
} as const;

type Status = typeof StatusMap[keyof typeof StatusMap];
// 'idle' | 'loading'
```

它会：

- 把 `'idle'` 留在字面量类型，不拓宽成 `string`
- 把所有属性变成 `readonly`
- 把数组收成只读元组，`[1, 'a'] as const` 的类型是 `readonly [1, 'a']`
- 嵌套对象一并收窄

组件 props、函数参数用 `readonly`，表示调用方传进来后这边不改。需要从值反推联合类型时，用 `as const`。两者可以叠：先 `as const` 保住字面量，再标到 `readonly` 参数上。

**追问**

- `as const` 之后运行时还能改吗：能。它不是冻结。真要禁止修改，再配合 `Object.freeze`，并注意冻结也是浅层的。
- 为什么只读数组不能当可变数组用：函数如果接收 `number[]`，内部可能 `push`。把只读数组传进去，原数组会被改掉，所以类型上直接拦住。

## 14. 联合类型、交叉类型、判别联合分别是什么？

**先答**

联合类型 `A | B` 表示值是其中一种，使用前通常要先收窄。交叉类型 `A & B` 表示值同时满足两边，对象上等于把字段合并。判别联合是带共同字面量字段的联合，例如都有 `status`，判断这个字段后就能进入对应分支。

**深入**

联合类型适合“可能是多种之一”：

```ts
function printId(id: string | number) {
  if (typeof id === 'string') return id.toUpperCase();
  return id.toFixed(0);
}
```

没判断之前，只能访问所有成员都有的属性。`{ data: string } | { message: string }` 不能直接读 `data`，因为另一支没有这个字段。

交叉类型适合叠加能力：

```ts
type WithId = { id: string };
type WithTime = { createdAt: string };
type RecordItem = WithId & WithTime;
```

对象交叉后，两边的字段都要满足。同名属性类型冲突时，该属性会变成 `never`，对象几乎无法构造出来。互不兼容的原始类型交叉也会得到 `never`，例如 `string & number`。`string & 'idle'` 则会收成 `'idle'`。

判别联合把联合和字面量字段绑在一起：

```ts
type Result =
  | { status: 'success'; data: string[] }
  | { status: 'error'; message: string };

function render(result: Result) {
  if (result.status === 'success') return result.data.join(',');
  return result.message;
}
```

`status` 就是判别字段。它必须是字面量类型，`'success'` 和 `'error'` 才能把两支分开。如果写成 `string`，判断后也收不窄。`switch (result.status)` 同样适用。

三者怎么选：参数兼容多种输入用联合；组合 props、混入字段用交叉；请求成功/失败、步骤状态用判别联合。判别联合比普通对象联合更好收窄，也更适合后面做穷尽检查。

**追问**

- 交叉两个联合时类型为什么变多：交叉会对联合分配，`(A | B) & C` 会变成 `(A & C) | (B & C)`。字段组合一多，报错会很难读。
- 判别字段写成可选可以吗：不建议。判断 `status === 'success'` 时仍可能收窄，但字段缺失时两支都对得上，编译器无法确定当前是哪一种对象。

## 15. `keyof`、`typeof` 和映射类型怎么用？

**先答**

类型位置上的 `typeof` 从值推出类型。`keyof` 取出对象类型的键，得到联合。映射类型用 `[K in keyof T]` 遍历这些键，批量改造成新对象类型。`Partial`、`Readonly`、`Pick` 都是映射类型。常量和配置对象常用 `typeof` 加 `keyof`，避免手写两份键名。

**深入**

值空间和类型空间里都有 `typeof`，含义不同。运行时 `typeof value === 'string'` 是 JavaScript 判断。写在类型位置时，它问的是“这个值的类型是什么”：

```ts
const config = { host: 'localhost', port: 8080 };
type Config = typeof config;
// { host: string; port: number }
```

`keyof Config` 得到 `'host' | 'port'`。两者连用，就能从常量对象拿到合法键：

```ts
function getConfig<K extends keyof typeof config>(key: K) {
  return config[key];
}
```

映射类型按键生成新类型：

```ts
type Optional<T> = {
  [K in keyof T]?: T[K];
};

type Flags = { [K in Status]: boolean };
```

`T[K]` 是索引访问，取出这个键对应的值类型。映射时还可以改修饰符：`?` 变可选，`-?` 变必填，`readonly` 变只读，`-readonly` 去掉只读。

键也可以重映射：

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
```

`keyof` 用在联合对象类型上，得到的是公共键，不是所有键的并集。`keyof ({ a: 1 } | { a: 1; b: 2 })` 只有 `'a'`。从联合里取键时要先想清楚要公共键还是要分别映射。

`typeof` 只能用于值，不能用于类型名。`typeof User` 在 `User` 只是 `interface` 时会报错，这时直接写 `keyof User`。

**追问**

- `keyof any` 是什么：`string | number | symbol`，也就是 JavaScript 里能当对象键的那些类型。`Record` 的键约束会用到它。
- 映射类型遇到联合对象怎么办：默认 `keyof` 只留下公共键。要让每一支都映射，需要先写成分布式条件类型，或对联合分别处理。

## 16. 条件类型和 `infer` 有什么用？

**先答**

条件类型按“能不能赋给某个类型”在两种结果里选，写法是 `T extends U ? X : Y`。`infer` 用在 `extends` 后面，从待检查的类型里抽出一块，例如函数返回值、数组元素、Promise 里的值。`ReturnType`、`Parameters`、`Awaited` 都建立在这套写法上。

**深入**

```ts
type IsString<T> = T extends string ? true : false;

type A = IsString<'hi'>;   // true
type B = IsString<number>; // false
```

条件类型常用来做类型层面的分支：是函数就取出返回值，是数组就取出元素，否则保持原样。

`infer` 声明一个待推断的名字：

```ts
type MyReturnType<T> = T extends (...args: never[]) => infer R ? R : never;
type MyElement<T> = T extends (infer U)[] ? U : T;
type UnpackPromise<T> = T extends Promise<infer U> ? U : T;
```

`T extends (...args: never[]) => infer R` 的意思是：如果 `T` 是函数，就把它的返回值记为 `R`。

当检查的是裸类型参数，并且传入联合时，条件类型会分配到每个成员上：

```ts
type ToArray<T> = T extends unknown ? T[] : never;
type R = ToArray<string | number>;
// string[] | number[]
```

这就是分布式条件类型。`Exclude`、`Extract` 依赖它。如果不想分配，把两边包进元组：`[T] extends [U] ? X : Y`。这时 `string | number` 会作为一个整体判断。

`infer` 还可以加约束，例如 `infer R extends string`，推断结果必须能赋给 `string`，否则走假分支。多个 `infer` 可以同时出现，用来分别抽出参数和返回值。

条件类型适合写工具类型，不适合在业务代码里堆很多层。报错信息会变长，优先复用内置工具类型。

**追问**

- 为什么 `T extends U ? T[] : never` 传入联合后不是 `(string | number)[]`：因为裸 `T` 触发了分配，每个成员各自变成数组，最后再联合起来。
- `infer` 失败时怎么办：整个条件走假分支。所以工具类型要写好失败时的结果，常见是 `never` 或原类型 `T`。

## 17. 泛型约束和泛型默认值怎么写？

**先答**

泛型约束用 `extends` 规定类型参数至少具备哪些能力，例如必须有 `id`，或必须是某个对象的键。默认值写成 `<T = string>`，调用方没传、也推断不出来时就用这个类型。约束保证安全，默认值减少重复书写。

**深入**

没有约束时，类型参数几乎什么都能接，函数体里能做的事就很少：

```ts
function getId<T extends { id: string }>(item: T) {
  return item.id;
}
```

`T extends { id: string }` 之后，函数里可以读 `item.id`，调用方也必须传入带 `id` 的对象。

最常用的约束是键：

```ts
function pick<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { id: '1', name: 'Lin' };
pick(user, 'id');   // string
// pick(user, 'age'); // 报错
```

`K extends keyof T` 保证键真的存在，返回值类型也能跟到 `T[K]`。

默认值适合“多数情况用这个，必要时再覆盖”：

```ts
type ApiResponse<T = unknown> = {
  code: number;
  data: T;
};

function createBox<T = string>(value: T): T[] {
  return [value];
}
```

`ApiResponse` 不传泛型时，`data` 是 `unknown`，逼调用方先收窄。`createBox(1)` 仍能从实参推断出 `number`，默认值不会抢走已经推断成功的结果。

后面的类型参数可以引用前面的：

```ts
function pair<T, U = T>(left: T, right: U) {
  return [left, right] as const;
}
```

约束和默认值可以写在一起：`<T extends object = Record<string, never>>`。默认类型必须满足约束。不要给每个简单函数都加默认泛型，调用处看不出真实类型时，显式传入更清楚。

**追问**

- 约束写成 `extends any` 有意义吗：几乎没有，它挡不住危险类型。约束要写成函数真正用到的最小形状。
- 默认泛型和函数默认参数是一回事吗：不是。默认参数补的是运行时的值；默认泛型补的是类型参数，编译后会被擦除。

## 18. `unknown` 如何安全使用？为什么说 `any` 会传染？

**先答**

`unknown` 表示现在还不知道类型，调用方法、取字段、当具体类型传递之前，必须先收窄或校验。`any` 会关掉这一处的检查，并且运算结果常常继续是 `any`，后面的变量、返回值、泛型推断都会跟着失去保护，所以说它会传染。外部输入先标成 `unknown`，比先标成 `any` 稳。

**深入**

```ts
function handle(value: unknown) {
  if (typeof value === 'string') return value.trim();
  if (typeof value === 'object' && value !== null && 'id' in value) {
    return String((value as { id: unknown }).id);
  }
  throw new Error('unexpected value');
}
```

安全用法通常是这几步：

1. 入口标成 `unknown`，例如 `JSON.parse` 包一层、请求结果、`localStorage` 读出来的字符串再解析
2. 用 `typeof`、`instanceof`、`in`、相等判断或类型谓词收窄
3. 复杂结构用校验函数或 schema 库，校验通过后再当业务类型用

`JSON.parse` 在标准库里的返回值是 `any`。这是传染的常见源头：

```ts
function parseJson(text: string): unknown {
  return JSON.parse(text);
}

const data = parseJson('{"id":"1"}');
// data.id; // 报错，必须先收窄
```

`any` 的传染路径包括：

- 属性访问：`anyValue.foo.bar` 的结果仍是 `any`
- 赋值：`any` 可以赋给 `number`，错误被推迟到运行时
- 泛型推断：`identity(anyValue)` 可能把 `T` 推断成 `any`，返回值继续是 `any`
- 数组、Promise、回调参数一路带着 `any` 往下走

一处图省事标了 `any`，后面即使写了精细类型，也可能接住这个 `any` 而不报错。收口办法是把边界改成 `unknown`，在边界做完校验，内部继续用准确类型。类型谓词如果写错，编译器也会相信，所以谓词内部的判断必须真实。

**追问**

- `unknown` 能直接赋给具体类型吗：不能。必须先收窄，或在确认来源可靠时再断言。断言不做运行时检查。
- 第三方回调参数是 `any` 怎么办：在自己的包装函数里立刻收成 `unknown` 或业务类型，避免 `any` 进入业务模块。

## 19. `never` 如何做穷尽检查？

**先答**

`never` 表示不可能出现的值。联合类型的每一支都处理完后，剩下的值就是 `never`。把它传给只接受 `never` 的函数，以后新增成员时，漏处理的那一支会变成具体类型，编译就会报错。`switch` 的 `default` 或 `if` 的最后分支适合放这个检查。

**深入**

```ts
type Status = 'idle' | 'loading' | 'done';

function assertNever(value: never): never {
  throw new Error(`unexpected: ${String(value)}`);
}

function label(status: Status) {
  switch (status) {
    case 'idle':
      return '未开始';
    case 'loading':
      return '加载中';
    case 'done':
      return '完成';
    default:
      return assertNever(status);
  }
}
```

三个 `case` 都写上时，`default` 里的 `status` 是 `never`，可以传给 `assertNever`。如果后来改成 `'idle' | 'loading' | 'done' | 'error'`，却忘了补 `case 'error'`，`default` 里的类型会变成 `'error'`，`'error'` 不能赋给 `never`，编译失败。

穷尽检查对“只做副作用、不写返回值”的 `switch` 尤其有用。这种函数漏掉一支，TypeScript 默认不一定报错。判别联合也一样：

```ts
type Result =
  | { status: 'success'; data: string[] }
  | { status: 'error'; message: string };

function render(result: Result) {
  switch (result.status) {
    case 'success':
      return result.data;
    case 'error':
      return result.message;
    default:
      return assertNever(result);
  }
}
```

`assertNever` 在运行时仍会抛错，用来挡住类型被绕开后的脏数据。只写 `default: break` 起不到检查作用，因为 `break` 不要求参数是 `never`。

如果分支已经把所有情况 `return` 掉，函数末尾写 `return assertNever(value)` 也可以。注意 `never` 出现在联合里会被消掉：`string | never` 等于 `string`。空数组有时被推断成 `never[]`，那是还不知道元素类型，和穷尽检查不是同一件事。

**追问**

- 为什么不直接靠“函数缺少返回值”报错：有返回值的函数漏分支确实常会报错；只执行逻辑的 `switch`、`forEach` 回调漏分支往往不报，所以要显式把剩余值交给 `never`。
- `assertNever` 能改成返回空字符串吗：编译期检查还在，但运行时会吞掉未知状态。面试和工程里更常见的是抛错，让问题尽早暴露。

## 20. `strictNullChecks` 和 `noImplicitAny` 有什么意义？

**先答**

`strictNullChecks` 让 `null` 和 `undefined` 不能随便塞进 `string`、`number`、对象这些类型，逼你处理空值。`noImplicitAny` 在编译器推断不出类型时直接报错，避免悄悄变成 `any`。这两项都在 `strict` 里，是 TypeScript 真正能挡住问题的基础开关。

**深入**

关掉 `strictNullChecks` 时，下面的代码可以通过：

```ts
const n: number = null;
function len(text: string) {
  return text.length;
}
len(null);
```

打开之后，这些赋值和调用都会报错。`Array.prototype.find`、`document.querySelector`、可选属性读取，结果都会带上 `undefined` 或 `null`，必须先判断再使用。空值错误是前端最常见的运行时错误之一，这项检查就是把它们提前到编译期。

`noImplicitAny` 针对“这里本该有类型，但编译器看不出来”的情况。最常见的是参数没写类型：

```ts
function double(x) { // 打开 noImplicitAny 后报错
  return x * 2;
}
```

关掉时，`x` 会隐式变成 `any`，函数体里的错误检查一起消失。打开后，必须补上类型，或让上下文能推断出来。JS 迁 TS 的项目如果一直关着它，很多文件看起来是 `.ts`，检查强度却接近 JavaScript。

两项要一起看。只开空值检查、却留下大量隐式 `any`，`any` 仍能接住 `null`。只禁止隐式 `any`、却允许 `null` 流入所有类型，字段访问照样可能在运行时炸掉。

`strict` 还会打开其他项，例如 `strictFunctionTypes`。迁移老项目时可以分步打开，但新代码和核心请求层应尽早按这两项来写。不要为了让旧报错消失而长期关掉它们。

**追问**

- 打开 `strictNullChecks` 后，可选链 `?.` 还够吗：只够做读取。要把结果交给要求非空的函数，仍需判断、默认值或提前返回。
- `noImplicitAny` 和显式 `any` 有何差别：显式 `any` 是作者有意关掉检查，编译器会放行；隐式 `any` 常常是漏写。前者也要控制范围，后者应直接禁止。

## 21. 什么是声明文件？`declare` 和 `declare module` 做什么？

**先答**

声明文件以 `.d.ts` 结尾，只描述类型，不提供实现，编译后也不会生成业务 JS。`declare` 告诉编译器“这个值、函数、类在运行时存在”，自己不去定义它。`declare module` 用来给没有类型的模块补声明，或给已有模块扩充类型。给第三方 JS 库、静态资源和全局变量补类型时都会用到。

**深入**

```ts
// globals.d.ts
declare const APP_VERSION: string;
declare function report(event: string): void;
```

这些声明对应页面里已经由脚本注入的全局量。TypeScript 只按声明做检查，不会生成 `APP_VERSION` 的赋值。

`declare module` 有几种常见写法。给完全没有类型的包补一份最小声明时，文件应是脚本，也就是顶层不要写 `import` / `export`：

```ts
// legacy-lib.d.ts
declare module 'legacy-lib' {
  export function run(id: string): void;
}
```

静态资源可以按后缀声明：

```ts
declare module '*.svg' {
  const src: string;
  export default src;
}
```

如果文件本身是模块，再写 `declare module 'vue'`，通常是在给已经存在的模块做扩充，也就是模块增强，而不是从零声明一个新模块。给 Vue、Pinia、路由补自定义字段，走的是这条路。

模块文件里要改全局类型，用 `declare global`。声明文件可以被 `tsconfig` 的 `include`、`types`、`typeRoots` 收进来，也可以被三斜线引用。现代项目更常见的是把 `*.d.ts` 放进包含范围，让编译器自动读到。

声明文件写错比没写更危险：类型说有 `run`，运行时却没有，调用处不会在编译期发现。补声明时只写已经确认存在的 API，并尽量跟库版本一起更新。

**追问**

- `.d.ts` 里能写实现吗：不能当业务实现用。普通 `.ts` 编译可以顺带生成 `.d.ts`，供别人引用你的库类型。
- `declare module 'foo'` 找不到模块时先查什么：先看这个文件是不是脚本。模块文件里的同名写法会被当成增强，原模块不存在时就会报找不到。

## 22. `target`、`module`、`lib` 分别管什么？

**先答**

`target` 决定编译后的 JavaScript 语法版本，例如要不要把可选链降级。`module` 决定模块怎么导入导出，例如保留 `import` 还是改成 `require`。`lib` 决定类型检查时能看到哪些内置 API，例如 `Promise`、`Array.prototype.includes`、DOM。三者分工不同：前两个偏产出代码，`lib` 偏类型环境。改 `target` 不会自动帮你加上运行时 polyfill。

**深入**

`target` 面向语法。源码里的 `x?.a`、`class` 字段、`async`，在较低 `target` 下会被改写成旧写法：

```ts
// 源码
console.log(x?.a);
```

`target` 为 `ES5` 时，产出会变成空值判断；`ES2020` 及以上可以原样保留。它不管你的运行环境有没有 `Promise` 实现。

`module` 面向模块格式。同一份 `import { runtime } from './user'`，`module` 为 `ESNext` 时产出仍是 `import`，为 `CommonJS` 时会变成 `require`。它还影响和打包器、Node 解析规则怎么配合。应用代码通常交给 Vite、Webpack 处理模块，`tsc` 更多负责检查；这时 `module` 仍要和项目实际模块系统一致，否则路径和导出检查会对不上。

`lib` 面向内置类型：

- `ES2015` 起才有完整的 `Promise` 值类型
- `DOM` 提供 `window`、`document`、`HTMLElement`
- 缺了对应 `lib`，代码里用 `Promise` 或 `document` 会报找不到名字，或提示只是类型、不能当值用

没写 `lib` 时，TypeScript 会按 `target` 给一套默认库。`target` 是 `ES5` 时，默认库偏旧，`Promise` 当值用就会失败。可以 `target` 保持 `ES5`，同时把 `lib` 设成 `ES2015` 加 `DOM`，让类型认识这些 API；真正的旧浏览器仍要靠 polyfill 或打包配置补运行时能力。

前端应用常见组合是：`target` 按要支持的语法下限来定，`module` 用 `ESNext` 交给打包器，`lib` 包含当前 ECMAScript 和 `DOM`。库项目还要额外考虑 `declaration`，把类型文件交给使用方。

**追问**

- 为什么改了 `target` 线上还报 `Promise` 不存在：`target` 只改语法。旧环境没有 `Promise` 时，需要 polyfill，或提高实际运行环境要求。
- `lib` 写成 `DOM` 就能在 Node 里跑 DOM API 吗：不能。`lib` 只让类型检查认识这些名字，Node 运行时仍然没有 `window`。

## 23. 什么是类型导入 `import type`？

**先答**

`import type` 只导入类型，不导入运行时的值。编译或转译后，这行导入会被删掉。它用来标明“这里只依赖类型”，减少循环依赖里残留的运行时导入，也让只做转译、不做完整类型分析的工具能安全丢掉这行。配套写法还有 `export type` 和内联的 `import { type User }`。

**深入**

```ts
import type { User } from './user';
import { fetchUser, type UserDTO } from './api';

export type { User };
```

`User` 如果只出现在标注位置，运行时并不需要这个绑定。`import type` 把这件事写清楚。`fetchUser` 是值，继续用普通导入。

类型导入有这些实际作用：

- 编译产物里不留下无用导入，避免浏览器或 Node 去加载一个只含类型的模块
- `verbatimModuleSyntax` 打开后，只当类型用的名字必须写成 `import type`，否则报错
- esbuild、swc、Babel 这类工具往往按文件转译，看不出某个导入是不是纯类型。不写 `import type` 时，它们可能把导入原样留下
- 两个模块互相引用类型时，类型导入在产出里消失，能减少一部分循环依赖问题

`tsc` 自己做完整类型检查，即使用普通 `import { User }`，只要 `User` 确实是纯类型，产出里也常常会把它删掉。工程上仍建议显式写 `import type`，因为生产构建不一定走 `tsc` 转译。

注意几处限制：`import type` 进来的名字不能当值用，不能 `new`，不能当函数调用。既当类型又当值的名字，例如 class，要用普通导入。`import type` 也不能写成副作用导入 `import type './setup'`。

**追问**

- `import type` 能解决所有循环依赖吗：只能解决“为了类型而导入”的那一部分。运行时的值如果互相引用，循环还在，要靠拆模块或延迟引用。
- `export type { User }` 和 `export { User }` 怎么选：`User` 只是类型时用前者。这样使用方和转译工具都能看出它不会留下运行时导出。

## 24. `satisfies` 操作符有什么用？

**先答**

`satisfies` 检查一个值是否符合某个类型，同时保留这个值自己推断出来的更具体类型。它适合配置对象、路由表、主题色这类“既要符合约定，又要保住字面量和具体字段”的场景。`as` 会把值改看成目标类型，常常把更窄的信息抹掉。

**深入**

```ts
const palette = {
  red: [255, 0, 0],
  green: '#00ff00',
} satisfies Record<string, string | number[]>;

palette.green.toUpperCase(); // 可以，green 仍是 string
palette.red[0].toFixed(0);   // 可以，red 仍是 number[]
```

如果改成 `as Record<string, string | number[]>`，`palette.green` 会变成 `string | number[]`，再调用 `toUpperCase` 就会报错。`as` 是在告诉编译器“按这个类型看”，推断结果被目标类型替换了。

`satisfies` 不替换推断结果，只做一次兼容性检查。字段写错、类型对不上，照样报错：

```ts
const routes = {
  home: '/',
  user: '/users',
} as const satisfies Record<string, `/${string}`>;

type RoutePath = typeof routes[keyof typeof routes];
// '/' | '/users'
```

`as const` 负责收窄字面量并加上只读，`satisfies` 负责确认每个值都符合路径约定。两者叠用时，常见顺序是先写对象，再 `as const satisfies SomeType`。

它和类型标注也不同。`const palette: Record<string, string | number[]>` 会让每个属性都变成联合类型，键名也只剩 `string`。`satisfies` 之后，`palette.green` 这种具体键还在。

适合用 `satisfies` 的地方：主题、路由、权限表、组件默认配置。需要把值交给一个更宽的 API、并且后续就按宽类型使用时，普通标注更直接。`satisfies` 不做运行时校验，配置如果来自外部 JSON，仍要另外检查。

**追问**

- `satisfies` 之后还能改对象字面量的推断吗：能。它保留的是检查通过后的推断类型，不会把属性收成目标类型里的宽类型。
- 什么时候仍用 `as`：DOM 查询、你已经用运行时判断确认过的收窄、以及确实要主动改看类型的少数场景。配置对象优先 `satisfies` 或普通标注。

## 25. `Partial` 和 `Required` 的局限是什么？

**先答**

`Partial<T>` 把第一层字段都变成可选，`Required<T>` 把第一层可选字段变成必填。它们都是浅层的，嵌套对象不会跟着变。用在联合类型上时，`keyof` 只看公共键，判别联合可能被拆坏。`Partial` 还会让本来必须存在的 `id` 也变成可缺，更新接口通常要再配合 `Omit` 或 `Pick`。

**深入**

标准库实现就是一层映射：

```ts
type Partial<T> = { [P in keyof T]?: T[P] };
type Required<T> = { [P in keyof T]-?: T[P] };
```

浅层限制最常见：

```ts
type User = {
  id: string;
  profile: { city: string; age: number };
};

type UserPatch = Partial<User>;
const patch: UserPatch = { profile: { city: '深圳' } }; // 报错，profile.age 仍必填
```

深层可选要自己写递归映射，或者只把真正会局部更新的那一层拿出来。`Required` 同样只处理第一层，`Required<{ profile?: { city?: string } }>` 之后，`profile` 必须在，但 `city` 仍可选。

联合类型上的限制更容易踩坑。`keyof (A | B)` 得到的是公共键：

```ts
type Shape =
  | { kind: 'a'; a: number }
  | { kind: 'b'; b: string };

type Loose = Partial<Shape>;
// 只剩下公共的 kind，而且变成可选
```

`a` 和 `b` 都不是公共键，映射时会丢掉。结果既不能表达“某一支的局部更新”，也不再是原来的判别联合。联合要分别 `Partial`，或者先收窄再更新。

其他局限：

- `Partial<User>` 让 `id` 也可选，提交更新时可能漏掉主键，常用 `Partial<Omit<User, 'id'>>`
- 默认配置下，可选字段读取会带上 `undefined`；打开 `exactOptionalPropertyTypes` 后，不能再把 `undefined` 赋给只写了 `?` 的字段
- 映射会保留原来的 `readonly`，不会自动去掉只读
- 索引签名对象被 `Partial` 后，键仍然可能缺失，取值更要小心

表单编辑用“主类型 + 明确的 Patch 类型”，比到处套一层 `Partial` 更稳。

**追问**

- 有没有内置的 `DeepPartial`：标准库没有。需要时自己写递归类型，并给函数、数组、日期这些不该继续拆的类型停下来。
- `Required` 之后字段还可能是 `undefined` 吗：对 `{ a?: string }` 或 `{ a?: string | undefined }`，当前标准库的 `-?` 会得到 `string`。如果原类型已经是必填的 `{ a: string | undefined }`，`Required` 不会删掉这个 `undefined`。

## 26. 类型擦除后为什么还要做运行时校验？

**先答**

TypeScript 类型只存在于开发阶段，编译后会被擦掉，运行时仍是 JavaScript。后端返回、本地存储、URL 参数、用户输入、跨窗口消息，进来时都不受类型声明约束。类型断言和泛型参数也不会检查真实数据。所以边界上仍要做运行时校验，确认字段存在、类型正确、枚举值合法。

**深入**

```ts
type User = { id: string; name: string };

async function loadUser(): Promise<User> {
  const res = await fetch('/api/user');
  return res.json() as Promise<User>;
}
```

`as Promise<User>` 只让编译器闭嘴。接口少了 `name`、把 `id` 改成数字、甚至返回了错误页 HTML，这段代码都能通过类型检查。页面读 `user.name.toUpperCase()` 时才失败。

需要校验的入口通常包括：

- `fetch`、axios 拿到的响应
- `JSON.parse`、`localStorage`、`sessionStorage`
- 路由 query、表单、剪贴板
- `postMessage`、WebSocket、微前端通信
- 第三方脚本塞进 `window` 的全局配置

校验可以手写，也可以用 schema：

```ts
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    typeof (value as { id: unknown }).id === 'string' &&
    'name' in value &&
    typeof (value as { name: unknown }).name === 'string'
  );
}
```

更完整的项目会用 zod、valibot 这类库，先把响应收成 `unknown`，校验通过后再进入业务类型。类型可以从 schema 推出来，避免“校验写一套、类型再写一套”。

运行时校验和 TypeScript 是互补关系。类型负责内部流转时的形状一致，校验负责外部数据是否真的符合约定。契约测试、OpenAPI 生成类型，能减少手写偏差，但只要数据来自进程外，就不能只靠生成类型。

**追问**

- 内部函数之间也要层层校验吗：内部已经由类型保证的数据，不必重复校验。校验集中放在边界，内部用收窄后的类型。
- 校验失败怎么处理：请求场景给明确错误和重试，不要把半截对象继续往下传。日志里留下原始数据和接口名，方便对一下是谁改了字段。

## 27. `@ts-expect-error` 和 `@ts-ignore` 有何不同？

**先答**

两者都用来压掉下一行的 TypeScript 报错。`@ts-ignore` 无论那一行有没有错，都会把错误藏起来。`@ts-expect-error` 要求下一行必须真的有错；如果后来类型修好了、这一行已经合法，指令本身会变成“未使用”并报错。临时压制和类型测试优先用 `@ts-expect-error`。日常业务代码里两者都不应成为常规手段。

**深入**

```ts
// @ts-expect-error 这里故意传入错误类型，用来证明检查还在
parseAge('18');

// @ts-ignore
legacyCall(data);
```

差别在“错误消失之后怎么办”。重构后，`parseAge` 如果已经接受字符串，`@ts-expect-error` 会提示指令没用了，作者必须删掉它。`@ts-ignore` 会继续沉默，这行附近即使再出现新的类型错误，也可能被一起盖住。

适用场景很少，而且要写原因：

- 给类型工具写测试，确认某种非法用法确实会失败
- 第三方声明明显过时，升级前先挡住一处，并留下后续修复记录
- 迁移过程中临时跳过已知问题，同时建清单限期清掉

不适合的用法：业务字段对不上就 ignore、用它掩盖 `any`、整份文件顶部到处贴。压制只影响下一行，不会修复真正的类型关系。下一行如果有多个错误，一条指令可能把它们一起吞掉，排查更难。

工程上可以配合 ESLint 限制 `@ts-ignore`，要求改用 `@ts-expect-error`，或者直接禁止两者。代码评审时，看到这类注释应问：为什么类型对不上，什么时候能去掉。

**追问**

- `@ts-expect-error` 能写在行尾吗：指令要作用在下一行代码上，通常单独占一行，写在目标代码正上方。
- 为什么类型测试偏好 `@ts-expect-error`：测试要的就是“这里必须报错”。类型被改宽后测试应该失败，`@ts-ignore` 做不到这一点。

## 28. 如何扩展 Window 类型和环境变量类型？

**先答**

`Window` 用接口声明合并来补字段。环境变量按项目类型扩展：Vite 扩 `ImportMetaEnv`，基于 `process.env` 的项目扩 `NodeJS.ProcessEnv`。扩展文件如果带了 `import` 或 `export`，要用 `declare global` 把声明送回全局。类型补上之后，值在运行时仍可能缺失，启动阶段还要再检查一次。

**深入**

给 `Window` 补全局配置时，脚本声明文件可以直接合并：

```ts
// window.d.ts
interface Window {
  __APP_CONFIG__: {
    apiBase: string;
  };
}
```

`interface Window` 会和 DOM 库里的同名接口合并，之后 `window.__APP_CONFIG__.apiBase` 有类型。如果这份文件里已经有 `import` / `export`，它就成了模块，必须写成：

```ts
export {};

declare global {
  interface Window {
    __APP_CONFIG__: { apiBase: string };
  }
}
```

Vite 项目的环境变量挂在 `import.meta.env` 上：

```ts
// vite-env.d.ts
interface ImportMetaEnv {
  readonly VITE_API_BASE: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

这份文件同样要保持为脚本，或者改用 `declare global`。变量名要带项目要求的前缀，例如 `VITE_`。Create React App 或 Node 侧常见写法是：

```ts
declare namespace NodeJS {
  interface ProcessEnv {
    readonly REACT_APP_API?: string;
  }
}
```

环境变量从宿主注入，类型里几乎都是字符串或 `undefined`。`"3000"` 不会自动变成 `number`，`"true"` 也不会变成布尔值。构建时没配的变量，运行时就是 `undefined`。所以启动时做一次校验，缺了就失败，比让页面带着空 `apiBase` 继续跑更稳。

扩展集中放在少数 `d.ts` 文件里，并纳入 `tsconfig`。不要在业务组件里随手给 `Window` 加字段，否则全局合并很难追踪。

**追问**

- 为什么 `vite-env.d.ts` 里写了接口却不生效：常见原因是文件变成了模块，局部接口没有合并到全局 `ImportMeta`。改成脚本文件，或包进 `declare global`。
- 环境变量类型能代替权限控制吗：不能。前端能读到的变量都会进打包产物，密钥不能放这里。类型只描述“有哪些配置项”。

## 29. 什么是类型拓宽？

**先答**

类型拓宽是推断时把很窄的字面量类型放宽成更一般的类型。`let x = 'idle'` 会推断成 `string`，因为后面还能赋别的字符串。对象属性、数组元素也常被拓宽。判别联合、路由表如果被拓宽，后面的收窄和穷尽检查都会变弱。需要保住字面量时，用 `as const`、类型标注或上下文类型。

**深入**

```ts
let status = 'idle';     // string
const status2 = 'idle';  // 'idle'
```

`let` 允许重新赋值，所以从 `'idle'` 拓宽到 `string`。`const` 不能改绑定，字面量可以留下来。

对象字面量的属性默认可改，所以也会拓宽：

```ts
const result = { status: 'success', data: ['a'] };
// status 推断成 string，不再是 'success'

type Result =
  | { status: 'success'; data: string[] }
  | { status: 'error'; message: string };

// const bad: Result = result; // 报错
```

`result.status` 已经是 `string`，对不上判别联合里的 `'success'`。这是前端里最常见的拓宽问题。改法有三种：

```ts
const result1 = { status: 'success', data: ['a'] } as const;
const result2: Result = { status: 'success', data: ['a'] };
function render(result: Result) {}
render({ status: 'success', data: ['a'] }); // 上下文类型会阻止拓宽
```

数组字面量通常推断成 `string[]`、`number[]`，而不是元组。需要固定长度和各位置类型时，标注元组或加 `as const`。

拓宽本身是合理默认：可变变量如果锁死成字面量，后面赋 `'loading'` 反而会报错。问题出在“这个值其实是一组固定状态之一，却被推断宽了”。看到判别联合突然不匹配、配置对象的键变成 `string`，先检查是不是拓宽。

**追问**

- 函数返回对象字面量为什么也容易拓宽：返回值如果没有上下文类型，属性同样按可改字段推断。给函数写上返回类型，或对返回对象加 `as const`。
- `as const` 和显式标注怎么选：值还要继续推导联合、并且希望只读时用 `as const`。值必须符合已有业务类型时，直接标注更清楚。

## 30. 声明合并是什么？

**先答**

声明合并指同名声明在同一作用域里合成一份类型。最常见的是 `interface` 同名多次声明，后一次的字段会并进去。命名空间可以和函数、类、枚举合并。`type` 别名不能合并，重复声明会报错。扩展第三方类型、补 `Window` 字段时会用到它，全局合并必须集中管理。

**深入**

```ts
interface User {
  id: string;
}

interface User {
  name: string;
}

const user: User = { id: '1', name: 'Lin' };
```

合并后的 `User` 同时有 `id` 和 `name`。这和交叉类型的结果相近，但合并发生在同名接口上，适合“原类型已经导出，我再补一块”的场景。

其他会合并的情况：

- 命名空间和函数同名：函数带上静态属性
- 命名空间和类同名：类带上额外导出
- 同名命名空间：成员合并
- 模块增强：在模块文件里 `declare module 'xxx'`，给已有模块补接口或导出

`type User = { id: string }` 再写一次同名 `type` 会冲突。需要组合时，用交叉类型或新的别名。

接口合并有顺序和冲突规则。同名方法可以形成重载；同名属性类型不一致时会报错。合并是开放的，第三方库导出的接口，使用方也能补字段。Vue 的组件自定义属性、Express 的 `Request`，都依赖这一点。

风险也来自开放。任意文件都能给 `Window` 或某个公共接口加字段，时间一长就不知道是谁加的。全局扩展放到固定的 `d.ts`，并在评审里看这些文件。模块增强还要求增强方本身是模块，脚本文件里的 `declare module` 含义不同，见声明文件那题。

**追问**

- 接口合并和交叉类型怎么选：扩展已有接口、尤其是别人导出的接口，用合并。自己组合两份对象类型、并且不需要开放扩展时，交叉类型更直观。
- 为什么说合并会误伤：同名接口在全局意外并到一起后，多出来的字段会出现在所有使用处。排查时要搜全部同名声明，而不是只看当前文件。

## 31. 手写 `Pick` 或 `ReturnType` 的思路是什么？

**先答**

`Pick` 用映射类型从 `T` 里选出键 `K` 对应的字段，并约束 `K` 必须是 `T` 的键。`ReturnType` 用条件类型判断 `T` 是不是函数，再用 `infer` 抽出返回值。手写时先说清楚输入、约束和失败分支，再写两三行核心类型。面试看的是你是否理解映射、索引访问和 `infer`，不是背标准库原文。

**深入**

`Pick` 的思路：

1. `K` 必须能赋给 `keyof T`，否则会选出不存在的键
2. 遍历 `K` 里的每个键
3. 每个键的值类型用 `T[P]` 取回来

```ts
type MyPick<T, K extends keyof T> = {
  [P in K]: T[P];
};

type User = { id: string; name: string; age: number };
type UserPreview = MyPick<User, 'id' | 'name'>;
```

`[P in K]` 表示新对象只有这些键。`T[P]` 保证 `id` 仍是 `string`。如果去掉 `K extends keyof T`，传入 `'foo'` 时，索引访问会出问题，错误也会更难懂。

`ReturnType` 的思路：

1. 先约束 `T` 是函数，或在条件里判断它是不是函数
2. 用 `infer R` 抓住返回值
3. 不是函数时给出失败结果

```ts
type MyReturnType<T extends (...args: never[]) => unknown> =
  T extends (...args: never[]) => infer R ? R : never;
```

标准库的 `ReturnType` 约束是 `T extends (...args: any) => any`，条件失败分支写的是 `any`。手写时用 `never` 更严，表示“这不是函数，没有返回值可取”。面试时两种都能讲，但要说明失败分支的含义。

同一套路可以推广：

- `Parameters`：把 `infer` 放在参数位置，得到参数元组
- `MyReadonly`：映射时加上 `readonly`
- `MyPartial`：映射时加上 `?`

写完可以用一个小例子验证：对象缺键、传入非函数、联合函数类型，看结果是否符合预期。联合函数的返回值会变成各返回值的联合，这和分布式条件类型有关。

**追问**

- 为什么 `Pick` 不用条件类型：它做的是按键裁剪对象，映射类型更直接。条件类型更适合“是不是某种形状，再抽出内部类型”。
- 手写时 `any` 和 `never` 怎么选：约束里为了兼容各种函数，标准库常用 `any`；自己的失败分支更适合 `never`，避免错误类型继续传染。

## 32. 后端接口变更时前端类型怎么跟？

**先答**

把接口当成合同，类型跟着合同走。优先从 OpenAPI 或共享 schema 生成类型，少手写一份平行定义。字段变更要进持续集成，类型检查失败就不能悄悄合并。前端边界仍做运行时校验，因为生成类型管不到线上实际返回。新增字段、改名、改类型、删字段，处理方式不同，不能一律改成可选或 `any`。

**深入**

比较稳的流程是：

1. 后端更新接口文档或 schema，并标明是否兼容
2. 前端重新生成类型，或按评审更新共享类型
3. 编译，让所有引用旧字段的页面、组件、状态一起报错
4. 边界校验同步更新，避免“类型已经新了，校验还按旧字段放行”
5. 联调时对一下真实响应，确认文档、类型、返回值三者一致

不同变更的跟法：

- 新增可选字段：前端类型补上可选，旧页面可以暂时不读
- 新增必填字段：确认旧接口版本还会不会打到新前端；需要的话做版本号或兼容分支
- 字段改名：先让类型报错，再全局替换。不要留一个 `any` 把旧名字继续读下去
- 类型收窄或放宽：例如 `id` 从 `number` 改成 `string`，所有运算、缓存键、路由参数都要跟着改
- 删除字段：先查引用，再删类型。页面上的兜底文案和空状态一并检查

```ts
type UserDTO = {
  id: string;
  name: string;
  avatarUrl?: string;
};

function parseUser(value: unknown): UserDTO {
  if (typeof value !== 'object' || value === null) {
    throw new Error('invalid user');
  }
  const data = value as Record<string, unknown>;
  if (typeof data.id !== 'string' || typeof data.name !== 'string') {
    throw new Error('invalid user fields');
  }
  if (data.avatarUrl !== undefined && typeof data.avatarUrl !== 'string') {
    throw new Error('invalid avatarUrl');
  }
  return {
    id: data.id,
    name: data.name,
    avatarUrl: data.avatarUrl as string | undefined,
  };
}
```

手写类型时，以接口响应为源头，页面类型用 `Pick`、`Omit` 裁剪，避免列表、详情、表单各维护一份。后端还没改完时，可以用适配层把旧字段映射到新字段，适配层的输入输出都要有类型，不要把转换结果标成 `any`。

只改前端类型、不看真实响应，或者只改页面、不改请求层，都会留下漂移。请求层应集中声明 DTO，页面不要直接 `as` 一份临时类型。

**追问**

- 后端暂时给不出文档怎么办：先按真实响应和现有约定补最小类型，同时把字段校验放进请求层。文档补齐后再生成类型，替换手写版本。
- 兼容期新旧字段同时存在怎么写：类型里把过渡字段标成可选，适配层统一读新字段、必要时回退旧字段。兼容期结束后删掉旧字段，并让类型检查确认没有残留引用。

## 33. 什么是索引签名？

**先答**

索引签名用来描述“键名事先列不全、但值的类型是确定的”对象，例如 `[key: string]: number`。它适合字典、映射表、查询参数这类结构。已知字段可以和索引签名写在一起，但已知字段的类型必须能赋给索引值的类型。按动态键读出来的值，默认仍按索引值类型处理；打开 `noUncheckedIndexedAccess` 后，读取结果会带上 `undefined`。

**深入**

```ts
interface ScoreMap {
  [name: string]: number;
}

const scores: ScoreMap = { Lin: 90, Chen: 86 };
scores.Zhao = 78;
```

这里没有穷举键名，只约定每个值都是 `number`。`Record<string, number>` 表达的是同一类结构。

索引键常见三种：`string`、`number`、`symbol`。JavaScript 对象的键最终会变成字符串或 symbol，所以数字索引常用来描述数组式访问。如果同时写了字符串索引和数字索引，数字索引的值类型必须能赋给字符串索引的值类型：

```ts
interface Ok {
  [key: string]: string;
  [index: number]: string;
}

// interface Bad {
//   [key: string]: string;
//   [index: number]: number; // 报错
// }
```

已知字段和动态键混用时，已知字段是索引类型的子集：

```ts
interface UserDict {
  id: string;
  [key: string]: string;
}

// interface BadUser {
//   count: number;
//   [key: string]: string; // count 对不上 string
// }
```

这会逼着你把“固定字段”和“随便加的字段”拆开。更稳的做法通常是：固定结构单独建类型，动态部分再单独用索引签名，或改成 `Map`。

读取时有两处容易低估风险。默认配置下，`scores.Zhao` 的类型是 `number`，哪怕运行时这个键根本不存在。打开 `noUncheckedIndexedAccess` 后，这类读取会变成 `number | undefined`。另外，如果类型同时有具名字段和索引签名，打开 `noPropertyAccessFromIndexSignature` 后，索引来的字段要用 `obj['extra']`，不能写成 `obj.extra`。

索引签名还会放宽多余属性检查。对象字面量里多出来的字段，只要类型对得上索引值，通常就能通过。`as const` 配出来的固定键对象没有字符串索引，用 `string` 去下标访问会报错，这时应先把键收成 `keyof typeof obj`。

模板字面量也可以做索引键，例如 `` [key: `data-${string}`]: unknown ``，用来约束键名必须带某个前缀。

**追问**

- 为什么不能给普通对象随便用 `string` 下标：这个对象的键是固定的，编译器按已知字段检查。没有索引签名时，`obj[key]` 且 `key` 是 `string`，会报隐式 `any`。
- 字典结构一定要用索引签名吗：键集合稳定时，用联合字面量做 `Record` 更严。键是运行时才知道、并且经常增删时，`Map` 往往比对象索引更合适。

## 34. 元组类型适合什么？

**先答**

元组是长度固定、每个位置类型也可以不同的数组类型，例如 `[string, number]`。它适合坐标、键值对、函数返回的一组固定结果，以及 React 里 `useState` 这种“按下标约定含义”的返回值。普通数组只约束元素类型，不约束长度和各位置的具体类型。

**深入**

```ts
type Point = [x: number, y: number];
type Entry = [key: string, value: number];

function splitPoint(input: string): [number, number] {
  const [x, y] = input.split(',').map(Number);
  return [x ?? 0, y ?? 0];
}
```

标签名只方便阅读，不改变类型兼容关系。`[x: number, y: number]` 和 `[number, number]` 可以互相赋值。

元组和数组的差别主要在长度和位置：

```ts
type Pair = [number, number];

const a: Pair = [1, 2];
// const b: Pair = [1, 2, 3]; // 报错，多了一个元素
// const c: Pair = [1];       // 报错，少了一个元素
// const d: Pair = [1, 2] as number[]; // 报错，数组长度不确定
```

可选元素写成 `[string, number?]`，长度可以是 1 或 2。剩余元素写成 `[string, ...number[]]`，表示第一个必须是字符串，后面是任意个数字。只读元组写成 `readonly [string, number]`，解构后也不能再改这些位置。

`as const` 会把数组字面量收成只读元组：

```ts
const pair = [1, 'a'] as const;
// readonly [1, 'a']
```

这在“从常量推导联合类型”时很常见。普通 `const pair = [1, 'a']` 会推断成 `(string | number)[]`，位置信息丢了。

元组在运行时仍是数组，没有额外结构。越界访问、`push` 改长度，类型只能管一部分。给函数返回多个值时，元组比“返回一个临时对象”更轻；字段一多、含义不再靠位置就能看懂时，改回对象更清楚。

可变元组可以赋给只读元组，反过来不行。把元组传给期望普通数组的函数时，元素类型要兼容，长度信息通常会丢掉。

**追问**

- 为什么 `useState` 的返回值要按下标取：它约定第 0 项是状态、第 1 项是更新函数。写成元组后，解构 `const [count, setCount] = useState(0)` 才能分别拿到正确类型。
- 元组能不能当普通数组用：能传给只读或元素类型兼容的数组参数。对方如果要 `push`，就不该接收只读元组，可变元组也会丢掉“长度固定”这层保证。

## 35. 什么是函数重载？

**先答**

函数重载是给同一个函数写多组调用签名，让不同参数对应不同返回类型。调用方只能看到这些重载签名，实现体另外写一份，并且必须兼容所有重载。它适合“入参形态不同，返回值也跟着变”的 API。参数只是联合、返回值不变时，直接写联合类型通常更简单。

**深入**

```ts
function parse(input: string): number;
function parse(input: number): string;
function parse(input: string | number): string | number {
  return typeof input === 'string' ? Number(input) : String(input);
}

const n = parse('12'); // number
const s = parse(12);   // string
```

上面两行是对外可见的重载，第三行是实现签名。实现签名不进入调用匹配。有人调用 `parse(true)` 会失败，因为没有任何一条重载接得住。

实现签名要比所有重载更宽，内部才能同时处理这些分支。如果某条重载的返回值和实现冲突，编译器会直接报错：

```ts
function fmt(x: string): string;
function fmt(x: number): number;
// function fmt(x: string | number): string {
//   return String(x);
// } // 第二条重载要求返回 number，实现却只保证 string
```

重载按从上到下匹配，更具体的签名放前面。两条签名如果互相包含，后面那条可能永远匹配不到。

和联合参数相比：

```ts
function wrap(x: string | number): string | number {
  return x;
}
```

这种写法实现简单，但 `wrap('a')` 的返回值仍是 `string | number`。只有调用方确实需要“传入这种参数就得到那种结果”时，重载才划算。

类方法、接口里的调用签名也可以重载。箭头函数本身不好直接写多重载，常见做法是先声明重载函数，或把重载写在类型上再赋给实现。

重载容易写多。分支只是内部处理不同、对外返回类型相同，用联合类型、可选参数或对象参数就够了。重载也不会做运行时分发，真正走哪条逻辑仍由实现里的判断决定。

**追问**

- 为什么调用方看不到实现签名：实现签名往往是各重载的合并，放出去会让返回类型变宽，重载就失去意义。
- `ReturnType` 取重载函数会得到什么：它按最后一条重载签名计算。需要完整调用关系时，应直接使用这个函数类型，或自己按参数做条件类型。

## 36. 类型守卫函数怎么写？

**先答**

类型守卫函数返回布尔值，并把返回类型写成 `value is Type`。调用后，判断为真的分支里，这个值就会收窄成 `Type`。复杂校验适合收口到这类函数里，避免各处重复写判断。谓词一旦写错，编译器仍会相信它，所以函数内部的运行时检查必须真的能区分目标类型。

**深入**

```ts
function isUser(value: unknown): value is { id: string; name: string } {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'name' in value &&
    typeof value.id === 'string' &&
    typeof value.name === 'string'
  );
}

function render(value: unknown) {
  if (isUser(value)) {
    return value.name;
  }
  return 'unknown';
}
```

`value is { id: string; name: string }` 告诉编译器：返回 `true` 时，把 `value` 看成这个对象类型。外部数据只判断 `'id' in value` 不够，字段类型还要继续核对。

数组过滤是另一个常见用法：

```ts
const mixed: Array<string | number> = ['a', 1, 'b'];
const texts = mixed.filter((item): item is string => typeof item === 'string');
// texts: string[]
```

TypeScript 5.5 起，简单回调有时能自动推断出类型谓词。判断逻辑一复杂，推断就容易失败，对外暴露的守卫仍应手写谓词。

类方法里也可以写 `this is Cat`，用来在 `if (animal.isCat())` 之后收窄实例类型。参数位置的谓词更常见，`this` 谓词主要用于判别子类。

守卫函数适合这些入口：`JSON.parse` 之后、`localStorage` 读出的字符串、消息事件的 `data`、路由参数拼出来的对象。能用判别联合和字面量字段解决的，优先用字段判断，谓词留给结构不稳定的外部值。

谓词的常见问题：

- 只检查了字段在不在，没检查字段类型
- 把 `any` 传进来，判断形同虚设
- 为了省事在谓词里先 `as` 成目标类型，再随便返回 `true`

**追问**

- 类型守卫和 `as` 怎么选：守卫会在运行时看真实值，断言只改编译器的看法。边界数据用守卫。
- 守卫返回 `false` 时另一侧会怎样：联合类型里，另一侧通常收成排除该类型后的剩余成员。原类型是 `unknown` 时，`false` 分支仍是 `unknown`。

## 37. `in` 操作符如何收窄类型？

**先答**

`'key' in obj` 用来判断对象上有没有某个属性，TypeScript 会据此收窄联合类型。它适合区分“一个有 `swim`、一个有 `fly`”这种形状不同的对象。判断前，值需要先被确认成对象；`unknown` 不能直接用 `in`。属性存在只说明键在，不说明值的类型已经正确。

**深入**

```ts
type Fish = { swim: () => void };
type Bird = { fly: () => void };

function move(animal: Fish | Bird) {
  if ('swim' in animal) {
    animal.swim();
  } else {
    animal.fly();
  }
}
```

进入 `'swim' in animal` 之后，`animal` 被收成 `Fish`。这种写法不依赖共同的判别字段，适合临时拼起来的联合，或第三方类型没有统一 `kind` 的情况。

使用前要先排除非对象：

```ts
function readId(value: unknown) {
  if (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    typeof value.id === 'string'
  ) {
    return value.id;
  }
  return undefined;
}
```

`unknown` 上直接写 `'id' in value` 会报错。`typeof null === 'object'`，所以还要显式排除 `null`。

可选属性会让 `in` 变钝。两边都可能带同一个可选键时，`'a' in x` 往往拆不开这组联合，因为属性缺失和属性值为 `undefined` 在运行时也不完全一样。判别联合更稳的做法仍是判断共同的字面量字段，例如 `status === 'success'`。

运行时的 `in` 会顺着原型链找，`'toString' in {}` 为真。类型收窄按声明的属性来，不会把原型上的方法自动变成业务字段。私有字段要用 `#field in obj` 这种品牌检查，和普通 `'field' in obj` 不是同一件事。

`in` 之后读到的值仍可能偏宽。`'id' in value` 之后，`value.id` 常常是未知形状上的属性，外部数据还要再做 `typeof` 判断，或交给类型守卫函数。

**追问**

- `in` 和 `obj.key !== undefined` 有何差别：前者问键在不在，后者问读出来的值。键存在但值就是 `undefined` 时，两种判断结果不同。
- 为什么有了判别联合还要讲 `in`：判别字段不存在时，只能靠形状差异收窄。业务状态优先设计判别字段，`in` 留给这类对象形状判断。

## 38. 什么是类型谓词和断言函数？

**先答**

类型谓词写成 `value is Type`，函数返回布尔值，由调用方用 `if` 决定走哪条分支。断言函数写成 `asserts value is Type`，检查失败时抛错，成功返回后，后面的代码直接按收窄后的类型使用。配置启动、接口入口、环境变量检查，适合失败即中断的断言函数。可以恢复、可以给默认值的场景，用谓词更合适。

**深入**

谓词把“判断”和“收窄”绑在一起：

```ts
function isString(value: unknown): value is string {
  return typeof value === 'string';
}
```

断言函数把“失败处理”也收进去：

```ts
function assertIsString(value: unknown): asserts value is string {
  if (typeof value !== 'string') {
    throw new Error('expected string');
  }
}

function print(value: unknown) {
  assertIsString(value);
  console.log(value.toUpperCase());
}
```

调用 `assertIsString(value)` 之后，`value` 已经是 `string`，不必再包一层 `if`。还有一种只断言条件成立的写法：`asserts condition`，适合 `assert(user != null)` 这种“后面当它有值”的检查。

断言签名必须显式写出来。下面这种箭头函数如果没标注类型，调用后不会收窄：

```ts
const assertIsString = (value: unknown): asserts value is string => {
  if (typeof value !== 'string') throw new Error('expected string');
};
```

变量、参数都要带上这个函数类型，编译器才知道这是断言函数。普通函数如果只是内部抛错、返回类型仍是 `void` 或推断结果，调用后类型保持不变。

两者都依赖实现正确。断言函数里如果失败了却没抛错，后面的代码会按错误类型继续跑。谓词写宽了，错误会从 `if` 为真的分支漏进去。边界上宁可多检查字段，也不要在断言里直接 `as`。

选择时看失败后流程怎么走：表单校验失败要提示用户，用谓词；应用缺了必要配置就不能继续启动，用断言函数。

**追问**

- 断言函数能不能返回 `boolean`：签名要求返回类型是 `asserts ...`，成功路径就是正常返回。需要把失败信息交给调用方处理时，改用谓词。
- 为什么有的断言调用后类型没变：常见原因是函数没写显式断言签名，或断言函数被赋给了一个没有该签名的变量。先把类型标注补全。

## 39. `void` 和 `undefined` 在函数返回值里有何不同？

**先答**

返回类型写成 `void`，意思是调用方不该使用这个返回值。写成 `undefined`，意思是函数确实要返回 `undefined`。带 `void` 标注的函数实现里，不能随便 `return 1`；但把“实际会返回其他值的函数”赋给 `() => void` 时，TypeScript 是允许的，这是为了兼容常见回调。事件处理、`forEach` 这类 API 的回调参数通常写成返回 `void`。

**深入**

先看带标注的函数实现：

```ts
function log(message: string): void {
  console.log(message);
}

function bad(): void {
  // return 1; // 报错
}
```

实现一旦写了 `: void`，就不能返回一个有具体用途的值。`return;` 或 `return undefined;` 可以。

再看函数类型赋值：

```ts
const nums = [1, 2, 3];
nums.forEach((n) => n.toFixed(0));

const cb: () => void = () => 1; // 可以
```

`forEach` 的回调类型是返回 `void`。箭头函数 `n => n.toFixed(0)` 实际返回字符串，但仍能传进去，因为 `forEach` 本来就会忽略回调返回值。如果这里严格要求回调必须返回 `undefined`，大量现有回调都会报错。

`undefined` 更严：

```ts
const needUndef: () => undefined = () => 1; // 报错
```

目标类型要求返回 `undefined` 时，实现必须真的给出 `undefined`。

`void` 这个词还出现在表达式里：`void 0` 的结果是 `undefined`。它和返回类型里的 `void` 不是同一层意思。`strictNullChecks` 打开后，`undefined` 是独立类型；`void` 仍然表示“返回值可忽略”。

实践上：

- 自己声明、并且调用方可能误用返回值的函数，写清 `void` 或具体返回类型
- 回调参数跟现有 DOM、数组方法保持一致，用 `void`
- 需要区分“没返回”和“返回了空值”时，用 `undefined` 或显式联合类型

`void` 表示调用方忽略返回值。运行时这个函数仍可能送出一个值，类型约定的是调用方别去用它。

**追问**

- 为什么 `(): void => { return 1 }` 报错，`() => void` 却能接住 `() => 1`：前者是在检查这个函数自己的实现；后者是在检查“调用方会忽略返回值”的函数类型兼容。
- 回调里写了 `async` 却标成 `void` 可以吗：可以赋值，因为返回的 Promise 也会被忽略。调用方如果需要等待或捕获失败，就不该把这个回调只定义成 `void`。

## 40. `strictFunctionTypes` 关注什么？

**先答**

`strictFunctionTypes` 让函数类型的参数按更严格的方向检查：能处理更宽参数的函数，可以拿去当作处理更窄参数的函数；反过来不行。它是 `strict` 的一部分，用来拦住“回调实际接收的类型比调用方传入的更窄”这类不安全赋值。方法写法的参数仍然按双向兼容处理，这是为了照顾一部分历史 API。

**深入**

```ts
type Animal = { name: string };
type Dog = Animal & { bark: () => void };

type AnimalHandler = (animal: Animal) => void;
type DogHandler = (dog: Dog) => void;

const handleAnimal: AnimalHandler = (animal) => {
  console.log(animal.name);
};
const handleDog: DogHandler = (dog) => {
  dog.bark();
};

const asDogHandler: DogHandler = handleAnimal; // 可以
// const asAnimalHandler: AnimalHandler = handleDog; // 报错
```

`DogHandler` 被调用时只会传入 `Dog`。`handleAnimal` 只读取 `name`，接收 `Dog` 没有问题。反过来，把 `handleDog` 当成 `AnimalHandler`，调用方可能传入一只普通动物，函数内部却去调用 `bark`，运行时会炸。

这项检查针对的是函数类型，例如 `(x: T) => R`，以及写成函数属性的成员。接口里的方法写法仍然更松：

```ts
interface Comparer {
  compare(a: Animal, b: Animal): number;
}

const comparer: Comparer = {
  compare(a: Dog, b: Dog) {
    return a.name.length - b.name.length;
  },
};
```

方法参数在 TypeScript 里保持双向兼容，所以上面这段在 `strictFunctionTypes` 打开时仍可能通过。同样的逻辑如果改成 `compare: (a: Animal, b: Animal) => number`，不安全赋值就会被拦住。

关掉这项检查后，函数参数也会退回更松的比较，`AnimalHandler = handleDog` 这类赋值可能不再报错。新项目应保持 `strict` 打开。

返回值方向和参数相反：返回更具体的值通常可以，返回更宽的值不行。参数个数则是另一条规则：回调少接几个参数通常可以，这和 `strictFunctionTypes` 不是同一件事。

**追问**

- 为什么方法参数不一起收严：不少内置接口按方法声明，历史代码和 DOM 类型依赖这种更松的兼容。自己写新 API 时，需要更严检查就改成函数属性。
- 这项检查能替代运行时校验吗：不能。它只保证函数类型赋值方向更安全，传入的数据形状仍要在边界上确认。

## 41. `declare` 关键字做什么？

**先答**

`declare` 用来告诉 TypeScript：这个变量、函数、类或模块在运行时已经存在，这里只补类型，不生成实现。页面被宿主注入的全局量、没有类型的第三方脚本、构建时替换的常量，都靠它描述。声明写错时，编译器会按一份假合同放行，所以只声明已经确认存在的名字。

**深入**

```ts
declare const APP_VERSION: string;
declare function report(event: string): void;

console.log(APP_VERSION);
report('boot');
```

这两行不会产出 `APP_VERSION` 或 `report` 的实现。真正的值要由 HTML 脚本、宿主容器或打包替换来提供。

`.d.ts` 里的顶层声明本身就是环境声明，很多时候可以省略 `declare`。普通 `.ts` 文件里如果要描述外部全局量，需要写上 `declare`，或者把声明放到单独的声明文件中。

常见写法还有：

```ts
declare module 'legacy-lib' {
  export function run(id: string): void;
}

declare global {
  interface Window {
    __APP_CONFIG__: { apiBase: string };
  }
}
```

脚本文件里的 `declare module 'legacy-lib'` 是在给一个原本没有类型的模块补声明。已经是模块的文件里再写同名 `declare module`，通常是在给现有模块做扩充。给 `Window` 补字段时，模块文件要用 `declare global`。

类里也可以写 `declare` 字段：

```ts
class User {
  declare id: string;
  name = 'Lin';
}
```

`declare id` 只占类型位置，编译后不会生成 `id` 的类字段初始化。它适合字段由父类、装饰器或外部逻辑注入，又要避免 `useDefineForClassFields` 把字段先写成 `undefined` 的情况。

`declare` 解决的是“编译器看不见这个值”。它不会帮你检查运行时是否真的注入成功。启动阶段仍要判断全局配置在不在、字段类型对不对。用 `declare` 把缺失模块临时标成 `any`，等于把问题推到运行时。

**追问**

- `declare` 和普通类型标注有何不同：普通标注描述的是当前文件里真实存在的值。`declare` 描述的是由外部环境提供的值，本文件不负责创建它。
- 声明文件里的类型能当运行时校验吗：不能。它只影响开发阶段检查，页面上的实际对象仍可能缺失或类型不符。

## 42. 三斜线指令还有必要吗？

**先答**

三斜线指令是写在文件顶部的特殊注释，用来声明对其他声明文件、类型包或内置库的依赖。现代应用代码主要靠 `import`、`tsconfig` 的 `include`、`types`、`lib` 管理依赖，新业务文件里很少再手写它。它仍然会出现在 `env.d.ts`、手写声明文件，以及少量需要显式引入 `vite/client` 这类类型的地方。看到旧代码时要能读懂，新模块优先用模块导入。

**深入**

常见的几种写法：

```ts
/// <reference path="./legacy-global.d.ts" />
/// <reference types="vite/client" />
/// <reference lib="dom" />
```

- `path`：引用某一个具体的声明文件
- `types`：引用某个类型包，效果接近把包装进 `compilerOptions.types`
- `lib`：给当前编译引入某一份内置库类型

这些指令要放在文件最前面，前面只能有注释和空白。它们不产生运行时代码。

现代项目里，类型依赖更常见的落点是配置：

```json
{
  "compilerOptions": {
    "lib": ["ES2020", "DOM"],
    "types": ["vite/client"]
  },
  "include": ["src", "env.d.ts"]
}
```

`include` 扫到的 `.d.ts` 会自动生效。Vite 项目也常在 `src/vite-env.d.ts` 里留一行 `/// <reference types="vite/client" />`，用来带上 `ImportMeta`、静态资源模块这些类型。这是工具链模板留下的写法，属于声明入口，业务组件里不必到处复制。

还可能见到 `amd-module`、`amd-dependency` 这类旧指令，面向过时的模块加载方式，新代码不用。

手写多文件全局声明、又没有走模块系统时，`path` 引用仍能把几份 `d.ts` 串起来。一旦项目已经全面模块化，优先用 `import` 和 `tsconfig`，依赖关系也更好查。三斜线不会替代模块解析，路径写错时，相关全局类型会表现为“突然找不到名字”。

**追问**

- 业务文件里还要写 `reference types` 吗：通常不用。把类型包放进 `tsconfig` 或一份统一的 `env.d.ts`，避免每个文件自己声明一遍。
- 三斜线和 `import type` 怎么分工：模块之间的类型依赖用 `import type`。给全局环境、工具链客户端类型补入口时，才考虑三斜线或 `compilerOptions.types`。

## 43. `tsconfig` 里 `paths` 做什么？

**先答**

`paths` 用来配置模块路径别名，让 TypeScript 把 `@/utils` 解析到项目里的真实文件。编辑器和 `tsc` 会按这份映射做模块解析。打包器和 Node 的运行时解析仍看各自配置，不会自动读取 `tsconfig`。别名必须和 Vite、Webpack、Jest 等工具里的配置保持一致，否则会出现类型通过、运行找不到模块。`tsc` 产出的 JS 里通常仍保留原来的别名字符串。

**深入**

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"]
    }
  }
}
```

```ts
import { formatDate } from '@/utils/date';
```

`*` 是通配符。`@/utils/date` 会按映射去找 `src/utils/date`。一个别名也可以写多个候选路径，编译器按顺序尝试。

`baseUrl` 是非相对模块名的解析起点。较新的 TypeScript 里，只配 `paths` 时，映射目标会相对 `tsconfig` 所在目录解析；团队里仍常见两者一起写，避免不同工具对起点理解不一致。

最容易踩的坑是“只改了一边”：

- `tsconfig` 配了 `@`，Vite 没配，页面运行时报无法解析模块
- 打包器配了别名，`tsconfig` 没配，编辑器和 `tsc --noEmit` 报找不到模块
- 单测环境用另一套解析规则，应用能跑、测试失败

`tsc` 编译时用 `paths` 找到源文件做检查，但默认不会把 `@/utils/date` 改写成相对路径。下面这种产出很常见：

```js
import { formatDate } from '@/utils/date';
```

如果运行环境不认识这个别名，就要靠打包器解析，或在产出后再做路径改写。应用项目通常让 Vite、Webpack 消化别名，`tsc` 只负责 `noEmit` 检查。

别名适合缩短深层相对路径，例如 `../../../../components/Button`。目录层级不深时，相对路径更直观，也不用维护两套映射。别名规则保持少而稳定，业务里到处发明短前缀，排查成本会上升。

**追问**

- 为什么改了 `paths` 编辑器还不跳转：常见原因是改错了那份 `tsconfig`、文件没被 `include` 进去，或编辑器仍指向旧的配置。先确认当前文件属于哪一个项目配置。
- `paths` 能代替包名导入吗：项目内模块可以用别名。第三方库仍按包名从 `node_modules` 解析，不要把外部依赖也硬映射进 `paths`，除非你在做明确的替换。

## 44. `isolatedModules` 有什么影响？

**先答**

`isolatedModules` 要求每个文件都能在缺少其他文件类型信息的情况下单独转译。Babel、swc、esbuild 这类工具通常按文件处理，看不出某个导出到底是类型还是值，所以这项检查能提前暴露它们处理不了的写法。开启后，纯类型的再导出要写成 `export type`。环境声明里的 `const enum` 会直接报错，普通跨文件 `const enum` 也无法按单文件规则安全内联。Vite 一类项目里应打开它，让类型检查和实际转译规则对齐。

**深入**

单文件转译工具只能看见当前文件的语法。下面这种再导出，`tsc` 能根据类型信息把 `User` 擦掉，单文件工具却可能原样留下：

```ts
export { User } from './types';
```

打开 `isolatedModules` 后，这里会要求改成：

```ts
export type { User } from './types';
```

`User` 如果既是类型又是值，例如 `class`，继续用普通导出。

`const enum` 的限制更具体。普通跨文件 `const enum` 在 `tsc` 完整编译时可以内联成数字或字符串；`isolatedModules` 下，单文件转译做不到这层内联。环境声明里的 `declare const enum` 在这项打开时会直接报错，不能访问。业务里的固定常量，更稳的是普通对象加 `as const`，或普通 `enum`。

这项检查还会推动你把类型导入写清楚。它和 `verbatimModuleSyntax` 目标接近：都是让“哪些导入导出在运行时还在”变得明确。`isolatedModules` 管的是单文件转译能否安全进行；后者进一步要求类型导入必须写成 `import type`。

它不表示类型检查也按文件孤立进行。`tsc` 打开 `isolatedModules` 后，跨文件的类型关系仍会检查，只是额外禁止那些依赖全量类型信息才能正确转译的写法。

常见落地方式：

- 应用用 Vite / esbuild / swc 转译，`tsconfig` 打开 `isolatedModules`
- 类型问题另跑 `tsc --noEmit`
- 导出类型时显式使用 `export type`、`import type`

如果项目只靠 `tsc` 产出代码，这项不是必须，但提前打开能减少以后换转译器时的集中报错。

**追问**

- 打开后为什么有的 `export { Foo }` 突然失败：`Foo` 只存在于类型空间，单文件转译无法确认这一点。改成 `export type { Foo }` 即可。
- `isolatedModules` 打开后还要跑 `tsc` 吗：要。转译工具通常不做完整类型检查，类型错误仍要靠 `tsc --noEmit` 或编辑器里的语言服务拦住。

## 45. `verbatimModuleSyntax` 或 `importsNotUsedAsValues` 关注什么？

**先答**

这两项都在管一件事：类型导入和值导入要分开写清楚，避免转译后留下本不该存在的运行时引用。只拿来标注的名字写成 `import type`，编译后这行会被删掉；真正要调用、要实例化的名字才用普通导入。`importsNotUsedAsValues` 是旧选项，当前 TypeScript 已移除，新项目用 `verbatimModuleSyntax`。打开后，把类型当值导入会直接报错。

**深入**

```ts
import type { User } from './user';
import { fetchUser, type UserDTO } from './api';

export type { User };
```

`User`、`UserDTO` 只出现在类型位置。`fetchUser` 会在运行时调用，所以留在普通导入里。

旧选项 `importsNotUsedAsValues` 有三种取值：`remove` 删掉只用于类型的导入，`preserve` 把它们留下来，`error` 则要求这类导入必须写成类型导入。它常和 `preserveValueImports` 一起出现。这两项在现行 TypeScript 里已经移除，配置文件里继续写会直接报选项无效，并提示改用 `verbatimModuleSyntax`。

`verbatimModuleSyntax` 更直接：

- 没加 `type` 的导入导出，按运行时语法原样保留
- 只作为类型使用的名字，必须写成 `import type` 或 `export type`
- 类型导入在产出里删除，值导入不会被悄悄擦掉

```ts
import { User } from './user';
type Id = User['id'];
```

打开 `verbatimModuleSyntax` 后，上面这种写法会报错，因为 `User` 是类型，却用了值导入。改成 `import type { User }` 即可。

这件事和构建链路有关。`tsc` 自己做完整分析，有时能判断某个普通导入其实只用于类型，并在产出里删掉它。esbuild、swc、Babel 往往按文件转译，缺少这层信息，可能把类型导入留到浏览器或 Node 里，造成多余加载，甚至因为模块没有对应运行时导出而失败。把类型导入写明白，转译工具才能稳定删掉它们。

`import type` 进来的名字不能当值用，不能 `new`，也不能调用。`class` 这种既是类型又是值的名字，继续用普通导入。副作用导入 `import './setup'` 本来就是为了运行时执行，不要写成类型导入。

和 `isolatedModules` 一起开时，单文件转译和类型导入规则会对齐。应用项目如果生产构建不走 `tsc` 转译，建议打开 `verbatimModuleSyntax`，让错误出现在开发阶段。

**追问**

- 为什么普通 `import { User }` 以前好像也能编译过：`tsc` 可能在产出阶段把它擦掉。换到单文件转译后，这行可能被留下来，所以现在要求显式写成 `import type`。
- 类型导入能解决循环依赖吗：只能去掉“为了类型而互相引用”的那部分运行时边。值之间如果仍互相引用，循环还在，需要拆模块。

## 46. `const` 断言和 `satisfies` 怎么选？

**先答**

`as const` 把值收成最窄的字面量类型，并加上只读，适合要从常量推导联合类型、又希望键和值都保持精确的场景。`satisfies` 检查这个值是否符合某个类型，同时保留它自己推断出来的更具体类型，适合配置对象既要对上约定、又不能被宽类型抹掉细节。两者经常叠用：先保证字面量精度，再检查结构。只想确认“这份配置合法”时用 `satisfies`；只想锁住字面量时用 `as const`。

**深入**

```ts
const status = 'idle' as const;
// 'idle'

const routes = {
  home: '/',
  user: '/users',
} as const;
// home 是 '/'，对象只读
```

`as const` 会阻止拓宽。没有它时，对象属性里的 `'/'` 常被推断成 `string`，后面再拿去匹配路由联合就会变松。

`satisfies` 做的是符合性检查：

```ts
const palette = {
  red: [255, 0, 0],
  green: '#00ff00',
} satisfies Record<string, string | number[]>;

palette.green.toUpperCase();
palette.red[0].toFixed(0);
```

`green` 仍是 `string`，`red` 仍是 `number[]`。如果改成 `as Record<string, string | number[]>`，每个属性都会变成 `string | number[]`，后面调用具体方法就会报错。如果改成类型标注 `const palette: Record<string, string | number[]>`，键名也会放宽成 `string`。

两者叠用时，顺序要写成字面量在前：

```ts
const routes = {
  home: '/',
  user: '/users',
} as const satisfies Record<string, `/${string}`>;

type RoutePath = (typeof routes)[keyof typeof routes];
// '/' | '/users'
```

`as const` 只能直接跟在字面量后面。先写 `satisfies` 再写 `as const` 会报错，因为 `satisfies` 的结果已经不是原始字面量。

怎么选可以按目标来：

- 要推导 `'idle' | 'loading'` 这种联合：`as const`
- 要检查配置字段在不在、值类型对不对，同时还要保住每个键的具体类型：`satisfies`
- 既要字面量，又要符合路径、权限这类约定：`as const satisfies SomeType`
- 值接下来就要按某个宽类型传给别的函数：直接标注这个宽类型更清楚

`as const` 和 `satisfies` 都只影响编译检查。运行时对象仍可改，外部 JSON 也不会因为写了它们就自动合法。

**追问**

- 什么时候还用普通类型标注：调用方和后续代码都应按那个宽类型来用时，直接标注最直观。配置表还要继续用具体键名推导时，`satisfies` 更合适。
- `as const` 之后为什么还要 `satisfies`：`as const` 只收窄当前这个值，不会检查它是否缺了必填键、路径是否以 `/` 开头。约定检查交给 `satisfies`。

## 47. 什么是模板字面量类型？

**先答**

模板字面量类型用反引号和 `${}` 在类型层拼接字符串，例如 `` `on${string}` ``、`` `/${string}` ``。它能约束事件名、路由、CSS 变量、带前缀的键名。参与拼接的如果是联合类型，结果会展开成各种组合。它只存在于类型检查阶段，运行时仍要自己拼字符串或做校验。

**深入**

```ts
type EventName = `on${Capitalize<'click' | 'focus'>}`;
// 'onClick' | 'onFocus'

type RoutePath = `/${string}`;
type CssVar = `--${string}`;
```

`EventName` 只能是 `'onClick'` 或 `'onFocus'`。写成 `'onclick'` 会对不上。`RoutePath` 要求字符串以 `/` 开头，适合和 `satisfies` 一起检查路由表。

联合类型会分配展开：

```ts
type Side = 'top' | 'bottom';
type Align = 'start' | 'end';
type Placement = `${Side}-${Align}`;
// 'top-start' | 'top-end' | 'bottom-start' | 'bottom-end'
```

组合数量是各联合成员数的乘积。两边都很大时，类型会膨胀，编辑器变慢，也容易撞上编译器的联合规模限制。能收成有限字面量就收成有限字面量，不要把两个很宽的 `string` 随意交叉相乘。

模板字面量还能配合 `infer` 拆字符串：

```ts
type GetEvent<T> = T extends `on${infer E}` ? Uncapitalize<E> : never;
type Ev = GetEvent<'onClick' | 'onFocus'>;
// 'click' | 'focus'
```

这在“从已有事件名反推业务事件”时有用。日常业务优先用现成联合类型，不必到处手写推断。

索引签名也可以用模板字面量当键，约束对象只能出现带前缀的动态字段。和字符串工具类型一起用时，先想清楚运行时真实字符串长什么样，再决定类型要卡多严。卡得过严，合法的动态值会频繁报错；卡得过松，拼写错误又进不来。

**追问**

- `` `on${string}` `` 和 `string` 有何差别：前者至少能保证前缀，后者任何字符串都能过。需要限制事件命名时用模板字面量。
- 模板字面量能校验接口返回的字符串吗：类型擦除后不能。它只能检查代码里写出来的字面量和已收窄的类型，接口数据仍要运行时判断。

## 48. 内置字符串工具类型有哪些？

**先答**

内置的字符串工具类型有四个：`Uppercase`、`Lowercase`、`Capitalize`、`Uncapitalize`。它们把字符串字面量转成大写、小写、首字母大写或首字母小写，常和模板字面量一起拼事件名、方法名。这些转换只发生在类型层，不会改运行时字符串。传入普通 `string` 时，结果仍是对应的宽字符串类型。

**深入**

```ts
type A = Uppercase<'click'>;       // 'CLICK'
type B = Lowercase<'CLICK'>;       // 'click'
type C = Capitalize<'click'>;      // 'Click'
type D = Uncapitalize<'Click'>;    // 'click'
```

联合类型会分别转换：

```ts
type Keys = 'id' | 'name';
type Getters = `get${Capitalize<Keys>}`;
// 'getId' | 'getName'
```

这是前端里最常见的用法：已有字段名，类型层生成对应的 getter、事件处理名或常量名，避免手写两份还对不齐。

四个工具的分工很清楚：

- `Uppercase<S>`：全部变成大写
- `Lowercase<S>`：全部变成小写
- `Capitalize<S>`：只把第一个字符变成大写
- `Uncapitalize<S>`：只把第一个字符变成小写

它们约束 `S extends string`。对 `'click' | 'focus'` 会得到 `'Click' | 'Focus'`。对 `string` 只能得到 `Capitalize<string>` 这种宽结果，没法再当精确联合用。

实现上它们是编译器内置类型，标准库里标成 `intrinsic`，业务代码不用自己模拟。需要运行时真的改大小写时，调用 `toUpperCase`、`toLowerCase`，或自己处理首字母。类型转换和运行时转换要一起改，否则会出现类型是 `'getId'`、运行时却拼出 `'getid'` 的错位。

大小写规则按 JavaScript 字符串的常见转换处理。遇到特殊字符、空字符串时，先用一个小例子看推断结果，再写进公共类型。

**追问**

- 这四个类型能替代运行时格式化吗：不能。它们只改类型。接口字段、用户输入要在代码里真正转换或校验。
- 为什么生成 `'getId'` 后还要再和实现核对：类型只约束名字集合。对象上的方法如果仍按旧名字实现，类型通过了，调用时还是会对不上。

## 49. 什么是分布式条件类型？

**先答**

当条件类型写成 `T extends U ? X : Y`，并且 `T` 是裸类型参数时，传入联合类型会拆开，对每个成员分别计算，再把结果合成新的联合，这叫分布式条件类型。`Exclude`、`Extract`、`NonNullable` 的旧写法都靠它。如果把 `T` 包进元组，写成 `[T] extends [U]`，分布就会关掉，联合被当成一个整体来判断。

**深入**

```ts
type ToArray<T> = T extends unknown ? T[] : never;
type Dist = ToArray<string | number>;
// string[] | number[]
```

`T` 在 `extends` 左侧单独出现，所以 `string | number` 被拆成两次：先得到 `string[]`，再得到 `number[]`。

关掉分布：

```ts
type ToArrayWhole<T> = [T] extends [unknown] ? T[] : never;
type Whole = ToArrayWhole<string | number>;
// (string | number)[]
```

两边都包进元组后，判断的是整个联合，结果变成“元素为 `string | number` 的数组”。写工具类型时，先决定你要的是“每个成员各自变换”，还是“整个联合一起变换”。

`never` 是空联合，分布时会直接得到 `never`：

```ts
type IsString<T> = T extends string ? 'yes' : 'no';
type N = IsString<never>; // never
```

`boolean` 本身是 `true | false`，遇到裸类型参数也会分布。`any` 会让两个分支都算进去，结果往往变成两边的联合。这些边界在手写工具类型时要单独测一下。

分布只发生在“裸类型参数”上。下面这种写法不会按联合拆开：

```ts
type Wrap<T> = { value: T } extends { value: string } ? 'yes' : 'no';
type W = Wrap<string | number>; // 'no'
```

因为左侧已经是对象类型，`string | number` 不能整体赋给 `string`。

业务代码里很少直接写分布条件类型。读 `Exclude<Status, 'idle'>` 的结果时，知道它在对联合逐个过滤即可。自己封装公共工具类型时，补上联合、`never`、`any` 三组用例，能提前发现“本想整体判断，结果被拆开了”。

**追问**

- 为什么 `T[]` 这种位置不会自动分布：分布只针对 `T extends U` 里裸露的 `T`。数组、对象、元组里的 `T` 会按整体替换。
- 什么时候要关掉分布：需要判断“这个联合整体能不能赋给某个类型”，或希望结果仍是单一结构而不是成员各自变换后的联合时，用元组包住 `T`。

## 50. `Exclude` 和 `Extract` 做什么？

**先答**

`Exclude<T, U>` 从联合类型 `T` 里去掉能赋给 `U` 的成员。`Extract<T, U>` 只留下能赋给 `U` 的成员。它们用来裁剪状态集合、过滤事件名、从混合联合里抽出某一类类型。两者都建立在分布式条件类型上，主要处理联合，不负责删除对象字段。删对象字段用 `Omit`。

**深入**

标准库实现就是分布条件类型：

```ts
type Exclude<T, U> = T extends U ? never : T;
type Extract<T, U> = T extends U ? T : never;
```

```ts
type Status = 'idle' | 'loading' | 'success' | 'error';

type Active = Exclude<Status, 'idle'>;
// 'loading' | 'success' | 'error'

type Failed = Extract<Status, 'error' | 'timeout'>;
// 'error'
```

`Extract` 里多写一个 `T` 中不存在的 `'timeout'` 没关系，结果只是交集。`Exclude` 去掉不存在的成员，原联合保持不变。

它们也能处理更宽的联合：

```ts
type Mixed = string | number | boolean | null;
type NoNull = Exclude<Mixed, null>;
type OnlyString = Extract<Mixed, string>;
```

`Extract<Mixed, string>` 得到 `string`。如果还想按对象形状过滤，条件里写的 `U` 要能描述那类成员。

和对象工具类型的分工：

- `Exclude` / `Extract`：裁剪联合成员
- `Omit` / `Pick`：裁剪对象字段

`Omit<T, K>` 内部会用到 `Exclude<keyof T, K>`，那是在键的联合上做排除，最后再 `Pick` 回对象。不要把 `Exclude<User, 'id'>` 理解成“从 User 里删掉 id 字段”。

使用时注意三点：

- 传入非联合的单个类型也可以，结果要么留下，要么变成 `never`
- `never` 参与时结果仍是 `never`
- 它们只改类型，运行时数组过滤还要自己写判断

状态机、权限字符串、路由名这类有限联合，优先用这两个工具从主联合裁剪，避免再手写一份容易漏项的新联合。

**追问**

- `Exclude` 和 `Omit` 怎么分工：前者处理联合类型成员，后者处理对象键。要去掉对象上的某个字段，用 `Omit`。
- `Extract<T, U>` 得到 `never` 说明什么：`T` 里没有任何成员能赋给 `U`。先检查联合是否写错，或过滤条件是否过严。

## 51. `NonNullable` 做什么？

**先答**

`NonNullable<T>` 从类型里去掉 `null` 和 `undefined`。它适合在已经确认有值之后，把后续变量、返回值收成非空类型。当前标准库实现是 `T & {}`。类型去掉空值之后，运行时仍要先判断；这个工具不会替你做判空。

**深入**

```ts
type MaybeName = string | null | undefined;
type Name = NonNullable<MaybeName>;
// string
```

`strictNullChecks` 打开后，可选值经常带着 `null` 或 `undefined`。在入口处判断完，就可以把结果标成 `NonNullable<typeof value>`，后面少写重复的空值分支。

```ts
function getName(name: string | null): string {
  if (name === null) return 'anonymous';
  const confirmed: NonNullable<typeof name> = name;
  return confirmed.trim();
}
```

当前实现是：

```ts
type NonNullable<T> = T & {};
```

`null & {}`、`undefined & {}` 都会变成 `never`，于是空值被去掉。更早的写法是 `T extends null | undefined ? never : T`，靠分布式条件类型过滤联合。两种写法在常见联合上目标一致，面试时能讲清“去掉空值”即可。

它不会去掉其他假值：

```ts
type Left = NonNullable<0 | '' | false | null>;
// 0 | '' | false
```

`0`、空字符串、`false` 都还在。需要按业务排除这些值时，用 `Exclude` 或自己写判断。

和可选属性一起用时，要先分清来源。`User['nickname']` 如果是 `string | undefined`，`NonNullable<User['nickname']>` 会得到 `string`。这只表示类型上不再包含空值，对象上这个键仍可能缺失。

`NonNullable` 也常出现在断言函数里：`asserts value is NonNullable<T>`。断言通过后，泛型值就能按非空类型继续用。断言实现里必须真的排除 `null` 和 `undefined`。

**追问**

- `NonNullable` 和 `Exclude<T, null | undefined>` 有何关系：常见联合上结果同类，都是去掉空值。日常优先用 `NonNullable`，名字更直接。
- 类型已经是 `NonNullable` 后还要判空吗：如果值来自外部或中间过程又可能变空，仍要判断。类型只反映你写下的那一层收窄。

## 52. `Pick` 和 `Omit` 怎么选？

**先答**

`Pick<T, K>` 从对象类型里留下指定字段，`Omit<T, K>` 去掉指定字段。留下的字段少、并且希望名单写错就报错时，用 `Pick`。大部分字段都要留、只去掉少数敏感或内部字段时，用 `Omit`。`Pick` 要求 `K` 必须是 `T` 的键；`Omit` 的键约束更宽，拼写错误可能被静默忽略，所以删字段时更要核对名字。

**深入**

```ts
type User = {
  id: string;
  name: string;
  age: number;
  password: string;
};

type UserPreview = Pick<User, 'id' | 'name'>;
type PublicUser = Omit<User, 'password'>;
```

`UserPreview` 只剩 `id` 和 `name`。`PublicUser` 去掉 `password`，其余字段都在。

标准库约束不同：

```ts
type Pick<T, K extends keyof T> = { [P in K]: T[P] };
type Omit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>>;
```

`Pick<User, 'nmae'>` 会报错，因为 `'nmae'` 不是 `User` 的键。`Omit<User, 'passwrod'>` 往往不报错，结果仍包含全部原字段，密码也就还在。这是 `Omit` 最容易漏过去的问题。

选择时可以按名单长短和风险来：

- 列表卡片、下拉选项这种只要少数展示字段：`Pick`
- 对外返回、日志脱敏这种“主体都要，只藏几个字段”：`Omit`
- 主类型以后还会加字段，并且新字段默认应该出现在结果里：`Omit` 更省事
- 主类型以后还会加字段，但结果必须维持白名单：`Pick` 更安全

两者都是浅层裁剪。`Pick<User, 'profile'>` 留下的仍是原来的嵌套对象类型，不会只挑嵌套里的某几个键。深层裁剪要再对嵌套类型做一次 `Pick` 或 `Omit`。

`Pick` 和 `Omit` 都会保留原字段的可选、只读修饰。它们也不做运行时删字段。接口返回值如果真要去掉 `password`，代码里还要实际剔除，类型只是描述剔除后的形状。

主类型改名时，`Pick` 会因为键不存在而立刻失败；`Omit` 可能继续通过。公共类型变更后，把这两类裁剪结果都过一遍类型检查。

**追问**

- 为什么有人说 `Omit` 更危险：它的键可以是任意 `string | number | symbol`，写错字段名时，目标字段可能根本没被去掉。
- 能不能先 `Omit` 再 `Pick`：可以。先去掉不该出现的字段，再收成页面真正用到的子集，适合既要脱敏又要收窄展示结构的场景。

## 53. `Record` 适合什么场景？

**先答**

`Record<K, V>` 用来构造“键是 `K`、值是 `V`”的对象类型。键是联合字面量时，它要求每个键都出现，适合状态文案、角色权限、路由标题这类对照表。键是 `string` 时，它表示动态字典，读取时要意识到键可能不存在。它描述的是普通对象，不是 `Map`。

**深入**

```ts
type Status = 'idle' | 'loading' | 'success' | 'error';

const statusText: Record<Status, string> = {
  idle: '未开始',
  loading: '加载中',
  success: '成功',
  error: '失败',
};
```

漏写 `'error'` 会报错。以后 `Status` 新增成员，这张表也会被要求补上文案。这比 `{ [key: string]: string }` 更严，能抓住“状态加了、展示没加”。

标准库实现是映射类型：

```ts
type Record<K extends keyof any, T> = { [P in K]: T };
```

`K` 可以是 `string`、`number`、`symbol` 或它们的字面量联合。

动态字典是另一种用法：

```ts
type UserMap = Record<string, User>;

const users: UserMap = {};
const current = users['u1'];
```

默认配置下，`current` 的类型是 `User`，即使运行时可能是 `undefined`。打开 `noUncheckedIndexedAccess` 后，这类读取会变成 `User | undefined`，更接近真实情况。

`Record` 适合这些场景：

- 有限键的对照表：状态到文案、角色到权限
- 以 id 为键的缓存对象
- 配置项名字事先能列全的字典

不太适合的情况：

- 键需要保持插入顺序、或键不是字符串：优先 `Map`
- 对象还有固定字段和动态字段混在一起：拆开写，避免索引把具名字段的类型也绑死
- 只是临时从已有对象裁几个字段：用 `Pick`，不必再套一层 `Record`

`Record<string, V>` 和带字符串索引签名的接口很接近。需要已知字段时，显式接口往往更好读。`Record` 造出来的是浅层结构，值如果是对象，嵌套约束要写在 `V` 上。

**追问**

- `Record<Status, string>` 和 `Partial<Record<Status, string>>` 怎么选：每个状态都必须有文案时用前者。允许缺项、缺了再走默认文案时用后者。
- 为什么 `Record<string, User>` 取出来还要判空：对象上可能没有这个键。类型默认把它看成一定有值，只是为了方便；打开更严的索引检查后，判空会变成强制要求。

## 54. `ReturnType` 和 `Parameters` 有什么用？

**先答**

`ReturnType<T>` 取出函数类型 `T` 的返回值类型，`Parameters<T>` 取出参数类型，结果是元组。包装已有函数、给回调补类型、从工具函数反推数据结构时，用它们能避免再手写一份容易过期的类型。传入的必须是函数类型；拿到具体函数时，通常写 `typeof fn`。函数签名变了，推导结果会跟着变。

**深入**

```ts
function createUser(name: string, age: number) {
  return { id: '1', name, age };
}

type CreateUserArgs = Parameters<typeof createUser>;
// [name: string, age: number]

type User = ReturnType<typeof createUser>;
// { id: string; name: string; age: number }
```

`Parameters` 得到的是元组，所以能按下标取某一个参数：`Parameters<typeof createUser>[0]` 就是 `string`。可选参数、剩余参数也会留在元组里。

包装请求或埋点时很常见：

```ts
function withLog<T extends (...args: never[]) => unknown>(fn: T) {
  return (...args: Parameters<T>): ReturnType<T> => {
    console.log(args);
    return fn(...args) as ReturnType<T>;
  };
}
```

调用方继续传原函数，包装层不用重复列出参数和返回值。

使用时有几处边界：

- 对函数值要用 `typeof fn`，直接写函数名在类型位置不成立
- 重载函数按最后一条签名计算，前面那些更具体的对应关系取不出来
- 联合函数类型会分布，返回值变成各返回值的联合
- `Parameters` 和 `ReturnType` 针对普通函数；构造函数改用 `ConstructorParameters`、`InstanceType`

异步函数的 `ReturnType` 仍是 `Promise<...>`。要拿到成功后的数据，再包一层 `Awaited`。

不要为了“少写类型”到处反推。公共 API 的参数和返回值仍建议显式写出，调用方和文档都更好读。`ReturnType`、`Parameters` 更适合跟着已有实现走的包装层、测试辅助函数和局部推导。

**追问**

- 为什么重载函数上这两个工具不够用：它们只看最后一条签名。重载的意义就在于多组参数和返回值对应关系，需要时直接使用该函数的类型，或按入参自己写条件类型。
- `Parameters` 得到元组后怎么改某一个参数：可以再映射元组，或用 `Parameters<T>[0]` 取出后重组。公共函数更常见的做法仍是回到源头改签名。

## 55. `Awaited` 做什么？

**先答**

`Awaited<T>` 取出 `await` 之后的类型。`T` 是 `Promise<User>` 时，结果是 `User`；如果 Promise 再套 Promise，它会继续拆开。它也能处理带 `then` 方法的 thenable。封装异步函数、给 `Promise.all` 的结果补类型、从已有异步实现反推数据时会用到。它只做类型展开，不会真的去等待或发请求。

**深入**

```ts
async function loadUser() {
  return { id: '1', name: 'Lin' };
}

type User = Awaited<ReturnType<typeof loadUser>>;
// { id: string; name: string }
```

`ReturnType<typeof loadUser>` 得到的是 `Promise<{ id: string; name: string }>`。页面状态、表格行数据要的是成功后的对象，所以再经过 `Awaited`。

嵌套也会拆：

```ts
type A = Awaited<Promise<Promise<string>>>; // string
type B = Awaited<Promise<string> | number>; // string | number
type C = Awaited<string>; // string
```

联合类型里，Promise 成员会被拆开，本来就不是 Promise 的成员保持原样。传入普通值时，结果就是它自己。

`Awaited` 的目标和 `await` 一致：对象如果有可调用的 `then`，就按 thenable 继续解开。普通对象没有 `then`，则保持原类型。`null`、`undefined` 在非严格空值配置下有特殊处理，严格项目里它们会留在联合中，使用前仍要判断。

`Promise.all` 的返回类型本身就会按同样方向展开。传入 `[loadUser(), loadPosts()]` 后，结果元组里每一项都是解开后的数据类型，不必再手写一层断言。自己封装并行请求时，也按这个规则给结果补 `Awaited`。

注意 `Awaited` 不管失败分支。`Promise` 被 reject 时的错误类型不在这个工具里。接口失败、超时、空数据，仍要在请求层单独处理。`async` 函数里 `throw` 出去的值，也不会变成 `Awaited` 的结果。

**追问**

- 为什么不直接写 `ReturnType`：异步函数的 `ReturnType` 含着 `Promise`。后续状态和渲染要的是解开后的数据，所以再套 `Awaited`。
- `Awaited` 能把回调风格的异步函数变成同步类型吗：不能。它只展开 Promise 或 thenable。仍用回调传结果的函数，要先改造成返回 Promise。

## 56. `InstanceType` 和 `ConstructorParameters` 呢？

**先答**

`InstanceType<T>` 取出构造函数 `T` 创建出来的实例类型，`ConstructorParameters<T>` 取出构造参数元组。包装 `class`、工厂函数、依赖注入容器时，用它们从类本身反推实例和初始化参数。传入的要是构造函数类型，类要用 `typeof User`；直接写实例类型 `User` 不满足约束。抽象类也可以这样取。

**深入**

```ts
class User {
  constructor(
    public id: string,
    public name: string,
  ) {}
}

type UserInstance = InstanceType<typeof User>;
// User

type UserCtorArgs = ConstructorParameters<typeof User>;
// [id: string, name: string]
```

类名在类型位置本来就表示实例类型，所以 `UserInstance` 和 `User` 同类。手里如果已经有构造函数类型，也可以从它反推参数和实例：

```ts
type UserCtor = typeof User;

function createUser(...args: ConstructorParameters<UserCtor>): InstanceType<UserCtor> {
  return new User(...args);
}

const user = createUser('1', 'Lin');
```

`createUser` 的参数必须是两个 `string`，返回值是 `User` 实例。类的构造签名变了，这里的参数和返回值会一起变。自己写通用工厂时，泛型约束要落在构造签名上，标准库这两个工具的约束也是 `abstract new (...args: any) => any`。

抽象类同样适用，因为标准库约束包含 `abstract new`：

```ts
abstract class Service {
  constructor(public name: string) {}
}

type ServiceArgs = ConstructorParameters<typeof Service>;
type ServiceInstance = InstanceType<typeof Service>;
```

不能 `new Service()`，但类型层仍能描述它的构造参数和实例形状，适合基类注册、插件约定。

和函数工具类型对照：

- 普通函数：`Parameters`、`ReturnType`
- 构造函数：`ConstructorParameters`、`InstanceType`

`ReturnType<typeof User>` 不适用于类，因为类名当值用时是构造函数，要用实例工具。`ConstructorParameters` 得到元组，可选构造参数、剩余参数都会保留。构造函数如果有重载，同样按最后一条签名计算。

这两个工具描述的是类型关系。运行时仍要保证传入的确实是可构造的函数。普通箭头函数、缺少 `new` 的工厂，不能交给 `InstanceType`。

**追问**

- 为什么不能写 `InstanceType<User>`：`User` 作为类型是实例，没有构造签名。要写 `InstanceType<typeof User>`。
- 类表达式或 mixin 返回的构造函数怎么用：先让值的类型落在 `new (...args) => ...` 上，再套这两个工具。只拿到实例、拿不到构造函数时，直接用实例类型即可。

## 57. `ThisParameterType` 和 `OmitThisParameter` 呢？

**先答**

`ThisParameterType<T>` 取出函数类型里显式声明的 `this` 类型。函数没有写 `this` 参数时，结果是 `unknown`。`OmitThisParameter<T>` 得到去掉 `this` 之后的函数类型，参数列表和返回值保持不变。它们主要出现在包装方法、给 `call` / `bind` 写类型，以及从已有函数推导回调时。业务组件里很少手写。

**深入**

TypeScript 允许在参数列表最前面写一个假参数 `this`，用来约束调用时的接收者。它只存在于类型里，编译后会被擦掉，运行时第一个实参仍是原来的第一个业务参数。

```ts
function toHex(this: Number, pad: boolean) {
  return this.toString(16);
}

type Receiver = ThisParameterType<typeof toHex>; // Number
type Plain = OmitThisParameter<typeof toHex>;    // (pad: boolean) => string
```

标准库里的 `Function.bind` 就用了这两个工具类型：绑定 `this` 之后，返回的函数不再要求调用方再提供接收者。

```ts
const bound = toHex.bind(12);
bound(true);
```

没有声明 `this` 的函数：

```ts
function greet(name: string) {
  return name;
}

type T = ThisParameterType<typeof greet>; // unknown
type F = OmitThisParameter<typeof greet>; // (name: string) => string
```

`OmitThisParameter` 的实现会先看 `ThisParameterType` 是不是 `unknown`。若是，就原样返回函数类型，避免把普通函数误伤。显式写成 `this: unknown` 时，结果也会落在这条分支上，这是标准库的取舍。

相关但容易混的还有 `ThisType<T>`。它是一个空接口，用来给对象字面量提供上下文 `this`，常见于 Vue 2 选项对象。它不提取函数的 `this` 参数。

包装旧方法时，如果原函数依赖 `this`，回调类型、装饰器和 `bind` 之后的签名都要把接收者算进去。箭头函数没有自己的 `this`，也不适合拿来声明 `this` 参数。

**例子**

```ts
function invoke<T extends (...args: never[]) => unknown>(
  fn: T,
  thisArg: ThisParameterType<T>,
  ...args: Parameters<T>
) {
  return fn.apply(thisArg, args);
}

invoke(toHex, 12, true);
```

这里用 `ThisParameterType` 约束 `thisArg`，再用 `apply` 把接收者传回去。`Parameters` 取出的是业务参数，不包含那个假的 `this`。

**追问**

- `this` 参数会出现在运行时的 `arguments` 里吗：不会。它只参与类型检查，编译后的 JavaScript 看不到这个参数。
- 为什么普通函数的 `ThisParameterType` 是 `unknown`：标准库选择用 `unknown` 表示“没有额外的接收者约束”。调用 `bind` 时，这意味着几乎任何 `thisArg` 都能传进去。

## 58. 什么是协变和逆变的直观理解？

**先答**

协变是类型替换方向和子类型方向一致：能产出更具体结果的，可以当成产出更宽结果的来用。逆变是方向相反：能处理更宽输入的函数，可以当成处理更窄输入的函数来用。返回值通常按协变理解，函数参数在打开 `strictFunctionTypes` 后按逆变检查。先分清这个位置是在“拿出值”还是“接收值”。

**深入**

设 `Dog` 可以赋给 `Animal`。协变的例子是返回值：

```ts
type GetDog = () => Dog;
type GetAnimal = () => Animal;

declare const getDog: GetDog;
const getAnimal: GetAnimal = getDog; // 可以
```

调用方只要一只 `Animal`，拿到 `Dog` 完全够用。更具体的产出可以替换更宽的产出。

逆变的例子是参数：

```ts
type HandleAnimal = (x: Animal) => void;
type HandleDog = (x: Dog) => void;

declare const handleAnimal: HandleAnimal;
const handleDog: HandleDog = handleAnimal; // 可以

declare const handleDogOnly: HandleDog;
// const handleAnimal2: HandleAnimal = handleDogOnly; // 报错
```

需要一个“能处理 `Dog`”的回调时，传入“能处理所有 `Animal`”的函数是安全的，因为调用方只会塞进 `Dog`。反过来不行：声明要处理任意 `Animal` 的位置，可能传入一只普通动物，只认识 `Dog` 的函数会缺方法。

只读数组、`Promise` 的成功值、组件的返回值，直观上都偏协变。只负责写入的回调参数偏逆变。一个类型参数既出现在参数里又出现在返回值里，通常两边都要兼容，也就是不变。

TypeScript 的数组是协变的：`Dog[]` 可以赋给 `Animal[]`。读元素没问题，但若通过 `Animal[]` 再 `push` 一只普通动物，原数组就会被污染。这是为了好用做出的取舍，写可变数组接口时要心里有数。

**追问**

- 为什么说先看位置再谈方向：同一个 `Dog` 和 `Animal`，放在返回值里和放在参数里，可赋值方向正好相反。
- 数组协变会在什么时候出事：把子类型数组交给父类型数组后，如果对方往里写入，运行时可能混进不兼容的元素。只读数组能挡住这类写入。

## 59. 为什么函数参数检查有时看起来反直觉？

**先答**

反直觉通常来自“子类型能当父类型用”这条对象规则被套到了函数上。对象可以变得更具体；回调参数却要保证调用方将来传入的值，函数体都能处理。所以能处理 `Animal` 的函数可以接收 `Dog`，只能处理 `Dog` 的函数不能冒充能处理 `Animal`。方法参数在 TypeScript 里还故意放宽成双向兼容，事件回调才写得进去，这也让检查结果看起来不统一。

**深入**

调用方按函数类型声明来传参，实现方必须接得住这些值：

```ts
type Listener = (event: Animal) => void;

function onDog(event: Dog) {
  event.bark();
}

// const listener: Listener = onDog; // 报错
```

`Listener` 的调用方可能传入一只不会叫的普通动物。`onDog` 里直接调 `bark`，运行时就会炸。类型系统在赋值时拦住，是在保护调用方，不是在挑剔函数写得太窄。

容易和这条规则缠在一起的，还有另外几件独立的事：

- 参数个数：实现可以少写几个参数。调用方多传的值会被丢掉，这在 JavaScript 里合法。实现要求更多必填参数则不行。
- 可选参数和剩余参数：要按声明检查，不能凭感觉对调。
- 方法写法：接口里用 `handle(x: Dog): void` 这种写法时，参数检查是双向的。函数类型 `(x: Dog) => void` 在 `strictFunctionTypes` 下按逆变检查。
- `strictFunctionTypes` 关掉后，普通函数参数也会变成双向兼容，旧代码更容易编过，安全边界更松。

```ts
interface DogBox {
  handle(x: Dog): void;
}
interface AnimalBox {
  handle(x: Animal): void;
}

declare const animalBox: AnimalBox;
const dogBox: DogBox = animalBox; // 方法写法下可以通过
```

同一套 `Animal` / `Dog` 关系，换成函数类型属性就会报错。面试时把“调用安全”“参数个数”“方法双向兼容”分开讲，反直觉就会少很多。

事件处理是方法双向兼容被保留下来的主要原因。DOM 和早期库大量使用方法签名，一上来就按严格逆变检查，迁移成本很高。新代码若在意参数安全，优先写成函数类型属性，并保持 `strict` 打开。

**追问**

- 为什么回调少写参数却常常能赋值：调用方按类型多传几个值时，实现可以忽略。类型只要求“声明里会传来的值，实现不要假定得更窄”。
- 看到方法能互赋、函数类型不能互赋，先查什么：先看签名是方法写法还是函数属性，再看 `strictFunctionTypes` 是否打开。

## 60. DOM 类型里 `HTMLElement` 和具体元素类型怎么选？

**先答**

已经能确定是 `input`、`button`、`form` 这类具体标签时，用 `HTMLInputElement` 等具体类型，才能读到 `value`、`checked`、`disabled`。只知道是页面上的 HTML 节点、还要统一改样式或属性时，用 `HTMLElement`。查询结果先按 API 的真实返回值接收，再收窄。`querySelector` 的选择器如果不是标签名，默认往往是 `Element | null`，不能直接当输入框用。

**深入**

DOM 类型是一层层收窄的：`EventTarget` → `Node` → `Element` → `HTMLElement` → 具体元素。`Element` 覆盖 SVG 等节点；`HTMLElement` 才有 `dataset`、`hidden`、`innerText` 这些 HTML 属性。读表单值必须落到 `HTMLInputElement`、`HTMLTextAreaElement`、`HTMLSelectElement`。

标准库对查询做了重载：

```ts
const byTag = document.querySelector('input');
// HTMLInputElement | null

const byId = document.querySelector('#name');
// Element | null

const selector: string = 'input';
const byVar = document.querySelector(selector);
// Element | null

const byGet = document.getElementById('name');
// HTMLElement | null
```

标签名作为字面量传入时，`querySelector('input')` 能直接得到具体元素。`#name`、`.btn` 或动态字符串对不上标签映射，结果退回 `Element`。`getElementById` 给的是 `HTMLElement | null`，仍然没有 `value`。

更稳的写法是先判空，再用 `instanceof` 收窄：

```ts
const node = document.querySelector('#name');
if (node instanceof HTMLInputElement) {
  console.log(node.value);
}
```

断言 `as HTMLInputElement` 不会检查节点真的是输入框。React 里把 ref 写成 `useRef<HTMLInputElement>(null)`，事件处理把泛型落到具体元素，后续读值才有提示。Vue 模板 ref 同样标具体元素类型，挂载前它可能是 `null`。

自定义组件根节点、第三方包装节点，不要一律标成 `HTMLElement` 再到处断言。能在查询或 ref 处写准，后面的代码就不用补断言。

**追问**

- 为什么 `querySelector('#app')` 不能直接读 `dataset`：返回类型是 `Element | null`，`dataset` 在 `HTMLElement` 上。先判空，再收窄到 `HTMLElement`。
- `HTMLElement` 和 `Element` 怎么选：确认是 HTML 元素、要改 `hidden` 或读 `innerText` 时用前者。结果可能是 SVG 节点时，先留在 `Element`，再按实际类型收窄。

## 61. 事件对象如何写类型？

**先答**

原生事件用对应的 DOM 事件类型，例如点击用 `MouseEvent`，键盘用 `KeyboardEvent`。React 用合成事件，并把元素类型传进去，例如 `ChangeEvent<HTMLInputElement>`。原生事件的 `target`、`currentTarget` 都是 `EventTarget | null`，读输入值时要先收窄到具体元素。不要把事件参数写成 `any` 或笼统的 `Function`。

**深入**

原生 `Event` 上，`target` 和 `currentTarget` 的类型都是 `EventTarget | null`，不能直接读 `value`。更稳的写法是给处理函数声明接收者，或先做 `instanceof` 收窄：

```ts
function onInput(this: HTMLInputElement, event: Event) {
  console.log(this.value);
}

const input = document.querySelector('input');
input?.addEventListener('input', onInput);

input?.addEventListener('input', (event) => {
  const el = event.target;
  if (el instanceof HTMLInputElement) {
    console.log(el.value);
  }
});
```

`this: HTMLInputElement` 只在普通函数里有效，箭头函数没有自己的 `this`。`event.target` 可能是冒泡上来的子节点，所以要先判断。

自己把处理函数抽出去时，把事件类型写全：

```ts
function onKeydown(event: KeyboardEvent) {
  if (event.key === 'Enter') {
    event.preventDefault();
  }
}
```

React 事件是合成事件，类型从 `react` 引入：

```tsx
function SearchBox() {
  function onChange(event: React.ChangeEvent<HTMLInputElement>) {
    console.log(event.currentTarget.value);
  }

  function onClick(event: React.MouseEvent<HTMLButtonElement>) {
    event.preventDefault();
  }

  return null;
}
```

常用对应关系：

- 输入、选择：`ChangeEvent<HTMLInputElement>`、`ChangeEvent<HTMLSelectElement>`
- 点击：`MouseEvent<HTMLButtonElement>`
- 提交：`FormEvent<HTMLFormElement>`
- 键盘：`KeyboardEvent<HTMLInputElement>`
- 焦点：`FocusEvent<HTMLInputElement>`

Vue 模板里的原生事件，处理函数参数通常是 `Event`。需要 `value` 时，把 `event.target` 收窄成具体元素，或在确认结构后使用带类型的参数。组件自定义事件不要复用 DOM 事件类型，按 `emit` 的载荷单独声明。

`preventDefault`、`stopPropagation` 在各类事件上都有。`key`、`clientX`、`dataTransfer` 只出现在对应事件上，所以键盘处理不要标成 `MouseEvent`。React 17 之后合成事件不再池化，但仍应使用 React 的事件类型，这样 `currentTarget` 才能带上元素泛型。

**追问**

- 原生事件里为什么不能直接写 `event.currentTarget.value`：标准库把 `currentTarget` 标成 `EventTarget | null`。要读 `value`，先收窄到 `HTMLInputElement`，或在普通函数里用 `this`。
- React 里能不能直接标 `Event`：能编译，但会丢掉 `value`、按键这些字段。合成事件把元素泛型写上后，`currentTarget` 才能对上具体元素。

## 62. React 组件的 `children` 怎么标注？

**先答**

布局、卡片这类接受任意可渲染内容的组件，`children` 用 `React.ReactNode`。它覆盖元素、字符串、数字、数组、`null`、`undefined` 和布尔值。只接受单个元素、并且还要 `cloneElement` 时，再用 `ReactElement`。`JSX.Element` 范围更窄，一般不拿来标 `children`。React 18 的类型里，`FC` 不再默认带上 `children`，需要自己写进 props。

**深入**

```tsx
type CardProps = {
  title: string;
  children?: React.ReactNode;
};

function Card({ title, children }: CardProps) {
  return (
    <section>
      <h2>{title}</h2>
      {children}
    </section>
  );
}
```

`ReactNode` 适合“这里可以放一段文案，也可以放一组节点”。调用方写成 `<Card title="订单">暂无数据</Card>` 或传入数组，都能通过。

需要更严的约定时再收窄：

```tsx
type OnlyElement = {
  children: React.ReactElement;
};

type RenderProp = {
  children: (item: string) => React.ReactNode;
};
```

`ReactElement` 表示一个 React 元素对象，字符串和数字进不来。渲染函数当 children，也叫 render props，要把参数和返回值写清楚。`PropsWithChildren<P>` 只是在已有 props 上补一个可选的 `children?: ReactNode`。

旧项目里常见 `const Card: React.FC<Props> = ...`，并假定 `children` 已经存在。从 `@types/react` 18 起，`FunctionComponent` 不再隐含这个字段。升级类型包后，漏写 `children` 会突然报错，补进 props 即可。

`children` 还是可选还是必填，按组件合同决定。没有子节点时组件仍能渲染，就标可选。必须包住内容的布局组件，标成必填，调用方漏写会在编译期暴露。

**追问**

- 为什么不把 `children` 写成 `JSX.Element`：页面里经常直接塞字符串、数字或 `null`，`JSX.Element` 接不住这些值。
- 列表渲染函数和 `children` 是一回事吗：列表更常见的是 `renderItem` 这类回调 props。只有约定“子节点本身是函数”时，才把 `children` 写成函数类型。

## 63. Vue 的 props 类型怎么写更稳？

**先答**

Vue 3 配合 `<script setup lang="ts">` 时，优先用基于类型的 `defineProps`，把每个字段的类型写清楚，对象不要停在宽泛的 `Object`。有默认值时用 `withDefaults`，避免解构后类型和运行时不一致。需要运行时校验时，再用对象写法，并用 `PropType` 标出复杂结构。事件用 `defineEmits` 写清载荷。类型声明在编译后会擦除，线上仍可能收到不符合约定的值。

**深入**

类型写法最直接：

```ts
type User = { id: string; name: string };

const props = withDefaults(
  defineProps<{
    title: string;
    count?: number;
    user: User;
    tags?: string[];
  }>(),
  {
    count: 0,
    tags: () => [],
  },
);
```

对象和数组的默认值要用工厂函数，避免多个实例共享同一份引用。`count?: number` 加上默认值 `0` 之后，内部使用可以按 `number` 处理；对外仍然表示调用方可以不传。

只要运行时检查，或组件还在用选项 API，就写对象声明：

```ts
import type { PropType } from 'vue';

defineProps({
  user: {
    type: Object as PropType<User>,
    required: true,
  },
  status: {
    type: String as PropType<'idle' | 'done'>,
    default: 'idle',
  },
});
```

只写 `type: Object` 时，推断结果很宽，字段提示会丢。`Array`、`Function` 也一样，要用 `PropType` 补上元素类型或函数签名。

事件单独声明：

```ts
const emit = defineEmits<{
  change: [value: string];
  close: [];
}>();
```

调用方的 `@change` 就能对上参数。旧写法 `defineEmits(['change'])` 没有载荷类型，页面里容易传错。

基于类型的 `defineProps` 主要服务编辑器和 `vue-tsc`，不会自动生成完整的运行时 `props` 校验。组件库若要在开发环境提示非法传入，需要额外的运行时声明或校验。模板 ref、插槽、`generic` 泛型组件，也各自有对应写法，不要把所有外部合同都塞进一个宽对象。

解构 props 时注意响应式。Vue 3.5 起，编译器能处理一部分响应式解构；更早版本里，解构后再传给 `watch` 可能丢响应，需要 `toRefs` 或直接用 `props.xxx`。

**追问**

- 类型写法和对象写法怎么选：应用内组件、已经全面使用 TypeScript 时，类型写法更干净。需要运行时校验、或要给非 TS 调用方看清必填项时，对象写法更完整。
- `PropType` 能代替运行时校验吗：它主要把构造器的类型收窄到具体结构。真正的字段检查还要靠 `validator` 或组件内部判断。

## 64. 枚举反向映射有什么坑？

**先答**

数字枚举编译后会生成双向对象：既可以用名字取到数字，也可以用数字取到名字。`Object.keys`、`for...in` 会同时扫到数字键和名字键，遍历结果比成员数量多一倍。用枚举值做判断时，反向名字是字符串，容易和数字成员混在一起。字符串枚举没有这种反向映射，`Object.keys` 只留下名字。固定状态更适合联合字面量或 `as const` 对象。

**深入**

```ts
enum Status {
  Idle,
  Loading,
}

Status.Idle;        // 0
Status[0];          // 'Idle'
Object.keys(Status);
// ['0', '1', 'Idle', 'Loading']
```

编译产物大致是：

```js
Status[Status["Idle"] = 0] = "Idle";
Status[Status["Loading"] = 1] = "Loading";
```

坑主要有这些：

- 遍历枚举做下拉选项时，会把 `'0'`、`'1'` 也列出来，除非先过滤 `Number.isNaN(Number(key))` 这类条件
- `Status[Status.Idle]` 得到的是名字字符串，和 `Status.Idle` 的数字不是同一种值
- `'0' in Status` 和 `'Idle' in Status` 都可能为真，存在性判断会变宽
- 把枚举对象直接 `JSON.stringify` 或当普通字典传给组件，调用方会看到反向键
- 数字成员和字符串成员混在同一个枚举里，反向映射和类型都会更难读

字符串枚举：

```ts
enum Color {
  Red = 'RED',
  Blue = 'BLUE',
}

Object.keys(Color); // ['Red', 'Blue']
Color.Red;          // 'RED'
```

这时没有 `Color['RED']` 这种反向项。类型上 `Color['RED']` 也会报错。

当前 TypeScript 里，数字枚举的值类型是成员数字的联合，`99` 这种未声明数字通常不能直接赋给 `Status`。反向映射仍然存在，坑主要出在运行时对象形状，而不是“任意数字都能塞进枚举”。

前后端协议、埋点状态、路由名，优先用字符串联合。确实需要运行时对象时，用 `as const` 对象，键和值都可控，也不会生成反向数字键。

**追问**

- 为什么字符串枚举更适合当协议值：编译后没有反向数字键，日志和接口里也能直接看到 `'RED'` 这种可读值。
- 已经在用数字枚举，遍历时怎么避免多出来的键：只遍历名字键，或改成手写的常量数组。不要对枚举对象直接 `Object.keys` 后全部渲染。

## 65. `const enum` 有什么限制？

**先答**

`const enum` 会在使用处内联成字面量，默认不生成枚举对象。成员只能用字符串字面量去访问，也不能把整个枚举当值传来传去。跨文件内联要求编译器看得到定义；环境声明里的 `const enum` 在 `isolatedModules` 下不能用。Babel、swc、esbuild 这类单文件转译经常处理不好它。库代码和应用代码都更建议用联合类型或 `as const` 对象。

**深入**

```ts
const enum Direction {
  Up = 'UP',
  Down = 'DOWN',
}

const move = Direction.Up;
// 编译后通常变成 const move = "UP";
```

限制可以分成使用方式和工程方式两类。

使用方式：

```ts
const key = 'Up';
// Direction[key]; // 报错，必须写成 Direction.Up
// const obj = Direction; // 报错，不能当运行时对象
```

成员初始值必须是常量表达式，不能依赖运行时计算结果。需要遍历、反射或把枚举传给函数时，`const enum` 不适合。

工程方式：

- `tsc` 整程序编译时，跨文件成员可以内联
- 打开 `isolatedModules` 后，环境声明中的 `const enum` 访问会报错
- 单文件转译看不到其他文件里的定义，内联失败时运行时可能找不到枚举对象
- 打开 `preserveConstEnums` 后会同时生成枚举对象，体积和语义都接近普通枚举
- 声明文件若导出 `const enum`，调用方的编译设置必须能正确内联，否则类型和运行时会对不上

普通枚举至少会留下运行时对象，行为更好预期。`const enum` 省下的那一点体积，换来的是工具链约束。状态值用 `'UP' | 'DOWN'`，需要对象时用：

```ts
const DirectionMap = {
  Up: 'UP',
  Down: 'DOWN',
} as const;
```

这样既能推导联合类型，也能在运行时遍历。

**追问**

- 为什么有的项目规范直接禁止 `const enum`：打包链路一旦改成单文件转译，跨文件内联就容易失效，问题要到运行时才暴露。
- `preserveConstEnums` 打开后还算 `const enum` 吗：使用处仍可能内联，但文件里会留下枚举对象。它解决的是“有时还要当对象用”，隔离编译和库发布的限制仍在。

## 66. `namespace` 现在还推荐吗？

**先答**

新业务代码用 ES 模块的 `import` / `export` 组织，不再用 `namespace` 拆文件。命名空间在旧代码、全局脚本和部分 `.d.ts` 里还能见到，读懂即可。声明合并、给全局库补类型时，偶尔还会碰到它。用命名空间代替模块，作用域、摇树和循环依赖都会更难管。

**深入**

`namespace` 编译后通常是立刻执行的对象或闭包，成员挂在同一个名字下：

```ts
namespace Utils {
  export function clamp(n: number) {
    return Math.max(0, n);
  }
}

Utils.clamp(3);
```

模块出现之前，这是组织代码的办法。现在每个文件本身就可以是模块，再套一层命名空间，目录和依赖关系会对不上。打包器也更难判断哪些导出没被用到。

仍然可能遇到的场景：

- 第三方声明用 `export as namespace` 描述全局变量，例如脚本标签引入后挂到 `window` 上的库对象
- `.d.ts` 里用 `declare namespace` 描述已有的全局对象
- 命名空间和函数、类、枚举同名时发生声明合并，给构造函数挂静态成员
- 极老的内部框架还按命名空间暴露 API

```ts
declare function $(selector: string): HTMLElement;
declare namespace $ {
  const version: string;
}
```

这种声明描述的是运行时已经存在的全局值。应用源码里不要再新建一套 `namespace` 去“模拟模块”。

`module` 关键字在 TypeScript 里曾是 `namespace` 的旧写法，新代码同样不要用。需要内部辅助类型时，用文件内的 `type`、不导出的函数，或单独模块。全局扩展集中放到声明文件，并用模块文件加 `declare global`，避免到处泄漏命名空间。

**追问**

- 声明文件里的 `namespace` 要不要改掉：描述现存全局 API 时可以保留。若这个库已经提供 ES 模块入口，优先按模块类型来用。
- 命名空间和模块能混用吗：可以互相引用，但边界会变乱。新代码统一走模块，命名空间只留在必须描述全局值的声明里。

## 67. 什么是 freshness 检查？

**先答**

freshness 检查就是对象字面量的多余属性检查。刚写出来的对象字面量被编译器看成“新鲜”的，目标类型没有的字段会报错，用来抓住拼写问题和误传配置。这个对象一旦先赋给变量，新鲜度就消失，再赋值只按结构化规则看目标需要的字段在不在。它和普通的类型兼容检查是分开的两条规则。

**深入**

```ts
interface Point {
  x: number;
  y: number;
}

function move(point: Point) {}

move({ x: 1, y: 2, z: 3 }); // 报错：多了 z

const extra = { x: 1, y: 2, z: 3 };
move(extra); // 可以
```

第一种写法里，字面量直接出现在需要 `Point` 的位置，编译器认为你本来就想写成这个形状，多出来的 `z` 更像是把 `y` 写错，或者把别的配置塞进来了。第二种写法里，`extra` 已经有了自己的类型 `{ x: number; y: number; z: number }`，再传给 `move` 时只检查 `x` 和 `y` 在不在。

新鲜度还会在这些位置出现：

- 变量声明时的对象字面量：`const p: Point = { x: 1, y: 2, z: 3 }` 同样会报多余字段
- 函数返回对象字面量，且返回类型已经标明
- 类型断言会结束新鲜度：`{ x: 1, y: 2, z: 3 } as Point` 不再检查多余字段

目标类型如果带有字符串索引签名，并且多出来的字段类型也对得上，多余属性通常会被放过。联合类型的新鲜度检查更严一些：字面量里的字段必须能在某一支上找到归宿，不能把两支的字段随便拼在一起。

这条检查对组件 props、请求参数、主题配置很有用。`heigth` 这类拼写会在编译期暴露。若某个多余字段确实要留给后续扩展，把它补进目标类型，或者先赋给中间变量。用断言消掉报错，拼写错误也会一起被藏掉。

**追问**

- freshness 和结构化类型冲突吗：不冲突。结构化类型决定“字段够不够”；新鲜度检查只额外约束刚写出来的字面量，避免多写的字段被静默忽略。
- 为什么中间变量能绕过多余属性检查：变量已经按自己的完整形状定型，后面的赋值回到“目标需要的字段是否都在”。需要保留检查时，让字面量直接出现在标注位置。

## 68. 什么是项目引用 project references？

**先答**

项目引用把一个大仓库拆成多个 TypeScript 项目，每个项目有自己的 `tsconfig`。被引用的项目要打开 `composite`，并产出声明文件；引用方在 `references` 里写上路径。用 `tsc -b` 按依赖顺序构建，没改过的项目可以跳过。它适合 monorepo 和分层库，用来加快检查、划清边界。小应用只有一份 `tsconfig` 时，不必为了形式强上。

**深入**

一个最小结构是：

```json
// packages/core/tsconfig.json
{
  "compilerOptions": {
    "composite": true,
    "declaration": true,
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src"]
}
```

```json
// packages/app/tsconfig.json
{
  "compilerOptions": {
    "strict": true
  },
  "references": [{ "path": "../core" }]
}
```

`composite` 会强制打开增量编译，并要求能生成声明文件。引用方默认消费上游的 `.d.ts`，编辑器跳转定义也可以顺着 `declarationMap` 回到源码。被引用项目如果没开 `composite`，`tsc -b` 会直接报错。

它带来的实际好处：

- 构建按依赖图进行，上游没变时下游可以复用上次结果
- 项目之间只能通过公开出口协作，减少随手引用对方内部文件
- 编辑器和 `tsc -b` 都能按项目边界做增量检查
- 和 `incremental`、`tsBuildInfoFile` 一起用，仓库变大后全量 `tsc` 的等待会下降

常见配套项还有 `disableSourceOfProjectReferenceRedirect`。默认情况下，开发时可能直接导向源码；打开后更严格地只走声明产物，能提前发现“源码能编过、声明没跟上”的问题。

项目引用解决的是 TypeScript 项目怎么拆、怎么增量构建。它不代替包管理器的 workspace，也不自动生成运行时打包边界。Vite、webpack 仍按自己的入口打包；类型检查可以单独走 `tsc -b`。引用路径、输出目录和包的 `exports` 要对齐，否则会出现“类型找到了旧声明、运行时却是新代码”。

**追问**

- `composite` 为什么是必选项：它保证被引用项目留下可复用的声明和构建信息，下游才能在不重新编译全部源码的情况下做检查。
- 应用项目要不要也开 `composite`：只有它还会被别的 TypeScript 项目引用时才需要。最上层应用通常只负责 `references`，用 `tsc -b` 把整张图编一遍。

## 69. 增量编译 `incremental` 有什么用？

**先答**

`incremental` 让 `tsc` 把上次的文件版本、依赖关系和检查结果写进 `.tsbuildinfo`。下次再编时，没改过的文件可以复用，只重做受影响的部分。项目变大后，本地反复 `tsc --noEmit` 和 CI 类型检查都会快一些。它加速的是 TypeScript 自己的编译，Vite、esbuild 的转译缓存是另一套机制。缓存损坏或编译器升级后，删掉构建信息再全量编一次即可。

**深入**

```json
{
  "compilerOptions": {
    "incremental": true,
    "tsBuildInfoFile": "./node_modules/.cache/tsconfig.tsbuildinfo",
    "noEmit": true,
    "strict": true
  }
}
```

打开后，`tsc` 会记录：

- 每个源文件的版本
- 文件之间的引用关系
- 上次的诊断结果和签名信息

只改了一个页面时，理想情况下不必把整个项目的类型重新算一遍。`watch` 模式本身就会走增量逻辑；`incremental` 让非 watch 的一次性编译也能把结果留到下次。

和相邻选项的关系：

- `composite` 项目不能关掉增量编译，项目引用依赖这份构建信息
- `tsBuildInfoFile` 指定缓存文件位置，避免默认路径散落在输出目录里
- `noEmit` 项目也可以增量，但要通过 `tsconfig` 或显式指定 `tsBuildInfoFile`
- 改 `tsconfig`、升级 TypeScript、增删全局声明后，旧缓存通常会失效，编译器会退回更完整的重编

CI 里要真正受益，需要把 `.tsbuildinfo` 或对应缓存目录留下来。每次干净安装且不恢复缓存时，增量编译帮不上忙，但仍不影响正确性。缓存文件不要手改，也不要提交一份过期的构建信息去“加快”别人的机器。

增量编译有一个工程上的假设：一个文件内部的改动，主要影响直接依赖它的文件。绝大多数项目成立。若出现“明明改了类型，下游却没报错”，先删缓存再全量检查，排除缓存异常，再查是不是引用路径或项目边界有问题。

**追问**

- 已经用 Vite 开发，还要开 `incremental` 吗：开发服务器通常只转译、不做完整类型检查。若另外跑 `tsc --noEmit` 或 `vue-tsc`，打开增量能缩短这一步。
- `.tsbuildinfo` 要不要进 Git：一般不进。它跟本机路径、编译器版本和上次构建有关，更适合放缓存目录，由 CI 自行恢复。

## 70. `skipLibCheck` 为什么常见？

**先答**

`skipLibCheck` 会跳过声明文件自身的类型检查，包括依赖包里的 `.d.ts` 和 `lib.dom.d.ts` 这类标准库声明。业务 `.ts` / `.tsx` 仍按这些声明做检查，调用写错照样报错。它常见，是因为第三方声明经常互相打架，全量检查声明文件又很慢。自己的代码不能靠它放松。写库、发声明文件时，最好在关掉它的情况下确认产物是干净的。

**深入**

打开之后，下面两类事情会被分开处理：

```ts
// node_modules/some-lib/index.d.ts 内部即使自相矛盾，也可能被跳过
import { foo } from 'some-lib';

const n: number = foo(); // 若 foo 返回 string，这里仍会报错
```

`skipLibCheck` 省掉的是“把每一份声明文件再当源码检查一遍”。你的应用调用 `foo` 时，返回值该是 `string` 还是 `number`，编译器仍然知道。所以它不是关闭类型检查，只是缩小检查范围。

它流行的原因很具体：

- `@types` 包版本错位时，两份声明会重复定义同一个全局变量
- 某些库的声明依赖更新的 DOM 或 Node 类型，旧项目一对就炸
- 声明文件数量很大，每次全量检查会明显拖慢 `tsc`
- 很多脚手架默认打开，迁移项目时大家跟着沿用

相邻选项 `skipDefaultLibCheck` 只跳过 `lib.dom.d.ts` 这类默认库，范围更小。应用项目若只是被第三方声明拖累，优先用 `skipLibCheck`，同时把依赖版本对齐。

代价也要讲清楚。声明文件内部的错误会被藏起来，直到某个没开这项的消费者去编译，或者你自己调用到那块坏掉的 API。库作者生成本地 `.d.ts` 后，应用侧开着 `skipLibCheck` 也可能看不见产物问题。发布前应对声明做一次严格检查，必要时用 `tsc --noEmit` 配一个消费方项目来试。

**追问**

- 开了 `skipLibCheck`，业务里用错第三方 API 还会报错吗：会。跳过的是声明文件内部，不是你对这些 API 的使用。
- 什么时候应该关掉它：排查声明冲突、给社区库发类型、或确认自己生成的 `.d.ts` 能被严格消费时。日常应用构建可以保持打开，同时定期升级类型依赖。

## 71. `allowJs` 和 `checkJs` 怎么配合？

**先答**

`allowJs` 让 TypeScript 项目接受 `.js` / `.jsx` 文件，适合迁移期 JS 和 TS 共存。`checkJs` 再对这些 JS 文件做类型检查，通常配合 JSDoc。只开 `allowJs` 时，JS 文件能被引用，但默认几乎不当成严格类型来源。只开 `checkJs` 且省略 `allowJs` 时，编译器会把 `allowJs` 视为打开；若显式写成 `allowJs: false`，配置会直接报错。关键 JS 文件也可以单独加 `// @ts-check`。

**深入**

迁移时常见的分步配置：

```json
{
  "compilerOptions": {
    "allowJs": true,
    "checkJs": false,
    "strict": true
  },
  "include": ["src"]
}
```

这一步先保证旧文件还能被新模块 import，页面不必一天改完。JS 模块的类型往往偏宽，新写的 TS 文件引用它们时，保护并不完整。

第二步再收紧：

```js
// utils.js
// @ts-check

/**
 * @param {string} name
 * @returns {string}
 */
export function greet(name) {
  return name.trim();
}
```

`checkJs: true` 会对纳入项目的 JS 做检查；单文件的 `// @ts-check` 适合先挑请求层、工具函数。`// @ts-nocheck` 或 `// @ts-ignore` 只能当过渡，不能当长期策略。

JSDoc 里常用的写法：

- `@param` / `@returns` 补函数类型
- `@typedef` / `@type` 描述对象
- `@template` 描述简单泛型
- `import('./types').User` 引用已有 TS 类型

`maxNodeModuleJsDepth` 控制要不要深入检查依赖包里的 JS，默认是 0，一般保持默认，避免把整个 `node_modules` 卷进来。

配合关系可以记成：

1. 先 `allowJs`，让项目编得过、跑得起来
2. 新文件用 TypeScript，旧文件按风险逐步 `@ts-check`
3. 核心路径稳定后打开 `checkJs`
4. 最后把仍反复出错的 JS 改成 `.ts`，并清掉隐式 `any`

`checkJs` 打开后，没有 JSDoc 的参数仍可能变成隐式 `any` 或受到 `noImplicitAny` 影响。检查强度取决于 `strict` 和注释是否写全。把文件改成 TypeScript 之后，这些 JSDoc 可以换成真正的类型标注。

**追问**

- 为什么只开 `allowJs` 还不够：JS 文件能参与编译，类型漏洞仍会从这些模块流进 TS 文件。至少要给边界模块补检查。
- `@ts-check` 和 `checkJs` 怎么选：全局还没准备好时，用文件头注释做试点。大部分 JS 都已补注释后，再打开 `checkJs`，避免漏网文件。

## 72. `sourceMap` 和 `declaration` 在库项目里为什么重要？

**先答**

库项目的产物要给别人用。`declaration` 生成 `.d.ts`，调用方才能获得参数、返回值和组件 props 的类型。`sourceMap` 把编译后的 JavaScript 映射回 TypeScript 源码，出问题时能在源文件里断点。`declarationMap` 再把声明文件映射回源码，调用方“转到定义”时能看到实现，而不是停在 `.d.ts`。只打包应用、不对外提供类型时，这些可以按调试需要选择；作为库发布时，声明文件基本是合同的一部分。

**深入**

```json
{
  "compilerOptions": {
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "dist",
    "rootDir": "src"
  }
}
```

三类产物分工不同：

- `.js`：运行时代码
- `.d.ts`：给 TypeScript 调用方看的类型合同
- `.js.map` / `.d.ts.map`：调试和跳转时回到 `.ts`

`package.json` 里还要把类型入口指对：

```json
{
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  }
}
```

调用方如果解析不到声明，这个库在对方项目里就会变成 `any` 或隐式报错，前面写再严的内部类型也传不出去。

现代库常用打包器生成 JS，再用 `tsc --emitDeclarationOnly` 单独出声明。这时 `sourceMap` 可能改由打包器负责，但声明和声明映射仍建议由 TypeScript 产出，避免打包器丢掉类型。`declarationMap` 依赖 `declaration` 打开。项目引用里的 `composite` 也会要求声明文件，因为下游默认消费的就是这些 `.d.ts`。

源码映射不要指向只有作者机器才有的绝对路径。发布包里至少带上声明；是否附带 `.map` 和源码，取决于是否希望外部也能调试。内部监控若要还原堆栈，构建流水线需要把 source map 上传到对应版本，浏览器控制台里的压缩代码才能对回 TS 行号。

应用项目的重点是页面能跑、报错能定位；库项目还多了一层义务：类型合同必须和运行时导出一致。声明漏了一个重载、把可选参数写成必填，调用方会按错误合同编码。发版前用一个最小消费项目引用这份产物，比只在库仓库里 `tsc` 更能发现问题。

**追问**

- 为什么有了 `.d.ts` 还要 `declarationMap`：声明文件能完成类型检查，但阅读和跳转会停在生成后的签名上。映射打开后，调用方可以跟到原始实现和注释。
- 应用项目不产出 `declaration` 可以吗：可以。应用通常不作为类型包被别人引用。monorepo 里若其他包要引用它，再按项目引用或库的方式补声明。

## 73. `zod` 或同类校验库和 TS 如何配合？

**先答**

TypeScript 类型会在编译后擦除，接口返回、本地存储、表单提交这些入口，运行时仍可能对不上。zod、Valibot、Yup、ArkType 这类库用 schema 在运行时校验数据，再从同一份 schema 推出 TypeScript 类型。边界上先把输入当成 `unknown`，校验通过后再进入业务代码。这样类型和校验只维护一处，避免手写接口和手写判断慢慢分叉。

**深入**

```ts
import { z } from 'zod';

const UserSchema = z.object({
  id: z.string(),
  name: z.string(),
  age: z.number().int().nonnegative(),
});

type User = z.infer<typeof UserSchema>;

function parseUser(input: unknown): User {
  return UserSchema.parse(input);
}
```

`z.infer<typeof UserSchema>` 得到的就是 `{ id: string; name: string; age: number }`。字段改名时改 schema，类型会跟着变。`parse` 失败会抛错；`safeParse` 返回成功或失败结果，适合表单和需要展示错误文案的场景。

推荐的分层是：

1. 请求层、路由参数、`JSON.parse` 的结果先标 `unknown`
2. 用 schema 做 `parse` 或 `safeParse`
3. 业务函数只接收已经校验过的 `User`
4. 页面内部的纯函数继续靠 TypeScript 检查，不必到处再跑一遍 schema

表单场景里，React Hook Form 可以通过 resolver 接上 zod，提交前按同一份规则报错。环境变量也可以用 schema 在启动时检查，缺字段就尽早失败。

要注意的边界：

- schema 通过只说明当前这份数据符合规则，不代表后续本地修改仍然合法
- `z.infer` 推出来的是输出类型；有 `transform`、默认值时，输入类型和输出类型可能不同
- 不要校验完又 `as User` 一次，这会让人误以为断言才是依据
- 超大列表可以对关键字段抽查，但登录态、支付、权限相关数据应完整校验
- 校验库不能替代 TypeScript。组件内部传参、重构改名，仍靠静态检查

同类库的选择看包体积、错误信息、是否要同步推导类型。原则相同：外部数据先校验，类型从校验规则来，业务代码不再重复描述一遍形状。

**例子**

```ts
async function fetchUser(id: string): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  const data: unknown = await res.json();
  return UserSchema.parse(data);
}
```

页面拿到的 `User` 已经过运行时确认。后端少返回 `name` 时，失败会发生在请求层，页面不会读到 `undefined` 再往下传。

**追问**

- 已经有 TypeScript 接口，为什么还要 schema：接口在运行时不存在。后端返回缺字段、类型变成字符串时，只有校验能拦住。
- 输入类型和输出类型什么时候会分开：schema 里写了默认值、类型转换或管道处理时，进入校验的数据和校验后的数据形状可能不同，这时分别推导。

## 74. 什么是品牌类型或名义化技巧？

**先答**

TypeScript 按结构判断兼容，两个都是 `string` 的值可以互相赋值。品牌类型也叫名义化技巧，是在原类型上交叉一个独特标记，让 `UserId` 和 `OrderId` 即使底层都是字符串，也不能随便互传。运行时这个标记通常不存在，真正的值仍是字符串或数字。构造品牌值的入口要收口，并在入口做必要校验。它适合标识符、单位、已经校验过的字符串。

**深入**

```ts
type UserId = string & { readonly __brand: 'UserId' };
type OrderId = string & { readonly __brand: 'OrderId' };

function asUserId(value: string): UserId {
  if (!value) throw new Error('empty user id');
  return value as UserId;
}

function loadUser(id: UserId) {}

const userId = asUserId('u_1');
const orderId = 'o_1' as OrderId;

loadUser(userId);
// loadUser(orderId); // 报错
// loadUser('u_1');   // 报错
```

普通别名 `type UserId = string` 只是换了名字，`'u_1'` 仍能直接传进去。加上 `__brand` 之后，普通 `string` 缺少这个标记，赋值会失败。`UserId` 仍然可以当 `string` 用，例如拼 URL、打日志，因为结构上它具备字符串的能力。

更通用的写法是用 `unique symbol` 做键，避免 `__brand` 字段名撞车：

```ts
declare const brand: unique symbol;

type Brand<T, B extends string> = T & { readonly [brand]: B };

type Meter = Brand<number, 'Meter'>;
type Second = Brand<number, 'Second'>;
```

品牌只存在于类型层。`JSON.parse`、接口返回、路由参数拿到的仍是普通字符串，必须经过 `asUserId` 这类构造函数。构造函数如果只断言、不校验，空字符串和随意文本也会被当成合法 ID。

类的 `private` 字段也能让两个形状相似的类型互不兼容，因为私有成员会收紧兼容性。品牌类型更轻，适合 ID、货币单位、邮箱这种“底层是原始值，含义不能混”的场景。不要给每个普通字符串都加品牌，否则构造和断言会铺满业务代码。

**追问**

- 品牌类型能防止运行时传错吗：不能。标记会被擦除。它防止的是 TypeScript 代码里把 `OrderId` 传给要 `UserId` 的函数。入口数据仍要校验。
- 为什么 `UserId` 还能赋给 `string`：交叉类型保留了字符串的全部能力，读和传递都方便。限制发生在反方向：普通字符串不能直接当成 `UserId`。

## 75. 不透明类型和普通别名有何不同？

**先答**

普通别名是透明的：`type UserId = string` 之后，`UserId` 和 `string` 完全互相兼容，调用方看得见、也用得上底层类型。不透明类型把底层表示藏起来，外部只能通过指定的构造和读取函数使用，不能把任意字符串塞进去，有的设计里连当字符串拼接都要先解开。TypeScript 没有语言级的不透明类型，常用品牌交叉来模拟。模拟出来的品牌通常只挡住“随便传进来”，底层用法仍然露在外面，所以它是部分不透明。

**深入**

```ts
type UserIdAlias = string;
type UserIdBrand = string & { readonly __brand: 'UserId' };

declare const alias: UserIdAlias;
declare const branded: UserIdBrand;

const s1: string = alias;     // 可以
const s2: string = branded;   // 可以，品牌仍能当 string 用
const a: UserIdAlias = 'u_1'; // 可以
// const b: UserIdBrand = 'u_1'; // 报错
```

别名适合缩短复杂类型、给联合或工具类型起名字，例如 `type Status = 'idle' | 'done'`。这里需要的是可读性，底层结构本来就该公开。

不透明的目标是隐藏表示。外部代码不应依赖“它其实是 string”或“它其实是 number”，否则以后改成别的表示，所有调用方都要改。完整不透明通常具备：

- 外部不能直接构造
- 外部不能依赖底层字段或方法
- 只能通过模块导出的函数创建、比较、格式化

品牌交叉只做到了第一点的大半：外部不能直接把 `string` 赋给 `UserIdBrand`，但拿到值之后仍能调用 `toUpperCase`、和别的字符串拼接。若要更接近不透明，可以改成只导出类型、把值放进闭包或私有字段，或者用对象包装：

```ts
type UserIdOpaque = { readonly value: string };

function asUserId(value: string): UserIdOpaque {
  return { value };
}
```

包装类型隔离更彻底，代价是每次使用都要 `.value`，也不再能直接放进只接受 `string` 的 API。工程上多数前端项目用品牌就够：防止 `OrderId` 传进用户接口。只有在做底层库、并且明确要隐藏表示时，才值得上包装或模块级不透明。

Flow 里的 `opaque type` 是语言特性，定义文件之外看不到底层类型。TypeScript 面试里如果说“不透明类型”，通常指这种意图，以及用品牌或包装去逼近它。

**追问**

- 普通别名什么时候就够了：底层含义相同、只是想让签名更好读时，用别名。两个值不能混用时，才需要品牌或不透明包装。
- 为什么说 TypeScript 品牌只是部分不透明：调用方不能直接用普通字符串创建它，但创建之后仍能按字符串的能力去用。表示并没有真正藏住。

## 76. 如何给 Redux 或 Pinia 写类型？

**先答**

先把 state 的字段、可派发的动作或可调用的 action 写清楚，再让选择器、getter 和页面订阅从这些定义往下推。Redux Toolkit 用 `configureStore`、`createSlice` 推断 `RootState` 和 `AppDispatch`，页面再通过带类型的 hooks 读取。Pinia 用 `defineStore`，setup 写法能从 `ref` 和函数签名自动推出类型，选项写法要把 `state` 返回值标完整。store 里出现 `any`，页面上的类型会一起失效。

**深入**

Redux Toolkit 的常见收口：

```ts
import { configureStore, createSlice, PayloadAction } from '@reduxjs/toolkit';

type UserState = {
  name: string;
  status: 'idle' | 'loading' | 'done';
};

const userSlice = createSlice({
  name: 'user',
  initialState: { name: '', status: 'idle' } as UserState,
  reducers: {
    setName(state, action: PayloadAction<string>) {
      state.name = action.payload;
    },
  },
});

export const store = configureStore({
  reducer: { user: userSlice.reducer },
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

页面不要直接用未加类型的 `useSelector`、`useDispatch`。包一层：

```ts
import { useDispatch, useSelector, TypedUseSelectorHook } from 'react-redux';

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

这样 `state.user.name` 有提示，dispatch 也能对上 thunk 和 action。手写 Redux 时，把 action 收成判别联合，reducer 对 `action.type` 做穷尽检查。不要把整个 action 标成 `AnyAction` 后再到处断言 payload。

Pinia 的 setup store：

```ts
import { defineStore } from 'pinia';
import { computed, ref } from 'vue';

export const useUserStore = defineStore('user', () => {
  const name = ref('');
  const status = ref<'idle' | 'loading' | 'done'>('idle');
  const displayName = computed(() => name.value || '未登录');

  function setName(value: string) {
    name.value = value;
  }

  return { name, status, displayName, setName };
});
```

调用 `useUserStore()` 后，`store.name`、`store.setName` 都能推出来。选项式 store 要给 `state` 写返回类型，`actions` 的参数不要省略，`getters` 依赖 `this` 时注意返回值推断。从 store 解构时用 `storeToRefs`，否则响应式和类型提示都容易丢。

两边共同的原则：

- 状态用明确的联合和对象类型，不用宽字符串包一切
- 异步请求的 loading、error、data 写成可区分的状态，避免三个布尔值互相矛盾
- 持久化、从 `localStorage` 恢复的数据先当 `unknown`，校验后再写入 store
- 模块之间共享的是类型和选择器，页面不要自己复制一份 state 接口

**追问**

- 为什么 `RootState` 要从 `store.getState` 推：手写一份根状态类型，新增 slice 时容易漏改。从 store 推导，注册过的 reducer 会自动出现。
- Pinia 为什么更推荐 setup 写法来配合 TS：`ref`、`computed` 和普通函数的类型都能直接推断，少写一层 `this` 和选项对象。选项写法也能标全，只是样板更多。

## 77. 请求层如何用泛型包一层？

**先答**

请求函数用泛型把响应数据类型留给调用方传入，例如 `request<User>('/api/user')`，页面就能拿到字段提示。更稳的封装会把原始结果先收成 `unknown`，再交给校验函数或 schema，返回 `Promise<User>`。统一的响应外壳、错误类型和超时处理放在这一层，页面不要各自 `as` 一份临时类型。泛型只保留类型关系，不会检查后端真的返回了这些字段。

**深入**

最小可用的写法：

```ts
async function request<T>(url: string, init?: RequestInit): Promise<T> {
  const res = await fetch(url);
  if (!res.ok) {
    throw new Error(`HTTP ${res.status}`);
  }
  return (await res.json()) as T;
}

type User = { id: string; name: string };
const user = await request<User>('/api/user');
```

调用处很干净，但 `as T` 只是告诉编译器“按 User 看”。后端若返回 `{ id: 1 }`，页面读 `user.name` 时类型仍以为是 `string`。

把校验接进泛型：

```ts
async function request<T>(
  url: string,
  parse: (input: unknown) => T,
  init?: RequestInit,
): Promise<T> {
  const res = await fetch(url);
  if (!res.ok) {
    throw new Error(`HTTP ${res.status}`);
  }
  const data: unknown = await res.json();
  return parse(data);
}

const user = await request('/api/user', (input) => UserSchema.parse(input));
```

`T` 从 `parse` 的返回值推断，调用方不必再手写一遍泛型。没有 schema 的过渡阶段，至少把 `json()` 的结果标成 `unknown`，在接口函数里收窄后再返回。

常见还可以再包一层业务外壳：

```ts
type ApiResponse<T> = {
  code: number;
  message: string;
  data: T;
};

function parseEnvelope(input: unknown): ApiResponse<unknown> {
  if (typeof input !== 'object' || input === null) {
    throw new Error('invalid response');
  }
  const data = input as Record<string, unknown>;
  if (typeof data.code !== 'number' || typeof data.message !== 'string') {
    throw new Error('invalid envelope');
  }
  return { code: data.code, message: data.message, data: data.data };
}

async function requestData<T>(url: string, parse: (input: unknown) => T) {
  const body = await request<unknown>(url);
  const envelope = parseEnvelope(body);
  if (envelope.code !== 0) {
    throw new Error(envelope.message);
  }
  return parse(envelope.data);
}
```

分页列表用 `requestData<Page<User>>`，详情用 `requestData<User>`。错误分成网络失败、HTTP 状态码、业务 `code` 三类，类型上不要全部变成 `any`。axios 项目同样给 `get<T>` 的 `T` 接校验，不要只依赖 axios 自己的泛型。

每个接口再导出一个小函数，把路径、参数和解析器收在一起：

```ts
function getUser(id: string) {
  return request(`/api/users/${id}`, (input) => UserSchema.parse(input));
}
```

这里的 `request` 用的是带解析函数的版本。页面只调 `getUser`，返回值就是 `Promise<User>`。路径参数、查询参数也要有类型，避免请求层是泛型、入参却还是随意字符串拼接。

**追问**

- 为什么不建议只写 `request<T>` 再 `as T`：泛型保证的是调用关系和返回值提示，保证不了 JSON 字段真实存在。边界校验才能挡住后端漂移。
- 泛型参数什么时候可以省略：解析函数已经返回具体类型时，`T` 能从实参推出来。只有直接断言响应、又没有上下文时，才需要显式传入。

## 78. 什么是工具类型实现题常考的点？

**先答**

实现题通常不要求背标准库原文，而是看你会不会用映射类型、条件类型、`infer` 和分布式联合。常考 `Partial`、`Required`、`Readonly`、`Pick`、`Omit`、`Record`、`Exclude`、`Extract`、`ReturnType`、`Parameters`，以及浅层和深层的差别。写的时候先说输入约束和失败分支，再用两三行核心类型落地。联合类型会不会被分配，是最容易写错的点。

**深入**

映射类型负责改对象的键和修饰符：

```ts
type MyPartial<T> = { [K in keyof T]?: T[K] };
type MyRequired<T> = { [K in keyof T]-?: T[K] };
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };
type MyRecord<K extends keyof any, V> = { [P in K]: V };
```

`?`、`-?`、`readonly`、`-readonly` 是得分点。`Pick` 要约束 `K extends keyof T`，否则不存在的键会让索引访问变脏。`Omit` 通常写成 `Pick<T, Exclude<keyof T, K>>`。

条件类型和 `infer` 负责从函数、数组、Promise 里抽类型：

```ts
type MyReturnType<T> = T extends (...args: never[]) => infer R ? R : never;
type MyParameters<T> = T extends (...args: infer P) => unknown ? P : never;
type MyElement<T> = T extends readonly (infer U)[] ? U : never;
```

`Exclude`、`Extract`、`NonNullable` 依赖条件类型。检查的是裸类型参数时，传入联合会被分配：

```ts
type MyExclude<T, U> = T extends U ? never : T;
type R = MyExclude<'a' | 'b' | 'c', 'a'>; // 'b' | 'c'
```

不想分配时，把两边包进元组：`[T] extends [U] ? X : Y`。面试里若写出 `T extends U ? T[] : never`，要能说明传入 `string | number` 时得到的是 `string[] | number[]`。

还会追问的细节：

- 这些工具类型默认是浅层的，`Partial<User>` 不会把嵌套对象也变成可选
- `keyof` 用在联合对象上得到的是公共键
- 函数类型遇到联合时，`ReturnType` 的结果是各返回值的联合
- `any` 会破坏很多条件判断，失败分支用 `never` 更干净
- 手写 `Awaited` 要处理嵌套 Promise，以及 thenable 对象

答题顺序建议：先用一句话说这个工具类型做什么，再写实现，最后用一个对象或联合例子验证。能指出浅层限制和分布式行为，比默写标准库注释更加分。

**例子**

实现一个只读的深层版本时，先判断值是不是对象，再递归：

```ts
type DeepReadonly<T> = {
  readonly [K in keyof T]: T[K] extends object ? DeepReadonly<T[K]> : T[K];
};
```

同时说明函数、日期这类对象不要盲目递归，生产代码里还要排除 `Function`、数组的特殊情况。

**追问**

- 为什么 `Exclude` 必须写成裸 `T extends U`：只有裸类型参数才会把联合拆开逐个判断。包进元组后，联合会被当成一个整体，过滤结果会不对。
- 实现题里要不要和标准库一字不差：不必。约束、映射、失败分支讲清楚更重要。标准库为了兼容历史，有的地方用了 `any`，自己写时可以更严。

## 79. 什么是 variance 注解 `in` `out`？

**先答**

TypeScript 4.7 起，可以在泛型参数上写 `in`、`out`、`in out`，标明这个类型参数是只进、只出，还是两边都用。`out T` 表示 `T` 出现在产出位置，类型按协变检查；`in T` 表示出现在消费位置，按逆变检查；`in out T` 表示既读又写，保持不变。注解和实际用法不一致时，编译器会按注解隐含的赋值方向检查并报错。它主要给库作者表达意图，日常业务组件很少手写。

**深入**

```ts
interface Producer<out T> {
  get(): T;
}

interface Consumer<in T> {
  set(value: T): void;
}

interface Box<in out T> {
  get(): T;
  set(value: T): void;
}
```

`Producer<Dog>` 可以赋给 `Producer<Animal>`，因为只往外拿值。`Consumer<Animal>` 可以赋给 `Consumer<Dog>`，因为能处理更宽输入的写入器，拿来写 `Dog` 也安全。`Box` 既能读又能写，`Box<Dog>` 和 `Box<Animal>` 不能互相赋值。

注解写反时，编译器会检查“按这个方向，子类型和父类型是否真能赋值”：

```ts
interface BadConsumer<in T> {
  get(): T; // 报错：返回值位置和 in 矛盾
}

interface BadProducer<out T> {
  set: (value: T) => void; // 报错：函数参数位置和 out 矛盾
}
```

有一个容易忽略的细节：接口里的方法参数在 TypeScript 中按双向兼容处理。`{ set(value: T): void }` 写成方法时，检查会比函数属性 `{ set: (value: T) => void }` 更松。库代码若依赖方差注解把关，参数位置优先写成函数类型属性。

不写注解时，TypeScript 仍会根据结构推断方差。手写注解的价值在于：

- 把“这是生产者还是消费者”写进公开类型，阅读签名就能看懂
- 用法漂移时尽早报错，避免库的泛型悄悄变成不安全的赋值
- 某些复杂类型上，明确方差能减少编译器反复比较结构的成本

业务里看到 `Xxx<out T>`，先把它理解成只读出口；看到 `in T`，理解成只负责接收。不要为了看起来专业，给每个组件泛型都加上注解。先保证 props 和状态类型本身是准确的。

**追问**

- 不写 `in` `out`，方差检查还在吗：在。TypeScript 会按成员位置推断。注解是额外的声明和核对，用来固定对外合同。
- 为什么 `in out` 要写在一起：这个类型参数同时出现在读取和写入位置，两个方向都要成立，结果就是不变。只标 `out` 却还提供 setter，赋值关系会变得不安全。

## 80. TS 和 ESLint 类型规则如何分工？

**先答**

TypeScript 负责类型是否成立：赋值兼不兼容、空值有没有处理、泛型能不能对上。ESLint 负责代码质量和约定：未使用变量、可疑写法、部分依赖类型信息才能发现的问题。`tsc --noEmit` 保证类型合同，`typescript-eslint` 在此之上抓漏掉的 Promise、不安全的 `any` 流动、不必要的断言。两者一起进 CI，谁也不能替代谁。格式问题交给 Prettier 这类工具，不要塞进类型检查。

**深入**

分工可以按问题种类来看：

- 把 `string` 赋给 `number`、可选值直接当对象用：交给 `tsc`
- 变量声明了却没用、`==` 和 `===`、禁止某些语法：交给 ESLint
- `async` 函数忘了 `await`、`Promise` 没有处理：ESLint 的类型感知规则更合适，例如 `@typescript-eslint/no-floating-promises`
- `any` 继续往下传、不安全的成员访问：`no-unsafe-assignment`、`no-unsafe-member-access`
- 类型导入和值导入混用：`consistent-type-imports`，并和 `verbatimModuleSyntax` 对齐
- 无意义的断言、多余的非空断言：`no-unnecessary-type-assertion`、`no-non-null-assertion`

类型感知规则需要解析器读到项目信息：

```js
parserOptions: {
  project: './tsconfig.json',
}
```

它们比普通 lint 慢，因为要跑一遍类型分析。CI 里可以单独开一个任务，不要和最快的格式检查绑死。编辑器里则可以只对当前项目启用。

不要让两边重复到互相打架。`noUnusedLocals` 和 ESLint 的 unused 规则选一边做主即可。`strict` 已经能拦住的空值问题，不必再用自定义 lint 重写一套。反过来，`tsc` 也不会告诉你“这个 Promise 被丢掉了”或“这里的 `any` 来自哪次不安全赋值”，这些要靠 lint。

推荐的流水线：

1. `tsc --noEmit` 或 `vue-tsc --noEmit`，类型失败即停
2. ESLint，基础规则加必要的类型感知规则
3. 单测和必要的运行时校验
4. 禁止把 `@ts-ignore`、`eslint-disable` 当成常规消错手段。确需关闭时用 `@ts-expect-error` 或带原因的局部 disable，并在问题消失后删掉

ESLint 即使开了类型规则，也不是完整的 TypeScript 编译器。它不会替代项目级的声明检查、项目引用和 `strict` 选项。类型能过、lint 能过，只说明静态约定比较整齐；接口数据仍要在边界校验。

**追问**

- 只跑 ESLint、不跑 `tsc` 可以吗：不够。很多赋值错误、泛型错误和声明文件问题，要以 `tsc` 的结果为准。
- 类型感知规则为什么有时在编辑器里不生效：常见原因是 `parserOptions.project` 没配，或当前文件不在该 `tsconfig` 的包含范围内。先确认文件被项目收进去。

## 81. 为什么说类型越窄越好，但不要窄到无法用？

**先答**

类型越贴近真实约束，编辑器提示、重构和穷尽检查就越有用。状态只有几种固定值时，写成联合字面量，比写成 `string` 更能挡住拼写错误和漏处理。窄的边界要停在业务真正允许的范围：值还会扩展、或外部数据本来就不稳定时，硬收成几个字面量，调用处会开始靠断言过关。先按真实合同建模，再用收窄和校验把入口收住。

**深入**

宽类型的问题是检查变弱：

```ts
type Status = string;

function label(status: Status) {
  if (status === 'sucess') return '成功'; // 拼写错误也能通过
  return '其他';
}
```

改成 `'idle' | 'loading' | 'success'` 之后，写错的状态会在编译期暴露，`switch` 也能做穷尽检查。路由名、权限码、组件尺寸这类封闭集合，都适合这样收。

过窄同样会伤可用性。接口以后可能返回新状态，前端却把响应直接标成旧联合，页面只能到处 `as Status`。用户输入、查询参数、本地缓存也一样：它们在进入系统时仍是宽类型，要先校验，再变成窄类型。把 `document.querySelector` 的结果直接标成某个具体元素，也是把“可能拿不到”收没了。

比较稳的分层是：

- 边界：接口、URL、存储，先当 `unknown` 或宽类型，校验后再收窄
- 内部：已经确认过的状态、配置、函数参数，用联合、字面量和明确字段
- 扩展点：插件名、主题键如果允许业务方追加，用带约束的 `string` 或索引签名，并在文档里写清规则

窄类型还要能被正常构造。品牌类型、只读元组、必填字段如果缺少对应的创建函数，调用方就会绕开类型。类型设计要连同“怎么得到这个值”一起考虑。

**例子**

订单状态目前只有 `pending`、`paid`、`closed`。前端把接口字段标成这个联合，列表筛选和详情按钮都能按状态收窄。后来运营要加 `refunding`，旧联合对不上新返回值。正确做法是先改合同和类型，让编译器指出所有 `switch`；在后端尚未全量前，入口校验可以把未知状态落到“未知/处理中”分支，页面内部继续用收窄后的联合。

**追问**

- 为什么 `string` 有时比联合更合适：键来自运行时拼接、第三方扩展或用户自定义时，联合列不全。这时用 `string`，再配合白名单或模板字面量约束格式。
- 窄类型和运行时校验是什么关系：窄类型描述校验通过之后的值。入口不校验，窄类型只是看起来安全。

## 82. 如何处理第三方库类型不完整？

**先答**

先确认库自己有没有带类型，或社区有没有 `@types` 包，再升级到类型和运行时匹配的版本。缺的是个别导出、个别字段时，用模块增强或本地声明补最小合同。整包没有类型时，给这个模块写一份只覆盖项目实际用到的 API 的声明，并在调用处把返回值当外部数据处理。把整个模块标成 `any`，后面所有调用都会失去检查。

**深入**

处理顺序可以固定下来：

1. 看 `package.json` 的 `types`、`typings` 或 `exports` 里有没有类型入口
2. 没有的话查 `@types/包名`，注意版本要和运行时大版本对得上
3. 类型存在但缺字段、缺重载，用模块增强补
4. 完全没有类型，在项目的 `d.ts` 里 `declare module '包名'`
5. 声明只写已经核对过的 API，返回值若来自网络或原生能力，再做运行时判断

模块增强适合“官方类型大体能用，少了项目里真实存在的字段”：

```ts
import 'some-lib';

declare module 'some-lib' {
  interface Options {
    traceId?: string;
  }
}
```

这份文件必须是模块，也就是至少有一个 `import` 或 `export`。要增强的接口必须已经由原模块导出，合并后才会出现在原类型上。字段名写错时，使用处仍可能按错误类型通过，所以要对照源码或文档。

完全无类型时，脚本声明文件更合适：

```ts
// legacy-lib.d.ts
declare module 'legacy-lib' {
  export function run(id: string): { ok: boolean };
}
```

先写成：

```ts
declare module 'legacy-lib';
```

只能消掉“找不到模块”，导入进来的值会变成 `any`。这只适合极短的过渡，并要尽快改成具体声明。

类型和运行时不一致时，优先包一层适配函数：入参、返回值在适配层写清楚，页面只依赖适配层。库升级后，集中改这一层。能给 DefinitelyTyped 或上游补类型时，把本地声明当成临时方案，并在升级依赖时复查这些 `d.ts`。

**追问**

- `@types` 和库自带类型冲突怎么办：通常以库自带类型为准，卸掉过期的 `@types`。两边同时存在时，解析结果取决于 `types`、`exports` 和安装结构，容易出现“本地和 CI 看到的类型不一样”。
- 声明写多了有什么风险：声明了运行时并不存在的函数或字段，编译能过，页面会在调用时失败。补类型按“已验证的最小集合”推进。

## 83. `declare module` 可以做什么？

**先答**

`declare module` 用来描述一个模块的类型，编译器按这份描述检查导入，自己不会生成实现。它常见有三类用途：给没有类型的包补声明，给静态资源后缀补声明，以及给已经存在的模块做增强。写法所在的文件是脚本还是模块，含义不同：脚本里的 `declare module '包名'` 多半是在新建一份模块声明，模块里的同名写法通常是在增强已有模块。

**深入**

给无类型包补声明时，文件顶部不要写 `import` / `export`，让它保持为脚本：

```ts
// types/legacy-lib.d.ts
declare module 'legacy-lib' {
  export function run(id: string): void;
  export const version: string;
}
```

之后 `import { run } from 'legacy-lib'` 就能按这份合同检查。声明里只放项目真正调用的导出，并跟库版本一起维护。

静态资源按后缀声明，构建工具负责真正加载：

```ts
declare module '*.svg' {
  const src: string;
  export default src;
}

declare module '*.module.css' {
  const classes: { readonly [name: string]: string };
  export default classes;
}
```

这样 `import icon from './logo.svg'` 得到字符串，CSS Module 得到类名映射。具体导出形状要和当前打包配置一致：有的项目把 SVG 当成组件，就不能再标成 `string`。

文件本身已经是模块时，`declare module 'vue'` 或 `declare module 'pinia'` 走的是模块增强。它依赖原模块已经能被解析，用来合并接口、补全局组件类型或补路由元信息。原模块不存在时，这种写法会报找不到模块，这时应改回脚本声明。

`declare module` 也可以写成通配，例如 `'theme/*'`。通配范围越大，错误模块名越不容易被发现，能写具体路径时优先写具体路径。

这些声明都要被 `tsconfig` 的 `include` 收进来。类型写完后，运行时仍取决于依赖安装和打包配置；声明描述的是约定，装错包或配错 loader 时，页面照样会失败。

**追问**

- 为什么有的 `declare module 'foo'` 会报找不到模块：当前文件是模块，编译器把它理解成增强。增强要求 `foo` 已经存在。补一个原本没有类型的包时，把声明放到脚本 `d.ts`。
- `declare module '*.png'` 和普通图片导入是什么关系：类型只告诉 TypeScript 导入结果是什么。文件能不能被打包，仍由 Vite、webpack 等配置决定。

## 84. 什么是 ambient 声明？

**先答**

ambient 声明描述的是“运行时已经存在、但这段代码并不负责创建”的值、函数、类或模块。它出现在 `.d.ts` 里，或写在 `declare` 之后，只参与类型检查，编译后不会产出对应的业务实现。全局 SDK、构建注入的常量、宿主环境补齐的 API，都靠它告诉 TypeScript 这些名字可以用。声明必须和真实环境一致，否则检查会放过运行时错误。

**深入**

```ts
// globals.d.ts
declare const APP_VERSION: string;
declare function report(event: string, payload?: unknown): void;

interface Window {
  __APP_CONFIG__: { apiBase: string };
}
```

`APP_VERSION` 可能来自打包时的 `define`，`report` 可能来自页面先加载的脚本。TypeScript 看到 `declare` 后，允许代码引用这些名字，但不会生成赋值或函数体。

ambient 常见形态：

- `declare const` / `declare function` / `declare class`：全局值
- `declare module 'xxx'`：模块
- `declare namespace`：老式全局库或与值合并的命名空间
- `declare global`：在模块文件里把声明送回全局

`.d.ts` 文件本身就处于 ambient 上下文，描述外部值时通常不必再给 `interface` 补实现。脚本声明文件里的接口会进入全局；带了 `import` / `export` 的声明文件是模块，里面的类型要 `export` 后才能被别人导入。普通 `.ts` 文件里如果要描述外部值，才需要显式 `declare`。已经写出函数体的实现，不能再标成 ambient。

和普通类型别名不同，ambient 值声明会进入值空间：代码可以调用 `report()`。只写 `type Report = ...` 只能用在标注位置。

项目里要把这类声明集中管理，并纳入编译。页面启动时仍建议检查关键全局量是否真的注入成功，因为声明不会在运行时创建 `window.__APP_CONFIG__`。

**追问**

- ambient 声明和普通 `const` 有什么差别：普通 `const` 既有类型也有值；ambient 只登记类型，值必须由别处提供。
- 为什么模块里改 `Window` 要 `declare global`：模块有自己的作用域，直接写 `interface Window` 会留在当前模块里，合并不到全局的 `Window`。

## 85. TS 编译报错和运行报错怎么区分处理？

**先答**

编译报错发生在类型检查阶段，说明代码、声明或 `tsconfig` 对不上，应在合并前改类型或改实现。运行报错发生在页面真正执行时，常见原因是空值、接口数据和类型不一致、环境缺少 API。红线先按类型问题处理，确认是声明过期或第三方类型缺失后，再补声明或收窄。用断言把编译错误压掉，问题会改头换面出现在运行时。

**深入**

编译报错的处理路径：

1. 看错误落在业务代码、生成类型，还是 `node_modules` 的声明
2. 业务代码对不上，改实现或改自己维护的类型
3. 第三方声明过期，升级依赖或补增强
4. 构建能过、只有 `tsc --noEmit` 失败，说明转译工具没做类型检查，CI 要单独跑类型检查

运行报错的处理路径：

1. 用 source map 回到 TypeScript 源码位置
2. 看失败值到底是 `undefined`、结构不对，还是环境 API 不存在
3. 追溯到入口：请求层、路由参数、本地存储、第三方回调
4. 补运行时校验和兜底，再回头修正类型，避免同类问题再次漏进内部

两类错误经常成对出现。编译期放过了 `as User`，运行期读 `user.profile.name` 就会炸。反过来，类型写得过严、和真实可选字段不符，开发阶段会报错，这是检查在工作，应改类型让它反映真实合同。

还有一类“编译不报、运行也不立刻炸”的问题：字段悄悄变成 `undefined`，页面展示空白。这类问题要靠边界校验、日志和接口契约测试发现，单靠 `tsc` 不够。

处理原则上，编译错误是合并门禁；运行错误按缺陷修。临时为了发版关掉严格检查，会让两类问题都更难定位。

**追问**

- 为什么本地没有红线，CI 却类型失败：本地可能没跑 `tsc`，或 `skipLibCheck`、`include` 范围和 CI 不一致。类型检查命令和配置要以仓库里的脚本为准。
- 运行报错但类型看起来没问题，先查哪里：先查边界数据。类型擦除之后，接口多返回、少返回、把数字变成字符串，编译器都看不见。

## 86. 什么是类型覆盖率或严格度治理？

**先答**

类型覆盖率用来观察代码里有多少标识符已经有明确类型，常见统计会把 `any`、隐式 `any` 算作未覆盖。严格度治理管的是另一层：`strict` 及相关开关有没有打开，新增代码还能否继续引入逃逸。数字用来发现回退，规则用来阻止继续变差。治理要分新代码和旧代码，先锁住增量，再按模块清理遗留的 `any`、过宽断言和忽略注释。

**深入**

覆盖率工具扫描的是类型检查后的符号。一个值被标成 `any`，或在未打开 `noImplicitAny` 时被推断成 `any`，覆盖率就会下降。它适合做趋势：这次合并之后，未覆盖点是增加了还是减少了。它不证明业务类型一定正确，把 `any` 改成错误的断言，覆盖率也可能上升。

严格度治理通常包括这些门禁：

- 打开 `strict`，至少保证 `noImplicitAny`、`strictNullChecks`
- CI 执行 `tsc --noEmit`，失败不能合并
- ESLint 限制显式 `any`、`@ts-ignore`，必要时要求公共函数写清参数和返回值
- 新增文件默认按当前最严标准，旧目录用清单限期收紧

老项目一次开到最严，错误会多到无法推进。更稳的做法是先加覆盖率和 `any` 统计，给遗留问题建基线；新合并不得让基线变差；再按请求层、公共组件、核心页面的顺序清理。每收紧一项编译选项，都单独提交，方便回滚和定位。

治理看板可以同时看这些量：显式 `any` 数量、忽略注释数量、类型检查耗时、第三方声明缺失的模块。覆盖率百分比只是入口，真正要降的是能绕过检查的逃逸点。

**例子**

仓库整体覆盖率 86%，其中请求层大量 `as any`。如果只要求“全库到 90%”，业务页面补几个简单标注就能达标，入口仍然漏数据。更有效的规则是：请求层和公共类型包禁止 `any`，全库覆盖率不得低于基线，新增忽略注释必须在评审里写原因。

**追问**

- 覆盖率到 100% 是否就够了：不够。错误的类型、过宽的 `string`、被断言骗过的返回值，都可以显示为已覆盖。还要看严格开关、边界校验和关键路径的类型是否表达了真实合同。
- 为什么先治理新增代码：增量每天都在产生。先让新代码不再引入逃逸，存量才有机会下降；只回头清理、入口继续放宽，治理会反复。

## 87. 为什么说不要用 `@ts-ignore` 当常规手段？

**先答**

`@ts-ignore` 会跳过下一行的类型检查，而且下一行已经没有错误时，这条注释仍会留着。它把红线藏起来，类型关系并没有修好。重构、升级依赖之后，附近新出现的错误也可能被一起盖住。业务代码里应改类型、补声明或做收窄。确实需要暂时压制时，用 `@ts-expect-error`，并写明原因和清理条件。

**深入**

```ts
// @ts-ignore
save(user.profile.name);
```

如果这里报错是因为 `profile` 可能为空，正确处理是先判断再读取，或把类型改成真实的可选结构。ignore 之后，`profile` 为空时运行时照样失败，编辑器也不再提醒。

它不适合作为常规手段，原因有这些：

- 作用范围是下一行，一行里有多个错误时，可能被一起吞掉
- 错误消失后注释继续沉默，评审很难发现它已经过期
- 复制代码时，忽略注释会跟着扩散
- 覆盖率和严格度治理会被这些“看起来能编译”的文件干扰

`@ts-expect-error` 要求下一行此刻必须真的有错。类型修好后，这条指令自己会报“未使用”，逼着作者删掉。类型测试、第三方声明明显过期的过渡期，可以用它，并留下后续任务。

工程上可以：

- ESLint 禁止 `@ts-ignore`，或要求改成 `@ts-expect-error`
- 代码评审把这类注释当成缺陷，问清何时去掉
- 第三方类型问题优先补声明，把压制限制在升级窗口内

压制注释解决的是“先让编译通过”。类型系统要提供的是“这里的值为什么可以这样用”。两者不能互相替代。

**追问**

- 为什么升级依赖后 `@ts-ignore` 特别危险：原来那一行的错误可能已经变了，注释仍按旧位置生效，新的不匹配会被继续隐藏。
- 类型测试为什么更常用 `@ts-expect-error`：测试要证明某种写法必须失败。将来类型被放宽、这行不再报错时，测试应当失败，这样才能提醒维护者。

## 88. 如何给 monorepo 共享类型？

**先答**

把多个应用都要遵守的合同收进独立的类型包或共享包，应用只引用，不各自复制一份接口模型。包的导出要稳定，类型尽量只从源类型或接口 schema 生成。应用内部的页面状态、组件 props 留在各自仓库目录，避免共享包变成杂物间。版本、构建顺序和 `tsconfig` 引用要能保证：共享类型一改，所有消费方一起被检查到。

**深入**

共享范围先划清：

- 适合共享：接口 DTO、错误码、跨应用事件、设计 token 名、权限码
- 留在应用内：页面 ViewModel、仅某个端使用的表单状态、组件内部 props

一个常见结构是 `packages/shared-types`，只导出类型和少量常量：

```ts
// packages/shared-types/src/user.ts
export type UserDTO = {
  id: string;
  name: string;
};

export type UserId = UserDTO['id'];
```

应用侧：

```ts
import type { UserDTO } from '@repo/shared-types';
```

包的 `package.json` 写好 `types` 或 `exports`，保证解析到声明文件或源码。纯类型包在运行时几乎没有 JS，消费方用 `import type`，避免打包器去加载空模块。

monorepo 里还要注意：

- 用 workspace 协议引用本地包，避免应用装到 registry 上的旧版本
- 需要项目引用时，打开 `composite`，让 `tsc -b` 按依赖顺序构建
- 路径别名 `paths` 只能解决编辑器跳转，发布和类型解析仍要以包导出为准
- 前后端同仓时，优先从 OpenAPI 或共享 schema 生成类型，生成物进版本管理或在 CI 里生成后做 diff

共享类型变更按合同变更处理。改字段名属于破坏性变更，要同时改所有消费方，或先做兼容期。不要在某个应用里再声明一个同名 `UserDTO` 把差异藏起来。

**例子**

订单状态在管理端和 C 端各写了一份 `'paid' | 'closed'`。后来只改了管理端，C 端筛选条件仍按旧值工作。把状态联合放到共享包后，两端的 `switch` 都会在漏改时失败，发布前就能发现。

**追问**

- 共享包要不要把运行时代码和类型放一起：合同相关的常量、校验函数可以和类型放在同一包，保证值和类型一起更新。UI 组件、应用配置不要塞进去。
- 为什么不要让应用直接引用另一个应用的源码类型：这会把发布边界打穿，类型变更的影响面也说不清。跨应用合同只通过共享包暴露。

## 89. 什么是契约测试对前端类型的补充？

**先答**

TypeScript 检查的是前端自己写下的类型和代码是否一致。契约测试检查的是提供方给出的真实响应、事件或 schema，是否仍符合双方约定的结构。后端改了字段、类型没重新生成、或者生成了类型但线上返回又变了，契约测试能在联调或 CI 里失败。它补的是“外部世界有没有守约”，类型补的是“前端有没有按约使用”。

**深入**

前端把用户接口标成：

```ts
type UserDTO = {
  id: string;
  name: string;
};
```

只要代码按这个类型读写，`tsc` 就会通过。后端如果把 `name` 改成 `nickname`，前端仓库里的类型不会自动变化，页面要到运行时才出问题。

契约测试会拿约定去核对真实样本：

- 用 OpenAPI、JSON Schema 或 Pact 一类工具描述请求和响应
- 在 CI 里请求测试环境，或校验提供方发布的契约文件
- 缺字段、类型变化、枚举值超出约定时失败
- 前端再根据通过的契约生成或更新 TypeScript 类型

它和单元测试的差别在对象。单元测试验证前端函数在给定输入下的行为；契约测试验证协作双方的数据形状。它也不能替代运行时校验：测试环境通过，不代表每一个生产响应都合格，入口仍要把未知数据收成 `unknown` 再检查。

落地时注意样本要覆盖成功、空列表、可选字段缺失这些真实分支。只拿一份理想 JSON 做快照，契约会显得很稳，字段一旦变成可选就漏掉。契约失败要能指出是哪个字段、哪个接口版本，前端才能决定是改类型、做兼容，还是推动提供方回滚。

**追问**

- 有了契约测试，前端还要不要运行时校验：要。契约测试覆盖的是发布和联调阶段的样本，页面每次拿到的响应仍可能异常。校验负责单次请求，契约负责双方约定是否还成立。
- 契约和 TypeScript 类型如何避免各写一份：以 schema 或契约文件为源头生成类型。手写类型只作为生成链路尚未接通时的过渡。

## 90. TS 项目里如何处理 JSON 模块？

**先答**

打开 `resolveJsonModule` 后，可以用 `import` 加载 JSON，TypeScript 会按文件内容推断类型。推断结果偏宽：字符串是 `string`，数组是普通数组，不会自动收成字面量或元组。小型静态配置可以这样用，再交给业务类型或 `satisfies` 做一次核对。配置需要注释、复用计算，或字段必须是固定联合时，改成 TypeScript 模块更合适。JSON 来自外部文件或接口时，导入类型不能代替运行时校验。

**深入**

```json
{
  "name": "hello",
  "count": 1,
  "tags": ["a", "b"]
}
```

```ts
import data from './sample.json';

data.name;  // string
data.count; // number
data.tags;  // string[]
```

`data.name` 不会是 `'hello'`。需要字面量时，把 JSON 收成业务类型，或把稳定配置改写成 `as const` 的 TS 对象。`as const` 只能用在字面量上，不能直接写在导入绑定上。

`tsconfig` 常见组合：

```json
{
  "compilerOptions": {
    "resolveJsonModule": true,
    "esModuleInterop": true
  }
}
```

`esModuleInterop` 或 `allowSyntheticDefaultImports` 能让默认导入的写法更顺。`module` 为 `nodenext` 时，还要按当前 Node 和 TypeScript 的要求处理 JSON 导入属性，并确认编译产物真的能被运行时加载。打包器项目通常由 Vite、webpack 处理 JSON，类型配置仍要和构建结果一致。

使用上可以这样选：

- 只读静态表、且能接受宽推断：导入 JSON，再标注到明确类型
- 需要键名联合、字面量状态：改成 TS 模块，用 `as const satisfies`
- 运行时下载的 JSON：`JSON.parse` 的结果先当 `unknown`，校验后再用

JSON 没有注释，也没有 `undefined`。同一份配置既给构建脚本读、又给 TypeScript 当模块时，要确认两边解析到的是同一文件，避免类型看到的内容和运行时加载的内容分叉。

**追问**

- 为什么 JSON 数组推断不成元组：JSON 模块按普通值推断，数组长度和元素字面量都会放宽。需要固定位置时，在 TS 侧标注元组，或改用 TS 配置。
- 导入 JSON 后还要不要写接口：字段会被业务代码读取时，建议有一份明确类型，避免 JSON 里多一个字段、少一个字段时，使用处的推断跟着悄悄变化。

## 91. 什么是 `satisfies` 和索引签名一起用时的注意点？

**先答**

`satisfies` 会检查值是否符合目标类型，同时保留这个值自己推断出来的类型。目标类型如果是 `Record<string, T>` 或带索引签名的接口，检查按“每个值都符合 `T`”来做，推断结果仍是那个带具体键名的对象。后面再用普通 `string` 去读，可能报没有索引签名。已知字段应写成明确属性；既要校验又要按动态键访问时，检查通过后再交给带索引的类型，或把动态表和固定字段拆开。

**深入**

```ts
const palette = {
  red: '#f00',
  green: '#0f0',
} satisfies Record<string, string>;

palette.green.toUpperCase(); // 可以，green 仍在
// palette['blue'];          // 报错：推断类型上没有这个键，也没有索引签名
```

`satisfies Record<string, string>` 保证每个值都是字符串，但 `palette` 的类型仍是 `{ red: string; green: string }`。这正是它能保住具体键的原因。动态键要先收窄成 `keyof typeof palette`，或把对象交给 `Record<string, string>` 再按字典读取。

如果一开始就标注成字典：

```ts
const paletteMap: Record<string, string> = {
  red: '#f00',
  green: '#0f0',
};
```

`paletteMap.green` 能读，键名提示会变弱。打开 `noUncheckedIndexedAccess` 后，索引读取还会带上 `undefined`，连已知键也可能要先判断。固定配置优先保住具体键，动态字典再单独建模。

还有几处容易踩的点：

- 对象字面量的属性仍会按常规拓宽，`'#f00'` 会变成 `string`。需要字面量时写成 `as const satisfies ...`
- 目标类型写成带索引签名的接口时，每个值都要能赋给索引值类型。索引值是 `string` 时，混进数字或布尔会报错
- 事件处理表不要图省事写成 `Record<string, (event: Event) => void>`。`satisfies` 按函数参数检查时，`(event: MouseEvent) => void` 不能赋给接收 `Event` 的函数，因为回调参数是逆变的。事件名固定时，直接 `satisfies` 具体的事件映射
- 索引签名会让多余属性检查变松，拼写错误的键只要值类型碰巧对得上，就可能被当成动态键放过。已知 token、已知路由应写成具名属性

**例子**

主题对象既有 `primary`、`bg`，又允许业务扩展若干自定义色。把已知 token 写成接口字段，自定义色放到单独的 `Record<string, string>`，再用 `satisfies` 分别检查。读取 `theme.primary` 时类型明确，扩展色走字典 API，拼写错误也不会混进必填 token。

**追问**

- `satisfies` 之后为什么 `Object.keys` 遍历再取值会报错：`Object.keys` 得到 `string[]`，而推断后的对象没有 `string` 索引。先把键收成 `keyof typeof obj`，或提供一个按键读取的函数。
- 固定字段为什么不直接写进带索引签名的接口：索引签名表示“还可能有其他键”。必填字段、可选字段和动态字段的检查规则不同，拆开后错误信息也更好读。

## 92. `NoInfer` 解决什么类型推断问题？

**先答**

泛型推断会从所有能提供线索的参数位置收集类型。某个参数本应只接受“已经推断出来的类型”，却反过来把泛型撑宽时，错误值也能通过检查。`NoInfer<T>` 告诉编译器：这个位置使用 `T`，但不要从这里推断 `T`。它适合默认值、备选项、回调参数这些“跟着前面的输入走”的位置。TypeScript 5.4 起可以直接使用这个内置类型。

**深入**

```ts
function createStreetLight<C extends string>(colors: C[], defaultColor?: C) {
  return defaultColor ?? colors[0];
}

createStreetLight(['red', 'yellow', 'green'], 'blue');
```

调用时，`colors` 希望 `C` 是 `'red' | 'yellow' | 'green'`，`defaultColor` 又提供了 `'blue'`。编译器为了让调用成立，会把 `C` 推断成这四个字符串的联合，于是 `'blue'` 被接受了。默认色已经不在灯的颜色列表里，类型却没有拦住。

把第二个参数标成 `NoInfer<C>`：

```ts
function createStreetLight<C extends string>(
  colors: C[],
  defaultColor?: NoInfer<C>,
) {
  return defaultColor ?? colors[0];
}

createStreetLight(['red', 'yellow', 'green'], 'red');  // 可以
// createStreetLight(['red', 'yellow', 'green'], 'blue'); // 报错
```

现在 `C` 只从 `colors` 推断，`defaultColor` 必须是列表里已有的颜色。

同类场景还有：

- 列表项类型由数组决定，fallback 只能是同类型的值
- 初始状态决定 `T`，后续 patch 只能改 `T` 里已有的字段
- 事件名由事件表决定，监听函数的参数跟着事件名走，避免从回调再反推一遍把事件名撑宽

`NoInfer` 只影响推断，不改变运行时。该位置的值仍然要符合最终得到的 `T`。如果所有参数都套上 `NoInfer`，泛型可能失去推断来源，调用方就得显式传入类型参数。通常只封住那些“不该提供新线索”的位置。

它和 `const` 类型参数解决的问题不同。`const` 类型参数让推断结果保持字面量；`NoInfer` 决定哪些参数有资格参与推断。两者可以一起用：先从配置数组得到窄联合，再禁止默认值把联合撑开。

**追问**

- 为什么不直接把默认值参数写成具体联合：具体联合要在函数定义时写死。颜色列表由调用方传入时，只能用泛型接住这次调用的集合，再用 `NoInfer` 约束默认值。
- `NoInfer` 会不会让合法调用也报错：默认值如果确实属于已推断的 `T`，检查会通过。报错说明这个值并不是当前 `T` 的成员，或 `T` 还需要从别处补全推断。

## 93. `const` type parameter 有什么用？

**先答**

泛型函数默认会按可变值来推断：数组变成 `string[]`，对象属性里的字面量也可能拓宽成 `string`。在类型参数前加上 `const` 后，这次调用会按 `as const` 的方式推断，数组收成只读元组，字面量得以保留。调用方不必再写 `as const`，函数仍能从实参得到窄类型。TypeScript 5.0 起支持这种写法，适合路由表、枚举列表、配置工厂这类要把传入值收成联合的 API。

**深入**

```ts
function getNames<T extends readonly string[]>(names: T) {
  return names;
}

function getNamesExactly<const T extends readonly string[]>(names: T) {
  return names;
}

getNames(['a', 'b']);        // string[]
getNamesExactly(['a', 'b']); // readonly ['a', 'b']
```

没有 `const` 时，`['a', 'b']` 按普通数组推断，元素拓宽成 `string`。加上 `const` 后，`T` 变成 `readonly ['a', 'b']`，后面可以写出：

```ts
type Name = T[number]; // 'a' | 'b'
```

对象和嵌套数组也会一起收窄，并带上只读：

```ts
function identity<const T>(value: T) {
  return value;
}

identity({ status: 'idle', tags: ['x'] });
// { readonly status: 'idle'; readonly tags: readonly ['x'] }
```

适合使用的 API：

- 接收一组字面量，再返回这些字面量的联合
- 根据传入的配置对象推导键名
- 希望调用方少写 `as const`，又要保住元组长度和字面量

需要注意：

- 它只影响推断，运行时数组仍可被修改，除非另外冻结
- 推断结果带 `readonly`，后续如果要交给可变数组参数，类型上会拦住
- 空数组会推断成 `readonly []`，元素类型是 `never`，调用处要避免把空列表传给还依赖元素联合的逻辑
- 类型参数如果已经有很宽的上下文，最终类型仍受上下文影响。`const` 改变的是“从实参推断”这一步

它和普通 `as const` 的差别在责任位置。`as const` 写在调用方；`const` 类型参数写在函数定义上，所有调用都能获得同样的窄推断。函数内部如果本来就要按可变数组处理，就不必加 `const`。

**追问**

- 为什么返回的元组是只读的：`const` 推断按 `as const` 处理，数组字面量会变成只读元组。调用方若需要可变副本，应自己拷贝一份再改。
- `const T` 和 `T extends readonly string[]` 能否一起写：能。约束负责保证元素是字符串，`const` 负责让这次传入的具体字面量留下来。

## 94. `exactOptionalPropertyTypes` 会改变哪些写法？

**先答**

打开后，`name?: string` 表示这个键可以省略，或者写成 `string`。再写 `{ name: undefined }` 会报错。类型为 `string | undefined` 的变量，也不能直接塞进这个可选字段。`Partial` 造出来的可选字段遵守同一规则。函数可选参数仍然允许显式传入 `undefined`。这个开关要求同时打开 `strictNullChecks`，适合要把“没传字段”和“传了空值”分开的项目。

**深入**

默认配置下，可选属性和显式 `undefined` 比较宽松：

```ts
type User = { name?: string };

const a: User = {};
const b: User = { name: undefined }; // 默认可以
```

打开 `exactOptionalPropertyTypes` 后，`b` 会失败。错误信息会提示：如果业务确实允许把该字段写成 `undefined`，就把属性改成 `name?: string | undefined`。

日常写法会跟着变：

```ts
function update(patch: { nickname?: string }) {}

const nickname: string | undefined = loadNickname();
// update({ nickname }); // 打开后失败

if (nickname !== undefined) {
  update({ nickname });
} else {
  update({});
}
```

也可以按条件展开：

```ts
update({
  ...(nickname !== undefined ? { nickname } : {}),
});
```

`Partial<User>` 同样不能再把可选字段赋成 `undefined`。更新接口如果用 `Partial` 表示“只提交要改的字段”，提交前应去掉值为 `undefined` 的键，避免把“不改”写成“写成空”。

函数参数要分开看：

```ts
function f(name?: string) {}
f();
f(undefined); // 打开 exactOptionalPropertyTypes 后仍然可以
```

对象属性和函数参数的规则不同。对象更强调键在不在；可选参数本来就允许调用时省略，显式传 `undefined` 仍被接受。

和 JSON、表单的关系也更清楚。`JSON.stringify` 会丢掉 `undefined` 字段，接收方看到的是键缺失。打开这个开关后，类型会推动你在序列化前决定：省略字段，还是改成后端约定的 `null`。

老项目里大量存在 `{ x: maybeUndefined }` 时，一次打开会产生很多错误。可以先在新包、新目录打开，或先把真正允许空值的字段改成 `T | undefined`，再收紧其余可选字段。

**追问**

- 什么时候该把字段写成 `name?: string | undefined`：调用方确实会显式传入 `undefined`，并且这个值和“省略字段”在业务上等价时。若两者含义不同，继续保持 `name?: string`，空值用 `null` 或单独字段表达。
- 读取可选属性的类型会不会变：读取时仍然可能得到 `undefined`，因为键可以不存在。这个开关主要收紧写入，避免把“值可能为空的变量”直接写进“本应省略或给确定值”的字段。

## 95. `isolatedDeclarations` 对库作者意味着什么？

**先答**

`isolatedDeclarations` 要求每个导出的类型都能根据当前文件的表面写法确定，声明生成不必再靠完整推断去还原实现细节。打开后，库作者要给导出函数、方法等补上显式类型，部分无法就地推断的导出值也要标注。这样声明文件可以按文件生成，oxc 这类工具也能更快产出 `.d.ts`。对使用方来说，公共 API 的类型会更明确，库内部实现变化也不容易悄悄改掉导出类型。它需要配合声明生成，通常和 `declaration` 一起开。

**深入**

```ts
export function add(a: number, b: number) {
  return a + b;
}

const internal = { a: 1 };
export const config = internal;

export function load() {
  return { ok: true as const, data: [1, 2, 3] };
}
```

在 `isolatedDeclarations` 下，这三段都会失败：`add` 缺少返回值类型，`config` 的类型来自另一个变量，`load` 返回的数组不是 `as const` 数组，声明生成器无法在不看完整检查的情况下稳定写出类型。改法是把公共合同写出来：

```ts
export function add(a: number, b: number): number {
  return a + b;
}

export const config: { a: number } = internal;

export function load(): { ok: true; data: number[] } {
  return { ok: true, data: [1, 2, 3] };
}
```

库作者会直接感受到这些约束：

- 导出函数、导出方法要写返回值类型
- 导出变量如果来自其他绑定、函数调用或不够平凡的表达式，要写类型
- 简单字面量、对象字面量、`as const` 数组通常仍可推断
- 类的公共字段有的可以推断，公共方法仍要写清返回值
- 只在文件内部使用的值，可以继续依赖推断

这对发布流程的意义是：声明生成不必先做一遍完整的跨文件类型分析，构建可以更快，也更容易和其他转译工具对齐。代价是公共 API 必须把类型写在表面上，不能靠“反正 `tsc` 能推断出来”。

应用项目如果并不对外发布 `.d.ts`，收益较小，不必为了这个开关给所有函数补返回值。组件库、工具库、monorepo 里要给其他包消费的包，更适合打开。打开前先让 `declaration` 或 `emitDeclarationOnly` 能正常产出，再按报错补公共类型。

**追问**

- 为什么内部函数可以不写返回值，导出函数却要写：内部类型可以留给完整类型检查去推断。隔离声明生成只能看当前文件的导出表面，导出合同必须当场写明。
- 打开后还要不要跑 `tsc`：要。`isolatedDeclarations` 保证的是声明能按文件生成，业务类型对不对、实现有没有遵守这些标注，仍要靠完整类型检查。

## 96. `verbatimModuleSyntax` 对导入写法有什么影响？

**先答**

打开后，导入导出按字面意思处理：带 `type` 的导入会在转译时删掉，不带 `type` 的导入会保留下来。只在类型位置使用的名字，必须写成 `import type` 或 `import { type User }`，否则报错。类型再导出也要写成 `export type`。这样 esbuild、swc 这类按文件转译的工具，不必分析整个类型系统，也能正确去掉类型导入、留下运行时导入。项目需要使用 ES 模块语法，并和 `module`、`package.json` 的模块类型对齐。

**深入**

```ts
import { User, VERSION } from './user';
```

如果 `User` 只是类型，`verbatimModuleSyntax` 会要求改成：

```ts
import { type User, VERSION } from './user';
// 或
import type { User } from './user';
import { VERSION } from './user';
```

`import type` 进来的名字只能用于标注，不能 `new`，也不能当函数调用。一个名字既是值又是类型时，例如 `class`，用普通导入。

再导出同样要区分：

```ts
export type { User } from './user';
export { VERSION } from './user';
```

只把类型 `User` 写成 `export { User }`，打开该开关后会报错。副作用导入 `import './setup'` 会原样保留，因为它本来就为了运行时执行。

它替代的是更早的 `importsNotUsedAsValues`、`preserveValueImports` 组合。旧选项会按“这个名字有没有被当成值用过”来决定删不删导入；新选项要求作者在写法上标明。单文件转译看不到其他文件的类型信息，只有语法上的 `type` 标记是可靠的。

还要注意模块环境：

- 文件要按 ES 模块来写 `import` / `export`
- `module` 若仍按 CommonJS 处理，同时又打开这个开关，会出现“当前文件不能使用 ES 导入导出”一类错误
- `package.json` 的 `type` 字段、文件扩展名要和 TypeScript 的模块判断一致

应用代码可以按这个顺序改：先把纯类型导入改成 `import type`，再打开开关，让剩余漏网的混合导入在编译期暴露。改完后抽查构建产物，确认类型导入已经消失，值导入还在。

**追问**

- 为什么普通 `import { User }` 在只开 `tsc` 时常常也能编过：`tsc` 做完整类型检查后，知道 `User` 是纯类型，产出时可以删掉。生产构建若改走按文件转译，这行可能被留下来，运行时再去加载一个并不存在的值导出。
- `verbatimModuleSyntax` 和 `isolatedModules` 是什么关系：`isolatedModules` 要求每个文件都能单独转译。`verbatimModuleSyntax` 进一步规定类型导入必须带 `type`，让单文件转译时的删除规则变得确定。

## 97. 如何给 CSS 变量和主题 token 写类型？

**先答**

先把设计 token 收成一份只读对象或明确接口，键名用联合类型限制。CSS 变量名用模板字面量写成 `` `--${Token}` ``，读写时就不会漏掉前缀。变量的值在运行时是字符串，类型里按字符串或更具体的 CSS 值约束。React 的 `style` 对象若还不接受 `--*` 字段，就扩展 `CSSProperties`，或改用 `setProperty`。主题切换时，各套主题共用同一组 token 键，避免某个主题少字段。

**深入**

```ts
const tokens = {
  colorPrimary: '#1677ff',
  colorBg: '#ffffff',
  spaceMd: '16px',
} as const;

type TokenName = keyof typeof tokens;
type CssVarName = `--${TokenName}`;

function setToken(el: HTMLElement, name: TokenName, value: string) {
  el.style.setProperty(`--${name}`, value);
}

function readToken(name: CssVarName) {
  return getComputedStyle(document.documentElement)
    .getPropertyValue(name)
    .trim();
}
```

`as const` 让 `TokenName` 成为 `'colorPrimary' | 'colorBg' | 'spaceMd'`。`setToken` 只接受这些名字，拼接时自动补上 `--`。读取函数要求传入已经带前缀的变量名，避免把 token 名和 CSS 变量名混用。

主题可以写成同一套键：

```ts
type Theme = Record<TokenName, string>;

const light: Theme = {
  colorPrimary: '#1677ff',
  colorBg: '#ffffff',
  spaceMd: '16px',
};
```

少写一个键会在编译期失败。若 token 很多，用 `satisfies Record<TokenName, string>` 检查每套主题，同时保留具体色值字面量。

React 里常见写法：

```ts
import type { CSSProperties } from 'react';

declare module 'react' {
  interface CSSProperties {
    [key: `--${string}`]: string | number | undefined;
  }
}

const style: CSSProperties = {
  color: 'var(--colorPrimary)',
  '--colorPrimary': '#1677ff',
};
```

是否需要这段扩展，取决于当前 `@types/react` 和 `csstype` 版本。有的版本已经允许自定义属性，有的版本会把 `'--colorPrimary'` 当成多余属性。以项目里的实际检查结果为准。

值的约束可以按类别收紧：颜色用约定格式，间距用 `` `${number}px` ``。`getComputedStyle` 读回来的计算值仍是字符串，展示或再计算前按字符串处理。token 名变更时，先改源头对象，让联合类型把所有读写点一起带出来。

**追问**

- 为什么不把所有 CSS 变量都收成 `string`：`string` 挡不住 `--colorPrimry` 这种拼写错误。已知 token 用联合，真正动态的第三方变量再单独放宽。
- 主题对象为什么要用同一组键：组件按 token 名读取。某个主题缺键时，运行时会拿到空字符串，页面样式会静默回退。同一组键让缺失变成类型错误。

## 98. `satisfies` 和类型断言在配置对象上怎么选？

**先答**

配置对象优先用 `satisfies` 或普通类型标注，让编译器检查字段和值。`satisfies` 会核对配置是否符合约定，同时保留对象自己推断出来的键名和更具体的值类型，适合路由表、主题、权限映射。类型断言 `as Config` 会把值改看成目标类型，缺字段、错类型也可能被放过。只有在编译器无法根据代码判断、并且你已经用运行时手段确认过时，才考虑断言。需要字面量时，写成 `as const satisfies Config`。

**深入**

```ts
type RouteMap = Record<string, `/${string}`>;

const routes = {
  home: '/',
  user: '/users',
} as const satisfies RouteMap;

routes.user; // '/users'
type Path = (typeof routes)[keyof typeof routes];
```

这里 `satisfies RouteMap` 保证每个值都是以 `/` 开头的路径，`as const` 保住 `'/users'` 这个字面量。后面可以从 `routes` 推导路径联合。

三种写法的差别：

```ts
const a = { home: '/', user: '/users' } as RouteMap;
const b: RouteMap = { home: '/', user: '/users' };
const c = { home: '/', user: '/users' } satisfies RouteMap;
```

- `as RouteMap`：按断言处理。缺字段、错类型都可能被放过，后续也只按 `RouteMap` 来看
- `: RouteMap`：会做检查，但 `b.home` 的类型变成目标类型里的值类型，键名提示也按 `Record` 走
- `satisfies RouteMap`：会做检查，`c.home` 仍保留推断结果

配置对象最怕两件事：字段写错却被断言放过，以及标注之后具体键消失，调用处再也无法按 `'home'` 取值。`satisfies` 同时处理这两件事。

仍然适合标注的情况：这个值接下来就要按宽类型传递，调用方只把它当字典用。这时直接 `: RouteMap` 更直白。

不适合断言的情况：配置是手写的，字段完全可以检查；或者断言只是为了消掉多余属性报错。拼写错误应改名，或把确实存在的字段补进类型。

`satisfies` 也不做运行时校验。配置如果来自 JSON 导入或远程下发，先校验，再考虑要不要用类型核对转换后的结果。

**追问**

- 为什么配置对象不直接 `as const` 就结束：`as const` 只收窄字面量并加上只读，不检查值是否符合业务约定。路径少了开头的 `/`、颜色写成数字，单靠 `as const` 不一定能按配置合同拦住。
- `as const satisfies` 的顺序能不能反过来：写成 `satisfies Config as const` 会报错，因为 `as const` 只能作用在字面量等少数表达式上。要同时检查和收窄时，写成 `as const satisfies Config`。

## 99. 为什么库的 `public API` 不该直接导出推断出来的复杂类型？

**先答**

推断类型跟着实现走。函数返回一个很大的对象、映射类型或内部泛型结果时，使用方看到的公共类型会包含实现细节，错误信息又长又难读。内部改个字段名、换个工具类型，导出类型就可能变化，对使用方却是一次破坏性更新。公共 API 应导出命名清楚、字段稳定的类型，实现可以继续推断。声明文件里也不要泄漏未导出的内部类型，否则使用方安装后会解析失败或看到私有结构。

**深入**

```ts
function createClient() {
  return {
    get(url: string) {
      return fetch(url);
    },
    cache: new Map<string, unknown>(),
  };
}

export type Client = ReturnType<typeof createClient>;
```

`Client` 能用，但它把当前实现的返回结构原样公开了。以后 `createClient` 多返回一个内部方法，`Client` 会跟着变；`Map`、`fetch` 的细节也会出现在公共类型里。更稳的做法是先定义使用方需要的合同：

```ts
export type Client = {
  get(url: string): Promise<Response>;
};

export function createClient(): Client {
  // 内部仍可返回更丰富的对象
  return {
    get(url: string) {
      return fetch(url);
    },
  };
}
```

直接导出推断结果的问题包括：

- 公共类型膨胀，提示和报错里出现内部辅助类型
- 实现重构变成类型层面的破坏性变更
- 声明文件可能引用未导出的本地类型，使用方开启某些检查后会失败
- `isolatedDeclarations` 一类约束下，复杂推断本来就需要显式写出来
- 文档无法稳定描述这份类型，版本说明也很难写清“什么变了”

可以保留推断的地方：函数内部局部变量、未导出的辅助函数、测试文件。需要给使用方看的，包括导出函数的参数和返回值、公开的配置对象、错误码联合，都应写成命名类型。

从实现推导公共类型并非绝对禁止。返回值非常简单、并且你明确希望它跟着实现走时，可以导出 `ReturnType`。库作者要意识到：这等于承诺“实现结构就是合同”。大多数对外 API 更适合把合同和实现分开。

**追问**

- 导出 `ReturnType<typeof createClient>` 算不算推断类型外泄：算。它把函数当前返回结构变成了公共类型。若这个结构就是你要承诺的 API，应改成手写的命名类型，让变更经过显式评审。
- 为什么声明文件里出现内部类型名会出问题：使用方只能看到发布出去的声明。内部类型如果没被导出，解析公共签名时可能失败，或者把不该稳定的名字暴露出去。

## 100. 如何给事件总线或 mitt 写类型？

**先答**

先定义事件表：每个事件名对应自己的载荷类型。`on`、`off`、`emit` 都用事件名做泛型键，回调参数就能自动对上。没有载荷的事件把载荷标成 `void` 或按库的约定处理，调用时可以只传事件名。mitt 本身支持 `mitt<Events>()`，项目里直接传入事件表即可。不要把事件名写成 `string`、把载荷写成 `any`，否则总线会退化成无检查的全局通道。

**深入**

```ts
type Events = {
  login: { userId: string };
  logout: void;
  error: Error;
};

type Handler<T> = [T] extends [void] ? () => void : (payload: T) => void;

interface Bus<E extends Record<string, unknown>> {
  on<K extends keyof E>(type: K, handler: Handler<E[K]>): () => void;
  off<K extends keyof E>(type: K, handler: Handler<E[K]>): void;
  emit<K extends keyof E>(
    ...args: [E[K]] extends [void] ? [type: K] : [type: K, payload: E[K]]
  ): void;
}
```

使用时：

```ts
declare const bus: Bus<Events>;

bus.on('login', (payload) => {
  payload.userId;
});
bus.emit('login', { userId: '1' });
bus.emit('logout');
```

`login` 的回调拿到 `{ userId: string }`，`logout` 可以不传载荷。写错事件名，或给 `login` 漏传对象，都会在编译期失败。

mitt 的用法更短：

```ts
import mitt from 'mitt';

const emitter = mitt<Events>();

function onError(err: Error) {
  err.message;
}

emitter.on('error', onError);
emitter.emit('error', new Error('failed'));
emitter.emit('logout');
emitter.off('error', onError);
```

mitt 3 的事件表要满足 `Record<string | symbol, unknown>`。监听函数类型是 `(payload: Events[Key]) => void`。`undefined extends Events[Key]` 成立时，`emit` 可以省略第二个参数，因此载荷为 `void` 或 `T | undefined` 的事件都可以只传事件名。取消监听调用 `off`，`on` 本身不返回取消函数。通配监听 `'*'` 拿到的是事件名和载荷的联合，处理前要再按事件名收窄。

写事件总线时还要注意：

- 事件表放在共享模块，发送方和接收方引用同一份类型
- 自定义总线可以让 `on` 返回取消函数；用 mitt 时在组件卸载阶段调用对应的 `off`
- 载荷保持可序列化、字段稳定，组件实例留给组件自己管理
- 跨应用或跨微前端时，事件表就是契约，变更按兼容策略发布
- 总线只负责传递，不负责把未知数据变成事件载荷；来自 `postMessage`、WebSocket 的数据仍要先校验

事件很多时，按业务域拆多张事件表，比一张无限膨胀的全局表更好维护。类型检查能保证“按名字发出的载荷形状正确”，保证不了“有没有人监听”或“监听顺序”。

**例子**

登录成功后，页面要刷新用户信息。发送方 `emit('login', { userId })`，接收方 `on('login', handler)`。如果事件表把 `login` 的载荷写成 `string`，接收方按对象读 `userId` 时就会在编译期失败，不必等到运行时才发现双方理解不一致。

**追问**

- 为什么事件名不要用普通 `string`：任意字符串都能 `emit`，拼写错误会变成“没人响应”的静默失败。用事件表的 `keyof` 后，名字本身就是联合类型。
- 通配监听为什么还要收窄：`'*'` 会收到所有事件，载荷是各事件载荷的联合。不判断事件名就按某一种载荷读取，类型和运行时都可能对不上。
