关于 GitHub 与 Git 操作的教学部分，请大家自学。这里仅仅针对组长支出如何合作。

# 目录

1. [初始创建项目](#1-初始创建项目)
2. [日常开发项目](#2-日常开发项目)
3. [阶段性提交](#3-阶段性提交)

# 1 初始创建项目
首先请各位组长在 GitHub 上打开我的[改版过的xv6项目](https://github.com/sunziping2016/xv6-improved)后 Fork 我的项目。Fork 操作是 GitHub 所具有的，类似 Git 的 clone 操作，会将我现在的项目在你的 GitHub 上创建一个拷贝。
![github 1](https://cdn.pbrd.co/images/fXWDAdRg9.png)

而后，在**你自己的主页**上选择复制 clone 地址，千万不要选择下载 zip 包。
![github 2](https://cdn.pbrd.co/images/fXZxqMmDT.png)

这个链接就可以用于跟在`git clone`命令后面，用于创建你电脑本地工作环境。

# 2 日常开发项目
组内的成员具体协作方式我不做干涉。建议组长日常通过`git push`命令将自己的每个 commit 提交到自己的 GitHub 上。这样我可以看到大家的进度。

这里特别重要的是同步上游（也就是我的）更改。各个组会将阶段性成果提交到我这里，我审核、合并后会通知大家，这时候需要大家尽快将新的更改合并到自己的项目上，已减少代码冲突的情况。如果某些组限于能力，这方面确实存在较大困难，可忽略一下内容跳到下一章，我会代为处理合并。

建议可以在 Git 中添加一条我的库。

    git remote add sunziping2016 git@github.com:sunziping2016/xv6-improved.git

这样各位组长通过以下命令即可同步我的更改。如果发生冲突，请手动处理。处理方法见各大教程。

    git pull sunziping2016

这里我强烈不推荐各位组长`git push`到我的项目上。我在早期向大家发出过协作邀请，但只有一人接受了，所以其实绝大多数人尚未有`git push`的权限。但无论如何，这可能造成整个代码库混乱。具体阶段性提交操作见下一章。

# 3 阶段性提交
首先这里的阶段性提交不是指一个`git commit`，而是一个feature的完成，相对而言会包含多个commit。一次阶段性提交包含以下几步：

1. 同步我的更改以处理可能的冲突。若按照上面的操作就是`git pull sunziping2016`。如果存在困难，可忽略这步。
2. `git push`将更改提交到自己的 GitHub 主页。这步不可省略。
3. 向我发起 Pull request。请在你自己的 GitHub 主页，点击 Pull request。同样，如果存在困难，可以联系我代为合并。![github3](https://cdn.pbrd.co/images/fYljS2T1V.png)

请大家积极早些时间已经稳定下来的代码，这样可以减少潜在的冲突。
