# CHIMERA, with Arabic

A physically modelled voice synthesizer that runs in your browser: every sound comes from a
simulated airway (lungs, vocal folds, throat, mouth, nose), not from recordings. This build adds
Modern Standard Arabic: type Arabic in **Speak** or **Sing**, with or without tashkeel.

نسخة من CHIMERA تتكلم وتغني بالعربية الفصحى. اكتب نصا عربيا في Speak أو Sing، بالتشكيل أو بدونه.

- It needs a secure (https) page for its audio, which this site is.
- **AR** in the language buttons gives Arabic examples.
- The voice is cleaner and less breathy than the first builds: the vocal folds close with a short
  leak-shut tail, and their turbulence follows each airflow pulse.
- **تشكيل**, beside the other buttons when the box holds Arabic, fills the vowel marks into the box
  so you can check and fix them before playing.

## Credits and licence

CHIMERA is by Jameson Hodge, released under the MIT licence (`LICENSE` in this folder); the
original is at github.com/jamesondh/chimera-vocal-synth and chimera.audio. The Arabic front end and
its diacritizer were added by Quantum Billing in the fork github.com/Quantum-Billing-Company/chimera-vocal-synth
(branch claude/project-thread-q9kmf4), under the same licence.

Bundled files keep their own licences: the CMU Pronouncing Dictionary (`data/CMUDICT-LICENSE.txt`),
the Mandarin readings (`data/MANDARIN-PINYIN-LICENSE.txt`) and the fonts (`fonts/`). The Arabic
diacritizer was trained on the cleaned Tashkeela data of Fadel et al. (MIT) and on FLEURS sentences
(Google, CC BY 4.0) voweled by CATT (Abjad AI, Apache 2.0).
