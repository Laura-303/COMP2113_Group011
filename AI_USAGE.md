# AI Usage Declaration and Log

This document records how AI tools supported the development of the Movie Ticket Booking System. Throughout the project, team members primarily used ChatGPT and DeepSeek to obtain ideas, debug C++ errors, and assist with Git/GitHub collaboration. AI outputs were treated as references, and the team remained responsible for deciding whether they were suitable for the project.

## 1. AI Models and Tools Used

- **DeepSeek / ChatGPT:** Used by the Integration Lead and other team members to discuss general design ideas, explain C++ programming concepts (such as the Rule of Five and `std::queue`), analyze compilation errors, and assist with Git merge conflicts. It was also used to generate file I/O boilerplate code and review the final architecture.
- **Translation Support:** AI tools were used to refine and translate some technical descriptions in the documentation to ensure clarity.

## 2. Prompt History and Workflow Integration

| Development stage | Members | Tools / Models | Prompt summary | Purpose | Outcome / Integration |
|---|---|---|---|---|---|
| Early development | Project team | ChatGPT, DeepSeek | Asked questions about the project goals, the chosen non-syllabus topic (RAII / Rule of Five), and the proposed data structures. | Review the project direction, compare possible approaches, and establish a clearer development plan. | The team used the responses as discussion material and adjusted the task plan and design direction according to the course requirements. |
| Middle development | Integration Lead | ChatGPT, DeepSeek | Provided intermediate designs and code for feedback on feature relationships, data handling (File I/O), and consistency between modules. Asked how to implement a robust parser for `movies.txt`. | Check whether the implementation matched the design and correct syntax errors. | AI-generated boilerplate was manually reviewed, adapted to match our `BookingSystem` class, and compiled before being retained. |
| GitHub collaboration | Integration Lead | ChatGPT, DeepSeek | Asked for guidance on using Git and GitHub for team collaboration, specifically how to resolve merge conflicts and handle empty files pushed by teammates. | Help members understand the collaboration process and keep the repository working. | The guidance was used to resolve complex merge conflicts and restore the working build. |
| Late development | Project team | DeepSeek / ChatGPT | Asked AI to review the project from the perspectives of completeness, boundary cases (double-booking), and invalid input. | Conduct an overall review, broaden the testing approach, and verify that common error cases were covered. | The team manually ran the sample test inputs using `--script` mode and compared the actual output with the expected output. |

## 3. Critical Reflection on Verification

AI tools provided quick feedback from several perspectives and helped the team overcome specific technical hurdles, such as Git merge conflicts and C++ memory management. 

However, AI responses depend heavily on the context provided. A tool may not understand the complete project structure, may suggest code that does not compile under the strict `-pedantic-errors` flag, or may generate outdated Git commands. For this reason, the team did not treat any AI output as an automatically correct answer.

For design and implementation feedback, members evaluated the suggestions against the course requirements and team discussions. For code suggestions, members manually reviewed the logic, compiled the code on the CS Academy Linux server, and tested the edge cases (e.g., invalid seat inputs) to ensure the program would not crash. Only suggestions that passed human review and practical compilation were adopted. The final implementation, tests, and submitted work remained the responsibility of the team.
