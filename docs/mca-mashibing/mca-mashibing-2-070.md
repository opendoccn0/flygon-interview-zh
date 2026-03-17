# 070：暴力递归到动态规划1

![](img/d8de3567b51fbc39618e28fa9ac7133d_0.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_2.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_3.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_5.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_7.png)

## 概述
在本节课中，我们将学习如何从暴力递归的思路出发，逐步优化到动态规划。我们将通过一系列经典问题，如字符串子序列、全排列、背包问题等，来理解暴力递归的设计方法，并初步了解其与动态规划的关系。理解这些尝试模型是掌握动态规划的关键。

![](img/d8de3567b51fbc39618e28fa9ac7133d_9.png)

## 字符串的子序列与子串

![](img/d8de3567b51fbc39618e28fa9ac7133d_11.png)

上一节我们介绍了课程的整体安排，本节中我们来看看字符串处理中的一个基础概念：子序列与子串的区别。

![](img/d8de3567b51fbc39618e28fa9ac7133d_13.png)

**子串**指的是字符串中**必须连续**的一段字符。例如，字符串 `"abcd"` 的所有子串包括：`"a"`, `"ab"`, `"abc"`, `"abcd"`, `"b"`, `"bc"`, `"bcd"`, `"c"`, `"cd"`, `"d"`。枚举所有子串通常使用两层循环即可完成。

![](img/d8de3567b51fbc39618e28fa9ac7133d_15.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_17.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_19.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_21.png)

**子序列**则比子串更自由。它指的是从原始字符串中**从左到右**依次取出字符，但**可以不连续**，同时**必须保持原有的相对顺序**。例如，`"abc"` 是 `"abcd"` 的子序列，但 `"ba"` 不是。生成所有子序列的经典方法是：对于字符串中的每一个字符，我们都有“要”和“不要”两种选择，将所有选择路径展开，即可得到所有子序列。

![](img/d8de3567b51fbc39618e28fa9ac7133d_23.png)

以下是枚举所有子串的代码示例：
```java
// 枚举字符串 s 的所有子串
for (int i = 0; i < s.length(); i++) {
    for (int j = i; j < s.length(); j++) {
        System.out.println(s.substring(i, j + 1));
    }
}
```

![](img/d8de3567b51fbc39618e28fa9ac7133d_25.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_27.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_29.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_31.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_33.png)

## 打印字符串的全部子序列

![](img/d8de3567b51fbc39618e28fa9ac7133d_35.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_37.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_39.png)

理解了子序列的概念后，我们来看看如何用递归（尝试）的方法生成一个字符串的所有子序列。

![](img/d8de3567b51fbc39618e28fa9ac7133d_41.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_43.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_45.png)

递归的核心思想是：我们有一个固定的原始字符串，一个指针 `index` 表示当前处理到的字符位置，一个 `path` 记录沿途做出的选择（即当前已形成的子序列），一个 `answer` 列表用于收集所有完整的子序列。

递归函数 `process1` 的含义是：在 `index` 位置，我们需要决定是否将当前字符加入到 `path` 中，然后递归地处理下一个位置。
*   如果 `index` 到达了字符串末尾，说明一条路径已经走完，将 `path` 加入 `answer`。
*   否则，我们有两种选择：
    1.  不选择当前字符 (`index` 位置的字符)，直接递归处理 `index+1`。
    2.  选择当前字符，将其加入 `path`，然后递归处理 `index+1`。递归返回后需要恢复现场（将加入的字符移除），以便尝试其他分支。

以下是递归函数的代码框架：
```java
public static void process1(char[] str, int index, String path, List<String> ans) {
    if (index == str.length) {
        ans.add(path);
        return;
    }
    // 不要当前字符的分支
    process1(str, index + 1, path, ans);
    // 要当前字符的分支
    process1(str, index + 1, path + str[index], ans);
}
```
主函数负责初始化参数并调用递归函数。

![](img/d8de3567b51fbc39618e28fa9ac7133d_47.png)

## 打印字符串的全部排列

![](img/d8de3567b51fbc39618e28fa9ac7133d_49.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_51.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_53.png)

上一节我们学习了如何生成子序列，本节我们来看另一个经典问题：生成字符串的所有排列（全排列）。我们将介绍一种更优雅、空间效率更高的实现方式。

![](img/d8de3567b51fbc39618e28fa9ac7133d_55.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_57.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_59.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_61.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_63.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_65.png)

我们希望在原地修改字符数组来完成全排列，而不是每次都创建新的数据结构。思路如下：
1.  递归函数 `process2` 的含义是：`i` 位置及其之后的所有字符，都有机会来到 `i` 位置。
2.  如果 `i` 到达了末尾，说明当前数组构成了一种排列，将其加入结果列表。
3.  否则，我们让 `j` 从 `i` 开始遍历到末尾。对于每个 `j`，我们将 `str[i]` 与 `str[j]` 交换（这相当于让 `str[j]` 这个字符来到 `i` 位置），然后递归处理 `i+1` 位置。
4.  递归调用返回后，必须将 `str[i]` 和 `str[j]` 交换回来，即“恢复现场”，以保证其他分支能正确执行。

![](img/d8de3567b51fbc39618e28fa9ac7133d_67.png)

以下是核心递归代码：
```java
public static void process2(char[] str, int i, List<String> res) {
    if (i == str.length) {
        res.add(String.valueOf(str));
        return;
    }
    for (int j = i; j < str.length; j++) {
        swap(str, i, j); // 让 j 位置的字符来到 i 位置
        process2(str, i + 1, res); // 处理 i+1 及其之后的位置
        swap(str, i, j); // 恢复现场
    }
}
```

## 分支限界：避免重复排列

![](img/d8de3567b51fbc39618e28fa9ac7133d_69.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_71.png)

当字符串中包含重复字符时，上述方法会产生大量重复的排列。一种解决办法是生成所有排列后用集合（`HashSet`）去重，但这属于“先污染后治理”。

![](img/d8de3567b51fbc39618e28fa9ac7133d_73.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_75.png)

更优的方法是使用**分支限界**，在递归展开的源头就杀死必然会导致重复的支路。具体做法是：在每一层递归中，我们使用一个布尔数组（或哈希表）`visited` 来记录**当前层**已经尝试过哪些字符。当尝试让 `str[j]` 来到 `i` 位置时，如果 `str[j]` 这个字符在当前层已经被尝试过了，我们就直接跳过这个 `j`，不再展开后续递归。

![](img/d8de3567b51fbc39618e28fa9ac7133d_77.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_79.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_81.png)

以下是加入了分支限界机制的代码：
```java
public static void process3(char[] str, int i, List<String> res) {
    if (i == str.length) {
        res.add(String.valueOf(str));
        return;
    }
    boolean[] visited = new boolean[26]; // 假设只有小写字母
    for (int j = i; j < str.length; j++) {
        if (!visited[str[j] - 'a']) { // 只有当前层未尝试过的字符才展开
            visited[str[j] - 'a'] = true;
            swap(str, i, j);
            process3(str, i + 1, res);
            swap(str, i, j);
        }
    }
}
```
这种方法比生成所有结果后再过滤要高效得多。

![](img/d8de3567b51fbc39618e28fa9ac7133d_83.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_85.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_87.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_89.png)

## 数字字符串转字母字符串

![](img/d8de3567b51fbc39618e28fa9ac7133d_91.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_93.png)

这是一个经典的Facebook面试题。规定`‘1’`对应`‘A’`，`‘2’`对应`‘B’`，……，`‘26’`对应`‘Z’`。给定一个只由数字组成的字符串，返回有多少种转化结果。

![](img/d8de3567b51fbc39618e28fa9ac7133d_95.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_97.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_99.png)

这属于**从左往右的尝试模型**。我们定义递归函数 `process4`，含义是：`str` 中从 `i` 位置开始到末尾的数字，有多少种转化方式。
*   **基准情况**：如果 `i` 到达末尾，意味着找到了一种有效的转化（或者说空字符串有一种转化方式），返回 `1`。
*   如果 `i` 位置的字符是 `‘0’`，说明之前的决定导致了无效状态（因为 `‘0’` 不能单独转化，也不能作为十位数的一部分，除非是 `‘10’`或`‘20’`），返回 `0`。
*   否则，我们有两种可能的转化方式：
    1.  `i` 位置的数字单独转化。这总是可行的（除非是`‘0’`，但上面已排除）。
    2.  `i` 和 `i+1` 位置的数字组合成一个两位数进行转化。这需要满足 `i+1` 不越界，且组合成的数字在 `10` 到 `26` 之间。
*   递归函数返回这两种方式的可能性之和。

![](img/d8de3567b51fbc39618e28fa9ac7133d_101.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_103.png)

以下是递归代码：
```java
public static int process4(char[] str, int i) {
    if (i == str.length) {
        return 1;
    }
    if (str[i] == '0') {
        return 0;
    }
    int ways = process4(str, i + 1); // i位置单独转化
    if (i + 1 < str.length && (str[i] - '0') * 10 + (str[i+1] - '0') < 27) {
        ways += process4(str, i + 2); // i和i+1位置组合转化
    }
    return ways;
}
```

![](img/d8de3567b51fbc39618e28fa9ac7133d_105.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_107.png)

## 背包问题

背包问题是动态规划的入门经典。问题描述：给定两个等长数组 `weights` 和 `values`，分别代表货物的重量和价值。再给定一个整数 `bag` 代表背包容量。每个货物只能选一次，在不超过背包容量的前提下，返回能装下的最大价值。

这同样属于**从左往右的尝试模型**。我们定义递归函数 `process5`，含义是：从 `index` 号货物开始往后自由选择，当前背包剩余容量为 `rest`，返回能获得的最大价值。
*   **基准情况1**：如果剩余容量 `rest < 0`，说明之前的选择无效，返回 `-1` 作为无效标记（或者返回 `0` 并在一开始判断，这里采用返回 `-1` 的方式）。
*   **基准情况2**：如果 `index` 到达数组末尾，无货可选，返回价值 `0`。
*   对于当前 `index` 号货物，我们有两种选择：
    1.  不要当前货物：价值 `p1` 直接等于后续过程（`index+1`, `rest`）的结果。
    2.  要当前货物：先计算后续过程（`index+1`, `rest - weights[index]`）的结果 `next`。如果 `next` 不是无效标记（`-1`），则总价值 `p2 = values[index] + next`；否则 `p2` 保持为无效标记 `-1`。
*   从 `p1` 和 `p2` 中返回最大值（需要处理 `-1` 的情况）。

以下是递归代码：
```java
public static int process5(int[] w, int[] v, int index, int rest) {
    if (rest < 0) {
        return -1;
    }
    if (index == w.length) {
        return 0;
    }
    int p1 = process5(w, v, index + 1, rest); // 不要index货物
    int p2 = -1;
    int next = process5(w, v, index + 1, rest - w[index]); // 要index货物
    if (next != -1) {
        p2 = v[index] + next;
    }
    return Math.max(p1, p2);
}
```
主函数调用 `process5(w, v, 0, bag)`。

![](img/d8de3567b51fbc39618e28fa9ac7133d_109.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_111.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_113.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_115.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_117.png)

## 范围上的尝试模型：纸牌博弈问题

![](img/d8de3567b51fbc39618e28fa9ac7133d_119.png)

本节我们介绍另一种尝试模型：**范围上的尝试模型**。问题描述：给定一个整型数组 `arr`，代表一排纸牌。玩家A和B都绝顶聪明，每次只能从最左或最右拿走一张牌。两人轮流拿，A先手。请返回最后获胜者的分数。

我们定义两个递归函数：
*   `first(arr, L, R)`：在 `arr[L..R]` 这个范围上先手拿，能获得的最大分数。
*   `second(arr, L, R)`：在 `arr[L..R]` 这个范围上后手拿，能获得的最大分数。

![](img/d8de3567b51fbc39618e28fa9ac7133d_121.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_123.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_125.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_126.png)

**先手函数 `first` 的逻辑**：
1.  如果 `L == R`，只剩一张牌，先手拿走，返回 `arr[L]`。
2.  否则，有两种选择：
    *   拿走左边的牌 `arr[L]`，然后在该范围上变为后手：`arr[L] + second(arr, L+1, R)`。
    *   拿走右边的牌 `arr[R]`，然后在该范围上变为后手：`arr[R] + second(arr, L, R-1)`。
3.  返回两种选择中的最大值。

![](img/d8de3567b51fbc39618e28fa9ac7133d_128.png)

**后手函数 `second` 的逻辑**：
1.  如果 `L == R`，只剩一张牌，但后手拿不到，返回 `0`。
2.  否则，作为后手，你的对手（先手）会给你留下一个局面。对手要么拿走 `arr[L]`，要么拿走 `arr[R]`。
    *   如果对手拿走 `arr[L]`，你接下来在 `arr[L+1..R]` 上先手，能拿到 `first(arr, L+1, R)`。
    *   如果对手拿走 `arr[R]`，你接下来在 `arr[L..R-1]` 上先手，能拿到 `first(arr, L, R-1)`。
3.  对手绝顶聪明，会**让你得到的分数最小化**，所以返回这两种情况下的最小值。

![](img/d8de3567b51fbc39618e28fa9ac7133d_130.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_132.png)

最终，A的分数是 `first(arr, 0, N-1)`，B的分数是 `second(arr, 0, N-1)`。获胜者的分数是两者中的最大值。

以下是递归代码：
```java
public static int first(int[] arr, int L, int R) {
    if (L == R) {
        return arr[L];
    }
    return Math.max(arr[L] + second(arr, L + 1, R),
                    arr[R] + second(arr, L, R - 1));
}

![](img/d8de3567b51fbc39618e28fa9ac7133d_134.png)

![](img/d8de3567b51fbc39618e28fa9ac7133d_136.png)

public static int second(int[] arr, int L, int R) {
    if (L == R) {
        return 0;
    }
    return Math.min(first(arr, L + 1, R),
                    first(arr, L, R - 1));
}
// 主函数调用
public static int win(int[] arr) {
    if (arr == null || arr.length == 0) {
        return 0;
    }
    return Math.max(first(arr, 0, arr.length - 1),
                    second(arr, 0, arr.length - 1));
}
```

![](img/d8de3567b51fbc39618e28fa9ac7133d_138.png)

## 总结
本节课中我们一起学习了暴力递归的几种经典尝试模型。
1.  **从左往右的尝试模型**：适用于子序列、数字转字母、背包等问题。特点是按顺序处理每个位置，决定“要”或“不要”。
2.  **范围上的尝试模型**：适用于纸牌博弈等问题。特点是在一个范围 `[L, R]` 上进行尝试，决策往往与范围的边界有关。
我们还学习了**分支限界**技巧，用于在递归过程中提前剪枝，避免无效或重复的计算。理解并设计出正确的暴力递归尝试，是将其优化为动态规划的第一步。在接下来的课程中，我们将重点学习如何将这些存在重复计算的递归过程，通过记忆化搜索或严格的动态规划表进行优化。