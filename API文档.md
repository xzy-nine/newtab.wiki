# API文档

本文档提供xzy新标签页扩展的完整API参考，适用于扩展开发和集成。

## 📋 API概述

xzy新标签页扩展提供了丰富的API接口，支持模块间通信、外部集成和功能扩展。

### API分类
- **核心API** - 基础功能和工具类
- **模块API** - 各功能模块的专用API
- **通信API** - 消息传递和事件系统
- **存储API** - 数据存储和管理
- **外部API** - 第三方服务集成

## 🔧 核心API

### 初始化管理器 (InitManager)

```javascript
// 获取初始化管理器实例
const initManager = window.initManager;

// 注册模块
initManager.registerModule(name, moduleInstance);

// 获取模块实例
const module = initManager.getModule(name);

// 检查模块是否已初始化
const isInitialized = initManager.isModuleInitialized(name);

// 初始化所有模块
await initManager.init();
```

#### 方法详情

**registerModule(name, module)**
- `name` (string) - 模块名称
- `module` (object) - 模块实例
- 返回: void

**getModule(name)**
- `name` (string) - 模块名称  
- 返回: object | undefined

**isModuleInitialized(name)**
- `name` (string) - 模块名称
- 返回: boolean

### 工具类 (Utils)

```javascript
// 防抖函数
const debouncedFn = utils.debounce(callback, delay);

// 节流函数
const throttledFn = utils.throttle(callback, delay);

// 深度克隆
const cloned = utils.deepClone(object);

// 生成唯一ID
const id = utils.generateId();

// 格式化日期
const formatted = utils.formatDate(date, format);

// 验证URL
const isValid = utils.isValidURL(url);

// 获取文件扩展名
const ext = utils.getFileExtension(filename);
```

#### 方法详情

**debounce(func, wait, immediate)**
- `func` (function) - 要防抖的函数
- `wait` (number) - 延迟时间(ms)
- `immediate` (boolean) - 是否立即执行
- 返回: function

**throttle(func, wait, options)**
- `func` (function) - 要节流的函数
- `wait` (number) - 间隔时间(ms)
- `options` (object) - 配置选项
- 返回: function

### 事件总线 (EventBus)

```javascript
// 订阅事件
eventBus.on(eventName, callback);

// 发布事件
eventBus.emit(eventName, data);

// 取消订阅
eventBus.off(eventName, callback);

// 一次性订阅
eventBus.once(eventName, callback);

// 清除所有监听器
eventBus.clear();
```

#### 事件类型

**系统事件**
- `module:initialized` - 模块初始化完成
- `theme:changed` - 主题切换
- `settings:updated` - 设置更新

**用户事件**
- `search:performed` - 执行搜索
- `bookmark:clicked` - 点击书签
- `ai:message:sent` - AI消息发送

## 🤖 AI模块API

### AI助手 (AIModule)

```javascript
// 获取AI模块实例
const aiModule = initManager.getModule('ai');

// 发送消息
const response = await aiModule.sendMessage(message, options);

// 获取对话历史
const history = aiModule.getConversationHistory();

// 清空对话
aiModule.clearConversation();

// 设置系统提示
aiModule.setSystemPrompt(prompt);

// 流式回复监听
aiModule.onStreamResponse(callback);
```

#### 方法详情

**sendMessage(message, options)**
```javascript
const response = await aiModule.sendMessage('你好', {
  conversationId: 'conv_001',
  stream: true,
  temperature: 0.7,
  maxTokens: 1000
});
```

**onStreamResponse(callback)**
```javascript
aiModule.onStreamResponse((chunk) => {
  console.log('收到回复片段:', chunk.content);
});
```

### AI配置API

```javascript
// 设置AI配置
aiModule.setConfig({
  apiKey: 'your-api-key',
  endpoint: 'https://api.example.com',
  model: 'gpt-3.5-turbo',
  temperature: 0.7
});

// 获取AI配置
const config = aiModule.getConfig();

// 测试AI连接
const isConnected = await aiModule.testConnection();
```

## 📚 书签模块API

### 书签管理 (BookmarksModule)

```javascript
// 获取书签模块实例
const bookmarksModule = initManager.getModule('bookmarks');

// 获取所有书签
const bookmarks = await bookmarksModule.getAll();

// 搜索书签
const results = await bookmarksModule.search(query);

// 获取书签树
const tree = await bookmarksModule.getTree();

// 创建书签
const bookmark = await bookmarksModule.create({
  title: '标题',
  url: 'https://example.com',
  parentId: 'folder_id'
});

// 更新书签
await bookmarksModule.update(bookmarkId, {
  title: '新标题',
  url: 'https://new-url.com'
});

// 删除书签
await bookmarksModule.remove(bookmarkId);
```

#### 数据结构

**书签对象**
```javascript
const bookmark = {
  id: 'bookmark_001',
  title: '网站标题',
  url: 'https://example.com',
  parentId: 'folder_001',
  index: 0,
  dateAdded: 1640995200000,
  favicon: 'https://example.com/favicon.ico',
  custom: {
    icon: 'custom-icon.png',
    pinned: false,
    tags: ['tag1', 'tag2']
  }
};
```

### 书签事件

```javascript
// 监听书签变化
bookmarksModule.onBookmarkCreated((bookmark) => {
  console.log('书签已创建:', bookmark);
});

bookmarksModule.onBookmarkUpdated((id, changes) => {
  console.log('书签已更新:', id, changes);
});

bookmarksModule.onBookmarkRemoved((id) => {
  console.log('书签已删除:', id);
});
```

## 🔍 搜索模块API

### 搜索引擎 (SearchEngineModule)

```javascript
// 获取搜索模块实例
const searchModule = initManager.getModule('searchEngine');

// 执行搜索
searchModule.search(query, engineId);

// 获取搜索引擎列表
const engines = searchModule.getEngines();

// 设置默认搜索引擎
searchModule.setDefaultEngine(engineId);

// 添加自定义搜索引擎
searchModule.addCustomEngine({
  id: 'custom_engine',
  name: '自定义引擎',
  url: 'https://example.com/search?q={searchTerms}',
  icon: 'icon.png'
});

// 获取搜索建议
const suggestions = await searchModule.getSuggestions(query);
```

#### 搜索引擎对象

```javascript
const searchEngine = {
  id: 'google',
  name: 'Google',
  url: 'https://www.google.com/search?q={searchTerms}',
  suggestUrl: 'https://suggestqueries.google.com/complete/search?client=chrome&q={searchTerms}',
  icon: 'google.png',
  shortcut: 'g',
  enabled: true,
  builtin: true
};
```

### 搜索历史API

```javascript
// 获取搜索历史
const history = searchModule.getSearchHistory();

// 添加搜索记录
searchModule.addToHistory(query, engine);

// 清除搜索历史
searchModule.clearHistory();

// 删除特定记录
searchModule.removeFromHistory(recordId);
```

## 🎨 主题模块API

### 主题管理 (ThemeManager)

```javascript
// 获取主题管理器实例
const themeManager = initManager.getModule('themeManager');

// 获取当前主题
const currentTheme = themeManager.getCurrentTheme();

// 设置主题
themeManager.setTheme('dark');

// 获取所有可用主题
const themes = themeManager.getAvailableThemes();

// 注册自定义主题
themeManager.registerTheme('myTheme', {
  name: '我的主题',
  colors: {
    primary: '#007acc',
    background: '#ffffff',
    text: '#333333'
  }
});

// 监听主题变化
themeManager.onThemeChange((theme) => {
  console.log('主题已切换到:', theme);
});
```

### 背景管理 (BackgroundImage)

```javascript
// 获取背景管理器实例
const bgManager = initManager.getModule('backgroundImage');

// 设置背景
bgManager.setBackground({
  type: 'bing', // 'bing' | 'local' | 'color' | 'gradient'
  value: null,
  effects: {
    blur: 0,
    brightness: 100,
    opacity: 100
  }
});

// 获取必应每日壁纸
const bingImage = await bgManager.getBingWallpaper();

// 上传本地图片
bgManager.uploadLocalImage(file);

// 获取背景历史
const history = bgManager.getBackgroundHistory();
```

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

## 💾 存储API

### 存储管理 (StorageManager)

```javascript
// 存储数据
await StorageManager.set('key', value);

// 获取数据
const value = await StorageManager.get('key');

// 获取多个数据
const data = await StorageManager.getMultiple(['key1', 'key2']);

// 删除数据
await StorageManager.remove('key');

// 清空所有数据
await StorageManager.clear();

// 获取存储使用情况
const usage = await StorageManager.getBytesInUse();
```

### 配置管理API

```javascript
// 获取模块配置
const config = await ConfigManager.getModuleConfig('ai');

// 设置模块配置
await ConfigManager.setModuleConfig('ai', {
  apiKey: 'new-key',
  model: 'gpt-4'
});

// 重置模块配置
await ConfigManager.resetModuleConfig('ai');

// 导出所有配置
const allConfig = await ConfigManager.exportConfig();

// 导入配置
await ConfigManager.importConfig(configData);
```

## 📡 消息通信API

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

### 钩子系统

```javascript
// 注册钩子
HookManager.register('beforeSearch', (query) => {
  // 搜索前的处理逻辑
  return modifiedQuery;
});

// 执行钩子
const result = await HookManager.execute('beforeSearch', originalQuery);

// 移除钩子
HookManager.unregister('beforeSearch', hookFunction);
```

## 📊 API使用示例

### 完整的AI对话示例

```javascript
async function startAIConversation() {
  const aiModule = initManager.getModule('ai');
  
  // 配置AI
  aiModule.setConfig({
    apiKey: 'your-api-key',
    model: 'gpt-3.5-turbo',
    temperature: 0.7
  });
  
  // 发送消息
  try {
    const response = await aiModule.sendMessage('你好，AI助手！', {
      stream: true
    });
    
    console.log('AI回复:', response.content);
    
    // 监听流式回复
    aiModule.onStreamResponse((chunk) => {
      console.log('接收到:', chunk.content);
    });
    
  } catch (error) {
    ExtensionNotification.error('AI服务连接失败');
  }
}
```

### 自定义主题示例

```javascript
function createCustomTheme() {
  const themeManager = initManager.getModule('themeManager');
  
  // 注册自定义主题
  themeManager.registerTheme('ocean', {
    name: '海洋主题',
    colors: {
      primary: '#0077be',
      secondary: '#87ceeb',
      background: '#f0f8ff',
      text: '#2c3e50',
      accent: '#ff6b35'
    }
  });
  
  // 应用主题
  themeManager.setTheme('ocean');
  
  // 监听主题变化
  themeManager.onThemeChange((themeName) => {
    ExtensionNotification.success(`主题已切换到: ${themeName}`);
  });
}
```

### 搜索引擎集成示例

```javascript
function addCustomSearchEngine() {
  const searchModule = initManager.getModule('searchEngine');
  
  // 添加自定义搜索引擎
  searchModule.addCustomEngine({
    id: 'github',
    name: 'GitHub',
    url: 'https://github.com/search?q={searchTerms}',
    suggestUrl: null,
    icon: 'github-icon.png',
    shortcut: 'gh'
  });
  
  // 监听搜索事件
  eventBus.on('search:performed', (data) => {
    console.log(`使用 ${data.engine} 搜索: ${data.query}`);
  });
}
```

## 🚨 错误处理

### 标准错误格式

```javascript
const APIError = {
  code: 'MODULE_NOT_FOUND',
  message: '模块未找到',
  details: '指定的模块未在系统中注册',
  timestamp: Date.now()
};
```

### 常见错误代码

- `MODULE_NOT_FOUND` - 模块未找到
- `INVALID_PARAMETER` - 参数无效
- `NETWORK_ERROR` - 网络连接错误
- `STORAGE_QUOTA_EXCEEDED` - 存储配额超限
- `PERMISSION_DENIED` - 权限被拒绝
- `API_RATE_LIMITED` - API调用频率限制

### 错误处理最佳实践

```javascript
try {
  const result = await someAPICall();
  return result;
} catch (error) {
  // 记录错误
  console.error('API调用失败:', error);
  
  // 显示用户友好的错误信息
  ExtensionNotification.error(
    error.message || '操作失败，请稍后重试'
  );
  
  // 返回默认值或抛出处理过的错误
  return null;
}
```

---

本API文档持续更新中，如有疑问请查看源代码或提交Issue。

[← 用户使用手册](用户使用手册.md) | [返回首页](Home.md)
