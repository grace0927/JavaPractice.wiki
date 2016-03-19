# Trie

1. [Implement Trie (Prefix Tree)](#implement-trie-prefix-tree)

## Implement Trie (Prefix Tree)
Q: Implement a trie with insert, search, and startsWith methods. You may assume that all inputs are consist of lowercase letters a-z.   
```
class TrieNode {
    char val;
    HashMap<Character, TrieNode> map;
    // Initialize your data structure here.
    public TrieNode() {
        map = new HashMap<>();
    }
    public TrieNode(char a) {
        this.val = a;
        map = new HashMap<>();
    }
}

public class Trie {
    private TrieNode root;

    public Trie() {
        root = new TrieNode();
    }

    // Inserts a word into the trie.
    public void insert(String word) {
        TrieNode pnt = root;
        for(int i=0; i<word.length(); i++) {
            char a = word.charAt(i);
            if(!pnt.map.containsKey(a)) {
                TrieNode node = new TrieNode(a);
                pnt.map.put(a, node);
            }
            pnt = pnt.map.get(a);
        }
        pnt.map.put('#', new TrieNode());
    }

    // Returns if the word is in the trie.
    public boolean search(String word) {
        TrieNode pnt = root;
        for(int i=0; i<word.length(); i++) {
            char a = word.charAt(i);
            if(!pnt.map.containsKey(a)) {
                return false;
            }
            pnt = pnt.map.get(a);
        }
        return pnt.map.containsKey('#');
    }

    // Returns if there is any word in the trie
    // that starts with the given prefix.
    public boolean startsWith(String prefix) {
        TrieNode pnt = root;
        for(int i=0; i<prefix.length(); i++) {
            char a = prefix.charAt(i);
            if(!pnt.map.containsKey(a)) {
                return false;
            }
            pnt = pnt.map.get(a);
        }
        return true;
    }
}

// Your Trie object will be instantiated and called as such:
// Trie trie = new Trie();
// trie.insert("somestring");
// trie.search("key");
```

