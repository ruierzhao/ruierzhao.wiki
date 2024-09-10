使用 **VSCode** 的 **Dev Containers** 功能，你可以在容器内开发、运行和调试项目，同时保持宿主机环境的整洁，避免windows 下geos 和gdal 绑定库难以配置的问题。以下是完整的开发流程介绍，从创建 Go 语言和 GEOS 的 Docker 环境，到在宿主机创建项目，再到容器中调试和运行项目。

### 1. 前提条件

确保你已经安装以下工具：

- **VSCode**：主编辑器。
- **Docker**：用于运行容器。
- **Remote - Containers 插件**：VSCode 插件，用于连接容器并在其中开发。
- **Go 插件**：VSCode 插件，支持 Go 语言开发。

### 2. 创建 Go 和 GEOS 的 Docker 环境

#### 步骤 1: 创建项目目录和 `.devcontainer` 目录

1. 在宿主机上，创建项目目录：

   ```bash
   mkdir go-geos-project
   cd go-geos-project
   ```

2. 在项目目录中创建 `.devcontainer` 目录：

   ```bash
   mkdir .devcontainer
   ```

#### 步骤 2: 编写 `Dockerfile`

在 `.devcontainer` 目录下创建 `Dockerfile` 文件，用于定义容器内的开发环境。以下是一个包含 **Go** 和 **GEOS** 的 `Dockerfile` 示例：

```Dockerfile
# 基于官方的 Go 镜像
FROM golang:1.20

# 安装必要的依赖工具和库 (GDAL 和 GEOS)
RUN apt-get update && \
    apt-get install -y \
    libgdal-dev \
    gdal-bin \
    libgeos-dev \
    build-essential \
    wget curl git

# 设置工作目录
WORKDIR /go/src/app

# 将宿主机上的项目复制到容器中
COPY . .

# 暴露应用可能使用的端口
EXPOSE 8080
```

#### 步骤 3: 创建 `devcontainer.json` 文件

在 `.devcontainer` 目录下创建 `devcontainer.json` 文件，用于 VSCode 与容器交互。以下是一个基本的配置文件：

```json
{
  "name": "Go + GEOS Dev Environment",
  "dockerFile": "Dockerfile",  // 指定 Dockerfile 的路径
  "context": "..",             // 构建上下文指向项目根目录
  "settings": {
    "go.useLanguageServer": true,
    "terminal.integrated.shell.linux": "/bin/bash"
  },
  "extensions": [
    "golang.go",               // Go 扩展
    "ms-azuretools.vscode-docker" // Docker 扩展
  ],
  "postCreateCommand": "go mod tidy",  // 在容器创建后自动执行的命令
  "remoteUser": "root",        // 使用 root 用户
  "mounts": [
    "source=${localWorkspaceFolder},target=/go/src/app,type=bind"  // 将宿主机目录挂载到容器
  ],
  "forwardPorts": [8080]        // 暴露的端口
}
```

### 3. 宿主机创建 Go 项目

在宿主机上创建你的 Go 项目，例如一个简单的 Go 应用：

1. 创建 Go 项目的模块文件：

   ```bash
   go mod init github.com/username/go-geos-project
   ```

2. 创建 `main.go` 文件，示例代码如下：

   ```go
   package main

   import (
       "fmt"
       "github.com/paulsmith/gogeos/geos"  // 使用 GEOS Go 绑定库
   )

   func main() {
       // 使用 GEOS 的一些功能
       p, _ := geos.FromWKT("POINT (1 1)")
       fmt.Println("GEOS Point:", p)
   }
   ```

### 4. 启动 VSCode 并连接到 Docker 容器

1. 打开 **VSCode**，并加载项目根目录（包含 `.devcontainer` 文件夹的目录）。
   
2. 在 VSCode 窗口的左下角，点击绿色的按钮，选择 `Remote-Containers: Reopen in Container`。
   
3. VSCode 会根据 `Dockerfile` 和 `devcontainer.json` 的配置，自动拉取、构建并启动容器。

   - 容器中包含 Go 和 GEOS 环境。
   - 容器启动后，你会看到工作区在 `/go/src/app` 中（容器中的工作目录与宿主机同步）。

### 5. 在容器内开发和运行

1. **安装依赖**：如果 `go.mod` 中指定了依赖项，`postCreateCommand` 会自动运行 `go mod tidy` 命令来安装这些依赖。如果没有，请手动运行：

   ```bash
   go mod tidy
   ```

2. **编写代码**：现在你可以在 VSCode 中编写和编辑 Go 代码，IDE 会自动提供 Go 语言支持（如代码补全、Lint 检查等）。

3. **运行应用**：你可以通过终端运行项目：

   ```bash
   go run main.go
   ```

   如果你的 Go 应用需要暴露端口，VSCode 会自动将容器的端口转发到宿主机（通过 `devcontainer.json` 的 `forwardPorts` 配置）。

### 6. 调试应用

VSCode 提供了强大的调试工具，允许你在容器中调试 Go 应用：

1. 在项目根目录下创建 `.vscode/launch.json` 文件：

   ```json
   {
       "version": "0.2.0",
       "configurations": [
           {
               "name": "Launch Go Application",
               "type": "go",
               "request": "launch",
               "mode": "auto",
               "program": "${workspaceFolder}/main.go",
               "env": {},
               "args": []
           }
       ]
   }
   ```

2. 在 VSCode 的调试面板中，选择 **"Launch Go Application"**，然后点击启动调试器。VSCode 会在容器中启动 Go 应用，允许你设置断点并逐步调试代码。

### 7. 总结

这是一个从头开始，在 VSCode 中通过 Docker 容器开发 Go 应用的完整流程：

1. **创建 Docker 环境**：通过 `Dockerfile` 和 `devcontainer.json` 配置，定义容器中的开发环境。
2. **创建 Go 项目**：在宿主机上初始化项目，并写入示例代码。
3. **启动 VSCode 容器开发**：通过 VSCode 的 **Remote - Containers** 插件连接并在容器中开发项目。
4. **编写和调试代码**：在容器内开发、运行、调试 Go 代码，同时利用 GEOS 进行地理空间数据处理。

这种开发流程的好处是，你可以在一个与本地环境隔离的容器中进行开发，确保环境一致性，并避免本地环境的污染。