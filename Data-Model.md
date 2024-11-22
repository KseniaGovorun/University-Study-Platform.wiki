ER-діаграма описує систему навчального обліку, що включає інформацію про студентів, викладачів, курси, групи та навчальні завдання:
https://dbdiagram.io/d/66f65ffc3430cb846cce103c
Якщо винести окремо опис зв’язків з діаграми:
![image](https://github.com/user-attachments/assets/8df9cf00-97ad-4cd6-aeaa-755f7b2aab09)

В описаній ER-діаграмі є зв’язки "багато до багатьох", але вони створені через додаткові проміжні таблиці:
Student ↔ Group (багато до багатьох) - через таблицю AccountBook
Group ↔ Course (багато до багатьох) - через таблицю CourseGroup
Student ↔ Assignment (багато до багатьох) - через таблицю StudentIndividualTask
**Опис сутностей**:

![image](https://github.com/user-attachments/assets/8128151c-1831-49a0-9c8e-4d2b9f5313cf)
![image](https://github.com/user-attachments/assets/abba2551-cb5e-4081-8784-068098eecc55)
Класифікацію даних по "data retention policy":
Критичні дані
* AccountBook.StudentId → Student.Id: Дані про студентів, зберігаються на тривалий період - до завершення навчання та для звітності після.
* AccountBook.GroupId → Group.Id: Інформація про групи студентів, зберігається для кожного навчального періоду.
* AccountBook.TermId → Term.Id: Інформація про навчальні терміни, зберігається на тривалий час для звітів.
* StudentPerformance.AccountBookId → AccountBook.Id: Продуктивність студентів, зберігається на період навчання.
* StudentPerformance.SubjectId → Subject.Id: Дані про оцінки за предметами, можуть зберігатися на термін навчання та кілька років після завершення.
* Schedule.TeacherId → Teacher.Id: Інформація про викладачів, зберігається довгий час.
* Schedule.GroupId → Group.Id: Розклад груп, зберігається протягом навчального року.
* Schedule.SubjectId → Subject.Id: Розклад предметів, зберігається для кожного навчального періоду.
2. Персональні дані
* Student.PersonId → Person.Id: Персональна інформація про студентів (ім'я, прізвище), зберігається до кінця навчання або на певний час після.
* Person.LoginDataId → LoginData.Id: Дані для входу (електронна пошта, пароль), зберігаються на весь період навчання.
* Message.PersonId → Person.Id: Персональні дані зберігаються для періоду активності користувача.
* VMLogin.Email → VMLogin.Surname: Дані для доступу через віртуальний кабінет, зберігаються для періоду активності користувача.
3. Дані для звітності та аудиту
* AccountBook.GroupId → Group.Id: Дані про групи студентів для звітності.
* Assignment.CourseGroupId → CourseGroup.Id: Завдання, пов'язані з конкретними групами курсів, зберігаються для подальшого аналізу.
* Assignment.TeacherId → Teacher.Id: Завдання, що призначені викладачами, зберігаються для аудиту виконання.
* Message.CourseGroupId → CourseGroup.Id: Повідомлення для груп, зберігаються для звітності.
4. Мінімальні дані
* Course.SubjectId → Subject.Id: Дані про предмети зберігаються для кожного курсу.
* Course.TeacherId → Teacher.Id: Дані про викладачів на курсах зберігаються для поточного навчального періоду.
* Course.CreditFormId → CreditForm.Id: Дані про форми кредитування зберігаються для курсу на довгий час.
5. Історичні дані
* CourseGroup.CourseId → Course.Id: Історія курсів і груп зберігається на довгий термін для аналізу.
* CourseGroup.GroupId → Group.Id: Дані про склади груп в різних курсах зберігаються для записів.
6. Тимчасові дані
* StudentIndividualTask.AssignmentId → Assignment.Id: Завдання, яке виконують студенти в рамках курсу, зберігається на короткий період.
* StudentIndividualTask.AccountBookId → AccountBook.Id: Тимчасові дані про виконання завдань студентами зберігаються до завершення курсу.
7. Чутливі дані
* LoginData.Email → LoginData.Password: Дані для доступу до облікових записів, які потребують високого рівня безпеки, зберігаються до завершення навчання.

