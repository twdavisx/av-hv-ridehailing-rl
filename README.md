# AV–HV RL Competition (SIAS)
 
**Status:** Exploratory prototype, not under active development.
 
## Project Description
This project aimed to develop a profit-maximization framework for autonomous vehicles (AVs) competing with human-driven vehicles (HVs) in a mixed-autonomy ride-hailing market. HV behavior is modeled with a fixed, realistic rule, while the AV fleet learns a policy over pricing and vehicle dispatch using reinforcement learning. The long-term goal was to add spatial fleet repositioning and traffic-flow dynamics, and to find how AVs should reposition and set fares to maximize profit against HVs.
 
## What's Implemented
- **Road network:** Sioux Falls benchmark network (24 nodes, 76 links), loaded into NetworkX
- **Congestion:** Static BPR link travel times (α = 0.15, β = 4) from one random flow sample per link
- **Custom Gymnasium environment (`mapENV`):**
  - **Action:** fare (0–199) and which AV to dispatch, or no action
  - **Observation:** AV positions, AV busy timers, current traveller origin/destination, time of day
  - **Demand:** a traveller spawns with probability `p` each minute; episodes are 1,440 steps (one day)
  - **Traveller choice:** lowest generalized cost (price + 0.1 × wait) among AV, HV, or a fixed outside option
  - **HV competitor:** fixed fare formula (base + time + distance) with a random wait time
  - **Routing:** Dijkstra shortest paths weighted by congested travel time
- **Training:** PPO via Stable-Baselines3, with a callback that logs episode rewards
## Key Finding
The agent learned to price each ride just under the HV fare. Operating costs were negligible next to the fare, so reward was roughly equal to price, and the only real constraint was staying cheaper than the HV. To get more interesting behavior, the model needs a price-sensitive demand model and an actual HV fleet competing for the same riders.
 
## Development Log
- **Iter 0:** Static model
- **Iter 1:** Base RL model
- **Iter 2:** Fixed observation space and step logic; added a no-action option to the action space. The learned policies were degenerate: first "do nothing," then "always charge the maximum price." Both traced back to unrealistic constants and the lack of a real competitor and demand response.
- **Iter 3:** Recalibrated constants; settled the project direction.
## Known Issues
- Choosing "no action" returns early from `step()`, so simulation time doesn't advance
- `numHV` is accepted by the environment but not used
- Congestion is sampled once and doesn't change during or between episodes
## Not Yet Implemented
- HV fleet behavior model (drivers crowding high-demand areas)
- Dynamic, price-sensitive traveller model
- Hybrid discrete/continuous action space with action masking
- AV repositioning in the action space
- Dynamic traffic-flow model
- A* routing (replacing Dijkstra)
 
### Requirements
- gymnasium
- stable-baselines3
- networkx
- pandas
- numpy
- matplotlib
 
