### Salary Slip - Requirements
Develop an application that utilizes a PostgreSQL database to store information about employees, their salaries, and related data.

Based on this information, implement a feature that generates a CSV file containing a summary of the following for each employee:
* Employee name
* Salary to be paid for the current month
* Number of working days during the month
* Number of vacation days taken
* Additional bonuses (if any)

This CSV file should be able to be sent to the manager of those employees via email. e.g. if I am an employee belonging to manager X, and manager Y wants to receive the excel file, then I should not be on his excel.

Additionally, implement a feature that generates a personalized PDF document for each employee. The PDF should include:

Personal details (name, surname, employee ID, personal identification number/CNP, etc.)
The salary to be paid for the current month
Each PDF must be password-protected using the employee’s CNP and sent via email to the respective employee.

The manager should be the one to trigger the creation of PDF files for the employees and also the manager should be the one triggering the sending of the PDF files to the employees.

### Technical Requirements and Considerations

You are free to design the database schema from scratch, and are encouraged to apply the normalization principles (xNF) learned during your academic studies.
* The application should expose the following REST API endpoints:
* /createAggregatedEmployeeData – Generates the Excel report ✔️
* /sendAggregatedEmployeeData – Sends the Excel report via email ✔️
* /createPdfForEmployees – Generates the individual PDF reports ✔️
* /sendPdfToEmployees – Sends the PDF reports to employees ✔️

All Excel and PDF files sent via email should also be archived for audit purposes => after sending all PDF files to the employees and after sending all CSV files to the managers, all these files should be archived.

** For the Demo session, you will be in the role of the manager, and the colleagues will play the role of the employees. Therefore, make sure that at the demo session, you will have at least 2-3 colleagues in your database to whom you will send the PDF to. 

### BONUSES:
* Endpoints should be authorized: an employee should not have the ability to call any of the endpoints if he does not have a manager role ✔️
* Idempotency: endpoints accept an Idempotency-Key to prevent duplicate runs and emails ✔️ (with some issues)
* Logging: log every request ✔️
* User interface (free to choose any FE technology) ✔️
* Docker ✔️