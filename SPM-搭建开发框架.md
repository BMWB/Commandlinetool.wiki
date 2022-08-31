为了开发 command line tool（CLI），我们需要创建一个新的文件夹，并使用 swift package manager（SPM）来初始化项目

`$ mkdir CommandLineTool`  
`$ cd CommandLineTool`  
`$ swift package init --type executable`

最后一行的 type executable 参数将告诉 SPM，我们想创建一个 CLI，而不是一个 Framework。

## 项目里的文件

在 SPM 初始化项目后，我们会得到如下的一个文件夹结构

` .`
 `├── Package.swift  `
 `├── README.md  `
 `├── Sources  `
 `│   └── CommandLineTool  `
 `│       └── main.swift  `
 `└── Tests  `
     `├── CommandLineToolTests  `
     `│   ├── CommandLineToolTests.swift  `
     `│   └── XCTestManifests.swift  `
     `└── LinuxMain.swift  `
