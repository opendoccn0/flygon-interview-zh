# 068：Morris遍历及其相关扩展 🧠

![](img/2f33f283877a679414109c0c6cc2b717_0.png)

![](img/2f33f283877a679414109c0c6cc2b717_2.png)

![](img/2f33f283877a679414109c0c6cc2b717_3.png)

![](img/2f33f283877a679414109c0c6cc2b717_5.png)

在本节课中，我们将要学习一种非常高效的二叉树遍历方法——Morris遍历。我们将了解其核心流程、如何实现先序、中序和后序遍历，并探讨其时间复杂度与空间复杂度。最后，我们会学习如何利用Morris遍历解决一些经典算法问题。

---

## 概述

在之前的基础课程中，我们介绍了两种二叉树的遍历方法（递归和非递归），它们的时间复杂度都是O(n)，但空间复杂度与树的高度h相关，为O(h)。Morris遍历则可以在保持O(n)时间复杂度的同时，将额外空间复杂度优化到O(1)。这对于解决与树遍历相关的许多问题来说，可能意味着最优解。

![](img/2f33f283877a679414109c0c6cc2b717_7.png)

![](img/2f33f283877a679414109c0c6cc2b717_9.png)

---

## Morris遍历核心流程 📝

Morris遍历的核心思想是利用树中大量空闲的指针（叶子节点的空指针）来记录回溯路径，从而避免使用递归栈或显式栈。以下是其标准流程，请先熟悉它，稍后我们会用例子详细解释。

**流程定义：**
设当前节点为 `cur`，初始时 `cur` 指向树的头节点。
1.  如果 `cur` 无左孩子，则 `cur` 向右移动（`cur = cur.right`）。
2.  如果 `cur` 有左孩子，则找到 `cur` 左子树上的最右节点，记为 `mostRight`。
    *   **情况一**：如果 `mostRight` 的右指针指向空，则将其右指针指向 `cur`，然后 `cur` 向左移动（`cur = cur.left`）。
    *   **情况二**：如果 `mostRight` 的右指针指向 `cur`（这种情况由“情况一”的操作产生），则将其右指针重新指回空，然后 `cur` 向右移动（`cur = cur.right`）。
3.  当 `cur` 变为空时，整个遍历过程停止。

这个流程产生的节点访问顺序，我们称之为 **Morris序**。

---

## 流程详解与示例 🌳

上一节我们介绍了Morris遍历的抽象流程，本节中我们通过一个具体的例子来一步步理解它。

考虑如下二叉树：
```
        1
       / \
      2   3
     / \ / \
    4  5 6  7
```

我们按照流程来走一遍：
1.  `cur` 初始在节点1。它有左孩子（节点2），找到左子树最右节点（节点5）。节点5的右指针为空（**情况一**），将其指向节点1，然后 `cur` 左移到节点2。
2.  `cur` 在节点2。它有左孩子（节点4），找到左子树最右节点（节点4自己）。节点4的右指针为空（**情况一**），将其指向节点2，然后 `cur` 左移到节点4。
3.  `cur` 在节点4。它无左孩子（**流程第1点**），`cur` 右移。由于上一步我们修改了节点4的右指针指向节点2，所以 `cur` 右移回到了节点2。
4.  `cur` 再次来到节点2。它有左孩子，找到左子树最右节点（节点4）。此时节点4的右指针指向 `cur`（即节点2，**情况二**），将其恢复为空，然后 `cur` 右移到节点5。
5.  `cur` 在节点5。它无左孩子，`cur` 右移。由于第一步我们修改了节点5的右指针指向节点1，所以 `cur` 右移回到了节点1。
6.  `cur` 再次来到节点1。它有左孩子，找到左子树最右节点（节点5）。此时节点5的右指针指向 `cur`（即节点1，**情况二**），将其恢复为空，然后 `cur` 右移到节点3。
7.  后续对右子树（以3为根）的过程是类似的：`cur` 会依次访问 3 -> 6 -> 3 -> 7。
8.  最终 `cur` 移动到空，遍历结束。

得到的 **Morris序** 为：`1, 2, 4, 2, 5, 1, 3, 6, 3, 7`。

**观察规律：**
*   任何**有左子树的节点**（如1，2，3）在Morris序中都会**出现两次**。
*   任何**没有左子树的节点**（如4，5，6，7）在Morris序中只会**出现一次**。

这个规律是理解后续加工的基础。

---

## 代码实现 💻

上一节我们手动模拟了流程，本节中我们来看看如何用代码实现基础的Morris遍历。理解这段代码是后续所有变体的基础。

![](img/2f33f283877a679414109c0c6cc2b717_11.png)

![](img/2f33f283877a679414109c0c6cc2b717_13.png)

![](img/2f33f283877a679414109c0c6cc2b717_14.png)

```java
public static void morris(Node head) {
    if (head == null) {
        return;
    }
    Node cur = head;
    Node mostRight = null;
    while (cur != null) {
        mostRight = cur.left; // 当前节点的左孩子
        if (mostRight != null) { // 情况2：有左子树
            // 找到真实的最右节点：右指针不为空且不指向当前节点
            while (mostRight.right != null && mostRight.right != cur) {
                mostRight = mostRight.right;
            }
            // 此时mostRight是左子树真实的最右节点
            if (mostRight.right == null) { // 情况2.1：第一次到达cur
                mostRight.right = cur; // 建立线索
                cur = cur.left; // 向左移动
                continue; // 回到大循环开始处理新的cur
            } else { // 情况2.2：第二次到达cur (mostRight.right == cur)
                mostRight.right = null; // 拆除线索
            }
        }
        // 情况1：无左子树，或情况2.2处理完后，cur向右移动
        cur = cur.right;
    }
}
```

**代码关键点：**
*   `while (mostRight.right != null && mostRight.right != cur)` 这个循环确保了在树的结构被我们修改后，依然能找到**客观的**左子树最右节点。
*   `continue` 语句确保了在第一次到达节点并左移后，立即开始处理新节点，不执行后面的右移代码。
*   整个过程只使用了 `cur` 和 `mostRight` 两个额外变量，空间复杂度为O(1)。

---

## 时间复杂度分析 ⏱️

你可能会担心：每个节点都需要遍历其左子树的右边界，这会不会导致时间复杂度超过O(n)？我们来证明它仍然是O(n)。

我们不再单独计算每个节点遍历右边界的代价，而是统计**在整个Morris遍历过程中，所有“遍历左子树右边界”这个行为的总代价**。

**观察：**
在Morris遍历中，一棵树的**每一条右边界**（例如下图中节点1的左子树右边界是`2->5->11`）只会被访问**有限次**（至多两次：一次是建立线索时，一次是拆除线索时）。

```
        1
       / \
      2   3
     / \ / \
    4  5 6  7
   / \      \
  8  9       10
     \
      11
```

**结论：**
由于整棵树可以被所有子树的右边界不重复地分解，而每条右边界至多被访问两次，所以总访问节点次数仍然是节点总数的常数倍，即时间复杂度为 **O(n)**。

---

## 加工出先序与中序遍历 🛠️

理解了Morris序和节点访问次数的规律后，我们可以很容易地修改代码，在合适的时机打印节点，从而得到先序和中序遍历序列。

**核心加工原则：**
*   **先序遍历**：在节点**第一次被访问时**打印。
    *   对于能到达两次的节点，就是第一次到达时打印。
    *   对于只能到达一次的节点（无左子树），到达时直接打印。
*   **中序遍历**：在节点**即将向右移动时**打印。
    *   对于能到达两次的节点，就是第二次到达后、向右移动前打印。
    *   对于只能到达一次的节点（无左子树），也是向右移动前打印（此时第一次也是最后一次）。

![](img/2f33f283877a679414109c0c6cc2b717_16.png)

以下是修改后的代码片段：

**Morris先序遍历：**
```java
public static void morrisPre(Node head) {
    if (head == null) return;
    Node cur = head;
    Node mostRight = null;
    while (cur != null) {
        mostRight = cur.left;
        if (mostRight != null) {
            while (mostRight.right != null && mostRight.right != cur) {
                mostRight = mostRight.right;
            }
            if (mostRight.right == null) { // 第一次到达cur
                System.out.print(cur.value + " "); // **打印时机**
                mostRight.right = cur;
                cur = cur.left;
                continue;
            } else {
                mostRight.right = null;
            }
        } else { // 没有左子树，第一次也是唯一一次到达
            System.out.print(cur.value + " "); // **打印时机**
        }
        cur = cur.right;
    }
}
```

**Morris中序遍历：**
```java
public static void morrisIn(Node head) {
    if (head == null) return;
    Node cur = head;
    Node mostRight = null;
    while (cur != null) {
        mostRight = cur.left;
        if (mostRight != null) {
            while (mostRight.right != null && mostRight.right != cur) {
                mostRight = mostRight.right;
            }
            if (mostRight.right == null) {
                mostRight.right = cur;
                cur = cur.left;
                continue;
            } else {
                mostRight.right = null;
            }
        }
        // 统一向右移动前的时机打印
        System.out.print(cur.value + " "); // **打印时机**
        cur = cur.right;
    }
}
```

---

![](img/2f33f283877a679414109c0c6cc2b717_18.png)

![](img/2f33f283877a679414109c0c6cc2b717_20.png)

## 加工出后序遍历 🎯

后序遍历的加工相对复杂一些，但原理依然清晰。我们需要利用“子树右边界”的概念。

**核心加工原则：**
1.  每当一个节点**第二次被访问**（即 `mostRight.right == cur`）时，我们**逆序打印它左子树的右边界**。
2.  在整个Morris遍历完成后，**单独逆序打印整棵树的右边界**。

**关键问题：如何逆序打印一条右边界且不使用栈？**
答案是：**反转链表**。我们可以临时将右边界这条单链表反转，打印，然后再反转恢复。因为每条右边界长度有限，且整个遍历中每条边界至多被反转两次，所以总时间复杂度仍是O(n)。

以下是后序遍历的核心代码框架：

```java
public static void morrisPos(Node head) {
    if (head == null) return;
    Node cur = head;
    Node mostRight = null;
    while (cur != null) {
        mostRight = cur.left;
        if (mostRight != null) {
            while (mostRight.right != null && mostRight.right != cur) {
                mostRight = mostRight.right;
            }
            if (mostRight.right == null) {
                mostRight.right = cur;
                cur = cur.left;
                continue;
            } else { // 第二次到达cur
                mostRight.right = null;
                printEdge(cur.left); // **逆序打印左子树的右边界**
            }
        }
        cur = cur.right;
    }
    printEdge(head); // **最后逆序打印整棵树的右边界**
}

// 辅助函数：逆序打印以node为头的树的右边界
public static void printEdge(Node node) {
    Node tail = reverseEdge(node); // 反转右边界链表
    Node cur = tail;
    while (cur != null) {
        System.out.print(cur.value + " ");
        cur = cur.right;
    }
    reverseEdge(tail); // 恢复回来
}

// 辅助函数：反转右边界链表，返回新的头节点
public static Node reverseEdge(Node from) {
    Node pre = null;
    Node next = null;
    while (from != null) {
        next = from.right;
        from.right = pre;
        pre = from;
        from = next;
    }
    return pre;
}
```

---

## 应用：判断搜索二叉树 🔍

上一节我们学会了如何用Morris遍历实现三种顺序的遍历，本节中我们来看看一个经典应用：判断一棵二叉树是否是二叉搜索树（BST）。BST的中序遍历序列是严格递增的。

利用Morris中序遍历，我们可以在O(1)额外空间内完成判断：

```java
public static boolean isBST(Node head) {
    if (head == null) return true;
    Node cur = head;
    Node mostRight = null;
    Integer preValue = null; // 记录中序遍历中前一个节点的值
    boolean ans = true;
    while (cur != null) {
        mostRight = cur.left;
        if (mostRight != null) {
            while (mostRight.right != null && mostRight.right != cur) {
                mostRight = mostRight.right;
            }
            if (mostRight.right == null) {
                mostRight.right = cur;
                cur = cur.left;
                continue;
            } else {
                mostRight.right = null;
            }
        }
        // 中序遍历的打印时机，改为校验逻辑
        if (preValue != null && preValue >= cur.value) {
            ans = false; // 发现不递增，但流程不中断以恢复树的结构
        }
        preValue = cur.value; // 更新前值
        cur = cur.right;
    }
    return ans;
}
```

**优势：** 在面试中，当别人都使用递归（O(h)空间）时，你给出一个O(1)空间的解法，并能清晰阐述原理，会大大加分。

---

![](img/2f33f283877a679414109c0c6cc2b717_22.png)

![](img/2f33f283877a679414109c0c6cc2b717_24.png)

![](img/2f33f283877a679414109c0c6cc2b717_26.png)

![](img/2f33f283877a679414109c0c6cc2b717_28.png)

## 何时使用Morris遍历？ 🤔

Morris遍历并非万能。它的适用场景与解题的“信息传递”方式有关。

*   **适合使用Morris遍历的场景**：当你的解题流程可以转化为一种**单向递推**的形式，处理完左子树的信息后，**不需要再保留**这些信息来与右子树的结果进行整合。例如判断BST，只需要一个变量记录前驱值。
*   **不适合使用Morris遍历的场景**：当解题**必须同时收集左右子树的完整信息**才能在当前节点做决策时。例如计算二叉树的最大直径、判断平衡二叉树等。这类问题通常需要使用二叉树的递归套路（树形DP），空间复杂度必然为O(h)。

**简单判断**：在你想到一个递归解法后，可以思考一下，左右子树返回的信息是否可以在使用后立即丢弃，而通过有限的变量传递下去。如果可以，就有可能用Morris遍历优化。

---

## 总结 📚

本节课中我们一起学习了Morris遍历这一强大的算法工具：
1.  **核心**：通过修改叶子节点的空指针为线索，实现O(1)空间复杂度的二叉树遍历。
2.  **流程**：牢记“有无左树、找最右、判空指cur”的三步流程。
3.  **序的加工**：通过在不同时机（第一次到达、向右移动前、第二次到达时处理左树右边界）执行操作，可以得到先序、中序和后序遍历。
4.  **复杂度**：时间复杂度为O(n)，空间复杂度为O(1)。
5.  **应用**：特别适合解决那些中序遍历或与遍历顺序相关、且信息可递推的问题（如判断BST、求最小深度等）。
6.  **局限**：不适合需要同时保存左右子树完整信息进行后序整合的问题。

![](img/2f33f283877a679414109c0c6cc2b717_30.png)

掌握Morris遍历，不仅能让你在面试中脱颖而出，更能加深你对二叉树结构和遍历本质的理解。请务必结合代码进行练习，消化这一精妙的算法。