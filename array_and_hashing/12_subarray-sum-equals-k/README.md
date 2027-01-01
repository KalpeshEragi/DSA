# 12. Subarray Sum Equals K (LC 560)

**LeetCode:** https://leetcode.com/problems/subarray-sum-equals-k/  |  **Difficulty:** Medium

## ⚡ 10-second revision

- **Question:** Count contiguous subarrays summing to k.
- **Input:** `nums = [1,1,1], k = 2`
- **Output:** `2`
- **Pattern:** Running Sum (brute force); optimal: Prefix Sum + HashMap
- **Approach:** For each start index, extend the subarray and update its running sum; count whenever sum == k.
- **Trick:** Optimal: maintain prefix-sum frequencies starting with `{0:1}`; add `freq(prefix - k)` before recording current prefix.
- **Complexity:** Your code: Time O(n²), Space O(1). Optimal: Time O(n), Space O(n).

---

## My full Java solution

```java
class Solution {
    public int subarraySum(int[] nums, int k) {
        int count = 0 ;
        for(int i = 0 ; i<nums.length ; i++){
            int sum = 0;
            for(int j = i ; j<nums.length ; j++){
                sum+=nums[j];
                if(sum==k){
                    count++;
                }
            }
        }
        return count ; 
    }
}
```

**Review note:** This is the original quadratic solution, which may time out on large inputs. Prefer the prefix-sum HashMap optimization for interviews.
