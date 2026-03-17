# 067：KMP算法及其扩展应用与BFPRT算法 🧠

![](img/531792cc9c1c55f0eb78a3e6140247be_0.png)

![](img/531792cc9c1c55f0eb78a3e6140247be_2.png)

![](img/531792cc9c1c55f0eb78a3e6140247be_4.png)

![](img/531792cc9c1c55f0eb78a3e6140247be_6.png)

![](img/531792cc9c1c55f0eb78a3e6140247be_8.png)

在本节课中，我们将学习KMP算法的两个经典应用场景，并深入探讨一个用于在无序数组中寻找第K小元素的强大算法——BFPRT算法。我们将从简单的暴力解法入手，逐步优化，最终理解这些高效算法的核心思想与实现。

---

## 1. KMP算法应用一：判断旋转词 🔄

![](img/531792cc9c1c55f0eb78a3e6140247be_10.png)

上一节我们介绍了KMP算法的原理，本节中我们来看看它的第一个应用：判断两个字符串是否互为旋转词。

![](img/531792cc9c1c55f0eb78a3e6140247be_12.png)

**问题定义**：给定两个字符串 `str1` 和 `str2`，判断 `str2` 是否是 `str1` 的一个旋转词。旋转词是指将字符串的左侧任意长度部分整体移动到右侧后形成的新字符串。例如，`"123456"` 的旋转词包括 `"234561"`、`"345612"` 等。

![](img/531792cc9c1c55f0eb78a3e6140247be_14.png)

### 暴力解法
最直观的方法是生成 `str1` 的所有旋转词，然后逐一与 `str2` 比较。生成所有旋转词需要 O(N) 时间，比较每个旋转词需要 O(N) 时间，总时间复杂度为 O(N²)。

![](img/531792cc9c1c55f0eb78a3e6140247be_16.png)

### 高效解法（KMP）
我们可以利用一个巧妙的性质：**如果 `str2` 是 `str1` 的旋转词，那么 `str2` 一定是 `str1 + str1` 这个新字符串的子串**。

**证明**：
将 `str1` 复制一份拼接起来，得到 `str1str1`。这个新字符串包含了 `str1` 所有可能的旋转词作为其长度为 N 的子串。因此，只需检查 `str2` 是否是 `str1str1` 的子串即可。

![](img/531792cc9c1c55f0eb78a3e6140247be_18.png)

![](img/531792cc9c1c55f0eb78a3e6140247be_20.png)

**算法步骤**：
1.  如果 `str1` 和 `str2` 长度不等，直接返回 `false`。
2.  生成新字符串 `str = str1 + str1`。
3.  使用 **KMP算法** 判断 `str2` 是否是 `str` 的子串。若是，则返回 `true`；否则返回 `false`。

**时间复杂度**：拼接字符串 O(N)，KMP匹配 O(N)，总时间复杂度为 **O(N)**。

![](img/531792cc9c1c55f0eb78a3e6140247be_22.png)

**代码示意**：
```java
public boolean isRotation(String str1, String str2) {
    if (str1 == null || str2 == null || str1.length() != str2.length()) {
        return false;
    }
    String doubleStr1 = str1 + str1;
    // 使用KMP算法判断str2是否为doubleStr1的子串
    return getIndexOf(doubleStr1, str2) != -1;
}
```

![](img/531792cc9c1c55f0eb78a3e6140247be_24.png)

![](img/531792cc9c1c55f0eb78a3e6140247be_26.png)

![](img/531792cc9c1c55f0eb78a3e6140247be_28.png)

---

![](img/531792cc9c1c55f0eb78a3e6140247be_30.png)

![](img/531792cc9c1c55f0eb78a3e6140247be_32.png)

![](img/531792cc9c1c55f0eb78a3e6140247be_33.png)

## 2. KMP算法应用二：判断子树结构 🌳

![](img/531792cc9c1c55f0eb78a3e6140247be_35.png)

本节我们来看KMP算法的另一个应用：判断一棵二叉树（T2）是否是另一棵二叉树（T1）的子树。

![](img/531792cc9c1c55f0eb78a3e6140247be_37.png)

![](img/531792cc9c1c55f0eb78a3e6140247be_39.png)

**问题定义**：给定两棵二叉树的头节点 `t1` 和 `t2`，判断以 `t2` 为头的树，其**完整的结构**是否是以 `t1` 为头的树中某棵**子树**的完全匹配。

![](img/531792cc9c1c55f0eb78a3e6140247be_41.png)

### 暴力解法
我们可以定义一个递归函数，遍历 `t1` 中的每个节点，并以该节点为根，判断其下的子树是否与 `t2` 完全一致。

![](img/531792cc9c1c55f0eb78a3e6140247be_43.png)

**暴力解法代码框架**：
```java
// 主函数：判断t2是否是t1的子树
public boolean isSubtree(Node t1, Node t2) {
    if (t2 == null) return true; // 空树是任何树的子树
    if (t1 == null) return false; // t1为空则不可能包含非空子树
    // 检查以t1为根的树是否完全等于t2
    if (isSameTree(t1, t2)) return true;
    // 否则，递归检查t1的左子树或右子树是否包含t2
    return isSubtree(t1.left, t2) || isSubtree(t1.right, t2);
}

![](img/531792cc9c1c55f0eb78a3e6140247be_45.png)

// 辅助函数：判断两棵树是否完全相同
public boolean isSameTree(Node a, Node b) {
    if (a == null && b == null) return true;
    if (a == null || b == null) return false;
    if (a.value != b.value) return false;
    return isSameTree(a.left, b.left) && isSameTree(a.right, b.right);
}
```
**时间复杂度**：对于 `t1` 的每个节点（N个），最坏情况下都需要与 `t2`（M个节点）进行完全匹配比较，因此时间复杂度为 **O(N * M)**。

![](img/531792cc9c1c55f0eb78a3e6140247be_47.png)

### 高效解法（序列化 + KMP）
我们可以将树结构序列化为字符串（数组），从而将树匹配问题转化为字符串匹配问题。

**算法步骤**：
1.  分别以**先序遍历**的方式序列化 `t1` 和 `t2`。**关键**：序列化时必须用特殊值（如 `null`）标记空节点，以保证序列化结果能唯一代表树的结构。
2.  将序列化结果（通常是字符串列表）视为一个“字符串”，其中每个节点的值（或空标记）被视为一个“字符”。
3.  使用 **KMP算法** 判断序列化后的 `t2` 是否是序列化后的 `t1` 的“子串”。如果是，则 `t2` 是 `t1` 的子树。

![](img/531792cc9c1c55f0eb78a3e6140247be_49.png)

**为什么有效**？因为包含空节点的先序序列化可以唯一确定一棵二叉树的结构。如果 `t2` 的序列化结果是 `t1` 序列化结果的子串，就意味着 `t1` 中包含一个连续的子结构与 `t2` 完全一致。

**时间复杂度**：序列化两棵树 O(N+M)，KMP匹配 O(N+M)，总时间复杂度为 **O(N+M)**。

**代码示意（核心思想）**：
```java
public boolean isSubtreeKMP(Node t1, Node t2) {
    // 序列化两棵树，得到字符串列表
    List<String> s1 = preorderSerialize(t1);
    List<String> s2 = preorderSerialize(t2);
    // 使用KMP算法判断s2是否是s1的“子串”
    return kmpForList(s1, s2) != -1;
}
// KMP算法需要适配为比较字符串列表而非单个字符
```

![](img/531792cc9c1c55f0eb78a3e6140247be_51.png)

---

## 3. BFPRT算法：无序数组中找第K小的数 🎯

前面我们解决了字符串和树的匹配问题，现在来看一个经典的数组查询问题：如何在无序数组中找到第K小（或第K大）的数。BFPRT算法（又称“中位数的中位数”算法）可以在 **最坏情况下 O(N)** 的时间复杂度内解决此问题。

![](img/531792cc9c1c55f0eb78a3e6140247be_53.png)

### 问题与经典解法
**问题**：给定一个无序数组 `arr`，返回其中第K小的数（K从1开始）。

![](img/531792cc9c1c55f0eb78a3e6140247be_55.png)

**经典解法（基于快排Partition的随机选择）**：
1.  在 `arr[l..r]` 范围内随机选择一个数 `pivot`。
2.  进行荷兰国旗问题分区，将数组分为 `<pivot`、`=pivot`、`>pivot` 三部分。
3.  如果第K小的数落在 `=pivot` 区间，直接返回 `pivot`。
4.  否则，根据K落在左侧或右侧，只对那一侧进行递归。

![](img/531792cc9c1c55f0eb78a3e6140247be_57.png)

**时间复杂度分析**：
*   这是一个概率算法。如果每次 `pivot` 都选在中间，递归规模每次减半，时间复杂度为 O(N)。
*   最坏情况下，`pivot` 每次都选到边缘，递归规模每次只减1，时间复杂度退化为 O(N²)。
*   但通过概率累加证明，该算法的**长期期望时间复杂度是 O(N)**。在笔试中，使用此方法完全足够。

![](img/531792cc9c1c55f0eb78a3e6140247be_59.png)

### BFPRT算法：确定性O(N)解法
BFPRT算法的流程与上述随机选择法**完全一致**，唯一的区别在于如何选择那个用于分区的 `pivot` 值。它通过一个精妙的流程，确保每次选出的 `pivot` 都能淘汰掉一定比例的数据，从而严格保证最坏情况下的时间复杂度为 O(N)。

**BFPRT算法选取pivot的步骤**：
假设要在数组 `arr[l..r]` 上操作。
1.  **分组**：将 `arr[l..r]` 每5个元素分为一组，最后不足5个的自成一组。
2.  **组内排序**：对每个小组内的元素进行排序（因为最多5个元素，排序代价为O(1)）。
3.  **取中位数**：取出每个小组排序后的**中位数**，组成一个新的数组 `medianArr`。
4.  **递归求中位数**：在这个由中位数组成的 `medianArr` 中，**递归调用BFPRT算法本身**，求出其中位数 `pivot`。这个 `pivot` 就是我们最终选定的划分值。

![](img/531792cc9c1c55f0eb78a3e6140247be_61.png)

**为什么这样选出的pivot好？**
*   设原数组长度为 N。
*   `medianArr` 的长度约为 N/5。
*   我们选出的 `pivot` 是 `medianArr` 的中位数，那么在 `medianArr` 中，至少有一半（约 N/10）的数大于等于 `pivot`。
*   每个在 `medianArr` 中大于等于 `pivot` 的数，在其原小组（5个数）中，又至少带来2个大于等于 `pivot` 的数。
*   因此，在整个原数组 `arr` 中，**至少有 3N/10 个数是大于等于 `pivot` 的**。
*   同理，**也至少有 3N/10 个数是小于等于 `pivot` 的**。
*   这意味着，无论下一次递归进入左侧（`<pivot`）还是右侧（`>pivot`）区域，其数据规模**最多为 7N/10**。

![](img/531792cc9c1c55f0eb78a3e6140247be_63.png)

**时间复杂度推导**：
设 T(N) 为BFPRT算法处理N个数据的时间。
*   分组和组内排序：O(N)。
*   递归求 `medianArr` 的中位数：T(N/5)。
*   根据选出的 `pivot` 进行分区：O(N)。
*   后续递归：T(7N/10)（最坏情况）。
得到递归式：**T(N) = T(N/5) + T(7N/10) + O(N)**。
根据主定理或递归树法，可以证明 T(N) = O(N)。

![](img/531792cc9c1c55f0eb78a3e6140247be_65.png)

**BFPRT算法代码框架**：
```java
// 在arr[l..r]范围上，找到如果排序的话，位于index位置的数返回
public int bfprt(int[] arr, int l, int r, int index) {
    if (l == r) return arr[l]; // base case
    // 1. 精挑细选一个pivot
    int pivot = medianOfMedians(arr, l, r);
    // 2. 根据pivot做荷兰国旗分区，返回等于区的左右边界
    int[] range = partition(arr, l, r, pivot);
    // 3. 判断index是否在等于区内
    if (index >= range[0] && index <= range[1]) {
        return arr[index]; // 命中，直接返回
    } else if (index < range[0]) {
        return bfprt(arr, l, range[0] - 1, index); // 递归左侧
    } else {
        return bfprt(arr, range[1] + 1, r, index); // 递归右侧
    }
}

// 精挑细选pivot的方法
private int medianOfMedians(int[] arr, int l, int r) {
    int size = r - l + 1;
    int offset = size % 5 == 0 ? 0 : 1;
    int[] mArr = new int[size / 5 + offset]; // 中位数数组
    for (int team = 0; team < mArr.length; team++) {
        int teamFirst = l + team * 5;
        // 获取当前小组[teamFirst, teamFirst+4]的中位数，填入mArr
        mArr[team] = getMedian(arr, teamFirst, Math.min(r, teamFirst + 4));
    }
    // 在中位数数组mArr中，递归调用bfprt找到其中位数
    return bfprt(mArr, 0, mArr.length - 1, mArr.length / 2);
}
```

**应用场景**：
*   **笔试/日常**：使用基于随机选择的 Partition 方法即可，期望 O(N)，代码简单。
*   **面试**：在阐述完经典方法后，可以引出BFPRT算法，展示你对算法深度的理解，极具“装逼”效果。

---

## 总结 📝

![](img/531792cc9c1c55f0eb78a3e6140247be_67.png)

![](img/531792cc9c1c55f0eb78a3e6140247be_69.png)

本节课中我们一起学习了：
1.  **KMP算法的两个扩展应用**：
    *   **判断旋转词**：通过将字符串拼接后使用KMP判断子串，将O(N²)的暴力解优化到O(N)。
    *   **判断子树结构**：通过树的序列化（包含空节点）将树匹配问题转化为字符串匹配问题，再使用KMP算法，将O(N*M)的暴力解优化到O(N+M)。
2.  **BFPRT算法**：用于在无序数组中寻找第K小（大）元素的确定性算法。它通过“中位数的中位数”法精心挑选划分基准，确保了最坏情况下的时间复杂度为 **O(N)**。我们分析了其原理、时间复杂度的推导，并给出了代码框架。

![](img/531792cc9c1c55f0eb78a3e6140247be_71.png)

理解这些算法，不仅能够解决特定的问题，更能深刻体会“通过精心设计流程来保证性能”的算法设计思想。在面试中，灵活运用这些知识将为你大大加分。