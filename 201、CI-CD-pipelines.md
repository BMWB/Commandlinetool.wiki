pipelines 是持续集成、交付和部署的顶级组件。

pipelines 包括：

* 工作，它定义了要做什么。例如，编译或测试代码的作业。
* 阶段，定义何时运行作业。例如，在编译代码的阶段之后运行测试的阶段。
作业由[runners](https://docs.gitlab.com/ee/ci/runners/index.html)执行。如果有足够的并发运行者，同一阶段的多个作业将并行执行。

如果一个阶段中的所有作业都成功，​​则 pipelines 将进入下一个阶段。

如果一个阶段中的任何作业失败，则（通常）不会执行下一个阶段，并且 pipelines 会提前结束。

一般来说，pipelines 是自动执行的，一旦创建就不需要干预。但是，有时您也可以手动与管道交互。

一个典型的管道可能包含四个阶段，按以下顺序执行：

* 一个build舞台，有一个工作叫做compile.
* 一个test阶段，有两个作业称为test1和test2。
* 一个staging舞台，有一个工作叫做deploy-to-stage.
* 一个production舞台，有一个工作叫做deploy-to-prod.