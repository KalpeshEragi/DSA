# 13. Longest Consecutive Sequence (LC 128)

**LeetCode:** https://leetcode.com/problems/longest-consecutive-sequence/  |  **Difficulty:** Medium

## ⚡ 10-second revision

- **Question:** Find longest run of consecutive integer values in unsorted input.
- **Input:** `nums = [100,4,200,1,3,2]`
- **Output:** `4`
- **Pattern:** HashSet
- **Approach:** Put all numbers in set; expand from each sequence start; track maximum.
- **Trick:** Start streaks only where x-1 is absent.
- **Complexity:** Time O(n) expected; Space O(n).

---

## My full Java solution

```java
class Solution {
    public int longestConsecutive(int[] nums) {
        int max = 0;
        HashSet<Integer> set = new HashSet<>();

        for(int i = 0; i < nums.length; i++){
            set.add(nums[i]);
        }

        for(int num : set){

            if(set.contains(num - 1)){
                continue;
            }

            int count = 1;
            int currNum = num;

            while(set.contains(currNum + 1)){
                currNum++;
                count++;
            }

            max = Math.max(count, max);
        }

        return max;
    }
}
```

**Standalone Java:** Add `import java.util.*;` when running outside LeetCode.
