# 功能待办

按用户于 2026-11-08 确认的范围，将 MyGO 已支持而汽水插件尚未接入的能力全部纳入待办，按以下顺序推进。实现仅限插件；已实现部分随 1.0.11 发布，不对真实账号自动执行写入。

状态“已实现”指源码及对应自动化通过，真实账号和实机验收仍待完成。“阻塞”保留为待接入能力，不以猜测协议或本地假状态代替。

| 顺序 | 功能 | 状态 | 当前结果与剩余条件 |
| --- | --- | --- | --- |
| 1 | M4A 直出，替换 FFmpeg 音频转换 | 已实现，试听与实机待验收 | 标准 → higher，高音质 → highest / higher，无损 → 原生 lossless FLAC / highest / higher；所有回退均排除 medium。解密后完整检查 AAC-LC ASC、edit list、样本时序与 chunk offset，原字节返回 M4A；higher 回传 standard。运行调用与四平台打包移除 FFmpeg。5 份真实 higher / highest / lossless 资源通过新 JS / Go 链路，在 MyGO 0.1.20 / 0.1.22 均完成解码、有效帧数、45 个 seek、断网缓存和下载保存检查；每版 5/5 通过，seek 最大差为 0。宿主 AAC 解码经 16 位 PCM，与旧转换输出 24 位 FLAC 存在输出精度差异，保留人工试听要求 |
| 2 | 逐字歌词 | 已实现，人工待验收 | 保留官方行相对毫秒时间；按 Unicode 码点拆分时间组，边界取整数毫秒；异常时间回退行歌词，不生成官方不存在的逐字时间 |
| 3 | 歌词翻译 | 已实现，人工待验收 | 使用官方 `translations.cn`，按非空原文行索引对齐；无翻译或与原文相同则不显示；尚无其他语言字段依据 |
| 4 | 复制歌曲分享链接 | 已实现，人工待验收 | 已以两首真实歌曲匿名核对官方公开单曲页 `https://music.douyin.com/qishui/share/track?track_id=…` 的曲目身份；通过 `Track.URL` 接入宿主复制链接。仅数字歌曲 ID 生成地址，无逐曲额外请求，不包含账号或授权音频信息，不依赖分享描述解析 |
| 5 | 歌手关注 / 取消与状态 | 已实现，人工待验收 | 目录歌手使用官方 artist collection 及完整关注列表；官方详情类型 2 使用 `artist_info.user.id`，通过 `/luna/pc/me/follow` / `unfollow` 写入，从官方首选 `/luna/users/{user_id}` 读取真实 `my_user_state.follow_status`，避免旧固定别名返回空正文。公开绑定已核对，受影响两位歌手的真实签名只读请求通过；签名请求及状态变更经模拟服务与真实宿主验证；缺少绑定、未知类型、身份不符拒绝，写入不重试、换号隔离 |
| 6 | 专辑收藏 / 取消、状态与收藏列表 | 已实现，人工待验收 | 使用官方 album collection / mixed collection，保留重复 `item_types` 参数；完整游标读取、分页、侧栏导航、缓存失效和换号隔离已接入 |
| 7 | 自有歌单歌曲上移 / 下移 | 已实现，服务端待验收 | 使用官方 `/luna/me/playlist/media/sort` 完整顺序写入契约；核对所有权、固定类型、完整快照与当前顺序，未知媒体 / 重复歌曲拒绝；同歌单本地写入串行化，失败不重试。没有已知服务端 CAS / revision，最后核对之后的外部并发仍无法消除 |
| 8 | 账号个人主页 | 已实现，人工待验收 | 账号菜单打开现有账号资料与我的 / 收藏歌单；退出及迟到结果隔离，不新增猜测个人资料接口 |
| 9 | 音源增益与峰值元数据 | 阻塞 | 再次定向检查官方 3.7.0 源码映射和播放调用：只有 `VolumeInfo` 类型及评价上传接口出现 loudness，未找到播放响应挂载位置与单位；原生播放调用也没有可验证的转换规则。宿主 Gain 为 ReplayGain dB、Peak 为线性峰值，不能靠字段名推导，避免重复增益或削波 |
| 10 | 播客搜索、节目、分集、订阅及分集喜欢 | 阻塞 | 在已核对的官方 PC 3.7.0 静态资源中未找到协议依据；需要可核实的汽水目录与授权音频契约，不能据此断言整个上游服务不支持 |
| 11 | 远程设备播放控制 | 阻塞 | 未找到汽水官方远程设备协议；宿主虽有 remote 方法定义，当前 stream 插件没有设备选择 UI 调用点，仍需确认两种播放模式的接入方式。本机音频输出设备 IPC 不等于远程控制 |

## 验证与验收

- MyGO 0.1.24（`552e25c`，MyGo 0.9.0）与最低版本 0.1.20（`bc09215`，MyGo `v0.8.1-0.20261106182104-487bc3496d89`）：Runtime、NetworkOnlyLogin、ZIP 安装、edit-list 满幅 AAC-LC 及文字附轨四种布局均通过，两版结果一致。真实音频检查因私有清单已清理而跳过，仍待补跑；证据见 `dist/host-0.1.24-regression/report.json` 与 `dist/host-0.1.20-regression/report.json`。
- M4A 接入后的源码 `npm test`：296 项 JavaScript 测试，284 通过、12 项依赖可选资产 / 执行环境而跳过、0 失败；Go 单元及 `npm run test:native` 全模块 race 通过。另以四个平台本地验证包完成布局、源码一致性、组件哈希和两版宿主安装检查；macOS arm64 包内原生与适配器检查通过，无运行时 FFmpeg。
- MyGO 0.1.20 与 0.1.22：真实 JS 沙箱 Runtime / NetworkOnlyLogin 均通过，覆盖目录 / 绑定用户两类歌手的关注状态更新、专辑收藏与列表、歌曲分享 URL、歌单移动调用、账号主页，以及逐字时间和中文翻译透传。
- MyGO 0.1.22：已有关注、专辑收藏、歌单移动 / 回退和歌曲菜单复制链接交互测试通过。
- 当前 macOS arm64 worker / C++ signer 已重新构建；固定哈希核对官方 SDK 后，全部 29 条允许路由通过真实隔离签名检查，包含本轮关注用户、取消及用户状态读取的 3 条新路由。Windows x64 worker / signer 交叉构建与 PE 静态检查通过；Windows 实机执行仍待完成。
- 自动化账号写入仅使用模拟服务。官方协议静态证据与离线签名成功不代表真实服务端写入已经验收；后续仅用专门测试账号内容检查关注、收藏、排序和退出换号，完整试听也需人工确认。

M4A 真实文件检查为 `test/host_real_audio_test.go`：通过 Go overlay 注入宿主 `internal/player`，设置 `QISHUI_REAL_AUDIO_MANIFEST` 指向本机私有授权样本清单，运行 `TestQishuiRealAudio`；可用 `QISHUI_REAL_AUDIO_RESULTS` 保存不含授权信息的结果。未提供样本时明确跳过，不向仓库加入真实音频、账号或资源授权。接入前六档抽样在两版宿主均为 7/9 通过、2/9 因 medium seek PCM 差异失败；该历史结果保留。本轮新生产链路限制为 higher / highest / lossless，5 份真实资源在两版均为 5/5 通过，缓存也核对实际 standard / high / lossless 元数据。差异的 FFmpeg 对照与证据见 `VALIDATION.md`。

合成能力边界仍由 `test/host_m4a_test.go` 保留：设置 `QISHUI_AUDIO_FIXTURES` 运行 `TestQishuiM4AHostDecode`，既有五个夹具失败证据没有改变。HE-AAC / HE-AACv2 与无 edit list 的 iTunSMPB 布局尚未支持；本轮直出校验明确拒绝这些布局；新增 `TestQishuiM4AEditListDecode` 覆盖可接入的 edit-list 满幅 AAC-LC，帧数、峰值和 seek 在两版宿主通过，不把旧能力边界外推为汽水全部资源均无法直出。

宿主已有的歌曲下载复用现有 `stream()`，不重复新增下载接口。宿主 `stopped` 已提供实听时长与是否播完，插件据此只把有效播放写进最近播放；汽水没有可核实的收听时长 / 完成率 / 跳过原因上报接口，这些仍不接入。评论回复树、回复与删除、专用试听片段契约仍依赖宿主扩展，暂不属于可单独接入的插件能力。
