# TermoGroup

[Открыть сайт](https://termogroup.vercel.app/)

Сайт фасадных панелей TermoGroup. Посетители могут посмотреть выполненные проекты, пройти пошаговый расчёт, узнать об акциях и оставить заявку на консультацию.

## Локальная разработка

Понадобятся Node.js и npm. Из корня репозитория выполните

```sh
npm ci
npm run dev
```

Откройте [localhost:3000](http://localhost:3000). Для проверки сборки запустите `npm run build`, затем `npm start`.

## Где искать код

| Раздел | Файлы |
| --- | --- |
| Главная и страницы | [src/app](src/app) |
| Этапы расчёта | [CalculatePages](src/components/CalculatePages) |
| Заявки и контакты | [Forms](src/components/Forms) и [Contacts.jsx](src/components/Contacts.jsx) |
| Управление акциями | [Админка](src/app/admin) и [API](src/app/api/stocks) |

Для отправки заявок необходима настройка почты в серверном окружении. Не добавляйте учётные данные в клиентский код.
