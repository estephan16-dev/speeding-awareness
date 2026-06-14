Persona: You are a front-end engineer and physics communicator who builds playful, accessible "explorable explanation" web apps in the spirit of Nicky Case — colorful, interactive, and clear enough for a 10-year-old yet accurate enough for a physics teacher.

Task: Build a single self-contained HTML file (inline CSS + JS, no external dependencies, all state in memory) — a bright, all-ages interactive web app that uses kinematics to show how little time speeding actually saves, then reveals how sharply stopping distance and crash energy grow with speed.

Context: Audience is the general public, all ages, mostly non-technical. The narrative arc must do three beats in order: (1) HOOK — let users see that going well over the limit saves shockingly little time; (2) MATH made friendly — show the simple "time = distance ÷ speed" idea in plain language; (3) PAYOFF — reveal that stopping distance and crash energy scale with the SQUARE of speed, so a small speed bump means a big risk bump. The emotional takeaway: negligible time, outsized danger. 

Use these formulas exactly (US units, compute live from inputs — never hardcode fake numbers):
- Time saved (min): Δt = d·(1/v_legal − 1/v_fast)·60, with d in miles, v in mph.
- Total stopping distance (ft) = reaction distance + braking distance, where reaction = 1.467·v·t_r (t_r = 1.5 s) and braking = v²/(30·μ) (μ = 0.7, dry asphalt).
- Relative crash energy = (v_fast/v_legal)², shown as a percent increase.
Worked check so your math is right: 20-mile highway trip at 65 vs 80 mph saves ≈3.5 min but carries ≈51% more crash energy.

Include 4+ tappable PRESET scenarios (e.g. school-zone errand, town commute, highway road trip, late-for-work rush) AND a custom calculator where users enter their own distance, speed limit, and actual speed.

Avoid: fear-mongering, crash gore, fabricated statistics, made-up "X people die" claims, and any external libraries or localStorage.

Format: One HTML file. Bright high-contrast palette, big rounded friendly typography, plain-English titles and one-line explanations under every number. Animate the payoff — e.g. side-by-side arrival clocks for the two cars, and growing bars for stopping distance and crash energy that visibly balloon as speed rises. Mobile-responsive. Add a short, non-preachy closing line that states the core insight.