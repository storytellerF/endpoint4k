# 项目指引（endpoint4k）

## 代码放置

- 共享端点定义和类型放在 `common/src/commonMain/kotlin`。
- 客户端调用辅助方法放在对应客户端子模块。Ktor 客户端使用 `ktor/ktor-client/src/commonMain/kotlin`，OkHttp 和 http4k 客户端使用各自子模块的 `src/main/kotlin`。
- 服务器路由接线只放在 `ktor/ktor-server` 或 `http4k/http4k-server` 的 `src/main/kotlin`。
- `ktor`、`okhttp` 和 `http4k` 三个父模块只承载对应技术栈的集成测试。测试代码和资源分别放在 `src/test/kotlin` 和 `src/test/resources`。生产实现放在对应子模块。

## 按改动查阅

| 改动范围 | 查阅 |
| --- | --- |
| 工具链、构建命令、依赖升级 | [开发指南](DEVELOPMENT.md) |
| 端点类型、路由、路径与查询编码、请求体 | [模块和实现约定](DEVELOPMENT.md#模块和实现约定) |
| 添加或验证集成测试 | [运行测试](DEVELOPMENT.md#运行测试) |
| Detekt 检查与自动修复 | [静态分析](DEVELOPMENT.md#静态分析detekt) |
| CI 缓存、发布配置和验证 | [CI Gradle 缓存](DEVELOPMENT.md#ci-gradle-缓存) · [Maven 发布](DEVELOPMENT.md#maven-发布) |

- 升级 Kotlin、Ktor、OkHttp、http4k 或序列化依赖后，运行 `./gradlew build` 验证。版本的权威配置在 [Gradle 版本目录](gradle/libs.versions.toml)。
- 普通 Detekt 检查可与编译同时运行。显式 `--auto-correct` 必须与读取同一源码的编译或分析分开运行，修正源码后重新验证。
