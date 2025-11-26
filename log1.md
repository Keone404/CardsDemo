## Background

Ever since I was a child, I've been particularly fond of video games. To me, they were never just a way to pass the time, but more like a gateway to another world. I always hoped to encounter "smarter," more human-like NPCs in these worlds – characters who could understand my actions, respond to my emotions, and make me truly believe in that world's existence, allowing me to comfortably escape into it.

But NPCs in reality have always been a bit of a let-down. Most are like set pieces, standing in place repeating the same few lines and animations. Even in acclaimed "open-world" masterpieces like *Red Dead Redemption 2*, if you play long enough, you realise the NPCs' behaviours and dialogues ultimately have boundaries. The moment I realised I wasn't interacting with a living person but a collection of pre-set scripts – that sense of immersion just shattered. It made me start thinking: what *should* a truly "living" NPC be like?

Over the past decade, studios from Rockstar to Bethesda, to CD Projekt and Larian, have all strived to create more free-form NPCs. By writing more branching narratives and complex scripts to offer players more choices, these efforts have undoubtedly enriched game storytelling. But ultimately, this remains "predictive" design – developers must anticipate what players might do and write corresponding reactions in advance. No matter how much this method is refined, it cannot overcome its inherently "finite" nature; it merely pushes the boundary a bit further.

It wasn't until the recent rapid development of AI technology that I found renewed hope. When I saw NVIDIA's AI NPC demo last year, I was genuinely stunned. The NPCs could not only converse via a language model but also change their behaviour and attitudes in real-time based on what the player said. This kind of AI-driven behaviour generation felt much closer to being "alive" than simple text responses. At that moment, I felt that my childhood dream of interacting with "truly living" NPCs might actually be within reach.

![Screenshot 2025-11-26 155948](https://git.arts.ac.uk/user-attachments/assets/1249a630-2909-4468-a28a-7fb35b0f7057)
(In this video, the NPC doesn't just chat with the influencer; it genuinely acts like a restaurant waitor, preparing corresponding dishes based on the order!)

While everyone discusses "what will happen to game worlds when that day finally comes," I started thinking about another question: before that day arrives, I want to know what my feelings would be in such a world?

### Research Exploration

I want to explore the impact of intelligent NPC behaviour on player experience through this project. But honestly, fully AI-driven NPC systems are still quite technically challenging. I've seen videos on YouTube where people integrated LLMs into NPCs in *The Elder Scrolls V: Skyrim*, allowing players to have generative conversations with them – indeed, after ChatGPT's release, many modders tried embedding AI into their favourite games. But after looking into their development processes, I realised that with my financial and hardware constraints, undertaking a similar project as a research platform simply wasn't feasible. I felt quite lost during that period.

Fortunately, after several weeks of literature review, I found a viable approach.

During the first few weeks, I immersed myself in various academic papers and game design documents, trying to understand the current state of the field. While reading the technical documentation for the *Façade* project, a statemen suddenly struck a chord:

```
"True interactive storytelling requires characters that can understand and respond to the player's emotional state."
```

It dawned on me that NPC "intelligence" isn't just about behavioural complexity; more importantly, it's about the ability to perceive and respond to the player's emotional state. I had been stuck in a mindset that demanded NPCs become truly intelligent, but perhaps I could create a lightweight NPC, still scripted, but controlled by an extensive library of conditional responses, much like in *Red Dead Redemption 2*, making this complex scripted NPC *behave* as if it were AI-driven. As long as this "AI-like NPC" could create a noticeable difference in player experience compared to another simply crafted NPC, I could conduct this research.

Next, I carefully analysed the technical details of NVIDIA's AI NPC demo. These NPCs could not only hold conversations but also interact genuinely through speech and behaviour, achieving a shift from fixed scripts to adaptive, data-driven responses. This made me start thinking about how to simulate this "adaptive response" using a scripted system within current technical constraints. I then discovered that Larian Studios employed a layered response mechanism – NPCs not only react to the player's direct commands but also adjust their current behaviour based on past interaction history. This design philosophy showed me the possibility of achieving "intelligence-like" responses under limited technical conditions. This concept seems like common sense – "Of course intelligent NPCs should be capable of this?!" But thinking back, even ChatGPT's performance in maintaining context during conversations is often unsatisfactory. Enabling NPCs to incorporate context would definitely be my entry point for creating "AI-like" NPCs using scripts.

Through this research, I gradually clarified my direction: rather than pursuing fully autonomous AI NPCs, which remains technically very challenging, I should focus on designing a response system that creates the "illusion of intelligence." As demonstrated by Walton in *AI Dungeon*, sometimes appropriate technical constraints can spark more creative design solutions.

Based on these findings, I began constructing my research framework. I decided to use a comparative experiment method, having the same group of players experience both traditional scripted NPCs and AI-like NPCs, aiming to investigate through quantitative data and qualitative analysis:

- First, how does an NPC's responsiveness affect player immersion? Are players more likely to become invested in the game world if responses are more timely and contextually fitting?
- Second, how does the NPC's display of "understanding" affect trust building? When an NPC seems to "grasp" the player's intent, are players more willing to rely on them?
- Third, does the impact of intelligent behaviour on player experience differ based on NPC type (e.g., hostile, ally)?

This research process made me understand that what matters isn't how advanced the technology is, but how to make players feel the NPC's "aliveness" through clever design. "The best NPCs aren't the smartest ones; they are the ones that feel most real to the player."
