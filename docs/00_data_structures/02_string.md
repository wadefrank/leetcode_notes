
# 题目汇总

## 3. 无重复字符的最长子串

给定一个字符串 `s`，请你找出其中不含有重复字符的 **最长子串** 的长度。

### 完整代码

```cpp
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        int result = 0;
        int left = 0;
        unordered_set<int> charSet;
        for (int i = 0; i < s.size(); i++) {
            while (charSet.find(s[i]) != charSet.end()) {
                charSet.erase(s[left]);
                left++;
            }
            charSet.insert(s[i]);
            result = max(result, i - left + 1);
        }
        return result;
    }
};
```


# 796. 旋转字符串

https://leetcode.cn/problems/rotate-string

给定两个字符串, `s` 和 `goal`。如果在若干次旋转操作之后，`s` 能变成 `goal` ，那么返回 `true` 。

`s` 的 **旋转操作** 就是将 `s` 最左边的字符移动到最右边。 

- 例如, 若 `s = 'abcde'`，在旋转一次之后结果就是`'bcdea'` 。

```C++
class Solution {
public:
    bool rotateString(string s, string goal) {
        return s.size() == goal.size() && (s + s).find(goal) != string::npos;
    }
};
```