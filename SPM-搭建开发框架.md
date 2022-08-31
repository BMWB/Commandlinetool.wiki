为了开发 command line tool（CLI），我们需要创建一个新的文件夹，并使用 swift package manager（SPM）来初始化项目

```
$ mkdir CommandLineTool 
$ cd CommandLineTool  
$ swift package init --type executable
```
最后一行的 type executable 参数将告诉 SPM，我们想创建一个 CLI，而不是一个 Framework。

## 项目里的文件

在 SPM 初始化项目后，我们会得到如下的一个文件夹结构

```
.  
├── Package.swift  
├── README.md  
├── Sources  
│   └── CommandLineTool  
│       └── main.swift  
└── Tests  
    ├── CommandLineToolTests  
    │   ├── CommandLineToolTests.swift  
    │   └── XCTestManifests.swift  
    └── LinuxMain.swift
```

## 其中有几个需要关心的文件
* Package.swift 文件：用于描述当前 Package 的信息及其依赖，需要记住的是，在 SPM 的世界里，不再有 Pod 的概念，与之对应概念是 Package，而 CLI 本身也是一个 Package
* main.swift 文件：这个文件在 Sources 目录下，它代表整个命令行工具的入口，另外记住不要更换这个文件的名字！
* Tests 文件夹：这个文件夹是用于放置测试代码的。
* .gitignore 文件：通过这个文件，git 会自动忽略 SPM 生成的 build 文件夹（.build 目录）以及 Xcode Project

## 将代码划分为 framework 和 executable

我的一个个人建议是，在一开始就最好将源代码分成两个模块，一个是 framework 模块，一个是 executable 模块。
这样做的原因有 2 点：

* 会让测试变得更加容易
* 让你的命令行工具也可以作为其他工具依赖的 Package

## 具体怎么做呢？
首先，我们要保证 Sources 目录下有两个文件夹，一个用于存放 executable 相关的逻辑，一个用于存放 framework 相关的逻辑，就像下面一样：

```
$ cd Sources
$ mkdir CommandLineToolCore
```
SPM 的一个非常好的方面是，它使用文件系统作为它的处理依据，也就是说，只要采用上述操作提供的文件结构，就等于定义了两个模块。
紧接着，我们在 Package.swift 里定义了两个target， 一个是 CommandLineTool 模块，一个是 CommandLineToolCore

```
import PackageDescription

let package = Package(
    name: "CommandLineTool",
    platforms: [
        .macOS(.v10_12)
    ],
    // 添加下面9-10行
    products: [
        .executable(name: "CommandLineTool", targets: ["CommandLineTool"])
    ],
    
    dependencies: [
        .package(
            url: "https://github.com/johnsundell/files.git",
            from: "4.2.0"
        ),
        .package(url: "https://github.com/JohnSundell/Releases.git", from: "5.0.0"),
        .package(url: "https://github.com/JohnSundell/ShellOut.git", from: "2.0.0"),
        .package(url: "https://github.com/JohnSundell/Require.git", from: "2.0.0"),
//        .package(url: "https://github.com/Alamofire/Alamofire.git",
//                         from: "5.6.2")
    ],
    targets: [
        // Targets are the basic building blocks of a package. A target can define a module or a test suite.
        // Targets can depend on other targets in this package, and on products in packages this package depends on.
        .executableTarget(
            name: "CommandLineTool",
            dependencies: ["CommandLineToolCore","SwiftIpaTool"]),
        .target(name: "SwiftIpaTool"),
        .target(name: "CommandLineToolCore",
                dependencies: [.product(name: "Files", package: "files"),
                               "Releases",
                               "ShellOut",
                               "Require"]),
        .testTarget(
            name: "CommandLineToolTests",
            dependencies: ["CommandLineTool","CommandLineToolCore",.product(name: "Files", package: "files")]),
    ]
)

```

通过上面这种方式，我们让 executable 模块依赖了 framework 模块。

## 构建 Xcode 项目

为了能方便的运行和调试代码，我们还需要使用配套的开发工具！
好消息是 SPM 可以根据文件信息自动创建 Xcode 工程，这意味着我们可以使用 Xcode 来开发 CLI 了。
而且在 .gitignore 中会自动忽略这个工程项目，这同时意味着，我们不需要更新 Xcode Project 文件，也不需要担心这类文件的冲突问题，只需要通过下面的命令即可完成工程文件的生成。
```
$ swift package generate-xcodeproj
```

记得需要在根目录下执行上面的命令，另外在执行过程中会得到一个 warning，让我们暂且忽略它，在后面我们会将其修复！