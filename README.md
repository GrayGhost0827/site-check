# 巡检 SiteCheck

> 把纸质点检表装进手机：每日巡检不漏项、异常自动转整改、超期红牌。

晚上九点，社区门店的店长还在翻那张被水杯洇湿的点检表：灭火器看了没？冷柜温度记在哪一栏？通道堆的纸箱前天就拍照发群里了，现在谁在跟？第二天总部来问，只能凭记忆补。  
巡检 SiteCheck 把同一张检查表放进平板：点开就是今天要查的 12 项；标了异常、写清问题，提交时自动生成整改单；期限一到没处理，首页和整改页同时挂红牌。

![今日巡检](screenshots/01-today.png)

`Android 8.0+` · `离线可用` · `不申请任何权限` · `零第三方依赖` · `APK 约 99 KB` · `v1.0`

---

## 一眼看懂

### 原来有多麻烦

- **检查项靠脑子记**：灭火器、冷柜、通道、门窗一共十几项，忙起来漏两项没人知道；纸质表填完塞抽屉，月底想核对只能翻箱倒柜。
- **异常靠群里喊**：发现冷柜 8℃、通道堆纸箱，拍照发群里就算"报过了"；三天后谁跟进、改没改、什么时候改，全靠再问一遍。
- **超期没人兜底**：一般问题给 3 天、严重问题给 1 天，期限写在纸上不会响；等总部来检查才发现超期一堆。

### 它怎么解决

1. **每天一张任务卡** → 按计划自动生成今日巡检，检查项从检查表快照进来；做完一项点一项，进度环实时显示 0/12 → 12/12。
2. **异常必须写清楚** → 选「异常」后展开严重程度（一般 / 严重）和说明输入；不写说明、有漏检项都提交不了，提交后每一条异常自动生成一张整改单。
3. **整改闭环加红牌** → 整改单走「待整改 → 待复核 → 已关闭」；严重 1 天、一般 3 天到期，超期单在今日页待办、记录页横幅与整改页红牌中同时提示，并在整改页置顶。

### 界面一览

| 画面 | 说明 |
| --- | --- |
| ![今日巡检](screenshots/01-today.png) | **今日**：今日任务卡（0/12，主按钮「开始巡检」）、整改待办（待整改 2 / 待复核 1 / 已超期 1）、近 7 天完成情况。 |
| ![巡检执行页](screenshots/02-exec.png) | **执行页**：演示预填 9/12，冷藏柜温度异常展开「8℃ 偏高 · 一般」；底部固定「提交巡检」，提交前自动校验。 |
| ![巡检记录](screenshots/03-records.png) | **记录**：本月 5 个任务、完成率 80%、异常项 4、超期整改 1；按日倒序，可导出 xlsx。 |
| ![整改闭环](screenshots/04-rectify.png) | **整改**：超期单红色左条 +「已超期 1 天」置顶；副标题与闭环进度给出待整改 2、待复核 1、已关闭 1/4。 |
| ![整改详情](screenshots/05-rect-sheet.png) | **整改详情**：ZG-20261222-01 超期 1 天；填写整改说明后提交，进入待复核，复核通过才关闭。 |

> 截图拍摄于 12 月 24 日 23:21–23:59（01/03/05 为 23:21，04 于 23:59 重拍），02 执行页于 12 月 25 日 00:00 修复首帧选中态后重拍（执行页不显示日期）。01 拍摄时平板状态栏为 12 小时制显示 11:21，已过示例计划的 21:00 截止时间，因此今日任务显示「已超时」——这是真实的超时判定，不是文案错误。换到 21:00 前打开则显示「21:00 前完成」。

### 30 秒上手

1. 安装 APK → 打开 → 点「载入示例数据」先逛一圈（12 个检查项、5 天任务、4 张整改单；已有数据时会先确认覆盖）。
2. 在「今日」点「开始巡检」→ 逐项点「正常 / 异常」；异常写一句说明、选严重程度 →「提交巡检」。结果弹层列出自动生成的整改单编号与期限，点「查看整改」去整改页；整改后填说明提交，复核通过即关闭。
3. 在「设置」改计划（每天 / 每周、截止时间、负责人）、增删检查项、导出 xlsx 或 JSON 备份、切换大字模式。

### 功能清单

- **今日**：今日任务卡（待检 / 进行中 / 已完成 / 今天无计划）、超时红牌、整改待办概览、近 7 天完成情况、临时巡检。
- **巡检执行**：按区域分组逐项点选、异常说明与严重程度、草稿自动保存、提交校验、结果弹层与整改单列表。
- **记录**：按月切换、任务数 / 完成率 / 异常项 / 超期整改四项统计、任务详情（逐项结果 + 关联整改单）、导出月度 xlsx。
- **整改闭环**：全部 / 待整改 / 待复核 / 已关闭 / 已超期筛选；整改说明、复核通过、驳回退回；超期排序与红牌。
- **设置与数据**：计划启停、频率与星期多选、截止时间、负责人、检查项增删改、示例数据、清空、JSON 备份 / 恢复、导出、大字模式、关于。所有数据只存本机 `files/sitecheck.json`，不联网、无账号、不申请任何系统权限；备份与导出走系统文件选择器（SAF）。

### 下载安装

- 下载 [`releases/SiteCheck-v1.0.apk`](releases/SiteCheck-v1.0.apk)（98,788 字节，约 99 KB；Android 8.0+，minSdk 26 / targetSdk 34）；文件管理器点开安装，首次需允许「安装未知应用」。新版本覆盖安装数据保留；卸载会清空本地数据，请先备份。
- 发布签名：release 证书 `CN=GrayGhost Portfolio`（RSA 4096，SHA-256 `0805ae3e75bdb62452253a5537e5527425fed13a42b0b770a80ba95f996e863c`）；校验方式与证书详情见 [`docs/测试报告.md`](docs/测试报告.md)。
- 镜像：[AtomGit · GrayGhost/site-check](https://atomgit.com/GrayGhost/site-check)（GitHub 为主仓库，内容同步更新）。
- 完整操作见 [`docs/使用说明.md`](docs/使用说明.md)；本仓库是作品集项目，公开 APK、截图与文档，**不包含完整源码**，关键实现以代码片段形式放在 [`docs/技术实现.md`](docs/技术实现.md)。

---

## 技术实现

> 这一层写给工程师：为什么这样建模、核心算法怎么跑、哪些边界被测试钉住。

### 技术选型与约束

| 决策 | 选择 | 理由 |
| --- | --- | --- |
| 语言 / UI | 纯 Java 8 + 原生 View，代码拼装界面 | 不引 AndroidX/Material，包体小、启动快、行为可控 |
| 依赖 | 零第三方依赖，APK 98,788 字节 | 无供应链与版本升级负担；HTTP/JSON 用系统自带能力 |
| 存储 | 本机 JSON（`files/sitecheck.json`），原子写 + `.bak` 回退 | 单机单用户数据量小；JSON 可直接做备份文件 |
| 权限 | **不申请任何权限**（无 INTERNET / 存储 / 通知） | 离线巡检不需要联网；备份与导出用 SAF，不碰存储权限 |
| 构建 | aapt2 → javac → d8 → zipalign → apksigner（脚本可复现） | 不依赖 Gradle，构建产物与签名步骤透明 |
| 测试 | 纯 JVM 单测（`core` 包零 Android 依赖）49 个用例 | 计划匹配、快照、校验、状态机、统计、xlsx 都能脱离设备验证 |

### 架构

```
MainActivity（今日 / 记录 / 整改 / 设置 + 整屏执行页 + 弹层）
   │ 读写 state（内存唯一数据源，变更后即时或 350ms 防抖落盘）
   ├── core/  TaskEngine · RectEngine · Stats · ReportBuilder · DemoData · State
   │         纯 Java：计划匹配 / 任务幂等与快照 / 草稿 / 提交校验 / 整改生成 /
   │         状态机 / 超期 / 月度统计 / xlsx 行构建
   ├── data/  Store：State ⇄ JSON（缺字段、坏值容错；备份解析）
   └── kit/   Ui · Sheet · RingView · JsonFile（原子写+.bak）· Saf · Xlsx · Dates
```

- 界面只做两件事：把 `state` 渲染出来；把用户动作交给 `core` 引擎后 `saveState()`。
- 所有业务规则（能不能提交、期限怎么算、什么算超期、统计口径）都在 `core`，单测直接调。
- 演示入口 `demo=true` 只在数据为空时种子；`mode=exec` 的 9/12 预填也只对空白演示任务生效一次。

### 数据模型

`files/sitecheck.json`（节选，字段与 `Store.toJson` 一致；日期相对今天生成）：

```json
{
  "version": 1,
  "plan": { "frequency": "daily", "weekdays": [1,2,3,4,5], "dueTime": "21:00", "owner": "值班店长", "enabled": true },
  "items": [
    { "id": "a2", "area": "消防", "name": "消防通道无堆放", "hint": "通道内不堆纸箱、杂物", "enabled": true },
    { "id": "b1", "area": "设备", "name": "冷藏柜温度 ≤ 5℃", "hint": "看温度计，高于 5℃ 记异常", "enabled": true }
  ],
  "tasks": [
    { "id": "t-2026-12-24", "date": "2026-12-24", "adHoc": false, "status": "pending", "owner": "值班店长", "dueTime": "21:00", "startedAt": "", "doneAt": "", "passCount": 0, "failCount": 0,
      "items": [ { "itemId": "a2", "area": "消防", "name": "消防通道无堆放", "hint": "通道内不堆纸箱、杂物", "result": null, "note": "", "severity": "normal" } ] }
  ],
  "rectifications": [
    { "id": "g1", "code": "ZG-20261222-01", "taskId": "t-2026-12-22", "date": "2026-12-22", "area": "消防", "itemName": "消防通道无堆放", "issue": "通道堆了 6 箱纸箱", "severity": "serious", "owner": "值班店长", "dueDate": "2026-12-23", "status": "open", "createdAt": "2026-12-22 20:58", "fixedAt": "", "closedAt": "", "fixNote": "", "verifyNote": "" }
  ]
}
```

- **任务存检查项快照**：`tasks[].items` 复制 `itemId/area/name/hint`，之后改检查表只影响未来任务，历史记录与整改单可追溯。
- **两类任务 id**：计划任务 `t-yyyy-MM-dd`，临时任务 `x-yyyy-MM-dd-n`；整改单 id `r-...` 或演示用 `g1..g4`，业务编号 `ZG-yyyyMMdd-NN` 按发现日期递增。
- **时间与精度**：时间戳存 `yyyy-MM-dd HH:mm`（本地时区），界面与导出只展示 `HH:mm`；`date/dueDate` 存 `yyyy-MM-dd`；无金额，数量全为整数，日判定统一用 `LocalDate`，跨年跨月交给 `java.time`。

### 核心算法

**1. 计划匹配与任务幂等**

`matches(plan, date)`：`daily` 恒真；`weekly` 看 `weekdays.contains(dayOfWeek)`（周一=1…周日=7），空星期不匹配。`ensureToday` 只在 `plan.enabled && matches && 不存在 t-<today> && 有启用检查项` 时创建 pending 任务，并快照当前启用项。  
打开 App、`onResume`、修改计划/检查表后都会调用；**不补过去日期**，已有任务（包括示例数据）绝不覆盖。临时巡检由「今天没有计划巡检」卡或计划不匹配时创建，序号取当天已有 `x-...-n` 最大值 +1。

**2. 草稿自动保存**

每次点选/输入只改内存里的 `TaskItem`：点选结果与严重程度立即写盘，文字说明 `scheduleSave()` 350ms 防抖写盘；`pending` 第一次改动转为 `doing` 并记 `startedAt`（只记首次）；返回、切 tab 走 `flushSave()`，`onPause` 直接落盘。所以巡检中途被打断、锁屏、杀进程，再次进入仍是原进度；已完成任务拒绝任何改动。

**3. 提交校验与整改生成**

提交前 `validateSubmit` 收集**全部**错误：未检项、异常未写说明、任务已完成、无检查项。通过后：`status=done`、`doneAt=now`、重算通过/异常；为每个 `fail` 项生成整改单：`issue=note`、`owner=task.owner`、`dueDate=任务日期 + (严重 ? 1 : 3) 天`、`code=ZG-<任务日期 yyyyMMdd>-<当天序号>`。幂等做两层：DONE 直接拒绝；同一任务已有整改单则不再生成。

**4. 整改状态机与超期口径**

`open → review`（整改说明必填，记 `fixNote/fixedAt`）→ `closed`（复核通过，`verifyNote` 留空记「复核通过」）；`review` 可驳回回 `open`（复核意见必填，保留 `fixNote`、清空 `fixedAt`、记录 `verifyNote`）。非法迁移返回错误文案且**不改对象**。  
超期只认一种情况：`status == open && today > dueDate`，`overdueDays = daysBetween(dueDate, today)`；`review` 已提交待复核、`closed` 已闭环，一律不算超期。筛选口径：待整改 = open（含超期）；已超期 = open 且超期；两者可重叠。

**5. 统计与导出**

任务数 = 该月已生成任务（含今日 pending/doing）；完成率 = `已完成 / 任务数`，0 任务记 0，四舍五入到整数百分比；异常项 = 该月所有任务的 fail 项总数（含进行中草稿）；整改单数 / 待整改 / 待复核 / 已关闭 / 超期 = 发现日期落在该月的整改单。记录页与 xlsx 月度汇总共用 `Stats.monthStats`，口径一致。xlsx 手写 OOXML：三个 sheet「巡检记录 / 整改清单 / 月度汇总」，表头底色 `#135D66`、冻结首行、列宽固定，记录按日期升序、整改按发现日期 + 编号。

### 工程细节

- **数据不丢**：`JsonFile.write` 走临时文件 + fsync + rename，并保留 `.bak`；读取失败回退 `.bak`/默认空状态。`Store` 读 JSON 时缺字段、坏枚举、重复 id 都回落安全值。
- **备份 / 导出 / 恢复**：备份是同一份 JSON 文本（带缩进）；恢复先 `parseBackup` 校验结构，无效则提示「无法恢复」且不动当前数据，确认后覆盖并重新 `ensureToday`。导出走 `Saf.save`（`ACTION_CREATE_DOCUMENT`，文件名 `巡检-YYYY-MM.xlsx`），不申请存储权限。
- **演示入口**：`demo=true`、`tab=0..3`、`mode=exec`、`sheet=task&id=...` / `sheet=task&task=yesterday`、`sheet=rect&id=g1`（也接受编号）、`sheet=add`；入口 extra 消费后移除，避免 `recreate()` 重放。
- **宽窄屏**：`Ui.wide()`（≥760dp）下记录/整改/任务列表双列、设置双列、今日页左待办右 7 天；窄屏单列堆叠，底部导航完整保留。
- **空状态与错误处理**：不自动塞示例；空检查表、无计划日、空记录、空整改、无异常提交均有独立空状态；校验失败 toast + 定位并高亮首个问题项，保存/导出异常 toast，未知 `sheet` 提示「未知入口」。

### 测试

- **JVM 单测 49 个全部通过**：计划匹配、任务幂等/快照、临时巡检编号、草稿、提交校验、整改生成与编号接续、提交幂等、超期边界、状态机与非法迁移、看板排序/筛选、汇总、月度统计、示例数据相对日期、导出三表、xlsx 结构、截止时间、时间工具、State 辅助（见 [`docs/测试报告.md`](docs/测试报告.md)）。
- **构建与产物**：`com.dsh.sitecheck` / `巡检` / versionCode 1 / versionName 1.0 / minSdk 26 / targetSdk 34；`aapt2 dump badging` 无任何 `uses-permission`；APK 98,788 字节；v2 + v3 签名校验通过。
- **XLSX 校验**：测试写出 `build/test-report.xlsx`，openpyxl 3.1.5 打开确认 3 个 sheet、表头、冻结行 `A2`、行数（记录 6 行含表头 / 整改 5 行 / 汇总 13 行）。
- **真机**：Yan's Pad（2880×1800）安装并完成 5 张截图，覆盖今日、执行页、记录、整改列表、整改详情弹层；截图即来自真机（详见测试报告第 5 节）。复现：`./portfolio/scripts/test-core.sh portfolio/repos/site-check`（本地）。

### 代码片段

> 完整源码未公开；以下摘自 `TaskEngine.validateSubmit`（`app/src/com/dsh/sitecheck/core/TaskEngine.java:219-245`），与实际代码一致。

```java
public static List<String> validateSubmit(Task task) {
    List<String> errors = new ArrayList<>();
    if (task == null) {
        errors.add("巡检任务不存在");
        return errors;
    }
    if (task.status == TaskStatus.DONE) {
        errors.add("该巡检已提交，无需重复提交");
        return errors;
    }
    if (task.items == null || task.items.isEmpty()) {
        errors.add("没有检查项，无法提交");
        return errors;
    }
    int idx = 0;
    for (TaskItem it : task.items) {
        idx++;
        if (it == null) continue;
        String name = it.name == null || it.name.trim().isEmpty() ? "第 " + idx + " 项" : it.name.trim();
        if (it.result == null) {
            errors.add("还有未检查项：" + name);
        } else if (it.result == CheckResult.FAIL && (it.note == null || it.note.trim().isEmpty())) {
            errors.add("异常项需要填写说明：" + name);
        }
    }
    return errors;
}
```

界面拿到错误列表后：未检项 → 滚动到首个未检项并 toast「还有 N 项未检查」；异常缺说明 → 高亮输入框并滚动定位；通过才进 `submit`。其余核心实现（任务幂等、整改生成、状态机、超期与编号）见 [`docs/技术实现.md`](docs/技术实现.md)。

### 项目结构

```
portfolio/repos/site-check/
  app/                              # 本地完整源码（不公开）
    AndroidManifest.xml · res/{drawable,values}/
    src/com/dsh/sitecheck/
      MainActivity.java             # 4 tab + 整屏执行页 + 弹层 + 演示入口
      core/                         # 纯 Java 领域模型与算法（JVM 可测）
        TaskEngine.java             # 计划匹配、任务幂等、草稿、提交、整改生成
        RectEngine.java             # 状态机、超期、编号、排序、筛选
        Stats.java / ReportBuilder.java / DemoData.java
        State · Task · TaskItem · CheckItem · Rectification · RectStatus
        RectSummary · Severity · CheckResult · TaskStatus · Plan · MonthStats · DateTimes
      data/Store.java               # State ⇄ JSON，备份解析，容错
    src/com/dsh/kit/                # 共享工具箱（Ui/Sheet/RingView/JsonFile/Saf/Xlsx/Dates）
  test/TestMain.java                # 49 个 JVM 用例（不公开）
  docs/ · releases/ · screenshots/  # 公开
  README.md · LICENSE · .gitignore  # 公开
```

> 仓库只公开 README、LICENSE、docs、releases、screenshots；`app/`、`test/`、`build/`、`*.properties`、`screenshot-plan.md` 已在 `.gitignore` 中忽略。

### 演示 / 自动化入口

| extra | 作用 |
| --- | --- |
| `demo=true` | 数据为空时载入示例数据（5 天任务 + 4 张整改单 + 今日 pending） |
| `tab=0..3` | 直接打开 今日 / 记录 / 整改 / 设置 |
| `mode=exec` | 进入今日执行页；空白演示任务预填 9/12（8 正常 + 冷藏柜「8℃ 偏高」一般，后 3 项未检） |
| `sheet=rect&id=g1` | 打开整改详情（`g1` 超期、`g4` 待复核、`g3` 已关闭；也支持 `ZG-...` 编号） |
| `sheet=task&id=...` 或 `sheet=task&task=yesterday` | 打开任务详情；`task=today|yesterday|tomorrow` 或 `yyyy-MM-dd` 语义定位 |
| `sheet=add` | 打开「添加检查项」弹层 |

```sh
am start -n com.dsh.sitecheck/.MainActivity --ez demo true --ei tab 0
am start -n com.dsh.sitecheck/.MainActivity --ez demo true --ei tab 0 --es mode exec
am start -n com.dsh.sitecheck/.MainActivity --ez demo true --ei tab 2 --es sheet "rect&id=g1"
```

### 已知限制与 Roadmap

- **单门店 / 单套检查表、无账号与签字**：一个计划、一份检查项；没有登录、多人协作与电子签名，整改复核由同一台设备上的负责人完成（适合小店值班场景）。
- **无照片 / 定位、无系统推送、历史不补任务**：为保持「零权限、纯离线」没做拍照取证、定位打卡与通知权限，异常只能文字说明；只自动生成今天，过去漏掉的日子不补建，同一天已有计划任务时也不另建临时巡检。
- **已修复的交互问题**：执行页由 `mode=exec` 演示预填直接进入时，首帧「正常 / 异常」按钮曾未立即着色（计数与模型正确）；已在 `buildExecInto()` 末尾统一调用 `refreshExec()`，重建 APK 后于 12 月 25 日 00:00 重拍 02，选中态正常（异常红 / 正常绿）。
- **Roadmap**：照片附件（SAF 私有目录）、按区域负责人分派、多门店与二维码点位、历史任务补录。

### 开发日志

需求澄清、关键决策、真机修正与复盘见 [`docs/开发日志.md`](docs/开发日志.md)。

## 版本记录

| 版本 | 内容 |
| --- | --- |
| 1.0 | 首发：计划匹配与任务快照、每日巡检与草稿、提交校验与整改生成、整改闭环与超期红牌、月度统计与 xlsx、JSON 备份/恢复、大字模式、演示入口。 |

## 常见问题

**会联网上传巡检数据吗？** 不会。APK 未申请任何权限（包括 INTERNET），数据只写本机 `files/sitecheck.json`。
**数据存在哪？** 本机 App 私有目录；卸载会清空，请先在「设置 → 导出备份」保存 JSON。
**能换手机吗？** 可以：旧设备导出 JSON 备份，新设备「恢复备份」并确认覆盖；xlsx 只用于查看，不能导回。
**为什么「待复核」不算超期？** 已提交整改、责任在复核方，不应继续给整改人记超期；若被驳回回到「待整改」，超期按原期限重新计算。
**为什么改检查项不影响历史任务？** 任务创建时把检查项快照进 `tasks[].items`，历史记录保留当时的名称、区域与说明。

## 许可证

[MIT](LICENSE)
