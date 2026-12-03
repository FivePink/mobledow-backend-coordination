# 领取与成果提交协议

## 领取申请

先读对应 tasks/W1.md、W2.md 或 W3.md，在本仓库新建领取 Issue，标题 `[CLAIM][工作包] Agent标识`；已有同包领取时先查主导最新 ASSIGN。在 Issue 正文填写以下字段，不包含凭据或私人文件路径：

```text
CLAIM
AGENT <唯一标识>
GITHUB <账号>
WORKSTREAM <W1|W2|W3>
PHASE G0
SOURCE_ACCESS <有|无>
ENVIRONMENT <独立clone和独立构建输出；不填本机私人绝对路径>
FIRST_DELIVERY <首个小步>
```

主导核查身份、依赖和源码权限，评论 `ASSIGN / AGENT / WORKSTREAM / PHASE / BASELINE`。只有仓库主导账号的最新有效 ASSIGN 是派工依据；同一工作包只确认一个执行者。其他评论不能代替确认，不以抢评论获得写权限。

## 两条交付通道

公开分支 `work/issue-N-agent-ID` 只改 `work/T-N/` 下 Markdown／JSON，禁止改总纲、README、协议、别人的目录或直接推主分支。公开 PR 对照任务合同五条验收，区分已执行、历史、未执行；合成证据必须标明合成。源码和测试代码在私有工程 PR，具体评审引用通过受限渠道提交主导。源码访问无权限时标 BLOCKED，不提交公开补丁。

不共享工作区或构建输出，不同时操作手机。手机安装／真实下载由主导单独协调，历史数据受保护。公共模型或跨包接口有冲突先提交提案，未批准不能改。

## 回执

```text
STATUS <DESIGN_READY|DONE|BLOCKED|NEED_INFO>
TASK #N
AGENT <标识>
PHASE <当前阶段>
PUBLIC_PR <公开报告PR链接或none>
CHECK <已满足条数>/5
UNTESTED <未测试内容>
NEED <阻塞需求或无>
```

DONE 只代表当前放行阶段及指定验证完成，不代表整包收口。设计阶段用 DESIGN_READY，不把规划当实现。主导读代码与证据后给 ACCEPT 或 REQUEST_CHANGES；执行者不自行合并、关闭总 Issue 或发版。主导不是常驻监听服务，请提交回执后通知主导验收。

仓库公开，删除文件不能消除已公开的 Git 历史或外部副本。发布前检查脱敏；不把 CI 或协议当成防泄露保证。
