# Door 58: I open the chat that wrote a page: a footer that links an HTML page to the Claude Code session

- **Date:** December 6, 2026
- **Built:** November 18, 2026
- **Room:** Memory (3 of 7)
- **Gift:** [source-chat-footer](https://github.com/SanDiegoAIStudio/source-chat-footer)

## What it is

I open the chat that wrote a page. Claude Code writes reports, dashboards and notes for my own use, and later a page does not say which session produced it.

source-chat-footer is one Python file on the standard library, with a footer template beside it, and it makes no network request. When Claude Code writes or edits an HTML page, the hook reminds the session and prints one add command, and the footer goes on when the session runs it. The footer links the transcript on your disk, shows the resume command and gives the session id and the date. remove takes the footer off a page before you share it.

Pages written by a shell command or a script are not seen by the hook.

## Try it today

**The gift:**

[https://github.com/SanDiegoAIStudio/source-chat-footer](https://github.com/SanDiegoAIStudio/source-chat-footer)

Clone SanDiegoAIStudio/source-chat-footer and run bash examples/demo.sh to watch the footer go onto a sample page and come off again. It uses the Python standard library only and makes no network request.
100 Doors to Recursion https://github.com/LucasCooperBey/100-doors
