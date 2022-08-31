# 1、Process是一个可以执行终端命令的类
我们给Process扩展一个便捷方法执行终端命令

```
extension Process {
    
    /// 执行命令
    /// - Parameters:
    ///   - launchPath: 命令路径
    ///   - arguments: 命令参数
    ///   - currentDirectoryPath: 命令执行目录
    ///   - environment: 环境变量
    /// - Returns: 返回执行结果
    static func executable(launchPath:String,
                           arguments:[String],
                           currentDirectoryPath:String? = nil,
                           environment:[String:String]? = nil)->Pipe{
        let process = Process()
        process.launchPath = launchPath
        process.arguments = arguments
        if let environment = environment {
            process.environment = environment
        }
        if let currentDirectoryPath = currentDirectoryPath {
            process.currentDirectoryPath = currentDirectoryPath
        }
        let pipe = Pipe()
        process.standardOutput = pipe
        process.launch()
        return pipe
    }
}
```

# 2、xcodebuild命令
* 查看xcodebuild简洁用法
```
xcodebuild -usage
```
* 查看已安装的SDK
```
xcodebuild -showsdks
```

* 查看安装的版本号
```
xcodebuild
-version
[-sdk [<sdkfullpath>|<sdkname>] [<infoitem>] ]
```

* 查看项目中的Targets、Configurations和Schemes
```
xcodebuild
-list
[[-project <projectname>]|[-workspace <workspacename>]]
```

* Archive
```
xcodebuild
archive -archivePath <archivePath>
-project <projectName>
-scheme <schemeName> #从-list命令中获取
-configuration < Debug|Release>
-sdk <sdkName> #sdkName可从showsdks命令中获取
```

* Archive
```
xcodebuild
archive -archivePath <archivePath>
-project <projectName>
-scheme <schemeName> #从-list命令中获取
-configuration < Debug|Release>
-sdk <sdkName> #sdkName可从showsdks命令中获取
```

* 导出 Archive
```
xcodebuild
-exportArchive
-archivePath <xcarchivepath>
-exportPath <destinationpath>
-exportOptionsPlist <plistpath>#这个plist文件可以通过打一次ipa包里面去获取，然后根据需求修改
```
* exportLocalizations
```
xcodebuild
-exportLocalizations
-localizationPath <path>
-project <projectname>
[-exportLanguage <targetlanguage>...]
```

* importLocalizations
```
xcodebuild
-importLocalizations
-localizationPath <path>
-project <projectname>
```

## 可选命令

可选命令 | 说明 | 谷歌翻译
-- | -- | --
-usage | print brief usage | 查看xcodebuild简洁的用法
-help | print complete usage | 查看帮助
-verbose | provide additional status output | 提供额外的状态输出
-license | show the Xcode and SDK license agreements | 显示Xcode和SDK许可协议
-checkFirstLaunchStatus | Check if any First Launch tasks need to be performed | 检查是否有任何初启动任务需要执行
-project NAME | build the project NAME | 编译项目名称，例如:xcodebuild -project XXX.xcodeproj
-target NAME | build the target NAME | 编译目标名称
-targets | build all targets | 编译全部目标
-workspace NAME | build the workspace NAME | 编译工作空间名称
-scheme NAME | build the scheme NAME | 编译计划名称
-configuration NAME | use the build configuration NAME for building each target | 为构建每一个目标使用build配置名称
-xcconfig PATH | apply the build settings defined in the file at PATH as overrides | 在PATH作为替代应用文件中定义的构建设置
-arch ARCH | build each target for the architecture ARCH; this will override architectures defined in the project | 建立每个目标的架构ARCH;这将覆盖在项目中定义的架构
-sdk SDK | use SDK as the name or path of the base SDK when building the project | 使用指定的SDK编译项目
-toolchain NAME | use the toolchain with identifier or name NAME | 使用工具链与标识或名称
-destination DESTINATIONSPECIFIER | use the destination described by DESTINATIONSPECIFIER (a comma-separated set of key=value pairs describing the destination to use) | 使用由目标说明（用逗号分隔的一系列的key =描述目的地使用值对）中描述的目的地
-destination-timeout TIMEOUT | wait for TIMEOUT seconds while searching for the destination device | 等待TIMEOUT秒，而搜索的目标设备
-parallelizeTargets | build independent targets in parallel | 建立并行独立目标
-jobs NUMBER | specify the maximum number of concurrent build operations | 指定并发生成操作的最大数量
-dry-run | do everything except actually running the commands | 做一切，除了实际运行的命令
-hideShellScriptEnvironment | don't show shell script environment variables in build log | 不显示在构建日志shell脚本中的环境变量
-showsdks | display a compact list of the installed SDKs | 显示已安装的SDK的列表
-showBuildSettings | display a list of build settings and values | 显示构建设置和值的列表
-list | lists the targets and configurations in a project, or the schemes in a workspace | 列出了在一个工作空间中的一个项目的目标和配置，或方案
-find-executable NAME | display the full path to executable NAME in the provided SDK and toolchain | 在所提供的SDK和工具链显示的完整路径可执行文件名称
-find-library NAME | display the full path to library NAME in the provided SDK and toolchain | 在所提供的SDK和工具链显示的完整路径库名
-version | display the version of Xcode; with -sdk will display info about one or all installed SDKs | 显示的Xcode的版本;与-sdk将显示一个或所有已安装的SDK信息
-enableAddressSanitizer YES/NO | turn the address sanitizer on or off when testing | 测试时打开或关闭地址过滤
-resultBundlePath PATH | specifies the directory where a result bundle describing what occurred will be placed | 指定在描述什么发生了捆绑的结果将被放置的目录
-derivedDataPath PATH | specifies the directory where build products and other derived data will go | 指定的目录中生成产品和其他衍生数据会
-archivePath PATH | specifies the directory where any created archives will be placed, or the archive that should be exported | 被指定任何创建的档案将被放置的目录，或应导出存档
-exportArchive | specifies that an archive should be exported | 指定归档应导出
-exportOptionsPlist PATH | specifies a path to a plist file that configures archive exporting | 指定用于配置归档导出plist文件的路径
-enableCodeCoverage YES/NO | turn code coverage on or off when testing | 打开代码覆盖率或关闭时的测试
-exportPath PATH | specifies the destination for the product exported from an archive | 指定从存档导出的产品的目标
-skipUnavailableActions | specifies that scheme actions that cannot be performed should be skipped instead of causing a failure | 指定不能执行计划的行动应被跳过而不是导致失败
-exportLocalizations | exports completed and outstanding project localizations | 出口完成优秀项目本地化
-importLocalizations | imports localizations for a project, assuming any necessary localized resources have been created in Xcode | 进口本地化项目，假设任何必要的本地化资源在Xcode中已创建
-localizationPath | specifies a path to XLIFF localization files | 指定XLIFF本地化文件路径
-exportLanguage | specifies multiple optional ISO 639-1 languages included in a localization export | 规定包括在本地化出口多个可选ISO 639-1语言

# 3、使用 SPM 搭建开发或者直接使用xcode的创建一个命令行程序项目

```
$ mkdir SwiftCommandLineTool
$ cd SwiftCommandLineTool
$ swift package init --type executable
```
最后一行的 type executable 参数将告诉 SPM，我们想创建一个 CLI，而不是一个 Framework。

## 封装一个打包上传相关的工具
```
extension String{
    func appPath(_ value:String) -> String {
        if self.hasSuffix("/") {
            return self + value
        }
        return self + "/" + value
    }
}
struct IpaTool {
    
    struct Output {
        var pipe:Pipe
        var readData:String
        init(pipe:Pipe) {
            self.pipe = pipe
            self.readData = String(data: pipe.fileHandleForReading.readDataToEndOfFile(), encoding: String.Encoding.utf8) ?? ""
        }
    }
    enum Configuration:String {
        case debug = "Debug"
        case release = "Release"
    }
    
    var workspace:String{
        projectPath.appPath("\(projectName).xcworkspace")
    }
    ///scheme
    var scheme:String
    ///Debug|Release
    var configuration:Configuration
    ///编译产物路径
    var xcarchive:String{
        exportIpaPath.appPath("\(projectName).xcarchive")
    }
    ///配置文件路径
    var exportOptionsPlist:String
    ///导出ipa包的路径
    var exportIpaPath:String
    ///项目路径
    let projectPath:String
    ///项目名称
    let projectName:String
    ///存放打包目录
    let packageDirectory:String
    ///蒲公英_api_key
    let pgyerKey:String
    
    ///
    /// - Parameters:
    ///   - projectPath: 项目路径
    ///   - configuration: Debug|Release
    ///   - exportOptionsPlist: 配置文件Plist的路径
    ///   - pgyerKey: 上传蒲公英的key
    /// - Throws: 抛出错误
    init(projectPath:String,
      configuration:Configuration,
      exportOptionsPlist:String,
      pgyerKey:String) throws {
     self.projectPath = projectPath
     self.configuration = configuration
     self.exportOptionsPlist = exportOptionsPlist
     self.pgyerKey = pgyerKey
     let manager = FileManager.default
     var allFiles = try manager.contentsOfDirectory(atPath: projectPath)
     projectName = allFiles.first(where: { $0.hasSuffix(".xcodeproj")  })?.components(separatedBy: ".").first ?? ""
     packageDirectory = NSHomeDirectory()
         .appPath("Desktop/\(projectName)_ipa")
     
     allFiles = try manager.contentsOfDirectory(atPath: projectPath.appPath("\(projectName).xcodeproj/xcshareddata/xcschemes")
     )
     scheme = allFiles[0].components(separatedBy: ".").first ?? ""
     let formatter = DateFormatter()
     formatter.dateFormat = "yyyy-MM-dd HH:mm:ss"
     exportIpaPath = packageDirectory.appPath(formatter.string(from: Date()))
 }
}
```

## 封装执行clean，archive，exportArchive
```
extension IpaTool{
    /// 执行 xcodebuild clean
    func clean()->Output{
        let arguments = ["clean",
                         "-workspace",
                         workspace,
                         "-scheme",
                         scheme,
                         "-configuration",
                         configuration.rawValue,
                         "-quiet",
                        ]
        return Output(pipe: Process.executable(launchPath: "/usr/bin/xcodebuild", arguments: arguments))
    }
    /// 执行 xcodebuild archive
    func archive()->Output{
        let arguments = ["archive",
                         "-workspace",
                         workspace,
                         "-scheme",
                         scheme,
                         "-configuration",
                         configuration.rawValue,
                         "-archivePath",
                         xcarchive,
                         "-quiet",
                        ]
        return Output(pipe: Process.executable(launchPath: "/usr/bin/xcodebuild", arguments: arguments))
    }
    /// 执行 xcodebuild exportArchive
    func exportArchive()->Output{
        let arguments = ["-exportArchive",
                         "-archivePath",
                         xcarchive,
                         "-configuration",
                         configuration.rawValue,
                         "-exportPath",
                         exportIpaPath,
                         "-exportOptionsPlist",
                         exportOptionsPlist,
                         "-quiet",
                        ]
        return Output(pipe: Process.executable(launchPath: "/usr/bin/xcodebuild", arguments: arguments))
    }
}
```

### 准备工作完成，我们现在来编写打包代码

```
do{
    let ipaTool = try IpaTool(projectPath: "项目路径",
                          configuration: .debug,
                          exportOptionsPlist: "ExportOptions.plist文件路径",
                          pgyerKey: "xxxxxx")
    
    print(ipaTool)
    print("执行clean")
    var output = ipaTool.clean()
    if output.readData.count > 0 {
        print("执行失败clean error = \(output.readData)")
        exit(-1)
    }
    print("执行archive")
    output = ipaTool.archive()
    if !FileManager.default.fileExists(atPath: ipaTool.xcarchive) {
        print("执行失败archive error = \(output.readData)")
        exit(-1)
    }
    print("执行exportArchive")
    output = ipaTool.exportArchive()
    
    if !FileManager.default.fileExists(atPath: ipaTool.exportIpaPath.appPath("\(ipaTool.scheme).ipa")) {
        print("执行失败exportArchive error =\(output.readData)")
        exit(-1)
    }
    print("导出ipa成功\(ipaTool.exportIpaPath)")
}catch{
    print(error)
}
```

注意projectPath使用自己项目路径，exportOptionsPlist建议先手动打一次包来获取

## 运行结果

```
IpaTool(scheme: "xxx", configuration: SwiftCommandLineTool.IpaTool.Configuration.debug, exportOptionsPlist: "/Users/xxx/Desktop/xxx_ipa/2021-06-03 09:48:40/ExportOptions.plist", exportIpaPath: "/Users/xxx/Desktop/xxx_ipa/2021-06-07 13:59:21", projectPath: "/Users/xxx/xxx_ios", projectName: "xxx", packageDirectory: "/Users/xxx/Desktop/xxx_ipa", pgyerKey: "51895949ad44dcc3934f47c17aa0c0e5")
执行clean
执行archive
执行exportArchive
导出ipa成功/Users/xxx/Desktop/xxx_ipa/2021-06-07 13:59:21
Program ended with exit code: 0
```

## 把ipa包上传蒲公英
1、在Package.swift

```
let package = Package(
    name: "SwiftCommandLineTool",
    platforms: [.macOS("10.12")],
    dependencies: [
        .package(name: "Alamofire",
                 url: "https://github.com/Alamofire/Alamofire.git",
                 from: "5.4.3")
    ],
    targets: [
        .target(
            name: "SwiftCommandLineTool",
            dependencies: ["Alamofire"]),
        .testTarget(
            name: "SwiftCommandLineToolTests",
            dependencies: ["SwiftCommandLineTool","Alamofire"]),
    ]
)


```
4、给IpaTool添加一个上传ipa的函数

```
//上传蒲公英
    func update(){
       
        let ipaPath = exportIpaPath.appPath("\(scheme).ipa")
        
        let upload = AF.upload(multipartFormData: { formdata in
            formdata.append(pgyerKey.data(using: .utf8)!, withName: "_api_key")
            formdata.append(URL(fileURLWithPath: ipaPath), withName: "file")
        }, to: URL(string: "https://www.pgyer.com/apiv2/app/upload")!)
        
        var isExit = true
        let queue = DispatchQueue(label: "queue")
        upload.uploadProgress(queue: queue) { progress in
            let p = Int((Double(progress.completedUnitCount) / Double(progress.totalUnitCount)) * 100)
            print("上传进度:\(p)%")
        }
        upload.responseData(queue:queue) { dataResponse in
            switch dataResponse.result {
            case .success(let data):
                let result = String(data: data, encoding: .utf8) ?? ""
                print("上传成功:\(result)")
            case .failure(let error):
                print("上传失败: \(error)")
            }
            isExit = false
        }
        //使用循环换保证命令行程序,不会死掉
        while isExit {
            Thread.sleep(forTimeInterval: 1)
        }
    }
```

```
print("导出ipa成功\(ipaTool.exportIpaPath)")
print("开始上传蒲公英")
ipaTool.update()
```

上传文件的时候使用DispatchQueue.main命令行程序还是会死掉，所以加了一个while循环来保证程序不死

5、一般我们的项目中用了CocoaPods我们打包的时候要执行一下pod相关的命令

```
 // pod install
    func podInstall()->Output{
        var environment = [String:String]()
        /*
         添加环境变量LANG = en_US.UTF-8
         否则这个错误
         [33mWARNING: CocoaPods requires your terminal to be using UTF-8 encoding.
         Consider adding the following to ~/.profile:
         export LANG=en_US.UTF-8
         */
        environment["LANG"] = "en_US.UTF-8"
        /*
         添加环境变量PATH = /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin:/Users/xxx/.rvm/bin
         终端运行 echo $PATH 获取
         否则这个错误
         [1mTraceback[m (most recent call last):
         9: from /usr/local/bin/pod:23:in `<main>'
         8: from /usr/local/bin/pod:23:in `load'
         7: from /Library/Ruby/Gems/2.6.0/gems/cocoapods-1.10.1/bin/pod:55:in `<top (required)>'
         6: from /Library/Ruby/Gems/2.6.0/gems/cocoapods-1.10.1/lib/cocoapods/command.rb:49:in `run'
         5: from /Library/Ruby/Gems/2.6.0/gems/cocoapods-1.10.1/lib/cocoapods/command.rb:140:in `verify_minimum_git_version!'
         4: from /Library/Ruby/Gems/2.6.0/gems/cocoapods-1.10.1/lib/cocoapods/command.rb:126:in `git_version'
         3: from /Library/Ruby/Gems/2.6.0/gems/cocoapods-1.10.1/lib/cocoapods/executable.rb:143:in `capture_command'
         2: from /Library/Ruby/Gems/2.6.0/gems/cocoapods-1.10.1/lib/cocoapods/executable.rb:117:in `which!'
         1: from /Library/Ruby/Gems/2.6.0/gems/cocoapods-1.10.1/lib/cocoapods/executable.rb:117:in `tap'
     /Library/Ruby/Gems/2.6.0/gems/cocoapods-1.10.1/lib/cocoapods/executable.rb:118:in `block in which!': [1m[31m[!] Unable to locate the executable `git`[0m ([1;4mPod::Informative[m[1m)[m
         */
        environment["PATH"] = "/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin:/Users/xxx/.rvm/bin"
        /*
         添加环境变量CP_HOME_DIR = NSHomeDirectory().appending("/.cocoapods")
         我的cocoapods安装在home目录所以使用这个,
         你们可以在访达->前往文件夹...-> ~/.cocoapods,来获取路径
         否则这个错误
         Analyzing dependencies
         Cloning spec repo `cocoapods` from `https://github.com/CocoaPods/Specs.git`
         [!] Unable to add a source with url `https://github.com/CocoaPods/Specs.git` named `cocoapods`.
         You can try adding it manually in `/var/root/.cocoapods/repos` or via `pod repo add`.
         */
        environment["CP_HOME_DIR"] = NSHomeDirectory().appending("/.cocoapods")
        let pipe = Process.executable(launchPath: "/usr/local/bin/pod",
                                    arguments: ["install"],
                                    currentDirectoryPath: projectPath,
                                    environment: environment)
        return Output(pipe: pipe)
    }
```