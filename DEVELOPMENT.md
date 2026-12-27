# 开发指南

使用 JDK 21 和仓库中的 Gradle Wrapper。Android target 还需要安装 Android SDK Platform 36。Windows 使用 `.\gradlew.bat` 调用 Wrapper。在 IntelliJ IDEA 中将 Project SDK 设为 JDK 21。iOS target 的测试在 macOS 运行。

```sh
./gradlew build
./gradlew check
./gradlew :ktor:test :okhttp:test :http4k:test
```

`build` 构建并验证项目，`check` 是 CI 使用的验证入口，第三条命令单独运行三套 JVM 路由集成测试。

## 模块和实现约定

Gradle 模块路径在 [settings.gradle.kts](settings.gradle.kts) 中定义。`common` 保存共享端点定义和类型。`common` 和 `ktor:ktor-client` 为 Kotlin Multiplatform 模块，生产源码使用 `src/commonMain/kotlin`，共享测试使用 `src/commonTest/kotlin`。两者配置了 JVM、Android、JS、Wasm JS 和 iOS target，其中 Android 的最低 SDK 为 24。

| 技术栈 | 客户端模块 | 服务器模块 |
| --- | --- | --- |
| Ktor | `:ktor:ktor-client` | `:ktor:ktor-server` |
| OkHttp | `:okhttp:okhttp-client` | |
| http4k | `:http4k:http4k-client` | `:http4k:http4k-server` |

其余生产模块是 Kotlin/JVM，生产源码使用 `src/main/kotlin`。Ktor 客户端、Ktor 服务器、OkHttp 客户端和 http4k 客户端通过 Kotlin 上下文参数提供调用所需的 `HttpClient`、`Route`、`OkHttpClient` 或 `HttpHandler`。定义或调用这些辅助方法的模块按构建脚本配置 `-Xcontext-parameters`。

- 使用 `common` 的 `safeEndpoint`、`mutationEndpoint` 及其 `WithPath`、`WithQuery` 等变体定义端点。路径模板中的占位符应与路径数据类的序列化字段名一致。
- 客户端将查询对象编码为多值参数。Ktor 和 OkHttp 的编码行为需要保持兼容，OkHttp 保留独立实现以避免依赖 Ktor。
- Ktor 服务端用 `invoke` 绑定路由，用 `receiveBody` 读取请求体。客户端使用 `setBody` 设置非 `Unit` 的修改请求体，按需通过 `json()` 设置 `Content-Type`。使用 JSON 时，在客户端和服务器端配置内容协商。
- OkHttp 和 http4k 客户端用 kotlinx.serialization 编解码 JSON，并为 JSON 请求体设置 `application/json`。可通过客户端的请求构建参数添加请求头。使用 http4k 服务端的 `invoke` 和 `receiveBody` 绑定路由并读取请求体。

Kotlin、序列化插件、Ktor、OkHttp、http4k 和 kotlinx.serialization JSON 的版本由 [Gradle 版本目录](gradle/libs.versions.toml) 管理。保持同一套技术栈的客户端、服务器和测试依赖对齐。序列化编译器插件与 Kotlin 共用版本键。升级 Kotlin 或序列化依赖时，检查 Kotlin 与序列化运行库的兼容性并运行 `./gradlew build`。

## 运行测试

`ktor`、`okhttp` 和 `http4k` 三个父模块的集成测试使用 JUnit Platform。测试类放在目标模块的 `src/test/kotlin`，测试方法用 `kotlin.test.Test` 标注。测试资源使用 `src/test/resources`。

| 测试范围 | Gradle 任务 | 可参考的用例 |
| --- | --- | --- |
| 共享代码的 JVM 测试 | `:common:jvmTest` | `common` 的 `commonTest` 源集 |
| Ktor 客户端和服务器 | `:ktor:test` | [KtorRouteTest.kt](ktor/src/test/kotlin/KtorRouteTest.kt) 使用 `testApplication`，配置双端 JSON 内容协商，通过 `invoke as invoke2` 区分客户端与服务器扩展。测试日志由 [logback.xml](ktor/src/test/resources/logback.xml) 配置。 |
| OkHttp 客户端 | `:okhttp:test` | [OkHttpRouteTest.kt](okhttp/src/test/kotlin/OkHttpRouteTest.kt) 用 MockWebServer 和自定义 `Dispatcher` 模拟路由，使用 `server.url(...)` 构建请求地址。 |
| http4k 客户端和服务器 | `:http4k:test` | [Http4kRouteTest.kt](http4k/src/test/kotlin/Http4kRouteTest.kt) 直接调用进程内 HTTP handler，覆盖客户端与服务器。 |

按类或方法筛选时，将 `--tests` 传给目标测试任务。

```sh
./gradlew :ktor:test --tests 'KtorRouteTest'
./gradlew :ktor:test --tests 'KtorRouteTest.test get route'
./gradlew :okhttp:test --tests 'OkHttpRouteTest'
./gradlew :http4k:test --tests 'Http4kRouteTest'
```

Windows CMD 将上述筛选参数的单引号替换为双引号。

### 查询解码与响应读取

运行 `./gradlew :http4k:test :okhttp:test --warning-mode all`，验证 http4k 服务器查询解码器和 OkHttp 响应读取器。用例覆盖重复、缺失和无值的列表查询参数，JSON 与字符串响应，以及按 `String` 或 `Unit` 返回的空响应。

```sh
./gradlew :http4k:detekt :http4k:http4k-server:detekt :okhttp:detekt :okhttp:okhttp-client:detekt
```

## 静态分析（Detekt）

运行 `./gradlew detekt` 检查全部模块，或用 `./gradlew :ktor:ktor-client:detekt` 检查单个模块。普通检查只读源码（`autoCorrect = false`），发现可自动修复的格式违规也会失败。`./gradlew check` 同样使用只读检查。

显式应用自动修复时，运行 `./gradlew detekt --auto-correct`。执行期间暂停读取同一源码的编译或分析。`excludeCorrectable: false` 可能导致修复当次仍因刚修好的违规失败。手动处理剩余违规后，重新运行 `./gradlew check` 验证分析、编译和测试。保留 AST 并行及 Worker API 设置。

规则位于 [config/detekt/detekt.yml](config/detekt/detekt.yml)。各模块的 XML、HTML、TXT、SARIF 和 Markdown 报告输出到 `build/reports/detekt/`，合并 SARIF 输出到根项目的 `build/reports/detekt/merge.sarif`。

## CI Gradle 缓存

[Test 工作流](.github/workflows/test.yml) 针对 main 和面向 main 的 pull request 中的相关变更运行 `./gradlew check`，也支持手动触发。Test 与 Publish 均使用仓库 Wrapper 和 JDK 21。只有 main 推送的 Test 可以写入 `gradle/actions/setup-gradle` 的 `enhanced` 缓存，PR 与手动运行只读恢复。Publish 从标签构建，关闭 Actions 缓存。

验证缓存复用时，在对应提交上比较 main 的冷运行、热运行和新 PR 的 Test 运行。检查 setup-gradle 作业摘要和日志中的保存结果、恢复结果及回退命中，记录 `check` 耗时、作业总时长和恢复成功率。将缓存开销计入 main runner 分钟，和 PR 节省的时间一并评估。通过下一次正常发布确认 Publish 在不恢复缓存的情况下完成签名和上传。缓存验证使用 Test，无需创建 GitHub Release 或提供发布凭据。历史评估及测量记录见 [issue #13](https://github.com/storytellerF/endpoint4k/issues/13)。

## Maven 发布

所有生产库模块通过 [common-publish 约定插件](common-publish/src/main/kotlin/common-publish.gradle.kts) 统一配置坐标、签名和 Maven Central 发布。[Publish 工作流](.github/workflows/publish.yml) 在 GitHub Release 发布时触发。发布作业要求标签以 `v` 开头，移除前缀后用作 Maven 版本，并以 `io.github.storytellerf` 为 group 执行签名发布，输出全部 Gradle 弃用警告。

### 本地 Maven 验证

以下命令将选定模块的 JVM 产物、源码、文档、POM 和 Gradle 元数据发布到隔离的本地仓库。运行前将 `maven.repo.local` 的值替换为实际的临时目录。

```sh
./gradlew :common:publishJvmPublicationToMavenLocal \
  :http4k:http4k-server:publishToMavenLocal \
  :okhttp:okhttp-client:publishToMavenLocal \
  -x :common:signJvmPublication \
  -x :http4k:http4k-server:signMavenPublication \
  -x :okhttp:okhttp-client:signMavenPublication \
  -Pversion=0.0.0-local-SNAPSHOT -Pgroup=io.github.storytellerf \
  -Dmaven.repo.local=/absolute/path/to/temporary-maven-repository \
  --warning-mode all
```

该命令验证本地 JVM 产物。签名、Central 上传和非 JVM target 需通过对应的发布或目标平台验证。

## 追踪 Gradle 弃用项

用 `./gradlew help --warning-mode all -Dorg.gradle.deprecation.trace=true` 查看配置期警告。对相关测试或发布任务运行同样选项，纳入执行期警告。检查每条堆栈中最先出现的插件或项目帧，升级相关插件时重新核对。

项目任务注册使用 `tasks.register` 和 `TaskProvider.configure`。保留第三方插件警告。判断新版 Gradle 的兼容性时，用目标版本重新验证。早期调查结果见 [issue #10](https://github.com/storytellerF/endpoint4k/issues/10)。检查 checkout、Java setup 或 Android setup 的 Action 运行时警告时，使用新的 GitHub Actions 运行。
