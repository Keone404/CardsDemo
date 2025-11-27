## Experiment Execution and Data Acquisition

With the NPC system and game core completed, my research entered its most critical phase – validating the impact of "intelligent behaviour perception" on player experience through controlled experiments. This section documents the experimental design rationale, implementation process, and how we captured those difficult-to-quantify experiential differences through multi-dimensional data. I invited three participants with diverse gaming backgrounds, whose differences helped me test how NPC behaviour performs across various player types, with all participants anonymised for privacy:

**P01 Mr Zhang, 23, male, hardcore gamer**
Extensive experience across various game genres, routinely dedicates three to four hours daily to gaming. Approaches games by almost instinctively understanding rules from a code-level perspective.

**P02 Ms Gao, 23, female, non-gamer**
Rarely plays games normally, only engaging with highly popular casual titles. Less proficient with computer operations, barely qualifies as a gamer.

**P03 Ms Lin, 27, female, casual gamer**
Plays various games during leisure time. While not a gaming expert, games form a meaningful part of her lifestyle.

This research was conducted in accordance with the ethical guidelines of the University of the Arts London, and the study protocol received formal approval from the appropriate institutional ethics review board. All participants provided informed consent prior to their involvement.

The experiment employed a between-subjects design, where each participant experienced all four NPC conditions across two gaming sessions. Each session featured both an opponent NPC and a helper NPC, though whether they were scripted or AI-like wasn't disclosed:

**Scripted Helper** - S-H; **Scripted Opponent** - S-O; **AI-like Helper** - A-H; **AI-like Opponent** - A-O

I collected four types of data to form a reasonably complete chain of evidence.

Background behavioural data extracted through game scripts provided objective behavioural metrics during gameplay, including:

- **Strategy Shift Frequency**: Number of bid adjustments exceeding 20%, reflecting how frequently players altered strategies due to NPC behaviour
- **Card Usage Count**: Number of cards used per game, indicating players' willingness to explore strategies
- **Resource Volatility**: Standard deviation of fund usage, measuring players' risk tolerance and strategic dynamism

The IEQ Immersion Scale utilised established immersion metrics to quantify subjective experience, with players self-rating after gameplay (0-5 points):

- **Focused Attention**: Degree of player concentration, 0 being difficult to focus, 5 being highly focused
- **Temporal Distortion**: Illusion of time passage, 0 being time dragging, 5 being time passing quickly
- **Emotional Engagement**: Intensity of emotional response to game events, 0 being indifferent, 5 being excellent experience

Behaviour perception ratings and IEQ share the same source, but IEQ is used to measure players' subjective sense of immersion, while behaviour perception assess players' subjective perceptions of the NPC.

- **Perceived Intelligence**: How intelligent participants believe the NPC to be, 0 being not intelligent at all, 5 being highly intelligent
- **Low Predictability**: How predictable participants find the NPC's behaviour, 0 being highly predictable, 5 being highly unpredictable
- **Competitive Pressure**: Degree of competitive pressure experienced, 0 being relaxed experience, 5 being intense pressure
 
Semi-structured interviews directly addressed specific research questions through guided conversation.

Specific data and interview results can be viewed on this GitHub, with analysis conclusions presented in the paper – I won't elaborate further here.

Overall, the experiment proceeded quite smoothly, though it certainly had limitations: the small sample size restricted statistical power, but as exploratory research, it still yielded positive outcomes. Through this experiment, I could finally answer that initial question: scripted simulations of intelligent behaviour can indeed create vivid, perceptive NPC impressions in players' minds, which directly translate into deeper immersion, stronger strategic interaction, and richer emotional experiences.
