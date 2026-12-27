# Персональный сайт на Hugo

Одностраничник-визитка с секциями **Обо мне**, **Портфолио** и **Блог**, ссылками на
Dev.to, Medium, LinkedIn и почту. Готов к публикации на GitHub Pages.

## Структура

```
├── hugo.toml                 # настройки сайта и соцссылки
├── content/
│   ├── _index.md             # секция «About me» (текст)
│   ├── portfolio/            # проекты (карточки)
│   └── blog/                 # посты блога
├── themes/personal/          # тема (шаблоны + стили)
└── .github/workflows/hugo.yml  # автодеплой на GitHub Pages
```

## Что поменять под себя

1. В `hugo.toml`: `baseURL`, `title`, `author`, `tagline`, `email` и URL в
   `[[params.social]]`.
2. Текст «About me» — в `content/_index.md`.
3. Проекты — файлы в `content/portfolio/` (поля: `title`, `description`, `link`, `tags`).
4. Посты — файлы в `content/blog/`.

## Локальный запуск

```bash
hugo server -D
```

Сайт откроется на http://localhost:1313/.

## Публикация на GitHub Pages

1. Создайте репозиторий и запушьте код (ветка `main`).
2. В репозитории откройте **Settings → Pages** и в разделе **Build and deployment**
   выберите источник **GitHub Actions**.
3. После первого пуша workflow из `.github/workflows/hugo.yml` соберёт и
   опубликует сайт. Адрес: `https://USERNAME.github.io/REPOSITORY/` (или
   `https://USERNAME.github.io/` для репозитория `<USERNAME>.github.io`).

Перед пушем не забудьте подставить правильный `baseURL` в `hugo.toml`, иначе
ссылки и стили могут не загрузиться.

