# hir-releases

本仓库用于发布 [hir](https://forgejo.bzland.top:9999/bzhao/hir) 的版本产物。这里只存放构建好的安装包、压缩包和说明，不包含 hir 的源码；源码、文档和构建脚本请见主仓库。

## hir 是什么

hir 是一个用 Chez Scheme + [chezlib](https://forgejo.bzland.top:9999/bzhao/hir/src/branch/master/third_party/chezlib) 实现的 Linux 终端文本编辑器：

- 交付单个自包含 ELF，内嵌 Chez boot，目标机器无需安装 Chez Scheme 或设置 `CHEZSCHEMELIBDIRS`。
- 支持 Standard（默认）、Vim、Helix 三种编辑模式，可在运行时切换，共享同一套事务层和命令系统。
- 具备持久化 piece tree、事务编辑与 undo/redo、大文件按需读取、多编码、折叠、软换行、任意嵌套分屏、picker、项目搜索、dired、帮助系统、会话/swap 等能力。
- 插件运行在独立 host 进程；LSP 与 Tree-sitter 通过异步通道或独立 worker 运行。Tree-sitter runtime 静态链接，缺失语法时回退到内置扫描器。
- 面向 Linux + glibc，正式发布基线为 AlmaLinux 8（glibc 2.28、ncurses 6.1），支持 x86_64、aarch64、riscv64。
- 不支持 Windows、macOS。

## 发布产物

每个版本会在此仓库的 Releases 中提供以下产物（版本号以实际发布为准，例如 `0.34.0`）：

| 产物 | 说明 |
| --- | --- |
| `hir-<version>-1.el8.<arch>.rpm` | RPM 安装包，安装 `/usr/bin/hir` 和文档 |
| `hir-<version>-1.el8.<arch>.tar.gz` | 解压即用的压缩包，内含 `bin/hir` |
| `hir` | 与 RPM 中相同的单文件 ELF |
| `hir-language-pack-<version>-1.el8.<arch>.tar.gz` | Tree-sitter 语法、查询和语言插件（可选） |
| `hir-plugins-<version>.tar.gz` | 内置插件包：`claude`、`higit`、`opencode`、`repl`（可选） |

## 安装

### RPM

```sh
sudo dnf install ./hir-0.34.0-1.el8.x86_64.rpm
```

### 压缩包

```sh
tar -xzf hir-0.34.0-1.el8.x86_64.tar.gz
./hir-0.34.0/bin/hir --version
```

也可以直接复制其中的单文件 ELF，例如：

```sh
install -m 0755 hir-0.34.0/bin/hir ~/.local/bin/hir
```

### 语言包

语言包包含与 Tree-sitter 0.27.3（ABI 13..15）兼容的 `c`、`markdown`、`xml`、`yaml`、`json`、`python`、`rust`、`scheme`、`go`、`javascript`、`typescript`、`tsx`、`java` grammar，以及对应的查询和语言插件。解压后运行 `install.sh` 会复制到 `~/.config/hir`，不会覆盖已有的 `init.hir`：

```sh
tar -xzf hir-language-pack-0.34.0-1.el8.x86_64.tar.gz
cd hir-language-pack-0.34.0
./install.sh
```

### 内置插件包

插件包包含 `claude`、`higit`、`opencode`、`repl`，安装方式与语言包相同：

```sh
tar -xzf hir-plugins-0.34.0.tar.gz
cd hir-plugins-0.34.0
./install.sh
```

## 版本与构建来源

发布产物由主仓库的 `just package-all`（或分别运行 `just package`、`just package-grammars`、`just package-plugins`）在 AlmaLinux 8 容器中构建：代码和 Chez Scheme 工具链现场编译，rpmbuild 生成 RPM，并同时产出 tarball、单文件 ELF、语言包和插件包。版本号来自主仓库 `src/hir/app.sls` 中的 `version` 定义。

- 源码与开发文档：<https://forgejo.bzland.top:9999/bzhao/hir>
- 问题反馈与功能请求：请提交到主仓库的 issue。
