---
name: react-frontend-guideline
description: React 前端开发规范。适用于 mall-fe、yf-frontend、webapp 等 React/Next.js 项目。当用户需要编写 React 组件、创建页面、设计 API 服务、编写 Hooks、设计路由，或询问项目代码规范时使用此 skill。确保代码风格与现有项目保持一致。
---

# React 前端开发规范

> ⚠️ **作用范围限制**: 本规范适用于以下 React 项目：
> - `mall-fe`
> - `yf-frontend`
> - `webapp`

本规范基于项目实际代码风格提取，用于指导新代码编写，确保与现有代码库保持一致。

---

## 一、技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| React | 17/18 | 核心框架 |
| Next.js | 11/12/13 | SSR/SSG 框架 |
| TypeScript | 4.5+ | 类型系统 |
| Antd | 3/4/5 | UI 组件库（PC） |
| react-vant | 0.4-3 | UI 组件库（移动端） |
| Zustand | 4/5 | 状态管理 |
| React Query | 4/5 | 数据请求 |
| Tailwind CSS | 3 | 样式方案 |
| styled-jsx | 5 | CSS-in-JS |

---

## 二、目录结构

### 2.1 单体项目（mall-fe、webapp）

```
src/
├── api/              # API 服务
├── comps/            # 公共组件
├── components/       # 业务组件
├── hooks/            # 自定义 Hooks
├── icons/            # SVG 图标
├── images/           # 图片资源
├── libs/             # 工具库
├── pages/            # Next.js 页面
├── store/            # 状态管理
├── utils/            # 工具函数
├── views/            # 页面视图
└── types/            # 类型定义
```

### 2.2 Monorepo 项目（yf-frontend）

```
├── apps/
│   └── [app-name]/
│       ├── src/
│       │   ├── apis/         # API 服务
│       │   ├── components/   # 组件
│       │   ├── hooks/        # Hooks
│       │   ├── modules/      # 业务模块
│       │   ├── pages/        # 页面
│       │   ├── stores/       # 状态管理
│       │   ├── types/        # 类型
│       │   └── utils/        # 工具
│       └── package.json
├── packages/           # 共享包
├── pnpm-workspace.yaml
└── turbo.json
```

---

## 三、组件规范

### 3.1 文件命名

| 类型 | 规范 | 示例 |
|------|------|------|
| 组件文件 | PascalCase.tsx | `CartIconButton.tsx` |
| Hook 文件 | camelCase.ts | `useAddEnquiry.ts` |
| 工具文件 | camelCase.ts | `formatDate.ts` |
| 类型文件 | PascalCase.ts | `UserTypes.ts` |

### 3.2 组件结构

```tsx
import React from 'react';
import { SomeType } from './types';

// 1. 类型定义
interface ComponentProps {
  title: string;
  count?: number;
  onSelect?: (id: string) => void;
}

// 2. 组件实现
const Component: React.FC<ComponentProps> = ({
  title,
  count = 0,
  onSelect,
}) => {
  // Hooks
  const [data, setData] = React.useState(null);

  // 方法
  const handleClick = () => {
    onSelect?.('id');
  };

  // 渲染
  return (
    <div>
      <h1>{title}</h1>
      <p>{count}</p>
      <button onClick={handleClick}>Click</button>
    </div>
  );
};

export default Component;
```

### 3.3 组件导出方式

```tsx
// 方式 1：默认导出（推荐）
export default memo(function CartButton({ className }: Props) {
  return <div />;
});

// 方式 2：具名导出
export const CartButton: React.FC<Props> = ({ className }) => {
  return <div />;
};
```

### 3.4 Hooks 规范

```tsx
// use + 动词命名
const useAddEnquiry = () => {
  // 逻辑
  return {
    addEnquiryListStorage,
    getEnquiryListStorage,
  };
};

export default useAddEnquiry;
```

---

## 四、TypeScript 规范

### 4.1 类型定义

```tsx
// Props 类型
interface UserCardProps {
  user: User;
  showActions?: boolean;
  onUpdate?: (user: User) => void;
}

// 状态类型
interface ListState {
  data: Item[];
  loading: boolean;
  error: Error | null;
}

// API 响应类型
interface ApiResponse<T> {
  code: number;
  data: T;
  message: string;
}
```

### 4.2 类型导出

```tsx
// 在 types 目录统一管理
// types/user.ts
export interface User {
  id: string;
  name: string;
  email: string;
}

export type UserStatus = 'active' | 'inactive';
```

---

## 五、API 服务层

### 5.1 文件结构

```tsx
// api/user.ts
import { fetch } from 'libs/fetch';
import { User } from 'types/user';

/**
 * 获取用户列表
 */
export async function getUserList(params: GetListParams) {
  const res = await fetch('/api/user/list', {
    method: 'POST',
    json: params,
  });
  return res;
}

/**
 * 获取用户详情
 */
export async function getUserDetail(id: string) {
  const res = await fetch(`/api/user/${id}`, {
    method: 'GET',
  });
  return res;
}

/**
 * 创建用户
 */
export async function createUser(data: CreateUserParams) {
  const res = await fetch('/api/user', {
    method: 'POST',
    json: data,
  });
  return res;
}
```

### 5.2 命名规范

```tsx
// 查询
getUserList
getUserDetail
searchUser

// 新增
createUser
addUser

// 修改
updateUser
modifyUser

// 删除
deleteUser
removeUser
```

---

## 六、状态管理

### 6.1 Zustand Store

```tsx
// stores/userStore.ts
import create from 'zustand';

interface UserState {
  user: User | null;
  setUser: (user: User) => void;
  clearUser: () => void;
}

const useUserStore = create<UserState>((set) => ({
  user: null,
  setUser: (user) => set({ user }),
  clearUser: () => set({ user: null }),
}));

export default useUserStore;
```

### 6.2 React Query

```tsx
import { useQuery, useMutation } from '@tanstack/react-query';
import { getUserList, createUser } from 'api/user';

// 查询
const { data, isLoading } = useQuery({
  queryKey: ['userList', params],
  queryFn: () => getUserList(params),
});

// 新增
const mutation = useMutation({
  mutationFn: createUser,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['userList'] });
  },
});
```

---

## 七、样式规范

### 7.1 Tailwind CSS（推荐）

```tsx
<div className="flex items-center gap-2 p-4 bg-white rounded-lg shadow">
  <span className="text-sm text-gray-500">{title}</span>
  <Button type="primary" className="ml-auto">
    操作
  </Button>
</div>
```

### 7.2 styled-jsx

```tsx
<div>
  <span>{title}</span>
  <style jsx>{`
    span {
      color: #333;
      font-size: 14px;
    }
  `}</style>
</div>
```

### 7.3 CSS Modules

```tsx
import styles from './index.module.less';

<div className={styles.container}>
  <span className={styles.title}>{title}</span>
</div>
```

---

## 八、代码提交规范

### 格式

```
<type>(<scope>): <subject>
```

### Type

| 类型 | 说明 |
|------|------|
| feat | 新功能 |
| fix | 修复 bug |
| docs | 文档 |
| style | 格式 |
| refactor | 重构 |
| perf | 性能 |
| test | 测试 |
| chore | 工具 |

### 示例

```
feat(cart): 新增购物车数量显示
fix(order): 修复订单状态显示错误
```

---

## 九、现有代码特点

### 9.1 组件

- 函数组件 + Hooks
- TypeScript 类型定义
- React.memo 优化
- Context 传递数据

### 9.2 页面

- Next.js 文件路由
- getServerSideProps / getStaticProps
- 动态导入：`dynamic(() => import('./Component'))`

### 9.3 状态

- Zustand 全局状态
- React Query 服务端状态
- useState/useReducer 本地状态

### 9.4 样式

- Tailwind CSS 优先
- styled-jsx 补充
- 2 空格缩进

---

## 十、新组件模板

```tsx
import React from 'react';

interface XxxProps {
  title: string;
}

const Xxx: React.FC<XxxProps> = ({ title }) => {
  return (
    <div>
      <h1>{title}</h1>
    </div>
  );
};

export default Xxx;
```

## 十一、新 Hook 模板

```tsx
const useXxx = () => {
  const doSomething = () => {
    // TODO: 实现
  };

  return {
    doSomething,
  };
};

export default useXxx;
```

## 十二、新 API 模板

```tsx
import { fetch } from 'libs/fetch';

/**
 * 描述
 */
export async function getXxxList(params: GetListParams) {
  const res = await fetch('/api/xxx/list', {
    method: 'POST',
    json: params,
  });
  return res;
}
```

---

*⚠️ 本规范适用于 mall-fe、yf-frontend、webapp 项目。*
