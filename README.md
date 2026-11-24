# Интернет-магазин шурупов (Django)

## Запуск
```bash
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt pillow
python manage.py makemigrations catalog orders
python manage.py migrate
python manage.py seed            # тестовые категории, товары, промокод SCREW10
python manage.py createsuperuser
python manage.py runserver
```
- Магазин: http://127.0.0.1:8000/
- Админка: http://127.0.0.1:8000/admin/
- REST API: http://127.0.0.1:8000/api/products/
