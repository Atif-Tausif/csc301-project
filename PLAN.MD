# CPU temperature project plan

**Group 6:** Atif Tausif, Syed Ferdows, and Joel Mendez  
**Research question:** How does the time between two simulated CPU temperature readings affect the accuracy of the estimated heating rate at 10 seconds, first with exact readings and then with noisy readings?

## Steps

1. Agree on the experiment. Confirm the project question, divide the work, and set dates for each task and review.

2. Set up Colab. Import NumPy and Matplotlib, then define a simulated CPU temperature that rises quickly at first and gradually levels off.

3. Find the reference rate. Work out by hand how fast the simulated CPU is heating at 10 seconds. Use that rate to check every estimate.

4. Work through one example. Use the readings at 9 and 10 seconds to estimate the heating rate by hand. Add a small, known error to each reading and show how the estimate changes.

5. Test with clean readings. Estimate the heating rate at 10 seconds using readings taken 0.1, 0.25, 0.5, 1, and 2 seconds earlier. Record how far each estimate is from the reference rate.

6. Repeat with noisy readings. Add independent random errors of the same typical size to the readings and run 1,000 trials per interval. Record the root mean squared error for each interval, then repeat with 10,000 trials and a different recorded random seed.

7. Plot and explain the results. Make one figure showing the temperature curve and sampled readings, and another showing how error changes with the interval. Explain whether 0.1-second or 1-second spacing was more accurate in each experiment and whether the larger run supports that conclusion.

8/ Review and submit. Check the code against the hand example and another check the conclusion against the figures. Record contributions, corrections, and sources in the executed Colab notebook, then export the slides as a PDF and rehearse the group presentation.

## Execution record

For each entry, record the date, contributor, actual output, reviewer, check performed, result, and any correction or change to the plan. Include the rerun result when a correction changes an output.
