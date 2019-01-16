


# Access Data on platform

The following set of snippets illustrates how to access data on the platform using one of the supported kernels. You may access Data from JupyterLab or custom recipe code.

## Basic

The minimal parameters needed to access data are dataset id and ims org.

```python
from data_access_sdk_python.reader import DataSetReader
reader = DataSetReader()
df = reader.load(data_set_id="<dataset id>", ims_org="<ims org id>",batch_id="<batch id>")
df.head()
```

```R
library(reticulate)
use_python("/usr/local/bin/python3")
psdk <- import("data_access_sdk_python")
reader <- psdk$reader$DataSetReader()
df <- reader$load(data_set_id="<dataset id>", ims_org="<ims org id>",batch_id="<batch id>")
df
```

```pyspark
pd = spark.read.format("com.adobe.platform.dataset").option('orgId', "<ims org id>").load("<dataset id>")
pd.describe()
```

```scala
import com.adobe.platform.dataset.DataSetOptions

var dataFrame = spark.read.format("com.adobe.platform.dataset").option(DataSetOptions.orgId, "<ims org id>").option(DataSetOptions.batchId, "<batch id>").load("<dataset id>")
dataFrame.printSchema()
dataFrame.show()
```


Pyspark and Scala kernels read and processed dataset through a multi node cluster.  The code above will read the whole dataset for both kernels.  Python and R kernels are single node and cannot handle the size of some datasets.  Since our platform datasets are broken into batches, Python and R, by default, will *ONLY* read the first batch of the dataset.

## Batch reading

Pagination parameters `start` and `limit` are provided for Python and R to iterated through the entire dataset. `start` refers to the index of the batch and the default value is `0`.  `limit` refers to how many batches will be read after the starting batch.

```python
df = reader.load(data_set_id="<dataset id>", ims_org="<ims org id>", start=0, limit=20)
```

```R
df <- reader$load(data_set_id="<dataset id>", ims_org="<ims org id>",start=0, limit=20)
df
```

To read a specific batch, `batch_id` parameter is provided for all kernels.

```python
df = reader.load(data_set_id="<dataset id>", ims_org="<ims org id>",batch_id="<batch id>")
```

