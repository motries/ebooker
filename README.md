# ebooker
for me to learn flutter

## 🚧 开发阶段

请注意，本项目目前处于 Alpha 测试阶段。早期版本中，数据库架构可能会发生重大变更，且未提供迁移脚本。

同时，项目目前也正在持续实验 AI Agent 辅助开发工作流，包括基于 LLM 的代码生成、Flutter UI 重构、长上下文分析以及自动化调试等能力。

## ✨ 核心功能

- 📚 **EPUB 阅读** - 支持 EPUB 2.0/3.0 格式，流畅翻页，自动保存阅读进度，基于 WebView 的完整 EPUB 渲染
- 🗂️ **书架管理** - 自定义分组、多维度排序、批量操作
- 🎨 **优雅界面** - 支持亮暗主题切换，优化移动端阅读体验
- ⚡ **高效架构** - Stream-from-Zip 流式加载 EPUB 压缩文件，提升启动速度与内存效率
- 🤖 **AI 辅助开发实验** - 引入 Agent Workflow、LLM 长上下文分析、Tool Calling 与自动化调试工作流
- 🧠 **上下文工程实践** - 探索基于 AI 的 Flutter 项目级代码理解与多步骤任务拆解能力

---

## 🤖 AI / Agent Workflow

本项目同时作为个人 AI Coding Workflow 的实验平台，用于探索：

- 基于 LLM 的 Flutter/Dart 代码生成
- 多步骤任务拆解（Task Planning）
- 长上下文项目分析
- Agent 辅助调试
- Tool Calling / MCP 实验
- 自动化 UI 重构与代码优化
- 工程级上下文记忆与代码理解

开发过程中会频繁使用大模型进行：

- 复杂页面生成
- Flutter 组件联动分析
- Dart 代码重构
- Bug 分析与修复建议
- 项目结构优化

---

## 🔧 开发者指南

### 环境要求

- Flutter SDK ≥ 3.10.8
- Dart SDK ≥ 3.10.8
- iOS 12.0+ / Android 5.0+ (API Level 21+)

### 从源码构建

1. **克隆项目**

```bash
git clone https://github.com/你的用户名/lumina.git
cd lumina
```

2. **安装依赖**

```bash
flutter pub get
```

3. **运行应用**

```bash
flutter run
```

或指定设备：

```bash
flutter run -d <device-id>
```

### 构建发布版本

#### Android APK

```bash
flutter build apk --release
```

#### iOS

```bash
flutter build ios --release
```

---

## 🗺️ 开发计划

### 阅读器核心能力

- [x] 基础 EPUB 解析与渲染
- [x] Stream-from-Zip 流式加载
- [x] 流畅的翻页动画
- [x] 阅读进度自动保存
- [x] 书架分组管理
- [x] 目录导航
- [x] 自适应亮暗主题
- [x] 国际化支持（中英文）
- [x] 两个 NCX 导航点处于同一页时不进行重复翻页
- [x] 长按图片查看大图
- [x] 简单的滑动翻页模式
- [x] 解决 iOS 下翻页截图速度较慢的问题
- [ ] 导入文件夹
- [ ] 优化打开第一本书时的卡顿
- [x] 导出书库
- [ ] 测试 iOS 下的导入导出功能
- [x] 支持紧凑 / 舒适布局模式
- [ ] 支持显示阅读进度条
- [ ] 竖排与 RTL 阅读支持
- [ ] 关联 EPUB 文件直接打开
- [ ] 编辑书籍元数据（标题、作者等）
- [ ] 阅读设置（字体大小、背景颜色等）
- [ ] 脚注支持
- [ ] 链接跳转

### AI / Agent 能力规划

- [ ] AI-assisted annotation summary
- [ ] LLM-powered semantic search
- [ ] Agent-based reading workflow
- [ ] Local AI recommendation system
- [ ] AI-generated reading insights
- [ ] AI 辅助书籍摘要
- [ ] 基于向量检索的语义搜索
- [ ] 本地化 Agent 阅读工作流
- [ ] AI 阅读行为分析
- [ ] 智能阅读推荐

### 后续优化

- [ ] 更好的颜色表现
- [ ] 云端同步（WebDAV）
- [ ] 搜索功能
- [ ] 注释和书签功能
- [ ] 编辑书籍封面
- [ ] 更多阅读设置选项
- [ ] 异常消息中文支持

---

## 🙏 致谢

本项目使用了以下优秀的开源项目：

- Flutter - Google 的跨平台 UI 工具包
- Riverpod - 响应式状态管理
- Isar - 高性能 NoSQL 数据库

同时感谢 AI Coding 与 Agent 社区提供的工作流与工程实践启发。

---

⭐ 如果这个项目对你有帮助，欢迎点亮 Star！

如有问题或建议，欢迎提交 issue 或 pull request。
