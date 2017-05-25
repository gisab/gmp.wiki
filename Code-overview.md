# 1. pluginOda, pluginDhus, pluginFTP as specialisation of pluginClass

It make a web call to the ODA and discovery the new available products; as result of this execution, new products are stored into the queue table with the status NEW

# 2. libQueue

libQueue is invoked with the `--gop` argument (go parallel).
For each product in the `status=NEW` condition, it start a new process with `libQueue --id PRODUCT_NAME.SAFE` argument.
For each product, a workflow is implemented as specified in the page 