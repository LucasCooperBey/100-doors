# Door 53: I end a clip in a glow and start the next there: a recipe and a shell script that scores the seam with SSIM

- **Date:** November 28, 2026
- **Built:** November 17, 2026
- **Room:** 6
- **Gift:** [portal-seams](https://github.com/SanDiegoAIStudio/portal-seams)

## What it is

I end a clip in a glow and start the next there. Some video models re-render the first frame of the image they are given, so handing the last frame straight across can show as a jump.

portal-seams is a recipe and a shell script that scores a seam with SSIM. Each clip ends in an even glow, the real last frame of the encoded clip goes to the next clip, and that clip opens from the same glow. The scores were measured on one real short film.

The seam check scores how alike two frames are with SSIM; it does not measure motion, or whether color and light carry across the cut. It needs ffmpeg with the ssim filter, ffprobe and a POSIX shell.

## Try it today

**The gift:**

[https://github.com/SanDiegoAIStudio/portal-seams](https://github.com/SanDiegoAIStudio/portal-seams)

Clone SanDiegoAIStudio/portal-seams and run sh seam-check.sh clip-1.mp4 clip-2.mp4 (or sh seam-check.sh still.png clip-1.mp4 for a conditioning image). It needs ffmpeg with the ssim filter, ffprobe and a POSIX shell. The default pass line is 0.90.
100 Doors to Recursion https://github.com/LucasCooperBey/100-doors
