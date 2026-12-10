# Monster Martin

British English research prototype for adult demonstrations with fictional stories and adult voices.

## Open in a browser

Publish this repository from the root of `main` in GitHub Pages if it is not already enabled. Open the Pages address in the browser. The prototype uses static files and needs no Node.js on the device. Keep `index.html` and the `knowledge` folder together.

In **Adult setup**, choose the theme and enter your own OpenAI API key. The browser sends the checked story and key directly to OpenAI, using your account. The key stays in page memory for the current visit. Keep the key out of GitHub. This direct connection follows the original Dokk1 prototype. OpenAI recommends routing requests through a backend for broader deployment. [API key guidance](https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety)

## Tell and revisit a story

- Start with the story. The optional **Choose a creature** button opens a separate picker with five illustrated cards and spoken labels on selection where supported. The Earth Warden card uses the Giant guidance. **Make up your own** clears the creature choice. The pictures stay out of sight until the picker is opened. The story, microphone and picture controls stay on one screen. The adult can type the child's words. The microphone is optional and disabled by default, with British English requested from the browser. The browser provider may process audio externally. If it stops listening, use the microphone again to append to the same story. A long story is retained and a message appears if the image request would exceed the send limit.
- Each theme and creature has [its own guide](knowledge/README.md). The app loads the relevant prompt sections from those files. In a clear mismatch such as choosing Fairy and saying ‘my monster’, the adult can check which kind the child intended, or return to edit. Other ambiguous phrases may still need a manual check.
- **Word of the week** is optional in **Adult setup**. **How it works** explains how a detail in the scene can express the word. The adult reviews the result and checks whether the clue is actually visible. After revealing the picture, **Read the story together** shows the approved words and the chosen word of the week when one was set.
- **High detail** is the default in **Adult setup**. **Standard** is available for quicker trials. Check the picture in **Adult preview** before showing it. **Download image** saves a PNG with the Steinbeck symbol and a small **AI-generated** mark. **Edit this story** preserves the current words. **Create a new image** clears the words and creature selection while keeping the adult settings.

## Research checks

1. Hold the theme and a category-neutral story constant. Compare Fairy, Monster and Dragon across several attempts. Look for differences in silhouette and posture while checking fidelity to the child's details.
2. Select Fairy and enter ‘my monster has three eyes’. Check that the adult can resolve this before generation. Test a wingless, three-tailed blue dragon and check that all three tails can be seen.
3. Set the word of the week to *under*. Check that the picture contains a findable spatial clue and that it leaves the creature's described features intact. Assess the lighting, depth, teeth and watermark independently.
4. With an adult voice, dictate past five visible lines and 2,000 characters, including a natural pause. Check the last detail in the text, after restarting the microphone, and against what is sent for image generation. Try this in Safari on iPad. Record stops separately from transcription errors and missing image details.
5. Compare a story-first flow with one that shows optional figure pictures. Observe what a picture helps a participant choose and whether its specifics reappear in the story. The current build starts with a microphone symbol and keeps the optional illustrated cards in a separate full-screen picker.

[Shared foundations](knowledge/shared-foundations.md) covers the EYFS and Aistear context, the photographic reference and early image comparisons. The code tests use simulated browser and service responses. Live image quality, iPad microphone behaviour and recognition across accents and speech impairments still need testing.


## Visual supports

The design uses an action picture alongside a consistent short label. It draws on early years practice using photos or symbols to show what happens next. These picture cards are an app design choice to be tried with children and practitioners. [NHS First and Then guidance](https://www.justonenorfolk.nhs.uk/speech-and-language/understanding-language/using-visuals/first-and-then-board/) · [BCP Early Years visual prompts](https://www.bcpcouncil.gov.uk/children-young-people-and-families/information-for-early-years-and-childcare-professionals/guidance-for-working-with-children-with-send/visual-prompts-in-early-years-send-settings)

Action artwork from [Twemoji](https://github.com/jdecked/twemoji), copyright Twitter, Inc. and other contributors, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The PNG artwork is unmodified. The five creature cards are AI-generated illustrations supplied by Jeanette Steinbeck, displayed with a discreet AI-generated mark.
