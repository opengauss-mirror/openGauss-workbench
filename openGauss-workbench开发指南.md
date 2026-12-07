# openGauss-workbench 开发指南

本开发指南介绍如何在本地环境中开发和调试 openGauss-workbench 项目。

## 开发环境

- 开发语言：Java 17+
- 构建工具：Maven 3.9.0+
- 前端构建工具：Node v18+ (含npm)

## 三方件安装

SpringBrick 组件是一个基于Spring Boot的插件框架，用于快速开发插件，DataKit 的可插拔式插件基于 SpringBrick 组件开发。

### SpringBrick 源码仓库地址

SpringBrick 上游仓库地址：https://gitee.com/starblues/springboot-plugin-framework-parent.git

由于 SpringBrick 上游仓库已经停止维护，DataKit 团队 fork 了 SpringBrick 组件，维护了一个新的仓库：https://gitcode.com/wang4721/springboot-plugin-framework-parent.git

### 安装 SpringBrick 组件

1. 克隆 SpringBrick 组件代码：

```bash
git clone https://gitcode.com/wang4721/springboot-plugin-framework-parent.git
```

2. 进入 SpringBrick 组件目录：

```bash
cd springboot-plugin-framework-parent
```

3. 编译安装 SpringBrick 组件：

```bash
mvn clean install
```

4. 安装完成后，SpringBrick 组件被安装到本地 Maven 仓库，后续 DataKit 项目开发时可以直接依赖本地仓库的 SpringBrick 组件。

## 编译 DataKit 项目

### Linux 生产环境编译出包

1. 克隆 DataKit 项目代码：

```bash
git clone https://gitcode.com/opengauss/openGauss-workbench.git
```

2. 进入 DataKit 项目目录：

```bash
cd openGauss-workbench
```

3. 编译 DataKit 项目：

```bash
sh build.sh
```

4. 编译完成后，DataKit 项目的输出件被生成在 `output` 目录下。

### Windows 开发环境使用 IDEA 编译

1. 克隆 DataKit 项目代码：

```bash
git clone https://gitcode.com/opengauss/openGauss-workbench.git
```

2. 使用 IDEA 打开 DataKit 项目：

- 打开 IDEA。
- 点击 "File" -> "Open"。
- 导航到 DataKit 项目目录，选择 `openGauss-workbench` 文件夹。
- 点击 "Open" 按钮。

3. 配置项目：

- IDEA 会自动检测并导入项目的 Maven 配置。
- 确保 IDEA 已安装并配置了 Java 17+ 环境和 Maven 3.9.0+ 环境。

4. IDEA 配置跳过测试：

- 在 IDEA 的 Maven 窗口，选中 “Skip Tests” 选项。

5. 编译 DataKit 项目：

- 在 IDEA 的 Maven 窗口，选择 `visualtool` 模块。
- 打开 "Lifecycle" 选项卡，点击 "package" 选项，编译项目（平台和插件均会编译）。
- 编译完成后，Datakit 各模块的输出件被生成在各模块的 `target` 目录下。
- Datakit 平台主程序的输出件为 `openGauss-datakit/visualtool-api/target/openGauss-datakit-{version}.jar`。
- Datakit 各插件的输出件为 `plugins/**/target/**-{version}-repackage.jar`。
- 其中 `{version}` 为插件的版本号，例如 `7.0.0`。

## 项目结构

DataKit 采用「平台 + 插件」的分层架构：`openGauss-datakit` 为平台主程序的后端核心模块，`plugins` 下各业务插件基于 SpringBrick 以可插拔 jar 的形式安装运行，`openGauss-datakit-agent` 为独立部署的指标采集代理。

DataKit 项目的目录结构如下：

```
openGauss-workbench/
├── ApiTest/                            # 独立的 Datakit 接口集成测试模块（基于 TestNG + RestAssured）
├── docs/                               # openGauss 官网展示的 Datakit 相关中英文产品文档（en/ 与 zh/）
├── openGauss-datakit/                  # 平台主程序根目录（DataKit 平台核心模块）
│   ├── config/                         # 生产环境平台配置文件（application-temp.yml、log4j2.xml）
│   ├── doc/                            # 平台开发 / 接口 / 配置等文档，较为老旧，实际以代码为准
│   ├── visualtool-api/                 # 平台服务端 API 模块（Controller层、启动类、配置、后台 DB 初始化脚本）
│   ├── visualtool-framework/           # 平台集成框架模块（安全认证、MyBatis-Plus、缓存、线程池、全局异常等）
│   ├── visualtool-service/             # 平台系统业务模块（system/ops 业务的 service 层、mapper 层、domain、facade 层）
│   ├── visualtool-common/              # 平台公共工具模块（常量、注解、领域对象、DTO）
│   ├── visualtool-common-cipher/       # 加解密模块（AES-GCM、RSA、密钥管理）
│   ├── visualtool-log4j2-desensitize/  # 日志脱敏模块（Log4j2 脱敏 Converter）
│   ├── jsch-session-pool/              # JSCH 多主机多用户 Session 连接池（SFTP/EXEC）
│   ├── third-party-tools/              # 第三方工具安装信息持久化与卸载管理（Prometheus、portal、node_exporter）
│   └── cov-analysis/
├── openGauss-datakit-agent/            # 独立部署的指标采集 Agent（主机/数据库指标采集、OTel 上报、心跳、任务调度）
├── plugins/                            # DataKit 可插拔插件根目录
│   ├── base-ops/                       # 基础运维插件
│   ├── alert-monitor/                  # 告警监控插件
│   ├── data-migration/                 # 数据迁移插件
│   ├── data-studio/                    # 业务开发插件（Web 版 DataStudio）
│   ├── observability-instance/         # 智能运维-实例监控插件
│   ├── observability-log-search/       # 智能运维-日志检索插件
│   ├── observability-sql-diagnosis/    # 智能运维-慢 SQL 诊断插件
│   ├── compatibility-assessment/       # 兼容性评估插件
│   ├── container-management-plugin/    # 容器管理插件
│   ├── openGauss-tools-monitor/        # openGauss 监控工具插件
│   ├── oauth-login/                    # OAuth 登录插件
│   └── intelligent-parameter-tuning/   # 智能参数调优插件
├── build.sh                            # 一键编译打包脚本
├── install.sh                          # 安装脚本
├── run.sh                              # 启动脚本
├── uninstall.sh                        # 卸载脚本
├── pom.xml                             # Maven 聚合父 POM
├── README.md / README_EN.md            # 项目说明（中/英）
├── LICENSE
├── Third_Party_Open_Source_Software_List.yaml
└── Third_Party_Open_Source_Software_Notice
```

### 平台核心模块

平台主程序 `openGauss-datakit` 由以下 Maven 模块组成（由根 `pom.xml` 的 `<modules>` 聚合管理）：

| 模块 | 说明 |
| --- | --- |
| `visualtool-api` | 服务端 API 入口，包含各业务 `Controller`、核心配置、插件监听器以及启动类 `AdminApplication`，并提供数据库初始化脚本 |
| `visualtool-framework` | 集成框架，提供 JWT 安全认证、MyBatis-Plus、缓存、线程池、重复提交拦截、全局异常处理等基础能力 |
| `visualtool-service` | 系统业务核心，包含 `system`（用户/角色/菜单/日志/插件等）与 `ops`（主机/集群/用户/密钥/JDBC 资源等）业务的 service、mapper、domain，以及向插件暴露的 `facade` |
| `visualtool-common` | 公共工具，提供常量、注解、领域对象、DTO 等 |
| `visualtool-common-cipher` | 加解密工具，提供 AES-GCM、RSA、密钥管理等能力 |
| `visualtool-log4j2-desensitize` | Log4j2 日志脱敏 Converter |
| `jsch-session-pool` | 多主机多用户的 JSCH Session 连接池，支持 SFTP/EXEC 操作与连接复用 |
| `third-party-tools` | 第三方工具（Prometheus、Portal、Exporter 等）安装信息的持久化及卸载管理 |
| `cov-analysis` | 代码覆盖率分析模块 |

### 插件模块

`plugins` 下的业务插件作为一体化平台的可插拔插件开发，每个插件通常包含 `src/main/java`、`src/main/resources`、`web-ui`（前端工程）、`doc`（产品文档）和 `pom.xml`。

| 插件 | 说明                                             |
| --- |------------------------------------------------|
| `base-ops` | 基础运维：openGauss 安装/升级/启停卸载、集群管理与导入、备份、WDR、一键自检等 |
| `alert-monitor` | 告警监控：告警规则/模板/屏蔽、通知方式与配置                        |
| `data-migration` | 数据迁移：Portal 安装、全量/增量迁移、反向迁移、录制回放、任务校验          |
| `data-studio` | 业务开发：Web 版 DataStudio，提供数据库对象管理与 SQL 编辑执行      |
| `observability-instance` | 实例监控：数据库与操作系统指标、TOPSQL、WDR、ASP 等               |
| `observability-log-search` | 日志检索：OS、数据库、CM 等日志的统一检索入口                      |
| `observability-sql-diagnosis` | 智能诊断：慢 SQL 监控、问题 SQL 诊断、历史数据诊断                 |
| `compatibility-assessment` | 兼容性评估：从文件、数据库或附着进程采集 SQL 并输出评估报告               |
| `container-management-plugin` | 容器管理插件                                         |
| `openGauss-tools-monitor` | openGauss 监控工具插件                               |
| `oauth-login` | OAuth 登录插件，已弃用                                    |
| `intelligent-parameter-tuning` | 智能参数调优插件                                       |

> [!NOTE]说明
> 
> 1. `container-management-plugin`、`openGauss-tools-monitor`、`oauth-login`、`intelligent-parameter-tuning` 等模块当前未包含在根 `pom.xml` 的 `<modules>` 中，属于默认未接入的插件，如需要使用，需手动添加到 `<modules>` 中。
> 2. 其他插件模块默认已接入，在开发时，如果仅需开发其中的某个插件，其他插件可以在 `pom.xml` 的 `<modules>` 中注释掉，以减少编译时间，提高开发效率。

## IDEA DEBUG 模式启动 DataKit 项目

1. 在 IDEA 中打开 DataKit 项目。
2. 使用 IDEA 编译项目，确保前后端代码均已编译。
3. 创建运行时插件 jar 包加载目录，在项目根目录下创建 `visualtool-plugin` 目录。
4. 将 `plugins` 目录下的需要调试的插件子目录（如 `base-ops`、`data-migration` 等）对应的 `target` 目录中的 jar 包（`*-repackage.jar`）复制到 `visualtool-plugin` 目录下。
5. 修改运行时配置文件 `openGauss-datakit/visualtool-api/src/main/resources/application.yml`，将 `spring.profiles.active` 从 `prod` 改为 `dev`。
6. 注释掉开发环境不初始化数据库的注解，在 `openGauss-datakit/visualtool-api/src/main/java/org/opengauss/admin/web/core/config/DataSourceConfig.java` 中，将 `@Profile("!dev")` 注释掉。
7. 编辑开发环境配置文件 `openGauss-datakit/visualtool-api/src/main/resources/application-dev.yml`，参考生产环境配置，配置开发环境的数据库连接信息。
8. 编辑启动时环境变量，在 IDEA 中运行 `AdminApplication` 时，添加环境变量 `DATA_KIT_AES_KEY=******`，以满足 DataKit 启动的加解密需求。IDEA 中添加运行时环境变量的方法如下：
   1. 点击 IDEA 顶部菜单的 `Run` -> `Edit Configurations`。
   2. 在 `Edit Configurations` 窗口中，选择 `AdminApplication` 配置。
   3. 在 `Environment Variables` 字段中，添加 `DATA_KIT_AES_KEY=******`。
   4. 点击 `OK` 保存配置。
9. 选择 DEBUG 模式运行 `AdminApplication`，DataKit 项目将以 DEBUG 模式运行，插件也将以 DEBUG 模式加载。
10. 浏览器访问 DataKit 前端页面，默认地址为 `http://localhost:9494`。 
11. 登录 DataKit 前端页面，默认账号密码为 `admin/admin123`。
12. 确认插件已加载，登录 DataKit 前端页面，点击左侧导航栏的 `插件管理`，确认需要调试的插件（如 `base-ops`、`data-migration` 等）已加载。
13. 调试业务时，可在 IDEA 中设置断点，在前端页面触发相关业务操作，触发断点后，即可在 IDEA 中调试插件的业务逻辑。

> [!NOTE]说明
> 
> 插件代码改动后，需重新编译插件项目，将生成的 jar 包重新复制到 `visualtool-plugin` 目录下，否则插件代码改动不会生效。
