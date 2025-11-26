## NPC System Development

With the core game systems largely in place, I finally began working on the most crucial component of this research project - creating NPCs capable of simulating intelligent behaviour. Following the research analysis mentioned earlier, I believe the fundamental difference between basic scripted NPCs and advanced AI-like NPCs lies in their behavioural logic complexity. Basic NPCs operate on a simple "receive data → act" loop, while AI-like NPCs follow a complete cognitive process of "receive → perceive → decide → act". So how do we implement the crucial "perception" and "decision" steps for these NPCs?

First, I created the `PlayerModel` as a core data source, which serves as the NPCs' "eyes" and "brain", responsible for observing and understanding the player's behavioural patterns:

```csharp
public void RecordBidAndResult(int playerBid, int lotValue, Bidder? winner)
{
    if (lotValue > 0)
    {
        float ratio = (float)playerBid / Mathf.Max(1, lotValue);
        ratio = Mathf.Clamp(ratio, 0f, 3f);
        if (roundsPlayed == 0) {
            bidAggression = ratio;
        } else {
            bidAggression = Mathf.Lerp(bidAggression, ratio, aggressionSmoothing);
        }
    }
    roundsPlayed++;
    if (winner.HasValue && winner.Value == Bidder.Player) { winsCount++; }
    winRate = (roundsPlayed > 0) ? (float)winsCount / roundsPlayed : 0.5f;
}
```

This system analyses the ratio between the player's bid amount and the lot's actual value to determine the player's playstyle - whether aggressive or conservative. Simultaneously, by tracking win rate changes, it indirectly assesses the player's current mental state. This script stores a general profile of the player, which is then passed to the NPC system to accomplish the "perception" step. This perception not only influences the opponent's judgement of the player but also affects the assistant's approach. The player profile impacts both the opponent's strategic adjustments (such as increasing pressure when the player appears unstable) and guides the assistant NPC in deciding when to offer advice, encouragement, or tutorial guidance.

After perception comes the NPC's response. This part is essentially a connect-and-fill process within the NPC `system`:

```csharp
if (winner == Bidder.Player)
{
    int[] patternsForWin = { 2, 3, 4, 7, 10, 11 };
    pattern = patternsForWin[Random.Range(0, patternsForWin.Length)];
}
```

Through multi-layered conditional checks, the system first extracts the current playstyle, state, and trend keywords from the player model, then randomly selects different sentence patterns within appropriate contexts to form natural, fluent dialogue. These sentence patterns are implemented through predictive scripting in the system. Through mental simulation, I analysed potential player behaviour paths and designed corresponding NPC reactions for each scenario (given the relatively simple game rules, player actions are indeed constrained to predictable quantities).

```csharp
case 0: return $"I see you're {styleWord} today. {reactionWord}";
case 1: return $"You seem {styleWord} again this round. {reactionWord}";
case 2: return $"So, you're feeling {styleWord} tonight. {endingWord}";
```

I created over a dozen basic sentence templates for each of the two NPC roles and established dedicated vocabulary banks. When an NPC makes a decision, it selects appropriate words from the corresponding vocabulary bank to fill the sentence templates. Each vocabulary bank contains dozens of types, with dozens of words per type - effectively building a micro language generation system with hundreds of words, which I call the "Tiny Language Model (TLM)".

![931686d944558a8af7bd07797ebebb0f](https://git.arts.ac.uk/user-attachments/assets/161ba501-bd32-4aef-a57f-e20abdfa9445)

The output after decision-making is quite straightforward. During development, I encountered a significant issue: the originally designed player hesitation detection system lacked constraints, causing NPCs to continuously react to every micro-action of the player, resulting in "dialogue spam".

To address this, I implemented a time-aware system:

```csharp
idleTimer += Time.deltaTime;
if (idleTimer >= currentIdleInterval)
{
    ResetIdleInterval();
    if (bubbleRoot != null && bubbleRoot.activeSelf) return;
    if (Random.value < idleTalkProbability)
    {
        SpeakIdleLine();
    }
}
```

This system ensures NPCs have a 35%-40% chance to initiate casual conversation during player inactivity (with random 6-15 second intervals), while checking existing dialogue states to prevent information overlap.

```csharp
if (Time.time - lastBidAdjustSpeakTime < bidAdjustCooldown) return;
lastBidAdjustSpeakTime = Time.time;
if (Random.value > bidAdjustTalkProbability) return;
```

When players operate frequently, the 2.5-second cooldown period combined with probability filtering effectively prevents dialogue spam, making NPC reactions more natural and reasonable.

```csharp
    isInStrongDialogue = true; // Set strong dialogue flag
    StartCoroutine(ClearStrongDialogueFlagAfterDelay(1.5f));
```

Using the `isInStrongDialogue` flag, the system temporarily suppresses casual dialogue during important conversations. The 1.5-second delay ensures key information is fully conveyed, preventing NPCs from interrupting their own important statements with casual remarks.

### Personality Differentiation Design

The two NPCs possess completely different dialogue styles and role positioning:

The opponent NPC utilises features like aggressiveStyles, cautiousStyles, and balancedStyles to achieve commentary, analysis, and psychological pressure functions. Its dialogue style is sharp and direct:

```
"Playing it safe?"
"Still cautious, I notice."
```

The assistant NPC employs features such as rulePhrases, tipPhrases, and comfortPhrases to provide analysis, advice, and emotional support. Its tone is温和 and constructive:

```
"Your pacing feels measured today. That's perfectly fine."
"Preserving your coins can be a wise long-term strategy."
```

After completing this system, I invited several friends for internal testing. The feedback was encouraging: although these AI-like NPCs aren't technically complex, players clearly perceived differences compared to basic scripted NPCs. Many testers specifically mentioned feeling that the NPCs provided them with special "attention". This contrast confirms our design direction is correct - even with relatively simple technical means, we can create intelligent experiences that make players feel understood and cared for.

This feeling of being "attended to" is precisely the core goal we're pursuing. It demonstrates that through carefully designed perception-decision systems, we can indeed create convincing intelligent NPC illusions within limited technical constraints.
