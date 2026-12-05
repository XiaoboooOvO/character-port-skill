# 环境搭建

登记名称、版本、来源、许可、校验值（清单见 `third_party.md`）。扩展不随 skill 打包，只给来源。

## 离线侧

### Blender

- **找法**：先找本机已装的 Blender（命令行 PATH、系统常见安装目录、注册表/开始菜单项）；找到多个选最新的 5.x；找不到就问使用者要路径；使用者也没有，就装，登记版本和校验值。路径写进工作配置（`<BLENDER>`），不写死在脚本里。
- 先例版本 Blender 5.2.1 LTS；命令行无界面运行：`<BLENDER> -b [文件] -P 脚本 [-- 参数]`，并加 `--python-exit-code 1`，使脚本异常变成非零退出码。
- **不加 `--factory-startup`**（会丢掉已装扩展）。
- 坐标约定（先例目标）：Blender 世界坐标、米、Z 朝上；目标面朝 -Y；+X 是角色左边（.L）。换目标要核对。

### Blender 扩展（GPL 类，只引用来源）

版本、来源、许可、校验值见 `third_party.md`。

| 名称 | 必需性 |
|---|---|
| MMD Tools | 源是 PMX 时必需 |
| Avatar Cloth Fit | 用到就装 |
| Pose to Rest Pose | 用到就装 |
| Robust Weight Transfer | 按需；其依赖安装器会经 pip 装 scipy、libigl、robust_laplacian |
| Elastic Clothing Fit | 按需；载入时自动启动本地套接字服务、有自动更新、带 pip 子进程，要用就先读代码 |

- 使用者下载的第三方包，先解包把每个文件读一遍（有没有网络、文件、进程调用）再用。

### Python 与 scipy

- **缺什么装什么**：先自检（见下），缺 Blender 扩展或 Python 包就装（经使用者批准），登记版本和校验值。
- Blender 自带的 Python 没有 scipy：给 Blender 的 Python 用 `pip install --target <目录>` 装到一个单独目录，脚本里把该目录加进 `sys.path`（目录写进工作配置）。
- CPython 侧的脚本（驱动、npz 比对、拼图）需要 numpy、scipy、Pillow；先例用 CPython 3.13。字体用系统字体时按平台查找，不写死路径。

## Unity 侧

### 必需

- Unity 版本：用 VRChat 当前要求的版本（在 VCC / 创建工程时看）。
- VRChat SDK（Avatars）。
- **生态特定**：Modular Avatar（MA）与它依赖的 NDMF：本方法大量使用 Merge Armature、Mesh Settings、Blendshape Sync、Shape Changer、Mesh Cutter、Object Toggle。MA 版本不同时组件名与字段可能不同，装前核对。
- **生态特定**：lilToon（材质/着色的 shader；换了别的 shader，05 与 10 里的参数名要换成对应的）。

### 可选 / 目标项目相关

- 衣装切换/菜单插件（先例目标用了一个库存管理类插件管理衣装菜单）；表情系统；限光/色温类插件；软弹类 shader 的 NDMF 转换插件。这些只有目标项目里已有时才需要处理（见 `10_install_order_and_pitfalls.md`"插件会吃掉改动"）；没有就跳过。
- **Unity 自动化通道**：UnityAgent 和 MCP for Unity（`third_party.md`），两个都装，缺哪个装哪个。MCP for Unity 可同时挂多个编辑器实例，动手前先选对实例。

## 自检

- 缺的先装齐再开工。Blender 能无界面加载目标 FBX 并运行一个打印版本的脚本；MMD 导入操作可用（源是 PMX 时）；`import scipy` 在你的脚本里成功。
- Unity 工程能打开目标场景，Console 无编译错误；MA/NDMF/lilToon 已装。
