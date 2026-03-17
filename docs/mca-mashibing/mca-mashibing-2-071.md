# 071：暴力递归到动态规划2

![](img/2de398bedff4755e1fd2a265f3014bec_0.png)

![](img/2de398bedff4755e1fd2a265f3014bec_2.png)

## 概述
在本节课中，我们将学习如何将暴力递归的解法优化为动态规划。我们将通过具体的例子，如机器人移动问题，来理解递归中存在的重复计算，并学习如何通过记忆化搜索（缓存）和经典的动态规划填表法来消除这些重复计算，从而显著提升算法效率。

---

## 课前思考：从小样本推导规律

在深入核心内容之前，我们先通过几个经典的逻辑问题，来体会一种重要的分析思路：**从最小的样本情况开始分析，逐步推导出通用规律**。这种思路在解决许多复杂问题时都非常有效。

以下是几个例子：

### 鳄鱼过河问题
**问题描述**：一个人要过一条有鳄鱼的河。鳄鱼一旦吃掉人就会变得虚弱，成为其他鳄鱼的食物。每条鳄鱼都绝顶聪明。问此人何时能安全过河？
*   **分析**：从只有1条、2条、3条鳄鱼的情况开始分析。
*   **结论**：当鳄鱼数量为**奇数**时，人不能过河；为**偶数**时，人可以安全过河。

### 海盗分金币问题
**问题描述**：5个海盗（A, B, C, D, E）分100枚金币。由A开始提出分配方案，所有人投票。如果方案获得**超过一半**的赞成票（>2.5票，即至少3票），则按此分配；否则提出者被杀死，由下一位海盗提出方案。海盗都绝顶聪明且只考虑本次收益。问A如何分配才能保命且获利最多？
*   **分析**：从只剩最后1个海盗（E）的情况倒推。
    1.  只剩E：`(E:100)`
    2.  剩D, E：D的任何方案E都会反对，D死。`(E:100)`
    3.  剩C, D, E：C知道如果自己死，D将一无所获。所以C提出 `(C:100, D:0, E:0)`，D会同意。
    4.  剩B, C, D, E：B知道如果自己死，C会分`(100,0,0)`。所以B拉拢D和E，提出 `(B:98, C:0, D:1, E:1)`。
    5.  剩A, B, C, D, E：A知道如果自己死，B会分`(98,0,1,1)`。所以A拉拢C，并拉拢D或E中的一个，提出 `(A:97, B:0, C:1, D:2, E:0)` 或 `(A:97, B:0, C:1, D:0, E:2)`。
*   **核心**：从后向前推，利用对手的处境来制定策略。

![](img/2de398bedff4755e1fd2a265f3014bec_4.png)

### 欧拉信封问题
**问题描述**：一个村子有n个人，每人必须寄出一封信且只能收到一封信，不能寄给自己。问有多少种寄信方式？
*   **分析**：定义 `f(i)` 为i个人时的寄信方式数。
    *   `f(1) = 0` （无法寄出）
    *   `f(2) = 1` （A→B, B→A）
    *   `f(3) = 2`
*   **推导递推公式**：考虑第一个人（B）把信寄给了谁（例如E）。分两种情况：
    1.  E也把信回寄给了B：那么剩下A、C、D三人玩同样的游戏，方式数为 `f(3)`。
    2.  E没有把信寄给B：那么可以把B和E视为一个“待配对”的整体，相当于A、C、D和这个“整体”共4个元素在玩同样的游戏，方式数为 `f(4)`。
    由于B最初有4种选择（寄给A、C、D、E），所以 `f(5) = 4 * (f(3) + f(4))`。
*   **通用公式**：`f(i) = (i-1) * [f(i-2) + f(i-1)]`，其中 `i > 2`。

---

## N皇后问题：暴力递归解法

上一节我们介绍了尝试（递归）的思想，本节我们来看看一个经典问题：N皇后。

![](img/2de398bedff4755e1fd2a265f3014bec_6.png)

### 问题定义
在 `n x n` 的棋盘上摆放 `n` 个皇后，要求它们**不同行、不同列、也不在同一斜线上**。给定整数 `n`，返回不同的摆法数量。

![](img/2de398bedff4755e1fd2a265f3014bec_8.png)

### 暴力递归思路
1.  按行尝试：每次递归处理一行，决定把皇后放在该行的哪一列。
2.  避免行冲突：由于每行只放一个皇后，自然避免了行冲突。
3.  检查冲突：放置新皇后时，需要检查与之前所有已放置的皇后是否**同列**或**同斜线**。
    *   同列：`j == record[k]`
    *   同斜线：`|i - k| == |j - record[k]|` （即行差绝对值等于列差绝对值）
4.  记录位置：使用一个数组 `record` 记录摆放信息，`record[i] = j` 表示第 `i` 行的皇后放在了第 `j` 列。
5.  回溯：如果当前行所有列都尝试后都无法合法放置，则回溯到上一行，尝试上一行的下一个位置。

### 代码实现
```java
public static int num1(int n) {
    if (n < 1) {
        return 0;
    }
    int[] record = new int[n]; // record[i] -> 第i行的皇后放在了哪一列
    return process1(0, record, n);
}

![](img/2de398bedff4755e1fd2a265f3014bec_10.png)

// 当前来到第i行，record[0...i-1]记录了之前行皇后的位置
// 返回在之前皇后位置确定的情况下，后续有多少种合法摆法
public static int process1(int i, int[] record, int n) {
    if (i == n) { // 所有行都摆完了，找到一种合法摆法
        return 1;
    }
    int res = 0;
    for (int j = 0; j < n; j++) { // 尝试在第i行的每一列放置皇后
        if (isValid(record, i, j)) { // 检查是否与之前皇后冲突
            record[i] = j; // 记录位置
            res += process1(i + 1, record, n); // 递归处理下一行
        }
    }
    return res;
}

![](img/2de398bedff4755e1fd2a265f3014bec_12.png)

![](img/2de398bedff4755e1fd2a265f3014bec_14.png)

// 检查在第i行第j列放皇后，是否与record[0...i-1]的记录冲突
public static boolean isValid(int[] record, int i, int j) {
    for (int k = 0; k < i; k++) { // 遍历之前所有的皇后
        if (j == record[k] || Math.abs(record[k] - j) == Math.abs(i - k)) {
            return false; // 同列或同斜线
        }
    }
    return true;
}
```

---

## N皇后问题：位运算优化（常数时间优化）

上面的递归解法在思路上已是最优，但我们可以利用**位运算**来加速检查冲突和枚举位置的过程，从而优化常数时间。

### 优化思路
使用三个整数的二进制位来表示限制条件（假设棋盘大小为n，则使用低n位）：
1.  `colLim`：列限制，为1的位表示该列已放置皇后。
2.  `leftDiaLim`：左斜线限制，为1的位表示受左斜线影响不能放置皇后。
3.  `rightDiaLim`：右斜线限制，为1的位表示受右斜线影响不能放置皇后。

![](img/2de398bedff4755e1fd2a265f3014bec_16.png)

**核心操作**：
*   **总限制**：`(colLim | leftDiaLim | rightDiaLim)` 得到所有不能放皇后的位置。
*   **可放位置**：对总限制取反，再与上 `limit`（一个低n位全为1的数，用于截断高位干扰），得到所有可以放皇后的位置 `pos`。
*   **枚举位置**：通过 `pos & (~pos + 1)` 不断提取 `pos` 中最右侧的1，进行尝试。
*   **更新限制**：
    *   新列限制：`colLim | mostRightOne`
    *   新左斜线限制：`(leftDiaLim | mostRightOne) << 1`
    *   新右斜线限制：`(rightDiaLim | mostRightOne) >>> 1` （无符号右移）

### 代码实现
```java
public static int num2(int n) {
    if (n < 1 || n > 32) { // 受限于32位整数
        return 0;
    }
    int limit = n == 32 ? -1 : (1 << n) - 1; // 低n位全为1，作为边界
    return process2(limit, 0, 0, 0);
}

![](img/2de398bedff4755e1fd2a265f3014bec_18.png)

![](img/2de398bedff4755e1fd2a265f3014bec_20.png)

// limit: 固定值，低n位为1，标识棋盘边界
// colLim: 列限制
// leftDiaLim: 左斜线限制
// rightDiaLim: 右斜线限制
public static int process2(int limit, int colLim, int leftDiaLim, int rightDiaLim) {
    if (colLim == limit) { // 所有列都放了皇后，找到一种解
        return 1;
    }
    int pos = limit & (~(colLim | leftDiaLim | rightDiaLim)); // 所有可以放皇后的位置
    int mostRightOne = 0;
    int res = 0;
    while (pos != 0) {
        mostRightOne = pos & (~pos + 1); // 提取最右侧的1
        pos = pos - mostRightOne; // 移除最右侧的1，尝试下一个位置
        res += process2(limit,
                        colLim | mostRightOne,
                        (leftDiaLim | mostRightOne) << 1,
                        (rightDiaLim | mostRightOne) >>> 1);
    }
    return res;
}
```

![](img/2de398bedff4755e1fd2a265f3014bec_22.png)

![](img/2de398bedff4755e1fd2a265f3014bec_24.png)

---

## 从暴力递归到动态规划

现在，我们进入本节课的核心：如何将暴力递归转化为动态规划。我们通过一个具体的例子来阐述这个过程。

![](img/2de398bedff4755e1fd2a265f3014bec_26.png)

![](img/2de398bedff4755e1fd2a265f3014bec_28.png)

![](img/2de398bedff4755e1fd2a265f3014bec_30.png)

### 问题：机器人移动
**问题描述**：
假设有 `1~N` 个位置（N>=2）。一个机器人开始时在 `M` 位置（1<=M<=N）。机器人必须走 `K` 步（K>=0），最终到达 `P` 位置（1<=P<=N）。规则：
*   在1位置时，只能向右走到2位置。
*   在N位置时，只能向左走到N-1位置。
*   在中间位置 `i` 时，可以向左走到 `i-1`，或向右走到 `i+1`。
求机器人从 `M` 出发，走 `K` 步，最终停在 `P` 位置的方法数。

![](img/2de398bedff4755e1fd2a265f3014bec_32.png)

![](img/2de398bedff4755e1fd2a265f3014bec_34.png)

### 步骤一：写出暴力递归尝试
定义递归函数：`int walk(int N, int cur, int rest, int P)`
*   `N`: 固定参数，位置范围。
*   `cur`: 可变参数，当前所在位置。
*   `rest`: 可变参数，剩余步数。
*   `P`: 固定参数，目标位置。
*   **返回值**：在 `cur` 位置，还剩 `rest` 步，走到 `P` 位置的方法数。

```java
public static int ways1(int N, int M, int K, int P) {
    // 参数无效直接返回0
    if (N < 2 || K < 1 || M < 1 || M > N || P < 1 || P > N) {
        return 0;
    }
    return walk(N, M, K, P);
}

public static int walk(int N, int cur, int rest, int P) {
    // 没有步数了，当前cur位置就是最后的位置
    if (rest == 0) {
        return cur == P ? 1 : 0;
    }
    // 如果还有步数可以走
    if (cur == 1) { // 当前在1位置，只能向右走
        return walk(N, 2, rest - 1, P);
    }
    if (cur == N) { // 当前在N位置，只能向左走
        return walk(N, N - 1, rest - 1, P);
    }
    // 当前在中间位置，可以向左或向右走
    return walk(N, cur + 1, rest - 1, P) + walk(N, cur - 1, rest - 1, P);
}
```

### 步骤二：分析重复计算（暴力递归的弊端）
画出递归树会发现，`walk(N, 3, 2, P)` 这样的状态会被多次计算。这就是暴力递归效率低下的原因——**存在大量重复计算**。

![](img/2de398bedff4755e1fd2a265f3014bec_36.png)

### 步骤三：记忆化搜索（自顶向下的动态规划/缓存法）
我们注意到，返回值只由可变参数 `cur` 和 `rest` 决定（N和P固定）。因此可以建立一个缓存（二维数组`dp`），`dp[cur][rest]` 存储已经计算过的结果。

![](img/2de398bedff4755e1fd2a265f3014bec_38.png)

![](img/2de398bedff4755e1fd2a265f3014bec_40.png)

![](img/2de398bedff4755e1fd2a265f3014bec_42.png)

```java
public static int ways2(int N, int M, int K, int P) {
    if (N < 2 || K < 1 || M < 1 || M > N || P < 1 || P > N) {
        return 0;
    }
    int[][] dp = new int[N + 1][K + 1]; // dp表，行是位置，列是剩余步数
    // 初始化dp表为-1，表示未计算
    for (int row = 0; row <= N; row++) {
        for (int col = 0; col <= K; col++) {
            dp[row][col] = -1;
        }
    }
    return walk2(N, M, K, P, dp);
}

public static int walk2(int N, int cur, int rest, int P, int[][] dp) {
    if (dp[cur][rest] != -1) { // 之前算过，直接返回缓存值
        return dp[cur][rest];
    }
    // 没算过，开始计算
    if (rest == 0) {
        dp[cur][rest] = cur == P ? 1 : 0;
        return dp[cur][rest];
    }
    if (cur == 1) {
        dp[cur][rest] = walk2(N, 2, rest - 1, P, dp);
        return dp[cur][rest];
    }
    if (cur == N) {
        dp[cur][rest] = walk2(N, N - 1, rest - 1, P, dp);
        return dp[cur][rest];
    }
    dp[cur][rest] = walk2(N, cur + 1, rest - 1, P, dp) + walk2(N, cur - 1, rest - 1, P, dp);
    return dp[cur][rest];
}
```

### 步骤四：经典的动态规划（自底向上的填表法）
我们不再递归，而是直接分析 `dp` 表的依赖关系，从基础状态开始，逐步填满整张表。

![](img/2de398bedff4755e1fd2a265f3014bec_44.png)

1.  **确定dp表含义**：`dp[i][j]` 表示当前在 `i` 位置，还剩 `j` 步，走到 `P` 位置的方法数。
2.  **初始化基础状态**：当剩余步数 `j=0` 时，只有当前位置 `i == P` 时方法数为1，否则为0。即 `dp[P][0] = 1`，`dp[其他][0] = 0`。
3.  **分析状态转移方程**（根据暴力递归逻辑）：
    *   当 `i == 1` 时：`dp[1][j] = dp[2][j-1]`
    *   当 `i == N` 时：`dp[N][j] = dp[N-1][j-1]`
    *   当 `1 < i < N` 时：`dp[i][j] = dp[i-1][j-1] + dp[i+1][j-1]`
4.  **确定填表顺序**：`dp[i][j]` 依赖于 `j-1` 列的数据，所以**按列填充**，从左到右（`j` 从1到K）。

![](img/2de398bedff4755e1fd2a265f3014bec_46.png)

![](img/2de398bedff4755e1fd2a265f3014bec_48.png)

![](img/2de398bedff4755e1fd2a265f3014bec_50.png)

![](img/2de398bedff4755e1fd2a265f3014bec_52.png)

![](img/2de398bedff4755e1fd2a265f3014bec_54.png)

![](img/2de398bedff4755e1fd2a265f3014bec_56.png)

![](img/2de398bedff4755e1fd2a265f3014bec_58.png)

![](img/2de398bedff4755e1fd2a265f3014bec_60.png)

![](img/2de398bedff4755e1fd2a265f3014bec_62.png)

```java
public static int ways3(int N, int M, int K, int P) {
    if (N < 2 || K < 1 || M < 1 || M > N || P < 1 || P > N) {
        return 0;
    }
    int[][] dp = new int[N + 1][K + 1];
    // 初始化第0列
    dp[P][0] = 1;
    // 按列填充
    for (int rest = 1; rest <= K; rest++) {
        // 第1行
        dp[1][rest] = dp[2][rest - 1];
        // 第2行到第N-1行
        for (int cur = 2; cur < N; cur++) {
            dp[cur][rest] = dp[cur - 1][rest - 1] + dp[cur + 1][rest - 1];
        }
        // 第N行
        dp[N][rest] = dp[N - 1][rest - 1];
    }
    return dp[M][K]; // 最终答案：从M出发，剩K步
}
```

![](img/2de398bedff4755e1fd2a265f3014bec_64.png)

![](img/2de398bedff4755e1fd2a265f3014bec_65.png)

![](img/2de398bedff4755e1fd2a265f3014bec_67.png)

![](img/2de398bedff4755e1fd2a265f3014bec_68.png)

---

![](img/2de398bedff4755e1fd2a265f3014bec_70.png)

## 总结
本节课中我们一起学习了：
1.  **分析问题的思路**：从最小样本推导规律，适用于博弈、排列组合等问题。
2.  **N皇后问题的两种解法**：
    *   标准的回溯递归解法。
    *   利用位运算进行常数级优化的高级解法。
3.  **从暴力递归到动态规划的完整路径**：我们以机器人移动问题为例，清晰地展示了四个步骤：
    *   **步骤一**：根据自然智慧写出暴力递归尝试。
    *   **步骤二**：识别暴力递归中存在的**重复计算**。
    *   **步骤三**：引入**缓存（记忆化搜索）**，实现自顶向下的动态规划，消除重复计算。
    *   **步骤四**：分析缓存表的依赖关系，推导**状态转移方程**，实现自底向上的经典动态规划填表法。

![](img/2de398bedff4755e1fd2a265f3014bec_72.png)

**核心方法论**：**任何动态规划都源于一个暴力递归尝试**。先写出一个正确的暴力递归，然后优化，是解决动态规划问题更自然、更可靠的途径。后续课程我们将深入更多经典的尝试模型。