# Heap

1. [Sliding Window Maximum](#sliding-window-maximum)

## Sliding Window Maximum
Q: Given an array nums, there is a sliding window of size k which is moving from the very left of the array to the very right. You can only see the k numbers in the window. Each time the sliding window moves right by one position. Note:  You may assume k is always valid, ie: 1 ≤ k ≤ input array's size for non-empty array. Follow up: Could you solve it in linear time?   
Deque solution ref: https://leetcode.com/discuss/46578/java-o-n-solution-using-deque-with-explanation      
```
public int[] maxSlidingWindow(int[] nums, int k) {
    if(k==0) {
        return nums;
    }
    int[] res = new int[nums.length-k+1];
    PriorityQueue<Integer> heap = new PriorityQueue<>(k, Collections.reverseOrder());
    for(int i=0; i<nums.length; i++) {
        if(i>=k) {
            res[i-k] = heap.peek();
            heap.remove(nums[i-k]);
        }
        heap.add(nums[i]);
    }
    res[nums.length-k] = heap.peek();
    return res;
}
```



