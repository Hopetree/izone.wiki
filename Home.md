# izone 个人博客运行指导

⚠️ 如果使用最新分支 master，请参考我博客这篇文章，文章持续更新，适用于最新master分支：https://tendcode.com/subject/article/izone-install-docs/

## 分支及tag介绍
首先，每个分支和tag的主要功能都是一样的，只是为了方便不同的使用或者部署方式而做了一些不同的改动，所以需要根据自己的需求选择合适的分支或tag。
### v1-1.0 tag
v1-1.0 tag 是一个快速使用的tag，这个tag的主要特点是只需要安装依赖库之后就可以直接运行，不依赖MySQL和Redis两个数据库，所以也避免了很多刚开始想尝试本博客项目的人去安装这两个数据库，本tag是最基本的版本，拉取到本地即可运行，具体运行步骤可以参考下面的知道：

运行指导：https://github.com/Hopetree/izone/wiki/v1-1.0

### v2-1.0 tag
v2-1.0 tag是一个类生产环境tag，这个tag的特点是需要依赖MySQL和Redis两个数据库，所以需要自行先安装并运行这2个数据库，然后配置数据库的一些参数再运行。

运行指导：https://github.com/Hopetree/izone/wiki/v2-1.0

### master 分支
master 分支是一个容器化运行分支，这个分支与 v2 分支最大的区别是使用了很多的环境变量作为配置参数，这个改动也是为了更好的与容器化部署结合。

运行指导：https://tendcode.com/subject/article/izone-install-docs/

### 其他分支
其他分支可能是作者自己使用的一些针对自己的需求进行改动的分支，会增加一些个性化设置，这些个性化设置可能需要一些其他的设置才能正常运行，所以不建议拉取使用。

