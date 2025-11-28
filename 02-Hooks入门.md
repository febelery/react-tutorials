# React Hooks 入门

Hooks 是 React 16.8 引入的功能，让你可以在函数组件中使用状态和其他 React 特性。

## 🎯 什么是 Hooks？

Hooks 是特殊的函数，以 `use` 开头，让你可以 "钩入" React 的特性。

## 📦 常用 Hooks

### 1. useState - 状态管理

我们已经在前一章学过，这里再复习一下：

```tsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');

  return (
    <div>
      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="输入名字"
      />
      <p>{name} 的计数: {count}</p>
      <button onClick={() => setCount(count + 1)}>增加</button>
    </div>
  );
}
```

### 2. useEffect - 副作用处理

`useEffect` 用于处理副作用，如数据获取、订阅、手动 DOM 操作等。

#### 基本用法

```tsx
import { useState, useEffect } from 'react';

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  // 组件挂载或 userId 改变时执行
  useEffect(() => {
    // 模拟 API 调用
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, [userId]); // 依赖数组

  if (!user) return <div>加载中...</div>;

  return <div>{user.name}</div>;
}
```

#### 清理副作用

```tsx
function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(s => s + 1);
    }, 1000);

    // 清理函数：组件卸载时执行
    return () => {
      clearInterval(interval);
    };
  }, []); // 空数组：只在挂载时执行一次

  return <div>已运行: {seconds} 秒</div>;
}
```

#### 依赖数组说明

```tsx
useEffect(() => {
  // 代码
}, [依赖1, 依赖2]); // 当依赖改变时执行

useEffect(() => {
  // 代码
}, []); // 只在挂载时执行一次

useEffect(() => {
  // 代码
}); // 每次渲染都执行（不推荐）
```

### 3. useContext - 使用 Context

Context 用于在组件树中共享数据，避免逐层传递 props。

```tsx
import { createContext, useContext } from 'react';

// 创建 Context
const ThemeContext = createContext('light');

// 提供者组件
function App() {
  const [theme, setTheme] = useState('light');

  return (
    <ThemeContext.Provider value={theme}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

// 消费者组件
function Toolbar() {
  const theme = useContext(ThemeContext);
  return <div className={`theme-${theme}`}>工具栏</div>;
}
```

### 4. useRef - 引用 DOM 元素或值

`useRef` 返回一个可变的 ref 对象，`.current` 属性保存值。

#### 访问 DOM 元素

```tsx
import { useRef } from 'react';

function TextInput() {
  const inputRef = useRef(null);

  const handleFocus = () => {
    inputRef.current?.focus();
  };

  return (
    <div>
      <input ref={inputRef} type="text" />
      <button onClick={handleFocus}>聚焦输入框</button>
    </div>
  );
}
```

#### 保存可变值（不触发重新渲染）

```tsx
function Counter() {
  const [count, setCount] = useState(0);
  const prevCountRef = useRef();

  useEffect(() => {
    prevCountRef.current = count;
  });

  const prevCount = prevCountRef.current;

  return (
    <div>
      <p>当前: {count}</p>
      <p>之前: {prevCount}</p>
      <button onClick={() => setCount(count + 1)}>增加</button>
    </div>
  );
}
```

### 5. useMemo - 记忆化计算结果

`useMemo` 用于缓存计算结果，避免不必要的重复计算。

```tsx
import { useMemo } from 'react';

function ExpensiveComponent({ items }) {
  // 只有当 items 改变时才重新计算
  const sortedItems = useMemo(() => {
    return items.sort((a, b) => a.value - b.value);
  }, [items]);

  return (
    <ul>
      {sortedItems.map(item => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}
```

### 6. useCallback - 记忆化函数

`useCallback` 用于缓存函数，避免不必要的函数重新创建。

```tsx
import { useCallback, useState } from 'react';

function Parent() {
  const [count, setCount] = useState(0);

  // 缓存函数，只有当依赖改变时才重新创建
  const handleClick = useCallback(() => {
    console.log('点击了');
  }, []);

  return <Child onClick={handleClick} />;
}

function Child({ onClick }) {
  return <button onClick={onClick}>点击</button>;
}
```

## 🔍 实际例子

### 示例 1：自定义 Hook

可以在 `src/hooks/` 目录中创建自定义 Hooks。

自定义 Hook 是一个以 `use` 开头的函数，可以调用其他 Hooks：

```tsx
// useLocalStorage.ts
import { useState, useEffect } from 'react';

function useLocalStorage(key: string, initialValue: string) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// 使用
function Component() {
  const [name, setName] = useLocalStorage('name', '');
  
  return (
    <input
      value={name}
      onChange={(e) => setName(e.target.value)}
    />
  );
}
```

### 示例 2：Theme Context

使用 Context 管理主题的典型实现：

```tsx
// 简化版示例
const ThemeContext = createContext();

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// 使用
function Component() {
  const { theme, setTheme } = useContext(ThemeContext);
  
  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      切换主题
    </button>
  );
}
```

## 🎨 Hooks 规则

### 1. 只在顶层调用 Hooks

```tsx
// ❌ 错误：在条件语句中调用
function Component({ condition }) {
  if (condition) {
    const [state, setState] = useState(0);
  }
}

// ✅ 正确：在顶层调用
function Component({ condition }) {
  const [state, setState] = useState(0);
  
  if (condition) {
    // 使用 state
  }
}
```

### 2. 只在 React 函数中调用 Hooks

```tsx
// ✅ 正确：在函数组件中
function Component() {
  const [state, setState] = useState(0);
}

// ✅ 正确：在自定义 Hook 中
function useCustomHook() {
  const [state, setState] = useState(0);
  return state;
}

// ❌ 错误：在普通函数中
function regularFunction() {
  const [state, setState] = useState(0);
}
```

## 🎯 实际练习

### 练习 1：创建一个计时器

```tsx
import { useState, useEffect } from 'react';

export function Timer() {
  const [seconds, setSeconds] = useState(0);
  const [isRunning, setIsRunning] = useState(false);

  useEffect(() => {
    if (!isRunning) return;

    const interval = setInterval(() => {
      setSeconds(s => s + 1);
    }, 1000);

    return () => clearInterval(interval);
  }, [isRunning]);

  return (
    <div className="p-4 border rounded">
      <h2 className="text-xl font-bold mb-2">计时器</h2>
      <p className="text-2xl mb-4">{seconds} 秒</p>
      <div className="flex gap-2">
        <button
          onClick={() => setIsRunning(!isRunning)}
          className="px-4 py-2 bg-blue-500 text-white rounded"
        >
          {isRunning ? '暂停' : '开始'}
        </button>
        <button
          onClick={() => {
            setSeconds(0);
            setIsRunning(false);
          }}
          className="px-4 py-2 bg-gray-500 text-white rounded"
        >
          重置
        </button>
      </div>
    </div>
  );
}
```

### 练习 2：创建一个本地存储 Hook

```tsx
import { useState, useEffect } from 'react';

function useLocalStorage(key: string, initialValue: string) {
  const [value, setValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error('保存到 localStorage 失败:', error);
    }
  }, [key, value]);

  return [value, setValue];
}

// 使用
export function Settings() {
  const [name, setName] = useLocalStorage('userName', '');

  return (
    <div className="p-4">
      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="输入你的名字"
        className="px-4 py-2 border rounded"
      />
      <p className="mt-2">保存的名字: {name}</p>
    </div>
  );
}
```

## 🎓 关键要点

- **useState**：管理组件状态
- **useEffect**：处理副作用（数据获取、订阅等）
- **useContext**：使用 Context 共享数据
- **useRef**：访问 DOM 或保存可变值
- **useMemo**：缓存计算结果
- **useCallback**：缓存函数
- **Hooks 规则**：只在顶层和 React 函数中调用

## ⚠️ React 19 的新 Hooks

React 19 引入了新的 Hooks，可以替代某些传统方式：

- **`use()`**：替代 `useState + useEffect` 获取数据（详见 [13-React19和Tailwind4新特性.md](./13-React19和Tailwind4新特性.md)）
- **`useActionState`**：替代手动表单状态管理
- **`useOptimistic`**：替代手动乐观更新

**详细内容**：查看 [15-现代化实践和最佳选择.md](./15-现代化实践和最佳选择.md)

## 📖 下一步

现在你已经掌握了 React Hooks，让我们开始学习 [03-Tailwind实战.md](./03-Tailwind实战.md) 来美化你的组件！

