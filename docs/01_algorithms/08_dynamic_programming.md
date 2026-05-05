# 动态规划定义
## 动态规划简介

动态规划（Dynamic Programming，DP），如果某一问题有很多重叠子问题，使用动态规划是最有效的。

所以动态规划中每一个状态一定是由上一个状态推导出来的，**这一点就区分于贪心**，贪心没有状态推导，而是从局部直接选最优的，

## 动态规划五部曲

1. 确定dp数组以及下标的含义
2. 确定递推公式
3. dp数组如何初始化
4. 确定遍历顺序
5. 举例推导dp数组

## 动态规划debug

做动规的题目，写代码之前一定要把状态转移在dp数组的上具体情况模拟一遍，心中有数，确定最后推出的是想要的结果。

然后再写代码，如果代码没通过就打印dp数组，看看是不是和自己预先推导的哪里不一样。

- 如果打印出来和自己预先模拟推导是一样的，那么就是自己的递归公式、初始化或者遍历顺序有问题了。
- 如果和自己预先模拟推导的不一样，那么就是代码实现细节有问题。

# 题目汇总
## 动态规划基础问题

### 1 斐波那契数列

斐波那契数，通常用 F(n) 表示，形成的序列称为斐波那契数列 。该数列由 0 和 1 开始，后面的每一项数字都是前面两项数字的和。也就是： F(0) = 0，F(1) = 1，F(n) = F(n - 1) + F(n - 2)，其中 n > 1 给你n ，请计算 F(n) 。

1. **确定dp数组及其下标的含义**
    
    dp[i]的定义为：第i个数的斐波那契数值
    
2. **确定递推公式**
    
    dp[i] = dp[i-1] + dp[i-2]
    
3. **dp数组如何初始化**
    
    dp[0] = 0 dp[1] = 1
    
4. **确定遍历顺序**
    
    从前到后遍历
    
5. **举例推导dp数组**
    
    列出dp数组的前十个数为：0 1 1 2 3 5 8 13 21 34
    

### 2 爬楼梯

假设你正在爬楼梯。需要 n 阶你才能到达楼顶。每次你可以爬 1 或 2 个台阶。你有多少种不同的方法可以爬到楼顶呢？【注意】给定 n 是一个正整数。

1. **确定dp数组及其下标的含义**
    
    dp[i]的定义为：爬到第i层楼梯，有dp[i]种方法
    
2. **确定递推公式**
    
    首先是dp[i - 1]，上i-1层楼梯，有dp[i - 1]种方法，那么再一步跳一个台阶不就是dp[i]了么。
    
    还有就是dp[i - 2]，上i-2层楼梯，有dp[i - 2]种方法，那么再一步跳两个台阶不就是dp[i]了么。
    
    所以：dp[i] = dp[i - 1] + dp[i - 2] 。
    
3. **dp数组如何初始化**
    
    dp[1] = 1 dp[2] = 2
    
4. **确定遍历顺序**
    
    从前到后遍历
    
5. **举例推导dp数组**
    
    列出dp数组的前十个数为：0 1 1 2 3 5 8 13 21 34
    

### 3 使用最小花费爬楼梯

给你一个整数数组 cost ，其中 cost[i] 是从楼梯第 i 个台阶向上爬需要支付的费用。一旦你支付此费用，即可选择向上爬一个或者两个台阶。**你可以选择从下标为 0 或下标为 1 的台阶开始爬楼梯。**

请你计算并返回达到楼梯顶部的最低花费。

1. **确定dp数组及其下标的含义**
    
    dp[i]的定义为：爬到第i层楼梯的最低花费。
    
2. **确定递推公式**
    
    首先是dp[i - 1]，爬到第i - 1层楼梯的最低花费。
    
    还有就是dp[i - 2]，爬到第i - 2层楼梯的最低花费。
    
    所以：dp[i] = min( dp[i - 1] + cost[i - 1], dp[i - 2] + cost[i - 2]) 。
    
3. **dp数组如何初始化**
    
    dp[0] = 0, dp[1] = 0;
    
4. **确定遍历顺序**
    
    从前到后遍历
    
5. **举例推导dp数组**
    
    cost = `[***1***,100,***1***,1,***1***,100,***1***,***1***,100,***1***]`
    
    列出dp数组的前十个数为：0 0 1
    

### 4 不同路径

一个机器人位于一个 m x n 网格的左上角 （起始点在下图中标记为 “Start” ）。

机器人每次只能向下或者向右移动一步。机器人试图达到网格的右下角（在下图中标记为 “Finish” ）。

问总共有多少条不同的路径？

1. **确定dp数组及其下标的含义**
    
    dp[i][j]的定义为：走到位置 (i, j) 的不同路径数。
    
2. **确定递推公式**
    
    dp[i][j] = dp[i - 1][j] + dp[i][j - 1]
    
3. **dp数组如何初始化**
    
    dp[0][j] = 1;
    
    dp[i][0] = 1;
    
4. **确定遍历顺序**
    
    从左上到右下
    
5. **举例推导dp数组**
    
    |1|1|1|1|1|1|1|
    |---|---|---|---|---|---|---|
    |1|2|3|4|5|6|7|
    |1|3|6|10|15|21|28|
    |1|4|10|20|35|56|84|
    

### 5 不同路径II

一个机器人位于一个 m x n 网格的左上角 （起始点在下图中标记为 “Start” ）。

机器人每次只能向下或者向右移动一步。机器人试图达到网格的右下角（在下图中标记为 “Finish” ）。

现在考虑网格中有障碍物。那么从左上角到右下角将会有多少条不同的路径？

网格中的障碍物和空位置分别用 `1` 和 `0` 来表示。

问总共有多少条不同的路径？

1. **确定dp数组及其下标的含义**
    
    dp[i][j]的定义为：走到位置 (i, j) 的不同路径数。
    
2. **确定递推公式**
    
    如果没有障碍物：dp[i][j] = dp[i - 1][j] + dp[i][j - 1]
    
    如果有障碍物：dp[i][j] = 0
    
3. **dp数组如何初始化**
    
    dp[0][0] = 1;
    
4. **确定遍历顺序**
    
    从左上到右下
    
5. **举例推导dp数组**
    

### 6 礼物的最大价值

在一个 m*n 的棋盘的每一格都放有一个礼物，每个礼物都有一定的价值（价值大于 0）。你可以从棋盘的左上角开始拿格子里的礼物，并每次向右或者向下移动一格、直到到达棋盘的右下角。给定一个棋盘及其上面的礼物的价值，请计算你最多能拿到多少价值的礼物？

1. **确定dp数组及其下标的含义**
    
    dp[i][j]的定义为：走到位置 (i, j) 的能拿到的礼物的最大价值。
    
2. **确定递推公式**
    
    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]) + grid[i][j]
    
3. **dp数组如何初始化**
    
    dp[0][0] = grid[0][0]
    
    dp[i][0] += grid[i-1][0]
    
    dp[0][j] += grid[0][j-1]
    
4. **确定遍历顺序**
    
    从左上到右下
    
5. **举例推导dp数组**
    
    ```
    [[1,3,1],
     [1,5,1],
     [4,2,1]]
    ```
    
    |1|4|5|
    |---|---|---|
    |1|9|10|
    |4|11|12|
    

### 7 整数拆分

给定一个正整数 n，将其拆分为至少两个正整数的和，并使这些整数的乘积最大化。 返回你可以获得的最大乘积。

1. **确定dp数组及其下标的含义**
    
    dp[i]：分拆数字i，可以得到的最大乘积为dp[i]。
    
2. **确定递推公式**
    
    dp[i] = max(dp[i], max(j * dp[i - j], j * (i - j))
    
3. **dp数组如何初始化**
    
    dp[0] = 0，dp[1] = 0, dp[2] = 1
    
4. **确定遍历顺序**
    
    从i=2到i=n
    
5. **举例推导dp数组**
    

### 8 **不同的二叉搜索树**

给定一个整数 n，求以 1 ... n 为节点组成的二叉搜索树有多少种？

1. **确定dp数组及其下标的含义**
    
    dp[i]：n个节点可以表示的不同二叉搜索树个数。
    
2. **确定递推公式**
    
    dp[i] += dp[i -1 - j] * dp[j] (0≤j≤i-1)
    
3. **dp数组如何初始化**
    
    dp[0] = 1，dp[1] = 1
    
4. **确定遍历顺序**
    
    从左到右
    
5. **举例推导dp数组**
    
    dp数组前十个分别为 1 1 3 5 14
    

### 9 **把数字翻译成字符串**

给定一个数字，我们按照如下规则把它翻译为字符串：0 翻译成 “a” ，1 翻译成 “b”，……，11 翻译成 “l”，……，25 翻译成 “z”。一个数字可能有多个翻译。请编程实现一个函数，用来计算一个数字有多少种不同的翻译方法。

1. **确定dp数组及其下标的含义**
    
    dp[i]：表示到第i位为止，总共有多少个翻译
    
2. **确定递推公式**
    
    如果nums[i-2] * 10 + nums[i -1] ≤ 25：dp[i] = dp[i-1] + dp[i -2]
    
    否则：dp[i] = dp[i-1]
    
3. **dp数组如何初始化**
    
    dp[0] = 1
    
    如果nums[0] * 10 + nums[1] ≤ 25：dp[1] = 2
    
    否则：dp[1] = 1
    
4. **确定遍历顺序**
    
    i从2到n-1
    
5. **举例推导dp数组**
    
    dp数组前5个分别为 1 2 3 5 5
    

## 背包问题

<aside> 💡 暴力解法是回溯法，时间复杂度为（2^n)。

</aside>

### 理论基础：01背包问题

有n件物品和一个最多能背重量为 w 的背包。第i件物品的重量是weight[i]，得到的价值是value[i] 。**每件物品只能用一次**，求解将哪些物品装入背包里物品价值总和最大。

|物品|重量|价值|
|---|---|---|
|物品0|1|15|
|物品1|3|20|
|物品2|4|30|

背包最大重量为4。问背包能背的物品最大价值是多少？

#### 使用二维数组dp[i][j]

1. **确定dp数组及其下标的含义**
    
    dp[i][j]：表示从下标为[0-i]的物品里任意取，放进容量为j的背包，价值总和最大是多少。
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/de3c9910-fcfa-4027-afe5-74d32a8c6559/Untitled.png)
    
2. **确定递推公式**
    
    - 不放物品i：由dp[i - 1][j]推出，即背包容量为j，里面不放物品i的最大价值
    - 放物品i：由dp[i-1][j-weight[i]] + value[i] 推出
    
    dp[i][j] = max(dp[i - 1][j], dp[i - 1][j - weight[i]] + value[i])
    
3. **dp数组如何初始化**
    
    dp[i][0] = 0
    
    if j < weight[0] dp[0][j] = 0;
    
    else dp[0][j] = weight[0];
    
4. **确定遍历顺序**
    
    从上到下，从左到右
    
5. **举例推导dp数组**
    

#### 使用一维数组

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a175991f-c097-4d98-8e43-5840e35e0ef6/Untitled.png)

### 理论基础：完全背包问题

## 子序列问题

<aside> 💡 子序列可以不连续，子数组必须连续。

</aside>

### 3. 无重复字符的最长子串

给定一个字符串 `s`，请你找出其中不含有重复字符的 **最长子串** 的长度。

1. **确定dp数组及其下标的含义**
    
    dp[i]：到i时的最长子字符串的长度
    
2. **确定递推公式**
    
    if ( lastIndex == -1) dp[i] = dp[i-1] + 1;
    
    els dp[i] = i - lastIndex;
    
3. **dp数组如何初始化**
    
    dp[0] = 1；
    
4. **确定遍历顺序**
    
    从左到右
    
5. **举例推导dp数组**
    
    `s = "abcabcbb"`
    
    dp数组 1 2 3 3 3 3 2 1
    

### 53. 最大子数组和

给你一个整数数组 `nums` ，请你找出一个具有最大和的连续子数组（子数组最少包含一个元素），返回其最大和。

1. **确定dp数组及其下标的含义**
    
    dp[i]：**包括下标i之前的最大连续子序列和为dp[i]**
    
2. **确定递推公式**
    
    dp[i] = max(dp[i-1] + num[i], num[i])
    
3. **dp数组如何初始化**
    
    dp[0] = num[0]
    
4. **确定遍历顺序**
    
    从左到右
    
5. **举例推导dp数组**
    
    `num = [-2,1,-3,4,-1,2,1,-5,4]`
    
    dp数组：-2 1 -2 4 3 5 6 1 5
    

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        vector<int> dp(nums.size(), 0);
        dp[0] = nums[0];
        int result = nums[0];
        for (int i = 1; i < nums.size(); i++) {
            dp[i] = max(dp[i-1] + nums[i], nums[i]);
            if (dp[i] > result) result = dp[i];
        }
        return result;
    }
};
```

### 72. 编辑距离

给你两个单词 word1 和 word2， 请返回将 word1 转换成 word2 所使用的最少操作数  。

你可以对一个单词进行如下三种操作：

插入一个字符 删除一个字符 替换一个字符

1. **确定dp数组及其下标的含义**
    
    dp[i][j]: **dp[i][j] 表示以下标i-1为结尾的字符串word1，和以下标j-1为结尾的字符串word2，最近编辑距离为dp[i][j]**。
    
2. **确定递推公式**
    
    dp[i] = max(dp[i-1] + num[i], num[i])
    
3. **dp数组如何初始化**
    
    if (word1[i-1] == word2[j-1]) dp[i][j] = dp[i-1][j-1];
    
    else dp[i][j] = min(dp[i-1][j-1], min(dp[i-1][j], dp[i][j-1])) + 1;
    
4. **确定遍历顺序**
    
    从左到右，从上到下
    
5. **举例推导dp数组**
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/98b21f62-1b40-43a6-a24b-a28041147cf8/Untitled.png)
    

```cpp
class Solution {
public:
    int minDistance(string word1, string word2) {
        vector<vector<int>> dp(word1.size() + 1, vector<int>(word2.size() + 1, 0));
        for (int i = 1; i <= word1.size(); i++) dp[i][0] = i;
        for (int j = 1; j <= word2.size(); j++) dp[0][j] = j;
        for (int i = 1; i <= word1.size(); i++) {
            for (int j = 1; j <= word2.size(); j++) {
                if (word1[i-1] == word2[j-1]) dp[i][j] = dp[i-1][j-1];
                else dp[i][j] = min(dp[i-1][j-1], min(dp[i-1][j], dp[i][j-1])) + 1;
            }
        }
        return dp[word1.size()][word2.size()];
    }
};
```

### 115. 不同的子序列

给定一个字符串 s 和一个字符串 t ，计算在 s 的子序列中 t 出现的个数。

字符串的一个 子序列 是指，通过删除一些（也可以不删除）字符且不干扰剩余字符相对位置所组成的新字符串。（例如，"ACE" 是 "ABCDE" 的一个子序列，而 "AEC" 不是）

题目数据保证答案符合 32 位带符号整数范围。

1. **确定dp数组及其下标的含义**
    
    dp[i][j]：dp[i][j] 表示以i-1为结尾的s子序列中出现以j-1为结尾的t的个数为dp[i][j]。
    
2. **确定递推公式**
    
    if s[i - 1] == t[j - 1] dp[i][j] == dp[i-1][j-1] + dp[i-1][j];
    
    else dp[i][j] = dp[i-1][j];
    
3. **dp数组如何初始化**
    
    dp[0][j]一定都是0
    
    dp[i][0]应该都是1
    
4. **确定遍历顺序**
    
    从左到右，从上到下
    

```cpp
class Solution {
public:
    int numDistinct(string s, string t) {
        vector<vector<uint64_t>> dp(s.size() + 1, vector<uint64_t>(t.size() + 1, 0));
        for (int i = 0; i <= s.size(); i++) dp[i][0] = 1;
        for (int i = 1; i <= s.size(); i++) {
            for (int j = 1; j <= t.size(); j++) {
                if (s[i - 1] == t[j - 1]) dp[i][j] = dp[i - 1][j - 1] + dp[i - 1][j];
                else dp[i][j] = dp[i - 1][j];
            }
        }
        return dp[s.size()][t.size()];
    }
};
```

### 152. 乘积最大子数组

给你一个整数数组 `nums`，请你找出数组中乘积最大的非空连续子数组（该子数组中至少包含一个数字），并返回该子数组所对应的乘积。

1. **确定dp数组及其下标的含义**
    
    fmax：**最大乘积**
    
    fmin**：最小乘积**
    
2. **确定递推公式**
    
    fmax = max(fmax * nums[i], fmin * nums[i], nums[i])
    
    fmin = min(fmax * nums[i], fmin * nums[i], nums[i])
    
3. **dp数组如何初始化**
    
    dp[0] = nums[0]
    
4. **确定便利顺序**
    
    从左到右
    
5. **举例推到dp数组**
    

### 300. 最长递增子序列

给你一个整数数组 nums ，找到其中最长严格递增子序列的长度。

1. **确定dp数组及其下标的含义**
    
    dp[i]：**包括下标i之前的最长严格递增子序列的长度为dp[i]**
    
2. **确定递推公式**
    
    dp[i] = max(dp[i], dp[j] + 1)
    
3. **dp数组如何初始化**
    
    dp[i] = 1
    
4. **确定便利顺序**
    
    从左到右
    
5. **举例推到dp数组**
    
    [0,1,0,3,2]
    
    i=1, 1 2 1 1 1
    
    i=2, 1 2 1 1 1
    
    i=3, 1 2 1 3 1
    
    i=4, 1 2 1 3 3
    

```cpp
class Solution {
public:
    int lengthOfLIS(vector<int>& nums) {
        vector<int> dp(nums.size(), 1);
        int result = 1;
        for (int i = 1; i < nums.size(); i++) {
            for (int j = 0; j < i; j++) {
                if (nums[i] > nums[j]) dp[i] = max(dp[i], dp[j] + 1);
            }
            if (result < dp[i]) result = dp[i];
        }
        return result;
    }
};
```

### 392. **判断子序列**

给定字符串 s 和 t ，判断 s 是否为 t 的子序列。

字符串的一个子序列是原始字符串删除一些（也可以不删除）字符而不改变剩余字符相对位置形成的新字符串。（例如，"ace"是"abcde"的一个子序列，而"aec"不是）。

1. **确定dp数组及其下标的含义**
    
    dp[i][j]：dp[i][j] 表示以下标i-1为结尾的字符串s，和以下标j-1为结尾的字符串t，相同子序列的长度为dp[i][j]。
    
2. **确定递推公式**
    
    if text1[i - 1] == text2[j - 1] dp[i][j] == dp[i-1][j-1] + 1;
    
    else dp[i][j] = dp[i][j - 1];
    
3. **dp数组如何初始化**
    
    dp[i][j] == 0
    
4. **确定遍历顺序**
    
    从左到右，从上到下
    
5. **举例推导dp数组**
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d0c91788-3ee4-4c1f-9267-5b92fac1f644/Untitled.png)
    

```cpp
class Solution {
public:
    bool isSubsequence(string s, string t) {
        if (s.size() == 0) return true;
        vector<vector<int>> dp(s.size() + 1, vector<int>(t.size() + 1, 0));
        for (int i = 1; i <= s.size(); i++) {
            for (int j = 1; j <= t.size(); j++) {
                if (s[i-1] == t[j-1]) dp[i][j] = dp[i-1][j-1] + 1;
                else dp[i][j] = dp[i][j-1];
                if (dp[i][j] == s.size()) return true;
            }
        }
        return false;
    }
};
```

### **583. 两个字符串的删除操作**

给定两个单词 `word1` 和 `word2` ，返回使得 `word1` 和  `word2` ****相同**所需的**最小步数**。

**每步** 可以删除任意一个字符串中的一个字符。

1. **确定dp数组及其下标的含义**
    
    dp[i][j]：以i-1为结尾的字符串word1，和以j-1位结尾的字符串word2，想要达到相等，所需要删除元素的最少次数。
    
2. **确定递推公式**
    
    if word[i - 1] == word[j - 1] dp[i][j] = dp[i - 1][j - 1];
    
    else dp[i][j] = min({dp[i - 1][j - 1] + 2, dp[i - 1][j] + 1, dp[i][j - 1] + 1});
    
3. **dp数组如何初始化**
    
    dp[i][0] = i
    
    dp[0][j] = j
    
4. **确定遍历顺序**
    
    从左到右，从上到下
    
5. **举例推导dp数组**
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a892ab6d-a255-44a7-8376-dad09daa6381/Untitled.png)
    

```cpp
class Solution {
public:
    int minDistance(string word1, string word2) {
        vector<vector<int>> dp(word1.size() + 1, vector<int>(word2.size() + 1, 0));
        for (int i = 1; i <= word1.size(); i++) dp[i][0] = i;
        for (int j = 1; j <= word2.size(); j++) dp[0][j] = j;
        for (int i = 1; i <= word1.size(); i++) {
            for (int j = 1; j <= word2.size(); j++) {
                if (word1[i - 1] == word2[j - 1]) dp[i][j] = dp[i - 1][j - 1];
                else dp[i][j] = min(dp[i - 1][j - 1] + 2, min(dp[i - 1][j], dp[i][j - 1]) + 1);
            }
        }
        return dp[word1.size()][word2.size()];
    }
};
```

### 674. 最长连续递增序列

给定一个未经排序的整数数组，找到最长且**连续递增的子序列**，并返回该序列的长度。

1. **确定dp数组及其下标的含义**
    
    dp[i]：到下标 i 为止，连续递增的子序列的长度
    
2. **确定递推公式**
    
    if dp[i] > dp[i-1] dp[i] = dp[i-1] + 1
    
    else dp[i] = 1
    
3. **dp数组如何初始化**
    
    dp[i] = 1
    
4. **确定便利顺序**
    
    从左到右
    
5. **举例推到dp数组**
    
    [0,1,0,3,2]
    
    1 2 1 2 1
    

```cpp
class Solution {
public:
    int findLengthOfLCIS(vector<int>& nums) {
        vector<int> dp(nums.size(), 1);
        int result = 1;
        for (int i = 1; i < nums.size(); i++) {
            if (nums[i] > nums[i-1]) dp[i] = dp[i-1] + 1;
            if (result < dp[i]) result = dp[i];
        }
        return result;
    }
};
```

### 718. 最长重复子数组

给两个整数数组 `nums1` 和 `nums2`，返回 两个数组中 **公共的** 、长度最长的子数组的长度。

1. **确定dp数组及其下标的含义**
    
    dp[i][j]：下标为i-1的数组A和下标为j-1的数组B 的最长子数组的长度
    
2. **确定递推公式**
    
    if A[i-1] == B[j-1] dp[i][j] = dp[i-1][j-1] + 1
    
3. **dp数组如何初始化**
    
    dp[i][j] = 0
    
4. **确定遍历顺序**
    
    从左到右，从上到下
    
1. **举例推导dp数组**
    

```cpp
class Solution {
public:
    int findLength(vector<int>& nums1, vector<int>& nums2) {
        vector<vector<int>> dp(nums1.size() + 1, vector<int>(nums2.size() + 1, 0));
        int result = 0;
        for (int i = 1; i <= nums1.size(); i++) {
            for (int j = 1; j <= nums2.size(); j++) {
                if (nums1[i-1] == nums2[j-1]) dp[i][j] = dp[i-1][j-1] + 1;
                if (dp[i][j] > result) result = dp[i][j];
            }
        }
        return result;
    }
};
```

### 1135. 不相交的线

在两条独立的水平线上按给定的顺序写下 nums1 和 nums2 中的整数。

现在，可以绘制一些连接两个数字 nums1[i] 和 nums2[j] 的直线，这些直线需要同时满足满足：

nums1[i] == nums2[j] 且绘制的直线不与任何其他连线（非水平线）相交。 请注意，连线即使在端点也不能相交：每个数字只能属于一条连线。

以这种方法绘制线条，并返回可以绘制的最大连线数。

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/818dffaf-4d07-46c9-9325-00f3d11541f6/Untitled.png)

解题方法同下面1143。

### 1143. 最长公共子序列

给定两个字符串 `text1`和 `text2`，返回这两个字符串的最长 **公共子序列**  的长度。如果不存在 **公共子序列**，返回 `0`。

1. **确定dp数组及其下标的含义**
    
    dp[i][j]：长度为[0, i - 1]的字符串text1与长度为[0, j - 1]的字符串text2的最长公共子序列的长度为dp[i][j]
    
2. **确定递推公式**
    
    if text1[i - 1] == text2[j - 1] dp[i][j] == dp[i-1][j-1] + 1;
    
    else dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
    
3. **dp数组如何初始化**
    
    dp[i][j] == 0
    
4. **确定遍历顺序**
    
    从左到右，从上到下
    
5. **举例推导dp数组**
    
    

```cpp
class Solution {
public:
    int longestCommonSubsequence(string text1, string text2) {
        vector<vector<int>> dp(text1.size() + 1, vector<int>(text2.size() + 1, 0));
        int result = 0;
        for (int i = 1; i <= text1.size(); i++) {
            for (int j = 1; j <= text2.size(); j++) {
                if (text1[i-1] == text2[j-1]) dp[i][j] = dp[i-1][j-1] + 1;
                else dp[i][j] = max(dp[i-1][j], dp[i][j-1]);
                if (dp[i][j] > result) result = dp[i][j];
            }
        }
        return result;
    }
};
```

## 股票问题

### 1 **买卖股票的最佳时机**

给定一个数组 prices ，它的第 i 个元素 prices[i] 表示一支给定股票第 i 天的价格。

你只能选择某一天买入这只股票，并选择在 未来的某一个不同的日子卖出该股票。（只能交易一次）设计一个算法来计算你所能获取的最大利润。

返回你可以从这笔交易中获取的最大利润。如果你不能获取任何利润，返回 0 。

1. **确定dp数组及其下标的含义**
    
    dp[i][0]：表示不持有股票时的盈利
    
    dp[i][1]：表示持有股票时的盈利
    
2. **确定递推公式**
    
    dp[i][0] = max(dp[i - 1][0], dp[i - 1][1] + prices[i]);
    
    dp[i][1] = max(- prices[i], dp[i - 1][1]);
    
3. **dp数组如何初始化**
    
    dp[0][0] = 0;
    
    dp[0][1] = -prices[0];
    
4. **确定遍历顺序**
    
    从左到右
    
5. **举例推导dp数组**
    
    `[7,1,5,3,6,4]`
    
    |0|0|4|4|5|5|
    |---|---|---|---|---|---|
    |-7|-1|-1|-1|-1|-1|
    

### 2 **买卖股票的最佳时机II**

给定一个数组 prices ，它的第 i 个元素 prices[i] 表示一支给定股票第 i 天的价格。

你只能选择某一天买入这只股票，并选择在 未来的某一个不同的日子卖出该股票。（可以交易多次）设计一个算法来计算你所能获取的最大利润。

返回你可以从这笔交易中获取的最大利润。如果你不能获取任何利润，返回 0 。

1. **确定dp数组及其下标的含义**
    
    dp[i][0]：表示不持有股票时的盈利
    
    dp[i][1]：表示持有股票时的盈利
    
2. **确定递推公式**
    
    dp[i][0] = max(dp[i - 1][0], dp[i - 1][1] + prices[i]);
    
    dp[i][1] = max(dp[i-1][0] - prices[i], dp[i - 1][1]);
    
3. **dp数组如何初始化**
    
    dp[0][0] = 0;
    
    dp[0][1] = -prices[0];
    
4. **确定遍历顺序**
    
    从左到右
    
5. **举例推导dp数组**
    
    `[7,1,5,3,6,4]`
    
    |0|0|4|4|7|7|
    |---|---|---|---|---|---|
    |-7|-1|-1|1|1|3|
    

## 打家劫舍系列

### 1 打家劫舍

你是一个专业的小偷，计划偷窃沿街的房屋。每间房内都藏有一定的现金，影响你偷窃的唯一制约因素就是相邻的房屋装有相互连通的防盗系统，如果两间相邻的房屋在同一晚上被小偷闯入，系统会自动报警。

给定一个代表每个房屋存放金额的非负整数数组，计算你 不触动警报装置的情况下 ，一夜之内能够偷窃到的最高金额。

**`输入：**[2,7,9,3,1]`

**`输出：**12`

1. **确定dp数组及其下标的含义**
    
    dp[i]：表示到下标i时能够偷到的最大数额值
    
2. **确定递推公式**
    
    dp[i] = max (dp[i-2] + nums[i], dp[i-1])
    
3. **dp数组如何初始化**
    
    dp[0] = nums[0]
    
    dp[1] = max(nums[0], nums[1])
    
4. **确定遍历顺序**
    
    从左往右
    
5. **举例推导dp数组**
    
    2 7 11 11 12
    

### 2 打家劫舍II

你是一个专业的小偷，计划偷窃沿街的房屋，每间房内都藏有一定的现金。这个地方所有的房屋都 围成一圈 ，这意味着第一个房屋和最后一个房屋是紧挨着的。同时，相邻的房屋装有相互连通的防盗系统，如果两间相邻的房屋在同一晚上被小偷闯入，系统会自动报警 。

给定一个代表每个房屋存放金额的非负整数数组，计算你 在不触动警报装置的情况下 ，今晚能够偷窃到的最高金额。

## 回文子串

### 判断回文子串

```cpp
bool isPalindrome(const string& s, int start, int end) {
     for (int i = start, j = end; i < j; i++, j--) {
         if (s[i] != s[j]) {
             return false;
         }
     }
     return true;
 }
```

### **5. 最长回文子串**

给你一个字符串 `s`，找到 `s`中最长的回文子串。

```cpp
class Solution {
public:
    string longestPalindrome(string s) {
        int beginIndex = 0;
        int maxLength = 1;
        vector<vector<bool>> dp(s.size(), vector<bool>(s.size(), false));
        for (int i = 0; i < s.size(); i++) dp[i][i] = true;

        for (int L = 2; L <= s.size(); L++) {
            for (int i = 0; i < s.size(); i++) {
                int j = i + L - 1;
                if (j >= s.size()) break;
                if (s[i] == s[j]) {
                    if (L == 2) dp[i][j] = true;
                    else dp[i][j] = dp[i+1][j-1];
                } else {
                    dp[i][j] = false;
                }

                if (dp[i][j] == true && L > maxLength) {
                    beginIndex = i;
                    maxLength = L;
                }
            }
        }
        return s.substr(beginIndex, maxLength);
    }
};
```

```cpp
class Solution {
public:
    string longestPalindrome(string s) {
        vector<vector<bool>> dp(s.size(), vector<bool>(s.size(), false));
        int maxLength = 1;
        int startIndex = 0;
        for (int i = s.size() - 1; i >= 0; i--) {
            for (int j = i; j < s.size(); j++) {
                if (s[i] == s[j]) {
                    if (j - i <= 1) {
                        dp[i][j] = true;
                    } else {
                        dp[i][j] = dp[i + 1][j - 1];
                    }
                    if (dp[i][j] == true && j - i + 1 > maxLength) {
                        startIndex = i;
                        maxLength = j - i + 1;
                    }
                } else {
                    dp[i][j] = false;
                }
            }
        }
        return s.substr(startIndex, maxLength);
    }
};
```

### 516. 最长回文子序列

给你一个字符串 s ，找出其中最长的回文子序列，并返回该序列的长度。

子序列定义为：不改变剩余字符顺序的情况下，删除某些字符或者不删除任何字符形成的一个序列。

```cpp
class Solution {
public:
    int longestPalindromeSubseq(string s) {
        vector<vector<int>> dp(s.size(), vector<int>(s.size(), 0));
        int result = 1;
        for (int i = s.size() - 1; i >= 0; i--) {
            for (int j = i; j < s.size(); j++) {
                if (s[i] == s[j]) {
                    if (j - i == 0) {
                        dp[i][j] = 1;
                    } else if (j - i == 1) {
                        dp[i][j] = 2;
                    } else {
                        dp[i][j] = dp[i + 1][j - 1] + 2;
                    }
                    if (dp[i][j] > result) {
                        result = dp[i][j];
                    }
                } else {
                    dp[i][j] = max(dp[i+1][j], dp[i][j-1]);
                }
            }
        }
        return result;
    }
};
```

### 647. 回文子串

给你一个字符串 s ，请你统计并返回这个字符串中 回文子串 的数目。

回文字符串 是正着读和倒过来读一样的字符串。

子字符串 是字符串中的由连续字符组成的一个序列。

具有不同开始位置或结束位置的子串，即使是由相同的字符组成，也会被视作不同的子串。

```cpp
class Solution {
public:
    int countSubstrings(string s) {
        vector<vector<bool>> dp(s.size(), vector<bool>(s.size(), false));
        int result = 0;
        for (int i = s.size() - 1; i >= 0; i--) {
            for (int j = i; j < s.size(); j++) {
                if (s[i] == s[j]) {
                    if (j - i <= 1) {
                        dp[i][j] = true;
                        result++;
                    } else {
                        dp[i][j] = dp[i + 1][j - 1];
                        if (dp[i][j]) result++;
                    }
                } else {
                    dp[i][j] = false;
                }
            }
        }
        return result;
    }
};
```