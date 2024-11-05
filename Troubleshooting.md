Post your bugs and fixes here:

**Missing data causes your download to stop**

```for in range:
try: .. downloading data
except FDSNNoDataException:
    print(f'No data available for {starttime.date()}')
```