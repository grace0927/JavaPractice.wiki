# DFS

1. [Same Tree](#same-tree)
2. [Validate Binary Search Tree](#validate-binary-search-tree)
3. [Symmetric Tree](#symmetric-tree)
4. [Construct Binary Tree from Preorder and Inorder Traversal](#construct-binary-tree-from-preorder-and-inorder-traversal)

## Same Tree
Q: Given two binary trees, write a function to check if they are equal or not. Two binary trees are considered equal if they are structurally identical and the nodes have the same value.   
```
public boolean isSameTree(TreeNode p, TreeNode q) {
    if(p==null&&q==null) {
        return true;
    }
    if(p!=null&&q!=null) {
        return (p.val==q.val)&&isSameTree(p.left, q.left)&&isSameTree(p.right, q.right);
    }
    return false;
}
```

## Validate Binary Search Tree
Q: Given a binary tree, determine if it is a valid binary search tree (BST). Assume a BST is defined as follows: The left subtree of a node contains only nodes with keys less than the node's key. The right subtree of a node contains only nodes with keys greater than the node's key. Both the left and right subtrees must also be binary search trees.   
```
public boolean isValidBST(TreeNode root) {
    HashMap<TreeNode, Integer[]> map = new HashMap<>();
    return helper(root, map);
}

private boolean helper(TreeNode root, HashMap<TreeNode, Integer[]> map) {
    if(root==null) {
        return true;
    } else if(root.left==null&&root.right==null) {
        map.put(root, new Integer[]{root.val, root.val});
        return true;
    } else if(root.left==null&&root.right!=null) {
        if(helper(root.right, map) && map.get(root.right)[0]>root.val) {
            map.put(root, new Integer[]{root.val, map.get(root.right)[1]});
            return true;
        }
        return false;
    } else if(root.left!=null&&root.right==null) {
        if(helper(root.left, map) && root.val>map.get(root.left)[1]) {
            map.put(root, new Integer[]{map.get(root.left)[0], root.val});
            return true;
        }
        return false;
    }
    
    if(helper(root.left, map) && helper(root.right, map) 
        && map.get(root.left)[1]<root.val && map.get(root.right)[0]>root.val) {
        map.put(root, new Integer[]{map.get(root.left)[0], map.get(root.right)[1]});
        return true;
    }
    
    return false;
}

// ref: https://leetcode.com/discuss/21411/my-simple-java-solution-in-3-lines
public boolean isValidBSTHelper(TreeNode root, long minVal, long maxVal) {
    if (root == null) return true;
    if (root.val >= maxVal || root.val <= minVal) return false;
    return isValidBST(root.left, minVal, root.val) && isValidBST(root.right, root.val, maxVal);
}

// iterative one ref: https://leetcode.com/discuss/22234/my-java-inorder-iteration-solution
```

##Symmetric Tree
Q: Given a binary tree, check whether it is a mirror of itself (ie, symmetric around its center).   
```
// recursive
public boolean isSymmetric(TreeNode root) {
    if(root==null || compare(root.right, root.left)) {
        return true;
    }
    return false;
}

private boolean compare(TreeNode right, TreeNode left) {
    if(right==null&&left==null) {
        return true;
    } else if(right!=null&&left!=null&&right.val==left.val) {
        return compare(right.left, left.right)&&compare(right.right, left.left);
    }
    
    return false;
}
// iterative
public boolean isSymmetric(TreeNode root) {
    if(root==null) {
        return true;
    }
    LinkedList<TreeNode> left = new LinkedList<>();
    LinkedList<TreeNode> right = new LinkedList<>();
    left.add(root.left);
    right.add(root.right);
    while(!left.isEmpty() && !right.isEmpty()) {
        while(left.peekLast()!=null) {
            left.add(left.peekLast().left);
        }
        left.pollLast();
        while(right.peekLast()!=null) {
            right.add(right.peekLast().right);
        }
        right.pollLast();
        if(left.size()!=right.size()) {
            return false;
        }
        TreeNode l = left.pollLast();
        TreeNode r = right.pollLast();
        if((l!=null&&r==null)||(l==null&&r!=null)) {
            return false;
        }
        while(l!=null&&r!=null) {
            if((l.val!=r.val)||(l.right!=null && r.left==null)||(l.right==null && r.left!=null)) {
                return false;
            } else if(l.right==null&&r.left==null) {
                l=left.pollLast();
                r=right.pollLast();
            } else {
                left.add(l.right);
                right.add(r.left);
                break;
            }
        }
    }
    
    return left.isEmpty()&&right.isEmpty();
}
```

##Construct Binary Tree from Preorder and Inorder Traversal
Q: Given preorder and inorder traversal of a tree, construct the binary tree. You may assume that duplicates do not exist in the tree.   
```
// iterative
public TreeNode buildTree(int[] preorder, int[] inorder) {
    if(preorder.length==0) {
        return null;
    }
    
    HashMap<Integer, Integer> map = new HashMap<>();
    for(int i=0; i<inorder.length; i++) {
        map.put(inorder[i], i);
    }
    
    LinkedList<TreeNode> stack = new LinkedList<>();
    TreeNode root = new TreeNode(preorder[0]);
    stack.add(root);
    for(int i=1; i<preorder.length; i++) {
        TreeNode node = new TreeNode(preorder[i]);
        if(stack.isEmpty()) {
            stack.add(node);
        } else {
            if(map.get(stack.peekLast().val)>map.get(node.val)) {
                stack.peekLast().left=node;
                stack.add(node);
            } else {
                TreeNode tmp = stack.pollLast();
                while(!stack.isEmpty() && map.get(stack.peekLast().val)<map.get(node.val)) {
                    tmp = stack.pollLast();
                }
                tmp.right = node;
                stack.add(node);
            }
        }
    }
    
    return root;
}

// recursive
// ref: https://leetcode.com/discuss/12179/my-accepted-java-solution
public TreeNode buildTree(int[] preorder, int[] inorder) {
    HashMap<Integer, Integer> map = new HashMap<>();
    for(int i=0; i<inorder.length; i++) {
        map.put(inorder[i], i);
    }
    return helper(0, 0, inorder.length, preorder, map);
}

private TreeNode helper(int pnt, int is, int ie, int[] preorder, HashMap<Integer, Integer> map) {
    if(pnt>=map.size() || is>=ie) {
        return null;
    }
    TreeNode root = new TreeNode(preorder[pnt]);
    int idx = map.get(preorder[pnt]);
    root.left = helper(pnt+1, is, idx, preorder, map);
    root.right = helper(pnt+idx-is+1, idx+1, ie, preorder, map);
    return root;
}
```

