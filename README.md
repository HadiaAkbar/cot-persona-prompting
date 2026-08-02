<style>
  :root {
    --bg: #14121f;
    --panel: #1c1930;
    --panel-2: #211d38;
    --border: #34304f;
    --text: #d9d6e8;
    --text-dim: #8b87a3;
    --before: #e2725b;
    --before-dim: #4a2c24;
    --after: #4fd1ae;
    --after-dim: #1c3a34;
    --amber: #e3b341;
    --mono: 'JetBrains Mono', 'IBM Plex Mono', Consolas, monospace;
    --sans: 'IBM Plex Sans', 'Inter', sans-serif;
  }
  * { box-sizing: border-box; }
  body { margin: 0; }
  .wrap {
    background: var(--bg);
    color: var(--text);
    font-family: var(--sans);
    padding: 32px 28px 40px;
    border-radius: 14px;
    line-height: 1.5;
  }
  .eyebrow {
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--text-dim);
    margin-bottom: 6px;
  }
  h1 {
    font-family: var(--mono);
    font-size: 21px;
    font-weight: 600;
    margin: 0 0 4px;
    color: #f2f0fb;
  }
  .sub { color: var(--text-dim); font-size: 13.5px; margin: 0 0 22px; }
  .commentblock {
    font-family: var(--mono);
    font-size: 12.5px;
    color: #b6b2cf;
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 14px 16px;
    margin-bottom: 22px;
    white-space: pre-wrap;
  }
  .commentblock .kw { color: var(--amber); }
  .controls { display: flex; justify-content: flex-end; margin-bottom: 14px; }
  button.run {
    font-family: var(--mono);
    font-size: 12px;
    background: transparent;
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 8px 14px;
    cursor: pointer;
  }
  button.run:hover { border-color: var(--amber); color: var(--amber); }
  button.run:disabled { opacity: 0.5; cursor: default; }
  .diff-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
  }
  .file {
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 8px;
    overflow: hidden;
  }
  .tab {
    font-family: var(--mono);
    font-size: 12px;
    padding: 9px 14px;
    display: flex;
    align-items: center;
    gap: 8px;
    border-bottom: 1px solid var(--border);
  }
  .tab.before { background: var(--before-dim); color: var(--before); }
  .tab.after { background: var(--after-dim); color: var(--after); }
  .dot { width: 7px; height: 7px; border-radius: 50%; background: currentColor; }
  .prompt-line {
    font-family: var(--mono);
    font-size: 11.5px;
    padding: 10px 14px;
    color: var(--text-dim);
    border-bottom: 1px solid var(--border);
    display: flex;
    gap: 8px;
  }
  .prompt-line .marker.minus { color: var(--before); }
  .prompt-line .marker.plus { color: var(--after); }
  .body-text {
    font-size: 13.5px;
    padding: 14px;
    min-height: 120px;
    white-space: pre-wrap;
  }
  .loading { color: var(--text-dim); font-family: var(--mono); font-size: 12px; }
  .refbox {
    margin-top: 18px;
    background: var(--panel-2);
    border: 1px dashed var(--border);
    border-radius: 8px;
    padding: 14px 16px;
    font-size: 13px;
  }
  .refbox .eyebrow { margin-bottom: 8px; }
  .refbox table { border-collapse: collapse; width: 100%; font-family: var(--mono); font-size: 12px; }
  .refbox td { padding: 4px 10px 4px 0; color: var(--text-dim); }
  .refbox td.val { color: var(--amber); }
  .commit {
    margin-top: 22px;
    background: var(--panel);
    border-left: 3px solid var(--after);
    border-radius: 0 8px 8px 0;
    padding: 14px 16px;
    font-size: 13.5px;
  }
  .commit .eyebrow { color: var(--after); margin-bottom: 8px; }
  @media (max-width: 640px) {
    .diff-grid { grid-template-columns: 1fr; }
  }
</style>

<div class="wrap">
  <div class="eyebrow">prompt engineering / live comparison</div>
  <h1>diff --prompt before.txt after.txt</h1>
  <p class="sub">Same reasoning problem, two prompts, one live model. Run it yourself below.</p>

  <div class="commentblock"><span class="kw">// the problem</span>
A startup pays $2,850/month for on-demand EC2 compute on AWS.
Switching to 1-year Reserved Instances cuts that bill by 32%,
but requires:
  - 14 hours of a senior engineer's time to plan + execute
    (loaded rate: $85/hr)
  - a one-time $1,200 contractor fee for load-test validation
The Reserved Instance commitment locks in for 12 months.
<span class="kw">Q:</span> Is the migration worth it? How many months until the
   upfront cost is paid back, and what's the net savings
   over the full 12-month term?</div>

  <div class="controls">
    <button class="run" id="runBtn">re-run both ↻</button>
  </div>

  <div class="diff-grid">
    <div class="file">
      <div class="tab before"><span class="dot"></span> before.txt — plain prompt</div>
      <div class="prompt-line"><span class="marker minus">−</span> no reasoning instruction, no persona</div>
      <div class="body-text" id="beforeOut"><span class="loading">calling the API…</span></div>
    </div>
    <div class="file">
      <div class="tab after"><span class="dot"></span> after.txt — CoT + persona</div>
      <div class="prompt-line"><span class="marker plus">+</span> "senior financial analyst" persona</div>
      <div class="prompt-line"><span class="marker plus">+</span> "think step-by-step before answering"</div>
      <div class="body-text" id="afterOut"><span class="loading">calling the API…</span></div>
    </div>
  </div>

  <div class="refbox">
    <div class="eyebrow">ground truth (worked by hand, for grading the two runs)</div>
    <table>
      <tr><td>Monthly savings</td><td class="val">$2,850 × 32% = $912/mo</td></tr>
      <tr><td>Engineer time cost</td><td class="val">14 × $85 = $1,190</td></tr>
      <tr><td>Total upfront cost</td><td class="val">$1,190 + $1,200 = $2,390</td></tr>
      <tr><td>Breakeven</td><td class="val">2,390 ÷ 912 = 2.62 → 3 months</td></tr>
      <tr><td>Gross savings over 12mo term</td><td class="val">$912 × 12 = $10,944</td></tr>
      <tr><td>Net savings over 12mo term</td><td class="val">$10,944 − $2,390 = $8,554</td></tr>
      <tr><td><strong style="color:var(--after)">Correct answer</strong></td><td class="val"><strong>Yes, worth it — breaks even in month 3, nets ~$8,554 over the year</strong></td></tr>
    </table>
  </div>

  <div class="commit">
    <div class="eyebrow">// why the diff matters</div>
    Plain prompts invite the model to pattern-match to a quick, surface-level answer — often picking the higher price because it "sounds" more profitable, or skipping the equipment cost and breakeven rounding entirely. Adding "think step-by-step" forces the model to externalize intermediate calculations (margin, then daily, then monthly, then net of fixed costs) instead of jumping straight to a conclusion, which is where arithmetic and logic slips get caught before they reach the final answer. The persona narrows the model's implicit assumptions and vocabulary — a "senior financial analyst" reliably reaches for margin-per-unit and breakeven framing rather than treating this as a vague word problem. Together they trade a bit of verbosity for a structured, checkable derivation, which is exactly why the technique pays off most on multi-step problems and barely matters on trivial ones.
  </div>
</div>

<script>
async function callClaude(promptText) {
  const response = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      model: "claude-sonnet-4-6",
      max_tokens: 1000,
      messages: [{ role: "user", content: promptText }]
    })
  });
  const data = await response.json();
  const textBlocks = (data.content || []).filter(b => b.type === "text").map(b => b.text);
  return textBlocks.join("\n") || "(no text returned)";
}

const problem = `A startup pays $2,850/month for on-demand EC2 compute on AWS. Switching to 1-year Reserved Instances would cut that bill by 32%, but requires 14 hours of a senior engineer's time to plan and execute the migration (loaded rate: $85/hour), plus a one-time $1,200 contractor fee for load-test validation. The Reserved Instance commitment locks in for 12 months.

Is the migration worth it? How many months until the upfront cost is paid back, and what's the net savings over the full 12-month term?`;

const beforePrompt = problem;
const afterPrompt = `You are a senior cloud infrastructure and FinOps analyst experienced in evaluating cost-optimization tradeoffs.

${problem}

Think step-by-step before answering: calculate the monthly dollar savings from the rate cut, total the one-time upfront cost (engineer time plus contractor fee), determine the exact breakeven point in months (rounding up since a partial month doesn't complete the payback), and then compute net savings over the full 12-month commitment. Show your work, then give a clear final recommendation.`;

async function runBoth() {
  const btn = document.getElementById('runBtn');
  const beforeOut = document.getElementById('beforeOut');
  const afterOut = document.getElementById('afterOut');
  btn.disabled = true;
  beforeOut.innerHTML = '<span class="loading">calling the API…</span>';
  afterOut.innerHTML = '<span class="loading">calling the API…</span>';

  try {
    const [beforeRes, afterRes] = await Promise.allSettled([
      callClaude(beforePrompt),
      callClaude(afterPrompt)
    ]);
    beforeOut.textContent = beforeRes.status === 'fulfilled' ? beforeRes.value : 'Error calling API: ' + beforeRes.reason;
    afterOut.textContent = afterRes.status === 'fulfilled' ? afterRes.value : 'Error calling API: ' + afterRes.reason;
  } catch (err) {
    beforeOut.textContent = 'Error: ' + err.message;
    afterOut.textContent = 'Error: ' + err.message;
  } finally {
    btn.disabled = false;
  }
}

document.getElementById('runBtn').addEventListener('click', runBoth);
runBoth();
</script>
