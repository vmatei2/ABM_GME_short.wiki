### Title: Modeling Agent Behaviors for Policy Analysis via Reinforcement Learning
Link: https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9356182
Comments:
* "we explore the use of RL policies on behavioural models for AMBs"
* Single Agent Learning vs Multi Agent Learning
* Combining RL agents with utility-function based agents


### Title: A bright future for financial agent-based models
Link: https://arxiv.org/abs/1801.08222
Comments:
* Many interesting references for the future
* Among financial ABMS - high-freq, low-freq
* In terms of using RL - ABMs main goal is being realistic and automated trading is more and more common in the market


### Title: An Agent-Based Model of the Flash Crash of May 6, 2010
Link: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2336772
Comments:
* Mentions on how in public eyes, High-Frequency Trading companies are viewed as irresponsible and short-sighted, but this has been proven inaccurate
* Existing surprisingly little academic research on the flash crash
* Basic Building Block - Model developed by Chiarella et al 2009 ( noise, fundamentalists, chartists)
* This model has:
1. Stlized Traders
2. Institutional Algorithmic Traders
3. High Frequency Traders
* Agents participate in the market randomly with probability based on latency parameter

### Title: The Impact of Heterogenous Trading rules on the limit order book and order flows
Link: https://www.sciencedirect.com/science/article/pii/S0165188908001437?casa_token=_7uCeB1sXhgAAAAA:FA6IqaScaEYb9BAaHQr5KVDnDY8Yb3aUazZVggdK-okLb6HkQWdsY9BqRti92fpgWgHNOKpd
Comments:
* Three types of agent: fundamentalist, chartist and noise trader
* In the mode all agents know the fundamental value of the asset - which is expected follow a GBM
* A general formula, however it is based on parameters g1, g2, g3 which are heterogeneously chosen to make an agent more chartist/noise/fundamentalist
* Run simulation with noise trading only, fundamentalist and noise and all 3 combined

### Title: Chapter 24: Agent-Based Computational Finance
Link: https://www.sciencedirect.com/science/article/pii/S1574002105020241casa_token=_7uCeB1sXhgAAAAA:FA6IqaScaEYb9BAaHQr5KVDnDY8Yb3aUazZVggdK-okLb6HkQWdsY9BqRti92fpgWgHNOKpd
Comments:
* Markets are particularly appealing for agent-based methods because of several factors such as:
     1. Efficiency and Rationality in the markets has still not reached a consensus
     2. Financial time series contain many curious puzzles not well understood
     3. Wealth of pricing and volume data available online that can be analysed by researchers
* Priced often calculated as a fixed proportion of excess demand



### Title: The Role of Reddit in the GameStop Short Squeeze
Link: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3873099Comments:
* Similar findings to Lucchini, 462 most influential subredditors impacted GME returns, distribution followed a "power-law"
* Got intraday GME data with TAQ API
* Sentiment from Reddit 5 minutes prior has a 4-minute lagged influence on GME returns.
* Top 5% as influential - 462 users
* December 2020 - March 2021

### Title: Trading Halt on RobinHood
* Interesting comments on the implications of the trading halt, how it unfolded and the conspiracy theory behind it


### Title: Agent-Based Modelling for Financial Markets
* Giulia Iori author - City University
* Stylized models are extremely useful for understanding how complex macro-scale phenomena emerge from micro-rules.
* Mentions earlier literature surveys in the field
* Section on challenges of Calibration and Validation for ABMs
* Application of ABM to financial market policy and macroeconomic policy is still "in its infancy"


### Title: Using Realistic Trading Strategies in an ABM stock market model

* Has bullet points for describing **System validity** **Validation** and **Sensitivity Analysis**
* Many interesting plots analysing results (could be reproduced on this model)
* Entry and exit thresholds for Fundamentalist (paper describes nicely the parameters used)


## Opinion Difussion

### Manpiutaling Opinion Diffusion in Social Networks 
* Working with undirected network
* Treating it as a binary problem 
* Find that it is computationally hard to manipulate nodes in the network

### Social Choice and Social Networks

• Influence on a social network is itself a social choice problem, since every individual uses some form of
aggregation to make his decision

### Opinion Formation in the Social Web: Agent-Based Simulations of Opinion Convergence and Divergence

* Recent research on opinion formation in the social web- particularly blogs, comments and reviews, however they reach opposite conclusions.

Many standard opinions models postulate a form of averaging of opinions towards a mean value while others assume that as a result of the interaction between two agents,
one of them changes their opinion by adopting the opinion of the other

Introduces the idea of the silent minority ==> Large part of society that has no initial formed opinion on the issue in question

### Phase Transition in Opinion Diffusion on Social Networks

Talks about "hard-interaction" model

Looks at Bayesian vs non-Bayesian approaches when modelling social interactions

Introduces Deuffant -- mentions Wiesbuch - extenesion on Deuffant using scale-free network

### Bounded confidence and social networks

Herd behvaviour described by economists --> binary opinion dynamics

Spreading of epidemics on scale-free networks - also an instance of binary state dynamics

Bounded confidence model of continuous opinion dynamics proposed by Deffuant --> agents influence each others opinion provided that the opinions in question are 
already close enough

Add nodes iteratively to the network ==> could be used for this project to replicate how the network grows at each stage, rather than initially creating the network
and then adding numbers later on ==> look into extracting data on how many users were on the subreddit at each point in what we will be modelling

They then check clustering and transitions ==> look into phase transition for this project

Conclusion: Restricting influence by a network topology does not drascitally change the behaviour of these models ==> try with random network in our project
and observe if there are any differences


### Opinion Dynamics and Bounded Confidence Models, Analysis and Simulation

#### Very Interesting Paper

Group of interacting agents may be small (example: scientists asked by UN to merge opinions) or large(example: entire society)

agent opinion at time t dependent on weights assigned to opinions of other agents

all opinions together at time t = opinion profile at time t

there is an interesting variation of the general model - the Friedkin-Johnsen Model - opinion formation under social influence

agent i adheres to his initial opinion by degree g_i and susceptible to opinions of other by (1- g_i) ==> socially influence by the other agents

Figure 3 and 11 -> 3D plots of opinions over time against average opinion --> *good idea*

Asymmetric confidence (what we have in our case, with opinions converging towards the higher value)

do the results depend on simultaneous updating? No ==> random serial updating gives extreme opinions a better chance to survive ==> however results do not depend 
cruciallyd on simultaneous updating


## GameStop

### Game starts at GameStop

Very good paper which quantitatiely investigates the characteristic of the dynamic social networks
observed on WSB during the GME event 

Network with robust scale-free property 

Topic dispersion of most influential users is larger than that of common users

Based on their findings, on top of characterising the interaction networks and participants'
behaviours, this research also provides a new and parsimonious way to analyze and predict the stock
price from unstructured social media data

Suggests that future works could include Twitter data - interesting future avenue, however worth noting
in my opinion that uesrs on Reddit will also be on Twitter and modelling the two networks would be the same


### GameStop episode - what happened and what does it mean?

  - GME and Robinhood 2021 - brief introduction on Legislative and Regulatory Action 
  - Very interesting points on market-markers, how they work and PFOF(payment for order flow and short sellers)
  - HFTs leaving the market during the Robinhood event
  - Stages in option trading settlement and why the Robinhood had to stop trading (NCSS ownership transfer)
  - Robinhood customers are uninformed - evidence backed
- Add value of options for HF class using mathematical formulas
- Calculate Expected Price based on observed volatility values


### Game On: Social Networks and Markets

- Closed form solution for prices: a market where we have 4 types of investors: naive, fanatical, rational short-term 
and rational long-term investors.
  
- Investors who keep the same view from initial period are noted as "hardheaded"
- Retail investors bet on GME both by buying stock and call options - embedded leverage - although risky,
they allow investors to greatly profit in the case they are right 
  
- An increasing stock price leads to buying from option market makers, leading to further stock price
increases, and so on (a "gamma" squeeze). In other words, buying call options is similar to a pre-programmed 
  trading strategy, where the end-investor buys more and more shares if the price rises. - as implemented in the current model
  
- Stock price rose in late January: likely played a role in the spike in January, however not a major driver
of the rise in price, suggesting the importance of the social network (as exemplified by our model)
  
### Gamestop: how online 'degenerates' took on hedge funds

- How can an online forum in which users employ aliases enforce adherence?

- "Memes" ==> Collective action ==> seemed to work rather well, until traders were 'halted'

- The halting of trading, on the basis of unprecedented market volume and volatility, clearly killed momentum 
and was a main reasons for the stock's sharp price decline in the days following the substantial upwards
  movements
  
- In a market which was traditionally known for being dominated by investors and funds with deep pockets and
algorithms, we had this players now witness the rise of a new market power ==> small investors able to
  build up momentum and holdings
  
### A note on GME, short squeezes and autodidactic herding

- Paper analysing data on how Reddit users evolved in their learning over time, becoming auto-didactic
- Claims reinforced by real-world data on google searches and youtube searches
- Small investors vs large hf mentality: 2 good references for the David vs Goliath problem point of view