# API文档

本文档提供xzy新标签页扩展的完整API参考，适用于扩展开发和集成。

## 📋 API概述

xzy新标签页扩展提供了API接口，支持模块间通信、外部集成和功能扩展。

## 🔔 通知系统API

### 通知管理 (NotificationManager)

```javascript
// 显示通知
ExtensionNotification.show({
  type: 'info', // 'info' | 'success' | 'warning' | 'error'
  title: '通知标题',
  message: '通知内容',
  duration: 3000,
  actions: [
    {
      text: '确定',
      action: () => console.log('用户点击确定')
    }
  ]
});

// 快捷方法
ExtensionNotification.success('操作成功！');
ExtensionNotification.error('发生错误！');
ExtensionNotification.warning('注意事项');
ExtensionNotification.info('提示信息');

// 显示加载通知
const loadingId = ExtensionNotification.loading('正在处理...');
ExtensionNotification.remove(loadingId);
```

### 通知管理API

```javascript
// 获取所有通知
const notifications = ExtensionNotification.getAll();

// 清除所有通知
ExtensionNotification.clearAll();

// 清除特定类型通知
ExtensionNotification.clearByType('info');

// 获取通知历史
const history = ExtensionNotification.getHistory();

// 配置通知设置
ExtensionNotification.configure({
  position: 'top-right',
  maxVisible: 5,
  defaultDuration: 3000
});
```

 消息通信API

### Chrome扩展消息

```javascript
// 发送消息到后台脚本
const response = await MessageManager.sendToBackground({
  action: 'getData',
  data: { key: 'value' }
});

// 发送消息到内容脚本
await MessageManager.sendToContentScript(tabId, {
  action: 'highlightText',
  text: 'search term'
});

// 监听消息
MessageManager.onMessage((message, sender, sendResponse) => {
  if (message.action === 'getData') {
    sendResponse({ success: true, data: {} });
  }
});
```

### 跨标签页通信

```javascript
// 广播消息到所有标签页
BroadcastManager.send('theme:changed', { theme: 'dark' });

// 监听广播消息
BroadcastManager.onMessage('theme:changed', (data) => {
  console.log('主题已变更:', data.theme);
});
```

## 🔧 实用工具API

### 国际化 (I18n)

```javascript
// 获取本地化文本
const text = I18nManager.getMessage('searchPlaceholder');

// 带参数的本地化
const text = I18nManager.getMessage('greeting', ['用户名']);

// 获取当前语言
const language = I18nManager.getUILanguage();

// 本地化页面
I18nManager.localizeHTML();
```

### 验证工具 (Validator)

```javascript
// URL验证
const isValidURL = Validator.isValidURL('https://example.com');

// 邮箱验证
const isValidEmail = Validator.isValidEmail('user@example.com');

// HTML消毒
const cleanHTML = Validator.sanitizeHTML('<script>alert("xss")</script>Hello');

// 搜索查询验证
const cleanQuery = Validator.validateSearchQuery('user input');
```

### 性能工具 (Performance)

```javascript
// 开始性能计时
PerformanceManager.mark('start');

// 结束计时并获取耗时
const duration = PerformanceManager.measure('start');

// 内存使用情况
const memoryInfo = PerformanceManager.getMemoryUsage();

// 清理缓存
PerformanceManager.clearCache();
```

## 🔌 扩展接口

### 插件系统

```javascript
// 注册插件
PluginManager.register('myPlugin', {
  name: '我的插件',
  version: '1.0.0',
  init: () => {
    // 插件初始化逻辑
  },
  destroy: () => {
    // 插件清理逻辑
  }
});

// 启用插件
PluginManager.enable('myPlugin');

// 禁用插件
PluginManager.disable('myPlugin');

// 获取插件列表
const plugins = PluginManager.getAll();
```

本API文档持续更新中，如有疑问请查看源代码或提交Issue。

[← 用户使用手册](用户使用手册.md) | [返回首页](Home.md)
