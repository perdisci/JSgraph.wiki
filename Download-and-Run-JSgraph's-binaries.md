
# Download JSgraph's Binaries

* Download JSgraph's Binaries [from here](https://github.com/perdisci/JSgraph/blob/master/bin/JSgraph_Ubuntu.tar.gz)
* Download [`JSgraph_tools` scripts](https://github.com/perdisci/JSgraph/tree/master/JSgraph_tools)

# Running JSgraph 

These instructions have been tested on Ubuntu 14.04.3 LTS

* Install websocket-client
  
  `sudo pip install websocket-client`

* Enable [Sandbox](https://chromium.googlesource.com/chromium/src/+/master/docs/linux_suid_sandbox_development.md)

* Start Chromium as follows:

  `./chrome --remote-debugging-port=54321 "URL-TO-VISIT"`

* Start JSgraph's `devtools_client` and connect to Chrome

  `python devtools_client.py http://localhost:54321/json`
        
* On the `devtools_client` console, type the following commands to get started:
                
    1. Load a website (e.g., wikipedia.org)
    2. Choose the tab you want to record (e.g., type `0`)
    3. Start recording by typing `r`
    4. Do some browsing (e.g., navigate through different pages on wikipedia.org)
    5. When you are ready to stop recording, type `sr`

# Abstracting JSgraph's Audit Log

* Locate audit log for the browsing session at `~/jscapsule_logs`

  e.g. `~/jscapsule_logs/5_11_2017__22_40_58_0x1aa01ea29800/log.txt`

* Use script `DrawGraphFromLog.py ` to generate graph `dot` file from audit log

  `python DrawGraphFromLog.py LOG_FILE IS_SHORTEN_URL > OTPUT_DOT_FILE`

    `LOG_FILE`: audit log file, e.g. `~/jscapsule_logs/5_11_2017__22_40_58_0x1aa01ea29800/log.txt`

    `IS_SHORTEN_URL`: Shorten long URLs for better visualization or not. 1: shorten, 0: not shorten.

    `OTPUT_DOT_FILE`: the name of output .dot file for the whole audit log.

* Use script `FilterSubGraph.py` to do backward/forward tracking
  
  `python FilterSubGraph.py OTPUT_DOT_FILE NODE_ID_LIST DIRECTION HIGHLIGT_NODE_ID_LIST> TRACKING_DOT_FILE`
  
  `OTPUT_DOT_FILE`: the name of output .dot file for the whole audit log.
  
  `NODE_ID_LIST`: one/a list of suspected Node_id/Node_ids from `OTPUT_DOT_FILE` that you want to be the pivot points, separated by comma. e.g. Node_31,Node_33
  
  `DIRECTION`: A: backward tracking; D: forward tracking; B: both direction.
  
  `HIGHLIGT_NODE_ID_LIST`: one/a list of Node_id/Node_ids from `OTPUT_DOT_FILE` that you want to be highlighted.

* Could use Graphviz `dot` script or other Graphviz tools for the visualization of the DOT files
  
  `dot -v  -T eps TRACKING_DOT_FILE -o OUTPUT_EPS_FILE`