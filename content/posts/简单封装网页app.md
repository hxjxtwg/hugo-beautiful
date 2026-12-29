---

title: "简单封装网页app"

date: 2025-12-03T21:02:53+08:00

lastmod: 2025-12-03T21:02:53+08:00

draft: false

categories: ["技术"]

tags: ["技术"]

author: "xxsky"

description: ""

\# cover: /images/default.jpg

---



只要做一个“空壳” APP，它唯一的目的就是打开您在网址（server.url），然后适应手机的手势。


<!--more-->

## 步骤一
### 1.打开 cmd 命令行，进入这个新的、空的文件夹：
```bash
##新建文件夹
mkdir d:\Apps\dav
##进入文件夹目录
d:
cd D:\Apps\dav
```
### 2. 安装“打包工具”：
```bash
npm install @capacitor/core @capacitor/android @capacitor/cli
```
### 3. 初始化 Capacitor：
```bash
npx cap init
```
* App Name? -> 我的导航 (您自己起名)

* App ID? -> com.xxsky.nav (您自己起ID)

* web asset directory? -> public

### 4. 创建“欺骗”用的文件夹和文件：

* （npx cap init 不会创建 public 文件夹，我们必须手动创建）

* 在 cmd 中运行：
```bash
mkdir public
```
* （public 文件夹里必须有一个 index.html）

* 在 cmd 中运行：
```bash
echo "<html></html>" > public/index.html
```
* 修改配置文件：

  * 用记事本打开 D:\Tools\Nav\capacitor.config.json。

  * 确保它看起来是这样的（webDir: 'public' 并且有 server.url）：
```bash
{
  "appId": "com.myname.nav",
  "appName": "我的导航",
  "webDir": "public",

  "server": {
    "url": "https://[您的导航站网址]",
    "cleartext": true
  }
}
```

### 5. 添加 Android 平台：
```bash
npx cap add android
```
### 6. 同步配置：
```bash
npx cap sync android
```
## 步骤二
### 1. 注入“链接”修复代码
* 打开 Android Studio

* 打开您的新项目：D:\Tools\MyNavApp\android。

* 等待 Gradle 同步（这会很慢，因为它是一个新项目，需要下载“零件”）。

* 【关键】 找到您的 MainActivity.java：

* app -> java -> com.myname.nav (您在步骤1里起的新ID) -> MainActivity.java

* 双击打开它。

* 删除里面的所有内容。

* 粘贴这个新的、专门为“导航站”准备的“魔法代码”：
```bash
// 【【【【【 这是您在 init 时的 ID 】】】】】
package com.xxsky.nav; 

import android.os.Bundle;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import com.getcapacitor.BridgeActivity;
// (注意：我们不再需要 "OnBackPressedCallback" 了)

public class MainActivity extends BridgeActivity {

    // 我们需要把 webView 变量放在这里，以便“返回键”能“看到”它
    private WebView webView; 

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState); 

        // 1. 【链接修复】(和之前一样)
        //    我们把 webView 存到“全局”变量里
        this.webView = this.bridge.getWebView();

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {
                view.loadUrl(url); 
                return true;
            }
        });
    }

    // --- 2. 【【【这就是“返回键”的“终极修复”（安全版）】】】 ---

    // 我们“覆盖”那个“旧的、可靠的” onBackPressed 函数
    @Override
    public void onBackPressed() {
        // a. 当用户按下“返回”...

        // b. ...我们检查“浏览器”是否可以后退
        if (this.webView.canGoBack()) {
            // c. ...如果可以，我们就在“浏览器”里后退
            this.webView.goBack();
        } else {
            // d. ...如果不能(在主页)，我们就调用“系统默认”的返回 (也就是“退出APP”)
            super.onBackPressed();
        }
    }
}
```
或者有沉浸式功能的
```bash
// 【【【 关键：这是您的 ID ！】】】
package com.navgo.hxjx;

import android.graphics.Color; // <-- 【新】导入“颜色”
import android.os.Bundle;
import android.view.View; // <-- 【新】导入“View”
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import com.getcapacitor.BridgeActivity;
import com.getcapacitor.WebViewListener; // 导入“安全”工具

public class MainActivity extends BridgeActivity {

    // 我们需要把 webView 变量放在这里，以便“返回键”能“看到”它
    private WebView webView;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // --- 【【【这就是“沉浸式”的“终极修复”】】】 ---
        // 这会“强行”让窗口画在状态栏下面 (导致“重叠”)
        // 并且把状态栏设为“透明”
        getWindow().getDecorView().setSystemUiVisibility(
                View.SYSTEM_UI_FLAG_LAYOUT_STABLE |
                        View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
        );
        getWindow().setStatusBarColor(Color.TRANSPARENT);
        //

        // 1. 【链接修复】(和之前一样)
        //    我们把 webView 存到“全局”变量里
        this.webView = this.bridge.getWebView();

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {
                view.loadUrl(url);
                return true;
            }
        });
    }

    // --- 2. 【【【这就是“返回键”的“终极修复”（安全版）】】】 ---

    // 我们“覆盖”那个“旧的、可靠的” onBackPressed 函数
    @Override
    public void onBackPressed() {
        // a. 当用户按下“返回”...

        // b. ...我们检查“浏览器”是否可以后退
        if (this.webView.canGoBack()) {
            // c. ...如果可以，我们就在“浏览器”里后退
            this.webView.goBack();
        } else {
            // d. ...如果不能(在主页)，我们就调用“系统默认”的返回 (也就是“退出APP”)
            super.onBackPressed();
        }
    }
}
```

## 步骤三
更改 APP 图标

### 1：准备您的图标文件
您需要一张正方形的图片。

* 格式： 最好是 .png 格式（支持透明背景）。

* 尺寸： 尺寸越大越好，Android Studio 会自动帮您缩放。理想尺寸是 1024x1024 像素（512x512 也可以）。

* 注意： 现代安卓图标有“安全区域”（通常是中间 66% 的圆形或圆角矩形）。请确保您的“核心”Logo 在这个安全区域内，否则它可能会被裁切。

* 准备好这张 .png 文件，并把它放在您电脑上一个容易找到的位置（比如“桌面”）。

### 2：使用 Android Studio 的“Asset Studio”工具

* 请回到您的 Android Studio（确保 D:\Tools\LunaTV\android 项目是打开的）。

* 在左上角的“项目”文件浏览器中（您之前找 MainActivity.java 的地方）。

* 右键点击最顶层的那个 app 文件夹（它有一个蓝色的“a”图标）。

* 在弹出的菜单中，移动到 "New" (新建) -> "Image Asset" (图像资产)。

### 3. 配置您的新图标

* 点击后，会弹出一个叫 "Asset Studio" 的新窗口。

* Icon Type (图标类型)： 保持默认的 Launcher Icons (Adaptive & Legacy)。

* Name (名称)： 保持默认的 ic_launcher。

* Source Asset (源资产)：

 * 在 Path (路径) 这一行，点击它最右边的“文件夹”图标。

 * 在弹出的文件选择器中，找到并选择您在步骤 1 中准备好的那张 .png 图标文件。

 * 点击 OK。

* 调整 (Scaling)：

 * 您会立刻在右侧的“预览”窗口看到您的图标。

 * 您可能会看到一个“安全区”的圆圈。

 * 在中间的 Resize (调整大小) 滑块上，您可以左右拖动，把您的图标缩放到您觉得合适的大小（通常是让它刚好填满那个“安全区”）。

* （可选）Background Layer (背景层)：

 * 如果您的 .png 是透明的，您可以在这里给它加一个纯色背景。

 * 在 Name: ic_launcher 的下方，您会看到三个标签页 (Tab)：

    * Foreground Layer (前景层) <-- 您现在在这里！（它是蓝色的）

    * Background Layer (背景层) <-- 您要点击这里！

    * Options (选项)
 * 点击一下第二个标签页，也就是 Background Layer (背景层)
    * Source Asset -> Asset Type -> Color (颜色)，
    * 然后选择您想要的背景色。

### 4. 生成图标
* 当您对预览满意后，点击右下角的 "Next" (下一步) 按钮。

* 它会弹出一个新窗口，显示它将要“覆盖”（Overwrite）一大堆旧的 ic_launcher.png 文件。

* 这是正常的，这正是我们想要的。

* 点击右下角的 "Finish" (完成) 按钮。

Android Studio 现在会自动生成所有不同尺寸（mdpi, hdpi, xhdpi 等）的图标，并替换掉项目里默认的那个 Capacitor 图标。

## 步骤四：
启动logo图标

### 1. 准备您的新图片
* 请您准备好您自己的“启动页面”图片（例如，您桌面上有一个 logo.png）。

* 重要：您不需要准备11个版本。您只需要一张高分辨率的 .png 文件。

* 尺寸如：215*215，底色透明。

### 2. 添加logo.png
* 请您再次找到并打开那个文件： app -> res -> drawable -> splash_layout.xml

* 回到 Android Studio。

* 在左侧文件树中，找到 res/drawable 文件夹。

* 右键点击 drawable 文件夹->open in->Explorer" (在资源管理器中显示)。

* Windows 文件夹会打开 drawable 文件夹。

* 把logo.png 复制到这个文件夹里。 (我们不再需要 drawable-hdpi那些文件夹了)

### 3. 创建“智能”布局文件 (splash_layout.xml)

* 回到 Android Studio。

* 右键点击 res/drawable 文件夹。

* 选择 "New" (新建) -> "Drawable Resource File" (Drawable 资源文件)。

* File name (文件名): 请输入 splash_layout

* Root element (根元素): 请输入 layer-list

* 点击 OK。

* 一个新的 splash_layout.xml 文件会生成。

* 在资源管理器中记事本打开，然后替换粘贴以下全部代码：
```xml
<?xml version="1.0" encoding="utf-8"?>
<layer-list xmlns:android="http://schemas.android.com/apk/res/android">

    <item>
        <color android:color="?android:attr/colorBackground" /> 
    </item>

    <item
        android:width="200dp" 
        android:height="200dp"
        android:drawable="@drawable/logo"  
        android:gravity="center" />

</layer-list>
```
*（重要！） 在粘贴后，请务必修改 android:drawable="@drawable/logo" 这一行，把 logo 改成您自己的文件名（不带 .png）。

* 保存并关闭 splash_layout.xml。

### 4. 告诉 APP 使用“新”的启动页

* 打开 res/values/styles.xml 文件。

* 找到 AppTheme.NoActionBarLaunch 这一段，整个`<style>`替换修改成
```xml
    <style name="AppTheme.NoActionBarLaunch" parent="AppTheme.NoActionBar">
        <item name="android:windowBackground">@drawable/splash_layout</item>
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
    </style>
```
或者
```xml
   <style name="AppTheme.NoActionBarLaunch" parent="Theme.AppCompat.Light.NoActionBar">
       <item name="android:windowBackground">@drawable/splash_layout</item>
       <item name="windowActionBar">false</item>
       <item name="windowNoTitle">true</item>
   </style>
```
* 保存并关闭 styles.xml。

* （可选，但推荐） 为了省空间，您可以删除掉那 11 张旧的 splash.png 文件了（在 drawable 文件夹下的 splash (11) 组上点右键 -> "Delete"）。

## 步骤五：
打包生成最终的 APK

### 1. 在 Android Studio 中，点击顶部菜单栏的 "Build" (构建)。

### 2. 选择 "Generate App Bundles or APKs" (生成...)。

### 3. 在子菜单中，选择 "Generate APKs" (生成 APKs)。

### 4. 等待构建完成（BUILD SUCCESSFUL）。

### 5. 在右下角弹出的通知中，点击 "Locate" (定位)。

### 6. 最终成品： 您会得到 app-debug.apk 文件，它现在是“布局完美”且“功能完美”的。

## 步骤六：
强制排除掉冲突的旧包

1.打开你的电脑文件夹，直接进入 C:\Users\Administrator\.gradle 目录。

2.在该文件夹下新建一个文本文档，将其重命名为 init.gradle（必须确保删除了 .txt 后缀）。

3.用记事本打开这个文件，直接粘贴以下代码并保存：
```
allprojects {
    configurations.all {
        exclude group: 'org.jetbrains.kotlin', module: 'kotlin-stdlib-jdk7'
        exclude group: 'org.jetbrains.kotlin', module: 'kotlin-stdlib-jdk8'
    }
}
```
电脑里安装了 NVM for Windows（Node版本管理器）。

NVM 会强制接管系统的 Node.js 运行环境。只要它存在，你刚才通过官方安装包（.msi）手动安装的 24.20.0 就会被直接“屏蔽”掉，导致命令行依然固执地使用 NVM 锁定的旧版本（20.19.5）。

既然有 NVM 接管，最快的解决方式是直接用它的命令来切换版本，完全不需要去控制面板卸载东西。请直接在刚才那个黑色命令行窗口中按顺序执行以下命令：

* 下载新版本
输入 nvm install 24.20.0 并回车，等待下载完成。

* 切换到新版本
输入 nvm use 24.20.0 并回车，系统会提示版本已切换。

* 验证并继续
输入 node -v，此时屏幕应该会正确显示 v24.20.0。
确认无误后，直接输入你的打包同步命令 npx cap sync android 即可顺利执行。

## 步骤七：
net::ERR_CLEARTEXT_NOT_PERMITTED 是 Android 开发中最常见的安全限制问题

第一步：找到 AndroidManifest.xml 文件
在 Android Studio 左侧的目录树中，依次展开 app -> manifests，双击打开 AndroidManifest.xml。

第二步：添加允许明文流量的代码
在文件里找到 <application 开头的那一段，在它里面的空白处（不要破坏原有的代码）加上这一行核心指令：
```
android:usesCleartextTraffic="true"
```
加完之后，你的 <application 标签看起来应该是类似这样的：
```
<application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme"
        android:usesCleartextTraffic="true"> <!-- 【就是加上这一行】 -->
        
        <!-- 下面是其他的 activity 等配置... -->
    </application>
```
第三步：重新打包运行
加完这行代码后直接保存，点击顶部的绿色三角形（Run）重新编译安装到手机。

再次打开你的导航 App，点击局域网的 Emby、Oplist 等内网 HTTP 链接，就可以完美顺畅地跳转打开了，不会再有任何拦截。

## 附录一：
1.longpt网站封装带下载种子功能的MainActivity.java

```
// 【【【 关键：这是您的 ID ！】】】
package com.xxsky.longpt;

import android.graphics.Color;
import android.os.Bundle;
import android.view.View;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import com.getcapacitor.BridgeActivity;
import com.getcapacitor.WebViewListener;

import android.app.DownloadManager;
import android.net.Uri;
import android.os.Environment;
import android.webkit.CookieManager;
import android.webkit.DownloadListener;
import android.webkit.URLUtil;
import android.widget.Toast;

// 【新增的解码与正则表达式工具】
import java.net.URLDecoder;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class MainActivity extends BridgeActivity {

    private WebView webView;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // --- 【保留】沉浸式状态栏修复 ---
        getWindow().getDecorView().setSystemUiVisibility(
                View.SYSTEM_UI_FLAG_LAYOUT_STABLE |
                        View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
        );
        getWindow().setStatusBarColor(Color.TRANSPARENT);

        // --- 【保留】链接覆盖修复 ---
        this.webView = this.bridge.getWebView();
        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {
                view.loadUrl(url);
                return true;
            }
        });

        // --- 【修复】接管下载功能并使用正则处理 PT 站文件名 ---
        this.webView.setDownloadListener(new DownloadListener() {
            @Override
            public void onDownloadStart(String url, String userAgent, String contentDisposition, String mimeType, long contentLength) {
                DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));

                // 传递网页 Cookie 绕过 PT 站下载权限拦截
                String cookies = CookieManager.getInstance().getCookie(url);
                request.addRequestHeader("cookie", cookies);
                request.addRequestHeader("User-Agent", userAgent);

                // 1. 获取基础文件名（安卓默认 API，通常会取到 download.php）
                String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);

                // 2. 利用正则表达式从 HTTP 头部强行提取被 URL 编码的真实文件名
                if (contentDisposition != null) {
                    try {
                        Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        if (m1.find()) {
                            fileName = URLDecoder.decode(m1.group(1), "UTF-8");
                        } else if (m2.find()) {
                            fileName = URLDecoder.decode(m2.group(1), "UTF-8");
                        }
                    } catch (Exception e) {
                        e.printStackTrace();
                    }
                }

                // 3. 正则清理标签：剔除开头无用的站点前缀，保持名称干净并保留 H265、2160p 等关键参数
                fileName = fileName.replaceAll("^\\[.*?\\][\\.\\s_-]*", "");

                // 4. 极端情况兜底防错，确保后缀正确
                if (fileName.startsWith("download.php")) {
                    fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
                } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                    fileName = fileName + ".torrent";
                }

                // 呼出系统下载器并存入 Download 文件夹
                request.setDescription("正在下载...");
                request.setTitle(fileName);
                request.allowScanningByMediaScanner();
                request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
                request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

                DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
                dm.enqueue(request);

                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });
    }

    // --- 【保留】返回键逻辑修复 ---
    @Override
    public void onBackPressed() {
        if (this.webView.canGoBack()) {
            this.webView.goBack();
        } else {
            super.onBackPressed();
        }
    }
}
```

2.增加自动复制功能
```
// 【【【 关键：这是您的 ID ！】】】
package com.xxsky.longpt;

import android.graphics.Color;
import android.os.Bundle;
import android.view.View;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import com.getcapacitor.BridgeActivity;

import android.app.DownloadManager;
import android.net.Uri;
import android.os.Environment;
import android.webkit.CookieManager;
import android.webkit.DownloadListener;
import android.webkit.URLUtil;
import android.widget.Toast;

import java.net.URLDecoder;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

// --- 【新增的剪贴板必备工具】 ---
import android.content.ClipboardManager;
import android.content.ClipData;
import android.content.Context;

public class MainActivity extends BridgeActivity {

    private WebView webView;

    // --- 【新增核心】这是一个连接网页和安卓原生剪贴板的“桥梁” ---
    class JSBridge {
        @android.webkit.JavascriptInterface
        public void copyText(String text) {
            ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
            ClipData clip = ClipData.newPlainText("Copied", text);
            clipboard.setPrimaryClip(clip);
            // 呼出安卓原生底层提示，无视网页限制
            runOnUiThread(() -> Toast.makeText(getApplicationContext(), "✅ 已自动复制: " + text, Toast.LENGTH_SHORT).show());
        }
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // --- 【保留】沉浸式状态栏修复 ---
        getWindow().getDecorView().setSystemUiVisibility(
                View.SYSTEM_UI_FLAG_LAYOUT_STABLE |
                        View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
        );
        getWindow().setStatusBarColor(Color.TRANSPARENT);

        this.webView = this.bridge.getWebView();
        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        // --- 【保留】电脑端网页自适应与缩放优化 ---
        webSettings.setUseWideViewPort(true); 
        webSettings.setLoadWithOverviewMode(true); 
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false); 

        // --- 【保留】防频繁掉线与多媒体加载优化 ---
        webSettings.setDomStorageEnabled(true);
        webSettings.setDatabaseEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        // --- 【关键配置】将剪贴板桥梁注册到内核中 ---
        this.webView.addJavascriptInterface(new JSBridge(), "AndroidClipboard");

        // --- 【原生增强】如果长按的是标准的超链接，直接底层拦截并复制 ---
        this.webView.setOnLongClickListener(new View.OnLongClickListener() {
            @Override
            public boolean onLongClick(View v) {
                WebView.HitTestResult result = ((WebView) v).getHitTestResult();
                if (result != null && result.getType() == WebView.HitTestResult.SRC_ANCHOR_TYPE) {
                    String url = result.getExtra();
                    if (url != null) {
                        ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                        clipboard.setPrimaryClip(ClipData.newPlainText("URL", url));
                        Toast.makeText(getApplicationContext(), "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                        return true; 
                    }
                }
                return false;
            }
        });

        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {
                view.loadUrl(url);
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                
                // --- 【黑科技】强制注入“长按一键自动复制”脚本 ---
                view.evaluateJavascript(
                    "javascript:(function() { " +
                    "  var style = document.createElement('style');" +
                    "  style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; }';" +
                    "  document.head.appendChild(style);" +
                    "  var longPressTimer;" +
                    "  document.addEventListener('touchstart', function(e) { " +
                    "    longPressTimer = setTimeout(function() { " +
                    "      var text = window.getSelection().toString();" +
                    "      if(!text) { text = (e.target.innerText || e.target.value || '').trim(); }" +
                    "      if(text && text.length > 0) { AndroidClipboard.copyText(text); } " +
                    "    }, 600); " + // 手指按住 0.6 秒即触发自动复制
                    "  });" +
                    "  document.addEventListener('touchend', function() { clearTimeout(longPressTimer); });" +
                    "  document.addEventListener('touchmove', function() { clearTimeout(longPressTimer); });" +
                    "})()", null);
            }
        });

        // --- 【保留】接管下载功能并使用正则处理 PT 站文件名 ---
        this.webView.setDownloadListener(new DownloadListener() {
            @Override
            public void onDownloadStart(String url, String userAgent, String contentDisposition, String mimeType, long contentLength) {
                DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));

                String cookies = CookieManager.getInstance().getCookie(url);
                request.addRequestHeader("cookie", cookies);
                request.addRequestHeader("User-Agent", userAgent);

                String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);

                if (contentDisposition != null) {
                    try {
                        Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        if (m1.find()) {
                            fileName = URLDecoder.decode(m1.group(1), "UTF-8");
                        } else if (m2.find()) {
                            fileName = URLDecoder.decode(m2.group(1), "UTF-8");
                        }
                    } catch (Exception e) {
                        e.printStackTrace();
                    }
                }

                fileName = fileName.replaceAll("^\\[.*?\\][\\.\\s_-]*", "");

                if (fileName.startsWith("download.php")) {
                    fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
                } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                    fileName = fileName + ".torrent";
                }

                request.setDescription("正在下载...");
                request.setTitle(fileName);
                request.allowScanningByMediaScanner();
                request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
                request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

                DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
                dm.enqueue(request);

                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });
    }

    // --- 【保留】返回键逻辑修复 ---
    @Override
    public void onBackPressed() {
        if (this.webView.canGoBack()) {
            this.webView.goBack();
        } else {
            super.onBackPressed();
        }
    }
}
```

3.复制功能弹窗
```
// 【【【 关键：这是您的 ID ！】】】
package com.xxsky.longpt;

import android.graphics.Color;
import android.os.Bundle;
import android.view.View;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import com.getcapacitor.BridgeActivity;

import android.app.DownloadManager;
import android.net.Uri;
import android.os.Environment;
import android.webkit.CookieManager;
import android.webkit.DownloadListener;
import android.webkit.URLUtil;
import android.widget.Toast;

import java.net.URLDecoder;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

// --- 【新增：原生菜单与剪贴板需要的组件】 ---
import android.view.ContextMenu;
import android.view.MenuItem;
import android.content.ClipboardManager;
import android.content.Context;
import android.content.ClipData;

public class MainActivity extends BridgeActivity {

    private WebView webView;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // --- 【保留】沉浸式状态栏修复 ---
        getWindow().getDecorView().setSystemUiVisibility(
                View.SYSTEM_UI_FLAG_LAYOUT_STABLE |
                        View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
        );
        getWindow().setStatusBarColor(Color.TRANSPARENT);

        this.webView = this.bridge.getWebView();
        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        // --- 【保留】电脑端网页自适应与缩放优化 ---
        webSettings.setUseWideViewPort(true); 
        webSettings.setLoadWithOverviewMode(true); 
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false); 

        // --- 【保留】防频繁掉线与多媒体加载优化 ---
        webSettings.setDomStorageEnabled(true);
        webSettings.setDatabaseEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        // --- 【终极修复】向安卓系统注册原生长按菜单 ---
        this.webView.setLongClickable(true);
        registerForContextMenu(this.webView); // 核心：让 WebView 拥有呼出原生菜单的权限

        // --- 【保留】破解网页 JS 的防复制机制 ---
        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {
                view.loadUrl(url);
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                view.evaluateJavascript(
                    "javascript:(function() { " +
                    "var style = document.createElement('style');" +
                    "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                    "document.head.appendChild(style);" +
                    "})()", null);
            }
        });

        // --- 【保留】接管下载功能并使用正则处理 PT 站文件名 ---
        this.webView.setDownloadListener(new DownloadListener() {
            @Override
            public void onDownloadStart(String url, String userAgent, String contentDisposition, String mimeType, long contentLength) {
                DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));

                String cookies = CookieManager.getInstance().getCookie(url);
                request.addRequestHeader("cookie", cookies);
                request.addRequestHeader("User-Agent", userAgent);

                String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);

                if (contentDisposition != null) {
                    try {
                        Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        if (m1.find()) {
                            fileName = URLDecoder.decode(m1.group(1), "UTF-8");
                        } else if (m2.find()) {
                            fileName = URLDecoder.decode(m2.group(1), "UTF-8");
                        }
                    } catch (Exception e) {
                        e.printStackTrace();
                    }
                }

                fileName = fileName.replaceAll("^\\[.*?\\][\\.\\s_-]*", "");

                if (fileName.startsWith("download.php")) {
                    fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
                } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                    fileName = fileName + ".torrent";
                }

                request.setDescription("正在下载...");
                request.setTitle(fileName);
                request.allowScanningByMediaScanner();
                request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
                request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

                DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
                dm.enqueue(request);

                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });
    }

    // ==========================================================
    // --- 【新增核心】创建长按原生菜单 ---
    // ==========================================================
    @Override
    public void onCreateContextMenu(ContextMenu menu, View v, ContextMenu.ContextMenuInfo menuInfo) {
        super.onCreateContextMenu(menu, v, menuInfo);
        
        // 探测用户手指当前按在什么东西上
        WebView.HitTestResult result = this.webView.getHitTestResult();
        if (result != null) {
            int type = result.getType();
            
            // 如果按的是链接（比如 RSS 地址）
            if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                menu.setHeaderTitle("操作链接");
                menu.add(0, 1, 0, "复制链接地址"); // 动态添加一个复制按钮
            } 
            // 如果按的是纯图片
            else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                menu.setHeaderTitle("操作图片");
                menu.add(0, 2, 0, "复制图片链接");
            }
        }
    }

    // --- 【新增核心】点击菜单后的执行动作 ---
    @Override
    public boolean onContextItemSelected(MenuItem item) {
        WebView.HitTestResult result = this.webView.getHitTestResult();
        if (result == null) return false;

        String url = result.getExtra(); // 抓取底层真实的网址
        if (url == null) return false;

        // 如果用户点击了“复制”
        if (item.getItemId() == 1 || item.getItemId() == 2) {
            // 调用安卓系统剪贴板
            ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
            ClipData clip = ClipData.newPlainText("Copied Link", url);
            clipboard.setPrimaryClip(clip);
            
            // 底部弹个小提示
            Toast.makeText(this, "✅ 已复制到剪贴板", Toast.LENGTH_SHORT).show();
            return true;
        }
        return super.onContextItemSelected(item);
    }
    // ==========================================================


    // --- 【保留】返回键逻辑修复 ---
    @Override
    public void onBackPressed() {
        if (this.webView.canGoBack()) {
            this.webView.goBack();
        } else {
            super.onBackPressed();
        }
    }
}
```

4.沉浸式
```
// 【【【 关键：这是您的 ID ！】】】
package com.xxsky.longpt;

import android.graphics.Color;
import android.os.Bundle;
import android.view.View;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import com.getcapacitor.BridgeActivity;

import android.app.DownloadManager;
import android.net.Uri;
import android.os.Environment;
import android.webkit.CookieManager;
import android.webkit.DownloadListener;
import android.webkit.URLUtil;
import android.widget.Toast;

import java.net.URLDecoder;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

// --- 【新增：独立弹窗与剪贴板组件】 ---
import android.app.AlertDialog;
import android.content.DialogInterface;
import android.content.ClipboardManager;
import android.content.Context;
import android.content.ClipData;

public class MainActivity extends BridgeActivity {

    private WebView webView;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // --- 【保留】沉浸式状态栏修复 ---
        getWindow().getDecorView().setSystemUiVisibility(
                View.SYSTEM_UI_FLAG_LAYOUT_STABLE |
                        View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
        );
        getWindow().setStatusBarColor(Color.TRANSPARENT);

        this.webView = this.bridge.getWebView();
        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        // --- 【保留】电脑端网页自适应与缩放优化 ---
        webSettings.setUseWideViewPort(true); 
        webSettings.setLoadWithOverviewMode(true); 
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false); 

        // --- 【保留】防频繁掉线与多媒体加载优化 ---
        webSettings.setDomStorageEnabled(true);
        webSettings.setDatabaseEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        // --- 【保留】破解网页 JS 的防复制机制 ---
        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {
                view.loadUrl(url);
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                view.evaluateJavascript(
                    "javascript:(function() { " +
                    "var style = document.createElement('style');" +
                    "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                    "document.head.appendChild(style);" +
                    "document.oncontextmenu = null; " +
                    "window.oncontextmenu = null; " +
                    "document.onselectstart = null; " +
                    "})()", null);
            }
        });

        // ==========================================================
        // --- 【终极修复】独立剥离的长按事件，彻底杜绝缩放误触 ---
        // ==========================================================
        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(new View.OnLongClickListener() {
            @Override
            public boolean onLongClick(View v) {
                WebView.HitTestResult result = ((WebView) v).getHitTestResult();
                if (result != null) {
                    int type = result.getType();
                    
                    // 1. 如果用户长按的是超链接（比如 RSS 地址）
                    if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                        final String url = result.getExtra();
                        if (url != null) {
                            new AlertDialog.Builder(MainActivity.this)
                                .setTitle("链接操作")
                                .setItems(new String[]{"复制链接地址"}, new DialogInterface.OnClickListener() {
                                    @Override
                                    public void onClick(DialogInterface dialog, int which) {
                                        if (which == 0) {
                                            ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                            ClipData clip = ClipData.newPlainText("Copied Link", url);
                                            clipboard.setPrimaryClip(clip);
                                            Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                        }
                                    }
                                }).show();
                            return true; // 告诉系统：这个长按我处理了，不要再触发其他动作
                        }
                    } 
                    // 2. 如果用户长按的是图片
                    else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                        final String url = result.getExtra();
                        if (url != null) {
                            new AlertDialog.Builder(MainActivity.this)
                                .setTitle("图片操作")
                                .setItems(new String[]{"复制图片地址"}, new DialogInterface.OnClickListener() {
                                    @Override
                                    public void onClick(DialogInterface dialog, int which) {
                                        if (which == 0) {
                                            ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                            ClipData clip = ClipData.newPlainText("Copied Image", url);
                                            clipboard.setPrimaryClip(clip);
                                            Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                        }
                                    }
                                }).show();
                            return true;
                        }
                    }
                }
                // 3. 如果长按的是普通文字，返回 false，让系统自己弹出蓝色的光标供用户拖选
                return false; 
            }
        });
        // ==========================================================


        // --- 【保留】接管下载功能并使用正则处理 PT 站文件名 ---
        this.webView.setDownloadListener(new DownloadListener() {
            @Override
            public void onDownloadStart(String url, String userAgent, String contentDisposition, String mimeType, long contentLength) {
                DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));

                String cookies = CookieManager.getInstance().getCookie(url);
                request.addRequestHeader("cookie", cookies);
                request.addRequestHeader("User-Agent", userAgent);

                String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);

                if (contentDisposition != null) {
                    try {
                        Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        if (m1.find()) {
                            fileName = URLDecoder.decode(m1.group(1), "UTF-8");
                        } else if (m2.find()) {
                            fileName = URLDecoder.decode(m2.group(1), "UTF-8");
                        }
                    } catch (Exception e) {
                        e.printStackTrace();
                    }
                }

                fileName = fileName.replaceAll("^\\[.*?\\][\\.\\s_-]*", "");

                if (fileName.startsWith("download.php")) {
                    fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
                } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                    fileName = fileName + ".torrent";
                }

                request.setDescription("正在下载...");
                request.setTitle(fileName);
                request.allowScanningByMediaScanner();
                request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
                request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

                DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
                dm.enqueue(request);

                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });
    }

    // --- 【保留】返回键逻辑修复 ---
    @Override
    public void onBackPressed() {
        if (this.webView.canGoBack()) {
            this.webView.goBack();
        } else {
            super.onBackPressed();
        }
    }
}
```

5.标准式
```
// 【【【 关键：这是您的 ID ！】】】
package com.xxsky.nav; 

import android.os.Bundle;
import android.view.View;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import com.getcapacitor.BridgeActivity;

import android.app.DownloadManager;
import android.net.Uri;
import android.os.Environment;
import android.webkit.CookieManager;
import android.webkit.DownloadListener;
import android.webkit.URLUtil;
import android.widget.Toast;
import java.net.URLDecoder;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import android.app.AlertDialog;
import android.content.DialogInterface;
import android.content.ClipboardManager;
import android.content.Context;
import android.content.ClipData;

public class MainActivity extends BridgeActivity {

    private WebView webView;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // 【删除了沉浸式状态栏配置，使用安卓系统默认状态栏】

        this.webView = this.bridge.getWebView();
        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        // --- 电脑端网页自适应与缩放优化 ---
        webSettings.setUseWideViewPort(true); 
        webSettings.setLoadWithOverviewMode(true); 
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false); 

        // --- 防频繁掉线与多媒体加载优化 ---
        webSettings.setDomStorageEnabled(true);
        webSettings.setDatabaseEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        // --- 破解网页 JS 防复制机制 ---
        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {
                view.loadUrl(url);
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                view.evaluateJavascript(
                    "javascript:(function() { " +
                    "var style = document.createElement('style');" +
                    "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                    "document.head.appendChild(style);" +
                    "document.oncontextmenu = null; " +
                    "window.oncontextmenu = null; " +
                    "document.onselectstart = null; " +
                    "})()", null);
            }
        });

        // --- 独立弹窗长按事件（解决缩放误触） ---
        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(new View.OnLongClickListener() {
            @Override
            public boolean onLongClick(View v) {
                WebView.HitTestResult result = ((WebView) v).getHitTestResult();
                if (result != null) {
                    int type = result.getType();
                    if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                        final String url = result.getExtra();
                        if (url != null) {
                            new AlertDialog.Builder(MainActivity.this)
                                .setTitle("链接操作")
                                .setItems(new String[]{"复制链接地址"}, new DialogInterface.OnClickListener() {
                                    @Override
                                    public void onClick(DialogInterface dialog, int which) {
                                        if (which == 0) {
                                            ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                            ClipData clip = ClipData.newPlainText("Copied Link", url);
                                            clipboard.setPrimaryClip(clip);
                                            Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                        }
                                    }
                                }).show();
                            return true; 
                        }
                    } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                        final String url = result.getExtra();
                        if (url != null) {
                            new AlertDialog.Builder(MainActivity.this)
                                .setTitle("图片操作")
                                .setItems(new String[]{"复制图片地址"}, new DialogInterface.OnClickListener() {
                                    @Override
                                    public void onClick(DialogInterface dialog, int which) {
                                        if (which == 0) {
                                            ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                            ClipData clip = ClipData.newPlainText("Copied Image", url);
                                            clipboard.setPrimaryClip(clip);
                                            Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                        }
                                    }
                                }).show();
                            return true;
                        }
                    }
                }
                return false; 
            }
        });

        // --- 接管原生下载功能 ---
        this.webView.setDownloadListener(new DownloadListener() {
            @Override
            public void onDownloadStart(String url, String userAgent, String contentDisposition, String mimeType, long contentLength) {
                DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
                String cookies = CookieManager.getInstance().getCookie(url);
                request.addRequestHeader("cookie", cookies);
                request.addRequestHeader("User-Agent", userAgent);

                String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
                if (contentDisposition != null) {
                    try {
                        Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        if (m1.find()) {
                            fileName = URLDecoder.decode(m1.group(1), "UTF-8");
                        } else if (m2.find()) {
                            fileName = URLDecoder.decode(m2.group(1), "UTF-8");
                        }
                    } catch (Exception e) {}
                }

                fileName = fileName.replaceAll("^\\[.*?\\][\\.\\s_-]*", "");
                if (fileName.startsWith("download.php")) {
                    fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
                } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                    fileName = fileName + ".torrent";
                }

                request.setDescription("正在下载...");
                request.setTitle(fileName);
                request.allowScanningByMediaScanner();
                request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
                request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

                DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });
    }

    // --- 返回键逻辑修复 ---
    @Override
    public void onBackPressed() {
        if (this.webView.canGoBack()) {
            this.webView.goBack();
        } else {
            super.onBackPressed();
        }
    }
}
```

## 附录二：
下拉刷新功能、下载功能、复制功能的MainActivity.java与build.gradle (Module: app)的配置

#### 一、引入安卓系统的“下拉刷新”组件

1.AndroidX 现在的“下拉刷新”是一个独立的模块，我们需要告诉底层引擎去下载它。

在 Android Studio 左侧目录，找到 Gradle Scripts -> build.gradle (Module: app) 并双击打开。

2.滑到文件最底部的 dependencies { ... } 区域，在里面新起一行，加入这行代码：

```
implementation 'androidx.swiperefreshlayout:swiperefreshlayout:1.2.0'
```
3.点击右上角弹出的蓝色大象图标（Sync Now），等进度条跑完

菜单栏（终极兜底）： 如果什么图标都没找到，直接点击最左上角的顶部菜单：File -> Sync Project with Gradle Files。

#### 二、更新 MainActivity.java 终极代码

1.【带沉浸式状态栏】（顶栏透明，适合大部分现代网页）
网页会全屏顶到状态栏下面，视觉效果最好。
```
// 【【【 关键：这是您的 ID ！】】】
package com.xxsky.nav; 

import android.graphics.Color;
import android.os.Bundle;
import android.view.View;
import android.view.ViewGroup; 
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import com.getcapacitor.BridgeActivity;

import android.app.DownloadManager;
import android.net.Uri;
import android.os.Environment;
import android.webkit.CookieManager;
import android.webkit.DownloadListener;
import android.webkit.URLUtil;
import android.widget.Toast;
import java.net.URLDecoder;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import android.app.AlertDialog;
import android.content.DialogInterface;
import android.content.ClipboardManager;
import android.content.Context;
import android.content.ClipData;
import androidx.swiperefreshlayout.widget.SwipeRefreshLayout; 
import android.view.ViewTreeObserver; // 【核心】判断滑动位置

public class MainActivity extends BridgeActivity {

    private WebView webView;
    private SwipeRefreshLayout swipeRefreshLayout;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // --- 【沉浸式状态栏配置】 ---
        getWindow().getDecorView().setSystemUiVisibility(
                View.SYSTEM_UI_FLAG_LAYOUT_STABLE |
                        View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
        );
        getWindow().setStatusBarColor(Color.TRANSPARENT);

        this.webView = this.bridge.getWebView();
        
        // --- 下拉刷新容器包裹 ---
        // (注：如果是封装 Emby，强烈建议把这块 SwipeRefreshLayout 相关的代码全删掉)
        this.swipeRefreshLayout = new SwipeRefreshLayout(this);
        ViewGroup parent = (ViewGroup) this.webView.getParent();
        parent.removeView(this.webView);
        
        this.swipeRefreshLayout.addView(this.webView, new ViewGroup.LayoutParams(
                ViewGroup.LayoutParams.MATCH_PARENT, 
                ViewGroup.LayoutParams.MATCH_PARENT));
                
        parent.addView(this.swipeRefreshLayout, new ViewGroup.LayoutParams(
                ViewGroup.LayoutParams.MATCH_PARENT, 
                ViewGroup.LayoutParams.MATCH_PARENT));

        this.swipeRefreshLayout.setOnRefreshListener(new SwipeRefreshLayout.OnRefreshListener() {
            @Override
            public void onRefresh() {
                webView.reload();
            }
        });

        // ==========================================================
        // --- 【核心修复】解决下拉刷新与网页滑动的冲突 ---
        // ==========================================================
        this.webView.getViewTreeObserver().addOnScrollChangedListener(new ViewTreeObserver.OnScrollChangedListener() {
            @Override
            public void onScrollChanged() {
                if (swipeRefreshLayout != null) {
                    // 仅当整个网页真正处于最顶部时，才允许下拉刷新（对 Emby 等内部滚动网页无效）
                    swipeRefreshLayout.setEnabled(webView.getScrollY() == 0);
                }
            }
        });
        // ==========================================================

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        // --- 电脑端网页自适应与缩放优化 ---
        webSettings.setUseWideViewPort(true); 
        webSettings.setLoadWithOverviewMode(true); 
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false); 

        // --- 防频繁掉线与多媒体加载优化 ---
        webSettings.setDomStorageEnabled(true);
        webSettings.setDatabaseEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        // --- 破解网页 JS 防复制机制 + 控制下拉动画 ---
        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {
                view.loadUrl(url);
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                if (swipeRefreshLayout != null) {
                    swipeRefreshLayout.setRefreshing(false); // 停止刷新动画
                }
                view.evaluateJavascript(
                    "javascript:(function() { " +
                    "var style = document.createElement('style');" +
                    "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                    "document.head.appendChild(style);" +
                    "document.oncontextmenu = null; " +
                    "window.oncontextmenu = null; " +
                    "document.onselectstart = null; " +
                    "})()", null);
            }
        });

        // --- 独立弹窗长按事件（解决缩放误触） ---
        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(new View.OnLongClickListener() {
            @Override
            public boolean onLongClick(View v) {
                WebView.HitTestResult result = ((WebView) v).getHitTestResult();
                if (result != null) {
                    int type = result.getType();
                    if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                        final String url = result.getExtra();
                        if (url != null) {
                            new AlertDialog.Builder(MainActivity.this)
                                .setTitle("链接操作")
                                .setItems(new String[]{"复制链接地址"}, new DialogInterface.OnClickListener() {
                                    @Override
                                    public void onClick(DialogInterface dialog, int which) {
                                        if (which == 0) {
                                            ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                            ClipData clip = ClipData.newPlainText("Copied Link", url);
                                            clipboard.setPrimaryClip(clip);
                                            Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                        }
                                    }
                                }).show();
                            return true; 
                        }
                    } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                        final String url = result.getExtra();
                        if (url != null) {
                            new AlertDialog.Builder(MainActivity.this)
                                .setTitle("图片操作")
                                .setItems(new String[]{"复制图片地址"}, new DialogInterface.OnClickListener() {
                                    @Override
                                    public void onClick(DialogInterface dialog, int which) {
                                        if (which == 0) {
                                            ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                            ClipData clip = ClipData.newPlainText("Copied Image", url);
                                            clipboard.setPrimaryClip(clip);
                                            Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                        }
                                    }
                                }).show();
                            return true;
                        }
                    }
                }
                return false; 
            }
        });

        // --- 接管原生下载功能并正则优化文件名 ---
        this.webView.setDownloadListener(new DownloadListener() {
            @Override
            public void onDownloadStart(String url, String userAgent, String contentDisposition, String mimeType, long contentLength) {
                DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
                String cookies = CookieManager.getInstance().getCookie(url);
                request.addRequestHeader("cookie", cookies);
                request.addRequestHeader("User-Agent", userAgent);

                String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
                if (contentDisposition != null) {
                    try {
                        Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        if (m1.find()) {
                            fileName = URLDecoder.decode(m1.group(1), "UTF-8");
                        } else if (m2.find()) {
                            fileName = URLDecoder.decode(m2.group(1), "UTF-8");
                        }
                    } catch (Exception ignored) {} 
                }

                fileName = fileName.replaceAll("^\\[.*?\\][\\.\\s_-]*", "");
                if (fileName.startsWith("download.php")) {
                    fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
                } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                    fileName = fileName + ".torrent";
                }

                request.setDescription("正在下载...");
                request.setTitle(fileName);
                request.allowScanningByMediaScanner();
                request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
                request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

                DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });
    }

    // --- 返回键逻辑修复 ---
    @Override
    public void onBackPressed() {
        if (this.webView.canGoBack()) {
            this.webView.goBack();
        } else {
            super.onBackPressed();
        }
    }
}
```
2.【不带沉浸式状态栏】（常规标准版）
保留系统顶部的原生黑色/白色状态栏，不会遮挡网页原本最上面的菜单内容，兼容性最强。
```
// 【【【 关键：这是您的 ID ！】】】
package com.xxsky.nav; 

import android.os.Bundle;
import android.view.View;
import android.view.ViewGroup; 
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import com.getcapacitor.BridgeActivity;

import android.app.DownloadManager;
import android.net.Uri;
import android.os.Environment;
import android.webkit.CookieManager;
import android.webkit.DownloadListener;
import android.webkit.URLUtil;
import android.widget.Toast;
import java.net.URLDecoder;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import android.app.AlertDialog;
import android.content.DialogInterface;
import android.content.ClipboardManager;
import android.content.Context;
import android.content.ClipData;
import androidx.swiperefreshlayout.widget.SwipeRefreshLayout; 
import android.view.ViewTreeObserver; // 【新】引入视图滚动监听器

public class MainActivity extends BridgeActivity {

    private WebView webView;
    private SwipeRefreshLayout swipeRefreshLayout;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        this.webView = this.bridge.getWebView();
        
        // --- 下拉刷新容器包裹 ---
        this.swipeRefreshLayout = new SwipeRefreshLayout(this);
        ViewGroup parent = (ViewGroup) this.webView.getParent();
        parent.removeView(this.webView);
        
        this.swipeRefreshLayout.addView(this.webView, new ViewGroup.LayoutParams(
                ViewGroup.LayoutParams.MATCH_PARENT, 
                ViewGroup.LayoutParams.MATCH_PARENT));
                
        parent.addView(this.swipeRefreshLayout, new ViewGroup.LayoutParams(
                ViewGroup.LayoutParams.MATCH_PARENT, 
                ViewGroup.LayoutParams.MATCH_PARENT));

        this.swipeRefreshLayout.setOnRefreshListener(new SwipeRefreshLayout.OnRefreshListener() {
            @Override
            public void onRefresh() {
                webView.reload();
            }
        });

        // ==========================================================
        // --- 【终极修复】解决下拉刷新与网页滑动的冲突 ---
        // ==========================================================
        this.webView.getViewTreeObserver().addOnScrollChangedListener(new ViewTreeObserver.OnScrollChangedListener() {
            @Override
            public void onScrollChanged() {
                if (swipeRefreshLayout != null) {
                    // 只有当网页在最顶部（Y轴距离为0）时，才允许触发下拉刷新
                    swipeRefreshLayout.setEnabled(webView.getScrollY() == 0);
                }
            }
        });
        // ==========================================================

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        // --- 电脑端网页自适应与缩放优化 ---
        webSettings.setUseWideViewPort(true); 
        webSettings.setLoadWithOverviewMode(true); 
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false); 

        // --- 防频繁掉线与多媒体加载优化 ---
        webSettings.setDomStorageEnabled(true);
        webSettings.setDatabaseEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        // --- 破解网页 JS 防复制机制 + 控制下拉动画 ---
        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {
                view.loadUrl(url);
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                if (swipeRefreshLayout != null) {
                    swipeRefreshLayout.setRefreshing(false); // 停止刷新动画
                }
                view.evaluateJavascript(
                    "javascript:(function() { " +
                    "var style = document.createElement('style');" +
                    "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                    "document.head.appendChild(style);" +
                    "document.oncontextmenu = null; " +
                    "window.oncontextmenu = null; " +
                    "document.onselectstart = null; " +
                    "})()", null);
            }
        });

        // --- 独立弹窗长按事件（解决缩放误触） ---
        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(new View.OnLongClickListener() {
            @Override
            public boolean onLongClick(View v) {
                WebView.HitTestResult result = ((WebView) v).getHitTestResult();
                if (result != null) {
                    int type = result.getType();
                    if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                        final String url = result.getExtra();
                        if (url != null) {
                            new AlertDialog.Builder(MainActivity.this)
                                .setTitle("链接操作")
                                .setItems(new String[]{"复制链接地址"}, new DialogInterface.OnClickListener() {
                                    @Override
                                    public void onClick(DialogInterface dialog, int which) {
                                        if (which == 0) {
                                            ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                            ClipData clip = ClipData.newPlainText("Copied Link", url);
                                            clipboard.setPrimaryClip(clip);
                                            Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                        }
                                    }
                                }).show();
                            return true; 
                        }
                    } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                        final String url = result.getExtra();
                        if (url != null) {
                            new AlertDialog.Builder(MainActivity.this)
                                .setTitle("图片操作")
                                .setItems(new String[]{"复制图片地址"}, new DialogInterface.OnClickListener() {
                                    @Override
                                    public void onClick(DialogInterface dialog, int which) {
                                        if (which == 0) {
                                            ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                            ClipData clip = ClipData.newPlainText("Copied Image", url);
                                            clipboard.setPrimaryClip(clip);
                                            Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                        }
                                    }
                                }).show();
                            return true;
                        }
                    }
                }
                return false; 
            }
        });

        // --- 接管原生下载功能并正则优化文件名 ---
        this.webView.setDownloadListener(new DownloadListener() {
            @Override
            public void onDownloadStart(String url, String userAgent, String contentDisposition, String mimeType, long contentLength) {
                DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
                String cookies = CookieManager.getInstance().getCookie(url);
                request.addRequestHeader("cookie", cookies);
                request.addRequestHeader("User-Agent", userAgent);

                String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
                if (contentDisposition != null) {
                    try {
                        Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                        if (m1.find()) {
                            fileName = URLDecoder.decode(m1.group(1), "UTF-8");
                        } else if (m2.find()) {
                            fileName = URLDecoder.decode(m2.group(1), "UTF-8");
                        }
                    } catch (Exception ignored) {} // 【顺手修复了警告：把 e 改成了 ignored】
                }

                fileName = fileName.replaceAll("^\\[.*?\\][\\.\\s_-]*", "");
                if (fileName.startsWith("download.php")) {
                    fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
                } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                    fileName = fileName + ".torrent";
                }

                request.setDescription("正在下载...");
                request.setTitle(fileName);
                request.allowScanningByMediaScanner();
                request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
                request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

                DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });
    }

    // --- 返回键逻辑修复 ---
    @Override
    public void onBackPressed() {
        if (this.webView.canGoBack()) {
            this.webView.goBack();
        } else {
            super.onBackPressed();
        }
    }
}
```
3.沉浸式带状态栏
```
// 【【【 关键：这是您的 ID ！】】】
package com.xxsky.l9;

import android.app.AlertDialog;
import android.app.DownloadManager;
import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.graphics.Color;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.os.Environment;
import android.view.View;
import android.view.ViewGroup;
import android.view.Window;
import android.webkit.CookieManager;
import android.webkit.JavascriptInterface;
import android.webkit.URLUtil;
import android.webkit.WebResourceRequest;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.LinearLayout;
import android.widget.Toast;

import androidx.activity.OnBackPressedCallback;
import androidx.coordinatorlayout.widget.CoordinatorLayout;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;
import androidx.core.view.WindowInsetsControllerCompat;
import androidx.swiperefreshlayout.widget.SwipeRefreshLayout;

import com.getcapacitor.BridgeActivity;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class MainActivity extends BridgeActivity {

    private WebView webView;
    private SwipeRefreshLayout swipeRefreshLayout;
    private View statusBarSpacer;
    private View navBarSpacer;

    @SuppressWarnings("deprecation")
    private void disableSystemBarContrast(Window window) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            window.setStatusBarContrastEnforced(false);
            window.setNavigationBarContrastEnforced(false);
        }
    }

    @SuppressWarnings("deprecation")
    private void applyLegacyBarColors(Window window, int topColor, int navColor) {
        window.setStatusBarColor(topColor);
        window.setNavigationBarColor(navColor);
    }

    // 统一设置顶部状态栏 + 底部导航栏颜色与图标深浅（兼容 Android 10~16）
    private void applySystemBarColor(final String hex, final boolean isDark) {
        runOnUiThread(() -> {
            try {
                int topColor = Color.parseColor(hex);
                int navColor = Color.parseColor(isDark ? "#0a1020" : "#faf8f5");
                if (statusBarSpacer != null) {
                    statusBarSpacer.setBackgroundColor(topColor);
                }
                if (navBarSpacer != null) {
                    navBarSpacer.setBackgroundColor(navColor);
                }
                Window window = getWindow();
                window.getDecorView().setBackgroundColor(topColor);
                applyLegacyBarColors(window, topColor, navColor);
                WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
                ctrl.setAppearanceLightStatusBars(!isDark);
                ctrl.setAppearanceLightNavigationBars(!isDark);
            } catch (Exception ignored) {}
        });
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // 开启沉浸式 Edge-to-Edge，并关闭系统半透明遮罩
        Window window = getWindow();
        WindowCompat.setDecorFitsSystemWindows(window, false);
        disableSystemBarContrast(window);

        this.webView = this.bridge.getWebView();

        // 暴露给网页 JS：监听深浅模式切换并同步状态栏
        this.webView.addJavascriptInterface(new Object() {
            @SuppressWarnings("unused")
            @JavascriptInterface
            public void setBar(String hex, boolean isDark) {
                applySystemBarColor(hex, isDark);
            }
        }, "AndroidBar");

        // --- 用垂直容器包裹：[状态栏同色条] + [下拉刷新 WebView] + [底部导航栏同色条] ---
        this.swipeRefreshLayout = new SwipeRefreshLayout(this);
        ViewGroup parent = (ViewGroup) this.webView.getParent();
        if (parent != null) {
            // 清除 Capacitor 外层 CoordinatorLayout 自带的灰色状态栏背景与拦截
            parent.setFitsSystemWindows(false);
            if (parent instanceof CoordinatorLayout) {
                ((CoordinatorLayout) parent).setStatusBarBackground(null);
            }

            parent.removeView(this.webView);

            this.swipeRefreshLayout.addView(this.webView, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            LinearLayout rootLayout = new LinearLayout(this);
            rootLayout.setOrientation(LinearLayout.VERTICAL);

            this.statusBarSpacer = new View(this);
            this.statusBarSpacer.setBackgroundColor(Color.parseColor("#101727"));
            rootLayout.addView(this.statusBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            rootLayout.addView(this.swipeRefreshLayout, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0, 1.0f));

            this.navBarSpacer = new View(this);
            this.navBarSpacer.setBackgroundColor(Color.parseColor("#0a1020"));
            rootLayout.addView(this.navBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            parent.addView(rootLayout, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            // 动态读取系统状态栏、底部手势条与软键盘高度，防止遮挡网页内容
            ViewCompat.setOnApplyWindowInsetsListener(rootLayout, (v, insets) -> {
                Insets sysBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
                Insets ime = insets.getInsets(WindowInsetsCompat.Type.ime());

                ViewGroup.LayoutParams topLp = statusBarSpacer.getLayoutParams();
                if (topLp.height != sysBars.top) {
                    topLp.height = sysBars.top;
                    statusBarSpacer.setLayoutParams(topLp);
                }

                int bottomH = Math.max(sysBars.bottom, ime.bottom);
                ViewGroup.LayoutParams botLp = navBarSpacer.getLayoutParams();
                if (botLp.height != bottomH) {
                    botLp.height = bottomH;
                    navBarSpacer.setLayoutParams(botLp);
                }
                return WindowInsetsCompat.CONSUMED;
            });
            ViewCompat.requestApplyInsets(rootLayout);
        }

        // 启动默认设为暗黑同色 #101727 + 白色图标
        applySystemBarColor("#101727", true);

        this.swipeRefreshLayout.setOnRefreshListener(() -> webView.reload());

        // --- 解决下拉刷新与网页滑动的冲突 ---
        this.webView.getViewTreeObserver().addOnScrollChangedListener(() -> {
            if (swipeRefreshLayout != null) {
                swipeRefreshLayout.setEnabled(webView.getScrollY() == 0);
            }
        });

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        // --- 网页自适应与缩放优化 ---
        webSettings.setUseWideViewPort(true);
        webSettings.setLoadWithOverviewMode(true);
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false);

        // --- 防频繁掉线与多媒体加载优化 ---
        webSettings.setDomStorageEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        // --- 破解网页 JS 防复制机制 + 停止下拉动画 + 自动同步状态栏颜色 ---
        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                view.loadUrl(request.getUrl().toString());
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                if (swipeRefreshLayout != null) {
                    swipeRefreshLayout.setRefreshing(false);
                }
                view.evaluateJavascript(
                        "(function() { " +
                                "var style = document.createElement('style');" +
                                "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                                "document.head.appendChild(style);" +
                                "document.oncontextmenu = null; " +
                                "window.oncontextmenu = null; " +
                                "document.onselectstart = null; " +
                                "var syncBar = function() {" +
                                "  var m = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  var isDark = document.documentElement.getAttribute('data-theme') === 'dark';" +
                                "  var c = (m && m.content) ? m.content : (isDark ? '#101727' : '#ffffff');" +
                                "  if (window.AndroidBar) window.AndroidBar.setBar(c, isDark);" +
                                "};" +
                                "syncBar();" +
                                "var mEl = document.querySelector('meta[name=\"theme-color\"]');" +
                                "if (mEl && !window.__barObs) {" +
                                "  window.__barObs = new MutationObserver(syncBar);" +
                                "  window.__barObs.observe(mEl, { attributes: true, attributeFilter: ['content'] });" +
                                "}" +
                                "})()", null);
            }
        });

        // --- 独立弹窗长按事件（解决缩放误触） ---
        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(v -> {
            WebView.HitTestResult result = ((WebView) v).getHitTestResult();
            int type = result.getType();
            if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("链接操作")
                            .setItems(new String[]{"复制链接地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Link", url));
                                        Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("图片操作")
                            .setItems(new String[]{"复制图片地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Image", url));
                                        Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            }
            return false;
        });

        // --- 接管原生下载功能并正则优化文件名 ---
        this.webView.setDownloadListener((url, userAgent, contentDisposition, mimeType, contentLength) -> {
            DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
            String cookies = CookieManager.getInstance().getCookie(url);
            request.addRequestHeader("cookie", cookies);
            request.addRequestHeader("User-Agent", userAgent);

            String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
            if (contentDisposition != null) {
                try {
                    Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    String enc = m1.find() ? m1.group(1) : (m2.find() ? m2.group(1) : null);
                    if (enc != null) {
                        fileName = Uri.decode(enc);
                    }
                } catch (Exception ignored) {}
            }

            fileName = fileName.replaceAll("^\\[.*?][.\\s_-]*", "");
            if (fileName.startsWith("download.php")) {
                fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
            } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                fileName = fileName + ".torrent";
            }

            request.setDescription("正在下载...");
            request.setTitle(fileName);
            request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
            request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

            DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
            if (dm != null) {
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });

        // --- 返回键逻辑（新版 OnBackPressedDispatcher，无废弃警告） ---
        getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
            @Override
            public void handleOnBackPressed() {
                if (webView.canGoBack()) {
                    webView.goBack();
                } else {
                    setEnabled(false);
                    getOnBackPressedDispatcher().onBackPressed();
                }
            }
        });
    }
}
```
4.完全沉浸式

打开 res/values/styles.xml 文件。

找到 AppTheme.NoActionBarLaunch 这一段，整个<style>替换修改成

```
    <style name="AppTheme.NoActionBarLaunch" parent="AppTheme.NoActionBar">
        <item name="android:windowBackground">@drawable/splash_layout</item>
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
        <item name="android:windowFullscreen">true</item>
    </style>
```
自动避开摄像头高度MainActivity.java
```
// 【【【 关键：这是您的 ID ！】】】
package com.xxsky.l9;

import android.app.AlertDialog;
import android.app.DownloadManager;
import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.graphics.Color;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.os.Environment;
import android.view.View;
import android.view.ViewGroup;
import android.view.Window;
import android.view.WindowManager;
import android.webkit.CookieManager;
import android.webkit.JavascriptInterface;
import android.webkit.URLUtil;
import android.webkit.WebResourceRequest;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.LinearLayout;
import android.widget.Toast;

import androidx.activity.OnBackPressedCallback;
import androidx.coordinatorlayout.widget.CoordinatorLayout;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;
import androidx.core.view.WindowInsetsControllerCompat;
import androidx.swiperefreshlayout.widget.SwipeRefreshLayout;

import com.getcapacitor.BridgeActivity;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class MainActivity extends BridgeActivity {

    private WebView webView;
    private SwipeRefreshLayout swipeRefreshLayout;
    private View statusBarSpacer;
    private View navBarSpacer;

    @SuppressWarnings("deprecation")
    private void disableSystemBarContrast(Window window) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            window.setStatusBarContrastEnforced(false);
            window.setNavigationBarContrastEnforced(false);
        }
    }

    @SuppressWarnings("deprecation")
    private void applyLegacyBarColors(Window window, int topColor, int navColor) {
        window.setStatusBarColor(topColor);
        window.setNavigationBarColor(navColor);
    }

    // 隐藏系统顶部状态栏（从顶部下滑可临时呼出，几秒后自动隐藏）
    private void hideStatusBar() {
        Window window = getWindow();
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS;
            window.setAttributes(lp);
        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES;
            window.setAttributes(lp);
        }
        WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
        ctrl.setSystemBarsBehavior(WindowInsetsControllerCompat.BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE);
        ctrl.hide(WindowInsetsCompat.Type.statusBars());
    }

    @Override
    public void onWindowFocusChanged(boolean hasFocus) {
        super.onWindowFocusChanged(hasFocus);
        if (hasFocus) {
            hideStatusBar();
        }
    }

    // 统一设置顶部挖孔避让条 + 底部导航栏颜色与图标深浅（兼容 Android 10~16）
    private void applySystemBarColor(final String hex, final boolean isDark) {
        runOnUiThread(() -> {
            try {
                int topColor = Color.parseColor(hex);
                int navColor = Color.parseColor(isDark ? "#0a1020" : "#faf8f5");
                if (statusBarSpacer != null) {
                    statusBarSpacer.setBackgroundColor(topColor);
                }
                if (navBarSpacer != null) {
                    navBarSpacer.setBackgroundColor(navColor);
                }
                Window window = getWindow();
                window.getDecorView().setBackgroundColor(topColor);
                applyLegacyBarColors(window, topColor, navColor);
                WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
                ctrl.setAppearanceLightStatusBars(!isDark);
                ctrl.setAppearanceLightNavigationBars(!isDark);
            } catch (Exception ignored) {}
        });
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // 开启沉浸式 Edge-to-Edge，关闭系统半透明遮罩并隐藏系统状态栏
        Window window = getWindow();
        WindowCompat.setDecorFitsSystemWindows(window, false);
        disableSystemBarContrast(window);
        hideStatusBar();

        this.webView = this.bridge.getWebView();

        // 暴露给网页 JS：监听深浅模式切换并同步顶部/底部栏颜色
        this.webView.addJavascriptInterface(new Object() {
            @SuppressWarnings("unused")
            @JavascriptInterface
            public void setBar(String hex, boolean isDark) {
                applySystemBarColor(hex, isDark);
            }
        }, "AndroidBar");

        // --- 用垂直容器包裹：[顶部挖孔同色条] + [下拉刷新 WebView] + [底部导航栏同色条] ---
        this.swipeRefreshLayout = new SwipeRefreshLayout(this);
        ViewGroup parent = (ViewGroup) this.webView.getParent();
        if (parent != null) {
            // 清除 Capacitor 外层 CoordinatorLayout 自带的灰色状态栏背景与拦截
            parent.setFitsSystemWindows(false);
            if (parent instanceof CoordinatorLayout) {
                ((CoordinatorLayout) parent).setStatusBarBackground(null);
            }

            parent.removeView(this.webView);

            this.swipeRefreshLayout.addView(this.webView, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            LinearLayout rootLayout = new LinearLayout(this);
            rootLayout.setOrientation(LinearLayout.VERTICAL);

            this.statusBarSpacer = new View(this);
            this.statusBarSpacer.setBackgroundColor(Color.parseColor("#101727"));
            rootLayout.addView(this.statusBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            rootLayout.addView(this.swipeRefreshLayout, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0, 1.0f));

            this.navBarSpacer = new View(this);
            this.navBarSpacer.setBackgroundColor(Color.parseColor("#0a1020"));
            rootLayout.addView(this.navBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            parent.addView(rootLayout, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            // 隐藏状态栏后仅保留前置摄像头挖孔高度（无挖孔则为 0），底部避让手势条与软键盘
            ViewCompat.setOnApplyWindowInsetsListener(rootLayout, (v, insets) -> {
                Insets cutout = insets.getInsets(WindowInsetsCompat.Type.displayCutout());
                Insets sysBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
                Insets ime = insets.getInsets(WindowInsetsCompat.Type.ime());

                int topH = cutout.top;
                ViewGroup.LayoutParams topLp = statusBarSpacer.getLayoutParams();
                if (topLp.height != topH) {
                    topLp.height = topH;
                    statusBarSpacer.setLayoutParams(topLp);
                }

                int bottomH = Math.max(sysBars.bottom, ime.bottom);
                ViewGroup.LayoutParams botLp = navBarSpacer.getLayoutParams();
                if (botLp.height != bottomH) {
                    botLp.height = bottomH;
                    navBarSpacer.setLayoutParams(botLp);
                }
                return WindowInsetsCompat.CONSUMED;
            });
            ViewCompat.requestApplyInsets(rootLayout);
        }

        // 启动默认设为暗黑同色 #101727 + 白色图标
        applySystemBarColor("#101727", true);

        this.swipeRefreshLayout.setOnRefreshListener(() -> webView.reload());

        // --- 解决下拉刷新与网页滑动的冲突 ---
        this.webView.getViewTreeObserver().addOnScrollChangedListener(() -> {
            if (swipeRefreshLayout != null) {
                swipeRefreshLayout.setEnabled(webView.getScrollY() == 0);
            }
        });

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        // --- 网页自适应与缩放优化 ---
        webSettings.setUseWideViewPort(true);
        webSettings.setLoadWithOverviewMode(true);
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false);

        // --- 防频繁掉线与多媒体加载优化 ---
        webSettings.setDomStorageEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        // --- 破解网页 JS 防复制机制 + 停止下拉动画 + 自动同步状态栏颜色 ---
        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                view.loadUrl(request.getUrl().toString());
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                if (swipeRefreshLayout != null) {
                    swipeRefreshLayout.setRefreshing(false);
                }
                view.evaluateJavascript(
                        "(function() { " +
                                "var style = document.createElement('style');" +
                                "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                                "document.head.appendChild(style);" +
                                "document.oncontextmenu = null; " +
                                "window.oncontextmenu = null; " +
                                "document.onselectstart = null; " +
                                "var syncBar = function() {" +
                                "  var m = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  var isDark = document.documentElement.getAttribute('data-theme') === 'dark';" +
                                "  var c = (m && m.content) ? m.content : (isDark ? '#101727' : '#ffffff');" +
                                "  if (window.AndroidBar) window.AndroidBar.setBar(c, isDark);" +
                                "};" +
                                "syncBar();" +
                                "var mEl = document.querySelector('meta[name=\"theme-color\"]');" +
                                "if (mEl && !window.__barObs) {" +
                                "  window.__barObs = new MutationObserver(syncBar);" +
                                "  window.__barObs.observe(mEl, { attributes: true, attributeFilter: ['content'] });" +
                                "}" +
                                "})()", null);
            }
        });

        // --- 独立弹窗长按事件（解决缩放误触） ---
        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(v -> {
            WebView.HitTestResult result = ((WebView) v).getHitTestResult();
            int type = result.getType();
            if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("链接操作")
                            .setItems(new String[]{"复制链接地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Link", url));
                                        Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("图片操作")
                            .setItems(new String[]{"复制图片地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Image", url));
                                        Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            }
            return false;
        });

        // --- 接管原生下载功能并正则优化文件名 ---
        this.webView.setDownloadListener((url, userAgent, contentDisposition, mimeType, contentLength) -> {
            DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
            String cookies = CookieManager.getInstance().getCookie(url);
            request.addRequestHeader("cookie", cookies);
            request.addRequestHeader("User-Agent", userAgent);

            String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
            if (contentDisposition != null) {
                try {
                    Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    String enc = m1.find() ? m1.group(1) : (m2.find() ? m2.group(1) : null);
                    if (enc != null) {
                        fileName = Uri.decode(enc);
                    }
                } catch (Exception ignored) {}
            }

            fileName = fileName.replaceAll("^\\[.*?][.\\s_-]*", "");
            if (fileName.startsWith("download.php")) {
                fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
            } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                fileName = fileName + ".torrent";
            }

            request.setDescription("正在下载...");
            request.setTitle(fileName);
            request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
            request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

            DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
            if (dm != null) {
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });

        // --- 返回键逻辑（新版 OnBackPressedDispatcher，无废弃警告） ---
        getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
            @Override
            public void handleOnBackPressed() {
                if (webView.canGoBack()) {
                    webView.goBack();
                } else {
                    setEnabled(false);
                    getOnBackPressedDispatcher().onBackPressed();
                }
            }
        });
    }
}
```
5.不显示状态栏，沉浸式

styles.xml
```
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:tools="http://schemas.android.com/tools">

    <!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <!-- Customize your theme here. -->
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
    </style>

    <style name="AppTheme.NoActionBar" parent="Theme.AppCompat.DayNight.NoActionBar">
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
        <item name="android:background">@null</item>
        <item name="android:windowFullscreen">true</item>
        <item name="android:windowLayoutInDisplayCutoutMode" tools:targetApi="p">shortEdges</item>
    </style>

    <style name="AppTheme.NoActionBarLaunch" parent="AppTheme.NoActionBar">
        <item name="android:windowBackground">@drawable/splash_layout</item>
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
        <item name="android:windowFullscreen">true</item>
        <item name="android:windowLayoutInDisplayCutoutMode" tools:targetApi="p">shortEdges</item>
    </style>
</resources>
```
MainActivity.java
```
// 【【【 关键：这是您的 ID ！】】】
package com.xxsky.l9;

import android.app.AlertDialog;
import android.app.DownloadManager;
import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.graphics.Color;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.os.Environment;
import android.view.View;
import android.view.ViewGroup;
import android.view.ViewParent;
import android.view.Window;
import android.view.WindowManager;
import android.webkit.CookieManager;
import android.webkit.JavascriptInterface;
import android.webkit.URLUtil;
import android.webkit.WebResourceRequest;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.Toast;

import androidx.activity.OnBackPressedCallback;
import androidx.coordinatorlayout.widget.CoordinatorLayout;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;
import androidx.core.view.WindowInsetsControllerCompat;
import androidx.swiperefreshlayout.widget.SwipeRefreshLayout;

import com.getcapacitor.BridgeActivity;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class MainActivity extends BridgeActivity {

    private WebView webView;
    private SwipeRefreshLayout swipeRefreshLayout;

    @SuppressWarnings("deprecation")
    private void disableSystemBarContrast(Window window) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            window.setStatusBarContrastEnforced(false);
            window.setNavigationBarContrastEnforced(false);
        }
    }

    @SuppressWarnings("deprecation")
    private void applyLegacyBarColors(Window window, int topColor, int navColor) {
        window.setStatusBarColor(topColor);
        window.setNavigationBarColor(navColor);
    }

    // 隐藏顶部状态栏与底部导航栏，并允许页面延伸至挖孔区（边缘滑动可临时呼出）
    private void hideSystemBars() {
        Window window = getWindow();
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS;
            window.setAttributes(lp);
        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES;
            window.setAttributes(lp);
        }
        WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
        ctrl.setSystemBarsBehavior(WindowInsetsControllerCompat.BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE);
        ctrl.hide(WindowInsetsCompat.Type.systemBars());
    }

    // 向上清理 WebView 到 DecorView 之间所有父容器的顶部 padding / margin / fitsSystemWindows
    private void clearTopInsetsOnAncestors(int imeBottom) {
        View current = this.swipeRefreshLayout != null ? this.swipeRefreshLayout : this.webView;
        View decor = getWindow().getDecorView();
        while (current != null && current != decor) {
            if (current.getFitsSystemWindows()) {
                current.setFitsSystemWindows(false);
            }
            int targetBottom = (current == this.swipeRefreshLayout) ? imeBottom : 0;
            if (current.getPaddingLeft() != 0
                    || current.getPaddingTop() != 0
                    || current.getPaddingRight() != 0
                    || current.getPaddingBottom() != targetBottom) {
                current.setPadding(0, 0, 0, targetBottom);
            }
            ViewGroup.LayoutParams lp = current.getLayoutParams();
            if (lp instanceof ViewGroup.MarginLayoutParams mlp) {
                if (mlp.topMargin != 0 || mlp.bottomMargin != 0) {
                    mlp.topMargin = 0;
                    mlp.bottomMargin = 0;
                    current.setLayoutParams(mlp);
                }
            }
            if (current instanceof CoordinatorLayout coordinatorLayout) {
                coordinatorLayout.setStatusBarBackground(null);
            }
            ViewParent vp = current.getParent();
            current = (vp instanceof View parentView) ? parentView : null;
        }
    }

    @Override
    public void onResume() {
        super.onResume();
        hideSystemBars();
        clearTopInsetsOnAncestors(0);
    }

    @Override
    public void onWindowFocusChanged(boolean hasFocus) {
        super.onWindowFocusChanged(hasFocus);
        if (hasFocus) {
            hideSystemBars();
            clearTopInsetsOnAncestors(0);
        }
    }

    // 同步窗口底色及临时呼出状态栏/导航栏时的颜色与图标深浅（兼容 Android 10~16）
    private void applySystemBarColor(final String hex, final boolean isDark) {
        runOnUiThread(() -> {
            try {
                int topColor = Color.parseColor(hex);
                int navColor = Color.parseColor(isDark ? "#0a1020" : "#faf8f5");
                Window window = getWindow();
                window.getDecorView().setBackgroundColor(topColor);
                applyLegacyBarColors(window, topColor, navColor);
                WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
                ctrl.setAppearanceLightStatusBars(!isDark);
                ctrl.setAppearanceLightNavigationBars(!isDark);
            } catch (Exception ignored) {}
        });
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // 开启完全沉浸式 Edge-to-Edge，关闭系统半透明遮罩并隐藏系统栏
        Window window = getWindow();
        WindowCompat.setDecorFitsSystemWindows(window, false);
        disableSystemBarContrast(window);
        hideSystemBars();

        this.webView = this.bridge.getWebView();

        // 暴露给网页 JS：监听深浅模式切换并同步系统栏颜色
        this.webView.addJavascriptInterface(new Object() {
            @SuppressWarnings("unused")
            @JavascriptInterface
            public void setBar(String hex, boolean isDark) {
                applySystemBarColor(hex, isDark);
            }
        }, "AndroidBar");

        // --- 下拉刷新容器包裹 WebView ---
        this.swipeRefreshLayout = new SwipeRefreshLayout(this);
        ViewGroup parent = (ViewGroup) this.webView.getParent();
        if (parent != null) {
            parent.removeView(this.webView);

            this.swipeRefreshLayout.addView(this.webView, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            parent.addView(this.swipeRefreshLayout, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));
        }

        // 在 content 外层截断顶部 statusBars / displayCutout 边距，防止父容器把页面往下顶，仅保留软键盘底部避让
        View contentView = findViewById(android.R.id.content);
        View insetsTarget = contentView;
        if (contentView != null && contentView.getParent() instanceof View contentParent
                && contentParent != window.getDecorView()) {
            insetsTarget = contentParent;
        }
        if (insetsTarget != null) {
            ViewCompat.setOnApplyWindowInsetsListener(insetsTarget, (v, insets) -> {
                Insets ime = insets.getInsets(WindowInsetsCompat.Type.ime());
                clearTopInsetsOnAncestors(ime.bottom);
                return WindowInsetsCompat.CONSUMED;
            });
            ViewCompat.requestApplyInsets(insetsTarget);
        }
        clearTopInsetsOnAncestors(0);

        // 启动完成后再次隐藏系统栏并清零顶部边距，防止 Capacitor 初始化重算
        window.getDecorView().post(() -> {
            hideSystemBars();
            clearTopInsetsOnAncestors(0);
        });

        // 启动默认设为暗黑同色 #101727 + 白色图标
        applySystemBarColor("#101727", true);

        this.swipeRefreshLayout.setOnRefreshListener(() -> webView.reload());

        // --- 解决下拉刷新与网页滑动的冲突 ---
        this.webView.getViewTreeObserver().addOnScrollChangedListener(() -> {
            if (swipeRefreshLayout != null) {
                swipeRefreshLayout.setEnabled(webView.getScrollY() == 0);
            }
        });

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);

        // --- 网页自适应与缩放优化 ---
        webSettings.setUseWideViewPort(true);
        webSettings.setLoadWithOverviewMode(true);
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false);

        // --- 防频繁掉线与多媒体加载优化 ---
        webSettings.setDomStorageEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        // --- 破解网页 JS 防复制机制 + 停止下拉动画 + 自动同步状态栏颜色 ---
        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                view.loadUrl(request.getUrl().toString());
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                hideSystemBars();
                clearTopInsetsOnAncestors(0);
                if (swipeRefreshLayout != null) {
                    swipeRefreshLayout.setRefreshing(false);
                }
                view.evaluateJavascript(
                        "(function() { " +
                                "var style = document.createElement('style');" +
                                "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                                "document.head.appendChild(style);" +
                                "document.oncontextmenu = null; " +
                                "window.oncontextmenu = null; " +
                                "document.onselectstart = null; " +
                                "var syncBar = function() {" +
                                "  var m = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  var isDark = document.documentElement.getAttribute('data-theme') === 'dark';" +
                                "  var c = (m && m.content) ? m.content : (isDark ? '#101727' : '#ffffff');" +
                                "  if (window.AndroidBar) window.AndroidBar.setBar(c, isDark);" +
                                "};" +
                                "syncBar();" +
                                "var mEl = document.querySelector('meta[name=\"theme-color\"]');" +
                                "if (mEl && !window.__barObs) {" +
                                "  window.__barObs = new MutationObserver(syncBar);" +
                                "  window.__barObs.observe(mEl, { attributes: true, attributeFilter: ['content'] });" +
                                "}" +
                                "})()", null);
            }
        });

        // --- 独立弹窗长按事件（解决缩放误触） ---
        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(v -> {
            WebView.HitTestResult result = ((WebView) v).getHitTestResult();
            int type = result.getType();
            if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("链接操作")
                            .setItems(new String[]{"复制链接地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Link", url));
                                        Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("图片操作")
                            .setItems(new String[]{"复制图片地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Image", url));
                                        Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            }
            return false;
        });

        // --- 接管原生下载功能并正则优化文件名 ---
        this.webView.setDownloadListener((url, userAgent, contentDisposition, mimeType, contentLength) -> {
            DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
            String cookies = CookieManager.getInstance().getCookie(url);
            if (cookies != null) {
                request.addRequestHeader("cookie", cookies);
            }
            request.addRequestHeader("User-Agent", userAgent);

            String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
            if (contentDisposition != null) {
                try {
                    Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    String enc = m1.find() ? m1.group(1) : (m2.find() ? m2.group(1) : null);
                    if (enc != null) {
                        fileName = Uri.decode(enc);
                    }
                } catch (Exception ignored) {}
            }

            fileName = fileName.replaceAll("^\\[.*?][.\\s_-]*", "");
            if (fileName.startsWith("download.php")) {
                fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
            } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                fileName = fileName + ".torrent";
            }

            request.setDescription("正在下载...");
            request.setTitle(fileName);
            request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
            request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

            DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
            if (dm != null) {
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });

        // --- 返回键逻辑（新版 OnBackPressedDispatcher，无废弃警告） ---
        getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
            @Override
            public void handleOnBackPressed() {
                if (webView.canGoBack()) {
                    webView.goBack();
                } else {
                    setEnabled(false);
                    getOnBackPressedDispatcher().onBackPressed();
                }
            }
        });
    }
}
```
### 附录三
1.capacitor.config.json
```
{
  "appId": "com.xxsky.csv",
  "appName": "casplay",
  "webDir": "public",
  "android": {
    "adjustMarginsForEdgeToEdge": "disable"
  },
  "server": {
    "url": "https://play.363689.xyz/admin",
    "cleartext": true
  },
  "plugins": {
    "SystemBars": {
      "insetsHandling": "disable",
      "style": "DARK"
    }
  }
}
```
2.res/values/styles.xml
```
<?xml version="1.0" encoding="utf-8"?>
<resources>

    <!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
    </style>

    <style name="AppTheme.NoActionBar" parent="Theme.AppCompat.DayNight.NoActionBar">
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
        <item name="android:background">@null</item>
        <item name="android:windowBackground">@color/app_dark_bg</item>
        <item name="android:windowDrawsSystemBarBackgrounds">true</item>
        <item name="android:windowTranslucentStatus">false</item>
        <item name="android:statusBarColor">@android:color/transparent</item>
    </style>

    <style name="AppTheme.NoActionBarLaunch" parent="AppTheme.NoActionBar">
        <item name="android:windowBackground">@drawable/splash_layout</item>
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
        <item name="android:windowDrawsSystemBarBackgrounds">true</item>
        <item name="android:windowTranslucentStatus">false</item>
        <item name="android:statusBarColor">@android:color/transparent</item>
    </style>

    <color name="app_dark_bg">#101727</color>

</resources>
```
3.引入安卓系统的“下拉刷新”组件

在 Android Studio 左侧展开 Gradle Scripts，双击打开 build.gradle (Module :app)（对应硬盘路径 android/app/build.gradle）。
拉到文件底部的 dependencies { ... } 代码块里，检查有没有下面这一行；没有就加上去

```
implementation "androidx.swiperefreshlayout:swiperefreshlayout:1.2.0"
```
4.MainActivity.java

4.1带下拉刷新（适合普通网页、PT 站）
```
// 【【【 关键：复用到其他项目时改为对应包名 】】】
package com.xxsky.csv;

import android.app.AlertDialog;
import android.app.DownloadManager;
import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.graphics.Color;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.os.Environment;
import android.view.View;
import android.view.ViewGroup;
import android.view.Window;
import android.view.WindowManager;
import android.webkit.CookieManager;
import android.webkit.JavascriptInterface;
import android.webkit.URLUtil;
import android.webkit.WebResourceRequest;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.LinearLayout;
import android.widget.Toast;

import androidx.activity.OnBackPressedCallback;
import androidx.coordinatorlayout.widget.CoordinatorLayout;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;
import androidx.core.view.WindowInsetsControllerCompat;
import androidx.swiperefreshlayout.widget.SwipeRefreshLayout;

import com.getcapacitor.BridgeActivity;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class MainActivity extends BridgeActivity {

    private WebView webView;
    private SwipeRefreshLayout swipeRefreshLayout;
    private View navBarSpacer;
    private int lastTopInsetDp = 0;

    @SuppressWarnings("deprecation")
    private void setupTransparentStatusBar(Window window) {
        WindowCompat.setDecorFitsSystemWindows(window, false);
        window.clearFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN);
        window.clearFlags(WindowManager.LayoutParams.FLAG_TRANSLUCENT_STATUS);
        window.addFlags(WindowManager.LayoutParams.FLAG_DRAWS_SYSTEM_BAR_BACKGROUNDS);

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS;
            window.setAttributes(lp);
        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES;
            window.setAttributes(lp);
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            window.setStatusBarContrastEnforced(false);
            window.setNavigationBarContrastEnforced(false);
        }

        window.setStatusBarColor(Color.TRANSPARENT);
        WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
        ctrl.show(WindowInsetsCompat.Type.statusBars());
    }

    @SuppressWarnings("deprecation")
    private void applyLegacyBarColors(Window window, int navColor) {
        window.setStatusBarColor(Color.TRANSPARENT);
        window.setNavigationBarColor(navColor);
    }

    // 覆盖 Capacitor 内置 SystemBars / WebView 的 Insets 监听，阻止自动加顶边距和灰条
    private void overrideCapacitorInsetsListeners(Window window, ViewGroup bridgeParent) {
        View decor = window.getDecorView();
        decor.setPadding(0, 0, 0, 0);
        ViewCompat.setOnApplyWindowInsetsListener(decor, (v, insets) -> {
            if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                v.setPadding(0, 0, 0, 0);
            }
            return insets;
        });

        View content = findViewById(android.R.id.content);
        if (content != null) {
            content.setFitsSystemWindows(false);
            content.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(content, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (bridgeParent != null) {
            bridgeParent.setFitsSystemWindows(false);
            bridgeParent.setPadding(0, 0, 0, 0);
            if (bridgeParent instanceof CoordinatorLayout coordinatorLayout) {
                coordinatorLayout.setStatusBarBackground(null);
            }
            ViewCompat.setOnApplyWindowInsetsListener(bridgeParent, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (this.webView != null) {
            this.webView.setFitsSystemWindows(false);
            this.webView.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(this.webView, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                ViewGroup.LayoutParams lp = v.getLayoutParams();
                if (lp instanceof ViewGroup.MarginLayoutParams mlp) {
                    if (mlp.leftMargin != 0 || mlp.topMargin != 0 || mlp.rightMargin != 0 || mlp.bottomMargin != 0) {
                        mlp.setMargins(0, 0, 0, 0);
                        v.setLayoutParams(mlp);
                    }
                }
                return ViewCompat.onApplyWindowInsets(v, insets);
            });
        }
    }

    private void injectSafeAreaTopCss() {
        if (this.webView != null && lastTopInsetDp > 0) {
            String js = "document.documentElement.style.setProperty('--safe-area-inset-top','" + lastTopInsetDp + "px');";
            this.webView.post(() -> {
                if (this.webView != null) {
                    this.webView.evaluateJavascript(js, null);
                }
            });
        }
    }

    // 根据网页实际背景色自动同步底部导航栏颜色与系统栏图标深浅
    private void applySystemBarColor(final String hex, final boolean isDark) {
        runOnUiThread(() -> {
            try {
                int barColor = Color.parseColor(hex);
                if (navBarSpacer != null) {
                    navBarSpacer.setBackgroundColor(barColor);
                }
                Window window = getWindow();
                window.getDecorView().setBackgroundColor(barColor);
                applyLegacyBarColors(window, barColor);
                WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
                ctrl.setAppearanceLightStatusBars(!isDark);
                ctrl.setAppearanceLightNavigationBars(!isDark);
            } catch (Exception ignored) {}
        });
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        Window window = getWindow();
        setupTransparentStatusBar(window);

        this.webView = this.bridge.getWebView();

        this.webView.addJavascriptInterface(new Object() {
            @SuppressWarnings("unused")
            @JavascriptInterface
            public void setBar(String hex, boolean isDark) {
                applySystemBarColor(hex, isDark);
            }
        }, "AndroidBar");

        // --- 容器结构：[顶到屏幕最上沿的下拉刷新 WebView] + [底部导航栏同色条] ---
        this.swipeRefreshLayout = new SwipeRefreshLayout(this);
        final ViewGroup parent = (ViewGroup) this.webView.getParent();
        if (parent != null) {
            parent.removeView(this.webView);

            this.swipeRefreshLayout.addView(this.webView, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            LinearLayout rootLayout = new LinearLayout(this);
            rootLayout.setOrientation(LinearLayout.VERTICAL);

            rootLayout.addView(this.swipeRefreshLayout, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0, 1.0f));

            this.navBarSpacer = new View(this);
            this.navBarSpacer.setBackgroundColor(Color.parseColor("#101727"));
            rootLayout.addView(this.navBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            parent.addView(rootLayout, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            ViewCompat.setOnApplyWindowInsetsListener(rootLayout, (v, insets) -> {
                Insets sysBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
                Insets cutout = insets.getInsets(WindowInsetsCompat.Type.displayCutout());
                Insets ime = insets.getInsets(WindowInsetsCompat.Type.ime());

                int topPx = Math.max(sysBars.top, cutout.top);
                if (topPx > 0) {
                    lastTopInsetDp = Math.round(topPx / getResources().getDisplayMetrics().density);
                    injectSafeAreaTopCss();
                }

                int bottomH = Math.max(sysBars.bottom, ime.bottom);
                ViewGroup.LayoutParams botLp = navBarSpacer.getLayoutParams();
                if (botLp.height != bottomH) {
                    botLp.height = bottomH;
                    navBarSpacer.setLayoutParams(botLp);
                }

                return new WindowInsetsCompat.Builder(insets)
                        .setInsets(WindowInsetsCompat.Type.systemBars(), Insets.of(sysBars.left, topPx, sysBars.right, 0))
                        .setInsets(WindowInsetsCompat.Type.ime(), Insets.NONE)
                        .build();
            });
        }

        // 立即接管 + 延迟一帧再次接管，压过 Capacitor 异步挂载的 Insets 监听
        overrideCapacitorInsetsListeners(window, parent);
        window.getDecorView().post(() -> {
            setupTransparentStatusBar(window);
            overrideCapacitorInsetsListeners(window, parent);
            ViewCompat.requestApplyInsets(window.getDecorView());
        });

        // 冷启动默认底色（网页加载完成后会自动按网页实际颜色覆盖）
        applySystemBarColor("#101727", true);

        this.swipeRefreshLayout.setOnRefreshListener(() -> webView.reload());

        this.webView.getViewTreeObserver().addOnScrollChangedListener(() -> {
            if (swipeRefreshLayout != null) {
                swipeRefreshLayout.setEnabled(webView.getScrollY() == 0);
            }
        });

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);
        webSettings.setUseWideViewPort(true);
        webSettings.setLoadWithOverviewMode(true);
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false);
        webSettings.setDomStorageEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                view.loadUrl(request.getUrl().toString());
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                if (swipeRefreshLayout != null) {
                    swipeRefreshLayout.setRefreshing(false);
                }
                injectSafeAreaTopCss();
                view.evaluateJavascript(
                        "(function() { " +
                                "var style = document.createElement('style');" +
                                "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                                "document.head.appendChild(style);" +
                                "document.oncontextmenu = null; " +
                                "window.oncontextmenu = null; " +
                                "document.onselectstart = null; " +
                                "var parseColor = function(str) {" +
                                "  if (!str) return null;" +
                                "  str = str.trim();" +
                                "  var h = str.match(/^#([0-9a-f]{3}|[0-9a-f]{6})$/i);" +
                                "  if (h) {" +
                                "    var x = h[1];" +
                                "    if (x.length === 3) x = x[0] + x[0] + x[1] + x[1] + x[2] + x[2];" +
                                "    return [parseInt(x.slice(0, 2), 16), parseInt(x.slice(2, 4), 16), parseInt(x.slice(4, 6), 16)];" +
                                "  }" +
                                "  var m = str.match(/^rgba?\\(\\s*([\\d.]+)\\s*,\\s*([\\d.]+)\\s*,\\s*([\\d.]+)(?:\\s*,\\s*([\\d.]+))?\\s*\\)/i);" +
                                "  if (m && !(m[4] !== undefined && parseFloat(m[4]) === 0)) {" +
                                "    return [Math.round(+m[1]), Math.round(+m[2]), Math.round(+m[3])];" +
                                "  }" +
                                "  return null;" +
                                "};" +
                                "var syncBar = function() {" +
                                "  var meta = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  var rgb = parseColor(meta && meta.content);" +
                                "  if (!rgb && document.body) rgb = parseColor(getComputedStyle(document.body).backgroundColor);" +
                                "  if (!rgb) rgb = parseColor(getComputedStyle(document.documentElement).backgroundColor);" +
                                "  if (!rgb) rgb = [255, 255, 255];" +
                                "  var hex = '#' + rgb.map(function(v) { return Math.max(0, Math.min(255, v)).toString(16).padStart(2, '0'); }).join('');" +
                                "  var isDark = (rgb[0] * 0.299 + rgb[1] * 0.587 + rgb[2] * 0.114) < 128;" +
                                "  if (window.AndroidBar) window.AndroidBar.setBar(hex, isDark);" +
                                "};" +
                                "syncBar();" +
                                "setTimeout(syncBar, 600);" +
                                "if (!window.__barObs) {" +
                                "  window.__barObs = new MutationObserver(syncBar);" +
                                "  window.__barObs.observe(document.documentElement, { attributes: true, attributeFilter: ['class', 'data-theme', 'style'] });" +
                                "  var mEl = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  if (mEl) window.__barObs.observe(mEl, { attributes: true, attributeFilter: ['content'] });" +
                                "}" +
                                "})()", null);
            }
        });

        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(v -> {
            WebView.HitTestResult result = ((WebView) v).getHitTestResult();
            int type = result.getType();
            if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("链接操作")
                            .setItems(new String[]{"复制链接地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Link", url));
                                        Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("图片操作")
                            .setItems(new String[]{"复制图片地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Image", url));
                                        Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            }
            return false;
        });

        this.webView.setDownloadListener((url, userAgent, contentDisposition, mimeType, contentLength) -> {
            DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
            String cookies = CookieManager.getInstance().getCookie(url);
            if (cookies != null) {
                request.addRequestHeader("cookie", cookies);
            }
            if (userAgent != null) {
                request.addRequestHeader("User-Agent", userAgent);
            }

            String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
            if (contentDisposition != null) {
                try {
                    Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    String enc = m1.find() ? m1.group(1) : (m2.find() ? m2.group(1) : null);
                    if (enc != null) {
                        fileName = Uri.decode(enc);
                    }
                } catch (Exception ignored) {}
            }

            fileName = fileName.replaceAll("^\\[.*?][.\\s_-]*", "");
            if (fileName.startsWith("download.php")) {
                fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
            } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                fileName = fileName + ".torrent";
            }

            request.setDescription("正在下载...");
            request.setTitle(fileName);
            request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
            request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

            DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
            if (dm != null) {
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });

        getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
            @Override
            public void handleOnBackPressed() {
                if (webView != null && webView.canGoBack()) {
                    webView.goBack();
                } else {
                    setEnabled(false);
                    getOnBackPressedDispatcher().onBackPressed();
                    setEnabled(true);
                }
            }
        });
    }
}
```
4.2无下拉刷新（适合内部滚动的影音库、自带刷新按钮的面板）
```
// 【【【 关键：复用到其他项目时改为对应包名 】】】
package com.xxsky.csv;

import android.app.AlertDialog;
import android.app.DownloadManager;
import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.graphics.Color;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.os.Environment;
import android.view.View;
import android.view.ViewGroup;
import android.view.Window;
import android.view.WindowManager;
import android.webkit.CookieManager;
import android.webkit.JavascriptInterface;
import android.webkit.URLUtil;
import android.webkit.WebResourceRequest;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.LinearLayout;
import android.widget.Toast;

import androidx.activity.OnBackPressedCallback;
import androidx.coordinatorlayout.widget.CoordinatorLayout;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;
import androidx.core.view.WindowInsetsControllerCompat;

import com.getcapacitor.BridgeActivity;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class MainActivity extends BridgeActivity {

    private WebView webView;
    private View navBarSpacer;
    private int lastTopInsetDp = 0;

    @SuppressWarnings("deprecation")
    private void setupTransparentStatusBar(Window window) {
        WindowCompat.setDecorFitsSystemWindows(window, false);
        window.clearFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN);
        window.clearFlags(WindowManager.LayoutParams.FLAG_TRANSLUCENT_STATUS);
        window.addFlags(WindowManager.LayoutParams.FLAG_DRAWS_SYSTEM_BAR_BACKGROUNDS);

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS;
            window.setAttributes(lp);
        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES;
            window.setAttributes(lp);
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            window.setStatusBarContrastEnforced(false);
            window.setNavigationBarContrastEnforced(false);
        }

        window.setStatusBarColor(Color.TRANSPARENT);
        WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
        ctrl.show(WindowInsetsCompat.Type.statusBars());
    }

    @SuppressWarnings("deprecation")
    private void applyLegacyBarColors(Window window, int navColor) {
        window.setStatusBarColor(Color.TRANSPARENT);
        window.setNavigationBarColor(navColor);
    }

    // 覆盖 Capacitor 内置 SystemBars / WebView 的 Insets 监听，阻止自动加顶边距和灰条
    private void overrideCapacitorInsetsListeners(Window window, ViewGroup bridgeParent) {
        View decor = window.getDecorView();
        decor.setPadding(0, 0, 0, 0);
        ViewCompat.setOnApplyWindowInsetsListener(decor, (v, insets) -> {
            if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                v.setPadding(0, 0, 0, 0);
            }
            return insets;
        });

        View content = findViewById(android.R.id.content);
        if (content != null) {
            content.setFitsSystemWindows(false);
            content.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(content, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (bridgeParent != null) {
            bridgeParent.setFitsSystemWindows(false);
            bridgeParent.setPadding(0, 0, 0, 0);
            if (bridgeParent instanceof CoordinatorLayout coordinatorLayout) {
                coordinatorLayout.setStatusBarBackground(null);
            }
            ViewCompat.setOnApplyWindowInsetsListener(bridgeParent, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (this.webView != null) {
            this.webView.setFitsSystemWindows(false);
            this.webView.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(this.webView, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                ViewGroup.LayoutParams lp = v.getLayoutParams();
                if (lp instanceof ViewGroup.MarginLayoutParams mlp) {
                    if (mlp.leftMargin != 0 || mlp.topMargin != 0 || mlp.rightMargin != 0 || mlp.bottomMargin != 0) {
                        mlp.setMargins(0, 0, 0, 0);
                        v.setLayoutParams(mlp);
                    }
                }
                return ViewCompat.onApplyWindowInsets(v, insets);
            });
        }
    }

    private void injectSafeAreaTopCss() {
        if (this.webView != null && lastTopInsetDp > 0) {
            String js = "document.documentElement.style.setProperty('--safe-area-inset-top','" + lastTopInsetDp + "px');";
            this.webView.post(() -> {
                if (this.webView != null) {
                    this.webView.evaluateJavascript(js, null);
                }
            });
        }
    }

    // 根据网页实际背景色自动同步底部导航栏颜色与系统栏图标深浅
    private void applySystemBarColor(final String hex, final boolean isDark) {
        runOnUiThread(() -> {
            try {
                int barColor = Color.parseColor(hex);
                if (navBarSpacer != null) {
                    navBarSpacer.setBackgroundColor(barColor);
                }
                Window window = getWindow();
                window.getDecorView().setBackgroundColor(barColor);
                applyLegacyBarColors(window, barColor);
                WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
                ctrl.setAppearanceLightStatusBars(!isDark);
                ctrl.setAppearanceLightNavigationBars(!isDark);
            } catch (Exception ignored) {}
        });
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        Window window = getWindow();
        setupTransparentStatusBar(window);

        this.webView = this.bridge.getWebView();

        this.webView.addJavascriptInterface(new Object() {
            @SuppressWarnings("unused")
            @JavascriptInterface
            public void setBar(String hex, boolean isDark) {
                applySystemBarColor(hex, isDark);
            }
        }, "AndroidBar");

        // --- 容器结构：[顶到屏幕最上沿的 WebView] + [底部导航栏同色条] ---
        final ViewGroup parent = (ViewGroup) this.webView.getParent();
        if (parent != null) {
            parent.removeView(this.webView);

            LinearLayout rootLayout = new LinearLayout(this);
            rootLayout.setOrientation(LinearLayout.VERTICAL);

            rootLayout.addView(this.webView, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0, 1.0f));

            this.navBarSpacer = new View(this);
            this.navBarSpacer.setBackgroundColor(Color.parseColor("#101727"));
            rootLayout.addView(this.navBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            parent.addView(rootLayout, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            ViewCompat.setOnApplyWindowInsetsListener(rootLayout, (v, insets) -> {
                Insets sysBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
                Insets cutout = insets.getInsets(WindowInsetsCompat.Type.displayCutout());
                Insets ime = insets.getInsets(WindowInsetsCompat.Type.ime());

                int topPx = Math.max(sysBars.top, cutout.top);
                if (topPx > 0) {
                    lastTopInsetDp = Math.round(topPx / getResources().getDisplayMetrics().density);
                    injectSafeAreaTopCss();
                }

                int bottomH = Math.max(sysBars.bottom, ime.bottom);
                ViewGroup.LayoutParams botLp = navBarSpacer.getLayoutParams();
                if (botLp.height != bottomH) {
                    botLp.height = bottomH;
                    navBarSpacer.setLayoutParams(botLp);
                }

                return new WindowInsetsCompat.Builder(insets)
                        .setInsets(WindowInsetsCompat.Type.systemBars(), Insets.of(sysBars.left, topPx, sysBars.right, 0))
                        .setInsets(WindowInsetsCompat.Type.ime(), Insets.NONE)
                        .build();
            });
        }

        // 立即接管 + 延迟一帧再次接管，压过 Capacitor 异步挂载的 Insets 监听
        overrideCapacitorInsetsListeners(window, parent);
        window.getDecorView().post(() -> {
            setupTransparentStatusBar(window);
            overrideCapacitorInsetsListeners(window, parent);
            ViewCompat.requestApplyInsets(window.getDecorView());
        });

        // 冷启动默认底色（网页加载完成后会自动按网页实际颜色覆盖）
        applySystemBarColor("#101727", true);

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);
        webSettings.setUseWideViewPort(true);
        webSettings.setLoadWithOverviewMode(true);
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false);
        webSettings.setDomStorageEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                view.loadUrl(request.getUrl().toString());
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                injectSafeAreaTopCss();
                view.evaluateJavascript(
                        "(function() { " +
                                "var style = document.createElement('style');" +
                                "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                                "document.head.appendChild(style);" +
                                "document.oncontextmenu = null; " +
                                "window.oncontextmenu = null; " +
                                "document.onselectstart = null; " +
                                "var parseColor = function(str) {" +
                                "  if (!str) return null;" +
                                "  str = str.trim();" +
                                "  var h = str.match(/^#([0-9a-f]{3}|[0-9a-f]{6})$/i);" +
                                "  if (h) {" +
                                "    var x = h[1];" +
                                "    if (x.length === 3) x = x[0] + x[0] + x[1] + x[1] + x[2] + x[2];" +
                                "    return [parseInt(x.slice(0, 2), 16), parseInt(x.slice(2, 4), 16), parseInt(x.slice(4, 6), 16)];" +
                                "  }" +
                                "  var m = str.match(/^rgba?\\(\\s*([\\d.]+)\\s*,\\s*([\\d.]+)\\s*,\\s*([\\d.]+)(?:\\s*,\\s*([\\d.]+))?\\s*\\)/i);" +
                                "  if (m && !(m[4] !== undefined && parseFloat(m[4]) === 0)) {" +
                                "    return [Math.round(+m[1]), Math.round(+m[2]), Math.round(+m[3])];" +
                                "  }" +
                                "  return null;" +
                                "};" +
                                "var syncBar = function() {" +
                                "  var meta = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  var rgb = parseColor(meta && meta.content);" +
                                "  if (!rgb && document.body) rgb = parseColor(getComputedStyle(document.body).backgroundColor);" +
                                "  if (!rgb) rgb = parseColor(getComputedStyle(document.documentElement).backgroundColor);" +
                                "  if (!rgb) rgb = [255, 255, 255];" +
                                "  var hex = '#' + rgb.map(function(v) { return Math.max(0, Math.min(255, v)).toString(16).padStart(2, '0'); }).join('');" +
                                "  var isDark = (rgb[0] * 0.299 + rgb[1] * 0.587 + rgb[2] * 0.114) < 128;" +
                                "  if (window.AndroidBar) window.AndroidBar.setBar(hex, isDark);" +
                                "};" +
                                "syncBar();" +
                                "setTimeout(syncBar, 600);" +
                                "if (!window.__barObs) {" +
                                "  window.__barObs = new MutationObserver(syncBar);" +
                                "  window.__barObs.observe(document.documentElement, { attributes: true, attributeFilter: ['class', 'data-theme', 'style'] });" +
                                "  var mEl = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  if (mEl) window.__barObs.observe(mEl, { attributes: true, attributeFilter: ['content'] });" +
                                "}" +
                                "})()", null);
            }
        });

        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(v -> {
            WebView.HitTestResult result = ((WebView) v).getHitTestResult();
            int type = result.getType();
            if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("链接操作")
                            .setItems(new String[]{"复制链接地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Link", url));
                                        Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("图片操作")
                            .setItems(new String[]{"复制图片地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Image", url));
                                        Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            }
            return false;
        });

        this.webView.setDownloadListener((url, userAgent, contentDisposition, mimeType, contentLength) -> {
            DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
            String cookies = CookieManager.getInstance().getCookie(url);
            if (cookies != null) {
                request.addRequestHeader("cookie", cookies);
            }
            if (userAgent != null) {
                request.addRequestHeader("User-Agent", userAgent);
            }

            String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
            if (contentDisposition != null) {
                try {
                    Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    String enc = m1.find() ? m1.group(1) : (m2.find() ? m2.group(1) : null);
                    if (enc != null) {
                        fileName = Uri.decode(enc);
                    }
                } catch (Exception ignored) {}
            }

            fileName = fileName.replaceAll("^\\[.*?][.\\s_-]*", "");
            if (fileName.startsWith("download.php")) {
                fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
            } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                fileName = fileName + ".torrent";
            }

            request.setDescription("正在下载...");
            request.setTitle(fileName);
            request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
            request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

            DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
            if (dm != null) {
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });

        getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
            @Override
            public void handleOnBackPressed() {
                if (webView != null && webView.canGoBack()) {
                    webView.goBack();
                } else {
                    setEnabled(false);
                    getOnBackPressedDispatcher().onBackPressed();
                    setEnabled(true);
                }
            }
        });
    }
}
```
以后复用到其他网页项目时的 3 处配套提醒
* 第 1 行包名： 按新项目的 appId 修改 package com.xxsky.csv;。
* capacitor.config.json： 保留 android.adjustMarginsForEdgeToEdge: "disable" 和 plugins.SystemBars.insetsHandling: "disable"，只替换 appId、appName 和 server.url。
* 冷启动底色： 如果新封装的是白底网站，顺手把 styles.xml 里的 <color name="app_dark_bg">#101727</color> 和 MainActivity.java 里的两处 #101727 改成 #FFFFFF（冷启动 applySystemBarColor("#FFFFFF", false)），防止打开瞬间闪黑。

4.3（无下拉刷新）：保留状态栏，菜单紧贴正下方不重叠
```
// 【【【 关键：复用到其他项目时改为对应包名 】】】
package com.xxsky.l9w;

import android.app.AlertDialog;
import android.app.DownloadManager;
import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.graphics.Color;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.os.Environment;
import android.view.View;
import android.view.ViewGroup;
import android.view.Window;
import android.view.WindowManager;
import android.webkit.CookieManager;
import android.webkit.JavascriptInterface;
import android.webkit.URLUtil;
import android.webkit.WebResourceRequest;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.LinearLayout;
import android.widget.Toast;

import androidx.activity.OnBackPressedCallback;
import androidx.coordinatorlayout.widget.CoordinatorLayout;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;
import androidx.core.view.WindowInsetsControllerCompat;

import com.getcapacitor.BridgeActivity;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class MainActivity extends BridgeActivity {

    private WebView webView;
    private View statusBarSpacer;
    private View navBarSpacer;

    @SuppressWarnings("deprecation")
    private void setupTransparentStatusBar(Window window) {
        WindowCompat.setDecorFitsSystemWindows(window, false);
        window.clearFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN);
        window.clearFlags(WindowManager.LayoutParams.FLAG_TRANSLUCENT_STATUS);
        window.addFlags(WindowManager.LayoutParams.FLAG_DRAWS_SYSTEM_BAR_BACKGROUNDS);

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS;
            window.setAttributes(lp);
        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES;
            window.setAttributes(lp);
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            window.setStatusBarContrastEnforced(false);
            window.setNavigationBarContrastEnforced(false);
        }

        window.setStatusBarColor(Color.TRANSPARENT);
        WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
        ctrl.show(WindowInsetsCompat.Type.statusBars());
    }

    @SuppressWarnings("deprecation")
    private void applyLegacyBarColors(Window window, int navColor) {
        window.setStatusBarColor(Color.TRANSPARENT);
        window.setNavigationBarColor(navColor);
    }

    // 覆盖 Capacitor 内置 SystemBars / WebView 的 Insets 监听，防止系统叠加灰条或双倍边距
    private void overrideCapacitorInsetsListeners(Window window, ViewGroup bridgeParent) {
        View decor = window.getDecorView();
        decor.setPadding(0, 0, 0, 0);
        ViewCompat.setOnApplyWindowInsetsListener(decor, (v, insets) -> {
            if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                v.setPadding(0, 0, 0, 0);
            }
            return insets;
        });

        View content = findViewById(android.R.id.content);
        if (content != null) {
            content.setFitsSystemWindows(false);
            content.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(content, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (bridgeParent != null) {
            bridgeParent.setFitsSystemWindows(false);
            bridgeParent.setPadding(0, 0, 0, 0);
            if (bridgeParent instanceof CoordinatorLayout coordinatorLayout) {
                coordinatorLayout.setStatusBarBackground(null);
            }
            ViewCompat.setOnApplyWindowInsetsListener(bridgeParent, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (this.webView != null) {
            this.webView.setFitsSystemWindows(false);
            this.webView.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(this.webView, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                ViewGroup.LayoutParams lp = v.getLayoutParams();
                if (lp instanceof ViewGroup.MarginLayoutParams mlp) {
                    if (mlp.leftMargin != 0 || mlp.topMargin != 0 || mlp.rightMargin != 0 || mlp.bottomMargin != 0) {
                        mlp.setMargins(0, 0, 0, 0);
                        v.setLayoutParams(mlp);
                    }
                }
                return ViewCompat.onApplyWindowInsets(v, insets);
            });
        }
    }

    // 同步顶部同色条、底部导航条颜色与系统栏图标深浅
    private void applySystemBarColor(final String hex, final boolean isDark) {
        runOnUiThread(() -> {
            try {
                int barColor = Color.parseColor(hex);
                if (statusBarSpacer != null) {
                    statusBarSpacer.setBackgroundColor(barColor);
                }
                if (navBarSpacer != null) {
                    navBarSpacer.setBackgroundColor(barColor);
                }
                Window window = getWindow();
                window.getDecorView().setBackgroundColor(barColor);
                applyLegacyBarColors(window, barColor);
                WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
                ctrl.setAppearanceLightStatusBars(!isDark);
                ctrl.setAppearanceLightNavigationBars(!isDark);
            } catch (Exception ignored) {}
        });
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        Window window = getWindow();
        setupTransparentStatusBar(window);

        this.webView = this.bridge.getWebView();

        this.webView.addJavascriptInterface(new Object() {
            @SuppressWarnings("unused")
            @JavascriptInterface
            public void setBar(String hex, boolean isDark) {
                applySystemBarColor(hex, isDark);
            }
        }, "AndroidBar");

        // --- 容器结构：[顶部状态栏同色条] + [WebView] + [底部导航栏同色条] ---
        final ViewGroup parent = (ViewGroup) this.webView.getParent();
        if (parent != null) {
            parent.removeView(this.webView);

            LinearLayout rootLayout = new LinearLayout(this);
            rootLayout.setOrientation(LinearLayout.VERTICAL);

            this.statusBarSpacer = new View(this);
            this.statusBarSpacer.setBackgroundColor(Color.parseColor("#101727"));
            rootLayout.addView(this.statusBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            rootLayout.addView(this.webView, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0, 1.0f));

            this.navBarSpacer = new View(this);
            this.navBarSpacer.setBackgroundColor(Color.parseColor("#101727"));
            rootLayout.addView(this.navBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            parent.addView(rootLayout, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            // 顶部严格等于状态栏/挖孔高度，底部避让手势条与软键盘，并消费 Insets 防止网页双倍留白
            ViewCompat.setOnApplyWindowInsetsListener(rootLayout, (v, insets) -> {
                Insets sysBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
                Insets cutout = insets.getInsets(WindowInsetsCompat.Type.displayCutout());
                Insets ime = insets.getInsets(WindowInsetsCompat.Type.ime());

                int topH = Math.max(sysBars.top, cutout.top);
                ViewGroup.LayoutParams topLp = statusBarSpacer.getLayoutParams();
                if (topLp.height != topH) {
                    topLp.height = topH;
                    statusBarSpacer.setLayoutParams(topLp);
                }

                int bottomH = Math.max(sysBars.bottom, ime.bottom);
                ViewGroup.LayoutParams botLp = navBarSpacer.getLayoutParams();
                if (botLp.height != bottomH) {
                    botLp.height = bottomH;
                    navBarSpacer.setLayoutParams(botLp);
                }
                return WindowInsetsCompat.CONSUMED;
            });
        }

        // 立即接管 + 延迟一帧再次接管，压过 Capacitor 异步挂载的 Insets 监听
        overrideCapacitorInsetsListeners(window, parent);
        window.getDecorView().post(() -> {
            setupTransparentStatusBar(window);
            overrideCapacitorInsetsListeners(window, parent);
            ViewCompat.requestApplyInsets(window.getDecorView());
        });

        applySystemBarColor("#101727", true);

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);
        webSettings.setUseWideViewPort(true);
        webSettings.setLoadWithOverviewMode(true);
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false);
        webSettings.setDomStorageEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                view.loadUrl(request.getUrl().toString());
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                view.evaluateJavascript(
                        "(function() { " +
                                "var style = document.createElement('style');" +
                                "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                                "document.head.appendChild(style);" +
                                "document.oncontextmenu = null; " +
                                "window.oncontextmenu = null; " +
                                "document.onselectstart = null; " +
                                "var parseColor = function(str) {" +
                                "  if (!str) return null;" +
                                "  str = str.trim();" +
                                "  var h = str.match(/^#([0-9a-f]{3}|[0-9a-f]{6})$/i);" +
                                "  if (h) {" +
                                "    var x = h[1];" +
                                "    if (x.length === 3) x = x[0] + x[0] + x[1] + x[1] + x[2] + x[2];" +
                                "    return [parseInt(x.slice(0, 2), 16), parseInt(x.slice(2, 4), 16), parseInt(x.slice(4, 6), 16)];" +
                                "  }" +
                                "  var m = str.match(/^rgba?\\(\\s*([\\d.]+)\\s*,\\s*([\\d.]+)\\s*,\\s*([\\d.]+)(?:\\s*,\\s*([\\d.]+))?\\s*\\)/i);" +
                                "  if (m && !(m[4] !== undefined && parseFloat(m[4]) === 0)) {" +
                                "    return [Math.round(+m[1]), Math.round(+m[2]), Math.round(+m[3])];" +
                                "  }" +
                                "  return null;" +
                                "};" +
                                "var syncBar = function() {" +
                                "  var meta = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  var rgb = parseColor(meta && meta.content);" +
                                "  if (!rgb && document.body) rgb = parseColor(getComputedStyle(document.body).backgroundColor);" +
                                "  if (!rgb) rgb = parseColor(getComputedStyle(document.documentElement).backgroundColor);" +
                                "  if (!rgb) rgb = [255, 255, 255];" +
                                "  var hex = '#' + rgb.map(function(v) { return Math.max(0, Math.min(255, v)).toString(16).padStart(2, '0'); }).join('');" +
                                "  var isDark = (rgb[0] * 0.299 + rgb[1] * 0.587 + rgb[2] * 0.114) < 128;" +
                                "  if (window.AndroidBar) window.AndroidBar.setBar(hex, isDark);" +
                                "};" +
                                "syncBar();" +
                                "setTimeout(syncBar, 600);" +
                                "if (!window.__barObs) {" +
                                "  window.__barObs = new MutationObserver(syncBar);" +
                                "  window.__barObs.observe(document.documentElement, { attributes: true, attributeFilter: ['class', 'data-theme', 'style'] });" +
                                "  var mEl = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  if (mEl) window.__barObs.observe(mEl, { attributes: true, attributeFilter: ['content'] });" +
                                "}" +
                                "})()", null);
            }
        });

        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(v -> {
            WebView.HitTestResult result = ((WebView) v).getHitTestResult();
            int type = result.getType();
            if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("链接操作")
                            .setItems(new String[]{"复制链接地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Link", url));
                                        Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("图片操作")
                            .setItems(new String[]{"复制图片地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Image", url));
                                        Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            }
            return false;
        });

        this.webView.setDownloadListener((url, userAgent, contentDisposition, mimeType, contentLength) -> {
            DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
            String cookies = CookieManager.getInstance().getCookie(url);
            if (cookies != null) {
                request.addRequestHeader("cookie", cookies);
            }
            if (userAgent != null) {
                request.addRequestHeader("User-Agent", userAgent);
            }

            String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
            if (contentDisposition != null) {
                try {
                    Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    String enc = m1.find() ? m1.group(1) : (m2.find() ? m2.group(1) : null);
                    if (enc != null) {
                        fileName = Uri.decode(enc);
                    }
                } catch (Exception ignored) {}
            }

            fileName = fileName.replaceAll("^\\[.*?][.\\s_-]*", "");
            if (fileName.startsWith("download.php")) {
                fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
            } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                fileName = fileName + ".torrent";
            }

            request.setDescription("正在下载...");
            request.setTitle(fileName);
            request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
            request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

            DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
            if (dm != null) {
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });

        getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
            @Override
            public void handleOnBackPressed() {
                if (webView != null && webView.canGoBack()) {
                    webView.goBack();
                } else {
                    setEnabled(false);
                    getOnBackPressedDispatcher().onBackPressed();
                    setEnabled(true);
                }
            }
        });
    }
}
```
4.4（无下拉刷新）：隐藏系统状态栏，菜单顶到最上沿可点击
```
// 【【【 关键：复用到其他项目时改为对应包名 】】】
package com.xxsky.l9w;

import android.app.AlertDialog;
import android.app.DownloadManager;
import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.graphics.Color;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.os.Environment;
import android.view.View;
import android.view.ViewGroup;
import android.view.Window;
import android.view.WindowManager;
import android.webkit.CookieManager;
import android.webkit.JavascriptInterface;
import android.webkit.URLUtil;
import android.webkit.WebResourceRequest;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.LinearLayout;
import android.widget.Toast;

import androidx.activity.OnBackPressedCallback;
import androidx.coordinatorlayout.widget.CoordinatorLayout;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;
import androidx.core.view.WindowInsetsControllerCompat;

import com.getcapacitor.BridgeActivity;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class MainActivity extends BridgeActivity {

    private WebView webView;
    private View navBarSpacer;

    @SuppressWarnings("deprecation")
    private void setupHiddenStatusBar(Window window) {
        WindowCompat.setDecorFitsSystemWindows(window, false);
        window.clearFlags(WindowManager.LayoutParams.FLAG_TRANSLUCENT_STATUS);
        window.addFlags(WindowManager.LayoutParams.FLAG_DRAWS_SYSTEM_BAR_BACKGROUNDS);

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS;
            window.setAttributes(lp);
        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES;
            window.setAttributes(lp);
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            window.setStatusBarContrastEnforced(false);
            window.setNavigationBarContrastEnforced(false);
        }

        window.setStatusBarColor(Color.TRANSPARENT);
        WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
        ctrl.setSystemBarsBehavior(WindowInsetsControllerCompat.BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE);
        ctrl.hide(WindowInsetsCompat.Type.statusBars());
    }

    @Override
    public void onWindowFocusChanged(boolean hasFocus) {
        super.onWindowFocusChanged(hasFocus);
        if (hasFocus) {
            setupHiddenStatusBar(getWindow());
        }
    }

    @SuppressWarnings("deprecation")
    private void applyLegacyBarColors(Window window, int navColor) {
        window.setStatusBarColor(Color.TRANSPARENT);
        window.setNavigationBarColor(navColor);
    }

    // 覆盖 Capacitor 内置 SystemBars / WebView 的 Insets 监听，防止系统叠加灰条或顶边距
    private void overrideCapacitorInsetsListeners(Window window, ViewGroup bridgeParent) {
        View decor = window.getDecorView();
        decor.setPadding(0, 0, 0, 0);
        ViewCompat.setOnApplyWindowInsetsListener(decor, (v, insets) -> {
            if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                v.setPadding(0, 0, 0, 0);
            }
            return insets;
        });

        View content = findViewById(android.R.id.content);
        if (content != null) {
            content.setFitsSystemWindows(false);
            content.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(content, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (bridgeParent != null) {
            bridgeParent.setFitsSystemWindows(false);
            bridgeParent.setPadding(0, 0, 0, 0);
            if (bridgeParent instanceof CoordinatorLayout coordinatorLayout) {
                coordinatorLayout.setStatusBarBackground(null);
            }
            ViewCompat.setOnApplyWindowInsetsListener(bridgeParent, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (this.webView != null) {
            this.webView.setFitsSystemWindows(false);
            this.webView.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(this.webView, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                ViewGroup.LayoutParams lp = v.getLayoutParams();
                if (lp instanceof ViewGroup.MarginLayoutParams mlp) {
                    if (mlp.leftMargin != 0 || mlp.topMargin != 0 || mlp.rightMargin != 0 || mlp.bottomMargin != 0) {
                        mlp.setMargins(0, 0, 0, 0);
                        v.setLayoutParams(mlp);
                    }
                }
                return ViewCompat.onApplyWindowInsets(v, insets);
            });
        }
    }

    private void applySystemBarColor(final String hex, final boolean isDark) {
        runOnUiThread(() -> {
            try {
                int barColor = Color.parseColor(hex);
                if (navBarSpacer != null) {
                    navBarSpacer.setBackgroundColor(barColor);
                }
                Window window = getWindow();
                window.getDecorView().setBackgroundColor(barColor);
                applyLegacyBarColors(window, barColor);
                WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
                ctrl.setAppearanceLightStatusBars(!isDark);
                ctrl.setAppearanceLightNavigationBars(!isDark);
            } catch (Exception ignored) {}
        });
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        Window window = getWindow();
        setupHiddenStatusBar(window);

        this.webView = this.bridge.getWebView();

        this.webView.addJavascriptInterface(new Object() {
            @SuppressWarnings("unused")
            @JavascriptInterface
            public void setBar(String hex, boolean isDark) {
                applySystemBarColor(hex, isDark);
            }
        }, "AndroidBar");

        // --- 容器结构：[直接顶到 y=0 的 WebView] + [底部导航栏同色条] ---
        final ViewGroup parent = (ViewGroup) this.webView.getParent();
        if (parent != null) {
            parent.removeView(this.webView);

            LinearLayout rootLayout = new LinearLayout(this);
            rootLayout.setOrientation(LinearLayout.VERTICAL);

            rootLayout.addView(this.webView, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0, 1.0f));

            this.navBarSpacer = new View(this);
            this.navBarSpacer.setBackgroundColor(Color.parseColor("#101727"));
            rootLayout.addView(this.navBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            parent.addView(rootLayout, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            // 顶部零占位；底部保留手势条与软键盘避让
            ViewCompat.setOnApplyWindowInsetsListener(rootLayout, (v, insets) -> {
                Insets sysBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
                Insets ime = insets.getInsets(WindowInsetsCompat.Type.ime());

                int bottomH = Math.max(sysBars.bottom, ime.bottom);
                ViewGroup.LayoutParams botLp = navBarSpacer.getLayoutParams();
                if (botLp.height != bottomH) {
                    botLp.height = bottomH;
                    navBarSpacer.setLayoutParams(botLp);
                }
                return WindowInsetsCompat.CONSUMED;
            });
        }

        // 立即接管 + 延迟一帧再次接管，压过 Capacitor 异步挂载的 Insets 监听
        overrideCapacitorInsetsListeners(window, parent);
        window.getDecorView().post(() -> {
            setupHiddenStatusBar(window);
            overrideCapacitorInsetsListeners(window, parent);
            ViewCompat.requestApplyInsets(window.getDecorView());
        });

        applySystemBarColor("#101727", true);

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);
        webSettings.setUseWideViewPort(true);
        webSettings.setLoadWithOverviewMode(true);
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false);
        webSettings.setDomStorageEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                view.loadUrl(request.getUrl().toString());
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                view.evaluateJavascript(
                        "(function() { " +
                                "var style = document.createElement('style');" +
                                "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                                "document.head.appendChild(style);" +
                                "document.oncontextmenu = null; " +
                                "window.oncontextmenu = null; " +
                                "document.onselectstart = null; " +
                                "var parseColor = function(str) {" +
                                "  if (!str) return null;" +
                                "  str = str.trim();" +
                                "  var h = str.match(/^#([0-9a-f]{3}|[0-9a-f]{6})$/i);" +
                                "  if (h) {" +
                                "    var x = h[1];" +
                                "    if (x.length === 3) x = x[0] + x[0] + x[1] + x[1] + x[2] + x[2];" +
                                "    return [parseInt(x.slice(0, 2), 16), parseInt(x.slice(2, 4), 16), parseInt(x.slice(4, 6), 16)];" +
                                "  }" +
                                "  var m = str.match(/^rgba?\\(\\s*([\\d.]+)\\s*,\\s*([\\d.]+)\\s*,\\s*([\\d.]+)(?:\\s*,\\s*([\\d.]+))?\\s*\\)/i);" +
                                "  if (m && !(m[4] !== undefined && parseFloat(m[4]) === 0)) {" +
                                "    return [Math.round(+m[1]), Math.round(+m[2]), Math.round(+m[3])];" +
                                "  }" +
                                "  return null;" +
                                "};" +
                                "var syncBar = function() {" +
                                "  var meta = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  var rgb = parseColor(meta && meta.content);" +
                                "  if (!rgb && document.body) rgb = parseColor(getComputedStyle(document.body).backgroundColor);" +
                                "  if (!rgb) rgb = parseColor(getComputedStyle(document.documentElement).backgroundColor);" +
                                "  if (!rgb) rgb = [255, 255, 255];" +
                                "  var hex = '#' + rgb.map(function(v) { return Math.max(0, Math.min(255, v)).toString(16).padStart(2, '0'); }).join('');" +
                                "  var isDark = (rgb[0] * 0.299 + rgb[1] * 0.587 + rgb[2] * 0.114) < 128;" +
                                "  if (window.AndroidBar) window.AndroidBar.setBar(hex, isDark);" +
                                "};" +
                                "syncBar();" +
                                "setTimeout(syncBar, 600);" +
                                "if (!window.__barObs) {" +
                                "  window.__barObs = new MutationObserver(syncBar);" +
                                "  window.__barObs.observe(document.documentElement, { attributes: true, attributeFilter: ['class', 'data-theme', 'style'] });" +
                                "  var mEl = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  if (mEl) window.__barObs.observe(mEl, { attributes: true, attributeFilter: ['content'] });" +
                                "}" +
                                "})()", null);
            }
        });

        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(v -> {
            WebView.HitTestResult result = ((WebView) v).getHitTestResult();
            int type = result.getType();
            if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("链接操作")
                            .setItems(new String[]{"复制链接地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Link", url));
                                        Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("图片操作")
                            .setItems(new String[]{"复制图片地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Image", url));
                                        Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            }
            return false;
        });

        this.webView.setDownloadListener((url, userAgent, contentDisposition, mimeType, contentLength) -> {
            DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
            String cookies = CookieManager.getInstance().getCookie(url);
            if (cookies != null) {
                request.addRequestHeader("cookie", cookies);
            }
            if (userAgent != null) {
                request.addRequestHeader("User-Agent", userAgent);
            }

            String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
            if (contentDisposition != null) {
                try {
                    Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    String enc = m1.find() ? m1.group(1) : (m2.find() ? m2.group(1) : null);
                    if (enc != null) {
                        fileName = Uri.decode(enc);
                    }
                } catch (Exception ignored) {}
            }

            fileName = fileName.replaceAll("^\\[.*?][.\\s_-]*", "");
            if (fileName.startsWith("download.php")) {
                fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
            } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                fileName = fileName + ".torrent";
            }

            request.setDescription("正在下载...");
            request.setTitle(fileName);
            request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
            request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

            DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
            if (dm != null) {
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });

        getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
            @Override
            public void handleOnBackPressed() {
                if (webView != null && webView.canGoBack()) {
                    webView.goBack();
                } else {
                    setEnabled(false);
                    getOnBackPressedDispatcher().onBackPressed();
                    setEnabled(true);
                }
            }
        });
    }
}
```
4.5保留状态栏，菜单紧贴正下方不重叠带下拉刷新
```
// 【【【 关键：请改成你当前 PT 项目的包名（与 capacitor.config.json 的 appId 一致） 】】】
package com.xxsky.csv;

import android.app.AlertDialog;
import android.app.DownloadManager;
import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.graphics.Color;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.os.Environment;
import android.view.View;
import android.view.ViewGroup;
import android.view.Window;
import android.view.WindowManager;
import android.webkit.CookieManager;
import android.webkit.JavascriptInterface;
import android.webkit.URLUtil;
import android.webkit.WebResourceRequest;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.LinearLayout;
import android.widget.Toast;

import androidx.activity.OnBackPressedCallback;
import androidx.coordinatorlayout.widget.CoordinatorLayout;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;
import androidx.core.view.WindowInsetsControllerCompat;
import androidx.swiperefreshlayout.widget.SwipeRefreshLayout;

import com.getcapacitor.BridgeActivity;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class MainActivity extends BridgeActivity {

    private WebView webView;
    private SwipeRefreshLayout swipeRefreshLayout;
    private View statusBarSpacer;
    private View navBarSpacer;

    @SuppressWarnings("deprecation")
    private void setupTransparentStatusBar(Window window) {
        WindowCompat.setDecorFitsSystemWindows(window, false);
        window.clearFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN);
        window.clearFlags(WindowManager.LayoutParams.FLAG_TRANSLUCENT_STATUS);
        window.addFlags(WindowManager.LayoutParams.FLAG_DRAWS_SYSTEM_BAR_BACKGROUNDS);

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS;
            window.setAttributes(lp);
        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES;
            window.setAttributes(lp);
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            window.setStatusBarContrastEnforced(false);
            window.setNavigationBarContrastEnforced(false);
        }

        window.setStatusBarColor(Color.TRANSPARENT);
        WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
        ctrl.show(WindowInsetsCompat.Type.statusBars());
    }

    @SuppressWarnings("deprecation")
    private void applyLegacyBarColors(Window window, int navColor) {
        window.setStatusBarColor(Color.TRANSPARENT);
        window.setNavigationBarColor(navColor);
    }

    // 覆盖 Capacitor 内置 SystemBars / WebView 的 Insets 监听，防止系统叠加灰条或双倍边距
    private void overrideCapacitorInsetsListeners(Window window, ViewGroup bridgeParent) {
        View decor = window.getDecorView();
        decor.setPadding(0, 0, 0, 0);
        ViewCompat.setOnApplyWindowInsetsListener(decor, (v, insets) -> {
            if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                v.setPadding(0, 0, 0, 0);
            }
            return insets;
        });

        View content = findViewById(android.R.id.content);
        if (content != null) {
            content.setFitsSystemWindows(false);
            content.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(content, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (bridgeParent != null) {
            bridgeParent.setFitsSystemWindows(false);
            bridgeParent.setPadding(0, 0, 0, 0);
            if (bridgeParent instanceof CoordinatorLayout coordinatorLayout) {
                coordinatorLayout.setStatusBarBackground(null);
            }
            ViewCompat.setOnApplyWindowInsetsListener(bridgeParent, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (this.webView != null) {
            this.webView.setFitsSystemWindows(false);
            this.webView.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(this.webView, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                ViewGroup.LayoutParams lp = v.getLayoutParams();
                if (lp instanceof ViewGroup.MarginLayoutParams mlp) {
                    if (mlp.leftMargin != 0 || mlp.topMargin != 0 || mlp.rightMargin != 0 || mlp.bottomMargin != 0) {
                        mlp.setMargins(0, 0, 0, 0);
                        v.setLayoutParams(mlp);
                    }
                }
                return ViewCompat.onApplyWindowInsets(v, insets);
            });
        }
    }

    // 同步顶部同色条、底部导航条颜色与系统栏图标深浅
    private void applySystemBarColor(final String hex, final boolean isDark) {
        runOnUiThread(() -> {
            try {
                int barColor = Color.parseColor(hex);
                if (statusBarSpacer != null) {
                    statusBarSpacer.setBackgroundColor(barColor);
                }
                if (navBarSpacer != null) {
                    navBarSpacer.setBackgroundColor(barColor);
                }
                Window window = getWindow();
                window.getDecorView().setBackgroundColor(barColor);
                applyLegacyBarColors(window, barColor);
                WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
                ctrl.setAppearanceLightStatusBars(!isDark);
                ctrl.setAppearanceLightNavigationBars(!isDark);
            } catch (Exception ignored) {}
        });
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        Window window = getWindow();
        setupTransparentStatusBar(window);

        this.webView = this.bridge.getWebView();

        this.webView.addJavascriptInterface(new Object() {
            @SuppressWarnings("unused")
            @JavascriptInterface
            public void setBar(String hex, boolean isDark) {
                applySystemBarColor(hex, isDark);
            }
        }, "AndroidBar");

        // --- 容器结构：[顶部状态栏同色条] + [下拉刷新 WebView] + [底部导航栏同色条] ---
        this.swipeRefreshLayout = new SwipeRefreshLayout(this);
        final ViewGroup parent = (ViewGroup) this.webView.getParent();
        if (parent != null) {
            parent.removeView(this.webView);

            this.swipeRefreshLayout.addView(this.webView, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            LinearLayout rootLayout = new LinearLayout(this);
            rootLayout.setOrientation(LinearLayout.VERTICAL);

            this.statusBarSpacer = new View(this);
            this.statusBarSpacer.setBackgroundColor(Color.parseColor("#101727"));
            rootLayout.addView(this.statusBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            rootLayout.addView(this.swipeRefreshLayout, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0, 1.0f));

            this.navBarSpacer = new View(this);
            this.navBarSpacer.setBackgroundColor(Color.parseColor("#101727"));
            rootLayout.addView(this.navBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            parent.addView(rootLayout, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            // 顶部严格等于状态栏/挖孔高度，底部避让手势条与软键盘，并消费 Insets 防止网页双倍留白
            ViewCompat.setOnApplyWindowInsetsListener(rootLayout, (v, insets) -> {
                Insets sysBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
                Insets cutout = insets.getInsets(WindowInsetsCompat.Type.displayCutout());
                Insets ime = insets.getInsets(WindowInsetsCompat.Type.ime());

                int topH = Math.max(sysBars.top, cutout.top);
                ViewGroup.LayoutParams topLp = statusBarSpacer.getLayoutParams();
                if (topLp.height != topH) {
                    topLp.height = topH;
                    statusBarSpacer.setLayoutParams(topLp);
                }

                int bottomH = Math.max(sysBars.bottom, ime.bottom);
                ViewGroup.LayoutParams botLp = navBarSpacer.getLayoutParams();
                if (botLp.height != bottomH) {
                    botLp.height = bottomH;
                    navBarSpacer.setLayoutParams(botLp);
                }
                return WindowInsetsCompat.CONSUMED;
            });
        }

        // 立即接管 + 延迟一帧再次接管，压过 Capacitor 异步挂载的 Insets 监听
        overrideCapacitorInsetsListeners(window, parent);
        window.getDecorView().post(() -> {
            setupTransparentStatusBar(window);
            overrideCapacitorInsetsListeners(window, parent);
            ViewCompat.requestApplyInsets(window.getDecorView());
        });

        applySystemBarColor("#101727", true);

        this.swipeRefreshLayout.setOnRefreshListener(() -> webView.reload());

        this.webView.getViewTreeObserver().addOnScrollChangedListener(() -> {
            if (swipeRefreshLayout != null) {
                swipeRefreshLayout.setEnabled(webView.getScrollY() == 0);
            }
        });

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);
        webSettings.setUseWideViewPort(true);
        webSettings.setLoadWithOverviewMode(true);
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false);
        webSettings.setDomStorageEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                view.loadUrl(request.getUrl().toString());
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                if (swipeRefreshLayout != null) {
                    swipeRefreshLayout.setRefreshing(false);
                }
                view.evaluateJavascript(
                        "(function() { " +
                                "var style = document.createElement('style');" +
                                "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                                "document.head.appendChild(style);" +
                                "document.oncontextmenu = null; " +
                                "window.oncontextmenu = null; " +
                                "document.onselectstart = null; " +
                                "var parseColor = function(str) {" +
                                "  if (!str) return null;" +
                                "  str = str.trim();" +
                                "  var h = str.match(/^#([0-9a-f]{3}|[0-9a-f]{6})$/i);" +
                                "  if (h) {" +
                                "    var x = h[1];" +
                                "    if (x.length === 3) x = x[0] + x[0] + x[1] + x[1] + x[2] + x[2];" +
                                "    return [parseInt(x.slice(0, 2), 16), parseInt(x.slice(2, 4), 16), parseInt(x.slice(4, 6), 16)];" +
                                "  }" +
                                "  var m = str.match(/^rgba?\\(\\s*([\\d.]+)\\s*,\\s*([\\d.]+)\\s*,\\s*([\\d.]+)(?:\\s*,\\s*([\\d.]+))?\\s*\\)/i);" +
                                "  if (m && !(m[4] !== undefined && parseFloat(m[4]) === 0)) {" +
                                "    return [Math.round(+m[1]), Math.round(+m[2]), Math.round(+m[3])];" +
                                "  }" +
                                "  return null;" +
                                "};" +
                                "var syncBar = function() {" +
                                "  var meta = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  var rgb = parseColor(meta && meta.content);" +
                                "  if (!rgb && document.body) rgb = parseColor(getComputedStyle(document.body).backgroundColor);" +
                                "  if (!rgb) rgb = parseColor(getComputedStyle(document.documentElement).backgroundColor);" +
                                "  if (!rgb) rgb = [255, 255, 255];" +
                                "  var hex = '#' + rgb.map(function(v) { return Math.max(0, Math.min(255, v)).toString(16).padStart(2, '0'); }).join('');" +
                                "  var isDark = (rgb[0] * 0.299 + rgb[1] * 0.587 + rgb[2] * 0.114) < 128;" +
                                "  if (window.AndroidBar) window.AndroidBar.setBar(hex, isDark);" +
                                "};" +
                                "syncBar();" +
                                "setTimeout(syncBar, 600);" +
                                "if (!window.__barObs) {" +
                                "  window.__barObs = new MutationObserver(syncBar);" +
                                "  window.__barObs.observe(document.documentElement, { attributes: true, attributeFilter: ['class', 'data-theme', 'style'] });" +
                                "  var mEl = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  if (mEl) window.__barObs.observe(mEl, { attributes: true, attributeFilter: ['content'] });" +
                                "}" +
                                "})()", null);
            }
        });

        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(v -> {
            WebView.HitTestResult result = ((WebView) v).getHitTestResult();
            int type = result.getType();
            if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("链接操作")
                            .setItems(new String[]{"复制链接地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Link", url));
                                        Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("图片操作")
                            .setItems(new String[]{"复制图片地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Image", url));
                                        Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            }
            return false;
        });

        this.webView.setDownloadListener((url, userAgent, contentDisposition, mimeType, contentLength) -> {
            DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
            String cookies = CookieManager.getInstance().getCookie(url);
            if (cookies != null) {
                request.addRequestHeader("cookie", cookies);
            }
            if (userAgent != null) {
                request.addRequestHeader("User-Agent", userAgent);
            }

            String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
            if (contentDisposition != null) {
                try {
                    Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    String enc = m1.find() ? m1.group(1) : (m2.find() ? m2.group(1) : null);
                    if (enc != null) {
                        fileName = Uri.decode(enc);
                    }
                } catch (Exception ignored) {}
            }

            fileName = fileName.replaceAll("^\\[.*?][.\\s_-]*", "");
            if (fileName.startsWith("download.php")) {
                fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
            } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                fileName = fileName + ".torrent";
            }

            request.setDescription("正在下载...");
            request.setTitle(fileName);
            request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
            request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

            DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
            if (dm != null) {
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });

        getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
            @Override
            public void handleOnBackPressed() {
                if (webView != null && webView.canGoBack()) {
                    webView.goBack();
                } else {
                    setEnabled(false);
                    getOnBackPressedDispatcher().onBackPressed();
                    setEnabled(true);
                }
            }
        });
    }
}
```
4.6隐藏系统状态栏，菜单直接顶到最上沿可点击带下拉刷新
```
// 【【【 关键：请改成你当前 PT 项目的包名（与 capacitor.config.json 的 appId 一致） 】】】
package com.xxsky.csv;

import android.app.AlertDialog;
import android.app.DownloadManager;
import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.graphics.Color;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.os.Environment;
import android.view.View;
import android.view.ViewGroup;
import android.view.Window;
import android.view.WindowManager;
import android.webkit.CookieManager;
import android.webkit.JavascriptInterface;
import android.webkit.URLUtil;
import android.webkit.WebResourceRequest;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.LinearLayout;
import android.widget.Toast;

import androidx.activity.OnBackPressedCallback;
import androidx.coordinatorlayout.widget.CoordinatorLayout;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;
import androidx.core.view.WindowInsetsControllerCompat;
import androidx.swiperefreshlayout.widget.SwipeRefreshLayout;

import com.getcapacitor.BridgeActivity;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class MainActivity extends BridgeActivity {

    private WebView webView;
    private SwipeRefreshLayout swipeRefreshLayout;
    private View navBarSpacer;

    @SuppressWarnings("deprecation")
    private void setupHiddenStatusBar(Window window) {
        WindowCompat.setDecorFitsSystemWindows(window, false);
        window.clearFlags(WindowManager.LayoutParams.FLAG_TRANSLUCENT_STATUS);
        window.addFlags(WindowManager.LayoutParams.FLAG_DRAWS_SYSTEM_BAR_BACKGROUNDS);

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS;
            window.setAttributes(lp);
        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES;
            window.setAttributes(lp);
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            window.setStatusBarContrastEnforced(false);
            window.setNavigationBarContrastEnforced(false);
        }

        window.setStatusBarColor(Color.TRANSPARENT);
        WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
        ctrl.setSystemBarsBehavior(WindowInsetsControllerCompat.BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE);
        ctrl.hide(WindowInsetsCompat.Type.statusBars());
    }

    @Override
    public void onWindowFocusChanged(boolean hasFocus) {
        super.onWindowFocusChanged(hasFocus);
        if (hasFocus) {
            setupHiddenStatusBar(getWindow());
        }
    }

    @SuppressWarnings("deprecation")
    private void applyLegacyBarColors(Window window, int navColor) {
        window.setStatusBarColor(Color.TRANSPARENT);
        window.setNavigationBarColor(navColor);
    }

    // 覆盖 Capacitor 内置 SystemBars / WebView 的 Insets 监听，防止系统叠加灰条或顶边距
    private void overrideCapacitorInsetsListeners(Window window, ViewGroup bridgeParent) {
        View decor = window.getDecorView();
        decor.setPadding(0, 0, 0, 0);
        ViewCompat.setOnApplyWindowInsetsListener(decor, (v, insets) -> {
            if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                v.setPadding(0, 0, 0, 0);
            }
            return insets;
        });

        View content = findViewById(android.R.id.content);
        if (content != null) {
            content.setFitsSystemWindows(false);
            content.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(content, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (bridgeParent != null) {
            bridgeParent.setFitsSystemWindows(false);
            bridgeParent.setPadding(0, 0, 0, 0);
            if (bridgeParent instanceof CoordinatorLayout coordinatorLayout) {
                coordinatorLayout.setStatusBarBackground(null);
            }
            ViewCompat.setOnApplyWindowInsetsListener(bridgeParent, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                return insets;
            });
        }

        if (this.webView != null) {
            this.webView.setFitsSystemWindows(false);
            this.webView.setPadding(0, 0, 0, 0);
            ViewCompat.setOnApplyWindowInsetsListener(this.webView, (v, insets) -> {
                if (v.getPaddingLeft() != 0 || v.getPaddingTop() != 0 || v.getPaddingRight() != 0 || v.getPaddingBottom() != 0) {
                    v.setPadding(0, 0, 0, 0);
                }
                ViewGroup.LayoutParams lp = v.getLayoutParams();
                if (lp instanceof ViewGroup.MarginLayoutParams mlp) {
                    if (mlp.leftMargin != 0 || mlp.topMargin != 0 || mlp.rightMargin != 0 || mlp.bottomMargin != 0) {
                        mlp.setMargins(0, 0, 0, 0);
                        v.setLayoutParams(mlp);
                    }
                }
                return ViewCompat.onApplyWindowInsets(v, insets);
            });
        }
    }

    private void applySystemBarColor(final String hex, final boolean isDark) {
        runOnUiThread(() -> {
            try {
                int barColor = Color.parseColor(hex);
                if (navBarSpacer != null) {
                    navBarSpacer.setBackgroundColor(barColor);
                }
                Window window = getWindow();
                window.getDecorView().setBackgroundColor(barColor);
                applyLegacyBarColors(window, barColor);
                WindowInsetsControllerCompat ctrl = WindowCompat.getInsetsController(window, window.getDecorView());
                ctrl.setAppearanceLightStatusBars(!isDark);
                ctrl.setAppearanceLightNavigationBars(!isDark);
            } catch (Exception ignored) {}
        });
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        Window window = getWindow();
        setupHiddenStatusBar(window);

        this.webView = this.bridge.getWebView();

        this.webView.addJavascriptInterface(new Object() {
            @SuppressWarnings("unused")
            @JavascriptInterface
            public void setBar(String hex, boolean isDark) {
                applySystemBarColor(hex, isDark);
            }
        }, "AndroidBar");

        // --- 容器结构：[直接顶到 y=0 的下拉刷新 WebView] + [底部导航栏同色条] ---
        this.swipeRefreshLayout = new SwipeRefreshLayout(this);
        final ViewGroup parent = (ViewGroup) this.webView.getParent();
        if (parent != null) {
            parent.removeView(this.webView);

            this.swipeRefreshLayout.addView(this.webView, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            LinearLayout rootLayout = new LinearLayout(this);
            rootLayout.setOrientation(LinearLayout.VERTICAL);

            rootLayout.addView(this.swipeRefreshLayout, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0, 1.0f));

            this.navBarSpacer = new View(this);
            this.navBarSpacer.setBackgroundColor(Color.parseColor("#101727"));
            rootLayout.addView(this.navBarSpacer, new LinearLayout.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT, 0));

            parent.addView(rootLayout, new ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.MATCH_PARENT));

            // 顶部零占位；底部保留手势条与软键盘避让
            ViewCompat.setOnApplyWindowInsetsListener(rootLayout, (v, insets) -> {
                Insets sysBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
                Insets ime = insets.getInsets(WindowInsetsCompat.Type.ime());

                int bottomH = Math.max(sysBars.bottom, ime.bottom);
                ViewGroup.LayoutParams botLp = navBarSpacer.getLayoutParams();
                if (botLp.height != bottomH) {
                    botLp.height = bottomH;
                    navBarSpacer.setLayoutParams(botLp);
                }
                return WindowInsetsCompat.CONSUMED;
            });
        }

        // 立即接管 + 延迟一帧再次接管，压过 Capacitor 异步挂载的 Insets 监听
        overrideCapacitorInsetsListeners(window, parent);
        window.getDecorView().post(() -> {
            setupHiddenStatusBar(window);
            overrideCapacitorInsetsListeners(window, parent);
            ViewCompat.requestApplyInsets(window.getDecorView());
        });

        applySystemBarColor("#101727", true);

        this.swipeRefreshLayout.setOnRefreshListener(() -> webView.reload());

        this.webView.getViewTreeObserver().addOnScrollChangedListener(() -> {
            if (swipeRefreshLayout != null) {
                swipeRefreshLayout.setEnabled(webView.getScrollY() == 0);
            }
        });

        WebSettings webSettings = this.webView.getSettings();
        webSettings.setJavaScriptCanOpenWindowsAutomatically(true);
        webSettings.setUseWideViewPort(true);
        webSettings.setLoadWithOverviewMode(true);
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false);
        webSettings.setDomStorageEnabled(true);
        webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);

        this.webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                view.loadUrl(request.getUrl().toString());
                return true;
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                if (swipeRefreshLayout != null) {
                    swipeRefreshLayout.setRefreshing(false);
                }
                view.evaluateJavascript(
                        "(function() { " +
                                "var style = document.createElement('style');" +
                                "style.innerHTML = '* { -webkit-user-select: text !important; user-select: text !important; -webkit-touch-callout: default !important; }';" +
                                "document.head.appendChild(style);" +
                                "document.oncontextmenu = null; " +
                                "window.oncontextmenu = null; " +
                                "document.onselectstart = null; " +
                                "var parseColor = function(str) {" +
                                "  if (!str) return null;" +
                                "  str = str.trim();" +
                                "  var h = str.match(/^#([0-9a-f]{3}|[0-9a-f]{6})$/i);" +
                                "  if (h) {" +
                                "    var x = h[1];" +
                                "    if (x.length === 3) x = x[0] + x[0] + x[1] + x[1] + x[2] + x[2];" +
                                "    return [parseInt(x.slice(0, 2), 16), parseInt(x.slice(2, 4), 16), parseInt(x.slice(4, 6), 16)];" +
                                "  }" +
                                "  var m = str.match(/^rgba?\\(\\s*([\\d.]+)\\s*,\\s*([\\d.]+)\\s*,\\s*([\\d.]+)(?:\\s*,\\s*([\\d.]+))?\\s*\\)/i);" +
                                "  if (m && !(m[4] !== undefined && parseFloat(m[4]) === 0)) {" +
                                "    return [Math.round(+m[1]), Math.round(+m[2]), Math.round(+m[3])];" +
                                "  }" +
                                "  return null;" +
                                "};" +
                                "var syncBar = function() {" +
                                "  var meta = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  var rgb = parseColor(meta && meta.content);" +
                                "  if (!rgb && document.body) rgb = parseColor(getComputedStyle(document.body).backgroundColor);" +
                                "  if (!rgb) rgb = parseColor(getComputedStyle(document.documentElement).backgroundColor);" +
                                "  if (!rgb) rgb = [255, 255, 255];" +
                                "  var hex = '#' + rgb.map(function(v) { return Math.max(0, Math.min(255, v)).toString(16).padStart(2, '0'); }).join('');" +
                                "  var isDark = (rgb[0] * 0.299 + rgb[1] * 0.587 + rgb[2] * 0.114) < 128;" +
                                "  if (window.AndroidBar) window.AndroidBar.setBar(hex, isDark);" +
                                "};" +
                                "syncBar();" +
                                "setTimeout(syncBar, 600);" +
                                "if (!window.__barObs) {" +
                                "  window.__barObs = new MutationObserver(syncBar);" +
                                "  window.__barObs.observe(document.documentElement, { attributes: true, attributeFilter: ['class', 'data-theme', 'style'] });" +
                                "  var mEl = document.querySelector('meta[name=\"theme-color\"]');" +
                                "  if (mEl) window.__barObs.observe(mEl, { attributes: true, attributeFilter: ['content'] });" +
                                "}" +
                                "})()", null);
            }
        });

        this.webView.setLongClickable(true);
        this.webView.setOnLongClickListener(v -> {
            WebView.HitTestResult result = ((WebView) v).getHitTestResult();
            int type = result.getType();
            if (type == WebView.HitTestResult.SRC_ANCHOR_TYPE || type == WebView.HitTestResult.SRC_IMAGE_ANCHOR_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("链接操作")
                            .setItems(new String[]{"复制链接地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Link", url));
                                        Toast.makeText(MainActivity.this, "✅ 链接已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            } else if (type == WebView.HitTestResult.IMAGE_TYPE) {
                final String url = result.getExtra();
                if (url != null) {
                    new AlertDialog.Builder(MainActivity.this)
                            .setTitle("图片操作")
                            .setItems(new String[]{"复制图片地址"}, (dialog, which) -> {
                                if (which == 0) {
                                    ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
                                    if (clipboard != null) {
                                        clipboard.setPrimaryClip(ClipData.newPlainText("Copied Image", url));
                                        Toast.makeText(MainActivity.this, "✅ 图片地址已复制", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            }).show();
                    return true;
                }
            }
            return false;
        });

        this.webView.setDownloadListener((url, userAgent, contentDisposition, mimeType, contentLength) -> {
            DownloadManager.Request request = new DownloadManager.Request(Uri.parse(url));
            String cookies = CookieManager.getInstance().getCookie(url);
            if (cookies != null) {
                request.addRequestHeader("cookie", cookies);
            }
            if (userAgent != null) {
                request.addRequestHeader("User-Agent", userAgent);
            }

            String fileName = URLUtil.guessFileName(url, contentDisposition, mimeType);
            if (contentDisposition != null) {
                try {
                    Matcher m1 = Pattern.compile("filename\\*\\s*=\\s*UTF-8''([^;]+)", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    Matcher m2 = Pattern.compile("filename\\s*=\\s*\"?([^\";]+)\"?", Pattern.CASE_INSENSITIVE).matcher(contentDisposition);
                    String enc = m1.find() ? m1.group(1) : (m2.find() ? m2.group(1) : null);
                    if (enc != null) {
                        fileName = Uri.decode(enc);
                    }
                } catch (Exception ignored) {}
            }

            fileName = fileName.replaceAll("^\\[.*?][.\\s_-]*", "");
            if (fileName.startsWith("download.php")) {
                fileName = "PT_Torrent_" + System.currentTimeMillis() + ".torrent";
            } else if (!fileName.endsWith(".torrent") && mimeType != null && mimeType.contains("torrent")) {
                fileName = fileName + ".torrent";
            }

            request.setDescription("正在下载...");
            request.setTitle(fileName);
            request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
            request.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName);

            DownloadManager dm = (DownloadManager) getSystemService(DOWNLOAD_SERVICE);
            if (dm != null) {
                dm.enqueue(request);
                Toast.makeText(getApplicationContext(), "开始下载: " + fileName, Toast.LENGTH_SHORT).show();
            }
        });

        getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
            @Override
            public void handleOnBackPressed() {
                if (webView != null && webView.canGoBack()) {
                    webView.goBack();
                } else {
                    setEnabled(false);
                    getOnBackPressedDispatcher().onBackPressed();
                    setEnabled(true);
                }
            }
        });
    }
}
```