要更改构建系统的行为，请在[项目编辑器](https://help.apple.com/xcode/mac/10.0/#/devdab46c612)的 Build Settings 窗格中配置[构建设置](https://help.apple.com/xcode/mac/10.0/#/dev382dac089)。Xcode 根据您的项目配置提供默认构建设置，因此仅在必要时更改构建设置。

![bs_search](https://user-images.githubusercontent.com/17972497/188878506-a39fdf07-515d-497d-8466-eb2afaa0f846.png)

# 1、Architectures(架构配置)

### 1.1 Architectures 
>ARCHS

将为其构建产品的体系结构列表。这通常设置为平台提供的预定义构建设置。如果指定了多个架构，则会生成通用二进制文件。

例子：
```
    ARCHS = arm64
    ARCHS_STANDARD = arm64 armv7
    ARCHS_STANDARD_32_64_BIT = armv7 arm64
    ARCHS_STANDARD_32_BIT = armv7
    ARCHS_STANDARD_64_BIT = arm64
    ARCHS_STANDARD_INCLUDING_64_BIT = arm64 armv7
    ARCHS_UNIVERSAL_IPHONE_OS = armv7 arm64
```

### 1.2 Additional SDKs 
>ADDITIONAL_SDKS

任何稀疏 SDK 的位置，应分层在Base SDK (SDKROOT)指定的位置之上。如果列出了多个 SDK，则第一个具有最高优先级。此设置中指定的每个 SDK 都应该是“稀疏”SDK，例如，不是整个 macOS 版本的 SDK。


### 1.3 Base SDK 
>SDKROOT

构建期间使用的基础 SDK 的名称或路径。该产品将根据位于指定 SDK 中的头文件和库构建。此路径将添加到所有搜索路径，并将通过环境传递给编译器和链接器。可以在附加 SDK (ADDITIONAL_SDKS)设置中指定附加 SDK。

例子：
```
SDKROOT = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS15.5.sdk

```


### 1.4 Build Active Architecture Only 
>ONLY_ACTIVE_ARCH

如果启用，则仅构建活动架构。

如果为Yes，则仅编译当前指定Device的ARM处理器指令集。 当未指定特定设备（例如"Generic Device"运行目标）或者设置为No进行编译时，将编译"Valid Architectures"与"Architectures"交集的内容。

例子：
```
ONLY_ACTIVE_ARCH = NO
```


### 1.5 Supported Platforms 
>SUPPORTED_PLATFORMS

可以使用基础 SDK 的受支持平台列表。如果可以使用不同的 SDK 为多个平台构建产品，则使用此设置。

例子:

```
 SUPPORTED_PLATFORMS = iphonesimulator iphoneos
```


### 1.6 Valid Architectures 
>VALID_ARCHS

实际应该为其构建目标的架构的空格分隔列表。对于每个目标，这与Architectures (ARCHS)中指定的列表相交，并构建结果集。这允许个别目标选择退出特定架构的构建。如果生成的架构集为空，则不会生成可执行文件。

例子：
```
VALID_ARCHS = arm64 x86_64

```

# 2、Assets(按需加载资源配置)

### 2.1 Asset Pack Manifest URL Prefix 
>ASSET_PACK_MANIFEST_URL_PREFIX

如果设置为空字符串以外的任何内容，则AssetPackManifest.plist文件中的每个 URL 都将包含此字符串，并附加资产包的名称。如果未设置，AssetPackManifest.plist则将根据资产包的构建位置形成适当的 URL。前缀字符串不会以任何方式转义或引用，因此任何必要的转义都必须是 URL 字符串的一部分。此设置仅影响AssetPackManifest.plist文件中的 URL — 它不影响资产包在本地文件系统中的构建位置。

### 2.2 Embed Asset Packs In Product Bundle 
>EMBED_ASSET_PACKS_IN_PRODUCT_BUNDLE

将所有构建的资产包嵌入到产品包中。由于这抵消了 On Demand Resources 功能的性能优势，因此它仅在无法使用资产包服务器时用于测试目的。

例子：

```
EMBED_ASSET_PACKS_IN_PRODUCT_BUNDLE = NO

```

### 2.3 Enable On Demand Resources 
>ENABLE_ON_DEMAND_RESOURCES

如果启用，标记的资产（文件和资产目录条目）将根据其标签组合内置到资产包中。未标记的资源被正常处理。

例子：

```
ENABLE_ON_DEMAND_RESOURCES = YES
```


### 2.4 On Demand Resources Initial Install Tags 
>ON_DEMAND_RESOURCES_INITIAL_INSTALL_TAGS

定义了一组初始 On Demand Resources 标签，这些标签将与您的应用程序一起下载和安装。

### 2.5 On Demand Resources Prefetch Order 
>ON_DEMAND_RESOURCES_PREFETCH_ORDER

安装您的应用程序后，这定义了一组应下载的按需资源标签。这些标签是在您的应用程序初始安装后下载的，并将按照列表中提供的标签从第一个到最后的顺序下载。

## 3、Build Locations(编译路径配置)

### 3.1 Build Products Path 
>SYMROOT

执行构建时放置所有产品的路径。通常，此路径不是针对每个目标设置的，而是针对每个项目或每个用户设置的。默认情况下，此设置为$(PROJECT_DIR)/build。

例子：
```
SYMROOT = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products

```

### 3.2 Intermediate Build Files Path 
>OBJROOT

在构建期间将放置中间文件的路径。中间文件包括生成的源文件、目标文件等。Shell 脚本构建阶段也可以在此处放置和访问文件。通常，此路径不是针对每个目标设置的，而是针对每个项目或每个用户设置的。默认情况下，此设置为$(PROJECT_DIR)/build。

例子：
```
OBJROOT = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex

```


### 3.3 Precompiled Headers Cache Path 
>SHARED_PRECOMPS_DIR

在构建期间放置预编译前缀头文件的路径。默认为$(OBJROOT)/SharedPrecompiledHeaders. 使用公共位置允许在多个项目之间共享预编译的头文件。

例子：
```
SHARED_PRECOMPS_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/PrecompiledHeaders

```

# 4、Build Options(编译配置)

### 4.1 Always Embed Swift Standard Libraries	
>ALWAYS_EMBED_SWIFT_STANDARD_LIBRARIES

始终将Swift标准库嵌入目标App中，即使目标不包含任何Swift代码。 例如，如果目标正在嵌入其他包含Swift的App，或者目标是不包含Swift但正在测试包含Swift的App的测试目标，则应启用此功能。 此设置仅适用于打包App，不适用于独立的二进制App。

例子：
```
ALWAYS_EMBED_SWIFT_STANDARD_LIBRARIES = NO

```

### 4.2 Build Libraries for Distribution	
>BUILD_LIBRARY_FOR_DISTRIBUTION

确保为发布而构建您的库。 对于Swift，这支持库的演变和模块接口文件的生成。

例子：
```
BUILD_LIBRARY_FOR_DISTRIBUTION = NO

```

### 4.3 Build Variants	
>BUILD_VARIANTS

将生成的链接二进制文件的构建变体列表。 默认情况下，仅生成普通变体。 其他常见的值包括调试和配置文件。

例子：
```
BUILD_VARIANTS = normal

```


### 4.4 Compiler for C/C++/Objective-C 
>GCC_VERSION
>
用于C，C ++和Objective-C的编译器。

例子：
```
GCC_VERSION = com.apple.compilers.llvm.clang.1_0

```


### 4.5 Debug Information Format	
>DEBUG_INFORMATION_FORMAT

release的调试信息的类型。

例子：
```
DEBUG_INFORMATION_FORMAT = dwarf-with-dsym

```


### 4.6 Enable Bitcode	
>ENABLE_BITCODE

激活此设置表示目标或项目应在编译期间为支持它的平台和体系结构生成位码。 对于存档版本，将在链接的二进制文件中生成位代码，以提交到App Store。 对于其他构建，编译器和链接器将检查代码是否符合生成位代码的要求，但不会生成实际的位代码。

```
ENABLE_BITCODE = NO

```


### 4.7 Enable Index-While-Building Functionality	
>MTL_ENABLE_INDEX_STORE

控制编译器在构建时是否应发出索引数据。


### 4.8 Enable Previews	
>ENABLE_PREVIEWS

如果启用，则将使用适合支持预览的选项来构建产品。

### 4.9 Enable Testability	
>ENABLE_TESTABILITY

激活此设置后，将使用适合于运行自动化测试的选项来构建产品，例如使专用接口可用于测试。 这可能导致测试的运行速度比未启用可测试性的测试慢。

```
ENABLE_TESTABILITY = NO

```

### 4.10 Enable Testing Search Paths	
>ENABLE_TESTING_SEARCH_PATHS

指定构建系统是否应添加针对XCTest进行编译和链接所需的搜索路径。 如果目标是单元测试目标，或者目标明确链接到XCTest框架，则默认情况下启用此设置。

```
ENABLE_TESTING_SEARCH_PATHS = NO

```


### 4.12 Excluded Source File Names	>EXCLUDED_SOURCE_FILE_NAMES

模式列表（由fnmatch(3)定义）指定在目标构建阶段中处理文件时要明确排除的源文件名（另请参见包含的源文件名(INCLUDED_SOURCE_FILE_NAMES)）。 此设置可用于定义复杂的过滤器，应根据其他构建设置为其构建阶段中的文件； 例如，*。$（CURRENT_ARCH）.c值可用于根据所构建的体系结构排除特定文件。

```
EXCLUDED_SOURCE_FILE_NAMES = FLEX*

```

### 4.13 Generate Profiling Code	
>GENERATE_PROFILING_CODE

激活此设置将导致编译器和链接器生成性能分析代码。 例如，GCC将生成适用于gprof(1)的代码。

```
GENERATE_PROFILING_CODE = NO
```
### 4.14 Included Source File Names	
>INCLUDED_SOURCE_FILE_NAMES

模式列表（由fnmatch(3)定义）指定在目标构建阶段处理文件时显式包括的源文件的名称。 仅当与“排除的源文件名”（EXCLUDED_SOURCE_FILE_NAMES）结合使用时，此设置才有用，并且可用于定义复杂的过滤器，应针对该过滤器来构建阶段中的文件以响应其他构建设置。


### 4.15 Precompiled Header Uses Files From Build Directory	
>PRECOMPS_INCLUDE_HEADERS_FROM_BUILT_PRODUCTS_DIR

此设置可更好地控制项目之间共享预编译的前缀头文件。 默认情况下，如果构建目录不在项目目录中，则Xcode假定前缀头文件可能包含来自构建目录的头文件。 Xcode无法提前确定这一点，因为在需要信息时其他项目可能尚未内置到共享构建目录中。
    
如果前缀文件从不包含构建目录中的文件，则可以将其设置为NO，以改善预编译头的共享。 如果前缀确实使用了项目目录中构建目录中的文件，则可以将其设置为YES，以避免意外共享，否则可能导致构建失败。

```
PRECOMPS_INCLUDE_HEADERS_FROM_BUILT_PRODUCTS_DIR = YES

```

### 4.16 Require Only App-Extension-Safe API	
>APPLICATION_EXTENSION_API_ONLY

启用后，这将导致编译器和链接器禁止使用应用程序扩展不可用的API，并不允许链接到尚未启用此设置的情况下构建的框架。

```
APPLICATION_EXTENSION_API_ONLY = NO

```

### 4.17 Scan All Source Files for Includes	
>SCAN_ALL_SOURCE_FILES_FOR_INCLUDES

激活此设置将导致在计算依赖关系图时扫描所有源文件以查找包含（例如，头文件）的包含文件，在这种情况下，如果更改了包含文件，则下次包含该文件的目标文件被重建时，将重新构建包含文件。 内置的。 通常，仅扫描某些类型的文件，例如C语言源文件。
    
如果您的项目包含不寻常类型的文件（使用自定义生成规则进行编译），则此设置很有用。

```
SCAN_ALL_SOURCE_FILES_FOR_INCLUDES = NO

```

### 4.18 Validate Built Product
>VALIDATE_PRODUCT

如果启用，则在构建过程中对产品执行验证检查。

```
VALIDATE_PRODUCT = YES

```
### 4.20 Validate Workspace 
>VALIDATE_WORKSPACE

如果启用，则在构建过程中对工作区配置执行验证检查。

```
VALIDATE_WORKSPACE = NO

```

### 4.21 Validate Workspace - Ignored Frameworks	
>VALIDATE_WORKSPACE_SKIPPED_SDK_FRAMEWORKS

在工作空间验证器中要禁止使用过时警告和缺少框架错误的框架名称列表。

# 5、Deployment(部署配置)

### 5.1 Additional Strip Flags 
>STRIPFLAGS

剥离构建的链接产品时要传递的附加标志。

### 5.2 Alternate Install Group 
>ALTERNATE_GROUP

在备用权限文件 (ALTERNATE_PERMISSIONS_FILES)设置下列出的文件的组名或 gid 。
    
```
ALTERNATE_GROUP = staff
```

### 5.3 Alternate Install Owner 
>ALTERNATE_OWNER
在备用权限文件 (ALTERNATE_PERMISSIONS_FILES)设置下列出的文件的所有者名称或 uid 。
```

ALTERNATE_OWNER = admin

```

### 5.4 Alternate Install Permissions 
>ALTERNATE_MODE

用于备用权限文件 (ALTERNATE_PERMISSIONS_FILES)设置下列出的文件的权限。
```
ALTERNATE_MODE = u+w,go-w,a+rX

```

### 5.5 Alternate Permissions Files 
>ALTERNATE_PERMISSIONS_FILES

应用了备用所有者、组和权限的文件列表。

### 5.6 Deployment Location 
>DEPLOYMENT_LOCATION

如果启用，除了已构建产品文件夹之外，构建产品将放置在其安装位置。

```
DEPLOYMENT_LOCATION = NO
```
### 5.7 Deployment Postprocessing 
>DEPLOYMENT_POSTPROCESSING

如果启用，则表示应剥离二进制文件并将文件模式、所有者和组信息设置为标准值。

```
DEPLOYMENT_POSTPROCESSING = NO
```

### 5.8 Install Group 
>INSTALL_GROUP

组名称或gid已安装产品。

```
INSTALL_GROUP = staff

```

### 5.9 Install Owner 
>INSTALL_OWNER

所有者名称或uid已安装产品的名称。

```
INSTALL_OWNER = admin
```

### 5.10 Install Permissions 
>INSTALL_MODE_FLAG

用于已安装产品文件的权限。

```
INSTALL_MODE_FLAG = u+w,go-w,a+rX

```

### 5.11 Installation Build Products Location 
>DSTROOT

执行安装构建时所有产品将植根的路径。例如，要在系统上正确安装您的产品，请将此路径设置为/. 默认为/tmp/$(PROJECT_NAME).dst防止测试安装构建意外覆盖最终安装路径中的有效和需要的数据。

通常，此路径不是针对每个目标设置的，而是在执行xcodebuild install. 在特殊情况下也可以在构建配置中设置。

```
DSTROOT = /tmp/ManagerZP.dst

```

### 5.12 Installation Directory 
>INSTALL_PATH

安装构建产品的目录。此路径由Installation Build Products Location (DSTROOT) 前置。

```
INSTALL_PATH = /Applications
```

### 5.13 Resources Targeted Device Family 
>RESOURCES_TARGETED_DEVICE_FAMILY)

当资源复制需要与默认目标设备不同时，覆盖目标设备系列 (TARGETED_DEVICE_FAMILY) 。

### 5.14 Skip Install 
>SKIP_INSTALL

如果启用，即使部署位置处于活动状态，也不要安装构建的产品。

```
SKIP_INSTALL = NO
```

### 5.15 Strip Debug Symbols During Copy 
>COPY_PHASE_STRIP

指定在构建期间复制的二进制文件（例如在 Copy Bundle Resources 或 Copy Files 构建阶段）是否应去除调试符号。它不会导致目标的链接产品被剥离 - 为此使用剥离链接产品 (STRIP_INSTALLED_PRODUCT)。

```
COPY_PHASE_STRIP = NO
```

### 5.16 Strip Linked Product 
>STRIP_INSTALLED_PRODUCT

如果启用，则在执行部署后处理时，构建的链接产品将被去除符号。

```
 STRIP_INSTALLED_PRODUCT = YES
```

### 5.17 Strip Style 
>STRIP_STYLE

要在构建的链接产品上执行的符号剥离级别。默认值由目标的产品类型定义。

* 所有符号：完全剥离二进制文件，删除符号表和重定位信息。all, -s
* 非全局符号：去除非全局符号，但保存外部符号。non-global, -x
* 调试符号：去除调试符号，但保存局部和全局符号。debugging, -S

```
STRIP_STYLE = all
```

### 5.18 Strip Swift Symbols 
>STRIP_SWIFT_SYMBOLS

调整由 STRIP_STYLE 设置指定的符号剥离级别，以便在剥离构建的链接产品时，将删除所有 Swift 符号。
```
STRIP_SWIFT_SYMBOLS = YES
```
### 5.20 Targeted Device Family 
>TARGETED_DEVICE_FAMILY

UIDeviceFamily构建系统使用选定的设备为它添加到目标Info.plist文件的键设置正确的值。这也将 --target-device 标志驱动到 actool，它确定在 iOS 平台的目录编译期间选择的惯用语。

```
TARGETED_DEVICE_FAMILY = 1
```

# 6、Headers(头文件配置)

### 6.1 Run unifdef on Product Headers 
>COPY_HEADERS_RUN_UNIFDEF

unifdef(1)如果启用，标头在复制到产品时会通过工具运行。

```
COPY_HEADERS_RUN_UNIFDEF = NO
```

### 6.2 Unifdef Flags for Product Headers 
>COPY_HEADERS_UNIFDEF_FLAGS

unifdef(1)指定调用该工具以复制标头时要传递的标志。除非启用在产品标题上运行 unifdef (COPY_HEADERS_RUN_UNIFDEF)，否则此设置无效。


# 7、Kernel Module(核心模块配置)

### 7.1 Module Identifier 
>MODULE_NAME
这是生成的存根中列出的内核模块的标识符。这仅在构建内核扩展时使用。

### 7.2 Module Start Routine 
>MODULE_START

这定义了内核模块启动例程的名称。这仅在构建内核扩展时使用。

### 7.3 Module Stop Routine 
>MODULE_STOP

这定义了内核模块停止例程的名称。这仅在构建内核扩展时使用。

### 7.4 Module Version 
>MODULE_VERSION

这是生成的存根中列出的内核模块的版本。这仅在构建内核扩展时使用


# 8、Linking(文件链接配置)

### 8.1 Bundle Loader 
>BUNDLE_LOADER

指定将加载被链接的捆绑输出文件的可执行文件。根据指定的可执行文件检查捆绑包中未定义的符号，就好像它是捆绑包所链接的动态库之一一样。

### 8.2 Compatibility Version 
>DYLIB_COMPATIBILITY_VERSION

确定生成的库、包或框架二进制文件的兼容性版本。有关分配动态库版本号的详细信息，请参阅动态库编程主题中的动态库设计指南。

### 8.3 Current Library Version 
>DYLIB_CURRENT_VERSION

此设置定义项目构建的任何框架的当前版本。与当前项目版本 (CURRENT_PROJECT_VERSION)一样，该值必须是整数或浮点数，例如57or 365.8。默认情况下，它设置为$(CURRENT_PROJECT_VERSION)。有关分配动态库版本号的详细信息，请参阅动态库编程主题中的动态库设计指南。

### 8.4 Dead Code Stripping 
>DEAD_CODE_STRIPPING

激活此设置会导致将-dead_strip标志传递给ld(1)viacc(1)以打开死代码剥离。

```

DEAD_CODE_STRIPPING = YES

```

### 8.5 Display Mangled Names 
>LINKER_DISPLAYS_MANGLED_NAMES

激活此设置会导致链接器显示 C++ 符号的错位名称。通常不建议这样做，但打开它可以帮助诊断和解决 C++ 链接错误。

```
LINKER_DISPLAYS_MANGLED_NAMES = NO
```

### 8.6 Don't Dead-Strip Inits and Terms 
>PRESERVE_DEAD_CODE_INITS_AND_TERMS

激活此设置，与死代码剥离 (DEAD_CODE_STRIPPING) ( -dead_strip) 选项结合使用，会导致将-no_dead_strip_inits_and_terms标志传递给ld(1)via cc(1)，以禁用初始化和终止例程的死代码剥离。如果没有上述死代码剥离 (DEAD_CODE_STRIPPING)选项，则不应使用此选项。

```
PRESERVE_DEAD_CODE_INITS_AND_TERMS = NO
```

### 8.7 Dynamic Library Install Name 
>LD_DYLIB_INSTALL_NAME

在动态库中设置内部install path( )。LC_ID_DYLIB链接到该库的任何客户端都将记录该路径，作为dyld定位该库的方式。如果未指定此选项，则将使用-o路径。构建动态库以外的任何产品时，将忽略此设置。请参阅动态库编程主题。

### 8.8 Dynamic Library Install Name Base 
>DYLIB_INSTALL_NAME_BASE

为动态库中的内部install path( )设置基值。LC_ID_DYLIB这将与EXECUTABLE_PATH结合形成完整的安装路径。直接设置动态库安装名称 (LD_DYLIB_INSTALL_NAME)将覆盖此设置。此设置默认为目标的安装目录 (INSTALL_PATH)。在构建动态库以外的任何产品时，它会被忽略。

### 8.9 Exported Symbols File 
>EXPORTED_SYMBOLS_FILE

这是列出要导出的符号的文件的项目相对路径。有关ld -exported_symbols_list导出符号的详细信息，请参阅。

### 8.10 Generate Position-Dependent Executable 
>LD_NO_PIE

激活此设置将阻止 Xcode 构建与位置无关 (PIE) 的主可执行文件。当面向 macOS 10.7 或更高版本时，PIE 是主要可执行文件的默认设置，因此激活此设置将改变该行为。当面向 OS X 10.6 或更早版本时，或者为 i386 构建时，PIE 不是默认设置，因此激活此设置没有任何作用。

您不能从.o使用-mdynamic-no-pic. 使用 PIE 意味着代码生成不太理想，但地址随机化增加了一些安全性。

```
LD_NO_PIE = NO
```
### 8.11 Initialization Routine 
>INIT_ROUTINE

这是用于初始化的例程的名称。

### 8.12 Link With Standard Libraries 

>LINK_WITH_STANDARD_LIBRARIES

启用此设置后，编译器驱动程序将自动将其标准库传递给链接器以在链接期间使用。如果需要，此标志可用于禁用与标准库的链接，然后可以将各个库作为其他链接器标志 (OTHER_LDFLAGS)传递。

```
LINK_WITH_STANDARD_LIBRARIES = YES
```

### 8.13 Mach-O Type 
>MACH_O_TYPE

此设置确定生成的二进制文件的格式以及在构建其他二进制文件时如何链接它。有关二进制类型的信息，请参阅Mach-O 编程主题中的构建 Mach-O 文件。

* 可执行文件：可执行文件和独立二进制文件，无法链接。mh_execute
* 动态库：动态库在构建时链接并在需要时自动加载。mh_dylib
* Bundle： Bundle 库在运行时显式加载。mh_bundle
* 静态库：静态库在构建时链接并在执行时加载。staticlib
* 可重定位目标文件：目标文件是在构建时链接的单模块文件。mh_object

```
MACH_O_TYPE = mh_execute
```

### 8.14 Order File 
>ORDER_FILE

更改函数和数据布局顺序的文件路径。

对于输出文件中的每个部分，该部分中在订单文件中指定的任何符号都将移动到其部分的开头，并按照与订单文件中相同的顺序进行布局。订单文件是每行一个符号名称的文本文件。以 a 开头的行#是注释。符号名称可以选择在其目标文件叶子名称和冒号（例如，foo.o:_foo）前面。这对于出现在多个文件中的静态函数/数据很有用。符号名称也可以可选地以体系结构开头（例如，ppc:_foo或ppc:foo.o:_foo）。这使您能够拥有一个适用于多种架构的订单文件。可以通过在订单文件中引用字符串来对文字 C 字符串进行排序（例如，"Hello, world\n"）。

通常，您不应在调试或开发配置中指定订单文件，因为这会使链接的二进制文件对调试器的可读性降低。仅在发布或部署配置中使用它们。

```
ORDER_FILE = ./ManagerZP.order
```

### 8.15 Other Librarian Flags 
>OTHER_LIBTOOLFLAGS

此设置中定义的选项将传递给存档库管理器的所有调用，用于生成静态库。

### 8.16 Other Linker Flags 
>OTHER_LDFLAGS

此设置中定义的选项被传递给链接器的调用。

```
OTHER_LDFLAGS =  -ObjC -l"AFNetworking" -l"Aspects" -l"AutoCoding" -l"BlocksKit" -l"CacheKit" -l"DZBasic" -l"DZInterfaces" -l"DZLogin" -l"DZModels" -l"DZNetwork" -l"DZSetting" -l"DZURLRoutes" -l"DZUserData" -l"FLAnimatedImage" -l"FMDB" -l"FlexLib" -l"HMSegmentedControl" -l"JXCategoryView" -l"KZAPM" -l"KZAltmanManager" -l"KZExtensions" -l"KZLogger" -l"KZModelCast" -l"KZMqttSDK" -l"KZODR" -l"KZPerformanceWolf" -l"KZPhotosBrowser" -l"KZTools" -l"KZURLCache" -l"KZWebImage" -l"MJRefresh" -l"Mantle" -l"Masonry" -l"ProtocolBuffers" -l"SDWebImage" -l"SQLCipher" -l"SSZipArchive" -l"SVProgressHUD" -l"UIAlertView+Blocks" -l"WeChatSDK" -l"WeiboSDK" -l"Yoga" -l"c++" -l"iconv" -l"icucore" -l"lottie-ios" -l"opencore-amrnb" -l"resolv" -l"snappy" -l"sqlite3" -l"stdc++" -l"xml2" -l"z" -framework "AMapFoundationKit" -framework "AMapSearchKit" -framework "ATAuthSDK" -framework "AVFoundation" -framework "Accelerate" -framework "App" -framework "CoreFoundation" -framework "CoreGraphics" -framework "CoreImage" -framework "CoreLocation" -framework "CoreMedia" -framework "CoreTelephony" -framework "CoreText" -framework "CoreVideo" -framework "FMDB" -framework "Flutter" -framework "FlutterPluginRegistrant" -framework "Foundation" -framework "GLKit" -framework "GT3Captcha" -framework "ImageIO" -framework "MAMapKit" -framework "MSDKDns" -framework "MetricKit" -framework "MobileCoreServices" -framework "NebulaRtcSDK" -framework "NebulaUploadSDK" -framework "Network" -framework "OpenGLES" -framework "Photos" -framework "PhotosUI" -framework "QuartzCore" -framework "Security" -framework "SystemConfiguration" -framework "TXLiteAVSDK_UGC" -framework "TencentCloudHuiyanSDKFace" -framework "Toast" -framework "TuringShieldCamRisk" -framework "UIKit" -framework "VideoToolbox" -framework "WebKit" -framework "WebP" -framework "YTCommonLiveness" -framework "YTFaceAlignmentTinyLiveness" -framework "YTFaceDetectorLiveness" -framework "YTFaceLiveReflect" -framework "YTFaceTrackerLiveness" -framework "YTPoseDetector" -framework "ZPFaceLiveDetectSDK" -framework "ZPIMSDK" -framework "ZPRTCSDK" -framework "du" -framework "flutter_keyboard_visibility" -framework "fluttertoast" -framework "iflyMSC" -framework "image_gallery_saver" -framework "mars" -framework "path_provider_ios" -framework "sqflite" -framework "tnnliveness" -framework "zp-sdk-eagle-eye" -framework "zp-sdk-matrix" -framework "zp-sdk-transport" -framework "zp-sdk-utils" -ObjC
```

### 8.17 Path to Link Map File 

>LD_MAP_FILE_PATH

此设置定义了在激活写入链接映射文件 (LD_GENERATE_MAP_FILE)设置时链接器写入的映射文件的路径。默认情况下，将为每个体系结构和构建变体编写一个单独的文件，这些文件将在 Intermediates 目录中为要链接其产品的目标生成。

```
LD_MAP_FILE_PATH = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/ManagerZP-LinkMap-normal-arm64.txt
```

### 8.18 Perform Single-Object Prelink 
>GENERATE_MASTER_OBJECT_FILE

激活此设置将导致由目标构建的目标文件被预链接ld -r到单个目标文件中，然后该目标文件将链接到最终产品中。这对于强制链接器在构建静态库之前解析符号并将目标文件链接到单个模块中很有用。此外，可以将一组单独的链接标志应用于预链接，从而允许对例如导出的符号进行额外控制。

```
GENERATE_MASTER_OBJECT_FILE = NO
```

### 8.19 Prelink libraries 

>PRELINK_LIBS

执行单对象预链接时要传递的其他库。

### 8.20 Preserve Private External Symbols 
>KEEP_PRIVATE_EXTERNS

激活此设置将保留私有外部符号，而不是将它们变成静态符号。执行单对象预链接时也遵守此设置。

```
KEEP_PRIVATE_EXTERNS = NO
```

### 8.21 Quote Linker Arguments 
>LD_QUOTE_LINKER_ARGUMENTS_FOR_COMPILER_DRIVER

此设置控制是否应使用 引用链接器的参数-Xlinker。默认情况下，Xcode 通过调用用于在目标中构建源文件的编译器驱动程序来调用链接器，并且传递-Xlinker给引号参数将导致编译器驱动程序将它们传递给链接器（而不是试图在司机）。默认情况下，此设置已启用。禁用它会导致 Xcode 不使用-Xlinker将参数传递给链接器。如果目标已指示 Xcode 使用备用链接器（例如，通过将LD设置设置为另一个链接器的路径）并且该备用链接器无法识别-Xlinker.

```
LD_QUOTE_LINKER_ARGUMENTS_FOR_COMPILER_DRIVER = YES
```

### 8.22 Re-Exported Framework Names 
>REEXPORTED_FRAMEWORK_NAMES

应该从构建的库中重新导出其符号的框架名称列表。

### 8.23 Re-Exported Library Paths 
>REEXPORTED_LIBRARY_PATHS

应该从构建的库中重新导出其符号的库路径列表。

### 8.24 Runpath Search Paths 
>LD_RUNPATH_SEARCH_PATHS

这是要添加到runpath正在创建的图像的搜索路径列表的路径列表。在运行时，在搜索加载路径dyld以. 请参阅动态库编程主题。runpath@rpath/

```
LD_RUNPATH_SEARCH_PATHS = /usr/lib/swift  '@executable_path/Frameworks' '@loader_path/Frameworks' @executable_path/Frameworks
```

### 8.25 Separately Edit Symbols 
>fSEPARATE_SYMBOL_EDIT

在要编辑链接产品的符号时激活此设置将导致通过单独调用nmedit(1). 否则，如果可能，将在链接期间进行编辑。


### 8.26 Single-Object Prelink Flags 
>PRELINK_FLAGS

执行单对象预链接时要传递的附加标志。

### 8.27 Symbol Ordering Flags 
>SECTORDER_FLAGS

这些标志通常用于指定在段内对符号进行排序的-sectorder选项，例如ld.

通常，您不应在调试或开发配置中指定符号排序选项，因为这会使链接的二进制文件对调试器的可读性降低。仅在发布或部署配置中使用它们。

### 8.28 Unexported Symbols File 
>UNEXPORTED_SYMBOLS_FILE

文件的项目相对路径，其中列出了不导出的符号。有关ld -exported_symbols_list导出符号的详细信息，请参阅。

### 8.29 Warning Linker Flags 
>WARNING_LDFLAGS

这些标志与链接器调用一起传递，默认情况下将-no_arch_warnings标志提供给链接器以避免在多架构构建期间生成许多警告。

### 8.30 Write Link Map File 
>LD_GENERATE_MAP_FILE
激活此设置将导致链接器将映射文件写入磁盘，其中详细说明了输出图像中的所有符号及其地址。映射文件的路径由链接映射文件的路径 (LD_MAP_FILE_PATH)设置定义。


# 9 Localization(本地化配置)

### 9.1 Localized String Macro Names 
>LOCALIZED_STRING_MACRO_NAMES

用于在源代码中生成本地化字符串的类似 NSLocalizedString 的宏或函数的基本名称。始终考虑 NSLocalizedString 和 CFLocalizedString 的默认基本名称，即使此设置为空。

### 9.2 Localized String Swift UI Support	
>LOCALIZED_STRING_SWIFTUI_SUPPORT

当启用时，从Swift UI传递给Text()初始化器的文本字符串将在本地化导出期间提取。

```
LOCALIZED_STRING_SWIFTUI_SUPPORT = YES
```

# 10、Packaging(打包配置)

### 10.1 Convert Copied Files 
>APPLY_RULES_IN_COPY_FILES

默认情况下，使用 Copy Files 构建阶段复制的文件保持不变。将此设置为TRUE会导致属性列表文件 ( ) 和字符串文件按照属性列表输出编码 (PLIST_FILE_OUTPUT_FORMAT)和字符串文件输出编码 (STRINGS_FILE_OUTPUT_ENCODING).plist的指定进行转换。

```
APPLY_RULES_IN_COPY_FILES = NO
```

### 10.2 Create Info.plist Section in Binary 
>CREATE_INFOPLIST_SECTION_IN_BINARY

启用此设置将在产品的链接二进制文件中创建一个部分，其中包含Info.plist目标的已处理文件。此设置仅适用于命令行工具目标。

```
CREATE_INFOPLIST_SECTION_IN_BINARY = NO
```

### 10.3 Defines Module 
>DEFINES_MODULE

如果启用，产品将被视为定义了自己的模块。这可以在适当的时候自动生成 LLVM 模块映射文件，并允许将产品作为模块导入。

```
DEFINES_MODULE = YES
```
### 10.4 Don't Force Info.plist Generation	
>DONT_GENERATE_INFOPLIST_FILE

如果启用，不要自动生成Info。当Info. plist文件用于包装产品时。plist文件(INFOPLIST_FILE)构建设置为空。

```
DONT_GENERATE_INFOPLIST_FILE = NO
```

### 10.5 Executable Extension 
>EXECUTABLE_EXTENSION

这是用于目标生成的可执行产品的扩展名，具有基于产品类型的默认值。

### 10.6 Executable Prefix 
>EXECUTABLE_PREFIX

用于目标生成的可执行产品的前缀，具有基于产品类型的默认值。

### 10.7 Expand Build Settings in Info.plist File 
>INFOPLIST_EXPAND_BUILD_SETTINGS

展开Info.plist文件中的构建设置。

```
INFOPLIST_EXPAND_BUILD_SETTINGS = YES
```

### Force Package Info Generation 
>GENERATE_PKGINFO_FILE

即使不需要此文件，也强制将PkgInfo文件写入包装的产品。

```
GENERATE_PKGINFO_FILE = YES
```

### Framework Version 
>FRAMEWORK_VERSION

框架包通过将内容放在版本文件夹的子文件夹中进行版本控制，该文件夹具有指向当前版本及其内容的链接。

```
FRAMEWORK_VERSION = A
```

### Info.plist File 
>INFOPLIST_FILE 

包含Info.plist包使用的信息的属性列表文件的项目相对路径。有关信息属性列表文件的详细信息，请参阅运行时配置指南中的信息属性列表文件。

```
INFOPLIST_FILE = ManagerZP/Info.plist
```

### Info.plist Other Preprocessor Flags 
>INFOPLIST_OTHER_PREPROCESSOR_FLAGS 

预处理Info.plist文件时传递给 C 预处理器的其他标志。

### Info.plist Output Encoding 
>INFOPLIST_OUTPUT_FORMAT 

指定输出的输出编码Info.plist。输出编码可以是binary或XML。默认情况下，输出编码将与输入保持不变。

```
INFOPLIST_OUTPUT_FORMAT = binary
```

### Info.plist Preprocessor Definitions 
>INFOPLIST_PREPROCESSOR_DEFINITIONS 

foo格式为或的预处理器宏的空格分隔列表foo=bar。Info.plist预处理文件时使用这些宏。

### Info.plist Preprocessor Prefix File 
>INFOPLIST_PREFIX_HEADER 

预处理文件时隐式包含给定Info.plist文件。给定的路径应该是项目相对路径或绝对路径。

### Module Map File 
>MODULEMAP_FILE 

这是 LLVM 模块映射文件的项目相对路径，该文件定义了编译器的模块结构。如果为空，则会在启用定义模块 (DEFINES_MODULE)时为相应的产品自动生成。

###  Preprocess Info.plist File 
>INFOPLIST_PREPROCESS 

Info.plist使用 C 预处理器预处理文件。

```
INFOPLIST_PREPROCESS = NO
```
### Preserve HFS Data 
>COPYING_PRESERVES_HFS_DATA 
导致资源复制以保留资源分叉和 Finder 信息。

```
COPYING_PRESERVES_HFS_DATA = NO
```

### Private Headers Folder Path 
>PRIVATE_HEADERS_FOLDER_PATH 

在构建期间将私有标头复制到的位置，相对于构建的产品文件夹。
```
PRIVATE_HEADERS_FOLDER_PATH = ManagerZP.app/PrivateHeaders
```

### Private Module Map File 
>MODULEMAP_PRIVATE_FILE 

这是 LLVM 模块映射文件的项目相对路径，该文件定义了私有标头的模块结构。

###  Process Header Files 
>APPLY_RULES_IN_COPY_HEADERS 

```
APPLY_RULES_IN_COPY_HEADERS = NO
```

### Product Bundle Identifier 
>PRODUCT_BUNDLE_IDENTIFIER 

唯一标识捆绑包的字符串。该字符串应为反向 DNS 格式，仅使用字母数字字符 ( A-Z, a-z, 0-9)、点 ( .) 和连字符 ( -)。此值用作已构建捆绑包CFBundleIdentifier中的值。Info.plist

```
PRODUCT_BUNDLE_IDENTIFIER = com.company.title
```

### Product Module Name 
>PRODUCT_MODULE_NAME 

用于为此目标构建的源代码模块的名称，并将用于在实现源文件中导入模块。必须是有效的标识符。

```
PRODUCT_MODULE_NAME = ManagerZP
```
### Product Name 
>PRODUCT_NAME 

这是目标生成的产品的基本名称。

```
PRODUCT_NAME = ManagerZP
```

### Property List Output Encoding 
>PLIST_FILE_OUTPUT_FORMAT 

指定属性列表文件的输出编码 ( .plist)。输出编码可以是binary或XML。默认情况下，输出编码将与输入保持不变。

```
PLIST_FILE_OUTPUT_FORMAT = binary
```

### Public Headers Folder Path 
>PUBLIC_HEADERS_FOLDER_PATH 

在构建期间将公共标头复制到的位置，相对于构建的产品文件夹。

```
PUBLIC_HEADERS_FOLDER_PATH = ManagerZP.app/Headers
```

### Strings File Output Encoding 
>STRINGS_FILE_OUTPUT_ENCODING 

指定要用于字符串文件的编码（默认情况下，输出编码将是 16 位 Unicode）。该值可以是NSStringEncoding，例如由 识别的数值之一NSString，也可以是由 理解的 IANA 字符集名称CFString。如果文件无法转换为指定的编码，操作将失败。

```
STRINGS_FILE_OUTPUT_ENCODING = binary
```

### Wrapper Extension 
>WRAPPER_EXTENSION 

用于产品包装器的扩展，具有基于产品类型的默认值。

```
WRAPPER_EXTENSION = app
```

# Search Paths(搜索路径配置)

### Always Search User Paths (Deprecated) 
>ALWAYS_SEARCH_USER_PATHS 

此设置自 Xcode 8.3 起已弃用，未来版本可能不支持此设置。建议您禁用该设置。

如果启用，#include <header.h>-style 和#include "header.h"-style 指令都会在Header Search Paths (HEADER_SEARCH_PATHS)之前搜索User Header Search Paths (USER_HEADER_SEARCH_PATHS)中的路径。因此，String.h在使用#include <header.h>. 这是使用用户标头搜索路径 (USER_HEADER_SEARCH_PATHS)-iquote中提供的路径的标志来完成的。如果禁用并且您的编译器完全支持单独的用户路径，则只能使用-style 预处理器指令访问用户标头。#include "header.h"

出于向后兼容性的原因，默认情况下启用此设置。强烈建议禁用它。

```
ALWAYS_SEARCH_USER_PATHS = NO
```
### Framework Search Paths 
>FRAMEWORK_SEARCH_PATHS 

这是包含框架的文件夹的路径列表，在编译 C、Objective-C、C++ 或 Objective-C++ 时，编译器将搜索包含或导入的头文件，以及产品使用的框架的链接器。路径由空格分隔，因此任何包含空格的路径都必须正确引用。

```
FRAMEWORK_SEARCH_PATHS =  "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/ATAuthSDK" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/GT3Captcha" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/TencentCloudHuiyanSDKFace" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/du" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/iflyMSC" "/Users/admin/Desktop/DZ/managerzp/Pods/../SPFlutter/Release" "/Users/admin/Desktop/DZ/managerzp/Pods/AMap3DMap" "/Users/admin/Desktop/DZ/managerzp/Pods/AMapFoundation" "/Users/admin/Desktop/DZ/managerzp/Pods/AMapSearch" "/Users/admin/Desktop/DZ/managerzp/Pods/KZLogger/KZLogger" "/Users/admin/Desktop/DZ/managerzp/Pods/KZWebImage/YPWebImage/WebP" "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPIMSDK/zp-sdk-im" "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPRTCSDK/zp-hybrid-rtc" "/Users/admin/Desktop/DZ/managerzp/Pods/MSDKDns" "/Users/admin/Desktop/DZ/managerzp/Pods/NebulaUploadSDK/NebulaUploadSDK" "/Users/admin/Desktop/DZ/managerzp/Pods/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC" "/Users/admin/Desktop/DZ/managerzp/Pods/ZPFaceLiveDetectSDK/ZPFaceLiveDetectSDK" "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-eagle-eye/zp-sdk-eagle-eye" "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-matrix/zp-sdk-matrix" "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-rtc/zp-sdk-rtc" "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-transport/zp-sdk-transport" "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-utils/zp-sdk-utils" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/MSDKDns" /Users/admin/Desktop/DZ/managerzp /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs /Users/admin/Desktop/DZ/managerzp/ManagerZP/Domain/SPSocial/SDKs/tencent /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/iflyMSC /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/GT3 /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/shumeng /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/ATAuth /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/WBCloudReflectionFaceVerify/Libs
```

### Header Search Paths 
>HEADER_SEARCH_PATHS 

这是在编译 C、Objective-C、C++ 或 Objective-C++ 时，编译器要搜索包含或导入的头文件的文件夹路径列表。路径由空格分隔，因此任何带有空格的路径都需要正确引用。

```
HEADER_SEARCH_PATHS =  "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AFNetworking" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Aspects" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AutoCoding" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/BlocksKit" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/CacheKit" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZBasic" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZInterfaces" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZModels" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZNetwork" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZOptional" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZOptionalSwift" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZSetting" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZThirdLib" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZURLRoutes" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZUserData" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FLAnimatedImage" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FMDB" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FlexLib" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/HMSegmentedControl" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/JXCategoryView" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAPM" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAltmanManager" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZExtensions" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLang" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLogger" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMenuAssistor" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMenuController" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZModelCast" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMqttSDK" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZODR" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPerformanceWolf" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPhotosBrowser" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZTools" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZURLCache" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZWebImage" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/MJRefresh" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Mantle" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Masonry" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/ProtocolBuffers" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SDWebImage" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SQLCipher" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SVProgressHUD" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/UIAlertView+Blocks" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Weibo_SDK" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Yoga" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/lottie-ios" SQLCipher /usr/include/libxml2 /Users/admin/Desktop/DZ/managerzp/Pods/SQLCipher /Users/admin/Desktop/DZ/managerzp/Pods/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC.framework/Headers/
```

### Library Search Paths 
>LIBRARY_SEARCH_PATHS 

这是链接器搜索产品使用的库的文件夹路径列表。路径由空格分隔，因此任何带有空格的路径都需要正确引用。

```
LIBRARY_SEARCH_PATHS =  "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/AFNetworking" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/Aspects" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/AutoCoding" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/BlocksKit" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/CacheKit" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZBasic" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZInterfaces" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZLogin" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZModels" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZNetwork" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZSetting" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZURLRoutes" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZUserData" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/FLAnimatedImage" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/FMDB" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/FlexLib" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/HMSegmentedControl" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/JXCategoryView" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZAPM" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZAltmanManager" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZExtensions" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZLogger" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZModelCast" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZMqttSDK" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZODR" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZPerformanceWolf" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZPhotosBrowser" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZTools" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZURLCache" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZWebImage" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/MJRefresh" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/Mantle" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/Masonry" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/ProtocolBuffers" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/SDWebImage" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/SQLCipher" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/SSZipArchive" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/SVProgressHUD" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/UIAlertView+Blocks" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/Yoga" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/lottie-ios" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/Snappy" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/libWeChatSDK" "/Users/admin/Desktop/DZ/managerzp/Pods/KZTools/kztools/Tools/Audio/opencore-amrnb" "/Users/admin/Desktop/DZ/managerzp/Pods/Weibo_SDK/libWeiboSDK" /Users/admin/Desktop/DZ/managerzp/ManagerZP/Domain/Tools/arm/lib /Users/admin/Desktop/DZ/managerzp/ManagerZP /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/WeChatSDK1.8.4_NoPay /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/Snappy /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/OpenSDK1.8.7.1_NoPay /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/OpenSDK1.8.9_No_Pay
```

### Rez Search Paths 
>REZ_SEARCH_PATHS 

这是用于搜索具有资源管理器资源的文件的路径列表。路径由空格分隔，因此任何带有空格的路径都需要正确引用。

### Sub-Directories to Exclude in Recursive Searches 
>EXCLUDED_RECURSIVE_SEARCH_PATH_SUBDIRECTORIES 

这是fnmatch()执行递归搜索时要排除的文件或目录名称的 -style 模式列表。默认情况下，此设置为*.nib *.lproj *.framework *.gch *.xcode (*) .DS_Store CVS .svn .git .hg。通常，如果您覆盖此值，您应该通过$(inherited)宏包含默认值。

```
EXCLUDED_RECURSIVE_SEARCH_PATH_SUBDIRECTORIES = *.nib *.lproj *.framework *.gch *.xcode* *.xcassets (*) .DS_Store CVS .svn .git .hg *.pbproj *.pbxproj
```

### Sub-Directories to Include in Recursive Searches 
>INCLUDED_RECURSIVE_SEARCH_PATH_SUBDIRECTORIES 

这是fnmatch()执行递归搜索时要包含的文件或目录名称的 -style 模式列表。默认情况下，这是空的，并且仅当您想要为递归搜索中排除的子目录 (EXCLUDED_RECURSIVE_SEARCH_PATH_SUBDIRECTORIES) 中提供的文件名模式列表提供例外时才进行自定义。

### System Framework Search Paths 
>SYSTEM_FRAMEWORK_SEARCH_PATHS 

这是包含系统框架的文件夹的路径列表，在编译 C、Objective-C、C++ 或 Objective-C++ 时，编译器将搜索包含或导入的头文件，以及产品使用的框架的链接器。顺序是从最高到最低优先级。路径由空格分隔，因此任何带有空格的路径都需要正确引用。此设置与“框架搜索路径”非常相似，不同之处在于搜索路径以抑制系统搜索路径中找到的标头的大多数警告的方式传递给编译器。如果编译器不支持系统框架搜索路径的概念，则搜索路径将附加到“框架搜索路径”中定义的任何现有框架搜索路径。

### Use Header Maps 
>USE_HEADERMAP 

启用Header Maps，它为编译器提供从文本头名称到其位置的映射，绕过正常的编译器头搜索路径机制。这允许源代码包含来自文件系统中不同位置的标头，而无需更新标头搜索路径构建设置。

```
USE_HEADERMAP = YES
```

### User Header Search Paths 
>USER_HEADER_SEARCH_PATHS 

这是编译 C、Objective-C、C++ 或 Objective-C++ 时编译器搜索包含或导入的用户头文件（引号中列出的头文件）的文件夹路径列表。路径由空格分隔，因此任何带有空格的路径都需要正确引用。有关如何使用此设置的更多详细信息，请参阅始终搜索用户路径（已弃用）(ALWAYS_SEARCH_USER_PATHS)。如果编译器不支持用户标头的概念，则搜索路径会附加到标头搜索路径 (HEADER_SEARCH_PATHS)中定义的任何现有标头搜索路径。

#  查看 Build Settings 信息

```
xcodebuild -project App/App.xcodeproj -showBuildSettings -destination "generic/platform=iOS"

```
示例：

```
$ xcodebuild -project App/App.xcodeproj -showBuildSettings -destination "generic/platform=iOS"
Command line invocation:
    /Applications/Xcode.app/Contents/Developer/usr/bin/xcodebuild -project ManagerZP.xcodeproj -showBuildSettings -destination generic/platform=iOS

User defaults from command line:
    IDEPackageSupportUseBuiltinSCM = YES

Build settings for action build and target ManagerZP:
    ACTION = build
    AD_HOC_CODE_SIGNING_ALLOWED = NO
    ALLOW_TARGET_PLATFORM_SPECIALIZATION = NO
    ALTERNATE_GROUP = staff
    ALTERNATE_MODE = u+w,go-w,a+rX
    ALTERNATE_OWNER = admin
    ALWAYS_EMBED_SWIFT_STANDARD_LIBRARIES = NO
    ALWAYS_SEARCH_USER_PATHS = NO
    ALWAYS_USE_SEPARATE_HEADERMAPS = NO
    APPLE_INTERNAL_DEVELOPER_DIR = /AppleInternal/Developer
    APPLE_INTERNAL_DIR = /AppleInternal
    APPLE_INTERNAL_DOCUMENTATION_DIR = /AppleInternal/Documentation
    APPLE_INTERNAL_LIBRARY_DIR = /AppleInternal/Library
    APPLE_INTERNAL_TOOLS = /AppleInternal/Developer/Tools
    APPLICATION_EXTENSION_API_ONLY = NO
    APPLY_RULES_IN_COPY_FILES = NO
    APPLY_RULES_IN_COPY_HEADERS = NO
    ARCHS = arm64
    ARCHS_STANDARD = arm64 armv7
    ARCHS_STANDARD_32_64_BIT = armv7 arm64
    ARCHS_STANDARD_32_BIT = armv7
    ARCHS_STANDARD_64_BIT = arm64
    ARCHS_STANDARD_INCLUDING_64_BIT = arm64 armv7
    ARCHS_UNIVERSAL_IPHONE_OS = armv7 arm64
    ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon
    AVAILABLE_PLATFORMS = appletvos appletvsimulator driverkit iphoneos iphonesimulator macosx watchos watchsimulator
    BITCODE_GENERATION_MODE = marker
    BUILD_ACTIVE_RESOURCES_ONLY = NO
    BUILD_COMPONENTS = headers build
    BUILD_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products
    BUILD_LIBRARY_FOR_DISTRIBUTION = NO
    BUILD_ROOT = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products
    BUILD_STYLE = 
    BUILD_VARIANTS = normal
    BUILT_PRODUCTS_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos
    BUNDLE_CONTENTS_FOLDER_PATH_deep = Contents/
    BUNDLE_EXECUTABLE_FOLDER_NAME_deep = MacOS
    BUNDLE_FORMAT = shallow
    BUNDLE_FRAMEWORKS_FOLDER_PATH = Frameworks
    BUNDLE_PLUGINS_FOLDER_PATH = PlugIns
    BUNDLE_PRIVATE_HEADERS_FOLDER_PATH = PrivateHeaders
    BUNDLE_PUBLIC_HEADERS_FOLDER_PATH = Headers
    CACHE_ROOT = /var/folders/v0/v97f9t057v99wt_777xzcwdc0000gn/C/com.apple.DeveloperTools/13.4.1-13F100/Xcode
    CCHROOT = /var/folders/v0/v97f9t057v99wt_777xzcwdc0000gn/C/com.apple.DeveloperTools/13.4.1-13F100/Xcode
    CHMOD = /bin/chmod
    CHOWN = /usr/sbin/chown
    CLANG_ALLOW_NON_MODULAR_INCLUDES_IN_FRAMEWORK_MODULES = NO
    CLANG_CXX_LANGUAGE_STANDARD = gnu++0x
    CLANG_CXX_LIBRARY = libc++
    CLANG_ENABLE_MODULES = YES
    CLANG_ENABLE_OBJC_ARC = YES
    CLANG_ENABLE_OBJC_WEAK = YES
    CLANG_WARN_BLOCK_CAPTURE_AUTORELEASING = YES
    CLANG_WARN_BOOL_CONVERSION = YES
    CLANG_WARN_COMMA = YES
    CLANG_WARN_CONSTANT_CONVERSION = YES
    CLANG_WARN_DIRECT_OBJC_ISA_USAGE = YES_ERROR
    CLANG_WARN_EMPTY_BODY = YES
    CLANG_WARN_ENUM_CONVERSION = YES
    CLANG_WARN_INFINITE_RECURSION = YES
    CLANG_WARN_INT_CONVERSION = YES
    CLANG_WARN_NON_LITERAL_NULL_CONVERSION = YES
    CLANG_WARN_OBJC_LITERAL_CONVERSION = YES
    CLANG_WARN_OBJC_ROOT_CLASS = YES_ERROR
    CLANG_WARN_QUOTED_INCLUDE_IN_FRAMEWORK_HEADER = NO
    CLANG_WARN_RANGE_LOOP_ANALYSIS = YES
    CLANG_WARN_STRICT_PROTOTYPES = YES
    CLANG_WARN_SUSPICIOUS_MOVE = YES
    CLANG_WARN_UNREACHABLE_CODE = YES
    CLANG_WARN__DUPLICATE_METHOD_MATCH = YES
    CLASS_FILE_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/JavaClasses
    CLEAN_PRECOMPS = YES
    CLONE_HEADERS = NO
    CODESIGNING_FOLDER_PATH = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/ManagerZP.app
    CODE_SIGNING_ALLOWED = YES
    CODE_SIGNING_REQUIRED = YES
    CODE_SIGN_CONTEXT_CLASS = XCiPhoneOSCodeSignContext
    CODE_SIGN_ENTITLEMENTS = ManagerZP/ManagerZP.entitlements
    CODE_SIGN_IDENTITY = iPhone Distribution: Beijing China Product Bo Farce Network Technology Co., Ltd. (WULLLP6Z85)
    CODE_SIGN_INJECT_BASE_ENTITLEMENTS = YES
    CODE_SIGN_STYLE = Manual
    COLOR_DIAGNOSTICS = NO
    COMBINE_HIDPI_IMAGES = NO
    COMPILER_INDEX_STORE_ENABLE = Default
    COMPOSITE_SDK_DIRS = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/CompositeSDKs
    COMPRESS_PNG_FILES = YES
    CONFIGURATION = Release
    CONFIGURATION_BUILD_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos
    CONFIGURATION_TEMP_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos
    CONTENTS_FOLDER_PATH = ManagerZP.app
    CONTENTS_FOLDER_PATH_SHALLOW_BUNDLE_NO = ManagerZP.app/Contents
    CONTENTS_FOLDER_PATH_SHALLOW_BUNDLE_YES = ManagerZP.app
    COPYING_PRESERVES_HFS_DATA = NO
    COPY_HEADERS_RUN_UNIFDEF = NO
    COPY_PHASE_STRIP = NO
    COPY_RESOURCES_FROM_STATIC_FRAMEWORKS = YES
    CORRESPONDING_SIMULATOR_PLATFORM_DIR = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneSimulator.platform
    CORRESPONDING_SIMULATOR_PLATFORM_NAME = iphonesimulator
    CORRESPONDING_SIMULATOR_SDK_DIR = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneSimulator.platform/Developer/SDKs/iPhoneSimulator15.5.sdk
    CORRESPONDING_SIMULATOR_SDK_NAME = iphonesimulator15.5
    CP = /bin/cp
    CREATE_INFOPLIST_SECTION_IN_BINARY = NO
    CURRENT_ARCH = arm64
    CURRENT_PROJECT_VERSION = 2310
    CURRENT_VARIANT = normal
    DEAD_CODE_STRIPPING = YES
    DEBUGGING_SYMBOLS = YES
    DEBUG_INFORMATION_FORMAT = dwarf-with-dsym
    DEFAULT_COMPILER = com.apple.compilers.llvm.clang.1_0
    DEFAULT_DEXT_INSTALL_PATH = /System/Library/DriverExtensions
    DEFAULT_KEXT_INSTALL_PATH = /System/Library/Extensions
    DEFINES_MODULE = YES
    DEPLOYMENT_LOCATION = NO
    DEPLOYMENT_POSTPROCESSING = NO
    DEPLOYMENT_TARGET_CLANG_ENV_NAME = IPHONEOS_DEPLOYMENT_TARGET
    DEPLOYMENT_TARGET_CLANG_FLAG_NAME = miphoneos-version-min
    DEPLOYMENT_TARGET_LD_ENV_NAME = IPHONEOS_DEPLOYMENT_TARGET
    DEPLOYMENT_TARGET_LD_FLAG_NAME = ios_version_min
    DEPLOYMENT_TARGET_SETTING_NAME = IPHONEOS_DEPLOYMENT_TARGET
    DEPLOYMENT_TARGET_SUGGESTED_VALUES = 9.0 9.1 9.2 9.3 10.0 10.1 10.2 10.3 11.0 11.1 11.2 11.3 11.4 12.0 12.1 12.2 12.3 12.4 13.0 13.1 13.2 13.3 13.4 13.5 13.6 14.0 14.1 14.2 14.3 14.4 14.5 14.6 14.7 15.0 15.1 15.2 15.3 15.4 15.5
    DERIVED_FILES_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/DerivedSources
    DERIVED_FILE_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/DerivedSources
    DERIVED_SOURCES_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/DerivedSources
    DEVELOPER_APPLICATIONS_DIR = /Applications/Xcode.app/Contents/Developer/Applications
    DEVELOPER_BIN_DIR = /Applications/Xcode.app/Contents/Developer/usr/bin
    DEVELOPER_DIR = /Applications/Xcode.app/Contents/Developer
    DEVELOPER_FRAMEWORKS_DIR = /Applications/Xcode.app/Contents/Developer/Library/Frameworks
    DEVELOPER_FRAMEWORKS_DIR_QUOTED = /Applications/Xcode.app/Contents/Developer/Library/Frameworks
    DEVELOPER_LIBRARY_DIR = /Applications/Xcode.app/Contents/Developer/Library
    DEVELOPER_SDK_DIR = /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs
    DEVELOPER_TOOLS_DIR = /Applications/Xcode.app/Contents/Developer/Tools
    DEVELOPER_USR_DIR = /Applications/Xcode.app/Contents/Developer/usr
    DEVELOPMENT_LANGUAGE = English
    DEVELOPMENT_TEAM = WULLLP6Z85
    DOCUMENTATION_FOLDER_PATH = ManagerZP.app/English.lproj/Documentation
    DONT_GENERATE_INFOPLIST_FILE = NO
    DO_HEADER_SCANNING_IN_JAM = NO
    DSTROOT = /tmp/ManagerZP.dst
    DT_TOOLCHAIN_DIR = /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain
    DWARF_DSYM_FILE_NAME = ManagerZP.app.dSYM
    DWARF_DSYM_FILE_SHOULD_ACCOMPANY_PRODUCT = NO
    DWARF_DSYM_FOLDER_PATH = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos
    EFFECTIVE_PLATFORM_NAME = -iphoneos
    EMBEDDED_CONTENT_CONTAINS_SWIFT = NO
    EMBEDDED_PROFILE_NAME = embedded.mobileprovision
    EMBED_ASSET_PACKS_IN_PRODUCT_BUNDLE = NO
    ENABLE_APP_SANDBOX = NO
    ENABLE_BITCODE = NO
    ENABLE_DEFAULT_HEADER_SEARCH_PATHS = YES
    ENABLE_DEFAULT_SEARCH_PATHS = YES
    ENABLE_HARDENED_RUNTIME = NO
    ENABLE_HEADER_DEPENDENCIES = YES
    ENABLE_NS_ASSERTIONS = NO
    ENABLE_ON_DEMAND_RESOURCES = YES
    ENABLE_STRICT_OBJC_MSGSEND = NO
    ENABLE_TESTABILITY = NO
    ENABLE_TESTING_SEARCH_PATHS = NO
    ENTITLEMENTS_ALLOWED = YES
    ENTITLEMENTS_DESTINATION = Signature
    ENTITLEMENTS_REQUIRED = NO
    EXCLUDED_INSTALLSRC_SUBDIRECTORY_PATTERNS = .DS_Store .svn .git .hg CVS
    EXCLUDED_RECURSIVE_SEARCH_PATH_SUBDIRECTORIES = *.nib *.lproj *.framework *.gch *.xcode* *.xcassets (*) .DS_Store CVS .svn .git .hg *.pbproj *.pbxproj
    EXCLUDED_SOURCE_FILE_NAMES = FLEX*
    EXECUTABLES_FOLDER_PATH = ManagerZP.app/Executables
    EXECUTABLE_FOLDER_PATH = ManagerZP.app
    EXECUTABLE_FOLDER_PATH_SHALLOW_BUNDLE_NO = ManagerZP.app/MacOS
    EXECUTABLE_FOLDER_PATH_SHALLOW_BUNDLE_YES = ManagerZP.app
    EXECUTABLE_NAME = ManagerZP
    EXECUTABLE_PATH = ManagerZP.app/ManagerZP
    EXPANDED_CODE_SIGN_IDENTITY = 
    EXPANDED_CODE_SIGN_IDENTITY_NAME = 
    EXPANDED_PROVISIONING_PROFILE = 
    FILE_LIST = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/Objects/LinkFileList
    FIXED_FILES_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/FixedFiles
    FRAMEWORKS_FOLDER_PATH = ManagerZP.app/Frameworks
    FRAMEWORK_FLAG_PREFIX = -framework
    FRAMEWORK_SEARCH_PATHS =  "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/ATAuthSDK" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/GT3Captcha" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/TencentCloudHuiyanSDKFace" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/du" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/iflyMSC" "/Users/admin/Desktop/DZ/managerzp/Pods/../SPFlutter/Release" "/Users/admin/Desktop/DZ/managerzp/Pods/AMap3DMap" "/Users/admin/Desktop/DZ/managerzp/Pods/AMapFoundation" "/Users/admin/Desktop/DZ/managerzp/Pods/AMapSearch" "/Users/admin/Desktop/DZ/managerzp/Pods/KZLogger/KZLogger" "/Users/admin/Desktop/DZ/managerzp/Pods/KZWebImage/YPWebImage/WebP" "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPIMSDK/zp-sdk-im" "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPRTCSDK/zp-hybrid-rtc" "/Users/admin/Desktop/DZ/managerzp/Pods/MSDKDns" "/Users/admin/Desktop/DZ/managerzp/Pods/NebulaUploadSDK/NebulaUploadSDK" "/Users/admin/Desktop/DZ/managerzp/Pods/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC" "/Users/admin/Desktop/DZ/managerzp/Pods/ZPFaceLiveDetectSDK/ZPFaceLiveDetectSDK" "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-eagle-eye/zp-sdk-eagle-eye" "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-matrix/zp-sdk-matrix" "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-rtc/zp-sdk-rtc" "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-transport/zp-sdk-transport" "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-utils/zp-sdk-utils" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/MSDKDns" /Users/admin/Desktop/DZ/managerzp /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs /Users/admin/Desktop/DZ/managerzp/ManagerZP/Domain/SPSocial/SDKs/tencent /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/iflyMSC /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/GT3 /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/shumeng /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/ATAuth /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/WBCloudReflectionFaceVerify/Libs
    FRAMEWORK_VERSION = A
    FULL_PRODUCT_NAME = ManagerZP.app
    GCC3_VERSION = 3.3
    GCC_C_LANGUAGE_STANDARD = gnu99
    GCC_INLINES_ARE_PRIVATE_EXTERN = YES
    GCC_NO_COMMON_BLOCKS = YES
    GCC_PFE_FILE_C_DIALECTS = c objective-c c++ objective-c++
    GCC_PRECOMPILE_PREFIX_HEADER = YES
    GCC_PREFIX_HEADER = /Users/admin/Desktop/DZ/managerzp/ManagerZP/PrefixHeader.pch
    GCC_PREPROCESSOR_DEFINITIONS =  COCOAPODS=1  SQLITE_HAS_CODEC=1 COCOAPODS=1 SQLITE_HAS_CODEC=1
    GCC_SYMBOLS_PRIVATE_EXTERN = YES
    GCC_THUMB_SUPPORT = YES
    GCC_TREAT_WARNINGS_AS_ERRORS = NO
    GCC_VERSION = com.apple.compilers.llvm.clang.1_0
    GCC_VERSION_IDENTIFIER = com_apple_compilers_llvm_clang_1_0
    GCC_WARN_64_TO_32_BIT_CONVERSION = YES
    GCC_WARN_ABOUT_RETURN_TYPE = YES_ERROR
    GCC_WARN_UNDECLARED_SELECTOR = YES
    GCC_WARN_UNINITIALIZED_AUTOS = YES_AGGRESSIVE
    GCC_WARN_UNUSED_FUNCTION = YES
    GCC_WARN_UNUSED_VARIABLE = YES
    GENERATED_MODULEMAP_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/GeneratedModuleMaps-iphoneos
    GENERATE_INFOPLIST_FILE = NO
    GENERATE_MASTER_OBJECT_FILE = NO
    GENERATE_PKGINFO_FILE = YES
    GENERATE_PROFILING_CODE = NO
    GENERATE_TEXT_BASED_STUBS = NO
    GID = 20
    GROUP = staff
    HEADERMAP_INCLUDES_FLAT_ENTRIES_FOR_TARGET_BEING_BUILT = YES
    HEADERMAP_INCLUDES_FRAMEWORK_ENTRIES_FOR_ALL_PRODUCT_TYPES = YES
    HEADERMAP_INCLUDES_NONPUBLIC_NONPRIVATE_HEADERS = YES
    HEADERMAP_INCLUDES_PROJECT_HEADERS = YES
    HEADERMAP_USES_FRAMEWORK_PREFIX_ENTRIES = YES
    HEADERMAP_USES_VFS = YES
    HEADER_SEARCH_PATHS =  "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AFNetworking" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Aspects" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AutoCoding" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/BlocksKit" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/CacheKit" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZBasic" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZInterfaces" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZModels" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZNetwork" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZOptional" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZOptionalSwift" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZSetting" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZThirdLib" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZURLRoutes" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/DZUserData" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FLAnimatedImage" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FMDB" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FlexLib" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/HMSegmentedControl" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/JXCategoryView" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAPM" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAltmanManager" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZExtensions" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLang" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLogger" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMenuAssistor" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMenuController" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZModelCast" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMqttSDK" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZODR" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPerformanceWolf" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPhotosBrowser" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZTools" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZURLCache" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZWebImage" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/MJRefresh" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Mantle" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Masonry" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/ProtocolBuffers" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SDWebImage" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SQLCipher" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SVProgressHUD" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/UIAlertView+Blocks" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Weibo_SDK" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Yoga" "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/lottie-ios" SQLCipher /usr/include/libxml2 /Users/admin/Desktop/DZ/managerzp/Pods/SQLCipher /Users/admin/Desktop/DZ/managerzp/Pods/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC.framework/Headers/
    HIDE_BITCODE_SYMBOLS = YES
    HOME = /Users/admin
    ICONV = /usr/bin/iconv
    INFOPLIST_EXPAND_BUILD_SETTINGS = YES
    INFOPLIST_FILE = ManagerZP/Info.plist
    INFOPLIST_OUTPUT_FORMAT = binary
    INFOPLIST_PATH = ManagerZP.app/Info.plist
    INFOPLIST_PREPROCESS = NO
    INFOSTRINGS_PATH = ManagerZP.app/English.lproj/InfoPlist.strings
    INLINE_PRIVATE_FRAMEWORKS = NO
    INSTALLHDRS_COPY_PHASE = NO
    INSTALLHDRS_SCRIPT_PHASE = NO
    INSTALL_DIR = /tmp/ManagerZP.dst/Applications
    INSTALL_GROUP = staff
    INSTALL_MODE_FLAG = u+w,go-w,a+rX
    INSTALL_OWNER = admin
    INSTALL_PATH = /Applications
    INSTALL_ROOT = /tmp/ManagerZP.dst
    IPHONEOS_DEPLOYMENT_TARGET = 10.0
    JAVAC_DEFAULT_FLAGS = -J-Xms64m -J-XX:NewSize=4M -J-Dfile.encoding=UTF8
    JAVA_APP_STUB = /System/Library/Frameworks/JavaVM.framework/Resources/MacOS/JavaApplicationStub
    JAVA_ARCHIVE_CLASSES = YES
    JAVA_ARCHIVE_TYPE = JAR
    JAVA_COMPILER = /usr/bin/javac
    JAVA_FOLDER_PATH = ManagerZP.app/Java
    JAVA_FRAMEWORK_RESOURCES_DIRS = Resources
    JAVA_JAR_FLAGS = cv
    JAVA_SOURCE_SUBDIR = .
    JAVA_USE_DEPENDENCIES = YES
    JAVA_ZIP_FLAGS = -urg
    JIKES_DEFAULT_FLAGS = +E +OLDCSO
    KASAN_DEFAULT_CFLAGS = -DKASAN=1 -fsanitize=address -mllvm -asan-globals-live-support -mllvm -asan-force-dynamic-shadow
    KEEP_PRIVATE_EXTERNS = NO
    KZ_XML_FLEX_BUILD_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/ManagerZP.app/ManagerZP.bundle
    KZ_XML_FLEX_COMPILER = /Users/admin/Desktop/DZ/managerzp/.PythonLib/FlexCompiler
    KZ_XML_FLEX_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/XmlFlexs
    LD_DEPENDENCY_INFO_FILE = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/Objects-normal/arm64/ManagerZP_dependency_info.dat
    LD_GENERATE_MAP_FILE = NO
    LD_MAP_FILE_PATH = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/ManagerZP-LinkMap-normal-arm64.txt
    LD_NO_PIE = NO
    LD_QUOTE_LINKER_ARGUMENTS_FOR_COMPILER_DRIVER = YES
    LD_RUNPATH_SEARCH_PATHS = /usr/lib/swift  '@executable_path/Frameworks' '@loader_path/Frameworks' @executable_path/Frameworks
    LEGACY_DEVELOPER_DIR = /Applications/Xcode.app/Contents/PlugIns/Xcode3Core.ideplugin/Contents/SharedSupport/Developer
    LEX = lex
    LIBRARY_DEXT_INSTALL_PATH = /Library/DriverExtensions
    LIBRARY_FLAG_NOSPACE = YES
    LIBRARY_FLAG_PREFIX = -l
    LIBRARY_KEXT_INSTALL_PATH = /Library/Extensions
    LIBRARY_SEARCH_PATHS =  "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/AFNetworking" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/Aspects" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/AutoCoding" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/BlocksKit" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/CacheKit" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZBasic" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZInterfaces" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZLogin" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZModels" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZNetwork" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZSetting" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZURLRoutes" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DZUserData" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/FLAnimatedImage" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/FMDB" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/FlexLib" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/HMSegmentedControl" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/JXCategoryView" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZAPM" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZAltmanManager" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZExtensions" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZLogger" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZModelCast" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZMqttSDK" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZODR" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZPerformanceWolf" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZPhotosBrowser" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZTools" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZURLCache" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/KZWebImage" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/MJRefresh" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/Mantle" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/Masonry" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/ProtocolBuffers" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/SDWebImage" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/SQLCipher" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/SSZipArchive" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/SVProgressHUD" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/UIAlertView+Blocks" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/Yoga" "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/lottie-ios" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/Snappy" "/Users/admin/Desktop/DZ/managerzp/Pods/../DZThirdLib/Products/Depends/libWeChatSDK" "/Users/admin/Desktop/DZ/managerzp/Pods/KZTools/kztools/Tools/Audio/opencore-amrnb" "/Users/admin/Desktop/DZ/managerzp/Pods/Weibo_SDK/libWeiboSDK" /Users/admin/Desktop/DZ/managerzp/ManagerZP/Domain/Tools/arm/lib /Users/admin/Desktop/DZ/managerzp/ManagerZP /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/WeChatSDK1.8.4_NoPay /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/Snappy /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/OpenSDK1.8.7.1_NoPay /Users/admin/Desktop/DZ/managerzp/ManagerZP/ThirdLibs/OpenSDK1.8.9_No_Pay
    LINKER_DISPLAYS_MANGLED_NAMES = NO
    LINK_FILE_LIST_normal_arm64 = 
    LINK_WITH_STANDARD_LIBRARIES = YES
    LLVM_TARGET_TRIPLE_OS_VERSION = ios10.0
    LLVM_TARGET_TRIPLE_VENDOR = apple
    LOCALIZABLE_CONTENT_DIR = 
    LOCALIZATION_EXPORT_SUPPORTED = YES
    LOCALIZED_RESOURCES_FOLDER_PATH = ManagerZP.app/English.lproj
    LOCALIZED_STRING_MACRO_NAMES = NSLocalizedString CFCopyLocalizedString
    LOCALIZED_STRING_SWIFTUI_SUPPORT = YES
    LOCAL_ADMIN_APPS_DIR = /Applications/Utilities
    LOCAL_APPS_DIR = /Applications
    LOCAL_DEVELOPER_DIR = /Library/Developer
    LOCAL_LIBRARY_DIR = /Library
    LOCROOT = 
    LOCSYMROOT = 
    MACH_O_TYPE = mh_execute
    MAC_OS_X_PRODUCT_BUILD_VERSION = 21G83
    MAC_OS_X_VERSION_ACTUAL = 120501
    MAC_OS_X_VERSION_MAJOR = 120000
    MAC_OS_X_VERSION_MINOR = 120500
    MARKETING_VERSION = 7.11
    METAL_LIBRARY_FILE_BASE = default
    METAL_LIBRARY_OUTPUT_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/ManagerZP.app
    MODULES_FOLDER_PATH = ManagerZP.app/Modules
    MODULE_CACHE_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ModuleCache.noindex
    MTL_ENABLE_DEBUG_INFO = NO
    NATIVE_ARCH = arm64e
    NATIVE_ARCH_32_BIT = i386
    NATIVE_ARCH_64_BIT = arm64e
    NATIVE_ARCH_ACTUAL = arm64e
    NO_COMMON = YES
    OBJECT_FILE_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/Objects
    OBJECT_FILE_DIR_normal = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/Objects-normal
    OBJROOT = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex
    ONLY_ACTIVE_ARCH = NO
    ORDER_FILE = ./ManagerZP.order
    OS = MACOS
    OSAC = /usr/bin/osacompile
    OTHER_CFLAGS =  -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive/SSZipArchive.modulemap" -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/yoga/Yoga.modulemap" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AFNetworking" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Aspects" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AutoCoding" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/BlocksKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/CacheKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FMDB" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SQLCipher" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FLAnimatedImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FlexLib" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Yoga" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/HMSegmentedControl" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/JXCategoryView" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAPM" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPerformanceWolf" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAltmanManager" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZExtensions" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLogger" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZModelCast" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMqttSDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZODR" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPhotosBrowser" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZTools" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZURLCache" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/MJRefresh" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Mantle" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Masonry" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/ProtocolBuffers" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SDWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SVProgressHUD" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/UIAlertView+Blocks" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Weibo_SDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/lottie-ios" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMap3DMap" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapFoundation" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapSearch" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZLogger/KZLogger" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZWebImage/YPWebImage/WebP" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPIMSDK/zp-sdk-im" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPRTCSDK/zp-hybrid-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/MSDKDns" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/MSDKDns" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/NebulaUploadSDK/NebulaUploadSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/ZPFaceLiveDetectSDK/ZPFaceLiveDetectSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/../SPFlutter/Release" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-eagle-eye/zp-sdk-eagle-eye" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-matrix/zp-sdk-matrix" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-rtc/zp-sdk-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-transport/zp-sdk-transport" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-utils/zp-sdk-utils"  -DSQLITE_HAS_CODEC -DHAVE_USLEEP=1  -DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2 -DSQLITE_SOUNDEX -DSQLITE_THREADSAFE -DSQLITE_ENABLE_RTREE -DSQLITE_ENABLE_STAT3 -DSQLITE_ENABLE_STAT4 -DSQLITE_ENABLE_COLUMN_METADATA -DSQLITE_ENABLE_MEMORY_MANAGEMENT -DSQLITE_ENABLE_LOAD_EXTENSION -DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_FTS4_UNICODE61 -DSQLITE_ENABLE_FTS3_PARENTHESIS -DSQLITE_ENABLE_UNLOCK_NOTIFY -DSQLITE_ENABLE_JSON1 -DSQLITE_ENABLE_FTS5 -DSQLCIPHER_CRYPTO_CC -DHAVE_USLEEP=1 -DSQLITE_MAX_VARIABLE_NUMBER=99999 -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AFNetworking" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AliyunOSSiOS" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Aspects" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AutoCoding" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/BlocksKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/CacheKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FMDB" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SQLCipher" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FLAnimatedImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/HMSegmentedControl" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/JXCategoryView" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAPM" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPerformanceWolf" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAltmanManager" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZExtensions" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLogger" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZModelCast" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMqttSDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPhotosBrowser" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZTools" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/MJRefresh" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Mantle" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Masonry" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/ProtocolBuffers" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SDWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SVProgressHUD" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/UIAlertView+Blocks" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Weibo_SDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/lottie-ios" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMap3DMap" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapFoundation" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapSearch" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZFMLiveSDK/KZFMLiveSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZLogger/KZLogger" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/UMCSecurityPlugins/thirdparties" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/UMCommon/UMCommon_7.3.5" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/UMDevice/UMDevice_2.0.5" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/../SPFlutter/Flutter/Release" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/App" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/Flutter" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/FlutterPluginRegistrant" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/fluttertoast" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/flutter_keyboard_visibility" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/FMDB" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/image_gallery_saver" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/path_provider" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/shared_preferences" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/sqflite" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/Toast" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/uni_links"  -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive/SSZipArchive.modulemap" -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/yoga/Yoga.modulemap" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AFNetworking" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Aspects" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AutoCoding" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/BlocksKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/CacheKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FMDB" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SQLCipher" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FLAnimatedImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FlexLib" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Yoga" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/HMSegmentedControl" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/JXCategoryView" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAPM" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPerformanceWolf" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAltmanManager" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZExtensions" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLogger" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZModelCast" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMqttSDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZODR" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPhotosBrowser" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZTools" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZURLCache" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/MJRefresh" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Mantle" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Masonry" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/ProtocolBuffers" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SDWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SVProgressHUD" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/UIAlertView+Blocks" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Weibo_SDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/lottie-ios" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMap3DMap" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapFoundation" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapSearch" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZLogger/KZLogger" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZWebImage/YPWebImage/WebP" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPIMSDK/zp-sdk-im" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPRTCSDK/zp-hybrid-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/MSDKDns" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/MSDKDns" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/NebulaUploadSDK/NebulaUploadSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/ZPFaceLiveDetectSDK/ZPFaceLiveDetectSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/../SPFlutter/Release" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-eagle-eye/zp-sdk-eagle-eye" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-matrix/zp-sdk-matrix" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-rtc/zp-sdk-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-transport/zp-sdk-transport" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-utils/zp-sdk-utils"  -DSQLITE_HAS_CODEC -DHAVE_USLEEP=1  -DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2 -DSQLITE_SOUNDEX -DSQLITE_THREADSAFE -DSQLITE_ENABLE_RTREE -DSQLITE_ENABLE_STAT3 -DSQLITE_ENABLE_STAT4 -DSQLITE_ENABLE_COLUMN_METADATA -DSQLITE_ENABLE_MEMORY_MANAGEMENT -DSQLITE_ENABLE_LOAD_EXTENSION -DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_FTS4_UNICODE61 -DSQLITE_ENABLE_FTS3_PARENTHESIS -DSQLITE_ENABLE_UNLOCK_NOTIFY -DSQLITE_ENABLE_JSON1 -DSQLITE_ENABLE_FTS5 -DSQLCIPHER_CRYPTO_CC -DHAVE_USLEEP=1 -DSQLITE_MAX_VARIABLE_NUMBER=99999 -DSQLITE_HAS_CODEC -DHAVE_USLEEP=1  -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive/SSZipArchive.modulemap" -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/yoga/Yoga.modulemap" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AFNetworking" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Aspects" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AutoCoding" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/BlocksKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/CacheKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FMDB" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SQLCipher" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FLAnimatedImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FlexLib" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Yoga" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/HMSegmentedControl" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/JXCategoryView" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAPM" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPerformanceWolf" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAltmanManager" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZExtensions" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLogger" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZModelCast" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMqttSDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZODR" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPhotosBrowser" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZTools" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZURLCache" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/MJRefresh" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Mantle" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Masonry" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/ProtocolBuffers" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SDWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SVProgressHUD" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/UIAlertView+Blocks" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Weibo_SDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/lottie-ios" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMap3DMap" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapFoundation" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapSearch" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZLogger/KZLogger" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZWebImage/YPWebImage/WebP" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPIMSDK/zp-sdk-im" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPRTCSDK/zp-hybrid-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/MSDKDns" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/MSDKDns" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/NebulaUploadSDK/NebulaUploadSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/ZPFaceLiveDetectSDK/ZPFaceLiveDetectSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/../SPFlutter/Release" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-eagle-eye/zp-sdk-eagle-eye" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-matrix/zp-sdk-matrix" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-rtc/zp-sdk-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-transport/zp-sdk-transport" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-utils/zp-sdk-utils"  -DSQLITE_HAS_CODEC -DHAVE_USLEEP=1  -DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2 -DSQLITE_SOUNDEX -DSQLITE_THREADSAFE -DSQLITE_ENABLE_RTREE -DSQLITE_ENABLE_STAT3 -DSQLITE_ENABLE_STAT4 -DSQLITE_ENABLE_COLUMN_METADATA -DSQLITE_ENABLE_MEMORY_MANAGEMENT -DSQLITE_ENABLE_LOAD_EXTENSION -DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_FTS4_UNICODE61 -DSQLITE_ENABLE_FTS3_PARENTHESIS -DSQLITE_ENABLE_UNLOCK_NOTIFY -DSQLITE_ENABLE_JSON1 -DSQLITE_ENABLE_FTS5 -DSQLCIPHER_CRYPTO_CC -DHAVE_USLEEP=1 -DSQLITE_MAX_VARIABLE_NUMBER=99999 -DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2 -DSQLITE_SOUNDEX -DSQLITE_THREADSAFE -DSQLITE_ENABLE_RTREE -DSQLITE_ENABLE_STAT3 -DSQLITE_ENABLE_STAT4 -DSQLITE_ENABLE_COLUMN_METADATA -DSQLITE_ENABLE_MEMORY_MANAGEMENT -DSQLITE_ENABLE_LOAD_EXTENSION -DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_FTS4_UNICODE61 -DSQLITE_ENABLE_FTS3_PARENTHESIS -DSQLITE_ENABLE_UNLOCK_NOTIFY -DSQLITE_ENABLE_JSON1 -DSQLITE_ENABLE_FTS5 -DSQLCIPHER_CRYPTO_CC -DHAVE_USLEEP=1 -DSQLITE_MAX_VARIABLE_NUMBER=99999
    OTHER_CPLUSPLUSFLAGS =  -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive/SSZipArchive.modulemap" -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/yoga/Yoga.modulemap" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AFNetworking" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Aspects" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AutoCoding" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/BlocksKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/CacheKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FMDB" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SQLCipher" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FLAnimatedImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FlexLib" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Yoga" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/HMSegmentedControl" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/JXCategoryView" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAPM" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPerformanceWolf" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAltmanManager" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZExtensions" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLogger" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZModelCast" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMqttSDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZODR" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPhotosBrowser" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZTools" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZURLCache" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/MJRefresh" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Mantle" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Masonry" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/ProtocolBuffers" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SDWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SVProgressHUD" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/UIAlertView+Blocks" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Weibo_SDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/lottie-ios" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMap3DMap" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapFoundation" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapSearch" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZLogger/KZLogger" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZWebImage/YPWebImage/WebP" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPIMSDK/zp-sdk-im" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPRTCSDK/zp-hybrid-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/MSDKDns" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/MSDKDns" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/NebulaUploadSDK/NebulaUploadSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/ZPFaceLiveDetectSDK/ZPFaceLiveDetectSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/../SPFlutter/Release" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-eagle-eye/zp-sdk-eagle-eye" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-matrix/zp-sdk-matrix" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-rtc/zp-sdk-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-transport/zp-sdk-transport" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-utils/zp-sdk-utils"  -DSQLITE_HAS_CODEC -DHAVE_USLEEP=1  -DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2 -DSQLITE_SOUNDEX -DSQLITE_THREADSAFE -DSQLITE_ENABLE_RTREE -DSQLITE_ENABLE_STAT3 -DSQLITE_ENABLE_STAT4 -DSQLITE_ENABLE_COLUMN_METADATA -DSQLITE_ENABLE_MEMORY_MANAGEMENT -DSQLITE_ENABLE_LOAD_EXTENSION -DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_FTS4_UNICODE61 -DSQLITE_ENABLE_FTS3_PARENTHESIS -DSQLITE_ENABLE_UNLOCK_NOTIFY -DSQLITE_ENABLE_JSON1 -DSQLITE_ENABLE_FTS5 -DSQLCIPHER_CRYPTO_CC -DHAVE_USLEEP=1 -DSQLITE_MAX_VARIABLE_NUMBER=99999 -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AFNetworking" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AliyunOSSiOS" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Aspects" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AutoCoding" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/BlocksKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/CacheKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FMDB" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SQLCipher" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FLAnimatedImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/HMSegmentedControl" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/JXCategoryView" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAPM" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPerformanceWolf" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAltmanManager" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZExtensions" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLogger" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZModelCast" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMqttSDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPhotosBrowser" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZTools" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/MJRefresh" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Mantle" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Masonry" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/ProtocolBuffers" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SDWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SVProgressHUD" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/UIAlertView+Blocks" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Weibo_SDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/lottie-ios" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMap3DMap" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapFoundation" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapSearch" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZFMLiveSDK/KZFMLiveSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZLogger/KZLogger" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/UMCSecurityPlugins/thirdparties" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/UMCommon/UMCommon_7.3.5" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/UMDevice/UMDevice_2.0.5" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/../SPFlutter/Flutter/Release" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/App" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/Flutter" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/FlutterPluginRegistrant" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/fluttertoast" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/flutter_keyboard_visibility" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/FMDB" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/image_gallery_saver" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/path_provider" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/shared_preferences" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/sqflite" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/Toast" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/uni_links"  -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive/SSZipArchive.modulemap" -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/yoga/Yoga.modulemap" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AFNetworking" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Aspects" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AutoCoding" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/BlocksKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/CacheKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FMDB" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SQLCipher" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FLAnimatedImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FlexLib" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Yoga" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/HMSegmentedControl" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/JXCategoryView" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAPM" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPerformanceWolf" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAltmanManager" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZExtensions" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLogger" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZModelCast" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMqttSDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZODR" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPhotosBrowser" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZTools" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZURLCache" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/MJRefresh" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Mantle" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Masonry" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/ProtocolBuffers" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SDWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SVProgressHUD" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/UIAlertView+Blocks" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Weibo_SDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/lottie-ios" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMap3DMap" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapFoundation" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapSearch" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZLogger/KZLogger" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZWebImage/YPWebImage/WebP" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPIMSDK/zp-sdk-im" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPRTCSDK/zp-hybrid-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/MSDKDns" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/MSDKDns" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/NebulaUploadSDK/NebulaUploadSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/ZPFaceLiveDetectSDK/ZPFaceLiveDetectSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/../SPFlutter/Release" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-eagle-eye/zp-sdk-eagle-eye" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-matrix/zp-sdk-matrix" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-rtc/zp-sdk-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-transport/zp-sdk-transport" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-utils/zp-sdk-utils"  -DSQLITE_HAS_CODEC -DHAVE_USLEEP=1  -DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2 -DSQLITE_SOUNDEX -DSQLITE_THREADSAFE -DSQLITE_ENABLE_RTREE -DSQLITE_ENABLE_STAT3 -DSQLITE_ENABLE_STAT4 -DSQLITE_ENABLE_COLUMN_METADATA -DSQLITE_ENABLE_MEMORY_MANAGEMENT -DSQLITE_ENABLE_LOAD_EXTENSION -DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_FTS4_UNICODE61 -DSQLITE_ENABLE_FTS3_PARENTHESIS -DSQLITE_ENABLE_UNLOCK_NOTIFY -DSQLITE_ENABLE_JSON1 -DSQLITE_ENABLE_FTS5 -DSQLCIPHER_CRYPTO_CC -DHAVE_USLEEP=1 -DSQLITE_MAX_VARIABLE_NUMBER=99999 -DSQLITE_HAS_CODEC -DHAVE_USLEEP=1  -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive/SSZipArchive.modulemap" -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/yoga/Yoga.modulemap" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AFNetworking" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Aspects" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/AutoCoding" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/BlocksKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/CacheKit" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FMDB" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SQLCipher" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FLAnimatedImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/FlexLib" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Yoga" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/HMSegmentedControl" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/JXCategoryView" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAPM" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPerformanceWolf" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZAltmanManager" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZExtensions" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZLogger" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZModelCast" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZMqttSDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZODR" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZPhotosBrowser" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZTools" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/KZURLCache" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/MJRefresh" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Mantle" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Masonry" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/ProtocolBuffers" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SDWebImage" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SVProgressHUD" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/UIAlertView+Blocks" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/Weibo_SDK" -isystem "/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/lottie-ios" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMap3DMap" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapFoundation" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/AMapSearch" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZLogger/KZLogger" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZWebImage/YPWebImage/WebP" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPIMSDK/zp-sdk-im" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/KZZPRTCSDK/zp-hybrid-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/MSDKDns" -iframework "/Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates/MSDKDns" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/NebulaUploadSDK/NebulaUploadSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/TXLiteAVSDK_UGC/TXLiteAVSDK_UGC" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/ZPFaceLiveDetectSDK/ZPFaceLiveDetectSDK" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/../SPFlutter/Release" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-eagle-eye/zp-sdk-eagle-eye" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-matrix/zp-sdk-matrix" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-rtc/zp-sdk-rtc" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-transport/zp-sdk-transport" -iframework "/Users/admin/Desktop/DZ/managerzp/Pods/zp-sdk-utils/zp-sdk-utils"  -DSQLITE_HAS_CODEC -DHAVE_USLEEP=1  -DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2 -DSQLITE_SOUNDEX -DSQLITE_THREADSAFE -DSQLITE_ENABLE_RTREE -DSQLITE_ENABLE_STAT3 -DSQLITE_ENABLE_STAT4 -DSQLITE_ENABLE_COLUMN_METADATA -DSQLITE_ENABLE_MEMORY_MANAGEMENT -DSQLITE_ENABLE_LOAD_EXTENSION -DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_FTS4_UNICODE61 -DSQLITE_ENABLE_FTS3_PARENTHESIS -DSQLITE_ENABLE_UNLOCK_NOTIFY -DSQLITE_ENABLE_JSON1 -DSQLITE_ENABLE_FTS5 -DSQLCIPHER_CRYPTO_CC -DHAVE_USLEEP=1 -DSQLITE_MAX_VARIABLE_NUMBER=99999 -DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2 -DSQLITE_SOUNDEX -DSQLITE_THREADSAFE -DSQLITE_ENABLE_RTREE -DSQLITE_ENABLE_STAT3 -DSQLITE_ENABLE_STAT4 -DSQLITE_ENABLE_COLUMN_METADATA -DSQLITE_ENABLE_MEMORY_MANAGEMENT -DSQLITE_ENABLE_LOAD_EXTENSION -DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_FTS4_UNICODE61 -DSQLITE_ENABLE_FTS3_PARENTHESIS -DSQLITE_ENABLE_UNLOCK_NOTIFY -DSQLITE_ENABLE_JSON1 -DSQLITE_ENABLE_FTS5 -DSQLCIPHER_CRYPTO_CC -DHAVE_USLEEP=1 -DSQLITE_MAX_VARIABLE_NUMBER=99999
    OTHER_LDFLAGS =  -ObjC -l"AFNetworking" -l"Aspects" -l"AutoCoding" -l"BlocksKit" -l"CacheKit" -l"DZBasic" -l"DZInterfaces" -l"DZLogin" -l"DZModels" -l"DZNetwork" -l"DZSetting" -l"DZURLRoutes" -l"DZUserData" -l"FLAnimatedImage" -l"FMDB" -l"FlexLib" -l"HMSegmentedControl" -l"JXCategoryView" -l"KZAPM" -l"KZAltmanManager" -l"KZExtensions" -l"KZLogger" -l"KZModelCast" -l"KZMqttSDK" -l"KZODR" -l"KZPerformanceWolf" -l"KZPhotosBrowser" -l"KZTools" -l"KZURLCache" -l"KZWebImage" -l"MJRefresh" -l"Mantle" -l"Masonry" -l"ProtocolBuffers" -l"SDWebImage" -l"SQLCipher" -l"SSZipArchive" -l"SVProgressHUD" -l"UIAlertView+Blocks" -l"WeChatSDK" -l"WeiboSDK" -l"Yoga" -l"c++" -l"iconv" -l"icucore" -l"lottie-ios" -l"opencore-amrnb" -l"resolv" -l"snappy" -l"sqlite3" -l"stdc++" -l"xml2" -l"z" -framework "AMapFoundationKit" -framework "AMapSearchKit" -framework "ATAuthSDK" -framework "AVFoundation" -framework "Accelerate" -framework "App" -framework "CoreFoundation" -framework "CoreGraphics" -framework "CoreImage" -framework "CoreLocation" -framework "CoreMedia" -framework "CoreTelephony" -framework "CoreText" -framework "CoreVideo" -framework "FMDB" -framework "Flutter" -framework "FlutterPluginRegistrant" -framework "Foundation" -framework "GLKit" -framework "GT3Captcha" -framework "ImageIO" -framework "MAMapKit" -framework "MSDKDns" -framework "MetricKit" -framework "MobileCoreServices" -framework "NebulaRtcSDK" -framework "NebulaUploadSDK" -framework "Network" -framework "OpenGLES" -framework "Photos" -framework "PhotosUI" -framework "QuartzCore" -framework "Security" -framework "SystemConfiguration" -framework "TXLiteAVSDK_UGC" -framework "TencentCloudHuiyanSDKFace" -framework "Toast" -framework "TuringShieldCamRisk" -framework "UIKit" -framework "VideoToolbox" -framework "WebKit" -framework "WebP" -framework "YTCommonLiveness" -framework "YTFaceAlignmentTinyLiveness" -framework "YTFaceDetectorLiveness" -framework "YTFaceLiveReflect" -framework "YTFaceTrackerLiveness" -framework "YTPoseDetector" -framework "ZPFaceLiveDetectSDK" -framework "ZPIMSDK" -framework "ZPRTCSDK" -framework "du" -framework "flutter_keyboard_visibility" -framework "fluttertoast" -framework "iflyMSC" -framework "image_gallery_saver" -framework "mars" -framework "path_provider_ios" -framework "sqflite" -framework "tnnliveness" -framework "zp-sdk-eagle-eye" -framework "zp-sdk-matrix" -framework "zp-sdk-transport" -framework "zp-sdk-utils" -ObjC
    OTHER_SWIFT_FLAGS =  -D COCOAPODS -Xcc -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/SSZipArchive/SSZipArchive.modulemap" -Xcc -fmodule-map-file="/Users/admin/Desktop/DZ/managerzp/Pods/Headers/Public/yoga/Yoga.modulemap"
    PACKAGE_TYPE = com.apple.package-type.wrapper.application
    PASCAL_STRINGS = YES
    PATH = /Applications/Xcode.app/Contents/Developer/usr/bin:/Users/admin/.fvm/current/bin:/usr/local/protobuf/bin:/opt/homebrew/opt/php@7.4/sbin:/opt/homebrew/opt/php@7.4/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin:/Users/mosn/Dev/Tools/Arcanist/arcanist/bin:/Users/admin/Tools/CodeReview/arcanist/bin
    PATH_PREFIXES_EXCLUDED_FROM_HEADER_DEPENDENCIES = /usr/include /usr/local/include /System/Library/Frameworks /System/Library/PrivateFrameworks /Applications/Xcode.app/Contents/Developer/Headers /Applications/Xcode.app/Contents/Developer/SDKs /Applications/Xcode.app/Contents/Developer/Platforms
    PBDEVELOPMENTPLIST_PATH = ManagerZP.app/pbdevelopment.plist
    PFE_FILE_C_DIALECTS = objective-c
    PKGINFO_FILE_PATH = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/PkgInfo
    PKGINFO_PATH = ManagerZP.app/PkgInfo
    PLATFORM_DEVELOPER_APPLICATIONS_DIR = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/Applications
    PLATFORM_DEVELOPER_BIN_DIR = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/usr/bin
    PLATFORM_DEVELOPER_LIBRARY_DIR = /Applications/Xcode.app/Contents/PlugIns/Xcode3Core.ideplugin/Contents/SharedSupport/Developer/Library
    PLATFORM_DEVELOPER_SDK_DIR = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs
    PLATFORM_DEVELOPER_TOOLS_DIR = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/Tools
    PLATFORM_DEVELOPER_USR_DIR = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/usr
    PLATFORM_DIR = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform
    PLATFORM_DISPLAY_NAME = iOS
    PLATFORM_NAME = iphoneos
    PLATFORM_PREFERRED_ARCH = arm64
    PLATFORM_PRODUCT_BUILD_VERSION = 19F64
    PLIST_FILE_OUTPUT_FORMAT = binary
    PLUGINS_FOLDER_PATH = ManagerZP.app/PlugIns
    PODS_BUILD_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products
    PODS_CONFIGURATION_BUILD_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos
    PODS_PODFILE_DIR_PATH = /Users/admin/Desktop/DZ/managerzp/.
    PODS_ROOT = /Users/admin/Desktop/DZ/managerzp/Pods
    PODS_XCFRAMEWORKS_BUILD_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/XCFrameworkIntermediates
    PRECOMPS_INCLUDE_HEADERS_FROM_BUILT_PRODUCTS_DIR = YES
    PRECOMP_DESTINATION_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/PrefixHeaders
    PRESERVE_DEAD_CODE_INITS_AND_TERMS = NO
    PRIVATE_HEADERS_FOLDER_PATH = ManagerZP.app/PrivateHeaders
    PRODUCT_BUNDLE_IDENTIFIER = com.company.title
    PRODUCT_BUNDLE_PACKAGE_TYPE = APPL
    PRODUCT_MODULE_NAME = ManagerZP
    PRODUCT_NAME = ManagerZP
    PRODUCT_SETTINGS_PATH = /Users/admin/Desktop/DZ/managerzp/ManagerZP/Info.plist
    PRODUCT_TYPE = com.apple.product-type.application
    PROFILING_CODE = NO
    PROJECT = ManagerZP
    PROJECT_DERIVED_FILE_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/DerivedSources
    PROJECT_DIR = /Users/admin/Desktop/DZ/managerzp
    PROJECT_FILE_PATH = /Users/admin/Desktop/DZ/managerzp/ManagerZP.xcodeproj
    PROJECT_NAME = ManagerZP
    PROJECT_TEMP_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build
    PROJECT_TEMP_ROOT = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex
    PROVISIONING_PROFILE = 4c49d399-03ac-4296-9c89-d0d6432d8611
    PROVISIONING_PROFILE_REQUIRED = YES
    PROVISIONING_PROFILE_SPECIFIER = DistShopzp
    PUBLIC_HEADERS_FOLDER_PATH = ManagerZP.app/Headers
    RECURSIVE_SEARCH_PATHS_FOLLOW_SYMLINKS = YES
    REMOVE_CVS_FROM_RESOURCES = YES
    REMOVE_GIT_FROM_RESOURCES = YES
    REMOVE_HEADERS_FROM_EMBEDDED_BUNDLES = YES
    REMOVE_HG_FROM_RESOURCES = YES
    REMOVE_SVN_FROM_RESOURCES = YES
    RESOURCE_RULES_REQUIRED = YES
    REZ_COLLECTOR_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/ResourceManagerResources
    REZ_OBJECTS_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/ResourceManagerResources/Objects
    SCAN_ALL_SOURCE_FILES_FOR_INCLUDES = NO
    SCRIPTS_FOLDER_PATH = ManagerZP.app/Scripts
    SDKROOT = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS15.5.sdk
    SDK_DIR = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS15.5.sdk
    SDK_DIR_iphoneos15_5 = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS15.5.sdk
    SDK_NAME = iphoneos15.5
    SDK_NAMES = iphoneos15.5
    SDK_PRODUCT_BUILD_VERSION = 19F64
    SDK_VERSION = 15.5
    SDK_VERSION_ACTUAL = 150500
    SDK_VERSION_MAJOR = 150000
    SDK_VERSION_MINOR = 150500
    SED = /usr/bin/sed
    SEPARATE_STRIP = NO
    SEPARATE_SYMBOL_EDIT = NO
    SET_DIR_MODE_OWNER_GROUP = YES
    SET_FILE_MODE_OWNER_GROUP = NO
    SHALLOW_BUNDLE = YES
    SHALLOW_BUNDLE_TRIPLE = ios
    SHALLOW_BUNDLE_ios_macabi = NO
    SHALLOW_BUNDLE_macos = NO
    SHARED_DERIVED_FILE_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos/DerivedSources
    SHARED_FRAMEWORKS_FOLDER_PATH = ManagerZP.app/SharedFrameworks
    SHARED_PRECOMPS_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/PrecompiledHeaders
    SHARED_SUPPORT_FOLDER_PATH = ManagerZP.app/SharedSupport
    SKIP_INSTALL = NO
    SOURCE_ROOT = /Users/admin/Desktop/DZ/managerzp
    SRCROOT = /Users/admin/Desktop/DZ/managerzp
    STRINGSDATA_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build/Objects-normal/arm64
    STRINGSDATA_ROOT = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build
    STRINGS_FILE_INFOPLIST_RENAME = YES
    STRINGS_FILE_OUTPUT_ENCODING = binary
    STRIP_BITCODE_FROM_COPIED_FILES = YES
    STRIP_INSTALLED_PRODUCT = YES
    STRIP_STYLE = all
    STRIP_SWIFT_SYMBOLS = YES
    SUPPORTED_DEVICE_FAMILIES = 1,2
    SUPPORTED_PLATFORMS = iphonesimulator iphoneos
    SUPPORTS_MACCATALYST = NO
    SUPPORTS_TEXT_BASED_API = NO
    SWIFT_EMIT_LOC_STRINGS = NO
    SWIFT_OBJC_BRIDGING_HEADER = ManagerZP/Supporting Files/ManagerZP-Bridging-Header.h
    SWIFT_PLATFORM_TARGET_PREFIX = ios
    SWIFT_VERSION = 5.0
    SYMROOT = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products
    SYSTEM_ADMIN_APPS_DIR = /Applications/Utilities
    SYSTEM_APPS_DIR = /Applications
    SYSTEM_CORE_SERVICES_DIR = /System/Library/CoreServices
    SYSTEM_DEMOS_DIR = /Applications/Extras
    SYSTEM_DEVELOPER_APPS_DIR = /Applications/Xcode.app/Contents/Developer/Applications
    SYSTEM_DEVELOPER_BIN_DIR = /Applications/Xcode.app/Contents/Developer/usr/bin
    SYSTEM_DEVELOPER_DEMOS_DIR = /Applications/Xcode.app/Contents/Developer/Applications/Utilities/Built Examples
    SYSTEM_DEVELOPER_DIR = /Applications/Xcode.app/Contents/Developer
    SYSTEM_DEVELOPER_DOC_DIR = /Applications/Xcode.app/Contents/Developer/ADC Reference Library
    SYSTEM_DEVELOPER_GRAPHICS_TOOLS_DIR = /Applications/Xcode.app/Contents/Developer/Applications/Graphics Tools
    SYSTEM_DEVELOPER_JAVA_TOOLS_DIR = /Applications/Xcode.app/Contents/Developer/Applications/Java Tools
    SYSTEM_DEVELOPER_PERFORMANCE_TOOLS_DIR = /Applications/Xcode.app/Contents/Developer/Applications/Performance Tools
    SYSTEM_DEVELOPER_RELEASENOTES_DIR = /Applications/Xcode.app/Contents/Developer/ADC Reference Library/releasenotes
    SYSTEM_DEVELOPER_TOOLS = /Applications/Xcode.app/Contents/Developer/Tools
    SYSTEM_DEVELOPER_TOOLS_DOC_DIR = /Applications/Xcode.app/Contents/Developer/ADC Reference Library/documentation/DeveloperTools
    SYSTEM_DEVELOPER_TOOLS_RELEASENOTES_DIR = /Applications/Xcode.app/Contents/Developer/ADC Reference Library/releasenotes/DeveloperTools
    SYSTEM_DEVELOPER_USR_DIR = /Applications/Xcode.app/Contents/Developer/usr
    SYSTEM_DEVELOPER_UTILITIES_DIR = /Applications/Xcode.app/Contents/Developer/Applications/Utilities
    SYSTEM_DEXT_INSTALL_PATH = /System/Library/DriverExtensions
    SYSTEM_DOCUMENTATION_DIR = /Library/Documentation
    SYSTEM_EXTENSIONS_FOLDER_PATH = ManagerZP.app/SystemExtensions
    SYSTEM_EXTENSIONS_FOLDER_PATH_SHALLOW_BUNDLE_NO = ManagerZP.app/Library/SystemExtensions
    SYSTEM_EXTENSIONS_FOLDER_PATH_SHALLOW_BUNDLE_YES = ManagerZP.app/SystemExtensions
    SYSTEM_KEXT_INSTALL_PATH = /System/Library/Extensions
    SYSTEM_LIBRARY_DIR = /System/Library
    TAPI_ENABLE_PROJECT_HEADERS = NO
    TAPI_VERIFY_MODE = ErrorsOnly
    TARGETED_DEVICE_FAMILY = 1
    TARGETNAME = ManagerZP
    TARGET_BUILD_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Products/Release-iphoneos
    TARGET_NAME = ManagerZP
    TARGET_TEMP_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build
    TEMP_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build
    TEMP_FILES_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build
    TEMP_FILE_DIR = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex/ManagerZP.build/Release-iphoneos/ManagerZP.build
    TEMP_ROOT = /Users/admin/Library/Developer/Xcode/DerivedData/ManagerZP-ezowgosbmvojxibukyyyuuflsclt/Build/Intermediates.noindex
    TEST_FRAMEWORK_SEARCH_PATHS =  /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/Library/Frameworks /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS15.5.sdk/Developer/Library/Frameworks
    TEST_LIBRARY_SEARCH_PATHS =  /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/usr/lib
    TOOLCHAIN_DIR = /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain
    TREAT_MISSING_BASELINES_AS_TEST_FAILURES = NO
    UID = 501
    UNLOCALIZED_RESOURCES_FOLDER_PATH = ManagerZP.app
    UNLOCALIZED_RESOURCES_FOLDER_PATH_SHALLOW_BUNDLE_NO = ManagerZP.app/Resources
    UNLOCALIZED_RESOURCES_FOLDER_PATH_SHALLOW_BUNDLE_YES = ManagerZP.app
    UNSTRIPPED_PRODUCT = NO
    USER = admin
    USER_APPS_DIR = /Users/admin/Applications
    USER_LIBRARY_DIR = /Users/admin/Library
    USE_DYNAMIC_NO_PIC = YES
    USE_HEADERMAP = YES
    USE_HEADER_SYMLINKS = NO
    USE_LLVM_TARGET_TRIPLES = YES
    USE_LLVM_TARGET_TRIPLES_FOR_CLANG = YES
    USE_LLVM_TARGET_TRIPLES_FOR_LD = YES
    USE_LLVM_TARGET_TRIPLES_FOR_TAPI = YES
    USE_RECURSIVE_SCRIPT_INPUTS_IN_SCRIPT_PHASES = YES
    VALIDATE_PRODUCT = YES
    VALIDATE_WORKSPACE = NO
    VALID_ARCHS = arm64 x86_64
    VERBOSE_PBXCP = NO
    VERSIONPLIST_PATH = ManagerZP.app/version.plist
    VERSION_INFO_BUILDER = admin
    VERSION_INFO_FILE = ManagerZP_vers.c
    VERSION_INFO_STRING = "@(#)PROGRAM:ManagerZP  PROJECT:ManagerZP-2310"
    WRAPPER_EXTENSION = app
    WRAPPER_NAME = ManagerZP.app
    WRAPPER_SUFFIX = .app
    WRAP_ASSET_PACKS_IN_SEPARATE_DIRECTORIES = NO
    XCODE_APP_SUPPORT_DIR = /Applications/Xcode.app/Contents/Developer/Library/Xcode
    XCODE_PRODUCT_BUILD_VERSION = 13F100
    XCODE_VERSION_ACTUAL = 1341
    XCODE_VERSION_MAJOR = 1300
    XCODE_VERSION_MINOR = 1340
    XPCSERVICES_FOLDER_PATH = ManagerZP.app/XPCServices
    YACC = yacc
    _WRAPPER_CONTENTS_DIR_SHALLOW_BUNDLE_NO = /Contents
    _WRAPPER_PARENT_PATH_SHALLOW_BUNDLE_NO = /..
    _WRAPPER_RESOURCES_DIR_SHALLOW_BUNDLE_NO = /Resources
    __CODE_SIGNING_ALLOWED_appletvos = NO
    __CODE_SIGNING_ALLOWED_iphoneos = NO
    __CODE_SIGNING_ALLOWED_watchos = NO
    arch = arm64
    variant = normal

```

输出了从命令行对 Project 执行 Build 操作所使用的 Build Settings 信息。



参考：

[Xcode Build Setting 整理](https://blog.csdn.net/zhhelnice/article/details/106891643)

[xcode 1](https://help.apple.com/xcode/mac/10.0/#/dev382dac089)

[xcode 2](https://help.apple.com/xcode/mac/10.0/#/itcaec37c2a6)