During the alignment, we have added three concepts, `asset`, `vulnerability`, and `threat agent`.The below image shows the added concepts in to the ADTree, after obtaining the A-ADTree. In this part, we measure the risk using the added concepts.

![Added customers](https://cloud.githubusercontent.com/assets/4312244/26714723/80a0e6e2-477b-11e7-98be-2f244615832f.jpg)

## What is the rational behavior of threat agent?

In [Rational Choice of Security Measures Via Multi-parameter Attack Trees](https://link.springer.com/chapter/10.1007/11962977_19) authors suggested the rational financial reasoning for the attackers as following:
1) The attacker attacks the system only if the value of the attack overweight the costs of it.
2) The attacker always chooses the optimal way to attack.
Based on these two rules, we can decide an information system target is safe only if the attacker does not achieve benefit from attacking the system.

We evaluate the financial outcome of an attack using the below formula:

`Outcome=p*(Gains) –Cost`

For every attack, there is a _**probability**_ `p` to success, and if the attack is successful, then the threat agent obtains **_Gain_**. Here we know that the Gain is maximum equal to the value of the targeted asset.But, the threat agent must pay some costs in order to perform such attack. In case the outcome is positive, it means that the system is not safe, and if it is negative, it means that  **_economically_** there is no benefit on an attack.

## How do we evaluate the profile of a threat agent?

The profile of a threat agent has four dimensions which have the below qualitative, and quantitative values.

 ### Motivations   
Explains why the threat agent is performing this attack.
                                                                           
| Values for Motivation  | Curiosity  | personal fame | Personal gain | Revenge | National interest | Ideology |
| ---------------------- | ---------- | ------------- |-------------- | ------- |------------------ |--------- |
| Score                  | 1          | 3             |   5           | 7       |  9                |  11      |

 ### Capabilities
Explains the level of skills of threat agent in working with technologies, that may use in the attack

| Values for Capabilities  | Beginner   | Undergraduate | Master        | Specialist |
| ------------------------ | ---------- | ------------- |-------------- | -------    |
| Score                    | 1          | 4             |   7           | 10         |

 ### Opportunities (Number of trial tries)
Explains, how many times can the threat agent performs the attack

| Values for Opportunities   | Zero       | One           | Finite        | Infinite   |
| -------------------------  | ---------- | ------------- |-------------- | -------    |
| Score                      | 0          | 1             |   4           | 10         |

 ### Means
Explains the tools and means which the threat agent has to perform this attack

| Values for Means  | Computer means | People as asset | Process as assets | Intangible assets| Stepstone assets | 
| ----------------  | ---------- | ------------- |------------------------ |------------------ |---------------- |
| Score             | 5          | 5             |   5           | 5       |  5                |  5             |

Up to now, we have defined the attributes of a threat agent. Also, we have defined how can we evaluate each of these attributes. Now, to consider a general score for the threat agent, we can use the below formulas:

`Threat agent score= (Capability score+ Means Score+ Motivation score )*opportunity score/4`

`Threat agent coefficient =  𝑻𝒉𝒓𝒆𝒂𝒕 𝑨𝒈𝒆𝒏𝒕 𝑺𝒄𝒐𝒓𝒆/𝟏𝟏𝟓`

**Example:** Assume for a certain attack the threat agent profile is estimated with:

( Means:25, Motives:9,Capabilities:6,Opportunities:4). 
Therefore, we have the following metrics:

`Threat Agent Score` =(6+25+9)*4/4=40
`Threat Agent coefficient` = 40/115=0.34

# How do we evaluate the probability of the risk?

The [OCTAVE](http://www.informit.com/articles/article.aspx?p=28469&seqNum=6) is a method to evaluate the likelihood of a risk qualitatively.

 ### Qualitative OCTAVE
considers the **number of times that an attack may happen** during the last five years

| Qualitative Value  | Defenition                                 | Quantitative Value | 
| -------------------| ------------------------------------------ |------------------- |
| Very High          | More than 16 times in last 5 years         | 90%                |
| High               | 6 - 15 times in last 5 years               | 70%                |
| Medium             | Five times in last 5 years                 | 50%                |
| Low                | Three or four times in the last 5 years    | 20%                |
| Very Low           | Zero, one or two times in the last 5 years | 10%                |

We define a historical data to count these number of attacks, and based on the 

![Historical data structure](https://cloud.githubusercontent.com/assets/4312244/26718357/6ae11e86-4789-11e7-8438-b14273c49f42.png)

The OCTAVE evaluates the likelihood of the risk subjectively, therefore in order to make the prediction more precise, we used the conditional probability to evaluate the risk:![](https://cloud.githubusercontent.com/assets/4312244/26718800/d3356eb4-478a-11e7-803b-ca07cf93920e.jpg)

### How does the profile of threat agent affects the likelihood of the risk?

We use the coefficient of a threat agent to scale the likelihood of the risk based on threat agent, by multiplication of it into the obtained conditional probabilities.
