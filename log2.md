## Gamedesign & Cards Architect

This part was actually started after I had mostly finished the game framework. For the game framework part, you can refer to the next two logs.

During the days when I was thinking about what kind of game to create to support this research, I happened to be hooked on playing *Balatro*. It occurred to me that making a card game might be a good choice: lightweight, rules aren't too complex, fewer elements allow players to focus their attention on the NPCs, having competitive elements can enhance player-NPC interaction, and most importantly, just putting a few NPCs in a room for players to interact with would be sooooo boring. What I needed to figure out next was the specific rules – what kind of game to make to strengthen these advantages.

The best way to start making your own thing is to first see how others have done it. I looked into many games, like the famous *Balatro*, *Slay the Spire*, and some lesser-known ones like *Bohnanza*, *Goofspiel*, *Dominion*, etc. Comparing these games, I found their core gameplay is actually similar to rock-paper-scissors – generating a value through various complex or simple, fun or boring resource control, strategy building mechanics, and then comparing it with others.

After reading some literature on card game design, I decided to design my own game. Articles like *The Inner Workings of Card Game Mechanics* and *The Price of Cards: Resource Management Systems in Card Games* mentioned that the most important core mechanics for making a card game include: resource management (including card cost, resource types, resource acquisition and consumption mechanisms, etc.), turn-based mechanics, and player interaction. Just completing the first two mechanics can build a complete game, and the research part can be entirely dedicated to player interaction (in my context, player-NPC interaction).

When it comes to comparing values, the first idea that popped into my head was an auction – a sealed auction. Not knowing the other party's situation forces players to pay attention to everything about their opponent. Furthermore, the funds that must be consumed in an auction are the perfect element for the resource management part of game design. Then, adding various card effects to influence both sides' funds, the value of the lot, and the restriction on using cards – action points (mana) – and the basic framework of the game was set.

This game seems very simple, but it's entirely sufficient as a research platform. I told my idea to a few player friends, and with their help, roughly filled in some numbers that looked "balanced," and the game design was basically done.

**Rulebook for the game "Bidders":**

```
**Game Overview**
Bidders a two-player card game played over 8 rounds of sealed bidding. Each round, players bid for a lot with a randomly drawn value. The player with the most total value points at the end of the game wins.

**Game Setup**
- Each player begins with **20 coins** and **3 manas**.
- Each round, both players draw **5 cards**.
- Unused cards are discarded at the end of each round.

**Round Sequence**

1.  **Bidding Phase**
    -   Players secretly decide how many coins to bid.
    -   Players may also play cards from their hand by spending **manas**.
    -   Cards played and bids placed are hidden from the opponent.
2.  **Reveal and Resolve**
    -   Both players reveal their bids and played cards.
    -   Card effects are resolved.
    -   The lot will be revealed with a random **value score** within a set range.
3.  **Determine Winner**
    -   The player who bid the **higher number of coins** wins the lot.
    -   The winner gains the lot's value point and loses the coins they bid.
    -   The loser gets their bid back.
4.  **End of Round**
    -   Each player gains **1 mana** (no other automatic refresh).
    -   Remaining hand cards are discarded.

**Winning the Game**
After 8 rounds, the player with the **highest total value score** wins.
```

To be honest, I haven't had any real-life auction bidding experiences. With the help of an LLM, I brainstormed a large number of auction-related terms. I turned these terms into cards and create some effects based on the literal meaning of the terms. After all, my goal isn't to create a super fun, hit game; it's enough if this game can engage players for a few rounds to complete my research.

All cards and their effects:
[CardsDesign.xlsx](https://git.arts.ac.uk/user-attachments/files/442/CardsDesign.xlsx)

### Card Architecture

During development, I first created a `cardviewprefab` as a basic blank card view prefab. Then, using a model card script, I populate this blank prefab with content when a card is needed. Why not just make complete card prefabs directly? It's simple but important – actually, a card is an object just like the card view, but apart from the card view, it doesn't exist in the scene; it's just an object referenced elsewhere.

The card view works well for the cards in our hand, but what about the cards in the deck? We can't see them; they aren't visible in the game world, too. So why not just use card data to form a deck? If there are two identical cards in the deck, and I play a card that reduces the mana cost of other cards, now we have one original card and one with a reduced cost. This scenario is feasible for C#, but not for `Scriptable Objects`.

During development, I found that if I changed the mana cost in a `Scriptable Object`, the cost for all cards using that object would update, causing inconsistencies between card effects and descriptions, leading to bugs. Therefore, I changed the approach to eliminate the possibility of such bugs caused by similar card effects.

I created a constructor in `Card.cs`:

```csharp
public class Card
{
    public string Title => data.name;
    public string Description => data.Description;
    public Sprite Image => data.Image;
    public List<Effect> Effects => data.Effects;
    public int Mana { get; private set; }
    private readonly CardData data;
    
    public Card(CardData cardData)
    {
        data = cardData;
        Mana = cardData.Mana;
    }
}
```

The constructor accepts card data. For immutable values, the model holds a reference to the card data. For example, for `Title`, instead of setting the value, it directly returns the data's `Title` value. The same goes for `Description` and `sprite` – these things should never change. For `Mana`, the approach is different; it's set as an `int` in the constructor. Now, if the mana value changes, it only changes in this specific card instance.

In `CardView.cs`, I added a setup method that accepts a card and uses the card data to set up the card view:

```csharp
public void Setup(Card card)
{
    Card = card;
    title.text = card.Title;
    description.text = card.Description;
    mana.text = card.Mana.ToString();
    imageSR.sprite = card.Image;
    originalManaColor = mana.color;
}
```

I also kept a reference to the card and set the view's text and images in the setup method.

Through this architectural design, I successfully built a stable yet flexible foundation for the game. The card system can correctly handle various effect chains without data confusion. This provides a reliable technical platform for the subsequent NPC behavior research, allowing me to focus on exploring the differences in player experience when interacting with NPCs of varying intelligence levels. The entire system, while simple, is sufficient to support my research needs, allowing players to immerse themselves in the fun of Bidders while creating good conditions for my research data collection.
