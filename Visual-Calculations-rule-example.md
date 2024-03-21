[Visual Calculations](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-visual-calculations-overview) are very useful in many situations, however imagine that you have an enterprise Semantic Model with a "_Profit_" measure. Ideally you would want to guard against report authors duplicating this calculation as a Visual Calculation. Here is an example rule that inspects each page of a Power BI report and returns an array of visuals names that contain Visual Calculations with a name containing the text "profit" or "margin".

```
{
                    "id": "AVOID_REDEFINITION_OF_EXISTING_MEASURE",
                    "name": "Avoid redefining a measure as a visual calculation",
                    "description": "Returns an array of visual names which fail the test",
                    "logType": "warning",
                    "disabled": false,
                    "forEachPath": "$.sections[*]",
                    "forEachPathName": "$.name",
                    "forEachPathDisplayName": "$.displayName",
                    "path": "$.visualContainers[*].config",
                    "pathErrorWhenNoMatch": false,
                    "test": [
                        {
                            "map": [
                                {
                                    "filter": [
                                        {
                                            "var": "visualsConfigArray"
                                        },
                                        {
                                            "some": [
                                                {
                                                    "var": "singleVisual.prototypeQuery.Select"
                                                },
                                                {
                                                    "and": [
                                                        {
                                                            "!!": [
                                                                {
                                                                    "var": "NativeVisualCalculation"
                                                                }
                                                            ]
                                                        },
                                                        {
                                                            "strcontains": [
                                                                {
                                                                    "var": "NativeVisualCalculation.Name"
                                                                },
                                                                "(?i)(profit|margin)(?-i)"
                                                            ]
                                                        }
                                                    ]
                                                }
                                            ]
                                        }
                                    ]
                                },
                                {
                                    "var": "name"
                                }
                            ]
                        },
                        {
                            "visualsConfigArray": "."
                        },
                        []
                    ]
                }
```