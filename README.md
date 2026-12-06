# endpoint4k

`endpoint4k` 是 Kotlin 类型安全端点库。Ktor 和 http4k 提供客户端调用和服务器路由辅助方法，OkHttp 提供客户端调用辅助方法。服务器与客户端可以共享同一套 API 定义。

## 功能

- **类型安全**：在编译期检查调用的参数、请求体和返回类型。
- **语法简洁**：利用 Kotlin 扩展函数和 `invoke` 运算符等特性，提供清楚且富有表达力的 API。
- **支持全面**：支持路径参数、查询参数、请求体及常见 HTTP 方法（GET、POST、PUT、PATCH、DELETE）。

## 安装

在 Gradle 中配置 `mavenCentral()`，再将共享端点定义和所用适配器的依赖添加到各自模块的 `build.gradle.kts`。

```kotlin
val endpoint4kVersion = "0.0.1-alpha2"
// common
implementation("io.github.storytellerf:endpoint4k-common:$endpoint4kVersion")

// ktor server
implementation("io.github.storytellerf:endpoint4k-ktor-server:$endpoint4kVersion")

// ktor client
implementation("io.github.storytellerf:endpoint4k-ktor-client:$endpoint4kVersion")
```

OkHttp 客户端使用 `endpoint4k-okhttp-client`，http4k 客户端和服务器分别使用 `endpoint4k-http4k-client` 和 `endpoint4k-http4k-server`。这些坐标的 group 均为 `io.github.storytellerf`，版本与共享模块一致。

## 使用示例

以下 Ktor JVM 示例使用 Kotlin 序列化插件处理共享数据类，并在调用端点辅助方法的模块中启用 `-Xcontext-parameters`。服务端应用需要 Ktor 引擎和 `ktor-server-content-negotiation`，客户端使用 `ktor-client-cio` 和 `ktor-client-content-negotiation`，两端均添加 `ktor-serialization-kotlinx-json`。示例所用的 endpoint4k 版本发布时使用 Ktor 3.4.0。

### 1. 定义共享 API

首先在共享模块（例如 `commonMain`）中定义 API 端点，包括数据类和 API 路由本身。

```kotlin
import com.storyteller_f.endpoint4k.common.*
import kotlinx.serialization.Serializable

// --- Data Transfer Objects (DTOs) ---
@Serializable
data class User(val id: Long, val name: String)

@Serializable
data class UserPath(val id: Long) // For path parameter /users/{id}

@Serializable
data class UserQuery(val name: String) // For query parameter ?name=...

@Serializable
data class CreateUserRequest(val name: String) // For the request body

// --- API Definition ---
object UserApi {
    // GET /users/{id}?name=...
    val getUser = safeEndpointWithQueryAndPath<User, UserQuery, UserPath>("/users/{id}")

    // POST /users
    val createUser = mutationEndpoint<User, CreateUserRequest>("/users")
}
```

### 2. 服务器实现

在监听 `localhost:8080` 的 Ktor 应用中调用 `configureRouting()`，配置 JSON 内容协商并通过 `invoke` 绑定路由。

```kotlin
import com.storyteller_f.endpoint4k.ktor.server.invoke
import com.storyteller_f.endpoint4k.ktor.server.receiveBody
import io.ktor.http.HttpStatusCode
import io.ktor.serialization.kotlinx.json.json
import io.ktor.server.application.*
import io.ktor.server.plugins.contentnegotiation.ContentNegotiation
import io.ktor.server.response.respond
import io.ktor.server.routing.routing

fun Application.configureRouting() {
    install(ContentNegotiation) {
        json()
    }

    routing {
        // Implement GET /users/{id}?name=...
        UserApi.getUser.invoke({ result ->
            // Handle the result, success or failure
            result.onSuccess { user ->
                if (user != null) call.respond(user) else call.respond(HttpStatusCode.NotFound)
            }.onFailure {
                call.respond(HttpStatusCode.InternalServerError, it.message ?: "Error")
            }
        }) { query, path ->
            // Business logic
            // query: UserQuery, path: UserPath
            runCatching {
                // Example: return a user whose name includes query and path info
                User(path.id, "Found user: ${query.name} with ID ${path.id}")
            }
        }

        // Implement POST /users
        UserApi.createUser.invoke({ result ->
            result.onSuccess { user ->
                if (user != null) call.respond(HttpStatusCode.Created, user) else call.respond(HttpStatusCode.BadRequest)
            }.onFailure {
                call.respond(HttpStatusCode.InternalServerError, it.message ?: "Error")
            }
        }) { api ->
            // Business logic
            runCatching {
                val request: CreateUserRequest = with(api) { receiveBody() }
                // Example: create a new user
                User(id = System.currentTimeMillis(), name = request.name)
            }
        }
    }
}
```

### 3. 客户端调用

通过 `with(client)` 为客户端调用提供所需的 `HttpClient` 上下文，并为 POST 请求设置 JSON 内容类型。

```kotlin
import com.storyteller_f.endpoint4k.ktor.client.invoke
import com.storyteller_f.endpoint4k.ktor.client.json as jsonRequest
import io.ktor.client.HttpClient
import io.ktor.client.engine.cio.CIO
import io.ktor.client.plugins.contentnegotiation.ContentNegotiation
import io.ktor.client.plugins.defaultRequest
import io.ktor.client.request.*
import io.ktor.serialization.kotlinx.json.json

suspend fun main() {
    val client = HttpClient(CIO) {
        defaultRequest {
            url("http://localhost:8080")
        }
        install(ContentNegotiation) {
            json()
        }
    }

    try {
        with(client) {
            val user = UserApi.getUser.invoke(UserQuery("John"), UserPath(123L))
            println("Fetched User: $user")

            val newUser = UserApi.createUser.invoke(CreateUserRequest("Jane Doe"), jsonRequest())
            println("Created User: $newUser")
        }
    } finally {
        client.close()
    }
}
```

客户端先请求 `GET /users/123?name=John`，然后调用 `POST /users`。两次调用都将 JSON 响应解析为 `User`。

仓库构建、测试和发布流程见[开发指南](DEVELOPMENT.md)。
