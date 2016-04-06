# Heap

1. [Sliding Window Maximum](#sliding-window-maximum)
2. [Kth Largest Element in an Array](#kth-largest-element-in-an-array)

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

##Kth Largest Element in an Array
Q: Find the kth largest element in an unsorted array. Note that it is the kth largest element in the sorted order, not the kth distinct element. You may assume k is always valid, 1 ≤ k ≤ array's length.    
quickselect O(n) ref: https://leetcode.com/discuss/36966/solution-explained   
```
// heap
public int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> heap = new PriorityQueue<>(nums.length, Collections.reverseOrder());
    for(int i=0; i<nums.length; i++) {
        heap.add(nums[i]);
    }
    while(k>1) {
        heap.poll();
        k--;
    }
    return heap.poll();
}
// sort
public int findKthLargest(int[] nums, int k) {
    Arrays.sort(nums);
    return nums[nums.length-k];
}
```




