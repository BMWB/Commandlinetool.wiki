# 使用 SPM 搭建开发框架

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

# 开始动手

## 定义程序入口

为了能够在命令行和测试用例中方便的运行我们的代码，我们最好不要在 main.swift 中添加过多的逻辑，而是通过程序调用的方式唤起 framework 中的主逻辑。
为了实现这样的目的，我们需要创建一个名为 CommandLineTool.swift 的文件，将其放在 framework 模块中（Sources/CommandLineToolCore），它里面的内容如下

```
import Foundation

public final class CommandLineTool {
    private let arguments: [String]

    public init(arguments: [String] = CommandLine.arguments) { 
        self.arguments = arguments
    }

    public func run() throws {
        print("Hello world")
    }
}
```

同时在 main.swift 中添加 run() 方法

```
import CommandLineToolCore

let tool = CommandLineTool()

do {
    try tool.run()
} catch {
    print("Whoops! An error occurred: \(error)")
}
```

## Hello，World

让我们用命令行看看执行效果吧！不在在真正的运行前，我们还需要完成编译工作，让我们在根目录下执行 swift build 吧，然后再执行 swift run 命令。

```
$ swift build
$ swift run
> Hello world
```

## 增加依赖

除非你正在构建一些十分“特殊”的东西，否则你会发现自己需要为你的命令行工具添加一些依赖关系，毕竟有好用的轮子为啥不用呢？
任何 Swift Package 都可以被添加为依赖项，只需在 Package.swift 中指定它。

```
// swift-tools-version: 5.6
// The swift-tools-version declares the minimum version of Swift required to build this package.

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
上面我添加了对 Files 组件的依赖，它可以让我们在 Swift 中轻松处理文件和文件夹的相关操作。在后面的教程中，我们将使用它在当前文件夹中创建一个文件。

## 安装/更新依赖

一旦我们声明了新的依赖关系，只需要求 SPM 解析新的依赖关系并安装它们，然后重新生成 Xcode 项目即可。

```
$ swift package update
$ swift package generate-xcodeproj
```

## 参数解析

让我们修改一下 CommandLineTool.swift 里的内容。
将其从打印 Hello, World 的逻辑变为根据命令行参数创建文件的逻辑

```
import Foundation
import Files

public final class CommandLineTool {
    private let arguments: [String]

    public init(arguments: [String] = CommandLine.arguments) { 
        self.arguments = arguments
    }

    public func run() throws {
        guard arguments.count > 1 else {
            throw Error.missingFileName
        }
        
        // The first argument is the execution path
        let fileName = arguments[1]

        do {
            try Folder.current.createFile(at: fileName)
        } catch {
            throw Error.failedToCreateFile
        }
    }
}

public extension CommandLineTool {
    enum Error: Swift.Error {
        case missingFileName
        case failedToCreateFile
    }
}
```

# 编写单测

我们几乎已经准备好发布这个命令行工具了，但在这样做之前，我们还是需要通过编写一些测试来确保它真正的按照预期工作。
由于我们之前将整个项目划分成了 framework 和 executable 的结果，所以测试将变得十分容易。我们所要做的就是以程序调用的方式运行它，并断言它创建了一个具有指定名称的文件。

首先在 Package.swift 文件中添加一个测试模块，在你的 target 数组中添加以下内容。

```
.testTarget(
    name: "CommandLineToolTests",
    dependencies: ["CommandLineToolCore", "Files"]
)
```

最后，重新生成 Xcode 项目。

```
$ swift package generate-xcodeproj
```

再次打开 Xcode 项目，跳到 CommandLineToolTests.swift 中，添加以下内容。

```
import Foundation
import XCTest
import Files
import CommandLineToolCore

class CommandLineToolTests: XCTestCase {
    func testCreatingFile() throws {
        // Setup a temp test folder that can be used as a sandbox
        let tempFolder = Folder.temporary
        let testFolder = try tempFolder.createSubfolderIfNeeded(
            withName: "CommandLineToolTests"
        )

        // Empty the test folder to ensure a clean state
        try testFolder.empty()

        // Make the temp folder the current working folder
        let fileManager = FileManager.default
        fileManager.changeCurrentDirectoryPath(testFolder.path)

        // Create an instance of the command line tool
        let arguments = [testFolder.path, "Hello.swift"]
        let tool = CommandLineTool(arguments: arguments)

        // Run the tool and assert that the file was created
        try tool.run()
        XCTAssertNotNil(try? testFolder.file(named: "Hello.swift"))
    }
}
```

此外，还可以添加另一个测试，以验证在没有给定文件名或文件创建失败时是否抛出了正确的错误。
要运行测试，只需在命令行上运行 swift test 即可。

# 安装工具

现在我们已经构建并测试了我们的命令行工具！下面开始，我们会尝试安装它，并使它能够在任何地方运行。
要做到这一点，需要在 swift build 后面增加 release 的配置，也就是 -c relase 参数，然后将编译后的二进制文件移到 /usr/local/bin。

```
$ swift build -c release
$ cd .build/release
$ cp -f CommandLineTool /usr/local/bin/commandlinetool
```

# 调试技巧

命令行大多是需要输入参数的，所以在实际的开发过程中，我们如何在 Xcode 里添加入参呢？
首先，在 Xcode 的 Toolbar 中，我们点击 choose scheme 面板中的 Edit Scheme... 按钮
![640](https://user-images.githubusercontent.com/17972497/187639400-2f7c77f1-f2e6-4744-b38c-ec45069aa0ad.jpeg)

在弹出的界面中点击左侧 Run 面板，并继续点击右侧的 Argument 的 Tab 按钮，
我们会看到如下的界面，此时我们可以在 Arguments Passed On Launch 中添加命令行所需的参数，例如这里我们添加了一个 Hello.swift 的参数。

![640-2](https://user-images.githubusercontent.com/17972497/187639493-dde19f89-202f-43d1-b53e-53a499f95764.jpeg)

此时，我们再次通过 CMD+R 的方式运行程序，就会在构建产物的目录中，看到生成的 Hello.swift 文件

![640-3](https://user-images.githubusercontent.com/17972497/187639596-7eec4680-5ce7-48af-b780-cc411fbbe99e.jpeg)

# 发布到Mint
* 首先你需要安装 Mint
```
brew install mint
```
* 只需要在 Package.swift中添加以下代码

```
// 添加下面9-10行
    products: [
        .executable(name: "CommandLineTool", targets: ["CommandLineTool"])
    ],
```
然后再运行下面命令
```
sudo  mint install BMWB/Commandlinetool@0.0.3
```
参考：
[使用 Swift 编写 CLI 工具的入门教程](https://mp.weixin.qq.com/s/tX8LPjmGLEV9IT1_smMQBw)