# Graph

1. [Course Schedule II](#course-schedule-ii)

## Course Schedule II
Q: There are a total of n courses you have to take, labeled from 0 to n - 1. Some courses may have prerequisites, for example to take course 0 you have to first take course 1, which is expressed as a pair: [0,1] Given the total number of courses and a list of prerequisite pairs, return the ordering of courses you should take to finish all courses. There may be multiple correct orders, you just need to return one of them. If it is impossible to finish all courses, return an empty array.    
good dfs solution: https://leetcode.com/discuss/35605/two-ac-solution-in-java-using-bfs-and-dfs-with-explanation   
```
// bfs
public int[] findOrder(int numCourses, int[][] prerequisites) {
    HashMap<Integer, ArrayList<Integer>> graph = new HashMap<>();
    int[] degree = new int[numCourses];
    for(int i=0; i<prerequisites.length; i++) {
        if(!graph.containsKey(prerequisites[i][1])) {
            graph.put(prerequisites[i][1], new ArrayList<>());
        }
        graph.get(prerequisites[i][1]).add(prerequisites[i][0]);
        degree[prerequisites[i][0]]++;
    }
    
    ArrayList<Integer> res = new ArrayList<>();
    LinkedList<Integer> queue = new LinkedList<>();
    for(int i=0; i<numCourses; i++) {
        if(degree[i]==0) {
            queue.add(i);
        }
    }
    while(!queue.isEmpty()) {
        int i = queue.poll();
        res.add(i);
        if(graph.containsKey(i)) {
            for(int j:graph.get(i)) {
                degree[j]--;
                if(degree[j]==0) {
                    queue.add(j);
                }
            }
        }
    }
    
    return (res.size()==numCourses)?convert(res):new int[0];
}

private int[] convert(ArrayList<Integer> res) {
    int n = res.size();
    int[] arr = new int[n];
    for(int i=0; i<n; i++) {
        arr[i] = res.get(i);
    }
    return arr;
}
```



