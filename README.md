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

## 5a. 源码：`server\src\repositories\database.repository.ts`

```diff
 import { readdir } from 'node:fs/promises';
 import { join } from 'node:path';
+import { pathToFileURL } from 'node:url';
 import { diff } from 'semver';
@@ createMigrator()
       provider: new FileMigrationProvider({
         fs: { readdir },
         path: { join },
-        import: (filePath) => import(filePath),
+        import: (filePath) => import(pathToFileURL(filePath).href),
         migrationFolder: join(import.meta.dirname, '..', 'schema/migrations'),
       }),
```

## 5b. 依赖修补：`@futo-org/backups-orchestrator-api` 迁移

**文件**（node_modules 内，注意会随重装丢失）：
`node_modules\.pnpm\@futo-org+backups-orchestra_<hash>\node_modules\@futo-org\backups-orchestrator-api\dist\repositories\database.repository.js`

```diff
 import { join } from 'node:path';
+import { pathToFileURL } from 'node:url';
@@ createMigrator()
                 path: { join },
+                import: (filePath) => import(pathToFileURL(filePath).href),
                 migrationFolder: join(import.meta.dirname, '..', 'schema/migrations'),
```
不打这个补丁服务仍能起，但每 30 秒刷 `FUTO Backups bootstrap` / `relation "futo_backups_jobs" does not exist` 错误日志。


## 6. 构建 server

```powershell
cd $PROJECT

# 0) 建议先补一次全量安装（确保所有 workspace 包依赖齐全）
corepack pnpm install --frozen-lockfile

# 1) 先构建 @immich/sdk
corepack pnpm --filter @immich/sdk build

# 2) 再构建 @immich/plugin-sdk（server 依赖它）
corepack pnpm --filter @immich/plugin-sdk build

# 3) 可选：构建核心插件包（不建也能跑，只是日志会有一条插件导入警告）
corepack pnpm --filter @immich/plugin-core build

# 4) 构建 server
cd server
corepack pnpm run build          # 即 nest build，产物在 server\dist
```


```
# 确认 5a 的补丁进了产物
Select-String -Path dist\repositories\database.repository.js -Pattern pathToFileURL
```

## 7. 构建 web 前端并部署到 `build\www`

```powershell
cd $PROJECT
corepack pnpm --filter @immich/sdk build
corepack pnpm --filter immich-web build

New-Item -ItemType Directory -Force -Path $PROJECT\build\www | Out-Null
robocopy web\build $PROJECT\build\www /MIR
```

## 8. 准备 geodata

### 6 个必需文件及其来源

| 文件 | 来源 |
|---|---|
| `cities500.txt` | `https://download.geonames.org/export/dump/cities500.zip` 解压 |
| `admin1CodesASCII.txt` | `https://download.geonames.org/export/dump/admin1CodesASCII.txt` |
| `admin2Codes.txt` | `https://download.geonames.org/export/dump/admin2Codes.txt` |
| `countryInfo.txt` | `https://download.geonames.org/export/dump/countryInfo.txt` |
| `ne_10m_admin_0_countries.geojson` | `https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_10m_admin_0_countries.geojson` |
| `geodata-date.txt` | 自己写：任意日期字符串，如 `2026-12-23` |

### 命令
```powershell
$GeoDir = "$PROJECT\build\geodata"
$DlDir  = "$PROJECT\cache\geodata"
New-Item -ItemType Directory -Force -Path $GeoDir, $DlDir | Out-Null

cd $DlDir
if (-not (Test-Path cities500.zip))        { curl.exe -sSL -o cities500.zip        "https://download.geonames.org/export/dump/cities500.zip" }
if (-not (Test-Path admin1CodesASCII.txt)) { curl.exe -sSL -o admin1CodesASCII.txt "https://download.geonames.org/export/dump/admin1CodesASCII.txt" }
if (-not (Test-Path admin2Codes.txt))      { curl.exe -sSL -o admin2Codes.txt      "https://download.geonames.org/export/dump/admin2Codes.txt" }
if (-not (Test-Path countryInfo.txt))      { curl.exe -sSL -o countryInfo.txt      "https://download.geonames.org/export/dump/countryInfo.txt" }
if (-not (Test-Path ne_10m_admin_0_countries.geojson)) {
    curl.exe -sSL -o ne_10m_admin_0_countries.geojson "https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_10m_admin_0_countries.geojson"
}

Expand-Archive -Path cities500.zip -DestinationPath "$DlDir\cities" -Force

Copy-Item "$DlDir\cities\cities500.txt" $GeoDir -Force
Copy-Item "$DlDir\admin1CodesASCII.txt","$DlDir\admin2Codes.txt","$DlDir\countryInfo.txt","$DlDir\ne_10m_admin_0_countries.geojson" $GeoDir -Force
Set-Content -Path "$GeoDir\geodata-date.txt" -Value "2026-12-23" -NoNewline

Get-ChildItem $GeoDir | Select-Object Name, Length
```

## 9. 启动

### 环境变量

| 变量 | 值 | 说明 |
|---|---|---|
| `PATH` | 前置 `$PROJECT\cache\libvips\vips-dev-8.19\bin` | **必需**，运行时要加载 DLL |
| `IMMICH_MEDIA_LOCATION` | `/immich/library` | 代码有 zod 校验要求以 `/` 开头；Windows 下 `/immich/library` 会解析到当前盘符的 `\immich\library`（即 `$PROJECT\library`） |
| `IMMICH_BUILD_DATA` | `$PROJECT/build` | 内含 `geodata\` 和 `www\` |
| `DB_*` / `REDIS_*` | 按实际环境 | 本指南不涉及 |


### 启动

```powershell
# ① 改成你项目真实根目录
$PROJECT = "D:\Documents\GitHub\immich-on-windows-native"

# ② 环境变量（仅当前会话有效）
$env:PATH                  = "$PROJECT\cache\libvips\vips-dev-8.19\bin;$env:PATH"
$env:DB_HOSTNAME           = "127.0.0.1"
$env:DB_PORT               = "5432"
$env:DB_USERNAME           = "postgres"
$env:DB_PASSWORD           = "<你的密码>"
$env:DB_DATABASE_NAME      = "immich"
$env:DB_VECTOR_EXTENSION   = "vectorchord"
$env:REDIS_HOSTNAME        = "127.0.0.1"
$env:REDIS_PORT            = "6379"
$env:IMMICH_MEDIA_LOCATION = "/immich/library"
$env:IMMICH_BUILD_DATA     = "$PROJECT/build"

# ③ 切目录 + 前台启动（Ctrl+C 停止）
Set-Location "$PROJECT\server"
node dist\main.js
```

---

## 10. 验证


日志关键行：`Immich Server is listening on http://[::1]:2283 [v4.0.1]` 和 `Immich Microservices is running`。首次访问按引导建管理员。

打开 http://127.0.0.1:2283/ 即可访问

---

## 后续：


### PostgreSQL 部分

PostgreSQL 扩展自编译部分（2 个）

https://github.com/1299172402/immich_postgresql

#### 1. 创建数据库与用户

以 postgres 超级用户登录 psql，执行：

```sql
CREATE DATABASE immich;
CREATE USER immich WITH PASSWORD '你的强密码';
GRANT ALL PRIVILEGES ON DATABASE immich TO immich;
```

#### 2. 授予超级用户权限

Immich 默认要求数据库用户拥有超级用户权限，并依赖 VectorChord 扩展（及其前置依赖 pgvector）。

```sql
ALTER USER immich WITH SUPERUSER;
```

> 此方式最简单，但会赋予该用户最高权限。官方自动化备份（`pg_dumpall`）等功能也依赖超级用户权限才能正常工作。

#### 3. 配置 `shared_preload_libraries`

编辑 `postgresql.conf`，找到 `shared_preload_libraries` 一行（可能被 `#` 注释）。

若该行不存在或被注释，在文件末尾添加：

```ini
shared_preload_libraries = 'vchord.dll'
```

修改配置后，**必须重启 PostgreSQL 服务**才能使 shared_preload_libraries 生效。

### ML 部分

#### 准备

```powershell
uv sync --extra cpu
```

#### 启动 ML 服务

```powershell
$PROJECT = "D:\Documents\GitHub\immich-on-windows-native"
$MlCache = "$PROJECT\cache\ml"   # 模型缓存目录（默认会放到 C:\Users\XXX\.cache\immich_ml）

$env:MACHINE_LEARNING_CACHE_FOLDER = $MlCache
$env:MACHINE_LEARNING_MODEL_TTL    = "0"        # 禁用空闲自动卸载（强烈建议，见坑 1）
$env:MACHINE_LEARNING_MODEL_ARENA  = "false"    # 与容器一致，节省内存
$env:HF_ENDPOINT                   = "https://hf-mirror.com"   # 可选：走国内镜像下载模型

Set-Location "$PROJECT\machine-learning"
uv run uvicorn immich_ml.main:app --host 127.0.0.1 --port 3003 --no-access-log
```

#### 启动 Server

在另一终端中运行 immich-server，并追加把 ML 地址指向本地：

```powershell
$env:IMMICH_MACHINE_LEARNING_URL = "127.0.0.1"

Set-Location "$PROJECT\server"
node dist\main.js
```

#### ML部分还会踩到的坑（AI总结）

1. **空闲 5 分钟进程自己没了**：`main.py:252` 的 `idle_shutdown_task` 用 `os.kill(os.getpid(), signal.SIGINT)`，Windows 上等于 `TerminateProcess`（直接硬杀，退出码 2）。不想莫名其妙挂掉就把 `MACHINE_LEARNING_MODEL_TTL=0`（默认 300 秒）。
2. **模型损坏自动清缓存会报错**：`models/base.py:113` 检查 `rmtree.avoids_symlink_attacks`，Windows 下为 `False` → `RuntimeError: Attempted to clear cache, but rmtree is not safe on this platform`。只有检测到模型文件损坏时才走到，遇到了再对付（临时把该检查去掉或手动删 `cache\ml\<model>`）。
3. **`prepare` 子进程找不到模块**：从别的目录启动 uvicorn（例如仓库根）会 `No module named immich_ml.sessions`。要不在 machine-learning 下启动。
4. **别用 `uv run python -m immich_ml`**：那条路是 gunicorn（__main__.py）。想保留这个入口的话，可以在 __main__.py 开头加 `if sys.platform == "win32": uvicorn.run("immich_ml.main:app", host=..., port=...)`，但直接用 uvicorn CLI 更省事。
5. 改完记得跟 README 里 5a/5b 那样把补丁记到 README 新增的「## ML 部分」一节；上游 CI 的 `mise //machine-learning:check`（`mypy --strict`）和 `lint`（ruff）如果还想在 Windows 上过，`fcntl = None`、条件类定义那两处可能需要 `# type: ignore` / `TYPE_CHECKING` 处理。

### 其他

把他们打包成最好一个 exe 文件 （Go?） 还有 redis 也要放进去

$env:PATH = "$PROJECT\cache\libvips\vips-dev-8.19\bin;$env:PATH" 这里最好不要放到 cache 中去
