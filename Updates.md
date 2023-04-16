## Week 28/03 - 02/04

### What happened

* Submitted initial draft of Motivation section for IPP to English department for feedback. Positive feedback saying that the motivation can be easily understood even by non-expert users and the project sounds very interesting.
* Read an interesting paper on RL tested in ABM for policymaking - Compared performance and tested in an environment which contained agents making decisions via standard models 
* Paper also tested single RL agents vs multiple RL agents

### Next Week Plan

* Have first IPP draft
* Read 5 papers on RL + ABMs
* Research papers using Black Scholes in ABM?
* Ask about modelling Hedge Funds as fundamentalists using Black Scholes

## Weeks 11/04 - 25/04

* Worked on finalising and submitted IPP
* Decided to not incorporate RL 
* Planning to simulate "fundamental value" and allow some of the hedge funds access to this information to 
account for HFs using AI in the market
* Develop a more general scenario and validate on GME data

### Next Week Plan
* Read more papers on the GME event to gather data on numbers of HFs involved
* Mostly exam prep otherwise

## Week 23/05 - 27/05

- Want to continue on the GME event as the main subject
- Retrieved wsb data
- Analysing opinion diffusion papers
- Analysing papers observing the GME event, categorising actors into more than two categories
### Future Plans
- Work on accurately modelling opinion diffusion throughout the network
- Simulate network growth as a function of the commitment



## Week 06/06 - 10/06

- Progress on social network modelling of the Reddit agents, split into Influential and Regular
- Temporal Network which updates with a function based on the percentage change in average commitment
- Added unit tests for helper methods
- Visualisations of network temporal evolution, with agents with strong commitment
- Reading literature on finacial ABMs, GME and the use of options, the role of market makers in the event


## Week 13/06 - 17/06

- Laying out market code
- Reddit Agents making decisions in the market
- Found good GME paper detailing options trading and how it can be modelled
- Supports argument of splitting agents into different classes
- Also found paper on how agents have adapted their behaviour throughout the event, learning and becoming financially literate

### Week 21/06 - 25/06

- Hedge fund implementation using Prospect Theory
- Close positions as agents start buying options
- Following the halting of trading, we have a market where agents are buying/selling
based on their perceived strategy
    - Rational long-term look at company fundamentals if they are not 
    committed enough to the cause
      - Short-term investors will employ a chartist approach
- Simulation presents market-like charactersitics, but these will need to 
be evaluated through stylized facts
  

## Wee 28/06-01/07

- Initial progress on background section

- Functional implementation of option trading

- Found paper talking about how "halting==> kills momentum" and hf closing positions and leaving redditors in the situation
where the higher price becomes just that - high, almost unjustified price

- Progress update meeting, on track as per the Gantt chart

## Week 04-08/07

- Updated work on background implementation

- Observing "Weekend effect on market data"

- Observing returns

- Simplifying demand function of agent to simply be direct function of commitment

- Trading halt behaviour through killing momentum)=
