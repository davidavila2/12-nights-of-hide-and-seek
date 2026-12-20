# 12 Nights of Hide and Seek

A browser-based 3D stealth game built with Three.js. You're an elf on the shelf, hiding
from the house's Christmas characters across 12 increasingly difficult nights.

Play it: https://12-nights-of-hide-and-seek.vercel.app

Single-file game, no build step — just `index.html`, Three.js loaded from a CDN.

On night-end, the game fires a couple of fire-and-forget events to a companion project,
[elf-workflow-buildathon](https://github.com/davidavila2/elf-workflow-buildathon), built
for Inngest's [12 Days of Workflows Build-a-thon](https://www.inngest.com/12-days-of-workflows).
That integration is wrapped in try/catch and never awaited, so the game works fine with
or without it.
