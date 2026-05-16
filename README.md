```markdown
# Win32 Native GNU Patch (v2.5.9) - Portable & No-UAC

这是一个专为 Windows 打造的、纯正原生的 GNU `patch.exe` (v2.5.9) 编译指南与成品配置。

### 🌟 为什么选择这个版本？
1. **纯绿色单奔**：体积仅约 230 KB，零外部 DLL 依赖（不依赖 MSYS2/Cygwin 的 `msys-2.0.dll` 等复杂环境），仅链接 Windows 10/11/12 系统自带的底层 `msvcrt.dll`。
2. **免 UAC 盾牌提权**：通过内嵌 Windows 清单（Manifest）资源，彻底拔掉了微软由于 `patch.exe` 名字包含敏感词而强行弹窗提权的“毒牙”，可在普通 CMD / PowerShell / 自动化脚本中秒开运行。
3. **完美适配老旧/经典源码**：相比于现代 `patch 2.8+` 强行倒向 Linux 特有 API（如 `sys/resource.h`），2.5.9 版本的 C 语言架构最纯净，是 Windows 便携工具链的“白月光”。

---

## 🛠️ 跨平台编译流程 (Cross-Compile)

建议在 Linux 环境（如 Rocky Linux 9 / Ubuntu）下使用 **MinGW-w64** 交叉编译器进行“降维打击”编译，一秒过零报错。

### 1. 准备工作 (以 RHEL/Rocky Linux 为例)
安装 MinGW 32位编译器及标准构建工具：
```bash
sudo dnf install -y mingw32-gcc mingw32-binutils make wget

```

### 2. 下载 GNU 官方纯净源码

```bash
wget [https://ftp.gnu.org/gnu/patch/patch-2.5.9.tar.gz](https://ftp.gnu.org/gnu/patch/patch-2.5.9.tar.gz)
tar -xf patch-2.5.9.tar.gz
cd patch-2.5.9

```

### 3. 注入免 UAC 资源文件 (关键步骤)

由于 Windows 自带的“安装程序检测架构”，名字叫 `patch.exe` 的程序默认会被强行索要管理员权限。我们在编译前为其注入 `asInvoker` 清单。

在源码根目录下创建 `patch.rc` 文件：

```rc
// patch.rc
#include <winuser.h>

1 24 MOVEABLE PURE
{
    "<?xml version=""1.0"" encoding=""UTF-8"" standalone=""yes""?>"
    "<assembly xmlns=""urn:schemas-microsoft-com:asm.v1"" manifestVersion=""1.0"">"
    "  <assemblyIdentity version=""2.5.9.0"" processorArchitecture=""X86"" name=""GNU.Patch"" type=""win32""/>"
    "  <trustInfo xmlns=""urn:schemas-microsoft-com:asm.v3"">"
    "    <security>"
    "      <requestedPrivileges>"
    "        <!-- 强行跟随父进程权限，免去 UAC 弹窗 -->"
    "        <requestedExecutionLevel level=""asInvoker"" uiAccess=""false""/>"
    "      </requestedPrivileges>"
    "    </security>"
    "  </trustInfo>"
    "</assembly>"
}

```

使用 MinGW 资源编译器将其编译为目标文件：

```bash
i686-w64-mingw32-windres patch.rc -o patch_res.o

```

### 4. 交叉编译绝杀

配置跨平台静态环境，并在链接阶段将资源文件 `patch_res.o` 强行注入：

```bash
# 配置环境
./configure --host=i686-w64-mingw32 CFLAGS="-O2 -static" LDFLAGS="-static"

# 编译并注入清单
make -j$(nproc) LIBS="patch_res.o"

```

编译完成后，最纯净的战利品将诞生在 `src/` 目录下：

```bash
ls -l src/patch.exe

```

---

## 🔍 二进制体检 (Verification)

将编译出的 `patch.exe` 进行全面体检，确保无后顾之忧：

* **检查文件架构** (纯正 Windows PE 32位程序)：
```bash
file src/patch.exe
# 输出: PE32 executable (console) Intel 80386, for MS Windows

```


* **检查 DLL 依赖** (仅依赖 Windows 核心底座，无第三方流氓 DLL)：
```bash
i686-w64-mingw32-objdump -p src/patch.exe | grep "DLL Name"
# 你会发现只有 KERNEL32.dll 和 msvcrt.dll，这意味着在任何干净的 Windows 上都能拔包即用！

```



## 🚀 列装 Windows 全家桶

将生成的 `patch.exe` 拷贝回你的 Windows 宿主机，丢进你的 `PATH` 环境目录（例如 `C:\devtools\tools\`）。

在普通 CMD 里敲下以下命令，享受你的成果：

```cmd
patch --version

```

---

### 📝 许可证与技术致敬

* 底层源码由 GNU 基金会、Larry Wall 与 Paul Eggert 维护，遵循 **GPL 许可证**。
* 本项目仓库仅做跨平台打补丁编译记录，方便后来的硬核开发者。

```