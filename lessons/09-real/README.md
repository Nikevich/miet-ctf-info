# Занятие 09: задача DownUnderCTF 2024

На занятии разбирается web-задача `sniffy` уровня `easy` из [публичного
репозитория DownUnderCTF 2024](https://github.com/DownUnderCTF/Challenges_2024_Public).
Работа выполняется только с локально запущенным контейнером задачи.

## Задача

### sniffy

Веб-приложение с аудиокаталогом. Задача учит анализировать обработку
параметров запроса и логику приложения, чтобы найти данные, не предназначенные
для обычного посетителя. Материалы и Docker-конфигурация находятся в
[`Tasks/sniffy`](Tasks/sniffy).

> В папке `Tasks/sniffy/solve/` находится решение с раскрытием ответа. Не
> открывайте его до самостоятельной попытки решения.

## Получение и обновление задачи через Git

Для первой загрузки выполните команды из каталога `lessons/09-real`:

```bash
git clone --filter=blob:none --sparse https://github.com/DownUnderCTF/Challenges_2024_Public.git ductf-2024
cd ductf-2024
git sparse-checkout set web/sniffy
git pull origin main
```

Задача появится в `ductf-2024/web/sniffy`. Чтобы получить последующие
изменения, перейдите в каталог клона и выполните:

```bash
cd lessons/09-real/ductf-2024
git pull origin main
```

Локальная копия для занятия находится в `Tasks/sniffy`.
