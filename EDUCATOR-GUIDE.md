# The Investment Lab: Educator Guide

A one-page guide for using The Investment Lab in a 45–60 minute class or workshop.

**Live version:** https://rahulsharmars1988-netizen.github.io/THE-INVESTMENT-LAB/
**Suitable for:** courses in investment analysis, portfolio management, corporate finance and personal finance (BBA, MBA, B.Com, M.Com), and investor-awareness workshops.
**What students need:** a laptop or phone with a modern browser. No login, no installation.

## Suggested 50-minute session (Risk, diversification and duration)

| Time | Activity |
|---|---|
| 0–5 min | Ask the pre-class question (below). Take three or four answers. |
| 5–20 min | **Crash Survival Simulator.** In pairs, students run all three crises and record the final value of the concentrated and the diversified portfolio for each. |
| 20–30 min | **Frontier Sculptor.** Each pair builds a frontier with three assets, then adds cryptocurrency and notes how the frontier changes. |
| 30–40 min | **Bond Duration Race.** Raise the rate from 6% to 8%. Pairs record the price change of the 5-year and the 30-year bond and compare it with duration × rate change. Why is the 30-year loss smaller than duration alone suggests? (Answer: convexity.) |
| 40–50 min | Whole-class discussion using the post-class questions. Set the **Bias Detective** as homework, with a short reflection on the bias it identified. |

## Discussion questions

**Before class**
1. If you had ₹1 lakh to invest for ten years, would you put it in one stock you know well, or spread it across ten? Why?

**After class**
2. In the COVID scenario the concentrated portfolio recovered faster. Does that mean concentration was the better strategy? What would you need to know in advance for it to be the right choice?
3. A friend says long-term bonds are "safe". Using the Bond Duration Race, explain in two sentences when they are not.

## Points to make clear to students

- The crash paths are **stylised teaching data**, not historical index returns. The headline falls (Nasdaq −78%, S&P 500 −57% and −34%) are real; see [DATA-SOURCES.md](DATA-SOURCES.md).
- Asset returns, volatilities and the 0.2 correlation in the Frontier Sculptor are classroom assumptions.
- The Investor Archetype Quiz is a reflection exercise, not a validated psychological test.

## Adapting or translating

The content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and the code under MIT. You may copy, translate, adapt and share it, including for commercial teaching, as long as you credit the author.

1. Fork this repository on GitHub, or download it as a ZIP file. The whole site is a single file, `index.html`.
2. Edit the text in `index.html`. To translate, replace the English text and keep the HTML tags.
3. To use local data (for example Nifty 50 or Indian government bond yields), change the scenario arrays, asset assumptions or base yield in the script and update `DATA-SOURCES.md`.
4. Publish your version, for example with GitHub Pages.
5. Add this credit to your version:

> Adapted from *The Investment Lab* by Rahul Sharma (https://github.com/rahulsharmars1988-netizen/THE-INVESTMENT-LAB), licensed under CC BY 4.0. Changes: [describe your changes].

## Contact

Questions, error reports or ideas for co-building a simulation: open an issue in this repository or email rahulsharma.rs1988@gmail.com.
