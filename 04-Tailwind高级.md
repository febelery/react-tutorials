# Tailwind CSS 高级选择器和深水区

深入理解 Tailwind CSS 的高级选择器语法，这些是实际开发中常用的核心特性。

## 🎯 为什么需要高级选择器？

### 问题：传统 CSS 的局限性

```css
/* ❌ 传统方式：需要写自定义 CSS */
.button svg {
  pointer-events: none;
}

.button:hover svg {
  opacity: 0.8;
}

.button[data-state="open"] {
  background: blue;
}
```

**问题**：
- 需要离开 HTML，去写 CSS
- 难以维护（CSS 和 HTML 分离）
- 无法利用 Tailwind 的工具类系统

### 解决方案：Tailwind 高级选择器

```tsx
// ✅ Tailwind 方式：直接在类名中使用选择器
<button className="
  [&_svg]:pointer-events-none
  hover:[&_svg]:opacity-80
  data-[state=open]:bg-blue-500
">
  按钮
</button>
```

**优势**：
- 所有样式在 HTML 中，一目了然
- 利用 Tailwind 的工具类
- 易于维护

## 🔍 核心语法：任意值选择器 `[&...]`

### 1. 子选择器 `[&_selector]`

**语法**：`[&_selector]` = 选择所有子元素

```tsx
// 实际例子：button.tsx
<button className="[&_svg]:pointer-events-none [&_svg]:size-4">
  <svg>图标</svg>  {/* svg 会有 pointer-events-none 和 size-4 */}
  <span>文字</span>
</button>
```

**编译后的 CSS**：
```css
.button svg {
  pointer-events: none;
  width: 1rem;
  height: 1rem;
}
```

**实际应用**：

```tsx
// 实际使用
<button className="
  [&_svg]:pointer-events-none           // 所有 svg 子元素
  [&_svg:not([class*='size-'])]:size-4  // 没有 size-* 类的 svg
  [&_svg]:shrink-0                      // svg 不收缩
">
  <svg>图标</svg>
</button>
```

### 2. 直接子选择器 `[&>selector]`

**语法**：`[&>selector]` = 只选择直接子元素

```tsx
// 实际例子：sidebar.tsx
<div className="[&>button]:hidden">
  <button>直接子元素</button>  {/* 会被隐藏 */}
  <div>
    <button>嵌套子元素</button>  {/* 不会被隐藏 */}
  </div>
</div>
```

**编译后的 CSS**：
```css
.parent > button {
  display: none;
}
```

**实际应用**：

```tsx
// 实际使用
<div className="p-0 [&>button]:hidden">
  {/* 隐藏所有直接子按钮 */}
</div>

// 表格中的使用：table.tsx
<table className="[&_tr]:border-b">
  {/* 所有 tr 都有下边框 */}
</table>

<table className="[&_tr:last-child]:border-0">
  {/* 最后一个 tr 没有下边框 */}
</table>
```

### 3. 复杂选择器组合

```tsx
// 实际例子：button.tsx
<button className="
  [&_svg]:pointer-events-none
  [&_svg:not([class*='size-'])]:size-4
  [&>span:last-child]:truncate
">
  <svg>图标</svg>
  <span>第一段</span>
  <span>最后一段</span>  {/* 这个会被截断 */}
</button>
```

**解释**：
- `[&_svg:not([class*='size-'])]` - 选择没有 `size-*` 类的 svg
- `[&>span:last-child]` - 选择最后一个直接子 span

## 🔍 数据属性选择器 `data-[...]`

### 1. 基本语法

**语法**：`data-[attribute=value]:class`

```tsx
// 实际例子：sheet.tsx
<div className="
  data-[state=open]:animate-in
  data-[state=closed]:animate-out
  data-[state=open]:fade-in-0
  data-[state=closed]:fade-out-0
">
  内容
</div>
```

**编译后的 CSS**：
```css
[data-state="open"] {
  animation: fade-in 0.2s;
}

[data-state="closed"] {
  animation: fade-out 0.2s;
}
```

### 2. Radix UI 集成

使用 Radix UI，它通过 `data-state` 属性管理组件状态：

```tsx
// 实际例子：switch.tsx
<button className="
  data-[state=checked]:bg-primary
  data-[state=unchecked]:bg-input
  dark:data-[state=unchecked]:bg-input/80
">
  开关
</button>

// 实际例子：tabs.tsx
<button className="
  data-[state=active]:bg-background
  data-[state=active]:shadow-sm
  dark:data-[state=active]:text-foreground
">
  标签
</button>
```

### 3. 复杂数据属性选择器

```tsx
// 实际例子：sidebar.tsx
<div className="
  group-data-[collapsible=icon]:size-8!
  group-data-[collapsible=offcanvas]:w-0
  group-data-[variant=floating]:rounded-lg
  group-data-[variant=floating]:border
">
  侧边栏
</div>
```

**解释**：
- `group-data-[collapsible=icon]` - 当父元素有 `data-collapsible="icon"` 时
- `group-data-[variant=floating]` - 当父元素有 `data-variant="floating"` 时

## 🔍 ARIA 属性选择器 `aria-[...]`

### 基本用法

```tsx
// 实际例子：input.tsx
<input className="
  aria-invalid:ring-destructive/20
  dark:aria-invalid:ring-destructive/40
  aria-invalid:border-destructive
" />
```

**编译后的 CSS**：
```css
[aria-invalid="true"] {
  border-color: var(--destructive);
  ring-color: rgb(239 68 68 / 0.2);
}
```

**实际应用**：

```tsx
// 表单验证
<input
  aria-invalid={errors.email ? 'true' : undefined}
  className="aria-invalid:border-red-500"
/>
```

## 🔍 `:has()` 伪类选择器

### 基本语法

**语法**：`has-[selector]:class`

```tsx
// 实际例子：card.tsx
<div className="has-data-[slot=card-action]:grid-cols-[1fr_auto]">
  {/* 如果有 data-slot="card-action" 的子元素，使用两列布局 */}
  <div>内容</div>
  <div data-slot="card-action">操作</div>
</div>
```

**编译后的 CSS**：
```css
:has([data-slot="card-action"]) {
  grid-template-columns: 1fr auto;
}
```

### 高级用法

```tsx
// 实际例子：appearance-form.tsx
<FormLabel className="[&:has([data-state=checked])>div]:border-primary">
  <Checkbox />
  {/* 当 Checkbox 被选中时，div 会有蓝色边框 */}
</FormLabel>
```

**解释**：
- `[&:has([data-state=checked])>div]` - 当有 `data-state="checked"` 的直接子元素时，选择 div

### 实际应用场景

```tsx
// 场景 1：根据子元素状态改变样式
<div className="has-[.error]:border-red-500">
  <input className="error" />
  {/* 有 .error 子元素时，div 有红色边框 */}
</div>

// 场景 2：响应式布局
<div className="has-[>svg]:flex has-[>svg]:items-center">
  {/* 有 svg 直接子元素时，使用 flex 布局 */}
</div>

// 场景 3：条件样式（项目实际使用）
<div className="has-[div[data-variant='inset']]:bg-sidebar">
  {/* 有 data-variant="inset" 的 div 时，改变背景 */}
</div>
```

## 🔍 组选择器 `group-*` 和 `peer-*`

### 1. `group-*` - 父元素状态

**语法**：`group-[state]:class` = 当父元素有 `group` 类和指定状态时

```tsx
// 实际例子：sidebar.tsx
<div className="group">
  <button className="
    group-data-[collapsible=icon]:size-8!
    group-hover:bg-accent
  ">
    按钮
  </button>
</div>
```

**解释**：
- `group` - 标记为组
- `group-data-[collapsible=icon]` - 当父元素有 `data-collapsible="icon"` 时
- `group-hover:bg-accent` - 当父元素悬停时

### 2. `peer-*` - 同级元素状态

**语法**：`peer-[state]:class` = 当同级元素有 `peer` 类和指定状态时

```tsx
// 实际例子：label.tsx
<label className="peer-disabled:cursor-not-allowed peer-disabled:opacity-50">
  <input className="peer" disabled />
  {/* 当 input 被禁用时，label 的样式改变 */}
</label>
```

**实际应用**：

```tsx
// 场景：表单字段联动
<div>
  <input className="peer" type="checkbox" />
  <label className="peer-checked:text-blue-500">
    {/* 当 checkbox 被选中时，label 变蓝 */}
  </label>
</div>

// 实际例子：sidebar.tsx
<div className="md:peer-data-[variant=inset]:m-2">
  {/* 当同级元素有 data-variant="inset" 时 */}
</div>
```

## 🔍 容器查询 `@container`

### 基本语法

**语法**：`@container/name` + `@[breakpoint]:class`

```tsx
// 实际例子：card.tsx
<div className="@container/card-header">
  <div className="
    @[480px]:grid-cols-2
    @[640px]:grid-cols-3
  ">
    {/* 根据容器宽度改变布局 */}
  </div>
</div>
```

**解释**：
- `@container/card-header` - 定义容器查询上下文
- `@[480px]:grid-cols-2` - 当容器宽度 >= 480px 时，使用 2 列
- `@[640px]:grid-cols-3` - 当容器宽度 >= 640px 时，使用 3 列

### 与响应式设计的区别

```tsx
// ❌ 响应式设计：基于视口宽度
<div className="md:grid-cols-2 lg:grid-cols-3">
  {/* 基于浏览器窗口宽度 */}
</div>

// ✅ 容器查询：基于容器宽度
<div className="@container">
  <div className="@[480px]:grid-cols-2 @[640px]:grid-cols-3">
    {/* 基于父容器宽度 */}
  </div>
</div>
```

**优势**：
- 组件可以在任何位置自适应
- 不依赖视口大小
- 更灵活的布局

## 🔍 复杂选择器组合实战

### 实际例子分析

#### 例子 1：Button 组件

```tsx
// button.tsx
const buttonVariants = cva(
  "[&_svg]:pointer-events-none [&_svg:not([class*='size-'])]:size-4 [&_svg]:shrink-0",
  // ...
)
```

**分解**：
1. `[&_svg]:pointer-events-none` - 所有 svg 子元素禁用指针事件
2. `[&_svg:not([class*='size-'])]:size-4` - 没有 `size-*` 类的 svg 设置为 4
3. `[&_svg]:shrink-0` - svg 不收缩

**为什么这样设计？**
- 允许通过 `size-*` 类覆盖默认大小
- 保持图标大小一致
- 防止图标被压缩

#### 例子 2：CardHeader 组件

```tsx
// card.tsx
className="
  @container/card-header
  grid
  auto-rows-min
  grid-rows-[auto_auto]
  items-start
  gap-1.5
  px-6
  has-data-[slot=card-action]:grid-cols-[1fr_auto]
  [.border-b]:pb-6
"
```

**分解**：
1. `@container/card-header` - 容器查询上下文
2. `has-data-[slot=card-action]:grid-cols-[1fr_auto]` - 有操作按钮时使用两列布局
3. `[.border-b]:pb-6` - 有 `border-b` 类时添加底部内边距

**为什么这样设计？**
- 根据内容动态调整布局
- 保持灵活性

#### 例子 3：Sidebar 组件

```tsx
// sidebar.tsx
className="
  group-data-[collapsible=icon]:size-8!
  group-data-[collapsible=offcanvas]:w-0
  group-data-[variant=floating]:rounded-lg
  group-data-[variant=floating]:border
  group-data-[variant=floating]:shadow-sm
"
```

**分解**：
1. `group-data-[collapsible=icon]:size-8!` - 图标模式时固定大小（!important）
2. `group-data-[collapsible=offcanvas]:w-0` - 抽屉模式时宽度为 0
3. `group-data-[variant=floating]:rounded-lg` - 浮动模式时圆角

**为什么这样设计？**
- 支持多种布局模式
- 通过数据属性控制，而不是 props
- 更灵活的状态管理

## 🔍 选择器优先级和覆盖

### 优先级规则

```tsx
// 优先级从低到高
<div className="
  bg-blue-500                    // 基础样式
  data-[state=active]:bg-red-500 // 数据属性（更高优先级）
  [&.active]:bg-green-500        // 类选择器（更高优先级）
  !bg-yellow-500                 // !important（最高优先级）
">
```

### 实际应用

```tsx
// 实际例子：switch.tsx
className="
  data-[state=checked]:bg-primary
  data-[state=unchecked]:bg-input
  dark:data-[state=unchecked]:bg-input/80
"
```

**解释**：
- 默认：`bg-input`
- 选中：`bg-primary`（覆盖默认）
- 暗色模式未选中：`bg-input/80`（覆盖默认）

## 🎯 最佳实践

### 1. 选择器命名

```tsx
// ✅ 好：使用语义化的数据属性
<div className="data-[state=open]:bg-blue-500">

// ❌ 不好：使用非语义的类
<div className="[&.open]:bg-blue-500">
```

### 2. 性能考虑

```tsx
// ✅ 好：简单选择器
<div className="[&_svg]:size-4">

// ❌ 不好：过于复杂的选择器（可能影响性能）
<div className="[&_svg:not([class*='size-']):not([class*='w-']):not([class*='h-'])]:size-4">
```

### 3. 可维护性

```tsx
// ✅ 好：清晰的选择器
<div className="
  [&_svg]:pointer-events-none
  [&_svg]:size-4
  [&>button]:hidden
">

// ❌ 不好：难以理解的选择器
<div className="[&_*:not([class*='hidden'])]:block">
```

## 🎓 关键要点

1. **`[&_selector]`** - 子选择器，选择所有匹配的子元素
2. **`[&>selector]`** - 直接子选择器，只选择直接子元素
3. **`data-[attr=value]`** - 数据属性选择器，用于状态管理
4. **`aria-[attr]`** - ARIA 属性选择器，用于可访问性
5. **`has-[selector]`** - :has() 伪类，根据子元素状态改变样式
6. **`group-*`** - 组选择器，基于父元素状态
7. **`peer-*`** - 同级选择器，基于同级元素状态
8. **`@container`** - 容器查询，基于容器宽度

## 🔍 更多高级特性

### 1. CSS 变量在 Tailwind 中的使用

```tsx
// 实际例子：sidebar.tsx
<div
  style={{ '--sidebar-width': '16rem' }}
  className="w-(--sidebar-width)"
>
  {/* 使用 CSS 变量 */}
</div>
```

**语法**：`w-(--variable-name)` = 使用 CSS 变量

### 2. 计算值

```tsx
// 实际例子：sidebar.tsx
className="
  w-[calc(var(--sidebar-width-icon)+(--spacing(4)))]
  group-data-[collapsible=offcanvas]:-start-[calc(var(--sidebar-width))]
"
```

**解释**：
- `calc(...)` - CSS 计算函数
- `--spacing(4)` - Tailwind 间距函数（等同于 `1rem`）

### 3. 复杂的状态组合

```tsx
// 实际例子：sidebar.tsx
className="
  [[data-side=left][data-state=collapsed]_&]:cursor-e-resize
  rtl:[[data-side=left][data-state=collapsed]_&]:cursor-w-resize
"
```

**解释**：
- `[[data-side=left][data-state=collapsed]_&]` - 同时满足两个条件
- `rtl:` - RTL（从右到左）布局前缀

### 4. 伪元素选择器

```tsx
// 实际例子：sidebar.tsx
className="
  hover:after:bg-sidebar-border
  after:absolute
  after:inset-y-0
  after:start-1/2
  after:w-[2px]
"
```

**解释**：
- `after:` - `::after` 伪元素
- `before:` - `::before` 伪元素

### 5. 属性选择器的高级用法

```tsx
// 实际例子：input.tsx
className="
  file:text-foreground
  placeholder:text-muted-foreground
  selection:bg-primary
"
```

**解释**：
- `file:` - `::file-selector-button` 伪元素（文件输入按钮）
- `placeholder:` - `::placeholder` 伪元素
- `selection:` - `::selection` 伪元素（文本选中）

## 🎯 实战：解析复杂组件

### 例子：Sidebar 组件的完整分析

```tsx
// sidebar.tsx 中的复杂选择器
className={cn(
  // 基础样式
  'group peer text-sidebar-foreground hidden md:block',
  
  // 数据属性选择器
  'group-data-[collapsible=icon]:size-8!',
  'group-data-[collapsible=offcanvas]:w-0',
  'group-data-[variant=floating]:rounded-lg',
  
  // 计算值
  'w-[calc(var(--sidebar-width-icon)+(--spacing(4)))]',
  
  // 复杂状态组合
  '[[data-side=left][data-state=collapsed]_&]:cursor-e-resize',
  
  // RTL 支持
  'rtl:group-data-[side=right]:cursor-w-resize',
  
  // 伪元素
  'hover:after:bg-sidebar-border after:absolute after:inset-y-0',
  
  // 子选择器
  '[&>button]:hidden',
  '[&_svg]:size-4',
  
  // 同级选择器
  'peer-data-[variant=inset]:m-2',
  
  // 容器查询
  '@container/sidebar @[480px]:flex-row',
)}
```

**分解理解**：
1. **基础样式**：定义基本外观
2. **数据属性**：根据组件状态改变样式
3. **计算值**：动态计算尺寸
4. **复杂状态**：多个条件组合
5. **RTL 支持**：从右到左布局
6. **伪元素**：装饰性元素
7. **子选择器**：控制子元素
8. **同级选择器**：响应同级元素状态
9. **容器查询**：基于容器宽度

## 🎓 最佳实践总结

### 1. 选择器的优先级

```tsx
// 从简单到复杂
<div className="
  bg-blue-500                           // 1. 基础样式
  hover:bg-blue-600                     // 2. 状态变体
  data-[state=active]:bg-blue-700       // 3. 数据属性
  [&_svg]:size-4                        // 4. 子选择器
  has-[.error]:border-red-500           // 5. :has() 伪类
  group-data-[variant=primary]:bg-red   // 6. 组选择器
">
```

### 2. 性能考虑

```tsx
// ✅ 好：简单选择器
<div className="[&_svg]:size-4">

// ⚠️ 注意：复杂选择器可能影响性能
<div className="[&_svg:not([class*='size-']):not([class*='w-']):not([class*='h-'])]:size-4">
```

### 3. 可维护性

```tsx
// ✅ 好：清晰的选择器
<div className="
  [&_svg]:pointer-events-none
  [&_svg]:size-4
  data-[state=open]:bg-blue-500
">

// ❌ 不好：难以理解
<div className="[&_*:not([class*='hidden']):not([class*='sr-only'])]:block">
```

## 📖 下一步

现在你已经掌握了 Tailwind 的高级选择器，可以：
1. 查看实际使用（特别是 `sidebar.tsx`、`sheet.tsx`、`button.tsx`）
2. 尝试创建自己的高级选择器
3. 优化现有组件的样式
4. 学习更多 Tailwind 4 的新特性

## ⚠️ 重要：Tailwind 4 的最佳实践

**Tailwind 4 推荐的方式**（项目已使用）：

- ✅ **使用 `@theme`**：替代 `tailwind.config.js` 配置主题
- ✅ **使用 `@utility`**：替代插件创建自定义工具类
- ✅ **使用 `oklch()`**：替代 `rgb()` / `hsl()` 颜色函数
- ✅ **使用容器查询**：`@container`、`@[480px]:grid-cols-2`

**为什么这样做**：
- Tailwind 4 推荐使用这些新特性
- 更好的 CSS 变量集成
- 更简洁的配置方式

**详细内容**：查看 [15-现代化实践和最佳选择.md](./15-现代化实践和最佳选择.md)

## 🔗 相关教程

- [03-Tailwind实战.md](./03-Tailwind实战.md) - Tailwind 实战
- [13-React19和Tailwind4新特性.md](./13-React19和Tailwind4新特性.md) - 最新特性
- [15-现代化实践和最佳选择.md](./15-现代化实践和最佳选择.md) - **现代化实践指南**

