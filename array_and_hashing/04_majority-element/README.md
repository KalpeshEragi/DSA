# 04. Majority Element (LC 169)

**LeetCode:** https://leetcode.com/problems/majority-element/  |  **Difficulty:** Easy

## ⚡ 10-second revision

- **Question:** Return the value appearing more than half the time (guaranteed to exist).
- **Input:** `nums = [2,2,1,1,1,2,2]`
- **Output:** `2`
- **Pattern:** Boyer-Moore Voting
- **Approach:** Maintain candidate and count; reset at 0; increment for match, decrement otherwise.
- **Trick:** Majority (>n/2) survives pairwise cancellation.
- **Complexity:** Time O(n); Space O(1).

---

## My full Java solution

```java
class Solution {
    public int majorityElement(int[] nums) {
        int candidate=0;
        int count = 0 ;

        for (int i =0;i<nums.length;i++){
            if(count==0){
                candidate=nums[i];
            }

            if(nums[i]==candidate){
                count++;
            }else{
                count--;
            }
        }
        return candidate;
    }
}
```
