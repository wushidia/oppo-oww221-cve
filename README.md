# GhostLock OWW221 / A.291 ARM32 Edition

面向 **OPPO Watch 4 Pro（OWW221）** 的设备专用 GhostLock 移植版。
- 固件：`OWW221_11.A.291_2910_202610092015`
- Android 11 / API 30
- 内核：`5.4.210-perf-g2b07cefb1d91`
- 架构：ARMv7 32 位（`armeabi-v7a`）

## 实现原理

整体链路如下：

```text
Kotlin / Compose
    ↓ 解析并合并精确内核 HOCON profile
GLK1 v2 二进制配置
    ↓ Shizuku UserService（shell uid，Seccomp=0）
ARM32 libghostlock.so（独立可执行 ELF，不是 JNI）
    ↓ multicast_waiter + adjtime / PI-futex 竞争
W1 → W2 →（可选 W3）→ root child
    ↓ 调用 Manager 中的 libksud.so
KernelSU late-load → LKM → sucompat / Manager
```

### 1. 精确 profile 与 GLK1 v2

`app/src/main/assets/kernel_profiles/` 保存内核 release、结构偏移、路由和执行参数。A.291 使用独立配置，并通过 `index.conf` 精确匹配。

Kotlin 侧将内置配置、用户配置和执行调参合并为 GLK1 v2 字节流，再交给 native。A.291 的关键适配包括：

- ARM32 `multicast_waiter` 路由；
- 已验证的 adjtime waiter 位置 `waiter_off=116`；
- `mm_struct` 原始大小为 492 字节，profile 使用 512 字节 slab stride；
- ARM32 三引用 `init_cred` 布局和 120 字节 cred 校验下限。

### 2. 为什么 A.291 必须使用 Shizuku shell

完整 exploit/adjtime 路径不能直接在继承 Zygote seccomp filter 的 `untrusted_app` 上下文中运行。A.291 因此强制通过 Shizuku UserService 启动 native，使进程处于 shell 身份且 `Seccomp=0`。

**也许这台设备上43499还有其他方式能够不使用shell实现提权？但是我没兴趣搞了，有兴趣的可以接着研究。**

### 3. ARM32 W1 / W2 / W3

- **W1**：通过对齐的 `selinux_state` 基址实施受控写，关闭 SELinux enforcing，同时保留 initialized 状态。
- **W2**：利用 PI-futex 竞争完成凭据相关写，使目标进程获得 uid 0；A.291 使用静态 `init_cred`，不执行旧版 cred 复制编码。
- **W3**：在需要时清除目标 victim 的 seccomp 限制。

路由根据当前 CPU affinity 选择执行 CPU，不硬编码固定 CPU 对。成功取得 root 后，resident victim 会有意保留，不能把它当作普通残留进程强行清理。

### 4. KernelSU 交接

root child 扫描可用 Manager 的 `libksud.so`，通过 KernelSU `/data/adb/late-load.d` 阶段加载 ARM32 LKM 并完成 late-load。之后由 KernelSU 提供 supercall、sucompat 和 Manager 功能。

由于该方式为临时提权，并未解锁bootloader，因此重启后仍然需要重新执行 GhostLock 提权。

## 源码结构

```text
app/                 Android UI、profile、Shizuku、日志和 Manager 扫描
profile-core/        HOCON / GLK1 v2 数据模型与合并、导出逻辑
src/core/            ARM32 native 路由、竞争、写原语和 root handoff
tools/extract_rs/    boot.img / OTA / kallsyms 提取工具
```

## 编译

推荐使用 Linux 。

### 环境

- JDK 25（与当前 Gradle daemon JVM 配置一致）
- Gradle 9.7.1
- Android SDK / compileSdk 37
- Android NDK `28.2.13676358`
- Rust / rustup，目标 `armv7-linux-androideabi`
- GNU Make、Python 3

设置环境：

```bash
export ANDROID_HOME=/path/to/android-sdk
export ANDROID_NDK_HOME="$ANDROID_HOME/ndk/28.2.13676358"
rustup target add armv7-linux-androideabi
```

本仓库不携带 Gradle Wrapper JAR。如果 `./gradlew` 因缺少 wrapper JAR 无法启动，可先通过本机 Gradle 补齐：

```bash
gradle wrapper --gradle-version 9.7.1
```

### 构建 ARM32 应用

```bash
./gradlew :app:assembleDebug \
  -PGHOSTLOCK_ABIS=armeabi-v7a \
  --no-daemon --max-workers=1
```

输出目录：

```text
build/app/outputs/apk/debug/
```

Release 构建：

```bash
./gradlew :app:assembleRelease \
  -PGHOSTLOCK_ABIS=armeabi-v7a \
  --no-daemon --max-workers=1
```

### 只构建 native

```bash
make -C src ghostlock-arm32
```

输出：

```text
build/native-arm32/ghostlock
```

### 基础验证

```bash
./gradlew :app:testDebugUnitTest \
  --tests com.ghostlock.app.data.BuiltinProfilesTest \
  --tests com.ghostlock.app.data.ExporterAgreementTest \
  --tests com.ghostlock.app.data.HoconSupportTest \
  --tests com.ghostlock.app.data.UserProfileStoreTest \
  --no-daemon --max-workers=1
```

## 使用方式

1. 安装匹配本仓库 ARM32 native 的 GhostLock APK。
2. 启动 Shizuku ，并授予 GhostLock 权限。
3. 安装包含 ARM32 `libksud.so` 的配套 KernelSU Manager。
4. 确认内核 release 匹配，且ghostlock apk开启了通过 Shizuku 执行。
5. 点击执行，enjoy。

本仓库的配套 KernelSU fork：

- https://github.com/wushidia/KernelSU/tree/oww221-arm32

## 特别鸣谢

- **GhostLock**：应用、profile 和 native 框架基础  
  https://github.com/YuKongA/ghostlock-app
- **CVE-2026-43499-popsicle**：漏洞分析与 PI-futex 利用原语参考  
  https://github.com/x-spy/CVE-2026-43499-popsicle
- **OPPO-Watch-Root**：OPPO Watch ARM32 移植与设备研究参考  
  https://github.com/fruit0730/OPPO-Watch-Root
- **KernelSU**：late-load、LKM、sucompat 和 Manager 交接  
  https://github.com/tiann/KernelSU
- **Shizuku**：shell 身份 UserService 执行通道  
  https://github.com/RikkaApps/Shizuku
- **OnePlus SW5100 Linux 5.4 内核源码**：ARM32 内核代码结构对照  
  https://github.com/MlgmXyysd/android_kernel_msm-5.4_oneplus_sw5100
- **OnePlus SW5100 内核模块与设备树**：模块和设备树对照  
  https://github.com/MlgmXyysd/android_kernel_modules_and_devicetree_oneplus_sw5100
