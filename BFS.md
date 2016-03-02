# BFS

1. [Binary Tree Level Order Traversal](#binary-tree-level-order-traversal)
2. [Binary Tree Zigzag Level Order Traversal](#binary-tree-zigzag-level-order-traversal)
3. [Maximum Depth of Binary Tree](#maximum-depth-of-binary-tree)
4. [Binary Tree Level Order Traversal II](#binary-tree-level-order-traversal-ii)

## Binary Tree Level Order Traversal
Q: Given a binary tree, return the level order traversal of its nodes' values. (ie, from left to right, level by level).   
```
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> lists = new ArrayList<>();
    if(root==null) {
        return lists;
    }
    LinkedList<TreeNode> queue = new LinkedList<>();
    queue.add(root);
    while(!queue.isEmpty()) {
        List<Integer> list = new ArrayList<>();
        LinkedList<TreeNode> tmp = new LinkedList<>();
        for(TreeNode pnt:queue) {
            list.add(pnt.val);
            if(pnt.left!=null) {
                tmp.add(pnt.left);
            }
            if(pnt.right!=null) {
                tmp.add(pnt.right);
            }
        }
        lists.add(list);
        queue = tmp;
    }
    return lists;
}
```

## Binary Tree Zigzag Level Order Traversal
Q: Given a binary tree, return the zigzag level order traversal of its nodes' values. (ie, from left to right, then right to left for the next level and alternate between).   
```
public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
    List<List<Integer>> lists = new ArrayList<>();
    if(root==null) {
        return lists;
    }
    LinkedList<TreeNode> queue = new LinkedList<>();
    queue.add(root);
    boolean flag = true;
    while(!queue.isEmpty()) {
        List<Integer> list = new ArrayList<>();
        LinkedList<TreeNode> tmp = new LinkedList<>();
        while(!queue.isEmpty()) {
            TreeNode cur = queue.pollLast();
            list.add(cur.val);
            if(flag) {
                if(cur.left!=null) {
                    tmp.add(cur.left);
                }
                if(cur.right!=null) {
                    tmp.add(cur.right);
                }
            } else {
                if(cur.right!=null) {
                    tmp.add(cur.right);
                }
                if(cur.left!=null) {
                    tmp.add(cur.left);
                }
            }
        }
        lists.add(list);
        flag = (flag)?false:true;
        queue = tmp;
    }
    return lists;
}
```

## Maximum Depth of Binary Tree
Q: Given a binary tree, find its maximum depth. The maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.   
```
// BFS
public int maxDepth(TreeNode root) {
    int level = 0;
    
    if(root!=null) {
        LinkedList<TreeNode> list = new LinkedList<>();
        list.add(root);
        list.add(null);
        while(!list.isEmpty()) {
            TreeNode tmp = list.poll();
            if(tmp!=null) {
                if(tmp.left!=null) {
                    list.add(tmp.left);
                }
                if(tmp.right!=null) {
                    list.add(tmp.right);
                }
            } else {
                level++;
                if(!list.isEmpty()) {
                    list.add(null);
                }
            }
        }
    }
    
    return level;
}

// DFS
public int maxDepth(TreeNode root) {
    return root==null? 0 : Math.max(maxDepth(root.left), maxDepth(root.right))+1;
}
```

## Binary Tree Level Order Traversal II
Q: Given a binary tree, return the bottom-up level order traversal of its nodes' values. (ie, from left to right, level by level from leaf to root).   
```
public List<List<Integer>> levelOrderBottom(TreeNode root) {
    List<List<Integer>> lists = new ArrayList<>();
    if(root==null) {
        return lists;
    }
    
    LinkedList<TreeNode> queue = new LinkedList<>();
    queue.add(root);
    while(!queue.isEmpty()) {
        List<Integer> list = new ArrayList<>();
        LinkedList<TreeNode> tmp = new LinkedList<>();
        for(TreeNode node:queue) {
            list.add(node.val);
            if(node.left!=null) {
                tmp.add(node.left);
            }
            if(node.right!=null) {
                tmp.add(node.right);
            }
        }
        lists.add(0, list);
        queue = tmp;
    }
    
    return lists;
}
```


