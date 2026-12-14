# Do Explicit Racial Appeals in Political Advertising Matter? (The Threat Study)

Parker Cullen · PLAP 4180 · University of Virginia · Fall 2026

## About the study

On October 2nd, 2026, Mike Rogers ran the attack ad, *Threat*, claiming that Abdul El-Sayed’s “family was linked to the Muslim Brotherhood and Al-Qaeda.” The 30-second political advertisement in the 2026 Michigan Senate race pictured El-Sayed next to Osama Bin Laden with an AK-47.

Former Obama speechwriter Jon Favreau describes the two styles of racial appeal in political advertisements (explicit vs. implicit racial appeals) as the bullhorn zone and the dog whistle zone. Favreau argues that racial appeals in political advertising are only effective in the dog whistle zone. Once viewers perceive the racial appeal, the message enters the bullhorn zone and becomes taboo. This research addresses which prediction holds today: Favreau’s Dog Whistle Theory or Valentino’s 2018 theory that explicit appeals are no longer rejected.

## Research question

Is there a statistically significant difference in racial attitudes toward Muslim Americans between viewers of political advertisements with explicit racial appeals and viewers of political advertisements with implicit racial appeals?

## Hypotheses

In the Threat Study, I hypothesized that individuals exposed to political advertisements with explicit racial appeals would:

- **(H1)** be less likely than individuals exposed to advertisements with implicit racial appeals to display racial prejudice after viewing the advertisement;
- **(H2)** recognize the racial prejudice in the advertisements more frequently than individuals exposed to advertisements with implicit racial appeals; and
- **(H3)** have lower support, on average, for the candidate whom the advertisement supports than individuals exposed to advertisements with implicit racial appeals.

## Research design

The study is a survey experiment conducted on Qualtrics with 152 University of Virginia student participants who were randomly assigned to watch one of three thirty-second videos:

1. the real *Threat* advertisement targeting Abdul El-Sayed in the 2026 Michigan Senate race,
2. a remake of the *Threat* advertisement containing only implied racial appeals, and
3. a nature video (control).

Participants completed a pre-treatment survey to record potential confounding variables, such as gender and political orientation. After watching the assigned video, participants completed a questionnaire designed to gauge racial prejudice. Responses to the seven statements were averaged into a single prejudice score, with five statements reversed so that higher scores always indicate greater prejudice. The Cronbach’s alpha of the seven statements was α = .72. This measures internal consistency, how consistently responses to the statements move together.

To test whether the survey results supported my three hypotheses, I conducted a Welch t-test to compare the average responses of the explicit and implicit treatment groups. Additionally, I conducted an ANOVA across all three treatment groups to test whether the groups, including the control, differed on each outcome, beyond simply comparing the explicit and implicit groups. After conducting the Welch t-test, I ran a robustness test to confirm that the results did not differ across liberal-leaning (1–4 score) and moderate/conservative-leaning (5–10) participants. Seven participants failed the attention check; removing their responses did not change the results (p = .41 for H1).

## Results
Average responses by video condition

| Outcome (1–5) | Explicit (n = 51) | Implicit (n = 49) | Control (n = 52) | Explicit vs. implicit |
|---|---|---|---|---|
| Prejudice toward Muslim Americans (H1) | 2.31 | 2.22 | 2.43 | p = .38 |
| Video portrayed Muslim Americans negatively (H2) | 3.35 | 3.29 | 1.56 | p = .80 |
| Support for Mike Rogers (H3) | 1.65 | 1.65 | 1.88 | p = .97 |

The survey findings do not support any of the three hypotheses. Viewers in both the explicit and implicit ad groups showed no statistically significant differences in perceived prejudice, recognition of racial messaging, or candidate support. Interestingly, participants in the implicit ad group showed significantly less prejudice than the control group (p = .03).

These findings support the possibility that ads in the bullhorn zone no longer backfire, as Valentino et al. (2018) propose.

## Code

I conducted these tests in Python in a Google Colab notebook, with coding assistance from Claude Opus 5.5. The notebook posted in this repository, contains the ANOVAs, Welch t-tests, Cronbach's alpha measure, Cohen's d, robustness checks, as well as visualizations of the survey results. 

The notebook: [Do_Explicit_Racial_Appeals_Matter_.ipynb](Do_Explicit_Racial_Appeals_Matter_.ipynb)

## Data

To maintain the confidentiality agreement with survey participants, raw survey data is not published or available.

## References

Freedman, P. (2026, October 14). Dog Whistle Zone vs. Bullhorn Zone Lecture. PLAP 4180, University of Virginia. 

Mendelberg, T. (1997). Executing Hortons: Racial crime in the 1988 presidential campaign. The Public Opinion Quarterly, 61(1), 134 -157.

Valentino, N. A., Hutchings, V. L., & White, I. K. (2002). Cues that matter: How political ads prime racial attitudes during campaigns. American Political Science Review, 96(1), 75-90. https://doi.org/10.1017/s0003055402004240

Valentino, N. A., Neuner, F. G., & Vandenbroek, L. M. (2018). The changing norms of racial political rhetoric and the end of racial priming. The Journal of Politics, 80(3), 757-771. https://doi.org/10.1086/694845
