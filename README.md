# ДЗ 3.1 «Yandex Cloud. Yandex Object Storage»

Деплой статического веб-сайта (приложение Marvel на Vue.js из материалов ДЗ) в Yandex Object Storage. Исходники приложения не изменены.

## Сборка приложения

```bash
npm install
npm run build
```

> Примечание: проект собран на webpack 4 (Vue CLI 4), для запуска на новых версиях Node.js сборка выполняется командой
> `NODE_OPTIONS=--openssl-legacy-provider npm run build`
> (ошибка `ERR_OSSL_EVP_UNSUPPORTED` — известная несовместимость webpack 4 с OpenSSL 3).

Результат сборки — папка `dist/` (index.html, js/, img/, favicon.ico и т.д.), её загружаем в бакет.

## Публикация в Yandex Object Storage (по шагам туториала)

1. **Подготовка облака** — зарегистрирован аккаунт [Yandex Cloud](https://cloud.yandex.ru/), активирован пробный период (грант 60 дней), создан каталог.
2. **Публичный бакет** — в Object Storage создан бакет с публичным доступом на чтение объектов («Публичный» доступ к объектам, список объектов разрешён).
3. **Веб-хостинг** — во вкладке «Веб-сайт» в настройках бакета включён режим «Хостинг статического сайта», индексный файл — `index.html`.
4. **Загрузка файлов** — содержимое `dist/` загружено в корень бакета (через консоль Object Storage).
5. **Проверка** — сайт открывается по адресу вида:
   `https://<имя-бакета>.website.yandexcloud.net`

## Структура

- `src/`, `public/` — исходники приложения (из материалов ДЗ, нет изменений);
- `dist/` — собранный сайт (то, что лежит в бакете).

---

<details>
<summary>Оригинальный README приложения (marvel)</summary>

## Project setup
```
npm install
```

### Compiles and hot-reloads for development
```
npm run serve
```

### Compiles and minifies for production
```
npm run build
```

### Run your tests
```
npm run test
```

### Lints and fixes files
```
npm run lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).

</details>
