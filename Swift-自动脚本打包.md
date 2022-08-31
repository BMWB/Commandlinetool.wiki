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

# 可选命令

<br class="Apple-interchange-newline">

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

<p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><br></p><br class="Apple-interchange-newline">