# 02. Valid Anagram (LC 242)

**LeetCode:** https://leetcode.com/problems/valid-anagram/  |  **Difficulty:** Easy

## ⚡ 10-second revision

- **Question:** Check whether two strings contain exactly the same character counts.
- **Input:** `s = "anagram", t = "nagaram"`
- **Output:** `true`
- **Pattern:** Frequency HashMaps
- **Approach:** Count chars in each string using getOrDefault; compare the maps.
- **Trick:** Two strings are anagrams when character counts match.
- **Complexity:** Time O(n + m); Space O(k).

---

## My full Java solution

```java
class Solution {
    public boolean isAnagram(String s, String t) {
        HashMap<Character, Integer> map1 = new HashMap<>();
        HashMap<Character, Integer> map2 = new HashMap<>();

        for(int i=0;i<s.length(); i++){
            map1.put(s.charAt(i),map1.getOrDefault(s.charAt(i),0)+1);
        }

        for(int i=0;i<t.length();i++){
            map2.put(t.charAt(i),map2.getOrDefault(t.charAt(i),0)+1);
        }
        if(map1.equals(map2)){
            return true;
        }
        return false;
    }
}
```

**Review note:** This is your original body; add `import java.util.*;` in a standalone Java source file outside LeetCode.
