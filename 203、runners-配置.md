您可以更改 GitLab Runner 和registered runners的行为。

为此，您需要修改一个名为 的文件config.toml，该文件使用[TOML](https://github.com/toml-lang/toml)格式。

当您更改大多数选项时，GitLab Runner 不需要重新启动。这包括部分中的[[runners]]参数和全局部分中的大多数参数，除了listen_address. 如果跑步者已经注册，则无需再次注册。

GitLab Runner 每 3 秒检查一次配置修改，并在必要时重新加载。GitLab Runner 还会重新加载配置以响应SIGHUP信号。

您可以config.toml在以下位置找到该文件：

* /etc/gitlab-runner/当 GitLab Runner 以 root 身份执行时在 *nix 系统上（这也是服务配置的路径）
* ~/.gitlab-runner/当 GitLab Runner 以非 root 身份执行时，在 *nix 系统上
* ./在其他系统上



参考:
[Advanced configuration](https://docs.gitlab.com/runner/configuration/advanced-configuration.html)