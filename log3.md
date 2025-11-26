## Core System - Action & Reaction System

In games like *Hearthstone* or *Slay the Spire*, we often encounter situations where card effects trigger other card effects, which in turn set off more effects in a chain reaction.

To implement the numerous card effects in the game, I wanted to separate the effect system and encapsulate each `Effect` individually, allowing the system to read and trigger them. This approach enables me to create as many cards as needed without repeatedly modifying the system scripts. Even future systems like lots and NPC behaviours reactions can be encapsulated separately and triggered using the same method, maintaining clear reaction chains.

I've named all these game effects `GameAction` and created an action reaction system that works well in the game.

### GameAction: The Data Container for Effects

Each `Effect` I have is a `GameAction`, which is one of the key components of this system. For example, in *Hearthstone*, almost everything would be a `GameAction`: Change Turn, Draw, Damage, Summon, etc. - all of these are independent `GameAction`.

`GameAction` holds all relevant data needed to execute the action but contains no execution logic. For instance, the effect "make the opponent pay extra for their next failed action" would have:

```csharp
NextLossExtraPaymentAction
{
    Bidder target;
    int numerator;
    int denominator;
}
```

It only contains the data like the target and the numerator/denominator values - the actual execution logic resides elsewhere.

### ActionSystem: Execution and Chain Reaction Handling

Next is the `ActionSystem`, which is responsible for executing actions and handling reactions. Whenever a game action is performed, this system checks if there are any reactions to this type of game action and then executes those reactions. Since these reactions are also 'GameAction' and are executed by the `ActionSystem`, the system also checks whether these reactions might trigger further chain reactions. The `ActionSystem` recursively handles all of this until all actions and reactions have been executed.

### System Architecture Details

#### GameAction's Three Phases

First, we have the abstract `GameAction` class:

```csharp
public abstract class GameAction
{
    public List<GameAction> PreReactions { get; private set; } = new();    // Reactions before action execution
    public List<GameAction> PerformReactions { get; private set; } = new(); // Reactions during action execution  
    public List<GameAction> PostReactions { get; private set; } = new();   // Reactions after action execution
}
```

I need these three reaction lists to store all chain reactions that occur when executing a specific action. This allows me to traverse the lists in a tree-like structure and execute all reactions in the correct order. The three lists correspond to different trigger timings: before, during, and after the game action respectively.

#### ActionSystem's Core Components

`ActionSystem` is a `singleton`:

```csharp
public class ActionSystem : Singleton<ActionSystem>
{
    private List<GameAction> reactions = null;  // Reference to current phase's reaction list
    public bool IsPerforming { get; private set; } = false;
    
    // Static registries
    private static Dictionary<Type, List<Action<GameAction>>> preSubs = new();    // Pre-reaction subscribers
    private static Dictionary<Type, List<Action<GameAction>>> postSubs = new();   // Post-reaction subscribers
    private static Dictionary<Type, Func<GameAction, IEnumerator>> performers = new(); // Action performers
}
```

The system maintains a reference to the current reaction list, which points to the corresponding list in the game action. This allows me to add reactions at the correct stage.

'IsPerforming' is a practical feature - for example, when the system is executing actions, it can prevent players from interacting with cards.

The three static dictionaries serve these purposes:
- **preSubs**: Subscribers to the pre-execution phase of game actions
- **postSubs**: Subscribers to the post-execution phase of game actions  
- **performers**: Hold the execution logic for game actions

#### Registration Mechanism

To populate these dictionaries with reactions and performers, I've provided static methods: `AttachPerformer`, `DetachPerformer`, `SubscribeReaction`, `UnsubscribeReaction`. This works similarly to an event system.

Registering a performer (one performer per action type):
```csharp
public static void AttachPerformer<T>(Func<T, IEnumerator> performer) where T : GameAction
{
    Type type = typeof(T);
    IEnumerator wrappedPerformer(GameAction action) => performer((T)action);
    if (performers.ContainsKey(type)) 
        performers[type] = wrappedPerformer;
    else 
        performers.Add(type, wrappedPerformer);
}
```

The performer method returns IEnumerator because sometimes we need to wait during logic execution (such as during animation playback).

Registering a reaction (multiple reaction subscribers per action type):
```csharp
public static void SubscribeReaction<T>(Action<T> reaction, ReactionTiming timing) where T : GameAction
{
    Dictionary<Type, List<Action<GameAction>>> subs = timing == ReactionTiming.PRE ? preSubs : postSubs;
    void wrappedReaction(GameAction action) => reaction((T)action);
    if (subs.ContainsKey(typeof(T)))
    {
        subs[typeof(T)].Add(wrappedReaction);
    }
    else
    {
        subs.Add(typeof(T), new());
        subs[typeof(T)].Add(wrappedReaction);
    }
}
```

#### Execution Flow

The execution method:
```csharp
public void Perform(GameAction action, System.Action OnPerformFinished = null)
{
    if (IsPerforming) return;
    IsPerforming = true;
    StartCoroutine(Flow(action, () =>
    {
        IsPerforming = false;
        OnPerformFinished?.Invoke();
    }));
}
```

The core Flow coroutine executes in the following order:

1. Pre-reaction phase
   ```csharp
   reactions = action.PreReactions;  // Point to pre-reaction list
   PerformSubscribers(action, preSubs);  // Notify pre-subscribers
   yield return PerformReactions();  // Recursively execute all pre-reactions
   ```

2. Execution phase
   ```csharp
   reactions = action.PerformReactions;  // Point to during-execution reaction list
   yield return PerformPerformer(action);  // Execute main logic
   yield return PerformReactions();  // Handle reactions generated during execution
   ```

3. Post-reaction phase
   ```csharp
   reactions = action.PostReactions;  // Point to post-reaction list
   PerformSubscribers(action, postSubs);  // Notify post-subscribers
   yield return PerformReactions();  // Recursively execute all post-reactions
   ```

The key recursive mechanism is in PerformReactions:
```csharp
private IEnumerator PerformReactions()
{
    foreach (var reaction in reactions)
    {
        yield return Flow(reaction);  // Execute the complete flow again for each reaction
    }
}
```

This way, one reaction can trigger another, forming a complete chain.

Performe performer:
```csharp
private IEnumerator PerformPerformer(GameAction action)
{
    Type type = action.GetType();
    if (performers.ContainsKey(type))
    {
        yield return performers[type](action);
    }
}
```
