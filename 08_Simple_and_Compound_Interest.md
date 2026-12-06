# Simple and Compound Interest

> Read this like a class, not like a formula list. Every idea comes with a picture in your head, then a solved example, then one for you to try. Do the "Your turn" boxes with a pen before reading the answer next to them.

## 0. Start here: what is this topic really about?

Imagine you lend Rs 100 to a friend for a year, and he says, "Thank you. Here is Rs 108 back." The extra Rs 8 is the price of using your money for a year. That price is called **interest**. The Rs 100 you lent is the **principal**. The Rs 108 you got back is the **amount**.

**Simple interest** is the plainest version: the interest is worked out on the **original principal only**, and the same rupees are added every year. Nothing grows on top of earlier interest.

Questions look like these:

- "Find the simple interest on Rs 8000 at 6% per annum for 3 years."
- "At what rate will Rs 5000 earn Rs 1200 in 3 years?"
- "In how many years will a sum double itself at 12.5%?"
- "A sum is lent in two parts at 6% and 9%. Find the parts."
- "A man borrows at 6% and lends at 9%. Find his gain."

**What the exam gives you:** any three of principal, rate, time, interest, amount. Sometimes a sum is split, or rates change from year to year. **What it asks for:** the missing one of those, or a gain, a split, or a comparison.

**How many marks to expect:** SSC CGL and CHSL carry 1 to 2 questions that need simple interest, often mixed with compound interest. RRB NTPC and Group D carry 1 or 2. IBPS and SBI Clerk and PO papers carry 1 or 2 in arithmetic or data sets, and simple interest is the base of many loan and EMI situations. PSU and APPSC papers carry 1 or 2. The formula is tiny. The marks are in reading the question correctly.

## 1. The only ideas you must understand

### What "8% per annum" really means

**Per annum** means "per year". **8% per annum** means: for every Rs 100 lent, you earn Rs 8 each year.

- On Rs 100, interest for 1 year is Rs 8.
- On Rs 5000, which is fifty hundreds, interest for 1 year is $50\times8=\text{Rs }400$.
- For 3 years, the same Rs 400 is earned each year, so $400\times3=\text{Rs }1200$.

That small story is the whole formula:

$$\text{SI}=\dfrac{P\times R\times T}{100}$$

$P$ is the principal, $R$ the rate in percent per year, $T$ the time in years. It says: (number of hundreds) $\times$ (rupees per hundred per year) $\times$ (years).

### Amount

Amount is what you get back in total.

$$A=P+\text{SI}=P\left(1+\dfrac{RT}{100}\right)$$

### Why interest is "simple"

Every year the interest is the same, because it is always charged on the original $P$. So the amount grows in a **straight line**: same rupees added each year. This one fact makes half the questions in this chapter easy, because you can find the yearly interest and multiply or divide by years.

### Trying it: Rs 5000 at 8% for 3 years. SI and amount?

Step 1. Interest in one year $=\dfrac{5000\times8}{100}=400$.

Step 2. For 3 years: $400\times3=1200$.

Step 3. Amount $=5000+1200=6200$.

**Answer: SI = Rs 1200 and amount = Rs 6200.**

**Sense check you should always do:** time must be in **years** and rate must be **per year**. If the question says 9 months, turn it into $\dfrac{9}{12}$ year first. And the amount must always be bigger than the principal.

### Your turn

Find the SI on Rs 7500 at 4% per annum for 3 years. (Answer: Rs 900. One year gives Rs 300.)

## 2. The shortcuts that save time

### Shortcut 1. Find one year first

Always ask: "How much interest does this earn in ONE year?" That is $\dfrac{P\times R}{100}$. Then multiply by years. This avoids big products in one go.

**Example.** Rs 6000 at 10% for 9 months. One year gives Rs 600. Nine months is $\dfrac{9}{12}=\dfrac{3}{4}$ of a year, so $600\times\dfrac{3}{4}$ = **Rs 450**.

### Shortcut 2. Rate times time is all that matters

In $\dfrac{P\times R\times T}{100}$, only the **product** $R\times T$ matters. So 6% for 5 years is the same as 10% for 3 years (both give 30% of the principal).

$$\text{SI}=P\times\dfrac{R\times T}{100}$$

Think of $R\times T$ as "the total percent earned". Rs 5000 at 6% for 5 years earns 30% of 5000, which is Rs 1500.

### Shortcut 3. Amount as a multiple of principal

If $R\times T=30$, the amount is $1.30$ times the principal. In general:

$$A=P\times\dfrac{100+RT}{100}$$

**Example.** Rs 7800 is the amount after 5 years at 6%. $RT=30$, so $P=\dfrac{7800}{1.3}$ = **Rs 6000**.

### Shortcut 4. The 365 and 73 trick for days

For days, use $\dfrac{\text{days}}{365}$ as the fraction of a year. If the principal is a multiple of 7300 ($=20\times365$), the day fraction cancels cleanly.

**Example.** Rs 7300 at 10% for 73 days. One year $=730$. $\dfrac{73}{365}=\dfrac{1}{5}$ of a year. $730\div5$ = **Rs 146**.

## 3. Types of questions and how to crack each one

Every type you can meet is below. Each has: how you spot it, how to think, an example, and an exam twist where useful.

### Type 1. Direct: find SI and amount

**How you spot it:** "Find the simple interest on Rs 8000 at 6% per annum for 3 years."

**Think:** one year's interest, then multiply by the years.

**Example 1.** Rs 8000, 6%, 3 years.
- One year: $\dfrac{8000\times6}{100}=480$.
- Three years: **Rs 1440**. Amount $=8000+1440$ = **Rs 9440**.

**Example 2.** Rs 12500 at 8% for 2 years.
- One year: $1000$. Two years: **Rs 2000**.

**Example 3.** Rs 4500 at 12% for $2\frac{1}{2}$ years.
- One year: $540$. For 2.5 years: $540\times2.5$ = **Rs 1350**.

**Your turn:** SI on Rs 7500 at 4% for 3 years. (Answer: Rs 900)

### Type 2. Finding the principal, rate or time

**How you spot it:** "At what rate will Rs 5000 earn Rs 1200 in 3 years?", "In how many years will Rs 2000 earn Rs 900 at 9%?", "What sum earns Rs 1800 at 12% in 3 years?"

**Think:** rearrange the same formula. Whatever is missing, divide the interest by the rest.

$$P=\dfrac{100\times\text{SI}}{R\,T}\qquad R=\dfrac{100\times\text{SI}}{P\,T}\qquad T=\dfrac{100\times\text{SI}}{P\,R}$$

**Example 1 (principal).** SI Rs 1800, rate 12%, time 3 years.
- $P=\dfrac{1800\times100}{12\times3}$ = **Rs 5000**.

**Example 2 (time).** Rs 2000 earns Rs 900 at 9%.
- $T=\dfrac{900\times100}{2000\times9}$ = **5 years**.

**Example 3 (rate).** Rs 3500 earns Rs 1260 in 9 years.
- $R=\dfrac{1260\times100}{3500\times9}$ = **4%**.

**Your turn:** Rs 8000 earns Rs 2400 in 5 years. Rate? (Answer: 6%. One year gives 480, and $\dfrac{480}{8000}=6\%$.)

### Type 3. Time in months or days

**How you spot it:** "for 9 months", "for 146 days", "from 10 January to 20 March".

**Think:** turn time into years first. Months over 12. Days over 365.

**Example 1.** Rs 6000 at 10% for 9 months.
- $\dfrac{6000\times10}{100}\times\dfrac{9}{12}=600\times\dfrac{3}{4}$ = **Rs 450**.

**Example 2.** Rs 9125 at 8% for 73 days.
- One year: $730$. $\dfrac{73}{365}=\dfrac{1}{5}$. Interest $=730\div5$ = **Rs 146**.

**Example 3 (dates).** Rs 7300 at 10% from 10 January to 20 March in a normal year.
- Days: 21 more days of January, 28 of February, 20 of March: $21+28+20=69$ days.
- One year: $730$. $730\times\dfrac{69}{365}$ = **Rs 138**.

**Exam twist:** when two dates are given, count the day of lending or the day of return, **not both**. A rate may also be "per month", which is covered in Type 15.

**Your turn:** SI on Rs 8000 at 9% for 8 months. (Answer: Rs 480. One year gives 720, and $720\times\dfrac{8}{12}$.)

### Type 4. The amount is given

**How you spot it:** "A sum becomes Rs 6200 in 3 years. If P was Rs 5000, find the rate", or "What sum amounts to Rs 7800 in 5 years at 6%?"

**Think:** subtract to get the SI, or use Amount $=P(1+\frac{RT}{100})$.

**Example 1.** Rs 5000 becomes Rs 6200 in 3 years. Rate?
- SI $=1200$. $R=\dfrac{1200\times100}{5000\times3}$ = **8%**.

**Example 2.** What sum becomes Rs 7800 in 5 years at 6%?
- $RT=30$. $P=\dfrac{7800}{1.3}$ = **Rs 6000**.

**Example 3.** Rs 9000 becomes Rs 11880 in 8 years. Rate?
- SI $=2880$. $R=\dfrac{2880\times100}{9000\times8}$ = **4%**.

**Your turn:** Rs 6000 becomes Rs 8400 in 5 years. Rate? (Answer: 8%. SI is 2400, and $\dfrac{2400\times100}{6000\times5}$.)

### Type 5. A sum becomes n times (doubling, tripling)

**How you spot it:** "A sum doubles itself in 8 years. Find the rate", "In how many years will it become 3 times at 10%?"

**Think:** if a sum becomes $n$ times, the **interest equals $(n-1)$ times the principal**. So $RT=100(n-1)$.

- Doubling: $RT=100$.
- Tripling: $RT=200$.
- Becoming 4 times: $RT=300$.

**Example 1.** Doubles in 8 years. $R=\dfrac{100}{8}$ = **12.5%**.

**Example 2.** At 10%, in how many years does it triple? $T=\dfrac{200}{10}$ = **20 years**.

**Example 3.** Becomes 4 times in 15 years. $R=\dfrac{300}{15}$ = **20%**.

**Exam twist:** "A sum doubles in 8 years. In how many years will it become 5 times?" Interest per year is $\frac{1}{8}$ of $P$. Four times $P$ needs $4\times8$ = **32 years**. The time grows with $(n-1)$, not with $n$.

**Your turn:** at 20%, in how many years does a sum become 3 times? (Answer: 10 years. $RT=200$.)

### Type 6. Two amounts at two different times

**How you spot it:** "A sum amounts to Rs 5800 in 2 years and Rs 7000 in 5 years. Find the sum and the rate."

**Think:** the extra years add the same interest each year. The gap between the two amounts is the interest for the extra years.

**Example 1.** Rs 5800 after 2 years, Rs 7000 after 5 years.
- Gap $=1200$ for 3 years, so one year $=400$.
- $P=5800-2\times400$ = **Rs 5000**. Rate $=\dfrac{400}{5000}$ = **8%**.

**Example 2.** Rs 8800 after 2 years, Rs 10400 after 6 years.
- Gap $=1600$ for 4 years, so one year $=400$.
- $P=8800-800$ = **Rs 8000**. Rate $=\dfrac{400}{8000}$ = **5%**.

**Your turn:** Rs 5900 after 3 years, Rs 6800 after 6 years. Sum and rate? (Answer: Rs 5000 and 6%. One year is 300, and $5900-900=5000$.)

### Type 7. Rate equals time

**How you spot it:** "A sum lent at R% for R years", "the rate of interest and the number of years are equal".

**Think:** $R=T$, so $\text{SI}=\dfrac{P\times R^2}{100}$. Find $R^2$, then take the square root.

**Example 1.** SI on Rs 4000 is Rs 1440 and rate equals time.
- $R^2=\dfrac{1440\times100}{4000}=36$. $R$ = **6%**.

**Example 2.** The interest earned is $\frac{1}{4}$ of the sum, and rate equals time.
- $\dfrac{R^2}{100}=\dfrac{1}{4}$, so $R^2=25$. $R$ = **5%** (and 5 years).

**Your turn:** SI on Rs 2500 is Rs 900 and rate equals time. Rate? (Answer: 6%. $R^2=\dfrac{900\times100}{2500}=36$.)

### Type 8. Same interest on two different sums

**How you spot it:** "The SI on Rs 3000 at 4% for 5 years equals the SI on Rs 2500 at 6% for how many years?"

**Think:** the interest is $P\times R\times T$ divided by 100, so equal interest means $P_1R_1T_1=P_2R_2T_2$. Cancel 100 and solve.

**Example 1.** $3000\times4\times5=2500\times6\times T$, so $60000=15000T$, and $T$ = **4 years**.

**Example 2.** SI on Rs 3000 at 5% for 4 years equals SI on Rs 1500 at 8% for how many years?
- $3000\times5\times4=60000$. $1500\times8=12000$ per year.
- $T=60000\div12000$ = **5 years**.

**Your turn:** SI on Rs 2000 at 6% for 5 years equals SI on Rs 3000 at 4% for how many years? (Answer: 5 years. Both sides are 600.)

### Type 9. Splitting a sum so that the interests are equal

**How you spot it:** "Rs 5500 is divided into two parts. One is lent at 4% for 5 years and the other at 6% for 4 years, and the interests are equal. Find the parts."

**Think:** equal interest means $P_1R_1T_1=P_2R_2T_2$, so $P_1:P_2$ is the **inverse** of $R_1T_1:R_2T_2$. Then share the total in that ratio.

**Example 1.** Rs 5500 into parts at 4% for 5 years and 6% for 4 years.
- $R_1T_1=20$, $R_2T_2=24$. Equal interest means $P_1\times20=P_2\times24$, so $P_1:P_2=24:20=6:5$.
- That gives parts $3000$ and $2500$. Check: $3000\times20=60000$ and $2500\times24=60000$.
- Larger part: **Rs 3000**.

**Example 2.** Rs 5400 into parts at 10% for 4 years and 12% for 5 years, equal interest.
- $R_1T_1=40$, $R_2T_2=60$. $P_1:P_2=60:40=3:2$.
- Parts: $3240$ and $2160$. Smaller part: **Rs 2160**.

**Your turn:** Rs 3300 into parts at 5% for 4 years and 6% for 5 years, equal interest. Smaller part? (Answer: Rs 1320. $20P_1=30P_2$, so $P_1:P_2=3:2$, giving 1980 and 1320.)

### Type 10. A sum split in two rates with total interest given

**How you spot it:** "Rs 12000 is lent in two parts at 6% and 9%. The yearly interest is Rs 840. Find the parts."

**Think:** this is a mixture. Find the average rate $=\dfrac{\text{total interest}}{\text{total sum}}$. Then the parts are in the ratio of the distances from the average (alligation).

**Example 1.** Rs 12000 at 6% and 9%, yearly interest Rs 840.
- Average rate $=\dfrac{840}{12000}=7\%$.
- Distances: $9-7=2$ and $7-6=1$. Ratio part at 6% : part at 9% $=2:1$.
- Part at 6% = **Rs 8000**. Part at 9% = Rs 4000.

**Example 2.** Rs 10000 at 5% and 8%, yearly interest Rs 740.
- Average $=7.4\%$. Ratio of 5% : 8% $=(8-7.4):(7.4-5)=0.6:2.4=1:4$.
- Part at 5% is **Rs 2000**, part at 8% is Rs 8000.

**Your turn:** Rs 15000 at 6% and 10%, yearly interest Rs 1000. Part at 10%? (Answer: Rs 2500. Average is $\frac{20}{3}\%$, ratio 6% : 10% is $5:1$, giving 12500 and 2500.)

### Type 11. Rates that change from year to year

**How you spot it:** "Interest is 5% for the first 2 years, 8% for the next 3 years and 10% for the last 2 years."

**Think:** the principal never changes, so just add the percentages earned in each period.

**Example 1.** Rs 5000 for 7 years at 6% for 2, 8% for 3, 10% for 2.
- Total percent $=12+24+20=56$.
- SI $=56\%$ of $5000$ = **Rs 2800**.

**Example 2.** Rs 4000 at 5% for 3 years then 7% for 2 years.
- $15+14=29\%$ of 4000 = **Rs 1160**.

**Your turn:** Rs 2000 at 4% for 2 years, 6% for 3 years, 8% for 2 years. SI? (Answer: Rs 840. $8+18+16=42\%$ of 2000.)

### Type 12. Borrow at one rate, lend at another (gain)

**How you spot it:** "A man borrows Rs 8000 at 6% and lends it at 9% for 3 years. Find his gain."

**Think:** he gains the **difference in rates** on the same sum for the same time.

**Example 1.** Gain $=\dfrac{8000\times(9-6)\times3}{100}$ = **Rs 720**.

**Example 2 (find the sum).** Gain of Rs 360 in 2 years from a rate difference of 3%.
- $P=\dfrac{360\times100}{3\times2}$ = **Rs 6000**.

**Your turn:** a man borrows Rs 5000 at a rate 3% lower than the rate at which he lends it. Over 4 years, what is his gain? (Answer: Rs 600. $5000\times3\times4\div100$.)

### Type 13. "If the rate were higher, interest would be more"

**How you spot it:** "If the rate were 2% higher, the interest in 3 years would be Rs 480 more. Find the sum."

**Think:** the extra interest comes only from the extra rate. So extra $=\dfrac{P\times(\text{extra rate})\times T}{100}$.

**Example 1.** Extra rate 2%, 3 years, Rs 480 more.
- $P=\dfrac{480\times100}{2\times3}$ = **Rs 8000**.

**Example 2.** Extra rate 3%, 4 years, Rs 540 more.
- $P=\dfrac{540\times100}{3\times4}$ = **Rs 4500**.

**Your turn:** extra rate 2%, 5 years, Rs 600 more. Sum? (Answer: Rs 6000. $\dfrac{600\times100}{2\times5}$.)

### Type 14. Paying a debt in equal yearly instalments

**How you spot it:** "A sum is to be cleared in two equal yearly instalments at SI."

**Think:** work out what the debt would be if left for the full time. The instalment paid early is treated as earning interest until the debt ends. Equate the two.

**Example.** Rs 3500 at 10% SI for 2 years. Cleared in two equal yearly instalments, the first at the end of year 1. Find each.
- Debt at end of 2 years: $3500\times1.2=4200$.
- First instalment $x$ earns interest for 1 year: $1.1x$. Second instalment: $x$.
- $1.1x+x=4200$, so $2.1x=4200$ and $x$ = **Rs 2000**.

**Your turn:** Rs 7000 at 10% SI for 2 years, cleared in two equal yearly instalments. Each instalment? (Answer: Rs 4000. Debt 8400, and $2.1x=8400$.)

### Type 15. Rate per month or per paise

**How you spot it:** "1.5% per month", "2 paise per rupee per month", "interest at Rs 2 per hundred per month".

**Think:** turn a monthly rate into a yearly one by multiplying by 12, or keep the time in months and use the monthly rate directly.

**Example 1.** Rs 5000 at 1.5% per month for 8 months.
- $5000\times\dfrac{1.5}{100}\times8$ = **Rs 600**.

**Example 2.** 2 paise per rupee per month. Yearly rate?
- 2 paise per rupee is 2%. That is 2% every month, so per year $2\times12$ = **24%**.

**Example 3.** Rs 2400 at 2.5% per month for 1 year.
- Yearly rate $=30\%$. Interest $=30\%$ of $2400$ = **Rs 720**.

**Your turn:** Rs 4000 at 1.5% per month for 10 months. SI? (Answer: Rs 600. $1.5\times10=15\%$ of 4000.)

## 4. One page to revise before the exam

| Situation | What to do |
|---|---|
| Find SI | $\frac{PRT}{100}$. One year first, then multiply. |
| Find amount | $P+\text{SI}$, or $P\times\frac{100+RT}{100}$. |
| Missing P, R or T | Divide $100\times\text{SI}$ by the other two. |
| Months or days | Months over 12. Days over 365. |
| Amount given, P not | Use $A=P(1+\frac{RT}{100})$. |
| Becomes n times | $RT=100(n-1)$. |
| Two amounts at two times | Gap divided by extra years gives yearly interest. |
| Rate equals time | $R^2=\frac{100\,\text{SI}}{P}$. |
| Equal interest on two sums | $P_1R_1T_1=P_2R_2T_2$. |
| Splitting for equal interest | Ratio of parts is inverse of $RT$. |
| Total interest, two rates | Find average rate, then alligation. |
| Changing rates by year | Add the percentages earned in each period. |
| Borrow low, lend high | Gain $=P\times$ difference in rate $\times T\div100$. |
| Extra rate gives extra interest | Use only the extra rate in the formula. |
| Equal instalments | Early instalments earn interest until the end. |
| Rate per month | Multiply by 12 for the yearly rate. |

Doubling table to learn (SI):

| Becomes | Needs $RT$ |
|---|---|
| 2 times | 100 |
| 3 times | 200 |
| 4 times | 300 |
| 5 times | 400 |

Rate and time in which a sum doubles:

| Rate | 5% | 10% | 12.5% | 20% | 25% |
|---|---|---|---|---|---|
| Years to double | 20 | 10 | 8 | 5 | 4 |

## 5. Mistakes that cost marks

1. **Not changing months or days into years.** 9 months is $\frac{9}{12}$ year. Writing 9 will give an answer twelve times too big.
2. **Treating "becomes 3 times" as interest equal to $3P$.** The sum becomes 3 times, so the interest is $2P$.
3. **Forgetting to subtract the principal.** If the question gives the amount, the SI is amount minus principal.
4. **Mixing rate per month with rate per year.** Check the time unit and rate unit match.
5. **Counting both end days in a date question.** Count only one of them.
6. **Using the gap between two amounts as the interest for the whole time.** It is the interest for the **extra** years only.
7. **Averaging two rates directly when the sums are unequal.** Use the weighted average, total interest over total sum.

## 6. Practice questions

Do these on paper. Do the first 10 untimed. Do the next 15 with 90 seconds each. Do the last group like an exam.

### Level 1: single idea

1. Find the SI on Rs 4800 at 7% per annum for 5 years.
2. Find the amount on Rs 6500 at 8% per annum for 3 years.
3. At what rate will Rs 5000 earn Rs 1500 in 5 years?
4. In how many years will Rs 4800 earn Rs 1344 at 7%?
5. What sum earns Rs 2100 in 5 years at 6%?
6. Find the SI on Rs 9000 at 12% for 8 months.
7. A sum doubles in 10 years at SI. Find the rate.
8. Find the SI on Rs 7300 at 5% for 146 days.
9. Rs 8000 becomes Rs 10400 in 3 years. Find the rate.
10. Find the SI on Rs 12000 at 7.5% for 1 year.

### Level 2: mixed

11. A sum triples in 8 years at SI. Find the rate.
12. A sum becomes 4 times in 15 years at SI. Find the rate.
13. A sum amounts to Rs 6050 in 3 years and Rs 7100 in 6 years. Find the rate.
14. The SI on a sum at 6% for 2 years is Rs 540. Find the sum.
15. Rs 10000 is lent in two parts at 4% and 9%. The total yearly interest is Rs 700. Find the part lent at 9%.
16. Find the SI on Rs 20000 at 2.5% per annum for 3 years.
17. Rs 4000 is lent at 5% for 2 years and Rs 4000 at 6% for 3 years. Find the total interest.
18. Rs 1800 is the SI on a sum at 6% for 3 years. Find the sum.
19. Find the difference between the SI on Rs 4000 at 9% for 2 years and the SI on Rs 3000 at 6% for 3 years.
20. A sum of Rs 1600 gives SI of Rs 1024 when the rate equals the time. Find the rate.
21. Two-thirds of a sum is lent at 6% and the rest at 9%. Find the average rate on the whole sum.
22. Find the amount on Rs 5100 at 8% for $1\frac{1}{2}$ years.
23. Find the SI on Rs 8000 at 9% for 9 months.
24. Find the SI on Rs 7300 at 10% from 15 January to 10 March in a normal year.
25. The SI on Rs 1600 at 5% is Rs 640. Find the time.

### Level 3: exam style

26. The SI on Rs 2500 at 6% for 4 years equals the SI on Rs 3000 for 5 years. Find the second rate.
27. A sum amounts to Rs 14400 in 4 years at 5%. Find the sum.
28. The SI on a sum for 2 years at 5% is Rs 400. Find the sum.
29. The SI on a sum for 3 years at 4% is Rs 360. Find the sum.
30. Find the SI on Rs 4000 at 1.5% per month for 10 months.
31. A sum amounts to Rs 6200 in 2 years at 12%. Find the sum.
32. A sum amounts to Rs 9800 in 3 years and Rs 11600 in 6 years. Find the rate.
33. The SI on Rs 5000 at R% for R years is Rs 1250. Find R.
34. Rs 6200 is divided into two parts. The first is lent at 5% for 3 years and the second at 8% for 2 years, and the interests are equal. Find the larger part.
35. If the rate had been 2% higher, a sum would have earned Rs 300 more in 3 years. Find the sum.
36. Rs 60000 is divided in the ratio 25 : 35 : 40 and lent at 4%, 8% and 10% respectively. Find the total yearly interest.
37. Rs 2500 is lent for 7 years at 4% for the first 2 years, 6% for the next 3 years and 8% for the last 2 years. Find the total interest.
38. Find the difference between the SI on Rs 4000 at 8% for 5 years and the SI on Rs 5000 at 6% for 4 years.
39. A sum doubles in 8 years at SI. In how many years will it become 5 times?
40. A sum becomes 1.5 times in 5 years at SI. Find the rate.
41. A sum amounts to Rs 13200 in 4 years at 8%. Find the sum.
42. Find the SI on Rs 7300 at 12% from 10 January to 5 April in a normal year.

## 7. Answers with the reasoning

| Q | Answer | Quick working |
|---|---|---|
| 1 | Rs 1680 | $\frac{4800\times7\times5}{100}$ |
| 2 | Rs 8060 | SI $=1560$, so $6500+1560$ |
| 3 | 6% | $\frac{1500\times100}{5000\times5}$ |
| 4 | 4 years | $\frac{1344\times100}{4800\times7}$ |
| 5 | Rs 7000 | $\frac{2100\times100}{6\times5}$ |
| 6 | Rs 720 | One year $=1080$, times $\frac{8}{12}$ |
| 7 | 10% | $RT=100$, so $R=\frac{100}{10}$ |
| 8 | Rs 146 | One year $=365$, times $\frac{146}{365}$, which is $\frac{2}{5}$ |
| 9 | 10% | SI $=2400$, $\frac{2400\times100}{8000\times3}$ |
| 10 | Rs 900 | $12000\times0.075$ |
| 11 | 25% | $RT=200$, $R=\frac{200}{8}$ |
| 12 | 20% | $RT=300$, $R=\frac{300}{15}$ |
| 13 | 7% | Gap $=1050$ for 3 years, so 350 a year. $P=6050-1050=5000$, $\frac{350}{5000}$ |
| 14 | Rs 4500 | $\frac{540\times100}{6\times2}$ |
| 15 | Rs 6000 | Average $7\%$, ratio 4% : 9% $=2:3$, so 4000 and 6000 |
| 16 | Rs 1500 | $20000\times7.5\%$ |
| 17 | Rs 1120 | $400+720$ |
| 18 | Rs 10000 | $\frac{1800\times100}{6\times3}$ |
| 19 | Rs 180 | $720-540$ |
| 20 | 8% | $R^2=\frac{1024\times100}{1600}=64$ |
| 21 | 7% | $\frac{2}{3}\times6+\frac{1}{3}\times9$ |
| 22 | Rs 5712 | $RT=12$, $5100\times1.12$ |
| 23 | Rs 540 | One year $=720$, times $\frac{9}{12}$ |
| 24 | Rs 108 | $16+28+10=54$ days; $730\times\frac{54}{365}$ |
| 25 | 8 years | $\frac{640\times100}{1600\times5}$ |
| 26 | 4% | SI $=600$, $\frac{600\times100}{3000\times5}$ |
| 27 | Rs 12000 | $RT=20$, $\frac{14400}{1.2}$ |
| 28 | Rs 4000 | $\frac{400\times100}{5\times2}$ |
| 29 | Rs 3000 | $\frac{360\times100}{4\times3}$ |
| 30 | Rs 600 | $1.5\times10=15\%$ of 4000 |
| 31 | Rs 5000 | $RT=24$, $\frac{6200}{1.24}$ |
| 32 | 7.5% | Gap $=1800$ for 3 years, so 600 a year. $P=9800-1800=8000$, $\frac{600}{8000}$ |
| 33 | 5% | $R^2=\frac{1250\times100}{5000}=25$ |
| 34 | Rs 3200 | $15P_1=16P_2$, ratio $16:15$, so $6200\times\frac{16}{31}$ |
| 35 | Rs 5000 | $\frac{300\times100}{2\times3}$ |
| 36 | Rs 4680 | $600+1680+2400$ |
| 37 | Rs 1050 | $8+18+16=42\%$ of 2500 |
| 38 | Rs 400 | $1600-1200$ |
| 39 | 32 years | Doubling needs 8 years for $P$; 5 times needs $4P$, so $4\times8$ |
| 40 | 10% | $RT=50$, $R=\frac{50}{5}$ |
| 41 | Rs 10000 | $RT=32$, $\frac{13200}{1.32}$ |
| 42 | Rs 204 | $21+28+31+5=85$ days; $876\times\frac{85}{365}$ |


---

## Combined chapter continuation

> Read this like a class, not like a formula list. Every idea comes with a picture in your head, then a solved example, then one for you to try. Do the "Your turn" boxes with a pen before reading the answer next to them.

## 0. Start here: what is this topic really about?

Suppose you put Rs 5000 in a bank that pays 10% a year. After one year you have Rs 5500. Now the clever part: in year two the bank pays 10% on **Rs 5500**, not on the original Rs 5000. Your earlier interest has started earning interest of its own. That snowball is **compound interest** (CI).

In simple interest, the interest each year is the same. In compound interest, the interest each year is **bigger than the last**, because the base keeps growing.

Questions look like these:

- "Find the compound interest on Rs 8000 at 10% per annum for 2 years."
- "What sum becomes Rs 9261 in 3 years at 5% compound interest?"
- "Find the difference between CI and SI on Rs 5000 at 10% for 2 years."
- "Interest is compounded half-yearly. Find the amount."
- "A town's population grows 10% a year. What is it after 2 years?"
- "A loan is cleared in two equal instalments. Find each instalment."

**What the exam gives you:** principal, rate, time, and whether interest is yearly, half-yearly or quarterly. Sometimes the amount, or the difference between CI and SI, is given instead. **What it asks for:** the amount, the CI, the principal, the rate, the time, or an instalment.

**How many marks to expect:** SSC CGL and CHSL carry 2 to 3 questions on CI and SI together. RRB NTPC and Group D carry 1 or 2. IBPS and SBI Clerk and PO papers carry 1 to 3, often hidden inside data sets, and almost always in a form where the CI-SI difference or the half-yearly rule helps. PSU and APPSC papers carry 1 or 2. The chapter is fast if you remember that one formula and a few multiplication tables.

## 1. The only ideas you must understand

### Year-by-year, the long way

Rs 5000 at 10% for 2 years, the way a bank does it.

- Year 1 interest: 10% of 5000 $=500$. Amount at the end of year 1: $5500$.
- Year 2 interest: 10% of 5500 $=550$. Amount at the end of year 2: $6050$.
- Compound interest $=6050-5000=1050$.

For comparison, simple interest would give $500+500=1000$. The extra Rs 50 is **interest on interest**: 10% of the first year's Rs 500.

### Turning that into one formula

Every year the money gets multiplied by the same number. At 10%, that number is $1.10$. So:

$$A=P\left(1+\dfrac{R}{100}\right)^{n}\qquad\text{CI}=A-P$$

$P$ is the principal, $R$ the rate per year, $n$ the number of years.

Check: $5000\times1.1\times1.1=6050$. Same answer as the long way.

### What the formula really says

"Multiply by $(1+\frac{R}{100})$, once for each year." That is all. If you remember that picture, you never mix up the formula.

### The key difference from simple interest

- **Simple interest:** same rupees every year. Straight line.
- **Compound interest:** more rupees every year. Curve that bends upward.
- For **one year**, CI and SI are exactly equal. The difference only starts from year 2.

### Trying it: Rs 5000 at 10% for 2 years. Amount and CI?

Step 1. Multiplier for one year $=1.10$.

Step 2. Amount $=5000\times1.1\times1.1=5000\times1.21=6050$.

Step 3. CI $=6050-5000=1050$.

**Answer: Amount = Rs 6050 and CI = Rs 1050.**

**Sense check you should always do:** CI must be a little **more** than SI for the same sum and rate when $n\ge2$. If your CI is smaller than the SI, something is wrong. Also, the amount must be bigger than the principal.

### Your turn

Find the amount on Rs 4000 at 5% per annum for 2 years. (Answer: Rs 4410. $4000\times1.05\times1.05=4000\times1.1025$.)

## 2. The shortcuts that save time

### Shortcut 1. Learn the multiplier table

The chapter is mostly multiplication of the same number by itself. If you know these values cold, most sums finish in seconds.

| Rate | Multiplier | After 2 years | After 3 years |
|---|---|---|---|
| 5% | $\frac{21}{20}$ | $\frac{441}{400}$ | $\frac{9261}{8000}$ |
| 10% | $\frac{11}{10}$ | $\frac{121}{100}$ | $\frac{1331}{1000}$ |
| 20% | $\frac{6}{5}$ | $\frac{36}{25}$ | $\frac{216}{125}$ |
| 25% | $\frac{5}{4}$ | $\frac{25}{16}$ | $\frac{125}{64}$ |
| 12.5% | $\frac{9}{8}$ | $\frac{81}{64}$ | $\frac{729}{512}$ |

### Shortcut 2. Use the fraction form so the principal cancels

Pick a principal that cancels with the denominator. Sums in the exam are almost always built that way.

**Example.** Rs 4096 at 12.5% for 3 years. 12.5% is $\frac{1}{8}$, so the multiplier is $\frac{9}{8}$.
- $4096\times\left(\dfrac{9}{8}\right)^3=4096\times\dfrac{729}{512}=8\times729$ = **Rs 5832**.

**Example.** Rs 6250 at 8% for 2 years. 8% is $\frac{2}{25}$, so the multiplier is $\frac{27}{25}$.
- $6250\times\dfrac{729}{625}=10\times729$ = **Rs 7290**.

If the principal is a multiple of $20^n$, or $10^n$, or $8^n$, or $25^n$, the fractions cancel. That is a strong hint that you are using the right method.

### Shortcut 3. Net percentage growth

Over $n$ years the money grows by a fixed **net percent**. For 2 years at $r\%$:

$$\text{Net growth}=r+r+\dfrac{r\times r}{100}$$

At 10%: $10+10+1=21\%$. At 20%: $20+20+4=44\%$. At 5%: $5+5+0.25=10.25\%$.

For 3 years, apply the same idea twice. At 10%: 21% for two years, then $21+10+\frac{21\times10}{100}=33.1\%$. At 20%: 44% for two years, then $44+20+\frac{44\times20}{100}=72.8\%$.

**Example.** Rs 5000 at 20% for 2 years. Net growth 44%, so CI $=0.44\times5000$ = **Rs 2200**.

### Shortcut 4. CI is SI plus interest on interest

For 2 years, CI = SI $+$ interest on the first year's interest. That tells you the exact difference:

$$\text{CI}-\text{SI (2 years)}=P\left(\dfrac{R}{100}\right)^2$$

Use this whenever a question gives or asks for the difference. We use it in Type 7 and Type 8.

## 3. Types of questions and how to crack each one

Every type you can meet is below. Each has: how you spot it, how to think, an example, and an exam twist where useful.

### Type 1. Direct: find the amount and the CI

**How you spot it:** "Find the compound interest on Rs 8000 at 10% per annum for 2 years."

**Think:** multiply by $(1+\frac{R}{100})$ once for each year. Subtract the principal for the CI.

**Example 1.** Rs 8000, 10%, 2 years.
- Amount $=8000\times1.21$ = **Rs 9680**. CI $=9680-8000$ = **Rs 1680**.

**Example 2.** Rs 5000 at 20% for 3 years.
- Amount $=5000\times1.728$ = **Rs 8640**.

**Example 3.** Rs 4096 at 12.5% for 3 years.
- $4096\times\dfrac{729}{512}$ = **Rs 5832**.

**Example 4.** CI on Rs 2000 at 10% for 2 years.
- $2000\times1.21=2420$. CI = **Rs 420**.

**Your turn:** CI on Rs 5000 at 20% for 2 years. (Answer: Rs 2200. $5000\times1.44=7200$, minus 5000.)

### Type 2. Finding the principal

**How you spot it:** "What sum becomes Rs 9261 in 3 years at 5% compound interest?"

**Think:** work backwards. Divide the amount by the growth multiplier.

$$P=\dfrac{A}{\left(1+\frac{R}{100}\right)^n}$$

**Example 1.** Rs 9261 after 3 years at 5%.
- $P=9261\div\dfrac{9261}{8000}$ = **Rs 8000**. (Notice $9261=21^3$, a sign you are on track.)

**Example 2.** The CI for 2 years at 10% is Rs 1260. Find the sum.
- CI is 21% of $P$. $P=\dfrac{1260}{0.21}$ = **Rs 6000**.

**Example 3.** The CI for 2 years at 5% is Rs 1025. Find the sum.
- Net growth $=10.25\%$. $P=\dfrac{1025}{0.1025}$ = **Rs 10000**.

**Your turn:** a sum becomes Rs 9680 in 2 years at 10%. Find it. (Answer: Rs 8000. $9680\div1.21$.)

### Type 3. Finding the rate

**How you spot it:** "Rs 5000 becomes Rs 7200 in 2 years at compound interest. Find the rate."

**Think:** find the growth ratio $\frac{A}{P}$. Then ask: "what number multiplied by itself $n$ times gives this?"

**Example 1.** Rs 5000 becomes Rs 7200 in 2 years.
- Ratio $=\dfrac{7200}{5000}=1.44$. Square root of $1.44$ is $1.2$. Rate = **20%**.

**Example 2.** Rs 12500 becomes Rs 15125 in 2 years.
- Ratio $=1.21$. Square root is $1.1$. Rate = **10%**.

**Example 3 (consecutive amounts).** A sum is Rs 8820 after 2 years and Rs 9261 after 3 years.
- The third year multiplied the amount by $\dfrac{9261}{8820}=1.05$. Rate = **5%**.

**Exam twist:** with two consecutive amounts, you do not need the principal. One year's growth ratio is the rate. In Example 3 you can also recover the principal: $\dfrac{8820}{1.05^2}=\text{Rs }8000$.

**Your turn:** Rs 6250 becomes Rs 7290 in 2 years. Rate? (Answer: 8%. Ratio $1.1664$, square root $1.08$.)

### Type 4. Finding the time

**How you spot it:** "In how many years will Rs 4000 become Rs 5324 at 10% CI?"

**Think:** find the ratio $\frac{A}{P}$. Then match it to the multiplier table: which power of $(1+\frac{R}{100})$ equals it?

**Example 1.** Rs 4000 becomes Rs 5324 at 10%.
- Ratio $=1.331=1.1^3$. Time = **3 years**.

**Example 2.** Rs 10000 becomes Rs 14400 at 20%.
- Ratio $=1.44=1.2^2$. Time = **2 years**.

**Example 3.** Rs 8000 becomes Rs 9261 at 5%.
- Ratio $=1.157625=1.05^3$. Time = **3 years**.

**Exam twist:** if the numbers do not match the table, use the options. Try each option as $n$ and see which gives the amount.

**Your turn:** Rs 2500 becomes Rs 3600 at 20%. Time? (Answer: 2 years. $\frac{3600}{2500}=1.44=1.2^2$.)

### Type 5. Interest compounded half-yearly or quarterly

**How you spot it:** "compounded half-yearly", "compounded quarterly", "interest is paid every six months".

**Think:** interest is added more often. So **halve the rate and double the periods** for half-yearly. **Quarter the rate and multiply the periods by 4** for quarterly.

$$A=P\left(1+\dfrac{R/2}{100}\right)^{2n}\quad(\text{half-yearly})\qquad A=P\left(1+\dfrac{R/4}{100}\right)^{4n}\quad(\text{quarterly})$$

**Example 1.** Rs 8000 at 10% per annum compounded half-yearly for 1 year.
- Half-yearly rate $=5\%$. Periods $=2$.
- $8000\times1.05^2=8000\times1.1025$ = **Rs 8820**.

**Example 2.** Rs 160000 at 8% per annum compounded quarterly for 6 months.
- Quarterly rate $=2\%$. Periods $=2$.
- $160000\times1.02^2$ = **Rs 166464**.

**Example 3.** Rs 16000 at 10% per annum compounded half-yearly for $1\frac{1}{2}$ years.
- Rate $5\%$, periods $3$. $16000\times1.157625$ = **Rs 18522**.

**Exam twist:** the **effective** annual rate of 10% compounded half-yearly is $1.05^2-1=10.25\%$, which is more than 10%. More frequent compounding always gives more money.

**Your turn:** CI on Rs 20000 at 10% per annum compounded half-yearly for 1 year. (Answer: Rs 2050. Amount $20000\times1.1025=22050$.)

### Type 6. Time that includes a fraction of a year

**How you spot it:** "for $2\frac{1}{2}$ years", "for 2 years 6 months".

**Think:** compound for the whole years. Then add **simple interest** on that amount for the leftover fraction.

**Example 1.** Rs 8000 at 10% for $2\frac{1}{2}$ years.
- After 2 years: $8000\times1.21=9680$.
- Extra half year at simple interest: $9680\times\left(1+\dfrac{10}{100}\times\dfrac{1}{2}\right)=9680\times1.05$ = **Rs 10164**.

**Example 2.** Rs 4000 at 10% for $1\frac{1}{2}$ years.
- After 1 year: $4400$. Half year more: $4400\times1.05$ = **Rs 4620**.

**Exam twist:** the exam may say "compounded annually" but give a fractional time. The rule above is what they expect. If it says "compounded half-yearly", use the half-yearly rule from Type 5 instead.

**Your turn:** Rs 10000 at 10% for $2\frac{1}{2}$ years. Amount? (Answer: Rs 12705. $12100\times1.05$.)

### Type 7. Difference between CI and SI

**How you spot it:** "Find the difference between CI and SI on Rs 5000 at 10% for 2 years."

**Think:** use the ready formulas. They save a lot of time.

$$\text{2 years: } P\left(\dfrac{R}{100}\right)^2\qquad\text{3 years: } P\left(\dfrac{R}{100}\right)^2\left(3+\dfrac{R}{100}\right)$$

**Why the 2-year formula works:** in year 2 the extra interest is the interest on year 1's interest. Year 1's interest is $P\cdot\frac{R}{100}$, and the interest on that is $P\cdot\frac{R}{100}\cdot\frac{R}{100}$.

**Example 1.** Rs 5000 at 10% for 2 years.
- $5000\times0.01$ = **Rs 50**.

**Example 2.** Rs 8000 at 5% for 2 years.
- $8000\times0.0025$ = **Rs 20**.

**Example 3.** Rs 10000 at 10% for 3 years.
- $10000\times0.01\times3.1$ = **Rs 310**.
- Check: CI $=13310-10000=3310$, SI $=3000$, difference $=310$.

**Your turn:** Rs 6000 at 10% for 2 years. Difference between CI and SI? (Answer: Rs 60.)

### Type 8. Difference given, find the sum or the rate

**How you spot it:** "The difference between CI and SI for 2 years is Rs 40. The rate is 5%. Find the sum."

**Think:** put the given numbers into the same formula and solve for the missing one.

**Example 1 (find the sum).** Difference Rs 40, rate 5%, 2 years.
- $P\times(0.05)^2=40$, so $P=\dfrac{40}{0.0025}$ = **Rs 16000**.

**Example 2 (find the rate).** The difference on Rs 8000 for 2 years is Rs 20.
- $\left(\dfrac{R}{100}\right)^2=\dfrac{20}{8000}=0.0025$, so $\dfrac{R}{100}=0.05$. Rate = **5%**.

**Example 3 (3 years).** Rs 310 is the difference for 3 years at 10%. Find the sum.
- $P\times0.01\times3.1=310$, so $P=\dfrac{310}{0.031}$ = **Rs 10000**.

**Your turn:** difference for 2 years at 6% is Rs 72. Find the sum. (Answer: Rs 20000. $\dfrac{72}{0.0036}$.)

### Type 9. Both SI and CI are given for 2 years

**How you spot it:** "The SI for 2 years on a sum is Rs 1200 and the CI is Rs 1260. Find the rate and the sum."

**Think:** the first year's interest is half the SI. The CI-SI difference is the interest on that first year's interest. So the rate is

$$R=\dfrac{\text{CI}-\text{SI}}{\tfrac{1}{2}\text{SI}}\times100=\dfrac{2(\text{CI}-\text{SI})}{\text{SI}}\times100$$

**Example.** SI $=1200$, CI $=1260$ for 2 years.
- $R=\dfrac{2\times60}{1200}\times100$ = **10%**.
- Sum: SI $=\dfrac{P\times10\times2}{100}=1200$, so $P$ = **Rs 6000**.

**Your turn:** SI $=1000$ and CI $=1050$ for 2 years. Rate and sum? (Answer: 10% and Rs 5000. $\frac{2\times50}{1000}=10\%$, and $\frac{1000\times100}{2\times10}=5000$.)

### Type 10. Different rates for different years

**How you spot it:** "10% for the first year, 20% for the second year."

**Think:** multiply the multipliers year by year. Do not average the rates.

**Example 1.** Rs 10000 at 10% for the first year and 20% for the second.
- $10000\times1.1\times1.2$ = **Rs 13200**.

**Example 2.** Same sum, and 10% again in the third year.
- $13200\times1.1$ = **Rs 14520**.

**Example 3.** Rs 4000 at 5%, 10% and 20% in three successive years.
- $4000\times1.05\times1.1\times1.2$ = **Rs 5544**.

**Your turn:** Rs 5000 at 10% in year 1 and 20% in year 2. Amount? (Answer: Rs 6600. $5000\times1.1\times1.2$.)

### Type 11. Population growth and depreciation

**How you spot it:** "The population of a town increases by 10% every year", "a machine loses 10% of its value every year".

**Think:** exactly the same as CI. Growth uses $1+\frac{r}{100}$. A **fall** uses $1-\frac{r}{100}$.

**Example 1.** Population 50000, grows 10% a year. After 2 years?
- $50000\times1.21$ = **60500**.

**Example 2.** A machine worth Rs 80000 loses 10% of its value each year. Value after 2 years?
- $80000\times0.9\times0.9$ = **Rs 64800**.

**Example 3.** Population grows 20% in one year and falls 10% in the next. Starting from 10000?
- $10000\times1.2\times0.9$ = **10800**.

**Example 4 (find the starting value).** After a growth of 10% each year for 2 years, a town has 24200 people. Starting population?
- $\dfrac{24200}{1.21}$ = **20000**.

**Exam twist:** an increase of 20% followed by a fall of 10% is **not** a net rise of 10%. It is $1.2\times0.9=1.08$, a net rise of 8%. In Example 3, it is 8% of 10000, which is 800 more.

**Your turn:** a car worth Rs 80000 depreciates 15% a year. Value after 2 years? (Answer: Rs 57800. $80000\times0.85\times0.85$.)

### Type 12. A sum becomes n times (doubling and tripling)

**How you spot it:** "A sum doubles in 5 years at CI. In how many years will it become 8 times?"

**Think:** if a sum doubles in $t$ years, it doubles **again** in the next $t$ years (multiply by 2 each time). So 4 times in $2t$, 8 times in $3t$, 16 times in $4t$.

- Doubles: $t$ years.
- 4 times: $2t$ years. 8 times: $3t$ years. 16 times: $4t$ years.
- Triples in $t$ years: becomes 9 times in $2t$, 27 times in $3t$.

**Example 1.** Doubles in 5 years. 8 times in $3\times5$ = **15 years**.

**Example 2.** Becomes 4 times in 4 years. 16 times in $2\times4$ = **8 years**.

**Example 3.** Triples in 3 years. 27 times in $3\times3$ = **9 years**.

**Exam twist:** this is a pure CI trick. With simple interest the logic is different (see the Simple Interest chapter). If an exam says "doubles at CI", use the repeated-doubling method.

**Your turn:** a sum becomes 4 times in 6 years at CI. In how many years does it become 16 times? (Answer: 12 years.)

### Type 13. Equal annual instalments

**How you spot it:** "A loan is repaid in two equal annual instalments of Rs 2420 each at 10% CI. Find the loan."

**Think:** the loan is the **present value** of the instalments. Bring each instalment back to today by dividing by the multiplier once for each year.

$$\text{Loan}=\dfrac{X}{1+r}+\dfrac{X}{(1+r)^2}+\dots$$

**Example 1.** Two equal instalments of Rs 2420 each at 10%.
- First: $\dfrac{2420}{1.1}=2200$. Second: $\dfrac{2420}{1.21}=2000$.
- Loan = **Rs 4200**.

**Example 2.** Three equal instalments of Rs 1331 each at 10%.
- $1210+1100+1000$ = **Rs 3310**.

**Example 3.** Two equal instalments of Rs 1440 each at 20%.
- $\dfrac{1440}{1.2}+\dfrac{1440}{1.44}=1200+1000$ = **Rs 2200**.

**Your turn:** two equal instalments of Rs 2205 each at 5%. Loan? (Answer: Rs 4100. $2100+2000$.)

### Type 14. Splitting a sum so the amounts are equal after different times

**How you spot it:** "Rs 4200 is divided into two parts. After 2 years the first part equals the second part after 1 year, at 10% CI."

**Think:** equal amounts means $P_1\times(\text{multiplier for }n_1)=P_2\times(\text{multiplier for }n_2)$. So $P_1:P_2$ is the inverse ratio of the multipliers.

**Example 1.** Rs 4200 into two parts, amounts equal after 2 years and 1 year at 10%.
- $P_1\times1.21=P_2\times1.1$, so $P_1:P_2=1.1:1.21=10:11$.
- Parts: **Rs 2000** and Rs 2200. Check: $2000\times1.21=2420=2200\times1.1$.

**Example 2.** Rs 5500 into two parts, amounts equal after 3 years and 2 years at 20%.
- $P_1:P_2=1.44:1.728=5:6$. Parts: **Rs 2500** and Rs 3000.
- Check: $2500\times1.728=4320=3000\times1.44$.

**Your turn:** Rs 4100 into two parts, amounts equal after 2 years and 1 year at 5%. Find the parts. (Answer: Rs 2000 and Rs 2100. Ratio $1.05:1.1025=20:21$.)

### Type 15. Part payment during the loan

**How you spot it:** "A man borrows Rs 5000 at 10% CI. He pays Rs 2000 at the end of the first year. How much must he pay at the end of the second year to clear the loan?"

**Think:** do it in stages. Grow the loan one year, subtract the payment, and grow what is left.

**Example 1.** Rs 5000 at 10%, Rs 2000 paid after year 1.
- After year 1: $5000\times1.1=5500$. After the payment: $3500$.
- After year 2: $3500\times1.1$ = **Rs 3850**.

**Example 2.** Rs 10000 at 20%, Rs 6000 paid after year 1.
- $10000\times1.2=12000$. Balance $6000$. Year 2: $6000\times1.2$ = **Rs 7200**.

**Your turn:** Rs 8000 at 10%, Rs 3000 paid after year 1. Final payment? (Answer: Rs 6380. $8800-3000=5800$, then $\times1.1$.)

### Type 16. Interest earned in one particular year

**How you spot it:** "Find the CI earned in the third year", "interest for the second year only".

**Think:** that year's interest = amount at its end minus amount at its start. It equals $r$ times the amount at the start of that year.

**Example 1.** Rs 10000 at 10%. Interest of the third year.
- Amount after 2 years $=12100$. Third-year interest $=10\%$ of $12100$ = **Rs 1210**.

**Example 2.** Rs 3000 at 10%. Interest for the second year.
- Amount after year 1 $=3300$. Second-year interest = **Rs 330**.

**Your turn:** Rs 5000 at 20%. Interest for the third year? (Answer: Rs 1440. Amount after 2 years is 7200, and 20% of 7200.)

## 4. One page to revise before the exam

| Situation | What to do |
|---|---|
| Find amount | $A=P\left(1+\frac{R}{100}\right)^n$ |
| Find CI | $A-P$ |
| Find principal | Divide the amount by the multiplier |
| Find rate | Ratio $\frac{A}{P}$, then take the $n$th root |
| Find time | Match $\frac{A}{P}$ to a power of the multiplier |
| Half-yearly | Half the rate, double the periods |
| Quarterly | Quarter the rate, four times the periods |
| Fractional years | Compound the whole years, then SI on the rest |
| CI minus SI, 2 years | $P\left(\frac{R}{100}\right)^2$ |
| CI minus SI, 3 years | $P\left(\frac{R}{100}\right)^2\left(3+\frac{R}{100}\right)$ |
| SI and CI both given | $R=\frac{2(\text{CI}-\text{SI})}{\text{SI}}\times100$ |
| Different rates each year | Multiply the multipliers |
| Population or depreciation | Growth $1+r$, fall $1-r$ |
| Doubles in $t$ years | 4 times in $2t$, 8 times in $3t$ |
| Equal instalments | Divide each by the multiplier, then add |
| Equal amounts after different times | Parts in inverse ratio of multipliers |
| Part payment | Grow, subtract, grow again |
| Interest of one year | $r\times$ amount at the start of that year |

Memory table: $\left(1+\frac{r}{100}\right)^n$

| Rate | $n=1$ | $n=2$ | $n=3$ | $n=4$ | $n=5$ |
|---|---|---|---|---|---|
| 4% | 1.04 | 1.0816 | 1.124864 | 1.169859 | 1.216653 |
| 5% | 1.05 | 1.1025 | 1.157625 | 1.215506 | 1.276282 |
| 6% | 1.06 | 1.1236 | 1.191016 | 1.262477 | 1.338226 |
| 8% | 1.08 | 1.1664 | 1.259712 | 1.360489 | 1.469328 |
| 10% | 1.1 | 1.21 | 1.331 | 1.4641 | 1.61051 |
| 12.5% | 1.125 | 1.265625 | 1.423828 | 1.601807 | 1.802032 |
| 15% | 1.15 | 1.3225 | 1.520875 | 1.749006 | 2.011357 |
| 20% | 1.2 | 1.44 | 1.728 | 2.0736 | 2.48832 |
| 25% | 1.25 | 1.5625 | 1.953125 | 2.441406 | 3.051758 |

Rates as fractions (so the principal cancels):

| Rate | Fraction | Multiplier |
|---|---|---|
| 5% | $\frac{1}{20}$ | $\frac{21}{20}$ |
| 10% | $\frac{1}{10}$ | $\frac{11}{10}$ |
| 12.5% | $\frac{1}{8}$ | $\frac{9}{8}$ |
| 20% | $\frac{1}{5}$ | $\frac{6}{5}$ |
| 25% | $\frac{1}{4}$ | $\frac{5}{4}$ |
| $6\frac{1}{4}\%$ | $\frac{1}{16}$ | $\frac{17}{16}$ |

## 5. Mistakes that cost marks

1. **Giving the amount when the CI is asked.** CI is the amount minus the principal. Read the last line of the question.
2. **Using the same interest every year.** That is simple interest. In CI each year's interest is bigger.
3. **Forgetting to halve the rate and double the periods** in half-yearly sums. Both changes are needed, not just one.
4. **Compounding a fractional year.** For $2\frac{1}{2}$ years, compound two years and use simple interest on the half year, unless the question says half-yearly.
5. **Averaging rates in a changing-rate question.** 10% then 20% is not 15% twice. Multiply $1.1\times1.2$.
6. **Adding growth and fall percentages.** Up 20% then down 10% is up 8%, not 10%.
7. **Using $\frac{100}{R}$ for the time to double.** That is the simple interest rule. In CI, repeat the doubling: 4 times takes twice as long, 8 times takes three times as long.
8. **Using the 3-year difference formula for 2 years.** The 2-year formula has no $(3+\frac{R}{100})$ part.

## 6. Practice questions

Do these on paper. Do the first 10 untimed. Do the next 15 with 90 seconds each. Do the last group like an exam.

### Level 1: single idea

1. Find the CI on Rs 6000 at 10% per annum for 2 years.
2. Find the amount on Rs 3000 at 20% per annum for 3 years.
3. Find the CI on Rs 10000 at 5% per annum for 2 years.
4. Find the amount on Rs 6250 at 8% per annum for 2 years.
5. What sum becomes Rs 5324 in 3 years at 10% CI?
6. In how many years will Rs 5000 become Rs 6050 at 10% CI?
7. Rs 5000 becomes Rs 5832 in 2 years at CI. Find the rate.
8. Find the amount on Rs 8000 at 10% per annum compounded half-yearly for 1 year.
9. Find the difference between CI and SI on Rs 12000 at 5% for 2 years.
10. A sum doubles in 5 years at CI. In how many years does it become 8 times?

### Level 2: mixed

11. Find the CI on Rs 16000 at 5% per annum for 3 years.
12. The difference between CI and SI on a sum for 2 years at 10% is Rs 60. Find the sum.
13. The difference between CI and SI for 2 years on a sum is Rs 32 and the SI for 2 years is Rs 800. Find the rate.
14. Find the amount on Rs 6000 if the rate is 10% in the first year and 5% in the second.
15. Find the amount on Rs 8000 if the rates are 5%, 10% and 20% in three successive years.
16. Find the amount on Rs 6000 at 10% for 2 years, then 5% in the third year.
17. A town has population 125000 and grows 4% a year. What is the population after 2 years?
18. A machine bought for Rs 40000 depreciates 5% a year. Find its value after 2 years.
19. A loan is repaid in two equal annual instalments of Rs 2420 each at 10% CI. Find the loan.
20. Find the amount on Rs 6000 at 20% per annum for 1 year 4 months, compounded annually.
21. A sum becomes Rs 8820 in 2 years at 5% CI. Find the sum.
22. Find the CI earned in the third year on Rs 10000 at 10% per annum.
23. Rs 4200 is divided into two parts such that the first part after 2 years and the second part after 1 year give equal amounts at 10% CI. Find the first part.
24. A man borrows Rs 10000 at 10% CI and pays Rs 4000 at the end of the first year. How much must he pay at the end of the second year to clear the loan?
25. A town's population is 10000. It rises 20% in one year and falls 10% in the next. Find the population after 2 years.

### Level 3: exam style

26. The difference between CI and SI for 2 years at 4% is Rs 24. Find the sum.
27. Find the difference between CI and SI on Rs 5000 at 20% for 3 years.
28. A sum becomes 4 times in 6 years at CI. In how many years does it become 16 times?
29. Two equal annual instalments of Rs 3969 each are paid at 5% CI. Find the loan.
30. A loan is repaid in three equal annual instalments of Rs 2662 each at 10% CI. Find the loan.
31. Find the CI on Rs 8000 at 12.5% per annum for 2 years.
32. Find the amount on Rs 32000 at 5% per annum for 3 years.
33. Find the amount on Rs 80000 at 4% per annum compounded half-yearly for 1 year.
34. The CI on a sum for 2 years at 4% is Rs 816. Find the sum.
35. The CI on a sum for 2 years at 10% is Rs 2100. Find the SI on the same sum for the same period.
36. Find the amount on Rs 2000 if the rates are 10%, 20% and 25% in three successive years.
37. A man borrows Rs 5000 at 20% CI and pays Rs 2000 at the end of the first year. How much must he pay at the end of the second year to clear the loan?
38. A sum becomes Rs 33275 in 3 years at 10% CI. Find the sum.
39. A sum amounts to Rs 3600 in 2 years at 20% CI. What will it amount to after 2 more years?
40. Find the difference between CI and SI on Rs 3000 at 10% for 2 years.
41. Find the interest earned in the second year on Rs 3000 at 10% CI.
42. A car worth Rs 250000 depreciates 20% every year. Find its value after 2 years.

## 7. Answers with the reasoning

| Q | Answer | Quick working |
|---|---|---|
| 1 | Rs 1260 | $6000\times1.21=7260$, minus 6000 |
| 2 | Rs 5184 | $3000\times1.728$ |
| 3 | Rs 1025 | $10000\times1.1025=11025$, minus 10000 |
| 4 | Rs 7290 | $6250\times\frac{729}{625}$ |
| 5 | Rs 4000 | $\frac{5324}{1.331}$ |
| 6 | 2 years | $\frac{6050}{5000}=1.21=1.1^2$ |
| 7 | 8% | $\frac{5832}{5000}=1.1664$, root $1.08$ |
| 8 | Rs 8820 | Rate $5\%$, 2 periods: $8000\times1.1025$ |
| 9 | Rs 30 | $12000\times0.0025$ |
| 10 | 15 years | Doubling 3 times: $3\times5$ |
| 11 | Rs 2522 | $16000\times1.157625=18522$, minus 16000 |
| 12 | Rs 6000 | $\frac{60}{0.01}$ |
| 13 | 8% | $R=\frac{2\times32}{800}\times100$ |
| 14 | Rs 6930 | $6000\times1.1\times1.05$ |
| 15 | Rs 11088 | $8000\times1.05\times1.1\times1.2$ |
| 16 | Rs 7623 | $6000\times1.21\times1.05$ |
| 17 | 135200 | $125000\times1.0816$ |
| 18 | Rs 36100 | $40000\times0.95\times0.95$ |
| 19 | Rs 4200 | $\frac{2420}{1.1}+\frac{2420}{1.21}=2200+2000$ |
| 20 | Rs 7680 | $6000\times1.2=7200$, then $7200\times\left(1+\frac{20}{100}\times\frac{1}{3}\right)$ |
| 21 | Rs 8000 | $\frac{8820}{1.1025}$ |
| 22 | Rs 1210 | $10\%$ of $12100$ |
| 23 | Rs 2000 | Ratio $1.1:1.21=10:11$, so $\frac{10}{21}\times4200$ |
| 24 | Rs 7700 | $10000\times1.1=11000$, minus $4000$ leaves $7000$, then $7000\times1.1$ |
| 25 | 10800 | $10000\times1.2\times0.9$ |
| 26 | Rs 15000 | $\frac{24}{0.0016}$ |
| 27 | Rs 640 | CI $=8640-5000=3640$, SI $=5000\times0.2\times3=3000$, difference $640$ |
| 28 | 12 years | 4 times in 6 years, 16 times in $2\times6$ |
| 29 | Rs 7380 | $\frac{3969}{1.05}+\frac{3969}{1.1025}=3780+3600$ |
| 30 | Rs 6620 | $2420+2200+2000$ |
| 31 | Rs 2125 | $8000\times1.265625=10125$, minus 8000 |
| 32 | Rs 37044 | $32000\times1.157625$ |
| 33 | Rs 83232 | Rate $2\%$, 2 periods: $80000\times1.0404$ |
| 34 | Rs 10000 | Net growth $8.16\%$, $\frac{816}{0.0816}$ |
| 35 | Rs 2000 | CI is $21\%$ of $P$, so $P=\frac{2100}{0.21}=10000$. SI $=20\%$ of $10000$ |
| 36 | Rs 3300 | $2000\times1.1\times1.2\times1.25$ |
| 37 | Rs 4800 | $5000\times1.2=6000$, minus $2000=4000$, then $\times1.2$ |
| 38 | Rs 25000 | $\frac{33275}{1.331}$ |
| 39 | Rs 5184 | $3600\times1.44$ |
| 40 | Rs 30 | $3000\times0.01$ |
| 41 | Rs 330 | $10\%$ of $3300$ |
| 42 | Rs 160000 | $250000\times0.8\times0.8$ |

---

## Concise quick-reference companion

> **SI:** same principal each year. **CI:** new balance each year.

## Two ways interest can grow

With simple interest, every period's interest is calculated from the original principal, so the add-on stays level. With compound interest, each new period works from the updated balance; the balance is multiplied again. That is why the compound amount uses one growth factor per period. For a decrease in value, use a factor below 1 instead.

### Walk through: $10{,}000$ at 10% compound interest for 2 years

After year 1, the balance is $10{,}000(1.10)=11{,}000$. The next 10% applies to $11{,}000$, making $12{,}100$. The interest earned is the final amount minus the original principal: $12{,}100-10{,}000=2{,}100$.

**Sanity check:** Compound interest here should exceed simple interest ($2{,}000$), because year 2 earns interest on the first year's interest. **Your turn:** find the amount on $1{,}000$ at 10% for 2 years, compounded annually. *(Answer: $1{,}210$; $1000(1.1)^2$.)*

## ⚡ Formula cards

| Situation | Formula |
|---|---|
| Simple interest | **$SI=\frac{PRT}{100}$** |
| Simple-interest amount | **$A=P+SI$** |
| Compound amount | **$A=P(1+\frac{R}{100})^T$** |
| Compound interest | **$CI=A-P$** |
| Depreciation | **$A=P(1-\frac{R}{100})^T$** |

> **See the difference:** Simple interest repeats the same add-on; compound interest grows by a multiplier each period.

```text
SI:  P ── +same interest ── +same interest ──> A
CI:  P ── ×(1+r) ────────── ×(1+r) ─────────> A
             year 1              year 2
```

## Exam shortcut playbook

| If you spot... | Shortcut |
|---|---|
| SI and three of $P,R,T$ are known | Rearrange $SI=PRT/100$; isolate only the missing quantity. |
| Annual CI | Use growth factor $1+R/100$ once per year. |
| Half-yearly CI | Use rate $R/2$ and periods $2T$. |
| Two-year CI minus SI | Use $P(R/100)^2$ directly. |
| Rate changes by year | Multiply each year's growth factor; do not average the rates. |
| Depreciation | Use a decreasing factor $1-R/100$ per period. |

## Ten worked examples

### 1. Find simple interest
**Question:** Find SI on $5000$ at 8% for 3 years.
- **Step by step:** One year's interest is $5000(0.08)=400$. Three years: $3(400)=1200$.
- **Fast way:** $5000\times8\times3/100=1200$. **Answer: $1200$.**

### 2. Find compound interest
**Question:** Find CI on $10,000$ at 10% for 2 years.
- **Step by step:** After year 1: $11,000$. Year 2 interest: $1100$. Total interest: $2100$.
- **Fast way:** Amount $=10000(1.1)^2=12100$; subtract principal. **Answer: $2100$.**

### 3. Compare CI with SI
**Question:** Find CI minus SI on $8000$ at 5% for 2 years.
- **Step by step:** SI $=800$. CI amount $=8000(1.05)^2=8820$, so CI $=820$. Difference $=20$.
- **Fast way:** $8000(0.05)^2=20$. **Answer: $20$.**

### 4. Compound half-yearly
**Question:** Find the amount on $4000$ at 10% for one year, compounded half-yearly.
- **Step by step:** Each half-year rate is 5%; apply it twice: $4000(1.05)^2=4410$.
- **Fast way:** Two periods, each with multiplier 1.05. **Answer: $4410$.**

### 5. Calculate depreciation
**Question:** A $50,000$ machine loses 10% of its value each year. Find its value after two years.
- **Step by step:** Year 1: $45,000$. Year 2: $40,500$.
- **Fast way:** $50000(0.9)^2=40500$. **Answer: $40,500$.**

### 6. Find the simple-interest rate
**Question:** A principal of $4,000 earns $600 simple interest in 3 years. Find the annual rate.
- **Step by step:** Rearrange $SI=PRT/100$ to make the rate the subject.
- **Calculation:** $R=\frac{600(100)}{4000(3)}=5\%$. **Answer: $5\%$ per year.**

### 7. Compound for three years
**Question:** Find the amount on $2,000 at 5% per year, compounded annually for 3 years.
- **Step by step:** Apply the 5% growth multiplier once each year.
- **Calculation:** $A=2000(1.05)^3=2315.25$. **Answer: $2,315.25$.**

### 8. Find simple interest quickly
**Question:** Find SI on $6,000 at 7.5% for 2 years.
- **Shortcut:** One year's interest is 7.5% of $6,000, or $450.
- **Calculation:** $450(2)$. **Answer: $900$.**

### 9. Compound half-yearly
**Question:** Find the amount on $10,000 at 8% for one year, compounded half-yearly.
- **Shortcut:** Each half-year earns 4%; apply the factor twice.
- **Calculation:** $10000(1.04)^2$. **Answer: $10,816$.**

### 10. Find the three-year CI-SI difference
**Question:** Find CI minus SI on $10,000 at 10% for 3 years, compounded annually.
- **Shortcut:** Compare amounts: CI amount $=10000(1.1)^3=13310$; SI $=3000$.
- **Calculation:** CI is $3,310$, so difference $=3310-3000$. **Answer: $310$.**

## Quick practice

1. Find SI on $2{,}000$ at 5% for 3 years. *(Answer: $300$; $2000(5)(3)/100$.)*
2. Find the amount on $5{,}000$ at 10% for one year, compounded annually. *(Answer: $5{,}500$; multiply by 1.10.)*
3. A $800$ item depreciates by 25% once. What is its new value? *(Answer: $600$; retain 75% of the value.)*
