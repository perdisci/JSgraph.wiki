
# Download JSgraph's Binaries

* Download JSgraph's Binaries [from here]()
* Download [`JSgraph_tools` scripts](https://github.com/perdisci/JSgraph/tree/master/JSgraph_tools)

# Running JSgraph 

These instructions have been tested on Ubuntu 14.04.3 LTS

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