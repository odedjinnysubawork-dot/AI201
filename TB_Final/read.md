# TB GA SVM NB: Speaking Script (Experiments, Discussion, Conclusion)

Dec 17, 2026 · @Caezar Suba

## How to use this

This is a speaking script for your three parts of the TB deck: Experiments (slides 8 to 10), Discussion (slide 11) and Conclusion (slide 12). It is written the way people talk, so read it aloud once and change any phrase that doesn’t sound like you. Total length is about 7 to 8 minutes.

| Part | Slides | Time |
| --- | --- | --- |
| Experiments | 8, 9, 10 | about 4 min |
| Discussion | 11 | about 2 min |
| Conclusion | 12 | about 1 min |

Lines in \[brackets\] are stage directions, not words to say. Every number is the same as in the paper and on the slide, so you can glance at the slide and not memorize digits. Say “about” where the script does.

## Experiments (slides 8 to 10)

**Slide 8: In-domain performance**

&#91;Move to slide 8\]

Okay, so now the experiments. I’ll start with the in-domain results, where we train and test inside the same hospital, using five-fold cross-validation.

Let’s look at Shenzhen first, the bigger dataset. Naive Bayes with the GA-selected features gets about 0.895 AUC, and with all features it gets 0.869. So here GA helps a little. But for the SVM it goes the other way: all features give 0.888, and GA gives 0.879.

Montgomery looks similar. NB goes from 0.657 to 0.675 with GA. The SVM with all features is at 0.786, which is better than the GA version at 0.767.

So the first takeaway is that GA doesn’t win everywhere. Whether it helps depends on the classifier and on the hospital. And one warning: Montgomery has only 138 images, so those numbers move around a lot.

**Slide 9: Cross-hospital performance**

&#91;Move to slide 9. Point at the bar chart.\]

This is the part that matters most for our question: what happens when the model meets a hospital it has never seen.

Let’s start with training on Montgomery and testing on Shenzhen. Here the all-feature models are clearly better. The SVM gets 0.877 with all features, but only 0.770 with GA. For Naive Bayes it’s 0.803 against 0.764. So GA made things worse in both cases.

Now the other direction, Shenzhen to Montgomery. GA raises the NB AUC from 0.591 to 0.629, which looks like a win. But look at sensitivity: it’s zero. The model calls every single image normal at the threshold it carries over. For the SVM, the AUC is actually below 0.5, and GA pushes it from 0.464 down to 0.423. Below 0.5 just means the ranking is flipped.

&#91;Point at the gap table\]

This table shows the gap between in-domain and cross-hospital AUC. GA makes the gap smaller in three of the four cases. That sounds good, but look at the Montgomery to Shenzhen rows. The gap shrinks because the cross-hospital AUC went down, not because it got better. So a smaller gap isn’t the same as better transfer.

The threshold results make the same point. With all features, the SVM trained on Montgomery catches almost every TB case, sensitivity 0.999, but specificity is only 0.058. It calls almost everything TB. And a random subset of the same size as the GA subset often does as well or better. For the SVM going Shenzhen to Montgomery, random gets 0.568 and GA gets 0.423.

**Slide 10: GA comparisons and stability**

&#91;Move to slide 10. Point at the paired AUC chart.\]

To check these differences properly, we ran a paired bootstrap with 2,000 resamples. Comparing GA with all features, the only positive result is NB from Shenzhen to Montgomery, plus 0.047, and its interval stays above zero. The other three comparisons are negative, and both SVM comparisons have intervals below zero.

Against random subsets, GA isn’t consistently better either. It’s worse for the SVM from Shenzhen to Montgomery, better for NB from Montgomery to Shenzhen, and the rest include zero.

Then stability. If we run the GA again with a different seed, the subsets overlap only about 0.29 to 0.34 by Jaccard similarity. Between hospitals it drops to about 0.14 to 0.17. So the GA keeps picking different features. Some features come back often, but I wouldn’t call them TB markers.

&#91;Pause.\] That leads into the discussion.

## Discussion (slide 11)

&#91;Move to slide 11\]

So what do these results actually tell us? Mainly that the effect of GA depends on the classifier and on which direction you transfer. It isn’t a general fix.

We also saw that a smaller AUC gap can sit next to a lower AUC at the target hospital. That’s why we report both numbers and don’t use the gap alone.

Why might this happen? One reason is that the two hospitals really do look different to these features. When we compared feature distributions, 65 of the 128 feature and class comparisons had a standardized mean difference of 0.8 or more. That’s a big shift. It doesn’t tell us the cause, though. It could be the equipment, the patients, or how the images were prepared.

The second reason is the stability result from before. The GA picks different subsets each time, so it may be fitting the quirks of the source hospital and not something specific to TB.

We also tried to rescue the zero-sensitivity result. We tested NB with no calibration, sigmoid and isotonic calibration, and three different source-only threshold rules. None of it helped. Sensitivity stayed at zero, and the AUC even dropped, for GA-NB from 0.629 to 0.564 with sigmoid and 0.539 with isotonic.

Now the limits. We only have two hospitals, and Montgomery is small, 138 images. We used three seeds. The bootstrap only resamples test images, so it doesn’t capture the variation from retraining. Handcrafted features can miss anatomy, and the calibration test was only done on NB. Also, 28 of the Shenzhen images were resized in a slightly different way from the rest, and we didn’t measure whether that matters. And of course there’s no clinical validation, so this is a research prototype and not a diagnostic tool.

## Conclusion (slide 12)

&#91;Move to slide 12\]

So, to answer our question: no, GA feature selection did not consistently improve cross-hospital generalization for the SVM or for Naive Bayes. The effect changed with the classifier and with the transfer direction.

The clearest evidence is Montgomery to Shenzhen, where the all-feature models won. The one positive case is NB from Shenzhen to Montgomery, where AUC went up a little, but sensitivity was still zero at the transferred threshold, so it’s not useful in practice.

Our takeaway is that GA on its own is not enough to make a model robust across hospitals. For future work we’d want more hospitals, bigger external test sets, more seeds, preprocessing that respects anatomy, like lung segmentation, and feature selection that is built to target transferability directly.

Thank you. We’re happy to take questions.

## Likely questions

**The AUC is above 0.5 but sensitivity is zero. How?** AUC measures how well the model ranks TB above normal across all thresholds. Our threshold comes from the source hospital (Youden’s J). On the new hospital the scores shift, so that fixed threshold sits above every TB image and everything is called normal.

**What does an AUC below 0.5 mean?** The source model’s decision function ranks the target hospital’s images in roughly inverted order. It’s a sign of strong shift, not a coding bug.

**GA shrinks the gap in three of four cases. Isn’t that a win?** Only if the cross-hospital AUC stays high. In Montgomery to Shenzhen the gap shrank because the cross-hospital AUC fell (SVM 0.877 to 0.770, NB 0.803 to 0.764).

**Why compare with random subsets?** To check whether using fewer features alone explains any gain. GA did not beat a random subset of the same size consistently.

**Why handcrafted features and not deep learning?** The study is about feature selection, which needs explicit features to select from. A deep model is a sensible next step and is listed under future work.

**Can you say this holds for TB detection in general?** No. There are only two hospitals, one of them with 138 images, and no clinical validation. We claim only that GA alone did not guarantee transfer here.

## Paper vs slides consistency

Every number on slides 8 to 12 matches the paper’s tables, with no contradictions. I compared each figure, and the checks below are the ones that matter for your parts.

| Item | Paper | Slides | Match |
| --- | --- | --- | --- |
| In-domain AUC, Shenzhen (NB all / GA; SVM all / GA) | 0.869 / 0.895; 0.888 / 0.879 | slide 8, same | Yes |
| In-domain AUC, Montgomery (NB all / GA; SVM all / GA) | 0.657 / 0.675; 0.786 / 0.767 | slide 8, same | Yes |
| Montgomery to Shenzhen AUC (SVM, NB; all vs GA) | 0.877 vs 0.770; 0.803 vs 0.764 | slide 9, same | Yes |
| Shenzhen to Montgomery AUC (NB; SVM) | 0.591 to 0.629; 0.464 to 0.423 | slide 9, same | Yes |
| Sensitivity / specificity of all-feature SVM, M to S | 0.999 / 0.058 | slide 9, same | Yes |
| Absolute gap table (8 values) | Table gap | slide 9 table, same | Yes |
| Paired bootstrap deltas and which CIs exclude zero | Table paired | slide 10, same | Yes |
| Jaccard across seeds and across hospitals | 0.289 to 0.341; 0.169 NB, 0.142 SVM | slide 10, same | Yes |
| Domain shift, | SMD | at least 0.8 | 65 of 128 |
| NB calibration AUCs (GA-NB, all-feature NB) | 0.629, 0.564, 0.539; 0.591, 0.528, 0.511 | slide 11, same | Yes |

**Differences in emphasis, not errors**

- Slide 12 leaves out three conclusion points the paper makes: GA reduced the gap in three of four comparisons, the subsets were unstable, and calibration did not fix the zero sensitivity. The script covers the first two on slides 9 to 10 and the third on slide 11, so nothing is lost when you speak.
- The paper lists the non-uniform preprocessing (772 images pre-resized, 28 resized in the pipeline) as a limitation. Slide 5 mentions it, but slide 11 does not. The script says it aloud under limits.
- The paper’s discussion says GA “worsens AUC” for SVM from Shenzhen to Montgomery. Because the SVM AUC there is below 0.5 for every condition, the script describes it as a flipped ranking and avoids calling it a real loss of useful performance.

I did not re-run the notebook. This check compares the paper and slide text to each other, and earlier I matched the paper’s tables to your notebook outputs.
