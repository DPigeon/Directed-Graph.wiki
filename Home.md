# Summary

This project was made with a a team member at my school. It can be improved in a lot of ways.

* <a href="#description">Description</a>
* <a href="#diagram">Member Function Diagram</a>
* <a href="#run">Running the Program</a>

## <a id="description">Description</a>
At least 3 techniques were used for this project. First of all, the template technique was used within all our classes. In fact, the class Node has a value and it can be of any type. This template value was called ‘T’. Thus, in the Driver file, every class is using the T type value as an integer to tell us that we are using integers. Second of all, exception handling was used in the addNode and the addEdge methods. In the addNode method, the try-catch exception looks if the size of the node list of the graph is less than 100. Here, the limit can be changed to anything. We simply decided that the limit would 100 in this case. If the list is bigger than 100, it will throw exception and stop the program. In the addEdge method, the try-catch exception looks if there are less than 2 nodes in the node list because we cannot add an edge if there are less than 2 nodes in a graph. If the list is less than 2, then it will throw exception and stops the program. Afterwards, operator overloading was used with the output stream ‘<<’ operator. It is used in all classes to display the information. It will display the node, edge and graph’s information. It will also display the path for a directed or undirected graph. Finally, inheritance was used with DirectGraph and UnDirectedGraph classes being the derived classes of the base class Graph. When a Directed Graph or an Undirected Graph is initialized, it will take the Graph’s information by simply initializing it with member initialization in the constructor and the copy constructor.

## <a id="diagram">Member Function Diagram</a>

![The Member Function Diagram](https://i.imgur.com/Q7JBbLs.png)

## <a id="run">Running the Program</a>

First off, you can create nodes.

![1](https://user-images.githubusercontent.com/37888675/45828289-2e3b8800-bcc6-11e8-9997-4380e9e08227.png)


You can also create edges.

![2](https://user-images.githubusercontent.com/37888675/45828341-4f03dd80-bcc6-11e8-820c-0668ed2058c8.png)


Then, you can add edges and nodes to the graph. You can list, remove and see if there are duplicates in the lists.

![3](https://user-images.githubusercontent.com/37888675/45828433-84103000-bcc6-11e8-81ad-a22d6e6469c7.png)


Next, graphs can be Directed. The path can be shown directly on the next picture.

![4](https://user-images.githubusercontent.com/37888675/45828489-a30ec200-bcc6-11e8-89cd-8cfe6b40abab.png)


Finally, graphs can also be Undirected. 

![5](https://user-images.githubusercontent.com/37888675/45828520-b883ec00-bcc6-11e8-8764-66b4065222db.png)