# Sort

1. [Insertion Sort List](#insertion-sort-list)
2. [Largest Number](#largest-number)


##Insertion Sort List
Q: Sort a linked list using insertion sort.   
```
public ListNode insertionSortList(ListNode head) {
    if(head==null) {
        return null;
    }
    ListNode pnt=head.next;
    head.next=null;
    while(pnt!=null) {
        ListNode tmp = pnt.next;
        pnt.next = null;
        if(pnt.val<head.val) {
            pnt.next = head;
            head = pnt;
        } else {
            ListNode tp=head, pre=tp;
            while(tp!=null && pnt.val>=tp.val) {
                pre = tp;
                tp = tp.next;
            }
            pre.next = pnt;
            pnt.next = tp;
        }
        pnt = tmp;
    }
    return head;
}
```

## Largest Number
Q: Given a list of non negative integers, arrange them such that they form the largest number. For example, given [3, 30, 34, 5, 9], the largest formed number is 9534330. Note: The result may be very large, so you need to return a string instead of an integer.   
```
public String largestNumber(int[] nums) {
    Integer[] arr = new Integer[nums.length];
    for(int i=0; i<nums.length; i++) {
        arr[i] = nums[i];
    }
    Arrays.sort(arr, new Comparator<Integer>() {
        public int compare(Integer a, Integer b) {
            String as = Integer.toString(a);
            String bs = Integer.toString(b);
            return (as+bs).compareTo(bs+as);
        }
    });
    StringBuilder sb = new StringBuilder();
    for(int i=0; i<arr.length; i++) {
        sb.insert(0, arr[i]);
    }
    return (sb.charAt(0)=='0')?"0":sb.toString();
}
```
