##My initial plan
* Design and implement a function to expand the contracted graph, for testing purpose.

##What did I do this week?
* Getting familiar with pl/pgsql.
* Signature change of the contraction function.
  - Updated the code to store contracted vertices in an array instead of a string.
  - Updated the code to add the cost column to the output of the contraction query.
* Wrote a pl/pgsql script which expands the contracted graph.
* Update the pgTap tests due to change in the function signature.

##What will I be working on next week?
* Write the user documentation of the classes implemented so far.

##Did I meet with any stumbling blocks?
* I faced an issue in comparing arrays while adjusting the pgTap tests to the latest signature. My mentor Vicky Vergara helped me resolve the issue. 
* At the moment I’m not blocked.