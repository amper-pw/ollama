# 🐳 Установка Docker на Linux (пошаговая инструкция)

Эта инструкция предназначена для новичка и показывает, как установить и проверить Docker.

---

## 🧰 Требования

- Linux (Ubuntu / Debian)
- Интернет
- Права sudo

---

## ⚙️ 1. Обновление системы

```bash
sudo apt update
sudo apt upgrade -y
```

---

## 📦 2. Установка зависимостей

```bash
sudo apt install -y ca-certificates curl gnupg
```

---

## 🔐 3. Добавление ключа Docker

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

---

## 📁 4. Добавление репозитория

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

---

## 📥 5. Установка Docker

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

## ▶️ 6. Запуск Docker

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

---

## 👤 7. Добавление пользователя в docker группу

```bash
sudo usermod -aG docker $USER
```

👉 После этого нужно перелогиниться или выполнить:

```bash
newgrp docker
```

---

## ✅ 8. Проверка работы

```bash
docker run hello-world
```

Если всё ок — увидишь сообщение об успешном запуске.

---

## 🔧 Полезные команды

```bash
docker ps          # список контейнеров
docker images      # список образов
docker stop <id>   # остановить контейнер
docker rm <id>     # удалить контейнер
```

---

## 🚀 Docker Compose (пример)

Создать файл docker-compose.yml:

```yaml
version: '3'
services:
  app:
    image: nginx
    ports:
      - "8080:80"
```

Запуск:

```bash
docker compose up -d
```

---

## ⚠️ Частые проблемы

### Permission denied
Решение:
```bash
sudo usermod -aG docker $USER
```

---

### Docker не запускается
```bash
sudo systemctl restart docker
```

---

## 🔥 Итог

1. Установить Docker
2. Добавить пользователя в группу
3. Проверить через hello-world
4. Использовать docker / docker compose
