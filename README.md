# telescope-analysis

Greynet and darknet data analysis and comparison.

## Notebooks

| Notebook | Runs on | What it does |
|---|---|---|
| [`greynet_data_access.ipynb`](greynet_data_access.ipynb) | SDSC Expanse (plain Jupyter session) | Connects to the greynet S3 containers (`sdscgreynetlist`, `telescope-sdscnt-pcap-live`) using the key in `/expanse/lustre/projects/sdp178/kmok/.ucsdnts3greynet.env`, lists their contents, byte-sniffs sample objects, and confirms whether the data is in FlowTuple (Avro) format. |
| [`greynet_pcap_to_flowtuple.ipynb`](greynet_pcap_to_flowtuple.ipynb) | SDSC Expanse (batch job with many cores; see the notebook's "How to run it") | Converts the whole greynet pcap archive in `telescope-sdscnt-pcap-live` (several years; one 15-minute pcap of about 100 KB each) into per-destination FlowTuple records, one Parquet file per day on Lustre scratch. Conversion runs in parallel across cores and is resumable: days already converted are skipped. It then analyses the records with PySpark (local mode, same pattern as `nids-ucsdnt-expanse`): monthly and daily trends, unique source/destination addresses, protocol mix, TCP/UDP ports, TCP flags, ICMP types, top sources, TTLs and packet sizes. Each source address is labelled with its country (MaxMind GeoLite2 City, the copy `nids-telescope-traffic` uses, fetched from the NRP S3 gateway) and its origin AS (longest-prefix match against the RouteViews RIB of the month the traffic arrived, found through OSDF); the database, one prefix table per month and the labels are cached next to the Parquet output. |

The notebooks are read-only against the object store and print no credential values.
Companion context: the darknet-side modules
[`nids-telescope-traffic`](https://github.com/CAIDA/nids-telescope-traffic) and
[`nids-ucsdnt-expanse`](https://github.com/CAIDA/nids-ucsdnt-expanse).
