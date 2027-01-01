# Открытая методичка расчётов частного инвестора

Статичный справочник на русском языке. Откройте `index.html` локально. Сборка и установка зависимостей не нужны. Цветовая схема следует настройке устройства, переключатель в шапке работает без JavaScript.

В семи разделах собраны расчёты НКД и YTM, сравнение с кривой ОФЗ, плавающие купоны и амортизация, сроки оферт и кредитный риск, оценка акций, расходы и выплаты фондов, сравнение вкладов с ЦФА и XIRR портфеля. Примеры относятся к указанным в тексте датам.

## Где сверить данные

- [Облигации](https://cfpro.ru/bonds.html), [кривая ОФЗ](https://cfpro.ru/ofz.html) и [калькулятор доходности](https://cfpro.ru/calc/bond-yield.html)
- [Оферты](https://cfpro.ru/put-offers.html) и [рейтинги](https://cfpro.ru/ratings.html)
- [Акции](https://cfpro.ru/stocks.html), [фонды](https://cfpro.ru/funds.html) и [недвижимость](https://cfpro.ru/realty.html)
- [Вклады](https://cfpro.ru/vklady), [ЦФА](https://cfpro.ru/cfa) и [учёт портфеля](https://cfpro.ru/portfolio-tracker.html)

## Перед публикацией

Поместите содержимое этой папки в корень отдельного репозитория. В `robots.txt` и `sitemap.xml` замените `https://username.github.io/repo/` фактическим адресом сайта с завершающим слешем. Для GitLab проверьте выданный домен в настройках Pages.

Поисковые роботы читают `robots.txt` в корне домена. Для проекта в подпапке перенесите строку Sitemap в корневой файл домена, если управляете им. Иначе отправьте адрес карты сайта через кабинет вебмастера.

## GitHub Pages

1. Загрузите файлы в ветку `main`.
2. Откройте Settings -> Pages -> Deploy from a branch.
3. Выберите `main` и `/ (root)`, нажмите Save. После сборки откройте адрес из Pages и проверьте карту сайта.

## GitLab Pages

1. Загрузите файлы в основную ветку проекта.
2. Создайте в корне репозитория `.gitlab-ci.yml` с заданием `pages`.

```yaml
pages:
  image: alpine:latest
  script:
    - mkdir -p public
    - cp index.html robots.txt sitemap.xml public/
  artifacts:
    paths:
      - public
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
```

3. Сохраните файл в основной ветке. Дождитесь успешного задания в Build -> Pipelines и откройте адрес в Deploy -> Pages.
