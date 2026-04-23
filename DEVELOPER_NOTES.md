# CounterLoL — Техническое описание данных

## Обзор

Проект содержит данные о контр-пиках (counter picks) для League of Legends, собранные с op.gg (патч 16.8.1). Данные разбиты по 5 позициям.

## Файлы

5 JSON файлов — по одному на каждую позицию:

| Файл | Позиция | Размер |
|------|---------|--------|
| `top_counters.json` | Top | ~935 KB |
| `jungle_counters.json` | Jungle | ~821 KB |
| `mid_counters.json` | Mid | ~689 KB |
| `adc_counters.json` | ADC | ~340 KB |
| `support_counters.json` | Support | ~488 KB |

## Структура JSON

Каждый файл — объект (dictionary), где:

- **Ключ** — имя чемпиона (на латинице), например `"Jinx"`, `"Yasuo"`, `"Garen"`
- **Значение** — массив объектов с контр-пиками (или пустой массив `[]`, если данных нет)

### Объект контр-пика

```json
{
  "name": "Caitlyn",
  "win_rate": "52.44%",
  "games": "14,154",
  "photo_url": "https://opgg-static.akamaized.net/meta/images/lol/16.8.1/champion/Caitlyn.png?..."
}
```

| Поле | Тип | Описание |
|------|-----|----------|
| `name` | string | Имя чемпиона-контр-пика (латиница) |
| `win_rate` | string | Процент побед в матчах против данного чемпиона (формат: `"52.44%"`) |
| `games` | string | Количество сыгранных матчей (формат: `"14,154"`) |
| `photo_url` | string | URL иконки чемпиона с op.gg |

### Пример полной структуры

```json
{
  "Jinx": [
    {
      "name": "Caitlyn",
      "win_rate": "52.44%",
      "games": "14,154",
      "photo_url": "https://opgg-static.akamaized.net/..."
    },
    {
      "name": "Ezreal",
      "win_rate": "52.95%",
      "games": "12,253",
      "photo_url": "https://opgg-static.akamaized.net/..."
    }
  ],
  "Ahri": [
    {
      "name": "Yasuo",
      "win_rate": "55.19%",
      "games": "1,694",
      "photo_url": "https://opgg-static.akamaized.net/..."
    }
  ],
  "Rammus": []
}
```

## Важные нюансы

1. **Не все чемпионы имеют данные** — некоторые ключи имеют пустой массив `[]` (например, Rammus в большинстве файлов).
2. **Порядок в массиве** — чемпионы отсортированы по `games` (количеству матчей) по убыванию.
3. **`win_rate`** — это процент побед чемпиона из ключевого имени против данного контр-пика. Если `win_rate` выше 50% — контр-пик выгоден.
4. **Имена чемпионов** — на латинице, с учётом спецсимволов: `Kai'Sa`, `Aatrox`, `LeeSin` (без пробела).
5. **Количество чемпионов** — ~172 чемпиона в каждом файле.
6. **Количество контр-пиков** — от 0 до ~20 на чемпиона.

## Использование в приложении

### Чтение данных (Python пример)

```python
import json

# Загрузка данных по позиции
with open('adc_counters.json', 'r') as f:
    adc_data = json.load(f)

# Получить контр-пики для Jinx (ADC позиция)
counters = adc_data.get('Jinx', [])

# Отфильтровать только сильные контр-пики (win_rate > 52%)
strong_counters = [
    c for c in counters
    if float(c['win_rate'].replace('%', '')) > 52
]
```

### Ключевые сценарии

1. **Выбор позиции** → загружаем соответствующий файл
2. **Выбор чемпиона** → ищем ключ в JSON
3. **Показ контр-пиков** → выводим массив, сортируя по `win_rate`
4. **Фильтрация** → можно фильтровать по минимальному `games` (например, только матчи > 500)

## Источник данных

- op.gg, патч 16.8.1
- Скрипт парсинга: `/home/yanik/lol-counter-project/` (adc_counters.py, jungle_counters.py, mid_counters.py, top_counters.py, support_counters.py)
