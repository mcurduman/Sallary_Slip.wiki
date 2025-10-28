## Inspiration was taken from:
* [Salary management system database project walkthrough: building a robust and secure payroll schema](https://www.acciyo.com/salary-management-system-database-project-walkthrough-building-a-robust-and-secure-payroll-schema/#:~:text=The%20Salary%20management%20system%20database%20project%20is%20essentially,calculate%20employee%20compensation%2C%20manage%20deductions%2C%20and%20ensure%20compliance.)
* [Database Design for Payroll Management System](https://www.sourcecodester.com/node/15235)
* [Allowances, benefits and deductions](https://fra.europa.eu/en/about-fra/recruitment/what-we-offer/allowances-benefits-deductions)
* My salary slip

## Entities:
1. Employee: _sk_, id, first_name, last_name, username, email, hashed_password, _manager_id_, effective_start_date, effectove_end_date, is_current, _discipline_id_, _position_id_
2. Position: id, title
3. Discipline: id, name
4. Deduction: id, name (CASS, CAS)
5. Employee Deductions: id, deduction_id, percentage 
6. Employee Base Salary: id, employee_id, base_salary, effective_date
7. Benefit: id, name
8. Employee Benefits: id, em
9. Payroll Record
10. Monthly Timecard
