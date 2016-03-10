# Tree

1. [Binary Tree Inorder Traversal](#binary-tree-inorder-traversal)
2. [Binary Tree Preorder Traversal](#binary-tree-preorder-traversal)
3. [Binary Tree Postorder Traversal](#binary-tree-postorder-traversal)

## Binary Tree Inorder Traversal
Q: Given a binary tree, return the inorder traversal of its nodes' values. Note: Recursive solution is trivial, could you do it iteratively?   
```
// recursive
public List<Integer> inorderTraversal(TreeNode root) {
    List<Integer> list = new ArrayList<>();
    
    if(root!=null) {
        if(root.left!=null) {
            list.addAll(inorderTraversal(root.left));
        }
        list.add(root.val);
        if(root.right!=null) {
            list.addAll(inorderTraversal(root.right));
        }
    }
    
    return list;
}
// iteratively
public List<Integer> inorderTraversal(TreeNode root) {
    List<Integer> list = new LinkedList<>();
    HashSet<TreeNode> set = new HashSet<>();
    LinkedList<TreeNode> stack = new LinkedList<>();
    
    if(root!=null) {
        stack.add(root);
        while(!stack.isEmpty()) {
            while(!set.contains(stack.peekLast()) && stack.peekLast().left!=null) {
                set.add(stack.peekLast());
                stack.add(stack.peekLast().left);
            }
            TreeNode tmp = stack.pollLast();
            list.add(tmp.val);
            if(tmp.right!=null) {
                stack.add(tmp.right);
            }
        }
    }
    
    return list;
}
```

##Binary Tree Preorder Traversal
Q: Given a binary tree, return the preorder traversal of its nodes' values.   
```
public List<Integer> preorderTraversal(TreeNode root) {
    LinkedList<TreeNode> stack = new LinkedList<>();
    List<Integer> trvl = new ArrayList<>();
    if(root!=null) {
        stack.add(root);
    }
    while(!stack.isEmpty()) {
        TreeNode tmp = stack.pollLast();
        if(tmp.right!=null) {
            stack.add(tmp.right);
        }
        if(tmp.left!=null) {
            stack.add(tmp.left);
        }
        trvl.add(tmp.val);
    }
    return trvl;
}
```

##Binary Tree Postorder Traversal
Q: Given a binary tree, return the postorder traversal of its nodes' values.   
```
public List<Integer> postorderTraversal(TreeNode root) {
    List<Integer> trvl = new ArrayList<>();
    LinkedList<TreeNode> stack = new LinkedList<>();
    if(root!=null) {
        stack.add(root);
    }
    while(!stack.isEmpty()) {
        TreeNode tmp = stack.pollLast();
        if(tmp.left!=null) {
            stack.add(tmp.left);
        }
        if(tmp.right!=null) {
            stack.add(tmp.right);
        }
        trvl.add(0, tmp.val);
    }
    return trvl;
}
```




