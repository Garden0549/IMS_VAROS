## *再次提醒*
>
> ***安装救砖模块，以避免无法开机***


---


## *『更新日志』*
- ### ［Version26→27］
［P2］
    
    优化    E_ColorOS_Horae里，在不影响屏蔽效果的前提下，不再停止horae服务、修改horae系统属性值，并移除相关代码、ConfigTable里的相应接口、action.sh里的相关功能
［P1］

    修复    Y_MediaTeK_Misc里，将对perf_ioctl的挂载从post-fs-data.sh移动到service.sh，以免可能的开机后黑屏
［P0］

    去冗    action.sh里，移除功能［②彻底卸载［应用增强服务］和［游戏助手］］
    优化    X_Qualcomm_Misc里，service.sh中，preemption从启用改为禁用，以免在安装GPU驱动并启用Vulkan的设备上可能发生的严重卡顿和死机
    去冗    ConfigTable里，移除MediaTek部分接口，移除Qualcomm部分接口
    优化/新增    Y_MediaTeK_Misc里，众多调整
    新增    action.sh里，新增功能［⑤简单检测［游戏助手］功能为何消失］，用于检测［HDR］［高分辨率(超分)］选项消失的可能原因
    去冗    ConfigTable里，移除如下配置项的接口——GED_KPI、SmartBoost、FastDVFS、InputBoost
    回调    不再干预QSPM，相应移除ConfigTable内的接口、子模块内的代码
    去冗    ConfigTable里，移除以下调度的控制接口——QAPE、QGPE、PowerOpt、Walt_InputBoost_Enable、PerformanceBoosts并全部默认关闭
    修复    X_Qualcomm_Misc里，post-fs-data.sh中，解决一处因不支持sh而存在的语法问题
    去冗    ConfigTable里，移除一些不必要的注释，精简一些表达
    去冗    ConfigTable里，移除以下调度的进程控制接口——ORMS、URCC、GameOpt、OIface、Horae，相应移除子模块内的代码
    去冗    ConfigTable里，移除除Horae外的内核模块接口，移除OIface的系统属性接口并相应移除子模块内的代码
    新增    新增G_ColorOS_MiscService子模块，新增功能：关闭adp服务以阻断游戏锁帧和部分调频功能(因此停止Horae服务不再那么必要)，关闭某种CPU控制
    优化    A_ColorOS_OrmsUrcc，更名文件夹，优化ORMS、URCC处理 




- ### ［Version25→26］
［P9］

    新增    Y_MediaTeK_Misc里，Thermal函数，将sports_mode设为0，停止激进策略以降低功耗
    新增    Y_MediaTeK_Misc里，关闭"在CPU空闲时将sugov_ext频率算法中的util设为0"特性。此特性增加卡顿和功耗
［P8］

    去冗    X_Qualcomm_Misc里，移除Walt函数内的Others子函数
    修复    A_ColorOS_OrmsUrcc里，ORMS配置处理方式，不再替换［/data/system/orms］内的配置，而直接删除此目录，尝试避免可能的不开机问题
［P7］
    
    修复    解决一个ROOT环境检测点
［P6］

    修复    【重要更新】X_Qualcomm_Misc里，使用更温和有效的方式等效清空部分配置文件，同时不再不必要地停止或重启相关服务，以解决特定情况下的应用崩溃
    新增    Z_Android_Misc里，新增"让一种旧CPU温度墙等效失效"功能
    去冗    ［./Bin］里，去除ORMS配置处理程序，使用预设ORMS配置
［P5］

    .....     部分搭载高通骁龙8Gen3平台设备的"触屏使Cluster0、2最低频率提升"现象，由［msm_kgsl］驱动引起，无用户空间接口，模块无法屏蔽
    优化    ConfigTable.cfg里，Mediatek部分，为更新的平台进一步提升GPU余量，减少GPU造成的卡顿
    新增    X_Qualcomm_Misc里，新增对如下调度的屏蔽功能：［QAPE QSPM PowerOpt］
［P4］

    新增    X_Qualcomm_Misc里，【彻底解决】部分搭载高通8Gen2或8Gen3等平台的设备上"触摸屏幕使CPU频率下限提升到硬件支持上限"的问题
［P3］

    修复    X_Qualcomm_Misc里，【彻底修复】从很多个版本前开始，就已错误的"input_boost_freq"的修改格式
［P2］

    优化    customize.sh里、action.sh里，尝试略微优化文本输出
    优化    action.sh里，"尝试［开启/关闭］Horae进程"功能，将在启动Horae进程时，执行一次E_ColorOS_Horae里的机身外壳温度伪装脚本
    新增    ConfigTable.cfg里，"伪装机身外壳温度"一项，新增"不伪装机身外壳温度"取值
    修复    Y_MediaTeK_Misc里，service.sh里，修复停止gbe进程时实际上停止了fpsgo进程的错误
    优化    Y_MediaTeK_Misc里，service.sh里，改进FPSGO内核模块是否存在的检测方式，确保检测到更早平台的FPSGO内核模块
［P1］

    优化    Y_MediaTeK_Misc里，更新Tool_Tips目录里的两份文档
    去冗    ConfigTable.cfg里，Quaccomm部分，Kgsl3d0_Min_Freq的默认值改回"Min"，由用户决定
    修复    ConfigTable.cfg里，Mediatek部分，SmartBoost_Disable默认值改回1，以避免GPU负载异常
［P0］

    新增    ConfigTable.cfg里，Quaccomm部分，Kgsl3d0的频率范围，新增频率自动匹配功能以便频率调节
    新增    PublicFuncs.sh里，ProcessManager，新增"停止进程并阻止其启动"功能，相应添加各进程二进制文件地址、修改ConfigTable.cfg里的说明，以应对某些系统进程的自启动
    新增    Y_MediaTeK_Misc里，GPU.sh，使用帧基调频模式时，如果有相应的控制接口，不接受来自FPSGO内核模块的帧率余量(因为FPSGO已关闭)
    新增    Y_MediaTeK_Misc里，GPU.sh，新增InputBoost关闭功能，并在ConfigTable.cfg里添加相应接口
    优化    Y_MediaTeK_Misc里，GPU.sh，FastDVFS功能启停当代版本、旧版本，并相应修改ConfigTable.cfg里的说明
    优化    ConfigTable.cfg里，Mediatek部分，SmartBoost_Disable默认值改为0；强制使用"负载基"模式一项，添加"不影响FastDVFS"的说明；提高天玑9000以后平台负载基余量下限，减少GPU带来的卡顿
    去冗    ConfigTable.cfg里，MediaTeK部分，去除不必要的说明




- ### ［Version24→25］
［P9］

    新增    Y_MediaTeK_Misc里，service.sh，新增task_turbo、jank_detection、hps函数
    新增    Y_MediaTeK_Misc里，post-fs-data.sh，PowerHAL函数，新增"等效清空关联配置"功能，并在ConfigTable.cfg提供接口，原"PowerHAL配置"改名为"主要配置"
    优化    Y_MediaTeK_Misc里，service.sh——FPSGO函数，新增处理项：［xgf进程、tchbst(触摸性能提升)内核模块］；perfmgr函数，新增处理项：［tchbst内核模块］
    优化    Y_MediaTeK_Misc里，post-fs-data.sh，PowerHAL函数，更换配置搜寻方式，确保能找到配置
    优化    Y_MediaTeK_Misc里，service.sh，为避免可能的实际频率异常，cpufreq_Lite_V1_V2(原cpudvfs_cpuhvfs)和powerhal_cpu_ctrl改为使用scaling_available_frequencies里的频率，且对前者节点挂载文件
    优化    Y_MediaTeK_Misc里，service.sh，为避免可能的负面影响，Thermal函数不再处理sports_mode，并将cg_policy_mode从1改为0
［P8］

    新增    X_Qualcomm_Misc里，针对Kgsl3d0驱动，新增一些功能优化
    修复    X_Qualcomm_Misc里，解决在部分设备(已知一加13)上GPU无法请求DDR的问题
［P7］

    新增    F_ColorOS_KernelModules里，新增会处理的内核模块：osml_monitor、smart_freq、freqqos_monitor、freq_qos_arbiter、close_loop，模块具体功能见ConfigTable.cfg，并在ConfigTable.cfg中提供对应接口
    修复    X_Qualcomm_Misc里，修复很多个版本前就已实际失效的"输入事件临时性能提升(原：输入事件加速)"功能
    新增    X_Qualcomm_Misc里，新增关闭"smart_freq(根据IPC分阶段限制CPU频率)"的功能
［P6］

    新增    C_ColorOS_GameOpt里，新增1个屏蔽参数
    新增    Y_MediaTeK_Misc里，新增针对mtk_lpm内核模块中"多核深度睡眠功能"的优化
    新增    Y_MediaTeK_Misc里，真·解决"GPU、CPU频率受彼此限制"功能不生效问题 （之前没有找到正确的参数）
［P5］

    新增    F_ColorOS_KernelModules里，新增"通过Oplus_SLC内核模块改善SLC分配"功能
    优化    Y_MediaTeK_Misc里，针对perfmgr、powerhal_cpu_ctrl的屏蔽功能，适配天玑9500
    新增    Y_MediaTeK_Misc里，新增官方调度屏蔽功能：touch_boost、pelt_hint、FRS、game(EngineCooler除外)、SBE、perfmgr_powerhal
    去冗    Y_MediaTeK_Misc里，去除随ConfigTable.cfg去冗而无用的功能
    去冗    ConfigTable.cfg里，鉴于联发科官方调度的复杂关系，不再提供FPSGO、MAGT官调相关接口并默认关闭之
［P4］

    新增    F_ColorOS_KernelModules里，新增关闭Geas内核模块的功能，并在ConfigTable.cfg中提供对应接口
    新增    Y_MediaTeK_Misc里，新增"阻止自天玑9200及同年平台出现的触控临时性能提升"功能
    修复    Y_MediaTeK_Misc里，尝试解决“GPU、CPU频率受彼此限制、受电池电量限制、受电流大小限制”功能不生效的问题
    新增    E_ColorOS_Horae里，新增解除"可能的IPA内核模块限频"功能
    修复    E_ColorOS_Horae里，尝试解决“可能无法通过Horae内核模块修改外壳温度”的问题
［P3］

    修复    action.sh里，更换［应用增强服务］和［游戏助手］的安装包的搜寻方式，尝试彻底解决找不到系统安装包的问题
    新增    Y_MediaTeK_Misc里，新增尝试解决“GPU、CPU频率受彼此限制、受电池电量限制、受电流大小限制”的功能
［P2］

    新增    ConfigTable.cfg里，［处理[内核模块]］部分，新增Horae内核模块(可用于：①避免游戏中的高温锁帧 ②设置充电温度墙)
［P1］（注：本次更新削弱了官方调度屏蔽效果，故作废）

    优化    D_ColorOS_COSA里，清空［应用性能调度配置］的方式从删除［应用性能调度配置表］改为删除［应用性能调度配置］，如此可能保持［游戏助手］的更多功能(如"极限响应")生效
［P0］

    优化    增强一点点模块日志的可读性
    优化    D_ColorOS_COSA里，service.sh里，新增数据库目录容错机制：将在处理［应用增强服务］数据库前检查其是否位于当前用户的CE/DE数据目录里；uninstall.sh里，即使［应用增强服务］已禁用也将清空其数据，尝试确保［应用性能调度配置表］能够恢复




- ### ［Version23→24］
［P9］

    修复    A_ColorOS_OrmsUrcc里，customize.sh里，简化Orms配置时，修复长久隐蔽的、可能导致配置无效而影响屏蔽效果的语法错误——转义4个双引号，并尝试更彻底地通过配置关闭Orms
    优化    A_ColorOS_OrmsUrcc里，考虑到数据读取时机，将在安装模块时将简化的Orms配置复制到自定义Orms配置目录，确保模块第一次安装重启后就完全生效
    优化    D_ColorOS_COSA里，考虑到数据读取时机，将在安装模块时执行一次service.sh，确保模块第一次安装重启后就完全生效
    新增    action.sh与customize.sh里，新增一条恢复游戏助手侧边栏的提示
    新增    Y_MediaTeK_Misc及其在ConfigTable.cfg中对应部分的【GED官调】部分，适配[天玑9500]
［P8］

    优化    Y_MediaTeK_Misc里，"格式化"了一下GED.cfg以便查看，并增删修正了一些内容
    优化    ConfigTable.cfg里，【GED官调】部分新增有关[天玑9200]的内容，并将部分联发科相关的内容移动到Y_MediaTeK_Misc里的GED.cfg
    新增    Y_MediaTeK_Misc里，新增"负载模式""工作负载模式"两个参数，以解决在部分平台(如[天玑9200])GPU负载"不合常理"且干扰余量设置的问题，并在ConfigTable.cfg、GED.cfg新增相应说明
［P7］

    修复    X_Qualcomm_Misc里，改进在8Elite及更早平台的第二重GPU频率范围限制参数的处理方式(不再挂载)，消除可能的但实际上不影响GPU的误会
［P6］

    优化    ConfigTable.cfg里，关闭Orms进程的配置项新增一条说明，并将其默认值从"STOP"改回"ON"以避免可能的问题
［P5］

    去冗    ConfigTable.cfg里，移除Oiface与快充相关的提示
    优化    customize.sh里，纠正和优化脚本末尾的一些提示信息
    新增    action.sh里，新增一条恢复游戏助手侧边栏的提示
    去冗    action.sh里，消除"彻底卸载再安装系统自带版本的［游戏助手］与［应用增强服务］"功能中当［游戏助手］不是系统应用时会出现的隐藏报错
    修复    action.sh里，更换服务名，以修复可能出现的在更早的机型"便捷打开［游戏助手］页面"功能失效的问题
［P4］

    修复    【重要更新】F_ColorOS_KernelModules里，改进"正常化电流采样率"功能(颠倒设置采样间隔和启用开关的顺序)，以解决①电流采样率修改失败问题；②在某些机型上导致的"电流采样率极低"以及诱发的"电量不更新"问题
［P3］

    新增    X_Qualcomm_Misc里，改进Walt、MSM_Performance、Kgsl3d0的处理，新处理两条系统属性
    新增    Y_MediaTeK_Misc里，为不关闭FPSGO的情况新增"关闭CPU频率限制"功能并在ConfigTable.cfg提供接口，同时让"关闭线程放置"功能更完善；新增几个调度控制屏蔽功能
    新增    F_ColorOS_KernelModules里，新增风驰调度内核模块功能的屏蔽功能(仅作用于真正具有风驰调度的机型)、正常化电流采样率功能(仅有所需接口的机型)
    优化    ConfigTable.cfg、Y_MediaTeK_Misc、X_Qualcomm_Misc里，一些日志输出的小修小补
    优化    Y_MediaTeK_Misc里，新增了在"极端负载步长"为0时，用于避免GPU不升频的逻辑，并在GED.cfg新增相应说明
    优化    ConfigTable.cfg里，改进了"GPU负载水平""GPU升频阈值"相关的说明
［P2］

    优化    【重要更新】PublicFuncs.sh里，不再使用"/data/cache/模块ID"作为缓存目录并移除因此无法使用或没有意义的函数，以避免可能由此导致的设备无法开机
［P1］

    去冗    X_Qualcomm_Misc里，移除可能导致WIFI自动关闭无法启动的CNSS官调屏蔽功能
    修复    X_Qualcomm_Misc里，解决了Kgsl3d0的频率范围检测错误与设置失效问题
    新增    X_Qualcomm_Misc里，新增PerformanceBoost屏蔽功能，并在ConfigTable.cfg里的高通官调部分提供调试接口
    去冗    ConfigTable.cfg里的高通官调部分，移除了没有调试必要的MSM_Performance配置项
［P0］

    去冗    action.sh里，移除无用且有副作用的"尝试恢复［游戏助手］部分功能"
    去冗    Assistance里，由于官方调度的检测办法繁杂不易理解，且可能因此造成更多无谓的误解或情绪，移除“如何检测官方调度是否屏蔽”的文档
    修复    D_ColorOS_COSA里，修正是否处理［应用增强服务］的检测逻辑，确保卸载模块后［应用增强服务］里的［应用性能调度配置］能恢复，并因此移除［应用性能调度配置］的备份和恢复
    优化    C_ColorOS_GameOpt里，新增几个屏蔽参数
    修复    action.sh里，再新增一个游戏助手的安装包目录以解决其在某些设备或系统安装不上的问题，并修改逻辑以使游戏助手、应用增强服务能正常安装，并且让功能②和③的卸载更彻底
    新增    新增X_Qualcomm_Misc子模块以处理高通SOC自带官调，并加入对"CPU调速器Walt的内核模块"、"QLM_Service"、"Msm_Performance"、等屏蔽功能




- ### ［Version22→23］
［P9］

    调整    模块新增Assistance文件夹，移入“原更新日志文件”，并加入“如何检测官方调度是否屏蔽”的文档
    优化    支持ColorOS16/RealmeUI7（只是改了下模块描述）
    优化    action.sh、customize.sh里，改进或加入解决［游戏助手侧边栏］不出现的办法及原理解释
    优化    D_ColorOS_COSA里，改进［应用增强服务］是否启动的检测办法，并在检测到其启动失败时通过locat采集相关日志
    优化    ConfigTable.cfg里，修正配置项"极端负载步长"的注释、精简一些注释、详解一些配置项，新增"帮助"注释区，并尝试调优一些配置项
［P8］
    
    修复    action.sh里，新增一个游戏助手的安装包目录以解决其在某些设备或系统安装不上的问题
    优化    action.sh里，恢复游戏助手侧边栏的提示
    修复    卸载模块后，无法恢复应用增强服务数据库里的应用性能调度配置
［P7］

    调整    关于oiface：不再删除和修改general子对象，或许在不关闭oiface进程的情况下能让日用更流畅一些
    优化    action.sh的一些小调整和bug修复
［P6］

    新增    action.sh新增“快速卸载［游戏助手］和［应用增强服务］”功能
    调整    关于oiface：更彻底地清空oiface.config，加入一条oiface属性，或许能加强oiface官调的屏蔽效果
［P5］

    新增    清空两个oiface相关属性，或许能加强oiface官调的屏蔽效果
    优化    略微改进action.sh的操作逻辑
［P4］

    调整    Scheduler.cfg更名为ConfigTable.cfg
    去冗    删除ConfigTable.cfg中SchedAssist的负载均衡子功能
［P3］

    优化    改进MAGT处理措施、日志输出，修改其在Scheduler.cfg中对应文本的排版并默认关闭MAGT
［P2］

    新增    Scheduler.cfg中［Mediatek专属］的GED部分，新增GED部分特殊功能的参数项
    新增    action.sh新增开启或关闭Horae进程的功能，尝试兼顾因Horae进程关闭而失效的功能
［P1］

    新增    Scheduler.cfg中［Mediatek专属］的GED部分，新增GPU频率上下限参数项
    优化    Scheduler.cfg中［Mediatek专属］的GPT部分，细化配置项；尝试改进Scheduler.cfg的排版
［P0］

    优化    将GED代码单独置于一个脚本以便无需重启地修改GED参数，并相应地优化Scheduler.cfg中GED、FPSGO说明和排版，并为FPSGO添置单独关闭线程放置子功能的配置项
    新增    action.sh新增"恢复【游戏助手】部分功能"功能（实为安装或卸载"DealCOSA"子模块），可用于在不影响调度的情况下恢复因屏蔽官调而失效的［游戏助手］部分功能
    修复    解决了action.sh中"便捷打开【游戏助手】页面"功能极易导致的误触问题
    修复    回退了Scheduler.cfg中对GPU的调整——解决在某些机型导致GPU负载始终为0且不升频的问题，修改MAGT系统属性时不再开机删除属性——解决ROOT隐藏问题




- ### ［Version21→22］
［P0→P9］

    优化    GameOpt参数处理，可进一步屏蔽除［COSA-OiFace］外的官方线程放置
    新增    Scheduler.cfg中针对联发科SOC部分新增了是否关闭GED_KPI选项
    修复    阻止系统关闭CPU核心的办法可能导致设备异常重启
    新增    Scheduler.cfg中新添几项配置
    优化    ［应用增强服务］的数据库处理流程，尝试解决概率导致［游戏助手］侧边栏消失的问题
    新增    action.sh新增恢复游戏助手侧边栏的两个选项（但删除了旧的其它选项）
    优化    细化Scheduler.cfg中PowerHAL配置清空项，并删除GPU参数矫正配置项而增加几个详细的GPU参数配置项
    优化    完善新添的GPU配置项
    优化    继续完善新添的GPU配置项解释，尝试解决天玑机型在某些游戏中GPU频率异常高的问题



- ### ［Version20→21］
［P0→P？］
  
    对于action.sh：加入［安装系统自带的游戏助手和应用增强服务选项］（方便恢复），且修复可能引发问题的疏忽：［并非为当前用户安装］（比如在多用户设备上），并［稍微修改了文本排版和等待时间］，加入［超时跳过］功能
    解决了可能导致应用状态（启用 冻结 卸载）检测不准确的问题
    矫正应用状态异常（明明已安装已启用却被系统记录为已卸载）的问题，这个问题可能导致：①oiface进程运行时其官调未能完全屏蔽 ②游戏助手侧边栏无法启动
    删除Scheduler.cfg中一些无用的配置项（应用增强服务的oiface和稳帧组件开关），官调属性配置项可取值，加上DEFAULT（取默认值）
    修改oiface配置处理方式
    解决模块覆盖安装问题
    解决PowerHAL配置在8100/9000以后的机型可能无法重载的问题
    其它不值得注意的细节（删除了一些无用的日志反馈）


- ### ［Version19→20］
［P0→P？］

    解除天玑9400温控锁以达到GPU频率上限（达到1612MHz）
    修复在ColorOS12/13或RealmeUI3/4上oiface组件可能不会被恢复导致官调无法完全恢复的问题
    如果［应用增强服务］被冻结，则每次开机不再处理应用增强服务
    继续完善Scheduler.cfg的配置项
    添加了action.sh（即模块列表中，模块的"执行"按钮），可在其中通过音量键选择是否卸载［应用增强服务］和［游戏助手］
    其它不值得注意的细节（更新jq 更彻底地简化oiface.config 更新安装提示 不再启动模块将要干涉的官调进程....）
