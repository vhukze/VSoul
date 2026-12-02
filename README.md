# VSoul

VSoul 是适用于 Android 版 Soul 的 LSPosed 模块，提供 AI 草稿、聊天增强、界面调整和自定义插件。喜欢的话欢迎点 Star。

模块设置弹框从底部滑入并接近全屏，顶部固定搜索框。进入二级页面和返回主菜单均有横向滑动效果，支持系统返回手势。高级用户徽章和「高级功能」入口及卡片采用统一的黑金样式。

## 已有功能

<table>
  <thead>
    <tr><th>分类</th><th>功能</th><th>说明</th></tr>
  </thead>
  <tbody>
    <tr>
      <th scope="rowgroup" rowspan="4">广场</th>
      <td>广场 AI 评论</td>
      <td>为前台广场帖子自动或按需生成评论草稿，跳过视频帖，支持刷新和手动发送。</td>
    </tr>
    <tr>
      <td>广场筛选</td>
      <td>按发帖人性别和文字、图片、视频类型筛选广场帖子。</td>
    </tr>
    <tr>
      <td>广场自动点赞</td>
      <td>用广场右下角的「赞」按钮开启或暂停自动点赞。</td>
    </tr>
    <tr>
      <td>评论和 @ 快捷回复</td>
      <td>打开「评论和 @」时为可回复的评论生成建议，由你选择是否发送。</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th scope="rowgroup" rowspan="3">个人主页</th>
      <td>主页一键点赞</td>
      <td>批量点赞对方的帖子，可调间隔、查看进度并随时停止。</td>
    </tr>
    <tr>
      <td>主页资料展示</td>
      <td>可分别展示全部标签、注册日期、已有的 MBTI、性别图标和可复制的用户 ID。</td>
    </tr>
    <tr>
      <td>用户画像</td>
      <td>高级用户可在「个人主页」开启「主页展示用户画像按钮」，然后在对方主页底栏点「用户画像」，在「分析最近 [条数] 条」一行可修改默认的 100 条并点击该行开始分析，或选择「分析全部可见动态」生成画像，支持视觉的模型会读取图片帖配图，视频使用配文和话题。「个人主页」和「高级功能」的金色画像卡片都提供「用户画像历史」，可按时间查看最近 50 位用户的最新画像并跳回主页，列表中的昵称和时间分行显示。生成时显示帖子读取进度。画像按小节呈现概览、人格心理画像、代表性话题和聊天切入点，人格心理画像分别显示自设 MBTI 和 AI 推测，点帖子来源可打开原帖。支持打开话题原帖、单节复制和复制全部。</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th scope="rowgroup" rowspan="10">聊天</th>
      <td>通过 ID 打开主页</td>
      <td>在聊天列表右上角点「+ → 打开用户主页」，输入用户 ID 即可跳转。</td>
    </tr>
    <tr>
      <td>消息左滑引用</td>
      <td>在私聊中左滑支持引用的消息，打开 Soul 原生引用预览。</td>
    </tr>
    <tr>
      <td>防已读增强版</td>
      <td>只看私聊时暂缓发送已读回执，发出消息后再补发。</td>
    </tr>
    <tr>
      <td>防撤回</td>
      <td>保留本机已有的撤回消息，淡化气泡并显示红色删除图标。</td>
    </tr>
    <tr>
      <td>显示已读时间</td>
      <td>保留已读绿点。已读时间可以单独显示，或与气泡下方的发送时间一起显示，位置在发送时间下方。支持自定义格式和「几分钟前」等相对时间，支持调整字号和颜色。</td>
    </tr>
    <tr>
      <td>显示消息时间</td>
      <td>在双方气泡右下角显示消息发送时间，默认 <code>yyyy-MM-dd HH:mm:ss</code>，支持自定义格式、字号、颜色和相对时间。</td>
    </tr>
    <tr>
      <td>隐藏主页查看状态</td>
      <td>阻止私聊发送「正在查看主页」实时状态，访客记录仍由 Soul 管理。</td>
    </tr>
    <tr>
      <td>回车发送消息</td>
      <td>在私聊中按键盘回车发送消息。</td>
    </tr>
    <tr>
      <td>语音自动转文字</td>
      <td>自动转写当前私聊中看到的对方语音。</td>
    </tr>
    <tr>
      <td>相册默认勾选原图</td>
      <td>打开私聊相册时自动勾选「原图」。</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th scope="rowgroup" rowspan="3">AI 设置</th>
      <td>AI 生成模型</td>
      <td>可保存和切换多套模型配置，DeepSeek 仅需填写 API Key。</td>
    </tr>
    <tr>
      <td>通用人设</td>
      <td>用内置人设、文件或自定义文字统一 AI 生成的语气。</td>
    </tr>
    <tr>
      <td>当前用户画像</td>
      <td>可将本人资料和置顶动态加入 AI 上下文。</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th scope="rowgroup">美化</th>
      <td>私聊美化</td>
      <td>可更换内置气泡样式，也可分别设置双方气泡和消息文字的颜色。</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th scope="rowgroup" rowspan="4">页面调整</th>
      <td>主页布局切换</td>
      <td>可跟随 Soul 默认布局，也可手动选新版或旧版。</td>
    </tr>
    <tr>
      <td>自定义启动页</td>
      <td>设置启动 Soul 后默认打开的页面。</td>
    </tr>
    <tr>
      <td>隐藏快捷发送栏</td>
      <td>隐藏私聊输入框上方的快捷发送入口。</td>
    </tr>
    <tr>
      <td>隐藏匹配付费卡</td>
      <td>隐藏灵魂匹配页下方的付费选项卡。</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th scope="rowgroup" rowspan="3">匹配</th>
      <td>灵魂匹配开场白</td>
      <td>匹配成功后生成两条可刷新的候选，或自动发送一条开场白。</td>
    </tr>
    <tr>
      <td>蒙面匹配查看主页（高级）</td>
      <td>在蒙面匹配通话页点击对方昵称即可打开对方主页。</td>
    </tr>
    <tr>
      <td>最近匹配记录（高级）</td>
      <td>在「打开用户主页」弹框中查看最近 50 条匹配记录并打开对应主页。</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th scope="rowgroup" rowspan="3">自定义插件</th>
      <td>自定义插件</td>
      <td>可导入、管理 Java 脚本插件，并在模块内下载开发文档。</td>
    </tr>
    <tr>
      <td>内置 AI 助手</td>
      <td>支持私聊问答、引用消息、网页搜索、生图和修改联系人备注。</td>
    </tr>
    <tr>
      <td>内置天气插件</td>
      <td>在私聊中发送或收到「北京天气」等消息时查询实时天气。</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th scope="rowgroup">配置备份与迁移</th>
      <td>配置备份与迁移</td>
      <td>可导出和导入设置、人设及模型配置，API Key 默认排除，可选加密备份。</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th scope="rowgroup" rowspan="2">设置面板</th>
      <td>设置搜索</td>
      <td>在 VSoul 设置顶部搜索功能名称并跳到对应设置页。</td>
    </tr>
    <tr>
      <td>一键重启 Soul</td>
      <td>在 VSoul 设置右上角重启 Soul，应用需要重启的设置。</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th scope="rowgroup">排查问题</th>
      <td>注入状态与详细日志</td>
      <td>在具体功能旁查看绿色或黄色注入标记，需要排查时可开启详细日志。</td>
    </tr>
  </tbody>
</table>

## 使用方式

1. 安装 VSoul APK，在支持现代 libxposed API 的 LSPosed 中启用模块并勾选 Soul 作用域。
2. 重启 Soul，长按底栏「广场」或从侧栏进入「VSoul」，按需开启功能。
3. 使用 AI 功能前，在「AI 设置 → 生成模型」填写 API Key，生成所需内容会发给你配置的模型服务。
4. 内置插件可在「自定义插件」中启用，AI 助手默认用 `;` 触发，天气插件需在设置中填入和风天气 Host 和 API Key。
5. 在 VSoul 设置顶部，点击用户 ID 旁的复制图标可复制当前账号 ID。获得高级授权后，点击「刷新授权」即可解锁。日常查询确认授权已撤销后，模块会关闭并保存高级功能开关。 维护者可配置 [Telegram 授权机器人](server/README.md#telegram-授权机器人)，由绑定的管理员在私聊中发送 `vsoul <Soul 用户 ID>` 开通授权。

当前全量适配版本：Soul 6.43.0（26111706）。

遇到未收录构建时会扫描，完成后重启 Soul 即可启用匹配到的功能。

## 下载与更新

- [LSPosed 模块仓库](https://github.com/Xposed-Modules-Repo/io.github.vhukze.vsoul/releases)
- [VSoul 更新频道](https://t.me/vhukze_VSoul)
