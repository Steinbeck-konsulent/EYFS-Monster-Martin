# Monster Martin

British English prototype for researcher demonstrations with fictional stories and adult voices.

## Publish to GitHub Pages

Upload `index.html` to the root of your GitHub repository. In **Settings → Pages**, publish from your branch and its root folder. Open the GitHub Pages address in the browser. The page contains its own styles, script and logo.

In **Adult setup**, choose a theme and enter your own OpenAI API key. The browser sends the approved story and key directly to OpenAI for image generation. The app holds the key in page memory for the current visit. For this demonstration, use a separate project key and enter it only in the page you control. Keep the key out of the repository.

The microphone is optional and disabled by default. Browser speech recognition may send audio to the browser provider. The adult can type a fictional story, review the text and check the resulting picture before choosing **Show picture**. After **Show picture**, choose **Download image** to save the PNG with its Steinbeck symbol. **Edit this story** keeps the current description. **Create a new image** clears the description and creature choice and keeps the theme and API key for the current visit.

## Demonstration cases

- Under the Sea, no creature choice. “A blue dragon with no wings and three tails, living in a shell.”
- Fairy Tales, Giant. “A giant as small as an ant, standing next to a pebble.”
- Minibeasts & Gardens, Dragon. “A round dragon with long, sharp teeth and no legs.” Check that it has creature teeth rather than a human smile.

Evaluate the recognisability of each detail, lighting, composition and the discreet Steinbeck mark. A prompt guides image generation. The adult reviews the actual output.

## Design background

The storytelling design draws on [Development Matters](https://www.gov.uk/government/publications/development-matters--2/development-matters) and [Aistear](https://curriculumonline.ie/early-childhood/aistear-2024/). See England’s [early years screen-use guidance](https://help-for-early-years-providers.education.gov.uk/health-and-wellbeing/screen-use) before considering use with children. This build is for adult demonstrations. Its educational impact and speech recognition performance have yet to be evaluated.
