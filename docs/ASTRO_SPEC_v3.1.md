# Техническое задание: Персональный астрологический предикт-движок

**Версия:** 3.1 (исправления и доопределения к v3.0)
**Статус:** готово к реализации после утверждения этого документа
**Область:** слои 0–A–B–C–D–E, API, данные, тесты
**Расположение кода:** `app/backend/astrology/` (новый изолированный пакет; легаси `app/backend/calculators/` и `app/backend/forecast/` не изменяются)
**Не входит:** геокодинг, биллинг, UI-вёрстка, смежные системы (психоматрица, биоритмы)

---

## 0. Как читать этот документ

Документ заменяет v3.0 и стратегию реализации в спорных местах. Структура сохранена для построчного сравнения. Все формулы, контракты и таблицы ниже — нормативные.

### 0.1. Термины

- **Факт** (`AstroFact`) — неизменяемый объект с натальными астрономическими данными пользователя. Создаётся один раз на пользователя/версию.
- **Снимок неба** (`SkySnapshot`) — неизменяемый глобальный объект с геоцентрическими позициями планет на конкретный момент UT. Не зависит от пользователя и места рождения; кэшируется.
- **Ядро** (`NatalKernel`) — производная от факта: натальные оценки, даша-таймлайн, столпы, сигнификаторы.
- **Трек** — независимый источник сигнала для линзы (`transits`, `contour`, `element_day`). Треки **не** усредняются.
- **Линза** — сфера жизни: `career`, `money`, `relations`, `vitality`, `mind`, `home`, `comms`, `transformation`.
- **Градация** — `green`/`yellow`/`orange`/`red`, получается из перцентиля.
- **Конкорданс** — согласованность треков внутри линзы (сравнение перцентилей, не агрегация).
- **Статус трека** — `ok` (трек дал скор) или `unavailable` (трек молчит: нет данных или фаза ещё не внедрена).

### 0.2. Реестр решений v3.0 → v3.1

| # | Было в v3.0 | Решение v3.1 | Раздел |
|---|-------------|--------------|--------|
| 1 | Tzolkin: `days mod 13 + 1`, `days mod 20`, пример `(7, Etznab)` | Сдвиг эпохи: `kin = (JDN − 584283 + 159) mod 260`; день меняется по локальной дате. `jd=2461000` → `(2, Caban)`; 13.0.0.0.0 → `(4, Ahau)` | 3.3.13, 12.1 |
| 2 | Даша: пример «Луна 320.56°, elapsed 83.2%» | Пример исправлен: `Moon = 331.0933°` (83.2%, баланс 3.192 года), таймлайн совпадает с эталоном. Формула первого периода исправлена: `start_age = −elapsed_years`, `end_age = balance_years` | 4.4 |
| 3 | `if retflag != 0: raise` после `swe.calc_ut` | `retflag` — битовая маска флагов, не код ошибки. Ошибки ловятся через `swisseph.Error`; позитивные `retflag` допустимы | 3.3.3 |
| 4 | `local_to_utc` ловит `AmbiguousTimeError`/`NonExistentTimeError` | `zoneinfo` таких исключений не бросает. Введена явная классификация через `fold` + round-trip. `tz_confirmed=False` при ambiguous/nonexistent | 3.3.1 |
| 5 | Ручные поправки СССР поверх IANA | Источник истины — IANA tzdata (она уже содержит декретное/летнее время СССР). Ручные правила 8.11 применяются только как явный override для зон/периодов, отсутствующих в tzdata | 3.3.1, 10.11 |
| 6 | `get_solar_term` по несортированному списку | Таблица отсортирована по долготе 0–345°, поиск «последний угол ≤ lon», отдельно хранится `solar_term_index` от Lichun | 3.3.12 |
| 7 | Нет `quincunx` в `ASPECT_ANGLES`; `is_applying` ломается на оппозиции | Добавлен `quincunx=150°`; `applying` через ближайшую знаковую ошибку по модулю 360° | 3.3.9 |
| 8 | `is_daytime` из whole-sign домов | `is_daytime` из фактической высоты Солнца/восхода-заката; полярный день/ночь → `None`; натальные дома для этого не используются | 3.3.8 |
| 9 | `dasha_stability`: `delta_days > 0.1 * duration` | Классификация по расстоянию до границы MD/AD: `delta_days >= days_to_boundary` → unstable; `>= 0.5 × days_to_boundary` → borderline; `unknown` → unstable. Год = 365.25 сут | 3.3.15 |
| 10 | Один `AstroFact` на дату | Разделены `SkySnapshot` (глобальный, геоцентрический) и `AstroFact` (пользовательский, натальный). Транзиты читают оба | 2, 3.2 |
| 11 | Линт по подстрокам (`"ик"`, `"кин"`, `"трин"`) | Линт по regex с границами слов и явными словоформами; ложные срабатывания исключены тестами | 7.3 |
| 12 | Не заданы таблицы контура, типов дня, BaZi, архетипов, текстов, советов | Все таблицы заданы в §5, §7 и Приложении A | 5, 7, A |
| 13 | `DAY_GANZHI_ANCHOR = None` | Верифицированный якорь: JDN 2451551 (2000-01-07) = 甲子; `idx = (JDN + 49) mod 60`. Контрольные даты: 1949-10-01 甲子, 2000-01-07 甲子, 2024-02-10 甲辰; 1984-02-02 丙寅 | 4.5, 12.1 |
| 14 | `time_accuracy=unknown` при не-Optional полях | Все зависимые от времени поля `Optional`; явные статусы `unavailable`/`incomplete` | 3.2, 4.1, 6.4 |
| 15 | Профиль возвращает числовой `score` | Из ответа профиля числа удалены (П1/§7.5); остаются уровни `STRONG`/`WEAK` | 11.3 |
| 16 | `lunar_prefix` в блоке `element_day`, но в API сверху | `lunar_prefix` — общий атрибут дня, возвращается сверху; дублируется в тексте `element_day` при активном треке | 5.4, 7.1, 11.4 |
| 17 | `module_flags` vs `feature_flags`; версии `3.0` vs `3.0.0` | `feature_flags` — версионируемый конфиг возможностей; `module_flags` — runtime kill-switch/rollout. `fact_version="3.1"`, `version="3.1.0"`, отдельно `config_version` | 8, 9, 10 |
| 18 | Секта умножает скор (отрицательный скор «улучшается») | Секта и случайная сила — аддитивные поправки; ретроградность и «под лучами» — аддитивные штрафы | 4.2 |
| 19 | Орб берётся только по первой планете; аспекты к углам не считаются | Орб пары = `min(orb(p1), orb(p2)) + (1° если угол/точка)`; ASC/MC включаются в натальные аспекты при наличии | 3.3.9 |
| 20 | Таблицы `users` UUID конфликтуют с существующей `users BIGSERIAL` | Все новые таблицы — в отдельной PostgreSQL-схеме `astrology`; `user_id BIGINT REFERENCES public.users(id)` | 9 |
| 21 | `prediction` не хранит версию конфига/привязку к ядру | Добавлены `config_version`, `birth_data_id`, `kernel_id`; события пишутся только для `status=ok` | 8.1, 9 |
| 22 | День столпа BaZi по гражданской полуночи, хотя заявлена граница 23:00 | Граница 23:00 реализована: при local time ≥ 23:00 день столпа = следующие сутки; `day_boundary_warning=True` | 4.5 |
| 23 | Окно перцентиля «первые 90 дней — синтетика» | Синтетика отменена: детерминированный бэкфилл полного окна 365 дней; кэш глобальных снимков неба | 6.1 |
| 24 | Соляр без формулы; `A_t`/CUSUM без деталей | Заданы формулы соляра, контурного сведения, `R_t`, CUSUM, Wilson/FDR | 5.2, 8 |
| 25 | `tzolkin` в `AstroFact` использовался как натальный и дневной одновременно | Разделено: `AstroFact.tzolkin_day` — на дату факта; `day_emblem` в прогнозе — Tzolkin даты прогноза | 3.3.13, 7.4 |

### 0.3. Временные и числовые конвенции

- Все даты/время в расчётах — UTC (tz-aware), кроме явно локальных (`BirthData.local_datetime`, `prediction_date`).
- Год в астрономических/даша-расчётах = **365.25 суток**.
- «День» для Tzolkin/BaZi/прогноза — локальная гражданская дата пользователя (в его IANA-зоне).
- Долготы 0–360°, знаки `Aries`..`Pisces`, дома 1–12.
- Округления в API: долготы/орбы — 4 знака, перцентили — 4 знака, `raw_score` — 4 знака; в UI-тексты числа не попадают.

---

## 1. Общие положения

### 1.1. Неизменяемые принципы

| ID | Принцип | Проверка |
|----|---------|----------|
| **П1** | Пользователь не видит расчётных данных (долгот, куспидов, орбов, названий традиций, чисел в текстах). Видны: линза → трек → градация → текст. | Линт запретного словаря и цифр в слое D; тест API-контракта |
| **П2** | Точность входа — минута. Секунды не запрашиваются и обнуляются. | Валидация `second == 0`; `seconds_stripped` в `warnings` |
| **П3** | Традиции не смешиваются в UI. Каждая работает как независимый трек. Названия традиций в UI запрещены. | Линт |
| **П4** | Никакого усреднения между треками. Никакого «итогового балла дня». | Статический анализ слоя C |
| **П5** | Шум-бюджет: на линзу ≤3 аспекта в треке `transits`, ≤3 активных трека, 1 лунный префикс, 1 герб дня на день. | Валидация при сборке ответа |
| **П6** | Любой элемент с неединственной формулировкой школы отсекается; спорные формулы фиксируются в конфиге с указанием выбранной школы. | Конфиг-ревью + тесты |

### 1.2. Архитектурные инварианты

| ID | Инвариант |
|----|-----------|
| **C1** | Запрещены любые операции между треками (сложение, умножение, усреднение). Конкорданс — единственная допустимая операция, и он только сравнивает перцентили (`max`, `min`, `spread`). |
| **C2** | `(track, gradation) → advice_id` и текст детерминированы; линза влияет только на слот `{lens}`. |
| **C3** | Kill-switch трека не меняет тексты остальных треков и их перцентили. |
| **C4** | `swe.calc_ut` вызывается не более одного раза на планету в рамках одного расчёта позиций. `AstroFact` создаётся один раз на пользователя/версию; `SkySnapshot` — один раз на момент UT и кэшируется глобально. |
| **C5** | `confidence` (абсолютный) — только метаданные. Градация — только из перцентиля. |
| **C6** | `SkySnapshot` не зависит от пользователя и места; натальный `AstroFact` хранит топоцентрическую Луну и дома. Транзитный движок не пересчитывает натальные позиции. |
| **C7** | Недостаток входных данных не роняет ответ: трек/линза получают `status="unavailable"` и `data_quality="incomplete"`/`"borderline"`; тексты остальных треков не зависят от этого. |

### 1.3. Решённые конфликты v8.0 ↔ v2.0 (сохраняются)

| Конфликт | Решение | Обоснование |
|----------|---------|-------------|
| Дом: Placidus vs Whole Sign | **Whole Sign — primary.** Placidus — feature-flag `house.placidus` для advanced. | Whole sign устойчив к минутной точности (П2). |
| Интеграция: кластеризация vs no-averaging | **Кластеризация отменяется.** Вместо неё — конкорданс на уровне линзы. | П4. |
| Confidence: абсолютный vs перцентиль | **Перцентиль — для градации.** Абсолютный `base_confidence` — метаданные. | Самокалибровка шкалы. |
| Орбы: таблица по планетам vs по группам | **Группы v2.0:** Sun/Moon 8°, Mercury–Mars 6°, Jupiter/Saturn 4°, Uranus–Pluto 2.5°, узлы 3°, к углам/точкам +1°. | П6. |
| Mesopotamian planetary day | **Отбросить.** | Дублирует Chinese day pillar. |
| Арабские части: 6 vs 2 | **4:** Fortune, Spirit, Career, Marriage. Children/Death — отбросить. | П5, П6. |
| Аспектные паттерны | **Оставить** как натальный Western-трек уровня 2. | Не шум; орбы отдельные. |
| Tzolkin как скоринг vs вес 0 | **Вес 0.** Только архетип/герб дня. | Нет предсказательной силы. |
| `/natal` endpoint | **Оставить** (advanced, feature-flag). Не показывать в default UI. | Отладка и аудит. |
| Тип дня BaZi: 5 категорий vs 6 отношений | **5 категорий:** `Офицер`, `Богатство`, `Семья` (= тот же элемент), `Выход`, `Ресурс`. | Покрывает все 5 элементов; «Семья» = отношения «свой/равный». |
| Соляр: неявный вклад | **Вклад 0.5**, считается по ASC соляра в месте рождения; см. 5.2. | Детерминизм. |

### 1.4. Версии

- `fact_version = "3.1"`, `kernel_version = "3.1"`, `snapshot_version = "3.1"`.
- `version` API/прогноза = `"3.1.0"`.
- `config_version` = версия бандла конфигурации, например `"cfg-1.0.0"`; хранится рядом с прогнозом и событиями.
- `ephemeris_version` = `swe.version` (строка).

---

## 2. Архитектура и расположение кода

```
app/backend/astrology/
├── core/            # Слой 0: time, ephemeris, facts, aspects, patterns, solar, tzolkin, nakshatra, stability, dignity_tables
├── kernel/          # Слой A: natal, dignity, significators, dasha, bazi, arabic
├── engines/         # Слой B: transits, contour, element_day, lunar
├── scoring/         # Слой C: percentile, gradation, concordance, pipeline, quality
├── presentation/    # Слой D: texts, lint, render
├── telemetry/       # Слой E: events, metrics, disable
├── config/          # версионируемые таблицы (§10, Приложение A) + loader
├── api/             # FastAPI router /api/v1/*, schemas, auth-адаптер
├── migrations/      # SQL-миграции схемы astrology
└── tests/           # pytest-тесты (§12)
```

Поток данных:

```
BirthData ──► core/time ──► core/facts.build_astro_fact ──► AstroFact (натальный, immutable)
                                   │
                                   ▼
                            kernel.build_natal_kernel ─────► NatalKernel (immutable)
SkySnapshot (глобальный кэш) ──────┐
                                   ▼
                    engines: transits (natal + sky), contour (kernel + date),
                             element_day (kernel + day pillar), lunar (sky)
                                   ▼
                    list[TrackScore] (по одному на трек; независимы)
                                   ▼
                    scoring: percentile per track → gradation → concordance
                                   ▼
                    presentation: advice_id → template → lint
                                   ▼
                    API response + telemetry events
```

### 2.1. Кэширование и производительность

- `SkySnapshot` кэшируется по ключу `(jd_ut_rounded_seconds, ephemeris_version)`. Транзитный снимок дня строится на **12:00 локального времени пользователя** даты прогноза (переведённого в UTC).
- Натальный `AstroFact`/`NatalKernel` материализуются в БД (`natal_kernel`) и переиспользуются.
- Сырые скоры треков для окна 365 дней детерминированы; допускается ночной батч-пересчёт и кэш `daily_track_scores(user_id, date, track, raw_score, config_version)`. Горячий `/predict` не обязан считать 365 снимков заново.
- Цель производительности: тёплый `/predict` ≤ 500 мс, холодный (с кэшем снимков) ≤ 2 с на пользователя.

---

## 3. Слой 0 — Астрономический факт

### 3.1. Вход: `BirthData`

```python
@dataclass(frozen=True)
class BirthData:
    local_datetime: datetime        # naive, second == 0
    timezone: str                   # IANA (Europe/Moscow), НЕ offset
    latitude: float                 # -90..90
    longitude: float                # -180..180
    time_accuracy: str              # "exact" | "approximate" | "unknown"
    uncertainty_minutes: int        # exact=2, approximate=15|180|360, unknown=1440
```

Валидация при создании (ошибки валидации → `BirthDataError`, API 400):

- `local_datetime.second`: если ≠ 0 — обнулить и добавить `"seconds_stripped"` в `warnings`.
- `timezone`: должен разрешаться `ZoneInfo(timezone)`; строки с offset (`UTC+3`, `+03:00`, `GMT+3`) и неизвестные имена запрещены.
- `latitude ∈ [-90, 90]`, `longitude ∈ [-180, 180]`.
- `time_accuracy ∈ {"exact", "approximate", "unknown"}`.
- `uncertainty_minutes`:
  - `exact` → ровно `2`;
  - `approximate` → одно из `{15, 180, 360}` (по умолчанию в API `180`, если не передано);
  - `unknown` → ровно `1440`.
- В API `POST /birth` поле `uncertainty_minutes` опционально; для `exact`/`unknown` игнорируется и нормализуется, для `approximate` проверяется по множеству.

### 3.2. Структуры

```python
@dataclass(frozen=True)
class PlanetPos:
    longitude: float                     # 0-360, тропическая
    latitude: float                      # -90..90
    speed_long: float                    # °/сутки
    speed_lat: float                     # °/сутки
    speed_decl: float                    # °/сутки (аналитически из долготы/широты)
    distance: float                      # AU
    declination: float                   # -90..90
    retrograde: bool                     # speed_long < 0
    sign: str                            # "Aries".."Pisces"
    sign_degree: float                   # 0-30
    dignity: dict                        # {"ruler": bool, "exaltation": bool,
                                         #  "detriment": bool, "fall": bool}
    house_whole_sign: Optional[int]      # 1-12; None если дома недоступны
    house_placidus: Optional[int]        # 1-12; None если Placidus не считался

@dataclass(frozen=True)
class HouseCusp:
    cusp: float                          # 0-360 (whole sign: 0° знака)
    sign: str

@dataclass(frozen=True)
class Aspect:
    planet1: str
    planet2: str
    aspect_type: str                     # conjunction|sextile|square|trine|quincunx|opposition|parallel
    angle: float                         # фактический угол/разница склонений
    orb: float                           # отклонение от точного
    orb_max: float                       # применённый орб
    strength: float                      # 0..1 = 1 - orb/orb_max
    applying: bool

@dataclass(frozen=True)
class TzolkinDay:
    number: int                          # 1-13
    name: str                            # "Imix".."Ahau" (внутреннее, не в UI)
    archetype_id: str                    # нейтральный ID A01..A20
    archetype_label: str                 # нейтральная русская подпись (для UI)

@dataclass(frozen=True)
class StabilityFlags:
    card_stability: str                  # stable|unstable
    nakshatra_stability: str             # stable|borderline|unstable
    dasha_stability: str                 # stable|borderline|unstable
    sun_sign_stability: str              # stable|borderline
    moon_sign_stability: str             # stable|borderline
    day_boundary_warning: bool           # рождение 23:00–23:59 (BaZi)

@dataclass(frozen=True)
class SkySnapshot:
    """Глобальный геоцентрический снимок неба на момент UT. Без привязки к пользователю."""
    jd_ut: float
    utc_datetime: datetime               # tz-aware UTC
    planets_tropical: dict[str, PlanetPos]   # Sun..Pluto, NorthNode, SouthNode (geocentric Moon)
    solar_term: str
    solar_term_index: int                # 0=Lichun .. 23=Dahan
    snapshot_version: str                # "3.1"
    ephemeris_version: str
    calculated_at: datetime

@dataclass(frozen=True)
class AstroFact:
    birth_data: BirthData
    tz_confirmed: bool
    warnings: tuple[str, ...]            # например ("seconds_stripped", "dst_ambiguous")

    # Время
    jd_ut: float
    utc_datetime: datetime
    local_datetime: datetime             # tz-aware local

    # Флаги стабильности
    stability: StabilityFlags

    # Планеты (натальные; Луна топоцентрическая)
    planets_tropical: dict[str, PlanetPos]   # Sun..Pluto, NorthNode, SouthNode
    planets_sidereal: dict[str, PlanetPos]   # только для даша-модуля; не покидают kernel

    # Дома
    house_system: str                    # "whole_sign" | "whole_sign_fallback" | "placidus" | "none"
    houses_whole_sign: Optional[dict[int, HouseCusp]]
    houses_placidus: Optional[dict[int, HouseCusp]]
    asc: Optional[float]                 # None при unknown/unstable карте
    mc: Optional[float]

    # Айанамша
    ayanamsa: float
    ayanamsa_type: str                   # "lahiri"

    # День/ночь
    is_daytime: Optional[bool]           # None в полярных регионах/на границе горизонта

    # Аспекты
    aspects: list[Aspect]
    patterns: list[dict]

    # Восход/закат локальной даты рождения
    sunrise_jd: Optional[float]
    sunset_jd: Optional[float]

    # Производные
    solar_term: str
    solar_term_index: int
    tzolkin_day: TzolkinDay              # Tzolkin локальной даты факта (натальной)
    moon_nakshatra: Optional[dict]       # None при unknown

    # Метаданные
    fact_version: str                    # "3.1"
    ephemeris_version: str
    calculated_at: datetime
```

Примечания:
- `SkySnapshot` заполняет `planets_tropical` без домов и без топоцентрической Луны; `house_whole_sign = None`, `house_placidus = None`.
- `AstroFact` при `time_accuracy="unknown"` или `card_stability="unstable"`: `asc = mc = None`, `houses_whole_sign = houses_placidus = None`, `house_system = "none"`, у планет `house_whole_sign = None`, `house_placidus = None`.
- `AstroFact` при `card_stability="stable"` и включённом флаге `house.placidus`: `house_system="placidus"`, `houses_placidus` заполнены (fallback при `|lat|>66°` → `"whole_sign_fallback"`, `houses_placidus=None`).

### 3.3. Порядок расчёта

#### 3.3.1. `local_to_utc` с обработкой DST

`zoneinfo` не бросает `AmbiguousTimeError`/`NonExistentTimeError`; классифицируем время явно:

```python
def local_to_utc(
    local_dt: datetime,
    tz_name: str,
    is_dst: Optional[bool] = None,
) -> tuple[datetime, bool, str]:
    """
    Возвращает (utc_dt, tz_confirmed, warning).
    warning: "" | "dst_ambiguous" | "dst_nonexistent".
    """
    tz = ZoneInfo(tz_name)
    dt0 = local_dt.replace(tzinfo=tz, fold=0)
    dt1 = local_dt.replace(tzinfo=tz, fold=1)
    off0, off1 = dt0.utcoffset(), dt1.utcoffset()

    def roundtrip_ok(dt: datetime) -> bool:
        back = dt.astimezone(timezone.utc).astimezone(tz)
        return back.replace(tzinfo=None) == local_dt

    ok0, ok1 = roundtrip_ok(dt0), roundtrip_ok(dt1)
    if off0 == off1 and ok0:
        return dt0.astimezone(timezone.utc), True, ""

    if ok0 and ok1 and off0 != off1:
        # Ambiguous (fall back): стандартное время = меньший UTC-offset
        if is_dst is not None:
            chosen = dt0 if (off0 > off1) == bool(is_dst) else dt1
        else:
            chosen = dt0 if off0 <= off1 else dt1
        return chosen.astimezone(timezone.utc), False, "dst_ambiguous"

    if not ok0 and not ok1:
        # NonExistent (spring gap): сдвиг на +1 час вперёд
        shifted = local_dt + timedelta(hours=1)
        chosen = shifted.replace(tzinfo=tz, fold=0)
        return chosen.astimezone(timezone.utc), False, "dst_nonexistent"

    # Один из fold валиден (редкий случай) — берём валидный
    chosen = dt0 if ok0 else dt1
    return chosen.astimezone(timezone.utc), False, ""
```

Правила:
- `tz_confirmed = (warning == "")`; если внешний геокодер явно вернул `tz_confirmed=False`, итог `False` (AND).
- `warnings` факта включает `warning`, если не пусто.
- **IANA — источник истины** для исторических смещений (включая СССР: декретное время с 1930, летнее с 1981, отмены/возвраты). Ручная таблица `tz_rules` (8.11) не прибавляется к IANA автоматически; она применяется только к зонам/периодам с явным флагом `override_iana=true` в конфиге. Это исключает двойной учёт +1ч.
- Тест 11.9 проверяет 50 кейсов СССР по `zoneinfo` (см. 12.1): 1930, 1981–1991, 1991, 2011–2014, Москва/Киев/Минск/Алма-Ата и др.

#### 3.3.2. Юлианская дата

```python
def to_julian_day(utc_dt: datetime) -> float:
    return swe.julday(
        utc_dt.year, utc_dt.month, utc_dt.day,
        utc_dt.hour + utc_dt.minute / 60.0,  # second всегда 0
    )
```

#### 3.3.3. Планеты

```python
PLANET_IDS = {
    "Sun": swe.SUN, "Moon": swe.MOON, "Mercury": swe.MERCURY,
    "Venus": swe.VENUS, "Mars": swe.MARS, "Jupiter": swe.JUPITER,
    "Saturn": swe.SATURN, "Uranus": swe.URANUS, "Neptune": swe.NEPTUNE,
    "Pluto": swe.PLUTO, "NorthNode": swe.MEAN_NODE,
}

class EphemerisError(RuntimeError): ...

def calc_planets(
    jd_ut: float, lat: float, lon: float, topocentric_moon: bool,
) -> dict[str, PlanetPos]:
    """Один вызов swe.calc_ut на планету. Ошибки — через swisseph.Error."""
    result: dict[str, PlanetPos] = {}
    for name, pid in PLANET_IDS.items():
        flags = swe.FLG_SWIEPH | swe.FLG_SPEED
        if topocentric_moon and name == "Moon":
            flags |= swe.FLG_TOPOCENTRIC
        try:
            retflag, xx = swe.calc_ut(jd_ut, pid, flags)
        except swe.Error as e:
            raise EphemerisError(f"swe.calc_ut failed for {name}: {e}") from e
        # retflag — битовая маска; ошибка уже выброшена исключением.
        # Допустимо логировать, если (retflag & swe.FLG_SWIEPH) == 0 (fallback на Moshier).
        longitude, latitude, distance, speed_long, speed_lat, speed_dist = xx
        eps = obliquity(jd_ut)
        declination = compute_declination(longitude, latitude, eps)
        speed_decl = compute_declination_speed(longitude, latitude, speed_long, speed_lat, eps)
        result[name] = PlanetPos(
            longitude=longitude % 360,
            latitude=latitude,
            speed_long=speed_long,
            speed_lat=speed_lat,
            speed_decl=speed_decl,
            distance=distance,
            declination=declination,
            retrograde=speed_long < 0,
            sign=get_sign(longitude),
            sign_degree=longitude % 30,
            dignity=calculate_dignity_flags(name, longitude),
            house_whole_sign=None,
            house_placidus=None,
        )
    # Южный узел = Северный + 180°
    nn = result["NorthNode"]
    sn_lon = (nn.longitude + 180.0) % 360
    result["SouthNode"] = replace(
        nn,
        longitude=sn_lon,
        latitude=-nn.latitude,
        speed_lat=-nn.speed_lat,
        speed_decl=-nn.speed_decl,
        declination=-nn.declination,
        sign=get_sign(sn_lon),
        sign_degree=sn_lon % 30,
        dignity=calculate_dignity_flags("SouthNode", sn_lon),
    )
    return result
```

- Топоцентрическая Луна используется **только** в натальном `AstroFact` (включая дашу/накшатру). Для `SkySnapshot` (транзиты) Луна геоцентрическая.
- `obliquity(jd_ut)`: `swe.calc_ut(jd_ut, swe.ECL_NUT, 0)`; это не планета, вызов не нарушает C4. `compute_declination` и `compute_declination_speed` — аналитические формулы:
  - `sin δ = sin β cos ε + cos β sin ε sin λ`
  - скорость: дифференциал по `λ, β` с `dλ = speed_long`, `dβ = speed_lat` (рад/сутки).
- `calculate_dignity_flags` использует таблицы §4.2 (обитель/экзальтация/падение/изгнание); для узлов и внешних планет все флаги `False`.

#### 3.3.4. Дома Whole Sign (primary)

```python
def calculate_houses_whole_sign(asc_tropical: float) -> dict[int, HouseCusp]:
    asc_sign_idx = int(asc_tropical / 30)
    return {
        i: HouseCusp(cusp=((asc_sign_idx + i - 1) % 12) * 30.0,
                     sign=SIGNS[(asc_sign_idx + i - 1) % 12])
        for i in range(1, 13)
    }
```

#### 3.3.5. Дома Placidus (feature-flag `house.placidus`)

```python
def calculate_houses_placidus(jd_ut: float, lat: float, lng: float):
    """Возвращает (houses, asc, mc) или None при ошибке/полярной широте."""
    if abs(lat) > 66.0:
        return None
    try:
        cusps, ascmc = swe.houses(jd_ut, lat, lng, b'P')
    except swe.Error:
        return None
    houses = {
        i: HouseCusp(cusp=cusps[i - 1] % 360.0, sign=get_sign(cusps[i - 1]))
        for i in range(1, 13)
    }
    return houses, ascmc[0] % 360.0, ascmc[1] % 360.0
```

Правила:
- Если `time_accuracy="unknown"` → углы не считаются: `house_system="none"`, `asc=mc=houses=None`.
- Иначе считаем `swe.houses(jd_ut, lat, lng, b'W')` (whole sign) для `asc/mc`; при `card_stability="unstable"` (см. 3.3.15) углы и дома отбрасываются в факте: `asc=mc=None`, `houses_* = None`, `house_system="none"` (для движков это равносильно unavailable угловых целей и арабских частей). Внутри расчёта флагов стабильности временный ASC считается, но в факт не попадает.
- При `house.placidus=true` и успехе: `house_system="placidus"`; иначе `"whole_sign"`; при `|lat|>66°` и запрошенном Placidus: `"whole_sign_fallback"`.
- `house_whole_sign` для каждой планеты заполняется по знаку: `(sign_idx - asc_sign_idx) % 12 + 1`; для `house_placidus` — по куспидам.

#### 3.3.6. Айанамша Lahiri

```python
def get_ayanamsa_lahiri(jd_ut: float) -> float:
    swe.set_sid_mode(swe.SIDM_LAHIRI)
    return swe.get_ayanamsa_ut(jd_ut)
```

#### 3.3.7. Сидерические позиции

```python
def to_sidereal(planets: dict[str, PlanetPos], ayanamsa: float) -> dict[str, PlanetPos]:
    return {
        name: replace(
            pos,
            longitude=(pos.longitude - ayanamsa) % 360.0,
            sign=get_sign((pos.longitude - ayanamsa) % 360.0),
            sign_degree=(pos.longitude - ayanamsa) % 30.0,
            dignity=calculate_dignity_flags(name, (pos.longitude - ayanamsa) % 360.0),
            house_whole_sign=None,
            house_placidus=None,
        )
        for name, pos in planets.items()
    }
```

Инвариант: сидерические позиции не покидают даша-модуль. Vedic-тезисы в UI отсутствуют.

#### 3.3.8. День/ночь (`is_daytime`)

День/ночь определяется по фактическому положению Солнца, а не по whole-sign домам:

```python
def compute_is_daytime(
    jd_ut: float, lat: float, lng: float,
    sunrise_jd: Optional[float], sunset_jd: Optional[float],
) -> Optional[bool]:
    if sunrise_jd is None or sunset_jd is None:
        return None                      # полярный день/ночь, нет восхода/заката
    altitude = sun_altitude_deg(jd_ut, lat, lng)  # swe.azalt
    if abs(altitude - (-0.833)) < 0.5:
        return None                      # Солнце на горизонте — неоднозначно
    return altitude > -0.833             # верхний край диска над горизонтом
```

- При полярном дне/ночи `swe.rise_trans` возвращает ошибку → `sunrise_jd = sunset_jd = None` → `is_daytime = None` (тест 11.20).
- Тесты 11.10/11.11 используют неполярные фикстуры: Солнце в whole-sign 10-м доме в дневное время → `True`; в 4-м доме ночью → `False`.
- `compute_stability_flags` не использует `is_daytime`; для секты при `is_daytime=None` секта не применяется (см. 4.2).

#### 3.3.9. Аспекты

```python
ASPECT_ANGLES = {
    "conjunction": 0.0, "sextile": 60.0, "square": 90.0,
    "trine": 120.0, "quincunx": 150.0, "opposition": 180.0,
}

ASPECT_ORBS = {
    "Sun": 8.0, "Moon": 8.0,
    "Mercury": 6.0, "Venus": 6.0, "Mars": 6.0,
    "Jupiter": 4.0, "Saturn": 4.0,
    "Uranus": 2.5, "Neptune": 2.5, "Pluto": 2.5,
    "NorthNode": 3.0, "SouthNode": 3.0,
}
ANGLE_BONUS = 1.0
ANGLE_POINTS = {"ASC", "MC"}          # + арабские части при транзитах

def get_orb(planet: str, is_angle: bool = False) -> float:
    return ASPECT_ORBS.get(planet, 6.0) + (ANGLE_BONUS if is_angle else 0.0)

def get_pair_orb_max(p1: str, p2: str) -> float:
    return min(get_orb(p1, p1 in ANGLE_POINTS), get_orb(p2, p2 in ANGLE_POINTS))

def get_aspects_between(
    lon1: float, speed1: float, decl1: float, speed_decl1: float,
    lon2: float, speed2: float, decl2: float, speed_decl2: float,
    max_orb: float,
) -> tuple[Optional[str], float, float, bool]:
    """
    Возвращает (aspect_type, orb, strength, applying) для первого подходящего
    мажорного аспекта, иначе None. Для пар «планета–планета» вызывается по
    всем парам; для углов/точек — аналогично с max_orb по паре.
    """
    diff = (lon1 - lon2) % 360.0
    angle = min(diff, 360.0 - diff)          # 0..180
    best = None
    for aspect_type, aspect_angle in ASPECT_ANGLES.items():
        orb = abs(angle - aspect_angle)
        if orb <= max_orb:
            # ближайшая знаковая ошибка по модулю 360°
            signed = ((diff - aspect_angle + 180.0) % 360.0) - 180.0
            rel_speed = speed1 - speed2
            applying = abs(signed) > 1e-9 and (signed * rel_speed) < 0
            candidate = (aspect_type, orb, 1.0 - orb / max_orb, applying)
            if best is None or orb < best[1]:
                best = candidate
    # Параллель по склонению (орб 1.0°, вес 0.5 в движке транзитов)
    decl_orb = abs(decl1 - decl2)
    if decl_orb <= 1.0:
        rel_decl_speed = speed_decl1 - speed_decl2
        decl_applying = abs(decl1 - decl2) > 1e-9 and ((decl1 - decl2) * rel_decl_speed) < 0
        cand = ("parallel", decl_orb, 1.0 - decl_orb / 1.0, decl_applying)
        if best is None or decl_orb < best[1]:
            best = cand
    return best
```

Правила:
- `orb` в `Aspect` — отклонение от точного угла; `angle` — фактическая угловая дистанция (0..180) или разница склонений для `parallel`.
- Орб пары — `min` орбов двух объектов (+1° к объекту-углу/точке). Это делает аспект симметричным и консервативным по П5.
- `applying` корректен для конъюнкции через 0° и оппозиции через 180° (проверено формулой ближайшей знаковой ошибки). При точном аспекте `applying=False`.
- В натальные `fact.aspects` включаются: пары планет (кроме Южного узла как самостоятельного инициатора; он участвует только через Северный узел/не дублируется), плюс `ASC`/`MC`, если они доступны. Для `ASC`/`MC` `speed_long = 0` (натальные углы считаются неподвижными для `applying`), `speed_decl = 0`.
- `strength` ограничивается `[0, 1]`.
- Для `parallel` в натальных аспектах `strength = 1 - decl_orb/1.0`; в транзитах дополнительно умножается на 0.5 (см. 5.1).

#### 3.3.10. Паттерны

```python
PATTERN_ORBS = {"grand_trine": 5.0, "t_square": 5.0, "yod": 3.0, "stellium": None}
PATTERN_PLANETS = ["Sun", "Moon", "Mercury", "Venus", "Mars",
                   "Jupiter", "Saturn", "Uranus", "Neptune", "Pluto"]
STELLIUM_MIN = 3
```

- **Grand Trine:** triple из `PATTERN_PLANETS`, все 3 пары — `trine`, орб пары ≤5°.
- **T-Square:** оппозиция (орб ≤5°) + две планеты/одна вершина `apex` в квадрате (орб ≤5°) к обоим концам оппозиции.
- **Yod:** секстиль (орб ≤3°) + два квинконса (орб ≤3°) к одной вершине `apex`.
- **Stellium:** ≥3 планеты из `PATTERN_PLANETS` в одном знаке (без орба).
- Орбы паттернов отдельные от `ASPECT_ORBS`; берутся аспекты из `fact.aspects` с орбом ≤ порога (или пересчитываются по точным долготам с порогом паттерна — предпочтительно пересчитывать, чтобы не зависеть от планетарного орба; нормативно: пересчёт по долготам с порогом паттерна).
- Дедупликация: ключ `(type, tuple(sorted(planets)), apex)`.
- `patterns` заполняется с Фазы 1 (пустой список, если паттернов нет); детекция включается в Фазе 4 по флагу `features.patterns`, но структура и тесты функций готовы с Фазы 1.

#### 3.3.11. Восход/закат

```python
def get_sunrise_sunset(
    local_date: date, tz_name: str, lat: float, lng: float,
) -> tuple[Optional[float], Optional[float]]:
    """Восход и закат для локальной гражданской даты рождения/прогноза."""
    start_utc = local_date_at_utc(local_date, tz_name)  # 00:00 локально → UTC
    jd0 = to_julian_day(start_utc)
    geopos = (lng, lat, 0.0)
    sunrise_jd = sunset_jd = None
    try:
        res, tret = swe.rise_trans(jd0, swe.SUN, swe.CALC_RISE | swe.BIT_DISC_CENTER,
                                   geopos, 0.0, 0.0, swe.FLG_SWIEPH)
        if res == 0 and 0.0 <= (tret[0] - jd0) < 1.0:
            sunrise_jd = tret[0]
        res, tret = swe.rise_trans(jd0, swe.SUN, swe.CALC_SET | swe.BIT_DISC_CENTER,
                                   geopos, 0.0, 0.0, swe.FLG_SWIEPH)
        if res == 0 and 0.0 <= (tret[0] - jd0) < 1.0:
            sunset_jd = tret[0]
    except swe.Error:
        return None, None
    return sunrise_jd, sunset_jd
```

- Полярные регионы: при отсутствии восхода/заката возвращается `(None, None)`.
- Поиск ограничен локальными сутками (`0 <= tret - jd0 < 1`), чтобы не поймать следующий день.

#### 3.3.12. Солнечный термин

```python
SOLAR_TERMS_BY_ANGLE = [
    (0, "Chunfen"), (15, "Qingming"), (30, "Guyu"), (45, "Lixia"),
    (60, "Xiaoman"), (75, "Mangzhong"), (90, "Xiazhi"), (105, "Xiaoshu"),
    (120, "Dashu"), (135, "Liqiu"), (150, "Chushu"), (165, "Bailu"),
    (180, "Qiufen"), (195, "Hanlu"), (210, "Shuangjiang"), (225, "Lidong"),
    (240, "Xiaoxue"), (255, "Daxue"), (270, "Dongzhi"), (285, "Xiaohan"),
    (300, "Dahan"), (315, "Lichun"), (330, "Yushui"), (345, "Jingzhe"),
]
SOLAR_TERM_LICHUN_ORDER = [
    "Lichun", "Yushui", "Jingzhe", "Chunfen", "Qingming", "Guyu",
    "Lixia", "Xiaoman", "Mangzhong", "Xiazhi", "Xiaoshu", "Dashu",
    "Liqiu", "Chushu", "Bailu", "Qiufen", "Hanlu", "Shuangjiang",
    "Lidong", "Xiaoxue", "Daxue", "Dongzhi", "Xiaohan", "Dahan",
]

def get_solar_term(sun_longitude: float) -> tuple[str, int]:
    lon = sun_longitude % 360.0
    term = SOLAR_TERMS_BY_ANGLE[-1][1]
    for angle, name in SOLAR_TERMS_BY_ANGLE:
        if lon >= angle:
            term = name
        else:
            break
    return term, SOLAR_TERM_LICHUN_ORDER.index(term)
```

- `solar_term_index` — позиция от Lichun (0..23). Для `lon=320°` → `Lichun` (0), для `350°` → `Jingzhe` (2), для `310°` → `Dahan` (23), для `5°` → `Chunfen` (3).
- Месяцы BaZi: границы — чётные индексы `0,2,...,22` (Jie); `month_index = solar_term_index // 2` (0..11).

#### 3.3.13. Tzolkin (вес 0, только архетип)

```python
TZOLKIN_NAMES = [
    "Imix", "Ik", "Akbal", "Kan", "Chicchan", "Cimi", "Manik", "Lamat",
    "Muluc", "Oc", "Chuen", "Eb", "Ben", "Ix", "Men", "Cib",
    "Caban", "Etznab", "Cauac", "Ahau",
]
MAYA_CORRELATION_JDN = 584283          # 0.0.0.0.0 = 11.08.3114 до н.э. (юлианский)
TZOLKIN_EPOCH_OFFSET = 159             # 13.0.0.0.0 (2012-12-21) = 4 Ahau

def get_tzolkin_by_jdn(jdn: int) -> TzolkinDay:
    days = jdn - MAYA_CORRELATION_JDN
    kin = (days + TZOLKIN_EPOCH_OFFSET) % 260
    number = (kin % 13) + 1
    name = TZOLKIN_NAMES[kin % 20]
    return TzolkinDay(
        number=number,
        name=name,
        archetype_id=TZOLKIN_ARCHETYPES[name]["id"],
        archetype_label=TZOLKIN_ARCHETYPES[name]["label"],
    )

def jdn_from_date(local_date: date) -> int:
    # JDN гражданской даты: JD на 00:00 UT оканчивается на .5
    return int(swe.julday(local_date.year, local_date.month, local_date.day, 0.0) + 0.5)

def get_tzolkin_day(jd_ut: float) -> TzolkinDay:
    """Для тестового/утилитарного входа; день определяется по JDN (граница — полночь)."""
    return get_tzolkin_by_jdn(floor(jd_ut + 0.5))
```

- Для `AstroFact` и прогноза используется **локальная гражданская дата** (`get_tzolkin_by_jdn(jdn_from_date(local_date))`), а не `int(jd_ut)` (который менял день в полдень UT).
- Проверка: JDN 2456283 (2012-12-21, 13.0.0.0.0) → `days=1872000`, `kin=159` → `number=4`, `name="Ahau"`.
- Проверка 11.14: `jd=2461000` → `JDN=2461000`, `days=1876717`, `kin=196` → `number=2`, `name="Caban"` (не `7, Etznab`).
- Реестр 20 нейтральных архетипов — Приложение A.5; майянские имена в UI запрещены линтом.

#### 3.3.14. Накшатра Луны

```python
NAKSHATRAS = [
    "Ashwini", "Bharani", "Krittika", "Rohini", "Mrigashira", "Ardra",
    "Punarvasu", "Pushya", "Ashlesha", "Magha", "Purva Phalguni", "Uttara Phalguni",
    "Hasta", "Chitra", "Swati", "Vishakha", "Anuradha", "Jyeshtha",
    "Mula", "Purva Ashadha", "Uttara Ashadha", "Shravana", "Dhanishta",
    "Shatabhisha", "Purva Bhadrapada", "Uttara Bhadrapada", "Revati",
]
NAKSHATRA_LORDS = ["Ketu", "Venus", "Sun", "Moon", "Mars", "Rahu", "Jupiter", "Saturn", "Mercury"] * 3

def get_nakshatra(moon_sidereal_lon: float) -> dict:
    size = 360.0 / 27.0
    index = int(moon_sidereal_lon / size) % 27
    fraction = (moon_sidereal_lon % size) / size
    return {
        "index": index,
        "name": NAKSHATRAS[index],
        "pada": int(fraction * 4) + 1,
        "lord": NAKSHATRA_LORDS[index],
        "fraction_elapsed": fraction,
    }
```

- При `time_accuracy="unknown"` `moon_nakshatra = None` (момент времени неизвестен).
- Для даши используется топоцентрическая сидерическая Луна из `fact.planets_sidereal["Moon"]`.

#### 3.3.15. Флаги стабильности

```python
def compute_stability_flags(
    birth_data: BirthData,
    fact_inputs: ...,
    moon_speed: float,
    moon_sidereal_lon: float,
    asc_provider: Callable[[float], Optional[float]],  # jd_ut -> asc (swe.houses)
    sun_lon: float, sun_speed: float,
    moon_lon: float,
    dasha_ctx: Optional[dict],   # расстояния до границ MD/AD в днях
) -> StabilityFlags:
    unc = birth_data.uncertainty_minutes
    unknown = birth_data.time_accuracy == "unknown"
    unc_min = max(2, unc)

    # card_stability: окно ±2 мин (±4 при |lat|>55°); при unknown — unstable
    card_unc = max(unc_min, 4 if abs(birth_data.latitude) > 55.0 else 2)
    if unknown:
        card_stable = False
    else:
        a0 = asc_provider(jd_ut)
        aminus = asc_provider(jd_ut - card_unc / 1440.0)
        aplus = asc_provider(jd_ut + card_unc / 1440.0)
        card_stable = (a0 is not None and aminus is not None and aplus is not None
                       and get_sign(a0) == get_sign(aminus) == get_sign(aplus))

    # nakshatra_stability: ±15 мин фиксировано; unknown → unstable
    if unknown:
        nak_stable = "unstable"
    else:
        size = 360.0 / 27.0
        def nak_at(lon): return int((lon % 360.0) / size) % 27
        nak_t = nak_at(moon_sidereal_lon)
        nak_minus = nak_at(moon_sidereal_lon - moon_speed * 15.0 / 1440.0)
        nak_plus = nak_at(moon_sidereal_lon + moon_speed * 15.0 / 1440.0)
        if nak_t == nak_minus == nak_plus:
            nak_stable = "stable"
        elif unc >= 180:
            nak_stable = "unstable"
        else:
            nak_stable = "borderline"

    # dasha_stability
    if unknown or dasha_ctx is None:
        dasha_stable = "unstable"
    else:
        delta_fraction = (unc_min / 1440.0) * abs(moon_speed) / (360.0 / 27.0)
        # Сдвиг считается отдельно для MD и AD: 7 лет Кету -> ~24 сут при ±15 мин,
        # а не ~5 сут (5 сут получаются, если ошибочно взять длительность AD Кету).
        delta_days_md = delta_fraction * dasha_ctx["md_duration_days"]
        delta_days_ad = delta_fraction * dasha_ctx["ad_duration_days"]
        md_to_boundary = dasha_ctx["days_to_md_boundary"]
        ad_to_boundary = dasha_ctx["days_to_ad_boundary"]
        if delta_days_md >= md_to_boundary or delta_days_ad >= ad_to_boundary:
            dasha_stable = "unstable"
        elif (delta_days_md >= 0.5 * md_to_boundary
              or delta_days_ad >= 0.5 * ad_to_boundary):
            dasha_stable = "borderline"
        else:
            dasha_stable = "stable"

    # sun_sign_stability: аналитический сдвиг по скорости, без новых swe.calc_ut (C4)
    dt_days = unc_min / 1440.0
    s0 = get_sign(sun_lon)
    sm = get_sign((sun_lon - sun_speed * dt_days) % 360.0)
    sp = get_sign((sun_lon + sun_speed * dt_days) % 360.0)
    sun_stable = "stable" if s0 == sm == sp else "borderline"

    # moon_sign_stability: unknown → borderline по ТЗ
    if unknown:
        moon_stable = "borderline"
    else:
        dt_days = unc_min / 1440.0
        m0 = get_sign(moon_lon)
        mm = get_sign((moon_lon - moon_speed * dt_days) % 360.0)
        mp = get_sign((moon_lon + moon_speed * dt_days) % 360.0)
        moon_stable = "stable" if m0 == mm == mp else "borderline"

    return StabilityFlags(
        card_stability="stable" if card_stable else "unstable",
        nakshatra_stability=nak_stable,
        dasha_stability=dasha_stable,
        sun_sign_stability=sun_stable,
        moon_sign_stability=moon_stable,
        day_boundary_warning=(not unknown and birth_data.local_datetime.hour == 23),
    )
```

Пояснения:
- `dasha_ctx` содержит `md_duration_days` (длительность текущей махадаши в сутках), `ad_duration_days` (текущей антардаши), `days_to_md_boundary` и `days_to_ad_boundary` — расстояние в сутках от возраста прогноза до ближайшей границы MD/AD. Для `unknown` dasha-контекста нет → `dasha_stability="unstable"`.
- `test_dasha_stability_window` (11.15): при `unc=15`, `moon_speed=12.0°/сут`, махадаше Кету 7 лет (2556.75 сут) `delta_days_md = 0.009375 × 2556.75 = 23.97 ≈ 24.0 сут` (не 5: 5 сут получаются при ошибочном использовании длительности AD Кету ≈1.17 года).
- `card_stability` использует `asc_provider` (три вызова `swe.houses`), но `swe.calc_ut` для планет не вызывается — C4 соблюдён (минуты/скорости берутся из уже посчитанных позиций).
- Для `time_accuracy="unknown"`: `card_stability="unstable"`, `nakshatra_stability="unstable"`, `dasha_stability="unstable"`, `moon_sign_stability="borderline"`, `sun_sign_stability` — по дате (ставится по скорости Солнца; при ±1440 мин почти всегда borderline/stable в зависимости от близости границы).

---

## 4. Слой A — Натальное ядро

### 4.1. `NatalKernel`

```python
@dataclass(frozen=True)
class NatalKernel:
    # Тропическое ядро
    dignity_scores: dict[str, dict]           # planet -> {score, dignities, strength, breakdown}
    significator_strength: dict[str, str]     # planet/point -> STRONG|WEAK|LATENT
    lens_significators: dict[str, list[str]]  # lens -> [resolved planet/point names]

    # Даша-модуль (скрыт; None при unknown time)
    dasha_timeline: Optional[list[dict]]      # [{planet, start_age, end_age, duration, start_date, end_date}]
    current_mahadasha: Optional[dict]         # на момент kernel.calculated_at (для аудита)
    current_antardasha: Optional[dict]
    moon_nakshatra: Optional[dict]

    # BaZi (None до Фазы 2; поля структуры фиксированы с Фазы 1)
    bazi_year_pillar: Optional[dict]          # {stem, branch, element, animal, index, stem_name, branch_name}
    bazi_month_pillar: Optional[dict]
    bazi_day_pillar: Optional[dict]
    bazi_hour_pillar: Optional[dict]          # None при unknown time
    day_master_element: Optional[str]         # элемент небесного ствола дня

    # Tzolkin (вес 0)
    tzolkin_archetype: str                    # натальный archetype_id (A01..A20)

    # Флаги
    kernel_version: str                       # "3.1"
    calculated_at: datetime
```

- При `time_accuracy="unknown"` или `card_stability="unstable"` дasha-поля = `None`, `moon_nakshatra` может быть заполнен только если `nakshatra_stability != "unstable"`; для `unknown` всегда `None`.
- `significator_strength` заполнен для всех имён из `lens_significators` после резолва; для углов и жребиев сила наследуется от управителя знака (для `ASC`/`MC`) или от планеты-сигнификатора жребия (Fortune → Venus/Jupiter? — по конфигу; нормативно: `Fortune`/`Spirit` наследуют силу управителя своего знака; `Career` — силу `MC`; `Marriage` — силу управителя знака жребия). Все `ruler_N` резолвятся в планету-управителя знака N-го whole-sign дома.

### 4.2. Достоинства и сила

#### 4.2.1. Таблицы

Дом/изгнание (традиционные управители):

| Знак | Управитель | Экзальтация | Изгнание | Падение |
|------|------------|-------------|----------|---------|
| Aries | Mars | Sun | Venus | Saturn |
| Taurus | Venus | Moon | Mars | — |
| Gemini | Mercury | — | Jupiter | — |
| Cancer | Moon | Jupiter | Saturn | Mars |
| Leo | Sun | — | Saturn | — |
| Virgo | Mercury | Mercury | Jupiter | Venus |
| Libra | Venus | Saturn | Mars | Sun |
| Scorpio | Mars | — | Venus | Moon |
| Sagittarius | Jupiter | — | Mercury | — |
| Capricorn | Saturn | Mars | Moon | Jupiter |
| Aquarius | Saturn | — | Sun | — |
| Pisces | Jupiter | Venus | Mercury | Mercury |

Классические достоинства применяются только к 7 планетам (Sun..Saturn). Внешние планеты (Uranus/Neptune/Pluto) и узлы: все флаги `False`, классические достоинства не начисляются (П6: современные управители/падения в v3.1 не используются).

Триплицитет (секта; +3):

| Стихия | Дневной управитель | Ночной управитель |
|--------|--------------------|-------------------|
| Fire (Aries, Leo, Sagittarius) | Sun | Jupiter |
| Earth (Taurus, Virgo, Capricorn) | Venus | Moon |
| Air (Gemini, Libra, Aquarius) | Saturn | Mercury |
| Water (Cancer, Scorpio, Pisces) | Venus | Mars |

Если `is_daytime is None` — триплицитет не начисляется.

Египетские термы (bound, +2) — границы в градусах знака:

| Знак | 0–... | Управители по порядку |
|------|-------|-----------------------|
| Aries | 6, 12, 20, 25, 30 | Jupiter, Venus, Mercury, Mars, Saturn |
| Taurus | 8, 14, 22, 27, 30 | Venus, Mercury, Jupiter, Saturn, Mars |
| Gemini | 6, 12, 17, 24, 30 | Mercury, Jupiter, Venus, Mars, Saturn |
| Cancer | 7, 13, 19, 26, 30 | Mars, Venus, Mercury, Jupiter, Saturn |
| Leo | 6, 11, 18, 24, 30 | Jupiter, Venus, Saturn, Mercury, Mars |
| Virgo | 7, 17, 21, 25, 30 | Mercury, Venus, Jupiter, Mars, Saturn |
| Libra | 6, 14, 21, 28, 30 | Saturn, Mercury, Jupiter, Venus, Mars |
| Scorpio | 7, 11, 19, 24, 30 | Mars, Venus, Mercury, Jupiter, Saturn |
| Sagittarius | 12, 17, 21, 26, 30 | Jupiter, Venus, Mercury, Saturn, Mars |
| Capricorn | 7, 14, 22, 26, 30 | Mercury, Jupiter, Venus, Saturn, Mars |
| Aquarius | 7, 13, 20, 25, 30 | Mercury, Venus, Jupiter, Mars, Saturn |
| Pisces | 12, 16, 19, 28, 30 | Venus, Jupiter, Mercury, Mars, Saturn |

Деканы (Chaldean, +1): последовательность управителей `Mars, Sun, Venus, Mercury, Moon, Saturn, Jupiter` циклически, начиная с 0° Aries и далее по 10° через все 360° (36 деканов). Декан планеты — тот, чей сегмент `10°` содержит долготу планеты.

#### 4.2.2. Числовая формула

```python
DIGNITY_POINTS = {
    "ruler": +5, "exaltation": +4, "triplicity": +3,
    "bound": +2, "decan": +1, "detriment": -4, "fall": -3,
}
SECT_ADJ = {  # аддитивно, не умножением
    "Saturn": {"in_sect": +1.0, "out_of_sect": -1.0},
    "Mars":   {"in_sect": +1.0, "out_of_sect": -1.0},
    "Jupiter":{"in_sect": +1.0, "out_of_sect": 0.0},
    "Venus":  {"in_sect": +1.0, "out_of_sect": 0.0},
}
ACCIDENTAL = {"angular": +3.0, "succedent": +1.0, "cadent": 0.0,
              "retrograde": -1.0, "under_beams": -1.0}
STRONG_THRESHOLD = 3.0
WEAK_THRESHOLD = -2.0
```

- Секта: `in_sect` для дневных планет (Sun, Jupiter, Saturn) при `is_daytime=True` и ночных (Moon, Venus, Mars) при `is_daytime=False`; для Saturn/Mars/Jupiter/Venus применяется `SECT_ADJ`; для остальных 0. При `is_daytime is None` — 0.
- Случайная сила: дом whole-sign 1/10/7/4 — angular; 2/5/8/11 — succedent; остальные cadent. Если дом недоступен — 0.
- Ретроградность: `-1` (не умножение); «под лучами»: элонгация от Солнца < 15° (только для Mercury/Venus? нормативно: для всех планет, кроме Sun/Moon/узлов; для внешних тоже можно, но флаг `under_beams` только для Mercury/Venus/Mars/Jupiter/Saturn — как в традиции; внешние не штрафуются). Уточнение: `under_beams` применяется к Mercury, Venus, Mars, Jupiter, Saturn.
- Сумма: `score = Σ dignity_points + sect_adj + Σ accidental`.
- Уровень: `score >= 3` → `STRONG`; `score <= -2` → `WEAK`; иначе `LATENT`.
- `dignity_scores[planet] = {"score": round(score, 2), "dignities": [...], "strength": level, "breakdown": {...}}`; `dignity` в `PlanetPos` — булевы флаги `ruler/exaltation/detriment/fall`.
- Внешние планеты и узлы: достоинства 0, только случайная сила; `STRONG/WEAK/LATENT` по тем же порогам (для узлов/внешних порог `STRONG` обычно недостижим без углового дома — это допустимо).

### 4.3. Сигнификаторы линз и жребии

Конфиг `lens_significators` (8.3) — шаблоны; в ядре резолвятся:

| Линза | Сигнификаторы (шаблон) |
|-------|------------------------|
| career | Sun, Saturn, MC, ruler_10 |
| money | ruler_2, Jupiter, Venus, Fortune |
| relations | Venus, Moon, ruler_7, Juno* |
| vitality | Sun, Mars, ruler_1, Chiron* |
| mind | Mercury, ruler_9 |
| home | Moon, ruler_4 |
| comms | Mercury, ruler_3 |
| transformation | ruler_8, Spirit, NorthNode |

\* `Juno`/`Chiron` включаются только при `module.juno`/`module.chiron` (Фаза 5); без флага имя исключается из списка и из расчёта.

- `ruler_N` резолвится как управитель знака N-го whole-sign дома; при недоступных домах (unknown/unstable) `ruler_N` и `MC` исключаются, `Status` соответствующих треков деградирует (см. 6.4).
- **Арабские части** (только при доступных `ASC` и `is_daytime is not None`; при `is_daytime=None` жребии недоступны):
  - `Fortune = ASC + Moon − Sun` (день) / `ASC + Sun − Moon` (ночь)
  - `Spirit = ASC + Sun − Moon` (день) / `ASC + Moon − Sun` (ночь)
  - `Career = ASC + MC − Sun` (обе секты; выбранная школа — Павел Александрийский, лот профессии)
  - `Marriage = ASC + Venus − Saturn` (обе секты; выбранная школа — дневная формула для мужчин/универсальная; в конфиге можно переопределить)
  - Все долготы по модулю 360°; дома для жребиев — whole sign по знаку жребия.
  - При `time_accuracy="unknown"` или `card_stability="unstable"` жребии не считаются (нет `ASC`).
- `Juno`: `swe.AST_OFFSET + 3` (астероид 3 Juno) при флаге; `Chiron`: `swe.CHIRON`. Флаг выключен по умолчанию, позиции не входят в `fact.planets_tropical` (чтобы не менять структуру), а запрашиваются отдельно в `SkySnapshot`/`AstroFact` расширением `optional_planets` или отдельным вычислением в движке; для v3.1 нормировано: при включённом флаге `fact.planets_tropical` дополняется ключами `"Chiron"`/`"Juno"`, а спект-таблица орбов получает для них `6.0` (или `4.0` для Chiron? — принимается `4.0` для Chiron, `4.0` для Juno, конфиг 8.9).

### 4.4. Даша-модуль (Вимшоттари)

```python
DASHA_ORDER = ["Ketu", "Venus", "Sun", "Moon", "Mars", "Rahu", "Jupiter", "Saturn", "Mercury"]
DASHA_YEARS = {"Ketu": 7, "Venus": 20, "Sun": 6, "Moon": 10, "Mars": 7,
               "Rahu": 18, "Jupiter": 16, "Saturn": 19, "Mercury": 17}
DAYS_PER_YEAR = 365.25

def calculate_dasha_timeline(moon_sidereal_lon: float, birth_utc: datetime) -> dict:
    nak = get_nakshatra(moon_sidereal_lon)
    start_lord = nak["lord"]
    start_index = DASHA_ORDER.index(start_lord)
    fraction_elapsed = nak["fraction_elapsed"]
    total_years = DASHA_YEARS[start_lord]
    elapsed_years = total_years * fraction_elapsed
    balance_years = total_years - elapsed_years

    periods = []
    cursor_birth_offset = -elapsed_years   # возраст на начало текущего MD (отрицательный)
    dasha_idx = start_index
    for _ in range(9):
        planet = DASHA_ORDER[dasha_idx]
        duration = DASHA_YEARS[planet]
        start_age = cursor_birth_offset
        end_age = start_age + duration
        periods.append({
            "planet": planet,
            "start_age": start_age,
            "end_age": end_age,
            "duration": duration,
            "start_date": birth_utc + timedelta(days=start_age * DAYS_PER_YEAR),
            "end_date": birth_utc + timedelta(days=end_age * DAYS_PER_YEAR),
        })
        cursor_birth_offset = end_age
        dasha_idx = (dasha_idx + 1) % 9
    return {"periods": periods, "balance_years": balance_years,
            "moon_nakshatra": nak, "birth_utc": birth_utc}
```

- Первый период начинается до рождения на `elapsed_years` и заканчивается в `balance_years` после рождения. **Не** `start_age = −balance_years` (баг v3.0).
- `get_current_dasha(timeline, age_years)` возвращает `(mahadasha, antardasha)` с `progress`; антардаша в порядке от господина MD; длительность AD = `md_duration * DASHA_YEARS[ad_lord] / 120` лет; границы — в `DAYS_PER_YEAR`. Для возраста ≥120 лет цикл повторяется (9 периодов × 120 лет; таймлайн расширяется до нужного возраста при запросе).
- **Эталонный пример (исправленный):** сидерическая Луна `331.0933°` (= 320° + 0.832 × 13.3333°), накшатра #25 Uttara Bhadrapada, elapsed 83.2%, господин Сатурн, `balance = 19 × (1 − 0.832) = 3.192 года`.
  - Сатурн: 1990-06-15 → 1993-08 (около 24.08.1993), Меркурий → 2010-08, Кету → 2017-08, Венера 2017-08 → 2037-08.
  - На 2026-12-21: MD Венера; AD Венера–Раху (2024-10-15 → 2027-10-15) — совпадает с эталоном v2.0 при точности ±1 сутки (расчёт с 365.25 сут/год и датой рождения 1990-06-15).
- При `time_accuracy="unknown"` даша-таймлайн не строится (`None`); `dasha_stability="unstable"`.

### 4.5. BaZi: столпы

```python
STEMS = ["Wood", "Wood", "Fire", "Fire", "Earth", "Earth", "Metal", "Metal", "Water", "Water"]
BRANCHES = ["Rat", "Ox", "Tiger", "Rabbit", "Dragon", "Snake", "Horse", "Goat", "Monkey", "Rooster", "Dog", "Pig"]
STEM_NAMES = ["Jia", "Yi", "Bing", "Ding", "Wu", "Ji", "Geng", "Xin", "Ren", "Gui"]
BRANCH_NAMES = ["Zi", "Chou", "Yin", "Mao", "Chen", "Si", "Wu", "Wei", "Shen", "You", "Xu", "Hai"]

DAY_GANZHI_ANCHOR_JDN = 2451551        # 2000-01-07 = 甲子 (JiaZi), index 0
DAY_GANZHI_ANCHOR_OFFSET = 49          # idx = (JDN + 49) mod 60
```

**Якорь верифицирован** (снимает блокер ТЗ):
- 2000-01-07 → JDN 2451551 → `(2451551 + 49) % 60 = 0` → 甲子.
- 1949-10-01 → JDN 2433191 → `(2433191 + 49) % 60 = 0` → 甲子.
- 2024-02-10 → JDN 2460351 → `(2460351 + 49) % 60 = 40` → 甲辰.
- Регрессия: 1984-02-02 → JDN 2445733 → `(2445733 + 49) % 60 = 2` → 丙寅 (не 甲子; старый якорь ошибочен).

```python
def get_day_pillar(local_date: date, local_time: Optional[time], day_boundary_23: bool = True) -> dict:
    jdn = jdn_from_date(local_date)
    if day_boundary_23 and local_time is not None and local_time.hour >= 23:
        jdn += 1                           # граница суток 23:00
    idx = (jdn + DAY_GANZHI_ANCHOR_OFFSET) % 60
    return {
        "stem": STEMS[idx % 10], "branch": BRANCHES[idx % 12],
        "element": STEMS[idx % 10], "animal": BRANCHES[idx % 12],
        "index": idx, "stem_name": STEM_NAMES[idx % 10], "branch_name": BRANCH_NAMES[idx % 12],
    }
```

- При `time_accuracy="unknown"` время неизвестно: `hour_pillar=None`; дневной столп считается по гражданской дате без сдвига 23:00, `stability.day_boundary_warning=False`, но в `data_quality` трека `element_day` это учитывается как `borderline` (см. 6.4).

**Год:**

```python
def lichun_jd_ut(local_year: int) -> float:
    """JD UT момента Lichun (Sun = 315°) в данном году (swe.solcross_ut)."""
    start = swe.julday(local_year, 1, 1, 0.0)
    return swe.solcross_ut(315.0, start)

def get_year_pillar(local_date: date, jd_ut: float) -> dict:
    # сравнение с Lichun текущего гражданского года
    lichun = lichun_jd_ut(local_date.year)
    bazi_year = local_date.year if jd_ut >= lichun else local_date.year - 1
    idx = (bazi_year - 1984) % 60       # 1984 = 甲子 = 0
    return {"stem": STEMS[idx % 10], "branch": BRANCHES[idx % 12], "index": idx,
            "stem_name": STEM_NAMES[idx % 10], "branch_name": BRANCH_NAMES[idx % 12]}
```

- Год начинается с Lichun (315°), а не с китайского Нового года. Проверка: 2024-01-01 → 癸卯 (2023), 2024-02-10 → 甲辰 (2024).

**Месяц** (12 цзе, начало — Lichun):

```python
MONTH_STEM_BASE = {0: 2, 5: 2, 1: 4, 6: 4, 2: 6, 7: 6, 3: 8, 8: 8, 4: 0, 9: 0}

def get_month_pillar(solar_term_index: int, year_stem_idx: int) -> dict:
    month_index = solar_term_index // 2          # 0=Lichun.. 11=Xiaohan
    stem_idx = (MONTH_STEM_BASE[year_stem_idx % 10] + month_index) % 10
    branch_idx = (2 + month_index) % 12          # 2 = Yin (Tiger)
    return {"stem": STEMS[stem_idx], "branch": BRANCHES[branch_idx],
            "element": STEMS[stem_idx], "animal": BRANCHES[branch_idx],
            "stem_name": STEM_NAMES[stem_idx], "branch_name": BRANCH_NAMES[branch_idx],
            "index": month_index}
```

Проверка: 2024-02-10 (после Lichun, до Jingzhe): год 甲辰 (stem 0) → month_index 0 → stem 2 = 丙, branch 2 = 寅 → 丙寅.

**Час** (граница суток 23:00; ветвь по локальному времени):

```python
HOUR_STEM_BASE = {0: 0, 5: 0, 1: 2, 6: 2, 2: 4, 7: 4, 3: 6, 8: 6, 4: 8, 9: 8}

def get_hour_pillar(local_time: time, day_stem_idx: int) -> dict:
    hour = local_time.hour
    branch_idx = ((hour + 1) // 2) % 12       # 23-00 → Zi(0), 01-02 → Chou(1), ...
    stem_idx = (HOUR_STEM_BASE[day_stem_idx % 10] + branch_idx) % 10
    return {"stem": STEMS[stem_idx], "branch": BRANCHES[branch_idx],
            "element": STEMS[stem_idx], "animal": BRANCHES[branch_idx],
            "stem_name": STEM_NAMES[stem_idx], "branch_name": BRANCH_NAMES[branch_idx],
            "index": branch_idx}
```

- При рождении 23:00–23:59: дневной столп берётся на следующие сутки (п. `get_day_pillar`), часовой столп — Zi час по стволу **нового** дневного столпа. `day_boundary_warning=True`.
- При `time_accuracy="unknown"` часовой столп = `None`.
- `day_master_element` = `day_pillar["element"]` (элемент небесного ствола дня).

### 4.6. Tzolkin-архетип

- `NatalKernel.tzolkin_archetype` = `fact.tzolkin_day.archetype_id` (вес 0, в скоринг не входит).
- `day_emblem` в прогнозе = `archetype_label` Tzolkin **даты прогноза** (см. 7.4), не натального.
- Реестр 20 архетипов — Приложение A.5.

---

## 5. Слой B — Движки времени

### 5.0. Общий контракт трека

```python
@dataclass(frozen=True)
class TrackScore:
    track: Literal["transits", "contour", "element_day"]
    lens: str
    raw_score: float
    status: Literal["ok", "unavailable"] = "ok"
    details: dict = field(default_factory=dict)
```

- Трек обязан вернуть `TrackScore` для каждой линзы со статусом `ok` или `unavailable`; отсутствие трека эквивалентно `unavailable`.
- Kill-switch (`module_flags.enabled=false` или `rollout_percent`) переводит трек в `unavailable` для пользователя, не меняя другие треки (C3). Тексты остальных треков не зависят от наличия/отсутствия соседних треков.
- `details` никогда не попадает в UI (только `/natal`/debug/audit).

### 5.1. Трек 1: Транзиты («планетарная картина дня»)

**Входы:** натальный `AstroFact` + натальный `NatalKernel` + `SkySnapshot` на 12:00 локального времени пользователя даты прогноза.

**Инициаторы:** Sun..Pluto (10 планет). `Chiron`/`Juno` — только при feature-flag (Фаза 5).

**Мишени линзы:** резолвленные сигнификаторы из `kernel.lens_significators[lens]` (планеты, `ASC`/`MC`, жребии). Недоступные цели (например, `ruler_N`/`Fortune` при отсутствии домов/жребиев) пропускаются; в `details` фиксируется `skipped_targets`.

**Аспекты:** мажорные `{0,60,90,120,150,180}` + `parallel` (орб 1°, вес 0.5). Орбы — по паре `min(orb(transit_planet), orb(natal_target)) + 1° если цель — угол/жребий` (для натальной планеты орб по её группе; для `ASC`/`MC`/жребиев — `6.0 + 1.0 = 7.0` как fallback, но для жребиев нормативно `6.0`; итог: `get_orb` для неизвестного имени = 6.0, угол/жребий +1° → 7.0, для планет по таблице). Для транзитного инициатора орб берётся по таблице планет (Sun/Moon 8, Mercury–Mars 6, Jupiter/Saturn 4, Uranus–Pluto 2.5); орб пары = `min(orb_initiator, orb_target_with_bonus)`. Параллель: 1°.

**Веса:**

```python
def compute_transit_weight(
    transit_planet: str,
    natal_significator: str,
    aspect_type: str,
    orb: float,
    orb_max: float,
    natal_strength: str,           # STRONG/WEAK/LATENT
    is_station: bool,
    is_parallel: bool,
    transit_dignity_in_sign: str,  # "dignified" | "debilitated" | "neutral"
) -> float:
    w_orb = max(0.0, 1.0 - orb / orb_max)
    w_type = get_aspect_type_weight(aspect_type, transit_dignity_in_sign)
    w_natal = {"STRONG": 0.8, "WEAK": 1.2, "LATENT": 1.0}.get(natal_strength, 1.0)
    w_station = 2.0 if is_station else 1.0
    w_decl = 0.5 if is_parallel else 1.0
    return w_orb * w_type * w_natal * w_station * w_decl

def get_aspect_type_weight(aspect_type: str, transit_dignity: str) -> float:
    if aspect_type in ("trine", "sextile"):
        return +1.0
    if aspect_type in ("square", "opposition"):
        return -1.0
    if aspect_type == "quincunx":
        return 0.0
    if aspect_type == "parallel":
        return +1.0          # итоговый вес 0.5 за счёт w_decl
    if aspect_type == "conjunction":
        return {"dignified": +1.0, "debilitated": -1.0}.get(transit_dignity, 0.0)
    return 0.0
```

- `transit_dignity_in_sign`: `dignified` если транзитная планета в обители или экзальтации (по таблице §4.2, только 7 классических); `debilitated` если в изгнании/падении; иначе `neutral`. Для внешних планет и узлов — `neutral`.
- `is_station`: `abs(sky.planets_tropical[t].speed_long) <= 0.05 °/сут` (порог в `scoring_params`, конфиг 8.9; для Луны станций нет — `False`). Можно уточнять сравнением скорости со следующим днём, но нормативно — порог.
- `w_decl` для параллели: `w_type=+1.0` и `w_decl=0.5` — итоговый вес параллели 0.5 относительно обычного мажорного аспекта. При `parallel` `aspect_type="parallel"`, `w_type=+1.0`, `w_decl=0.5`.
- Фиксированные звёзды (Фаза 5, `module.fixed_stars`): 10 звёзд (Приложение A.9), только соединение, орб 1°, только к Sun/Moon/углам; вес считать как `w_orb * w_type_conj * w_natal * 0.5` (без станции); в `details` помечать `source="fixed_star"`.

**Сборка скора линзы:**

```python
def compute_transits_score(fact: AstroFact, kernel: NatalKernel,
                           sky: SkySnapshot, lens: str) -> TrackScore:
    candidates = []
    for t_planet in TRANSIT_PLANETS:
        for target in kernel.lens_significators[lens]:
            lon_t, speed_t, decl_t, sd_t = transit_coords(sky, t_planet)
            lon_n, speed_n, decl_n, sd_n = target_coords(fact, kernel, target)
            if lon_n is None:
                continue
            found = get_aspects_between(lon_t, speed_t, decl_t, sd_t,
                                        lon_n, 0.0, decl_n, 0.0,
                                        pair_orb_max(t_planet, target))
            if found is None:
                continue
            aspect_type, orb, strength, applying = found
            orb_max = ...  # фактический применённый орб для strength/веса
            w = compute_transit_weight(...)
            candidates.append({"aspect_type": aspect_type, "target": target,
                               "transit_planet": t_planet, "orb": orb,
                               "weight": w, "applying": applying})
    top3 = sorted(candidates, key=lambda c: abs(c["weight"]), reverse=True)[:3]
    raw = sum(c["weight"] for c in top3) if top3 else 0.0
    return TrackScore(track="transits", lens=lens, raw_score=raw,
                      details={"top3": top3, "candidates_count": len(candidates)})
```

- В `top3` — не более 3 аспектов на линзу (П5). Если кандидатов нет, `raw_score=0.0`, `status="ok"` (трек активен, нейтральный сигнал) — но при отсутствии входных данных (нет натальных позиций? они есть всегда) статус `ok`.
- Для `unknown time`: угловые/жребий-цели пропускаются; планетные сигнификаторы остаются; `status="ok"` с `data_quality="incomplete"` (линза не участвует в `expert`-профиле).
- Натальные позиции берутся из `fact.planets_tropical`; жребии/углы — из `fact` (кэшируются в `kernel.significator_positions` или вычисляются в `kernel`).

### 5.2. Трек 2: Контур («контур периода»)

Контур — общий фон для всех линз (один ordinal на дату), рассчитывается по трём шкалам:

1. **Год — профекция.** `completed_years = int(age_years)`; `prof_house = (completed_years % 12) + 1`; управитель знака этого whole-sign дома; `prof_score = PROFECTION_NATURE[ruler]` (`+1` benefic, `-1` malefic, `0` neutral).
2. **Месяц/период — антардаша.** `md, ad = get_current_dasha(timeline, age_years)` (на 12:00 локального времени даты прогноза); `md_class = PLANET_NATURE[md.planet]`, `ad_class = PLANET_NATURE[ad.planet]`; `ad_score = DASHA_NATURE_MATRIX[md_class][ad_class]`.
3. **Соляр.** Находим момент возврата транзитного Солнца к натальной тропической долготе ≈ в день рождения (в месте рождения): `jd_sr = swe.solcross_ut(natal_sun_lon, jd_birthday_start − 2.0)` (поиск вперёд от дня рождения минус 2 суток; ожидаемый возврат в пределах ±2 суток от дня рождения; если не найден — `solar_score=0`). Строим `SkySnapshot` на `jd_sr`, whole-sign ASC по месту рождения; берём управителя знака ASC соляра и его `PLANET_NATURE` → `solar_score ∈ {-1,0,+1}`. Вес соляра — 0.5 относительно пары (профекция + антардаша).

```python
PROFECTION_NATURE = {
    "Jupiter": +1, "Venus": +1,
    "Saturn": -1, "Mars": -1,
    "Sun": 0, "Moon": 0, "Mercury": 0,
}
PLANET_NATURE = {  # классы для даши: B/N/M
    "Jupiter": "B", "Venus": "B", "Moon": "B",
    "Mercury": "N", "Sun": "N",
    "Saturn": "M", "Mars": "M", "Rahu": "M", "Ketu": "M",
}
DASHA_NATURE_MATRIX = {
    "B": {"B": +1, "N": +1, "M":  0},
    "N": {"B": +1, "N":  0, "M": -1},
    "M": {"B":  0, "N": -1, "M": -1},
}
```

**Правило сведения контура (конфиг 8.7, не среднее):**

```python
def combine_contour(prof: int, ad: int, solar: int) -> int:
    """Возвращает ordinal 0 (напряжённо), 1 (смешанно), 2 (благоприятно).
    solar ∈ {-1,0,+1}, вклад 0.5; таблица ниже — нормативная.
    """
    s = prof + ad
    if s >= 2: return 2
    if s <= -2: return 0
    if s == 1:
        return 2 if solar >= 0 else 1
    if s == 0:
        return {1: 2, 0: 1, -1: 0}[solar]
    # s == -1
    return 1 if solar == 1 else 0
```

Примеры таблицы (не среднее):
- `(prof=+1, ad=+1, solar=-1)` → `2` (среднее было бы 0.333 → не 2).
- `(prof=0, ad=0, solar=+1)` → `2` (среднее 0.333).
- `(prof=-1, ad=-1, solar=+1)` → `0` (среднее −0.333).
- `(prof=+1, ad=-1, solar=0)` → `1` (совпадает с примером v3.0).

```python
def compute_contour_score(fact, kernel, prediction_date) -> dict[str, TrackScore]:
    if kernel.dasha_timeline is None or fact.asc is None:
        return {lens: TrackScore(track="contour", lens=lens, raw_score=0.0,
                                 status="unavailable") for lens in LENSES}
    age = age_years(fact.birth_data, prediction_date, tz)
    prof = PROFECTION_NATURE[profection_ruler(...)]
    md, ad = get_current_dasha(kernel.dasha_timeline, age)
    ad_score = DASHA_NATURE_MATRIX[PLANET_NATURE[md["planet"]]][PLANET_NATURE[ad["planet"]]]
    solar_score = compute_solar_return_score(fact, prediction_date)
    ordinal = combine_contour(prof, ad_score, solar_score)
    return {lens: TrackScore(track="contour", lens=lens, raw_score=float(ordinal),
                             details={"profection": prof, "antardasha": ad_score,
                                      "solar": solar_score, "ordinal": ordinal,
                                      "md": md["planet"], "ad": ad["planet"]})
            for lens in LENSES}
```

- Возраст: `age_years = (prediction_local_noon_utc - birth_utc).total_seconds() / (365.25 * 86400)`.
- Дом профекции: `completed_years = floor(age_years)`; если день рождения ещё не наступил в этом году — профекция меняется на следующий дом именно по завершённым годам (целая часть возраста) — нормативно так.
- При `unknown`/нестабильной карте контур `unavailable` (нет даши/домов).
- `details` содержит выбранные компоненты; в UI не показывается.

### 5.3. Трек 3: Элементный день («энергетический тон»)

```python
FAVOR_MATRIX = {  # master_element × day_element -> [-2..+2]
    "Wood":  {"Wood": +1, "Fire": +2, "Earth": -1, "Metal": -2, "Water": +1},
    "Fire":  {"Wood": +2, "Fire": +1, "Earth": +1, "Metal": -1, "Water": -2},
    "Earth": {"Wood": -2, "Fire": +2, "Earth": +1, "Metal": +1, "Water": -1},
    "Metal": {"Wood": -1, "Fire": -2, "Earth": +2, "Metal": +1, "Water": +1},
    "Water": {"Wood": +1, "Fire": -1, "Earth": -2, "Metal": +2, "Water": +1},
}

ELEMENT_TYPE_TO_LENS = {
    "Офицер":   ["career"],
    "Богатство": ["money"],
    "Семья":    ["relations", "home"],
    "Выход":    ["mind", "comms"],
    "Ресурс":   ["vitality"],
}
```

**Тип дня** (пять отношений элемента дня к элементу мастера дня; отношение однозначно, функция биективна на 5 элементах):

| Отношение | Тип дня | Линзы |
|-----------|---------|-------|
| `day == master` | Семья | relations, home |
| `day` порождает `master` (например, Water→Wood) | Ресурс | vitality |
| `master` порождает `day` (Wood→Fire) | Выход | mind, comms |
| `day` контролирует `master` (Metal→Wood) | Офицер | career |
| `master` контролирует `day` (Wood→Earth) | Богатство | money |

- Цикл порождения: Wood→Fire→Earth→Metal→Water→Wood.
- Цикл контроля: Wood→Earth→Water→Fire→Metal→Wood.
- `day_element` = элемент небесного ствола столпа **дня прогноза** (BaZi day pillar даты прогноза, граница 23:00 не важна для даты; используется гражданская дата прогноза).
- `master_element` = `kernel.day_master_element` (элемент столпа дня рождения).
- Скор `raw_score = FAVOR_MATRIX[master][day]` в диапазоне −2..+2; трек активирует только линзы из `ELEMENT_TYPE_TO_LENS[type]`; для остальных линз трек молчит (`unavailable` / отсутствует).
- **Фаза 1:** функция-заглушка с той же сигнатурой возвращает `{}` (трек молчит) — структура и шаблоны готовы. **Фаза 2:** реальная реализация.
- При `time_accuracy="unknown"`: `day_master_element` известен из даты рождения (если дата известна), `bazi_day_pillar` считается; часовой столп не нужен. Поэтому `element_day` может работать (с `data_quality="borderline"` из-за неизвестного времени/возможной границы 23:00). Если столп дня рождения вообще недоступен (`bazi_* is None` до Фазы 2) — `unavailable`.
- Функция:

```python
def compute_element_day_score(fact: AstroFact, kernel: NatalKernel,
                              prediction_date: date) -> dict[str, TrackScore]:
    if kernel.bazi_day_pillar is None or kernel.day_master_element is None:
        return {}
    day_pillar = get_day_pillar(prediction_date, None, day_boundary_23=False)  # дата, не время
    day_element = day_pillar["element"]
    master = kernel.day_master_element
    score = FAVOR_MATRIX[master][day_element]
    day_type = get_day_type(master, day_element)
    return {lens: TrackScore(track="element_day", lens=lens, raw_score=float(score),
                             details={"day_type": day_type, "score": score})
            for lens in ELEMENT_TYPE_TO_LENS.get(day_type, [])}
```

### 5.4. Лунный префикс (вес 0, вне скоринга)

```python
def get_lunar_prefix(sun_lon: float, moon_lon: float) -> str:
    phi = ((moon_lon - sun_lon) % 360.0) / 360.0
    if phi < 0.25: return "закладка"
    if phi < 0.50: return "усиление"
    if phi < 0.62: return "проявление"
    if phi < 0.75: return "распределение"
    return "тихий режим"
```

- Считается по тропическим долготам `SkySnapshot` на 12:00 локального времени даты прогноза (или по натальному факту для `GET /profile` при необходимости — нормативно для `/predict`).
- Вес 0: не входит в `raw_score` и перцентили; возвращается в ответе верхнеуровневым `lunar_prefix`; при активном `element_day` добавляется в его текст как `[prefix] `; при `unavailable` всё равно показывается как общий атрибут дня (один раз на экран).

---

## 6. Слой C — Скоринг и нормировка

### 6.1. Перцентильная нормировка

```python
def percentile_normalize(raw_score: float, window_scores: Sequence[float]) -> float:
    """Midrank-перцентиль: (count(<raw) + 0.5*count(==raw)) / n. n=0 -> 0.5."""
    n = len(window_scores)
    if n == 0:
        return 0.5
    less = sum(1 for s in window_scores if s < raw_score)
    equal = sum(1 for s in window_scores if s == raw_score)
    return (less + 0.5 * equal) / n
```

- Окно: локальные даты `[d − 182, d + 182]` — **365 дней** включая `d` (симметрично). Для каждой даты — `SkySnapshot` на 12:00 локального времени; для `contour`/`element_day` — скоры этих треков на те же даты.
- Перцентиль считается **независимо для каждого трека и линзы**; окно одного трека не смешивается с окном другого.
- Синтетическая история не используется: полное окно детерминированно бэкфиллится (365 дат), кэшируется (см. §2.1). Для `contour` допустима эмпирическая погрешность ≤5% (дискретные ordinal), принято осознанно.
- Если трек `unavailable` для линзы/даты — он не получает перцентиль и не входит в `active` для конкорданса.
- Окно включает будущие даты относительно `d`; для ежедневного прогноза это допустимо, так как скоры детерминированы; кэш `daily_track_scores` заполняется батчем.

### 6.2. Градации

```python
def raw_to_gradation(percentile: float) -> str:
    if percentile >= 0.75: return "green"     # 25%
    if percentile >= 0.40: return "yellow"    # 35%
    if percentile >= 0.20: return "orange"    # 20%
    return "red"                              # 20%
```

- Порядок частот на синтетическом равномерном распределении: red 20% / orange 20% / yellow 35% / green 25% (±1%) — тест 11.4.
- Хранение в БД/событиях: `0=red, 1=orange, 2=yellow, 3=green`.

### 6.3. Конкорданс

```python
def compute_concordance(percentiles: Mapping[str, float]) -> str:
    active = list(percentiles.values())      # только треки со статусом ok и валидным перцентилем
    if len(active) < 2:
        return "neutral"
    spread = max(active) - min(active)
    if spread <= 0.25:
        return "convergent"
    if spread >= 0.50:
        return "divergent"
    return "neutral"
```

- Конкорданс **не усредняет** значения; использует только `max`, `min`, вычитание `spread` (единственная допустимая операция между треками по C1).
- `percentiles` — словарь `track -> percentile` только активных (`ok`) треков линзы.
- Плашки: `divergent` → «Сигналы разнонаправлены: разные ракурсы указывают в разные стороны»; `convergent` → «Ракурсы сходятся»; `neutral` → без плашки.

### 6.4. Контракт слоя C и `data_quality`

**Разрешённые функции (единственный публичный API слоя):**

```python
def percentile_for_track(track: str, raw_score: float, window_scores: Sequence[float]) -> float
def gradation_for_percentile(percentile: float) -> str
def compute_concordance(percentiles: Mapping[str, float]) -> str
def build_lens_prediction(lens: str, tracks: Mapping[str, TrackScore],
                          windows: Mapping[str, Sequence[float]]) -> LensPrediction
```

- `build_lens_prediction` — единственное место сборки линзы: для каждого `TrackScore` со статусом `ok` вызывает `percentile_for_track`, затем `gradation_for_percentile`, затем `compute_concordance`. **Запрещено** передавать в одну функцию сырые скоры двух и более треков.
- Статический анализ (11.7): AST-скан `scoring/` запрещает вызовы `sum`/`mean`/`average`/`np.dot` над коллекциями треков и любые арифметические операции между `percentiles` разных треков, кроме `max`, `min`, `-` в `compute_concordance`.
- C2: `advice_id = ADVICE_MAP[track][gradation]`; линза в выбор совета не входит.

**`data_quality` на уровне линза×трек (тезис):**

```python
def track_quality(track: str, fact: AstroFact, kernel: NatalKernel,
                  status: str) -> str:
    if status != "ok":
        return "incomplete" if track in ("transits", "contour") else "stub"
    exact = fact.birth_data.time_accuracy == "exact"
    approx = fact.birth_data.time_accuracy == "approximate"
    unknown = fact.birth_data.time_accuracy == "unknown"
    st = fact.stability
    if track == "element_day":
        if unknown:
            return "borderline"          # возможна граница 23:00
        return "expert" if exact else "borderline"
    if track == "transits":
        if unknown or st.card_stability == "unstable":
            return "incomplete"          # нет углов/жребиев, только планетные цели
        if exact and st.sun_sign_stability == "stable" and st.moon_sign_stability == "stable":
            return "expert"
        return "borderline"
    if track == "contour":
        if unknown or st.card_stability == "unstable" or st.dasha_stability == "unstable":
            return "incomplete"
        if exact and st.dasha_stability == "stable" and st.nakshatra_stability == "stable":
            return "expert"
        return "borderline"
    return "stub"                        # прочие/заглушки
```

- Порядок качества (от лучшего к худшему): `expert` > `borderline` > `stub` > `incomplete`. `data_quality` ответа = минимум по всем показанным тезисам (линза×активный трек); если все тезисы `expert` — `expert`.
- **Профиль** (`GET /profile`) строится только из тезисов с `data_quality == "expert"`. Если expert-тезисов < 3 → `profile_unavailable: true` (тест 11.19). Профильные тезисы: натальные оценки силы сигнификаторов линз. `level`: `STRONG`/`WEAK`/`LATENT`; поле `score` из API удалено.
- Линза считается `primary_sphere` если её натальный профиль `STRONG` и она имеет максимальное число `STRONG`-сигнификаторов (при равенстве — побеждает порядок `LENS_ORDER`); если профиль недоступен — `primary_sphere=false` для всех.

### 6.5. `LensPrediction`

```python
@dataclass(frozen=True)
class LensPrediction:
    lens: str
    tracks: dict[str, TrackScore]        # ключи track -> TrackScore (ok/unavailable)
    percentiles: dict[str, float]        # только для ok
    gradations: dict[str, str]           # только для ok
    concordance: str                     # convergent|neutral|divergent
    quality: dict[str, str]              # track -> data_quality
    primary_sphere: bool
```

---

## 7. Слой D — Презентация

### 7.1. Линзы, треки и порядок

**Порядок линз (`LENS_ORDER`):** `career`, `money`, `relations`, `vitality`, `mind`, `home`, `comms`, `transformation`.

**Русские подписи линз (`LENS_RU`, для слота `{lens}`):**

| Ключ | Подпись |
|------|---------|
| career | Карьера |
| money | Деньги |
| relations | Отношения |
| vitality | Здоровье и силы |
| mind | Ум и обучение |
| home | Дом |
| comms | Общение |
| transformation | Перемены |

**Подписи треков (`TRACK_LABELS_RU`, UI):** `transits` → «Планетарная картина», `contour` → «Контур периода», `element_day` → «Энергетический тон».

**Порядок блоков в линзе (`TRACK_RENDER_ORDER`):**

1. `transits` — градация + текст + совет (advice_id).
2. `contour` — градация + текст + совет.
3. `element_day` — градация + текст + совет; при активном треке в текст добавляются `[лунный префикс]` и ` · герб дня`.

**Дневные атрибуты (один раз на экран/ответ):** `lunar_prefix` (всегда, если есть снимок даты) и `day_emblem` (Фаза 3+; в Фазе 1 `null`, показ скрыт). В блоке `element_day` они дублируются только если трек активен.

**Статус `unavailable`:** API возвращает объект трека с `status: "unavailable"`, `gradation: null`, `text: null`, `advice_id: null`, `percentile: null`; UI такой блок **скрывает** (не показывает «недоступно»). В Фазе 1 `element_day` всегда `unavailable`; в Фазе 2 заменяется на `ok` без изменения `render_lens`.

**Плашка конкорданса:** показывается только для `convergent`/`divergent`; текст — §6.3.

**Единицы контента (П5):** на экран линзы — не более 10 единиц: до 3 блоков треков + 1 плашка конкорданса + (1 лунный префикс + 1 герб дня, если они показаны в этой линзе; в API они общие, в UI допускается показ в шапке один раз). Строки внутри блока считаются одной единицей. Валидация при сборке ответа: `units_per_lens <= 10`.

### 7.2. Советы и тексты

`advice_id = ADVICE_MAP[track][gradation]` (C2):

```python
ADVICE_MAP = {
    "transits": {
        "green": "open_window", "yellow": "steady_pace",
        "orange": "caution", "red": "hold_back",
    },
    "contour": {
        "green": "support_period", "yellow": "mixed_background",
        "orange": "tension_period", "red": "rest_period",
    },
    "element_day": {
        "green": "favorable_tone", "yellow": "neutral_tone",
        "orange": "strained_tone", "red": "draining_tone",
    },
}
```

`TEXT_REGISTRY[track][gradation]` (ключ совпадает с `advice_id`; нормативные тексты v3.1; продукт может менять только через новую версию конфига и повторный линт):

| Трек | Градация | Текст (слот `{lens}`) |
|------|----------|------------------------|
| transits | green | «{lens}»: открытое окно для инициативы — действуйте по плану, не откладывая важный шаг. |
| transits | yellow | «{lens}»: ровный фон — держите привычный темп и опирайтесь на проверенное. |
| transits | orange | «{lens}»: возможны задержки и лишнее трение — проверяйте детали и не форсируйте. |
| transits | red | «{lens}»: сегодня лучше притормозить — отложите рискованные решения и сохраните ресурс. |
| contour | green | «{lens}»: длительный фон поддерживает движение к цели — используйте период для шага вперёд. |
| contour | yellow | «{lens}»: фон смешанный — сочетайте шаги вперёд с паузой на проверку. |
| contour | orange | «{lens}»: фон требует внимания — сократите обязательства и действуйте точечно. |
| contour | red | «{lens}»: период требует восстановления — сосредоточьтесь на обязательном и уберите лишнее. |
| element_day | green | «{lens}»: тон дня благоприятствует ясным и простым действиям. |
| element_day | yellow | «{lens}»: тон дня нейтрален — идите размеренно, без резких разворотов. |
| element_day | orange | «{lens}»: тон дня нагружает — берегите силы и избегайте перегрузки. |
| element_day | red | «{lens}»: тон дня истощает — оставьте только необходимое и дайте себе отдых. |

```python
def render_text(track: str, gradation: str, lens: str,
                lunar_prefix: Optional[str] = None,
                day_emblem: Optional[str] = None) -> str:
    text = TEXT_REGISTRY[track][gradation].format(lens=LENS_RU[lens])
    if track == "element_day":
        if lunar_prefix:
            text = f"[{lunar_prefix}] {text}"
        if day_emblem:
            text = f"{text} · {day_emblem}"
    return lint_or_raise(text)
```

- Числа в текстах не показываются никогда (проверка `\d` в линте).
- `TEXT_REGISTRY` содержит шаблоны для всех 3 треков с Фазы 1 (для `element_day` — заглушки/финальные тексты из таблицы); замена в Фазе 2 не меняет код рендера.

### 7.3. Запретный словарь и линт

Линт выполняется для **каждого** текста, попадающего в UI (шаблоны треков, подписи треков/линз, префикс, герб, плашки конкорданса). При нарушении — `TextFieldViolation` (fail-fast; API 500 с алертом, релиз блокируется тестом 11.6).

**`FORBIDDEN_PATTERNS`** (regex, `re.IGNORECASE | re.UNICODE`; полный список — конфиг 8.13; ниже нормативный минимум):

```python
FORBIDDEN_PATTERNS = [
    r"\bдаш(?:а|и|е|у|ей|ам|ами|ах)\b",
    r"\bнакшатр(?:а|ы|е|у|ой|ам|ами|ах)\b",
    r"\bфортун(?:а|ы|е|у|ой|ам|ами|ах)\b",
    r"\bпарс(?:а|у|ом|е)?\b",
    r"\bбацзы\b",
    r"\bцолькин(?:а|у|ом|е)?\b",
    r"\bмайя\b",
    r"\bмайянск(?:ий|ая|ое|ие|ого|ой|их|им|ими)\b",
    r"\bведическ(?:ий|ая|ое|ие|ого|ой|их|им|ими)\b",
    r"\bгелленист(?:ический|ическая|ическое|ические|ического|ической|ических)\b",
    r"\b(?:имиш|ик|кин|акбаль|кан|чикчан|кими|маник|ламат|мулук|ок|чуэн|эб|бен|иш|мен|киб|кабан|этзнаб|кауак|ахау)\b",
    r"\b(?:раху|кету)\b",
    r"\bайанамс(?:а|ы|е|у|ой)\b",
    r"\b(?:western|vedic|arabic|chinese|maya|mesopotamian)\b",
    r"\bplacidus\b",
    r"\bwhole\s+sign\b",
    r"\basc\b",
    r"\bmc\b",
    r"\bквадратур(?:а|ы|е|у|ой)\b",
    r"\bоппозици(?:я|и|ю|ей)\b",
    r"\bтрин(?:ы|ом|у)?\b",
    r"\b(?:транзит(?:ы|ов|ам|ами|ах|ный|ная|ное|ные)?)\b",
    r"\bпрофекци(?:я|и|ю|ей)\b",
    r"\bсоляр(?:ы|а|у|ом|е)?\b",
    r"\bасцендент(?:а|у|ом|е)?\b",
]
```

- Границы слов обязательны: `"ик"`, `"кин"`, `"трин"`, `"парс"` **не** должны находиться внутри других слов. Обязательные тесты ложных срабатываний: «великий», «кинжал», «тринадцать», «парсер», «дашборд», «солярий» (слово «солярий» не запрещено — паттерн только точные словоформы «соляр»).
- Дополнительно запрещены цифры в UI-текстах: `\d` (метаданные API — `date`, `version`, `config_version` — не проходят через линт текстов).
- Проверка выполняется на предварительно нормализованном тексте (NFKC, casefold; для кириллицы `ё`→`е` при сравнении допустимо, но паттерны заданы с `ё` вариантами).

### 7.4. Герб дня и лунный префикс

- **Герб дня** = `TzolkinDay.archetype_label` **даты прогноза** (Приложение A.5). В Фазе 1 `day_emblem = None` (функция `features.day_emblem=false`); в Фазе 3 включается флагом без изменения структуры ответа. Майянские имена (`TzolkinDay.name`) в UI запрещены линтом.
- **Лунный префикс** = `get_lunar_prefix(sun_lon, moon_lon)` по `SkySnapshot` дня прогноза. Допустимые значения: `закладка`, `усиление`, `проявление`, `распределение`, `тихий режим`.
- Оба — текст, не скоринг. В ответе `/predict` оба поля верхнеуровневые: `lunar_prefix: string|null`, `day_emblem: string|null`.

### 7.5. UI-ограничения

- ≤10 единиц контента на экран линзы (П5; см. 7.1).
- Числа не показываются **никогда** в UI-текстах (исключение: дата в шапке, если это не «расчётное число»; API-метаданные не являются UI-текстом).
- Названия традиций, имена школ, технические термины (даша, накшатра, транзит, соляр, профекция, асцендент, Плацидус, Whole Sign и т.п.) не показываются **никогда**.
- В API `/predict` и `/profile` нет полей `score`, `raw_score`, `percentile`, `longitude`, `cusp`, `orb`; сырые данные доступны только в `/natal` (feature-flag) и debug-логах.

---

## 8. Слой E — Телеметрия и самоочистка

### 8.1. События и реакции

Все таблицы — в схеме `astrology` (см. §9).

```sql
CREATE TABLE astrology.prediction_events (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
    birth_data_id UUID NOT NULL,
    prediction_date DATE NOT NULL,
    lens VARCHAR(32) NOT NULL,
    track VARCHAR(32) NOT NULL,
    status VARCHAR(16) NOT NULL DEFAULT 'ok',   -- ok | unavailable (unavailable не логируются)
    gradation SMALLINT,                          -- 0=red,1=orange,2=yellow,3=green; NULL if unavailable
    advice_id VARCHAR(64),
    version VARCHAR(32) NOT NULL,                -- "3.1.0"
    config_version VARCHAR(32) NOT NULL,
    shown_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, prediction_date, lens, track, version, config_version)
);
CREATE INDEX idx_events_track_date ON astrology.prediction_events (track, prediction_date);
CREATE INDEX idx_events_user_date ON astrology.prediction_events (user_id, prediction_date);

CREATE TABLE astrology.reactions (
    id BIGSERIAL PRIMARY KEY,
    event_id BIGINT NOT NULL UNIQUE REFERENCES astrology.prediction_events(id) ON DELETE CASCADE,
    reaction VARCHAR(16) NOT NULL CHECK (reaction IN ('open','dismiss','rate_plus','rate_minus','none')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

- События пишутся только для `status="ok"`; `unavailable` не показывается пользователю и не логируется.
- Реакция — одна актуальная на событие (upsert по `event_id`); `open` — открытие/использование, `dismiss` — закрытие без оценки, `rate_plus`/`rate_minus` — оценка, `none` — явный сброс/нет реакции.

### 8.2. Метрика `A_t`

```python
def compute_A_t(track: str, window_days: int = 90) -> Optional[float]:
    """
    A_t = (rate_plus + open) / (rate_plus + rate_minus + open + dismiss)
    за окно window_days (по prediction_date, не shown_at).
    Знаменатель = показанные события с непустой реакцией; 'none' исключается.
    Если знаменатель < min_n (30) -> None (метрика не считается).
    """
```

- Ограничение честности: `A_t` измеряет совпадение с ожиданиями пользователя, а не внешние события; фиксируется в документации метрики.
- `base_confidence`/абсолютные значения в UI не используются (C5).

### 8.3. Автоотключение модуля

```python
def should_disable_module(track: str, quarter: int) -> bool:
    """
    Условия (все обязательны):
    1. n >= 30 в каждом из двух последних кварталов.
    2. Нижняя граница 95% ДИ Уилсона для A_t < (median_A_t всех активных треков − 0.05)
       два квартала подряд.
    3. FDR (Benjamini–Hochberg) q <= 0.1 для p-value одностороннего биномиального
       теста H0: A_t >= 0.5 (проверяется на данных последнего квартала).
    """
```

- Wilson lower bound: `p_hat = k/n`, `z = 1.96`,
  `lower = (p_hat + z²/(2n) − z*sqrt(p_hat(1−p_hat)/n + z²/(4n²))) / (1 + z²/n)`.
- `median_A_t` — медиана `A_t` по всем трекам со статусом `ok` и `n≥30` за тот же квартал.
- `p-value` — `P(X <= k | n, p=0.5)` (биномиальное, одностороннее в сторону ухудшения); BH-FDR по всем проверяемым трекам.
- При срабатывании: `astrology.module_flags.enabled=false` для трека (kill-switch), запись в audit-лог; тексты остальных треков не меняются (C3).

### 8.4. CUSUM и канарейка

- **CUSUM** на дневных сырых `R_t`:
  - `R_t(event)`: `rate_plus=+1.0`, `open=+0.5`, `dismiss=-0.25`, `rate_minus=-1.0`, `none=0.0`.
  - Дневное значение `R_t(day)` — среднее по событиям трека за день (если событий нет — пропуск).
  - CUSUM: `S_t = max(0, S_{t-1} + (R_t − k))`, `k = 0.5·σ`, `h = 5·σ` (σ — скользящая оценка стандартного отклонения `R_t` за 90 дней, минимум 30 наблюдений; значения в `scoring_params`).
  - При `S_t > h` → сигнал дрейфа: пересчёт окна перцентилей/калибровки трека, запись события `recalibration_triggered`.
- **Канарейка:** `module_flags.rollout_percent` (0–100). Пользователь попадает в rollout детерминированно: `hash(user_id + ":" + module) % 100 < rollout_percent`. `enabled=false` имеет приоритет над rollout. Флаг `feature_flags` (конфиг) задаёт доступность модуля в принципе; kill-switch приоритетнее.
- **A/B формулировок** — Фаза 3: вариант определяется детерминированным хэшем `user_id`; метрика — `A_t` по варианту; назначение варианта хранится в событии (`variant` добавляется в `details` JSON; схема событий не ломается — добавляется nullable-колонка `variant VARCHAR(32)` в Фазе 3 через миграцию). В Фазе 1 A/B не включается.

---

## 9. Модели данных

Все новые таблицы — в **отдельной схеме `astrology`**, чтобы не конфликтовать с существующими `public.users` (`BIGSERIAL`) и легаси-таблицами. Пользователь — существующий `public.users.id` (`BIGINT`).

```sql
CREATE SCHEMA IF NOT EXISTS astrology;

CREATE TABLE astrology.birth_data (
    id UUID PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
    local_datetime TIMESTAMP NOT NULL,           -- без секунд
    timezone VARCHAR(64) NOT NULL,               -- IANA
    latitude DECIMAL(9,6) NOT NULL,
    longitude DECIMAL(9,6) NOT NULL,
    time_accuracy VARCHAR(16) NOT NULL CHECK (time_accuracy IN ('exact','approximate','unknown')),
    uncertainty_minutes INT NOT NULL CHECK (uncertainty_minutes > 0),
    tz_confirmed BOOLEAN NOT NULL DEFAULT FALSE,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_birth_user_active ON astrology.birth_data (user_id) WHERE is_active;

CREATE TABLE astrology.natal_kernel (
    id UUID PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
    birth_data_id UUID NOT NULL REFERENCES astrology.birth_data(id) ON DELETE CASCADE,
    fact_json JSONB NOT NULL,
    kernel_json JSONB NOT NULL,
    dasha_timeline JSONB,                        -- NULL при unknown time
    fact_version VARCHAR(16) NOT NULL,
    config_version VARCHAR(32) NOT NULL,
    calculated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_kernel_user ON astrology.natal_kernel (user_id, calculated_at DESC);

CREATE TABLE astrology.predictions (
    id UUID PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
    birth_data_id UUID NOT NULL REFERENCES astrology.birth_data(id),
    kernel_id UUID NOT NULL REFERENCES astrology.natal_kernel(id),
    prediction_date DATE NOT NULL,
    prediction_json JSONB NOT NULL,
    version VARCHAR(32) NOT NULL,
    config_version VARCHAR(32) NOT NULL,
    calculated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, prediction_date, version, config_version)
);
CREATE INDEX idx_predictions_user_date ON astrology.predictions (user_id, prediction_date);

CREATE TABLE astrology.module_flags (
    module VARCHAR(64) PRIMARY KEY,              -- transits / contour / element_day / ...
    enabled BOOLEAN NOT NULL DEFAULT TRUE,
    rollout_percent INT NOT NULL DEFAULT 100 CHECK (rollout_percent BETWEEN 0 AND 100),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE astrology.feature_flags (
    flag VARCHAR(64) PRIMARY KEY,                -- module.chiron, module.juno, module.fixed_stars,
                                                 -- house.placidus, api.natal.enabled, tz.strict,
                                                 -- features.day_emblem, features.patterns
    enabled BOOLEAN NOT NULL DEFAULT FALSE,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE astrology.config_bundles (
    config_version VARCHAR(32) PRIMARY KEY,      -- cfg-1.0.0
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- кэш сырых скоров для окна перцентилей (опционально, но рекомендуется)
CREATE TABLE astrology.daily_track_scores (
    user_id BIGINT NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
    score_date DATE NOT NULL,
    lens VARCHAR(32) NOT NULL,
    track VARCHAR(32) NOT NULL,
    raw_score DOUBLE PRECISION NOT NULL,
    config_version VARCHAR(32) NOT NULL,
    PRIMARY KEY (user_id, score_date, lens, track, config_version)
);
```

Правила:
- Активная запись `birth_data` — последняя с `is_active=true`; при новом `POST /birth` прежние помечаются `is_active=false` (история сохраняется).
- `predictions` привязан к `birth_data_id`/`kernel_id` — воспроизводимость.
- Версии конфигурации хранятся в `config_bundles`; загрузчик читает бандл по `config_version` (файлы `config/<version>/*.yaml` + запись в БД при деплое).
- При удалении пользователя каскадно удаляются его данные.

---

## 10. Конфигурация (версионируемые таблицы)

Все таблицы — в бандле `config/<config_version>/` (YAML/JSON) и в `astrology.config_bundles`; при изменении значения — новая версия бандла, старые прогнозы сохраняют свой `config_version`.

| ID | Таблица | Назначение | Где определена в v3.1 |
|----|---------|-----------|------------------------|
| 8.1 | `feature_flags` | `module.chiron`, `module.juno`, `module.fixed_stars`, `house.placidus`, `api.natal.enabled`, `tz.strict`, `features.day_emblem`, `features.patterns` | §8.4, §9 |
| 8.2 | `dignity_scores` | числовые достоинства, секта, случайная сила | §4.2 |
| 8.3 | `lens_significators` + `arabic_lots` | матрица линза × сигнификаторы; формулы жребиев | §4.3 |
| 8.4 | `bazi_hour_stems` (+ month stems) | часовые/месячные стебли | §4.5 |
| 8.5 | `tzolkin_archetypes` | 20 нейтральных архетипов | Приложение A.5 |
| 8.6 | `fixed_stars` | 10 звёзд (Фаза 5) | Приложение A.9 |
| 8.7 | `contour_combine` | таблица сведения контура (ordinal) | §5.2 |
| 8.8 | `element_to_lens` | маппинг тип дня → линзы | §5.3 |
| 8.9 | `scoring_params` | орбы, окно 365, пороги градаций, порог станции, Wilson/CUSUM/FDR, `min_n=30` | §3.3, §5.1, §6, §8 |
| 8.10 | `solar_terms` | 24 термина (углы + имена + порядок от Lichun) | §3.3.12 |
| 8.11 | `tz_rules` | override-правила для зон/периодов, отсутствующих в tzdata | §3.3.1 |
| 8.12 | `text_registry` + `advice_map` | тексты и советы | §7.2 |
| 8.13 | `forbidden_words` | regex-паттерны линта | §7.3 |

Дополнительно в бандл входят: `sect_adjustments`, `accidental_modifiers`, `bounds_egyptian`, `decans`, `triplicity`, `dasha_years`, `planet_nature`, `profection_nature`, `favor_matrix`, `lunar_prefix_thresholds`, `trpk`, `advice_map`, `lens_ru`, `track_labels_ru`, `track_render_order`, `orbs`, `aspect_angles`, `pattern_orbs`, `lens_order`.

---

## 11. API

### 11.1. Endpoints

| Метод | Путь | Назначение | Auth |
|-------|------|-----------|------|
| `POST` | `/api/v1/birth` | Создать/обновить birth data пользователя | Да (текущий auth-контекст) |
| `GET` | `/api/v1/profile` | Сжатый профиль (4–6 строк) | Да |
| `GET` | `/api/v1/predict?date=YYYY-MM-DD` | Прогноз на дату | Да |
| `GET` | `/api/v1/natal` | Сырые натальные данные (advanced, feature-flag `api.natal.enabled`) | Да |
| `GET` | `/api/v1/health` | Health check | Нет |

- `user_id` берётся из существующего auth-контекста (как в легаси `/api/v1/user/profile`), **не** из тела запроса. В тестах допускается dependency override.
- Роутер подключается в `app/backend/assistant_api.py` через `app.include_router(astrology_router)`; конфликтов путей с легаси нет.
- Ошибки: 400 — невалидный ввод (offset timezone, координаты, дата, `uncertainty_minutes`); 401/403 — нет auth/флага; 404 — нет birth data/прогноза; 422 — схема Pydantic; 500 — внутренняя ошибка (в т.ч. нарушение линта — fail-fast с алертом).

### 11.2. `POST /api/v1/birth`

```json
Request:
{
  "local_datetime": "1990-06-15T14:35",
  "timezone": "Europe/Moscow",
  "latitude": 55.7558,
  "longitude": 37.6173,
  "time_accuracy": "exact",
  "uncertainty_minutes": 2
}
```

- `uncertainty_minutes` опционален: для `exact` нормализуется в 2; для `unknown` — в 1440; для `approximate` — одно из `{15,180,360}` (по умолчанию 180).
- Секунды в `local_datetime` обнуляются, в ответе `warnings: ["seconds_stripped"]` (если были).
- При успехе пересчитываются `AstroFact` и `NatalKernel` (или помечаются к пересчёту), предыдущая запись birth data становится неактивной.

```json
Response 200:
{
  "birth_id": "...",
  "card_stability": "stable",
  "tz_confirmed": true,
  "nakshatra_stability": "stable",
  "dasha_stability": "stable",
  "warnings": [],
  "fact_version": "3.1",
  "config_version": "cfg-1.0.0"
}
```

### 11.3. `GET /api/v1/profile`

```json
Response 200:
{
  "lenses": [
    {"lens": "career", "level": "STRONG"},
    {"lens": "money", "level": "WEAK"}
  ],
  "strong_spheres": ["career", "mind"],
  "weak_spheres": ["money"],
  "birth_data_summary": "15.06.1990 14:35, Москва",
  "time_accuracy": "exact",
  "data_quality": "expert",
  "profile_unavailable": false,
  "version": "3.1.0",
  "config_version": "cfg-1.0.0"
}
```

**Правило:** профиль строится только из тезисов с `data_quality == "expert"`. Если expert-тезисов < 3 → `"profile_unavailable": true`, `lenses`, `strong_spheres`, `weak_spheres` пустые (или `[]`), `data_quality` — худшее из доступных (или `"incomplete"`). Числовых `score` в ответе нет (П1/§7.5).

### 11.4. `GET /api/v1/predict?date=2026-12-21`

Дата — локальная дата пользователя (в его IANA-зоне), не в прошлом/будущем ограничений нет (кэш/бэкфилл).

```json
Response 200:
{
  "date": "2026-12-21",
  "lenses": {
    "career": {
      "tracks": [
        {"track": "transits", "status": "ok", "gradation": "green",
         "advice_id": "open_window", "text": "«Карьера»: открытое окно для инициативы — ..."},
        {"track": "contour", "status": "ok", "gradation": "yellow",
         "advice_id": "mixed_background", "text": "«Карьера»: фон смешанный — ..."},
        {"track": "element_day", "status": "unavailable", "gradation": null,
         "advice_id": null, "text": null}
      ],
      "concordance": "convergent",
      "primary_sphere": true
    },
    "money": {"tracks": ["..."], "concordance": "neutral", "primary_sphere": false}
  },
  "lunar_prefix": "усиление",
  "day_emblem": null,
  "data_quality": "expert",
  "version": "3.1.0",
  "config_version": "cfg-1.0.0"
}
```

**Правило П1:** сырые натальные данные (долготы, куспиды, орбы, перцентили, названия традиций, `score`) **не** включаются в ответ. `tracks` содержит ровно 3 элемента в порядке `TRACK_RENDER_ORDER`; `unavailable` скрывается UI. `lunar_prefix` и `day_emblem` — верхнеуровневые, один раз; `lunar_prefix` не `null` при доступном снимке дня, `day_emblem` — `null` до Фазы 3.

### 11.5. `GET /api/v1/natal` (advanced)

Доступ только при `feature_flags["api.natal.enabled"]=true`; в default UI не показывается; доступ логируется (audit).

```json
Response 200:
{
  "planets": {"Sun": {"longitude": 84.08, "sign": "Gemini", "house_whole_sign": 10, "...": "..."}},
  "houses": {"1": {"cusp": 180.0, "sign": "Libra"}},
  "aspects": [{"planet1": "Sun", "planet2": "Jupiter", "aspect_type": "trine", "orb": 1.2, "applying": true}],
  "patterns": [],
  "stability": {"card_stability": "stable", "nakshatra_stability": "stable",
                "dasha_stability": "stable", "sun_sign_stability": "stable",
                "moon_sign_stability": "stable", "day_boundary_warning": false},
  "dasha_timeline": [{"planet": "Saturn", "start_age": -15.808, "end_age": 3.192}],
  "fact_version": "3.1",
  "config_version": "cfg-1.0.0"
}
```

### 11.6. `GET /api/v1/health`

```json
{
  "status": "ok",
  "db": "ok",
  "ephemeris": "ok",
  "ephemeris_version": "2.10.3.1",
  "config_version": "cfg-1.0.0",
  "version": "3.1.0"
}
```

- При недоступности БД/эфемерид — `status: "degraded"`, HTTP 200 или 503 по конвенции проекта (нормативно 503 для мониторинга).

---

## 12. Тесты и acceptance-критерии

### 12.1. Обязательные тесты (20 из v3.0 + новые)

| ID | Тест | Что проверяет и ожидаемый результат |
|----|------|-------------------------------------|
| 11.1 | `test_ephemeris_accuracy` | Sun ±0.01°, ASC ±0.1°, топо-поправка Луны 0.3–1.0° относительно геоцентрической; `calc_ut` вызывается ровно 1 раз на планету (mock/счётчик) |
| 11.2 | `test_bazi_day_pillar_anchors` | **БЛОКЕР ЗАКРЫТ:** 1949-10-01 → 甲子 (idx 0), 2000-01-07 → 甲子, 2024-02-10 → 甲辰 (idx 40); регрессия: 1984-02-02 → 丙寅 (idx 2), не 甲子; год/месяц/час — проверки 2024-01-01 (癸卯), 2024-02-10 (甲辰/丙寅), 12:00 → 庚午 |
| 11.3 | `test_dasha_timeline_example` | Эталон: Moon sidereal 331.0933°, birth 1990-06-15; Sat→1993-08, Merc→2010-08, Ketu→2017-08, Venus 2017-08→2037-08; на 2026-12-21 MD Venus, AD Venus–Rahu 2024-10-15→2027-10-15 (±1 сут) |
| 11.4 | `test_gradation_frequencies` | На синтетике 20/20/35/25 ±1% (red/orange/yellow/green) |
| 11.5 | `test_kill_switch` | Kill-switch трека не меняет тексты/перцентили остальных треков; `unavailable` корректен |
| 11.6 | `test_forbidden_words_empty` | Линт-словарь и `\d` пусты в 100% собранных текстов ответа |
| 11.7 | `test_static_analysis_layer_c` | AST-скан `scoring/`: нет операций между треками, кроме `max/min/spread` в конкордансе |
| 11.8 | `test_max_10_units_per_lens` | ≤10 единиц контента на линзу (валидатор сборки) |
| 11.9 | `test_tz_ussr_50_cases` | 50 tz-кейсов СССР (декретное 1930, летнее 1981+, 1991, 2011–2014, Москва/Киев/Минск/Алма-Ата); ожидания из `zoneinfo`; ambiguous/nonexistent флаги |
| 11.10 | `test_check_daytime_sun_10th` | Неполярная дневная фикстура: Солнце в whole-sign 10 доме → `is_daytime=True` |
| 11.11 | `test_check_daytime_sun_4th` | Неполярная ночная фикстура: Солнце в whole-sign 4 доме → `is_daytime=False` |
| 11.12 | `test_applying_conjunction_zero` | Конъюнкция через 0° (359° и 1°): `applying` корректен для сближения/расхождения |
| 11.13 | `test_applying_opposition_180` | Оппозиция на границе 180° (179°/179°→180±): `applying` корректен |
| 11.14 | `test_tzolkin_correlation` | `jd=2461000` → `TzolkinDay(2, "Caban")`; JDN 2456283 (13.0.0.0.0) → `(4, "Ahau")`; локальная граница суток |
| 11.15 | `test_dasha_stability_window` | ±15 мин, `moon_speed=12.0°/сут`, Кету 7 лет → `delta_days = 24.0 ±0.1` (не 5); классификация stable/borderline/unstable по границе |
| 11.16 | `test_time_accuracy_unknown` | `unknown` → `asc/mc/houses=None`, `dasha_timeline=None`, `moon_nakshatra=None`, `card/nakshatra/dasha stability=unstable`; медленные планеты посчитаны; контур `unavailable`; element_day (Фаза 2) допустим с `borderline` |
| 11.17 | `test_contour_ordinal_combine` | `(1,1,-1)→2`, `(0,0,1)→2`, `(-1,-1,1)→0`, `(1,-1,0)→1`; отличается от среднего |
| 11.18 | `test_concordance_spread` | spread ≤0.25 → convergent; ≥0.50 → divergent; иначе neutral; <2 активных → neutral |
| 11.19 | `test_stub_not_in_profile` | Профиль только из `expert`-тезисов; <3 expert → `profile_unavailable=true`; в ответе нет `score` |
| 11.20 | `test_polar_day_night` | Полярный день/ночь (Мурманск, 69°+ / Шпицберген): `sunrise_jd=sunset_jd=None` → `is_daytime=None` |
| 11.21 | `test_tz_ambiguous_nonexistent` | Berlin 2021-03-28 02:30 (nonexistent) → сдвиг +1ч, `tz_confirmed=False`, warning; 2021-10-31 02:30 (ambiguous) → стандартное время, `tz_confirmed=False` |
| 11.22 | `test_quincunx_and_yod` | Квинконс 150° генерируется; Yod детектируется с орбом 3°; T-Square/Grand Trine/Stellium — отдельные орбы |
| 11.23 | `test_solar_term_boundaries` | 310°→Dahan, 314.9°→Dahan, 315°→Lichun, 320°→Lichun, 345°→Jingzhe, 350°→Jingzhe, 5°→Chunfen |
| 11.24 | `test_forbidden_false_positives` | Тексты «великий», «кинжал», «тринадцать», «парсер», «дашборд» проходят линт; запрещённые словоформы — ловятся |
| 11.25 | `test_dignity_sect_additive` | Сатурн в изгнании вне секты хуже, чем в секте (аддитивная поправка, не умножение); внешние планеты без классических достоинств |
| 11.26 | `test_bazi_boundary_23` | 23:30 → день столпа следующий, час Zi по новому дню, `day_boundary_warning=True`; 22:59 — обычный день |
| 11.27 | `test_orb_pair_symmetry` | Sun–Uranus орб = 2.5 (min), порядок планет не влияет; аспект к ASC получает +1° |
| 11.28 | `test_dasha_first_period_balance` | Первый период: `start_age=-elapsed`, `end_age=balance` (а не `-balance..duration-balance`) |
| 11.29 | `test_api_no_raw_fields` | В `/predict` и `/profile` нет `score/raw_score/percentile/longitude/cusp/orb`; `lunar_prefix` один раз; `tracks` всегда 3 в фиксированном порядке |

### 12.2. Фикстуры

```python
@pytest.fixture
def sample_birth():
    return BirthData(
        local_datetime=datetime(1990, 6, 15, 14, 35),
        timezone="Europe/Moscow",
        latitude=55.7558, longitude=37.6173,
        time_accuracy="exact", uncertainty_minutes=2,
    )

@pytest.fixture
def sample_fact(sample_birth):
    # фиксированная эфемерида/детерминированный режим для тестов
    return build_astro_fact(sample_birth, fixed_ephemeris=True)

@pytest.fixture
def reference_dasha():
    # Луна 331.0933° сид., дата 1990-06-15, эталон §4.4
    ...
```

### 12.3. Acceptance-критерии релиза

1. Все тесты 12.1 (11.1–11.29) зелёные.
2. BaZi-якорь верифицирован на 3 контрольных датах + регрессия 1984-02-02.
3. Линт-словарь и цифры пусты в 100% собранных UI-текстов.
4. Статический анализ слоя C: 0 нарушений C1.
5. Kill-switch любого трека не меняет тексты/перцентили остальных (11.5).
6. 50 tz-кейсов СССР и DST-кейсы проходят (11.9, 11.21).
7. Профиль недоступен при <3 expert-тезисах; в профиле нет чисел.
8. `data_quality` в ответе API (expert/borderline/stub/incomplete) соответствует правилам §6.4.
9. `SkySnapshot` не зависит от пользователя; один `swe.calc_ut` на планету за расчёт позиций.
10. `DAY_GANZHI_ANCHOR_JDN=2451551` и все таблицы Приложения A загружены из конфига версии `cfg-1.0.0`.

---

## 13. Открытые точки (осталось до релиза)

Все блокеры из v3.0 (Tzolkin, dasha-пример/формула, BaZi-якорь, unknown-time, stability, полярные регионы, profile stub, lint) закрыты в v3.1. Ниже — только организационные/продуктовые подтверждения; они не меняют формулы и контракты.

| # | Точка | Что сделать | Блокер релиза? |
|---|-------|-------------|----------------|
| 1 | Тексты и подписи архетипов | Продукт/редактор утверждает таблицы §7.2 и A.5 (сейчас нормативные значения v3.1; изменение — новая версия конфига). | Нет (можно релизить с дефолтами) |
| 2 | tzdata в окружении | Проверить версию `tzdata` в образе; 50 кейсов СССР (11.9) гонять в CI на той же версии, что в prod. | Да (для prod) |
| 3 | Эфемериды | Закрепить файлы `sepl_*.se1`/`semo_*.se1` в образе, версия `pyswisseph`; тесты — с фиксированной эфемеридой. | Да |
| 4 | Auth-адаптер | Подключить получение `user_id BIGINT` из текущей сессии/API-key легаси-backend; dependency override для тестов. | Да |
| 5 | Миграция и бэкап | Применить `astrology/migrations/001_init.sql`, включить таблицы в бэкап/ретеншн. | Да |
| 6 | Производительность | Замерить холодный/тёплый `/predict`; настроить ночной батч `daily_track_scores`/кеш снимков. | Да (для prod) |
| 7 | Школа соляра и Marriage | Утвердить выбранные формулы (ASC-управитель соляра; `ASC+Venus−Saturn` для Marriage) или заменить в конфиге. | Нет |
| 8 | Фиксированные звёзды | Утвердить список 10 звёзд (A.6) и включить `module.fixed_stars` в Фазе 5. | Нет |
| 9 | BaZi: истинное солнечное время | Сейчас часовая ветвь — по локальному гражданскому времени; если нужен TST — флаг `bazi.true_solar_time` и отдельная версия конфига. | Нет |
| 10 | `Juno`/`Chiron` | Проверить наличие файлов астероидов/Хирона в образе; иначе флаги остаются выключенными. | Нет |
| 11 | A/B формулировок | Включать в Фазе 3 с миграцией `variant` в событиях. | Нет |
| 12 | Ретеншн телеметрии | Утвердить срок хранения `prediction_events`/`reactions` и агрегатов. | Нет |

---

## 14. План реализации (фазы)

Гибрид «вертикальные фазы + полный скелет» сохраняется. Пакет `app/backend/astrology/`; легаси не трогаем; структура конфигов и таблиц БД — финальная с Фазы 1.

### Фаза 1 — Ядро + Western/Vedic (end-to-end)

- **Layer 0 полностью:** `BirthData`, `local_to_utc`, `SkySnapshot`, `AstroFact`, планеты (топо-Луна, mean node), дома, айанамша, сидерика, `is_daytime`, аспекты (включая квинконс и корректный `applying`), паттерны (структура + функции, флаг `features.patterns=false`), восход/закат, `solar_term`, Tzolkin, накшатра, `StabilityFlags`.
- **Layer A:** достоинства/сила (аддитивная секта), сигнификаторы, жребии Fortune/Spirit (Career/Marriage — структура, включаются в Фазе 4), даша-таймлайн (исправленная формула), Tzolkin-архетип; BaZi-поля `None` (структура готова).
- **Layer B:** `transits` (по натальному факту + `SkySnapshot`), `contour` (профекция + даша + соляр; таблица combine), `lunar_prefix`; `element_day` — заглушка `{}` с финальной сигнатурой.
- **Layer C:** midrank-перцентиль, градации, конкорданс, `data_quality`, `primary_sphere`, статический контракт.
- **Layer D:** 8 линз × 3 трека (третий `unavailable`), тексты/advice_id/линт, дневные атрибуты (герб — `null`).
- **Layer E:** схема событий/реакций, `A_t`, kill-switch, базовая телеметрия (без автоотключения/канарейки — включаются в Фазе 2+ по мере данных).
- **API:** `/birth`, `/profile`, `/predict`, `/natal`, `/health`; auth-адаптер.
- **Тесты Фазы 1:** 11.1, 11.3, 11.5–11.16, 11.18–11.21, 11.23–11.25, 11.27–11.29; плюс unit-тесты формул. 11.14 — с новыми значениями.

### Фаза 2 — Chinese (BaZi + element_day)

- Layer A: BaZi (якорь 2451551, год/месяц/день/час, граница 23:00), `day_master_element`.
- Layer B: реальный `element_day` (FAVOR + тип дня), заменяет заглушку; пересчёт `daily_track_scores` за 365 дней.
- Layer D: `element_day` становится `ok` (тексты уже готовы).
- Layer E: автоотключение/канарейка на 3 треках.
- Тесты: 11.2, 11.4 (финальные 20/20/35/25 на 3 треках), 11.5 (3 трека), 11.26; обновление конфига.

### Фаза 3 — Maya (герб дня)

- Layer D: `features.day_emblem=true`, `day_emblem` = `archetype_label` даты прогноза; линт майянских имён.
- Тесты: линт, наличие `day_emblem`; 1–2 дня работы.

### Фаза 4 — Arabic (Career/Marriage) + паттерны

- Layer A: жребии Career/Marriage; `features.patterns=true` (Grand Trine, T-Square, Yod, Stellium).
- Layer B: targets += Career/Marriage (при наличии данных); тексты паттернов/советы при необходимости (через новую версию конфига).
- Тесты: 11.22, жребии день/ночь, паттерны с отдельными орбами.

### Фаза 5 — Advanced (feature flags)

- `module.chiron`, `module.juno`, `module.fixed_stars`, `house.placidus`, `api.natal.enabled`, `tz.strict`.
- Канарейка 10%, kill-switch, `/natal` аудит.

**Что не делать:** кластеризацию, Mesopotamian day, Children/Death, смешивание треков, `score` в UI/профиле.

---

## 15. Приложение A. Нормативные таблицы по умолчанию

### A.1. Порядок линз и подписи

`LENS_ORDER = ["career", "money", "relations", "vitality", "mind", "home", "comms", "transformation"]`; `LENS_RU` — §7.1.

### A.2. Сигнификаторы линз и жребии

См. §4.3 (нормативно; изменения — новая версия конфига).

### A.3. Контур

`PROFECTION_NATURE`, `PLANET_NATURE`, `DASHA_NATURE_MATRIX`, `combine_contour`, веса — §5.2.

### A.4. Элементный день

`FAVOR_MATRIX`, `ELEMENT_TYPE_TO_LENS`, правила типа дня — §5.3.

### A.5. Tzolkin: 20 нейтральных архетипов

| ID | Внутреннее имя (не в UI) | `archetype_label` (UI) |
|----|--------------------------|------------------------|
| A01 | Imix | Исток |
| A02 | Ik | Дыхание |
| A03 | Akbal | Тишина |
| A04 | Kan | Рост |
| A05 | Chicchan | Течение |
| A06 | Cimi | Грань |
| A07 | Manik | Встреча |
| A08 | Lamat | Пространство |
| A09 | Muluc | Волна |
| A10 | Oc | След |
| A11 | Chuen | Творчество |
| A12 | Eb | Дорога |
| A13 | Ben | Наблюдение |
| A14 | Ix | Знак |
| A15 | Men | Поиск |
| A16 | Cib | Мудрость |
| A17 | Caban | Дом |
| A18 | Etznab | Зеркало |
| A19 | Cauac | Буря |
| A20 | Ahau | Свет |

`TZOLKIN_ARCHETYPES = {name: {"id": "Axx", "label": "..."}}`; ID стабильны, подписи могут меняться только новой версией конфига. В UI запрещены внутренние имена.

### A.6. Фиксированные звёзды (Фаза 5, `module.fixed_stars`)

Список 10: Regulus, Spica, Aldebaran, Antares, Fomalhaut, Algol, Alcyone, Sirius, Vega, Arcturus.
- Позиция: `swe.fixstar_ut(name, jd_ut, swe.FLG_SWIEPH)`; fallback при отсутствии файла звёзд — ручная прецессия `50.29″/год` от J2000 по табличным координатам в конфиге.
- Аспект: только conjunction, орб 1.0°, только к Sun/Moon/ASC/MC; вес `w_orb * w_type_conj * w_natal * 0.5`.
- Только при флаге; иначе звёзды не считаются.

### A.7. Опциональные планеты

- `Chiron`: `swe.CHIRON`, орб 4.0; флаг `module.chiron`.
- `Juno`: `swe.AST_OFFSET + 3`, орб 4.0; флаг `module.juno`.
- При выключенном флаге не входят в факт/снимок и в сигнификаторы (см. §4.3).

### A.8. Пороговые значения `scoring_params`

| Параметр | Значение |
|----------|----------|
| Окно перцентиля | 365 дней: `[d−182, d+182]` |
| Пороги градаций | 0.20 / 0.40 / 0.75 |
| Спред конкорданса | ≤0.25 convergent; ≥0.50 divergent |
| Орб параллели | 1.0° |
| Порог станции | `|speed_long| ≤ 0.05 °/сут` (кроме Луны) |
| `min_n` для A_t/Wilson | 30 |
| Уровень Wilson | 95% (`z=1.96`) |
| FDR | q ≤ 0.1 (Benjamini–Hochberg) |
| CUSUM | `k=0.5σ`, `h=5σ`, σ по 90 дням (мин. 30 наблюдений) |
| `DAYS_PER_YEAR` | 365.25 |
| `uncertainty_minutes` exact/approx/unknown | 2 / 15,180,360 / 1440 |
| Окно card_stability | ±2 мин; ±4 мин при `|lat|>55°` |
| Окно nakshatra_stability | ±15 мин |
| Длина снапшота дня | 12:00 локального времени |

### A.9. Версии и changelog

- `fact_version = "3.1"`, `version = "3.1.0"`, `config_version = "cfg-1.0.0"` на старте Фазы 1.
- Любое изменение формул/таблиц → новая версия `config_version` (и `fact_version`, если меняется структура факта); старые прогнозы не пересчитываются молча.
- История решений v3.0 → v3.1 — §0.2.

---

**Конец ТЗ v3.1.**
