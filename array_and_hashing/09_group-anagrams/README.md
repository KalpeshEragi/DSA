# 09. Group Anagrams (LC 49)

**LeetCode:** https://leetcode.com/problems/group-anagrams/  |  **Difficulty:** Medium

## ⚡ 10-second revision

- **Question:** Group words containing the same characters with the same frequencies.
- **Input:** `strs = ["eat","tea","tan","ate","nat","bat"]`
- **Output:** `[["eat","tea","ate"],["tan","nat"],["bat"]] (any order)`
- **Pattern:** HashMap keyed by sorted characters
- **Approach:** Sort each word's chars for its key; group in map.
- **Trick:** Anagrams have the same sorted-letter signature.
- **Complexity:** Time O(N K log K); Space O(N K).

---

## My full Java solution

```java
class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        HashMap<String, List<String>> map = new HashMap<>();

        for (int i = 0; i < strs.length; i++) {
            char[] chars = strs[i].toCharArray();
            Arrays.sort(chars);
            String sorted = new String(chars);

            if (map.containsKey(sorted)) {
                map.get(sorted).add(strs[i]);
            } else {
                map.put(sorted, new ArrayList<>());
                map.get(sorted).add(strs[i]);
            }
        }

        return new ArrayList<>(map.values());
    }
}
```

**Standalone Java:** Add `import java.util.*;` when running outside LeetCode.
