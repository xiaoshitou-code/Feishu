# 技术方案设计文档

## 项目概述

**项目名称**: 飞书URL保存器 (Feishu URL Saver)  
**项目类型**: Chrome浏览器扩展插件  
**目标平台**: Chrome、Firefox、Edge、Safari  

## 技术选型

### 核心技术栈
- **扩展框架**: Chrome Extension Manifest V3
- **前端技术**: HTML5 + CSS3 + Vanilla JavaScript
- **样式方案**: Tailwind CSS (CDN版本)
- **API通信**: Fetch API + Chrome Extension APIs
- **数据存储**: chrome.storage.local / chrome.storage.sync
- **图标设计**: SVG格式图标

### 选型理由
1. **开发门槛低**: 使用原生Web技术，学习成本最小
2. **部署简单**: 侧载安装，无需应用商店审核
3. **跨平台兼容**: Manifest V3支持主流浏览器
4. **维护成本低**: 无复杂依赖，长期维护容易

## 系统架构

### 扩展组件结构
```
feishu-url-saver/
├── manifest.json          # 扩展配置文件
├── icons/                 # 图标资源
│   ├── icon16.png
│   ├── icon32.png
│   ├── icon48.png
│   └── icon128.png
├── popup/                 # 弹窗界面
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
├── background/            # 后台服务
│   └── background.js
├── options/               # 配置页面
│   ├── options.html
│   ├── options.css
│   └── options.js
├── content/               # 内容脚本(可选)
│   └── content.js
└── lib/                   # 公共库
    └── feishu-api.js      # 飞书API封装
```

### 数据流程图
```mermaid
graph TD
    A[用户点击扩展图标] --> B[显示Popup界面]
    B --> C[自动获取当前页面URL和标题]
    C --> D[用户输入中文说明、备注、标签]
    D --> E[点击保存按钮]
    E --> F[Background Script处理请求]
    F --> G[调用飞书API]
    G --> H[返回处理结果]
    H --> I[显示保存状态]
    I --> J[提供跳转链接]
```

## 详细设计

### 1. 扩展配置 (manifest.json)
```json
{
  "manifest_version": 3,
  "name": "飞书URL保存器",
  "version": "1.0.0",
  "description": "将网页链接保存到飞书多维表格",
  "permissions": [
    "storage",
    "activeTab",
    "scripting"
  ],
  "host_permissions": [
    "https://*.feishu.cn/*"
  ],
  "action": {
    "default_popup": "popup/popup.html",
    "default_title": "保存到飞书"
  },
  "options_page": "options/options.html",
  "background": {
    "service_worker": "background/background.js"
  },
  "icons": {
    "16": "icons/icon16.png",
    "32": "icons/icon32.png",
    "48": "icons/icon48.png",
    "128": "icons/icon128.png"
  }
}
```

### 2. Popup界面设计
```html
<!-- popup.html -->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>飞书URL保存器</title>
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
    <link rel="stylesheet" href="popup.css">
</head>
<body class="w-80">
    <div class="p-4">
        <!-- URL和标题显示 -->
        <div class="mb-4">
            <div class="text-sm text-gray-600 mb-1">URL</div>
            <div class="text-xs text-blue-600 break-all" id="url">...</div>
            <div class="text-sm text-gray-800 font-medium mt-2" id="title">...</div>
        </div>
        
        <!-- 输入表单 -->
        <form id="saveForm">
            <div class="mb-3">
                <label class="block text-sm font-medium text-gray-700 mb-1">中文说明</label>
                <input type="text" id="description" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="输入网页的中文说明">
            </div>
            
            <div class="mb-3">
                <label class="block text-sm font-medium text-gray-700 mb-1">备注</label>
                <textarea id="notes" rows="3" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="添加备注信息"></textarea>
            </div>
            
            <div class="mb-4">
                <label class="block text-sm font-medium text-gray-700 mb-1">标签</label>
                <input type="text" id="tags" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="用逗号分隔多个标签">
            </div>
            
            <button type="submit" id="saveBtn" class="w-full bg-blue-600 text-white py-2 px-4 rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 disabled:bg-gray-400">
                保存到飞书
            </button>
        </form>
        
        <!-- 状态信息 -->
        <div id="status" class="mt-3 text-sm hidden"></div>
        
        <!-- 跳转链接 -->
        <div id="viewLink" class="mt-3 hidden">
            <a href="#" target="_blank" class="text-blue-600 hover:text-blue-800 text-sm">在飞书查看</a>
        </div>
    </div>
    <script src="popup.js"></script>
</body>
</html>
```

### 3. 飞书API封装
```javascript
// lib/feishu-api.js
class FeishuAPI {
    constructor() {
        this.baseUrl = 'https://open.feishu.cn';
    }
    
    // 获取access token
    async getAccessToken(appId, appSecret) {
        const response = await fetch(`${this.baseUrl}/open-apis/auth/v3/tenant_access_token/internal`, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                app_id: appId,
                app_secret: appSecret
            })
        });
        
        const data = await response.json();
        return data.tenant_access_token;
    }
    
    // 保存数据到多维表格
    async saveToBitable(token, appToken, tableId, data) {
        const response = await fetch(`${this.baseUrl}/open-apis/bitable/v1/apps/${appToken}/tables/${tableId}/records`, {
            method: 'POST',
            headers: {
                'Authorization': `Bearer ${token}`,
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                fields: {
                    url: data.url,
                    title: data.title,
                    description: data.description,
                    notes: data.notes,
                    tags: data.tags,
                    created_time: new Date().toISOString()
                }
            })
        });
        
        return response.json();
    }
    
    // 验证配置
    async validateConfig(config) {
        try {
            const token = await this.getAccessToken(config.appId, config.appSecret);
            return { valid: true, token };
        } catch (error) {
            return { valid: false, error: error.message };
        }
    }
}
```

### 4. 数据存储设计
```javascript
// 配置数据结构
const CONFIG_SCHEMA = {
    appId: '',
    appSecret: '',
    appToken: '',
    tableId: '',
    bitableUrl: '',
    lastValidation: null,
    isValid: false
};

// 保存记录数据结构
const RECORD_SCHEMA = {
    url: '',
    title: '',
    description: '',
    notes: '',
    tags: [],
    createdTime: ''
};
```

## 开发计划

### Phase 1: 基础框架搭建 (Day 1-2)
1. 创建项目目录结构
2. 配置 manifest.json
3. 实现基础的 popup 界面
4. 设置 chrome.storage 存储机制

### Phase 2: 核心功能开发 (Day 3-4)
1. 实现飞书 API 封装
2. 开发配置页面功能
3. 集成网页信息抓取
4. 实现保存功能

### Phase 3: 用户体验优化 (Day 5)
1. 添加加载状态和错误处理
2. 实现成功后的跳转链接
3. 优化界面样式和交互
4. 添加输入验证和提示

### Phase 4: 测试和完善 (Day 6)
1. 功能测试和bug修复
2. 性能优化
3. 准备发布文档
4. 用户使用指南

## 部署方案

### 开发环境
1. Chrome 浏览器开发者模式
2. 加载未打包扩展程序
3. 实时调试和测试

### 生产环境
1. 打包为 .crx 文件
2. 提供侧载安装说明
3. 版本管理和更新机制

## 风险评估

### 技术风险
- **API限制**: 飞书API调用频率限制
- **权限问题**: 用户可能没有相应的多维表格权限
- **跨域问题**: 不同浏览器的CORS策略差异

### 解决方案
1. 实现错误重试机制
2. 添加权限检查和引导
3. 使用统一的错误处理机制

## 后续扩展

### 功能扩展
- 支持更多浏览器平台
- 添加批量导入功能
- 集成网页内容截图
- 支持标签管理和搜索

### 技术优化
- 使用Service Worker缓存
- 实现离线保存队列
- 添加数据同步功能
- 性能监控和分析