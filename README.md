# 🧠 Локальный AI (Ollama + Qwen) на Linux

Эта инструкция объясняет, как установить и использовать локальную нейросеть (аналог ChatGPT) с помощью Ollama и Qwen.

---

## 🧰 Требования

- Linux (Ubuntu / Debian / аналог)
- ОЗУ: 16 GB
- Свободное место: 20–30 GB
- Интернет

---

## ⚙️ 1. Установка Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Проверка:

```bash
ollama --version
```

---

## ▶️ 2. Запуск Ollama

```bash
ollama serve
```

---

## 🧠 3. Установка модели Qwen

```bash
ollama run qwen:7b
```

---

## 💬 4. Использование

После запуска появится:

```
>>>
```

Пример:

```
Привет
```

---

## 🧪 Примеры использования

### Анализ текста

```
Проанализируй текст и выдели ключевые идеи:

<текст>
```

### Анализ кода

```
Проанализируй этот Go код:

<код>
```

---

## 📄 5. Работа с файлами (ВАЖНО)

Модель не читает файлы напрямую — нужно передавать содержимое.

### Вариант 1 (вручную)
Скопировать текст файла и вставить в запрос.

---

### Вариант 2 (через терминал)

Анализ файла:

```bash
cat file.txt | ollama run qwen:7b
```

С задачей:

```bash
echo "Проанализируй файл:" | cat - file.txt | ollama run qwen:7b
```

---

### Вариант 3 (создание нового файла)

```bash
cat fileA.txt | ollama run qwen:7b > fileB.txt
```

или

```bash
echo "На основе этого создай новый файл:" | cat - fileA.txt | ollama run qwen:7b > fileB.txt
```

---

## 🔄 Выход

```
Ctrl + D
```

---

## 🚀 Повторный запуск

```bash
ollama run qwen:7b
```

---

## ⚡ Веб-интерфейс

```bash
docker run -d -p 3000:8080 --name open-webui \
-v open-webui:/app/backend/data \
ghcr.io/open-webui/open-webui:main
```

http://localhost:3000

---

## 🔧 Полезные команды

```bash
ollama list
ollama rm qwen:7b
pkill ollama
```

---

## ⚠️ Советы

- Делите длинные файлы на части
- Формулируйте задачу четко
- Используйте уточнения

---

## 🔥 Итог

1. Установить Ollama
2. ollama run qwen:7b
3. Передавать данные как текст или через cat
