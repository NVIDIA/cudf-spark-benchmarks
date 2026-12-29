# NDS v2.0 Automation

## Disclaimer

NDS is derived from the TPC-DS Benchmarks and as such any results obtained using NDS are not
comparable to published TPC-DS Benchmark results, as the results obtained from using NDS do not
comply with the TPC-DS Benchmarks.

## License

NDS is licensed under Apache License, Version 2.0.

Additionally, certain files in NDS are licensed subject to the accompanying [TPC EULA](../TPC%20EULA.txt) (also
available at [tpc.org](http://www.tpc.org/tpc_documents_current_versions/current_specifications5.asp). Files subject to the TPC
EULA are identified as such within the files.

You may not use NDS except in compliance with the Apache License, Version 2.0 and the TPC EULA.

## Prerequisites

1. python >= 3.6
2. Necessary libraries

    ```bash
    sudo locale-gen en_US.UTF-8
    sudo apt install openjdk-8-jdk-headless gcc make flex bison byacc maven
    ```
3. Install and set up SPARK. 
    - Download latest distro from [here](https://spark.apache.org/downloads.html)
    - Preferably >= 3.4
    - Find and note SPARK_HOME ( /DOWNLOAD/LOCATION/spark-<3.4.1>-bin-hadoop3 )


4. TPC-DS Tools

    User must download TPC-DS Tools from [official TPC website](https://www.tpc.org/tpc_documents_current_versions/current_specifications5.asp). The tool will be downloaded as a zip package with a random guid string prefix.
    After unzipping it, a folder called `DSGen-software-code-3.2.0rc1` will be seen.

    User must set a system environment variable `TPCDS_HOME` pointing to this directory. e.g.

    ```bash
    export TPCDS_HOME=/PATH/TO/YOUR/DSGen-software-code-3.2.0rc1
    ```

    This variable will help find the TPC-DS Tool when building essential component for this repository.

## Use spark-submit-template with template

To help user run NDS, we provide a template to define the main Spark configs for spark-submit command.
User can use different templates to run NDS with different configurations for different environment.
We create [spark-submit-template](./spark-submit-template), which accepts a template file and
submit the Spark job with the configs defined in the template file.

Example command to submit via `spark-submit-template` utility:

```bash
./spark-submit-template convert_submit_cpu.template \
nds_transcode.py  raw_sf3k  parquet_sf3k report.txt
```

We give 3 types of template files used in different steps of NDS:

1. convert_submit_*.template for converting the data by using nds_transcode.py
2. maintenance_*.template for data maintenance by using nds_maintenance.py
3. power_run_*.template for power run by using nds_power.py

We predefine different template files for different environment.
For example, we provide below template files to run nds_transcode.py for different environment:

* `convert_submit_cpu.template` is for Spark CPU cluster
* `convert_submit_cpu_delta.template` is for Spark CPU cluster with DeltaLake
* `convert_submit_cpu_iceberg.template` is for Spark CPU cluster with Iceberg
* `convert_submit_gpu.template` is for Spark GPU cluster

You need to choose one as your template file and modify it to fit your environment.
We define a [base.template](./base.template) to help you define some basic variables for your envionment.
And all the other templates will source `base.template` to get the basic variables.
When you hope to run multiple steps of NDS, you just need to modify `base.template` to fit for your cluster.

## Data Generation

### Build the jar for data generation

```bash
cd tpcds-gen
make
```

Note that if your OS's default `gcc` version is 10+ the most recent version of
TPC-DS Tools 3.2 does not link due to errors such as:

```text
/usr/bin/ld: s_purchase.o:/home/gshegalov/gits/NVIDIA/cudf-spark-benchmarks/nds/tpcds-gen/target/tools/s_purchase.c:55: multiple definition of `nItemIndex'; s_catalog_order.o:/home/gshegalov/gits/NVIDIA/cudf-spark-benchmarks/nds/tpcds-gen/target/tools/s_catalog_order.c:56: first defined here
```

as a result of defaulting to [`-fno-common`](https://gcc.gnu.org/gcc-10/porting_to.html#common).
As a workaround re-execute make in `tpcds-gen`:

```bash
make clean all LINUX_CC='gcc -fcommon'
```

Then two jars will be built at:

```text
./target/tpcds-gen-1.0-SNAPSHOT.jar
./target/lib/dsdgen.jar
```

### Generate data

How to generate data to local or HDFS

```bash
$ python nds_gen_data.py -h
usage: nds_gen_data.py [-h] [--range RANGE] [--overwrite_output] {local,hdfs} scale parallel data_dir
positional arguments:
  {local,hdfs}        file system to save the generated data.
  scale               volume of data to generate in GB.
  parallel            build data in <parallel_value> separate chunks
  data_dir            generate data in directory.

optional arguments:
  -h, --help          show this help message and exit
  --range RANGE       Used for incremental data generation, meaning which part of childchunks are
                      generated in one run. Format: "start,end", both are inclusive. e.g. "1,100". Note:
                      the child range must be within the "parallel", "--parallel 100 --range 100,200" is
                      illegal.
  --overwrite_output  overwrite if there has already existing data in the path provided.
  --replication REPLICATION
                      the number of replication factor when generating data to HDFS. if not set, the Hadoop job will use the setting in the Hadoop cluster.
  --update UPDATE     generate refresh dataset <n>, where <n> is the refresh set number from 1 to Sq,
                      and Sq is the number of streams in each Throughput Test.
```

Example command:

```bash
python nds_gen_data.py hdfs 100 100 /data/raw_sf100 --overwrite_output
```

### Generate data with Spark (recommended for K8s / no MapReduce)

`nds_gen_data_spark.py` is a PySpark application that replaces the Hadoop MapReduce
approach. It distributes the `dsdgen` binary across Spark executors via `--archives`,
runs data generation in parallel, and writes output to any Hadoop-compatible filesystem
(HDFS, S3, GCS, ABFS, or local). It works with any Spark cluster manager: **K8s, YARN,
Standalone, or local**.

**Prerequisites:** build tpcds-gen as before (`cd tpcds-gen && make`), then package the
dsdgen tools as a tar.gz archive:

```bash
cd tpcds-gen/target && tar czf lib/dsdgen.tar.gz tools/
```

#### Required prerequisites for K8s + HDFS runs

Before submitting `nds_gen_data_spark.py` to Spark on K8s, make sure all of the
following conditions are true:

1. Driver and executor images include Hadoop client configuration (`core-site.xml`
   and `hdfs-site.xml`) so both sides can access the same HDFS cluster.
2. `output_dir` is an explicit HDFS path (for example, `hdfs:///data/raw_sf1000`
   or `hdfs://<namenode-host>:8020/data/raw_sf1000`) instead of a local path.
3. The image contains `/opt/spark/work-dir/nds_gen_data_spark.py`. Use
   `local:///` for this application file. Put `dsdgen.tar.gz` on HDFS where
   the driver and executors can read it. Spark skips `local:///` archives, so
   the executors would never get the extracted `dsdgen/tools/` directory.
4. Python minor versions are consistent between driver and executor environments
   (for example, both are Python 3.12).
5. For incremental generation (`--range`), do not rerun overlapping child ranges,
   otherwise duplicate data will be produced.

From the `nds/` directory, upload the archive once and submit the K8s job.
The `hdfs:///` paths below use the same default HDFS cluster on the client,
driver and executors.

```bash
hdfs dfs -mkdir -p hdfs:///data/nds-tools
hdfs dfs -put tpcds-gen/target/lib/dsdgen.tar.gz hdfs:///data/nds-tools/

spark-submit --master k8s://https://<k8s-api-server> \
    --deploy-mode cluster \
    --conf spark.kubernetes.container.image=<spark-image> \
    --conf spark.executor.instances=10 \
    --archives 'hdfs:///data/nds-tools/dsdgen.tar.gz#dsdgen' \
    local:///opt/spark/work-dir/nds_gen_data_spark.py \
    1000 200 hdfs:///data/raw_sf1000 --overwrite
```

For incremental generation (split across multiple spark-submit runs):

```bash
# Run 1: children 1-100
spark-submit --archives tpcds-gen/target/lib/dsdgen.tar.gz#dsdgen \
    nds_gen_data_spark.py 1000 200 hdfs:///data/raw_sf1000 --range 1,100

# Run 2: children 101-200
spark-submit --archives tpcds-gen/target/lib/dsdgen.tar.gz#dsdgen \
    nds_gen_data_spark.py 1000 200 hdfs:///data/raw_sf1000 --range 101,200
```

Arguments:

```text
positional arguments:
  scale                 Data scale factor in GB.
  parallel              Number of parallel dsdgen children (must be >= 2).
  output_dir            Output directory (hdfs://..., s3a://..., gs://..., or local path).

optional arguments:
  --range START,END     Generate only this child range (inclusive).
                        Uses append mode automatically for incremental runs.
  --overwrite           Overwrite existing output directory.
  --update N            Generate update/maintenance dataset N.
  --num_executors N     Hint for number of Spark partitions (default: one per child).
```

You can also use the provided `datagen_submit.template` with `spark-submit-template`:

```bash
./spark-submit-template datagen_submit.template \
    nds_gen_data_spark.py 100 100 hdfs:///data/raw_sf100 --overwrite
```

**Note for zsh users:** quote the `--archives` value because `#` may be interpreted by shell.
For example: `--archives 'tpcds-gen/target/lib/dsdgen.tar.gz#dsdgen'`.

#### Cross-compiling dsdgen for Linux (K8s)

The dsdgen binary in the archive must be compiled for the same OS/architecture as the Spark
executor nodes (typically Linux x86_64 or Linux ARM64). If you build on macOS but run on
K8s (Linux), use the provided `tpcds-gen/Dockerfile.dsdgen` to build dsdgen inside a Linux
container:

```bash
cd tpcds-gen

# Build dsdgen for Linux (automatically handles gcc -fcommon for GCC 10+)
docker build -f Dockerfile.dsdgen -t dsdgen-builder .

# Extract the built tools directory
CID=$(docker create dsdgen-builder) && \
docker cp "$CID":/tools/ /tmp/dsdgen-tools-linux/ && \
docker rm "$CID"

# Package as dsdgen.tar.gz
mkdir -p target/lib
cd /tmp && mkdir -p dsdgen-package && cp -r dsdgen-tools-linux dsdgen-package/tools
cd dsdgen-package && tar czf <path-to-repo>/nds/tpcds-gen/target/lib/dsdgen.tar.gz tools/
```

#### Building the Spark K8s container image

Two Dockerfiles are provided for different use cases:

| Dockerfile | Base | Build context | Use case |
|---|---|---|---|
| `Dockerfile.k8s-test` | Official `spark-py` image | `nds/` | Quick setup — layers datagen scripts on top of a pre-built Spark image |
| `Dockerfile.spark-k8s` | `ubuntu:24.04` | `$SPARK_HOME` | Standalone build — constructs a full Spark + PySpark image from a Spark distribution (no pre-built image needed) |

**Option A: `Dockerfile.k8s-test` (recommended)**

Requires building the official Spark Python image first:

```bash
# Step 1: Build the Spark Python base image (from your Spark distribution)
cd $SPARK_HOME
./bin/docker-image-tool.sh -t <tag> \
    -p kubernetes/dockerfiles/spark/bindings/python/Dockerfile build

# Step 2: Build the data generation image
cd <path-to-repo>/nds
docker build -f Dockerfile.k8s-test \
    --build-arg BASE_IMAGE=spark-py:<tag> \
    -t nds-datagen:<tag> .
```

**Option B: `Dockerfile.spark-k8s`**

Builds everything from scratch using a Spark distribution directory as build context.
No pre-built Spark image needed, but the build context **must** be `$SPARK_HOME`:

```bash
cd $SPARK_HOME
docker build -f <path-to-repo>/nds/Dockerfile.spark-k8s -t spark-custom:<tag> .
```

Then copy datagen scripts into the image:

```bash
cd <path-to-repo>/nds
docker build -f Dockerfile.k8s-test \
    --build-arg BASE_IMAGE=spark-custom:<tag> \
    -t nds-datagen:<tag> .
```

Both images include `nds_gen_data_spark.py` and `dsdgen.tar.gz` under
`/opt/spark/work-dir/`. The single-pod `local[2]` test below uses the archive
by its absolute path. For distributed K8s runs, pass the HDFS URI to
`--archives` as shown above.

#### K8s local filesystem caveat

When `output_dir` is a local path (for example `/tmp/...`) and Spark executors run in K8s pods,
each pod writes to its own container filesystem by default. You will not see merged results on
the driver host unless a shared volume is configured.

For production runs, prefer remote/shared storage such as HDFS, S3, GCS, or ABFS.
For local smoke tests on minikube, use a PersistentVolumeClaim mounted into the pod.

#### Local K8s testing with minikube

To verify data generation on a local K8s cluster:

```bash
# 1. Start minikube (requires Docker runtime, e.g. Colima, Docker Desktop)
minikube start --driver=docker --cpus=4 --memory=6g

# 2. Load the container image into minikube
minikube image load nds-datagen:<tag>

# 3. Create Spark RBAC
kubectl create serviceaccount spark
kubectl create clusterrolebinding spark-role \
    --clusterrole=edit --serviceaccount=default:spark

# 4. Create a PersistentVolumeClaim for output
kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nds-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 2Gi
EOF
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/nds-data --timeout=60s

# 5. Run a small-scale data generation (scale=1, parallel=2)
kubectl run nds-test --image=nds-datagen:<tag> --image-pull-policy=Never \
    --restart=Never --overrides='{
  "spec": {
    "serviceAccountName": "spark",
    "volumes": [{"name": "data", "persistentVolumeClaim": {"claimName": "nds-data"}}],
    "containers": [{
      "name": "nds-test",
      "image": "nds-datagen:<tag>",
      "imagePullPolicy": "Never",
      "command": ["/opt/spark/bin/spark-submit", "--master", "local[2]",
        "--archives", "/opt/spark/work-dir/dsdgen.tar.gz#dsdgen",
        "/opt/spark/work-dir/nds_gen_data_spark.py",
        "1", "2", "/data/nds_test", "--overwrite"],
      "resources": {"requests": {"memory": "2Gi", "cpu": "2"}},
      "volumeMounts": [{"name": "data", "mountPath": "/data"}]
    }]
  }
}'

# 6. Wait for completion and check logs
(
    deadline=$((SECONDS + 300))
    while true; do
        phase=$(kubectl get pod nds-test -o jsonpath='{.status.phase}') || exit 1
        case "$phase" in
            Succeeded) break ;;
            Failed)
                echo "Data-generation pod failed" >&2
                kubectl logs nds-test
                exit 1
                ;;
        esac
        if (( SECONDS >= deadline )); then
            echo "Timed out waiting for data-generation pod (phase: $phase)" >&2
            kubectl describe pod nds-test
            exit 1
        fi
        sleep 5
    done
    kubectl logs nds-test | tail -5
)
# Expected: "=== Data generation complete: /data/nds_test ==="

# 7. Verify output (25 TPC-DS tables)
kubectl run nds-check --image=nds-datagen:<tag> --image-pull-policy=Never \
    --restart=Never --overrides='{
  "spec": {
    "volumes": [{"name": "data", "persistentVolumeClaim": {"claimName": "nds-data"}}],
    "containers": [{
      "name": "check", "image": "nds-datagen:<tag>", "imagePullPolicy": "Never",
      "command": ["ls", "/data/nds_test/"],
      "volumeMounts": [{"name": "data", "mountPath": "/data"}]
    }]
  }
}'
sleep 10 && kubectl logs nds-check
# Should list: call_center, catalog_page, ..., web_site (25 directories)

# 8. Cleanup
kubectl delete pod nds-test nds-check --ignore-not-found
kubectl delete pvc nds-data --ignore-not-found
```

### Convert CSV to Parquet or Other data sources

To do the data conversion, the `nds_transcode.py` need to be submitted as a Spark job. User can leverage
the [spark-submit-template](./spark-submit-template) utility to simplify the submission.
The utility requires a pre-defined [template file](./convert_submit_gpu.template) where user needs to put
necessary Spark configurations. Either user can submit the `nds_transcode.py` directly to spark with
arbitrary Spark parameters.

CSV is the default input format for data conversion, it can be overridden by `--input_format`.

Parquet, Orc, Avro, JSON and Iceberg are supported for output data format at present with CPU. For GPU conversion,
only Parquet and Orc are supported.

Note: when exporting data from CSV to Iceberg, user needs to set necessary configs for Iceberg in submit template.
e.g. [convert_submit_cpu_iceberg.template](./convert_submit_cpu_iceberg.template).
To run iceberg against different Spark versions, please modify the Iceberg package version accordingly in the template file.

User can also specify `--tables` to convert specific table or tables. See argument details below.

if `--floats` is specified in the command, DoubleType will be used to replace DecimalType data in Parquet files,
otherwise DecimalType will be saved.

#### NOTE: DeltaLake tables

To convert CSV to DeltaLake [managed tables](https://docs.databricks.com/lakehouse/data-objects.html#what-is-a-managed-table),
user needs to leverage a hive metastore service. For example, on Dataproc, you can use Dataproc Metastore service.
When [creating a Dataproc Metastore service](https://cloud.google.com/dataproc-metastore/docs/create-service-cluster),
user needs to specify the `hive.metastore.warehouse.dir` to your desired gs bucket at section `Metastore config overrides`
as the DeltaLake warehouse directory. e.g. `hive.metastore.warehouse.dir=gs://YOUR_BUCKET/warehouse`.
This action is required when set `--output_format` to `delta` when transcoding. Note, the `output_prefix`
will not take effect in this situation.
Don't forget to `export` Metastore content that contains database and table metadata to a gs bucket
when you are about to shutdown the Metastore service.

For [unmanaged tables](https://docs.databricks.com/lakehouse/data-objects.html#what-is-an-unmanaged-table),
`nds_transcode.py --delta_unmanaged` writes path-based Delta tables without
registering them in a metastore. Power and maintenance runs on these inputs
create catalog-managed shallow clones and require a writable catalog and managed
table storage, as described below.

NOTE: To enabling Delta against different Spark versions, please modify the Delta package version accordingly in the template file.
For more version compatibility information, please visit [compatibility with apache spark](https://docs.delta.io/latest/releases.html#compatibility-with-apache-spark).

Arguments for `nds_transcode.py`:

```bash
python nds_transcode.py -h
usage: nds_transcode.py [-h] [--output_mode {overwrite,append,ignore,error,errorifexists}] [--input_format {csv,parquet,orc,avro,json}] [--output_format {parquet,orc,avro,json,iceberg,delta}] [--tables TABLES] [--log_level LOG_LEVEL] [--floats] [--update]
                        [--iceberg_write_format {parquet,orc,avro}] [--compression COMPRESSION] [--delta_unmanaged] [--hive] [--database DATABASE]
                        input_prefix output_prefix report_file

positional arguments:
  input_prefix          text to prepend to every input file path (e.g., "hdfs:///ds-generated-data"; the
                        default is empty)
  output_prefix         text to prepend to every output file (e.g., "hdfs:///ds-parquet"; the default is empty). If output_format is "iceberg", this argument will be regarded as the value of property "spark.sql.catalog.spark_catalog.warehouse". Only default Spark catalog session
                        name "spark_catalog" is supported now, customized catalog is not yet supported.
  report_file           location to store a performance report(local)

optional arguments:
  -h, --help            show this help message and exit
  --output_mode {overwrite,append,ignore,error,errorifexists}
                        save modes as defined by https://spark.apache.org/docs/latest/sql-data-sources-load-save-functions.html#save-modes.default value is errorifexists, which is the Spark default behavior.
  --input_format {csv,parquet,orc, avro, json}
                        input data format to be converted. default value is csv.
  --output_format {parquet,orc,avro,json,iceberg,delta}
                        output data format when converting CSV data sources.
  --tables TABLES       specify table names by a comma separated string. e.g. 'catalog_page,catalog_sales'.
  --log_level LOG_LEVEL
                        set log level for Spark driver log. Valid log levels include: ALL, DEBUG, ERROR, FATAL, INFO, OFF, TRACE, WARN(default: INFO)
  --floats              replace DecimalType with DoubleType when saving parquet files. If not specified, decimal data will be saved.
  --update              transcode the source data or update data
  --iceberg_write_format {parquet,orc,avro}
                        File format for the Iceberg table; parquet, avro, or orc
  --compression COMPRESSION
                        Compression codec to use when saving data. See https://iceberg.apache.org/docs/latest/configuration/#write-properties for supported codecs in Iceberg. See
                        https://spark.apache.org/docs/latest/sql-data-sources.html for supported codecs for Spark built-in formats. When not specified, the default for the requested output format will be used.
  --delta_unmanaged     Use unmanaged tables for DeltaLake. This is useful for testing DeltaLake without leveraging a
                        Metastore service
  --hive                create Hive external tables for the converted data.
  --database DATABASE   the name of a database to use instead of `default`, currently applies only to Hive
```

Example command to submit via `spark-submit-template` utility:

```bash
./spark-submit-template convert_submit_gpu.template \
nds_transcode.py  raw_sf3k  parquet_sf3k report.txt
```

User can also use `spark-submit` to submit `nds_transcode.py` directly.

We provide two basic templates for GPU run(convert_submit_gpu.template) and CPU run(convert_submit_cpu.template).
To enable GPU run, user needs to download the following jar.

[cuDF plugin jar](https://repo1.maven.org/maven2/com/nvidia/rapids-4-spark_2.12/22.10.0/rapids-4-spark_2.12-22.10.0.jar)

After that, please set environment variable `SPARK_RAPIDS_PLUGIN_JAR` to the path where the jars are
downloaded to in spark submit templates.

### Data partitioning

When converting CSV to Parquet data, the script will add data partitioning to some tables:

| Table              | Partition Column    |
| -----------        | -----------         |
| catalog_sales      | cs_sold_date_sk     |
| catalog_returns    | cr_returned_date_sk |
| inventory          | inv_date_sk         |
| store_sales        | ss_sold_date_sk     |
| store_returns      | sr_returned_date_sk |
| web_sales          | ws_sold_date_sk     |
| web_returns        | wr_returned_date_sk |

## Query Generation

The [templates.patch](./tpcds-gen/patches/templates.patch) that contains necessary modifications to make NDS queries runnable in Spark will be applied automatically in the build step. The final query templates will be in folder `$TPCDS_HOME/query_templates` after the build process.

we applied the following changes to original templates released in TPC-DS v3.2.0:

* add `interval` keyword before all `date interval add` mark `+` for syntax compatibility in Spark SQL.

* convert `"` mark to `` ` `` mark for syntax compatibility in Spark SQL.

### Generate Specific Query or Query Streams

```text
usage: nds_gen_query_stream.py [-h] (--template TEMPLATE | --streams STREAMS)
                               template_dir scale output_dir

positional arguments:
  template_dir         directory to find query templates and dialect file.
  scale                assume a database of this scale factor.
  output_dir           generate query in directory.

optional arguments:
  -h, --help           show this help message and exit
  --template TEMPLATE  build queries from this template. Only used to generate one query from one tempalte. This argument is mutually exclusive with --streams. It
                       is often used for test purpose.
  --streams STREAMS    generate how many query streams. This argument is mutually exclusive with --template.
  --rngseed RNGSEED    seed the random generation seed.
```

Example command to generate one query using query1.tpl:

```bash
python nds_gen_query_stream.py $TPCDS_HOME/query_templates 3000 ./query_1 --template query1.tpl
```

Example command to generate 10 query streams each one of which contains all NDS queries but in
different order:

```bash
python nds_gen_query_stream.py $TPCDS_HOME/query_templates 3000 ./query_streams --streams 10
```

## Benchmark Runner

### Build Dependencies

There's a customized Spark listener used to track the Spark task status e.g. success or failed
or success with retry. The results will be recorded at the json summary files when all jobs are
finished. This is often used for test or query monitoring purpose.

To build:

```bash
cd ../utils/jvm_listener
mvn package
```

`benchmark-listener-1.0-SNAPSHOT.jar` will be generated in `utils/jvm_listener/target` folder.

The listener implementation is binary compatible with both Scala 2.12 and Scala 2.13, so a single JAR works across different Spark versions.

### Power Run

_After_ user generates query streams, Power Run can be executed using one of them by submitting `nds_power.py` to Spark.

`nds_power.py --cutoff_date 2001-07-01` loads fact partitions whose date keys
map to dates on or before the cutoff in `date_dim`. NULL-date partitions are always
included, regardless of the cutoff. Dimension tables are read in full. The facts must use the partition layout listed above;
unknown date keys and unexpected layouts are rejected. Preparation time for reading
`date_dim` and selecting fact partitions is recorded separately as
`Power Cutoff Setup Time` in milliseconds. Each fact table must
have at least one dated partition at or before the cutoff, even when it has a
NULL-date partition.

The driver cutoff only restricts data; it does not change query text or date
literals. Direct callers must supply queries whose date windows fit the loaded
range.

Cutoff loading requires a classic Spark session on the driver, including
distributed Spark, with file-backed inputs. It cannot be combined with Iceberg,
Delta, external Hive tables or Spark Connect. Without `--cutoff_date`, loading
is unchanged.

Combine `--cutoff_date` with `--analyze_tables` to register only the selected
fact partitions, including NULL partitions, before collecting table statistics.
This requires fresh catalog tables and
`spark.sql.hive.manageFilesourcePartitions=true`; existing catalog tables are
rejected so previously registered partitions cannot bypass the cutoff.
Without analysis, cutoff data is exposed through temporary views.

With `--analyze_tables`, discovered file partitions are registered before
collecting statistics, including NULL partitions. Partitioned and unpartitioned
file-backed tables expose their input rows through the catalog.

For path-based Delta input, `--delta_unmanaged` creates a unique database of
catalog-managed shallow clones for each run. Queries use those persistent table
objects, while the source Delta tables remain unchanged. Cleanup attempts to drop
the database and all clones when the run finishes or fails. Cleanup failures are
logged with the database name for manual removal, preserving query errors and
successful-run results. Each run uses a dedicated SQL session, so changing its
current database does not affect another run and caller temporary views remain
untouched. The Spark catalog and its managed table storage must be writable.

On multi-node clusters, set `spark.sql.warehouse.dir` to a shared filesystem or
object-store URI that the driver and every executor can read and write, for
example `--conf spark.sql.warehouse.dir=hdfs:///benchmarks/delta-clones`.
Maintenance writes new files there, rather than under the source Delta paths.
The default local `./spark-warehouse` is suitable only for local testing.

The bundled `power_run_cpu_delta.template`, `power_run_gpu_delta.template`, and
`maintenance_delta.template` also accept `DELTA_CLONE_WAREHOUSE`:

```bash
export DELTA_CLONE_WAREHOUSE=hdfs:///benchmarks/delta-clones
```

Set the warehouse before the Spark application starts; an existing session's
warehouse cannot be changed by a property-file override. Clone setup rejects a
local-filesystem warehouse on non-local Spark masters before creating a database.
For a single-host standalone test, or a `file:` directory mounted identically and
readable/writable by the driver and every executor, explicitly pass
`--conf spark.benchmarks.delta.allowLocalWarehouse=true` to acknowledge that layout.
The check cannot verify remote storage permissions or mount visibility.

These shallow-clone Delta runs require a classic Spark session. Spark Connect
does not support the `newSession()` isolation they require; run them with
`spark-submit` without `--spark_connect` or `SPARK_REMOTE`.

The run inherits the caller's runtime settings, with `--property_file` values
taking precedence. Settings that Spark prevents changing retain the existing
application's values and produce a warning when they differ.

Shallow clones require Delta Lake 2.3 or later. The bundled Spark 3.3 Delta
templates use `io.delta:delta-core_2.12:2.3.0`; choose the corresponding Delta
release when running another Spark version.

`--analyze none|table|all_columns` controls statistics collection before the
queries. `none` is equivalent to omitting the option. `table` collects row counts
and table size; `all_columns` also runs `COMPUTE STATISTICS FOR ALL COLUMNS`.
The configured Spark session, catalog and input provider are retained.
Statistics are stored in that catalog and may persist across runs. New active
analysis requires fresh target table names; an existing table is rejected before
loading so another dataset cannot be reused accidentally. Active
analysis requires file-backed inputs and is not supported with Delta, Iceberg,
Spark Connect or external Hive tables; unsupported combinations return an error.
With `--cutoff_date`, analysis covers only the selected fact partitions,
including NULL partitions; dimensions remain complete. Cutoff catalog loading
requires fresh table names in the current database.

Query times and `Power Test Time` exclude analysis; `Total Time` includes it.
Analysis cost adds no timing CSV rows; the standalone report is marked incompatible
with full-score consumption. With `--json_summary_folder`, total and
per-table analysis costs are written separately to `statistics/analyze-cost.json`.
A summary folder is optional. Preparing a reused NDS summary folder removes the previous
analysis-cost file, including when analysis is disabled.

`--analyze_tables` is deprecated and prints a warning recommending
`--analyze table`. It retains its existing behavior and timing rows, including
being ignored for Delta and Iceberg inputs. The two options cannot appear
together, even with `--analyze none`. Repeated `--analyze` options use the last
value supplied.

Use the NDS power driver as a generic benchmark runner by supplying your own
SQL stream and Parquet dataset. Pass
[`--dataset_manifest PATH`](docs/dataset-manifest.md) to define the tables to load
and optionally their date-partition columns for `--cutoff_date`. Without a
manifest, the driver uses the standard TPC-DS table definitions and
`--input_format` selects their format (Parquet by default). `--dataset_manifest`
and `--input_format` cannot appear together, even with `--input_format parquet`.

Arguments supported by `nds_power.py`:

```text
usage: nds_power.py [-h] [--input_format {parquet,orc,avro,csv,json,iceberg,delta} | --dataset_manifest DATASET_MANIFEST] [--output_prefix OUTPUT_PREFIX] [--output_format OUTPUT_FORMAT] [--property_file PROPERTY_FILE] [--floats] [--json_summary_folder JSON_SUMMARY_FOLDER] [--delta_unmanaged] [--hive] [--app_name APP_NAME] [--cutoff_date CUTOFF_DATE] input_prefix query_stream_file time_log

positional arguments:
  input_prefix          text to prepend to every input file path (e.g., "hdfs:///ds-generated-data"). If input_format is "iceberg", this argument will be regarded as the value of property "spark.sql.catalog.spark_catalog.warehouse". Only default Spark catalog session name
                        "spark_catalog" is supported now, customized catalog is not yet supported. Note if this points to a Delta Lake table, the path must be absolute. Issue: https://github.com/delta-io/delta/issues/555
  query_stream_file     query stream file that contains NDS queries in specific order
  time_log              path to execution time log, only support local path.

optional arguments:
  -h, --help            show this help message and exit
  --input_format {parquet,orc,avro,csv,json,iceberg,delta}
                        type for input data source, e.g. parquet, orc, json, csv or iceberg, delta. Certain types are not fully supported by GPU reading, please refer to
  https://github.com/NVIDIA/cudf-spark/blob/main/docs/compatibility.md for more details.
  --cutoff_date CUTOFF_DATE
                        load dated fact partitions through YYYY-MM-DD, plus NULL-date partitions;
                        the caller supplies queries whose dates fit the loaded range.
  --dataset_manifest DATASET_MANIFEST
                        driver-local JSON file or Hadoop filesystem URI defining custom Parquet tables.
  --output_prefix OUTPUT_PREFIX
                        text to prepend to every output file (e.g., "hdfs:///ds-parquet")
  --output_format OUTPUT_FORMAT
                        type of query output
  --property_file PROPERTY_FILE
                        property file for Spark configuration.
  --floats              When loading Text files like json and csv, schemas are required to determine if certain parts of the data are read as decimal type or not. If specified, float data will be used.
  --json_summary_folder JSON_SUMMARY_FOLDER
                        Empty folder/path (will create if not exist) to save JSON summary file for each query.
  --delta_unmanaged     Read path-based Delta tables through run-scoped managed shallow clones. Requires a writable catalog
                        and managed table storage; source tables are not modified.
  --hive                use table meta information in Hive metastore directly without registering temp views.
  --app_name APP_NAME   The name of the Spark application. If not specified, the default is "NDS - Power Run". Useful
                        for identifying runs in cluster UIs and logs. Automatic naming based on a single query (for
                        example, "NDS - query1") is currently not supported.
  --extra_time_log EXTRA_TIME_LOG
                        extra path to save time log when running in cloud environment where driver node/pod cannot be accessed easily. User needs to add essential extra jars and configurations to access different cloud storage systems. e.g. s3, gs etc.
  --sub_queries SUB_QUERIES
                        comma separated list of queries to run. If not specified, all queries in the stream file will be run. e.g. "query1,query2,query3". Note, use "_part1" and "_part2" suffix for the following query names: query14, query23, query24, query39. e.g. query14_part1,
                        query39_part2
```

#### Power Run with spark-submit

Users can use the `spark-submit-template` script to run the power run with spark-submit.
An example command to submit nds_power.py by spark-submit-template utility is:

```bash
./spark-submit-template power_run_gpu.template \
nds_power.py \
parquet_sf3k \
./nds_query_streams/query_0.sql \
time.csv \
--property_file properties/aqe-on.properties
```

User can also use `spark-submit` to submit `nds_power.py` directly.

To simplify the performance analysis process, the script will create a local CSV file to save query(including TempView creation) and corresponding execution time. Note: please use `client` mode(set in your `power_run_gpu.template` file) when running in Yarn distributed environment to make sure the time log is saved correctly in your local path.

Note the template file must follow the `spark-submit-template` utility as the _first_ argument.
All Spark configuration words (such as `--conf` and corresponding `k=v` values)  are quoted by
double quotes in the template file. Please follow the format in [power_run_gpu.template](./power_run_gpu.template).

User can define the `properties` file like [aqe-on.properties](./properties/aqe-on.properties). The properties will be passed to the submitted Spark job along with the configurations defined in the template file. User can define some common properties in the template file and put some other properties that usually varies in the property file.

The command above will use `collect()` action to trigger Spark job for each query. It is also supported to save query output to some place for further verification. User can also specify output format e.g. csv, parquet or orc:

```bash
./spark-submit-template power_run_gpu.template \
nds_power.py \
parquet_sf3k \
./nds_query_streams/query_0.sql \
time.csv \
--output_prefix /data/query_output \
--output_format parquet
```

#### Power Run over Spark Connect

Power Run currently supports execution over Spark Connect, starting with Spark 4.0.0. However,
you cannot run `nds_power.py` via Spark Connect using the associated `spark-submit-template`.
Instead, execute it directly.

Before proceeding, ensure `pyspark-client` is installed locally. For example:

- Install `pyspark-client`

``` bash
pip install pyspark-client==4.0.0
```

- Run `nds_power.py`

```shell
export SPARK_REMOTE=sc://localhost
python nds_power.py \
    parquet_sf3k \
    ./nds_query_streams/query_0.sql \
    time.csv \
    --output_prefix /data/query_output \
    --output_format parquet
```

Alternatively, you can import the APIs in a notebook and execute them as follows:

```Python

from nds_power import gen_sql_from_stream, run_query_stream

import os
os.environ["SPARK_REMOTE"] = "sc://localhost"

query_stream_file = "nds_query_streams/query_0.sql"
nds_data_path = "parquet_sf3k"
time_log_file = "time.csv"

query_dict = gen_sql_from_stream(query_stream_file)

run_query_stream(input_prefix=nds_data_path,
                 property_file=None,
                 query_dict=query_dict,
                 time_log_output_path=time_log_file,
                 extra_time_log_output_path=None,
                 sub_queries=None,
                 sub_query_patterns=None,
                 warmup_iterations=0,
                 iterations=1,
                 plan_types="logical",
                 )
```

`Note:` the python listener is disabled when running nds_power.py over Spark Connect, as py4j
is not available in the Spark Connect environment.

#### Expected Spark Connect warnings

When running over Spark Connect, some warnings are expected during smoke testing:

- Listener registration may be skipped when the cuDF plugin Python listener is unavailable from the
  client runtime. This is expected in Spark Connect environments where the classic Py4J listener
  path is not available.
- Spark Connect may reject non-updatable Spark configs from client-side property files or defaults.
  One example seen in smoke testing is `spark.locality.wait`.

These warnings do not by themselves indicate a benchmark failure. Review the final query status and
time log output to determine whether the run completed successfully.

### Throughput Run

Throughput Run simulates the scenario that multiple query sessions are running simultaneously in
Spark.

We provide an executable bash utility `nds-throughput` to do Throughput Run.

Example command for Throughput Run that runs _2_ Power Run in parallel with stream file _query_1.sql_
and _query_2.sql_ and produces csv log for execution time _time_1.csv_ and _time_2.csv_.

```bash
./nds-throughput 1,2 \
./spark-submit-template power_run_gpu.template \
nds_power.py \
parquet_sf3k \
./nds_query_streams/query_'{}'.sql \
time_'{}'.csv
```

When providing `spark-submit-template` to Throughput Run, please do consider the computing resources
in your environment to make sure all Spark job can get necessary resources to run at the same time,
otherwise some query application may be in _WAITING_ status(which can be observed from Spark UI or
Yarn Resource Manager UI) until enough resources are released.

### Data Maintenance

Data Maintenance performance data update over existed dataset including data INSERT and DELETE. The
update operations cannot be done atomically on raw Parquet/Orc files, so we use
[Iceberg](https://iceberg.apache.org/) as dataset metadata manager to overcome the issue.

Enabling Iceberg requires additional configuration. Please refer to [Iceberg Spark](https://iceberg.apache.org/docs/latest/getting-started/)
for details. We also provide a Spark submit template with necessary Iceberg configs: [maintenance_iceberg.template](./maintenance_iceberg.template).
To run iceberg against different Spark versions, please modify the Iceberg package version accordingly in the template file.

The data maintenance queries are in [data_maintenance](./data_maintenance) folder. `DF_*.sql` are
DELETE queries while `LF_*.sql` are INSERT queries.

With Delta and `--delta_unmanaged`, maintenance operations target the same
run-scoped managed shallow clones used by the power runner. The immutable source
tables are not modified. Maintenance changes are visible only within the current
`nds_maintenance.py` invocation: the clone database is dropped after success or
failure, and later benchmark phases or runs start again from the immutable
reference data. The run also uses a dedicated SQL session, leaving the caller's
current database and temporary views unchanged.

Delta maintenance uses the Hive catalog and requires a working Hive metastore.
Configure the cluster's metastore rather than relying on the default local Derby
metastore, and set the shared `spark.sql.warehouse.dir` described above.

`Data Maintenance Time` includes the refresh-input reads and ends when the driver
receives the final maintenance SQL result. Unmanaged Delta clone setup and
cleanup, final reporting and SparkContext shutdown are outside this interval.

Note: The Delete functions in Data Maintenance cannot run successfully in Spark 3.2.0 and 3.2.1 due
to a known Spark [issue](https://issues.apache.org/jira/browse/SPARK-39454). User can run it in Spark 3.2.2
or later. More details including work-around for version 3.2.0 and 3.2.1 could be found in this
[link](https://github.com/NVIDIA/cudf-spark-benchmarks/pull/9#issuecomment-1141956487)

Arguments supported for data maintenance:

```text
usage: nds_maintenance.py [-h] [--maintenance_queries MAINTENANCE_QUERIES] [--property_file PROPERTY_FILE] [--json_summary_folder JSON_SUMMARY_FOLDER] [--warehouse_type {iceberg,delta}] [--delta_unmanaged] warehouse_path refresh_data_path maintenance_queries_folder time_log

positional arguments:
  warehouse_path        warehouse path for Data Maintenance test.
  refresh_data_path     path to refresh data
  maintenance_queries_folder
                        folder contains all NDS Data Maintenance queries. If "--maintenance_queries"
                        is not set, all queries under the folder will beexecuted.
  time_log              path to execution time log in csv format, only support local path.

optional arguments:
  -h, --help            show this help message and exit
  --maintenance_queries MAINTENANCE_QUERIES
                        specify Data Maintenance query names by a comma seprated string. e.g. "LF_CR,LF_CS"
  --property_file PROPERTY_FILE
                        property file for Spark configuration.
  --json_summary_folder JSON_SUMMARY_FOLDER
                        Empty folder/path (will create if not exist) to save JSON summary file for each query.
  --warehouse_type {iceberg,delta}
                        Type of the warehouse used for Data Maintenance test.
  --delta_unmanaged     Run against run-scoped managed shallow clones of path-based Delta tables. Requires a writable catalog and managed table storage; source tables are not modified.
```

An example command to run only _LF_CS_ and _DF_CS_ functions:

```bash
./spark-submit-template maintenance_iceberg.template \
nds_maintenance.py \
update_data_sf3k \
./data_maintenance \
time.csv \
--maintenance_queries LF_CS,DF_CS \
--data_format orc
```

Note: to make the maintenance query compatible in Spark, we made the following changes:

1. change `CREATE VIEW` to `CREATE TEMP VIEW` in all INSERT queries due to [[SPARK-29630]](https://github.com/apache/spark/pull/26361)
2. change data type for column `sret_ticket_number` in table `s_store_returns` from `char(20)` to `bigint` due to [known issue](https://github.com/NVIDIA/cudf-spark-benchmarks/pull/9#issuecomment-1138379596)

## Data Validation

To validate query output between Power Runs with and without GPU, we provide [nds_validate.py](nds_validate.py)
to do the job.

Arguments supported by `nds_validate.py`:

```text
usage: nds_validate.py [-h] [--input1_format INPUT1_FORMAT] [--input2_format INPUT2_FORMAT] [--max_errors MAX_ERRORS] [--epsilon EPSILON] [--ignore_ordering] [--use_iterator] [--floats] --json_summary_folder JSON_SUMMARY_FOLDER input1 input2 query_stream_file

positional arguments:
  input1                path of the first input data.
  input2                path of the second input data.
  query_stream_file     query stream file that contains NDS queries in specific order.

optional arguments:
  -h, --help            show this help message and exit
  --input1_format INPUT1_FORMAT
                        data source type for the first input data. e.g. parquet, orc. Default is: parquet.
  --input2_format INPUT2_FORMAT
                        data source type for the second input data. e.g. parquet, orc. Default is: parquet.
  --max_errors MAX_ERRORS
                        Maximum number of differences to report.
  --epsilon EPSILON     Allow for differences in precision when comparing floating point values.
                        Given 2 float numbers: 0.000001 and 0.000000, the diff of them is 0.000001 which is less than the epsilon 0.00001, so we regard this as acceptable and will not report a mismatch.
  --ignore_ordering     Sort the data collected from the DataFrames before comparing them.
  --use_iterator        When set, use `toLocalIterator` to load one partition at a time into driver memory, reducing.
                        memory usage at the cost of performance because processing will be single-threaded.
  --floats              whether the input data contains float data or decimal data. There're some known mismatch issues due to float point, we will do some special checks when the input data is float for some queries.
  --json_summary_folder JSON_SUMMARY_FOLDER
                        path of a folder that contains json summary file for each query.

```

Example command to compare output data of two queries:

```bash
python nds_validate.py \
query_output_cpu \
query_output_gpu \
./nds_query_streams/query_1.sql \
--ignore_ordering
```

## Whole Process NDS Benchmark

[nds_bench.py](./nds_bench.py) along with its yaml config file [bench.yml](./bench.yml) is the script
to run the whole process NDS benchmark to get final metrics.
User needs to fill in the config file to specify the parameters of the benchmark.

Set `generate_query_stream.num_streams = 2 * Sq + 1`, where `Sq` is even and at least 4.
For example, `num_streams: 9` selects four streams in each Throughput Test, four refresh
data sets in total, and two refresh runs in each Maintenance Test. Invalid configurations,
including the previously accepted small test values 3, 5, and 7, fail at startup before
any benchmark job runs, even when data generation is skipped.

Results from the corrected refresh counts cannot be compared directly with older runs.
For `num_streams: 9`, the total number of maintenance refresh runs decreases from eight
to four. If refresh costs are otherwise unchanged, maintenance time is approximately
halved and the final score rises by about 19% (`2 ** (1 / 4)`) without a real speedup.
Rerun older measurements with the corrected refresh counts for comparisons.

User can specify the `skip` field in the config file to skip certain part of the benchmarks.
Please note: each part of the benchmark will produce its report file for necessary metrics like total
execution time, start or end timestamp. The final metrics are calculated by those reports. Skipping
a part of the benchmark may cause metrics calculation failure in the end if there's no necessary reports
generated previously.

`nds_bench.py` runs the six phases below in order. A query stream is an ordered
sequence of SQL queries. Each refresh input set supplies the rows and control
data for one run of the maintenance insert and delete statements.

| Phase | Work and recorded time |
| --- | --- |
| 1. Load | Read the base data and write the Delta or Iceberg warehouse tables. Timing spans the first table read through the final table write. The end timestamp seeds query-stream generation. |
| 2. Power | Run one query stream on the loaded warehouse. Timing begins at the first SQL submission and ends when the driver receives the final result, including gaps between queries. |
| 3. Throughput 1 | Run the first group of query streams concurrently. Timing spans the earliest SQL submission through the last result across all streams. |
| 4. Maintenance 1 | Apply the first half of the refresh input sets in sequence. Timing begins before the first refresh-input read and ends at the final maintenance SQL result, including gaps between refresh runs. |
| 5. Throughput 2 | Run the second group of query streams concurrently on the refreshed warehouse. Timing starts at the recorded Maintenance 1 endpoint and ends at the last stream result, including the gap before the streams launch. |
| 6. Maintenance 2 | Apply the remaining refresh input sets. This uses the same first-read and final-result boundaries as Maintenance 1. |

Power and Throughput CSVs report whole epoch seconds and integer milliseconds.
Maintenance CSVs report local start and end times and elapsed seconds. For full
benchmark scoring, each local phase CSV has a companion file, for example
`power.csv.metrics.json`. It records precise epoch endpoints and whether the run
is eligible for scoring. Keep each CSV and its companion together when moving
reports or skipping phases. Reused reports must belong to the same Load and
its generated streams.

The full driver accepts complete, successful single-pass query streams and
complete maintenance refreshes. Standalone runs with diagnostic options such
as warmups, query subsets, output writes, or isolated clones are ineligible.
Only standalone runs deduct separately tagged setup and cleanup queries. The
score rounds each elapsed interval upward to 0.1 second after subtraction and
converts the phase times to hours.

The full driver runs queries against Delta or Iceberg and accepts Load reports
with statistics mode `none`. Standalone `nds_transcode.py --hive` can collect
statistics on persistent file-backed catalog tables using `--analyze table` or
`--analyze all_columns`. The Load timer includes this work before the end
timestamp and query seed are recorded. The Load report records the selected
mode in `Load Statistics Mode`.

Example command to run the benchmark:

```text
usage: python nds_bench.py [-h] yaml_config

positional arguments:
  yaml_config  yaml config file for the benchmark
```

NOTE: For Throughput Run, user should create a new template file based on the one used for Power Run.
The only difference between them is that the template for Throughput Run should limit the compute resource
based on the number of streams used in the Throughput Run.
For instance: 4 concurrent streams in one Throughput run and the total available cores in the benchmark cluster
are 1024. Then in the template, `spark.cores.max` should be set to `1024/4=256` so that each stream will have
compute resource evenly.

### NDS2.0 is using source code from TPC-DS Tool V3.2.0
