# 算法面试冲刺计划

> 周期：2026-07-30 至 2026-08-12，共 14 天  
> 目标：从 2026-08-13 起具备参加中国大陆互联网公司算法面试的状态  
> 适用岗位：资深 Android / 移动端研发  
> 默认投入：工作日约 3 小时，周末约 4 小时

## 一、两周后的目标

算法面试的短期目标不是刷题数量，而是能在压力下稳定完成高频题。两周结束时应达到：

- 完成约 **40 道必做题**，其中至少 30 道能不看提示独立写出。
- 掌握数组与哈希、双指针、滑动窗口、链表、栈、堆、二叉树、二分、回溯、动态规划、图等高频题型。
- 能手写 LRU、快速排序，并能说明常见排序算法和数据结构的时间、空间复杂度。
- 简单题 15 分钟、中等题 25～30 分钟内完成；困难题能先给出正确思路，再写出主体代码。
- 至少完成 3 次 45～60 分钟的模拟面试，全程口述思路、复杂度和测试过程。

## 二、执行规则

### 1. 固定一种面试语言

首日从 **Kotlin 或 Java** 中选择一种，此后所有题只用该语言。优先选择自己最熟、最少受语法细节干扰的语言。若目标公司对 Kotlin 接受度不明确，默认使用 Java 更稳妥。

首日前确认：

- [ ] 能脱离 IDE 写数组、集合、队列、栈、优先队列、自定义 Comparator。
- [ ] 能写链表节点、二叉树节点、图的邻接表。
- [ ] 熟悉所选语言的空值、整数溢出、字符串与字符数组处理。

### 2. 每道题按真实面试完成

1. **澄清题意**：输入范围、重复元素、空输入、返回形式。
2. **先说思路**：先给暴力解法，再说明优化和所用数据结构。
3. **再写代码**：中等题独立思考上限 25 分钟；仍无方向时只看一个关键提示。
4. **主动测试**：正常、边界、极端三类用例各一个。
5. **收尾总结**：说清时间复杂度、空间复杂度及可替代方案。

判断“已掌握”的标准：**不看题解，能边讲边写，一次通过，并能解释为什么正确**。只看懂题解不算完成。

### 3. 每日时间分配

| 环节 | 工作日 | 周末 | 要求 |
| --- | ---: | ---: | --- |
| 复习旧题 | 30 分钟 | 45 分钟 | 重写到期题，不只看答案 |
| 当日必做题 | 100 分钟 | 140 分钟 | 全程计时，先独立作答 |
| 题解与模板整理 | 30 分钟 | 35 分钟 | 只记录关键决策和易错点 |
| 二刷 / 加练 | 20 分钟 | 20 分钟 | 重写失败题或完成加练题 |

每道必做题按 **D+1、D+3、D+7** 间隔复习。复习时优先口述完整思路；曾经卡住或写错的题必须重新编码。

## 三、14 天安排

题目链接均指向 LeetCode 中国站。表中的“加练”只在当日必做题达标后进行；时间不足时可以直接舍弃。

### 每日文件

| 天数 | 日期 | 文件 |
| ---: | --- | --- |
| 1 | 7 月 30 日 | [day01.md](day01.md) |
| 2 | 7 月 31 日 | [day02.md](day02.md) |
| 3 | 8 月 1 日 | [day03.md](day03.md) |
| 4 | 8 月 2 日 | [day04.md](day04.md) |
| 5 | 8 月 3 日 | [day05.md](day05.md) |
| 6 | 8 月 4 日 | [day06.md](day06.md) |
| 7 | 8 月 5 日 | [day07.md](day07.md) |
| 8 | 8 月 6 日 | [day08.md](day08.md) |
| 9 | 8 月 7 日 | [day09.md](day09.md) |
| 10 | 8 月 8 日 | [day10.md](day10.md) |
| 11 | 8 月 9 日 | [day11.md](day11.md) |
| 12 | 8 月 10 日 | [day12.md](day12.md) |
| 13 | 8 月 11 日 | [day13.md](day13.md) |
| 14 | 8 月 12 日 | [day14.md](day14.md) |

### 第 1 天：7 月 30 日，诊断与数组 / 哈希

重点：哈希表换时间、排序后分组、区间排序、一次遍历。

- [ ] [1. 两数之和](https://leetcode.cn/problems/two-sum/)
- [ ] [49. 字母异位词分组](https://leetcode.cn/problems/group-anagrams/)
- [ ] [128. 最长连续序列](https://leetcode.cn/problems/longest-consecutive-sequence/)
- [ ] 加练：[56. 合并区间](https://leetcode.cn/problems/merge-intervals/)、[238. 除自身以外数组的乘积](https://leetcode.cn/problems/product-of-array-except-self/)
- [ ] 建立本文末尾的错题表，并记录前三题的实际耗时。

验收：能解释 `HashMap` / `HashSet` 的平均复杂度，以及排序解法与哈希解法的取舍。

### 第 2 天：7 月 31 日，双指针与滑动窗口

重点：左右指针、同向窗口、窗口内状态的增删。

- [ ] [3. 无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/)
- [ ] [15. 三数之和](https://leetcode.cn/problems/3sum/)
- [ ] [42. 接雨水](https://leetcode.cn/problems/trapping-rain-water/)
- [ ] 加练：[11. 盛最多水的容器](https://leetcode.cn/problems/container-with-most-water/)、[438. 找到字符串中所有字母异位词](https://leetcode.cn/problems/find-all-anagrams-in-a-string/)
- [ ] 复习第 1 天题目。

验收：遇到连续子数组 / 子串问题时，能判断滑动窗口是否适用；三数之和能正确去重。

### 第 3 天：8 月 1 日，链表

重点：虚拟头节点、快慢指针、指针反转、断链与重连。

- [ ] [206. 反转链表](https://leetcode.cn/problems/reverse-linked-list/)
- [ ] [21. 合并两个有序链表](https://leetcode.cn/problems/merge-two-sorted-lists/)
- [ ] [141. 环形链表](https://leetcode.cn/problems/linked-list-cycle/)
- [ ] [19. 删除链表的倒数第 N 个结点](https://leetcode.cn/problems/remove-nth-node-from-end-of-list/)
- [ ] 加练：[142. 环形链表 II](https://leetcode.cn/problems/linked-list-cycle-ii/)、[160. 相交链表](https://leetcode.cn/problems/intersection-of-two-linked-lists/)
- [ ] 复习第 2 天题目。

验收：能在纸上画清每次指针变化；所有实现主动处理空链表、单节点和头节点被删除的情况。

### 第 4 天：8 月 2 日，栈、队列与堆

重点：单调结构、双端队列、Top K、小顶堆 / 大顶堆。

- [ ] [20. 有效的括号](https://leetcode.cn/problems/valid-parentheses/)
- [ ] [155. 最小栈](https://leetcode.cn/problems/min-stack/)
- [ ] [394. 字符串解码](https://leetcode.cn/problems/decode-string/)
- [ ] [215. 数组中的第 K 个最大元素](https://leetcode.cn/problems/kth-largest-element-in-an-array/)
- [ ] 加练：[239. 滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/)、[347. 前 K 个高频元素](https://leetcode.cn/problems/top-k-frequent-elements/)
- [ ] 复习第 1、3 天的到期题。

验收：能解释 Top K 使用堆、排序、快速选择时的复杂度差异；能手写堆的 Comparator。

### 第 5 天：8 月 3 日，二叉树基础

重点：递归定义、DFS 三种顺序、层序 BFS、后序返回信息。

- [ ] [102. 二叉树的层序遍历](https://leetcode.cn/problems/binary-tree-level-order-traversal/)
- [ ] [104. 二叉树的最大深度](https://leetcode.cn/problems/maximum-depth-of-binary-tree/)
- [ ] [226. 翻转二叉树](https://leetcode.cn/problems/invert-binary-tree/)
- [ ] [236. 二叉树的最近公共祖先](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/)
- [ ] 加练：[101. 对称二叉树](https://leetcode.cn/problems/symmetric-tree/)、[543. 二叉树的直径](https://leetcode.cn/problems/diameter-of-binary-tree/)
- [ ] 复习第 2、4 天的到期题。

验收：看到树题时，能先说明递归函数的“输入、返回值、终止条件”，再写实现。

### 第 6 天：8 月 4 日，BST 与树的综合题

重点：BST 中序有序、路径状态、根据遍历结果构造树。

- [ ] [98. 验证二叉搜索树](https://leetcode.cn/problems/validate-binary-search-tree/)
- [ ] [230. 二叉搜索树中第 K 小的元素](https://leetcode.cn/problems/kth-smallest-element-in-a-bst/)
- [ ] [105. 从前序与中序遍历序列构造二叉树](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)
- [ ] [124. 二叉树中的最大路径和](https://leetcode.cn/problems/binary-tree-maximum-path-sum/)
- [ ] 复习第 3、5 天的到期题。

验收：能明确区分“全局答案”和“递归返回给父节点的值”；验证 BST 时不会只比较父子节点。

### 第 7 天：8 月 5 日，二分与排序

重点：循环不变量、边界收缩、旋转数组、排序实现。

- [ ] [704. 二分查找](https://leetcode.cn/problems/binary-search/)
- [ ] [33. 搜索旋转排序数组](https://leetcode.cn/problems/search-in-rotated-sorted-array/)
- [ ] [34. 在排序数组中查找元素的第一个和最后一个位置](https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/)
- [ ] [153. 寻找旋转排序数组中的最小值](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/)
- [ ] 加练：[912. 排序数组](https://leetcode.cn/problems/sort-an-array/)
- [ ] 不看资料手写一次快速排序，并说明最坏情况与避免退化的方法。
- [ ] 复习第 4、6 天的到期题。

验收：二分前先声明使用闭区间还是左闭右开区间；不靠试错修改 `+1` / `-1`。

### 第 8 天：8 月 6 日，回溯

重点：选择列表、路径、终止条件、撤销选择、剪枝。

- [ ] [46. 全排列](https://leetcode.cn/problems/permutations/)
- [ ] [78. 子集](https://leetcode.cn/problems/subsets/)
- [ ] [39. 组合总和](https://leetcode.cn/problems/combination-sum/)
- [ ] [79. 单词搜索](https://leetcode.cn/problems/word-search/)
- [ ] 加练：[22. 括号生成](https://leetcode.cn/problems/generate-parentheses/)
- [ ] 复习第 1、5、7 天的到期题。

验收：能用一套回溯骨架解释排列、组合、子集的差异；清楚何时需要 `used` 数组和起始下标。

### 第 9 天：8 月 7 日，动态规划

重点：状态定义、转移方程、初始化、遍历顺序、空间压缩。

- [ ] [70. 爬楼梯](https://leetcode.cn/problems/climbing-stairs/)
- [ ] [198. 打家劫舍](https://leetcode.cn/problems/house-robber/)
- [ ] [322. 零钱兑换](https://leetcode.cn/problems/coin-change/)
- [ ] [300. 最长递增子序列](https://leetcode.cn/problems/longest-increasing-subsequence/)
- [ ] [53. 最大子数组和](https://leetcode.cn/problems/maximum-subarray/)
- [ ] 加练：[1143. 最长公共子序列](https://leetcode.cn/problems/longest-common-subsequence/)
- [ ] 复习第 2、6、8 天的到期题。

验收：每道题在编码前写出 `dp[i]` 的含义；能解释为什么采用当前遍历顺序。

### 第 10 天：8 月 8 日，图与网格搜索

重点：DFS / BFS 选择、访问标记、拓扑排序、多源 BFS。

- [ ] [200. 岛屿数量](https://leetcode.cn/problems/number-of-islands/)
- [ ] [207. 课程表](https://leetcode.cn/problems/course-schedule/)
- [ ] [994. 腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/)
- [ ] 加练：[695. 岛屿的最大面积](https://leetcode.cn/problems/max-area-of-island/)
- [ ] 复习第 3、7、9 天的到期题。

验收：能手写 DFS、普通 BFS、拓扑排序和多源 BFS；明确标记节点的时机，避免重复入队。

### 第 11 天：8 月 9 日，综合高频手撕题

重点：组合多种数据结构，以及代码组织能力。

- [ ] [146. LRU 缓存](https://leetcode.cn/problems/lru-cache/)
- [ ] [23. 合并 K 个升序链表](https://leetcode.cn/problems/merge-k-sorted-lists/)
- [ ] [25. K 个一组翻转链表](https://leetcode.cn/problems/reverse-nodes-in-k-group/)
- [ ] 加练：[295. 数据流的中位数](https://leetcode.cn/problems/find-median-from-data-stream/)
- [ ] 复习第 4、8、10 天的到期题。

验收：LRU 能在 30 分钟内一次写对，并说明哈希表加双向链表为何能实现 `O(1)`；复杂链表题先拆分辅助函数。

### 第 12 天：8 月 10 日，模拟面试一与专项补弱

模拟方式：从未做过的同类题中随机选 2 题，或请同事 / AI 只担任面试官，不在过程中提示答案。

- [ ] 45～60 分钟模拟：1 道中等题 + 1 道简单题。
- [ ] 录音或保留屏幕记录，复盘是否存在长时间沉默、未澄清、边写边改、忘记复杂度等问题。
- [ ] 从错题表中选择最弱的两个题型，各重写 2 题。
- [ ] 复习第 5、9、11 天的到期题。

验收：中等题 30 分钟内形成可运行代码；即使未写完，也能清楚讲出完整方案和剩余步骤。

### 第 13 天：8 月 11 日，模拟面试二与模板封板

- [ ] 上午或下班前完成 60 分钟模拟：1 道中等题 + LRU / 排序 / 链表操作三选一。
- [ ] 晚上完成 45 分钟模拟：随机中等题 1 道，重点练习交流和主动测试。
- [ ] 默写滑动窗口、二分、链表反转、树 DFS / BFS、回溯、堆、拓扑排序、动态规划的最小骨架。
- [ ] 回答复杂度速问：数组、链表、哈希表、堆、平衡树的常见操作；主流排序的最好 / 平均 / 最坏复杂度和稳定性。
- [ ] 复习第 6、10 天的到期题。

验收：两场模拟都没有低级语法错误；模板不是逐行背诵，而是能解释每一行承担的作用。

### 第 14 天：8 月 12 日，最终验收与轻量复习

- [ ] 最终一次完整模拟：从必做题中随机抽 2 题，但不得事先查看题目。
- [ ] 重写所有标记为“不会”或“能讲但写不出”的题，仍失败的题只保留核心模板，不再扩展新题。
- [ ] 快速口述 40 道必做题：每题 60～90 秒，说出题型、核心不变量和复杂度。
- [ ] 整理一页纸面试清单：语言 API、模板、易错边界、复杂度。
- [ ] 晚上停止做新题，保证睡眠。

最终验收：随机抽取 5 道已做中等题，至少 4 道能在 25 分钟内独立写对；否则下一阶段继续优先复习错题，不盲目增加题量。

## 四、面试现场答题流程

每道题使用下面的固定流程，避免一拿到题就沉默写代码：

1. **复述与确认**：确认输入、输出、数据范围、重复值、空值等边界。
2. **样例推演**：手动走一个正常样例和一个边界样例。
3. **方案比较**：先说直观方案及复杂度，再提出优化方案。
4. **确认后编码**：说明关键变量或递归函数的含义，保持命名清楚。
5. **主动测试**：至少覆盖空输入、单元素、重复值、最大 / 最小值。
6. **总结**：给出时间与空间复杂度，说明可能的优化或取舍。

卡住时不要沉默。可以主动表达：

> 当前瓶颈是重复计算 / 查询过慢，我考虑用哈希表缓存状态。先用一个小例子验证这个方向。

> 我先给出能保证正确的方案，再看能否利用有序性把复杂度从 O(n) 降到 O(log n)。

## 五、优先级与时间不足时的取舍

若实际只能投入 90～120 分钟 / 天：

1. 只完成每日“必做题”，全部加练暂停。
2. 优先保证链表、树、二分、滑动窗口、堆、回溯、基础 DP、图搜索、LRU。
3. 动态规划只保留 70、198、322、53；困难题先掌握思路，不追求一次写对所有细节。
4. 第 12～14 天的模拟面试不可取消，最多减少补弱题数量。

两周内不优先投入：冷门数学技巧、线段树、树状数组、高级字符串算法、复杂计算几何、竞赛型困难 DP。除非目标公司的面经明确高频出现。

## 六、错题与复习记录

状态只使用四档：

- `不会`：25 分钟后没有正确思路。
- `能讲`：看过提示后理解，但不能独立实现。
- `能写`：能独立通过，但有超时、边界或实现错误。
- `熟练`：能在目标时间内边讲边一次写对。

| 日期 | 题号 | 首次耗时 | 状态 | 卡点 / 错因 | D+1 | D+3 | D+7 |
| --- | ---: | ---: | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |

每次复盘只记录真正导致失败的原因，例如：

- 没识别出题型或不变量。
- 方案正确但复杂度不达标。
- 边界遗漏、下标错误、空值或整数溢出。
- 语言 API / Comparator 写错。
- 思路能讲，但代码组织混乱。

同一道题连续两次达到“熟练”后移出每日复习队列；连续两次仍为“不会”，回到对应基础模板和一道更简单的同类题，不继续死磕原题。

## 七、面试前自检清单

- [ ] 固定面试语言及版本，熟悉在线编程环境常用 API。
- [ ] 约 40 道必做题全部至少完成一次，错题按 D+1 / D+3 / D+7 复习。
- [ ] LRU、快速排序、链表反转、二分、树的 DFS / BFS 可以脱离 IDE 手写。
- [ ] 能解释常见数据结构和排序算法的复杂度。
- [ ] 已完成 3 次模拟面试，并根据录像 / 记录修正表达和测试习惯。
- [ ] 面试当天只轻量复习模板与错题，不做陌生困难题。
