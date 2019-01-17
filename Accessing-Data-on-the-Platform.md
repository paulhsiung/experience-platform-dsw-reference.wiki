# Accessing Adobe Experience Platform Data in Adobe Data Science Workspace

The following set of code snippets illustrate how to access data on the platform using one of the supported kernels. You may access data from JupyterLab or custom recipe code.

You can auto-generate the code for a basic read operation by clicking 'Explore Data in Notebook' in the Jupyter Notebooks environment in the kernel of your choice.

![Explore Data](https://github.com/adobe/experience-platform-dsw-reference/blob/master/docs/images/ExploreDataInNotebook.png)

## Basics

The minimal parameters needed to access data are dataset id and ims org.

```python
#Python
from data_access_sdk_python.reader import DataSetReader
reader = DataSetReader()
df = reader.load(data_set_id="<dataset id>", ims_org="<ims org id>")
df.head()
```

```R
#R
library(reticulate)
use_python("/usr/local/bin/python3")
psdk <- import("data_access_sdk_python")
reader <- psdk$reader$DataSetReader()
df <- reader$load(data_set_id="<dataset id>", ims_org="<ims org id>")
df
```

```pyspark
#Pyspark
pd = spark.read.format("com.adobe.platform.dataset").option('orgId', "<ims org id>").load("<dataset id>")
pd.describe()
```

```scala
//Spark
import com.adobe.platform.dataset.DataSetOptions

val dataFrame = spark.read.format("com.adobe.platform.dataset").option(DataSetOptions.orgId, "<ims org id>").load("<dataset id>")
dataFrame.printSchema()
dataFrame.show()
```


Pyspark and Scala kernels read and process datasets through a multi-node cluster. The code above will read the entire dataset for both kernels. Python and R kernels are single-node and cannot handle the size of some datasets. Since our platform datasets are broken into batches, Python and R, by default, will *ONLY* read the first batch of the dataset when no batch is specified.

## Reading Batches

Pagination parameters `start` and `limit` are provided for Python and R to iterate through the entire dataset. `start` refers to the index of the batch and the default value is `0`. `limit` refers to how many batches will be read after the starting batch.

```python
#Python
df = reader.load(data_set_id="<dataset id>", ims_org="<ims org id>", start=0, limit=20)
```

```R
#R
df <- reader$load(data_set_id="<dataset id>", ims_org="<ims org id>",start=0, limit=20)
```

To read a specific batch, `batch_id` parameter is provided for all kernels.

```python
#Python
df = reader.load(data_set_id="<dataset id>", ims_org="<ims org id>", batch_id="<batch id>")
```

```R
#R
df <- reader$load(data_set_id="<dataset id>", ims_org="<ims org id>", batch_id="<batch id>")
```

```pyspark
#Pyspark
pd = spark.read.format("com.adobe.platform.dataset").option('orgId', "<ims org id>").option(‘batchId’, "<batch id>").load("<dataset id>")
```

```Scala
//Spark
val dataFrame = spark.read.format("com.adobe.platform.dataset").option(DataSetOptions.orgId, "<ims org id>").option(DataSetOptions.batchId, "<batch id>").load("<dataset id>")
```

## Experience Event Datasets for Python and R

For Experience Event datasets (e.g. datasets from Adobe Analytics), users are encouraged to filter by time range. If the time range options are specified, all batches are considered and `limit` and `start` will be ignored. `batch_id` is optional and provides further filtering within the time range. However, the specified batch needs to have data in the time range. All timestamps are in UTC.

```python
#Python
from datetime import date
df = reader.load(data_set_id="<dataset id>", ims_org="<ims org id>",\
     batch_id="<batch id>",\
     date_after=date(<YEAR>,<MONTH>,<DAY>), date_before=date(<YEAR>,<MONTH>,<DAY>))
```

```R
#R
datetime <- import("datetime", convert = FALSE)
df <- reader$load(data_set_id="<dataset id>", ims_org="<ims org id>",
                  batch_id="<batch id>",
                  date_after=datetime$date(<YEAR>L,<MONTH>L,<DAY>L), date_before=datetime$date(<YEAR>L,<MONTH>L,<DAY>L))
```

The `date_after` and `date_before` parameters are exclusive. For example, to filter for data on Jan 14, 2019, use the following for Python
```python
#Python
date_after=date(2019,1,13), date_before=date(2019,1,15)
```

Also note that for R, please add "L" to every integer. For example
```R
#R
date_after=datetime$date(2019L,1L,13L), date_before=datetime$date(2019L,1L,15L)
```

## Experience Event for Pyspark and Spark

To filter Experience Event datasets in Pyspark or Scala please use `spark.sql`

```pyspark
#Pyspark
pd.createOrReplaceTempView("ExperienceEvent")
timepd = spark.sql("SELECT * FROM event WHERE timestamp > CAST('2019-01-14 00:00:00.0' AS TIMESTAMP) AND timestamp < CAST('2019-01-15 00:00:00.0' AS TIMESTAMP)")
timepd.show()
```

```Scala
//Spark
dataFrame.createOrReplaceTempView("ExperienceEvent")
val timedf = spark.sql("SELECT * FROM event WHERE timestamp > CAST('2019-01-14 00:00:00.0' AS TIMESTAMP) AND timestamp < CAST('2019-01-15 00:00:00.0' AS TIMESTAMP)")
timedf.show()
```

## Merging Data

Use the code below to merge different slices of the same dataset. Please note that different slices might contain different number of columns. The merged data frame should fill a newly joined column with "missing value".

```python
#Python
import pandas as pd
df = pd.concat([df0,df1], ignore_index=True)

```

```R
#R
df = merge(df0,df1,all = TRUE)
```
