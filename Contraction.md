Welcome to the pgrouting wiki for contraction!

# PLAN feb-4 overall STATUS:________   Completed Date:

## TODO

|TODO | status
| -------------------------------------- | --------- |
| Cleanup includes | --------- |
| Return ostream's | --------- |
| Make the call on directed graph | --------- |
| Make the call on undirected graph| --------- |
| make both calls at the same time | --------- |
## STEPS

 - Cleanup includes
    * delete unused includes in contractGraph_driver.cpp
    * add used includes in contractGraph_driver.cpp
 - Return ostream's
    * var << value
    * Do this whatever the function we are calling.




# TODO COMPLETED feb-2
|TODO | status
| -------------------------------------- | --------- |
| revcost to reverse_cost                | DONE |
| remove has_rcost and add directed flag to the query | DONE |
| Return setof record instead of returning pgr_contracted_blob | DONE |
| Convert integer to int64_t in the C/C++ structures| DONE |
| Convert integer to int64_t where applicable | DONE |
| Typecheck for innersql of contraction query | DONE |
| Return ostringstream to the contraction driver | DONE |
| -------------------------------------- | --------- |


# plan COMPLETED feb-2:
 - git commit -a -m 'saving before generating template'
 - edit create.sh
 - generate files
 - git stash     <--- that will revert the edition on funnyDijkstra
 - after that we work on the files, 
   - like putting the correct names and putting them in the contraction directory
   - add funnyDijkstra to the repo while we work
   - but after all movements are finish you delete it from the repo