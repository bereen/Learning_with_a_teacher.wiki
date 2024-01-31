# df.select()
Базовый метод трансформации, аналогичный оператору SELECT в SQL. Метод позволяет выбирать определённые колонки из DataFrame. Чаще всего в аргументе перечисляют названия нужных колонок, но иногда их передают списком.
# df.distinct()
Базовый метод трансформации, аналогичный оператору DISTINCT в SQL. Метод позволяет найти уникальные значения в колонке. Чтобы получить уникальные значения, нужно добавить операцию действия collect() или toPandas(). Выбор зависит от того, в каком инструменте вы будете работать — в Spark или pandas.
# df.withColumn('наименование столбца', как он строится)
Метод, который создаёт новую колонку. В таблице-примере появится новый столбец 
```{.pyhon}
...
import pyspark.sql.functions as psf
...
df2.withColumn('New_column', psf.col('old_column') + 1)
```
# withColumnRenamed()
Метод, который используют для переименования колонки. Новое имя указывают вторым в аргументе
# toDF()
Метод, который возвращает новый объект типа DataFrame. Его часто используют в случаях, когда нужно переименовать несколько колонок сразу. Метод withColumnRenamed() может переименовывать только одну колонку за вызов, и это бывает неудобно. Метод toDF() принимает на вход названия колонок и создаёт новую таблицу с новыми названиями. На вход нужно подать полный список с названиями колонок — в том же порядке, как и в таблице-источнике.
```{.pyhon}
...
df.toDF(*['row_id', 'grn', 'city', 'invoice', 'qid', 'customk']) 
```
# df.cast()
Метод аналогичен оператору CAST в SQL, который меняет тип данных в выбранной колонке на указанный.
# df.filter() & df.where()
Методы, которые отбирает данные по условию.
```{.pyhon}
...
df.where((psf.lit(1)==psf.lit(1)) # ставлю чтобы далее было проще работать с комментированием следующих условий
&(psf.col('row_id').isin(1, 2, 3))
&(psf.lower(psf.col('grn')).like('%aq%))
&(~psf.col('city').isin('MMon'))
)
```
[like(), rlike(), startswith(), endswith(), contains()...](https://spark.apache.org/docs/3.1.1/api/python/reference/pyspark.sql.html#dataframe-apis)
# df.orderBy()
Метод, аналогичный оператору ORDER BY в SQL. Метод сортирует таблицу по указанному полю. По умолчанию метод сортирует строки по возрастанию.
жно использовать функции **asc()** и **desc()** из модуля Spark Functions
```{.pyhon}
...
df.cases.orderBy(psf.desc('colName'))
```
# df.groupBy().agg()
Метод, аналогичный groupby() в pandas или оператору GROUP BY в SQL. Метод группирует таблицу по колонке или набору колонок.
```{.pyhon}
...
df.groupBy(psf.col('province'), psf.col('ghi')).agg(psf.countDistinct(psf.col('customer_global_rk')).alias('mau)
                                , psf.sum(psf.col('rur_amt')).alias('sum_rur)
                                , psf.avg(psf.col('rur_amt')).alias('avg_rur))
```
# df.join()
Метод аналогичен join() в pandas, который используют для объединения таблиц.
Метод  join() поддерживает все привычные типы объединений таблицы (inner (англ. «внутренний»), outer (англ. «внешний»), left, right, leftanti (исключить из левой таблицы записи правой таблицы)). [Подробнее ](https://spark.apache.org/docs/3.1.1/api/python/reference/api/pyspark.sql.DataFrame.join.html#pyspark.sql.DataFrame.join)
```{.pyhon}
...
df.cases.orderBy(psf.desc('colName')).alias('t1').join(
df2.select(
    col('customer_global_rk')
    , col('rur_amt'))
, [
(col('t1.customer_global_rk')==col('t2.customer_global_rk'))
&(col('t2.rur_amt')>=10000)
]
, 'inner')
```
# df.broadcast()
Представьте, что вам нужно соединить две таблицы. Размер первой — несколько миллионов строк, а второй — всего 100–200 строк. Такая задача потребует дополнительных ресурсов, которых вы могли не закладывать при инициализации Spark-приложения. Потребуется перемещать много данных из обеих таблиц по сети на исполнителей, и это может привести к ошибке в Spark-приложении и потере результатов вычислений.<br>
Метод broadcast() действует так: копирует таблицу меньшего размера на всех исполнителей в Spark-приложении. Это помогает оптимизировать процесс вычисления.
```{.pyhon}
...
df.join(psf.broadcast(df2), ['province','city'], 'left')
```
# df.dropDuplicates()
Метод, аналогичный drop_duplicates() в pandas. Он удаляет дубликаты в одном или нескольких столбцах.
```{.pyhon}
...
df.select('province', 'city').dropDuplicates(['province', 'city']).count()
```
# df.split()
Разбиваем строку по символу 
```
df.select(psf.split(col('strr'), '|')[0].alias('split_string') #в примере берем первую вхождение до символа '|', в случае отсутствия [0] на выводе будет список
```