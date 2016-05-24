Welcome to the pgrouting wiki for contraction!

#Table of Contents
 - [Biography](#biography)
 - [Project](#project)
 - [Plans](#plans)
 - [Status Reports](#status-reports)
 - [Related Work](#related-work)
 - [References](#references)


##Biography
* Name:​ Rohith Reddy
* Country: ​India
* School: International Institute Of Information Technology, Hyderabad
* Degree: B.Tech in CSE and MS by Research in CSE
* Email: ​rohithreddy2219@gmail.com

##Project
- [Project Proposal](https://storage.googleapis.com/summerofcode-prod.appspot.com/gsoc/core_project/doc/1458925699_Gsoc16Proposal.pdf?Expires=1464085216&GoogleAccessId=summerofcode-prod%40appspot.gserviceaccount.com&Signature=5TmF4nzWKLak6bkdK7xa4PxJJhtZsCV%2FZce5wUyOyDvGC3%2FEeSY3mBL%2FKIoYnFvYxOjxMTWlYVYMWt%2Bbyz1JQ53QQlQ9MUumZkFqIReqLRa0PiWzX5tlXUixs%2BwIotskxicxmt2FUW3D%2FGlCER1WHix3Z5m0xUxTcstoPPJdVliSbZdQH%2FXRgV9ou4EJ1yUrET6pd5E2kmzgpCxoXUoqgau8IH2u%2FZxxxSEJwHzDgesOxEDeDNJnf35nlN1ufzN3VICNtpFh3bUTUjg5ryY1WHMI%2BW4yFK3NsDRqhBmIGl3i33hxXhyRogM%2FuaplDQ6NVowehmVBgJBVC2CcG0c9uA%3D%3D)
- [Repository](https://github.com/pgRouting/pgrouting/tree/gsoc-ch)

##Plans
###Community Bonding
   * [May-17](#may-17)
   * [May-7](#may-7)
   * [April-24](#april-24)

###Before Community Bonding
   * [March-29](#march-29)
   * [March-3](#march-3)
   * [Feb-9](#feb-9)  
   * [Feb-4](#feb-4)
   * [Feb-2](#feb-2)



###Period-1 
   * [May-24](#may-24)
###Period-2

##Status Reports

##Related Work
  - I studied the algorithms explained in the [video](https://www.youtube.com/watch?v=eidEEmGLQcU) and also implemented some of the algorithms explained in the video with the help of code samples in a [repository](https://github.com/sankepallyrohithreddy/StlAlgorithms)  

##References
 - CppCon 2015: Michael VanLoon “STL Algorithms in Action” https://www.youtube.com/watch?v=eidEEmGLQcU
 - Bjarne Stroustrup - The Essence of C++ https://www.youtube.com/watch?v=86xWVb4XIyE
 - Bjarne Stroustrup - C++11 Style https://www.youtube.com/watch?v=0iWb_qi2-uI
 - Google C++ Styleguide - https://google.github.io/styleguide/cppguide.html

##Detailed Plans

###May-24
* Plan date: 24/05/2016
* overall STATUS: PENDING
* Completed Date:

|TODO | status
| -------------------------------------- | --------- |
| Design Vertex Class | --------- |
| Design Edge Class | --------- |
| Read about different ways of storage in postgresql | --------- |

###May-17
* Plan date: 17/05/2016
* overall STATUS: COMPLETED
* Completed Date: 23/05/2016

|TODO | status
| -------------------------------------- | --------- |
| Experiment with the base graph and see how it works | DONE |
| Read and understand the changes done to the base graph class  | DONE |
| Read and understand the new classes implemented namely xy_vertex, xy_edge  | DONE |

### STEPS
- Experiment with the base graph:
    * Create a new branch named ch/newclasses.
    * Make new vertex and edge class.
    * Pass them as templates to the base graph class and see how it works.

###May-7
* Plan date: 07/05/2016
* overall STATUS: COMPLETED
* Completed Date: 16/05/2016

|TODO | status
| -------------------------------------- | --------- |
| Lesson, how to propagate the changes in main repo to you fork's branch  | DONE |
| Learn how to use "git stash" command  | DONE |
| GITTER Discussion on Base Graph  | DONE |
| Working on Issue #555  | TRANSFERRED BY REQUEST TO OTHER DEVELOPER (@cvvergara) |

###April-24
* Plan date: 24/04/2016
* overall STATUS: COMPLETED
* Completed Date: 06/05/2016

|TODO | status
| -------------------------------------- | --------- |
| Read the documentation of Base graph class  | DONE |
| Setting up the development environment | DONE |
| Add links to the codes described in the videos  | DONE |


###March-29
* Plan date: 29/03/2016 
* overall STATUS: COMPLETED
* Completed Date: 23/04/2016

## TODO

|TODO | status
| -------------------------------------- | --------- |
| C++ Add a function that returns the set of adjacent vertices | DONE |
| C++ Add a function to the contraction graph class which tells us the connectivity of a vertex | DONE |
| C++ Change sql vertices to an array of forbidden vertices | DONE |
| C++ Perform unit tests on dead end vertices | DONE |
| C++ Change the vertex class and the edge class | DONE |
| C++ Change std::map<int64_t, Edge> removed_edges_c to  std::deque<Edge> removed_edges_c | DONE |
| C++ Add is_dead_end() function to the pgr_contract class | DONE |
| C++ Add getDeadEndSet() function to the pgr_contract class | DONE |
| C++ Add disconnectVertex(V v) function to the pgr_contract class | DONE |
| C++ Add documentation to the Identifier class | DONE |
| C++ Identifiers class +, -, *, == | DONE |
| C++ Make the Contraction_types class | DONE |
| C++ Change names of file with upper case to a name without uppercase | DONE |
| C++ Change class and variables names according to google cpp style | DONE |
| C++ Remove cpp lint errors on the Identifiers class | DONE |

## STEPS

Pgr_contract::disconnectVertex(V v) {
pgassert(is_connected(v));
pgassert(is_dead_end(v));

<do some bookkeeping>
pgr_connectionGraph.disconnect_vertex ( v );

pgassert(!is_connected(v));
}

Pgr_contract::getDeadEndSet(mygraph g) {
cycle the Vertices, and use 
is_dead_end(v);
when true it add is to the Identifiers Set
and return the set;
}

bool is_dead_end(v) {
return dead_end_vertices.has(v)
}

Vertex_c {
id,removed_vertices = {}
}

Edge_c {
id,removed_vertices = {}
}

###March-3
* Plan Date: 03/03/2016
* overall STATUS: COMPLETED
* Completed Date: 29/03/2016

###TODO

|TODO | status
| -------------------------------------- | --------- | 
| C++ Addition of "removed" flag to the Vertex_c class to assess its logical removal | DONE |
| C++ Check that contraction_order elements are valid  | DONE |
| C++ Check that max_cycles is atleast one  | DONE |
| C++ Comment about the public functions used  | DONE |
| C++ Surround  the functions used for linear contraction with #if 0  #endif  | DONE |
| C++ Implement "<<" operator for the base graph  | DONE |

###STEPS
  contract(v1,v2): v2 is being contracted to v1

- Preconditions of contraction:
    * assert( v1.isNotLogicallyDeleted());
    * assert( v2.isNotLogicallyDeleted());

- Postconditions of contraction:
    * assert(v1.isLogicallyDeleted());
    * assert(v2.isNotLogicallyDeleted());
    * assert(v2.hasInRemovedVertices(v1));
    * debugVertex = v1.removedVertices;
    * assert(v2.hasAllRemovedVerticesof(debugVertex));

###Feb-9
* overall STATUS:__________ 
* Completed Date:

###TODO

|TODO | status
| -------------------------------------- | --------- |
| Test contraction on sample data(graph #1,graph #2,graph #3,graph #4),starting from different points and verify the results | DEFERRED |
| Make the call on directed graph | DEFERRED |
| Make both calls at the same time | DEFERRED |
| Check the style: pgr_contract.hpp | DEFERRED |
| Wrapping the functions into pgr_contract class | DONE |
| Add a new class which serves as a baseGraph for contraction | DONE |


###STEPS

- Add a new class which serves as a baseGraph for contraction:
    * make a fresh copy of baseGraph into pgr_contractionGraph.hpp.
    * make a diff of the "baseGraph.hpp" you were using before tying to glue with pgr_contractionGraph.hpp
    * If you modified a function, then add the function with a different name in pgr_contractionGraph.hpp
    * and use the function with the modified name 

- Testing contraction on sample data
    * start with small graphs(from a graph size of one edge).
    * do it by hand and verify it with the output of the algorithm.
    * Do the same with the four graphs(graph #1,graph #2,graph #3,graph #4) of the sample data and verify the     same

###Feb-4
* Plan Date: 04/02/2016
* overall STATUS: COMPLETED
* Completed Date: 09/02/2016

###TODO

|TODO | status
| -------------------------------------- | --------- |
| Make the call on directed graph | DEFERRED |
| Make both calls at the same time | DEFERRED |
| Cleanup includes | DONE |
| Return ostream's | DONE |
| Make the call on undirected graph| DONE |
| Check the style: contractGraph.c | DONE |
| Check the style: contractGraph_driver.h | DONE |
| Check the style: contractGraph_driver.cpp | DONE |
| https://github.com/pgRouting/pgrouting/pull/483/files | DONE |

###STEPS

 - Cleanup includes
    * delete unused includes in contractGraph_driver.cpp
    * add used includes in contractGraph_driver.cpp
 - Return ostream's
    * var << value
    * Do this whatever the function we are calling.
 - Check style
```
tools/cpplint.py src/contraction/src/contractGraph.c
```
 - Clean style do necessary steps to delete this kind of errors:
    * Line ends in whitespace.
    * Should have a space between // and comment
    * Lines should be <= 80 characters long  
    * Missing space before ( 
  - the errors about include order, please ignore
  - th Using C-style cast error on C file ignore, but please fix on C++




###Feb-2
* Plan Date: 02/02/2016
* overall STATUS: COMPLETED
* Completed Date: 03/02/2016

###TODO

|TODO | status
| -------------------------------------- | --------- |
| revcost to reverse_cost                | DONE |
| remove has_rcost and add directed flag to the query | DONE |
| Return setof record instead of returning pgr_contracted_blob | DONE |
| Convert integer to int64_t in the C/C++ structures| DONE |
| Convert integer to int64_t where applicable | DONE |
| Typecheck for innersql of contraction query | DONE |
| Return ostringstream to the contraction driver | DONE |
| git commit -a -m 'saving before generating template'| DONE |
| edit create.sh | DONE |
| generate files | DONE |
| git stash     <--- that will revert the edition on funnyDijkstra | DONE |
| generate files | DONE |
| putting the correct names and putting them in the contraction directory | DONE |
| add funnyDijkstra to the repo while we work | DONE |
| but after all movements are finish you delete it from the repo | DONE |
