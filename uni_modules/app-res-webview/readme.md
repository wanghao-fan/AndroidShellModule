# AppRes WebView 插件

## 一、插件定位

uni-app x 内置的 `<web-view>` 组件不暴露原生 WebView 实例，无法设置自定义 `WebViewClient`，因此无法拦截 H5 页面发出的网络请求。本插件通过 UTS 原生插件 + `<native-view>` 的方式创建完全可控的 Android WebView，实现以下核心能力：

1. **本地资源拦截**：H5 页面中 `fetch('http://app-res/tmp/xxx.jpg')` 会被拦截，映射到 App 沙盒目录 `USER_DATA_PATH/tmp/xxx.jpg` 的文件流返回，H5 侧零跨域、零 base64 开销，直接拿到 Blob 用于上传。
2. **双向 JS Bridge**：H5 通过 `window.AppResBridge.postMessage(action, data)` 发送消息给 App，App 通过 `evalAppResJS(js)` 向 H5 注入回调。
3. **Activity 重建存活**：调用摄像头等系统 Activity 会导致当前 Activity 重建、模块 `let` 变量全部重置为 null。插件通过 Java `static` 类字段 + View 树遍历兜底，保证 WebView 引用和 JS 队列不丢失。

---

## 二、文件结构

```
uni_modules/app-res-webview/
├── package.json                          # 插件元信息
├── components/
│   └── app-res-webview/
│       └── app-res-webview.uvue          # Vue 组件封装（模板 + 样式 + 事件转发）
└── utssdk/
    ├── index.uts                         # 跨平台入口（条件编译 re-export）
    ├── interface.uts                     # 跨平台类型声明
    └── app-android/
        ├── config.json                   # Android 构建配置
        └── index.uts                     # Android 原生实现（核心）
```

### 各文件职责

| 文件 | 职责 |
|------|------|
| `utssdk/app-android/index.uts` | 核心实现：WebView 创建、URL 拦截、JS Bridge、静态持有者、JS 队列 |
| `components/app-res-webview/app-res-webview.uvue` | Vue 层封装：`<native-view>` 绑定原生 WebView，暴露 props/emits/methods |
| `utssdk/index.uts` | 跨平台入口，通过 `#ifdef APP-ANDROID` 条件编译导出 Android API |
| `utssdk/interface.uts` | 类型定义（`AppResWebViewOptions` 等） |

---

## 三、架构设计

### 3.1 为什么不用内置 `<web-view>`

内置 `<web-view>` 的问题：
- 不暴露 WebView 实例引用，无法调用 `setWebViewClient()`
- 无法重写 `shouldInterceptRequest()`，不能拦截自定义 URL
- 无法注入 `@JavascriptInterface`，H5→App 通信只能走 `uni.postMessage`（功能受限）

本插件的方案：
- 使用 `<native-view>` + `bindAndroidView()` 将手动创建的 WebView 嵌入 uni-app x 的渲染树
- 完全控制 WebView 实例，可以设置任意 WebViewClient / WebChromeClient

### 3.2 通信架构

```
┌─────────────────────────────────────────────────────┐
│                    H5 页面 (Vite)                    │
│                                                     │
│  window.AppResBridge.postMessage(action, data)  ──────── H5 → App (JS Bridge)
│  window.__onAppCallback(callbackId, payload)    ←──── App → H5 (evalJS)
│  fetch('http://app-res/tmp/xxx.jpg')              ──────── 被拦截，返回本地文件流
│                                                     │
└─────────────────────────────────────────────────────┘
          │                        ▲                    │
          ▼                        │                    ▼
┌──────────────────┐   ┌──────────────────┐   ┌──────────────────────┐
│  AppResJsBridge  │   │  evalAppResJS()  │   │ AppResWebViewClient  │
│  @JavascriptIntf │   │  evaluateJs()    │   │ shouldInterceptReq() │
│  postMessage()   │   │  UI thread       │   │ → 本地文件流 + CORS  │
└────────┬─────────┘   └────────▲─────────┘   └──────────┬───────────┘
         │                      │                         │
         ▼                      │                         ▼
┌────────────────────────────────────────────────────────────────────┐
│                     App (uni-app x / UTS)                          │
│                                                                    │
│  AppResHolder (static)         ← WebView引用 + messageHandler      │
│                                + pendingJs 队列                     │
│                                                                    │
│  onMessage 事件              → 页面层处理 (chooseImage/getEnv...)   │
│  copyToAppRes()              → 复制文件到 USER_DATA_PATH/tmp/      │
│  sendToH5()                  → evalAppResJS() 回调 H5              │
└────────────────────────────────────────────────────────────────────┘
```

### 3.3 Activity 重建存活策略

当 App 调用摄像头、相册等系统 Activity 时，当前 Activity 会被销毁重建，UTS 模块级 `let` 变量全部重置为 `null`。

解决方案分三层：

1. **Java static 字段**：`AppResHolder` 类的 `static webView`、`static messageHandler`、`static pendingJs` 存储在 JVM Metaspace 中，只要进程不退出就不会丢失。
2. **onPageFinished 刷新**：页面加载完成时，`onPageFinished` 回调会自动将最新的 WebView 引用写回 `AppResHolder.webView`，并 flush 排队的 JS。
3. **View 树遍历兜底**：如果 static 引用也因模块重载而丢失，`recoverWebView()` 会从 Activity 的 DecorView 开始递归遍历 View 树，找到 WebView 实例并恢复引用。

---

## 四、核心执行逻辑

### 4.1 URL 拦截流程

```
H5: fetch('http://app-res/tmp/photo.jpg')
        │
        ▼
AppResWebViewClient.shouldInterceptRequest()
        │
        ├─ url.startsWith('http://app-res/') ?
        │   ├─ YES → resolveLocalResource(url)
        │   │         │
        │   │         ├─ 提取相对路径: tmp/photo.jpg
        │   │         ├─ 安全过滤: 移除 ../ 防路径穿越
        │   │         ├─ 拼接本地路径: USER_DATA_PATH + /tmp/photo.jpg
        │   │         ├─ 检查文件存在
        │   │         ├─ 猜测 MIME 类型 (MimeTypeMap)
        │   │         ├─ 构建 WebResourceResponse:
        │   │         │   ├─ MIME: image/jpeg
        │   │         │   ├─ 状态: 200 OK
        │   │         │   ├─ Headers: Access-Control-Allow-Origin: *
        │   │         │   └─ Body: FileInputStream(file)
        │   │         └─ 返回给 WebView
        │   │
        │   └─ H5 fetch 正常收到 Response → .blob() 拿到 Blob
        │
        └─ NO → super.shouldInterceptRequest() (正常网络请求)
```

**为什么不会跨域？** `shouldInterceptRequest` 在 WebView 的网络层拦截请求，返回的 `WebResourceResponse` 带有 `Access-Control-Allow-Origin: *` 响应头。对于 WebView（Chromium 内核）来说，这个响应就像是真实服务器返回的，CORS 检查通过，H5 的 `fetch()` 正常拿到数据。

### 4.2 JS Bridge 通信流程

#### H5 → App

```
H5: window.AppResBridge.postMessage('chooseImage', '{"action":"chooseImage","callbackId":"cb_123","sourceType":"camera"}')
        │
        ▼
AppResJsBridge.postMessage(action, jsonData)    ← @JavascriptInterface 注解
        │
        ▼
AppResHolder.messageHandler(action, jsonData)   ← 创建 WebView 时注册的回调
        │
        ▼
app-res-webview.uvue emit('message', { action, data })  ← Vue 事件
        │
        ▼
父组件 @message="onMessage" 处理
```

#### App → H5

```
App 业务逻辑: sendToH5(callbackId, payload)
        │
        ▼
构建 JS: "window.__onAppCallback && window.__onAppCallback('cb_123', {...})"
        │
        ▼
evalAppResJS(js)
        │
        ├─ AppResHolder.webView != null?  → webView.post(EvalJsRunnable)
        ├─ recoverWebView() 成功?         → recovered.post(EvalJsRunnable)
        └─ 都失败?                        → AppResHolder.pendingJs.push(js)
                                             等 onPageFinished 自动 flush
        │
        ▼
EvalJsRunnable.run()  (UI 线程)
        │
        ▼
webView.evaluateJavascript(js, null)
        │
        ▼
H5: window.__onAppCallback('cb_123', { success: true, appResUrl: 'http://app-res/tmp/photo.jpg' })
```

### 4.3 照片选择 + app-res URL 完整流程

```
1. H5 点击「调用摄像头」
2. postMessage('chooseImage', { sourceType: 'camera', callbackId: 'cb_42' })
3. AppResBridge → AppResHolder.messageHandler → emit('message')
4. 父组件 onMessage → handleChooseImage('camera', 'cb_42')
5. uni.chooseImage({ sourceType: ['camera'] })
6. 拍照成功，拿到 tempPath: file:///storage/.../1783134121295.jpg
7. copyToAppRes(tempPath, 'cb_42'):
   a. 提取文件名: 1783134121295.jpg
   b. mkdir USER_DATA_PATH/tmp/ (递归，忽略已存在)
   c. copyFile → USER_DATA_PATH/tmp/1783134121295.jpg
   d. 构建 appResUrl: http://app-res/tmp/1783134121295.jpg
   e. sendToH5('cb_42', { success: true, appResUrl, tempFilePath })
8. H5 onAppCallback('cb_42', payload)
   → imageDataUrl = payload.appResUrl  (显示预览)
9. H5 上传时:
   fetch('http://app-res/tmp/1783134121295.jpg')  → 被拦截 → 返回本地文件流
   .then(r => r.blob())                            → 拿到 Blob
   → FormData.append('file', blob)                 → 上传到服务器
```

---

## 五、使用文档

### 5.1 安装

将 `app-res-webview` 目录放入项目的 `uni_modules/` 下即可，无需额外安装依赖。

### 5.2 App 端使用（uni-app x 页面）

```vue
<template>
  <view style="flex: 1;">
    <app-res-webview
      ref="myWebView"
      :src="webviewSrc"
      @message="onMessage"
      @webViewReady="onReady"
      class="webview"
    />
  </view>
</template>

<script setup lang="uts">
import { evalAppResJS } from '@/uni_modules/app-res-webview'

const webviewSrc = ref('http://你的H5地址/')

// 接收 H5 消息
const onMessage = (detail : UTSJSONObject) => {
  const action = detail.getString('action')
  const rawStr = detail.getString('data')
  // 解析 data JSON...
  // 根据 action 分发处理...
}

// 向 H5 发送回调
const sendToH5 = (callbackId : string, payload : UTSJSONObject) => {
  const jsonStr = JSON.stringify(payload)
  const js = "window.__onAppCallback && window.__onAppCallback('" + callbackId + "', " + jsonStr + ")"
  evalAppResJS(js)
}
</script>
```

### 5.3 组件 API

#### Props

| Prop | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `src` | `String` | `''` | H5 页面 URL |
| `userDataPath` | `String` | `''` | 本地资源根目录，为空时自动取 `USER_DATA_PATH` |

#### Events

| 事件 | 参数 | 说明 |
|------|------|------|
| `message` | `UTSJSONObject { action, data }` | H5 通过 JS Bridge 发送的消息 |
| `webViewReady` | `UTSJSONObject { webView }` | WebView 创建完成 |
| `load` | — | 页面加载完成（预留） |
| `error` | — | 页面加载错误（预留） |

#### Exposed Methods

| 方法 | 参数 | 说明 |
|------|------|------|
| `loadUrl(url)` | `string` | 加载新 URL |
| `evalJS(js)` | `string` | 在 WebView 中执行 JS |
| `reload()` | — | 刷新页面 |
| `goBack()` | — | 后退 |
| `goForward()` | — | 前进 |
| `destroy()` | — | 销毁 WebView |

### 5.4 导出函数（从插件根导入）

```typescript
import { evalAppResJS, getUserDataPath } from '@/uni_modules/app-res-webview'
```

| 函数 | 说明 |
|------|------|
| `evalAppResJS(js: string)` | 向 WebView 注入 JS，支持三级降级（缓存引用 → View 树找回 → 排队等待） |
| `getUserDataPath(): string` | 获取 App 沙盒路径（`getExternalFilesDir(null)`） |
| `createAppResWebView(...)` | 创建原生 WebView（一般由组件内部调用） |
| `evalWebViewJS(webView, js)` | 在指定 WebView 上执行 JS（一般由组件内部调用） |

### 5.5 H5 端使用

H5 页面需要配合以下约定：

#### 发送消息给 App

```javascript
// window.AppResBridge 由插件自动注入
window.AppResBridge.postMessage('chooseImage', JSON.stringify({
  action: 'chooseImage',
  callbackId: 'cb_' + Date.now(),
  sourceType: 'camera'   // 'camera' 或 'album'
}))
```

#### 接收 App 回调

```javascript
// App 会通过 evaluateJavascript 调用此函数
window.__onAppCallback = function(callbackId, payload) {
  if (payload.success) {
    console.log('App 返回的 URL:', payload.appResUrl)
    // payload.appResUrl 形如 http://app-res/tmp/photo.jpg
    // 可直接 fetch 拿 blob 或赋值给 <img src>
  }
}
```

#### 获取 app-res 本地资源

```javascript
// 直接 fetch，WebView 会拦截并返回本地文件流
fetch('http://app-res/tmp/photo.jpg')
  .then(r => r.blob())
  .then(blob => {
    // blob 可用于 FormData 上传、URL.createObjectURL 预览等
    const formData = new FormData()
    formData.append('file', blob, 'photo.jpg')
    fetch('https://your-server.com/upload', { method: 'POST', body: formData })
  })
```

#### 等待 Bridge 就绪

```javascript
function waitForBridge(callback) {
  if (window.AppResBridge) {
    callback()
  } else {
    setTimeout(() => waitForBridge(callback), 300)
  }
}
```

### 5.6 扩展新的 action

在 App 端 `onMessage` 中添加新的 action 分支即可：

```typescript
if (action == 'chooseImage') {
  handleChooseImage(sourceType, callbackId!)
} else if (action == 'getEnv') {
  const payload : UTSJSONObject = {}
  payload['env'] = 'uni-app-x'
  sendToH5(callbackId!, payload)
} else if (action == '你的新action') {
  // 处理逻辑...
  // 完成后 sendToH5(callbackId!, resultPayload)
}
```

H5 端统一通过 `postMessage` 发送、`__onAppCallback` 接收，无需修改插件代码。

---

## 六、注意事项

1. **仅支持 Android**：当前插件仅实现了 `app-android` 平台，iOS 需要另行实现。
2. **`shouldInterceptRequest` 在后台线程执行**：文件 IO 是安全的，但不能直接操作 UI。
3. **CORS 头必须带**：`WebResourceResponse` 如果不带 `Access-Control-Allow-Origin: *`，Chromium 会拒绝跨域 fetch 响应。
4. **路径穿越防护**：插件已过滤 `../` 和 `..\`，但业务层也应避免拼接用户输入的路径。
5. **UTS 编译限制**：不支持匿名类（用命名类）、不支持 `.kt` 文件（全用 `.uts`）、模板字符串中含 `&&` 或 `${}` 会编译报错（改用字符串拼接）、`for` 循环变量调 Java 方法须用 `let i : Int`。
6. **WebView 配置**：插件默认开启了 JS、DOM Storage、混合内容允许、媒体自动播放，如需调整请修改 `createAppResWebView()` 中的 settings 配置。
