# Black Box Testing for memory leaks

 Test ID | Description | Results
--- | --- | ---
Test 1: Start and Quit | Start ./gpa. Type quit. | No issues
Test 2: add a course | Start, add one course, quit. | Conditional jump caused by uninitialized variable
Test 3: add multiple course | Start, add 5 courses, quit | TBD
Test 4: remove a course | Start, add one course, remove a course, quit | TBD
Test 5: remove multiple courses | Start, add 5 courses, remove third course. Type list. Quit | TBD
Test 6: add and remove all | Start, add 5 courses, remove all individually, quit. | TBD
Test 7: add and remove all using remove all command | Start, add 5 courses, type remove all, quit | TBD
