## Game Action & Effect

In my previous log, I explained how I implemented the core `ActionSystem` for the entire game. In this log, I'll use the most basic *Draw Card Action* from a card game to elaborate on how it's used and why I think it's helpful.

In my code, performers and reactions take two different forms:

```csharp
IEnumerator DrawCardPerformer(DrawCardAction action){}
void DrawCardReaction(DrawCardAction){}
```

This structure must be followed. The performer is responsible for executing the actual logic of the draw card action, while reactions are other actions triggered when drawing cards.

This is the `DrawCardsGA` I created, which must inherit from `GameAction` and store the data for the number of cards to draw:

```csharp
public class DrawCardsGA : GameAction
{
    public int Amount { get; set; }
    public DrawCardsGA(int amount)
    {
        Amount = amount;
    }
}
```

The quantity is passed in the constructor, but as I mentioned, it only contains data, not logic.

To better utilise the `ActionSystem`, I used a unique architecture—a **system-based architecture**. In this architecture, everything in the game has its own system: like `CardSystem` handles drawing cards and tracking all cards in hand; all card-related game actions are processed here; `ManaSystem` handles all mana; `LotSystem` processes all lots; `TurnSystem`(actually named as TurnController) controls game turns.

The benefit of this architecture is that it doesn't matter whether cards are drawn due to card effects or automatically at turn start—the processing method remains the same. This is exactly what I wanted in a card game.

In the card script:

```csharp
if (ActionSystem.Instance.IsPerforming) return;
DrawCardGA drawCardGA = new();
ActionSystem.Instance.Perform(drawCardGA);
```

First, check if the action system is running, and if so, return. This ensures card interaction is only possible when no actions are running. Then create the draw card game action and call the perform method to hand it over to the action system.

But I still need an object to execute the actual logic of this action, which is where the systems come into play. For this, I have `CardSystem.cs`, which contains an object that executes the card drawing method:

```csharp
Card card = Instantiate(cardPrefab, spawn.position, Quaternion.identity);
Tween tween = card.transform.DOMove(hand.position, 0.5f);
yield return tween.WaitForCompletion;
```

This is an iterator that takes the draw card game action as a parameter. Internally, it instantiates the card and moves it to the appropriate position in the hand. By the way, I use `DOTween` to move objects.

That's the entire execution part. In this case, there's no data in `drawCardGA`, so it's not used here. The execution part needs to be attached to the action system when enabled, and detached in the disable method:

```csharp
void OnEnable()
{
    ActionSystem.AttachPerformer<DrawCardsGA>(DrawCardsPerfomer);
}

void OnDisable()
{
    ActionSystem.DetachPerformer<DrawCardsGA>();
}
```

That's it. I used the same approach to create the `ManaSystem`, `CardsSystem`, `LotSystem`, and even the `EnemySystem` and `NPCSystem`. The entire game continues to build and enrich itself on this foundation.

Overall, this system achieves a clear and extensible chain effect system by separating data (`GameAction`) from logic (`Performer`), combined with subscription mechanisms and recursive processing. Although somewhat complex, once built, it can stably handle various complex interactions.

### Modular Project Architecture

Based on the modular composition of the game, I've organised the entire file structure in a completely modular fashion. This architecture reflects the system-based design philosophy and ensures clear separation of concerns throughout the project.



Project Structure Overview:

```
Assets/
├── Scripts/
│   ├── Creators/          # Object creation and factory patterns
│   ├── Data/              # ScriptableObjects and data containers
│   ├── Effects/           # Visual and gameplay effects
│   ├── Extensions/        # Utility extensions and helper methods
│   ├── GameActions/       # All GameAction implementations
│   ├── General/
│   │   ├── ActionSystem/  # Core action-reaction system
│   │   ├── Controller/    # Game flow controllers
│   │   └── Util/          # General utilities
│   ├── Models/            # Data models and business logic
│   ├── NPC/
│   │   ├── Dialogue/      # Dialogue system components
│   │   └── System/        # NPC behaviour systems
│   ├── Systems/           # All game systems (Card, Mana, Turn, etc.)
│   ├── UI/
│   │   └── Views/         # UI components and views
│   └── Data/              # Additional data management
├── Cards/                 # Card assets and resources
├── Lots/                  # Auction lot assets
└── Media/                 # Audio, textures, and other media
    ├── Cards/
    └── Lots/
```

The MainScene follows the same modular principle:

```
MainScene
├── SETUP/                 # Core scene setup
│   ├── Main Camera
│   ├── Directional Light
│   ├── Config            # Game configuration
│   └── EventSystem
├── UI/                    # User interface hierarchy
│   └── Canvas
├── VIEWS/                 # Game object views
│   ├── CardView
│   ├── Background
│   ├── HandView
│   ├── PileViews
│   ├── DropArea
│   ├── EnemyView
│   └── PlayerView
├── SYSTEMS/               # All active game systems
│   ├── TestSystem
│   ├── CardViewHoverSystem
│   ├── ActionSystem       # Core action processor
│   ├── EnemySystem
│   ├── CardSystem
│   ├── MatchSetupSystem
│   ├── Interactions
│   ├── EffectSystem
│   ├── ManaSystem
│   ├── GAInstalerSystem   # GameAction installer
│   ├── TurnController
│   ├── BitSystem
│   ├── LotSystem
│   └── MatchResultSystem
└── CREATORS/              # Object creation and management
    ├── CardViewCreator
    ├── NPCs/
    │   ├── Enemy
    │   ├── Helper
    │   └── NPCdialogueController
    ├── Player
    └── PlayerModel
```

This modular structure perfectly complements the ActionSystem architecture. Each system operates independently while communicating through GameActions, creating a clean, maintainable codebase where new features can be added without disrupting existing functionality. The clear separation between data (GameActions), logic (Systems), and presentation (Views) ensures that the game remains extensible and bug-resistant as it grows in complexity.
