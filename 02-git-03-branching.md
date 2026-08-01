# Домашнее задание «Ветвления в Git»

## Выполненные действия

В рамках домашнего задания выполнено:

- создан каталог `branching`;
- созданы файлы `merge.sh` и `rebase.sh`;
- создана ветка `git-merge`;
- в ветке `git-merge` созданы два отдельных коммита;
- ветка `git-merge` объединена с веткой `main` с помощью `merge`;
- создан merge-коммит;
- в ветке `main` изменён файл `rebase.sh`;
- создана ветка `git-rebase`;
- в ветке `git-rebase` созданы два коммита;
- выполнен интерактивный `rebase` ветки `git-rebase` на ветку `main`;
- разрешены конфликты в файле `rebase.sh`;
- два коммита ветки `git-rebase` объединены в один;
- изменённая история отправлена в GitHub с помощью `--force-with-lease`;
- ветка `git-rebase` объединена с `main` через `fast-forward`;
- итоговые изменения отправлены в удалённый репозиторий.

## Файлы домашнего задания

- [merge.sh](branching/merge.sh)
- [rebase.sh](branching/rebase.sh)

## Граф веток

Граф веток и коммитов доступен по ссылке:

https://github.com/baksanovev/devops-netology/network

## Итоговая история Git

После выполнения задания история веток имеет следующий вид:

```text
* bf6d435 git-rebase 2
*   b89cf98 Merge branch 'git-merge'
|\
| * 6045fe0 merge: use shift
| * 0046f22 merge: @ instead *
* | 822470e main: update rebase.sh
|/
* 67f77dd prepare for merge and rebase
```

## Проверка merge.sh

Команда:

```bash
bash branching/merge.sh первый "второй параметр" третий
```

Результат:

```text
Parameter #1 = первый
Parameter #2 = второй параметр
Parameter #3 = третий
```

## Проверка rebase.sh

Команда:

```bash
bash branching/rebase.sh первый "второй параметр" третий
```

Результат:

```text
Next parameter: первый
Next parameter: второй параметр
Next parameter: третий
=====
```

## Проверка состояния репозитория

Команда:

```bash
git status
```

Результат:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

## Ссылка на репозиторий

https://github.com/baksanovev/devops-netology
