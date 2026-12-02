# Self-Learned Topics and Advanced C++ Features

## Part 1: Non-Syllabus Topic — RAII and the Rule of Five (SeatGrid)

### 1. Concept Overview
Resource Acquisition Is Initialization (RAII) is a C++ programming idiom where resource management (like memory allocation) is tied directly to an object's lifetime. The Rule of Five states that if a class defines a destructor, copy constructor, copy assignment operator, move constructor, or move assignment operator, it should explicitly define all five. This ensures safe deep copying and moving of dynamically allocated memory.

### 2. Why It Matters in This Project
In our application, the SeatGrid class manages a dynamic 2D char** array (which represents the seats). Because our Showtime objects (which contain a SeatGrid) are stored inside a std::vector<Showtime>, the vector frequently reallocates memory. If we do not implement deep copying (the Rule of Five), vector reallocation causes shallow copies, leading to double-free errors, segmentation faults, and memory leaks. 

### 3. Implementation Snippets (from src/SeatGrid.cpp)

Destructor: Prevents memory leaks by deleting the dynamic 2D array.
SeatGrid::~SeatGrid() {
    deallocate();
}

Move Constructor: Safely transfers ownership of the char** pointer when the vector reallocates, utilizing noexcept so the vector prefers moving over copying.
SeatGrid::SeatGrid(SeatGrid&& other) noexcept : grid_(other.grid_), rows_(other.rows_), cols_(other.cols_) {
    other.grid_ = nullptr;
    other.rows_ = 0;
    other.cols_ = 0;
}

### 4. Verification
We verified memory safety by compiling the project with strict flags (-pedantic-errors) on the CS Academy Linux server. The implementation was tested by loading the system files, which triggers the vector to move the SeatGrid objects, and no memory errors occurred.

---

## Part 2: Core Data Structure — std::queue (BookingSystem)

In this group project, we utilized std::queue from the C++ Standard Library to manage the booking queue. There are several queue functions we used: front() returns a reference to the frontmost element; empty() returns true if the queue has no elements; pop() removes the frontmost element; and push(val) inserts an element at the back.

### Usage in BookingSystem.h

#include <queue>

private:
    std::vector<Movie> movies_;
    std::queue<Booking> pending_;

A "Booking" queue variable pending_ is created in the private section of the BookingSystem class. 

### Usage in BookingSystem.cpp

std::string BookingSystem::enqueueBooking(const std::string& showtimeId,
                                          const std::string& customer,
                                          const std::vector<std::pair<int,int>>& seats) {
    Booking b;
    b.id = "B" + std::to_string(nextBookingNum_++);
    b.showtimeId = showtimeId;
    b.customer = customer;
    b.seats = seats;
    b.status = BookingStatus::PENDING;

    pending_.push(b);
    return b.id;
}

In the enqueueBooking function, push() is used to insert a booking "b" at the back of pending_. 

std::queue<Booking> temp = pending_;
while (!temp.empty()) {
    Booking b = temp.front();
    bFile << "BOOKING|" << b.id << "|" << b.showtimeId << "|" << b.customer << "|";
    for (size_t i = 0; i < b.seats.size(); ++i) {
        bFile << b.seats[i].first << "," << b.seats[i].second;
        if (i < b.seats.size() - 1) bFile << ";"; 
    }
    bFile << "|" << toString(b.status) << "\n";
    temp.pop();
}

In the saveAll() function, a temporary queue temp is created to copy all elements in pending_. empty() is used to check whether temp is empty to terminate the while loop. front() is used to return the frontmost booking, and pop() removes it after it is stored in the file.
