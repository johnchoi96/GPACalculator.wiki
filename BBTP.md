# Black Box Testing for memory leaks

 Test ID | Description | Results
--- | --- | ---
Test 1: Start and Quit | Start ./gpa. Type quit. | No issues
Test 2: add a course | Start, add one course, quit. | No issues
Test 3: add multiple course | Start, add 5 courses, quit | No issues
Test 4: remove a course | Start, add one course, remove a course, quit | Valgrind issues
Test 5: remove multiple courses | Start, add 5 courses, remove third course. Type list. Quit | Valgrind issues
Test 6: add and remove all | Start, add 5 courses, remove all individually, quit. | Valgrind issues
Test 7: add and remove all using remove all command | Start, add 5 courses, type remove all, quit | Valgrind issues
