# 165：Master选举 👑

![](img/e951b9cfb121146b3e2a0f2b5c478202_1.png)

在本节课中，我们将要学习Elasticsearch中Master节点的选举过程。这是一个面试中高频出现的问题，我们将从选举的触发条件、参与角色以及具体的选举流程三个方面进行详细解析。

## 何时触发选举？⏰

上一节我们介绍了课程概述，本节中我们来看看Master选举的触发条件。选举的触发依赖于两个持续运行的错误检测进程。

以下是两个核心的错误检测进程：

*   **Node Fault Detection (node FD)**：由Master节点执行，通过ping集群中所有其他节点来检查它们是否存活。
*   **Master Fault Detection (master FD)**：由其他普通节点执行，通过向Master节点发送ping请求来检查Master节点是否存活。

基于这两个检测机制，触发Master选举的必要条件有两个：

![](img/e951b9cfb121146b3e2a0f2b5c478202_3.png)

1.  **Master节点失联**：当普通节点（通过master FD）发现当前的Master节点失联时，会触发选举。
2.  **候选节点不足**：当活跃的Master节点（通过node FD）发现集群中具备候选资格的节点数量**不满足法定票数**时，它会主动放弃Master身份，从而触发选举。法定票数的计算公式通常为 `(N/2) + 1`，其中N是候选节点总数。例如，5个候选节点时，法定票数为3。

## 谁参与选举？👥

![](img/e951b9cfb121146b3e2a0f2b5c478202_5.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_7.png)

了解了触发条件后，我们来看看哪些节点角色会参与到选举过程中。

![](img/e951b9cfb121146b3e2a0f2b5c478202_8.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_9.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_10.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_11.png)

以下是选举相关的核心节点角色：

![](img/e951b9cfb121146b3e2a0f2b5c478202_13.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_14.png)

*   **Master-eligible Node**：配置了`master`角色的节点。默认情况下，它既是**候选节点**（可以被选举），也是**投票节点**（可以投票给其他节点）。
*   **Active Master**：集群中当前活跃的主节点。选举的目标就是在它出现问题时，从Master-eligible节点中选出一个新的Active Master。
*   **Voting-only Node**：一种特殊的Master-eligible节点，它**仅保留投票权，但放弃了被选举权**。通过配置`voting_only`参数实现。

![](img/e951b9cfb121146b3e2a0f2b5c478202_16.png)

**参与选举的必要条件**：只有**Master-eligible**节点，并且**不能是Voting-only节点**，才有资格被选举为新的Master。

![](img/e951b9cfb121146b3e2a0f2b5c478202_18.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_19.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_21.png)

## 选举过程详解 🔄

明确了触发条件和参与角色后，本节我们来深入剖析选举的具体流程。整个过程可以概括为：收集活动节点 -> 判断是否需要选举 -> 执行选举算法。

![](img/e951b9cfb121146b3e2a0f2b5c478202_23.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_24.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_25.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_26.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_27.png)

以下是选举过程的详细步骤：

![](img/e951b9cfb121146b3e2a0f2b5c478202_29.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_30.png)

1.  **收集活动节点列表**：无论是master FD还是node FD触发，都会执行`pingAndWait`方法，获取所有能响应ping请求的节点，形成初始的活动节点列表。
2.  **过滤与补充**：通过`masterEligibleNodes`参数过滤掉无效的候选节点，并将执行ping操作的本地节点也加入列表，最终生成一个经过筛选的`pingResponse`活动节点列表。
3.  **判断现有Master**：遍历`pingResponse`列表。
    *   如果发现列表中已存在**Active Master**节点（且不是本地节点），则意味着集群已有主节点，**无需选举**。该节点会被加入`activeMasters`列表（正常情况下此列表只有一个元素，多个则可能发生“脑裂”）。
    *   如果`activeMasters`列表为空，说明集群中没有存活的主节点，**需要触发选举**。
4.  **构建候选列表**：在需要选举的分支中，继续遍历`pingResponse`列表，将所有**Master-eligible**节点加入`masterCandidates`候选列表。
5.  **检查法定票数**：在正式选举前，调用`hasEnoughCandidates`方法，检查`masterCandidates`列表中的节点数量是否满足**法定票数**（即 `>= (N/2) + 1`）。如果不满足，选举无法进行。
6.  **执行选举算法**：满足法定票数后，调用`electMaster`方法进行选举。选举逻辑基于两个优先级排序：
    *   **首要条件**：比较节点的**集群状态版本号（cluster state version）**。版本号**越大**的节点优先级**越高**，排在前面。这是为了保证新Master拥有最新的集群元数据（metadata），避免数据丢失。
    *   **次要条件**：如果版本号相同，则比较**节点ID**。节点ID**越小**的节点优先级**越高**，排在前面。
    *   最终，排序后列表中的**第一个节点**被选为**临时Master**。
7.  **发布与加入**：新选举出的临时Master会将最新的集群状态信息发布给所有节点。其他节点在接收到新状态后，会加入到这个新Master领导的集群中，完成整个选举流程。

![](img/e951b9cfb121146b3e2a0f2b5c478202_32.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_33.png)

## 总结 📝

![](img/e951b9cfb121146b3e2a0f2b5c478202_34.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_35.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_36.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_38.png)

![](img/e951b9cfb121146b3e2a0f2b5c478202_39.png)

本节课中我们一起学习了Elasticsearch的Master选举机制。我们首先了解了触发选举的两个条件：Master节点失联或候选节点不足法定票数。接着，我们认识了参与选举的各类节点角色，重点是Master-eligible节点和Voting-only节点的区别。最后，我们详细梳理了从检测、判断到执行排序选举的完整流程，其核心在于通过**集群状态版本号**和**节点ID**的排序来高效、可靠地选出新的主节点，确保集群的稳定性和数据一致性。掌握这些要点，就能很好地应对相关的面试问题。