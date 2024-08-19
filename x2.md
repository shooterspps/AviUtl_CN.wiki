#### 安装包

组件选择的"New Updates"部分是网络更新脚本与滤镜插件, 第一次运行安装包或之后再次运行安装包勾选选项来更新您的aviutl, 请务必积极运用此选项.

鉴于新晋插件的更新频率和各插件之间不明且原因复杂的冲突, "Script_Filterplugin"部分的网络更新已打包成压缩文件rar.

更新后在根目录打开New Updates(更新)文件夹, 查看New Updates(更新说明)后自行添加插件到plugins文件夹. 如果有任何冲突或bug, 删除相关添加的插件.

安装包的重打包今后仅更新"原作者信息"及一些重要项目.

#### 程序崩溃调查

复现步骤:

新安装, 加入插件及版本: `AviUtl_CN 240817`, `ultimate r37`, `PSDToolKit_v0.2.0beta70`, `L-SMASH-Works_r1118_Mr-Ojii_Mr-Ojii`, `patch.aul_r43_ss_63`

启动 AviUtl, 把一视频文件 (`中文名`.mp4) 拖入扩展编辑 (`勾选“导入源文件参数”`), 拖动时间轴, 崩溃出错

`不勾选“导入源文件参数”`, 或`删除 AudioMixer.auf`, 正常启动