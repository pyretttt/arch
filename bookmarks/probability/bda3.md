Useful: https://sites.stat.columbia.edu/gelman/book/ and [notes](https://avehtari.github.io/BDA_course_Aalto/BDA3_notes.html#ch3)

[[BDA3.pdf#page=38&selection=111,3,131,82|Simulation of a queuing problem: a clinic has three doctors. Patients come into the clinic at random, starting at 9 a.m., according to a Poisson process with time parameter 10 minutes: that is, the time after opening at which the first patient appears follows an exponential distribution with expectation 10 minutes and then, after each patient arrives, the waiting time until the next patient is independently exponentially distributed, also with expectation 10 minutes. When a patient arrives, he or she waits until a doctor is available. The amount of time spent by each doctor with each patient is a random variable, uniformly distributed between 5 and 20 minutes. The office stops admitting new patients at 4 p.m. and closes when the last patient is through with the doctor]]

```python
from dataclasses import dataclass
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.formula.api as smf
from sklearn.linear_model import LinearRegression
from scipy.optimize import least_squares

@dataclass
class Output:
  number_of_visitors: int
  how_many_had_to_wait: int
  average_wait_time: float
  when_did_close: float

def simulate():
  acc_arriving_time = 0.0
  visitor_arrival_time = []
  while True:
    interarrival_time = np.random.exponential(scale=10.0, size=1)[0]
    if acc_arriving_time + interarrival_time < 420:
      acc_arriving_time += interarrival_time
      visitor_arrival_time.append(acc_arriving_time)
    else:
      break
  
  doctors_are_free_time = [
      [0.0, 0.0, 0.0],
  ]
  wait_times = []
  for batch_idx, _ in enumerate(visitor_arrival_time[::3]):
    idx = batch_idx * 3

    d0, d1, d2 = doctors_are_free_time[-1]
    v0 = visitor_arrival_time[idx]
    if idx + 1 < len(visitor_arrival_time):
      v1 = visitor_arrival_time[idx + 1]
    if idx + 2 < len(visitor_arrival_time):
      v2 = visitor_arrival_time[idx + 2]

    batch_wait_time = []
    diff0 = d0 - v0
    if diff0 >= 0:
      batch_wait_time.append(diff0)
    else:
      batch_wait_time.append(0.0)    

    diff1 = 0.0 if idx + 1 < len(visitor_arrival_time) else d1 - v1
    if diff1 >= 0:
      batch_wait_time.append(diff1)
    else:
      batch_wait_time.append(0.0)

    diff2 = 0.0 if idx + 2 < len(visitor_arrival_time) else d2 - v2
    if diff2 >= 0:
      batch_wait_time.append(diff2)
    else:
      batch_wait_time.append(0.0)
    wait_times.append(batch_wait_time)

    doctors_new_free_time = np.random.uniform(5, 20, size=(3,)).tolist()
    doctors_new_free_time[0] += d0 if diff0 >= 0 else v0
    doctors_new_free_time[1] += d1 if diff1 >= 0 else v1
    doctors_new_free_time[2] += d2 if diff2 >= 0 else v2
    doctors_are_free_time.append(doctors_new_free_time)

  
  remainder = len(visitor_arrival_time) % 3
  match remainder:
    case 0:
      remainder = None
    case 1:
      remainder = -2
    case 2:
      remainder = -1

  return Output(
      number_of_visitors=len(visitor_arrival_time),
      how_many_had_to_wait=np.sum(np.array(wait_times) > 0.0),
      average_wait_time=np.array(wait_times).ravel()[:remainder].mean(),
      when_did_close=max(doctors_are_free_time[-1]),
  )

simulations = [simulate() for _ in range(100)]
visitors_number = np.median(np.array([sim.number_of_visitors for sim in simulations]))
how_many_had_to_wait = np.median(np.array([sim.how_many_had_to_wait for sim in simulations]))
average_wait_time = np.median(np.array([sim.average_wait_time for sim in simulations]))
when_did_close = np.median(np.array([sim.when_did_close for sim in simulations]))

visitors_number, how_many_had_to_wait, average_wait_time, when_did_close
```

# Chapter-2
***
[[BDA3.pdf#page=41&selection=268,0,268,59|Bayes succeeded in evaluating the denominator, showing that]]
