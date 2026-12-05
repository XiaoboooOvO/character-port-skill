# 第三方清单

扩展和工具不随 skill 打包，缺就按下表装，并登记版本和校验值。下载、安装需使用者批准。

## Blender 扩展

| 名称 | 版本 | 来源 | 许可 | SHA256 |
|---|---|---|---|---|
| MMD Tools | 4.5.14 | extensions.blender.org（Blender 扩展平台） | GPL-3.0-or-later | 安装目录文件树（排除 __pycache__）：`a828dd9b87ffede2b0a7e8bc3e74e6cf08cb6c20cfe9237307934f0b9c3d66d7` |
| Avatar Cloth Fit | 1.8.4 | github.com/Peppxrr/avatar-cloth-fit Release v1.8.4 `avatar_cloth_fit-1.8.4.zip` | GPL-3.0-or-later | `7d40400d2f8d9c9eb37d2d6db686987b6c1f6179dbdaf0e251578a371efcac76` |
| Pose to Rest Pose | 0.5.0 | github.com/kxn4t/pose-to-rest-pose Release v0.5.0 `pose_to_rest_pose-0.5.0.zip` | GPL-3.0-or-later | `0a18067944864d56c4cbcf07d021d8c8efc4524c15486920b75a1ba4d6b26ea8` |
| Robust Weight Transfer（libigl26 构建，旧式 add-on） | 1.1.9 | github.com/sentfromspacevr/robust-weight-transfer Release v1.1.9 `robust-weight-transfer-libigl26.zip` | GPL-3.0 | `cdacc34d63e6eb23aa11310257d8f4acd9d7f81029e18301fff5aa06f0eca164` |
| Elastic Clothing Fit | 1.0.6 | github.com/VRC-Staples/Elastic-Clothing-Fit Release v1.0.6 `ElasticClothingFit-v1.0.6.zip` | GPL-3.0-or-later | `6d3fdb76e625db11d5daee7a8e26d1c422788c9fd61b6871ffefd246d86de80a` |

- Robust Weight Transfer 的依赖安装器经 pip 装 scipy、libigl==2.6.1、robust_laplacian，使用者点击才执行。
- Elastic Clothing Fit 载入时自动启动本地套接字服务、有自动更新、带 pip 子进程，要用就先读代码。

## Unity 侧

| 名称 | 版本 | 来源 | 许可 | 安装 |
|---|---|---|---|---|
| UnityAgent | 0.16.1 | github.com/lighfu/unity-agent | MIT | 工程里按该仓库说明装；Unity 2022.3 及以上 |
| MCP for Unity（含网关 mcp-for-unity-server） | 10.0.0 | github.com/CoplayDev/unity-mcp | MIT | Package Manager → Add package from git URL：`https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#v10.0.0`；需要 git 在 PATH、Python 3.10+（uv）；装后 Window → MCP for Unity → Configure All Detected Clients |

登记装入的 tag 或 commit。
