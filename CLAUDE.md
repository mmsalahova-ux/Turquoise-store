# CLAUDE.md — правила работы с репозиторием

## Основной репозиторий

- **Репозиторий:** [mmsalahova-ux/Turquoise-store](https://github.com/mmsalahova-ux/Turquoise-store)
- **Владелец:** mmsalahova-ux
- **Видимость:** private

## Доступ Claude

Claude разрешено работать в этом репозитории: читать код, создавать и изменять файлы,
делать коммиты, создавать ветки и pull request'ы.

Доступ подтверждён 18.11.2026: подключение к GitHub проверено, репозиторий успешно клонирован.

## Проект

Сайт Turquoise (natural stone jewellery, Баку) лежит в папке `site/`.
Это статическая сборка Astro, скопированная из артефакта Claude
«Turquoise — Natural-stone jewellery in Baku» (slug `bef432b0-e49a-4638-9691-202f1dfece3a`).

## Публикация (Vercel)

- Проект Vercel: `turquoise-store` (команда `maryams-projects3`, тариф Hobby — личное тестирование, некоммерческое).
- Адрес сайта: https://turquoise-store-seven.vercel.app/
- Любой push в ветку `main` автоматически публикует сайт. Pull request получает отдельную ссылку для предпросмотра.
- Настройки проекта: Root Directory = `site`, Framework = Other, без команды сборки (сайт уже собран).
- Коммиты подписываются автором `mmsalahova-ux <mmsalahova@gmail.com>`: на Hobby Vercel публикует из приватного репозитория только коммиты владельца аккаунта.
- Пароли, токены и секреты вводит только владелец; Claude их не трогает.

## Договорённость

Все дальнейшие задачи, связанные с GitHub (коммиты, ветки, pull request'ы, issues и т. п.),
по умолчанию относятся **к этому репозиторию**, если явно не указан другой.
