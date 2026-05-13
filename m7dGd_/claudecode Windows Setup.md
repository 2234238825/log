# claudecode Windows安装

场景：在办公室的windows原机上装一个claude

前提：需要科学上网，clash安装包传上来了，默认都安装过git了

[Clash.Verge\_1.3.8\_x64-setup.exe](file/Clash.Verge_1.3.8_x64-setup_ZsmrjXsAbS.exe "Clash.Verge_1.3.8_x64-setup.exe")

**大致步骤**：

- windows环境安装nodeJS，claude
- deepseek API开放平台
- 下载一个cc switch&#x20;
- vscode安装claude组件

### 1. windows环境安装nodeJS和claude

#### 1.1 安装OpenJS.NodeJS

命令：winget install OpenJS.NodeJS

```powershell 
PS D:\claude> winget install OpenJS.NodeJS
“msstore”源要求在使用前查看以下协议。
Terms of Transaction: https://aka.ms/microsoft-store-terms-of-transaction
源要求将当前计算机的 2 个字母的地理区域发送到后端服务才能正常工作，(例如"US")。

是否同意所有源协议条款?
[Y] 是  [N] 否: Y
已找到 Node.js [OpenJS.NodeJS] 版本 26.1.0
此应用程序由其所有者授权给你。
Microsoft 对第三方程序包概不负责，也不向第三方程序包授予任何许可证。
正在下载 https://nodejs.org/dist/v26.1.0/node-v26.1.0-x64.msi
  ██████████████████████████████  32.9 MB / 32.9 MB
已成功验证安装程序哈希
正在启动程序包安装...
安装程序将请求以管理员身份运行。期待提示。
已成功安装
```


验证是否安装成功：

```javascript 
PS C:\Users\c1673> node --version
v26.1.0
```


#### 1.2 node更改缓存位置，我C盘没空间了

**1.2.1 通过Set-ExecutionPolicy更改执行策略，不然npm不能更改缓存路径**

```powershell 
PS C:\Windows\system32> Get-ExecutionPolicy
Restricted
PS C:\Windows\system32> Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

执行策略更改
执行策略可帮助你防止执行不信任的脚本。更改执行策略可能会产生安全风险，如 https:/go.microsoft.com/fwlink/?LinkID=135170
中的 about_Execution_Policies 帮助主题所述。是否要更改执行策略?
[Y] 是(Y)  [A] 全是(A)  [N] 否(N)  [L] 全否(L)  [S] 暂停(S)  [?] 帮助 (默认值为“N”): Y
```


**1.2.2 设定globle和cache路径**

```bash 
PS C:\Windows\system32> npm config set prefix "D:\tool\nodejs\node_global"
PS C:\Windows\system32> npm config set cache "D:\tool\nodejs\node_cache"
```


### 1.2 安装claude code

**1.2.1 命令：npm install -g @anthropic-ai/claude-code**

```markdown 
PS D:\claude> npm install -g @anthropic-ai/claude-code

added 2 packages in 21s
npm notice
npm notice New minor version of npm available! 11.13.0 -> 11.14.1
npm notice Changelog: https://github.com/npm/cli/releases/tag/v11.14.1
npm notice To update run: npm install -g npm@11.14.1
npm notice
```


**1.2.2 设置环境变量**

- 查询claude位置

```powershell 
PS D:\claude> npm config get prefix
D:\tool\nodejs\node_global
```


- 将D:\tool\nodejs\node\_global 和 D:\tool\nodejs\node\_global\bin目录设置进环境变量

![](image/企业微信截图_17785677839736_gk6G1laR-v.png)

**1.2.3 检查是否安装好**

```powershell 
PS C:\Users\c1673> claude --version
2.1.139 (Claude Code)
```


### 2 deepseek开放平台买key

[ DeepSeek | 深度求索 深度求索（DeepSeek），成立于2023年，专注于研究世界领先的通用人工智能底层模型与技术，挑战人工智能前沿性难题。基于自研训练框架、自建智算集群和万卡算力等资源，深度求索团队仅用半年时间便已发布并开源多个百亿级参数大模型，如DeepSeek-LLM通用大语言模型、DeepSeek-Coder代码大模型，并在2024年1月率先开源国内首个MoE大模型（DeepSeek-MoE），各大模型在公开 https://www.deepseek.com/](https://www.deepseek.com/ " DeepSeek | 深度求索 深度求索（DeepSeek），成立于2023年，专注于研究世界领先的通用人工智能底层模型与技术，挑战人工智能前沿性难题。基于自研训练框架、自建智算集群和万卡算力等资源，深度求索团队仅用半年时间便已发布并开源多个百亿级参数大模型，如DeepSeek-LLM通用大语言模型、DeepSeek-Coder代码大模型，并在2024年1月率先开源国内首个MoE大模型（DeepSeek-MoE），各大模型在公开 https://www.deepseek.com/")

2.1 进入API开放平台

![](image/image_dH14Qx5D1q.png)

2.2 充值，想充多少充多少

2.3 创建key api 。创建后记得保存密钥，删除就无法找回

![](image/企业微信截图_1778568046305_6uP_2GkY4f.png)

2.4 模型有这些： deepseek-v4-pro\[1m]  和 deepseek-v4-flash等，配cc switch的时候会用到

[接入 Claude Code | DeepSeek API Docs Claude Code 是一个运行在终端内的 AI 编程助手。 https://api-docs.deepseek.com/zh-cn/quick\_start/agent\_integrations/claude\_code](https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code "接入 Claude Code | DeepSeek API Docs Claude Code 是一个运行在终端内的 AI 编程助手。 https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code")

### 3 安装cc switch&#x20;

#### **3.1 登录github ， 搜索cc switch ，进入发布下载页面**

下载位置：zip文件解压缩直接点执行程序就能运行了

[  https://github.com/farion1231/cc-switch/releases](https://github.com/farion1231/cc-switch/releases "  https://github.com/farion1231/cc-switch/releases")

![](image/企业微信截图_17785683292361_taytCNBr4d.png)

[CC-Switch-v3.14.1-Windows-Portable.zip](file/CC-Switch-v3.14.1-Windows-Portable_wjwMRuuval.zip "CC-Switch-v3.14.1-Windows-Portable.zip")

#### 3.2 配置cc switch

**3.2.1 新增deepseek配置项**

![](image/企业微信截图_17785684873545_y6eEzvWNPq.png)

**3.2.** ​**2 配置内容**，填好key， 我这边模型映射主要搞了俩： deepseek-v4-pro\[1m]  和 deepseek-v4-flash

![](image/image_AJGh5JoG7F.png)

![](image/image_tjWdvCStiL.png)

**3.2.3 完成配置**后保存并使用，cc switch就配置好了，相当于claude code现在已经用的deepseek模型

![](image/image_YoIWiaan3g.png)

**3.2.** ​**4 验证：找个目录执行claude，问他是啥模型**

```markdown 
PS D:\claude> claude
Welcome to Claude Code v2.1.139
..........................................................

     *                                       █████▓▓░
                                 *         ███▓░     ░░
            ░░░░░░                        ███▓░
    ░░░   ░░░░░░░░░░                      ███▓░
   ░░░░░░░░░░░░░░░░░░░    *                ██▓░░      ▓
╭─── Claude Code v2.1.139 ───────────────────────────────────────────────────────────────────────────╮
│                                             │ Tips for getting started                             │
│                Welcome back!                │ Ask Claude to create a new app or clone a repository │
│                                             │ ──────────────────────────────────────────────────── │
│                   ▐▛███▜▌                   │ What's new                                           │
│                  ▝▜█████▛▘                  │ Check the Claude Code changelog for updates          │
│                    ▘▘ ▝▝                    │                                                      │
│                                             │                                                      │
│   deepseek-v4-pro[1m] · API Usage Billing   │                                                      │
│                  D:\claude                  │                                                      │
╰────────────────────────────────────────────────────────────────────────────────────────────────────╯

❯ 你现在是什么模型

● 我当前运行的是 deepseek-v4-pro[1m] 模型。

```


### 4 vscode安装claude code插件

4.1 安装claude code插件

![](image/企业微信截图_1778569670545_43Pyrr9bH5.png)

4.2 安装后点击这个新增的图标就可以问了

![](image/企业微信截图_17785698207221_d1-9hWlZ0I.png)

4.3 vs code版本太老会下载不了claude code插件，这时候需要更新vscode版本。在help下的check for Updates

![](image/image_ih797eWl1W.png)

升级有可能执行失败，会报错：

![](image/企业微信截图_17785653782250_8z2mQMawve.png)

这是因为你安装vscode的时候把安装目录选在了自定义位置，需要把你安装目录下的Code.exe文件拷贝到当前windows用户下的vscode目录：

拷贝到这里： C:\Users\c1673\AppData\Local\Programs\Microsoft VS Code

然后重新check for Updates就可以升级了

![](image/image_enRCTklPcN.png)
