您可以更改 GitLab Runner 和registered runners的行为。

为此，您需要修改一个名为 的文件config.toml，该文件使用[TOML](https://github.com/toml-lang/toml)格式。

当您更改大多数选项时，GitLab Runner 不需要重新启动。这包括部分中的[[runners]]参数和全局部分中的大多数参数，除了listen_address. 如果跑步者已经注册，则无需再次注册。

GitLab Runner 每 3 秒检查一次配置修改，并在必要时重新加载。GitLab Runner 还会重新加载配置以响应SIGHUP信号。

您可以config.toml在以下位置找到该文件：

* /etc/gitlab-runner/当 GitLab Runner 以 root 身份执行时在 *nix 系统上（这也是服务配置的路径）
* ~/.gitlab-runner/当 GitLab Runner 以非 root 身份执行时，在 *nix 系统上
* ./在其他系统上

## 全局部分

这些设置是全局的。它们适用于所有跑步者。

环境 | 描述
-- | --
concurrent | 限制在所有注册的跑步者中可以同时运行的作业数量。每个[[runners]]部分都可以定义自己的限制，但该值会为所有这些值的组合设置最大值。例如，值10表示不超过 10 个作业可以同时运行。0禁止。如果您使用此值，则运行程序进程将退出并出现严重错误。查看此设置如何与 Docker Machine 执行器（用于自动缩放）一起使用。
log_level | 定义日志级别。选项有debug、info、warn、error、fatal和panic。此设置的优先级低于命令行参数--debug、-l或设置的级别--log-level。
log_format | 指定日志格式。选项有runner、text和json。此设置的优先级低于命令行参数设置的格式--log-format。默认值为runner。
check_interval | 定义新作业检查之间的间隔长度（以秒为单位）。默认值为3。如果设置为0或更低，则使用默认值。
sentry_dsn | 启用对 Sentry 的所有系统级错误的跟踪。
listen_address | <host>:<port>定义Prometheus 指标 HTTP 服务器应该监听的地址 ( )。


参考:
[Advanced configuration](https://docs.gitlab.com/runner/configuration/advanced-configuration.html)