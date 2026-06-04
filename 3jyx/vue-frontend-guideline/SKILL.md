---
name: ifs-eui-vue-guideline
description: ifs-eui 项目专属 Vue 前端开发规范。仅适用于 ifs-eui 项目。当用户需要编写 Vue 组件、创建新页面、设计 API 服务、编写 Vuex 模块、设计路由，或询问项目代码规范时使用此 skill。确保代码风格与现有项目保持一致。
---

# ifs-eui Vue 前端开发规范

> ⚠️ **作用范围限制**: 本规范仅适用于 `ifs-eui` 项目。

本规范基于项目实际代码风格提取，**不做格式调整**，用于指导新代码编写，确保与现有代码库保持一致。

---

## 一、技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 2.7.16 | 核心框架 |
| Vue Router | 3.6.5 | 路由管理 |
| Vuex | 3.6.2 | 状态管理 |
| Element UI | 2.13.2 | UI 组件库 |
| Webpack | 5.89.0 | 构建工具（Module Federation） |
| ESLint | 8.57.1 | 代码检查 |
| Prettier | 2.8.8 | 代码格式化 |

---

## 二、目录结构

```
src/
├── assets/              # 静态资源
│   ├── image/
│   └── fonts/
├── style/               # 全局样式
│   └── variables.scss
├── lib/                 # 工具库
├── router/              # 路由配置
├── modules/             # 业务模块
│   ├── [module]/
│   │   ├── views/       # 页面组件
│   │   ├── components/  # 公共组件
│   │   ├── service/     # API 服务
│   │   ├── store/       # Vuex
│   │   ├── constant/    # 常量
│   │   ├── common/      # 公共工具
│   │   ├── routes/      # 路由
│   │   └── mixins/      # 混入
├── App.vue
├── main.js
└── bootstrap.js
```

---

## 三、组件规范

### 3.1 文件命名

| 类型 | 规范 | 示例 |
|------|------|------|
| 页面组件 | kebab-case | `supplier-library.vue` |
| 私有组件 | `_xxx.vue` | `_supplier-selector.vue` |
| 组件名 | PascalCase | `SupplierLibrary` |

### 3.2 组件结构

```vue
<template>
    <!-- 4 空格缩进 -->
</template>

<script>
import xxx from 'xxx';

export default {
    name: 'ComponentName',  // PascalCase

    components: {},
    props: {},
    data() {
        return {};
    },
    computed: {},
    watch: {},

    created() {},
    mounted() {},

    methods: {},
};
</script>

<style lang="scss" scoped>
</style>
```

### 3.3 模板格式

**缩进**: 4 个空格

**多属性换行对齐**:
```vue
<el-form
        ref="searchForm"
        :model="condition"
        label-suffix=":"
        label-width="120px"
        @keydown.native.enter.prevent="onSearch">
</el-form>
```

**自闭合标签**:
```vue
<!-- 普通元素 -->
<el-input v-model="value" />

<!-- 自定义组件 -->
<paut-enum-selector
        :data="TypeEnum"
        v-model="condition.type">
</paut-enum-selector>
```

**插槽写法**:
```vue
<!-- v-slot 写法 -->
<template v-slot:header>
    <el-row>...</el-row>
</template>

<!-- slot-scope 写法 -->
<el-table-column label="名称">
    <template slot-scope="{row}">
        {{ row.name }}
    </template>
</el-table-column>
```

**事件绑定**:
```vue
<!-- kebab-case -->
@click="handleClick"
@keydown.native.enter.prevent="onSearch"

<!-- 修饰符 -->
v-model.trim="condition.name"
v-model.number="condition.age"
```

### 3.4 Props 定义

```javascript
props: {
    // 简单定义
    title: String,

    // 对象定义
    list: {
        type: Array,
        default: () => [],
    },

    // 校验
    status: {
        type: String,
        default: 'active',
        validator: (val) => ['active', 'inactive'].includes(val),
    },
},
```

---

## 四、JavaScript 规范

### 4.1 变量命名

| 类型 | 规范 | 示例 |
|------|------|------|
| 普通变量 | camelCase | `userName`, `dataList` |
| 常量 | UPPER_SNAKE_CASE | `MAX_COUNT` |
| 布尔 | is/has/can | `isVisible`, `hasPermission` |
| 私有 | 下划线前缀 | `_instance` |

### 4.2 导入顺序

```javascript
// 1. 第三方库
import _ from 'lodash';
import moment from 'moment';

// 2. 别名模块
import { BasisConstant } from '@common/constant';
import UserService from '@tender/service/user';

// 3. 相对路径
import utils from './utils';
```

### 4.3 方法命名

```javascript
methods: {
    // 查询/重置
    onSearch() {},
    onReset() {},

    // 事件处理
    handleSelect() {},
    handleSubmit() {},

    // 获取数据
    fetchData() {},
    getDetail() {},

    // 格式化
    formatDate() {},
}
```

---

## 五、样式规范

### 5.1 缩进

- **4 个空格**

### 5.2 选择器命名

```scss
// BEM 命名
.user-list {
    &__header {
        // 子元素
    }

    &__item {
        &--active {
            // 修饰符
        }
    }
}

// 语义化
.page-container {}
.table-wrapper {}
.form-item {}
```

### 5.3 作用域

```vue
<style lang="scss" scoped>
.component {
    color: #409eff;
}
</style>
```

---

## 六、API 服务层

### 6.1 文件结构

```javascript
// service/xxx.js
import request from '@common/utils/request';

const XxxService = {
    getList(params) {
        return request({
            url: '/api/xxx/list',
            method: 'get',
            params,
        });
    },

    getDetail(id) {
        return request({
            url: `/api/xxx/${id}`,
            method: 'get',
        });
    },

    create(data) {
        return request({
            url: '/api/xxx',
            method: 'post',
            data,
        });
    },

    update(id, data) {
        return request({
            url: `/api/xxx/${id}`,
            method: 'put',
            data,
        });
    },

    delete(id) {
        return request({
            url: `/api/xxx/${id}`,
            method: 'delete',
        });
    },
};

export default XxxService;
```

### 6.2 路径别名

```javascript
'@': resolve('src'),
'@common': resolve('src/modules/common'),
'@tender': resolve('src/modules/tender'),
'@auth': resolve('src/modules/auth'),
```

---

## 七、代码提交规范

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
feat(user): 新增用户导出功能
fix(order): 修复订单状态显示错误
```

---

## 八、现有代码特点

### 8.1 模板

- 使用 `paut-*` 自定义组件
- `el-form` 表单布局
- `el-table` 表格展示
- `slot-scope` 插槽
- `v-model.sync` 双向绑定

### 8.2 脚本

- `data()` 返回对象
- `methods` 平铺方法
- `async/await` 异步处理
- `$message` 提示
- `$router.push` 路由跳转

### 8.3 样式

- SCSS 预处理
- scoped 作用域
- 4 空格缩进

---

## 九、新组件模板

```vue
<template>
    <div class="xxx-list">
        <!-- TODO: 实现组件 -->
    </div>
</template>

<script>
export default {
    name: 'XxxList',
    props: {},
    data() {
        return {};
    },
    methods: {},
};
</script>

<style lang="scss" scoped>
.xxx-list {
    // TODO: 添加样式
}
</style>
```

---

## 十、新 Service 模板

```javascript
import request from '@common/utils/request';

const XxxService = {
    getList(params) {
        return request({
            url: '/api/xxx/list',
            method: 'get',
            params,
        });
    },
};

export default XxxService;
```

---

*⚠️ 本规范仅适用于 ifs-eui 项目。*
