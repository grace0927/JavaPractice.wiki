# Tree

1. [Binary Tree Inorder Traversal](#binary-tree-inorder-traversal)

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