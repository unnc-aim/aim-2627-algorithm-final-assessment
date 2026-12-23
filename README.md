# AIM VISION 2627 Final Assessment

UNNC AIM Robotics 2627 届 算法组新队员 入队考核项目仓库

## 关于仓库

这次你需要使用我们仓库 template 的同时，将自己的仓库设为私有（Private）。

同时请在仓库设置中依次将如下几位用户添加为 Collaborators，以便我们能访问你的代码进行评分：

- Gentle-Lijie
- Calc1te
- hnrobert

你将会使用「远程连接开发服务器调试」的方式完成本次作业，我们最后会根据你的用户目录下的代码和环境配置情况进行评分。

我们为你提供了这个平台，便于你在注册机上注册你的 linux 用户/填写用户名/设置密码。

[https://lumgr-radar-aim.unnc.space](https://lumgr-radar-aim.unnc.space)

使用邀请码：`b62e7bc3-63cb-4497-8d51-7a55eafc4a56`

如果你在完成注册后，你需要继续在这个平台上添加对应自己设备的 SSH 公钥，还可以顺便修改你的 Git 用户名和邮箱 等 （同你的 GitHub 个人账户）。

接下来可以使用下面的 SSH 配置，修改 `your_username` 为你刚注册使用的用户名，然后在终端 `ssh aim-radar-space` 或者在 `eduroam` 下 `ssh aim-radar-eduroam` 并使用你在面板上配置的 SSH key 来连接到各位需要用到的的开发服务器：

```conf
# in your ~/.ssh/config
Host aim-radar-space
  HostName aim.unnc.space
  User your_username
  Port 51222
  ForwardX11 yes

Host aim-radar-eduroam
  HostName 10.176.29.102
  User your_name
  ForwardX11 yes
```

进入之后，你就可以开始配置你的环境，并在你的用户目录下 clone 你的仓库并完成作业了。

这时你 clone 和 push 的时候请使用 SSH 的方式认证，而不是 http。

你可以通过 X11 Forwarding 的方式，转发从 ssh 命令行启动的图形界面窗口，来辅助你完成程序的测试。你可以自行上网搜索相关的教程。

## 作业要求

1. 克隆你的仓库到开发环境，可以是你的用户目录下的某个合适位置
2. 完成 `tasks` 目录下 [README.md](./tasks/README.md) 文件描述的尽可能多的任务，且确保可以在我们的开发服务器上快速复现你的代码运行结果
3. 将你的代码 push 回你的 GitHub 仓库

## 提交方法

1. 请确保你已经将所有代码 push 回你的 GitHub 仓库且设置了合适的 Collaborator。
2. 提交你的学号和仓库链接到这里: [https://forms.cloud.microsoft/r/639jX0Xsxy](https://forms.cloud.microsoft/r/639jX0Xsxy)

## 时间安排

你有一个寒假的时间来完成这个作业。作业完成的截止日期为 2027/2/14 (周日) 23:59:59。如果这个时间点过后我们还没有看到你的代码提交，且我们在开发服务器上没有看到你的作业进展，我们将视为你放弃了这次考核。

在开学后的两周内，我们会逐个邀请各位在现场展示寒假的作业成果，现场连接到开发服务器上，打开你的工作区，进行项目功能的演示和答辩。答辩时我们会将 `/home/materials/input.mp4` 替换为一段未公开的录像，在你的工作区现场运行，请确保你的程序可以直接复现运行结果，并且不依赖针对公开视频的特定处理。请做好准备。

## 评分?

这次，我们不会有一个严格的评分标准。你需要做的是让我们看到你的能力以及你所作的努力。你可以自由发挥，甚至可以在 `tasks` 目录下新建子任务来扩充你自己的项目，让这个项目对你来说更可用。如果你想这么做，请在确保可以快速复现你的成果的同时，做好比较全面的文档，包括但不限于 它是什么 / 它能达成什么目的 等。
