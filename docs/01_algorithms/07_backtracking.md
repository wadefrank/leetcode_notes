# 回溯算法四部曲

1. 递归函数的返回值以及参数
2. 回溯函数终止条件
3. 回溯搜索的遍历过程
4. 考虑是否可以进行剪枝

# 回溯算法模板

```cpp
void backtracking(参数) {
    if (终止条件) {
        存放结果;
        return;
    }

    for (选择：本层集合中元素（树中节点孩子的数量就是集合的大小）) {
        处理节点;
        backtracking(路径，选择列表); // 递归
        回溯，撤销处理结果
    }
}
```

# 题目汇总
## 1 组合

### 17 电话号码的字母组合

给定一个仅包含数字 `2-9`的字符串，返回所有它能表示的字母组合。答案可以按 **任意顺序** 返回。

<aside> 💡 index ≠ startIndex, 而是表示字符串的下标

</aside>

```cpp
class Solution {
private:
    vector<string> ch{"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};
    vector<string> result;
    string path;
public:
    void backTracking(string& digits, int index) {
        if (path.size() == digits.size()) {
            result.push_back(path);
            return;
        }
        int num = digits[index] - '0';
        string str = ch[num];
        for (int i = 0; i < str.size(); i++) {
            path.push_back(str[i]);
            backTracking(digits, index + 1);
            path.pop_back();
        }
    }
    vector<string> letterCombinations(string digits) {
        if (digits.size() == 0) return {};
        result.clear();
        path.clear();
        backTracking(digits, 0);
        return result;
    }
};
```

### 22 括号生成

数字 `n` 代表生成括号的对数，请你设计一个函数，用于能够生成所有可能的并且 **有效的** 括号组合。

```cpp
class Solution {
public:
    void backTracking(vector<string>& result, string& path, int left, int right, int& n) {
        if (path.size() == n * 2) {
            result.push_back(path);
        }
        if (left < n) {
            path.push_back('(');
            backTracking(result, path, left + 1, right, n);
            path.pop_back();
        }
        if (right < left) {
            path.push_back(')');
            backTracking(result, path, left, right + 1, n);
            path.pop_back();
        }
    }
    vector<string> generateParenthesis(int n) {
        vector<string> result;
        string path;
        backTracking(result, path, 0, 0, n);
        return result;
    }
};
```

### 79 单词搜索

给定一个 `m x n` 二维字符网格 `board` 和一个字符串单词 `word` 。如果 `word` 存在于网格中，返回 `true` ；否则，返回 `false` 。

```cpp
class Solution {
private:
    vector<pair<int, int>> directions{{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
public:
    bool check(vector<vector<char>>& board, vector<vector<bool>>& visited, int i, int j, string& word, int k) {
        if (board[i][j] != word[k]) {
            return false;
        } else if (k == word.size() - 1) {
            return true;
        }
        visited[i][j] = true;
        bool result = false;
        for (const auto& dir : directions) {
            int newi = i + dir.first, newj = j + dir.second;
            if (newi >= 0 && newj >= 0 && newi < board.size() && newj < board[0].size()) {
                if (!visited[newi][newj]) {
                    bool flag = check(board, visited, newi, newj, word, k + 1);
                    if (flag) {
                        result = true;
                        break;
                    }
                }
            }
        }
        visited[i][j] = false;
        return result;
    }
    bool exist(vector<vector<char>>& board, string word) {
        vector<vector<bool>> visited(board.size(), vector<bool>(board[0].size(), false));
        for (int i = 0; i < board.size(); i++) {
            for (int j = 0; j < board[0].size(); j++) {
                bool flag = check(board, visited, i, j, word, 0);
                if (flag) {
                    return true;
                }
            }
        }
        return false;
    }
};
```

### 494 目标和

给你一个整数数组 nums 和一个整数 target 。

向数组中的每个整数前添加 '+' 或 '-' ，然后串联起所有整数，可以构造一个 表达式 ：

例如，nums = [2, 1] ，可以在 2 之前添加 '+' ，在 1 之前添加 '-' ，然后串联起来得到表达式 "+2-1" 。 返回可以通过上述方法构造的、运算结果等于 target 的不同 表达式 的数目。

```cpp
class Solution {
private:
    int result = 0;
public:
    void backTraking(vector<int>& nums, int index, int pathSum, int& target) {
        if (index == nums.size()) {
            if (pathSum == target) result++;
            return;
        }

        backTraking(nums, index + 1, pathSum - nums[index], target);
        backTraking(nums, index + 1, pathSum + nums[index], target);
    }
    int findTargetSumWays(vector<int>& nums, int target) {
        backTraking(nums, 0, 0, target);
        return result;
    }
};
```

## 2 排列

使用used数组

### 46 全排列

给定一个不含重复数字的数组 `nums`，返回其 所有可能的全排列 。你可以 **按任意顺序** 返回答案。

```cpp
class Solution {
private:
    vector<vector<int>> result;
    vector<int> path;
public:
    void backTraking(vector<int>& nums, vector<bool>& used) {
        if (path.size() == nums.size()) {
            result.push_back(path);
            return;
        }
        for (int i = 0; i < nums.size(); i++) {
            if (used[i]) continue;
            used[i] = true;
            path.push_back(nums[i]);
            backTraking(nums, used);
            path.pop_back();
            used[i] = false;
        }
    }
    vector<vector<int>> permute(vector<int>& nums) {
        result.clear();
        path.clear();
        vector<bool> used(nums.size(), false);
        backTraking(nums, used);
        return result;
    }
};
```

### 47. 全排列 II

给定一个可包含重复数字的序列 `nums`，**按任意顺序**返回所有不重复的全排列。

```cpp
class Solution {
public:
    vector<vector<int>> result;
    vector<int> path;
    
    void backtracking(vector<int>& nums, vector<bool>& used) {
        if(path.size() == nums.size()) {
            result.push_back(path);
            return;
        }
        for (int i = 0; i < nums.size(); ++i) {
            if (i > 0 && nums[i] == nums[i - 1] && used[i - 1] == false) {
                continue;
            }
            if (used[i] == false) {
                used[i] = true;
                path.push_back(nums[i]);
                backtracking(nums, used);
                path.pop_back();
                used[i] = false;
            }
        }
    }

    vector<vector<int>> permuteUnique(vector<int>& nums) {
        result.clear();
        path.clear();
        sort(nums.begin(), nums.end()); // 排序
        vector<bool> used(nums.size(), false);
        backtracking(nums, used);
        return result;
    }
};
```

## 3 分割

分割回文串

复原IP地址

## 4 子集

### 78 子集

给你一个整数数组 `nums` ，数组中的元素 **互不相同** 。返回该数组所有可能的子集（幂集）。

解集 **不能** 包含重复的子集。你可以按 **任意顺序** 返回解集。

```cpp
class Solution {
private:
    vector<vector<int>> result;
    vector<int> path;

public:
    void backTracking(vector<int>& nums, int startIndex) {
        result.push_back(path);
        for (int i = startIndex; i < nums.size(); i++) {
            path.push_back(nums[i]);
            backTracking(nums, i + 1);
            path.pop_back();
        }
    }

    vector<vector<int>> subsets(vector<int>& nums) {
        result.clear();
        path.clear();
        backTracking(nums, 0);
        return result;
    }
};
```

### 90. 子集 II

给你一个整数数组 nums ，其中可能包含重复元素，请你返回该数组所有可能的子集（幂集）。

解集 不能 包含重复的子集。返回的解集中，子集可以按 任意顺序 排列。

```cpp
class Solution {
public:
    vector<vector<int>> result;
    vector<int> path;

    void backTracking(vector<int>& nums, vector<bool>& used, int startIndex) {
        result.push_back(path);

        for (int i = startIndex; i < nums.size(); i++) {
            // 剪枝 used[i-1] == false 表示 同一层已经使用过
            if (i > 0 && nums[i] == nums[i - 1] && used[i-1] == false) continue;

            path.push_back(nums[i]);
            used[i] = true;
            backTracking(nums, used, i + 1);
            used[i] = false;
            path.pop_back();
        }
    }

    vector<vector<int>> subsetsWithDup(vector<int>& nums) {
        result.clear();
        path.clear();
        vector<bool> used(nums.size(), false);
        sort(nums.begin(), nums.end());
        backTracking(nums, used, 0);
        return result;
    }
};
```

## 5 棋牌