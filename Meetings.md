## 22nd March
Discussion: 
* Updates from the previous meeting


Plans until next meeting:
* Look into RL course on Youtube from UCL - need to consider that ABMs and RL do not generally mix well because RL does not replicate human irrational behaviour
* Set up github repo
* Set up Overleaf report 

Link to 2021 conference:
https://centridiricerca.unicatt.it/complexity-the-complexity-lab-in-economics-cle-wehia-2017

Ideas: 
* After looking more into RL, reach out to course organiser to understand if it is feasible to use it + differences between RL/ABMs


## 12th April
Discussion: 
* Updates from the previous meeting


Plans until next meeting:
* Prepare presentation
* Finalise IPP


Ideas: 
* Although there are a few previous examples of RL and ABM, thinking about it the specific context of GME does not really make sense for hedge funds to use RL
* AI is mostly used in high frequency trading and GME was a case of hedge funds fundamentally believing the company will be failing in the future, so the decision was not based on quick decision-making from AI models
* Still interesting to implement if possible, but need to make sure it fits the problem, not force RL 

## 21 April

Discussed about using Reinforcement Learning and project plans

* RL does not seem like a good approach as it is generally used in high-frequency stuff and GME was not a case of that,
hedge funds made the decision basing on fundamental
  
* Interesting to still model some HF agents  as using AI 
* Those using AI could have knowledge about the "fundamental" value of the stock 
* Thos without AI use mathematical equations
* Real Value will still deivate from fundamental as it's based on demand, which will be irrational as Reddit traders act mostly based on sentiment
* Use GME event as validation for the ABM - which would represent a simulation of a social media driven short squeeze
* Answer the question "What is the level of knowledge HFs actually have in the case of a short squeeze?"


## 20th July

- Current progress
- Model development going well
- Further work on the model could over-complicate it, plan for now is to focus on writing
- In terms of model validation, extract stylized facts of GME price data over the analysed period
- This would help justify why we need a specific short-squeeze model, rather than just any model
- Next 2 weeks, focus on continuing work in terms of validating model - write sensitivity analysis code
- Focus on dissertation writing, refine current contents - use same approach in terms of presenting model design as cw, but expand further


### Meeting Giulio Cimini - feedback 

- Paper looks good
- We have issue with validation - in the current paper, the result is reached all the time
    - However, it would be good to inspect under which circumstances this does not happen - the massive squeeze does not get triggered?
      
- Add more validation to the model - vary the number of influencers in the model, maybe check the speed of convergence?
- Instead of the updated Deffuant model used, try the original Deffuant model, and explore the impact that has on the result
     - Are there situations when the squeeze does not get triggered? If so, under which circumstances?