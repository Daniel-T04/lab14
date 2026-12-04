## Task 1 Traces


 ## Selection Sort Trace:

* **Initial array: [15, 2, 96, 45, 12, 60]*

* **Pass 1:**


Look to all the array elements 1 through 5 and find the minimum element which is 2 at index 1

Comparisons made in this pass: 5 

Number of comparisons made so far: 5

* **Array after Pass 1: [2, 15, 96, 45, 12, 60]*





* **Pass 2:**

Look array elements from 2 through 5 and find the minimum element which is 12 at index 4.

Comparisons made in this pass: 4 

Number of comparisons made so far: 9 

* **Array after Pass 2: [2, 12, 96, 45, 15, 60]*




* **Pass 3:**

Look the array element from 3 through 5 and find the minimum element which is 15 at index 4.

Comparisons made in this pass: 3

Number of comparisons made so far: 12

* **Array after Pass 3: [2, 12, 15, 45, 96, 60]*




* **Pass 4:**  

Scans the array elements from 4 through 5 and find the minimum element which is 45 at index 3.

Comparisons made in this pass: 2

Number of comparisons made so far: 14

Array after Pass 4: [2, 12, 15, 45, 96, 60]




* **Pass 5:** 

Look at array element index 5 to find the minimum is 60 at index 5 

Comparisons made this pass: 1

Total comparisons made so far: 15

Array after Pass 5: [2, 12, 15, 60, 96]





## Insertion Sort Trace: 


* **Initial Array [15, 2, 96, 45, 12, 60]*

* **Pass 1:** 
*
Compare 2 with 15, because 2 < 12 true, shifts 15 right in index 1.

Moves 2 at index 0

Comparisons made this pass: 1 

Number of comparison made so far: 1

* **Array after Pass 1: [2, 15, 96, 45, 12, 60]*


* **Pass 2:**

Compare 96 with 15, since 96 < 15 is false then compares 64 with 45, no shift needed on the values

Comparisons made this pass: 1 

Number of comparisons made so far: 2

* **Array after Pass 2: [2, 15, 96, 45, 12, 60]*




* **Pass 3:**

Compare 45 with 96, 96 < 45 so true, move 96 to index 3 and 45 compared with 15 is false so no change in order.

Moves 45 at index 2.

Comparisons made this pass: 2

Total comparisons made so far: 4

* **Array after Pass 3: [2, 15, 45, 96, 60]*




* **Pass 4:** 


Compares 96, 45 and 15 right, Stops when comparing against 2.

moves 12 to index 1. 

Comparisons made this pass: 4 

Number of comparisons made so far: 8

* **Array after Pass 4: [2, 12, 15, 45, 96, 60]*




* **Pass 5:** 

Compares 45 and 96 then moves 96 at index 5.

Moves 60 to index 4.

Comparisons made this pass: 2

Total comparisons made so far: 10

* **Array after Pass 5: [2, 12, 15, 45, 60, 96]*




## Binary Search Trace:


The target present in the array elements:


Lets say we are looking for Charlie


Iteration 1: The low = 0, high = 7, so the get the mid = (0 + 7 ) / 2 = 3. Which searches form index 3 (data[3]).


Since Charlie comes before Diana, the update the order by using high = mid - 1 = 2,
 since Charlie is not in this array element, binary search continuing looking for Charlie. 




Iteration 2: The low = 0, high = 2 to get the mid = (0 + 2) / 2 = 1, which searches from index 1 (data[1]).

since Charlie comes after Angelina, we update the low and mid, low = mid + 1 = 2.


if they cannot Charlie, it continues looking in the array.



Iteration 3: low = 2, high = 2 to get the mid = (2 + 2) / 2 = 2, searches form index 2 (data[2]).

It found the Charlie that matches what name the program is looking for Charlie at index 2.





The target not present in the array elements:


Lets say we want to search for Bob.



Iteration 1: low = 0, high = 7 to get the mid = (0 + 7) / 2 = 3, search on index 3 (data[3]).


Since Bob comes before Diana, so updates high = mid - 1 = 2.


So continue the search.


Iteration 2: low = 0, high = 2 to get the mid = (0 + 2) / 2 = 1, which searches from index 1 (data[1]).


Since Bob comes before Angelina , so update the high = mid - 1 = 0.


So continues the search.



Iteration 3: low = 0, high = 0, mid = 0 which searches at Index 0 (data[0]).


Since Bob comes after Alexa, so update the low = mid + 1 = 1?


Continues the search till Termination loop condition low <= high if 1 less than or equal to 0, its false so it would return -1 if not present in the array elements.











 



