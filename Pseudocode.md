# Main program Flow


START 
Create LibrarySystem 
Set MemberId = 1

DISPLAY "SLMS"
DISPLAY Role test using member.role()

LOOP forever 
  DISPLAY menu options (List, Search, Borrow, Return, Reserve, Overdue, Exit)
  End Choice

  IF choice == 0 THEN 
     DISPLAY "Goodbye"
     EXIT LOOP
  ENDIF

  SWITCH choice 
     CASE 1:
          ClearExpiredReservations()
          Print all books
     CASE 2:
          READ keyword
          results = Search(keyword)
          IF results empty THEN display "No matches"
          ELSE print results

     CASE 3:
          READ bookId
          DISPLAY BorrowBook(memberId, bookId)
     
     CASE 4:
          READ bookId 
          DISPLAY ReturnBook(memberId, bookId)

     CASE 5:
          READ bookId
          DISPLAY ReserveBook(bookId)

     CASE 6: 
          overdueList = OverdueReport()
          IF overdueList empty THEN display "No overdue books"
          ELSE print overdueList 

     DEFAULT: 
          DISPLAY "Invalid option"

   ENDSWITCH
ENDLOOP 
END



# LibrarySystem.Search (keyword)

Function Search(keyword)
    keyword = trim(keyword)
    RETURN all books where Title contains keyword OR Author contains 
END FUNCTION



LibrarySystem.BorrowBook (memberID, bookId)

FUNCTION BorrowBook(memberId, bookId)
    ClearExpiredReservations()
    
    member = find member by memberId
    IF member not found THEN RETURN "Member not found"

    IF member borrowedCount >= 5 THEN 
       RETURN "Borrow limit reached (max 5 books)"
    ENDIF

    book = find book by bookId
    IF book not found THEN RETURN "Book not found"

    IF book status != Available THEN 
       RETURN "Book is not available"
    ENDIF 


    book.Borrow(memberId, today)
    member.AddBorrowedBook(bookId)

    Return "Borrowed (due date shown)"
ENd FUNCTION



# LibrarySystem.ReturnBook(memberId, bookId)


FUNCTION ReturnBook(memberId, bookId)
    member = find member by memberId
    IF member not found THEN RETURN "Member not found"

    book = find book by bookId
    IF book not found THEN RETURN "Book not found"

    IF member does not have bookId in borrowed list THEN
        RETURN "This member did not borrow that book"
    ENDIF

    book.Return()
    member.RemoveBorrowedBook(bookId)

    RETURN "Returned"
END FUNCTION


# LibrarySystem.ReserveBook(bookId)

FUNCTION ReserveBook(bookId)
    ClearExpiredReservations()

    book = find book by bookId
    IF book not found THEN RETURN "Book not found"

    IF book status != Borrowed THEN
        RETURN "You can only reserve a book that is currently Borrowed"
    ENDIF

    book.Reserve(today)     // sets ReservedUntil = today + 3 days
    RETURN "Reserved (expiry shown)"
END FUNCTION



# LibrarySystem.OverdueReport()

FUNCTION OverdueReport()
    RETURN all books where:
        status == Borrowed AND dueDate < today
END FUNCTION



# Book.ClearExpiredReservation(today)

FUNCTION ClearExpiredReservation(today)
    IF status == Reserved AND ReservedUntil < today THEN
        status = Available
        ReservedUntil = null
    ENDIF
END FUNCTION
