# 1. pluginOda, pluginDhus, pluginFTP as specialisation of pluginClass

It make a web call to the ODA and discovery the new available products; as result of this execution, new products are stored into the queue table with the status NEW

# 2. libQueue

libQueue is invoked with the `--gop` argument (go parallel).
For each product in the `status=NEW` condition, it start a new process with `libQueue --id PRODUCT_NAME.SAFE` argument.
For each product, a workflow is implemented as specified in the page [[Product workflow]].

# 3. dbCron

dbcron execute a set of queries on db to make the product workflow proceed.
* ```update queue set dwnstatus='Q' where status='CATALOGUED' and pid is Null and dwnstatus='N';```  move the product in the download manager queue

* ```update queue set pid=Null where pid is not null and LAST_UPDATE<(now() - INTERVAL 20 MINUTE);``` all the script execution is expected to be complete in few minutes; if after 20 minutes pid is stil not null, it is interpreted as a script crash or inconsistent db; the pid is therefore set to null to allow the product to restart the workflow.

* ```update queue set status='NEW' where status='NOK' and pid is null and LAST_UPDATE<(now() - interval 1 hour);``` if the workflow raise any exception, the product status is flagged as ```NOK```; after 1 hour, the product status is reset to ```NEW``` to restart the workflow from beginning.

* ```delete from files where LAST_UPDATE <(now() - INTERVAL 30 DAY);``` clean the files tables after 30 days.

# download manager

# 9. finaliser

Once a product download is completed, this script execute a post-download action.
Typical post download actions are:
- move the product to a new folder
- notify the product availability via email
- zip the product