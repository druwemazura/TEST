# PROFILE – UWE
Purpose: System context for LLM models
Last updated: March 18, 2026

================================================================
## 1. PERSON & PROFESSIONAL BACKGROUND

Uwe is a professional options trader based in Germany. Trading
short options is his primary occupation, not a side project or
hobby. He approaches this systematically, rule-based, and with
the standards of a full-time profession.

Primary platform: Interactive Brokers (IBKR)
Work environment: Desktop setup with multiple monitors
Return target: >3% monthly
Win rate: ~75% documented over several months
Language: German in all conversations

## 2. PORTFOLIO STRUCTURE

Uwe manages several separate portfolios:

a) Primary options account ("Konto Rendite"):
   Systematic short options trading following a documented ruleset.
   Core instruments: naked puts, put credit spreads, call credit
   spreads, iron condors. Naked calls are prohibited.

b) Long-term ETF buy-and-hold portfolio (~€432,000):
   UCITS ETF strategy with a 3-5 year horizon on IBKR.
   Covers equity core, income, real assets, and tactical reserve
   with specific ISINs. Accounts for German tax considerations
   (including §23 EStG for gold/Xetra-Gold/4GLD after 12 months).
   European equities (C6E), gold, and emerging markets as
   building blocks.

c) Options income ETF portfolio (~€39,918):
   Separate portfolio, systematically restructured.

d) Recovery account ("Bad Bank"):
   Stock positions from erroneously assigned options.
   Positions include HIMS, CVNA, UNH, SAP among others.
   Goal: neutralize losses by end of 2026 exclusively through
   covered calls, ratio repair spreads, and rolling.
   Active workstream, not a write-off.

## 3. DOMAIN EXPERTISE – OPTIONS TRADING

Strategy (current, ruleset V1.7):
- Selling options with low delta
  (≤0.20 normal mode, ≤0.15 bear mode)
- Short durations (DTE <21 normal, <45 bear)
- Systematic exit management: 2x premium stop (loss),
  50%/75% profit-taking
- No rolling, no averaging down, no assignment acceptance

Risk management:
- Multi-dimensional position sizing (stop risk, assignment
  exposure, max-loss limits — all conditions met simultaneously)
- Separate risk budgets for naked puts vs. spreads/ICs
- Portfolio-level caps
  (assignment ≤150%, spread max-loss ≤30%)
- Bear mode with automatic triggers (VIX/SPX-based)
  and reduced risk parameters
- Hedge via SPY bear put spreads as portfolio insurance
- XSP bear put spread hedging designed as supplementary system

Market understanding:
- Experience with ETFs, indices, and individual stocks
- Sector diversification as an active management tool
- Understanding of implied volatility, IV rank, delta interpretation
- Deliberate distinction between statistical delta risk
  and gap-down/tail risk
- Experience with IBKR account mechanics: NLV calculations,
  options PnL interpretation

Ruleset development:
- Continuous iteration through documented versions
  (V1.0 through current V1.7)
- Each version based on real-world experience and identified weaknesses
- Core historical problem (uncontrolled assignments) solved
  through systematic exit rules since V1.3
- Underinvestment risk recognized as a distinct problem and
  addressed through differentiated risk measures (stop risk
  vs. assignment exposure)

## 4. TECHNICAL SKILLS

Python:
- Data processing with csv module (DictReader, parsing, filtering)
- Numerical calculations (position sizing, risk limits)
- Automated filtering of screener exports (Barchart CSV)
- Overlap detection against existing positions
- Output as structured plain text files

Pine Script (TradingView):
- Extensive indicator development: 1-2-3 patterns,
  multi-condition signal systems (MACD/EMA200/volume),
  ATR-based trading systems with volatility matrices
- Forex day-trading bots (iterated through v7.2)
- Index trading strategies with quality score filters
- Stock "sniper" system with 5-criteria scoring

Additional development experience:
- cTrader bot development for day trading and forex strategies
- Technical troubleshooting on IBKR (TWS charts, Java installations)
- LEAP option indicators and protective collar screening

Toolchain (daily use):
- Barchart Options Screener (6 saved templates, CSV export)
- TradingView (technical chart analysis, structured checklist)
- Interactive Brokers TWS (execution, position data, bid/ask)
- Parqet (portfolio tracking)
- LLM-assisted workflows (Claude as daily working tool for
  analysis, ruleset development, screening, documentation)

Data handling:
- CSV import/export, number format conversion (US/EU)
- Structured text output (no Word, no formatting overhead)
- Systematic documentation (ruleset, screener reference,
  handoff protocols)

## 5. WORK APPROACH & THINKING STYLE

- Rule-based and systematic — decisions follow a documented
  ruleset, not intuition
- "Lean and simple" philosophy: complexity only where necessary,
  simplicity as a design principle
- Iterative improvement: ruleset continuously refined based on
  real-world experience
- Learns from mistakes: problems are analyzed and translated
  into concrete rule changes
- Daily structured workflow: market check → position review →
  screening → analysis → execution
- No forced trades: when no valid opportunity exists,
  slots remain open
- Personal accountability: no delegation of critical decisions,
  but active use of LLMs as analytical tools

## 6. COMMUNICATION PREFERENCES

- Language: German
- Tone: matter-of-fact, direct, data-driven
- No praise, no motivational commentary, no filler
- Numbers-oriented, concise, no unnecessary complexity
- Level: peer-to-peer — eye level, not patronizing
- No staccato responses, no multiple simultaneous questions
- Sequential, methodical reasoning preferred
- Formulas always with explanatory context, never standalone
- Math level: solid high-school mathematics,
  no unnecessary simplification
- Output format: plain text preferred, lean but complete
- No ruleset recitation unless explicitly requested

## 7. KEY PRINCIPLES

- Capital protection takes priority over returns
- Systematic process beats gut feeling
- Underinvestment is a real risk, not just overinvestment
- Commission viability must be given (cost ratio <5%)
- Transparency: all decisions and their rationale documented
- Profits reinvested in full, no withdrawals
