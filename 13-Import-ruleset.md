## Import ruleset

The application allows generating rulesets in two ways: using the RuleKit algorithm or manually. However, to enable the use of other tools or algorithms to generate rulesets, the function of importing rulesets from .txt or .json files has been provided.

### File format .txt

Rules in a .txt file should be formatted as follows:

**IF premise THEN conclusion**

#### Premise

A premise contains one or more conditions connected by the AND operator. Each condition is defined by three elements:

* **Attribute name**: This is the direct name of the attribute from the dataset that the condition concerns. The name must exactly match the attribute name in the analyzed dataset.
* **Operator**: Specifies the type of relationship between the attribute and its value. Available operators are: < (less than), > (greater than), <= (less than or equal to), >= (greater than or equal to), = (equal to), != (not equal to).
* **Value**: attribute value. It can be numerical, categorical, or represent a range:

  * For operators <, >, <=, >=: a numerical value, given directly, with a period (.) as the decimal separator.
  * For operators = and !=: a categorical value, given in curly braces {}.
  * For the = operator: a range, which can be closed <x,y>, open (x,y), or one-sided closed/open (x,y> or <x,y). The range specifies the value range within which the attribute should be. Note: the range does not include the possibility of specifying -inf or inf; in such situations, <, >, <=, >= operators should be used.

The premise format is the same for each of the 3 types of problems: classification, regression, and survival.

#### Conclusion

Providing the conclusion of the rule is optional. The format of the conclusion varies depending on the problem.

##### Classification

Conclusion format is:

**THEN decision_attribute_name = {value}**

If the conclusion is omitted, the application will automatically generate it based on the dominant class among the examples covered by the rule

##### Regression

Conclusion format is:

**THEN decision_attribute_name = { value } [lower_bound_of_interval, upper_bound_of_interval]**

,where the lower_bound_of_interval and upper_bound_of_interval are numerical values that define the interval boundaries of the decision attribute for which the example is considered positive. If the boundaries are not provided in the conclusion, they will be set automatically, and both will be equal to the decision attribute value given in the conclusion.

If the conclusion is omitted, it will be automatically generated as the average value of the decision attribute of the examples covered by the rule.

##### Survival

In survival analysis, the conclusion specifies the estimated survival probabilities and their corresponding times. The format of the conclusion is as follows:

**THEN probabilities = [list of numerical values separated by commas], times = [list of numerical values separated by commas]**

* **probabilities**: A list of numerical values representing the estimated survival probabilities at successive time points.
* **times**: A list of numerical values corresponding to the times for which the survival probabilities are specified.

If the conclusion is not clearly specified, the estimation of survival probabilities and times will be automatically performed by the application.  

<ins>For survival problems, it is recommended not to set the conclusion.</ins>

#### Examples of prepared rules

##### Classification

![Example of prepared classification rules.](https://github.com/ruleminer/ruleminer/assets/18016634/546c77f9-2b31-4268-aa45-b38f7cfa588e)

##### Regression

![Example of prepared regression rules.](https://github.com/ruleminer/ruleminer/assets/18016634/1222ede5-24cd-4503-a5a1-2586deed2448)

##### Survival

![Example of prepared survival rules.](https://github.com/ruleminer/ruleminer/assets/18016634/b4930c2a-1668-4ca1-8615-e68ce162369b)

#### Recommendations

* Ensure that the file is correctly formatted according to the above guidelines. In case of formatting errors, the import may fail.
* Ensure that the attribute names exactly match those in the dataset.
* Select operators and values considering the type of data being analyzed.

### File format .json

A .json file can be created manually, automatically using own tool, or using the decision-rules library: [https://github.com/ruleminer/decision-rules](https://github.com/ruleminer/decision-rules). It is recommended to use the decision-rules library.  

The .json file format varies depending on the problem.

#### Classification

A .json file consists of two main sections: *meta* and *rules*.

##### *Meta* section

The meta section contains information about attributes and the distribution of the decision attribute.

```json
{
  "meta": {
    "attributes": [
      "hair",
      "feathers",
      "eggs",
      "milk",
      "airborne",
      "aquatic",
      "predator",
      "toothed",
      "backbone",
      "breathes",
      "venomous",
      "fins",
      "legs",
      "tail",
      "domestic",
      "catsize"
    ],
    "decision_attribute": "class",
    "decision_attribute_distribution": {
      "bird": 20,
      "fish": 13,
      "insect": 8,
      "mammal": 41,
      "reptile": 5,
      "amphibian": 4,
      "invertebrate": 10
    }
  }
}
```

* **attributes**: List of all attributes used in the rules.
* **decision_attribute**: The name of the decision attribute predicted by the rules.
* **decision_attribute_distribution**: The distribution of the decision attribute values in the dataset

##### *Rules* section

The rules section contains a list of decision rules. Each rule is represented as an object with a unique identifier (uuid), a textual description (string), a premise, and a conclusion.

```json
{
  "rules": [
    {
      "uuid": "540af611-835c-46f9-839d-17e39297c9ca",
      "string": "IF feathers = {True} THEN class = bird",
      "premise": {
        "type": "compound",
        "operator": "CONJUNCTION",
        "subconditions": [
          {
            "type": "elementary_nominal",
            "value": "True",
            "negated": false,
            "attributes": [
              1
            ]
          }
        ]
      },
      "conclusion": {
        "value": "bird"
      }
    },
    {
      "uuid": "c5ebf156-56f4-486e-8cbf-4ffd87730308",
      "string": "IF predator = {False} AND legs >= 5.50 THEN class = insect",
      "premise": {
        "type": "compound",
        "operator": "CONJUNCTION",
        "subconditions": [
          {
            "type": "elementary_nominal",
            "value": "False",
            "negated": false,
            "attributes": [
              6
            ]
          },
          {
            "left": 5.5,
            "type": "elementary_numerical",
            "right": null,
            "negated": false,
            "attributes": [
              12
            ],
            "left_closed": true,
            "right_closed": false
          }
        ]
      },
      "conclusion": {
        "value": "insect"
      }
    },
    {
      "uuid": "4bacb121-05b2-4acf-8ecd-42b2ed72416e",
      "string": "IF legs >= 7.00 THEN class = invertebrate",
      "premise": {
        "type": "compound",
        "operator": "CONJUNCTION",
        "subconditions": [
          {
            "left": 7,
            "type": "elementary_numerical",
            "right": null,
            "negated": false,
            "attributes": [
              12
            ],
            "left_closed": true,
            "right_closed": false
          }
        ]
      },
      "conclusion": {
        "value": "invertebrate"
      }
    }
  ]
}
```

Each rule contains the following fields:

* **uuid**: Unique identifier of the rule.
* **string**: Textual description of the rule in the IF ... THEN ... format.
* **premise**: The condition of the rule, which can be of type compound or elementary.
  * **type**: Type of condition (compound or elementary).
  * **operator**: Logical operator (CONJUNCTION for "AND", DISJUNCTION for "OR").
  * **subconditions**: List of subconditions if the condition is of type compound.
    * **type**: Type of subcondition (elementary_nominal or elementary_numerical).
    * **value**: Value compared in the nominal condition.
    * **negated**: Information on whether the condition is negated.
    * **attributes**: Indices of attributes used in the condition.
    * **left**: Left side of the comparison in the numerical condition.
    * **right**: Right side of the comparison in the numerical condition  
    * **left_closed**: Information on whether the interval on the left side is closed.
    * **right_closed**: Information on whether the interval on the right side is closed.
* **conclusion**: The conclusion of the rule.
  * **value**: The value of the decision attribute that the rule assumes when the condition is met.

With this .json file structure, the application is able to import rulesets and their metadata, enabling flexible rule management and analysis.

#### Regression

The .json file consists of two main sections: *meta* and *rules*.

##### *Meta* section

The meta section contains information about attributes and the decision attribute.

```json
{
  "meta": {
    "attributes": [
      "CRIM",
      "ZN",
      "INDUS",
      "CHAS",
      "NOX",
      "RM",
      "AGE",
      "DIS",
      "RAD",
      "TAX",
      "PTRATIO",
      "B",
      "LSTAT"
    ],
    "y_train_median": 21.2,
    "decision_attribute": "MEDV"
  }
}
```

* **attributes**: List of all attributes used in the rules.
* **y_train_median**: The median value of the decision attribute in the training set.
* **decision_attribute**: The name of the decision attribute predicted by the rules.

##### *Rules* section

The rules section contains a list of decision rules. Each rule is represented as an object with a unique identifier (uuid), a textual description (string), a premise, and a conclusion.

```json
{
  "rules": [
    {
      "uuid": "fc70c54b-02f9-4cd5-81d0-7f73d85dc367",
      "string": "IF AGE >= 16.35 AND PTRATIO < 17.50 AND RM >= 7.48 AND LSTAT < 6.25 THEN MEDV = {47.78} [44.45, 51.11]",
      "premise": {
        "type": "compound",
        "operator": "CONJUNCTION",
        "subconditions": [
          {
            "left": 16.35,
            "type": "elementary_numerical",
            "right": null,
            "negated": false,
            "attributes": [
              6
            ],
            "left_closed": true,
            "right_closed": false
          },
          {
            "left": null,
            "type": "elementary_numerical",
            "right": 17.5,
            "negated": false,
            "attributes": [
              10
            ],
            "left_closed": false,
            "right_closed": false
          },
          {
            "left": 7.4795,
            "type": "elementary_numerical",
            "right": null,
            "negated": false,
            "attributes": [
              5
            ],
            "left_closed": true,
            "right_closed": false
          },
          {
            "left": null,
            "type": "elementary_numerical",
            "right": 6.245,
            "negated": false,
            "attributes": [
              12
            ],
            "left_closed": false,
            "right_closed": false
          }
        ]
      },
      "conclusion": {
        "low": 44.449718131342365,
        "high": 51.108176605499736,
        "fixed": false,
        "value": 47.77894736842105,
        "train_covered_y_max": 50,
        "train_covered_y_min": 37.6,
        "train_covered_y_std": 3.3292292370786827,
        "train_covered_y_mean": 47.77894736842105
      }
    }
  ]
}
```

Each rule contains the following fields:

* **uuid**: Unique identifier of the rule.
* **string**: Textual description of the rule in the IF ... THEN ... format.
* **premise**: The condition of the rule, which can be of type compound or elementary.
  * **type**: Type of condition (compound or elementary).
  * **operator**: Logical operator (CONJUNCTION for "AND", DISJUNCTION for "OR").
  * **subconditions**: List of subconditions if the condition is of type compound.
    * **type**: Type of subcondition (elementary_nominal or elementary_numerical).
    * **value**: Value compared in the nominal condition.
    * **negated**: Information on whether the condition is negated.
    * **attributes**: Indices of attributes used in the condition.
    * **left**: Left side of the comparison in the numerical condition.
    * **right**: Right side of the comparison in the numerical condition
    * **left_closed**: Information on whether the interval on the left side is closed.
    * **right_closed**: Information on whether the interval on the right side is closed.
* **conclusion**: The conclusion of the rule.
  * **low**: Lower bound of the predicted value.
  * **high**: Upper bound of the predicted value.
  * **fixed**: Information on whether the value is fixed.
  * **value**: Predicted value of the decision attribute.
  * **train_covered_y_max**: Maximum value of the decision attribute in the training set.
  * **train_covered_y_min**: Minimum value of the decision attribute in the training set.
  * **train_covered_y_std**: Standard deviation of the decision attribute values in the training set.
  * **train_covered_y_mean**: Mean value of the decision attribute in the training set.

  Thanks to this .json file structure, the application can import rulesets and their metadata, allowing flexible management and analysis of rules.


#### Survival

The .json file consists of two main sections: meta and rules.

##### *Meta* section

The *meta* section contains information about attributes, the decision attribute, the default conclusion, and additional survival metadata.

```json
{
  "meta": {
    "attributes": [
      "donor_age",
      "donor_age_below_35",
      "donor_ABO",
      "donor_CMV",
      "recipient_age",
      "recipient_age_below_10",
      "recipient_age_int",
      "recipient_gender",
      "recipient_body_mass",
      "recipient_ABO",
      "recipient_rh",
      "recipient_CMV",
      "disease",
      "disease_group",
      "gender_match",
      "ABO_match",
      "CMV_status",
      "HLA_match",
      "HLA_mismatch",
      "antigen",
      "allel",
      "HLA_group_1",
      "risk_group",
      "stem_cell_source",
      "tx_post_relapse",
      "CD34_x1e6_per_kg",
      "CD3_x1e8_per_kg",
      "CD3_to_CD34_ratio",
      "ANC_recovery",
      "PLT_recovery",
      "acute_GvHD_II_III_IV",
      "acute_GvHD_III_IV",
      "time_to_acute_GvHD_III_IV",
      "extensive_chronic_GvHD",
      "relapse",
      "survival_time"
    ],
    "decision_attribute": "survival_status",
    "default_conclusion": {
      "times": [
        6,
        10,
        ... ,
        3288,
        3364
      ],
      "events_count": [
        1,
        1,
        ... ,
        0,
        0
      ],
      "at_risk_count": [
        187,
        186,
        ...,
        2,
        1
      ],
      "probabilities": [
        0.9946524064171123,
        0.9893048128342246,
        ... ,
        0.5334702712104012,
        0.5334702712104012
      ],
      "censored_count": [
        0,
        0,
        ... ,
        1,
        1
      ]
    },
    "survival_time_attribute": "survival_time"
  }
}
```

* **attributes**: List of all attributes used in the rules.

* **decision_attribute**: The name of the decision attribute predicted by the rules.

* **default_conclusion**: Default conclusion containing detailed survival data

    * **times**: List of survival times.

    * **events_count**: Number of events at a given time.

    * **at_risk_count**: Number of individuals at risk at a given time.

    * **probabilities**: Probability of survival at a given time.

    * **censored_count**: Number of censored individuals at a given  

* **survival_time_attribute*: The name of the attribute describing survival time.

##### *Rules* section

The rules section contains a list of decision rules. Each rule is represented as an object with a unique identifier (uuid), a textual description (string), a premise, and a conclusion.

```json
{
  "rules": [
    {
      "uuid": "0a6f2715-1e5c-428f-a5ee-10fc4d2a0e4b",
      "string": "IF HLA_mismatch = {matched} AND gender_match = {other} AND recipient_rh = {plus} AND recipient_age >= 3.30 AND donor_age < 42.14 AND donor_age >= 33.34 THEN survival_status = {261.0}",
      "premise": {
        "type": "compound",
        "operator": "CONJUNCTION",
        "subconditions": [
          {
            "type": "elementary_nominal",
            "value": "matched",
            "negated": false,
            "attributes": [
              18
            ]
          },
          {
            "type": "elementary_nominal",
            "value": "other",
            "negated": false,
            "attributes": [
              14
            ]
          },
          {
            "type": "elementary_nominal",
            "value": "plus",
            "negated": false,
            "attributes": [
              10
            ]
          },
          {
            "left": 3.3,
            "type": "elementary_numerical",
            "right": null,
            "negated": false,
            "attributes": [
              4
            ],
            "left_closed": true,
            "right_closed": false
          },
          {
            "left": null,
            "type": "elementary_numerical",
            "right": 42.141096,
            "negated": false,
            "attributes": [
              0
            ],
            "left_closed": false,
            "right_closed": false
          },
          {
            "left": 33.3356165,
            "type": "elementary_numerical",
            "right": null,
            "negated": false,
            "attributes": [
              0
            ],
            "left_closed": true,
            "right_closed": false
          }
        ]
      },
      "conclusion": {
        "value": 261,
        "median_survival_time_ci_lower": 66,
        "median_survival_time_ci_upper": 996
      }
    }
  ]
}
```

Each rule contains the following fields:

* **uuid**: Unique identifier of the rule.
* **string**: Textual description of the rule in the IF ... THEN ... format.
* **premise**: The condition of the rule, which can be of type compound or elementary.
  * **type**: Type of condition (compound or elementary).
  * **operator**: Logical operator (CONJUNCTION for "AND", DISJUNCTION for "OR").
  * **subconditions**: List of subconditions if the condition is of type compound.
    * **type**: Type of subcondition (elementary_nominal or elementary_numerical).
    * **value**: Value compared in the nominal condition.
    * **left**: Left side of the comparison in the numerical condition.
    * **right**: Right side of the comparison in the numerical condition (can be null).
    * **negated**: Information on whether the condition is negated.
    * **attributes**: Indices of attributes used in the condition.
    * **left_closed**: Information on whether the interval on the left side is closed.
    * **right_closed**: Information on whether the interval on the right side is closed.
* **conclusion**: The conclusion of the rule.
  * **value**: Predicted value of the decision attribute.
  * **median_survival_time_ci_lower**: Lower confidence interval for survival time.
  * **median_survival_time_ci_upper**: Upper confidence interval for survival time.

Thanks to this .json file structure, the application can import rulesets and their metadata, allowing flexible management and analysis of rules.

#### Recommendations

* Ensure that the file is correctly formatted according to the above guidelines. In case of formatting errors, the import may fail.
* Ensure that the attribute names exactly match those in the dataset.
* Select operators and values considering the type of data being analyzed.
* Unique rule identifiers must be truly unique to prevent conflicts during import.

### Import in the application

To import a ruleset in the application, right-click on the dataset in the project tree and select the "Import a ruleset" option.

![Import a ruleset option.](https://github.com/ruleminer/ruleminer/assets/18016634/2cab2176-3d78-408b-b2ae-4c31fe4d46ec)

A modal window will open.

![Import a ruleset window.](https://github.com/ruleminer/ruleminer/assets/18016634/c70f1b82-f4d7-47ff-8f11-8e98bbd999f8)

In this window, provide the name of the filtered ruleset, optionally a description, and select a measure to resolve conflicts during prediction. Then, the user can drag and drop or click to choose the file containing the ruleset they want to import.

After filling in all the information and selecting the file, it will be possible to click the "Import" button. After clicking the button, the ruleset import task will start, which can be tracked in the Processes view described in the chapter [17 Process tracking](17-Process-tracking).
