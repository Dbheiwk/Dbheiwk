<img src="assets/header-portrait.svg" alt="Daniel Bernadiner. I build iOS apps and quantitative investment tools." width="100%">

I build things. I founded [Orator](https://theoratorapp.com), an AI public speaking coach used by hundreds of people, built a 13F investment engine as a quantitative developer, and ship websites for small business clients. I grew up in Misgav, Israel, and won a Science Olympiad along the way.

**[Website](https://personal-site-gamma-blond.vercel.app)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/daniel-bernadiner-31323a2ba/)** &nbsp;·&nbsp; **[Email](mailto:daniel.bernadiner@outlook.com)**

<br>

## Quant research

### Conviction engine
<sub>Quantitative Developer at Build & Grow Alpha · Feb 2026 to Aug 2026</sub>

A factor model that reads the SEC 13F filings of a curated panel of fund managers, scores every stock on two axes, and builds three model portfolios. I built the engine and the backtest harness, then tested whether the signal survives the 45 days it takes for filings to become public.

<p align="center"><img src="assets/conviction-scatter.svg" alt="Conviction vs Consensus scatter of 405 stocks from the 2025 Q4 run" width="680"></p>

**The model.** *Conviction* measures how hard the managers who own a stock are betting on it, scaled down by $(1 - \lambda f_i)$ where $f_i$ is the share of holders trimming. *Consensus* measures how many managers agree. Stocks are ranked on a blend and sized in proportion to score inside a 1% to 7% band:

```math
\text{Score}_i = w_C\cdot \text{Conviction}_i + w_S\cdot \text{Consensus}_i
```

```math
w_i = \text{clip}\left(\frac{s_i}{\sum_j s_j},\ 1\%,\ 7\%\right)
```

**The test.** Signal quality is the information coefficient: the rank correlation between this quarter's score and next quarter's return, with a t stat across quarters.

```math
\text{IC}_t = \rho_{\text{Spearman}}\left(\text{Score}_{i,t},\ r_{i,t+1}\right)
```

```math
t = \frac{\overline{\text{IC}}}{\sigma_{\text{IC}}/\sqrt{T}}
```

<sub>Backtest: 10 years (2015 to 2026), 1,992 filings, 50 managers</sub>

<table>
  <tr>
    <th align="left">Entry</th>
    <th align="center">Mean IC</th>
    <th align="center">t stat</th>
    <th align="center">Top 20 CAGR</th>
    <th align="center">Universe CAGR</th>
  </tr>
  <tr>
    <td>Buy at quarter end <sub>(hindsight)</sub></td>
    <td align="center">+0.043</td>
    <td align="center"><b>+2.68</b></td>
    <td align="center"><b>16.7%</b></td>
    <td align="center">14.6%</td>
  </tr>
  <tr>
    <td>Buy after the 45 day filing lag <sub>(tradeable)</sub></td>
    <td align="center">+0.022</td>
    <td align="center">+1.30</td>
    <td align="center">12.9%</td>
    <td align="center">14.9%</td>
  </tr>
</table>

**The finding.** The signal is statistically real and stable across both halves of the decade, but it is priced in by the time 13Fs are public. I recommended repositioning the engine as a screening and crowding risk tool rather than an alpha source. Getting a clean answer meant fixing the data first: detecting stock splits from share count jumps, rescaling 1,342 filings caught in the pre 2023 switch from thousands to dollars, and reading EDGAR's paginated filing history.

<sub>Python · pandas · lxml · pytest · SEC EDGAR</sub>

<br>

## Apps

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <img src="assets/orator-home.webp" alt="Orator home screen" height="340"><br><br>
      <b><a href="https://theoratorapp.com">Orator</a></b><br>
      <sub>iOS · AI · Founder</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <img src="assets/tact-demo-poster.jpg" alt="Tact home screen" height="340"><br><br>
      <b>Tact</b><br>
      <sub>iOS · RevenueCat Shipaton 2026</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <img src="assets/elan-home.webp" alt="Élan home screen" height="340"><br><br>
      <b>Élan</b><br>
      <sub>iOS · AI wardrobe</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">AI public speaking coach used by hundreds of people. Scores pace, filler words, clarity and pronunciation, coaches you in real time, and teaches a 186 lesson curriculum. I built the app and backend and run pricing, ads and growth.<br><br><sub>SwiftUI · FastAPI · PyTorch · Whisper · Supabase · Docker</sub></td>
    <td valign="top">Practice hard workplace conversations out loud with a 3D character who gets defensive, concerned or relieved depending on how you handle it, then get a scored debrief. Voice replies in under a second.<br><br><sub>SwiftUI · SceneKit · Rive · Deepgram · Fly.io</sub></td>
    <td valign="top">Photograph your clothes or scan a receipt. It cuts each piece out on device, catalogs your closet, and styles full outfits from what you already own across 28 aesthetics.<br><br><sub>Swift · SwiftUI · Claude API</sub></td>
  </tr>
</table>

**Client websites.** Scoped, built, delivered and invoiced sites for Pure Life Machinery, Vineland Manufacturing and Cleanworks.<br>
<sub>Next.js · TypeScript · Tailwind · Vercel</sub>

<sub>🔒 These are private or commercial repos. Happy to walk through the code on a call.</sub>

<br>

## Experience

<table>
  <tr><td><b>Founder</b></td><td>Orator</td><td align="right"><sub>Mar 2026 to present</sub></td></tr>
  <tr><td><b>Stock Analyst</b></td><td>AlgoEdge</td><td align="right"><sub>Feb 2026 to present</sub></td></tr>
  <tr><td><b>Quantitative Developer</b></td><td>Build &amp; Grow Alpha</td><td align="right"><sub>Feb 2026 to Aug 2026</sub></td></tr>
  <tr><td><b>Web Developer</b></td><td>Freelance</td><td align="right"><sub>Jan 2026 to present</sub></td></tr>
  <tr><td><b>Business Lending Associate</b></td><td>PMF Funding</td><td align="right"><sub>Jul 2025 to Oct 2025</sub></td></tr>
</table>

<br>

## Toolkit

<img src="assets/toolkit.svg" alt="Build: Swift, SwiftUI, Python, TypeScript, React, Next.js, FastAPI, PyTorch, Postgres, Supabase, Docker. Quant: pandas, backtesting, factor models, SEC EDGAR, statistics. Finance: valuation, equity research, credit analysis, portfolio construction, Excel." width="100%">
