## Art Style & UI Design

After several weeks of development, the core gameplay framework was largely complete. Before beginning NPC programming, I needed to address the art direction and asset creation, as the current game elements consisted solely of text, resulting in a rather primitive visual experience.

It must be stated that all artwork used during this game's development is not entirely original; the sprites were generated through AI tools. My prompts included terms like "vintage pixel art game style", "warm colour palette", "dimly lit", along with descriptions of specific items. Therefore, this log entry also serves as a declaration regarding the use of AI-generated content, in addition to documenting the design process.

### Style Direction: A Nod to the Flash Game Era

From the early stages of development, certain visual aesthetics formed in my mind. Perhaps due to continually opting for simpler implementations during development, I kept recalling those early Flash-based web games from two decades ago. My impression of those games is one of low-resolution, rough graphics, yet brimming with a nostalgic, classic feel. It was this impression that guided me towards the current visual style.

![4e9fcefe0112a658bd9cb4ea5aff3b72](https://git.arts.ac.uk/user-attachments/assets/34d83a37-4dcc-40fb-b26b-de8d0624e2d9)

Here are the card face images and other interface elements:

![Screenshot 2025-11-26 102452](https://git.arts.ac.uk/user-attachments/assets/60d17682-c11f-4e78-ae70-821ed5fc479f)
![Screenshot 2025-11-26 190020](https://git.arts.ac.uk/user-attachments/assets/2e5fa655-ce6b-4967-9fd5-9a3e7585d8dd)

During the UI design phase, I first sketched an overall UI layout:

![8474627749a02dea1b63a09a11264f99](https://git.arts.ac.uk/user-attachments/assets/a749a701-0f8e-48c8-ad88-09071fb0214d)

The sketch roughly outlined the following: a stage for displaying the auction lot centred towards the top of the screen, a table in the centre-right position holding coins and acquired lot values, a window in the top-right corner responsible for displaying game information, and the enemy and assistant characters grouped on the left – the enemy at the top and the assistant's speech bubble in the bottom-left corner, reminiscent of most MMORPG games. However, during implementation, I realised that while this layout had a distinct game-like feel, it might not adhere to the fundamental principles of UI design – clear and legible information presentation. After several adjustments, the final layout was formed:

![Screenshot 2025-11-26 100026](https://git.arts.ac.uk/user-attachments/assets/5ea31ea1-eb65-4788-b082-1c85beb04ebe)

As shown in the final UI, the card hand area is located at the bottom. The left side remains the enemy's area, but some data – the enemy's status, the player's remaining action points, game status, etc. – has also been placed here. The right side now only contains the player's funds, the assistant, and the 'Next Round' button. This layout is certainly not the optimal solution, but it suffices perfectly well for the task at hand.

### LLM Declaration

Throughout the research process, LLMs were employed strictly as auxiliary tools under the author's close supervision. During the development phase, LLMs assisted in code debugging and generated pixel art visual assets through text prompts to ensure aesthetic consistency. In the data analysis stage, they supported the creation of statistical analysis scripts and data visualization scripts. During thesis composition, LLMs were utilized for initial draft translation and subsequent refinement of English grammar and academic writing style for English is not my first language. The core academic contributions – including research conception, research design, prototype implementation, data interpretation, scholarly argumentation, logs and essay writting and all other substantive work – remain the original contributions of the author.
