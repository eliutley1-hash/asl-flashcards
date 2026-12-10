# ASL flashcards

Free flashcards for practicing the ASL alphabet, the numbers 1 to 10 and I Love You with your webcam.

Each card shows a sign and a picture of the hand shape. Hold your hand up to the camera and copy it. When it reads the sign, the card turns green and gets checked off. After the last card it quizzes you with no pictures, and you can press Hint if you get stuck.

Use it here: https://eliutley.com/asl

## A note first

I'm hearing, and I've known ASL since I was a kid. Both of my dad's parents are Deaf. I built this as a free way for friends, and anyone else, to practice the basics. Language should be free, so this is free too, and I'm not selling it.

This is a practice tool, not a teacher. It learned the signs from my own hand, so it gets some wrong, and the alphabet is only a small part of ASL. To really learn it, learn from Deaf teachers, like [Gallaudet University ASL Connect](https://gallaudet.edu/asl-connect/) or the [National Association of the Deaf](https://www.nad.org/).

## Run it yourself

It's one HTML page with no build step. Serve the folder with any static server and open it in a browser:

```bash
git clone https://github.com/eliutley1-hash/asl-flashcards.git
cd asl-flashcards
python3 -m http.server 8000
```

Then open http://localhost:8000. The camera needs `localhost` or `https`.

Your camera stays on your device. Nothing is recorded or uploaded.

## How it reads your hand

- Hand tracking is [Google MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker), loaded from a CDN.
- `asl-app/data.json` holds hand shapes as 3D points (21 per frame), scanned from my hand. It has no photos.
- `asl-app/model.js` compares your hand to those points and picks the closest sign. J and Z are matched as strokes you draw in the air. 10 needs a side to side shake.

## Credits

- Hand drawings: the [Gallaudet ASL chart](https://commons.wikimedia.org/wiki/File:Asl_alphabet_gallaudet.svg) on Wikimedia Commons, public domain.
- Photos for 1 to 5: Mario Carneiro on Wikimedia Commons ([1](https://commons.wikimedia.org/wiki/File:1@BackForward.jpg), [2](https://commons.wikimedia.org/wiki/File:V@BackForward.jpg), [3](https://commons.wikimedia.org/wiki/File:3@BackForward.jpg), [4](https://commons.wikimedia.org/wiki/File:4@BackForward.jpg), [5](https://commons.wikimedia.org/wiki/File:5@BackForward.jpg)), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), rotated and cropped. The edited copies in `asl-app/hands/1.jpg` to `5.jpg` are shared under the same license.
- I Love You photo: [Rodasmith, cut out by MagentaGreen](https://commons.wikimedia.org/wiki/File:ASL_ILY@Side-PalmForward_(Cut_out).jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), cropped. The edited copy in `asl-app/hands/ILY.jpg` is shared under the same license.

## License

The code is MIT (see LICENSE). The pictures keep their own licenses, listed above.
