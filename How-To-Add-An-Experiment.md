Adding an experiment to the webapp requires two steps:
1) Linking benchmark articles
2) Evaluating the linking results

Both steps are explained in the following.

## Linking Benchmark Articles
You can link benchmark articles in three different ways
1) You can use a linker that is included in ELEVANT
2) You can use a NIF API as is used for GERBIL
3) You can use existing linking results and transform them into ELEVANT's internally used file format

### Using an Included Linker
To link the articles of a benchmark with a linker included in ELEVANT, you can use the script `link_benchmark.py`:

    python3 link_benchmark.py <experiment_name> -l <linker_name> -b <benchmark_name>

The linking results will be written to
 `evaluation-results/<linker_name>/<adjusted_experiment_name>.<benchmark_name>.linked_articles.jsonl` where
 `<adjusted_experiment_name>` is `<experiment_name>` in lowercase and characters other than `[a-z0-9-]` replaced by
 `_`.

Properties specific to the selected linker such as confidence thresholds, model paths, API URLs etc. are read from the linker's
 config file at `configs/<linker_name>.config.json`.

Additionally, this will create a file
`evaluation-results/<linker_name>/<adjusted_experiment_name>.<benchmark_name>.metadata.jsonl` that contains metadata
 information such as an experiment description and the experiment name which will be displayed in the ELEVANT
 webapp. The description can be specified using the `-desc` argument. Per default, the description from the linker's
 config file is used. You can adjust the description and experiment name in the metadata file at any time.

For a list of linkers included in ELEVANT, see [Linkers](https://github.com/ad-freiburg/elevant/wiki/Linkers).

### Using a NIF API
If you implemented a NIF API for your linker as is needed to evaluate a linker using GERBIL, you can use that same
 NIF API to link benchmark articles with ELEVANT. To do so, use the `-api` option of the `link_benchmark.py` script:

    python3 link_benchmark.py <experiment_name> -api <api_url> -pname <linker_name> -b <benchmark_name>

Each benchmark article text will then be sent as NIF context in a separate HTTP POST request to your NIF API.
The API should return the linking results in NIF format. See the
[GERBIL documentation](https://github.com/dice-group/gerbil/wiki/How-to-create-a-NIF-based-web-service)
for more information on how to implement a NIF API.

The linking results will be written to
 `evaluation-results/<adjusted_linker_name>/<adjusted_experiment_name>.<benchmark_name>.linked_articles.jsonl` where
 `<adjusted_name>` is `<name>` in lowercase and characters other than `[a-z0-9-]` replaced by `_`.
 If the `-pname` option is omitted, `<adjusted_linker_name>` is `unknown_linker`.

### Using Existing Linking Results
If you already have linking results for a certain benchmark that you want to evaluate with ELEVANT, you can use the
 `link_benchmark.py` script to convert your linking results into the JSONL format used by us. This works if
 the text of the benchmark you linked corresponds to the text of one of the benchmarks in the `benchmarks` directory
 and if your linking results are in one of the two formats:

1) NLP Interchange Format (NIF)
2) a very simple JSONL format

The formats are explained in detail in [Linking Result Formats](https://github.com/ad-freiburg/elevant/wiki/Linking-Result-Formats).

If you don't want to use any of the supported formats you can write your own prediction reader, as explained in 
 [Writing a Custom Prediction Reader](https://github.com/ad-freiburg/elevant/wiki/Writing-a-Custom-Prediction-Reader).

The script call to convert linking results into our format is

    python3 link_benchmark.py <experiment_name> -pfile <path_to_linking_results> -pformat <nif|simple-jsonl> -pname <linker_name> -b <benchmark_name>

The converted linking results will be written to
 `evaluation-results/<adjusted_linker_name>/<adjusted_experiment_name>.<benchmark_name>.linked_articles.jsonl` where
 `<adjusted_linker_name>` and `<adjusted_experiment_name>` are lowercased versions of `<linker_name>` and
 `<experiment_name>` with characters other than `[a-z0-9-]` replaced by `_`. If the `-pname` option is omitted,
 `<adjusted_linker_name>` is `unknown_linker`.
