# Time, Speed, Distance and Trains

> Read this like a class: sketch the journey, label what is known, and keep the units beside every number.

## 0. Start here: every journey has three parts

Picture a person travelling from home to a station. The same journey can be described by how far they go, how fast they travel, and how long it takes. This chapter asks you to connect those three quantities, compare journeys, work out meeting or catching times, or follow movement around a track.

Begin with the question’s story: is the distance fixed, is the time fixed, or are two travellers moving relative to one another? For example, covering the same distance faster must take less time. A quick sense check is to ask whether your answer respects that direction, and whether kilometres, metres, hours, and seconds have been made consistent.

## 1. Choose the question type

Questions on this topic fall into a few fixed types. Spot the type, then use that model.

| Type of question | Walkthrough |
|---|---|
| Unit conversion and basic formula | 1 |
| Average speed (equal distances or unequal segments) | 2 |
| Constant distance and speed-time inverse ratio | 3 |
| Constant time and speed-distance direct ratio | 4 |
| Late and early arrival times | 5 |
| Stoppages and rest time per hour | 6 |
| Relative speed and meeting time | 7 |
| Speed ratio after meeting | 8 |
| Two-part journey with mixed transport modes | 9 |
| Circular tracks and race loops | 10 |
| Linear races, head starts, and dead heats | 11 |
| Escalators and moving walkways | 12 |

## 2. Translate the wording

| Data you will see | What it means |
|---|---|
| "Speed in km/h" to "m/s" | Multiply by $\dfrac{5}{18}$ |
| "Speed in m/s" to "km/h" | Multiply by $\dfrac{18}{5}$ |
| "Travels at $\frac{3}{4}$ of usual speed" | Speed ratio is $3:4$, so time ratio is $4:3$ |
| "10 min late at speed $S_1$, 5 min early at $S_2$" | Time difference $\Delta T = 10 - (-5) = 15\text{ min}$ |
| "Excluding stoppages $S_1$, including stoppages $S_2$" | $\text{Rest time per hour} = \dfrac{S_1 - S_2}{S_1} \times 60\text{ min}$ |
| "After crossing each other, they reach destinations in $T_1, T_2$" | $\dfrac{S_1}{S_2} = \sqrt{\dfrac{T_2}{T_1}}$ |
| "A gives B a start of $x$ meters" | In a race of $D$, A runs $D$ while B runs $D - x$ |

## 3. The core idea

- $\text{Distance} = \text{Speed} \times \text{Time}$, $\text{Speed} = \dfrac{\text{Distance}}{\text{Time}}$, $\text{Time} = \dfrac{\text{Distance}}{\text{Speed}}$.
- **Average Speed** $= \dfrac{\text{Total Distance}}{\text{Total Time}}$. For two equal distances: $S_{\text{avg}} = \dfrac{2xy}{x+y}$.
- **Proportionality:** when Distance is constant, $S \propto \dfrac{1}{T}$; when Time is constant, $D \propto S$.
- **Late/Early shortcut:** $D = \dfrac{S_1 \times S_2}{|S_1 - S_2|} \times \Delta T$.

## 4. Question-type walkthroughs

### Question type 1. Unit conversion and basic formula

**Idea:** $1\text{ km/h} = \dfrac{5}{18}\text{ m/s}$ and $1\text{ m/s} = \dfrac{18}{5}\text{ km/h}$.

**Example 1:** Convert $72\text{ km/h}$ to $\text{m/s}$.
- $72 \times \dfrac{5}{18} = 4 \times 5$ = **20 m/s**.

**Example 2:** Convert $25\text{ m/s}$ to $\text{km/h}$.
- $25 \times \dfrac{18}{5} = 5 \times 18$ = **90 km/h**.

### Question type 2. Average speed

**Idea:** $\text{Average Speed} = \dfrac{\text{Total Distance}}{\text{Total Time}}$. For equal segments, use harmonic mean.

**Example 1 (two equal distances):** A motorist travels to a town at $60\text{ km/h}$ and returns at $40\text{ km/h}$. Average speed?
- $S_{\text{avg}} = \dfrac{2 \times 60 \times 40}{60 + 40} = \dfrac{4800}{100}$ = **48 km/h**.

**Example 2 (three equal distances):** A car covers 3 equal consecutive distances at $10\text{ km/h}$, $20\text{ km/h}$, and $30\text{ km/h}$.
- LCM of speeds $= 60\text{ km}$. Time taken $= \dfrac{60}{10} + \dfrac{60}{20} + \dfrac{60}{30} = 6 + 3 + 2 = 11\text{ hrs}$.
- $S_{\text{avg}} = \dfrac{3 \times 60}{11}$ = **$16\frac{4}{11}$ km/h** ($\dfrac{180}{11}\text{ km/h}$).

### Question type 3. Constant distance and speed-time inverse ratio

**Idea:** when distance is fixed, $\dfrac{S_1}{S_2} = \dfrac{T_2}{T_1}$.

**Example:** Walking at $\dfrac{3}{4}$ of his usual speed, a man reaches his office 20 minutes late. Find his usual time.
- Speed ratio (New : Usual) $= 3 : 4 \implies$ Time ratio $= 4 : 3$.
- Difference in time $= 4 - 3 = 1\text{ unit} = 20\text{ minutes}$.
- Usual time $= 3 \times 20$ = **60 min** (1 hour).

### Question type 4. Constant time and speed-distance direct ratio

**Idea:** when travel time is fixed, $\dfrac{D_1}{D_2} = \dfrac{S_1}{S_2}$.

**Example:** A person walks at $14\text{ km/h}$ instead of $10\text{ km/h}$ and covers $20\text{ km}$ more in the same time. Find the actual distance walked at $10\text{ km/h}$.
- Difference in speed $= 14 - 10 = 4\text{ km/h}$.
- Time taken $= \dfrac{20\text{ km}}{4\text{ km/h}} = 5\text{ hours}$.
- Actual distance $= 10 \times 5$ = **50 km**.

### Question type 5. Late and early arrival times

**Idea:** $D = \dfrac{S_1 \times S_2}{|S_1 - S_2|} \times \Delta T$, where $\Delta T$ is total time difference in hours.

**Example:** If a boy walks at $4\text{ km/h}$, he reaches school 10 min late. If he walks at $5\text{ km/h}$, he arrives 5 min early. Distance to school?
- $\Delta T = 10\text{ min late} - (-5\text{ min early}) = 15\text{ min} = \dfrac{15}{60}\text{ hr} = \dfrac{1}{4}\text{ hr}$.
- $D = \dfrac{4 \times 5}{5 - 4} \times \dfrac{1}{4} = 20 \times \dfrac{1}{4}$ = **5 km**.

### Question type 6. Stoppages and rest time per hour

**Idea:** $\text{Stoppage time per hour} = \dfrac{S_{\text{without stop}} - S_{\text{with stop}}}{S_{\text{without stop}}} \times 60\text{ min}$.

**Example:** Excluding stoppages, the speed of a bus is $54\text{ km/h}$ and including stoppages it is $45\text{ km/h}$. For how many minutes does the bus stop per hour?
- $\text{Stoppage time} = \dfrac{54 - 45}{54} \times 60 = \dfrac{9}{54} \times 60 = \dfrac{1}{6} \times 60$ = **10 min/hr**.

### Question type 7. Relative speed and meeting time

**Idea:** Opposite directions $\implies S_{\text{rel}} = S_1 + S_2$; Same direction $\implies S_{\text{rel}} = |S_1 - S_2|$.

**Example:** Two towns A and B are $300\text{ km}$ apart. Car 1 leaves A at $60\text{ km/h}$ and Car 2 leaves B at $40\text{ km/h}$ simultaneously towards each other. When and where do they meet?
- Time to meet $= \dfrac{300}{60 + 40} = \dfrac{300}{100}$ = **3 hours**.
- Distance from A $= 3 \times 60$ = **180 km**.

### Question type 8. Speed ratio after meeting

**Idea:** $\dfrac{S_1}{S_2} = \sqrt{\dfrac{T_2}{T_1}}$.

**Example:** A and B start towards each other. After passing each other, A takes 4 hours to reach B's start and B takes 9 hours to reach A's start. If A travels at $45\text{ km/h}$, find B's speed.
- $\dfrac{S_A}{S_B} = \sqrt{\dfrac{9}{4}} = \dfrac{3}{2}$.
- $S_B = 45 \times \dfrac{2}{3}$ = **30 km/h**.

### Question type 9. Two-part journey with mixed transport modes

**Idea:** Total time equation: $\dfrac{D_1}{S_1} + \dfrac{D_{\text{total}} - D_1}{S_2} = T_{\text{total}}$.

**Example:** A man travels $61\text{ km}$ in 9 hours, partly on foot at $4\text{ km/h}$ and partly on bicycle at $9\text{ km/h}$. Distance travelled on foot?
- Let time on foot be $t$ hours: $4t + 9(9 - t) = 61 \implies 81 - 5t = 61 \implies 5t = 20 \implies t = 4\text{ hours}$.
- Distance on foot $= 4 \times 4$ = **16 km**.

### Question type 10. Circular tracks and race loops

**Idea:** First meeting time $= \dfrac{\text{Circumference}}{S_{\text{rel}}}$. Meeting at starting point $= \text{LCM}(T_1, T_2, \dots)$.

**Example:** On a circular track of $400\text{ m}$, A runs at $5\text{ m/s}$ and B runs at $3\text{ m/s}$ in the same direction. When do they first meet?
- Relative speed $= 5 - 3 = 2\text{ m/s}$.
- First meeting time $= \dfrac{400}{2}$ = **200 seconds** (3 min 20 s).

### Question type 11. Linear races, head starts, and dead heats

**Idea:** If A beats B by $x$ meters or $t$ seconds, then B covers $x$ meters in $t$ seconds ($\text{Speed of B} = \dfrac{x}{t}$).

**Example:** In a $1000\text{ m}$ race, A beats B by $100\text{ m}$ or 10 seconds. Find A's time to run the race.
- B's speed $= \dfrac{100\text{ m}}{10\text{ s}} = 10\text{ m/s}$.
- Time taken by B for $1000\text{ m} = \dfrac{1000}{10} = 100\text{ seconds}$.
- Time taken by A $= 100 - 10$ = **90 seconds**.

### Question type 12. Escalators and moving walkways

**Idea:** Total visible steps $N = T \times (v_{\text{person}} \pm v_{\text{escalator}})$.

**Example:** A person walking up a moving escalator takes 30 steps in 30 seconds. Another person walking up faster takes 40 steps in 20 seconds. Find the total visible steps when stationary.
- Let escalator speed be $e$ steps/s. Person 1 speed $= 1\text{ step/s}$, Person 2 speed $= 2\text{ steps/s}$.
- $N = 30(1 + e) = 20(2 + e) \implies 30 + 30e = 40 + 20e \implies 10e = 10 \implies e = 1\text{ step/s}$.
- $N = 30(1 + 1)$ = **60 steps**.

## 5. Before you practise

**Your turn:** A car travels 120 km at 60 km/h, then another 120 km at 40 km/h. What is its average speed for the whole trip?

**Think it through:** The first leg takes 2 hours and the second takes 3 hours. Total distance is 240 km and total time is 5 hours, so average speed is $240\div5=\mathbf{48\ km/h}$. It is not the simple mean of the two speeds because the slower leg takes longer.

### Quick revision

- Write $\text{distance}=\text{speed}\times\text{time}$ and check units before substituting.
- Average speed always means total distance divided by total time.
- For relative motion, add speeds when moving toward each other and subtract when moving in the same direction.
- For journeys in stages, calculate each stage’s time separately.

### Common mistakes

1. Taking the arithmetic mean of speeds for unequal travel times or equal distances.
2. Adding speeds for travellers going in the same direction.
3. Comparing speeds in km/h with distances in metres without converting.
4. Forgetting that “late” and “early” are on opposite sides of the scheduled time.
5. Using circumference only once when solving multiple-lap track questions.

## 6. Practice

1. Convert a speed of $108\text{ km/h}$ into meters per second.
2. A car covers $540\text{ km}$ in 6 hours. Find its speed in meters per second.
3. A person travels from station X to Y at $30\text{ km/h}$ and returns at $20\text{ km/h}$. Find the average speed for the whole journey.
4. A car covers four successive $3\text{ km}$ stretches at speeds of $10, 20, 30,$ and $60\text{ km/h}$ respectively. Find its average speed.
5. A man travels $\dfrac{1}{3}$ of his journey at $25\text{ km/h}$, $\dfrac{1}{4}$ of the journey at $30\text{ km/h}$, and the rest at $50\text{ km/h}$. Find the average speed for the entire journey.
6. Walking at $\dfrac{6}{7}$ of his usual speed, a man is 12 minutes late for his train. Find his usual time to reach the station.
7. Walking at $\dfrac{5}{4}$ of his usual speed, a student reaches school 15 minutes early. What is his usual time?
8. A car increases its speed by 25%. By what percentage does its travel time decrease for the same distance?
9. A man walks at $12\text{ km/h}$ instead of $8\text{ km/h}$ and walks $16\text{ km}$ more in the same time. Find the actual distance covered at $8\text{ km/h}$.
10. Two persons start walking towards each other from a distance of $72\text{ km}$ at speeds of $4\text{ km/h}$ and $5\text{ km/h}$. How far does the faster person walk before they meet?
11. If a student walks at $5\text{ km/h}$, he is 10 minutes late. If he walks at $6\text{ km/h}$, he is 15 minutes early. Find the distance to his school.
12. A train running at $40\text{ km/h}$ reaches its destination 11 minutes late. At $50\text{ km/h}$, it is only 5 minutes late. Find the distance of the journey.
13. Starting from home at $3\text{ km/h}$, a student reaches school 5 minutes late. Next day at $4\text{ km/h}$, he reaches 5 minutes early. Find the exact scheduled time to reach school.
14. Excluding stoppages, the speed of a bus is $60\text{ km/h}$ and including stoppages it is $48\text{ km/h}$. For how many minutes per hour does the bus stop?
15. Excluding stoppages, the speed of a train is $80\text{ km/h}$ and including stoppages it is $64\text{ km/h}$. Find the stoppage time per hour in minutes.
16. Two towns P and Q are $240\text{ km}$ apart. Two cars start simultaneously from P and Q towards each other at speeds of $45\text{ km/h}$ and $35\text{ km/h}$. How long will they take to meet?
17. A thief steals a car at 1:30 PM and drives at $40\text{ km/h}$. The theft is discovered at 2:00 PM and the owner chases in another car at $50\text{ km/h}$. At what time will the owner catch the thief?
18. A policeman spots a thief from a distance of $200\text{ m}$. The thief starts running at $10\text{ km/h}$ and the policeman chases at $11\text{ km/h}$. What distance does the thief cover before being caught?
19. Two persons A and B start towards each other from X and Y. After meeting, A takes 16 hours to reach Y and B takes 25 hours to reach X. Find the ratio of speeds of A to B.
20. A and B start at the same time towards each other. After crossing, A reaches destination in 4 hours and B in 9 hours. If A's speed is $36\text{ km/h}$, find B's speed.
21. A person covers $80\text{ km}$ in 8 hours, partly on foot at $8\text{ km/h}$ and partly on bicycle at $16\text{ km/h}$. Find the distance covered on foot.
22. A man travelled a distance of $60\text{ km}$ in 7 hours partly on foot at $6\text{ km/h}$ and partly on cycle at $12\text{ km/h}$. Find the distance covered on cycle.
23. A farmer travelled $90\text{ km}$ in 9 hours. He travelled partly on foot at $8\text{ km/h}$ and partly on bicycle at $17\text{ km/h}$. Find the distance travelled on foot.
24. A circular running track is $600\text{ m}$ in circumference. A and B start from the same point in opposite directions at $4\text{ m/s}$ and $6\text{ m/s}$. When will they first meet?
25. On a circular track of $1200\text{ m}$, A and B run in the same direction at $15\text{ m/s}$ and $10\text{ m/s}$. When will they meet for the first time?
26. On a circular track of $300\text{ m}$, A, B, and C start together in the same direction at $3\text{ m/s}$, $5\text{ m/s}$, and $6\text{ m/s}$. After how much time will they all meet at the starting point?
27. In a $100\text{ m}$ race, A can give B a start of $20\text{ m}$ and C a start of $28\text{ m}$. In a race of $500\text{ m}$, how much start can B give C?
28. In a $1\text{ km}$ race, A beats B by $100\text{ m}$ and B beats C by $100\text{ m}$. By how many meters does A beat C in a $1\text{ km}$ race?
29. In a $500\text{ m}$ race, A beats B by $40\text{ m}$ or 8 seconds. Find A's time to complete the race.
30. An escalator moves upwards. A person walking up takes 40 steps in 20 seconds. Another person walking up faster takes 60 steps in 15 seconds. How many steps are visible when the escalator is stationary?
31. A man travels $360\text{ km}$ in 4 hours, partly by air and partly by train. If he had travelled entirely by air, he would have saved 2 hours, and the air time would be $\dfrac{4}{5}$ of the time spent in train. Find the distance travelled by train.
32. Stations A and B are $390\text{ km}$ apart. A train leaves A at 10:00 AM towards B at $65\text{ km/h}$. Another train leaves B at 11:00 AM towards A at $35\text{ km/h}$. At what time will they meet?

## Answers

| Q | Answer | Key step |
|---|---|---|
| 1 | 30 m/s | $108 \times \frac{5}{18} = 30$ |
| 2 | 25 m/s | $\frac{540}{6} = 90\text{ km/h}$; $90 \times \frac{5}{18} = 25$ |
| 3 | 24 km/h | $\frac{2 \times 30 \times 20}{30 + 20} = \frac{1200}{50}$ |
| 4 | 20 km/h | $\frac{4}{\frac{1}{10} + \frac{1}{20} + \frac{1}{30} + \frac{1}{60}} = \frac{4}{12/60}$ |
| 5 | $33\frac{1}{3}$ km/h | Time $= \frac{1/3}{25} + \frac{1/4}{30} + \frac{5/12}{50} = \frac{3}{100}$; $\text{Speed} = \frac{100}{3}$ |
| 6 | 72 min | Time ratio $7:6 \implies \frac{1}{6}T = 12 \implies T = 72$ |
| 7 | 75 min | Time ratio $4:5 \implies \frac{1}{5}T = 15 \implies T = 75$ |
| 8 | 20% | Speed $\frac{5}{4} \implies \text{Time } \frac{4}{5} \implies \text{decrease } \frac{1}{5} = 20\%$ |
| 9 | 32 km | $12T - 8T = 16 \implies T = 4\text{ hrs}$; $8 \times 4$ |
| 10 | 40 km | Meeting time $= \frac{72}{4+5} = 8\text{ hrs}$; $5 \times 8 = 40$ |
| 11 | 12.5 km | $\frac{5 \times 6}{1} \times \frac{25}{60} = 30 \times \frac{5}{12}$ |
| 12 | 20 km | $\frac{40 \times 50}{10} \times \frac{6}{60} = 200 \times \frac{1}{10}$ |
| 13 | 35 min | $D = \frac{3 \times 4}{1} \times \frac{10}{60} = 2\text{ km}$; Time at $3\text{ km/h} = \frac{2}{3}\text{ hr} = 40\text{ min}$; $40 - 5$ |
| 14 | 12 min | $\frac{60 - 48}{60} \times 60$ |
| 15 | 12 min | $\frac{80 - 64}{80} \times 60 = \frac{16}{80} \times 60$ |
| 16 | 3 hours | $\frac{240}{45 + 35} = \frac{240}{80}$ |
| 17 | 4:00 PM | Lead $= 40 \times 0.5 = 20\text{ km}$; $T = \frac{20}{50 - 40} = 2\text{ hrs after 2:00 PM}$ |
| 18 | 2000 m | $T = \frac{200}{1 \times \frac{5}{18}} = 720\text{ s}$; $10 \times \frac{5}{18} \times 720 = 2000\text{ m}$ |
| 19 | $5:4$ | $\frac{S_A}{S_B} = \sqrt{\frac{25}{16}} = \frac{5}{4}$ |
| 20 | 24 km/h | $S_B = 36 \times \sqrt{\frac{4}{9}} = 36 \times \frac{2}{3}$ |
| 21 | 48 km | $8t + 16(8 - t) = 80 \implies 8t = 48 \implies t = 6$; $6 \times 8$ |
| 22 | 36 km | $6(7 - t) + 12t = 60 \implies 6t = 18 \implies t = 3$; $3 \times 12$ |
| 23 | 56 km | $8t + 17(9 - t) = 90 \implies 9t = 63 \implies t = 7$; $7 \times 8$ |
| 24 | 60 seconds | $\frac{600}{4 + 6} = \frac{600}{10}$ |
| 25 | 240 seconds | $\frac{1200}{15 - 10} = \frac{1200}{5}$ |
| 26 | 300 seconds | $\text{LCM}\left(\frac{300}{3}, \frac{300}{5}, \frac{300}{6}\right) = \text{LCM}(100, 60, 50) = 300\text{ s}$ |
| 27 | 50 m | Ratio B:C $= 80:72 = 10:9$; when B runs $500\text{ m}$, C runs $450\text{ m}$; $500 - 450$ |
| 28 | 190 m | A:B $= 10:9$, B:C $= 10:9 \implies \text{A:C} = 100:81$; when A $= 1000$, C $= 810$; $1000 - 810$ |
| 29 | 92 seconds | B speed $= \frac{40}{8} = 5\text{ m/s}$; B time $= \frac{500}{5} = 100\text{ s}$; A time $= 100 - 8$ |
| 30 | 120 steps | $N = 20(2 + e) = 15(4 + e) \implies e = 4\text{ steps/s}$; $N = 20(2 + 4)$ |
| 31 | 90 km | $T_{\text{air-full}} = 2\text{ hrs} \implies \text{Air speed} = 180\text{ km/h}$; $T_t = 2.5\text{ hrs}, T_a = 1.5\text{ hrs}$; Train $D = 360 - (1.5 \times 180)$ |
| 32 | 2:15 PM | Rem $D = 390 - 65 = 325\text{ km}$; $T = \frac{325}{100} = 3.25\text{ hrs after 11:00 AM}$ |


---

## Combined chapter continuation

> Read this like a class: sketch the track, mark the lengths, and decide what distance must pass the other object.

## 0. Start here: what does “cross” mean?

Imagine watching a whole train pass a pole. The engine reaching the pole is not the end of the crossing; the rear of the train must pass it too. So it travels its own full length. To clear a platform, it must travel its length plus the platform’s length. Questions build on this picture: two trains pass, one catches another, or trains meet between stations.

The central question is always **how quickly is the gap closing, and how much distance must close?** Use relative speed for the closing rate. As a sense check, opposite-moving trains should close the gap faster than either one alone; same-direction trains close it only at the difference of their speeds.

## 1. Choose the question type

Questions on this topic fall into a few fixed types. Spot the type, then use that model.

| Type of question | Walkthrough |
|---|---|
| Train crossing a stationary point object (pole, tree, person) | 1 |
| Train crossing a stationary extended object (platform, bridge, tunnel) | 2 |
| Train crossing a moving person (same or opposite direction) | 3 |
| Two trains crossing in opposite directions | 4 |
| Two trains crossing in same direction (overtaking) | 5 |
| Train crossing a passenger inside another train | 6 |
| Finding speed and length from two crossing events | 7 |
| Two trains starting simultaneously from opposite stations | 8 |
| Two trains starting at different times from opposite stations | 9 |
| Speed ratio after meeting | 10 |
| Breakdown or accident midway and speed reduction | 11 |
| Train crossing two moving persons or cyclists | 12 |

## 2. Translate the wording

| Data you will see | What it means |
|---|---|
| "Crosses a telegraph pole in $t$ seconds" | Distance covered $= \text{Length of train } L_t$ |
| "Crosses a platform of length $P$" | Distance covered $= L_t + P$ |
| "Crosses a man walking at $u\text{ km/h}$" | Use relative speed $S_{\text{train}} \pm u$ and distance $L_t$ |
| "Crosses a man sitting in another train" | Distance is ONLY the length of the passing train |
| "Two trains running in opposite directions" | Relative speed $= S_1 + S_2$, Distance $= L_1 + L_2$ |
| "Two trains running in same direction" | Relative speed $= \lvert S_1 - S_2\rvert$, Distance $= L_1 + L_2$ |
| "After meeting, they reach destinations in $T_1, T_2$" | $\dfrac{S_1}{S_2} = \sqrt{\dfrac{T_2}{T_1}}$ |

## 3. The core idea

- Always convert speeds to $\text{m/s}$ when lengths are in meters: $1\text{ km/h} = \dfrac{5}{18}\text{ m/s}$, $1\text{ m/s} = \dfrac{18}{5}\text{ km/h}$.
- **Point object (pole/standing person):** $\text{Time} = \dfrac{L_{\text{train}}}{S_{\text{train}}}$.
- **Extended object (platform/bridge/tunnel):** $\text{Time} = \dfrac{L_{\text{train}} + L_{\text{object}}}{S_{\text{train}}}$.
- **Two trains crossing:** $\text{Time} = \dfrac{L_1 + L_2}{S_{\text{rel}}}$, where $S_{\text{rel}} = S_1 + S_2$ (opposite) or $|S_1 - S_2|$ (same direction).

## 4. Question-type walkthroughs

### Question type 1. Train crossing a stationary point object

**Idea:** distance covered equals the length of the train: $T = \dfrac{L_t}{S}$.

**Example:** A train $180\text{ m}$ long is running at $54\text{ km/h}$. In what time will it cross a telegraph post?
- $\text{Speed} = 54 \times \dfrac{5}{18} = 15\text{ m/s}$.
- $T = \dfrac{180}{15}$ = **12 seconds**.

### Question type 2. Train crossing a stationary extended object

**Idea:** distance covered equals the length of train plus length of object: $T = \dfrac{L_t + L_p}{S}$.

**Example:** A train $200\text{ m}$ long moving at $72\text{ km/h}$ crosses a bridge of length $300\text{ m}$. Find the time taken.
- $\text{Speed} = 72 \times \dfrac{5}{18} = 20\text{ m/s}$.
- $\text{Total distance} = 200 + 300 = 500\text{ m}$.
- $T = \dfrac{500}{20}$ = **25 seconds**.

### Question type 3. Train crossing a moving person

**Idea:** distance covered is $L_t$; speed is relative speed between train and person.

**Example:** A train $150\text{ m}$ long running at $68\text{ km/h}$ crosses a man running at $8\text{ km/h}$ in the same direction. Find the time taken.
- Relative speed $= 68 - 8 = 60\text{ km/h} = 60 \times \dfrac{5}{18} = \dfrac{50}{3}\text{ m/s}$.
- $T = \dfrac{150}{50/3} = 150 \times \dfrac{3}{50}$ = **9 seconds**.

### Question type 4. Two trains crossing in opposite directions

**Idea:** $\text{Total distance} = L_1 + L_2$; Relative speed $= S_1 + S_2$.

**Example:** Two trains of lengths $120\text{ m}$ and $180\text{ m}$ are running in opposite directions at $40\text{ km/h}$ and $50\text{ km/h}$. Find the crossing time.
- $\text{Total distance} = 120 + 180 = 300\text{ m}$.
- Relative speed $= 40 + 50 = 90\text{ km/h} = 90 \times \dfrac{5}{18} = 25\text{ m/s}$.
- $T = \dfrac{300}{25}$ = **12 seconds**.

### Question type 5. Two trains crossing in same direction (overtaking)

**Idea:** $\text{Total distance} = L_1 + L_2$; Relative speed $= |S_1 - S_2|$.

**Example:** Two trains of lengths $100\text{ m}$ and $150\text{ m}$ run on parallel tracks in the same direction at $70\text{ km/h}$ and $52\text{ km/h}$. Time taken by faster train to overtake slower?
- $\text{Total distance} = 100 + 150 = 250\text{ m}$.
- Relative speed $= 70 - 52 = 18\text{ km/h} = 18 \times \dfrac{5}{18} = 5\text{ m/s}$.
- $T = \dfrac{250}{5}$ = **50 seconds**.

### Question type 6. Train crossing a passenger inside another train

**Idea:** distance is only the length of the passing train (passenger is treated as a moving point).

**Example:** A train $150\text{ m}$ long moving at $72\text{ km/h}$ passes a man sitting in another train moving in the opposite direction at $36\text{ km/h}$. Find the time taken.
- Relative speed $= 72 + 36 = 108\text{ km/h} = 108 \times \dfrac{5}{18} = 30\text{ m/s}$.
- Distance $= 150\text{ m}$ (length of passing train only).
- $T = \dfrac{150}{30}$ = **5 seconds**.

### Question type 7. Finding speed and length from two crossing events

**Idea:** $\text{Speed} = \dfrac{\Delta \text{Distance}}{\Delta \text{Time}}$, then $\text{Length} = (\text{Speed} \times T_1) - L_1$.

**Example:** A train crosses a $162\text{ m}$ long platform in 18 seconds and a $120\text{ m}$ long platform in 15 seconds. Find speed and length of the train.
- $\text{Speed} = \dfrac{162 - 120}{18 - 15} = \dfrac{42}{3} = 14\text{ m/s}$ ($50.4\text{ km/h}$).
- $\text{Length} = (14 \times 15) - 120 = 210 - 120$ = **90 m**.

### Question type 8. Two trains starting simultaneously from opposite stations

**Idea:** $\text{Meeting Time} = \dfrac{\text{Distance between stations}}{S_1 + S_2}$.

**Example:** Stations A and B are $450\text{ km}$ apart. Train 1 leaves A at $50\text{ km/h}$ and Train 2 leaves B at $40\text{ km/h}$ towards each other at the same time. Find meeting time and distance from A.
- Time to meet $= \dfrac{450}{50 + 40} = \dfrac{450}{90}$ = **5 hours**.
- Distance from A $= 5 \times 50$ = **250 km**.

### Question type 9. Two trains starting at different times from opposite stations

**Idea:** calculate distance covered by first train before second starts, subtract from total, then divide remainder by $(S_1 + S_2)$.

**Example:** Stations A and B are $200\text{ km}$ apart. Train 1 starts from A at 7:00 AM at $20\text{ km/h}$. Train 2 starts from B at 8:00 AM at $25\text{ km/h}$ towards A. When do they meet?
- By 8:00 AM (1 hour), Train 1 covers $1 \times 20 = 20\text{ km}$.
- Remaining distance $= 200 - 20 = 180\text{ km}$.
- Relative speed $= 20 + 25 = 45\text{ km/h} \implies \text{Time} = \dfrac{180}{45} = 4\text{ hours}$.
- Meeting time $= 8:00\text{ AM} + 4\text{ hours}$ = **12:00 noon**.

### Question type 10. Speed ratio after meeting

**Idea:** $\dfrac{S_1}{S_2} = \sqrt{\dfrac{T_2}{T_1}}$.

**Example:** Trains X and Y start at the same time towards each other. After meeting, X takes $4\text{ hrs } 48\text{ min}$ ($4.8\text{ hrs}$) to reach destination and Y takes $3\text{ hrs } 20\text{ min}$ ($\dfrac{10}{3}\text{ hrs}$). Find the ratio of their speeds.
- $\dfrac{S_X}{S_Y} = \sqrt{\dfrac{10/3}{24/5}} = \sqrt{\dfrac{50}{72}} = \sqrt{\dfrac{25}{36}}$ = **$5:6$**.

### Question type 11. Breakdown or accident midway and speed reduction

**Idea:** compare the delay produced over the shifted distance segment.

**Example:** A train meets with an accident after $50\text{ km}$ and travels at $\dfrac{3}{4}$ speed, arriving 35 min late. If the accident happened $24\text{ km}$ further on, it would be only 25 min late. Find normal speed.
- Travelling $24\text{ km}$ at $\dfrac{3}{4}$ speed causes $35 - 25 = 10\text{ min} = \dfrac{1}{6}\text{ hr}$ extra time.
- $\text{Extra time} = \dfrac{24}{(3/4)S} - \dfrac{24}{S} = \dfrac{32}{S} - \dfrac{24}{S} = \dfrac{8}{S}\text{ hr}$.
- $\dfrac{8}{S} = \dfrac{1}{6} \implies S$ = **48 km/h**.

### Question type 12. Train crossing two moving persons or cyclists

**Idea:** equate train length $L = (S - u_1) \times t_1 = (S - u_2) \times t_2$ (for same direction).

**Example:** A train passes two men walking in the same direction at $2\text{ km/h}$ and $4\text{ km/h}$ in 9 s and 10 s. Find speed and length of the train.
- $9(S - 2) = 10(S - 4) \implies 9S - 18 = 10S - 40 \implies S$ = **22 km/h**.
- Length $= (22 - 2) \times \dfrac{5}{18} \times 9 = 20 \times \dfrac{5}{2}$ = **50 m**.

## 5. Before you practise

**Your turn:** A 150 m train travels at 54 km/h. How long does it take to pass a 50 m platform?

**Think it through:** It must cover $150+50=200$ m. Convert $54$ km/h to $15$ m/s, then divide: $200\div15=13\frac{1}{3}$ seconds. Check: a platform crossing takes longer than passing a pole.

### Quick revision

- Pole or standing person: distance is the train length.
- Platform or bridge: distance is train length plus object length.
- Two trains passing: distance is the sum of their lengths.
- Relative speed is a sum for opposite directions and a difference for the same direction.
- Convert to m/s when lengths are in metres.

### Common mistakes

1. Using only one train’s length when two complete trains pass each other.
2. Adding speeds when trains move in the same direction.
3. Forgetting the platform length.
4. Mixing units, especially km/h and m/s.
5. Treating a passenger in another train like the entire second train.

## 6. Practice

1. A train $300\text{ m}$ long is running at a speed of $90\text{ km/h}$. How many seconds will it take to cross a telegraph post?
2. A $120\text{ m}$ long train crosses a tree in 6 seconds. Find the speed of the train in $\text{km/h}$.
3. A train running at $54\text{ km/h}$ crosses a signal post in 14 seconds. What is the length of the train?
4. A train $250\text{ m}$ long running at $72\text{ km/h}$ crosses a platform $150\text{ m}$ long. How much time does it take?
5. A train $180\text{ m}$ long passes through a tunnel $320\text{ m}$ long in 25 seconds. Find the speed of the train in $\text{km/h}$.
6. A train running at $60\text{ km/h}$ crosses a bridge of length $200\text{ m}$ in 27 seconds. What is the length of the train?
7. A train $125\text{ m}$ long passes a man running at $5\text{ km/h}$ in the same direction in 10 seconds. Find the speed of the train.
8. A train $150\text{ m}$ long running at $65\text{ km/h}$ crosses a man walking at $7\text{ km/h}$ in the opposite direction. How long does it take to cross him?
9. Two trains $140\text{ m}$ and $160\text{ m}$ long are running towards each other on parallel tracks at $60\text{ km/h}$ and $48\text{ km/h}$. In how many seconds will they clear each other?
10. Two trains $130\text{ m}$ and $120\text{ m}$ long are running in the same direction at $62\text{ km/h}$ and $44\text{ km/h}$. Find the time taken by the faster train to cross the slower train.
11. Two trains of equal length running at $46\text{ km/h}$ and $36\text{ km/h}$ in the same direction pass each other in 36 seconds. What is the length of each train?
12. A faster train $100\text{ m}$ long running at $50\text{ km/h}$ overtakes a man sitting in a slower train running at $32\text{ km/h}$ in the same direction. How many seconds does it take to pass the man?
13. A train $120\text{ m}$ long running at $54\text{ km/h}$ passes a passenger sitting in another train moving in the opposite direction at $36\text{ km/h}$. How long does it take to pass the passenger?
14. A train crosses a pole in 9 seconds and a $140\text{ m}$ long platform in 16 seconds. Find the length of the train.
15. A train passes two bridges of lengths $800\text{ m}$ and $400\text{ m}$ in 100 seconds and 60 seconds respectively. Find the length of the train.
16. A train passes a standing man in 8 seconds and crosses completely through a $260\text{ m}$ long platform in 21 seconds. Find the speed of the train in $\text{km/h}$.
17. Stations A and B are $110\text{ km}$ apart. Train 1 starts from A at 7:00 AM at $20\text{ km/h}$ towards B. Train 2 starts from B at 8:00 AM at $25\text{ km/h}$ towards A. At what time will they meet?
18. Two trains start simultaneously from Delhi and Jaipur ($300\text{ km}$ apart) towards each other at $60\text{ km/h}$ and $40\text{ km/h}$. What is the distance from Delhi when they meet?
19. Two trains leave Varanasi and Patna towards each other at $50\text{ km/h}$ and $60\text{ km/h}$. When they meet, the second train has travelled $120\text{ km}$ more than the first. Find the distance between Varanasi and Patna.
20. Two trains A and B start at the same time from points P and Q towards each other. After passing each other, they take 9 hours and 16 hours to reach Q and P respectively. If the speed of train A is $48\text{ km/h}$, find the speed of train B.
21. Two trains start at the same time from two stations towards each other. After meeting, they reach their destinations in $2\text{ hrs } 15\text{ min}$ and 4 hours respectively. If the first train's speed is $64\text{ km/h}$, find the speed of the second train.
22. A train passes two persons walking in the same direction at $4\text{ km/h}$ and $8\text{ km/h}$ in 9 seconds and 10 seconds respectively. Find the speed and length of the train.
23. A train travelling at $48\text{ km/h}$ completely crosses another train of half its length travelling in the opposite direction at $42\text{ km/h}$ in 12 seconds. It also passes a platform in 45 seconds. Find the length of the platform.
24. A train overtakes two cyclists riding in the same direction at $6\text{ km/h}$ and $10\text{ km/h}$ in 18 seconds and 20 seconds respectively. Find the length of the train.
25. Two trains of lengths $160\text{ m}$ and $140\text{ m}$ take 30 seconds to cross each other when running in the same direction, and 6 seconds when running in opposite directions. Find the speeds of the two trains in $\text{km/h}$.
26. A train passes a platform $120\text{ m}$ long in 15 seconds and a telegraph pole in 9 seconds. Find the speed of the train in $\text{km/h}$.
27. A train $150\text{ m}$ long passes another train $100\text{ m}$ long moving in the opposite direction in 10 seconds. If the speed of the first train is $30\text{ km/h}$, find the speed of the second train.
28. A train running at $36\text{ km/h}$ takes 24 seconds to pass completely through a $150\text{ m}$ tunnel. How many seconds will it take to pass a man walking at $9\text{ km/h}$ in the opposite direction?
29. A train $240\text{ m}$ long passes a pole in 24 seconds. How long will it take to pass a platform $650\text{ m}$ long?
30. A passenger train $200\text{ m}$ long and a goods train $300\text{ m}$ long run on parallel tracks in the same direction at $60\text{ km/h}$ and $40\text{ km/h}$ respectively. How long does the driver of the passenger train take to completely pass the goods train?
31. A train after travelling $60\text{ km}$ meets with an accident and proceeds at $\dfrac{2}{3}$ of its original speed, reaching $40\text{ min}$ late. Had the accident occurred $30\text{ km}$ further, it would have been only $20\text{ min}$ late. Find the original speed of the train.
32. Two trains X and Y start at 6:00 AM from stations A and B towards each other. Train X reaches B in 4 hours and Train Y reaches A in 5 hours. At what time do they cross each other?

## Answers

| Q | Answer | Key step |
|---|---|---|
| 1 | 12 seconds | $\frac{300}{90 \times \frac{5}{18}} = \frac{300}{25}$ |
| 2 | 72 km/h | $\frac{120}{6} = 20\text{ m/s}$; $20 \times \frac{18}{5}$ |
| 3 | 210 m | $54 \times \frac{5}{18} = 15\text{ m/s}$; $15 \times 14$ |
| 4 | 20 seconds | $\frac{250 + 150}{72 \times \frac{5}{18}} = \frac{400}{20}$ |
| 5 | 72 km/h | $\frac{180 + 320}{25} = 20\text{ m/s}$; $20 \times \frac{18}{5}$ |
| 6 | 250 m | $60 \times \frac{5}{18} = \frac{50}{3}\text{ m/s}$; $\frac{50}{3} \times 27 - 200 = 450 - 200$ |
| 7 | 50 km/h | Relative $= \frac{125}{10} \times \frac{18}{5} = 45\text{ km/h}$; Train $= 45 + 5$ |
| 8 | 7.5 seconds | $S_{\text{rel}} = 65 + 7 = 72\text{ km/h} = 20\text{ m/s}$; $\frac{150}{20}$ |
| 9 | 10 seconds | Distance $= 300\text{ m}$; $S_{\text{rel}} = 60 + 48 = 108\text{ km/h} = 30\text{ m/s}$; $\frac{300}{30}$ |
| 10 | 50 seconds | Distance $= 250\text{ m}$; $S_{\text{rel}} = 62 - 44 = 18\text{ km/h} = 5\text{ m/s}$; $\frac{250}{5}$ |
| 11 | 50 m | $S_{\text{rel}} = 10 \times \frac{5}{18} = \frac{25}{9}\text{ m/s}$; $2L = \frac{25}{9} \times 36 = 100 \implies L = 50$ |
| 12 | 20 seconds | Distance $= 100\text{ m}$; $S_{\text{rel}} = 50 - 32 = 18\text{ km/h} = 5\text{ m/s}$; $\frac{100}{5}$ |
| 13 | 4.8 seconds | Distance $= 120\text{ m}$; $S_{\text{rel}} = 54 + 36 = 90\text{ km/h} = 25\text{ m/s}$; $\frac{120}{25}$ |
| 14 | 180 m | Speed $= \frac{140}{16 - 9} = 20\text{ m/s}$; Length $= 20 \times 9$ |
| 15 | 200 m | Speed $= \frac{800 - 400}{100 - 60} = 10\text{ m/s}$; Length $= 10 \times 60 - 400$ |
| 16 | 72 km/h | Speed $= \frac{260}{21 - 8} = 20\text{ m/s}$; $20 \times \frac{18}{5}$ |
| 17 | 10:00 AM | Rem $D = 110 - 20 = 90\text{ km}$; $T = \frac{90}{20 + 25} = 2\text{ hrs after 8:00 AM}$ |
| 18 | 180 km | Meeting time $= \frac{300}{60 + 40} = 3\text{ hrs}$; Distance $= 60 \times 3$ |
| 19 | 1320 km | $T = \frac{120}{60 - 50} = 12\text{ hrs}$; Total $D = 12 \times (50 + 60)$ |
| 20 | 36 km/h | $\frac{S_A}{S_B} = \sqrt{\frac{16}{9}} = \frac{4}{3} \implies S_B = 48 \times \frac{3}{4}$ |
| 21 | 48 km/h | $\frac{S_1}{S_2} = \sqrt{\frac{4}{9/4}} = \frac{4}{3} \implies S_2 = 64 \times \frac{3}{4}$ |
| 22 | 44 km/h, 100 m | $9(S - 4) = 10(S - 8) \implies S = 44\text{ km/h}$; $L = (44 - 4) \times \frac{5}{18} \times 9$ |
| 23 | 400 m | $1.5L = 25 \times 12 = 300 \implies L = 200$; $L + L_p = \frac{40}{3} \times 45 = 600 \implies L_p = 400$ |
| 24 | 200 m | $18(S - 6) = 20(S - 10) \implies S = 46\text{ km/h}$; $L = (46 - 6) \times \frac{5}{18} \times 18$ |
| 25 | 108 km/h, 72 km/h | $S_1 - S_2 = 36$, $S_1 + S_2 = 180$; $\frac{180 \pm 36}{2}$ |
| 26 | 72 km/h | Speed $= \frac{120}{15 - 9} = 20\text{ m/s}$; $20 \times \frac{18}{5}$ |
| 27 | 60 km/h | $S_{\text{rel}} = \frac{250}{10} \times \frac{18}{5} = 90\text{ km/h}$; $S_2 = 90 - 30$ |
| 28 | 7.2 seconds | Train $L = 10 \times 24 - 150 = 90\text{ m}$; $S_{\text{rel}} = 36 + 9 = 45\text{ km/h} = 12.5\text{ m/s}$; $\frac{90}{12.5}$ |
| 29 | 89 seconds | Speed $= \frac{240}{24} = 10\text{ m/s}$; Total $D = 890\text{ m}$; $\frac{890}{10}$ |
| 30 | 54 seconds | Driver crosses goods length ($300\text{ m}$); $S_{\text{rel}} = 20\text{ km/h} = \frac{50}{9}\text{ m/s}$; $\frac{300}{50/9}$ |
| 31 | 45 km/h | $\frac{30}{(2/3)S} - \frac{30}{S} = \frac{15}{S}\text{ hr} = 20\text{ min} = \frac{1}{3}\text{ hr} \implies S = 45$ |
| 32 | 8:13:20 AM | Let $D = 20\text{ km}$; speeds $5, 4\text{ km/h}$; $T = \frac{20}{9}\text{ hrs} = 2\text{ hrs } 13\text{ min } 20\text{ s}$ |

---

## Concise quick-reference companion

> **FIRST:** match units. Then use the triangle.

## Turn motion into a rate story

Distance, speed, and time are linked: distance is speed times time. The main challenge is usually not the formula but the setup—convert units before combining values, and decide how quickly the gap changes. Opposite directions close a gap at the sum of speeds; same-direction pursuit closes it at the difference.

### Walk through: a head-on meeting

Two cars are 300 km apart and travel toward each other at 40 and 60 km/h. Each hour, the gap shrinks by $40+60=100$ km. Divide the 300 km gap by 100 km/h: they meet in 3 hours.

**Sanity check:** In 3 hours they cover $120+180=300$ km altogether, exactly the initial gap. **Your turn:** two walkers 24 km apart approach at 3 and 5 km/h. When do they meet? *(Answer: 3 hours; $24/(3+5)$.)*

## ⚡ Formula cards

**The distance triangle**

```text
       D
     ─────
      S × T
```

Cover the quantity you need: **$D=S\times T$**, **$S=\frac DT$**, or **$T=\frac DS$**.

```text
Meet head-on:  A →     ← B     add speeds
Chase:         A →   B →        subtract speeds
Train + pole:  [ TRAIN ] |      train length
Train + platform: [ TRAIN ] ===== platform length
```

| Situation | Formula / move |
|---|---|
| km/h → m/s | **$\times\frac5{18}$** |
| m/s → km/h | **$\times\frac{18}{5}$** |
| Equal distances at $u,v$ | **$\frac{2uv}{u+v}$** |
| Moving toward each other | **Relative speed $=u+v$** |
| Same direction / chase | **Relative speed $=|u-v|$** |

> **Unit check:** Convert first, then calculate. Keep distance, speed, and time units consistent.

## Exam shortcut playbook

| If you spot... | Shortcut |
|---|---|
| km/h and m/s together | Convert before using distance = speed $\times$ time. |
| Meeting head-on | Add speeds; divide starting gap by relative speed. |
| One vehicle catching another | Subtract speeds; use the initial lead as the gap. |
| Equal distances at two speeds | Use $2uv/(u+v)$; the ordinary mean is wrong. |
| Train crossing a pole | Distance is just train length. |
| Train crossing a platform | Distance is train length + platform length. |

## Ten worked examples

### 1. Convert speed
**Question:** Convert 72 km/h to m/s.
- **Step by step:** $72\times1000/3600=20$ m/s.
- **Fast way:** $72\times5/18=20$. **Answer: $20$ m/s.**

### 2. Average speed over equal distances
**Question:** A car travels equal distances at 40 and 60 km/h. Find its average speed.
- **Step by step:** For 120 km each, times are 3 h and 2 h. Average $=240/5=48$ km/h.
- **Fast way:** $2uv/(u+v)=2(40)(60)/100=48$. **Answer: $48$ km/h.**

### 3. Meet while travelling toward each other
**Question:** Cars 300 km apart travel toward each other at 40 and 60 km/h. When do they meet?
- **Step by step:** Together they close 100 km each hour. $300/100=3$ hours.
- **Fast way:** Opposite directions mean add speeds. **Answer: $3$ hours.**

### 4. Train crosses a platform
**Question:** A 150 m train travels at 54 km/h and crosses a 250 m platform. Find time.
- **Step by step:** Convert speed to 15 m/s. Distance crossed $=150+250=400$ m. Time $=400/15$ s.
- **Fast way:** Divide total crossing length by speed. **Answer: $26\frac23$ seconds.**

### 5. Find boat and stream speeds
**Question:** Downstream speed is 15 km/h; upstream speed is 9 km/h. Find still-water and stream speeds.
- **Step by step:** $b+s=15$, $b-s=9$. Add to get $b=12$; subtract to get $s=3$.
- **Fast way:** Mean gives boat speed; half-difference gives stream speed. **Answer: $12$ km/h and $3$ km/h.**

### 6. Find journey time
**Question:** How long does it take to travel 150 km at 50 km/h?
- **Step by step:** Time is distance divided by speed.
- **Calculation:** $T=150/50=3$. **Answer: $3$ hours.**

### 7. Catch up to a slower vehicle
**Question:** A cyclist at 18 km/h is 12 km behind a cyclist travelling at 14 km/h. How long to catch up?
- **Step by step:** Closing speed $=18-14=4$ km/h.
- **Calculation:** Time $=12/4=3$. **Answer: $3$ hours.**

### 8. Find the average speed for unequal legs
**Question:** A car travels 60 km at 30 km/h, then 120 km at 60 km/h. Find the average speed.
- **Shortcut:** Average speed is total distance divided by total time, not the average of 30 and 60.
- **Calculation:** $180/(60/30+120/60)=180/4$. **Answer: $45$ km/h.**

### 9. Find a train's pole-crossing time
**Question:** A 180 m train moves at 54 km/h. How long to pass a pole?
- **Shortcut:** Convert $54$ km/h to $15$ m/s; crossing distance is only 180 m.
- **Calculation:** $180/15$. **Answer: $12$ seconds.**

### 10. Find the gap closed
**Question:** Two runners move in the same direction at 8 m/s and 6 m/s. How long for the faster runner to close a 50 m gap?
- **Shortcut:** Same direction means relative speed $=8-6=2$ m/s.
- **Calculation:** $50/2$. **Answer: $25$ seconds.**

## Quick practice

1. Convert 36 km/h to m/s. *(Answer: 10 m/s; multiply by $5/18$.)*
2. A 120 km trip takes 3 hours. Find average speed. *(Answer: 40 km/h; distance divided by time.)*
3. Two vehicles move in the same direction at 70 and 50 km/h. How long for the faster one to close a 40 km gap? *(Answer: 2 hours; relative speed is 20 km/h.)*
