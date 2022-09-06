管道配置从作业开始。作业是文件的最基本元素.gitlab-ci.yml。

Jobs是：

* 用约束来定义，说明它们应该在什么条件下执行。
* [script](https://docs.gitlab.com/ee/ci/yaml/index.html#script)具有任意名称且必须至少包含子句的顶级元素。
* 可以定义的数量不受限制。

例如:
```
job1:
  script: "execute-script-for-job1"

job2:
  script: "execute-script-for-job2"
```

上面的示例是最简单的 CI/CD 配置，具有两个单独的作业，其中每个作业执行不同的命令。当然，命令可以直接执行代码（./configure;make;make install）或在存储库中运行脚本（test.sh）。

job由[runners](https://docs.gitlab.com/ee/ci/runners/index.html)拾取并在跑步者的环境中执行。重要的是每个作业彼此独立运行。

查看管道中的作业
访问管道时，您可以查看该管道的相关作业。

## 单击单个作业会显示其作业日志，并允许您：

* 取消作业。
* 重试作业。
* 清除作业日志

### 查看项目中的所有作业
要查看项目中运行的作业的完整列表：

1. 在顶部栏上，选择Menu > Projects并找到该项目。
2. 在左侧边栏上，选择CI/CD > Jobs。