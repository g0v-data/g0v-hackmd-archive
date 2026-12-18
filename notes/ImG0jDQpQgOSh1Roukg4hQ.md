We thank all four reviewers for their thoughtful comments and constructive feedback. 

We are particularly encouraged that the reviewers found our work to address “a natural question and model” (Reviewer ro8k), provide “tight bounds on both communication and incentives” (Reviewer WcYg), and have strong originality and novelty (“The originality and novelty of this work is quite strong,” Reviewer kVLx). We also appreciate Reviewer 6WnU’s recognition that our construction “step by step” builds intuition for the two-round mechanism. Below, we first address several common issues raised by multiple reviewers, followed by our responses to the remaining individual questions.




**Question 1: **How sensitive is the sign-based method to the variance estimation errors?

Answer: We can consider this question from both theoretical and experimental perspectives.

From a theoretical perspective, a relative estimation error $\delta$ in the human standard deviation $\sigma_H$ results in an asymptotic MSE of $\delta^2\sigma_A^2$ and a linear regret, i.e., $ \operatorname{Regret}_{\sigma_H^2,\sigma_A^2}(f_{\mathrm{sign}}(y;\mathbf{x};\hat{\sigma}_H^2,\sigma_A^2))\sim n\lambda\delta^2 $ .
Suppose the estimated human standard deviation is $$\hat{\sigma}_H=(1+\delta)\cdot\sigma_H$$. As $$n\to\infty$$, the sign-based estimator of the AI error converges to $$\hat{\sigma}_H\cdot\frac{\eta}{\sigma_H}$$, i.e., $$\hat{\sigma}_H\cdot\mathbb{E}_{\hat{\lambda}}[T\mid n^-] \longrightarrow (1+\delta)\eta$$ . Consequently, , which yields an MSE of $$\delta^2\sigma_A^2 + o(1)$$ and a regret of $$n\lambda\delta^2+o(n)$$. Although a fixed estimation error invalidates the constant regret guarantee, both the asymptotic MSE and the coefficient of linear regret growth are quadratic in \delta.
From an experimental perspective, our results show that the sign-based aggregator performs well in the presence of variance estimation errors. Despite a mean absolute relative estimation error of \overline{|\delta|}=14.27\% in \sigma_H, the impact on MSE is relatively small.
The sample variance of human initial estimates within each task can be viewed as a proxy for the true human error variance \sigma_H^2. Our parameter estimation procedure, however, uses the sample variance from a similar task (see Lines 794–804). The table below quantifies the impact of our parameter estimation across the 64 tasks:
n experts, k AI adopters
(5,0)
(5,5)
(10,0)
(10,10)
(20,0)
(20,20)
Oracle MSE
9.596
9.996
6.240
6.906
3.924
4.714
Reported MSE
9.553
9.960
6.257
6.941
4.145
4.975
Relative change
−0.44%
−0.36%
+0.28%
+0.50%
+5.63%
+5.54%
Mean \lvert\delta\rvert
14.27%
14.27%
14.27%
14.27%
14.27%
14.27%


The "Oracle MSE" is obtained by directly using the sample variance of human initial estimates within each task (without parameter errors). The "Reported MSE" is the MSE reported in the main text (with parameter errors). Relative change is computed as (Reported − Oracle) / Oracle, from unrounded MSE values.


Question 2: How does the method perform on all 200 tasks (i.e., when human biases are close to 0, is your method still good)?
Answer: Thank you for your question. We would like to clarify that the 64 tasks selected in our original experiment correspond precisely to the setting where the human biases are close to zero (see Task Selection, Lines 776–783).
On the remaining 136 tasks, human estimates exhibit common biases ranging from 2.029 to 21.792 years, with the distribution summarized below.
common human bias $|\bar{z}_j-\theta_j|$
[2,5)
[5,10)
[10,21.792]
number of tasks
62
48
26

Our methods (both the sign-based and known-ratio aggregators) perform well when the common human bias is relatively small ( $|\bar{z}_j-\theta_j| <5$ ). However, when the common human bias is large ($|\bar{z}_j-\theta_j| \ge 10$), both our methods and the simple-average aggregator are outperformed by the follow-AI aggregator.

Question 3: Which application justifies a common AI prediction independent of human errors?
Answer: The U.S. real estate platform Zillow provides an automated home valuation service called Zestimate, which uses historical sales data and property information to generate a publicly available estimate of a home’s market value. This AI prediction is common to all property valuers and is generated without requiring their private estimates.

Question 4: Also, what if the sign preservation is violated? How sensitive is your method to that?
Answer: Our experiment answers this question. While the sign-preservation property holds for the vast majority of responses in our real-world dataset, a small fraction of responses violate this property (see Check of Sign Preservation, Lines 784–793). The experimental results show that both the sign-based and known-ratio aggregators remain effective in the presence of these violations, particularly at high AI adoption rates. These findings suggest that our proposed methods are robust to the degree of sign-preservation violations observed in the real-world data.
我感觉这个reviewer对实验的筛选机制有误读，我们保留了200个task中的64个，这64个是human estimate average closes to the truth的。


Official Review of Submission4583 by Reviewer 2Xf1
Official Reviewby Reviewer 2Xf114 Dec 2026 at 17:19 (modified: 15 Dec 2026 at 22:54)Program Chairs, Senior Area Chairs, Area Chairs, Reviewers, AuthorsRevisions
Strengths:
The motivation of this work is strong and timely. The closest prior work of Pal et al. corrects for overrepresented AI advice but requires each expert's forecast both before and after seeing the AI. This paper, on the other hand, considers amore realisitic case where the decision maker sees only final reports and cannot tell who consulted the AI, which is a very likely situation today.
The paper is clearly written and easy to follow. The model and notation are well-defined and the proofs are complete and self-contained. The intuition provided in Figure 2 was specifically helpful in setting the stage for the main ideas of the paper and made subsequent content easier to understand. 
The experimental results are qualitatively consistent with the theory. Specifically, Theorem 6 stands out as particularly strong to me because it gives an exact answer for the setting where only the ratio of AI to human error is known by concluding that no aggregator can avoid regret growing with the number of expeerts. Theorem 5 is also a valuable positive result showing that when both error variances are known, regret stays bounded no matter how many experts we add. However, I have a few questions before I conclude it to be a strong result as well. (Refer to first weakness)
Weaknesses:
The paper assumes that AI is more accurate than any single human in Section 1.1, but the authors provide no justification or supporting evidence for this assumption. Additionally, the experiment does not report whether the estimated variance ratio actually falls below one. This is important to clarify since, in my opinion, Theorems 5 and 7 depend strongly on this assumption. 
The authors acknowledge that the "model is a deliberately simple starting point" and set aside biased human errors in Section 9. Howeveer, the analysis also assumes that the AI's errors average out to zero (lines 134-135), without explaining why. Additionally, the experiment keeps only the 64 of 200 tasks where human errors are close to unbiased. No results are reported for the remaining 136, so it is unclear how the aggregators, especially the sign-based one, behave when humans or the AI are systematically biased, which is very likely in common practice. 
All experts are assumed to be equally accurate, and the decision maker is assumed to know who the experts are. While Sec. 9 acknowledges differences in how experts revise their estimates after seeing the AI, it does not mention differences in skill. It is hard to find equally skilled experts in a real forecasting crowd, and it is likely the crowd can also have a mixture of both experts and non-experts. I do not expect authors to do any analysis on this front yet since this is more like future work and will not penalize them for it. But it might be a good idea to state it as either limitation/future-work.
The paper states that the authors develop a robust aggregation framework in lines 95-96, but the evaluation criterion, worst-case regret relative to an omniscient benchmark, is taken from Arieli et al. (Sec1.1), and Sec 2 itself describes the work as applying this perspective to a new setting. The contribution would be clearer if framed as applying an existing framework to unobserved AI adoption.
Questions For The Authors:
Question 1: Following the first weakness - What were the estimated AI-to-human variance ratios in the experiment, and did they fall below one for the selected tasks? How do the authors expect the sign-based aggregator and the follow-AI result to behave when the AI is less accurate than an individual human?
Question 2: Following the second weakness - Why is the AI's error assumed to average out to zero? Do the authors have insight into how the aggregators, particularly the sign-based one, would perform on the 136 tasks excluded from the experiment and how sensitive the sign-based aggregator is to systematic human or AI bias?
Following the third weakness - Could the authors briefly comment on how their results might change if experts differed in accuracy, or if the crowd included a mix of exprrts and non-experts?
The authors argue that their aggregator needs only final reports and AI advice without market or coordination mechanisms or second-order peer predictions (Sec.2). Beyond requiring less information, why do the authors consider their approach preferable to these other approaches? 
The optimality of following the AI when no variance information is known is attributed to the possibility that the AI is arbitrarily accurate as per Sec 12.7. How would the results change if the decision maker knew only a range for the variance ratio, such as a lower bound? Could an aggregator that uses the human reports then achieve a lower regret than n+1? This is nothing against the paper, but more of a curiosity of mine.

Q1:Following the first weakness - What were the estimated AI-to-human variance ratios in the experiment, and did they fall below one for the selected tasks? How do the authors expect the sign-based aggregator and the follow-AI result to behave when the AI is less accurate than an individual human?

A1: Thank you for your question. Across the 64 experimental tasks, the estimated AI-to-human variance ratios () range from 0.773 to 7.043. The distribution is summarized below.

[0,1)
[1,2)
[2,3)
[3,4)
[4,8)
Number of tasks
5
36
11
9
3


These estimates suggest that AI is less accurate than an individual human in the majority of the experimental tasks (59 out of 64). Nevertheless, as shown in Figure 3, the sign-based aggregator performs well even in this setting, outperforming the simple-average aggregator particularly when both the AI adoption rate and the number of participants are high.

In particular, when we restrict our evaluation to the five tasks with [0,1), we observe a similar pattern to that in Figure 3, with an even larger performance gap between the follow-AI aggregator and the other aggregators. The follow-AI aggregator incurs an MSE of 57.4, whereas the MSE of the sign-based aggregator never exceeds 8.92 across all n{5,10,20} and all AI adoption counts k{0,,n}.



Q2:Following the second weakness - Why is the AI's error assumed to average out to zero? Do the authors have insight into how the aggregators, particularly the sign-based one, would perform on the 136 tasks excluded from the experiment and how sensitive the sign-based aggregator is to systematic human or AI bias?

A2: We assume that AI errors have zero mean because we expect systematic AI biases to diminish as AI capabilities and calibration improve.
When there is a common systematic human bias b0, the sign-based estimator of the AI error, \(\sigma_H\cdot\mathbb{E}[T\mid n^-]\), converges to -b as n. Consequently,
\[ f_{\mathrm{sign}}\longrightarrow y-(\eta-b)=\theta+b. \]
Thus, the sign-based aggregator asymptotically eliminates the AI error  but retains the common human bias b. Since the sign-preservation property is unaffected by systematic human or AI bias, the sign-based aggregator maintains stable performance across varying AI adoption rates. We additionally run experiments on the remaining 136 tasks, and the results support this insight.

Q3:Following the third weakness - Could the authors briefly comment on how their results might change if experts differed in accuracy, or if the crowd included a mix of exprrts and non-expert
A3: When experts differ in accuracy, a more general model would be needed to capture such heterogeneity. For example, a crowd consisting of experts and non-experts could be modeled using a mixture of Gaussian distributions, each corresponding to a different level of expertise and having a different error variance. Our modeling assumption provides a simplification by approximating the overall distribution of human estimation errors with a single Gaussian distribution, despite potential differences in individual abilities.

Q4:The authors argue that their aggregator needs only final reports and AI advice without market or coordination mechanisms or second-order peer predictions (Sec.2). Beyond requiring less information, why do the authors consider their approach preferable to these other approaches? 
A4: The key advantage of our approach is its robustness to varying AI adoption rates among human experts.

Q5:The optimality of following the AI when no variance information is known is attributed to the possibility that the AI is arbitrarily accurate as per Sec 12.7. How would the results change if the decision maker knew only a range for the variance ratio, such as a lower bound? Could an aggregator that uses the human reports then achieve a lower regret than n+1? This is nothing against the paper, but more of a curiosity of mine.



Q3来自于对discussion的误读，我们在discussion中说的是expert incorporate AI estimate的方式是异质的，而非experts在initial estimate的精度上是异质的。

Official Review of Submission4583 by Reviewer CzxW
Official Reviewby Reviewer CzxW11 Dec 2026 at 00:26 (modified: 15 Dec 2026 at 22:54)Program Chairs, Senior Area Chairs, Area Chairs, Reviewers, AuthorsRevisions
Strengths:
This paper studies an interesting and important question, i.e., how a decision maker can aggregate expert reports without knowing which reports have been contaminated by a shared AI error.
The idea of identifying a sign-invariance property is neat and interesting. Specifically, an expert's final report remains on the same side of the AI advice as their private estimate, and this paper uses this property to help the decision-maker make a decision that sort of corrects the shared AI bias. 
The authors use Brascamp–Lieb in the regret analysis of an aggregation problem, and provide a clean minimax lower bound built from two indistinguishable configurations and a mixture prior.
Weaknesses:
The benefit of the method proposed by this paper depends on the assumption that the decision maker knows the actual size of human error, which I think is quite a strong assumption. As the paper's own Theorem 6 shows, this information cannot be learned from the reports. So the variance has to come from elsewhere, as shown in Section 8, where the variance estimates there are based on participants' answers before they saw the AI. Then, if you look at the whole procedure, it will fundamentally share a similar spirit with Pal et al. (Section 1), which requires before/after data. 
I cannot see whether the result for setting one is tight. For settings two and three, the paper proves both an achievable regret and a matching lower bound (Theorems 6, 7), so those settings are fully characterized. However, for setting one, Theorem 5 only shows what the sign-based aggregator achieves without providing any lower bound. As a result, it is hard for me to see whether the "constant regret" in Table 1 is the right answer for setting one, or just a convenient construction that yields it. The authors should either derive a lower bound for setting one using the same two-configuration argument as Theorem 6, or compare against an aggregator that also uses report magnitudes and report how close it gets to the omniscient benchmark.
The experiment keeps only 64 of 200 tasks, those where the crowd's average initial guess is within 2 of the ground truth. I doubt this filter is harmless. The method only uses the count of reports below the AI advice, so it cannot distinguish an AI that is too high from a crowd that is too low. Note that in the second case, it shifts the estimate toward the biased crowd and away from the truth. The filter removes exactly the tasks with large crowd bias, so the 64 kept tasks are the easy cases and the 136 dropped tasks are where the method is expected to fail. The authors should report results on all 200 tasks, at least in the appendix, together with the omniscient benchmark so that the empirical regret can be read off.
Questions For The Authors:
In the applications you have in mind (e.g., the property valuation example in Section 1), where would the decision maker obtain the human error variance? If the answer is a set of human estimates known to be AI-free, how is this different in practice from the before/after data required by Pal et al.? 
Is the best achievable regret in setting one strictly above 1, and how far is the sign-based aggregator from it? 
What are the results on all 200 tasks, and what does the omniscient benchmark give on the same data?

Q1:Thanks for your question! In practice, the decision maker can estimate \sigma_H^2​ through offline analysis of past, comparable data in the same domain. This indeed requires AI-free data, which can be obtained either by using historical data collected before AI was adopted or by conducting a one-time controlled test where participants are not allowed to use AI. The key difference from Pal et al. is that their method requires paired pre-AI and post-AI forecasts from the same group of experts. In our approach, AI-free data is only needed to estimate \sigma_H^2​; for subsequent tasks, experts are free to use AI or not.

Q2:

Q3：
We additionally evaluate the omniscient benchmark g* on the same 64 tasks used in Figure 3. Since the participants' initial estimates are available in the dataset, we directly use them to compute g* according to Section 3. We estimate the human error variance using the initial estimates from each task and retain the AI variance estimation procedure described in Section 8.
The following table reports the MSE of g* and the range of empirical MSE ratios of the sign-based aggregator relative to g* across all AI adoption counts.
| Number of participants | n = 5 | n = 10 | n = 20 |
|:---|:---:|:---:|:---:|
| Omniscient benchmark MSE | 5.463 | 3.355 | 2.153 |
| Sign-based MSE | 9.566–9.954 | 6.253–6.917 | 4.150–4.978 |






Official Review of Submission4583 by Reviewer qdog
Official Reviewby Reviewer qdog10 Dec 2026 at 22:38 (modified: 15 Dec 2026 at 22:54)Program Chairs, Senior Area Chairs, Area Chairs, Reviewers, AuthorsRevisions
Strengths:
The method starts from an observable fact. When an expert moves a private estimate toward shared AI advice while retaining positive weight on the private estimate, the report stays on the same side of the advice. Counting reports on either side therefore gives information about the AI’s realized error even when nobody discloses adoption. Figure 2 explains the idea well, and Theorem 5 converts it into a regret bound independent of crowd size for each fixed variance ratio .
Theorem 6 is the strongest result. The authors construct two adoption patterns and noise scales that yield the same distribution of report differences. They account for the information still present in the observed advice and match the resulting lower bound with an explicit linear rule. The exact minimax value  quantifies how much is lost when only the variance ratio is known.
Weaknesses:
The transition from known to estimated noise scales is consequential. Suppose both estimated standard deviations are  times their true values, so the variance ratio is exactly correct. As the crowd grows, the sign fraction identifies the AI error  in units of the true human standard deviation. The plug-in correction then approaches , leaving an MSE floor of 
 while the oracle MSE tends to zero. Section 8 estimates the human variance from a single neighboring task, so this sensitivity bears directly on the experiment.
The experiment retains 64 of 200 photographs by requiring the mean unaided estimate to be within two years of the true age. This selects tasks where the unaided crowd already performs well. The 20,000 resamples estimate performance within those photographs. They leave uncertainty across photographs, and performance on the excluded 136 tasks, unresolved.
Questions For The Authors:
How much does the sign rule’s MSE change under a 10% or 20% error in the human standard deviation, holding the variance ratio fixed? How often do the empirical estimates give outside Theorem 5’s range?
Can you report results for all 200 photographs, stratified by the initial crowd’s bias, with paired uncertainty intervals across photographs? This would show whether the stability across adoption rates in Figure 3 extends to harder tasks.
How often do participants copy the AI’s answer exactly, and how often do they cross it? The current  convention counts an exact copy as preserving the sign whenever the initial estimate was below the advice. Does handling ties separately change the comparison?
Q1:

Q2:

Q3:
We acknowledge that our original convention treats exact copies asymmetrically. As reported in Section 8 (Lines 784–793), the sign-preservation rate, defined as the rate of responses satisfying \mathbf{1}\{\tilde{z}_i \leq y\} = \mathbf{1}\{z_i \leq y\}, is at least 90% in 168 of the 200 tasks (84%).
We separately quantify how often participants' final estimates exactly match the AI advice and how often they strictly cross it. Across all 10,930 responses, 17.18% exactly match the AI advice (\tilde{z}_i=y), while only 2.37% strictly cross it ((z_i-y)(\tilde{z}_i-y)<0). The following table reports the number (percentage) of tasks whose corresponding rate falls below each threshold.
| Rate | < 5% | < 10% | < 20% |
|:---|:---:|:---:|:---:|
| Exact matching | 11 (5.5%) | 55 (27.5%) | 135 (67.5%) |
| Strict crossing | 176 (88.0%) | 198 (99.0%) | 200 (100%) |

Furthermore, when ties in either the initial or final estimate are excluded, the sign-preservation rate is at least 90% in 196 of the 200 tasks (98%).
To examine the sensitivity of our results to tie handling, we repeat the experiment in Figure 3 under two alternative conventions: (i) excluding ties, (ii) splitting ties equally between both sides. Our main qualitative finding remains robust across all conventions. In particular, under full AI adoption n=20 and k=20  , we obtain the following results:
| Aggregator | Simple average | Known ratio | Sign-based (original) | Sign-based (excluding ties) | Sign-based (symmetric splitting) |
|:---|:---:|:---:|:---:|:---:|:---:|
| MSE | 7.610 | 5.226 | 4.978 | 5.004 | 4.786 |

Although tie handling affects the exact MSE values, the sign-based aggregator consistently outperforms simple averaging in this setting.
