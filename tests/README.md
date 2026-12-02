# Test Scripts

These text files contain automated commands for the `--script` mode.

Run a test case with:
    ./main --script tests/case1_book_seats.txt

## Command format
LIST
SHOW <movieId>
SEATS <showtimeId>
BOOK <showtimeId> <customer> <r,c;r,c>
PROCESS
SAVE
EXIT

The expected outputs and actual results for these test cases are documented in the main `TESTING_REPORT.md` file in the root directory.
