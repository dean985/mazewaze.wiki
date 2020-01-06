# Guide through the wiki
This is the program window!


![](https://i.ibb.co/zQNmd7Q/firstpic.png)

Here we will consider two parts of the project:
* Graph making
* Graph algorithms

## Graph Making aka Menu 
### Save Graph & Load Graph 
Powerful tools that allow you to **load a graph** send to you by a friend , for further use!
**Saving your current graph** for a demonstration or sharing it with another friend.
Can also be useful if you created your own graph ( and you are very proud of it !).
 
### Custom Graph 
This option gives you the ability to actually make you own graph in the most convenient way!
_Idea_: Clicking on the screen to create automatically a nodes and edges.
_How to do it?_
Well, After clicking Custom graph a new graph , without nodes, will show. 
* By clicking once on the screen you will _create a new node_.
* By clicking on two separate nodes, you will be _creating an edge_ between them. You will be asked to fill the weight for that edge. If you don't feel like it, push OK - it will generate a number in range of [0,30).`
* You can run our algorithms on your newly created graph!

Limitations:
* If a custom graph has been created, you can save it. But when you'll load it it can't be edited again.
* If you decided to run your algorithms on a custom graph, then the graph can't be edited anymore.
* You are unable to remove an edge or a node.

## Algorithms
When you want to test different algorithms on your graph, you can use any algorithm for as many times you'd like. 
### Is Connected
This option will print out whether you graph is a _connected graph_. A simple yet important information about your graph. If the graph is connected, the other algorithms in our list can be applied. 
### Shortest Path
You can check the shortest path between two nodes in the easiest way possible! 
After clicking the _Shortest Path_ option, You will be asked to choose two nodes. The shortest path will be presented by light blue color! 
### TSP
After clicking this option, you can choose nodes. The output will be shown on the screen in the form of _a>b>c>d_ .



### Notes about algorithms:
* When you start to use your algorithms the graph becomes Read-Only. It can be saved though.
* Before using the algorithms, check your graph is connected. TSP and Shortest Path are applicable only if the graph is connected.




