# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

飞书URL保存器 (Feishu URL Saver) - 一个浏览器插件，帮助用户将网页链接、中文说明、备注和标签保存至飞书多维表格，实现信息的结构化管理。

## Core Features

- **配置功能**: 飞书多维表格URL和API密钥配置及验证
- **信息采集**: 自动抓取网页URL和标题，支持手动输入中文说明、备注和标签
- **保存功能**: 将采集信息发送到飞书多维表格，提供即时状态反馈
- **结果引导**: 成功保存后提供跳转到飞书表格的链接

## Technical Architecture

### Browser Extension Components
- **Popup界面**: 插件主界面，包含URL、标题显示和输入表单
- **Background Script**: 处理与飞书API的通信
- **Content Script**: 可选，用于增强网页信息抓取
- **Options Page**: 配置飞书API凭证的设置页面

### Data Flow
1. 用户点击插件图标 → 显示popup界面
2. 自动获取当前页面URL和标题
3. 用户输入中文说明、备注、标签
4. 点击保存按钮 → 调用飞书API
5. 显示保存状态和结果反馈

## API Integration

### Feishu API Requirements
- 多维表格写入权限
- API认证（App ID + App Secret 或 Personal Access Token）
- 数据字段映射：URL、中文说明、备注、标签

### Expected API Calls
- 验证配置连通性
- 向指定多维表格添加新记录
- 错误处理和状态反馈

## User Experience Requirements

### Popup Interface
- 预填充URL和标题字段
- 中文说明、备注、标签输入框
- "保存到飞书"按钮（状态变化：保存中→成功/失败）
- "在飞书查看"链接（保存成功后显示）

### Configuration Flow
- 首次使用引导设置
- API密钥验证机制
- 配置错误提示和重试选项

## Development Considerations

- 支持主流浏览器（Chrome, Firefox, Edge, Safari）
- 中文本地化支持
- 离线缓存和重试机制
- 数据安全和隐私保护
- 响应式设计适配不同屏幕尺寸

## Project Structure (Expected)

```
/
├── src/
│   ├── popup/         # Popup界面相关文件
│   ├── background/    # 后台脚本
│   ├── options/       # 配置页面
│   ├── content/       # 内容脚本
│   └── api/          # 飞书API封装
├── docs/
│   └── mvp-prd.md    # MVP产品需求文档
├── assets/           # 静态资源
└── CLAUDE.md         # 本文件
```

## References

- 详细产品需求参考 `docs/mvp-prd.md`
- 目标用户：内容创作者、研究员、市场分析师
- 核心痛点：浏览器收藏夹功能单一，缺乏结构化管理