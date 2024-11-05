**Missing data causes your download to stop**

```for in range:
try: .. downloading data
except FDSNNoDataException:
    print(f'No data available for {starttime.date()}')
```

**Our cleaned and AI ready data doesn’t work with the model in the paper**

We aren’t applying STFT. Change the raw data processing to get the array in the correct shape for the model.

**Kernel crashes when using numpy**

https://github.com/microsoft/vscode-jupyter/wiki/Kernel-crashes-when-using-numpy
