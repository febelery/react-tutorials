# TypeScript 深度解析

基于实际代码，深入理解 TypeScript 的高级特性和最佳实践。

## 🎯 为什么需要 TypeScript？

### 问题：JavaScript 的类型问题

```tsx
// ❌ JavaScript：运行时才发现错误
function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price, 0)
}

calculateTotal([{ price: 10 }, { price: 20 }])  // ✅ 正常
calculateTotal([{ price: '10' }, { price: 20 }])  // ❌ 错误，但运行时才发现
calculateTotal(null)  // ❌ 错误，但运行时才发现
```

**问题**：
- 运行时才发现错误
- 没有类型提示
- 重构困难
- 难以理解代码意图

### 解决方案：TypeScript

```tsx
// ✅ TypeScript：编译时发现错误
interface Item {
  price: number
}

function calculateTotal(items: Item[]): number {
  return items.reduce((sum, item) => sum + item.price, 0)
}

calculateTotal([{ price: 10 }, { price: 20 }])  // ✅ 正常
calculateTotal([{ price: '10' }, { price: 20 }])  // ❌ 编译错误
calculateTotal(null)  // ❌ 编译错误
```

**优势**：
- ✅ 编译时发现错误
- ✅ 类型提示和自动补全
- ✅ 更容易重构
- ✅ 代码即文档

## 📚 基础类型系统

### 1. 基本类型

```tsx
// 原始类型
let name: string = 'John'
let age: number = 30
let isActive: boolean = true
let data: null = null
let value: undefined = undefined

// 数组
let numbers: number[] = [1, 2, 3]
let names: Array<string> = ['John', 'Jane']

// 对象
let user: { name: string; age: number } = { name: 'John', age: 30 }
```

### 2. Interface vs Type

#### Interface（接口）

```tsx
// ✅ 推荐：用于对象形状
interface User {
  id: string
  name: string
  email: string
  age?: number  // 可选属性
}

// 可以扩展
interface Admin extends User {
  role: 'admin'
  permissions: string[]
}

// 可以合并（声明合并）
interface User {
  avatar?: string  // 自动合并到上面的 User
}
```

**实际使用**：

```tsx
// src/types/api.ts
export interface PaginatedResponse<T> {
  data: T[]
  meta: {
    page: number
    pageSize: number
    total: number
    totalPages: number
  }
}

export interface QueryParams {
  page?: number
  pageSize?: number
  sortBy?: string
  sortOrder?: 'asc' | 'desc'
  search?: string
  [key: string]: any  // 索引签名：允许任意额外属性
}
```

#### Type（类型别名）

```tsx
// ✅ 推荐：用于联合类型、交叉类型、复杂类型
type Status = 'idle' | 'loading' | 'success' | 'error'
type ID = string | number
type Callback = (data: string) => void

// 联合类型
type FileUploadView = 'list' | 'card'
type FileUploadStatus = 'idle' | 'uploading' | 'success' | 'error'
```

**实际使用**：

```tsx
// src/types/file-upload.ts
export type FileUploadView = 'list' | 'card'
export type FileUploadCardSize = 'sm' | 'lg' | 'full'
export type FileUploadStatus = 'idle' | 'uploading' | 'success' | 'error'

// 函数类型
export type UploadFunction = (
  file: File,
  options: {
    onProgress?: (progress: number) => void
  }
) => Promise<string>
```

**什么时候用 Interface，什么时候用 Type？**

```tsx
// ✅ Interface：对象形状、可以扩展
interface User { ... }
interface Admin extends User { ... }

// ✅ Type：联合类型、交叉类型、复杂类型
type Status = 'idle' | 'loading'
type UserWithRole = User & { role: string }
type Callback = () => void
```

### 3. 泛型（Generics）

**为什么需要泛型？**

```tsx
// ❌ 问题：需要为每种类型写一个函数
function getFirstString(items: string[]): string {
  return items[0]
}

function getFirstNumber(items: number[]): number {
  return items[0]
}

// ✅ 解决：使用泛型
function getFirst<T>(items: T[]): T {
  return items[0]
}

getFirst<string>(['a', 'b'])  // string
getFirst<number>([1, 2])      // number
```

**实际使用**：

```tsx
// src/types/api.ts
export interface PaginatedResponse<T> {
  data: T[]  // T 是泛型参数，可以是任何类型
  meta: {
    page: number
    pageSize: number
    total: number
    totalPages: number
  }
}

// 使用
type UserResponse = PaginatedResponse<User>
type ProductResponse = PaginatedResponse<Product>
```

**多个泛型参数**：

```tsx
// 实际使用
interface TableState {
  columnFilters: ColumnFiltersState
  pagination: PaginationState
  sorting?: SortingState
  getQueryParams: () => QueryParams
}

// 泛型约束
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key]
}

getProperty({ name: 'John', age: 30 }, 'name')  // ✅
getProperty({ name: 'John', age: 30 }, 'email')  // ❌ 错误
```

## 🔧 高级类型特性

### 1. 联合类型（Union Types）

```tsx
// 实际使用
// src/types/data-grid.ts
export type CellOpts =
  | { variant: 'short-text' }
  | { variant: 'long-text' }
  | { variant: 'number'; min?: number; max?: number; step?: number }
  | { variant: 'select'; options: CellSelectOption[] }
  | { variant: 'multi-select'; options: CellSelectOption[] }
  | { variant: 'checkbox' }
  | { variant: 'date' }
  | { variant: 'url' }
  | { variant: 'file'; maxFileSize?: number; maxFiles?: number }

// 使用
const cell: CellOpts = { variant: 'number', min: 0, max: 100 }
```

**为什么使用联合类型？**

```tsx
// ❌ 问题：使用 any 失去类型安全
function renderCell(cell: any) {
  if (cell.variant === 'number') {
    // TypeScript 不知道 cell 有 min 和 max
  }
}

// ✅ 解决：使用联合类型 + 类型守卫
function renderCell(cell: CellOpts) {
  if (cell.variant === 'number') {
    // TypeScript 知道 cell 是 { variant: 'number'; min?: number; ... }
    console.log(cell.min, cell.max)  // ✅ 类型安全
  }
}
```

### 2. 交叉类型（Intersection Types）

```tsx
// 组合多个类型
interface User {
  name: string
  email: string
}

interface Admin {
  role: 'admin'
  permissions: string[]
}

type AdminUser = User & Admin

// AdminUser 包含 User 和 Admin 的所有属性
const admin: AdminUser = {
  name: 'John',
  email: 'john@example.com',
  role: 'admin',
  permissions: ['read', 'write'],
}
```

### 3. 索引签名（Index Signatures）

```tsx
// 实际使用
// src/types/api.ts
export interface QueryParams {
  page?: number
  pageSize?: number
  sortBy?: string
  sortOrder?: 'asc' | 'desc'
  search?: string
  [key: string]: any  // 索引签名：允许任意额外属性
}

// 使用
const params: QueryParams = {
  page: 1,
  pageSize: 10,
  customFilter: 'value',  // ✅ 允许额外属性
  anotherFilter: 123,     // ✅ 允许额外属性
}
```

**为什么使用索引签名？**

```tsx
// 问题：API 参数可能有很多，无法全部定义
// 解决：使用索引签名允许动态属性
```

### 4. 类型操作符

#### keyof

```tsx
// 获取对象的所有键
interface User {
  id: string
  name: string
  email: string
}

type UserKeys = keyof User  // 'id' | 'name' | 'email'

function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key]
}

const user: User = { id: '1', name: 'John', email: 'john@example.com' }
getProperty(user, 'name')   // ✅
getProperty(user, 'age')    // ❌ 错误
```

#### typeof

```tsx
// 获取值的类型
const user = { id: '1', name: 'John', email: 'john@example.com' }
type User = typeof user  // { id: string; name: string; email: string }

// 获取函数的返回类型
function getUser() {
  return { id: '1', name: 'John' }
}
type User = ReturnType<typeof getUser>  // { id: string; name: string }
```

#### extends（条件类型）

```tsx
// 条件类型
type IsArray<T> = T extends any[] ? true : false

type Test1 = IsArray<string[]>  // true
type Test2 = IsArray<string>     // false

// 实际使用（推断）
type ExtractArrayType<T> = T extends (infer U)[] ? U : never

type Test3 = ExtractArrayType<string[]>  // string
type Test4 = ExtractArrayType<number[]> // number
```

### 5. 工具类型（Utility Types）

#### Partial

```tsx
// 所有属性变为可选
interface User {
  id: string
  name: string
  email: string
}

type PartialUser = Partial<User>
// { id?: string; name?: string; email?: string }

// 使用场景：更新操作
function updateUser(id: string, updates: Partial<User>) {
  // 只需要更新部分属性
}
```

#### Pick

```tsx
// 选择部分属性
interface User {
  id: string
  name: string
  email: string
  password: string
}

type PublicUser = Pick<User, 'id' | 'name' | 'email'>
// { id: string; name: string; email: string }

// 使用场景：返回数据不包含敏感信息
function getPublicUser(user: User): PublicUser {
  return {
    id: user.id,
    name: user.name,
    email: user.email,
  }
}
```

#### Omit

```tsx
// 排除部分属性
interface User {
  id: string
  name: string
  email: string
  password: string
}

type UserWithoutPassword = Omit<User, 'password'>
// { id: string; name: string; email: string }

// 使用场景：创建用户时不需要 id
type CreateUserInput = Omit<User, 'id'>
```

#### Record

```tsx
// 创建对象类型
type UserRoles = Record<string, 'admin' | 'user' | 'guest'>
// { [key: string]: 'admin' | 'user' | 'guest' }

const roles: UserRoles = {
  'user1': 'admin',
  'user2': 'user',
}
```

#### Required

```tsx
// 所有属性变为必需
interface User {
  id?: string
  name?: string
  email?: string
}

type RequiredUser = Required<User>
// { id: string; name: string; email: string }
```

#### Readonly

```tsx
// 所有属性变为只读
interface User {
  id: string
  name: string
}

type ReadonlyUser = Readonly<User>
// { readonly id: string; readonly name: string }

const user: ReadonlyUser = { id: '1', name: 'John' }
user.name = 'Jane'  // ❌ 错误
```

## 🎯 实际实际应用

### 1. 模块扩展（Module Augmentation）

**实际使用**：

```tsx
// src/types/data-grid.ts
declare module '@tanstack/react-table' {
  interface ColumnMeta {
    label?: string
    cell?: CellOpts
  }

  interface TableMeta {
    dataGridRef?: React.RefObject<HTMLElement | null>
    cellMapRef?: React.RefObject<Map<string, HTMLDivElement>>
    focusedCell?: CellPosition | null
    editingCell?: CellPosition | null
    // ... 更多属性
  }
}
```

**为什么使用模块扩展？**

```tsx
// 问题：第三方库的类型定义不完整
// 解决：扩展第三方库的类型定义

// 使用
const column = {
  accessorKey: 'name',
  meta: {
    label: '姓名',
    cell: { variant: 'short-text' },  // ✅ 类型安全
  },
}
```

### 2. 类型导出和导入

**实际使用**：

```tsx
// src/types/index.ts
// API types
export * from './api'

// Table types - 显式导出以避免 QueryParams 命名冲突
export type { TableState, TableStateOptions } from './table'

// Navigation types
export * from './navigation'

// File upload types
export * from './file-upload'
```

**为什么使用 `export type`？**

```tsx
// ✅ 推荐：类型导入（不会影响运行时）
import type { User } from '@/types/user'

// ❌ 不推荐：值导入（可能影响打包）
import { User } from '@/types/user'  // 如果 User 是类型，不应该这样导入

// 项目配置：eslint.config.js
'@typescript-eslint/consistent-type-imports': [
  'error',
  {
    prefer: 'type-imports',
    fixStyle: 'inline-type-imports',
  },
]
```

### 3. 函数类型

**实际使用**：

```tsx
// src/types/file-upload.ts
export type UploadFunction = (
  file: File,
  options: {
    onProgress?: (progress: number) => void
  }
) => Promise<string>

// 使用
const upload: UploadFunction = async (file, options) => {
  // 实现上传逻辑
  return 'url'
}
```

**为什么使用函数类型？**

```tsx
// ✅ 类型安全：确保函数签名正确
function handleUpload(uploadFn: UploadFunction) {
  uploadFn(file, { onProgress: (p) => console.log(p) })
}

// ❌ 问题：使用 any 失去类型安全
function handleUpload(uploadFn: any) {
  uploadFn(file, { onProgress: (p) => console.log(p) })
}
```

### 4. 类型守卫（Type Guards）

```tsx
// 类型守卫：运行时检查类型
function isUser(obj: unknown): obj is User {
  return (
    typeof obj === 'object' &&
    obj !== null &&
    'id' in obj &&
    'name' in obj &&
    'email' in obj
  )
}

// 使用
function processData(data: unknown) {
  if (isUser(data)) {
    // TypeScript 知道 data 是 User 类型
    console.log(data.name)  // ✅ 类型安全
  }
}
```

### 5. 类型断言（Type Assertions）

```tsx
// 类型断言：告诉 TypeScript 某个值的类型
const data = response.data as User

// 双重断言（谨慎使用）
const data = response.data as unknown as User

// 非空断言（谨慎使用）
const user = users.find(u => u.id === id)!
user.name  // 假设 user 一定存在
```

**什么时候使用类型断言？**

```tsx
// ✅ 使用场景：
// 1. 从 API 获取数据（已知类型）
const user = response.data as User

// 2. DOM 操作
const element = document.getElementById('app') as HTMLDivElement

// ❌ 避免使用：
// 1. 逃避类型检查
const data = response.data as any  // 不要这样做

// 2. 不确定类型时
const user = response.data as User  // 如果不确定，应该使用类型守卫
```

## 🔍 高级技巧

### 1. 条件类型和 infer

```tsx
// 提取 Promise 的类型
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T

type Test1 = UnwrapPromise<Promise<string>>  // string
type Test2 = UnwrapPromise<string>          // string

// 提取数组元素的类型
type ArrayElement<T> = T extends (infer U)[] ? U : never

type Test3 = ArrayElement<string[]>  // string
type Test4 = ArrayElement<number[]>  // number
```

### 2. 模板字面量类型

```tsx
// TypeScript 4.1+
type EventName = `on${Capitalize<string>}`

type Test = EventName  // 'onClick' | 'onChange' | 'onSubmit' | ...

// 实际实际应用
type ApiEndpoint = `/api/${string}`

const endpoint: ApiEndpoint = '/api/users'  // ✅
const endpoint2: ApiEndpoint = '/users'     // ❌ 错误
```

### 3. const 断言

```tsx
// as const：将类型推断为字面量类型
const status = 'idle' as const
// status 的类型是 'idle'，而不是 string

const statuses = ['idle', 'loading', 'success'] as const
// statuses 的类型是 readonly ['idle', 'loading', 'success']

// 使用
type Status = typeof statuses[number]  // 'idle' | 'loading' | 'success'
```

### 4. satisfies 操作符（TypeScript 4.9+）

```tsx
// satisfies：检查类型但不改变推断类型
const config = {
  apiUrl: 'https://api.example.com',
  timeout: 5000,
} satisfies Config

// config 的类型是 { apiUrl: string; timeout: number }
// 而不是 Config（保留了字面量类型）
```

**实际使用**：

```tsx
// src/api/qiniu.ts
const requestBody = {
  bucket: config.bucket,
  key: file.name,
  expires: 3600,
} satisfies QiniuUptokenRequest

// 为什么使用 satisfies？
// 1. 检查类型是否正确（编译时检查）
// 2. 保留字面量类型（而不是推断为 Config 类型）
// 3. 更好的类型推断
```

**satisfies vs as**：

```tsx
// ❌ as：改变类型，不检查
const config = {
  apiUrl: 'https://api.example.com',
  timeout: 5000,
  invalid: true,  // 错误，但不会报错
} as Config

// ✅ satisfies：检查类型，保留推断类型
const config = {
  apiUrl: 'https://api.example.com',
  timeout: 5000,
  invalid: true,  // ✅ 编译错误
} satisfies Config
```

### 5. z.infer（Zod 类型推断）

**实际使用**：

```tsx
// src/features/components-demo/editor-demo.tsx
import { z } from 'zod'

const formSchema = z.object({
  title: z.string().min(1, '标题不能为空'),
  content: z.string().min(1, '内容不能为空'),
})

// 从 Zod schema 推断类型
type FormValues = z.infer<typeof formSchema>
// { title: string; content: string }

// 使用
const form = useForm<FormValues>({
  resolver: zodResolver(formSchema),
})
```

**为什么使用 z.infer？**

```tsx
// ❌ 问题：手动定义类型，容易不同步
interface FormValues {
  title: string
  content: string
}

const formSchema = z.object({
  title: z.string().min(1),
  content: z.string().min(1),
})

// 如果修改了 schema，类型不会自动更新

// ✅ 解决：从 schema 推断类型
const formSchema = z.object({
  title: z.string().min(1),
  content: z.string().min(1),
})

type FormValues = z.infer<typeof formSchema>
// 类型自动与 schema 同步
```

### 6. as const 的实际应用

**实际使用**：

```tsx
// src/lib/file-utils.ts
const FILE_TYPE_ICONS = {
  image: '🖼️',
  video: '🎥',
  audio: '🎵',
  document: '📄',
  archive: '📦',
  other: '📎',
} as const

// 类型推断
type FileType = keyof typeof FILE_TYPE_ICONS
// 'image' | 'video' | 'audio' | 'document' | 'archive' | 'other'

// 使用
const icon = FILE_TYPE_ICONS[type]  // 类型安全
```

**为什么使用 as const？**

```tsx
// ❌ 不使用 as const：类型是 string
const statuses = ['idle', 'loading', 'success']
// statuses 的类型是 string[]

// ✅ 使用 as const：类型是字面量联合类型
const statuses = ['idle', 'loading', 'success'] as const
// statuses 的类型是 readonly ['idle', 'loading', 'success']

// 可以提取联合类型
type Status = typeof statuses[number]  // 'idle' | 'loading' | 'success'
```

## 🎯 实际最佳实践

### 1. 类型定义组织

```tsx
// ✅ 推荐：按功能组织类型
// src/types/
//   api.ts          // API 相关类型
//   table.ts        // 表格相关类型
//   file-upload.ts  // 文件上传相关类型
//   navigation.ts   // 导航相关类型
//   index.ts        // 统一导出

// ✅ 推荐：使用 index.ts 统一导出
// src/types/index.ts
export * from './api'
export type { TableState, TableStateOptions } from './table'
export * from './navigation'
export * from './file-upload'
```

### 2. 类型命名规范

```tsx
// ✅ 推荐：清晰的命名
interface User { ... }
type UserStatus = 'active' | 'inactive'
type UserResponse = PaginatedResponse<User>

// ❌ 不推荐：模糊的命名
interface U { ... }
type S = 'a' | 'b'
```

### 3. 使用 JSDoc 注释

```tsx
// ✅ 推荐：为类型添加注释
/**
 * 表格状态
 */
export interface TableState {
  /**
   * 列筛选条件
   */
  columnFilters: ColumnFiltersState
  /**
   * 分页状态
   */
  pagination: PaginationState
  /**
   * 生成查询参数
   * 自动将筛选、分页、排序条件转换为API查询参数
   */
  getQueryParams: () => QueryParams
}
```

### 4. 避免 any

```tsx
// ❌ 避免使用 any
function processData(data: any) {
  // 失去类型安全
}

// ✅ 使用 unknown + 类型守卫
function processData(data: unknown) {
  if (isUser(data)) {
    // 类型安全
  }
}

// ✅ 使用泛型
function processData<T>(data: T): T {
  return data
}
```

### 5. 使用类型导入

```tsx
// ✅ 推荐：类型导入
import type { User } from '@/types/user'
import type { TableState } from '@/types/table'

// ✅ 推荐：值和类型分开导入
import { Button } from '@/components/ui/button'
import type { ButtonProps } from '@/components/ui/button'
```

## 🐛 常见错误和解决方案

### 1. 类型不匹配

```tsx
// ❌ 错误
interface User {
  id: string
  name: string
}

const user: User = {
  id: 1,  // 错误：number 不能赋值给 string
  name: 'John',
}

// ✅ 解决
const user: User = {
  id: '1',  // 使用字符串
  name: 'John',
}
```

### 2. 可选属性访问

```tsx
// ❌ 错误
interface User {
  name: string
  email?: string
}

function getEmail(user: User) {
  return user.email.toUpperCase()  // 错误：email 可能是 undefined
}

// ✅ 解决
function getEmail(user: User) {
  return user.email?.toUpperCase()  // 使用可选链
}

// ✅ 解决
function getEmail(user: User) {
  if (user.email) {
    return user.email.toUpperCase()
  }
  return ''
}
```

### 3. 类型断言错误

```tsx
// ❌ 错误：不安全的类型断言
const user = response.data as User  // 如果 response.data 不是 User，会出错

// ✅ 解决：使用类型守卫
function isUser(obj: unknown): obj is User {
  return (
    typeof obj === 'object' &&
    obj !== null &&
    'id' in obj &&
    'name' in obj
  )
}

if (isUser(response.data)) {
  const user = response.data  // 类型安全
}
```

## 🎓 关键要点

1. **使用 TypeScript 的好处**：编译时发现错误、类型提示、更容易重构
2. **Interface vs Type**：Interface 用于对象形状，Type 用于联合类型、交叉类型
3. **泛型**：提高代码复用性，保持类型安全
4. **工具类型**：Partial、Pick、Omit、Record 等简化类型操作
5. **模块扩展**：扩展第三方库的类型定义
6. **类型导入**：使用 `import type` 避免影响运行时
7. **避免 any**：使用 unknown + 类型守卫
8. **类型守卫**：运行时检查类型，确保类型安全
9. **satisfies**：检查类型但不改变推断类型（TypeScript 4.9+）
10. **z.infer**：从 Zod schema 推断类型，保持类型同步
11. **as const**：保留字面量类型，用于联合类型提取

## 📖 下一步

- 查看实际类型定义（`src/types/`）
- 尝试创建自己的类型定义
- 使用 TypeScript 的工具类型简化代码
- 查看 [16-实用开发指南.md](./16-实用开发指南.md) 了解如何调试 TypeScript 错误

## 🔗 相关教程

- [16-实用开发指南.md](./16-实用开发指南.md) - 实用开发指南，包含 TypeScript 错误调试
- [05-项目结构解析.md](./05-项目结构解析.md) - 项目结构，包含类型定义的组织
- [06-组件实战.md](./06-组件实战.md) - 组件开发，包含 TypeScript 类型的使用

