#Greedy

1. [Jump Game](#jump-game)
2. [Jump Game II](#jump-game-ii)
3. [Best Time to Buy and Sell Stock II](#best-time-to-buy-and-sell-stock-ii)

##Jump Game   
Q: Given an array of non-negative integers, you are initially positioned at the first index of the array. Each element in the array represents your maximum jump length at that position. Determine if you are able to reach the last index. For example:A = [2,3,1,1,4], return true.A = [3,2,1,0,4], return false.   
```
public boolean canJump(int[] nums) {
    int max=0, pnt=0;
    
    while(pnt<=max) {
        max = Math.max(max, pnt+nums[pnt]);
        if(max>=nums.length-1) {
            return true;
        }
        pnt++;
    }
    
    return false;
}
```

##Jump Game II   
Q: Given an array of non-negative integers, you are initially positioned at the first index of the array. Each element in the array represents your maximum jump length at that position. Your goal is to reach the last index in the minimum number of jumps.   
For example:   
Given array A = [2,3,1,1,4]   
The minimum number of jumps to reach the last index is 2. (Jump 1 step from index 0 to 1, then 3 steps to the last index.)   
```
public int jump(int[] nums) {
    int step=0, max=0, prev=0;
    
    for(int i=0; i<nums.length-1; i++) {
        if(i>prev) {
            step++;
            prev = max;
        }
        int reach = i+nums[i];
        if(reach>=nums.length-1) {
            return step+1;
        }
        max = Math.max(max, reach);
    }
    
    return step;
}
```

##Best Time to Buy and Sell Stock II
Q: Say you have an array for which the ith element is the price of a given stock on day i. Design an algorithm to find the maximum profit. You may complete as many transactions as you like (ie, buy one and sell one share of the stock multiple times). However, you may not engage in multiple transactions at the same time (ie, you must sell the stock before you buy again).   
```
public int maxProfit(int[] prices) {
    int profit = 0;
    for(int i=1; i<prices.length; i++) {
        profit += Math.max(prices[i]-prices[i-1], 0);
    }
    return profit;
}
```


