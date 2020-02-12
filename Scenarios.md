```diff
- NOTE: this section of the Wiki is in the process of being moved to the Batch Guidance Document.
+ See Appendix 2 on scenario-appendix branch
+ https://github.com/Big-Life-Lab/PBL-Planning-Tool-Guidance/blob/scenario-appendix/Rmd/08-Appendix_2.Rmd
```

Running a scenario on a population or an individual allows you to evaluate how changing a risk factor or a combination of risk factors changes the outcome of a model. Using the scenario API we can answer questions like:

* How does the life expectancy of a population change if I decrease smoking by 10%?
* How much does an individual's mortality risk change by if they improve their diet?

## Scenario Object

A key ingredient required to run a scenario is what we call a **scenario object**. A scenario object is a JSON object that tells the engine how to run a scenario. Although there is a lot going on underneath the hood when running a scenario, the 3 main steps are outlined below:
1. Does the individual meet the inclusion criteria for the scenario? This is decided by the `targetPop` field.
2. Update the scenario variable using the method outlined in the `method` field. 
3. Check the updated variable value using the `postScenarioRange` field.

The `method` field decides how the variable(s) involved in a certain scenario are manipulated. The methods we currently offer are described below:

1. [Simple Methods](https://github.com/Big-Life-Lab/pbl-calculator-engine/wiki/Scenario-Simple-Methods): These are methods that involve simple changes to a variable. Such as changing it to a new value, updating it by a percentage or an absolute value.
2. [Categorical Methods](here): These are methods that involve changes to the prevalence of a risk factor and can be used only with categorical variables. For eg. Changing the prevalence of smoking in a population.
3. [Component Methods](https://github.com/Big-Life-Lab/pbl-calculator-engine/wiki/Scenario-Component-Methods): These are methods that involve changes to a variable based on the value of another variable. For eg. Changing the amount of vegetables a person eats based on their total fruit and vegetable consumption.

### Example: How would the life expectancy of a population change if they all started following the "Canadian Physical Activity Guidelines"?

The JSON object below implements the question described above. Don't worry if it does not make sense, we will be explaining the various fields that go into the object in other sections.

```
{
    "subject": "activity",
    "algorithms": ["MPoRTv2-PUMF"],
    "description": "Canadian Physical Activity Guidelines for Adults (18-64 years)",
    "scenarios": [
        {
            "name": "total attribution",
            "male": {
                "variables": [
                    {
                        "variableName": "PACDEE",
                        "method": "attribution",
                        "targetPop": [0, 2.1],
                        "postScenarioRange": [2.1, null]
                    }
                ]
            },
            "female": {
                "variables": [
                    {
                        "variableName": "PACDEE",
                        "method": "attribution",
                        "targetPop": [0, 2.1],
                        "postScenarioRange": [2.1, null]
                    }
                ]
            }
        }
}
```


## Next Steps
Go over [this](TODO) page that describes the general structure of a scenario object as well as the fields common from one object to another. 