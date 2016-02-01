Welcome to the pgrouting wiki for contraction!

#Things todo


|TODO | status
| -------------------------------------- | --------- |
| revcost to reverse_cost                | TODO |
| remove has_rcost and add directed flag to the query | TODO |
| Return setof record instead of returning pgr_contracted_blob | TODO |
| Convert integer to int64_t in the C/C++ structures| TODO |
| Convert integer to int64_t where applicable | TODO |
| Typecheck for innersql of contraction query | TODO |
| Return ostringstream to the contraction driver | TODO |
| -------------------------------------- | --------- |


# plan is:
 - git commit -a -m 'saving before generating template'
 - edit create.sh
 - generate files
 - git stash     <--- that will revert the edition on funnyDijkstra
 - after that we work on the files, 
   - like putting the correct names and putting them in the contraction directory
   - add funnyDijkstra to the repo while we work
   - but after all movements are finish you delete it from the repo
