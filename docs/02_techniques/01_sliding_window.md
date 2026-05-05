# 题目汇总

## **3. 无重复字符的最长子串**

给定一个字符串 `s`，请你找出其中不含有重复字符的 **最长子串** 的长度。

```cpp
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        if (s.size() == 0) return 0;
        int maxLength = 0;
        int left = 0;
        unordered_set<int> charSet;
        for (int i = 0; i < s.size(); i++) {
            while (charSet.find(s[i]) != charSet.end()) {
                charSet.erase(s[left]);
                left++;
            }
            maxLength = max(maxLength, i - left + 1); 
            charSet.insert(s[i]);
        }
        return maxLength;
    }
};
```