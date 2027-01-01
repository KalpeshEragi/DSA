# 08. Intersection of Two Arrays (LC 349)

**LeetCode:** https://leetcode.com/problems/intersection-of-two-arrays/  |  **Difficulty:** Easy

## ⚡ 10-second revision

- **Question:** Return distinct numbers present in both arrays.
- **Input:** `nums1 = [1,2,2,1], nums2 = [2,2]`
- **Output:** `[2]`
- **Pattern:** HashSet
- **Approach:** Build a set from nums1; append matches from nums2 to a list, then remove each matched value.
- **Trick:** Removing each match prevents duplicate output.
- **Complexity:** Time O(n + m) expected; Space O(n) auxiliary, where n = nums1.length.

---

## My full Java solution

```java
import java.util.*;



class Solution {
    public int[] intersection(int[] nums1, int[] nums2) {
        Set<Integer> set = new HashSet<>();
        ArrayList<Integer> list = new ArrayList<>();

        for( int i =0 ; i<nums1.length ; i++){
            set.add(nums1[i]);
        }

        for(int i = 0 ; i<nums2.length ; i++){
            if(set.contains(nums2[i])){
                list.add(nums2[i]);
                set.remove(nums2[i]);
            }
        }

        int[] arr = new int[list.size()];

        for (int i = 0; i < list.size(); i++) {
            arr[i] = list.get(i);
        }

        return arr;
    }
}
```
