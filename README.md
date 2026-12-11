# Freehand Subagents

Skill для запуска субагентов Freehand в отдельных сессиях tmux и получения результата в основной сессии. Нужны установленные `tmux` и CLI-команда `freehand`.

## Установка

```bash
npx skills add evgenyigumnov/freehand-subagents --skill tmux-subagent
```

## Запуск

1. В терминале создайте основную tmux-сессию:

   ```bash
   tmux new -s freehand-main
   ```

2. В открывшейся сессии запустите Freehand:

   ```bash
   freehand
   ```

3. В основной сессии попросите Freehand применить skill `tmux-subagent` и поручить субагенту задачу, например:

   > Используй skill `tmux-subagent` и запусти субагента для задачи: создай минимальный Rust Hello World.

   Skill объясняет Freehand, как вызвать `agent.sh`. Скрипт передаст задачу субагенту, добавит инструкцию для отчёта, а по завершении покажет короткий результат в основной сессии и закроет tmux-сессию субагента.
