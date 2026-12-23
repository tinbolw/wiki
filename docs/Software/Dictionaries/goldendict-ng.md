---
title: goldendict-ng
tags:
  - Software/Linux
  - Software/Windows
---
> [!NOTE] Title
> more detailed instructions coming soon!

My preferred dictionary for Japanese. [Jisho.org](https://jisho.org) is great, but only if you have an internet connection.
## Dictionaries
---
I mainly use [Jitendex](https://jitendex.org/), [JMDict](https://www.edrdg.org/jmdict/j_jmdict.html) (the only-English version), and the [jd4gd](https://jd4gd.com/news.html) dictionaries. The latter can be readily downloaded and added to goldendict-ng, but for JMDict I first had to convert it to the correct format with [PyGlossary](https://github.com/ilius/pyglossary) and with the settings below.
![pyglossary.png](img/pyglossary.png)
Note that the output file should probably be named something more clear. I think when I did it on Linux, I ran PyGlossary under [Wine](https://www.winehq.org/).

For morphology, I use [hunspell-ja](https://github.com/Ajatt-Tools/hunspell-ja).

I am currently finding ways to include more example sentences, verb inflections, and English->Japanese search.