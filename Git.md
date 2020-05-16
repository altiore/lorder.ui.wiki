# Полезные команды git

## Колнировать репозиторий
```bash
git clone git@github.com:altiore/altiore.ui.git
```

## Добавить изменения в индексацию git и зафиксировать (создать commit)
```bash
git add .
git commit -m 'AL-XXX: краткое описание изменений'
```

## Запушить ветку в удаленный git репозиторий
```bash
git push
``` 

## Синхронизировать локальную ветку с master
```bash
git pull --rebase origin master
```

## Переписать историю коммитов, например, чтоб удалить лишние коммиты
```bash
git fetch origin
git rebase origin/master --interactive
```
может понадобится исправить конфликты вручную и выполнить (СЛЕДУЙ ПОДСКАЗКАМ git!!!):
```bash
git add .
git rebase --continue
```

## Добавить исправления в ТОТ ЖЕ коммит (commit)
```bash
git add .
git commit --amend
```

## Запушить ветку с исправленной историей commit-ов
```bash
git push -f
```
