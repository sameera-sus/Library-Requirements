REQ-001 Member registration
Requirement: The system shall allow a visitor to register as a member using name, member ID and email.
Source: Librarian interview
Type: Functional
MoSCoW: Must
Acceptance criteria: A duplicate member ID is rejected; a confirmation email is sent.
Version: 1.0
REQ-002 Member login
Requirement: The system shall allow a registered member to log in with email and password.
Source: Student survey
Type: Functional
MoSCoW: Must
Acceptance criteria: After 3 failed attempts the account is locked for 15 minutes.
Version: 1.0
REQ-003 Catalogue search
Requirement: The system shall allow a member to search the catalogue by title, author or ISBN.
Source: Student survey
Type: Functional
MoSCoW: Must
Acceptance criteria: A partial title returns matching books; no match shows "No results found".
Version: 1.0
REQ-004 Borrow up to 5 books
Requirement: The system shall allow a librarian to record the return of a book and mark it available.
Source: Issue-desk observation
Type: Functional
MoSCoW: Must
Acceptance criteria: After return, the book shows as Available in search.
Version: 1.0
REQ-005 Return a book
Requirement: The system shall allow a librarian to record the return of a book and mark it available.
Source: Issue-desk observation
Type: Functional
MoSCoW: Must
Acceptance criteria: After return, the book shows as Available in search.
Version: 1.0
REQ-006 14-day loan period
Requirement: The system shall set a loan period of 14 days and display the due date.
Source: Library policy document
Type: Functional
MoSCoW: Must
Acceptance criteria: Due date = borrow date + 14 days and is shown on the borrow confirmation.
Version: 1.0
REQ-007 Overdue fines
Requirement: The system shall charge a fine of Rs. 20 per day for each day a book is overdue beyond a 3-day grace period.
Source: Workshop (conflict resolved)
Type: Functional
MoSCoW: Should
Acceptance criteria: Fine = Rs. 20 × (days late − 3), minimum 0. A book 5 days late costs Rs. 40.
Version: 1.0
REQ-007 Overdue fines
REQ-008 Email reminders
Requirement: The system shall email a reminder to the member 2 days before the due date.
Source: Student survey
Type: Functional
MoSCoW: Should
Acceptance criteria: Email is sent 48 hours before the due date.
Version: 1.0
REQ-009 Reserve a book
Requirement: The system shall allow a member to reserve a book that is currently on loan.
Source: Student survey
Type: Functional
MoSCoW: Should
Acceptance criteria: Member is notified when the book is returned; reservation is held for 2 days.
Version: 1.0
Requirement: The system shall allow a member to reserve a book that is currently on loan.
Source: Student survey
Type: Functional
MoSCoW: Should
Acceptance criteria: Member is notified when the book is returned; reservation is held for 2 days.
Version: 1.0
Requirement: The system shall allow a librarian to add, edit and remove catalogue records.
Source: Librarian interview
Type: Functional
MoSCoW: Must
Acceptance criteria: A new record appears in search results immediately after saving.
Version: 1.0
REQ-011 Search performance
Requirement: The system shall display search results within 3 seconds for 95% of queries on a catalogue of up to 50,000 records.
Source: Workshop with IT team
Type: Non-functional
MoSCoW: Should
Acceptance criteria: A load test shows the 95th percentile response time is 3 seconds or less.
Version: 1.0
REQ-012 Book suggestions
Requirement: The system shall suggest up to 5 books based on a member's borrowing history.
Source: Workshop
Type: Functional
MoSCoW: Could
Acceptance criteria: Suggestions exclude books the member already borrowed.
Version: 1.0
REQ-013 Native mobile app
Requirement: The system shall provide a native mobile app.
Source: Student survey
Type: Functional
MoSCoW: Won't (this release)
Acceptance criteria: Not applicable: deferred to a later release.
Version: 1.0

REQ-009 Reserve a book
