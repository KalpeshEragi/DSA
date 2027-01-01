# 01. Contains Duplicate (LC 217)

**LeetCode:** https://leetcode.com/problems/contains-duplicate/  |  **Difficulty:** Easy

## ⚡ 10-second revision

- **Question:** Check if any integer occurs at least twice.
- **Input:** `nums = [1,2,3,1]`
- **Output:** `true`
- **Pattern:** HashSet
- **Approach:** Scan values; insert into HashSet; return true on repeat.
- **Trick:** If set.add(x) returns false, x already exists.
- **Complexity:** Time O(n); Space O(n).

---

## My full Java solution

```java
import java.util.*;
class Solution {
    public boolean containsDuplicate(int[] nums) {
        HashSet<Integer> set = new HashSet<>();
        for(int i =0;i<nums.length;i++){
            if(!set.add(nums[i])){
                return true;
            }else{
                set.add(nums[i]);
            }
            
        }
        return false;
    }
}
```

**Review note:** The second `set.add(nums[i])` in `else` is redundant because the condition already added that element. Kept unchanged above to preserve your code.
