# Trust the bar-width trend evidence twice as much

The trend level (`strategy/trend-level.js`) reads which of the market's two
non-stress variance levels rules from the width of the bars, and hands each
hour a share (`TRUST`) of the resulting log odds that the market trends to the
drift-phase posterior. Neighbouring hours repeat much of the same evidence, so
the share is small; this change raises it from 0.025 to 0.05, letting the
width signal move the phase weights — and with them the drift estimates —
more strongly. Nothing else changes.

Why: on the public samples the width signal looks underweighted. The gain is
a plateau, not a point: TRUST 0.035, 0.05 and 0.075 all improve on the head,
while 0.012 does not.

Public-sample backtest (tools/backtest.mjs, 32 paths, in-sample): candidate
Sharpe 6.77 against the head's 6.70, a gain of about 0.07 at a return
correlation of about 0.999 with the head, mean gross 0.549, turnover about
1.00x the head's, and the gain still positive (about 0.06) at twice the
trading costs. Positive on both 16-path halves and on even/odd halves. The
same samples mirrored and started 48, 96 and 168 hours later also all gain
(about +0.02 to +0.05). This is a small gain, honestly reported; whether it
clears the check's margin on fresh paths is for the check to decide.
