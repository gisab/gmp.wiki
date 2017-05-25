When a new product is detected it is inserted into the queue table according to the class libQueue.newItem():
```
status=NEW
dwnstatus=N
finstatus=NULL
```

The products in this category are managed by the libQueue.py script.
The libQueue implement this workflow:

| Status | Result|
| --- | --- |
|NEW -> HASMETALINK | The product metalink is downloaded and parsed; the url are imported into the `files` table|
| HASMETALINK -> HASMETADATA | The product metadata are downloaded and stored on local file system|
| HASMETADATA -> METADATAPARSED | The product metadata are parsed and stored into the DB|
| METADATAPARSED-> CATALOGUED | The workflow is completed and product is tagged as catalogued|

Once the product is catalogued, dbcron move the product in the download manager queue by setting ```dwnstatus='Q'```.

dnwstatus can have these values:

| ```dwnstatus``` | meaning|
| --- | --- |
| N | New: the product is new and not yet available for download|
| Q | Queued: the product is actively in the download manager queue|
| C | Completed: the download has been completed.|
| A | Aborted: product set for not be downloaded.|

Once the product is downloaded (```dwnstatus=C```) it is passed to the finalised status which will make the transition:
```finstatus=Null -> finstatus=OK or NOK ```