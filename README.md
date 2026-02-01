# Git & GitHub Шпаргалка

## 📌 Базовые команды

### Создание и настройка
```bash
git init                    # Создать репозиторий
git config --global user.name "Ваше Имя"
git config --global user.email "ваш@email.com"
git config --list           # Показать все настройки
Работа с файлами

git status                  # Проверить статус
git add имя_файла           # Добавить конкретный файл
git add .                   # Добавить все файлы
git add *.txt               # Добавить по шаблону
Коммиты

git commit -m "Сообщение"   # Создать коммит
git commit -am "Сообщение"  # Добавить измененные файлы и коммит
git commit --amend          # Исправить последний коммит
🌿 Ветки
Создание и переключение

git branch                  # Показать ветки
git branch имя_ветки        # Создать ветку
git checkout имя_ветки      # Переключиться на ветку
git checkout -b новая_ветка # Создать и переключиться
git switch -c новая_ветка   # Новый синтаксис
Удаление и переименование

git branch -d имя_ветки     # Удалить ветку
git branch -D имя_ветки     # Принудительно удалить
git branch -m новое_имя     # Переименовать текущую ветку
📊 История
Просмотр

git log                     # Полная история
git log --oneline           # Компактная история
git log --oneline -5        # Последние 5 коммитов
git log --graph --all       # С графиком веток
Поиск

git log --author="Имя"      # По автору
git log --since="2024-01-01" # По дате
git log --grep="исправление" # По сообщению
☁️ Работа с GitHub
Подключение

git remote add origin ссылка  # Добавить удалённый репозиторий
git remote -v                 # Показать удалённые репозитории
git push -u origin main       # Отправить и установить связь
Синхронизация

git push                     # Отправить изменения
git pull                     # Получить изменения
git fetch                    # Скачать без слияния
Клонирование

git clone https://github.com/...    # Через HTTPS
git clone git@github.com:...        # Через SSH
🔐 SSH Ключи
Создание

ssh-keygen -t ed25519 -C "email@example.com"
# Нажимайте Enter на всех вопросах
Проверка

cat ~/.ssh/id_ed25519.pub     # Посмотреть публичный ключ
ssh -T git@github.com         # Проверить подключение
🚨 Решение проблем
Частые ошибки
text
fatal: not a git repository     → cd в папку проекта или git init
Please tell me who you are      → настройте user.name и user.email
Updates were rejected          → сначала сделайте git pull
Отмена изменений

git restore файл.txt           # Вернуть к последнему коммиту
git restore --staged файл.txt  # Убрать из индекса
git reset --hard HEAD~1        # Удалить последний коммит
📝 Полезные советы
Всегда делайте коммиты с понятными сообщениями

Чаще делайте git status - это ваш лучший помощник

Используйте SSH вместо HTTPS - безопаснее и удобнее

Создавайте ветки для новых фич - не работайте напрямую в main

Пишите README.md - это лицо вашего проекта

🎯 Алиасы (добавить в ~/.gitconfig)

[alias]
    st = status
    co = checkout
    br = branch
    ci = commit
    df = diff
    lg = log --oneline --graph -10
    hist = log --pretty=format:"%h %ad | %s%d [%an]" --graph --date=short

#    VS Code

## **Как правильно добавить:**

### **В VS Code:**
1. Откройте `README.md`
2. **Удалите всё содержимое** (Ctrl+A, Delete)
3. **Скопируйте текст выше** (всегда копируйте с тройными обратными кавычками)
4. **Вставьте** (Ctrl+V)
5. **Сохраните** (Ctrl+S)

### **Или через терминал:**
```bash
# Создать файл заново с правильным форматированием
cat > README.md << 'EOF'
# Вставьте сюда весь исправленный текст
# ...
EOF