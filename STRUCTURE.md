# Универсальный шаблон проекта Oqapps

**Стек:** Expo (SDK 55) + React Native + TypeScript (strict) + Supabase + Adapty
**Навигация:** Expo Router (file-based)
**Стейт:** Zustand
**Локализация:** i18next + expo-localization (9 языков по умолчанию, RU опционально)
**Аналитика:** PostHog / Amplitude
**Крашлитика:** Sentry

## Структура репозитория

```
project-name/
│
├── app/                              # Экраны (Expo Router, file-based routing)
│   ├── _layout.tsx                   # [OWNER] Корневой layout (шрифты, splash, i18n, Sentry, провайдеры)
│   ├── +not-found.tsx                # 404
│   ├── (onboarding)/                 # Группа: онбординг
│   │   ├── _layout.tsx
│   │   ├── welcome.tsx
│   │   ├── language.tsx              # Выбор языка (9 языков, без автоопределения)
│   │   ├── features.tsx
│   │   └── quiz.tsx
│   ├── (auth)/                       # Группа: авторизация (Supabase Auth)
│   │   ├── _layout.tsx
│   │   ├── login.tsx
│   │   └── register.tsx
│   └── (main)/                       # Группа: основное приложение
│       ├── _layout.tsx               # [OWNER] Tab навигация
│       ├── home/                     # Таб 1: лента / главная
│       ├── meditations/              # Таб 2: каталог аудио-медитаций
│       │   ├── index.tsx             # список
│       │   ├── [id]/
│       │   │   ├── index.tsx         # детальная карточка
│       │   │   └── player.tsx        # полноэкранный плеер
│       ├── tips/                     # Таб 3: полезные советы (статьи + графика)
│       │   ├── index.tsx             # список
│       │   └── [id].tsx              # статья
│       ├── community/                # Таб 4: сообщество (посты, комменты, лайки)
│       │   ├── index.tsx
│       │   ├── [postId].tsx
│       │   └── new-post.tsx
│       └── profile/                  # Таб 5: профиль + настройки + язык
│
├── components/                       # Компоненты
│   ├── ui/                           # [SHARED] Base: Button, Input, Card, Modal, Typography, Avatar, Chip
│   ├── onboarding/
│   ├── auth/
│   ├── home/
│   ├── meditation-player/            # [SHARED] Компоненты аудио-плеера (play/pause, seekbar, mini-player)
│   ├── tips/                         # Карточки/layouts статей
│   ├── community/                    # Пост, комментарий, лайк-кнопка, фильтр языка/страны
│   └── profile/
│
├── constants/                        # [SHARED] Дизайн-токены
│   ├── colors.ts
│   ├── fonts.ts
│   ├── layout.ts
│   └── config.ts                     # feature flags, константы аппа
│
├── types/                            # [SHARED] TypeScript типы
│   ├── database.ts                   # Сгенерированные из Supabase (npm run gen:types)
│   ├── navigation.ts                 # Expo Router types
│   ├── meditation.ts
│   ├── tip.ts
│   └── community.ts
│
├── utils/                            # [SHARED] Утилиты
│   ├── format.ts
│   ├── date.ts
│   └── language.ts                   # работа с кодами языков, флаги, названия
│
├── mock/                             # [SHARED] Фейковые данные для верстки без бэка
│   ├── meditations.ts
│   ├── tips.ts
│   ├── community.ts
│   └── profile.ts
│
├── hooks/                            # [OWNER] Кастомные React-хуки
│   ├── useAuth.ts
│   ├── useAudioPlayer.ts             # глобальный трекплеер
│   ├── useTranslation.ts             # обёртка над i18next (типизированная)
│   └── useTheme.ts                   # light/dark (если нужно)
│
├── lib/                              # [OWNER] Клиенты внешних сервисов
│   ├── supabase.ts                   # Supabase client (auth + db + storage + realtime)
│   ├── adapty.ts                     # Подписки
│   ├── analytics.ts                  # PostHog / Amplitude wrapper
│   ├── sentry.ts                     # Инициализация Sentry
│   ├── i18n.ts                       # i18next init, подключение locales/*
│   ├── linking.ts                    # Deep linking config, OAuth callback
│   └── audio.ts                      # expo-av / react-native-track-player setup
│
├── services/                         # [OWNER] API-вызовы и бизнес-логика
│   ├── auth.ts
│   ├── meditations.ts                # list, detail, progress tracking
│   ├── tips.ts
│   ├── community.ts                  # посты, комменты, лайки, фильтр по языку
│   ├── profile.ts
│   └── subscriptions.ts              # Adapty
│
├── stores/                           # [OWNER] Zustand стейт
│   ├── auth.store.ts
│   ├── audio-player.store.ts         # текущий трек, позиция, queue
│   ├── language.store.ts             # текущий язык + persist
│   └── subscription.store.ts         # статус подписки
│
├── locales/                          # [SHARED] Переводы i18next (9 языков)
│   ├── en.json                       # основной (fallback)
│   ├── es.json
│   ├── pt.json
│   ├── fr.json
│   ├── de.json
│   ├── it.json
│   ├── tr.json
│   ├── ar.json
│   ├── ja.json
│   └── ru.json                       # опционально
│
├── assets/                           # Статические ресурсы
│   ├── images/
│   │   ├── onboarding/
│   │   ├── icons/
│   │   ├── tips/                     # графика для статей
│   │   └── meditations/              # обложки медитаций
│   ├── fonts/
│   ├── audio/                        # короткие эмбеддед-звуки (UI sfx); длинные медитации — в Supabase Storage
│   └── lottie/                       # анимации
│
├── design/                           # Визуальный референс для разработчика
│   ├── screenshots/                  # PNG экранов из FlutterFlow / старого приложения
│   └── notes/                        # описания переходов, состояний, edge cases
│
├── supabase/                         # [OWNER] База данных
│   ├── migrations/
│   │   ├── 20260415000001_initial_schema.sql
│   │   ├── 20260415000002_rls_policies.sql
│   │   ├── 20260415000003_seed_data.sql
│   │   └── ...
│   ├── seed/                         # Сид-данные для dev (SQL или JSON)
│   └── functions/                    # Edge Functions
│
├── scripts/                          # [OWNER] Вспомогательные скрипты
│   ├── gen-types.ts                  # npx supabase gen types typescript → types/database.ts
│   ├── seed-dev.ts                   # наполнение dev-бд тестовыми данными
│   ├── sync-translations.ts          # (опционально) выгрузка/загрузка переводов
│   └── upload-assets.ts              # заливка медитаций/обложек в Supabase Storage
│
├── docs/                             # Документация (или отдельный репо project-docs-template)
│   └── 06-development/               # что должно быть под рукой у разработчика
│       ├── SETUP.md
│       ├── CLAUDE-CODE-GUIDE.md
│       ├── DEV-ORDER.md
│       ├── STATE-MANAGEMENT.md
│       ├── ERROR-HANDLING.md
│       ├── TESTING.md
│       └── I18N-GUIDE.md             # как добавлять ключи, правила именования
│
├── __tests__/                        # Unit / integration тесты (Jest + RNTL)
│   ├── components/
│   └── services/
│
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                    # typecheck + lint + test на каждый PR
│   │   └── eas-preview.yml           # (опционально) preview-билды
│   ├── CODEOWNERS
│   └── pull_request_template.md
│
├── CLAUDE.md                         # [OWNER] Инструкции для Claude Code
├── README.md
├── app.json                          # Expo config (включая deep linking scheme, plugins)
├── eas.json                          # EAS Build/Update config
├── tsconfig.json
├── package.json
├── .eslintrc.cjs
├── .prettierrc
├── .gitattributes                    # Git LFS rules (mp3, mp4, крупные PNG)
├── .gitignore
└── .env.example
```

---

## Ключевые решения проекта

- **Бэкенд: только Supabase** (auth, postgres, storage, realtime, edge functions). Без Firebase.
- **Без stories и без видео.** Контент: аудио-медитации + статьи ("tips") с графикой.
- **Локализация на 9 языков**, без автовыбора по системной локали — язык пользователь явно выбирает на онбординге (экран `(onboarding)/language.tsx`). RU — опциональный 10-й.
- **Сообщество — кросс-язычное**, но с фильтром: по умолчанию пользователь видит посты на своём языке, может переключиться на "все языки" или конкретную страну. Поля `language` и `country` в `posts` и `comments`, RLS не ограничивает по языку (только по приватности).
- **Git LFS** включён для `assets/audio/*`, `assets/lottie/*`, `design/screenshots/*.png`, `assets/images/meditations/*` — иначе репо разбухнет.
- **Типы БД** генерируются командой `npm run gen:types` из `scripts/gen-types.ts` и коммитятся в `types/database.ts`.

---

## Маппинг: стадия → задача → файл-результат

### Стадия 0. Подготовка (Stage 0 в БД для командных проектов)
| Задача | Результат |
|--------|-----------|
| Онбординг: Участник N | Скриншоты в чат, ссылка на GitHub, коммит |

### Стадия 1. Исследование
| Задача | Файл-результат |
|--------|---------------|
| Исследование рынка | `docs/01-research/MARKET-RESEARCH.md` |
| Анализ конкурентов | `docs/01-research/COMPETITOR-ANALYSIS.md` |
| Портреты пользователей | `docs/01-research/USER-PERSONAS.md` |
| Погружение в предметную область | `docs/01-research/DOMAIN-DEEP-DIVE.md` |
| Синтез исследований | `docs/01-research/SYNTHESIS.md` |

### Стадия 2. Продукт
| Задача | Файл-результат |
|--------|---------------|
| Видение продукта | `docs/02-product/VISION.md` |
| Фичи | `docs/02-product/FEATURES.md` |
| Пользовательские сценарии | `docs/02-product/USER-FLOWS.md` |
| Карта экранов | `docs/02-product/SCREENS.md` |
| Роадмап | `docs/02-product/ROADMAP.md` |

### Стадия 3. Бизнес-модель
| Задача | Файл-результат |
|--------|---------------|
| Модель монетизации | `docs/03-business/MONETIZATION.md` |
| Ценообразование | `docs/03-business/PRICING.md` |
| Юнит-экономика | `docs/03-business/UNIT-ECONOMICS.md` |
| Токенная система | `docs/03-business/TOKEN-SYSTEM.md` |

### Стадия 4. Дизайн
| Задача | Файл-результат |
|--------|---------------|
| Дизайн-система | `docs/04-design/DESIGN-SYSTEM.md` + `constants/colors.ts`, `fonts.ts`, `layout.ts` |
| Навигационная структура | `docs/04-design/NAVIGATION.md` |
| Референс-скриншоты | `design/screenshots/` (PNG каждого экрана из FlutterFlow/старого приложения) |
| Передача в Claude Code | `docs/04-design/HANDOFF.md` + обновление `CLAUDE.md` |

### Стадия 5. Техническая архитектура
| Задача | Файл-результат |
|--------|---------------|
| Общая архитектура системы | `docs/05-technical/ARCHITECTURE.md` |
| База данных | `docs/05-technical/DATABASE-SCHEMA.md` + `supabase/migrations/001_*.sql` |
| Безопасность доступа (RLS) | `docs/05-technical/RLS-POLICIES.md` + `supabase/migrations/002_*.sql` |
| Миграции | `docs/05-technical/MIGRATIONS.md` + `supabase/migrations/` |
| API и Edge Functions | `docs/05-technical/API-ENDPOINTS.md` + `supabase/functions/` |
| AI-интеграция (если есть) | `docs/05-technical/AI-INTEGRATIONS.md` |
| Авторизация | `docs/05-technical/AUTH.md` |
| Хранилище (аудио, изображения) | `docs/05-technical/STORAGE.md` |
| Пуш-уведомления | `docs/05-technical/PUSH-NOTIFICATIONS.md` |
| Локализация | `docs/05-technical/I18N.md` + `locales/` + `lib/i18n.ts` |

### Стадия 6. Разработка
| Задача | Файл-результат |
|--------|---------------|
| Подготовка к разработке | `docs/06-development/SETUP.md` + структура `app/`, `components/` |
| Как работать с Claude Code | `docs/06-development/CLAUDE-CODE-GUIDE.md` |
| Очерёдность разработки | `docs/06-development/DEV-ORDER.md` |
| Управление состоянием | `docs/06-development/STATE-MANAGEMENT.md` + `stores/` |
| Обработка ошибок | `docs/06-development/ERROR-HANDLING.md` + `lib/sentry.ts` |
| Локализация | `docs/06-development/I18N-GUIDE.md` |
| Тестирование | `docs/06-development/TESTING.md` + `__tests__/` |

### Стадия 7. Аналитика
| Задача | Файл-результат |
|--------|---------------|
| События | `docs/07-analytics/EVENTS.md` + `lib/analytics.ts` (типизированные константы) |
| KPI-дашборд | `docs/07-analytics/KPI-DASHBOARD.md` |
| A/B тесты | `docs/07-analytics/AB-TESTS.md` |

### Стадия 8. Деплой
| Задача | Файл-результат |
|--------|---------------|
| Среды окружения | `docs/08-deployment/ENVIRONMENTS.md` + `.env.example` + `eas.json` |
| Сборка и деплой | `docs/08-deployment/BUILD-DEPLOY.md` + `.github/workflows/` |
| Публикация в сторы | `docs/08-deployment/APP-STORE.md` |

---

## Распределение доступов

### [OWNER] — только владелец
```
lib/                    # Supabase, Adapty, аналитика, Sentry, i18n, linking, audio
services/               # API-вызовы
stores/                 # Стейт-менеджмент
hooks/                  # Хуки (работают с сервисами)
supabase/               # Миграции, edge functions, seeds
scripts/                # Генерация типов, сиды, аплоад ассетов
app/_layout.tsx         # Корневой layout
app/(main)/_layout.tsx  # Tab layout
CLAUDE.md
app.json
eas.json
package.json
.env*
.github/
```

### [STUDENTS] — зоны по экранам
Каждый студент владеет своим блоком:
```
app/(onboarding)/       # Студент 1 (включая language.tsx)
app/(auth)/             # Студент 1
app/(main)/home/        # Студент 2
app/(main)/meditations/ # Студент 3
app/(main)/tips/        # Студент 4
app/(main)/community/   # Студент 5
app/(main)/profile/     # Студент 6
components/[секция]/    # Каждый свою
```

### [SHARED] — общие (PR с ревью)
```
components/ui/          # Базовые UI + meditation-player
constants/              # Дизайн-токены
types/                  # TypeScript типы
utils/                  # Утилиты
mock/                   # Фейковые данные
locales/                # Переводы (все 9 языков)
assets/                 # Картинки, шрифты, аудио (через LFS)
design/                 # Скриншоты-референсы
docs/                   # Документация
README.md
```

---

## GitHub: CODEOWNERS

```
# Owner — инфраструктура, бэкенд, интеграции
/lib/                    @owner
/services/               @owner
/stores/                 @owner
/hooks/                  @owner
/supabase/               @owner
/scripts/                @owner
/app/_layout.tsx         @owner
/app/(main)/_layout.tsx  @owner
app.json                 @owner
eas.json                 @owner
package.json             @owner
package-lock.json        @owner
tsconfig.json            @owner
.github/                 @owner
CLAUDE.md                @owner
.env*                    @owner

# PM — ревьюит всё остальное, включая переводы и общие компоненты
*                        @pm
```

---

## GitHub: Branch Protection

| Ветка | Кто пушит | Кто мержит | Approvals |
|-------|-----------|-----------|-----------|
| `main` | Никто | Owner | 1 (owner) |
| `dev` | Никто | PM или Owner | 1 (PM) |
| `feature/*` | Студент (свою) | — | — |

Флоу: студент пушит в `feature/имя` → PR в `dev` → PM ревьюит и мержит → Owner мержит `dev` в `main`.

---

## CLAUDE.md — шаблон

```markdown
# PROJECT_NAME

## Stack
- Expo SDK 55, React Native, TypeScript strict
- expo-router (file-based routing)
- Supabase (auth, database, storage, realtime)
- Adapty (subscriptions)
- i18next + expo-localization (9 языков)
- Zustand (state)
- Sentry (errors), PostHog (analytics)

## Fonts
- [указать шрифты и начертания]

## Colors
- [указать палитру, см. constants/colors.ts]

## 3-Layer Layout System
Каждый экран строится из трёх слоёв:
1. **Background** — absolute, градиенты/изображения, НЕ внутри ScrollView
2. **Content** — flex/scroll, текст, карточки, интерактив
3. **Floating UI** — absolute, кнопки внизу/хедер сверху

## Rules
- useWindowDimensions() для responsive
- useSafeAreaInsets() для отступов
- Haptics.impactAsync() на кнопки
- aspectRatio для изображений
- Mock данные из /mock/ (NO real API пока идёт верстка)
- Functional components + TypeScript
- StyleSheet.create (no inline styles)
- Все пользовательские строки — через t('ключ'), никаких хардкодов
- Тексты в локалях: camelCase для ключей, namespaced по экрану (home.welcome, community.emptyState)

## Audio
- Длинные файлы (медитации) — из Supabase Storage через signed URL
- Плеер — react-native-track-player (глобальный, фоновое воспроизведение)
- Стейт плеера — stores/audio-player.store.ts

## Current Stage
[текущая стадия и задачи]
```

---

## .gitignore

```
node_modules/
.expo/
dist/
*.jks
*.p8
*.p12
*.key
*.mobileprovision
*.orig.*
web-build/
.env
.env.local
.env.production

# Тесты / покрытие
coverage/

# OS
.DS_Store
Thumbs.db
```

---

## .gitattributes (Git LFS)

```
# Длинные аудио (медитации)
assets/audio/**/*.mp3   filter=lfs diff=lfs merge=lfs -text
assets/audio/**/*.m4a   filter=lfs diff=lfs merge=lfs -text
# Lottie может быть тяжёлым
assets/lottie/**/*.json filter=lfs diff=lfs merge=lfs -text
# Крупные PNG референсов и обложки
design/screenshots/**/*.png                 filter=lfs diff=lfs merge=lfs -text
assets/images/meditations/**/*.{png,jpg}    filter=lfs diff=lfs merge=lfs -text
```

---

## .env.example

```
# Supabase
EXPO_PUBLIC_SUPABASE_URL=
EXPO_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=            # только в scripts/ и supabase/functions/, НЕ в app

# Adapty
EXPO_PUBLIC_ADAPTY_PUBLIC_KEY=

# Sentry
EXPO_PUBLIC_SENTRY_DSN=

# Analytics
EXPO_PUBLIC_POSTHOG_KEY=
EXPO_PUBLIC_POSTHOG_HOST=

# Дефолтный язык (fallback, если кто-то пропустил онбординг)
EXPO_PUBLIC_DEFAULT_LOCALE=en
```

---

## package.json — ключевые скрипты

```json
{
  "scripts": {
    "start": "expo start",
    "ios": "expo run:ios",
    "android": "expo run:android",
    "lint": "eslint . --ext .ts,.tsx",
    "typecheck": "tsc --noEmit",
    "test": "jest",
    "gen:types": "tsx scripts/gen-types.ts",
    "seed:dev": "tsx scripts/seed-dev.ts",
    "upload:assets": "tsx scripts/upload-assets.ts",
    "prepare": "husky install"
  }
}
```

---

## Что НЕ в репозитории
- `.env` (ключи, токены) — только у owner, в 1Password или как секреты CI
- `node_modules/` — ставятся через `npm install`
- `.expo/` — кэш
- Бинарники сборки
- **Большие аудио/видео вне LFS** — если вдруг случайно закоммитили, нужен `git lfs migrate import`

---

## Миграция break_up: Flutter → RN (план)

Для конкретного проекта `break_up_rn`:

1. **Клонировать шаблон** → создать репо `break_up_rn`
2. **Настроить Supabase-проект**: схема БД (users, meditations, tips, posts, comments, likes), RLS, storage buckets (`meditation-audio`, `tip-images`, `avatars`)
3. **Перенести ассеты** из `break_up/assets/` в `break_up_rn/assets/` через LFS
4. **Вытащить все строки UI** из Dart-виджетов в `locales/en.json` + перевести на 8 остальных языков (через DeepL или руками)
5. **Переписывать экраны**, используя FlutterFlow-приложение как живой визуальный референс (запускать параллельно на симуляторе):
   - onboarding + language picker
   - auth (login/register)
   - home
   - meditations (список + детальная + плеер)
   - tips (список + статья)
   - community (лента + пост + новый пост + комменты)
   - profile + settings
6. **Параллельно** — скрипт миграции данных Firestore → Supabase (если в старом приложении есть продовые данные, которые нужно сохранить)
7. **Adapty + платный контент** — после того как MVP UI готов
8. **Пуши/аналитика/Sentry** — в последнюю очередь, перед релизом
