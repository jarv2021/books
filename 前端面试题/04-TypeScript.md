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
