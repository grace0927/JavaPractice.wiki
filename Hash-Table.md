#Hash Table

1. [Two Sum](##Two Sum)
2. [Longest Substring Without Repeating Characters](##Longest Substring Without Repeating Characters)
3. [Valid Sudoku](##Valid Sudoku)
4. [Group Anagrams](##Group Anagrams)


##Two Sum
Q: Given an array of integers, find two numbers such that they add up to a specific target number.   
A: use HashMap to map value to its index. O(n)   
lookup map for target-value. O(1)   

```
public int[] twoSum(int[] nums, int target) {
  int[] res = new int[2];
  HashMap<Integer, Integer> map = new HashMap<>();
  
  for(int i=0; i<nums.length; i++) {
      if(map.containsKey(target-nums[i])) {
          int idx = map.get(target-nums[i]);
          res[0] = (idx>i)?i+1:idx+1;
          res[1] = (idx>i)?idx+1:i+1;
      }
      map.put(nums[i], i);
  }
  
  return res;
}
```

##Longest Substring Without Repeating Characters    
Q: Given a string, find the length of the longest substring without repeating characters. For example, the longest substring without repeating letters for "abcabcbb" is "abc", which the length is 3. For "bbbbb" the longest substring is "b", with the length of 1.   
A: use hash map to record each character latest index. mark starting point of current substring. calculate length and compare   

```
public int lengthOfLongestSubstring(String s) {
    HashMap<Character, Integer> map = new HashMap<>();
    int len = 0;
    int start = 0;
    
    for(int i=0; i<s.length(); i++) {
        char cur = s.charAt(i);
        if(map.containsKey(cur)) {
            start = Math.max(map.get(cur)+1, start);
        }
        map.put(cur, i);
        len = Math.max(len, i-start+1);
    }
    
    return len;
}
```

##Valid Sudoku
Q: Determine if a Sudoku is valid, according to: Sudoku Puzzles - The Rules. The Sudoku board could be partially filled, where empty cells are filled with the character '.'. A partially filled sudoku which is valid. Note: A valid Sudoku board (partially filled) is not necessarily solvable. Only the filled cells need to be validated.   
```
public boolean isValidSudoku(char[][] board) {
    for(int i=0; i<9; i++) {
        for(int j=0; j<9; j++) {
            if(board[i][j]=='.') {
                continue;
            }
            
            if(!isValid(board, i, j, board[i][j])) {
                return false;
            }
        }
    }
    return true;
}

private boolean isValid(char[][] board, int row, int col, char val) {
    // row check
    for(int i=0; i<9; i++) {
        if(i!=col && board[row][i]!='.' && board[row][i]==val) {
            return false;
        }
    }
    
    // col check
    for(int i=0; i<9; i++) {
        if(i!=row && board[i][col]!='.' && board[i][col]==val) {
            return false;
        }
    }
    
    // block check
    int r1 = (row%3==2)?3:0;
    int r2 = (row%3==0)?0:3;
    int c1 = (col%3==2)?3:0;
    int c2 = (col%3==0)?0:3;
    if(board[row+1-r1][col+1-c1]==val
        || board[row+1-r1][col+2-c2]==val
        || board[row+2-r2][col+1-c1]==val
        || board[row+2-r2][col+2-c2]==val
    ) {
        return false;
    }
    
    return true;
}
```

##Group Anagrams
Q:Given an array of strings, group anagrams together. For example, given: ["eat", "tea", "tan", "ate", "nat", "bat"], Return:   
[   
  ["ate", "eat","tea"],   
  ["nat","tan"],   
  ["bat"]   
]   
Note: For the return value, each inner list's elements must follow the lexicographic order. All inputs will be in lower-case.    
```
public List<List<String>> groupAnagrams(String[] strs) {
    HashMap<String, List<String>> map = new HashMap<>();
    Arrays.sort(strs);
    for(String s:strs) {
        int[] set = new int[26];
        for(int i=0; i<s.length(); i++) {
            set[s.charAt(i)-'a']++;
        }
        String res = Arrays.toString(set);
        if(!map.containsKey(res)) {
            map.put(res, new ArrayList<String>());
        }
        map.get(res).add(s);
    }
    List<List<String>> lists = new ArrayList<>();
    for(String s:map.keySet()) {
        lists.add(map.get(s));
    }
    return lists;
}
```