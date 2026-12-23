# Immich Server on Windows Native

[Original Readme](./readme_i18n/README.md)

## What I Do in this repo?

## 没有1

## 2. 安装 JS 依赖

```powershell
$PROJECT = "D:\Documents\GitHub\immich-on-windows-native"
cd $PROJECT
corepack pnpm install --filter immich --frozen-lockfile        # server 依赖
corepack pnpm --filter @immich/native-core install --frozen-lockfile
corepack pnpm install --filter immich-web --frozen-lockfile     # web 依赖
```

出现这个警告不用管，因为代码中 exiftool-vendored.pl 和 exiftool-vendored.exe 都有，实际上装的是 exiftool-vendored.exe 
`
✗ 1 package wants os other than win32: exiftool-vendored.pl@13.69.0 (see "pnpm audit engines")
`

## 3. 编译 `@immich/native-core`（Rust 原生模块）


下载 libvips

https://github.com/libvips/build-win64-mxe/releases

这里下载的最新版本的

https://github.com/libvips/build-win64-mxe/releases/download/v8.19.0/vips-dev-x64-all-8.19.0.zip

解压 压缩包内的 lib/libgio-2.0.lib 到 当前目录下的 build/libvips-shim/gio-2.0.lib
解压 压缩包内的 lib/libglib-2.0.lib 到 当前目录下的 build/libvips-shim/glib-2.0.lib
解压 压缩包内的 lib/libgmodule-2.0.lib 到 当前目录下的 build/libvips-shim/gmodule-2.0.lib
解压 压缩包内的 lib/libgobject-2.0.lib 到 当前目录下的 build/libvips-shim/gobject-2.0.lib

```powershell
$CacheDir   = "$PROJECT\cache"
$LibvipsDir = "$CacheDir\libvips\vips-dev-8.19"
$ShimDir    = "$PROJECT\cache\libvips-shim"
$Zip        = "$CacheDir\vips-dev-x64-all-8.19.0.zip"
$Url        = "https://gh-proxy.org/https://github.com/libvips/build-win64-mxe/releases/download/v8.19.0/vips-dev-x64-all-8.19.0.zip"

New-Item -ItemType Directory -Force -Path $CacheDir, "$CacheDir\libvips", $ShimDir | Out-Null

# 下载（约 19 MB），已存在则跳过
if (-not (Test-Path $Zip)) { Invoke-WebRequest -Uri $Url -OutFile $Zip }

# 解压得到 cache\libvips\vips-dev-8.19\
if (-not (Test-Path "$LibvipsDir\bin\libvips-42.dll")) {
    Expand-Archive -Path $Zip -DestinationPath "$CacheDir\libvips" -Force
}

# 复制 4 个 lib 并去掉 lib 前缀
foreach ($n in 'glib-2.0','gobject-2.0','gio-2.0','gmodule-2.0') {
    Copy-Item "$LibvipsDir\lib\lib$n.lib" "$ShimDir\$n.lib" -Force
}

# 检查
Get-ChildItem $ShimDir | Select-Object Name, Length
Test-Path "$LibvipsDir\bin\libvips-42.dll"      # True
```

```powershell
$LibvipsDir = "$PROJECT\cache\libvips\vips-dev-8.19"
$ShimDir    = "$PROJECT\cache\libvips-shim"

# 1) cargo 与运行时都能找到 libvips
$env:Path = "$env:USERPROFILE\.cargo\bin;$LibvipsDir\bin;$env:Path"
$env:PKG_CONFIG_PATH = "$LibvipsDir\lib\pkgconfig"

# 2) 链接参数：库搜索路径 + 显式链接 glib 系列（路径要正斜杠）
$nativeLib  = ($LibvipsDir -replace '\\','/') + "/lib"
$nativeShim = ($ShimDir    -replace '\\','/')
$env:RUSTFLAGS = "-L native=$nativeLib -L native=$nativeShim -l dylib=glib-2.0 -l dylib=gobject-2.0 -l dylib=gio-2.0 -l dylib=gmodule-2.0"

# 3) 构建（产物在 native\crates\native_core_node\dist\）
cd $PROJECT
corepack pnpm --filter @immich/native-core build

# 4) 验证能加载（Path 里必须已包含 libvips\bin）
cd $PROJECT\server
node -e "import('@immich/native-core').then(m => console.log('native ok', m.vipsVersion()))"
# 期望：native ok 8.19.0
```

产物：
```
native\crates\native_core_node\dist\index.js
native\crates\native_core_node\dist\index.d.ts
native\crates\native_core_node\dist\native-core.win32-x64-msvc.node
```

## 4. 编译 `@immich/walkrs` 的 Windows 绑定

### 命令
```powershell
$CacheDir  = "$PROJECT\cache"
$WalkrsDir = "$CacheDir\walkrs"
New-Item -ItemType Directory -Force -Path $WalkrsDir | Out-Null

# 1) 下载指定 tag 的源码
if (-not (Test-Path "$WalkrsDir\walkrs-v0.0.17.tar.gz")) {
    Invoke-WebRequest -Uri "https://codeload.github.com/immich-app/walkrs/tar.gz/refs/tags/walkrs-v0.0.17" `
        -OutFile "$WalkrsDir\walkrs-v0.0.17.tar.gz"
}

# 2) 解压（得到 walkrs-walkrs-v0.0.17\）
if (-not (Test-Path "$WalkrsDir\walkrs-walkrs-v0.0.17\Cargo.toml")) {
    tar.exe -xzf "$WalkrsDir\walkrs-v0.0.17.tar.gz" -C $WalkrsDir
}

# 3) 编译（产物：target\release\walkrs.dll）
$env:Path = "$env:USERPROFILE\.cargo\bin;$env:Path"
cd "$WalkrsDir\walkrs-walkrs-v0.0.17"
cargo build --release

# 4) 改名 .node 放进 pnpm 包（文件名是包内 dist/index.js 写死的）
$Target = "$PROJECT\node_modules\.pnpm\@immich+walkrs@0.0.17\node_modules\@immich\walkrs\dist\walkrs.win32-x64-msvc.node"
Copy-Item ".\target\release\walkrs.dll" $Target -Force

# 5) 验证
cd $PROJECT\server
node -e "import('@immich/walkrs').then(m => console.log(Object.keys(m).join(',')))"
# 期望：Matcher,walk,walkOrdered
```

