# 更新日志

本文件记录面向使用者的版本变更，按版本倒序排列。

> 内部实现细节、缺陷根因分析与文档维护记录不在本文件维护。

---

## [v1.9.8] - 2026-12-05

### 修复

- **账号与会话安全**：登出、改密、重置密码、调整角色、停用账号或停用 / 删除租户后，旧的访问令牌、刷新令牌与「记住此设备」立即失效，临时令牌不能再当作访问令牌使用。登录失败次数按账号稳定计数，换 IP 或并发请求无法绕过锁定；MFA 待验证令牌限制试错、用后即废并防重放，日志不再记录 MFA 密钥与验证码明文。已绑定邮箱的账号须先解绑原邮箱才能换绑，验证码按用途隔离；更换 MFA 验证器需同时输入当前验证器的动态验证码，个人设置页已补上对应输入框与提示。找回密码设置新密码后，此前所有会话与刷新令牌失效，须用新密码重新登录。
- **越权与租户隔离**：灰度演练的启动、投递与报表全链路按租户过滤，构造其他租户的受试者 ID 不再能读取或影响对方数据。操作员拉取公司、部门与收件人时受授权范围与分组权限约束，不能把未授权分组或目标人加入自己的演练分组。同步源绑定的公司与迁入部门须属于当前租户，并识别组织数据中的环路。删除模板前准确核对引用，避免误删其他模板；全局模板附件改为登录后才能访问。
- **演练与追踪**：演练只能从草稿启动，重复点击启动只成功一次，套餐额度不会被重复扣减。已过期但仍暂停的演练在到期后正常结束，相关追踪数据同步清理；已结束、已终止或已过期的演练不再接收打开、点击与提交事件。落地页只接受合法格式的追踪 ID 与限定大小的表单提交，移除可劫持页面的标签，并限制跳转、提交与嵌套行为。
- **文件与下载安全**：附件只接受存储目录内的普通文件，阻断绝对路径、目录穿越与跨租户引用；备份导入修复路径越界问题，并限制压缩包清单大小。克隆时清洗上传的 SVG 与未知类型文件，下载内容在受限环境中打开，不能在控制台域名下执行脚本。
- **外部请求与回调**：内网地址拦截覆盖更多私有网段与 IPv6 保留段，并防止通过域名解析绕过；AI 调用、网页克隆、同步与发信测试统一走同一套防护，外部请求不跟随重定向且限制响应体大小。新增可信代理配置，只采信来自本机或内网代理的转发来源地址；退信回调同时配置密钥与 IP 白名单时须两者都通过。
- **验证码、配额与其他**：修复并发请求重复使用同一张图形验证码的问题；邮箱验证码校验后立即失效，失败按次计数、超限即失效，发送前先做冷却限制以免并发重复发送。租户管理员新建或重置操作员密码时，密码有效期设置真正生效；修复并发下操作员配额超配。测试发信时若目标地址变更，不再复用已保存凭据；发信网关的自定义发件地址必须属于租户域名。审计日志清理敏感内容并只记录允许的操作；通知连接校验来源，单用户超过连接上限时断开旧连接。

### 变更

- 新用户首次登录时，「温馨提示」「服务计划预警提示」与「内置授权提示」依次弹出，不再叠在一起或错位。
- 演练报告中的敏感输入在入库前即显示为 `****** (已脱敏)`，涉及密码、口令、验证码、令牌、银行卡号与证件号等字段，仅保留「用户填过」这一事实用于统计；升级前已保存的历史数据不自动改写。
- 导出公共模板与微课库备份时，压缩包密码改走请求头，不再放在 URL 查询串里。

### 升级注意

- 本版无数据库表结构变更，重启服务即可。启动时会给历史上由管理员创建、尚未标记的收件人分组补上「公开」标记；操作员自己创建的私有分组不受影响。
- 新增两个可选环境变量：`TRUSTED_PROXIES`（默认可信本机与 Docker 私网段 `127.0.0.1,::1,172.16.0.0/12`）与 `DATA_ENCRYPTION_KEY`（至少 32 字节；不设置则沿用 `JWT_SECRET` 加密，设置后可解密旧数据，便于独立轮换）。若控制台前还有自建反向代理，请将其网段补入 `TRUSTED_PROXIES`，否则限流与 IP 白名单看到的是代理地址。
- 退信回调的鉴权更严：同时配置 `BOUNCE_CALLBACK_SECRET` 与 `BOUNCE_CALLBACK_ALLOWED_IPS` 时须两者都通过（此前命中 IP 白名单可跳过签名）。升级后请确认发信侧回调脚本同时带签名头部，否则退信事件会被拒绝。
- 若 AI 模型、同步源或发信网关部署在内网，请确认已在「系统设置 → 安全设置 → 平台接口与访问防护 → 允许访问内网」中登记，否则统一防护会拦截对应请求。
- 被停用的账号不能再通过早先发出的激活链接自行复活；确有需要时由管理员在用户管理中重新放行。
- 追踪统计只计入处于「运行中」或「投递中」的演练任务；升级前已结束或已暂停的演练若仍有零散回调，不再计入统计。

---

## [v1.9.7] - 2026-12-01

### 新增

- **顶栏与侧栏**：顶栏租户名称后补上主域名（竖线分隔），同名租户可区分；未配置域名时不显示分隔线，超管视角不变。左侧菜单分组改为手动收放，展开与收起只随点击组标题变化，跨组跳转不会收起已打开的分组；状态刷新后保持。
- **配额直接显示在页面上**：目标人页右侧常驻显示「当前收件人 x / y」与「已配置 n 个域名，已使用 m 个」；演练分组页的配额放在「新建演练组」旁。窄屏优先完整显示收件人数，域名部分缩略；「查看本页帮助」固定在 tab 栏最右。
- **投递进度入口**：点击「开始投递」后直接给出「查看投递进度」，进入数据报告页查看实时进度（每 3 秒刷新）；运行中任务的报告入口仅在确实投递时显示「进度查询」，投递结束自动变回「数据报告」。
- **模板复制二次确认**：邮件、落地页与附件模板复制前先弹窗确认并显示模板名，避免误点产生副本。

### 变更

- **演练有效期与启动要求**：新建与编辑抽屉去掉开始时间，只保留结束日期（按当天 23:59:59 到期，早于今天的日期不可选）；手动启动与定时预约统一要求距到期至少 24 小时。
- **未启动演练的展示与筛选**：新建与编辑不再记录开始时间，未启动的演练显示「尚未开始」；列表排序与「今天 / 近 7 天」筛选按建档时间计入这些演练，不再排到末尾或被整批筛掉。草稿行的「启动」改为橙色文字链。
- **演练活动抽屉排版统一**：字段按「图标标题 + 控件 + 一行提示」排布，组信、推荐微课程、有效期、定时启动与灰度统一为同形状分框，切换模式时内容不再跳动；定时启动与灰度的开关移到标题行右侧，有效期与定时启动的日期框定宽对齐。审批意见、审批流水两个区标题补图标，「待审批」提示改为紧贴审批意见输入框的一行说明。
- **报告页「查看计划」**：改为与演练任务页一致的只读抽屉，补齐学习环节、定时启动、灰度与审批区，固定分配 / 随机组信按统一版式显示。
- **浅色模式**：右侧内容区改为纯白，移除底部版权条；登录页、门户页与帮助页及深色模式不受影响。
- **模板编辑器**：切换或关闭标签前先保存最后一笔改动，浏览器刷新与直接关标签也会兜底保存；「不保存退出」仍不保存。
- **深色模式按钮配色统一**：按钮组、普通按钮与数字输入的步进按钮跟随主题取色，不再出现白底深字。

### 修复

- 修复「查看本页帮助」定位到章首而非对应小节：现按文档中显式声明的定位跳转，五个页面的帮助入口都能到达对应章节；帮助入口图标与信息图标统一，改为新标签页打开，租户管理页遗漏的入口一并补上。
- 修复英文界面偶尔显示中文：目标人成长详情、脚本区，以及帮助 / 快速上手 / 白皮书三本手册页的图片悬浮提示与加载态，均改为跟随界面语言显示。
- 修复深色模式下审批流水等位置的状态标签显示为白底，改为跟随主题取色。

### 升级注意

- **剩余有效期不足 24 小时的演练将无法启动**：升级前检查草稿、已暂停与已预约的演练，若结束日期已过或不足一天，请先在抽屉里往后延，否则启动与定时任务都会失败（定时任务失败只在通知里显示「定时启动失败」，不会自动顺延）。
- **前端静态资源缓存策略需手工补配**：存量环境请按《部署指南-生产环境》「升级到 v1.9.7」一节补配；不补不影响功能，仅每次进入控制台需要重新下载入口资源。
- 本版无数据库结构调整，重启服务后按现有表结构运行；升级时请按部署指南完成前端资源替换。

---

## [v1.9.6] - 2026-11-17

### 新增

- **找回密码自助重置**：登录页新增「忘记密码」，输入用户名或已绑定邮箱后，重置链接发至该邮箱，30 分钟内有效且仅可使用一次；链接经邮件安全网关预扫描不会被提前作废。找回密码页始终要求图形验证码；邮箱未验证、账号停用、邮件发送不可用或请求过于频繁时，弹窗给出下一步处理建议，不暴露限流层级与剩余时间。超管可在「系统设置 → 用户安全策略」关闭「启用找回密码」（默认开启）；关闭后入口隐藏、相关请求一律拒绝，已发出的链接同时失效，重新开启后立即恢复。
- **登录图形验证码与发送频率可配**：「系统设置 → 用户安全策略 → 登录防爆破策略」新增「启用登录图形验证码」（默认关闭），开启后登录须先答题，题目一次性有效、点击即换、登录失败自动换新。新增「找回密码与邮箱验证频率」分组，同账号发送间隔与每日上限、全平台每日上限等五项可调，超出范围的值保存时即被拦截。找回密码与图形验证码的限流可在「接口访问控制」中单独调整，获取验证码不占用登录额度。
- **顶栏自检与创建演练预检**：顶栏新增自检状态条——超管查看平台自检，租户管理员与操作员查看演练环境自检；通过 / 待处理 / 未通过三档配色，仅有未通过项时提示叹号，点击就地展开抽屉。顶栏、演练列表与自检抽屉展示同一份结论，不再互相矛盾。新建演练抽屉顶部加入五项创建前预检，缺项即禁用保存并提供「去配置」入口，全部通过时给出确认。分享自检链接后，打开时按角色自动展开对应抽屉。平台自检不再将控制台来源列为必检项，标准同源部署不再出现红色项。
- **创建演练后的下一步与灰度试投**：创建成功后提示「立即启动 / 预约发送 / 稍后再说」（开启审批的租户为「去提交审批」），并说明当前仍为草稿及实际发信时机。「先小范围试投」默认开启但不自动选人，提示先指定试投范围；试投人数与勾选状态保持一致。
- **模板、分组与演练互跳**：模板与收件人分组列表新增「用此模板发起演练」/「发起演练」，直接打开预填好的新建演练抽屉；公共库模板的「复制新建」由「更多」菜单移为固定按钮。新建演练未选模板时，跳转直接落到公共库视图。
- **目标人导入与租户创建收尾**：导入结果弹窗新增「导出失败明细」与「去建分组」，导出内容与页面显示一致；导入模板示例域名改为 `example.com`。创建租户后弹出收尾清单并标注未完成步骤，租户列表新增「就绪状态」列；用户管理左栏的用户数与「缺管理员」提示在用户增删改后即时刷新。

### 变更

- 目标人、演练活动、平台管理与租户用户相关的错误提示改为按界面语言返回，中文界面不再夹英文；缺失的英译与白皮书、快速上手空态一并补齐。
- 演练列表、目标人等页面的环境提示改为「一行结论 + 自检入口」，明细统一收进自检抽屉。
- 演练活动、目标人、发信网关、模板中心与租户管理页面新增「本页帮助」，直达帮助中心对应章节。
- 发信网关、目标人同步、AI 模型配置与通知邮件 SMTP 的内网地址拦截提示补全设置路径与开关名称。

### 修复

- 修复清空「CORS 允许来源」后包括登录在内的请求被拒绝：控制台自身来源始终放行，白名单仅用于指定其他允许来源。
- 修复动态分组成员数被放大：勾选部门时不再计入无关联的公司成员，组织节点无法解析成员时按 0 人处理；存量分组仍按原意识别，无需重建。
- 修复演练投递尾部偶发自动暂停：重试中的邮件不再被误判为投递中断。
- 修复投递自愈过程中个别作业被置为永久「待处理」的问题，改为下个周期继续重试。
- 修复找回密码 / 重置密码页右上角按钮位置与主题切换方向异常。

### 升级注意

- 找回密码的一次性链接保存在 Redis；未配置 Redis 时仅单实例有效。多实例部署请确保 Redis 可用；后端重启后尚未使用的链接会失效，让用户重新发起即可。
- 本次仅新增系统设置项，无数据库结构调整；默认值与升级前行为一致（找回密码开启、登录验证码关闭），无需立即操作。
- 开启「启用登录图形验证码」后，所有账号登录均需答题；依赖脚本或第三方集成自动登录的部署请勿开启，或改为人工登录后再操作。
- 发信网关不在本机且使用内网地址时，仍需保持「允许访问内网」开启；本版仅修正提示路径，拦截行为不变。
- 升级时请按部署指南完成前端资源替换。

---

## [v1.9.5] - 2026-11-14

### 新增

- **帮助手册按角色提供**：帮助中心按超级管理员 / 租户管理员 / 操作员三种视角提供，分别 15 / 10 / 7 章，每个角色只看到自己有入口的功能；章节编号连续，正文交叉引用改为章节名链接，标题、封面、页眉与导出文件名均带角色后缀。超管可在页面顶部切换三种视角预览与导出。
- **快速上手指南分平台版与租户版**：平台版含 5 步接入流程、交付清单、九项自检、常见问题与检查表，仅超管可读；租户版维持原有六步。超管可切换两本并导出。
- **左侧菜单分组**：超管与租户管理员的菜单按「演练运营 / 安全培训 / 数据与审计 / 系统管理」归类，同一功能在不同角色下同组同位；同一时刻只展开一组，进入页面自动展开当前组，手动收起不会被弹开；整列收起时忽略分组、全部展开。
- **邮件队列监控独立页面**：原顶栏抽屉改为独立页面（系统管理 → 邮件队列监控），含健康状态、最后更新时间、自动刷新（默认 15 秒）、四张指标卡、作业层的待处理 / 发送中 / 最老待投递与积压明细 Top 20；轮询仅在停留期间进行，刷新失败会提示并保留上次数据。
- **首次登录引导与空状态引导**：新部署首次登录弹出一次按角色给出的下一步建议；演练列表、发信网关、目标人、演练分组、模板中心为空时给出下一步按钮或说明，无权限角色只提示联系管理员。演练环境检查新增「邮件模板」一项。

### 变更

- 顶栏的发信队列状态只显示「正常 / 积压 / 严重积压」三档文字，不再带具体数量，数量见监控页面。
- 三个文档页面（快速上手 / 白皮书 / 帮助中心）头部控件顺序统一为「搜索 → 切换 → 导出 → 语言 → 主题」。
- 引导弹窗标题统一为「温馨提示」；超管主按钮改为「执行演练环境自检」，点击直接进入自检。
- 租户列表新增「管理员数量」列（含已停用账号，无可用管理员时标红）；用户管理左栏显示租户用户数与用量。

### 修复

- 修复超管退出登录时登录页误报「通知设置加载失败」。
- 修复用户管理左栏两个列表窗口因宽度溢出重叠、演练报告页左侧菜单无高亮。
- 修复 1366×768 及以下分辨率侧边栏底部入口无法显示。
- 修复英文帮助手册「邮件队列监控」一节断句破损、图片插在句中。

### 升级注意

- 升级后需重启后端服务。
- 帮助手册改为按角色分章随产品提供，旧版整本不再读取；现场自行维护过整本副本的，需改为分章维护。
- 新增引导标记字段，启动时自动迁移添加，无破坏性改动；存量账号首次登录也会看到一次引导，跳过即可。

---

## [v1.9.4] - 2026-11-07

### 新增

- **可回退的版本升级链路**：新增 `upgrade.sh`，上传新版本包后一条命令完成升级，依次执行「数据库导出 → 停服 → 文件快照与校验 → 落盘 → 安装 → 健康检查」，任一步失败自动恢复到升级前；`--dry-run` 只做预检（架构、版本、磁盘空间、必需文件）。新增 `rollback.sh`，支持 `--list` / `--latest` / `--snapshot <目录>`，默认只回退程序，加 `--with-db` 才连数据库一起回退。
- 升级快照包含数据库、配置、程序与 systemd 单元，不含上传文件目录；默认保留最近 3 份，可用 `--keep N` 调整。
- 安装脚本新增 `--strict`：升级中数据库迁移失败或后端未在健康检查窗口内就绪会明确报错，不再静默成功。

### 变更

- 名称类输入统一收口：租户、用户、部门、公司、模板、分类、微课程、AI 模型名等不再接受 `\ / ; : < > " | ? *` 与不可见字符；邮件主题、报告标题等自由文本只拒不可见字符。中文、空格、括号以及 `' & , ( ) [ ] = + - @` 等正常写法不受影响。
- 配置了表单规则的页面在失焦时即时提示；无表单规则的场景在提交或导出前拦截，不必等后端返回错误。

### 修复

- **演练邮件主题与纯文本正文出现乱码**：主题或纯文本正文含 `'`、`&`、`+` 等字符时，收件人会看到 `O&#39;Brien` 这类 HTML 实体。现在只有 HTML 正文继续转义，主题与纯文本按纯文本渲染，显示与填写一致。
- 邮件头字段补齐净化：来自备份导入、EML 导入等路径，若变量携带换行，无法再插入额外的 `Bcc`、`RCPT` 行。
- **SMTP 宿主机校验**：修复自定义宿主机使用 1025 / 2525 端口即可绕过端口限制的问题；宿主机现在按域名、IPv4 地址或主机名规则校验，1025 / 2525 仅对内置网关开放，第三方网关仍只能用 25 / 465 / 587。
- 存量 SMTP 配置若宿主机带下划线、IPv6 字面量等不符合新规则的写法，会在下一次发送或连接测试时被拦下，需改为合法主机名或 IPv4 地址。

### 升级注意

- 升级后需重启后端服务。
- 已有环境不要手工解压覆盖升级，请改用 `upgrade.sh`；现场还没有该脚本时，先从升级包中取出再执行。
- 本次无破坏性数据库变更，升级失败可自动回退程序；`rollback.sh --with-db` 会丢弃升级后写入的数据，务必确认后再用。
- 名称校验只作用于新增、编辑与导入：存量数据不会被自动改写，但若已有名称包含上述特殊字符，再次编辑保存时需先改名；CSV 导入改为逐行累计失败，不再因一行出错中断整批。

---

## [v1.9.3] - 2026-11-05

### 修复

- **退出登录后旧凭证仍能下载文件**：登出、改密、账号被禁用或被强制下线后，旧凭证在控制台已失效，但仍可访问文件下载地址；若凭证来自超级管理员，还可跨租户读取任意文件。现在文件服务与其他功能走同一套会话校验，凭证失效即按未登录处理，页面内联的图片、字体不受影响。
- **历史遗留文件等同于公开目录**：早期上传、未带租户归属的文件此前对所有人无条件放行，任意扩展名都可匿名下载。现在仅图片、字体等页面内联资源允许匿名访问；其他类型需被公共模板或系统设置引用，否则匿名返回 401、登录用户返回 403，超级管理员仍可下载用于排查。此类无归属文件在现有实例中已基本清空，正常业务文件的访问不受影响。
- **低等级租户可读取未授权的高级模板**：此前可凭模板 ID 直接读取未获授权的公共模板全文。现在详情、克隆与列表现使用同一套可见性判定，未授权访问返回 403；列表中能看到的模板不受影响。

### 变更

- 下线 6 项没有任何调用方的闲置功能：旧版报告详情、部门路径重算、租户域名查询、注册申请详情，以及两处旧版 AI 用量统计；这些入口已无调用，保留只会扩大可攻击面。
- 租户记录已不存在、但此前单独授权过该租户时，克隆公共模板由「拒绝」改为「放行」，与列表展示口径一致。

### 升级注意

- 升级后需重启后端服务。
- 自建脚本如仍调用被下线的 6 项能力，升级后会收到 404：报告详情与 AI 用量改用新的对应能力，其余已无替代，需移除调用。
- 文件下载收紧后，若某个非图片文件此前依赖「无归属即公开」被外部访问，现在需要由公共模板或系统设置引用，或由超级管理员手动下载。

---

## [v1.9.2] - 2026-11-03

### 新增

- **演练环境自检（超管侧）**：超管仪表盘新增「系统配置检查」9 项（授权与租户 5 项、系统配置 4 项），每项可「去配置」一键跳转对应设置；租户管理员同步补上该入口，操作员不显示无权访问的入口。
- **内置免费授权提示**：超管首次登录弹出可用范围清单，可勾选「下次不再提醒」；顶栏新增内置授权提示，切换到正式授权后自动消失；服务计划到期提醒同步改版。
- **官网**：支持中英文切换，与控制台共用语言设置；页脚新增「联系我们」，「私有化部署」补软件包下载与安装指南；首页文案更新为「AI 驱动的钓鱼邮件演练与安全意识培训平台」。

### 变更

- **内置免费授权收紧外链与自定义内容**：未激活或过期实例只能使用追踪链接（模板按钮与文本链接不可指向任意地址），自定义 HTML、脚本、二维码、外链及新增附加域名一并关闭；存量附加域名仍可使用或移除，只是不可新增。公共模板上限由 50 套上调至 100 套。
- **顶栏状态标签统一**：「系统后台」「租户」「发信队列」外观统一，emoji 图标替换为矢量图标。

### 修复

- 追踪外网根地址与跨域来源不再带默认值兜底，避免演练链接与打开像素失效（未填写时仅打印告警、不阻断）。
- 收紧授权状态信息：客户名称与授权签发/到期时间现仅登录后可见，匿名访问不再返回。
- 修复换域名后微课堂图库与模板缩略图坏图，域名变更后无需修复存量数据。
- 免费试用申请页移动端工具条改为贴顶显示。

### 升级注意

- **请核对「演练追踪外网根地址」**：不再有默认值兜底，库中旧值不会自动清理；未配置时演练邮件链接与打开像素失效，且仅在后端日志提示。
- **内置授权收紧不追溯存量**：正式授权到期回落内置授权后，含自定义外链或 HTML 的模板需清理后才能继续编辑。

---

## [v1.9.1] - 2026-11-01

### 变更

- **用户管理改为左租户栏 + 右用户列表**：右侧只显示所选租户的用户，点「全部租户」回到全局视角；租户栏支持按名称、域名或租户 ID 过滤，输入后回车直接选中。
- 新建用户默认落在左侧选中的租户，停在「全部租户」时留空需显式选择，避免租户建错归属后只能删号重建。
- **品牌名统一跟随系统名称**：官网页面的品牌名、版权、标题、description 与分享卡片标题均读取「系统设置 → 系统名称」，私有化部署可替换为客户自己的名称。
- 控制台浏览器标签标题与登录页大标题未自定义时按「系统名称 + 演练控制台」生成，版权按系统名称与当前年份拼接，不再写死产品名。
- 官网版式微调：锚点跳转后区块留白收紧、首屏移除副标题标签、各区块标语改为正式表述、页脚移除版本号。

### 修复

- 官网刷新不再闪出默认品牌名：先隐藏品牌名，取到系统设置后再显示，并缓存到本地供后续刷新直接套用。
- 修复 `install.sh` 数据库预检误判，避免「库已存在」被判为不存在、空服务器被判为已有其他库而终止安装。
- 目标库不存在、本机却残留旧数据目录时，安装脚本会明确提示「这更像旧数据未迁移，继续将建出空库」。

---

## [v1.9.0] - 2026-10-31

### 新增

- **营销官网（可选启用）**：纯静态产品官网，可与产品同机部署，改文案无需重新构建；`install.sh --with-site` 发布、`--no-site` 收回、不带参数保持现状。官网文件始终随产品提供，客户私有化实例默认不启用，`/` 仍进控制台。
- **演练任务定时启动**：可预约启动时间（不早于下一分钟整）并支持取消，到点由后台自动启动，失败会发通知；列表新增「已预约」状态。
- **开箱即用的内容库**：首次初始化随包导入 85 套诱饵邮件模板与 85 个配套落地页，以及 22 门微课堂课程、107 道题与配图，装好即可直接搭演练。
- **版本可见**：`phishgenix-server -version` 与 `phishgenix-cli -version` 不读数据库、不读配置文件，配置异常时同样可用；启动日志首行带版本号。
- `phishgenix-cli tenant update` 新增域名、配额、演练审批、可信四组参数。

### 变更

- **产品更名为 PhishGenix**：界面文案、邮件与报告、帮助文档、程序与服务名、默认安装路径、数据库名等统一改名。
- 系统设置改为子标签页（安全设置、系统授权各自拆分），各块独立保存。
- 入口收敛：免费试用入口只保留在营销官网，官网内「登录」统一表述为「控制台」。
- 用户管理操作列固定为三项，「更多」承载低频操作；历史与已停用服务计划收敛为「仅可删除」。

### 修复

- 修复全新机器上安装失败或输出突然截断：MySQL 就绪改为按容器生命周期判定并计时等待，迁移失败最多重试 3 次。
- 修复升级后「部署成功却登录不了」：启动后端前核对目标库，缺失且无其他业务库时自动建库，情况不明时终止安装并打印处理指引。
- 修复未配置「系统访问根地址」时仍能保存演练，导致员工提交后拿不到学习链接。
- 修复已发布官网的实例重跑安装脚本会把官网关掉。
- 修复作业状态落库锁冲突导致演练被无故暂停，以及自动重试链路从未真正生效的问题。
- 修复回收站删除租户后域名仍被占用。
- 修复计次套餐被错误拦截（演练人次上限与授权单场人数上限混用）。

### 升级注意

- **产品更名属破坏性变更**：旧部署标识、旧学习链接、旧 DNS 核验记录与旧备份档名均不兼容，已有环境建议按全新部署处理。
- **首页地址变化**：产品首页从 `/` 变为 `/dashboard`；未启用官网时 `/` 自动跳转，老书签照旧可用。
- **官网默认不启用**：已启用官网的实例升级时不要顺手加 `--no-site`，否则会被收回。
- **内置模板与课程只导入一次**：后续版本更新内置内容对已安装实例无效，管理员主动删除的内容也不会恢复。
- **自注册默认开放**：新装实例默认开启自注册（`ALLOW_SELF_REGISTRATION=true`），已存在的配置不会被覆盖。

---

## [v1.8.0] - 2026-10-21

### 新增

- **内置免费授权**：不导入授权证书也能完成初始化并直接使用，按内置额度运行（1 个租户、5 个用户、1 个发信网关、单次演练 50 人、累计 500 人、同时 1 场演练）。内置授权仅开放自定义模板，AI、模板导入与克隆、备份恢复、报表导出、界面定制、多语言、微课堂、自注册均关闭。
- 正式授权到期后不再直接停服，而是回落内置额度继续运行，系统设置页顶部会明确提示当前处于内置免费授权。
- **微课堂、自注册纳入授权范围**，未授权时相关入口与功能一并不可用；新建或修改演练时学习环节只剩「自定义外链」可选，存量任务保留原有配置。
- **AI 能力纳入授权门控**，未开通时「统计分析 → AI 用量」标签置灰并给出原因。

### 变更

- 授权判定统一为「证书已激活且开关为真」，未激活、已过期、时钟回拨一律按未授权处理。
- 系统设置 → 授权页增加微课堂、自注册两项状态；未提供证书时来源显示为「内置免费授权」。
- 仓库不再内置 demo 授权文件，本地开发环境同样按内置授权运行。

### 修复

- 富文本渲染补做 HTML 清洗（法律文档、微课程编辑与浏览、门户课程大厅），修复从外部导入的课程内容可注入脚本的问题；白名单不放行 `iframe` / `script` / `style`，`data:` 内联资源同样拦截。
- 登录页的免费试用入口不再延迟出现。

### 升级注意

- 正在使用微课堂或自助注册的环境，需重新签发含对应开关的证书，旧证书缺这两项会按未授权处理；自助注册还需部署层 `ALLOW_SELF_REGISTRATION` 同时为真。
- 未导入正式证书时按内置额度运行，已超出额度的数据不会被删除，但相关新增操作会被拒绝。
- 富文本中若曾用 `iframe` 嵌入或 `data:` 内联图片，升级后不再渲染，需改为外链图片。

---

## [v1.7.0] - 2026-10-18

### 新增

- **中招—学习—测验闭环**：学习链接带签名令牌，免登录直接作答课后测，提交即出成绩与解析，只认首次提交，重复作答不刷分。
- 演练报告新增四张学习指标卡（已学习、未学习、学习参与率、课后测全对人数）与中招人员学习明细，支持服务端分页与一键导出 Excel。
- **演练学习环节可配置**：不配置学习、自动推荐课程、手动选课、自定义外部链接四种形态；手动选课只列「已发布且已配置课后测」的课程。
- **演练环境自检**：一键并发检查服务计划次数、租户可信状态、发信网关、目标与分组，逐项给出就绪状态与下一步动作，只读可重复执行。
- 目标人导入模板补齐手机号、职位，支持「导入到指定公司」；批量修改归属时公司必选、部门可选。
- 系统设置新增「全局设置」，集中配置系统访问根地址，用于学习链接、通知深链、自注册激活链接、模板缩略图等长期在线地址。

### 变更

- 用户管理列表的「手机号」列改为「邮箱」，搜索新增「邮箱」选项。
- 课后小测题数上限由 5 道放宽到 10 道，随机抽取默认由 3 道改为 5 道。

### 修复

- 发信网关的「发信账号邮箱」不再豁免系统自带发信服务，与第三方网关同一套域名校验。
- 安装脚本数据库迁移改为单文件幂等执行，修复密码提取时把行内注释当成密码导致迁移静默失败的问题。
- 导入 CSV 时，部门路径首段与公司同名不再重复建出同名层级。
- 动态令牌绑定时，验证器显示的账号优先取登录邮箱，不再显示随机用户名。
- 发信网关测试信与自注册激活信改为 HTML + 纯文本双版本，修复中文主题在部分邮件服务器上乱码。

### 升级注意

- 此前依赖「微课堂根地址留空即回落追踪域名」的环境，升级后必须在全局设置中配置该地址，否则学习链接等长期地址拼不出来（无回落是有意设计）。

---

## [v1.6.0] - 2026-10-14

### 新增

- **免费试用自注册**：登录页新增「免费试用」入口，填写企业与联系人信息、通过图形验证码后提交，收到确认邮件并设置密码即可开通；是否需要人工审核由超级管理员配置。
- 采用「先验证、后建号」：提交阶段只登记申请单，域名与账号归属在打开确认邮件的那一刻判定，避免域名被空壳申请占住。
- 超级管理员新增「自注册管理」：申请单列表与状态计数、详情、放行、拒绝、重发确认信。
- 系统设置新增「自注册」标签页（开通模式、频控阈值、域名黑名单）与「技术支持设置」。
- 注册与激活全程防枚举、防滥用，对外不透露某个域名或邮箱是否已注册。
- **发信账号限定**：「发信账号邮箱」必须是完整邮箱，域名须落在租户自有域名或当前服务计划允许的目标域内。

### 变更

- 新建租户与自注册开通的最大操作员数统一默认为 1。
- 「内网地址限制」由常驻说明改为悬浮提示，长文案提示统一限宽 360px。

### 修复

- 修复登录页协议文字在残留浅色主题偏好时几乎不可读。
- 修复租户改级为试用后残留原服务计划、导致试用限制形同虚设。
- 修复「创建即试用」的租户没有带出服务计划、连一个目标人都无法创建。
- 修复 SMTP 配置页必填星号被挤到单独一行。

---

## [v1.5.0] - 2026-10-13

### 新增

- **登录邮箱绑定**：绑定后可用「邮箱 + 密码」登录，也支持继续用用户名登录；解绑改为验证码两段式确认，验证码 60 秒冷却、每日 10 次、错 5 次作废。
- 管理员可在用户管理页直接为用户改绑或清空登录邮箱。
- 新增「试用」服务级别（最低档），租户管理支持逐个调整服务级别与配额。
- **租户可信与域名核验**：未可信租户启动演练会被闸口拦截，修改租户域名自动作废已有核验。
- 新增轻量追踪角色 `-role=tracking`，追踪接收服务可与管理面分开部署。
- 登录前须勾选同意《隐私政策》与《产品服务协议》，协议改版后自动要求重新确认并记录确认版本与时间。
- 系统设置新增「演练草稿任务上限」（默认 50，配置 0 为不限）。

### 变更

- 通知邮件信封改为朴素排版，与发信网关测试信一致。
- 演练结束时间统一按当天 23:59:59 收口。
- 定时任务空转收敛，空闲期数据库访问大幅下降，活动期行为不变。

### 修复

- 修复服务端日志被写入系统日志文件、导致其持续膨胀。

---

## [v1.4.0] - 2026-10-11

### 新增

- **消息通知 · 邮件通道**：系统设置新增「通知设置」，可配置服务器、端口、发件人邮箱、密码、发信名称、邮件语言与发信速率；端口 25 / 465 / 587 自动匹配加密方式。
- 「测试」按钮固定自发自收，失败时直接回显失败环节与邮件服务器原始应答。
- 覆盖 8 类通知的中英双语主题与正文；通知邮件与演练发信完全隔离，不混入演练统计，也不被退信回调污染。
- 投递可靠性：仅对可恢复失败重试最多 2 次，重投前重新校验收件人是否仍可接收，通道级令牌桶限流默认 30 封/分钟。
- 消息中心支持勾选删除，只影响自己的那条消息。
- 用户新增「通知邮箱」字段，个人设置中的邮件通道开关可用。

### 变更

- 消息中心从「系统设置」迁到「个人设置」；操作员侧边栏收起「系统设置」入口。
- 内网访问开关收敛为一个「允许访问内网」总开关（默认关闭），并补上租户发信网关的内网地址校验；系统自带发信服务不受该开关约束。

### 修复

- 通知邮件的主题、正文与发信人展示名统一取「系统名称」，改名后不再出现两套名字。
- 修复消息列表总数重复扣减、导致翻到最后一页是空的。
- 全仓清理散落的旧产品名，本地存储键前缀随之改名，升级后异地登录提醒可能重新提示一次。

### 升级注意

- 旧的内网开关一律不再读取，升级后内网访问回到关闭状态；升级前开过任意一个的，需超级管理员在界面上重新开启一次。

---

## [v1.3.0] - 2026-10-10

### 新增

- **消息通知模块**：站内消息中心上线，右上角铃铛与未读徽标，WebSocket 实时推送、轮询兜底；覆盖演练审批、演练状态、服务计划到期三类通知。
- 通知范围开关化，分平台级与用户级两层，语义为「无记录即开启」，升级后不会把既有用户静默关掉。
- **统计分析模块**：AI 用量（多维度聚合 + 调用明细分页）与参演目标分析（重复中招分布、风险等级分布、综合安全评分）。
- 演练活动支持超级管理员按租户筛选，状态统计卡与列表同步收敛。
- 课程列表新增「学习次数」列；右上角新增角色标识；落地页移动端自适应。

### 变更

- 任务状态统一为七档口径（草稿 / 投递中 / 投递完成 / 待正式投递 / 已暂停 / 已结束 / 已终止），列表与统计卡同源。
- 下线遗留的租户级到期时间字段，租户可用期统一由套餐服务期承载。

### 修复

- 修复「投递中」统计漏行，以及报告「进行中」横幅未展示结束时间与剩余时长。
- 修复分组成员抽屉的请求风暴：5000 人分组打开一次从约 50 个请求降至 1 次。
- 修复消息详情抽屉在深色模式下不可读、通知深链无反应、批量已读在空参数下会全部标为已读。
- 升级不会覆盖现场修改过的配置与证书（仅提供 `*.example` 模板）；`install.sh` 自动为存量 Nginx 配置补齐 WebSocket 段。

---

## [v1.2.0] - 2026-10-07

### 新增

- **微课堂课后小测与题库**：支持手动指定与按标签随机两种组卷方式，发布前可预览抽题结果并诊断题量是否够抽。
- 题库支持单选题、多选题、判断题，中英双语题干与解析、难度标记、启停用与作答预览；可关联课程作为专属题。
- 支持从课程正文 AI 出题，设定题型配比与目标考点后生成候选题目，确认后逐条入库。
- **AI 模型调度**：一个 API 基地址下可挂载多个候选模型，按顺序依次尝试，排序语义为数字越大越优先。
- 回收站新增题库与模板中心入口；管理端「系统用户」与「用户管理」合并为一档。

### 修复

- 安全：封堵课程库备份包导入的任意文件写，并为回收站「彻底删除」补充状态守卫。
- 修复 AI 出题每次只返回单个标签。
- 微课堂图库改为「加载更多」，修复宽屏右侧留白；门户页头搜索框、面包屑与页脚在窄屏下的适配。

---

## [v1.1.0] - 2026-10-06

### 新增

- **微课堂模块上线**：超管管理端 + 免登录课程门户，前台路径统一为 `/training`；支持正文图片上传与图库、AI 生成课程、分类与标签（含英文名）。
- 操作员演练任务审批机制，演练列表审批状态独立成列。
- 演练支持 AI 推荐微课程，落地页学习链接可跟随推荐；微课堂根地址独立配置，与演练追踪根地址解耦。
- 支持租户级自配 AI 模型；AI 运行日志落盘并带能力标签，便于按业务类型排查。
- 目标人同步新增 Coremail APIWS V3 协议支持。
- 新增内置课程批量生成工具 `phishgenix-batch-courses`，随产品提供。

### 修复

- 修复微课堂切到空栏目时整页抖动、标签删除后遗留孤儿关联、图库中文文件名显示异常等界面问题。
- 修复登录页默认标题在英文环境下仍显示中文。

---

## [v1.0.1] - 2026-09-05

### 新增

- 报告编辑器支持所见即所得分页（编辑态即打印态），配套大纲跨章拖拽、撤销/重做、版本历史与并发冲突检测。
- AI 生成演练报告改为结构化返回，生成入口收敛至编辑器工具栏。
- 邮件队列实时监控：顶栏队列状态指示与监控抽屉详情。
- SMTP 网关支持按网关独立发送限速，全局默认速率移入系统设置的演练配置。
- 落地页提交响应支持「仅提示提交成功」模式，提交后展示内容全部可自定义。
- 演练仪表盘统计卡拆分为八项互斥口径，区分任务生命周期与投递进度。

### 修复

- 修复服务重启后孤儿作业导致演练投递卡死，并加固投递队列防积压。
- 修复队列为空时监控仍显示红色「严重积压」。
- 修复重复提交落地页表单会覆盖首次提交数据（现保留首次并记录处理状态）。
- 修复报告导出 PDF 的自动分页与文本框宽度自适应问题。
- 其他：操作员可见范围纳入授权动态分组成员，编辑器与深色模式若干样式修复。

---

## [v1.0.0] - 2026-08-18

首个正式发布版本，主要能力：

- 演练任务：邮件演练全流程（任务创建、SMTP 网关发送、进度控制、中断恢复）
- 行为追踪：邮件打开、链接点击、落地页提交、二维码扫描与退信回调
- 邮件模板与落地页：可视化编辑器、提交响应自定义、批量模板生成工具
- 收件人管理：部门/分组维护、批量导入
- 演练分析报告与导出
- 多租户隔离、分级角色授权与操作审计日志
- RSA 签名 License 授权机制
- 帮助中心（中/英文）
- 一键部署（install.sh + Docker Compose + Nginx）与后台运维命令行工具

---

# 🇬🇧 English Documentation

# Changelog

This file records user-facing changes, newest first.

> Internal implementation details, root-cause analyses, and documentation maintenance notes are not tracked here.

---

## [v1.9.8] - 2026-12-05

### Fixed

- **Accounts and sessions**: after sign-out, a password change or reset, a role change, an account being disabled, or a tenant being disabled or deleted, existing access tokens, refresh tokens, and "Remember this device" trust stop working immediately; temporary tokens can no longer be used as access tokens. Failed-login counting is per account and cannot be bypassed by changing IP or sending concurrent requests. Pending MFA tokens have a limited number of attempts, are single-use, and cannot be replayed; the logs no longer record MFA secrets or verification codes. An account with a bound login email must unbind it before binding a new one, and verification codes are scoped to their purpose. Changing the MFA authenticator now requires a code from the current authenticator, with the matching field and hints added in personal settings. Setting a new password through password recovery invalidates all earlier sessions and refresh tokens, so the user must sign in again with the new password.
- **Privilege and tenant isolation**: starting, delivering, and reporting on trial campaigns are all filtered by tenant, so constructing a subject ID from another tenant can no longer read or affect its data. Operators pulling companies, departments, or recipients are restricted to their authorized scope and group permissions and cannot add unauthorized groups or targets to their own campaign groups. A synchronization source's target company and moved departments must belong to the current tenant, and loops in organization data are detected. Template deletion now checks references precisely instead of deleting other templates by mistake, and global template attachments require sign-in.
- **Campaigns and tracking**: a campaign can only be started from a draft, and repeated clicks start it once and never deduct quota twice. Expired campaigns left paused now end properly at expiry and clear their tracking data; ended, terminated, or expired campaigns no longer accept open, click, or submission events. Landing pages accept only well-formed tracking IDs and size-limited form submissions, strip tags that can take over the page, and restrict navigation, submission, and embedding.
- **Files and downloads**: attachments are limited to ordinary files inside the storage directory, blocking absolute paths, directory traversal, and cross-tenant references; backup import fixes path traversal and limits the size of the archive manifest. Cloning sanitizes uploaded SVG and unknown file types, and downloaded content opens in a restricted context so it cannot run scripts on the console domain.
- **External requests and callbacks**: internal-address blocking now covers more private ranges and IPv6 reserved ranges and cannot be bypassed through domain resolution. AI calls, page cloning, synchronization, and mail delivery tests share one set of protections, and external requests do not follow redirects and have a capped response size. A trusted-proxy setting accepts forwarded source addresses only from local or intranet proxies; bounce callbacks configured with both a secret and an IP allowlist now require both to pass.
- **Verification codes, quotas, and other fixes**: concurrent requests can no longer reuse the same CAPTCHA. Email verification codes are consumed on validation, count failures, expire after the limit, and have a cooldown before sending so concurrent requests cannot send several messages at once. When tenant administrators create or reset an operator password, the password validity period now takes effect, and concurrent requests can no longer exceed the operator quota. Test mail no longer reuses saved credentials when the destination address has changed, and custom sender addresses on SMTP gateways must belong to the tenant domain. Audit logs drop sensitive payloads and only record permitted operations, and notification connections verify their origin and drop the oldest connection when a user exceeds the connection limit.

### Changed

- First login now shows the "Reminder", service plan warning, and built-in license notice one after another instead of stacking up or overlapping.
- Sensitive input in campaign reports is masked as `****** (masked)` before storage, covering passwords, codes, tokens, bank card numbers, and identity document numbers; only the fact that the user filled the field is kept for statistics. Historical data saved before the upgrade is not rewritten.
- Exporting public templates and micro-course library backups now carries the archive password in a request header instead of the URL query string.

### Upgrade Notes

- This release has no database schema change; restart the services to apply it. On startup, recipient groups previously created by administrators and not yet marked are marked as public; private groups created by operators are unaffected.
- Two optional environment variables were added: `TRUSTED_PROXIES` (localhost and Docker private ranges `127.0.0.1,::1,172.16.0.0/12` are trusted by default) and `DATA_ENCRYPTION_KEY` (at least 32 bytes when set; if unset, `JWT_SECRET` is used, and data written earlier can still be decrypted after setting it, allowing separate rotation). If a self-managed reverse proxy sits in front of the console, add its network to `TRUSTED_PROXIES`, otherwise rate limiting and IP allowlists see the proxy address.
- Bounce callback authentication is stricter: when both `BOUNCE_CALLBACK_SECRET` and `BOUNCE_CALLBACK_ALLOWED_IPS` are configured, both must pass (previously an IP allowlist match skipped the signature). After upgrading, make sure the sending-side callback script includes the signature header, or bounce events will be rejected.
- If AI models, synchronization sources, or SMTP gateways are deployed on an internal network, confirm they are registered under System Settings → Security Settings → Platform Interfaces and Access Protection → Allow Internal Network Access, or the unified protection will block their requests.
- Disabled accounts can no longer reactivate themselves through previously issued activation links; if needed, an administrator must re-enable the account in user management.
- Tracking statistics count only campaigns in "Running" or "Delivering" state. Stray callbacks from campaigns already ended or paused before the upgrade no longer count.

---

## [v1.9.7] - 2026-12-01

### Added

- **Top bar and sidebar**: the top bar now shows the primary domain after the tenant name, separated by a vertical bar, so tenants with the same name can be told apart. The separator is hidden when no domain is configured, and the super admin view is unchanged. Sidebar groups are now expanded and collapsed manually by clicking the group title; switching between groups no longer collapses a group you just opened, and the state survives a refresh.
- **Quotas shown on the page**: the targets page now permanently shows "Current recipients: x / y" and "n domains configured, m used" on the right instead of hiding them behind a hover. On the campaign groups page the quota sits next to "Create campaign group". On narrow screens the recipient count stays complete while the domain part is truncated, and "Page help" is pinned to the far right of the tab bar.
- **Clear entry to delivery progress**: "Start delivery" now leads directly to "View delivery progress", which opens the data report page with live progress refreshed every three seconds. For running campaigns the report entry reads "Progress" only while delivery is actually under way and returns to "Data report" once delivery ends.
- **Confirmation before copying a template**: copying an email, landing page, or attachment template now asks for confirmation and shows the template name, so an accidental click cannot create a duplicate.

### Changed

- **Campaign validity and start requirements**: the new/edit drawer no longer offers a start time and keeps only an end date (expiring at 23:59:59 on that day, with earlier dates unavailable). Both manual start and scheduled send require at least 24 hours remaining before expiry.
- **Display and filtering of not-yet-started campaigns**: new and edited campaigns no longer record a start time, and those not started show "Not started yet". List sorting and the "Today" / "Last 7 days" filters count them by creation time, so they are no longer pushed to the end or filtered out as a batch. The "Start" action on draft rows is now an orange text link.
- **Unified campaign drawer layout**: fields follow an "icon title + control + one-line hint" pattern. Group mail, recommended micro-courses, validity, scheduled send, and trial sending now use the same framed layout, so switching modes no longer shifts the content vertically. The scheduled-send and trial-send switches moved to the right of the title row, and the validity and scheduled-send date inputs share a fixed width. The approval history and approval comments sections gained icons on their titles, and the "Pending approval" notice moved from a banner at the top to a single line next to the approval comments field.
- **"View plan" on the report page**: now opens the same read-only drawer as the campaign tasks page, including the learning step, scheduled send, trial sending, and approval sections that were missing, with a consistent layout for fixed and random group mail.
- **Light mode**: the right-hand content area is now pure white and the bottom copyright bar was removed. The login page, portal, help pages, and dark mode are unaffected.
- **Template editor**: the last edit is saved before switching or closing a tab, and a browser refresh or direct tab close also triggers a save; "Exit without saving" still discards changes.
- **Consistent dark-mode buttons**: button groups, plain buttons, and number input steppers now follow the theme instead of showing dark text on a white background.

### Fixed

- Fixed "Page help" jumping to the start of a chapter instead of the relevant section: it now follows the explicit anchors declared in the documents, so the help entries on all five pages reach the right section. The help icon now matches the information icon, opens in a new tab (middle-click and copy-link work as expected), and the missing entry on tenant management was added.
- Fixed Chinese text occasionally appearing in the English interface: target growth details, the target scripting area, and image tooltips and loading states on the help, quick-start, and whitepaper pages now follow the interface language.
- Fixed status tags in places such as approval history showing a white background in dark mode; they now follow the theme.

### Upgrade Notes

- **Campaigns with less than 24 hours remaining cannot be started**: before upgrading, check campaigns that are still drafts, paused, or scheduled. If the end date has passed or is less than a day away, extend it in the drawer first; otherwise manual start and scheduled jobs both fail (a failed scheduled job only reports "Scheduled start failed" in notifications and is not automatically postponed).
- **Front-end static asset caching must be added manually on existing installations**: follow the "Upgrading to v1.9.7" section of the Production Deployment Guide. Skipping this does not affect functionality, but each visit to the console re-downloads the entry assets.
- This release has no database schema change; services run on the existing schema after a restart. Replace the front-end assets as described in the deployment guide when upgrading.

---

## [v1.9.6] - 2026-11-17

### Added

- **Self-service password reset**: the login page gained a "Forgot password" entry. Enter a username or bound email address and a reset link is sent to that address, valid for 30 minutes and usable once; a pre-click scan by a secure email gateway does not consume the link. The reset page always requires a CAPTCHA. When the account has no verified email, is disabled, mail delivery is unavailable, or requests are too frequent, a dialog offers a concrete next step without exposing rate-limit tiers or remaining seconds. Super admins can switch off the whole flow with "Enable password reset" under System Settings → User Security Policy (on by default). While off, the entry is hidden, all related requests are rejected, and links already issued stop working; re-enabling restores the flow immediately.
- **Configurable login CAPTCHA and sending frequency**: "Enable login CAPTCHA" was added under System Settings → User Security Policy → Login Brute-force Protection (off by default). When on, users must solve a CAPTCHA before signing in; each challenge is single-use, clicking the image loads a new one, and a failed login loads a new one automatically. A "Password reset and email verification frequency" group exposes five adjustable limits — the per-account resend interval and daily cap, the platform-wide daily cap, and the per-user interval and daily cap for email verification codes — with out-of-range values rejected on save. Password-reset and CAPTCHA rate limits can be tuned separately under Access Control, and fetching a CAPTCHA does not consume the login allowance.
- **Top-bar self-check and pre-campaign checks**: a self-check status strip was added to the top bar — platform self-check for super admins, campaign environment check for tenant administrators and operators. It uses three states (passed / pending attention / failed), shows an exclamation mark only when an item actually fails, and opens the drawer in place when clicked. The top bar, campaign list, and self-check drawer show the same conclusion instead of contradicting each other. The new-campaign drawer now runs five pre-creation checks: a missing item disables saving and offers a "Go to settings" link, while all items passing shows a confirmation. Opening a shared self-check link expands the corresponding drawer by role. The platform self-check no longer treats the console's own origin as a required item, so standard same-origin deployments no longer show a red item.
- **Next steps after campaign creation and trial sending**: creating a campaign now offers "Start now", "Schedule send", or "Later" ("Submit for approval" when approval is enabled), and explains that the campaign is still a draft and when mail will actually go out. "Send a small trial first" is on by default but selects nobody, prompting you to set the trial audience; the selection and its count stay in sync.
- **Template, group, and campaign cross-navigation**: template and recipient group rows gained "Start a campaign with this template" / "Start a campaign", opening a pre-filled new-campaign drawer. "Copy and create" for public library templates moved out of the "More" menu into a fixed button. When a new campaign has no template selected, the jump lands directly on the public library view.
- **Target import and tenant creation follow-up**: the import result dialog gained "Export failures" and "Create a group"; the exported CSV matches what is shown on screen, and the import template's sample domain is now `example.com`. Creating a tenant shows a follow-up checklist with outstanding steps and their entry points, and the tenant list gained a "Readiness" column. The user count and "no administrator" hint in the user management sidebar refresh immediately after users are added, changed, or removed.

### Changed

- Error messages for targets, campaigns, platform management, and tenant users are returned in the interface language instead of English, so Chinese interfaces no longer mix in English text; missing English translations and empty states in the whitepaper and quick-start guide were filled in as well.
- Environment hints on the campaign list, targets, and similar pages became "one-line conclusion + self-check entry", with details consolidated into the self-check drawer.
- Campaigns, targets, SMTP gateways, the template center, and tenant management gained a "Page help" link next to the title, jumping to the matching help center chapter.
- Internal-address blocking hints for SMTP gateways, target synchronization, AI model configuration, and notification email SMTP now include the complete settings path and switch name.

### Fixed

- Fixed requests, including login, being rejected after the "CORS allowed origins" list was cleared: the console's own origin is always allowed, and the allowlist now only specifies additional origins.
- Fixed inflated member counts in dynamic groups: selecting a department no longer includes unrelated company members, and an organization node whose members cannot be resolved counts as zero instead of expanding to all tenants. Existing groups are interpreted as before and need no rebuilding.
- Fixed campaigns occasionally pausing near the end of delivery: messages being retried are no longer mistaken for an interrupted delivery.
- Fixed individual jobs being left permanently pending during delivery self-healing; they are now retried in the next cycle.
- Fixed the position of the top-right buttons and the theme toggle direction on the password-reset and password-recovery pages.

### Upgrade Notes

- Password-reset one-time links are stored in Redis; without Redis, they work in a single instance only. Ensure Redis is available in multi-instance deployments; links not yet used are invalidated when the backend restarts, so ask the user to request a new one.
- This release only adds system settings and involves no database schema change. Defaults match the previous behavior (password reset on, login CAPTCHA off), so no immediate action is needed.
- Once "Enable login CAPTCHA" is on, every account must solve a challenge to sign in. Deployments relying on scripts or third-party integrations for automated login should leave it off or switch to manual login.
- When an SMTP gateway is off-host and uses an internal address, keep "Allow internal network access" enabled. This release only corrects the hint path; blocking behavior is unchanged.
- Replace the front-end assets as described in the deployment guide when upgrading.

---

## [v1.9.5] - 2026-11-14

### Added

- **Role-based help manual**: the help center now offers three perspectives — super admin, tenant administrator, and operator — with 15, 10, and 7 chapters respectively, each showing only the features that role can access. Chapter numbering is continuous, cross-references link by chapter name, and the title, cover, header, and exported file name carry the role suffix. Super admins can switch between the three perspectives to preview and export.
- **Platform and tenant quick-start guides**: the platform edition covers a five-step onboarding flow, delivery checklist, nine-item self-check, FAQs, and a checklist, and is readable only by super admins; the tenant edition keeps its original six steps. Super admins can switch between the two and export either.
- **Sidebar grouping**: super admin and tenant administrator menus are grouped into Simulation Operations, Security Training, Data and Audit, and System Management, so the same feature stays in the same group and position across roles. Only one group is expanded at a time, the current group opens automatically, and a manually collapsed group stays collapsed; collapsing the whole sidebar ignores groups and expands everything.
- **Dedicated mail queue monitoring page**: the former top-bar drawer is now a standalone page (System Management → Mail Queue Monitoring) with health status, last update time, auto-refresh (15 seconds by default), four metric cards, job-layer counts (pending, sending, oldest pending delivery), and the top 20 backlog entries. Polling runs only while the page is open, and a failed refresh shows a message while keeping the last successful data.
- **First-login and empty-state guidance**: a new deployment shows a one-time guide on first login with next steps by role; the campaign list, SMTP gateways, targets, campaign groups, and template center show next-step buttons or explanations when empty, and roles without permission are only told to contact an administrator. The campaign environment check gained a "mail template" item.

### Changed

- The top-bar mail queue status shows only "Normal", "Backlog", or "Severe backlog" without counts; counts are on the monitoring page.
- The document pages (quick start, whitepaper, help center) now share the header control order "Search → Switch → Export → Language → Theme".
- The guide dialog title is unified as "Reminder", and the super admin's primary button is now "Run environment self-check", opening the self-check directly.
- The tenant list gained an "Administrator count" column (including disabled accounts, highlighted when no administrator is available); the user management sidebar shows each tenant's user count and usage.

### Fixed

- Fixed the login page falsely reporting "Failed to load notification settings" when a super admin signs out.
- Fixed overlapping list panels in the user management sidebar and the missing highlight in the campaign report sidebar.
- Fixed the sidebar's bottom entry being unreachable at 1366×768 and below.
- Fixed a broken sentence and a misplaced image in the English help manual's mail queue monitoring section.

### Upgrade Notes

- Restart the backend service after upgrading.
- The help manual is now provided chapter by chapter per role, and the old single-volume manual is no longer read; environments that maintained their own full copy must switch to per-chapter maintenance.
- A guide marker field is added automatically during startup migration. It is a new column with no breaking change; existing accounts also see the guide once on first login and can skip it.

---

## [v1.9.4] - 2026-11-07

### Added

- **Reversible upgrade path**: `upgrade.sh` completes an upgrade with one command after the new package is uploaded, running database export, service stop, file snapshot and verification, deployment, installation, and health checks in sequence, and restoring the pre-upgrade state if any step fails; `--dry-run` performs pre-checks only (architecture, version, disk space, required files). `rollback.sh` supports `--list`, `--latest`, and `--snapshot <directory>`, rolling back code only by default, or code and database together with `--with-db`.
- Upgrade snapshots include the database, configuration, programs, and systemd units, but not the upload directory; the latest three are kept by default, adjustable with `--keep N`.
- The installer gained `--strict`: a failed database migration or a backend that does not become ready within the health-check window now reports an explicit error instead of succeeding silently.

### Changed

- Name inputs are unified: tenant, user, department, company, template, category, micro-course, and AI model names no longer accept `\ / ; : < > " | ? *` or invisible characters; free-text fields such as email subjects and report titles reject only invisible characters. Chinese characters, spaces, brackets, and normal symbols such as `' & , ( ) [ ] = + - @` are unaffected.
- Pages with form rules now validate on blur; scenarios without form rules are blocked before submission or export instead of waiting for a backend error.

### Fixed

- **Garbled subjects and plain-text bodies in campaign emails**: when a subject or plain-text body contained `'`, `&`, or `+`, recipients saw HTML entities such as `O&#39;Brien`. Only HTML bodies are now escaped; subjects and plain-text content render as plain text, matching what was entered.
- Mail header fields are now sanitized: paths that bypass form validation, such as backup and EML imports, can no longer inject extra `Bcc` or `RCPT` lines through newlines in variables.
- **SMTP host validation**: fixed custom hosts bypassing the port restriction by using port 1025 or 2525; hosts are now validated as a domain, IPv4 address, or hostname, ports 1025 and 2525 are reserved for the built-in gateway, and third-party gateways can still use only 25, 465, or 587.
- Existing SMTP configurations whose host contains underscores, IPv6 literals, or other forms that fail the new rules are blocked on the next send or connection test and must be changed to a valid hostname or IPv4 address.

### Upgrade Notes

- Restart the backend service after upgrading.
- Do not overwrite an existing installation by extracting manually; use `upgrade.sh`. If the script is not present, extract it from the upgrade package first.
- This release has no breaking database change, and a failed upgrade can roll back the code automatically; `rollback.sh --with-db` discards data written after the upgrade, so confirm before using it.
- Name validation applies only to creation, editing, and import: existing data is not rewritten, but a name containing the characters above must be renamed before it can be edited and saved again; CSV import now accumulates per-row failures instead of aborting the whole batch on one error.

---

## [v1.9.3] - 2026-11-05

### Fixed

- **Old credentials could still download files after signing out**: after sign-out, a password change, account disabling, or a forced logout, old credentials no longer worked in the console but could still access file download addresses; if they belonged to a super admin, they could read files across tenants. The file service now uses the same session validation as other features, inactive credentials are treated as signed out, and inline images and fonts on the page are unaffected.
- **Legacy files without a tenant acted as a public directory**: files uploaded early without tenant ownership were previously served to everyone, and any extension could be downloaded anonymously. Now only inline resources such as images and fonts allow anonymous access; other types must be referenced by a public template or system setting, otherwise anonymous requests receive 401 and signed-in users receive 403, while super admins can still download them for troubleshooting. Such unowned files have largely been cleared from existing instances, and normal business files are unaffected.
- **Low-tier tenants could read unauthorized advanced templates**: a template ID could previously be used to read the full text of a public template that the tenant was not entitled to. Details, cloning, and listing now share one visibility check, unauthorized access returns 403, and templates visible in the list are unaffected.

### Changed

- Retired six unused capabilities with no callers: legacy report details, department path recalculation, tenant domain lookup, registration application details, and two legacy AI usage statistics; none are used anymore, and keeping them only widened the attack surface.
- When a tenant record no longer exists but was previously granted individual access, cloning a public template now succeeds instead of being rejected, matching the listing behavior.

### Upgrade Notes

- Restart the backend service after upgrading.
- Custom scripts that still call the six retired capabilities receive 404 after upgrading: use the corresponding new capabilities for report details and AI usage, and remove calls with no replacement.
- After the file download tightening, a non-image file that relied on "unowned means public" for external access now needs to be referenced by a public template or system setting, or downloaded manually by a super admin.

---

## [v1.9.2] - 2026-11-03

### Added

- **Campaign environment self-check (super admin)**: the super admin dashboard gained a System Configuration Check with nine items (five for license and tenant, four for system configuration), each with a "Go to settings" link; tenant administrators get the same entry, and operators no longer see entries they cannot access.
- **Built-in license notice**: super admins see the available scope on first login with a "Don't remind me again" option; a notice beside "Admin Console" marks the built-in license and disappears after a commercial license is activated, and the service plan expiry reminder was redesigned.
- **Marketing site**: Chinese and English switching sharing the console's language setting; a "Contact us" footer using the support email, software download and installation guide on the "Private deployment" card, and home page copy updated to "AI-powered phishing simulation and security awareness training platform".

### Changed

- **Built-in license restricts external links and custom content**: inactive or expired instances can use tracking links only (template buttons and text links cannot point to arbitrary addresses); custom HTML, scripts, QR codes, external links, and new additional domains are disabled, while existing additional domains can still be used or removed but not added. The public template limit rose from 50 to 100.
- **Top-bar status labels unified**: "Admin Console", "Tenants", and "Mail Queue" share one look, with emoji icons replaced by vector icons.

### Fixed

- The tracking root URL and CORS origins no longer fall back to a default, preventing campaign links and open pixels from breaking (a warning is logged without blocking when empty).
- License status now returns the customer name and license issue and expiry times only to signed-in sessions; anonymous requests no longer receive them.
- Fixed broken micro-course images and template thumbnails after a domain change, with no data repair needed.
- The free-trial application page's mobile toolbar now sits at the top.

### Upgrade Notes

- **Review the tracking root URL**: it no longer has a default fallback, and old persisted values are not cleaned up; without it, campaign email links and open pixels fail and only a backend log records it.
- **The built-in license restrictions are not retroactive**: after a commercial license expires and the system falls back, templates with custom external links or HTML must be cleaned up before they can be edited again.

---

## [v1.9.1] - 2026-11-01

### Changed

- **User management now uses a tenant sidebar on the left and a user list on the right**: the right pane shows only the users of the selected tenant, and "All tenants" returns to the global view. The sidebar filters by name, domain, or tenant ID and selects a tenant when you press Enter.
- New users default to the tenant selected in the sidebar; with "All tenants" active the field stays empty and must be chosen explicitly, so accounts are no longer created under the wrong tenant — a mistake that previously required deleting and recreating the account.
- **Branding now follows the system name**: the marketing site's brand name, copyright line, page title, description, and share-card title all read System Settings → System Name, so on-premises deployments can display the customer's own name.
- The console browser tab title and login page heading are generated from "<system name> + Simulation Console" when not customized, and the copyright line is composed from the system name and the current year instead of a hardcoded product name.
- Marketing site layout refinements: tighter top spacing after anchor jumps, subtitle removed from the hero, section copy rewritten in a more formal tone, and the version number removed from the footer.

### Fixed

- The marketing site no longer flashes the default brand name on reload: the name stays hidden until system settings load, and is cached locally so returning visitors see it immediately.
- Fixed `install.sh` misjudging the database pre-check, which could report an existing database as missing, or abort on an empty server as if another database were present.
- When the target database is missing but the host still holds an old data directory, the installer now warns that this looks like unmigrated old data rather than a fresh deployment, and that continuing would create an empty database.

---

## [v1.9.0] - 2026-10-31

### Added

- **Marketing website (optional)**: a static product site that can be deployed on the same machine as the product, with copy changes requiring no rebuild. `install.sh --with-site` publishes it, `--no-site` retracts it, and no flag keeps the current state. The site files always ship with the product; customer on-premises instances keep it disabled and `/` still opens the console.
- **Scheduled campaign start**: campaigns can be booked to start at a future time (not earlier than the next full minute) and the booking can be cancelled. The scheduler starts them automatically, and a failure sends a notification. The list gained a "Scheduled" state.
- **Ready-to-use content library**: the first initialization imports 85 lure email templates with 85 matching landing pages, plus 22 micro-courses, 107 questions, and their images, so a campaign can be built immediately after installation.
- **Version visibility**: `phishgenix-server -version` and `phishgenix-cli -version` neither read the database nor the configuration file, so they work even when the configuration is broken. The first line of the startup log carries the version.
- `phishgenix-cli tenant update` gained domain, quota, campaign approval, and trusted parameters.

### Changed

- **Product renamed to PhishGenix**: UI copy, emails and reports, help documentation, program and service names, default install path, and database name all use the new name.
- System settings were reorganized into sub-tabs (security settings and system license are each split), and each block saves independently.
- Entry points consolidated: the free-trial entry now lives only on the marketing site, and "Login" is uniformly labelled "Console" there.
- The user management action column is fixed to three items with the rest under "More"; historical and disabled service plans are restricted to deletion only.

### Fixed

- Fixed installation failures or abruptly truncated output on brand-new machines: MySQL readiness is now judged by container lifecycle with timed waits, and migrations retry up to 3 times.
- Fixed "deployment reported success but login fails" after upgrades: the target database is verified before the backend starts, created automatically when absent and no other business database exists, and installation aborts with clear guidance when the situation is ambiguous.
- Fixed campaigns saving successfully without a configured system access root URL, which left employees without a learning link after submission.
- Fixed re-running the installer on an instance that already publishes the marketing site taking the site offline.
- Fixed campaigns being paused for no reason by job status write conflicts, and an automatic retry path that never actually took effect.
- Fixed domains remaining occupied after deleting a tenant from the recycle bin.
- Fixed metered plans being blocked incorrectly by comparing plan-level recipient totals with the license per-campaign limit.

### Upgrade Notes

- **The rename is a breaking change**: old deployment identifiers, old learning links, old DNS verification records, and old backup file names are incompatible. Existing environments should be treated as fresh deployments.
- **Home page moved**: the product home moved from `/` to `/dashboard`. Without the marketing site, `/` redirects automatically and existing bookmarks keep working.
- **The marketing site is disabled by default**: do not add `--no-site` when upgrading an instance that already publishes it, or the site will be taken offline.
- **Bundled templates and courses are imported once**: later releases do not update them on installed instances, and content an administrator deleted is not restored.
- **Self-registration is open by default**: new instances enable it (`ALLOW_SELF_REGISTRATION=true`), and existing configuration is never overwritten.

---

## [v1.8.0] - 2026-10-21

### Added

- **Built-in free license**: initialization succeeds and the product is usable without importing a license certificate, running on built-in quotas (1 tenant, 5 users, 1 SMTP gateway, 50 recipients per campaign, 500 recipients in total, 1 concurrent campaign). Only custom templates are enabled under this license; AI, template import and cloning, backup and restore, report export, UI customization, multi-language, micro-courses, and self-registration stay disabled.
- An expired commercial license no longer stops the service; the system falls back to the built-in quotas and clearly states this at the top of the system settings page.
- **Micro-courses and self-registration are now license-gated**: without the entitlement, their entry points and features become unavailable, and new or edited campaigns offer only "custom external link" as a learning step while existing campaigns keep their configuration.
- **AI capabilities are now license-gated**: without the entitlement, the analytics "AI Usage" tab is disabled with an explanation.

### Changed

- License checks now require both an activated certificate and a true flag; inactive, expired, and clock-rollback states are consistently treated as unlicensed.
- The license page shows micro-course and self-registration status, and reports "built-in free license" as the source when no certificate is present.
- The repository no longer bundles a demo license file, and local development also runs on the built-in license.

### Fixed

- Added HTML sanitization to rich-text rendering (legal documents, micro-course editing and viewing, and the course portal), fixing script injection from externally imported course content. The allowlist blocks `iframe`, `script`, and `style`, and rejects `data:` inline resources.
- The free-trial entry on the login page no longer appears with a delay.

### Upgrade Notes

- Environments using micro-courses or self-registration must reissue a certificate containing the corresponding flags; a certificate without them counts as unlicensed. Self-registration additionally requires `ALLOW_SELF_REGISTRATION` to be true at the deployment level.
- Without a commercial certificate the system runs on built-in quotas. Existing data beyond those quotas is not deleted, but related create operations are rejected.
- Rich text that embedded content with `iframe` or inlined images with `data:` no longer renders after the upgrade; switch to external image links.

---

## [v1.7.0] - 2026-10-18

### Added

- **Fell-for-it → learn → quiz loop**: the learning link handed out after a simulated form submission carries a signed token, so the post-course quiz opens without an account or login. Scores and explanations appear immediately, and only the first submission counts, so retries cannot inflate results.
- Campaign reports gained four learning metrics (learned, not learned, participation rate, quiz all-correct count) and per-person learning details, with server-side paging and one-click Excel export.
- **Configurable learning step**: no learning, automatically recommended courses, manually selected courses, or a custom external link. Manual selection lists only published courses that have a quiz configured.
- **Campaign environment self-check**: one click concurrently checks plan quota, tenant trusted status, SMTP gateway, targets, and groups, reporting each item as ready or not with the next action. It is read-only and can be re-run safely.
- The target import template gained phone and job title columns, and "import into a specified company" assigns the whole batch at once. Bulk ownership changes require a company and treat department as optional.
- System settings gained a "Global Settings" page for the system access root URL, used for learning links, notification deep links, self-registration activation links, and template thumbnails.

### Changed

- The "Phone" column in user management became "Email", with a matching search option.
- The quiz question limit rose from 5 to 10, random selection defaults to 5, and manual selection allows up to 10.

### Fixed

- The SMTP gateway sender email no longer bypasses domain validation for the built-in sending service and now uses the same rules as third-party gateways.
- Installer database migrations now run idempotently from a single file, fixing a failure where inline comments were extracted as part of the password and migrations silently failed.
- Importing a CSV no longer creates a duplicated department level when the first segment matches the company name.
- When binding an authenticator app, the account shown prefers the login email over a random `trial_` username.
- Gateway test mails and self-registration activation mails are now HTML plus plain text, fixing garbled Chinese subjects on some mail servers.

### Upgrade Notes

- Environments that relied on the micro-course root URL falling back to the tracking domain must configure the address in Global Settings after upgrading, otherwise learning links and other long-lived addresses cannot be built. The absence of a fallback is intentional.

---

## [v1.6.0] - 2026-10-14

### Added

- **Free-trial self-registration**: the login page gained a free-trial entry. Visitors submit company and contact details plus a CAPTCHA, then set a password from the confirmation email to activate. Whether manual review is required is configurable by the super admin.
- "Verify first, create later": submission only records an application. Domain and account ownership are decided when the confirmation link is opened, so a domain cannot be squatted by an abandoned application.
- Super admins gained self-registration management: application list with status counts, details, approval, rejection, and resending the confirmation email.
- System settings gained a self-registration tab (open mode, rate limits, domain blocklist) and a technical support setting for the contact email shown after registration.
- Registration and activation resist enumeration and abuse, never revealing whether a domain or email is already registered.
- **Sender account restriction**: the gateway sender email must be a full address whose domain belongs to the tenant or to the domains allowed by the current plan.

### Changed

- New tenants and self-registration activations default to a maximum of 1 operator.
- The intranet address restriction moved from a permanent note to a tooltip beside the SMTP host field, with long tooltips capped at 360 px.

### Fixed

- Fixed agreement text on the login page being nearly unreadable when a light theme preference lingered.
- Fixed a tenant downgraded to trial keeping its previous plan, which made trial limits ineffective.
- Fixed "create as trial" tenants not receiving a service plan, which left them unable to create even a single target.
- Fixed the required-field asterisk on the SMTP settings page wrapping onto its own line.

---

## [v1.5.0] - 2026-10-13

### Added

- **Login email binding**: after binding, accounts can sign in with email plus password while still supporting usernames. Unbinding requires a two-step code confirmation, and codes are limited to a 60-second cooldown, 10 per day, invalidated after 5 wrong attempts, and single-use.
- Administrators can rebind or clear a user's login email directly from user management.
- A "Trial" service level (the lowest tier) was added, and tenant management supports adjusting service level and quota per tenant.
- **Tenant trust and domain verification**: campaigns of untrusted tenants are blocked at the trust gate when starting, and changing a tenant domain automatically voids existing verification.
- A lightweight tracking role `-role=tracking` allows the tracking receiver to be deployed separately from the management plane.
- Users must accept the privacy policy and service agreement before signing in. When an agreement is revised, re-acceptance is required and the version and time each user accepted are recorded.
- System settings gained a draft campaign limit (default 50, 0 means unlimited).

### Changed

- Notification emails use a plain layout matching the gateway test mail.
- Campaign end times now close at 23:59:59 on the same day.
- Idle scheduled tasks converge, substantially reducing database access during idle periods while active behavior stays unchanged.

### Fixed

- Fixed server logs being written into the system log file and growing it continuously.

---

## [v1.4.0] - 2026-10-11

### Added

- **Notification email channel**: system settings gained a notification panel for server, port, sender address, password, display name, language, and send rate. Ports 25 / 465 / 587 automatically select the corresponding encryption.
- The test button always sends to the configured sender and reports the failing stage plus the mail server's raw response on failure.
- Bilingual subjects and bodies for 8 notification types. Notification mail is fully isolated from campaign sending: it never enters campaign statistics and is never polluted by bounce callbacks.
- Delivery reliability: recoverable failures retry up to 2 times, recipients are re-validated before resending, and a channel-wide token bucket limits sending to 30 mails per minute by default.
- The message center supports deleting selected messages, affecting only your own copy.
- Users gained a notification email field, and the per-user email channel toggle became functional.

### Changed

- The message center moved from system settings to personal settings, and the system settings entry is hidden for operators.
- Four separate intranet switches were consolidated into one "Allow intranet access" switch (off by default), and intranet validation was added for tenant SMTP gateways. Built-in sending services are not governed by this switch.

### Fixed

- Notification subjects, bodies, and sender display names now consistently use the system name.
- Fixed the message list total being decremented twice, which left the last page empty.
- Removed remaining occurrences of the old product name across UI copy, comments, and local storage keys; a one-time cross-login prompt may reappear after upgrading.

### Upgrade Notes

- The old intranet switches are no longer read, so intranet access returns to off after upgrading. Super admins must re-enable it once from the UI if it was previously on.

---

## [v1.3.0] - 2026-10-10

### Added

- **Notification module**: an in-app message center with a bell and unread badge in the top bar, real-time over WebSocket with polling fallback, covering campaign approval, campaign status, and service plan expiry.
- Notification scopes are switch-controlled at both platform and user level with an "enabled when no record exists" semantic, so existing users are not silently muted by the upgrade.
- **Analytics module**: AI usage (multi-dimensional aggregation plus call details) and target analysis (repeat victims, risk levels, overall security score).
- Super admins can filter campaigns by tenant, with stat cards and the list following the selection.
- The course list gained a "learn count" column, the top bar shows the current role, and landing pages are mobile-responsive.

### Changed

- Campaign status uses a single seven-state vocabulary shared by the list and the stat cards (draft, sending, sent, awaiting release, paused, finished, terminated).
- The legacy tenant-level expiry field was retired; tenant availability is governed solely by the service plan period.

### Fixed

- Fixed "sending" statistics dropping rows, and the report banner not showing the end time and remaining duration.
- Fixed a request storm when opening the member drawer: a 5,000-member group went from about 50 requests to 1.
- Fixed unreadable message details in dark mode, non-responsive notification deep links, and a bulk mark-as-read action that could mark everything read with empty parameters.
- Upgrades no longer overwrite locally edited configuration and certificates (only `*.example` templates are provided), and `install.sh` adds the WebSocket block to existing Nginx configuration automatically.

---

## [v1.2.0] - 2026-10-07

### Added

- **Micro-course quizzes and question bank**: quizzes can be assembled manually or by random tag-based selection, with a preview and a diagnosis of whether enough questions are available.
- The question bank supports single choice, multiple choice, and true/false, bilingual prompts and explanations, difficulty tags, enable/disable, and answer previews. Questions can be assigned to a course as exclusive questions.
- AI question generation from course content: set the question-type mix and target points, review the candidates, and import them in one step.
- **AI model scheduling**: one API base URL can hold multiple candidate models that are tried in order, with larger sort values taking priority.
- The recycle bin gained question bank and template center entries, and "System Users" merged into "User Management".

### Fixed

- Security: blocked arbitrary file writes when importing course backup packages and added a state guard to permanent deletion.
- Fixed AI question generation returning only a single tag.
- The media library now uses "load more" and the wide-screen gap is fixed; the portal header search box, breadcrumbs, and footer adapt to narrow screens.

---

## [v1.1.0] - 2026-10-06

### Added

- **Micro-courses module**: an admin console plus a login-free course portal under `/training`, with inline image uploads and a media library, AI course generation, and categories and tags including English names.
- An operator campaign approval mechanism, with approval status as its own column in the campaign list.
- AI-recommended micro-courses for campaigns, with learning links optionally following the recommendation. The micro-course root URL is configurable independently of the tracking root URL.
- Tenant-level AI model configuration, with AI runtime logs written to disk and tagged by capability.
- Target synchronization gained Coremail APIWS V3 support.
- A bundled course generation tool, `phishgenix-batch-courses`, ships with the product.

### Fixed

- Fixed the micro-course page shaking when switching to an empty category, orphaned tag relations after deletion, and garbled Chinese file names in the media library.
- Fixed the login page default title still showing Chinese in English environments.

---

## [v1.0.1] - 2026-09-05

### Added

- The report editor supports WYSIWYG pagination (the editing view is the print view), with outline drag-and-drop across chapters, undo/redo, version history, and concurrent-edit conflict detection.
- AI report generation returns structured content and is launched from the editor toolbar.
- Real-time mail queue monitoring with a top-bar indicator and a monitoring drawer.
- Per-gateway send rate limits for SMTP gateways, with the global default moved into campaign configuration.
- Landing page submission responses support a "success message only" mode, with all post-submission content customizable.
- Dashboard stat cards were split into eight mutually exclusive metrics separating campaign lifecycle from delivery progress.

### Fixed

- Fixed orphaned jobs after a service restart stalling campaign delivery, and hardened the queue against backlogs.
- Fixed the monitor showing a red "severe backlog" state while the queue was empty.
- Fixed duplicate landing page submissions overwriting the first submission; the first is now kept and the handling state recorded.
- Fixed automatic pagination and text box width in PDF report export.
- Also: operator visibility now includes licensed dynamic group members, plus assorted editor and dark-mode styling fixes.

---

## [v1.0.0] - 2026-08-18

First general availability release. Highlights:

- Campaigns: the full email simulation workflow (creation, SMTP gateway delivery, progress control, interruption recovery)
- Behavior tracking: opens, link clicks, landing page submissions, QR scans, and bounce callbacks
- Email templates and landing pages: visual editors, customizable submission responses, batch template generation
- Recipient management: departments and groups, bulk import
- Campaign reports and export
- Multi-tenant isolation, role-based permissions, and audit logs
- RSA-signed license mechanism
- Help center (Chinese and English)
- One-click deployment (install.sh + Docker Compose + Nginx) and a backend operations CLI
