# AIM VISION 2526 Final Assessment

26 届 算法视觉组新队员 入队考核项目仓库

## 关于仓库

这次你需要使用我们仓库 template 的同时，将自己的仓库设为私有（Private）。

同时请在仓库设置中依次将如下几位用户添加为 Collaborators，以便我们能访问你的代码进行评分：

- lvxin1024
- Calc1te
- HNRobert

请在你的 SSH 配置中添加下面的主机以便你可以通过 SSH 并远程调试的方式完成本次作业，我们最后会根据你的用户目录下的代码和环境配置情况进行评分。

我们为你提供了这个平台，便于你注册你的 linux 用户，填写用户名并设置密码，可选修改默认 Shell (如果你不知道那些选项是什么以及怎么用，默认即可)。

[http://lumgr.radar.uonaim.hnrobert.space](http://lumgr.radar.uonaim.hnrobert.space)

使用邀请码：`ae29332a-dc39-431e-92fb-19164b41f6e7`

如果你在完成注册后，你可以顺便继续在这个平台上完成一些简单的操作，比如添加 SSH 公钥，修改你的 Git 用户名和邮箱 等 （同你的 GitHub 个人账户）。

接下来可以使用下面的 SSH 配置，修改 `your_username` 为你刚注册使用的用户名，然后在终端 `ssh AIM-RADAR` 并输入密码来连接到各位需要用到的的开发服务器：

```conf
# in your ~/.ssh/config
Host AIM-RADAR
  HostName dev.uonaim.tech
  User your_username
  Port 51222
  ForwardX11 yes
  ForwardX11Trusted yes
```

进入之后，你就可以开始配置你的环境，并在你的用户目录下 clone 你的仓库并完成作业了。

这时你 clone 和 push 的时候请使用 SSH 的方式认证，而不是 http。

你可以通过 X11 Forwarding 的方式，转发从 ssh 命令行启动的图形界面窗口，来辅助你完成程序的测试。你可以自行上网搜索相关的教程。

## 作业要求

1. 克隆你的仓库到开发环境，即你的用户目录下
2. 完成 `tasks` 目录下 [README.md](./tasks/README.md) 文件描述的尽可能多的任务，且确保可以在我们的服务器上快速复现你的代码运行结果
3. 将你的代码 push 回你的 GitHub 仓库

## 提交方法

1. 请确保你已经将所有代码 push 回你的 GitHub 仓库。
2. 提交你的学号和仓库链接到这里: [https://forms.cloud.microsoft/r/ezRUyMY49b](https://forms.cloud.microsoft/r/ezRUyMY49b) （只支持一次提交，请确保信息正确无误，如有需要你也可以继续在提交后完善仓库内容）

## 时间安排

你有一个寒假的时间来完成这个作业。作业完成的截止日期为 2026/3/1 (周日) 23:59:59。如果这个时间点过后我们还没有看到你的代码提交，且我们在服务器上没有看到你的作业进展，我们将视为你放弃了这次考核。

在开学后的两周内，我们会逐个邀请各位在现场展示寒假的作业成果，现场连接到开发服务器上，打开你的工作区，进行项目功能的演示和答辩。请做好准备。

## 评分标准

这次，我们不会有一个严格的评分标准。你需要做的是让我们看到你的能力以及你所作的努力。你可以自由发挥，甚至可以在 `tasks` 目录下新建子任务来扩充你自己的项目，来让这个项目对你来说更可用。
