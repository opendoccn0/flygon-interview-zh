# 073：动态规划与递归入门

![](img/f97d2ee6314da11069fc2ba8e6d741e1_0.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_2.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_4.png)

在本节课中，我们将学习两个重要的算法概念：**迪杰斯特拉（Dijkstra）算法** 和 **递归（Recursion）**。迪杰斯特拉算法用于在图中寻找从一个起点到所有其他节点的最短路径。递归则是一种强大的编程技巧，通过将大问题分解为相似的小问题来解决复杂任务。我们将从迪杰斯特拉算法的基本原理和实现开始，然后深入探讨递归的思想，并通过经典的汉诺塔问题来理解递归的应用。

---

![](img/f97d2ee6314da11069fc2ba8e6d741e1_6.png)

## 迪杰斯特拉算法：寻找最短路径 🗺️

迪杰斯特拉算法解决的是这样一个问题：给定一个**没有负权边**的图和一个指定的起点，求出该起点到图中所有其他节点的最短距离。如果某个节点无法到达，则其距离为**正无穷**。

### 算法核心思想

算法的核心是**贪心策略**。它维护一张记录从起点到各个节点当前已知最短距离的表，并逐步确定这些最短距离。

以下是算法的基本步骤：

![](img/f97d2ee6314da11069fc2ba8e6d741e1_8.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_10.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_12.png)

1.  **初始化**：创建一张距离表 `distanceMap`。起点到自身的距离初始化为 `0`，起点到其他所有节点的距离初始化为**正无穷**（在代码中通常用 `Integer.MAX_VALUE` 表示）。同时，创建一个集合 `selectedNodes` 来记录那些已经确定了最短距离的节点（即“已锁定”的节点）。
2.  **选择未锁定节点中的最小距离节点**：从 `distanceMap` 中，找出一个**不在 `selectedNodes` 中**且距离值最小的节点，记为 `minNode`。这个距离就是起点到 `minNode` 的最终最短距离。
3.  **松弛操作（更新距离）**：以 `minNode` 作为“桥梁”，考察从它出发的所有边。对于每一条边指向的邻居节点 `toNode`，计算 `起点到 minNode 的距离 + minNode 到 toNode 的边权`，记为 `newDistance`。如果 `newDistance` 小于 `distanceMap` 中记录的 `toNode` 的当前距离，则更新 `distanceMap` 中 `toNode` 的距离为 `newDistance`。
4.  **锁定节点**：将 `minNode` 加入 `selectedNodes` 集合，表示它的最短距离已确定，后续不再处理。
5.  **重复**：重复步骤2、3、4，直到 `selectedNodes` 包含了所有节点（或所有可达节点），此时 `distanceMap` 中记录的就是起点到所有节点的最短距离。

![](img/f97d2ee6314da11069fc2ba8e6d741e1_14.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_16.png)

### 算法示例与代码描述

![](img/f97d2ee6314da11069fc2ba8e6d741e1_18.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_20.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_22.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_23.png)

假设我们有以下图结构，求从节点 `A` 出发到所有节点的最短距离：
```
(A)--1--(B)
 | \     | \
 7  6    2  170
 |   \   |   \
(C)--2--(D)--4--(E)
  \     /
   23  4
```
**手动模拟过程**：
1.  初始表：`{A:0}`，其他为正无穷。
2.  弹出 `A(0)`，更新邻居：`B=1`, `C=7`, `D=6`。锁定 `A`。
3.  弹出 `B(1)`，更新邻居：`C=min(7, 1+2)=3`, `E=1+170=171`。锁定 `B`。
4.  弹出 `C(3)`，更新邻居：`D=min(6, 3+2)=5`, `E=min(171, 3+23)=26`。锁定 `C`。
5.  弹出 `D(5)`，更新邻居：`E=min(26, 5+4)=9`。锁定 `D`。
6.  弹出 `E(9)`，无邻居可更新。锁定 `E`。
最终得到最短距离：`{A:0, B:1, C:3, D:5, E:9}`。

![](img/f97d2ee6314da11069fc2ba8e6d741e1_25.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_27.png)

**基础实现（版本1）**：
这个版本通过遍历哈希表来寻找最小距离节点。
```java
public HashMap<Node, Integer> dijkstra1(Node from) {
    // 距离表
    HashMap<Node, Integer> distanceMap = new HashMap<>();
    distanceMap.put(from, 0);
    // 已锁定节点集合
    HashSet<Node> selectedNodes = new HashSet<>();

    Node minNode = getMinDistanceAndUnselectedNode(distanceMap, selectedNodes);
    while (minNode != null) {
        int distance = distanceMap.get(minNode);
        for (Edge edge : minNode.edges) { // 遍历所有边
            Node toNode = edge.to;
            if (!distanceMap.containsKey(toNode)) {
                distanceMap.put(toNode, distance + edge.weight);
            } else {
                distanceMap.put(toNode,
                        Math.min(distanceMap.get(toNode), distance + edge.weight));
            }
        }
        selectedNodes.add(minNode);
        minNode = getMinDistanceAndUnselectedNode(distanceMap, selectedNodes);
    }
    return distanceMap;
}
// 辅助函数：从距离表中获取未锁定节点中的最小距离节点
private Node getMinDistanceAndUnselectedNode(
        HashMap<Node, Integer> distanceMap,
        HashSet<Node> touchedNodes) {
    Node minNode = null;
    int minDistance = Integer.MAX_VALUE;
    for (Entry<Node, Integer> entry : distanceMap.entrySet()) {
        Node node = entry.getKey();
        int distance = entry.getValue();
        if (!touchedNodes.contains(node) && distance < minDistance) {
            minNode = node;
            minDistance = distance;
        }
    }
    return minNode;
}
```

![](img/f97d2ee6314da11069fc2ba8e6d741e1_29.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_31.png)

### 算法优化：使用加强堆

![](img/f97d2ee6314da11069fc2ba8e6d741e1_33.png)

上一节我们介绍了迪杰斯特拉的基础实现，其瓶颈在于每轮都需要**遍历整个距离表**来寻找最小距离节点，时间复杂度较高。本节中我们来看看如何利用**堆（Heap）** 进行优化。

![](img/f97d2ee6314da11069fc2ba8e6d741e1_35.png)

如果我们使用系统提供的标准最小堆，每次弹出堆顶即可获得最小距离节点，效率很高。但是，迪杰斯特拉算法在更新节点距离时，需要**修改堆中已有元素的值**（例如将某个节点的距离从100改为10），并希望堆能自动调整结构以保持堆属性。标准堆不支持这种动态修改操作。

![](img/f97d2ee6314da11069fc2ba8e6d741e1_37.png)

因此，我们需要实现一个**支持修改操作的加强堆**。这个堆需要提供三个核心方法：
1.  `addOrUpdateOrIgnore(node, distance)`: 如果节点是新的，则加入堆；如果节点已在堆中且新距离更小，则更新其距离并调整堆；如果节点已确定过最短距离（已弹出），则忽略。
2.  `pop()`: 弹出并返回堆顶（当前距离最小的节点）。
3.  `isEmpty()`: 判断堆是否为空。

**优化后的主算法（版本2）**：
```java
public HashMap<Node, Integer> dijkstra2(Node from, int size) {
    NodeHeap nodeHeap = new NodeHeap(size); // 初始化加强堆
    nodeHeap.addOrUpdateOrIgnore(from, 0); // 起点入堆
    HashMap<Node, Integer> result = new HashMap<>();
    while (!nodeHeap.isEmpty()) {
        NodeRecord record = nodeHeap.pop(); // 弹出当前最小距离节点
        Node cur = record.node;
        int distance = record.distance;
        result.put(cur, distance); // 记录答案
        for (Edge edge : cur.edges) { // 松弛操作
            nodeHeap.addOrUpdateOrIgnore(edge.to, distance + edge.weight);
        }
    }
    return result;
}
```

**加强堆的关键设计**：
*   `heap`：一个节点数组，实现堆结构。
*   `indexMap`：哈希表，记录每个节点在 `heap` 数组中的下标索引。如果节点已从堆中弹出，则其索引记为 `-1`。
*   `distanceMap`：哈希表，记录堆中每个节点当前的距离值。
*   `addOrUpdateOrIgnore` 方法：根据节点是否在堆中、是否已弹出，决定执行添加、更新或忽略操作。更新距离后，需要调用 `heapInsert` 或 `heapify` 方法调整堆结构。
*   `pop` 方法：弹出堆顶元素后，将堆末尾元素移至堆顶，然后进行 `heapify` 下沉调整。同时更新 `indexMap`。

通过使用加强堆，我们将每轮选取最小节点的复杂度从 `O(N)` 降低到了 `O(logN)`，显著提升了算法效率，尤其是在节点数量较多时。

---

![](img/f97d2ee6314da11069fc2ba8e6d741e1_39.png)

## 递归入门：以汉诺塔为例 🗼

![](img/f97d2ee6314da11069fc2ba8e6d741e1_41.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_43.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_44.png)

理解了图算法后，我们转向另一个核心编程思想——递归。递归是一种通过函数调用自身来解决问题的方法。一个递归函数通常包含两个部分：**基线条件（Base Case）** 和**递归条件（Recursive Case）**。

### 汉诺塔问题

![](img/f97d2ee6314da11069fc2ba8e6d741e1_46.png)

汉诺塔是一个经典的递归问题。规则如下：有三根柱子（左、中、右），开始时所有圆盘按大小顺序套在左柱上（大的在下，小的在上）。目标是将所有圆盘移动到右柱上。每次只能移动一个圆盘，且移动过程中任何时刻都不能出现大盘压在小盘上面的情况。

**问题**：对于 `N` 层圆盘，打印出将所有圆盘从左柱移动到右柱的每一步过程。

![](img/f97d2ee6314da11069fc2ba8e6d741e1_48.png)

### 递归思路解析

![](img/f97d2ee6314da11069fc2ba8e6d741e1_50.png)

解决递归问题的关键在于**定义清楚函数的作用**，并相信它能完成子任务。

1.  **定义函数**：定义函数 `process(N, from, to, other)`，它的含义是：**将 `1~N` 这 `N` 个圆盘，从 `from` 柱子，移动到 `to` 柱子，期间可以借助 `other` 柱子**。
2.  **分解步骤**：
    *   **第一步**：将 `1~N-1` 个圆盘从 `from` 移动到 `other`。这可以通过调用 `process(N-1, from, other, to)` 实现。
    *   **第二步**：将第 `N` 个圆盘从 `from` 直接移动到 `to`。这是一步直接操作，打印即可。
    *   **第三步**：将 `1~N-1` 个圆盘从 `other` 移动到 `to`。这可以通过调用 `process(N-1, other, to, from)` 实现。
3.  **基线条件**：当 `N == 1` 时，即只剩一个圆盘，直接将其从 `from` 移动到 `to` 即可。

**递归代码实现**：
```java
public static void hanoi(int n) {
    if (n > 0) {
        process(n, "左", "右", "中");
    }
}
// 递归函数：将 1~n 层圆盘从 from 移到 to，other是辅助柱
public static void process(int n, String from, String to, String other) {
    if (n == 1) { // 基线条件
        System.out.println("移动 1 从 " + from + " 到 " + to);
    } else {
        // 第一步：将 1~n-1 从 from 移到 other
        process(n - 1, from, other, to);
        // 第二步：将第 n 层从 from 移到 to
        System.out.println("移动 " + n + " 从 " + from + " 到 " + to);
        // 第三步：将 1~n-1 从 other 移到 to
        process(n - 1, other, to, from);
    }
}
```
对于3层汉诺塔，调用 `hanoi(3)` 将打印出最优的7步移动过程。

![](img/f97d2ee6314da11069fc2ba8e6d741e1_52.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_54.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_55.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_57.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_59.png)

### 递归的威力与注意事项

汉诺塔问题清晰地展示了递归“分而治之”的思想：将移动 `N` 个圆盘的大问题，分解为移动 `N-1` 个圆盘的子问题。只要相信递归函数能正确解决子问题，组合起来就能解决原问题。

![](img/f97d2ee6314da11069fc2ba8e6d741e1_61.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_63.png)

**关于递归的几点总结**：
*   **尝试即解法**：在暴力递归阶段，你的思考过程就是解法。关键在于如何把问题分解成规模更小的**同类型子问题**。
*   **递归与动态规划**：暴力递归可能效率低下，因为它会重复计算很多子问题。**动态规划**的本质就是通过记录这些子问题的解（“记忆化搜索”或制表法）来优化递归，避免重复计算。一个设计良好的递归尝试是写出高效动态规划解的基础。
*   **递归与非递归**：任何递归函数都可以用栈（Stack）来改写成非递归（迭代）形式，模拟系统的函数调用栈。这有时能避免递归深度过大导致的栈溢出问题。

![](img/f97d2ee6314da11069fc2ba8e6d741e1_65.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_66.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_68.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_70.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_71.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_72.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_74.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_76.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_78.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_80.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_81.png)

---

![](img/f97d2ee6314da11069fc2ba8e6d741e1_83.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_85.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_86.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_88.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_89.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_90.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_92.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_94.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_96.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_97.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_99.png)

## 课程总结

![](img/f97d2ee6314da11069fc2ba8e6d741e1_101.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_103.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_105.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_107.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_108.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_109.png)

![](img/f97d2ee6314da11069fc2ba8e6d741e1_111.png)

本节课中我们一起学习了两个重要的算法主题：
1.  **迪杰斯特拉最短路径算法**：我们学习了其贪心思想，即通过不断确定当前距离起点最近的“桥梁”节点，来逐步松弛和更新其他节点的距离。我们首先实现了基础版本，然后为了优化性能，引入了**支持动态更新的加强堆**，将算法效率提升到 `O((V+E)logV)` 级别。
2.  **递归思想与汉诺塔问题**：我们通过汉诺塔这个经典例子，深入理解了递归的核心——将大问题分解为同类型的子问题，并定义清晰的函数语义。这为我们后续学习更复杂的递归尝试和动态规划打下了坚实的基础。

![](img/f97d2ee6314da11069fc2ba8e6d741e1_113.png)

递归是算法设计的基石，而迪杰斯特拉算法是图论中最短路问题的经典解法。理解并掌握它们，对于构建扎实的算法能力至关重要。在下节课中，我们将继续探索更多递归应用，并最终开启动态规划的篇章。