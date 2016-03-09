#Greedy

1. [Single Number](#single-number)
2. [Single Number II](#single-number-ii)

##Single Number
Q: Given an array of integers, every element appears twice except for one. Find that single one. Note: Your algorithm should have a linear runtime complexity. Could you implement it without using extra memory?   
```
public int singleNumber(int[] nums) {
    int res = 0;
    for(int i=0; i<nums.length; i++) {
        res ^= nums[i];
    }
    return res;
}
```

##Single Number II
Q: Given an array of integers, every element appears three times except for one. Find that single one.   
```
public int singleNumber(int[] nums) {
    int res = 0;
    for(int i=31; i>=0; i--) {
        int mask = 1<<i;
        int tmp = 0;
        for(int a:nums) {
            if((a&mask)!=0) {
                tmp++;
            }
        }
        tmp = (tmp%3==0)?0:1;
        res = (res<<1)+tmp;
    }
    return res;
}
```