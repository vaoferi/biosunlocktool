# PROJECT_RULES.md — BIOS Unlock Tool (Cloudflare Pages)

Проєктні факти цього репо. Загальний контракт живе в `AGENTS.md`; цей файл
вказує, де саме зберігається правда про проєкт і які межі релізу.

## Що це за проєкт

Один Cloudflare Pages проєкт `biosunlocktool`, який публікує `biosunlocktool.com`
та ринкові субдомени (`us`, `ca`, `in`, `de`, `pl`, `af`). Канонічне джерело
English landing — sibling `nexxgsm-design/versions/en-US-landing/`. Корінь цього
репо та `locales/en-US/` є деплой-копіями канону, а не окремою версією контенту.

## Авторитети документів (не дублювати сюди)

- `README.md` — структура репо, таблиця маршрутів і мовна політика;
- `SETUP.md` — операційний runbook, Actions secrets, Wrangler;
- `docs/deployment.md` — build, deploy, smoke-test;
- `docs/market-routing.md` — рішення з маршрутизації та тем;
- `i18n/config.json` — конфігурація локалей;
- `DEFINITION_OF_DONE.md` — центральний контракт готовості.

## Межі публікації

- Зміни контенту/контактів починаються в каноні `nexxgsm-design`, перевіряються
  на NAS `http://nlmhelp.keenetic.link:18080/`, і лише потім синхронізуються
  у корінь і `locales/en-US/` цього репо.
- Ринкові копії `locales/de-DE/`, `locales/pl-PL/`, `locales/af-ZA/` мають
  власний перекладений UI, але спільний конверсійний сценарій і контакти.
- `functions/_middleware.ts` обслуговує `de`, `pl`, `af` через внутрішній
  `ASSETS.fetch` із clean root URL; `ca` і `in` лишаються на shared root.
- `locales/en-IN/index.html` — legacy stub, не маршрутизується; не відновлювати
  його як production India root.
- `build.js` не компілює й не копіює файли, `npm run build` лише перевіряє
  entrypoint. Фактична коректність — diff і browser smoke test.
- Продакшн оновлюється окремим push у `main` → GitHub Actions → Cloudflare Pages;
  без явної команди власника production deploy не запускати.

## Чого не робити

- Не редагувати лише CF-копію, якщо зміна має залишатися в каноні.
- Не перетворювати ринкові субдомени на окремі SEO-сайти: `canonical` і
  `og:url` усіх поверхонь лишаються `https://biosunlocktool.com/`.
- Не комітити `.env`, secrets, cookies, dump-файли чи тимчасові артефакти.
