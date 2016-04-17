#Divide and Conquer

1. [Median of Two Sorted Arrays](#median-of-two-sorted-arrays)
2. [Merge k Sorted Lists](#merge-k-sorted-lists)
3. [Different Ways to Add Parentheses](#different-ways-to-add-parentheses)
4. [Burst Balloons](#burst-balloons)

##Median of Two Sorted Arrays   
Q: There are two sorted arrays nums1 and nums2 of size m and n respectively. Find the median of the two sorted arrays. The overall run time complexity should be O(log (m+n)).   
```
public double findMedianSortedArrays(int A[], int B[]) {
    int lenA = A.length;
  int lenB = B.length;
  
  if((lenA+lenB)%2 != 0) {
    return (double)findMedian(A, B, (lenA+lenB)/2, 0, lenA-1, 0, lenB-1);
  } else {
    return (findMedian(A, B, (lenA+lenB)/2, 0, lenA-1, 0, lenB-1)+findMedian(A, B, (lenA+lenB)/2-1, 0, lenA-1, 0, lenB-1))*0.5;
  }
}

public int findMedian(int A[], int B[], int k, int startA, int endA, int startB, int endB) {
  int lenA = endA-startA+1;
  int lenB = endB-startB+1;
  
  if(lenA == 0) {
    return B[startB+k];
  }
  if(lenB == 0) {
    return A[startA+k];
  }
  if(k == 0) {
    return A[startA]<B[startB]?A[startA]:B[startB];
  }
  
  int midA = lenA*k/(lenA+lenB);
  int midB = k-midA-1;
  
  midA = midA+startA;
  midB = midB+startB;
  
  if(A[midA] > B[midB]) {
    k -= (midB-startB+1);
    endA = midA;
    startB = midB+1;
  } else {
    k -= (midA-startA+1);
    endB = midB;
    startA = midA+1;
  }
  
  return findMedian(A, B, k, startA, endA, startB, endB);
}
```

##Merge k Sorted Lists   
Q: Merge k sorted linked lists and return it as one sorted list. Analyze and describe its complexity.   
heap solution ref: https://leetcode.com/discuss/9279/a-java-solution-based-on-priority-queue   
```
public ListNode mergeKLists(ListNode[] lists) {
    int len = lists.length;
    return mergeTwo(merge(lists, 0, len/2), merge(lists, len/2, len));
}

private ListNode merge(ListNode[] lists, int start, int end) {
    if(end<=start) {
        return null;
    } else if(end-start==1) {
        return lists[start];
    } else if(end-start==2) {
        return mergeTwo(lists[start], lists[start+1]);
    }
    int mid = start+(end-start)/2;
    return mergeTwo(merge(lists, start, mid), merge(lists, mid, end));
}

private ListNode mergeTwo(ListNode one, ListNode two) {
    ListNode head = new ListNode(0);
    ListNode pnt = head;
    while(one!=null && two!=null) {
        if(one.val>two.val) {
            pnt.next = two;
            two = two.next;
        } else {
            pnt.next = one;
            one = one.next;
        }
        pnt = pnt.next;
    }
    while(one!=null) {
        pnt.next = one;
        one = one.next;
        pnt = pnt.next;
    }
    while(two!=null) {
        pnt.next = two;
        two = two.next;
        pnt = pnt.next;
    }
    return head.next;
}
```

##Different Ways to Add Parentheses
Q: Given a string of numbers and operators, return all possible results from computing all the different possible ways to group numbers and operators. The valid operators are +, - and *.   
```
public List<Integer> diffWaysToCompute(String input) {
    int cur=0;
    boolean num = true;
    List<Integer> list = new ArrayList<>();
    
    for(int i=0; i<input.length(); i++) {
        if(input.charAt(i)=='+' || input.charAt(i)=='-' || input.charAt(i)=='*') {
            for(int j:diffWaysToCompute(input.substring(0, i))) {
                for(int k:diffWaysToCompute(input.substring(i+1))) {
                    list.add(op(j, input.charAt(i), k));
                }
            }
            num = false;
        }
    }
    
    if(num) {
        list.add(Integer.parseInt(input.substring(0)));
    }
    
    return list;
}

private int op(int a, char op, int b) {
    int res = 0;
    switch(op) {
        case '+':
            res = a+b;
            break;
        case '-':
            res = a-b;
            break;
        case '*':
            res = a*b;
            break;
    }
    return res;
}
```

##Burst Balloons
Q: Given n balloons, indexed from 0 to n-1. Each balloon is painted with a number on it represented by array nums. You are asked to burst all the balloons. If the you burst balloon i you will get nums[left] * nums[i] * nums[right] coins. Here left and right are adjacent indices of i. After the burst, the left and right then becomes adjacent. Find the maximum coins you can collect by bursting the balloons wisely. Note:  (1) You may imagine nums[-1] = nums[n] = 1. They are not real therefore you can not burst them. (2) 0 ≤ n ≤ 500, 0 ≤ nums[i] ≤ 100   
```
public int maxCoins(int[] nums) {
    int n = nums.length;
    int[][] cache = new int[n][n];
    return helper(nums, cache, 0, n-1);
}

private int helper(int[] nums, int[][] cache, int start, int end) {
    if(start>end) {
        return 0;
    }
    
    if(cache[start][end]>0) {
        return cache[start][end];
    }
    
    for(int i=start; i<=end; i++) {
        int left=(start>0)?nums[start-1]:1;
        int right=(end<nums.length-1)?nums[end+1]:1;
        int prev = helper(nums, cache, start, i-1);
        int next = helper(nums, cache, i+1, end);
        cache[start][end] = Math.max(cache[start][end], prev+next+nums[i]*left*right);
    }
    
    return cache[start][end];
}
```


