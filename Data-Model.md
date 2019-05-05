Measurable data is organized in a key-value like structure, called "VaultEntry".
Depending on the "VaultEntryType" an enty may contain different values.
The table below shows the structure for the different types.

| VaultEntryType            | DataType       | HasValue | Value Reason                        | HasValueExtension | ValueExtensionType | ValueExtension Reason   |
|---------------------------|----------------|----------|-------------------------------------|-------------------|--------------------|-------------------------|
| BOLUS_NORMAL              | Event          | y        | Amount I/E                          | n                 |                    |                         |
| BOLUS_SQUARE              | Event          | y        | Amount I/E                          | y                 | Double             | Duration s              |
| BASAL_PROFILE             | Event          | y        | Amount I/E                          | n                 |                    |                         |
| BASAL_TEMP                | Event          | y        | Amount I/E                          | y                 | Double             | Duration s              |
| EXERCISE_MANUAL           | Event          | y        | Duration s                          | n                 |                    |                         |
| EXERCISE_OTHER            | Event          | y        | Duration s                          | n                 |                    |                         |
| EXERCISE_LOW              | Event          | y        | Duration s                          | n                 |                    |                         |
| EXERCISE_MID              | Event          | y        | Duration s                          | n                 |                    |                         |
| EXERCISE_HIGH             | Event          | y        | Duration s                          | n                 |                    |                         |
| GLUCOSE_CGM               | TimeSeries     | y        | Amount mmol/l                       | n                 |                    |                         |
| GLUCOSE_CGM_RAW           | TimeSeries     | y        | Amount mmol/l                       | n                 |                    |                         |
| GLUCOSE_CGM_ALERT         | Event          | y        | Amount mmol/l                       | n                 |                    |                         |
| GLUCOSE_CGM_CALIBRATION   | Event          | y        | Amount mmol/l                       | n                 |                    |                         |
| GLUCOSE_BG                | Event          | y        | Amount mmol/l                       | n                 |                    |                         |
| GLUCOSE_BG_MANUAL         | Event          | y        | Amount mmol/l                       | n                 |                    |                         |
| GLUCOSE_BOLUS_CALCULATION | Event          | y        | Amount mmol/l                       | n                 |                    |                         |
| MEAL_BOLUS_CALCULATOR     | Event          | y        | Amount g (CHO)                      | n                 |                    |                         |
| MEAL_MANUAL               | Event          | y        | Amount g (CHO)                      | n                 |                    |                         |
| CGM_SENSOR_START          | Event          | n        |                                     | n                 |                    |                         |
| CGM_SENSOR_FINISHED       | Event          | n        |                                     | n                 |                    |                         |
| CGM_CONNECTION_ERROR      | Event          | n        |                                     | n                 |                    |                         |
| CGM_CALIBRATION_ERROR     | Event          | n        |                                     | n                 |                    |                         |
| CGM_TIME_SYNC             | Event          | n        |                                     | y                 | Date               | Set Time                |
| PUMP_REWIND               | Event          | n        |                                     | n                 |                    |                         |
| PUMP_PRIME                | Event          | y        | Amount I/E                          | n                 |                    |                         |
| PUMP_FILL                 | Event          | n        |                                     | n                 |                    |                         |
| PUMP_NO_DELIVERY          | Event          | n        |                                     | n                 |                    |                         |
| PUMP_SUSPEND              | Event          | y        | Duration s                          | n                 |                    |                         |
| PUMP_AUTONOMOUS_SUSPEND   | Event          | y        | Duration s                          | n                 |                    |                         |
| PUMP_UNSUSPEND            | Event          | n        |                                     | n                 |                    |                         |
| PUMP_UNTRACKED_ERROR      | Event          | y        | error code                          | n                 |                    |                         |
| PUMP_RESERVOIR_EMPTY      | Event          | n        |                                     | n                 |                    |                         |
| PUMP_TIME_SYNC            | Event          | n        |                                     | y                 | Date               | Set Time                |
| PUMP_CGM_PREDICTION       | TimeSeries     | y        | Amount mmol/l                       | n                 |                    |                         |
| SLEEP_LIGHT               | Event          | y        | Duration s                          | n                 |                    |                         |
| SLEEP_REM                 | Event          | y        | Duration s                          | n                 |                    |                         |
| SLEEP_DEEP                | Event          | y        | Duration s                          | n                 |                    |                         |
| HEART_RATE                | TimeSeries     | y        | Amount Hz                           | n                 |                    |                         |
| HEART_RATE_VARIABILITY    | TimeSeries     | y        | Amount (We don't know the unit yet) | n                 |                    |                         |
| STRESS                    | TimeSeries     | y        | Amount (We don't know the unit yet) | n                 |                    |                         |
| WEIGHT                    | Event          | y        | Amount kg                           | n                 |                    |                         |
| KETONES_BLOOD             | Event          | y        | Amount mmol/l                       | n                 |                    |                         |
| KETONES_URINE             | Event          | y        | Amount mmol/l                       | n                 |                    |                         |
| LOC_TRANSITION            | Event          | y        | Duration s                          | n                 |                    |                         |
| LOC_WORK                  | Event          | y        | Duration s                          | n                 |                    |                         |
| LOC_FOOD                  | Event          | y        | Duration s                          | n                 |                    |                         |
| LOC_SPORTS                | Event          | y        | Duration s                          | n                 |                    |                         |
| LOC_OTHER                 | Event          | y        | Duration s                          | n                 |                    |                         |
| BLOOD_PRESSURE            | Event          | y        | Pressure Systolic mmHg              | y                 | Double             | Pressure Diastolic mmHg |
| TAG                       | Event          | n        |                                     | y                 | String             | Tag as String           |
| REFINED_VAULT_ENTRY       | Other Datatype | depends  | depends                             | depends           | depends            | depends                 |