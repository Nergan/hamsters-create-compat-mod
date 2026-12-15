<!-- Копия. Источник: agent-rules/profiles/nergan/tree/minecraft/mods/hamsters-create-compat-mod/AGENTS.md. Правь источник, затем запусти `ws sync`. -->
# Create: Hamsters Compat — инструкции для AI-агентов

Совместимость Create и Hamsters на Minecraft 1.20.1. Один jar на Forge 47 и NeoForge 20.1, JDK 17. Fabric снят с задач, не добавляй его. На 1.21.1 не переноси, пока об этом прямо не попросили. Версии бери из `gradle.properties` этого репозитория, таблицу 1.21.1 сюда не подставляй. Настройки здесь — `ForgeConfigSpec`.

## Опыт

Новые уроки — `agent-rules/profiles/nergan/lessons/inbox/`; постоянные AGENTS свободно не переписывай.

## Скиллы

Сборка/загрузчик: `agent-rules/profiles/nergan/skills/mc-mod-build/SKILL.md`. Перед багфиксом — ponytail. Версии — из `gradle.properties` этого мода.

## Правила

- Общие правила (поиск, Kotlin, jar, issues, git): `minecraft/mods/AGENTS.md` и `agent-rules/profiles/nergan/skills/mc-mod-build/SKILL.md`.

CDN: только через `modpacks`; см. `agent-rules/profiles/nergan/skills/mc-modpack-cdn/SKILL.md`.

## Готово

Из каталога мода. Сначала `.\gradlew.bat -b logic.gradle test --stacktrace`, затем `.\gradlew.bat build --stacktrace`. Потом клиент до главного меню и локальный сервер до готовности. Упавший запуск так и напиши. Сборка jar без запуска игры — не конец работы. В Prism jar не клади.

Две страницы релиза указывают на один и тот же jar: `create: hamsters compat for minecraft 1.20.1 forge` и `create: hamsters compat for minecraft 1.20.1 neoforge`.

## Локальные инструменты

Kidou/CDN: `agent-rules/profiles/nergan/skills/mc-modpack-cdn/SKILL.md` и `minecraft/modpacks/AGENTS.md`.

## Проверка мода и сборки

Работа над модом или сборкой заканчивается только после тестов, проверки запуском локального сервера и локального клиента. Сборка jar без этого не считается готовой.

## Modrinth

На Modrinth у каждой пары версии Minecraft и загрузчика одна версия: самая новая. Релиз снимает прежние версии этого слота и ставит на их место текущий jar.

## Craft Anything

См. `agent-rules/profiles/nergan/skills/craft-anything/SKILL.md`.

Совместимость Create и Hamsters на 1.20.1 уже ограничена Forge 47 и NeoForge 20.1. На 1.21.1 не переносить и jar этих модов не вскрывать, пока владелец прямо не попросил. Deep выключен. Fabric не возвращать. Версии только из `gradle.properties` этого репозитория.
