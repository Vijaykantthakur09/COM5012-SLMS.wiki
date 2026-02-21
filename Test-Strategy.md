# Test Strategy – Smart Library Management System

## 1. Testing Approach
The system was tested using manual functional testing.
Each functional requirement was tested using valid and invalid inputs to verify:

* Correct rule enforcement

* Proper error handling

* Accurate status updates

* Correct system responses


## 2. Test Cases

**Borrowing Test**

| Test ID | Scenario | Input | Expected Result | Actual Result | Status |
|---------|----------|--------|----------------|---------------|--------|
| T1 | Borrow available book | Book ID = 2 | Book borrowed successfully | Book borrowed and due date set | Pass |
| T2 | Borrow non-existing book | Book ID = 999 | "Book not found" | Correct error displayed | Pass |
| T3 | Borrow 6th book | Borrow 6 books | Borrow limit reached | Correct message shown | Pass |
| T4 | Borrow already borrowed book | Borrow same book twice | Book not available | Correct message shown | Pass |


**Return Test **

| Test ID | Scenario | Input | Expected Result | Actual Result | Status |
|---------|----------|--------|----------------|---------------|--------|
| T5 | Return borrowed book | Book ID = 2 | Book returned, status = Available | Book returned successfully | Pass |
| T6 | Return book not borrowed by member | Book ID not in borrowed list | Error message shown | Correct message displayed | Pass |


**Reservation Test **

| Test ID | Scenario | Input | Expected Result | Actual Result | Status |
|---------|----------|--------|----------------|---------------|--------|
| T7 | Reserve borrowed book | Book ID = 2 | Reservation created for 3 days | Reservation expiry set correctly | Pass |
| T8 | Reserve available book | Book ID = 1 | Reservation denied | Correct message displayed | Pass |
| T9 | Expired reservation | Reservation past 3 days | Status reset to Available | Expired reservation cleared | Pass |



**Search Test **

| Test ID | Scenario | Input | Expected Result | Actual Result | Status |
|---------|----------|--------|----------------|---------------|--------|
| T10 | Search by title | "The Maze Runner" | Book displayed | Book found correctly | Pass |
| T11 | Search by author | "George Orwell" | Matching books displayed | Correct results shown | Pass |
| T12 | Search with no match | "Unknown Book" | No matches found | Correct message displayed | Pass |



**Overdue Test Report **

| Test ID | Scenario | Input | Expected Result | Actual Result | Status |
|---------|----------|--------|----------------|---------------|--------|
| T13 | No overdue books | All books within due date | "No overdue books" message | Correct message shown | Pass |
| T14 | Book overdue | Due date < today | Listed in overdue report | Overdue book displayed | Pass |



## Conclusion

All functional requirements were tested using both valid and invalid inputs.  
The system correctly enforced borrowing limits, book status transitions, reservation rules, and overdue reporting.  
All test cases passed successfully.