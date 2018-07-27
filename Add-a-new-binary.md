You may want to benchmark your own binary on already supported frameworks. It is more involved than just varying the compilation flags for existing binaries (check [Add a new variant of an existing binary](https://github.com/facebook/FAI-PEP/wiki/Add-a-new-variant-of-an-existing-binary)). However, it can be less involved than adding a completely new framework (check [Add a new framework](https://github.com/facebook/FAI-PEP/wiki/Add-a-new-framework)), where you need to modify the benchmark harness.

To add a new binary, you need to specify how to build your binary. You can follow the instructions in [Add a new variant of an existing binary](https://github.com/facebook/FAI-PEP/wiki/Add-a-new-variant-of-an-existing-binary) to create your custom script. 

You also need to write a json file. One key thing is the json file is the field `arguments`. You need to put all your command line arguments to it. 

Additionally, the output format of your binary need to be the same as the output format of the main binary the harness use for the framework. Here are the descriptions of the output format of several frameworks.

## Caffe2
The output of the binary composes of multiple lines. Each line must have keyword `Caffe2Observer ` (note the space after the text). The content after the keyword is a valid json string. Each line outputs one metric value. If the same metric data is collected multiple times, the value is reported multiple times. The format of the json string is as follows:

Option 1:
```
{"type": <type>, "value": <value>, "metric": <metric>, "unit": <unit>}
```
Option 2:
```
{"type": <type>, "info_string": <info_string>, "metric": <metric>, "unit": <unit>}
```

The meaning of each field is as follows:
* type: a unique identifier. It must be NET to indicate the metric is for an entire model. It can also be an operator name. It can be other meaningful identifier for your purpose. Entries with the same type refer to the same entity.
* metric: a string to indicate the metric. Usually type and metric uniquely identifies the entry in one benchmark run.
* value: a float number indicating the collected metric in one benchmark iteration.
* unit: a string indicating the unit of the metric.
* info_string (optional): a string that provides more information on the metric or model. In different iterations of one benchmark run, its content must be identical.

The binary may run multiple times and collect the same data each time. The number of iterations is specified in the field `iter` in the json file. The harness relies on the number of times the combined field `type` of value `NET` and the field `value` to determine whether the pre-determined number of iterations are satisfied. Thus it is important to use `NET` for the model level metric.