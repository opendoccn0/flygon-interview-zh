# 074：二叉树的递归套路 🧠

![](img/fe45adbd0ff6f906302ef9b4ad03063c_0.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_2.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_4.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_6.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_8.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_10.png)

在本节课中，我们将学习一种解决二叉树问题的强大通用方法——**二叉树的递归套路**。这个方法本质上是在树上进行动态规划，可以解决面试中超过95%的二叉树问题。我们将通过几个经典例题，从易到难，逐步掌握这个套路的精髓和应用。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_12.png)

---

![](img/fe45adbd0ff6f906302ef9b4ad03063c_14.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_16.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_18.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_19.png)

## 1️⃣：打印二叉树 🌳

![](img/fe45adbd0ff6f906302ef9b4ad03063c_21.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_23.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_25.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_27.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_29.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_30.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_32.png)

上一节我们介绍了二叉树的基础知识，本节中我们来看看如何设计一个函数来直观地打印整棵二叉树。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_34.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_36.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_38.png)

一种常见的思路是将树顺时针旋转90度后打印。这样，每一行只输出一个节点值，节点前的空格数量与其在树中的深度成正比，从而实现对树形结构的清晰展示。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_40.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_42.png)

以下是实现这种打印方式的关键步骤：

![](img/fe45adbd0ff6f906302ef9b4ad03063c_44.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_45.png)

1.  **递归顺序**：采用“先右子树 -> 当前节点 -> 左子树”的顺序进行递归遍历。这恰好对应了旋转90度后，从上到下的打印顺序。
2.  **节点身份**：每个节点在打印时，需要知道它与父节点的关系（是左孩子、右孩子还是根节点），我们用 `H`（头）、`v`（下箭头，表示是父节点的左孩子）和 `^`（上箭头，表示是父节点的右孩子）来表示。
3.  **对齐处理**：为了确保不同长度的节点值也能对齐，我们规定每个值在输出时都占用固定的宽度（例如17个字符）。通过计算左右需要填充的空格数，并加上表示父子关系的箭头符号，最终完成格式化输出。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_47.png)

核心的递归打印函数如下（以Java为例，假设节点值已处理为固定长度字符串 `val`）：

![](img/fe45adbd0ff6f906302ef9b4ad03063c_49.png)

```java
public static void printInOrder(Node node, int height, String to, int len) {
    if (node == null) {
        return;
    }
    // 递归打印右子树
    printInOrder(node.right, height + 1, "v", len);
    // 打印当前节点
    String val = to + node.val + to; // 加上身份标识
    int lenM = val.length();
    int lenL = (len - lenM) / 2; // 左侧空格数
    int lenR = len - lenM - lenL; // 右侧空格数
    val = getSpace(lenL) + val + getSpace(lenR);
    System.out.println(getSpace(height * len) + val); // 根据高度补足行首空格
    // 递归打印左子树
    printInOrder(node.left, height + 1, "^", len);
}
// 生成指定数量空格的辅助函数
public static String getSpace(int num) { /* ... */ }
```

![](img/fe45adbd0ff6f906302ef9b4ad03063c_51.png)

**总结**：本节我们学习了如何通过巧妙的递归和格式化输出来直观地打印二叉树。虽然打印方式可以多种多样，但核心在于理解二叉树的遍历顺序和结构表示。

---

## 2️⃣：寻找二叉树节点的后继节点 🔄

在上一节我们掌握了树的遍历，本节我们来探讨一个具体问题：如何高效地找到二叉树中某个节点在中序遍历序列中的后继节点。

**后继节点**定义为：在一棵二叉树的中序遍历序列中，节点 `x` 的下一个节点。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_53.png)

最直观的解法是从 `x` 出发找到整棵树的根节点，然后进行一次中序遍历，在序列中查找 `x` 的下一个节点。该方法时间复杂度为 O(N)。但利用节点包含**父节点指针**的特性，我们可以实现更优的 O(K) 解法（K为实际距离）。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_55.png)

寻找后继节点的逻辑分为两种情况：

![](img/fe45adbd0ff6f906302ef9b4ad03063c_57.png)

1.  **节点 `x` 有右子树**：那么它的后继节点一定是其**右子树上的最左节点**。
2.  **节点 `x` 无右子树**：这时需要向上查找。沿着父指针向上移动，直到找到某个节点，该节点是其父节点的**左孩子**。那么这个**父节点**就是 `x` 的后继节点。如果一直找不到这样的节点（即走到了根节点的父节点 `null`），说明 `x` 是整棵树最右的节点，其后继为 `null`。

寻找后继节点的核心代码如下：

![](img/fe45adbd0ff6f906302ef9b4ad03063c_59.png)

```java
public Node getSuccessorNode(Node node) {
    if (node == null) {
        return null;
    }
    // 情况1：有右子树，找右子树的最左节点
    if (node.right != null) {
        return getLeftMost(node.right);
    }
    // 情况2：无右子树，向上查找
    Node parent = node.parent;
    while (parent != null && parent.left != node) { // 当前节点是其父节点的右孩子
        node = parent;
        parent = node.parent;
    }
    return parent; // 返回找到的父节点，或null
}
// 辅助函数：找到以node为根的树的最左节点
public Node getLeftMost(Node node) { /* ... */ }
```

![](img/fe45adbd0ff6f906302ef9b4ad03063c_61.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_63.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_65.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_67.png)

**总结**：本节我们学习了在含有父指针的二叉树中，如何高效地查找任意节点的中序后继。其核心在于对树结构的理解：有右子树时，后继在右子树中；无右子树时，后继在某个将其作为左子树最右节点的祖先那里。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_69.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_71.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_73.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_74.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_76.png)

---

![](img/fe45adbd0ff6f906302ef9b4ad03063c_78.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_80.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_82.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_84.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_85.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_87.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_88.png)

## 3️⃣：折纸问题 📄

![](img/fe45adbd0ff6f906302ef9b4ad03063c_90.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_92.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_94.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_96.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_98.png)

上一节我们处理了树中的节点关系，本节我们来看一个将实际问题转化为二叉树遍历的经典例子——折纸问题。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_100.png)

问题描述：将一张纸条从下向上对折 `N` 次，展开后会产生折痕。打印所有折痕的方向（凹 `down` 或凸 `up`），顺序为**从上到下**。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_102.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_104.png)

通过动手实验可以发现规律：第一次对折产生一条 `down` 折痕。此后每次对折，都会在**上一次产生的每条折痕的上下方**分别生成新的折痕，且**上方恒为 `down`，下方恒为 `up`**。

这恰好构成了一棵满二叉树：
*   根节点为第一次对折产生的 `down`。
*   每个节点的左孩子都为 `down`，右孩子都为 `up`。
*   对这棵树进行**中序遍历**，得到的结果就是从上到下所有折痕的顺序。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_106.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_108.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_110.png)

我们无需真正构建这棵树，可以用递归来模拟这个过程：

```java
public static void printAllFolds(int N) {
    printProcess(1, N, true); // 从第一层开始，头节点是凹(down=true)
}
// 递归过程：i-当前层数，N-总层数，down-当前折痕是否为凹
public static void printProcess(int i, int N, boolean down) {
    if (i > N) { // 基础条件：超过总层数
        return;
    }
    // 中序遍历：左(凹)、中(打印当前)、右(凸)
    printProcess(i + 1, N, true);  // 左子树永远是凹
    System.out.print(down ? "down " : "up ");
    printProcess(i + 1, N, false); // 右子树永远是凸
}
```

**总结**：本节我们通过折纸问题，展示了如何将现实中的规律抽象成二叉树模型，并利用递归巧妙地解决问题。这体现了算法思维中“建模”的重要性，也巩固了我们对二叉树遍历的理解。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_112.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_113.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_115.png)

---

![](img/fe45adbd0ff6f906302ef9b4ad03063c_117.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_119.png)

## 4️⃣：二叉树的递归套路（上）—— 平衡二叉树与最大距离 ⚖️➡️📏

从本节开始，我们将深入本节课的核心——**二叉树的递归套路**。这是一个解决树形DP（动态规划）问题的通用框架。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_121.png)

**套路核心步骤**：
1.  **假设信息可获取**：假设对于以节点 `X` 为头的树，我可以从左子树和右子树获取**任何信息**。
2.  **列出可能性**：在上一假设下，讨论要得到 `X` 的答案，有哪几种可能性（常见分类：答案是否与 `X` 本身有关）。
3.  **确定所需信息**：根据列出的可能性，反推到底需要从左、右子树获取哪些具体信息。将左右子树所需信息求**全集**，定义为结构体 `Info`。
4.  **递归实现**：设计递归函数，返回 `Info`。处理基础情况（如节点为空），然后获取左右子树的 `Info`，最后整合这些信息，加工出 `X` 的 `Info` 并返回。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_123.png)

### 例题1：判断平衡二叉树

![](img/fe45adbd0ff6f906302ef9b4ad03063c_125.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_127.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_129.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_131.png)

**问题**：给定头节点，判断整棵树是否为平衡二叉树（任意子树左右高度差不超过1）。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_133.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_135.png)

**应用套路**：
1.  假设从左、右子树可获得任何信息。
2.  以 `X` 为头的树是平衡树的条件：
    *   左子树是平衡的。
    *   右子树是平衡的。
    *   `|左子树高度 - 右子树高度| <= 1`。
3.  需要从左、右子树获取的信息：`是否平衡` 和 `高度`。两者信息类型一致，`Info` 包含 `isBalanced` 和 `height`。
4.  递归实现：

![](img/fe45adbd0ff6f906302ef9b4ad03063c_137.png)

```java
class Info {
    boolean isBalanced;
    int height;
    // 构造函数...
}
public Info process(Node x) {
    if (x == null) {
        return new Info(true, 0); // 空树平衡，高度为0
    }
    Info leftInfo = process(x.left);
    Info rightInfo = process(x.right);
    // 整合信息
    int height = Math.max(leftInfo.height, rightInfo.height) + 1;
    boolean isBalanced = leftInfo.isBalanced && rightInfo.isBalanced
            && Math.abs(leftInfo.height - rightInfo.height) <= 1;
    return new Info(isBalanced, height);
}
// 主函数调用 process(head).isBalanced 即可
```

### 例题2：求二叉树的最大距离

![](img/fe45adbd0ff6f906302ef9b4ad03063c_139.png)

**问题**：二叉树中，两个节点的距离是连接它们的最短路径上的节点数。求整棵树的最大距离。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_141.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_142.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_144.png)

**应用套路**：
1.  假设从左、右子树可获得任何信息。
2.  以 `X` 为头的树的最大距离 `maxDistance` 有两种可能性：
    *   **与X无关**：最大距离完全在左子树或右子树中。即 `max(左子树.maxDistance, 右子树.maxDistance)`。
    *   **与X有关**：最大距离路径经过X。即 `左子树.height + 右子树.height + 1`。
3.  需要从左、右子树获取的信息：`最大距离` 和 `高度`。`Info` 包含 `maxDistance` 和 `height`。
4.  递归实现：

```java
class Info {
    int maxDistance;
    int height;
    // 构造函数...
}
public Info process(Node x) {
    if (x == null) {
        return new Info(0, 0); // 空树距离0，高度0
    }
    Info leftInfo = process(x.left);
    Info rightInfo = process(x.right);
    // 整合信息
    int height = Math.max(leftInfo.height, rightInfo.height) + 1;
    // 最大距离三种可能取最大值
    int maxDistance = Math.max(
            Math.max(leftInfo.maxDistance, rightInfo.maxDistance),
            leftInfo.height + rightInfo.height + 1
    );
    return new Info(maxDistance, height);
}
// 主函数调用 process(head).maxDistance
```

![](img/fe45adbd0ff6f906302ef9b4ad03063c_146.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_148.png)

**总结**：本节我们引入了二叉树的递归套路，并应用于判断平衡树和求最大距离。关键在于以 `X` 为头进行可能性分析，并定义统一的 `Info` 结构来收集和整合子树信息。这避免了重复遍历，是高效的树形DP解法。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_150.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_152.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_154.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_155.png)

---

## 5️⃣：二叉树的递归套路（下）—— 最大BST子树与派对快乐值 🌲🎉

![](img/fe45adbd0ff6f906302ef9b4ad03063c_157.png)

上一节我们用套路解决了两个经典问题，本节我们来看两个更复杂的例子，它们需要更复杂的 `Info` 信息整合。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_159.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_161.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_163.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_165.png)

### 例题3：最大二叉搜索子树的大小

![](img/fe45adbd0ff6f906302ef9b4ad03063c_167.png)

**问题**：给定一棵二叉树，找到其所有子树中，最大的那棵二叉搜索子树（BST），返回其节点数量。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_169.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_171.png)

**应用套路**：
1.  假设从左、右子树可获得任何信息。
2.  以 `X` 为头的树中，最大BST子树的可能位置：
    *   **与X无关**：最大BST在左子树或右子树中。
    *   **与X有关**：以X为头的整棵树就是BST。这需要满足严格条件：左子树是BST、右子树是BST、`X.val > 左子树.maxVal` 且 `X.val < 右子树.minVal`。
3.  需要从左、右子树获取的信息全集 `Info` 包含：
    *   `maxBSTSize`: 本子树内的最大BST大小。
    *   `isAllBST`: 本子树整体是否是BST。
    *   `maxVal`: 本子树的最大节点值。
    *   `minVal`: 本子树的最小节点值。
4.  递归实现时，需注意处理空节点，并谨慎整合信息：

![](img/fe45adbd0ff6f906302ef9b4ad03063c_173.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_175.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_177.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_179.png)

```java
class Info {
    int maxBSTSize;
    boolean isAllBST;
    int maxVal;
    int minVal;
    // 构造函数...
}
public Info process(Node x) {
    if (x == null) {
        // 空节点不好设置最大最小值，返回null，在上游处理
        return null;
    }
    Info leftInfo = process(x.left);
    Info rightInfo = process(x.right);

    // 1. 整合最大值、最小值
    int maxVal = x.val;
    int minVal = x.val;
    if (leftInfo != null) {
        maxVal = Math.max(maxVal, leftInfo.maxVal);
        minVal = Math.min(minVal, leftInfo.minVal);
    }
    if (rightInfo != null) {
        maxVal = Math.max(maxVal, rightInfo.maxVal);
        minVal = Math.min(minVal, rightInfo.minVal);
    }

    // 2. 先考虑“与X无关”的情况的答案
    int maxBSTSize = 0;
    if (leftInfo != null) {
        maxBSTSize = leftInfo.maxBSTSize;
    }
    if (rightInfo != null) {
        maxBSTSize = Math.max(maxBSTSize, rightInfo.maxBSTSize);
    }

    // 3. 再考虑“与X有关”的可能性
    boolean isAllBST = false;
    // 条件判断（需处理空信息）
    if (
        (leftInfo == null || leftInfo.isAllBST) &&
        (rightInfo == null || rightInfo.isAllBST) &&
        (leftInfo == null || leftInfo.maxVal < x.val) &&
        (rightInfo == null || rightInfo.minVal > x.val)
    ) {
        isAllBST = true;
        // 整棵树都是BST，更新最大大小
        int leftSize = leftInfo == null ? 0 : leftInfo.maxBSTSize;
        int rightSize = rightInfo == null ? 0 : rightInfo.maxBSTSize;
        maxBSTSize = leftSize + rightSize + 1;
    }
    return new Info(maxBSTSize, isAllBST, maxVal, minVal);
}
```

![](img/fe45adbd0ff6f906302ef9b4ad03063c_181.png)

### 例题4：派对的最大快乐值（多叉树问题）

**问题**：公司举办派对，员工层级结构为多叉树。规则：如果一个员工来了，他的所有直接下属都不来。每个员工有快乐值，求如何邀请能使总快乐值最大。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_183.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_185.png)

**应用套路**：
1.  假设从每个直接下属子树可获得任何信息。
2.  对于任何员工 `X`，他来或不来的情况下，整棵子树的最大快乐值：
    *   **X来**：快乐值 = `X.happy + 所有下属“不来”时的快乐值之和`。
    *   **X不来**：快乐值 = `0 + 每个下属“来”或“不来”时快乐值的最大值，求和`。
3.  需要从子树获取的信息：`该员工来时的最大快乐值` 和 `该员工不来时的最大快乐值`。`Info` 包含 `yes` 和 `no`。
4.  递归实现：

![](img/fe45adbd0ff6f906302ef9b4ad03063c_187.png)

```java
class Employee {
    int happy;
    List<Employee> subordinates; // 直接下级
}
class Info {
    int yes; // 头节点来的最大快乐值
    int no;  // 头节点不来的最大快乐值
    // 构造函数...
}
public Info process(Employee e) {
    if (e.subordinates.isEmpty()) { // 基层员工
        return new Info(e.happy, 0);
    }
    int yes = e.happy; // X来，先加上自己的快乐值
    int no = 0;        // X不来
    for (Employee sub : e.subordinates) {
        Info subInfo = process(sub);
        yes += subInfo.no; // X来，下属必须不来
        no += Math.max(subInfo.yes, subInfo.no); // X不来，下属可来可不来
    }
    return new Info(yes, no);
}
// 主函数调用 Math.max(process(boss).yes, process(boss).no)
```

![](img/fe45adbd0ff6f906302ef9b4ad03063c_189.png)

**总结**：本节我们应用递归套路解决了更复杂的最大BST子树和派对快乐值问题。对于最大BST子树，`Info` 需要包含多种信息来支持判断；对于多叉树的派对问题，套路依然适用，只需遍历所有子节点即可。这再次证明了该套路的强大通用性。掌握“假设信息->分析可能性->定义信息结构->递归整合”这一流程，是解决树形DP问题的关键。

![](img/fe45adbd0ff6f906302ef9b4ad03063c_191.png)

---

![](img/fe45adbd0ff6f906302ef9b4ad03063c_193.png)

![](img/fe45adbd0ff6f906302ef9b4ad03063c_195.png)

**本节课总结**：我们一起学习了二叉树的递归套路这一核心方法。从直观打印二叉树、寻找后继节点，到利用递归套路解决平衡树、最大距离、最大BST子树和派对快乐值等问题，我们看到了如何将复杂的树形问题分解为可管理的子问题，并通过定义统一的信息结构来高效求解。这个套路是解决面试中绝大多数二叉树问题的利器，务必深入理解并熟练运用。