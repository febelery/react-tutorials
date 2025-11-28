# React 19 和 Tailwind 4 新特性

本教程重点介绍 React 19 和 Tailwind 4 的新特性，以及如何在项目中使用它们。

## 🚀 React 19 新特性

### 1. `use()` Hook - 读取 Promise 和 Context

React 19 引入了 `use()` Hook，可以读取 Promise 和 Context。

#### 读取 Promise

```tsx
import { use } from 'react'

function UserProfile({ userPromise }) {
  // use() 会自动处理 Promise 的 pending、fulfilled 和 rejected 状态
  const user = use(userPromise)
  
  return <div>{user.name}</div>
}

// 使用
function App() {
  const userPromise = fetchUser()
  return <UserProfile userPromise={userPromise} />
}
```

**对比传统方式**：

```tsx
// ❌ 旧方式：需要手动处理状态
function UserProfile({ userPromise }) {
  const [user, setUser] = useState(null)
  const [error, setError] = useState(null)
  
  useEffect(() => {
    userPromise
      .then(setUser)
      .catch(setError)
  }, [userPromise])
  
  if (error) return <div>错误</div>
  if (!user) return <div>加载中...</div>
  return <div>{user.name}</div>
}

// ✅ 新方式：使用 use()
function UserProfile({ userPromise }) {
  try {
    const user = use(userPromise)
    return <div>{user.name}</div>
  } catch (error) {
    return <div>错误: {error.message}</div>
  }
}
```

#### 读取 Context

```tsx
import { createContext, use } from 'react'

const ThemeContext = createContext('light')

// ❌ 旧方式：必须在组件中使用
function Component() {
  const theme = useContext(ThemeContext)  // 必须在组件中
  return <div>{theme}</div>
}

// ✅ 新方式：可以在任何地方使用
function Component() {
  const theme = use(ThemeContext)  // 可以在条件语句中使用
  return <div>{theme}</div>
}
```

**注意**：`use()` 必须在条件语句中使用时，React 19 支持，但需要 Suspense 边界。

### 2. `useActionState` - 表单操作状态

`useActionState`（原 `useFormState`）用于处理表单操作：

```tsx
import { useActionState } from 'react'

async function submitForm(prevState, formData) {
  // 处理表单提交
  const name = formData.get('name')
  if (!name) {
    return { error: '名称不能为空' }
  }
  await saveData(name)
  return { success: true }
}

function MyForm() {
  const [state, formAction, isPending] = useActionState(submitForm, null)
  
  return (
    <form action={formAction}>
      <input name="name" />
      {state?.error && <p>{state.error}</p>}
      {state?.success && <p>提交成功！</p>}
      <button type="submit" disabled={isPending}>
        {isPending ? '提交中...' : '提交'}
      </button>
    </form>
  )
}
```

### 3. `useOptimistic` - 乐观更新

`useOptimistic` 用于在异步操作完成前更新 UI：

```tsx
import { useOptimistic } from 'react'

function TodoList({ todos }) {
  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    (state, newTodo) => [...state, { ...newTodo, id: 'temp', pending: true }]
  )
  
  async function handleAddTodo(text) {
    const newTodo = { id: Date.now(), text, completed: false }
    addOptimisticTodo(newTodo)  // 立即更新 UI
    
    try {
      await saveTodo(newTodo)  // 实际保存
    } catch (error) {
      // 如果失败，optimisticTodos 会回滚
    }
  }
  
  return (
    <ul>
      {optimisticTodos.map(todo => (
        <li key={todo.id}>
          {todo.text}
          {todo.pending && <span>保存中...</span>}
        </li>
      ))}
    </ul>
  )
}
```

### 4. `useFormStatus` - 表单状态

`useFormStatus` 用于在表单提交时显示状态：

```tsx
import { useFormStatus } from 'react-dom'

function SubmitButton() {
  const { pending } = useFormStatus()  // 必须在 <form> 的子组件中使用
  
  return (
    <button type="submit" disabled={pending}>
      {pending ? '提交中...' : '提交'}
    </button>
  )
}

function MyForm() {
  return (
    <form action={handleSubmit}>
      <input name="name" />
      <SubmitButton />  {/* 可以访问表单状态 */}
    </form>
  )
}
```

## 🎨 Tailwind 4 新特性

### 1. `@theme` 指令 - 自定义主题

Tailwind 4 使用 `@theme` 指令来定义主题：

主题配置的典型实现：

```css
@theme inline {
  --font-inter: 'Inter', 'sans-serif';
  --font-manrope: 'Manrope', 'sans-serif';
  
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);
  
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  /* ... */
}
```

**使用方式**：

```tsx
// 在组件中使用自定义颜色
<div className="bg-background text-foreground">
  使用主题颜色
</div>

// 使用自定义字体
<div className="font-inter">
  使用 Inter 字体
</div>

// 使用自定义圆角
<div className="rounded-lg">
  使用主题圆角
</div>
```

### 2. `@utility` 指令 - 自定义工具类

Tailwind 4 使用 `@utility` 创建自定义工具类：

样式文件的典型配置：

```css
@utility no-scrollbar {
  &::-webkit-scrollbar {
    display: none;
  }
  -ms-overflow-style: none;
  scrollbar-width: none;
}

@utility container {
  margin-inline: auto;
  padding-inline: 2rem;
}
```

**使用方式**：

```tsx
<div className="no-scrollbar overflow-auto">
  无滚动条的内容
</div>

<div className="container">
  容器内容
</div>
```

### 3. `@layer` 指令 - 样式层

Tailwind 4 继续支持 `@layer`：

```css
@layer base {
  * {
    @apply border-border outline-ring/50;
  }
  body {
    @apply bg-background text-foreground;
  }
}

@layer components {
  .btn-primary {
    @apply px-4 py-2 bg-blue-500 text-white rounded;
  }
}

@layer utilities {
  .text-balance {
    text-wrap: balance;
  }
}
```

### 4. CSS 变量集成

Tailwind 4 更好地支持 CSS 变量：

```css
:root {
  --primary: oklch(0.208 0.042 265.755);
  --primary-foreground: oklch(0.984 0.003 247.858);
}

@theme inline {
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
}
```

**在组件中使用**：

```tsx
<div className="bg-primary text-primary-foreground">
  使用 CSS 变量定义的颜色
</div>
```

### 5. 新的颜色函数 - oklch()

Tailwind 4 推荐使用 `oklch()` 颜色函数：

```css
:root {
  --primary: oklch(0.208 0.042 265.755);
  /* oklch(亮度 色度 色相) */
}
```

**优势**：
- 更准确的色彩空间
- 更好的颜色混合
- 更平滑的颜色过渡

## ❌ 反例：常见错误

### React 19 错误

#### 错误 1：在条件语句中使用 use() 但没有 Suspense

```tsx
// ❌ 错误：在条件语句中使用 use() 但没有 Suspense 边界
function Component({ shouldFetch }) {
  if (!shouldFetch) return null
  
  const data = use(fetchData())  // 错误！需要 Suspense
  return <div>{data}</div>
}

// ✅ 正确：使用 Suspense
function Component({ shouldFetch }) {
  if (!shouldFetch) return null
  
  return (
    <Suspense fallback={<div>加载中...</div>}>
      <DataComponent />
    </Suspense>
  )
}

function DataComponent() {
  const data = use(fetchData())  // 在 Suspense 边界内
  return <div>{data}</div>
}
```

#### 错误 2：useFormStatus 不在表单内

```tsx
// ❌ 错误：useFormStatus 必须在 <form> 的子组件中使用
function SubmitButton() {
  const { pending } = useFormStatus()  // 错误！不在表单内
  return <button>提交</button>
}

function App() {
  return (
    <div>
      <form>
        <input />
      </form>
      <SubmitButton />  {/* 错误！不在表单内 */}
    </div>
  )
}

// ✅ 正确：在表单内使用
function SubmitButton() {
  const { pending } = useFormStatus()  // 正确
  return <button type="submit">提交</button>
}

function App() {
  return (
    <form>
      <input />
      <SubmitButton />  {/* 正确！在表单内 */}
    </form>
  )
}
```

### Tailwind 4 错误

#### 错误 1：在 @theme 中使用错误的语法

```css
/* ❌ 错误：使用旧的配置语法 */
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#...',
      },
    },
  },
}

/* ✅ 正确：使用 @theme 指令 */
@theme inline {
  --color-primary: oklch(0.208 0.042 265.755);
}
```

#### 错误 2：忘记使用 @import

```css
/* ❌ 错误：忘记导入 Tailwind */
@theme inline {
  --color-primary: #000;
}

/* ✅ 正确：先导入 Tailwind */
@import 'tailwindcss';

@theme inline {
  --color-primary: oklch(0.208 0.042 265.755);
}
```

#### 错误 3：在组件中直接使用 CSS 变量

```tsx
// ❌ 错误：直接使用 CSS 变量
<div style={{ backgroundColor: 'var(--primary)' }}>
  内容
</div>

// ✅ 正确：使用 Tailwind 类名
<div className="bg-primary">
  内容
</div>
```

## 🎯 实际实际应用

### 1. 使用 Tailwind 4 的主题系统

项目已经在使用 Tailwind 4 的主题系统：

```css
/* src/styles/theme.css */
:root {
  --primary: oklch(0.208 0.042 265.755);
}

@theme inline {
  --color-primary: var(--primary);
}
```

在组件中使用：

```tsx
<button className="bg-primary text-primary-foreground">
  按钮
</button>
```

### 2. 使用自定义工具类

项目定义了自定义工具类：

```css
@utility no-scrollbar {
  &::-webkit-scrollbar {
    display: none;
  }
}
```

使用：

```tsx
<div className="no-scrollbar overflow-auto">
  内容
</div>
```

### 3. React 19 的兼容性

虽然使用 React 19，但大部分代码仍然使用传统的 Hooks。你可以逐步迁移到新特性：

```tsx
// 可以逐步迁移
// 旧方式
const [data, setData] = useState(null)
useEffect(() => {
  fetchData().then(setData)
}, [])

// 新方式（需要 Suspense）
const data = use(fetchData())
```

## 🎯 实际练习

### 练习 1：使用 use() Hook

```tsx
// src/components/user-profile.tsx
import { use, Suspense } from 'react'

function UserProfile({ userPromise }) {
  try {
    const user = use(userPromise)
    return (
      <div>
        <h2>{user.name}</h2>
        <p>{user.email}</p>
      </div>
    )
  } catch (error) {
    return <div>加载失败: {error.message}</div>
  }
}

function App() {
  const userPromise = fetch('/api/user').then(res => res.json())
  
  return (
    <Suspense fallback={<div>加载中...</div>}>
      <UserProfile userPromise={userPromise} />
    </Suspense>
  )
}
```

### 练习 2：创建自定义 Tailwind 工具类

```css
/* src/styles/index.css */
@utility gradient-text {
  background: linear-gradient(90deg, var(--primary), var(--secondary));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

使用：

```tsx
<h1 className="gradient-text text-4xl font-bold">
  渐变文字
</h1>
```

## 🎓 关键要点

- **React 19**：`use()`、`useActionState`、`useOptimistic`、`useFormStatus`
- **Tailwind 4**：`@theme`、`@utility`、`@layer`、CSS 变量集成
- **渐进式迁移**：可以逐步使用新特性，不需要一次性迁移
- **类型安全**：新特性都有完整的 TypeScript 支持

## ⚠️ 重要：避免过时技术

React 19 和 Tailwind 4 引入的新特性可以替代很多旧的方式：

- ❌ **不要使用**：`useState + useEffect` 获取数据 → ✅ 使用 `use()`
- ❌ **不要使用**：手动管理表单状态 → ✅ 使用 `useActionState`
- ❌ **不要使用**：手动实现乐观更新 → ✅ 使用 `useOptimistic`
- ❌ **不要使用**：Tailwind 3 的配置方式 → ✅ 使用 `@theme`、`@utility`

**详细内容**：查看 [15-现代化实践和最佳选择.md](./15-现代化实践和最佳选择.md)

## 📖 下一步

现在你已经了解了 React 19 和 Tailwind 4 的新特性，让我们学习：
1. [11-性能优化实战.md](./11-性能优化实战.md) - 理解性能优化的原理
2. [15-现代化实践和最佳选择.md](./15-现代化实践和最佳选择.md) - **避免过时技术，采用最新最佳实践**

