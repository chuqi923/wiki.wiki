## nginxインストール

Webサイト https://nginx.org/

**インストール**

ダウンロード https://nginx.org/en/download.html

c:\nginx に展開
conf\nginx.conf を記述

### nginx.conf設定例
~~~
--- C:/nginx/conf/nginx.conf.orig	Fri Mar 25 05:36:45 2022
+++ C:/nginx/conf/nginx.conf	Tue Mar 29 14:19:55 2022
@@ -32,6 +32,19 @@
 
     #gzip  on;
 
+    proxy_buffering    off;
+    proxy_set_header   X-Real-IP $remote_addr;
+    proxy_set_header   X-Forwarded-Proto $scheme;
+    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
+    proxy_set_header   Host $http_host;
+    proxy_http_version 1.1;
+
+    proxy_read_timeout          10800;
+
+    client_max_body_size 100m;
+
+    large_client_header_buffers 4 32k;
+
     server {
         listen       80;
         server_name  localhost;
@@ -95,23 +108,25 @@
 
     # HTTPS server
     #
-    #server {
-    #    listen       443 ssl;
-    #    server_name  localhost;
+    server {
+        listen       443 ssl;
+        server_name  www.xxxxxx.jp;
 
-    #    ssl_certificate      cert.pem;
-    #    ssl_certificate_key  cert.key;
+        ssl_certificate      bundle.crt;
+        ssl_certificate_key  server.key;
 
-    #    ssl_session_cache    shared:SSL:1m;
-    #    ssl_session_timeout  5m;
+        ssl_session_cache    shared:SSL:1m;
+        ssl_session_timeout  5m;
 
-    #    ssl_ciphers  HIGH:!aNULL:!MD5;
-    #    ssl_prefer_server_ciphers  on;
+        ssl_ciphers  HIGH:!aNULL:!MD5;
+        ssl_prefer_server_ciphers  on;
 
-    #    location / {
-    #        root   html;
-    #        index  index.html index.htm;
-    #    }
-    #}
+        location / {
+            root   html;
+            index  index.html index.htm;
+        }
+        
+        include       proxy-xxx.conf;
+    }
 
 }
~~~
**例 proxy-xxx.conf**
~~~
# サーバー1
location  /test1 {
    proxy_pass         http://127.0.0.1:9010;
}

# サーバー2
location  /test2 {
    proxy_pass         http://127.0.0.1:9011;
}
~~~
※ アプリケーションの へのリバースプロキシとして定義する

## [WinSW](https://github.com/winsw/winsw)でサービス化

(nginxをサービス化して、windowsのサービスに登録するツール)

### nginxsvc.xml設定例
~~~
<service>
  <id>nginx</id>
  <name>nginx</name>
  <description>nginx reverse proxy server (powered by WinSW)</description>
  <executable>c:\nginx\nginx.exe</executable>
  <logpath>c:\nginx\logs\</logpath>
  <logmode>roll</logmode>
  <depend></depend>
  <startarguments></startarguments>
  <stoparguments>-s stop</stoparguments>
</service>
~~~

### ログのローテーション

rotateLogs.batをタスクスケジューラへ登録

~~~
@ECHO OFF
SETLOCAL
SET CURR_DIR=%~dp0
SET NGINX=%CURR_DIR%nginx.exe
SET LOG_DIR=%CURR_DIR%logs\
SET YMD=%date:~-10,4%-%date:~-5,2%-%date:~-2,2%
CD /D %CURR_DIR%
MOVE /Y %LOG_DIR%access.log %LOG_DIR%access%YMD%.log
MOVE /Y %LOG_DIR%error.log %LOG_DIR%error%YMD%.log

%NGINX% -s reopen

call :zip "%LOG_DIR%access%YMD%.log" "%LOG_DIR%access%YMD%.zip"
if %errorlevel% equ 0 DEL %LOG_DIR%access%YMD%.log
call :zip "%LOG_DIR%error%YMD%.log" "%LOG_DIR%error%YMD%.zip"
if %errorlevel% equ 0 DEL %LOG_DIR%error%YMD%.log

goto :eof
rem ------------------------------------------------------------------
:zip 
SET SRC=%~f1%
SET DST=%~f2%
powershell "Compress-Archive '%SRC%' '%DST%'"
~~~

**参考**

[Set up with nginx](https://www.playframework.com/documentation/2.6.x/HTTPServer#Set-up-with-nginx)

[nginx を Windows サービスとしてインストールする](http://cointoss.hatenablog.com/entry/2017/03/06/125442)

[Apacheからnginxへ移行する際に気になったことメモ](https://qiita.com/nayuneko/items/a3b326e2e9466e4117d6)
