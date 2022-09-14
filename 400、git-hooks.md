## git hooks
git hooks是一些自定义的脚本，用于控制git工作的流程，分为客户端钩子和服务端钩子。

### 一、客户端钩子
客户端钩子分为很多种。 下面把它们分为：提交工作流钩子、电子>邮件工作流钩子和其它钩子。
主要介绍提交工作流钩子：
* pre-commit
* prepare-commit-msg
* commit-msg
* post-commit

![hooks_two](https://user-images.githubusercontent.com/17972497/190078085-4d129e68-c18f-487f-a012-5a133a32d001.png)


#### pre-commit(常用)

在键入提交信息前运行。 它用于检查即将提交的快照。

例如，

* 检查是否有所遗漏
* 确保测试运行
* 以及核查代码
 
如果该钩子以非零值退出，Git 将放弃此次提交，不过你可以用 `git commit --no-verify` 来绕过这个环节。 

你可以利用该钩子，来检查:
* 代码风格是否一致（运行类似 lint 的程序）
* 尾随空白字符是否存在（自带的钩子就是这么做的）
* 新方法的文档是否适当。

#### prepare-commit-msg

在启动提交信息编辑器之前，默认信息被创建之后运行。 

它允许你编辑提交者所看到的默认信息。 

该钩子接收一些选项：

* 存有当前提交信息的文件的路径
* 提交类型和修补提交的提交的 SHA-1 校验。

它对一般的提交来说并没有什么用；然而对那些会自动产生默认信息的提交，如:

* 提交信息模板
* 合并提交
* 压缩提交
* 修订提交等非常实用

你可以结合提交模板来使用它，动态地插入信息。

#### commit-msg（常用）

接收一个参数，此参数即上文提到的，存有当前提交信息的临时文件的路径。 

如果该钩子脚本以非零值退出，Git 将放弃提交，因此，可以用来在提交通过前验证项目状态或提交信息。

#### post-commit

>在整个提交过程完成后运行。 

它不接收任何参数，但你可以很容易地通过运行 `git log -1 HEAD` 来获得最后一次的提交信息。 

该钩子一般用于通知之类的事情。


### 二、服务端钩子

除了客户端钩子，作为系统管理员，你还可以使用若干服务器端的钩子对项目强制执行各种类型的策略。 这些钩子脚本在推送到服务器之前和之后运行。 推送到服务器前运行的钩子可以在任何时候以非零值退出，拒绝推送并给客户端返回错误消息，还可以依你所想设置足够复杂的推送策略。

钩子包括：

* pre-receive
* update
* post-receive。

#### pre-receive

处理来自客户端的推送操作时，最先被调用的脚本是 pre-receive。 它从标准输入获取一系列被推送的引用。如果它以非零值退出，所有的推送内容都不会被接受。 你可以用这个钩子阻止对引用进行非快进（non-fast-forward）的更新，或者对该推送所修改的所有引用和文件进行访问控制。

#### update

update 脚本和 pre-receive 脚本十分类似，不同之处在于它会为每一个准备更新的分支各运行一次。 假如推送者同时向多个分支推送内容，pre-receive 只运行一次，相比之下 update 则会为每一个被推送的分支各运行一次。 它不会从标准输入读取内容，而是接受三个参数：引用的名字（分支），推送前的引用指向的内容的 SHA-1 值，以及用户准备推送的内容的 SHA-1 值。 如果 update 脚本以非零值退出，只有相应的那一个引用会被拒绝；其余的依然会被更新。

#### post-receive。

post-receive 挂钩在整个过程完结以后运行，可以用来更新其他系统服务或者通知用户。 它接受与 pre-receive 相同的标准输入数据。 它的用途包括给某个邮件列表发信，通知持续集成（continous integration）的服务器， 或者更新问题追踪系统（ticket-tracking system） —— 甚至可以通过分析提交信息来决定某个问题（ticket）是否应该被开启，修改或者关闭。 该脚本无法终止推送进程，不过客户端在它结束运行之前将保持连接状态， 所以如果你想做其他操作需谨慎使用它，因为它将耗费你很长的一段时间。

### 三、git hooks 安装

当你用`git init`初始化一个新版本库时，Git 默认会在这个目录中放置一些示例脚本，进入`.git/hooks`后会看到一些hooks的官方示例，他们都是以`.sample`结尾的文件名。


### 四、git hooks存储位置

git hooks被存储在Git目录下的.hooks子目录中，即绝大部分项目中的`.git/hooks`。

```
../project/.git/hooks
```

### 五、git hooks示例

`.git/hooks`目录下的示例脚本除了本身可以被调用外，它们还透露了被触发时所传入的参数。 

所有的示例都是shell脚本，其中一些还混杂了Perl代码，不过，任何正确命名的可执行脚本都可以正常使用 —— 你可以用Ruby或 Python，或任何你熟悉的语言编写它们。

```
cd .git/hooks/
```

git init后生成的示例脚本，如下图

```
applypatch-msg.sample     pre-merge-commit.sample
commit-msg.sample         pre-push.sample
fsmonitor-watchman.sample pre-rebase.sample
post-commit               pre-receive.sample
post-update.sample        prepare-commit-msg.sample
pre-applypatch.sample     push-to-checkout.sample
pre-commit                update.sample
pre-commit.sample

```

### 六、调用 git hooks

Git 默认会放置一些脚本样本在这个目录中，除了可以作为挂钩使用，这些样本本身是可以独立使用的。所有的样本都是shell脚本，其中一些还包含了Perl的脚本。不过，任何正确命名的可执行脚本都可以正常使用 ，也可以用Ruby或Python，或其他脚本语言。

上图是git 初始化的时候生成的默认钩子，已包含了大部分可以使用的钩子，但是 .sample 拓展名防止它们默认被执行。为了安装一个钩子，你只需要去掉 .sample 拓展名。或者你要写一个新的脚本，你只需添加一个文件名和上述匹配的新文件，去掉.sample拓展名。把一个正确命名且可执行的文件放入 Git 目录下的 hooks子目录中，可以激活该挂钩脚本，之后他一直会被 Git 调用。

##### 一个简单的 Hooks 例子

使用shell 这里尝试写一个简单的钩子，安装一个 prepare-commit-msg 钩子。去掉脚本的 .sample 拓展名，在文件中加上下面这两行：

```
#!/bin/sh

echo "# Please include a useful commit message!" > $1
```

钩子需要能被执行，所以如果你创建了一个新的脚本文件，你需要修改它的文件权限。比如说，为了确保prepare-commit-msg可执行，运行下面这个命令：

```
钩子需要能被执行，所以如果你创建了一个新的脚本文件，你需要修改它的文件权限。比如说，为了确保prepare-commit-msg可执行，运行下面这个命令：
```

接下来你每次运行git commit时，你会看到默认的提交信息都被替换了。

内置的样例脚本是非常有用的参考资料，因为每个钩子传入的参数都有非常详细的说明（不同钩子不一样）。

### 七、钩子的作用域

对于任何Git仓库来说钩子都是本地的，而且它不会随着git clone一起复制到新的仓库。而且，因为钩子是本地的，任何能接触得到仓库的人都可以修改。在开发团队中维护钩子是比较复杂的，因为.git/hooks目录不随你的项目一起拷贝，也不受版本控制影响。一个简单的解决办法是把你的钩子存在项目的实际目录中（在.git外）。这样你就可以像其他文件一样进行版本控制。

作为备选方案，Git同样提供了一个模板目录机制来更简单地自动安装钩子。每次你使用 git init 或 git clone 时，模板目录文件夹下的所有文件和目录都会被复制到.git文件夹。




参考：

[git 原理分析与使用进阶](https://www.taijicoder.com/2020/06/01/git-fundamentals-and-pro-usages/?from=groupmessage&isappinstalled=0)

[理解git的存储结构设计](https://segmentfault.com/a/1190000020248641)

[深入Git索引（一）：索引文件结构篇](https://zhuanlan.zhihu.com/p/76634986)

[一文讲透 Git 底层数据结构和原理](https://mp.weixin.qq.com/s/p-BKKYg-aIu1eYFxBCb5eg)

[Git 内部原理](https://zhangyuqing.me/progit/html/zh/ch9_4.html)

[Git hooks 在iOS开发的应用](https://www.jianshu.com/p/1626e5be3a91)

[Clang](http://clang.llvm.org/doxygen/files.html)

[iOSCodeChecker](https://github.com/xilankong/IosCodeChecker)

[Git 教程](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)

[iOS Code Review - Objective-C代码静态分析](https://www.jianshu.com/p/d663bec34a21)