# React 快速入门

**目标**：快速上手 React，能够创建简单组件。以功能为导向，立即实践。

## 🎯 React 是什么？

React 是一个用于构建用户界面的 JavaScript 库。核心思想：**组件化**和**声明式编程**。

### 传统方式 vs React

```html
<!-- 传统方式：HTML + JavaScript 分离 -->
<div id="app">
  <button id="btn">点击</button>
</div>
<script>
  document.getElementById('btn').addEventListener('click', () => {
    alert('点击了')
  })
</script>
```

```tsx
// React 方式：组件化，逻辑和 UI 在一起
function App() {
  const handleClick = () => {
    alert('点击了')
  }
  
  return (
    <div>
      <button onClick={handleClick}>点击</button>
    </div>
  )
}
```

**优势**：
- 逻辑和 UI 在一起，更容易理解
- 组件可以复用
- 自动处理 DOM 更新

## 📦 核心概念（快速理解）

### 1. 组件（Components）

组件是可复用的 UI 片段。

```tsx
// 定义一个组件
function Button() {
  return <button>点击我</button>
}

// 使用组件
function App() {
  return (
    <div>
      <Button />
      <Button />
    </div>
  )
}
```

### 2. JSX（JavaScript XML）

JSX 让你在 JavaScript 中写类似 HTML 的代码。

```tsx
function Greeting({ name }) {
  return <h1>你好, {name}!</h1>  // JSX
}

<Greeting name="张三" />
```

**JSX 规则**：
- 使用 `className` 而不是 `class`
- 使用 `onClick` 而不是 `onclick`
- 必须返回单个根元素（或用 `<>...</>`）

### 3. Props（属性）

Props 是组件之间传递数据的方式。

```tsx
// 定义组件，接收 props
function Greeting({ name, age }) {
  return (
    <div>
      <h1>你好, {name}!</h1>
      <p>你今年 {age} 岁了</p>
    </div>
  )
}

// 使用组件，传递 props
<Greeting name="张三" age={25} />
```

**Props 特点**：
- 只读的（组件不能修改自己的 props）
- 单向数据流（从父组件到子组件）

### 4. State（状态）

State 是组件内部的数据，改变时会重新渲染。

```tsx
import { useState } from 'react'

function Counter() {
  const [count, setCount] = useState(0)  // 状态：count，初始值 0
  
  return (
    <div>
      <p>计数: {count}</p>
      <button onClick={() => setCount(count + 1)}>增加</button>
    </div>
  )
}
```

**State 特点**：
- 可修改（通过 `setCount`）
- 改变时触发重新渲染

## 🔍 实际例子

### 示例：Dashboard 组件

一个典型的 Dashboard 组件示例：

```tsx
export function Dashboard() {
  return (
    <PageLayout>
      <div className='mb-2 flex items-center justify-between'>
        <h1 className='text-2xl font-bold'>Dashboard</h1>
        <Button>Download</Button>
      </div>
      <Card>
        <CardHeader>
          <CardTitle>Overview</CardTitle>
        </CardHeader>
        <CardContent>
          <Overview />
        </CardContent>
      </Card>
    </PageLayout>
  )
}
```

**分析**：
- `Dashboard` 是一个组件
- 使用了其他组件：`<PageLayout>`、`<Button>`、`<Card>` 等
- 这就是**组件组合**

## 🎯 立即实践

### 练习：创建一个简单组件

1. 创建文件 `src/components/my-component.tsx`：

```tsx
export function MyComponent() {
  const [count, setCount] = useState(0)
  
  return (
    <div className="p-4 border rounded">
      <h2 className="text-xl font-bold mb-2">我的组件</h2>
      <p className="mb-4">计数: {count}</p>
      <button
        onClick={() => setCount(count + 1)}
        className="px-4 py-2 bg-blue-500 text-white rounded"
      >
        增加
      </button>
    </div>
  )
}
```

2. 在 Dashboard 中使用：

```tsx
import { MyComponent } from '@/components/my-component'

export function Dashboard() {
  return (
    <PageLayout>
      <MyComponent />
      {/* 其他内容... */}
    </PageLayout>
  )
}
```

## 🎓 关键要点

- **组件**：可复用的 UI 片段
- **JSX**：在 JavaScript 中写类似 HTML 的代码
- **Props**：从父组件传递数据（只读）
- **State**：组件内部数据（可修改）
- **组件组合**：组件可以嵌套使用

## 📖 下一步

现在你已经掌握了 React 基础，让我们学习 [02-Hooks入门.md](./02-Hooks入门.md) 来掌握更多 React 功能！

**提示**：Hooks 是 React 的核心功能，建议深入学习。

