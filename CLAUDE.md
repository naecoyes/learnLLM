# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个单页交互式网站，用于向初学者展示和解释大语言模型（LLM）的工作原理。网站使用原生HTML/CSS/JavaScript构建，包含响应式设计和交互式可视化功能。

## 项目结构

```
learnLLM/
├── index.html          # 主页面文件 - 包含所有HTML结构、CSS样式和JavaScript逻辑
```

## 技术栈

- **前端**: 原生HTML5, CSS3, JavaScript (ES6+)
- **样式**: Tailwind CSS (通过CDN), 自定义CSS变量和动画
- **字体**: Google Fonts Inter字体
- **状态管理**: 原生JavaScript
- **交互**: 原生事件监听器和DOM操作

## 核心功能模块

### 页面区域 (按ID标识)
- `#home` - 首页英雄区域
- `#architecture` - 模型架构展示
- `#workflow` - 工作流程演示
- `#concepts` - 核心概念卡片
- `#interactive-demo` - 交互式演示区

### 交互功能
- `startWorkflowDemo()` - 工作流动画演示
- `startTokenizationDemo()` - 词元化演示
- `startAttentionDemo()` - 注意力机制可视化
- `resetDemo()` - 重置演示状态

### 样式系统
- `.transformer-node` - 可交互组件样式
- `.neon-border` - 发光边框效果
- `.hero-gradient` - 渐变背景
- CSS变量用于颜色和动画

## 开发命令

```bash
# 启动本地服务器（推荐）
python -m http.server 8000
# 或使用Node.js
npx http-server
# 或使用PHP
php -S localhost:8000

# 检查HTML语法
# (使用浏览器开发者工具或在线验证器)

# 测试响应式设计
# 在浏览器中按F12，使用设备模拟器
```

## 修改指导

### 添加新内容
1. 在相应`<section>`内添加HTML
2. 为新元素添加`.transformer-node`类以保持一致性
3. 在JS中添加相应的事件监听器

### 样式修改
- 使用Tailwind CSS实用类
- 自定义样式添加到`<style>`标签内
- 动画使用CSS transition/transform

### 交互功能
- 事件监听器添加到`<script>`标签末尾
- 保持现有的函数命名约定
- 使用语义化的ID和类名

## 文件说明

**index.html** (20KB, 413行)
- 1-37行: 文档头和全局样式
- 38-230行: HTML结构 (5个主要区域)
- 231-413行: JavaScript交互逻辑
- 使用语义化HTML和ARIA标签
- 移动优先的响应式设计