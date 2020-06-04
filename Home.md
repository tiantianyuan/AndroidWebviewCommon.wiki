Welcome to the AndroidWebviewCommon wiki!
### 获取自定义的commonwebview对象
```xml
    <com.marcopolos.commonweblib.CommonWebView
        android:id="@+id/common_webview"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
```
```java
CommonWebView commonWebView = findViewById(R.id.common_webview);
```
### webview的初始化
```java
commonWebView.initCommonWebView();
```
###  webview的显示样式
1. TRADITIONAL：上面导航栏+下面tool
2. MODERN：只有上面导航栏
3. CONCISE：只有右上方关闭按钮
4. FULL_SCREEN：全屏模式

使用方法:
```java
commonWebView.setStyle(TRADITIONAL);
```
### 设置图标的颜色
```java 
commonWebView.setTintColor(Color.BLUE);
```
### 设置title的颜色
```java 
commonWebView.setTitleColor(Color.BLUE);
```
### 设置title标题
```java 
commonWebView.setTitleText("title");
```
### 设置加载的网页地址
```java 
commonWebView.loadUrl("http://192.168.2.234:8081/#/");
```
### webView拦截到URLScheme执行指定的方法
```java 
private Map<String, Callable> mUrlSchemeFucMap = new HashMap<>();

mUrlSchemeFucMap.clear();
        mUrlSchemeFucMap.put("otb", new Callable() {
            @Override
            public Object call() throws Exception {
                finish();
                return null;
            }
        });
```
### userAgent的设定
```java 
commonWebView.setUserAgent("Android");
```
### cookie的设定
 ```java
ArrayList<String> cookieList = new ArrayList<>();
        for (int i = 0; i < 5; i++) {
            cookieList.add("APP_ID=2");
        }
 commonWebView.synCookies(MainActivity.this, "https://www.baidu.com", cookieList);
```
### JS调用Android方法
```java
commonWebView.addJavascriptInterface(new JsInterface(this), "launcher");
```
### Android4.4以上调用JS方法
```java 
        commonWebView.evaluateJavascript("window.showAlert(\"弹窗\");", new ValueCallback<String>() {
            @Override
            public void onReceiveValue(String value) {
                Log.e("TAG", "--------->>" + value);
            }
        });
```