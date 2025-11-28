# Tailwind CSS 实战

**目标**：快速掌握 Tailwind CSS，能够构建美观的界面。以实战为主，立即应用。

## 🎯 什么是 Tailwind CSS？

Tailwind CSS 是一个实用优先的 CSS 框架，通过类名来快速构建界面。

### 传统方式 vs Tailwind

```html
<!-- 传统方式：需要写 CSS -->
<div class="card">内容</div>
<style>
  .card {
    padding: 1rem;
    background: white;
    border-radius: 0.5rem;
    box-shadow: 0 1px 3px rgba(0,0,0,0.1);
  }
</style>
```

```tsx
// Tailwind 方式：类名即样式
<div className="p-4 bg-white rounded-lg shadow">
  内容
</div>
```

**优势**：
- 不需要写自定义 CSS
- 类名即样式，一目了然
- 响应式设计更容易

## 📦 常用类名（快速参考）

### 间距

```tsx
// Padding（内边距）
<div className="p-4">p-4 = padding: 1rem</div>
<div className="px-4 py-2">px-4 = 左右，py-2 = 上下</div>

// Margin（外边距）
<div className="m-4">m-4 = margin: 1rem</div>
<div className="mb-2">mb-2 = margin-bottom</div>
```

**间距值**：`0`、`1`(4px)、`2`(8px)、`4`(16px)、`8`(32px)

### 颜色

```tsx
// 文本颜色
<p className="text-red-500">红色文字</p>
<p className="text-blue-600">蓝色文字</p>

// 背景颜色
<div className="bg-blue-500">蓝色背景</div>
<div className="bg-gray-100">浅灰色背景</div>
```

### 布局

```tsx
// Flexbox
<div className="flex items-center justify-between">
  <div>左</div>
  <div>右</div>
</div>

// Grid
<div className="grid grid-cols-3 gap-4">
  <div>列 1</div>
  <div>列 2</div>
  <div>列 3</div>
</div>
```

### 文字

```tsx
<h1 className="text-4xl font-bold">大标题</h1>
<p className="text-base">正文</p>
<p className="text-sm text-gray-600">小字，灰色</p>
```

## 🔧 实际实用技巧

### 1. 使用 `cn()` 函数合并类名

```tsx
import { cn } from '@/lib/utils'

function Button({ className, variant }) {
  return (
    <button
      className={cn(
        'px-4 py-2 rounded',  // 基础样式
        variant === 'primary' && 'bg-blue-500 text-white',  // 条件样式
        className  // 允许外部覆盖
      )}
    >
      按钮
    </button>
  )
}
```

**为什么使用 `cn()`？**
- 自动处理类名冲突
- 支持条件类名
- 允许外部覆盖样式

### 2. 使用 `cva` 创建变体组件

一个典型的按钮组件实现：

```tsx
import { cva } from 'class-variance-authority'

const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-md',  // 基础样式
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground',
        destructive: 'bg-destructive text-white',
        outline: 'border bg-background',
      },
      size: {
        default: 'h-9 px-4',
        sm: 'h-8 px-3',
        lg: 'h-10 px-6',
      },
    },
  }
)

function Button({ variant, size, className, ...props }) {
  return (
    <button
      className={cn(buttonVariants({ variant, size }), className)}
      {...props}
    />
  )
}
```

**使用**：
```tsx
<Button variant="default" size="lg">大按钮</Button>
<Button variant="destructive" size="sm">小删除按钮</Button>
```

### 3. 响应式设计

```tsx
// 移动优先：默认移动端，然后逐步增强
<div className="
  text-sm          // 移动端
  md:text-base     // 平板及以上
  lg:text-lg       // 桌面
">
  响应式文字
</div>

// 隐藏/显示
<div className="hidden md:block">桌面端内容</div>
<div className="block md:hidden">移动端内容</div>
```

### 4. 暗色模式

```tsx
<div className="
  bg-white         // 亮色模式
  dark:bg-gray-900 // 暗色模式
  text-gray-900    // 亮色模式文字
  dark:text-white  // 暗色模式文字
">
  支持暗色模式
</div>
```

## 🎨 常用模式

### 卡片模式

```tsx
<div className="
  p-6
  bg-white dark:bg-gray-800
  rounded-lg
  shadow-md
  border border-gray-200 dark:border-gray-700
">
  卡片内容
</div>
```

### 按钮模式

```tsx
<button className="
  px-4 py-2
  bg-blue-500 hover:bg-blue-600
  text-white
  rounded-md
  font-medium
  transition-colors
  disabled:opacity-50
">
  按钮
</button>
```

## 🔍 实际例子

一个典型的 Dashboard 组件示例：

```tsx
<Card>
  <CardHeader className='flex flex-row items-center justify-between pb-2'>
    <CardTitle className='text-sm font-medium'>
      Total Revenue
    </CardTitle>
  </CardHeader>
  <CardContent>
    <div className='text-2xl font-bold'>$45,231.89</div>
  </CardContent>
</Card>
```

**分析**：
- `flex flex-row items-center justify-between` - Flex 布局
- `pb-2` - 底部内边距
- `text-sm font-medium` - 小字、中等粗细
- `text-2xl font-bold` - 超大字、粗体

## 🎯 立即实践

### 练习：创建一个卡片组件

```tsx
interface CardProps {
  title: string
  content: string
  className?: string
}

export function MyCard({ title, content, className }: CardProps) {
  return (
    <div className={cn(
      'p-6 bg-white dark:bg-gray-800 rounded-lg shadow-md border',
      className
    )}>
      <h3 className="text-lg font-bold mb-2">{title}</h3>
      <p className="text-gray-600 dark:text-gray-300">{content}</p>
    </div>
  )
}
```

## 🎓 关键要点

- **类名即样式**：不需要写自定义 CSS
- **使用 `cn()`**：合并类名，处理冲突
- **使用 `cva`**：创建变体组件
- **响应式设计**：移动优先
- **暗色模式**：使用 `dark:` 前缀

## 📖 下一步

现在你已经掌握了 Tailwind 基础，可以：
1. 学习 [04-Tailwind高级.md](./04-Tailwind高级.md) 掌握高级选择器
2. 学习 [05-项目结构解析.md](./05-项目结构解析.md) 了解项目结构
3. 学习 [06-组件实战.md](./06-组件实战.md) 创建自己的组件

