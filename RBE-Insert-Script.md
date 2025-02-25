# Overview
The script is going to be running on the backend, on a Linux system since the primary tool to measure and extract performance metrics uses the built-in command "perf stat" with this script. When the user submits a solution in C through the website on the frontend, it will go through the compiler and get converted to the list of IR tokens. The IR tokens will be stored in a file and will be used in the rbe_insert.py script which will extract the performance metrics of "Total Time" and "Cycles" from the "perf stat" command as a result. The two extracted metrics will be inserted into the rule database file for the optimizer to use to optimize the user-submitted C code to output a better version of it. 

# Usage
`python3 rbe_insert.py <c_source_file> <ir_file> <rule_database_file> <insert_line>`

Arguments 
- <c_source_file -> C code 
- <ir_file> -> file that contains all of the IR tokens that have been through the compiler 
- <rule_database_file> -> rule database file that contains the performance metrics 
- <insert_line> -> line number to insert into the rule database 

# Data Flow 
Website (submitted C source code) -> Compiler -> IR tokens -> rbe_insert.py -> rule database (IR) -> Optimized -> decompile -> C source code

# Breakdown 
Given the following files: 
- filename of C source code 
- filename IR of that C file (given by the compiler) 
- filename of rule database 
- line number to insert on 

1. Compile C source file with gcc.
2. Run the compiled program (a.out) with the perf stat command to get the performance metrics (Total Time and Cycles).
3. Get inserted into the rule database. 

# Existing Database File 
The rule database would contain rules extracted from the "perf stat" command to be used in the Optimizer for optimizing code the user's submitted code. 
This is what the rules inside the rule database would look like: 
- "else if":1:2 eq "else { if }":3:4 

If a better metrics is found, it get inserted on line 1 or in front of the previous metrics. 
After inserting "elif" on line 1 of the rule database file with metrics 20 and 13 it would look like this: 
- "elif":20:13 eq "else if":1:2 eq "else { if }":3:4

