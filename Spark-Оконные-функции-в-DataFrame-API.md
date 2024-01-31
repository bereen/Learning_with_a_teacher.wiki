<font color = 'green'>Особенность оконных функций в том, что они выполняют вычисления для набора строк, объединённых по какому-либо признаку. Такой набор называют окном — отсюда и название функции.<br>
Оконные функции устроены немного иначе: для каждой строки, которую обработает функция, будет выведено одно число, однако при этом функция обработает и другие строки в окне вместе с текущей.<br>
Базовый синтаксис оконных функций в Spark состоит из методов:<br>
* **.partitionBy()** — метод, принимающий на вход колонку или несколько колонок для формирования раздела, внутри которого происходят вычисления.
* **.orderBy()** — метод сортировки, который применяется к каждому окну. Принимает на вход колонку и порядок, по которому сортировать строки: по убыванию или возрастанию.
* **.over()** — метод, который уточняет, по каким окнам нужно рассчитать статистику. Принимает на вход объект оконной функции.</font>

# Ранжирование
Самая базовая задача, которую можно выполнить с помощью оконных функций, — отсортировать элементы по убыванию или возрастанию внутри окна и назначить им соответствующие порядковые номера, или ранги.
```{.python}
# импортируем оконную функцию и модуль Spark Functions
from pyspark.sql.window import Window 
import pyspark.sql.functions as F

# создаём объект оконной функции
window = Window().partitionBy(['province']).orderBy(F.asc('date'))

# создаём колонку с рассчитанной статистикой по оконной функции
time_province = time_province.withColumn("rank", F.rank().over(window))

# выводим нужные колонки
time_province.select('date', 'province', 'rank').show()
```
# Значения со смещением
Иногда для расчётов необходимо получить предыдущее значение, например сумму продаж за вчерашний день или цену товара за прошлый период. Найти такое значение можно с помощью функции lag().<br>
С помощью функции lag() можно «сместить» строки не только на одно значение, но и на несколько.

```{.python} 
# импортируем оконную функцию и модуль Spark Functions
from pyspark.sql.window import Window 
import pyspark.sql.functions as F

# создаём объект оконной функции
window = Window().partitionBy(['province']).orderBy('date')

# создаём колонку с рассчитанной статистикой по оконной функции
timeprovinceWithLag = time_province.withColumn("confirmed_lag_7",F.lag("confirmed", 7).over(window))

# фильтруем данные
timeprovinceWithLag.filter(timeprovinceWithLag.date > '2020-03-01').show()
```
# Скользящее среднее и сумма с накоплением
Скользящие статистики часто используют для описания тренда явлений с большой изменчивостью: например, в финансовой сфере скользящее среднее могут использовать на графиках с ценами акций.
```{.python} 
# импортируем оконную функцию и модуль Spark Functions
from pyspark.sql.window import Window 
import pyspark.sql.functions as F

# создаём объект оконной функции
window = Window().partitionBy(['province']).orderBy('date').rowsBetween(-6, 0)

# создаём колонку с рассчитанной статистикой по оконной функции
timeprovinceWithRoll = time_province.withColumn("confirmed_roll_7", F.mean("confirmed").over(window))

# фильтруем данные
timeprovinceWithRoll.filter(timeprovinceWithLag.date > '2020-03-01').show()
```
# расчёт суммы с накоплением

```{.python} 
# импортируем оконную функцию 
from pyspark.sql.window import Window 

# создаём объект оконной функции
window = Window().partitionBy(['province']).orderBy('date').rowsBetween(Window.unboundedPreceding,Window.currentRow)

# создаём колонку с рассчитаной статистикой по оконной функции
timeprovinceWithRoll = time_province.withColumn("cumulative_confirmed", F.mean("confirmed").over(window))

# фильтруем данные
timeprovinceWithRoll.filter(timeprovinceWithLag.date > '2020-03-01').show()
```