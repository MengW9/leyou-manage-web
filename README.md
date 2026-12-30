# leyou-manage-web

乐优商城（`leyou`）后台管理前端项目，基于 Vue 2 + Webpack 构建。

## 主要依赖

- Vue 2 / Vue Router
- UI 与图表：Vuetify、Element UI、iView、ECharts、Vue Quill Editor
- HTTP 请求：Axios、`qs`

## 目录结构

```text
.
├── build/                 # Webpack 构建脚本
├── config/                # 开发/生产环境配置
├── src/
│   ├── components/        # 公共组件
│   ├── pages/             # 业务页面
│   ├── router/            # 路由定义
│   ├── config.js          # 接口基础配置
│   ├── http.js            # Axios 封装
│   ├── menu.js            # 侧边栏菜单配置
│   └── mockDB.js          # 本地 mock 数据
├── static/                # 静态资源
└── package.json
```

## 本地开发与构建

```bash
# 安装依赖
npm install

# 本地开发（热更新）
npm run dev

# 生产打包
npm run build
```
