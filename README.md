# I'm Batman! Spinner

<p align="center">
  <img src="assets/banner.jpg" alt="Бэтмен на крыше Готэма" width="100%">
</p>

Спиннер Claude Code («Diggling…») говорит цитатами Бэтмена.

```bash
./apply.sh                 # набор batman, режим replace (по умолчанию)
```

```bash
./apply.sh batman          # то же самое, явно
./apply.sh batman append   # вперемешку с дефолтными глаголами Claude Code
```

`apply.sh` пишет ключ `spinnerVerbs` в `~/.claude/settings.json`, старый файл
сохраняет рядом как `settings.json.bak.<дата>`. Перезапускать Claude Code не
нужно — настройка подхватится на следующем ходу.

Нужен Claude Code **2.1.23 или новее** (`claude --version`) — в более старых
версиях ключа `spinnerVerbs` ещё нет, и он просто игнорируется: спиннер
останется со стандартными «Diggling…».

```bash
./apply.sh --show     # что стоит сейчас
./apply.sh --restore  # откат
./preview.sh          # прокрутить фразы, как их покажет спиннер
```

## Свои фразы

Наборы лежат в `quotes/*.json`, имя файла = имя набора. Фразы — строки или
объекты `{"text": "...", "ep": "..."}` (второе поле `preview.sh` показывает
как пометку справа):

```json
{
  "name": "batman",
  "title": "I'm Batman!",
  "verbs": [
    "I'm Batman!"
  ]
}
```

Несколько наборов перечисляются через запятую: `./apply.sh batman,joker`.
