# 项目说明

媒体文件浏览器，使用 Next.js 16（App Router）、React 19、JavaScript 和 Tailwind CSS 4。

## 目录
- `app/`：页面、布局和 API 路由。
- `components/`：通用组件；`context/`：共享状态。
- `lib/`、`utils/`：业务逻辑和工具；`scripts/`：媒体处理脚本。

## 常用命令
- `npm run dev`：启动开发服务，端口 `8080`。
- `npm run lint`：代码检查。
- `npm run build`：生产构建。
- `npm start`：启动生产服务。

## 开发约定
- 遵循现有代码风格和 `.editorconfig`，使用 4 空格缩进。
- 修改保持聚焦，优先复用已有组件和工具。
- 代码修改后运行相关检查；涉及页面交互时手动验证。
