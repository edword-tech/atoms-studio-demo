# Atoms Studio

一个免注册、可体验的 AI 应用生成工作台。输入想法后，团队生成单文件网页，可交互预览、继续修改、查看历史版本和导出代码。

## 在线体验与源码

- [在线版本](https://1flnmws.pub.atoms.world/?share_id=share_6fe4563e-e0a1-40eb-aa66-2edecdb75959)
- [GitHub 源码](https://github.com/edword-tech/atoms-studio-demo)
- [架构说明与架构图](docs/architecture.md)

## 快速开始

无需安装依赖。在项目目录运行：

```bash
python3 -m http.server 8000 --directory dist
```

访问 <http://localhost:8000>。点击示例填入需求，或直接输入后点击发送。项目和版本保存在当前浏览器的 localStorage。

## 生成方式

- **本地体验模式（默认）**：使用规则和模板生成习惯、任务、收支应用，其他需求生成通用待办应用。无需注册或密钥；这是确定性模板，不是 AI 模型。可以输入“蓝色”“绿色”“粉色”修改主题；不支持任意自然语言修改。
- **连接 AI 模型**：在左下角“模型设置”配置支持 Chat Completions 的 API 地址、模型和密钥。浏览器直接请求服务商，接口需要支持 CORS。模型返回独立 HTML，后续指令会携带当前代码进行迭代。实际可用性取决于服务商、模型及额度。

密钥保存在本浏览器 localStorage，不会提交到项目源码；请仅在可信设备上使用低权限密钥。应用以 sandbox iframe 预览，生成的代码不会获得宿主页面权限。因为隔离策略，预览页面内的数据可能在刷新时丢失；导出 HTML 后，模板应用可在普通网页环境下使用 localStorage 持久化。

## 已实现

- 新建、切换、重命名项目；项目、对话与版本本地持久化
- 需求输入、三种模板、可选真实模型生成及后续修改
- 交互式预览、桌面/移动尺寸切换、代码查看、版本回看、HTML 导出
- 响应式布局和基础错误提示

## 取舍与后续

这是单用户、浏览器本地原型，不支持跨设备同步、在线协作、服务端项目数据库、生成应用的一键部署或真实多智能体并行。团队角色是 UI 流程表达；真实模型模式是单次模型调用。模板模式不能理解任意需求。下一步优先实现服务端代理和密钥管理、项目云存储与隔离预览，再增加可验证的多角色执行、质量检查和应用发布。

## 提交信息

- 在线体验：[打开 Demo](https://1flnmws.pub.atoms.world/?share_id=share_6fe4563e-e0a1-40eb-aa66-2edecdb75959)。
- GitHub 源码：[atoms-studio-demo](https://github.com/edword-tech/atoms-studio-demo)。
- 文档：本 README 可作为笔试说明，附在提交文档中。

参考：[Atoms 官网](https://atoms.dev/)；题目提供的文档站在开发环境无法访问。
