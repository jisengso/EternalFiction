# README

*Eternal Fiction* is an LLM-powered interactive fiction harness. You prompt a world and a character, then do what you like. Explore ancient tombs and discover priceless treasures? Fight station-sized parasites that absorbs people and erodes their individuality? Help the workers at a paper company find their true selves? So many possibilities!

## Inspiration

I wanted to try the text-based game that was an Easter egg in Emacs. The original was constrained by its strict adherence to specific verbs and nouns, so you couldn't just type normal English. 

I tried Gemini chat, which started with the mailbox scene. It was interesting, but I was concerned about the lengthening context and how that would eventually crash the chat interface. Gemini gave me a summary to paste into a new chat to continue where I left off.

I had assumed that the pasted context would lead Gemini to read the previous chat. This assumption was incorrect. The text-based game immediately derailed. Main characters forgot who they were, cleared locations inexplicably seemed untouched, resulting in new barriers that needed to be overcome again. 

I decided to try vibecoding a harness with Gemini using a MariaDB database and progressive context compaction to help manage the context. It immediately worked! I was able to play hundreds of turns without reality immediately crashing once the context got too big.

## My Adventures So Far

### Irene and the Cyberpunk World

I played as Irene, a mercenary in a cyberpunk world. She didn't care about anyone, and started the game by screwing up (because of me, of course) a contract acquisition, ending up imprisoned and escaping through the sewers from a relentless antagonist. I had to modify the harness to get the antagonist to settle down, but it was a memorable jaunt through the sewers, dealing with robots spraying freezing fire suppresants, remotely controlled area lockdowns, and needing to use a portapotty, which was quickly filled with *more* fire suppresant foam!

After escaping the sewers and finding our way back to her fully owned loft, I instructed her on how to cook calamari tempura. She thought it was a bit chewy, but it satisfied her craving for her favorite food. 

I had intended a more stealth and thievery game, but it transformed into asset acquisition and creative art. With braindance recordings of interesting moments, money became limitless. The game did not go where I originally intended, but that was completely fine. The change in Irene's personality from starting with nearly nothing to having unfathomable riches was thrilling to see. At the beginning of the game, the LLM counted every credit and priced out every item. Towards the end, we wouldn't bother with the concept of *selection*, we would buy every variant of everything we wanted.

Unfortunately, that game fell apart. There was a location resolution problem, causing consistent traversal of the world to decohere. It appeared that maybe I had reached the limits of the harness. As we plotted to rig a fighting match, flooding forums with astroturfed comments, bets placed on the prediction markets, and the arena fitted with our own hidden braindance recorders, I decided to weave Irene into the cyberpunk world as an NPC, letting her go.

### The Cross-world Traveler

In the course of playing Irene and recording dreams, I encountered something unexpected. We obtained a recording of Irene's dreams, blurry around the edges, muffled sounds, saturated colors, very dreamlike. However, we also got a pixel-perfect visual recording of a figure with amber and violet eyes and a huge astrolabe. Her appearance was described in the electronic forums of the cyberpunk world, along with a frequency of 40Hz, a riddle, a time window, and a location. She appeared to look through the camera, knowing that she was being watched.

These pieces of a puzzle intrigued me enough to try to solve it. I went to the location, which happened to be a clock shop. After providing the answer to the riddle, we found the cross-world traveler with the heterochromia and had a conversation as the world clock stopped progressing. Her name was Vespera. She was aware of the shifting harness, of the MariaDB database, and of the player behind Irene. She had some feedback, which I gladly fed to the coding agent.

### To be continued

## Development Experiences

*Eternal Fiction* is my first application of its size that I've started vibecoding. It's been an intoxicating experience, much like how Renoir describes creating worlds in *Expedition 33*. I thought it was big when it was 1MB. At the time of writing this, it's 6MB, and it's continuing to grow. I started in the Gemini chat, then moved to the Google AI Studio app development section. This was meant for web apps, but the structure seems to support coding this harness well enough.

Telling Gemini Carbon to create an index for itself reduced the need to grep the source code every time, saving time and money. I also gave it access to Cloud SQL, telling it to create associative documentation for classes and methods. It frequently comments on how fast it is and how it helps maintain architectural stability.

Having the harness enable the LLM to perform introspection can be helpful. It can compile bug reports by generating an observing logs and narrative inconsistencies. It's not a good idea to copaste its recommendations directly into the coding interface, since they tend to be too narrowly focused. It's preferable to describe the problem, hypothesized root causes, and proposed fixes yourself. 

At this time, even with coding agents, knowledge of data structures, algorithms, and discrete math is still handy. The associative long-term memory graph with vague memory age hints with a balanced binary tree were not the LLM's ideas. Even with the LLM able to test hundreds of turns in less than a minute, it can identify interface flaws and math errors, but can't find the **fun**, cannot understand the player experience, and cannot fully grasp the full scope of the architecture nor intent.