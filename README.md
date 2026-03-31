# Process Docs — Firmware Engineering

Централизованный набор процессной документации для разработки прошивок.

## Навигация

- [00-overview](00-overview/README.md)
- [01-coding_standards](01-coding_standards/C_MISRA.md)
- [02-code_review](02-code_review/PR_Workflow.md)
- [03-ci_cd](03-ci_cd/Pipeline_Overview.md)
- [04-release_management](04-release_management/Versioning.md)
- [05-safety_compliance](05-safety_compliance/ISO26262.md)
- [06-documentation_guidelines](06-documentation_guidelines/Markdown_Standards.md)
- [07-training_onboarding](07-training_onboarding/New_Engineer_Checklist.md)

## Принципы

1. Прослеживаемость: требования -> код -> тесты -> релиз.
2. Повторяемость: сборка и тесты должны воспроизводиться локально и в CI.
3. Безопасность: security/safety практики в каждом этапе.
4. Качество: обязательные quality gates и код-ревью.

## Как обновлять документацию

- Любое изменение процесса оформлять MR.
- Обновлять связанные разделы и перекрестные ссылки.
- Добавлять дату обновления внизу измененного файла.

## PDF-сборка в GitLab CI

В репозитории настроен pipeline `.gitlab-ci.yml`, который собирает единый PDF `process-docs.pdf` из всех Markdown-файлов в согласованном порядке.

