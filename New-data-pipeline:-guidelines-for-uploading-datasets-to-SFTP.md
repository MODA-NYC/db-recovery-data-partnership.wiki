A new data partner has signed on to participate in the RDP and they do not have existing infrastructure to publish data, so they opt to use the SFTP site powered by Axway.  After sending them credentials to access Axway, below are standards to ask them to follow so downstream data pipelines don't break.

1) Do not include spaces in the file name; instead use camel case or underscores in the file name
2) Do not overwrite files.  We use the last modified date to pick up the latest dataset.
3) If the data provider is providing more than one file, make sure that each file is stored in their own folder (i.e. ioby>donation and ioby>ideas)
4) Keep the schema (column names) of the file constant.  If the schema changes, downstream processes will break.

If the data provider does not what to drag and drop files on a regular interval it is possible to add the public key of their server to Axway so that the file transfer can be automated.