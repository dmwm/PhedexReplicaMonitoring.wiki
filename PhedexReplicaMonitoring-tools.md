PhedexReplicaMonitoring is a set of tools to parse and aggregation Phedex block replica information on HDFS. To do that someone needs to perform the following steps:
* obtain an account on CERN analytix cluster
* login to CERN analytix cluster
```
ssh analytix.cern.ch
```
* cd to your working directory
* clone github repository
```
git clone git@github.com:dmwm/PhedexReplicaMonitoring.git
cd PhedexReplicaMonitoring
```
* setup PATHs
```
export PYTHONPATH=$PWD/src/python:/afs/cern.ch/user/v/valya/public/spark:/usr/lib/spark/python
export PATH=$PWD/src/scripts:$PATH
export PBR_DATA=$PWD/data
export SPARK_CSV_ASSEMBLY_JAR=/afs/cern.ch/user/v/valya/public/spark/spark-csv-assembly-1.4.0.jar
export ES_HADOOP_JAR=/afs/cern.ch/user/v/valya/public/spark/elasticsearch-hadoop-2.3.2.jar
```
* use pbr script to run your job

```
pbr.sh --help
usage: PROG [-h] [--fname FNAME] [--fout FOUT] [--verbose] [--yarn]
            [--basedir BASEDIR] [--fromdate FROMDATE] [--todate TODATE]
            [--keys KEYS] [--results RESULTS] [--aggregations AGGREGATIONS]
            [--order ORDER] [--asc ASC] [--header] [--interval INTERVAL]
            [--filt FILT] [--collect] [--logs LOGS] [--es]
            [--esorigin ESORIGIN] [--no-log4j]

optional arguments:
  -h, --help            show this help message and exit
  --fname FNAME         Input data file on HDFS, e.g. hdfs:///path/data/file
  --fout FOUT           Output file on HDFS, e.g.
                        hdfs:///path/data/output.file
  --verbose             Be verbose
  --yarn                Be yarn
  --basedir BASEDIR     Base directory of snapshots
  --fromdate FROMDATE   Filter by start date
  --todate TODATE       Filter by end date
  --keys KEYS           Names (csv) of group keys to use, supported keys:
                        ['now', 'dataset_name', 'block_name', 'node_name',
                        'br_is_custiodial', 'br_user_group', 'data_tier',
                        'acquisition_era', 'node_kind', 'now_sec',
                        'node_tier', 'campaign']
  --results RESULTS     Names (csv) of group results to use, supported
                        results: ['block_files', 'block_bytes',
                        'br_src_files', 'br_src_bytes', 'br_dest_files',
                        'br_dest_bytes', 'br_node_files', 'br_node_bytes',
                        'br_xfer_files', 'br_xfer_bytes']
  --aggregations AGGREGATIONS
                        Names (csv) of aggregation functions to use, supported
                        aggregations: ['sum', 'count', 'min', 'max', 'first',
                        'last', 'mean', 'delta', 'avg-day']
  --order ORDER         Column names (csv) for ordering data
  --asc ASC             1 or 0 (csv) for ordering columns (0-desc, 1-asc)
  --header              Print header in the first file of csv
  --interval INTERVAL   Interval for delta operation in days
  --filt FILT           Filtering field:regex in csv format
  --collect             Collect before writing to file
  --logs LOGS           Set log level to one of:
  --es                  Writes result to elastic search
  --esorigin ESORIGIN   Writes an data origin field to elastic search
  --no-log4j            Disable spark log4j messages
```

Here is concrete example how to aggregate Phedex replica information over one month of data and store it to /cms/users/YOUR_AREA on HDFS:
```
pbr.sh --yarn --fout hdfs:///cms/users/YOUR_AREA
--fromdate 2016-06-01 --todate 2016-07-02 --results br_node_bytes
--aggregations delta --interval 1m --filt
"node_kind:Disk,node_tier:T1|T2,br_user_group:AnalysisOps|DataOps"
```
