## Inspiration was taken from:
* [Salary management system database project walkthrough: building a robust and secure payroll schema](https://www.acciyo.com/salary-management-system-database-project-walkthrough-building-a-robust-and-secure-payroll-schema/#:~:text=The%20Salary%20management%20system%20database%20project%20is%20essentially,calculate%20employee%20compensation%2C%20manage%20deductions%2C%20and%20ensure%20compliance.)
* [Database Design for Payroll Management System](https://www.sourcecodester.com/node/15235)
* [Allowances, benefits and deductions](https://fra.europa.eu/en/about-fra/recruitment/what-we-offer/allowances-benefits-deductions)
* My salary slip

## Entities:
1. **User**: id, username, hashed_password, email, role
2. **Employee**: id, national_id, first_name, middle_name, last_name, email, user_id, position_id, manager_id, discipline_id, employment_status, hire_date, termination_date
3. **EmployeeBenefit**: id, employee_id, type, amount, percentage, calculation_method, taxable, periodicity, effective_start_date, effective_end_date
4. **EmployeeDeduction**: id, employee_id, type, amount, percentage, calculation_method, periodicity, effective_start_date, effective_end_date
5. **EmployeeBaseSalary**: id, employee_id, base_salary, tax_percentage, effective_start_date, effective_end_date
6. **PayrollRecord**: id, employee_id, year, month, gross_pay, net_pay, total_deductions, run_date
7. **Timecard**: id, employee_id, year, month, approved_by, worked_days, paid_leave_days, unpaid_leave_days, worked_hours, overtime_hours
8. **Position**: id, title, grade
9. **Discipline**: id, name

## Design Trade-Off
* Simplified the Timecard model for practicality and faster delivery, prioritizing core payroll functionality over full feature complexity

## Diagram
<img width="3107" alt="Untitled diagram-2025-10-29-091739" src="https://github.com/user-attachments/assets/d241dfbb-7f6c-42c1-8f7a-97c60d723c6b" />
