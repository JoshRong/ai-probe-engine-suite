# 探针引擎

探针引擎（AI Probe Engine）是一套借助 LLM 阅读源码、动态设置测点的运行时诊断工具。你可以用自然语言描述想观察的业务行为，LLM 会结合源码建议测点位置和采集内容。确认发布后，引擎将规则下发给探针。再次触发业务请求，即可查看测点采集的运行时数据。

下文以 Java Agent 为例，演示如何接入业务应用，并在 Trace 和 Span 中查看方法入参、对象字段或局部变量快照。

## TODO List

- [ ] 改造 SkyWalking 源码，将动态测点能力集成到 Agent 中，无需额外引入探针插件包。
- [ ] 增加日志截取功能，采集目标方法执行期间产生的日志，补充测点快照未覆盖的执行细节。
- [ ] 支持 Python 和 Go 应用接入，提供动态测点设置和运行时数据采集能力。

## 项目组成

| GitHub 仓库 | 职责 | 技术栈 |
| --- | --- | --- |
| [ai-probe-engine](https://github.com/JoshRong/ai-probe-engine) | 接收链路、心跳和实例属性，提供 Trace 查询页面、探针状态接口，并按服务下发测点规则 | Java 17、Spring Boot、gRPC、SkyWalking 协议 |
| [ai-probe-java-agent](https://github.com/JoshRong/ai-probe-java-agent) | 在业务 JVM 中安装测点，将采集结果以 `probe.snapshot` 日志附加到当前 Span | Java 17、SkyWalking Java Agent 插件、JVM Instrumentation |
| [ai-probe-engine-gui](https://github.com/JoshRong/ai-probe-engine-gui) | 查询探针状态，将本地源码目录与探针实例绑定，通过对话提出测点并在用户确认后发布。提供桌面和终端两种入口 | TypeScript、Pi Coding Agent SDK、Electron、Vue |

客户端通过 HTTP 查询引擎状态，通过 MCP 发布测点。引擎通过 gRPC 向 Agent 推送规则，并接收 Agent 上报的链路和快照。使用浏览器查看链路时，只需启动引擎并接入 Agent。

## 快速开始

以下命令使用 PowerShell。三个组件的命令分别在对应项目目录下运行。准备 JDK 17、Maven、SkyWalking Java Agent，以及一个可启动的 Java 应用。使用交互客户端还需要 Node.js 22.19 或更新版本和所选模型服务的 API 密钥。Java 插件的 POM 声明的 SkyWalking Agent 版本为 9.5.0。

### 1. 启动探针引擎

在 `ai-probe-engine` 中运行。将示例令牌替换为自己的值，并在后续客户端配置中使用相同的值。

```powershell
$env:PROBE_MCP_TOKEN = 'replace-with-your-token'
.\mvnw.cmd spring-boot:run
```

默认 HTTP 地址为 `http://127.0.0.1:8080/`，gRPC 地址为 `127.0.0.1:11800`。可直接在浏览器打开 HTTP 地址查看链路。

### 2. 安装 Java 探针并启动业务应用

在 `ai-probe-java-agent` 中构建插件。以下以 `C:/skywalking-agent` 为安装目录，请按实际路径修改。

```powershell
mvn -f agent-observation-plugin/pom.xml '-Dskywalking.agent.jar=C:/skywalking-agent/skywalking-agent.jar' clean package
Copy-Item agent-observation-plugin/target/ai-probe-agent-observation-0.0.1.jar C:/skywalking-agent/plugins/
```

在业务应用目录运行以下命令，将 `demo-app.jar` 替换为实际应用 JAR。此示例将业务应用端口设为 `8081`，供支持 `--server.port` 的 Spring Boot 应用使用。

```powershell
java "-javaagent:C:/skywalking-agent/plugins/ai-probe-agent-observation-0.0.1.jar" `
  "-javaagent:C:/skywalking-agent/skywalking-agent.jar" `
  "-Dskywalking.agent.service_name=demo-app" `
  "-Dskywalking.collector.backend_service=127.0.0.1:11800" `
  -jar demo-app.jar --server.port=8081
```

第一条 `-javaagent` 参数启用插件的运行时重转换，用于在线新增、修改或关闭测点。普通启动模式可在线切换已安装的候选点，新增或修改候选点需重启业务 JVM。行间局部变量采集要求目标类保留行号与局部变量表，例如用 `javac -g` 构建业务类。

访问一个受 SkyWalking 插件支持的业务接口，然后刷新引擎首页。选择一条 Trace，即可查看调用树、Span 时间轴及 Agent 已上报的标签和日志。

### 3. 启动桌面客户端

在 `ai-probe-engine-gui` 仓库根目录运行以下命令，启动 Electron + Vue 桌面界面。

```powershell
npm ci
npm run desktop:build
npm run desktop
```

1. 点击左下角「设置」，选择 OpenAI 或 DeepSeek，填写 API Key 和模型 ID。将引擎健康地址设为 `http://127.0.0.1:8080/`，测点 MCP 令牌填写第 1 步设置的值。
2. 在左侧点击「添加」，选择业务应用源码目录，然后在右侧绑定 `demo-app` 的探针实例。
3. 在对话框描述要观察的行为，例如「我想看保存任务后生成的 `task.id`，帮我找一个测点」。核对类、方法、行号和变量后，点击「确认发布」。
4. 再次触发业务请求，在引擎的 Span 详情中查看 `probe.snapshot`。也可以让桌面助手在发布后等待复现并分析新采集结果。

桌面客户端按项目保存绑定和会话。终端入口可通过 `npm start` 启动。

## 测点与数据保留

- **行间测点**通过类、方法、源码行号和变量名定位，支持读取 `task.id` 这类字段路径。
- **方法入口测点**通过从 0 开始的参数索引定位，可读取整个入参或通过 `field` 指定字段。
- **规则与实例**按服务名分发，同名服务的实例共享规则。规则保存在引擎的 `config/<服务名>.json` 中。在同一请求链路中，每个候选点最多记录一次快照。
- **数据保留**使用引擎内存，默认最多保存 1,000 个 Trace Segment，重启后清空。探针超过 180 秒未上报时默认显示为离线。
- **源码与密钥**客户端生成测点时会把相关源码片段发送给所配置的模型。请使用适合该源码的模型服务，并将实际 API 密钥和 MCP 令牌保留在本地配置中。

## 许可证

项目采用 [Apache License 2.0](LICENSE)（`Apache-2.0`）。引擎包含 Apache SkyWalking 的协议定义，相关文件保留上游许可和署名声明。
