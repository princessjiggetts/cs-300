# cs-300
Runtime and memory analysis of data structures plus a C++ program that loads, sorts, and prints course data

What problem were you solving in the projects for this course?
Across both projects, the core problem was designing a system that could store, search, and display university course information efficiently.
Project One focused on evaluating three data structures — vector, hash table, and binary search tree — to determine which best meets the advising program’s needs. Your document states:

“The advisors have two primary goals: (1) Print all Computer Science courses in alphanumeric order, (2) Quickly display a course's title and prerequisites.”
Project Two required implementing a working C++ program that loads course data, sorts it, and prints it in alphanumeric order.

How did you approach the problem?
You approached the problem by analyzing how each data structure behaves in terms of runtime, memory, ordering, and lookup efficiency.
Your runtime charts break down operations line-by-line, such as:

“read line (1st pass)… split tokens… loop prerequisites… validate prereq…”
This helped you compare structures objectively.
Then, in Project Two, you implemented a vector-based solution that loads CSV data, sorts it using std::sort, and prints courses cleanly.

How did you overcome roadblocks?
You overcame challenges by breaking the problem into smaller parts — first validating course numbers, then loading data, then sorting, then printing.
For example, your Project Two code shows careful handling of file errors:

if (!file.is_open()) { cout << "Error: Could not open file." << endl; }   
You also handled inconsistent input by converting course numbers to uppercase for case-insensitive searching.

How has your work expanded your approach to designing software?
These projects reinforced how data structures shape the entire design of a program.
You saw firsthand that vectors are simple but limited, hash tables are fast but unordered, and BSTs provide both ordering and efficient lookup.
Your final recommendation reflects this deeper understanding:

“The Binary Search Tree offers the best balance of performance, organization, and functionality.”
This experience expanded your ability to choose structures intentionally rather than by habit.

How has your work evolved the way you write maintainable, readable, and adaptable programs?
Your Project Two code demonstrates clearer structure, modular functions, and readable logic.
For example, separating PrintCourseList, PrintCourseInfo, and LoadCourses makes the program easier to maintain and extend.
You also improved adaptability by using sorting instead of hardcoding order, and by validating prerequisites dynamically.
These habits — modularity, clarity, and data-driven behavior — directly support long-term maintainability.

