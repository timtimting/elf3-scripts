# 机器人部署与测试脚本

`usr/` 存放 usr 版本部署脚本，`robot_test/` 存放机器人 test 版本部署脚本，`test/` 存放上下电测试和磁盘操作工具。

## 目录

```text
usr/
  switch_usr_pro.sh   # usr 部署入口：下载并执行远程脚本
  usr_pro.sh          # usr 完整部署脚本
robot_test/
  switch_test_pro.sh  # test 部署入口：下载并执行远程脚本
  test_pro.sh         # test 完整部署脚本
test/
  power_cycle_test.sh # 上下电循环测试
  efi_format.sh       # 磁盘分区与 EFI 格式化操作
CMakeFiles/          # CMake 生成文件
README.md            # 目录与使用说明
CHANGELOG.md         # 更新日志
```

## 使用

在仓库根目录运行对应入口：

```bash
# 部署 usr 版本
bash usr/switch_usr_pro.sh

# 部署 test 版本
bash robot_test/switch_test_pro.sh

# 查看上下电循环测试参数
bash test/power_cycle_test.sh --help
```

两个 `switch` 入口从下载服务器获取脚本，保存到 `$HOME/test/` 并执行，默认执行完删除下载文件；传入首个参数 `0` 可保留下载文件，例如 `bash usr/switch_usr_pro.sh 0`。需要执行本仓库中的部署脚本时，分别使用 `bash usr/usr_pro.sh` 或 `bash robot_test/test_pro.sh`。

两个完整入口开始时会醒目提醒文件覆盖，等待 5 秒后自动继续；期间按 `q`（无需回车，`Q` 也可）或 `Ctrl+C` 退出，取消发生在权限认证、源码克隆和系统修改之前。其他按键不会跳过等待，标准输入关闭时仍等待 5 秒。

两个完整入口从下载站获取各自的源码包并解压，随后无参数调用包内的
`script/deploy_device_links.sh`、`script/deploy_autostart.sh`。
Domain规则只在包内 `script/generate_ros_config.sh` 定义；本仓库入口不定义公式，下载后从包内生成的机器人YAML读取Domain。该脚本无参数运行，自动读取同目录的 `ros_elf_launch.service`，ROS domain 按 `(主机名末尾编号 + 201) % 202 + 31`
在 `31～232` 循环，例如 `01→31`、`202→232`、`203→31`、`255→83`；编号1～202的映射不变，编号0（含000）映射到232。
服务生成器不接受参数，也不依赖当前工作目录。设备编号仍限三位数字；domain 每202个编号重复，
支持 App 发现配置的新包按设备编号选域，复用网关的 CycloneDDS 配置。未安装网关时沿用 `lo` 模板。跨机通信时需另行隔离或分配。
usr/test 脚本的维护入口已集中到 `bxi_controller_ros2/script/`；本仓库保留相同副本。

首次下载失败时只删除暂存目录中的候选工程并重试一次；第二次仍失败则退出，保留现有工程和服务。下载成功后执行包内生成器，完成主机名、YAML和service预检，再备份和替换旧工程。
不再使用外部 `BXI_DEPLOY_SCRIPTS_DIR`。为适配尚未更新的源码包，入口对新版 `generate_ros_config.sh` 无参数调用，对旧版传入同目录service模板和YAML中的Domain，随后校验两份配置一致；不直接source未知版本脚本。旧包继续使用其包内规则，新包使用上述31～232规则。

机器人头部和外设配置由纯 Bash `generate_robot_config.sh` 生成：无参数或 `0` 为无头，`1` 为有头，外设清单采用 [bxi_robot_config_tool](https://github.com/timtimting/bxi_robot_config_tool) 的默认规格。usr/test 每次都调用无参数生成器，默认无头，不再交互询问；旧 `/opt/bxi/robot_config.yaml` 先备份到 `/home/bxi/bxi_archive/pre-deploy.XXXXXX/robot_config.yaml`，构建成功后替换。单独运行生成器 `1` 可改为有头，但下次版本切换仍会重置为无头。两个 switch 的原有首参数 `0` 仍是“保留下载脚本”，不表示有头/无头。

入口检查系统命令和 ROS underlay，通过普通 `sudo -v` 验证权限，再下载和预检。
已有工程归档到 `/home/bxi/bxi_archive/pre-deploy.XXXXXX/`。
归档根目录不可写时用 sudo 创建本次备份子目录，只将该子目录交给当前用户，保留归档根和已有备份的权限。
下载暂存在
`/home/bxi/.cache/bxi-build/deploy/`。**替换和重启会影响机器人，须确保电机处于安全状态；
构建或重启失败不会自动回滚。**设备模块负责安装规则、助手并重载设备，现场自定义规则须先合并。

自启动部署统一调用 `deploy_autostart.sh`：先备份旧 service 配置到 `/var/backups/ros-elf-launch.XXXXXX/`，停止/禁用旧服务，清理同名 unit、drop-in 和依赖目录，再安装新配置、重载 systemd、启用并重启。历史 `overlay.conf` 等配置不会继续叠加到新版 unit 上。完整入口通过 `BXI_AUTOSTART_MODE=prepare/start` 分阶段调用；直接无参数运行模块则完成全部阶段。

systemd 249 会回收未启用且无引用的 unit，因此清理后先 enable，确认 LoadState=loaded 再 reset-failed/restart，避免 `Unit not loaded` 中断部署。模板预检只从 `/usr/lib/systemd/system:/lib/systemd/system` 加载基础依赖并禁用生成器，避免扫描现场 netplan/snapd 配置产生无关警告；新 unit 安装后仍检查真实加载、启用和运行状态。

两个完整入口和四个功能脚本输出 `[进入脚本] 文件名`、`[离开脚本] 文件名 (退出码=N)` 到 stderr，退出码 0 表示成功，失败保留原退出码和清理逻辑；构建步骤也记录 `build.sh` 的执行边界。配置生成脚本的 stdout 只包含配置内容，两个 switch 不修改。

上下电循环测试示例：

```bash
bash test/power_cycle_test.sh -c 100 --on-delay 5 --off-delay 5
```

`test/efi_format.sh` 包含针对 `/dev/sda` 的分区与格式化命令，使用前需核对目标磁盘和需要执行的步骤。

## 切换版本时的 sudo 验证

`usr_pro.sh` 和 `test_pro.sh` 先检查已有 sudo 授权。需要密码时可通过环境变量
`BXI_SUDO_PASSWORD` 提供预设值，脚本只尝试一次。未提供或验证失败时由 sudo 在终端
隐藏输入，后续命令使用系统授权缓存。没有可用终端时会在下载源码与替换工程前退出，
远程交互请使用 `ssh -t`。请勿把密码写进命令行、脚本或日志。

## 远程脚本发布

AMD64、ARM64 构建与测试分支源码发布 CI 从 `bxi_controller_ros2/script/` 上传两个入口：

- `usr_pro.sh` → `bxi_ws/usr_pro.sh`
- `test_pro.sh` → `robot_test/test_pro.sh`

服务器路径不变，旧 switch 继续使用相同 URL。修改需提交到对应分支并通过 CI 后才会发布。
