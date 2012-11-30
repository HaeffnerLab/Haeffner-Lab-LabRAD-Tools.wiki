## Server Header

...

## Lookup Directories

The Node Server looks for launchable servers by scanning a list of directories from ''.ini'' files and any other files containing the expected header. The list of scanned directories for each node is set list of strings in the Registry under the key ``directories`` in ``/Node/node-name/`` .