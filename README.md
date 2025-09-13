1) Database Setup
Run the script in MySQL Workbench (or mysql CLI):
Open MySQL Workbench and connect to Local Instance.
Open a new SQL tab and execute the file database_setup.sql (or paste its content and run).
This creates database student_db and table students.
It inserts an optional sample row for quick testing.

2) Configure Database Credentials
Edit src/main/java/com/example/DatabaseUtil.java and set:
URL: jdbc:mysql://localhost:3306/student_db
USER: your MySQL username (e.g., root)
PASS: your MySQL password

Example:
private static final String URL = "jdbc:mysql://localhost:3306/student_db";
private static final String USER = "root";
private static final String PASS = "your_password";

3) Build and Run
Using an IDE (IntelliJ IDEA):

Open the project folder.
Load Maven changes when prompted.
Right-click Main.java → Run 'Main.main()'.