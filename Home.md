# 新手常见问题

1. `Error response from daemon: pull access denied for lobehub/lobechat, repository does not exist or may require 'docker login':`
- 这类问题迷惑新手的错误提醒，你千万不要认为这需要登录。实际和登录没有任何关系。这个错误全是因为你的**马虎导致**。归因如下
## 名称错误
名称错误包括不限于 镜像名称错误、作者名称错误、镜像标签错误 这三类 都要排查。强烈建议去人家仓库先看看名称。标签错误非常容易被人忽略。
- 标签错误举例来说，通常情况下一个镜像都有latest标签，但这件事不绝对。有些镜像作者并不会设置latest标签，若你硬要拉取，一定会报错。
- 镜像名称错误举例：https://github.com/wukongdaily/DockerTarBuilder/issues/35 
## 仓库位置错误
有些镜像并非存在`hub.docker.com`  ,而是存在github的docker仓库，这是两个不同的仓库，如果开发者只上传到了github仓库。
那么你拉取的时候又不去指明仓库，就肯定拉取不下来。
- 举例来说，如果你要的镜像位于github仓库，那么你需要加上`ghcr.io` 这样的命名空间，如下图所示
<img src="https://github.com/user-attachments/assets/73947b23-c4fa-4134-8061-92fb211dd654" width=30% height=30% />

## 平台架构错误
- 镜像是分架构的，常见架构有`linux/amd64 (即x86-64平台)、linux/arm64(即arm64平台）、linux/arm/v7(就是arm32）` 三类。
- 如果你硬要拉取一个作者没有开发过的平台，也一定会报错的。
- 举例来说，你选择了32位arm架构的一个工作流，但是你要的这个镜像，人家作者没有开发过32位arm这个平台。因此一定会报错的。
