# 🎄 FastAPI Quiz 🎄

Тест о Рождестве Христовом!  
Интерактивный веб-тест с гирляндами и анимациями, построенный на **FastAPI** с использованием **Jinja2** и **Bootstrap 5**.

---

## 🚀 Функционал ✨

- 📝 Отображение вопросов и вариантов ответов из `questions.json`  
- 🏆 Подсчёт результатов теста  
- 🎨 Красивый интерфейс с гирляндами и летающим ангелом  
- 📱 Полностью адаптивный дизайн под мобильные устройства  

---

## 🛠 Технологии 🖥️

- 🐍 Python 3.11+  
- ⚡ FastAPI  
- 🖋️ Jinja2  
- 🎨 Bootstrap 5  
- 📂 Статика и медиафайлы (CSS, JS, изображения)  

---

## 📦 Установка и запуск 🏁

### Клонируем репозиторий
```bash
git clone https://github.com/semenradio73/Christmas_Quiz.git
cd Christmas_Quiz
```

### Создаём и активируем виртуальное окружение

```bash
python -m venv .venv
.\.venv\Scripts\Activate   # Windows PowerShell
или для Linux / macOS
source .venv/bin/activate
```

### Устанавливаем зависимости

```bash
pip install -r requirements.txt
```

### Запуск сервера

```bash
python main.py
```

### ⚠️ Для автоматического перезапуска при изменениях кода используйте:

```bash
uvicorn main:app --reload
```




