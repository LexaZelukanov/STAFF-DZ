Верстка на джанго 
Функционал перед тем как запускать нужно ввести команды 
# Удалите старую базу данных 
rm db.sqlite3
# Новые миграции
python manage.py makemigrations
# Применение миграции
python manage.py migrate
# Запуск сервера
python manage.py runserver
После запуска главная страница выглядят так 
<img width="1326" height="692" alt="image" src="https://github.com/user-attachments/assets/c053d7bd-07f7-48f3-af51-87a4c52ebca8" />
Функционал данной страницы это кнопка главная и распорядок который имеет переход на данную страницу 
<img width="1185" height="776" alt="image" src="https://github.com/user-attachments/assets/9be9f5c3-b1ae-44e7-8a2f-97a8faa7337c" />
На главной страницы распологается информация о сотрудниках которая содержит таб номер ФИО емаил телефон и должность а так же под таблицей распологается кнопка добавить 
<img width="168" height="91" alt="image" src="https://github.com/user-attachments/assets/cc80d9b4-1d2a-4e1c-b682-4951d249146e" />
при нажатии на кнопку выполняется переход на заполнение формы добавления сотрудника которая имеет внешний вид 
<img width="758" height="724" alt="image" src="https://github.com/user-attachments/assets/f18af80f-7b6e-4d32-89ff-38b745c644e7" />
  


