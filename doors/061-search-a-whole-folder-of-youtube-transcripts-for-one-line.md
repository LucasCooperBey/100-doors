# Door 61: Search a whole folder of YouTube transcripts for one line

- **Date:** December 26, 2026
- **Built:** November 18, 2026
- **Room:** Memory (3 of 7)
- **Gift:** [corpus-grep](https://github.com/SanDiegoAIStudio/corpus-grep)

## What it is

Got downloaded transcripts of YouTube videos? Searching them for a line you remember often comes up empty.

Automatic captions chop speech into short, repeated lines. On one real talk, normal search found none of the 12-word phrases.

corpus-grep searches a folder of caption files. Give it your folder and a phrase. It rejoins the chopped lines and prints each exact second with a link that opens the YouTube video there.

It is a small script on your computer. You need Python 3 and .vtt or .srt files you already downloaded, since those hold the times. Nothing to install, no account, no key.

It matches only the exact words said. Links need the video ID in the filename.

## Try it today

**The gift:**

[https://github.com/SanDiegoAIStudio/corpus-grep](https://github.com/SanDiegoAIStudio/corpus-grep)

Clone SanDiegoAIStudio/corpus-grep and run python3 corpus_grep.py on the sample captions. Python 3 is the only requirement.
100 Doors to Recursion https://github.com/LucasCooperBey/100-doors
