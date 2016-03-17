# Math

1. [Reverse Integer](#reverse-integer)
2. [Palindrome Number](#palindrome-number)
3. [Integer to Roman](#integer-to-roman)
4. [Roman to Integer](#roman-to-integer)
5. [Permutation Sequence](#permutation-sequence)
6. [Excel Sheet Column Title](#excel-sheet-column-title)
7. [Excel Sheet Column Number](#excel-sheet-column-number)
8. [Factorial Trailing Zeroes](#factorial-trailing-zeros)

##Reverse Integer   
Q: Reverse digits of an integer.   
Example1: x = 123, return 321   
Example2: x = -123, return -321   
```
public int reverse(int x) {
    long res = 0;
    boolean flag = (x<0)?true:false;
    x = (flag)?-x:x;
    
    while(x>0) {
        res = res*10+(x%10);
        x /= 10;
    }
    
    if(res > Integer.MAX_VALUE) {
        return 0;
    }
    if(-res < Integer.MIN_VALUE) {
        return 0;
    }
    
    return (flag)?(int)-res:(int)res;
}
```

##Palindrome Number   
Q: Determine whether an integer is a palindrome. Do this without extra space.   
A: reverse the number and compare.   
Better Idea:  
ref: https://leetcode.com/discuss/23563/line-accepted-java-code-without-the-need-handling-overflow   
reverse half of the number and compare.   
```
public boolean isPalindrome(int x) {
    long res = reverse(x);
    if(res>Integer.MAX_VALUE || res<Integer.MIN_VALUE) {
        return false;
    }
    return ((int)res==x);
}

public long reverse(int x) {
    long res = 0;
    while(x>0) {
        res = res*10+(x%10);
        x /= 10;
    }
    return res;
}
```

##Integer to Roman   
Q: Given an integer, convert it to a roman numeral. Input is guaranteed to be within the range from 1 to 3999.   
```
public String intToRoman(int num) {
    HashMap<Integer, Character> map = new HashMap<>();
    char[] vals = new char[]{'I', 'V', 'X', 'L', 'C', 'D', 'M'};
    int[] keys = new int[] {1, 5, 10, 50, 100, 500, 1000};
    for(int i=0; i<keys.length; i++) {
        map.put(keys[i], vals[i]);
    }
    
    StringBuilder sb = new StringBuilder();
    int[] base = new int[]{1000, 100, 10, 1};
    
    for(int i=0; i<4; i++) {
        int b = base[i];
        int m = num/b;
        while(m>0) {
            if(m==9) {
                num -= 9*b;
                sb.append(map.get(b));
                sb.append(map.get(b*10));
                m-=9;
            } else if(m==4) {
                num -= 4*b;
                sb.append(map.get(b));
                sb.append(map.get(b*5));
                m-=4;
            } else if(m>=5) {
                num -= 5*b;
                sb.append(map.get(b*5));
                m-=5;
            } else {
                num -= 1*b;
                sb.append(map.get(b));
                m--;
            }
        }   
    }
    
    return sb.toString();
}
```

##Roman to Integer   
Q: Given a roman numeral, convert it to an integer. Input is guaranteed to be within the range from 1 to 3999.   
```
public int romanToInt(String s) {
    int res = 0;
    for(int i=0; i<s.length(); i++) {
        switch(s.charAt(i)) {
            case 'M':
                res += 1000;
                break;
            case 'D':
                res += 500;
                break;
            case 'C':
                if(i+1<s.length() && (s.charAt(i+1)=='M' || s.charAt(i+1)=='D')) {
                    res -= 100;
                } else {
                    res += 100;
                }
                break;
            case 'L':
                res += 50;
                break;
            case 'X':
                if(i+1<s.length() && (s.charAt(i+1)=='L' || s.charAt(i+1)=='C')) {
                    res -= 10;
                } else {
                    res += 10;
                }
                break;
            case 'V':
                res += 5;
                break;
            case 'I':
                if(i+1<s.length() && (s.charAt(i+1)=='V' || s.charAt(i+1)=='X')) {
                    res -= 1;
                } else {
                    res += 1;
                }
                break;
        }
    }
    return res;
}
```

##Permutation Sequence   
Q: The set [1,2,3,…,n] contains a total of n! unique permutations. Given n and k, return the kth permutation sequence. Note: Given n will be between 1 and 9 inclusive.   
```
public String getPermutation(int n, int k) {
    int[] res = new int[n];
    ArrayList<Integer> list = new ArrayList<>();
    for(int i=0; i<n; i++) {
        res[i] = i+1;
        res[i] *= (i>0)?res[i-1]:1;
        list.add(i+1);
    }
    
    k--;
    k %= res[n-1];
    StringBuilder sb = new StringBuilder();
    for(int i=n-2; i>=0; i--) {
        int idx = k/res[i];
        sb.append(list.get(idx));
        list.remove(idx);
        k %= res[i];
    }
    sb.append(list.get(0));
    
    return sb.toString();
}
```

##Excel Sheet Column Title
Q: Given a positive integer, return its corresponding column title as appear in an Excel sheet.   
```
public String convertToTitle(int n) {
    StringBuilder sb = new StringBuilder();
    while(n>0) {
        sb.insert(0, (char)('A'+(n-1)%26));
        n = (n-1)/26;
    }
    return sb.toString();
}
```

##Excel Sheet Column Number
Q: Given a column title as appear in an Excel sheet, return its corresponding column number.   
```
public int titleToNumber(String s) {
    int base=1, res=0;
    for(int i=s.length()-1; i>=0; i--) {
        res += (s.charAt(i)-'A'+1)*base;
        base *= 26;
    }
    return res;
}
```

##Factorial Trailing Zeroes
Q: Given an integer n, return the number of trailing zeroes in n!. Note: Your solution should be in logarithmic time complexity.   
```
public int trailingZeroes(int n) {
    long base=5, res=0;
    while(n/base!=0) {
        res += (n/base);
        base *= 5;
    }
    return (int)res;
}
```

