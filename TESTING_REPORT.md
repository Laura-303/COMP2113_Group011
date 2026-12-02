# System Testing Report

## 1. Test Strategy and System Test Design
Our testing strategy focuses on verifying both standard user workflows and edge cases (boundary conditions). To ensure reproducible and deterministic tests, we utilized our custom `--script` command-line argument. This allows the program to read commands from a text file line-by-line rather than requiring manual user input. 

We divided our testing into four main categories:
1. Standard Workflow (Happy Path): Verifying that standard booking and queue processing works.
2. Concurrency / Double Booking: Verifying that the FIFO `std::queue` prevents two users from booking the same seat.
3. Boundary Conditions & Invalid Inputs: Verifying that the program safely handles out-of-bounds seat coordinates and non-numeric inputs without crashing.
4. File Persistence: Verifying that the state is correctly saved to `movies.txt` and `bookings.txt` and loaded upon restart.

## 2. Comprehensive Test Cases

### TC01: Standard Booking & FIFO Queue
*   **Input Sequence:** `BOOK S001 Alice 0,0`, `BOOK S001 Bob 0,1`, `PROCESS`, `PROCESS`
*   **Expected Output:** The queue processes Alice first, then Bob. Both are confirmed.
*   **Actual Output:** 
    Enqueued booking B1 for Alice
    Enqueued booking B2 for Bob
    [QUEUE] Processing Alice's booking (B1)...
      -> Status: CONFIRMED
    [QUEUE] Processing Bob's booking (B2)...
      -> Status: CONFIRMED
*   **Status:** Pass

### TC02: Double Booking Prevention (Waitlist Logic)
*   **Input Sequence:** `BOOK S001 Charlie 1,1`, `BOOK S001 David 1,1`, `PROCESS`, `PROCESS`
*   **Expected Output:** Charlie is confirmed. When David's booking is processed, the system detects the seat is already taken and waitlists him.
*   **Actual Output:** 
    Enqueued booking B1 for Charlie
    Enqueued booking B2 for David
    [QUEUE] Processing Charlie's booking (B1)...
      -> Status: CONFIRMED
    [QUEUE] Processing David's booking (B2)...
      -> Status: WAITLISTED (Seats no longer available)
*   **Status:** Pass

## 3. Boundary Conditions, Invalid Inputs, and File Persistence

### Boundary Conditions & Invalid Inputs
We specifically tested the robustness of our input parsing and memory access to ensure the program does not crash.
*   **Invalid Characters:** We tested inputting `hello` instead of a seat coordinate. The `try-catch` block in our `parseSeats` function caught the `std::invalid_argument` exception.
    *   *Actual Output:* `[Error] Invalid seat format. Please use numbers (e.g., 0,1;0,2).`
*   **Negative Coordinates:** We tested inputting `-1,2`. Our validation check caught this before trying to access memory.
    *   *Actual Output:* `[Error] Seat numbers cannot be negative.`
*   **Out-of-Bounds Coordinates:** Our `SeatGrid::isValid(r, c)` function checks if the row and column are within the dynamically allocated `char**` array boundaries. If a user inputs `99,99`, the system safely rejects it rather than causing a segmentation fault.

### File Persistency Verification
To verify File I/O, we performed the following steps:
1. Booked a seat (0,0) for Alice on Showtime S001.
2. Selected `SAVE` (or Option 5 in the interactive menu).
3. Exited the program completely.
4. Inspected `data/movies.txt` manually to confirm the `X` was written to the first seat of S001.
5. Relaunched the application. The `loadAll()` function successfully parsed the text file, recreated the `SeatGrid`, and restored the `X` state.

*   **Status:** Pass

## 4. Visual Proof of Execution

Below is a screenshot of the automated test script (`case2_queue.txt`) running, demonstrating the FIFO queue in action:

<img width="576" height="169" alt="visual_proof" src="https://github.com/user-attachments/assets/9c262849-f356-4016-995e-5646116d1877" />
