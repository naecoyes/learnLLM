# LLM模型探索者 - 交互式学习平台

一个专为初学者设计的交互式网站，用于学习和理解大语言模型（LLM）的工作原理和Transformer架构。

## 🌟 功能特性

### 🎯 核心功能
- **可视化架构展示** - Transformer模型组件的交互式解析
- **工作流程演示** - 文本处理流程的动态展示
- **实时交互演示** - 词元化和注意力机制的可视化
- **模型参数调节** - 调节参数观察模型行为变化
- **学习进度跟踪** - 跟踪学习完成度
- **响应式设计** - 支持移动端和桌面端

### 📊 页面模块

1. **首页 (Home)**
   - 吸引人的英雄区域
   - LLM概念概览
   - 学习路径导航

2. **模型架构 (Architecture)**
   - Transformer组件分解
   - 交互式组件说明
   - 可点击的架构图

3. **工作流程 (Workflow)**
   - 文本处理步骤演示
   - 自动化流程动画
   - 步骤控制按钮

4. **核心概念 (Concepts)**
   - 注意力机制
   - 位置编码
   - 预训练过程

5. **交互式演示 (Interactive Demo)**
   - 实时词元化
   - 注意力权重可视化
   - 模型参数调节器

6. **学习资源 (Resources)**
   - 论文阅读
   - 视频教程
   - 实践项目

## 🛠 技术栈

- **前端**: HTML5, CSS3, JavaScript (ES6+)
- **样式框架**: Tailwind CSS (CDN)
- **字体**: Google Fonts Inter
- **动画**: CSS3 transitions & transforms
- **状态管理**: 原生JavaScript
- **响应式**: 移动优先设计

## 🚀 使用方法

### 本地运行
```bash
# Python
python -m http.server 8000

# Node.js
npx http-server

# PHP
php -S localhost:8000
```

### 浏览器支持
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 🎮 交互功能

### 模型参数调节
- **注意力头数** (1-16): 控制注意力机制的并行头数量
- **温度参数** (0.1-2.0): 调节输出随机性
- **最大长度** (10-100): 设置生成文本长度

### 演示功能
- **词元化演示**: 查看文本如何被分解为token
- **注意力演示**: 可视化注意力权重矩阵
- **工作流演示**: 自动播放处理流程
- **进度跟踪**: 实时学习进度监控

## 📱 移动端优化

- 触摸友好的交互
- 响应式网格布局
- 优化的表单控件
- 手势支持

## 🎨 设计系统

### 颜色方案
- 主色调: 蓝紫渐变 (#667eea → #764ba2)
- 背景色: 白色半透明背景
- 强调色: 蓝色系 (#3B82F6, #1E40AF)

### 动画
- 悬停效果 (transform: translateY(-5px))
- 渐变过渡 (0.3s ease)
- 视差滚动
- 交互动画

## 📁 项目结构

```
learnLLM/
├── index.html      # 主页面 (20KB)
├── CLAUDE.md     # 开发指南
└── README.md     # 项目文档
```

## 🎯 教育目标

本项目旨在帮助初学者：
1. 理解Transformer架构的核心组件
2. 掌握注意力机制的工作原理
3. 了解文本处理的完整流程
4. 通过交互式演示加深理解

## 🌐 部署

项目可以部署到：
- GitHub Pages
- Netlify
- Vercel
- 任何静态网站托管服务

## 📝 开发说明

### 添加新功能
1. 在相应`<section>`中添加HTML
2. 为新元素添加`.transformer-node`类
3. 在`<script>`末尾添加JavaScript逻辑

### 样式修改
- 使用Tailwind CSS实用类
- 自定义样式添加到`<style>`标签
- 保持CSS变量一致性

### 交互开发
- 事件监听器添加到`<script>`末尾
- 保持函数命名约定
- 使用语义化ID和类名

## 📚 学习资源

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [Transformer模型详解](https://jalammar.github.io/illustrated-transformer/)
- [Hugging Face课程](https://huggingface.co/course/)

---

**LLM模型探索者** - 让大语言模型学习变得简单直观