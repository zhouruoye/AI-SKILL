# AI-SKILL

项目开发规范 Skill 集合，用于指导 AI 辅助编码时保持代码风格一致。

## 目录结构

```
3jyx/
├── ifs-backend-guideline/       # Java Spring Boot 后端规范
├── react-frontend-guideline/    # React 前端规范
└── vue-frontend-guideline/      # Vue (ifs-eui) 前端规范
```

## 规范说明

### Java Spring Boot 后端规范

**适用项目**: 使用 `com.paut.ifs:ifs-sdk-parent` 作为父项目的项目（如 financial、ifs-platform、tender-mgt、workflow 等）

**技术栈**: Spring Boot + Spring Cloud Alibaba、MyBatis、Nacos、Redis、RocketMQ、Elasticsearch

**涵盖内容**:
- 项目分层结构（api / business / contract / job / integration）
- 类、方法、变量命名规范
- Controller / Service / Mapper / Entity / Enum 代码模板
- 数据库建表规范（字段命名、必备字段、索引规范、DDL 文件规范）
- 注释规范、Checkstyle 规则
- 常用工具类说明

### React 前端规范

**适用项目**: mall-fe、yf-frontend、webapp

**技术栈**: React 17/18、Next.js、TypeScript、Antd、Zustand、React Query、Tailwind CSS

**涵盖内容**:
- 单体项目与 Monorepo 两种目录结构
- 组件文件命名与结构模板
- TypeScript 类型定义规范
- API 服务层编写规范
- Zustand / React Query 状态管理
- Tailwind CSS / styled-jsx 样式方案
- Hooks 编写规范

### Vue 前端规范

**适用项目**: ifs-eui

**技术栈**: Vue 2.7、Element UI 2.x、Vuex 3.x、Webpack 5（Module Federation）

**涵盖内容**:
- 模块化目录结构（views / components / service / store / constant）
- 组件模板格式（4 空格缩进、自闭合标签、插槽写法）
- JavaScript 命名与导入顺序
- API Service 层对象式封装
- SCSS 样式规范（BEM 命名、scoped 作用域）
- 路径别名配置

## 提交规范

三套规范统一使用 Conventional Commits 格式：

```
<type>(<scope>): <subject>
```

| type | 说明 |
|------|------|
| feat | 新功能 |
| fix | 修复 bug |
| docs | 文档 |
| style | 格式 |
| refactor | 重构 |
| perf | 性能 |
| test | 测试 |
| chore | 工具 |
