# 简介

Maven, a [Yiddish word](https://en.wikipedia.org/wiki/Maven) meaning _accumulator of knowledge_, began as an attempt to simplify the build processes in the Jakarta Turbine project. There were several projects, each with their own Ant build files, that were all slightly different. JARs were checked into CVS. We wanted a standard way to build the projects, a clear definition of what the project consisted of, an easy way to publish project information, and a way to share JARs across several projects.  
Maven 一词源自意第绪语，意为“知识的积累者”。它最初是为了简化 Jakarta Turbine 项目的构建流程而诞生的。当时有多个项目，每个项目都有各自的 Ant 构建文件，而且彼此略有不同；JAR 文件还被直接提交到 CVS 中。**我们希望有一种标准化的项目构建方式，能够清晰定义项目的组成，便于发布项目信息，并支持多个项目之间共享 JAR 文件。**

The result is a tool that can now be used for building and managing any Java-based project. We hope that we have created something that will make the day-to-day work of Java developers easier and generally help them understand any Java-based project.  
如今，这一成果已发展为一款可用于构建和管理任何基于 Java 的项目的工具。我们希望它能让 Java 开发者的日常工作更加轻松，并帮助他们更好地理解任何基于 Java 的项目。

## Maven 的目标

Maven 的主要目标：让开发者能够以最短的时间组织和构建 Java 项目。

实现方式：

- 让构建过程变得简单
- 提供统一的构建系统
- 提供高质量的项目信息
- 鼓励更好的开发实践

### 让构建过程变得简单

虽然使用 Maven 并不能免除了解底层机制的需要，但 Maven 确实能让开发者免于处理许多细节。

### 提供统一的构建系统

Maven 使用项目对象模型（POM）和一组插件来构建项目。一旦你熟悉了一个 Maven 项目，就知道所有 Maven 项目的构建方式。这在浏览多个项目时可以节省大量时间。

### 提供高质量的项目信息

Maven 提供有用的项目信息，其中部分取自你的 POM，部分则由项目源代码生成。

例如，Maven 可以提供：

- 直接从源代码控制系统生成的变更日志
- 交叉引用的源代码
- 由项目管理的邮件列表
- 项目所使用的依赖项
- 单元测试报告

第三方代码分析产品也提供 Maven 插件，可将其报告添加到 Maven 提供的标准信息中。

### 提供最佳实践开发指南

Maven 旨在汇集当前最佳实践开发的原则，并使项目便于朝这一方向推进。

例如，单元测试的规范、执行和报告是使用 Maven 时常规构建周期的一部分。当前的单元测试最佳实践被用作指导原则：

- 将测试源代码保存在单独但与主源码树平行的源代码树中
- 使用测试用例命名约定来定位和执行测试
- 让测试用例自行设置其运行环境，而不是为测试准备而定制构建过程

Maven 还协助完成项目工作流程，例如发布和问题管理。

Maven 还提供了一些关于如何组织项目目录结构的指导原则。一旦你熟悉了这种布局，就能轻松浏览其他使用 Maven 的项目。

虽然 Maven 对项目布局采取了一种有主见的方式，但出于历史原因，一些项目可能并不符合这一结构。尽管 Maven 被设计为能够灵活适应不同项目的需求，但如果要兼顾所有情况，就会损害其设计目标。

如果你的项目具有无法重新组织的特殊构建结构，你可能不得不放弃部分功能，甚至完全无法使用 Maven。

## 功能概要

简而言之，Maven 的主要功能如下：

- 遵循最佳实践的简单项目设置——几秒钟即可启动新项目或模块——
- 在所有项目中保持一致的用法——新加入项目的开发人员无需适应期——
- 出色的依赖管理，包括自动更新、依赖闭包（也称为传递性依赖）——
- 能够同时轻松处理多个项目——
- 拥有庞大且不断增长的库和元数据仓库，开箱即用，并与最大的开源项目建立了安排，以便实时获取其最新版本——
- Extensible, with the ability to easily [write plugins](https://maven.apache.org/plugin-developers/) in Java or scripting languages-  
    可扩展，能够轻松地用 Java 或脚本语言编写插件——
- Instant access to new features with little or no extra configuration.  
    几乎无需或无需额外配置即可即时使用新功能。
- Ant tasks for dependency management and deployment outside of Maven-  
    用于 Maven 之外依赖管理和部署的 Ant 任务——
- Model based builds: Maven is able to build any number of projects into predefined output types such as a JAR, WAR, or distribution based on metadata about the project, without the need to do any scripting in most cases.  
    基于模型的构建：在大多数情况下，Maven 能够根据项目的元数据，将任意数量的项目构建为预定义的输出类型，例如 JAR、WAR 或发行包，无需编写任何脚本。
- Coherent site of project information: Using the same metadata as for the build process, Maven is able to generate a website or PDF including any documentation you care to add, and adds to that standard reports about the state of development of the project. Examples of this information can be seen at the bottom of the left-hand navigation of this site under the “_Project Information_” and “_Project Reports_” submenus.  
    统一的项目信息站点：Maven 使用与构建过程相同的元数据，能够生成网站或 PDF，包括您希望添加的任何文档，并自动生成关于项目开发状态的标准报告。此类信息的示例可在本站左侧导航栏底部的“Project Information”（项目信息）和“Project Reports”（项目报告）子菜单下查看。
- Release management and distribution publication: Without much additional configuration, Maven will integrate with your source control system (such as Subversion or Git) and manage the release of a project based on a certain tag. It can also publish this to a distribution location for use by other projects. Maven is able to publish individual outputs such as a JAR, an archive including other dependencies and documentation, or as a source distribution.  
    发布管理与分发发布：无需太多额外配置，Maven 即可与您的源代码控制系统（如 Subversion 或 Git）集成，并根据特定标签管理项目发布。它还可以将发布内容发布到分发位置，供其他项目使用。Maven 能够单独发布输出内容，例如 JAR、包含其他依赖项和文档的归档文件，或源代码分发包。
- Dependency management: Maven encourages the use of a central repository of JARs and other dependencies. Maven comes with a mechanism that your project's clients can use to download any JARs required for building your project from a central JAR repository much like Perl's CPAN. This allows users of Maven to reuse JARs across projects and encourages communication between projects to ensure that backward compatibility issues are dealt with.  
    依赖管理：Maven 鼓励使用中央 JAR 及其他依赖仓库。Maven 提供了一种机制，项目的使用者可以从中央 JAR 仓库下载构建项目所需的任何 JAR，这与 Perl 的 CPAN 类似。这使 Maven 用户能够在不同项目之间复用 JAR，并促进项目之间的沟通，以确保向后兼容性问题得到妥善处理。

## What is Maven Not?  
Maven 不是什么？[](https://maven.apache.org/what-is-maven.html#what-is-maven-not)

You might have heard some of the following things about Maven:  
你可能听说过关于 Maven 的以下一些说法：

- Maven is a site and documentation tool  
    Maven 是一个站点和文档工具
- Maven extends Ant to let you download dependencies  
    Maven 扩展了 Ant，使你能够下载依赖
- Maven is a set of reusable Ant scriptlets  
    Maven 是一组可复用的 Ant 脚本片段

While Maven does these things, as you can read above in the “What is Maven?” section, these are not the only features Maven has, and its objectives are quite different.  
虽然 Maven 确实具备上述这些功能，正如你在上文“什么是 Maven？”一节中所читать的那样，但这些并不是 Maven 的全部功能，其目标也大不相同。