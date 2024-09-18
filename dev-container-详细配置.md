在使用 Dev Containers 插件时，`.devcontainer/devcontainer.json` 文件可以有很多配置选项，取决于你的开发需求和环境。以下是一个详细的配置文件示例，涵盖了多种常见的配置选项：

```json
{
    "name": "My Development Container",            // 容器名称
    "image": "my-existing-image:latest",           // 使用的已有 Docker 镜像
    "workspaceFolder": "/workspace",                // 容器中挂载的工作目录
    "remoteUser": "vscode",                         // 容器中的用户
    "settings": {                                   // VS Code 配置
        "terminal.integrated.shell.linux": "/bin/bash", // 使用的默认终端
        "python.pythonPath": "/usr/local/bin/python" // Python 解释器路径
    },
    "extensions": [                                 // 自动安装的 VS Code 扩展
        "ms-python.python",
        "ms-vscode.cpptools",
        "davidanson.vscode-markdownlint"
    ],
    "forwardPorts": [                               // 转发端口
        8080,
        5000
    ],
    "mounts": [                                     // 容器内挂载的额外卷
        "source=${localWorkspaceFolder}/data,target=/workspace/data,type=bind"
    ],
    "postCreateCommand": "echo 'Container setup complete!'", // 创建后的初始化命令
    "postStartCommand": "echo 'Container started!'",       // 启动后的初始化命令
    "postAttachCommand": "echo 'Attached to container!'",  // 连接到容器后的初始化命令
    "runArgs": [                                     // Docker 运行参数
        "--network", "host",
        "--memory", "4g"
    ],
    "containerEnv": {                               // 容器环境变量
        "DEBUG": "1",
        "NODE_ENV": "development"
    },
    "shutdownAction": "none"                        // 关闭 VS Code 时的容器行为
}
```

### 配置选项详细说明

1. **name**: 容器的名称，在 VS Code 中显示。

2. **image**: 使用的 Docker 镜像名称。指定已有的镜像，你可以用 `image` 指定，也可以用 `dockerFile` 或 `build` 选项来定义构建镜像的方式。

3. **workspaceFolder**: 容器内的工作目录，代码将挂载到这个目录中。

4. **remoteUser**: 容器中的默认用户。如果使用 `vscode` 用户，可以确保 VS Code 和容器内的用户权限匹配。

5. **settings**: 自定义 VS Code 的设置，调整终端、Python 解释器等配置。

6. **extensions**: 自动安装的 VS Code 扩展，可以在容器启动时预安装这些扩展。

7. **forwardPorts**: 将容器内的端口转发到主机上，方便调试和访问应用程序。

8. **mounts**: 附加的卷挂载配置，可以将主机上的目录挂载到容器内。例如，将主机的 `data` 目录挂载到容器的 `/workspace/data`。

9. **postCreateCommand**: 容器创建后执行的命令，通常用于初始化开发环境，例如安装依赖项。

10. **postStartCommand**: 容器启动后执行的命令，类似于 `postCreateCommand`，但在每次启动时都会执行。

11. **postAttachCommand**: 当 VS Code 连接到容器时执行的命令，通常用于附加配置或确认连接成功。

12. **runArgs**: Docker 运行参数，可以用于设置网络、内存等容器参数。

13. **containerEnv**: 容器环境变量，设置容器启动时的环境变量。

14. **shutdownAction**: 关闭 VS Code 时的容器行为，`none` 表示容器保持运行，其他选项如 `stopContainer` 会停止容器。

### 使用示例

将这个 `devcontainer.json` 文件放在你的项目的 `.devcontainer` 目录中，然后在 VS Code 中使用 **Remote - Containers** 插件启动容器。VS Code 会根据配置文件设置容器环境，自动安装必要的扩展，并且根据你的设置进行相应的初始化。

这种配置方式可以帮助你创建一致且可重复的开发环境，避免了每次开发时重新配置环境的问题。