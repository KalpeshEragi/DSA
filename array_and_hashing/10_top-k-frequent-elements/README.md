# 10. Top K Frequent Elements (LC 347)

**LeetCode:** https://leetcode.com/problems/top-k-frequent-elements/  |  **Difficulty:** Medium

## ⚡ 10-second revision

- **Question:** Return k most frequent values.
- **Input:** `nums = [1,1,1,2,2,3], k = 2`
- **Output:** `[1,2] (any order)`
- **Pattern:** Frequency Map + Buckets
- **Approach:** Count values, bucket by frequency, scan buckets descending.
- **Trick:** Frequency is at most n, so buckets can be indexed by count.
- **Complexity:** Time O(n); Space O(n).

---

## My full Java solution

```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {


        HashMap<Integer, Integer> map = new HashMap<>();

        for (int i = 0; i < nums.length; i++) {
            map.put(nums[i], map.getOrDefault(nums[i], 0) + 1);
        }

        List<List<Integer>> buckets = new ArrayList<>();

        for (int i = 0; i <= nums.length; i++) {
            buckets.add(new ArrayList<>());
        }


        for (int key : map.keySet()) {
            int freq = map.get(key);
            buckets.get(freq).add(key);
        }


        int[] result = new int[k];
        int index = 0;

        for (int i = nums.length; i > 0; i--) {

            List<Integer> bucket = buckets.get(i);

            for (int j = 0; j < bucket.size(); j++) {
                result[index] = bucket.get(j);
                index++;

                if (index == k) {
                    return result;
                }
            }
        }

        return result;
    }
}
```

**Standalone Java:** Add `import java.util.*;` when running outside LeetCode.
