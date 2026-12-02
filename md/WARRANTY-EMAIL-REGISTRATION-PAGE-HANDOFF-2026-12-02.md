# Ward Rain&Sun 邮件保修注册页优化交接记录

- 整理日期：2026-12-02
- 项目目录：`D:\code\wardrainsun-website-v2\brand-support\Ward-web`
- 当前目标文件：`warranty.html`
- 当前状态：本地改动尚未提交、尚未部署
- 用途：供新窗口继续审查、测试、升级和改进

---

## 1. 本轮目标

优化 Ward Rain&Sun 保修注册页面，在不改变现有客服处理方式的前提下：

1. 提高顾客实际发送注册邮件的完成率；
2. 让顾客一眼看懂注册需要什么、下一步做什么；
3. 保留由顾客本人邮箱发信的机制，自然获得顾客的发件邮箱；
4. 准确说明客服首次回复和最终激活之间的区别；
5. 不增加网页表单、上传后台或自动回复。

## 2. 已确认的业务规则

以下规则已经在本轮对话中明确，后续不要擅自改变：

1. 当前只能通过邮件接收保修注册资料。
2. 顾客必须从自己的邮箱发出注册邮件，以便客服自然获得实际发件邮箱。
3. 不使用网页内上传表单。
4. 客服邮箱不设置自动收件回复。
5. 顾客首次注册需要发送：
   - Amazon Order ID；
   - 一张能够看到完整雨伞的清晰产品照片。
6. 注册邮件需要发送到 `support@wardrainsun.com`。
7. 客服会在 3 个工作日内发送第一次人工回复。
8. 如果顾客 3 个工作日后仍未看到第一次回复，应先检查 Spam 或 Junk 文件夹。
9. 如仍未找到回复或有其他疑问，可发送邮件至 `support@wardrainsun.com`。
10. 客服第一次回复中主要包含 Q1、Q2 等确认内容，顾客需要按邮件提示回复。
11. 页面不需要公开 Q1、Q2 的具体内容、问题数量或完整审批流程。
12. 顾客发送最初注册邮件后，保修并未立即激活。
13. 只有在顾客按邮件提示完成确认，并收到客服的最终激活确认邮件后，保修才正式生效。
14. 顾客回复确认内容后，客服发送最终激活邮件的具体时限尚未确定，因此页面不得承诺这一阶段的处理时间。

## 3. 核心产品判断

当前页面的主要限制不是品牌视觉，而是 `mailto:` 带来的注册摩擦：

- 点击按钮只会打开邮件客户端，并不等于已经提交；
- 照片无法被网页自动附加；
- 部分桌面设备未设置默认邮件客户端；
- 顾客可能打开邮件后忘记填写订单号、附照片或点击 Send；
- 页面无法直接判断邮件是否真正发出。

因为业务要求必须自然获得顾客的发件邮箱，所以本轮不把注册改成网页表单，而是优化邮件注册路径。

## 4. `warranty.html` 已完成的改动

### 4.1 首屏信息重排

- Hero 标签从 `Lifetime Warranty` 调整为 `Email Registration`。
- 保留 `Activate Your Lifetime Warranty` 主标题。
- 首屏直接说明应从希望用于保修沟通的邮箱发信。
- 首屏直接列出两项必备资料：
  - Amazon Order ID；
  - One full-umbrella photo。
- 首屏新增主要邮件按钮：

```text
Open Pre-Filled Registration Email
```

- 主按钮附近明确提示：

```text
Opening the email does not complete registration.
Add your Order ID, attach the photo, and tap Send.
```

- `within 30 days of purchase` 只保留一次醒目提示，删除了重复的期限说明。

### 4.2 邮件按钮与预填内容

页面目前有两个主要注册邮件按钮，分别位于首屏和详细说明区域。

预填主题：

```text
Warranty Registration
```

预填正文：

```text
Hello Ward Rain&Sun Support,

I'd like to register my product warranty.

Amazon Order ID:

I have attached a clear photo showing the full umbrella.

Please reply to this email address about my warranty registration.

Thank you!
```

### 4.3 照片提醒

- 将照片无法自动附加的提醒移动到详细区域按钮之前。
- 明确要求照片清晰、光线充足，并能看到完整雨伞。
- 明确不需要人物或个人证件出现在照片中。
- 按钮下方再次提醒必须填写订单号、附加照片并点击 Send。

### 4.4 邮件打不开时的备用路径

原来的备用邮箱仍然是 `mailto:` 链接，遇到默认邮件客户端未配置的问题时不能真正兜底。

现已改为：

- 直接显示 `support@wardrainsun.com`；
- 提供 `Copy Email Address` 按钮；
- 复制成功时显示 `Email address copied.`；
- 剪贴板不可用时直接提示顾客手动复制邮箱地址。

### 4.5 当前页面上的后续流程文案

页面保持简化的三步说明，不公开 Q1、Q2：

1. `Send from your email`
2. `We review it`
3. `Complete the email check`

第三步当前文案：

```text
We will reply within 3 business days.
Follow the instructions in our email to finish activation.
```

最终激活提示：

```text
Your warranty is active only after you receive a final activation
confirmation email from the Ward Rain&Sun Support Team.
```

首次回复与 Spam/Junk 提示：

```text
If you do not see our first reply after 3 business days,
check your Spam or Junk folder.
Still cannot find it or have a question?
Email support@wardrainsun.com.
```

### 4.6 数据统计

在保留现有 Google Analytics 的基础上增加了两个事件：

```text
warranty_registration_email_open
warranty_support_email_copy
```

`warranty_registration_email_open` 会记录按钮位置：

- `hero`
- `details`

注意：这些事件只能统计顾客打开邮件或复制邮箱，不能证明邮件已经实际发送。

建议以后将实际收到的注册邮件数量与按钮点击量对比：

```text
实际邮件完成率 = 客服实际收到的注册邮件数 ÷ 注册邮件按钮点击人数
```

## 5. 参考文件

### `md/warranty-v2-email-preview-optimized-v2.html`

这是用户提供的邮件流程预览参考文件。本轮仅用于理解 Q1、Q2、提醒邮件和最终激活邮件的关系，没有修改。

从该文件确认：

- 客服第一次回复主要要求顾客确认 Q1、Q2；
- 某些情形还会要求补充照片；
- 顾客按要求回复后，客服再验证 Amazon Order ID；
- 最终另行发送 `ACTIVATION CONFIRMED` 邮件；
- 页面无需展示这些内部邮件细节。

### `warranty20261202 manual.html`

工作区里存在这个未跟踪文件。它不是本轮创建或修改的文件，后续处理前应先确认其用途，不能擅自删除或覆盖。

## 6. 已完成的验证

本轮已经完成以下静态验证：

- `git diff --check` 通过；
- 页面内联 JavaScript 使用 `node --check` 检查通过；
- 未发现重复 HTML `id`；
- 页面没有新增 `<form>`；
- 旧的 `1–2 business days` 文案已经移除；
- 页面包含两处 `3 business days` 说明；
- 页面包含 Spam/Junk 提示；
- 两个主要 `mailto:` 链接的预填主题和正文一致；
- 邮件预填内容已经解码核对；
- Q1、Q2、问题数量和具体确认内容没有出现在顾客页面。

## 7. 当前 Git 状态

本轮整理前的工作区状态：

```text
 M warranty.html
?? md/warranty-v2-email-preview-optimized-v2.html
?? warranty20261202 manual.html
```

其中：

- `warranty.html`：本轮实际修改的页面；
- 两个未跟踪 HTML 文件：不是本轮创建，不要在未确认用途前删除或覆盖；
- 当前改动尚未 commit、push 或部署。

## 8. 尚未完成的验证与风险

### 8.1 视觉回归

本轮尝试用浏览器打开本地 `file://` 页面时，被当前环境的浏览器安全策略拦截，因此没有完成真实截图和响应式视觉回归。

发布前至少需要人工检查：

- 390 × 844 左右的手机宽度；
- 常见桌面宽度；
- 首屏是否能直接看到邮件按钮；
- 两项必备资料是否挤压或换行异常；
- 详细区域和首屏两个按钮是否显得重复；
- Spam/Junk 提示是否清楚但不过度突出。

### 8.2 设备与邮件客户端测试

至少测试：

- iPhone Safari；
- Android Chrome；
- Windows Chrome 且设置了默认邮件客户端；
- Windows Chrome 未设置默认邮件客户端；
- macOS Safari 或 Chrome；
- Gmail/Outlook 网页版用户的复制邮箱备用路径。

### 8.3 最终激活时限

顾客完成邮件确认后，客服多久发送最终激活确认尚未定义。定义前不要在页面增加承诺时间。

### 8.4 剪贴板能力

`Copy Email Address` 使用 `navigator.clipboard`。正式 Vercel HTTPS 环境应可使用；如果浏览器阻止剪贴板，页面会显示手动复制提示。

## 9. 后续建议顺序

1. 先完成手机和桌面视觉检查，尤其是首屏高度和按钮可见性。
2. 在真实设备上测试预填邮件、附件提醒和 Send 前的完整路径。
3. 在 GA4 DebugView 中确认两个新增事件及 `button_location` 参数。
4. 确认 `warranty20261202 manual.html` 的用途。
5. 根据视觉测试结果微调文案密度和间距，不要重新增加内部 Q1/Q2 细节。
6. 用户确认页面后，再 commit、push 和部署。
7. 部署后从真实域名再次测试 `mailto:`、复制邮箱和移动端布局。

## 10. 后续改动原则

- 不要改成网页上传表单；
- 不要增加客服自动回复；
- 不要把顾客手动填写的 Email 字段当作真实发件邮箱；
- 不要声称点击按钮就完成注册；
- 不要声称发送第一次邮件后保修已经激活；
- 不要在页面公开 Q1、Q2 或完整审核流程；
- 不要承诺尚未确定的最终激活处理时限；
- 保持现有 Navy、Gold、Cream 品牌视觉；
- 优先减少顾客理解成本和发送邮件时的遗漏，而不是增加更多段落。

## 11. 新窗口建议开场提示

可以在新窗口直接发送：

```text
请先完整阅读：
md/WARRANTY-EMAIL-REGISTRATION-PAGE-HANDOFF-2026-12-02.md

这是 Ward Rain&Sun 邮件保修注册页的最新交接记录。
请继续以 warranty.html 为主文件，在不改变邮件注册、真实发件邮箱、
不设置自动回复、不公开 Q1/Q2 的前提下，继续做视觉检查、文案优化和设备测试。
先检查当前 Git 状态和未提交差异，不要覆盖两个未跟踪 HTML 文件。
```

