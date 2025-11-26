## NPC系统开发

当游戏的核心系统基本搭建完成后，我终于要开始实现这个研究项目最关键的部分——创造能够模拟智能行为的NPC。经过前文提到过得研究分析后，我认为基础的脚本npc和类ai的高级脚本npc的区别在于他们的行为逻辑。基础npc是接收数据做出对应行为，是：接受-行为的循环，而类ainpc则是接受-感知-决策-行为。因此如何让类ai做出感知-决策这两步呢？

首先我制作了`PlayerModel`这个核心数据源：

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

这个脚本通过极简单的读取玩家竞拍资金数值与拍品的实际价值的比例，来判断玩家的玩法是否具有攻击性，并且读取玩家的胜率来间接判断玩家当前的心态。通过这个脚本来存储玩家当前的大致画像，再将该画像传输给npc系统，借此来完成感知这一步。这个感知不止会影响对手对玩家的判断，也会影响助手的想法。对手可以凭借这个判断来改变打法，或是通过言语攻击来改变玩家心态，而助手则可以通过这个判断来决定当前应该是给建议，鼓励，或是教学。并且助手还可以通过`FollowRate`这一额外维度判断玩家对于他话语的反应，而做出更多的反应。

在感知后需要Npc做出决策，这一部分其实很简单，就是一个连线加填空的过程，在两个`npcsystem`中:

```csharp
if (winner == Bidder.Player)
{
    int[] patternsForWin = { 2, 3, 4, 7, 10, 11 };
    pattern = patternsForWin[Random.Range(0, patternsForWin.Length)];
}
```

通过多行的`if`选择代码，首先从玩家模型中获取当前的游戏风格、状态和趋势词，然后在条件内随机选择不同的句式模式来组合出自然的对话。这些句式在system中也是通过预测式脚本来编写的，我通过“脑测”编写了在玩家可能做出的行动下npc应该作何反应（鉴于我们的游戏规则简单的情况下，玩家能做出的行为确实被控制在了可以预测的数量下）。

```csharp
case 0: return $"I see you're {styleWord} today. {reactionWord}";
case 1: return $"You seem {styleWord} again this round. {reactionWord}";
case 2: return $"So, you're feeling {styleWord} tonight. {endingWord}";
```
我为两个npc都编写了十数个句式，然后分别为两种npc角色创建了词库，当npc做出了决策会从对应的词库中挑选对应的单词组合对话。每一个词库都包含十数个类型的，每个类型数十个单词，这和起来就形成了上百个单词的词库，我正式通过这个上百个单词的词库，来模拟生成式语言模型，一个Tiny Language Model（TLM）。

![931686d944558a8af7bd07797ebebb0f](https://git.arts.ac.uk/user-attachments/assets/161ba501-bd32-4aef-a57f-e20abdfa9445)

决策完后的输出就非常容易理解了，但是在开发过程中还是出现了一些问题，其中一个就是我原本的设计是玩家在竞拍投入资金是的犹豫会造成npc的一些列的反应，但是我只设计了条件，没有设计限制，这导致了在犹豫的时候npc们会疯狂的输出，不停地向你说各种各样的话。

为了避免NPC说话过于频繁或同时说话，我实现了一套时间感知系统，这个系统通过一个计时器、冷却时间和优先级管理，让npc说话慢下来以防止对话轰炸，同时可以在玩家没有任何行动是自主的开始闲聊，并且通过优先级，让npc不会打断自己的对话。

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

这个计时器让NPC在玩家没有行动时（6-15秒随机间隔）有35%-40%概率自主闲聊，同时检查是否已有对话在进行，避免重叠。

```csharp
if (Time.time - lastBidAdjustSpeakTime < bidAdjustCooldown) return;
lastBidAdjustSpeakTime = Time.time;
if (Random.value > bidAdjustTalkProbability) return;
```

当玩家频繁操作时，这个冷却系统确保NPC不会对每个动作都做出反应，2.5秒的冷却期加上概率过滤有效防止了对话轰炸。

```csharp
    isInStrongDialogue = true; // 设置强对话标志
    StartCoroutine(ClearStrongDialogueFlagAfterDelay(1.5f));
```

通过`isInStrongDialogue`标志，系统在重要对话期间暂时抑制闲时对话，1.5秒的延迟确保关键信息完整传达，NPC不会用自己的闲聊打断自己。

### 个性差异的设计

两个NPC有着完全不同的对话风格：对手通过aggressiveStyles（激进风格）、cautiousStyles（谨慎风格）、balancedStyles（平衡风格）、reactionWords（反应词）等特征来完成评论、分析、施加心理压力等功能，而助手则通过rulePhrases（规则解释）、tipPhrases（提示）、comfortPhrases（安慰）、analysisPhrases（分析）等特征来实现分析、建议、安慰、教学。

同时在句式以及词库上做出做明显的区分，比如对手话语会像

```
"Playing it safe?"
"Still cautious, I notice."
```

而助手会像

```
"Your pacing feels measured today. That's perfectly fine."
"Preserving your coins can be a wise long-term strategy."
```

这样的提示建议。

在完成这一步我找了几个朋友先做了一下内部测试，通过他们的反馈可以看出，相较于完全没有任何决策的脚本npc来说，尽管这样的类ainpc并没有很聪明，但是仍然让玩家感受到被npc特殊关照了。有这样的强烈对比就能证明这样能行。
