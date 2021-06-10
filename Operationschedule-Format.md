# Opendatahub OperationSchedule explained

Openingtimes

## OperationSchedule
Structure

```json
{
   "Type": "3",
   "Stop": "2021-06-10T00:00:00",
   "Start": "2021-08-01T00:00:00",
   "OperationscheduleName": {
      "de": "name",
      "it": "nome",
      "en": "name"
   },
   "OperationScheduleTime": "see next point",
}
```
- `Type`--> 
* 1 = Standard
* 2 = only day + month recurring (year not to consider)
* 3 = only month recurring (season: year and day not to consider)