# 072：暴力递归到动态规划3

![](img/34e19307834493eff5f6a96b0e6fa07f_0.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_2.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_4.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_6.png)

在本节课中，我们将学习如何将暴力递归方法系统地转化为动态规划。我们将通过几个经典例题，详细讲解转化的步骤、技巧以及背后的核心思想，确保即使是初学者也能轻松跟上。

---

## 概述

![](img/34e19307834493eff5f6a96b0e6fa07f_8.png)

本节课的核心目标是掌握从暴力递归到动态规划的完整转化路径。我们将通过分析递归过程中的重复子问题，引入缓存结构（记忆化搜索），并最终将其组织成经典的动态规划表结构。我们将以背包问题、字符串转化问题和货币组合问题为例，详细演示每一步的转化过程。

![](img/34e19307834493eff5f6a96b0e6fa07f_10.png)

---

## 从背包问题开始

![](img/34e19307834493eff5f6a96b0e6fa07f_12.png)

上一节我们介绍了机器人问题的动态规划表结构。本节中，我们来看看如何将昨天讲过的背包问题暴力递归版本转化为动态规划。

![](img/34e19307834493eff5f6a96b0e6fa07f_14.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_16.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_18.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_20.png)

首先，回顾一下背包问题的暴力递归解法。我们有两个可变参数：`index`（当前考虑的货物下标）和 `rest`（背包剩余容量）。递归函数返回从 `index` 开始往后自由选择货物，在容量限制 `rest` 下能获得的最大价值。

![](img/34e19307834493eff5f6a96b0e6fa07f_22.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_24.png)

以下是暴力递归的核心代码逻辑：

![](img/34e19307834493eff5f6a96b0e6fa07f_26.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_28.png)

```java
// 暴力递归解法
public static int process(int[] w, int[] v, int index, int rest) {
    if (rest < 0) {
        return -1; // 无效解
    }
    if (index == w.length) {
        return 0; // 没有货物可选了
    }
    // 不选当前货物
    int p1 = process(w, v, index + 1, rest);
    // 选当前货物
    int p2 = -1;
    int next = process(w, v, index + 1, rest - w[index]);
    if (next != -1) {
        p2 = v[index] + next;
    }
    return Math.max(p1, p2);
}
```

![](img/34e19307834493eff5f6a96b0e6fa07f_30.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_32.png)

### 分析重复子问题

![](img/34e19307834493eff5f6a96b0e6fa07f_34.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_36.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_38.png)

我们需要判断这个递归过程是否存在大量的重复计算。考虑以下情况：
*   决策一：不选货物0，不选货物1，选了货物2。
*   决策二：选了货物2，选了货物1，不选货物0。

这两种决策路径，在完成选择后，都会进入相同的子问题：从货物3开始，剩余容量相同。这说明 `(index, rest)` 这个状态组合会被重复计算，因此有必要引入缓存优化。

![](img/34e19307834493eff5f6a96b0e6fa07f_40.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_42.png)

### 改为记忆化搜索（自顶向下的动态规划）

我们可以使用一个二维数组 `dp` 作为缓存表，`dp[index][rest]` 记录对应状态的计算结果。初始值设为-1，表示未计算。

```java
// 记忆化搜索版本
public static int dpWay1(int[] w, int[] v, int bag) {
    int n = w.length;
    int[][] dp = new int[n + 1][bag + 1];
    // 初始化缓存表，-1表示未计算
    for (int i = 0; i <= n; i++) {
        for (int j = 0; j <= bag; j++) {
            dp[i][j] = -1;
        }
    }
    return processWithCache(w, v, 0, bag, dp);
}

private static int processWithCache(int[] w, int[] v, int index, int rest, int[][] dp) {
    if (rest < 0) {
        return -1;
    }
    if (dp[index][rest] != -1) {
        return dp[index][rest]; // 缓存命中，直接返回
    }
    int ans;
    if (index == w.length) {
        ans = 0;
    } else {
        int p1 = processWithCache(w, v, index + 1, rest, dp);
        int p2 = -1;
        int next = processWithCache(w, v, index + 1, rest - w[index], dp);
        if (next != -1) {
            p2 = v[index] + next;
        }
        ans = Math.max(p1, p2);
    }
    dp[index][rest] = ans; // 计算结果存入缓存
    return ans;
}
```

### 改为经典动态规划（自底向上）

记忆化搜索不关心计算顺序。经典动态规划则通过分析状态依赖关系，有组织地从基础状态递推到目标状态。

![](img/34e19307834493eff5f6a96b0e6fa07f_44.png)

1.  **确定dp表结构**：`dp[index][rest]` 的含义不变。`index` 范围是 `0` 到 `N`（N表示货物数，多一行终止位置），`rest` 范围是 `0` 到 `bag`。
2.  **确定初始值（Base Case）**：
    *   当 `index == N` 时，没有货物可选，价值为0。即 `dp[N][...] = 0`。
    *   当 `rest < 0` 时，为无效状态。在表中，我们通过判断 `rest - w[index]` 是否越界来避免访问无效区域。
3.  **确定状态转移方程**：直接来源于递归逻辑。
    *   `dp[index][rest] = max(dp[index+1][rest], v[index] + dp[index+1][rest - w[index]])`
    *   需保证 `rest - w[index] >= 0`。
4.  **确定计算顺序**：`dp[index][...]` 的值依赖于 `dp[index+1][...]` 的值。因此，我们需要从最后一行（`index = N`）开始，向上逐行计算。每一行内，从左到右或从右到左计算均可。

```java
// 经典动态规划版本
public static int dpWay2(int[] w, int[] v, int bag) {
    int n = w.length;
    int[][] dp = new int[n + 1][bag + 1];
    // dp[n][...] = 0，Java数组默认值即为0，无需显式设置

    // 从倒数第二行开始向上填表
    for (int index = n - 1; index >= 0; index--) {
        // 每一行从左到右填表
        for (int rest = 0; rest <= bag; rest++) {
            // 不选当前货物
            int p1 = dp[index + 1][rest];
            // 选当前货物
            int p2 = -1;
            if (rest - w[index] >= 0) {
                p2 = v[index] + dp[index + 1][rest - w[index]];
            }
            dp[index][rest] = Math.max(p1, p2);
        }
    }
    // 返回主问题所需的状态
    return dp[0][bag];
}
```

**关键点**：动态规划的状态转移方程，其实就是暴力递归决策过程的直接翻译。暴力递归想清楚了，动态规划就自然产生了。

---

## 字符串转化问题

上一节我们成功将背包问题转化为了动态规划。本节中，我们来看一个更简单的、只有一个可变参数的问题：字符串转化。

假设我们有一个数字字符串，例如 `"111"`，它可以被转化为字母序列（1->‘A‘， 2->‘B‘， …， 26->‘Z‘）。问有多少种转化方式。例如 `"111"` 可以转化为 `"AAA"`、`"KA"`、`"AK"`。

![](img/34e19307834493eff5f6a96b0e6fa07f_46.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_48.png)

暴力递归思路：`process(i)` 表示从字符串第 `i` 位开始往后有多少种转化方法。

![](img/34e19307834493eff5f6a96b0e6fa07f_50.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_52.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_54.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_56.png)

```java
// 暴力递归解法
public static int process(char[] str, int i) {
    if (i == str.length) {
        return 1; // 成功到达末尾，找到一种方法
    }
    if (str[i] == '0') {
        return 0; // 以‘0‘开头无法转化
    }
    // 情况一：i位置单独转化
    int ways = process(str, i + 1);
    // 情况二：i和i+1位置组合转化（如果有效）
    if (i + 1 < str.length && (str[i] - '0') * 10 + (str[i + 1] - '0') < 27) {
        ways += process(str, i + 2);
    }
    return ways;
}
```

![](img/34e19307834493eff5f6a96b0e6fa07f_58.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_60.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_62.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_64.png)

### 改为动态规划

![](img/34e19307834493eff5f6a96b0e6fa07f_66.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_68.png)

1.  **dp表结构**：一维数组 `dp[i]`，长度 `N+1`（`N`为字符串长度）。
2.  **初始值**：
    *   `dp[N] = 1` （对应 `i == str.length`）
    *   对于 `str[i] == ‘0‘` 的位置，`dp[i] = 0`。
3.  **状态转移**：`dp[i]` 依赖于 `dp[i+1]` 和 `dp[i+2]`。
4.  **计算顺序**：从右向左填表。

![](img/34e19307834493eff5f6a96b0e6fa07f_70.png)

```java
// 动态规划版本
public static int dpWay(char[] str) {
    int n = str.length;
    int[] dp = new int[n + 1];
    dp[n] = 1; // 基础情况

    for (int i = n - 1; i >= 0; i--) {
        if (str[i] == '0') {
            dp[i] = 0;
        } else {
            // 情况一：单独转化
            dp[i] = dp[i + 1];
            // 情况二：组合转化
            if (i + 1 < n && (str[i] - '0') * 10 + (str[i + 1] - '0') < 27) {
                dp[i] += dp[i + 2];
            }
        }
    }
    return dp[0];
}
```

![](img/34e19307834493eff5f6a96b0e6fa07f_72.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_74.png)

这个转化过程再次验证了：**只要暴力递归的尝试过程正确，动态规划就是对其逻辑的直接、结构化复现**。

![](img/34e19307834493eff5f6a96b0e6fa07f_76.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_78.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_80.png)

---

![](img/34e19307834493eff5f6a96b0e6fa07f_82.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_84.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_86.png)

## 深入理解：互相递归与范围尝试模型

![](img/34e19307834493eff5f6a96b0e6fa07f_88.png)

上一节的问题都是单一递归函数。本节中，我们来看一个更复杂的场景：两个递归函数互相调用。这通常出现在“范围尝试模型”中，例如博弈问题。

![](img/34e19307834493eff5f6a96b0e6fa07f_89.png)

假设有两个递归函数 `f(l, r)` 和 `s(l, r)`，它们互相调用。`l` 和 `r` 表示数组中的一个范围 `[l, r]`。

```java
// f函数：先手在[l,r]范围上能获得的最佳得分
public static int f(int[] arr, int l, int r) {
    if (l == r) {
        return arr[l];
    }
    // 如果先手拿l，后手在[l+1, r]上作为先手，先手获得arr[l] + 后手剩下的最优值
    // 如果先手拿r，后手在[l, r-1]上作为先手，先手获得arr[r] + 后手剩下的最优值
    return Math.max(arr[l] + s(arr, l + 1, r), arr[r] + s(arr, l, r - 1));
}

![](img/34e19307834493eff5f6a96b0e6fa07f_91.png)

// s函数：后手在[l,r]范围上能获得的最佳得分
public static int s(int[] arr, int l, int r) {
    if (l == r) {
        return 0; // 后手，只剩一个，被先手拿走了
    }
    // 后手只能获得先手决策后，在剩余范围上作为先手能获得的最佳值
    // 先手会拿走l或r，留给后手的是较差的那个局面
    return Math.min(f(arr, l + 1, r), f(arr, l, r - 1));
}
```

![](img/34e19307834493eff5f6a96b0e6fa07f_93.png)

### 改为动态规划

![](img/34e19307834493eff5f6a96b0e6fa07f_95.png)

1.  **dp表结构**：需要两张二维表 `dpf[l][r]` 和 `dps[l][r]`，因为有两个函数。`l` 和 `r` 的范围都是 `0` 到 `N-1`。
2.  **初始值**：
    *   `dpf[l][l] = arr[l]` （对应 `f` 中 `l==r`）
    *   `dps[l][l] = 0` （对应 `s` 中 `l==r`）
3.  **状态依赖与计算顺序**：
    *   `dpf[l][r]` 依赖于 `dps[l+1][r]` 和 `dps[l][r-1]`。
    *   `dps[l][r]` 依赖于 `dpf[l+1][r]` 和 `dpf[l][r-1]`。
    *   观察发现，`dpf` 和 `dps` 中，位置 `(l, r)` 都依赖于更靠近左下角（`l` 增大或 `r` 减小）的位置。因此，我们可以从对角线（`l==r`）开始，沿着斜线，一条一条向上填充。

```java
// 动态规划版本
public static int win2(int[] arr) {
    int n = arr.length;
    int[][] dpf = new int[n][n];
    int[][] dps = new int[n][n];
    // 填充对角线：基础情况
    for (int i = 0; i < n; i++) {
        dpf[i][i] = arr[i];
        dps[i][i] = 0;
    }
    // 沿着斜线，从第二条对角线开始填充
    for (int col = 1; col < n; col++) { // col表示当前对角线与主对角线的距离
        int l = 0;
        int r = col;
        while (r < n) {
            // 根据递归逻辑直接翻译
            dpf[l][r] = Math.max(arr[l] + dps[l + 1][r], arr[r] + dps[l][r - 1]);
            dps[l][r] = Math.min(dpf[l + 1][r], dpf[l][r - 1]);
            l++;
            r++;
        }
    }
    // 主问题需要的是先手在[0, n-1]上的最优值
    return Math.max(dpf[0][n - 1], dps[0][n - 1]);
}
```

![](img/34e19307834493eff5f6a96b0e6fa07f_97.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_98.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_100.png)

**核心思想**：即使面对复杂的互相递归，只要分析清楚每个状态所依赖的子状态，并确定正确的填表顺序（如这里的斜线顺序），就能将其转化为动态规划。**动态规划的难点往往在于设计尝试策略（暴力递归），而非状态转移本身**。

---

![](img/34e19307834493eff5f6a96b0e6fa07f_102.png)

## 货币组合问题：枚举行为的优化

上一节我们处理了没有枚举行为的递归。本节中，我们来看一个存在枚举行为的经典问题：货币组合，并展示如何优化。

![](img/34e19307834493eff5f6a96b0e6fa07f_104.png)

问题：给定一个货币面值数组 `arr`（假设都是正数且不重复），每种面值可以使用任意张。给定一个目标金额 `aim`，返回有多少种组合方式。

暴力递归尝试：`process(arr, index, rest)` 表示使用 `arr[index...]` 之后所有的面值，拼出 `rest` 金额的方法数。

![](img/34e19307834493eff5f6a96b0e6fa07f_106.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_108.png)

```java
// 暴力递归解法
public static int process(int[] arr, int index, int rest) {
    if (index == arr.length) {
        return rest == 0 ? 1 : 0; // 没有货币了，只有剩余金额为0才算一种方法
    }
    int ways = 0;
    // 枚举使用当前面值arr[index]的张数：0张, 1张, 2张... 直到超过rest
    for (int zhang = 0; zhang * arr[index] <= rest; zhang++) {
        ways += process(arr, index + 1, rest - zhang * arr[index]);
    }
    return ways;
}
```

![](img/34e19307834493eff5f6a96b0e6fa07f_110.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_112.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_113.png)

### 改为动态规划（第一版）

1.  **dp表结构**：二维表 `dp[index][rest]`。
2.  **初始值**：`dp[N][0] = 1`, `dp[N][其他] = 0`。
3.  **状态转移**：直接翻译递归，包含枚举循环。
4.  **计算顺序**：`index` 从大到小，`rest` 从小到大。

```java
// 动态规划版本1：包含枚举
public static int dpWay1(int[] arr, int aim) {
    int n = arr.length;
    int[][] dp = new int[n + 1][aim + 1];
    dp[n][0] = 1; // 基础情况

    for (int index = n - 1; index >= 0; index--) {
        for (int rest = 0; rest <= aim; rest++) {
            int ways = 0;
            // 枚举行为
            for (int zhang = 0; zhang * arr[index] <= rest; zhang++) {
                ways += dp[index + 1][rest - zhang * arr[index]];
            }
            dp[index][rest] = ways;
        }
    }
    return dp[0][aim];
}
```

![](img/34e19307834493eff5f6a96b0e6fa07f_115.png)

这个版本的时间复杂度是 `O(N * aim * k)`，其中 `k` 是平均枚举次数，效率较低。

![](img/34e19307834493eff5f6a96b0e6fa07f_117.png)

### 优化枚举行为

观察状态转移方程：
`dp[index][rest] = dp[index+1][rest] + dp[index+1][rest-arr[index]] + dp[index+1][rest-2*arr[index]] + ...`

![](img/34e19307834493eff5f6a96b0e6fa07f_119.png)

同时，对于 `dp[index][rest - arr[index]]`，有：
`dp[index][rest - arr[index]] = dp[index+1][rest-arr[index]] + dp[index+1][rest-2*arr[index]] + ...`

对比发现：
`dp[index][rest] = dp[index+1][rest] + dp[index][rest - arr[index]]`

**这个推导消除了内部的 `for` 循环！**

优化后的状态转移方程：
*   `dp[index][rest] = dp[index+1][rest] + dp[index][rest - arr[index]]`
*   前提是 `rest - arr[index] >= 0`。

```java
// 动态规划版本2：优化枚举
public static int dpWay2(int[] arr, int aim) {
    int n = arr.length;
    int[][] dp = new int[n + 1][aim + 1];
    dp[n][0] = 1;

    for (int index = n - 1; index >= 0; index--) {
        for (int rest = 0; rest <= aim; rest++) {
            dp[index][rest] = dp[index + 1][rest]; // 不使用当前面值
            if (rest - arr[index] >= 0) {
                dp[index][rest] += dp[index][rest - arr[index]]; // 使用当前面值
            }
        }
    }
    return dp[0][aim];
}
```

![](img/34e19307834493eff5f6a96b0e6fa07f_121.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_123.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_125.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_127.png)

优化后，时间复杂度降至 `O(N * aim)`。这个优化过程展示了经典动态规划（精细组织填表顺序）的一个巨大优势：**有可能通过观察状态依赖关系，进一步优化掉枚举行为，这是记忆化搜索难以直接做到的**。

![](img/34e19307834493eff5f6a96b0e6fa07f_129.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_131.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_133.png)

---

## 记忆化搜索 vs. 经典动态规划

![](img/34e19307834493eff5f6a96b0e6fa07f_135.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_137.png)

通过以上例题，我们可以总结两者的关系：

![](img/34e19307834493eff5f6a96b0e6fa07f_139.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_141.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_143.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_145.png)

*   **记忆化搜索（自顶向下）**：
    *   **优点**：与递归思维几乎无缝衔接，容易实现。不强制规定计算顺序，只计算实际用到的状态。在某些问题中（例如货币面值都是100的倍数，但目标金额很大），可能比经典动态规划更快，因为它避免了计算大量无用状态。
    *   **缺点**：递归调用有栈开销。难以进行进一步的精细化优化（如斜率优化、四边形不等式）。

![](img/34e19307834493eff5f6a96b0e6fa07f_147.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_149.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_151.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_153.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_155.png)

*   **经典动态规划（自底向上）**：
    *   **优点**：迭代实现，无递归栈开销。通过系统性的填表，建立了完整的“空间感”，便于分析和进行后续的优化（如本节课货币问题的枚举优化）。
    *   **缺点**：需要分析状态依赖和计算顺序。可能会计算一些无效状态。

**选择策略**：
1.  先写出暴力递归。
2.  如果发现存在重复子问题，加入缓存改为记忆化搜索。此时已经是一种动态规划。
3.  如果问题简单，没有枚举行为，记忆化搜索通常足够。
4.  如果问题复杂，或者你怀疑存在优化空间（如枚举行为），则进一步分析，将其改为经典动态规划，并寻求优化。

![](img/34e19307834493eff5f6a96b0e6fa07f_157.png)

**核心原则**：**动态规划不是凭空想出的状态转移方程，而是从最符合自然智慧的暴力尝试出发，通过缓存重复状态，一步步严谨推导出来的。** 掌握暴力尝试的设计方法，是解决所有动态规划问题的基石。

![](img/34e19307834493eff5f6a96b0e6fa07f_159.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_161.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_163.png)

---

![](img/34e19307834493eff5f6a96b0e6fa07f_165.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_167.png)

## 总结

![](img/34e19307834493eff5f6a96b0e6fa07f_169.png)

本节课中我们一起学习了从暴力递归到动态规划的完整转化方法论：

1.  **设计暴力递归**：这是最重要的一步，需要确定可变参数，定义递归函数的含义，并处理好基础情况。
2.  **分析重复子问题**：判断递归过程是否存在大量重复计算，决定是否有必要优化。
3.  **改为记忆化搜索**：引入缓存结构（如数组或哈希表），避免重复计算。这已经是动态规划（自顶向下）。
4.  **改为经典动态规划**：分析状态依赖，确定dp表结构、初始值、状态转移方程和填表顺序。这建立了完整的计算模型。
5.  **进一步优化**：在经典动态规划的基础上，观察状态转移方程，看是否能化简（如优化枚举行为）。

![](img/34e19307834493eff5f6a96b0e6fa07f_171.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_173.png)

![](img/34e19307834493eff5f6a96b0e6fa07f_175.png)

我们通过背包问题、字符串问题、互相递归问题和货币组合问题，完整演练了这条路径。请牢记，**动态规划的本质是用空间换时间，其灵魂是聪明的暴力尝试**。下节课我们将继续用更多例题巩固这一核心思想。