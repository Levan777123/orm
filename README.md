
  1 davaleba shellshi: Employees.objects.create(first_name="Levan",last_name="Lomsadze",job_title="Python Developer",salary=7000)
	2 davaleba shellshi: emp = Employee.objects.first()
emp.salary = emp.salary * 2
emp.save()
	3 davaleba shellshi: Employee.objects.filter(job_title__icontains="software").count()
	4 davaleba shellshi: Employee.objects.filter(job_title="Accountant").delete()
	5 davaleba shellshi: Employee.objects.filter(salary__gt=6000).order_by("first_name")
