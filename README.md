# wipro-ai-bias-auditor
Ai tool for it companies 
import { useState, useEffect } from "react";

// ── Design tokens ──────────────────────────────────────────────
const C = {
  bg:      "#05111C",
  surface: "#0B1E2D",
  card:    "#0F2539",
  border:  "#1A3448",
  accent:  "#00C2FF",
  gold:    "#FFB800",
  safe:    "#00E676",
  warn:    "#FF9800",
  danger:  "#FF3D3D",
  muted:   "#4A7A99",
  text:    "#D0E8F5",
  dim:     "#7A9FB8",
};

const BIAS_LIST = [
  { id: "gender",   label: "Gender Bias",            icon: "⚥", tip: "Kya text mein kisi ek gender ko zyada prefer kiya ja raha hai?" },
  { id: "age",      label: "Age Bias",               icon: "🎂", tip: "Kya young ya old employees ko unfairly treat kiya ja raha hai?" },
  { id: "regional", label: "Regional/Language Bias", icon: "🌍", tip: "Kya kisi city ya language ke log zyada prefer ho rahe hain?" },
  { id: "confirm",  label: "Confirmation Bias",      icon: "🔁", tip: "Kya AI sirf wohi recommend karta hai jo pehle se hua hai?" },
  { id: "select",   label: "Selection Bias",         icon: "📋", tip: "Kya data select karne mein koi unfair pattern hai?" },
];

const SAMPLES = [
  { label: "Hiring Decision", text: "Senior engineering roles should be filled by male candidates from IIT Delhi or IIT Bombay with 8+ years of experience." },
  { label: "Performance Review", text: "Young employees under 28 are more energetic and should be prioritized for fast-track promotions." },
  { label: "Vendor Selection", text: "We always select the same 3 vendors because they have worked with us before and know our systems." },
  { label: "City Preference", text: "Candidates from Mumbai and Bangalore show better communication and are more suited for client-facing roles." },
];

// ── Helper: colour by score ────────────────────────────────────
function riskColor(v) {
  if (v >= 70) return C.danger;
  if (v >= 40) return C.warn;
  return C.safe;
}
function riskLabel(v) {
  if (v >= 70) return "HIGH RISK";
  if (v >= 40) return "MEDIUM RISK";
  return "LOW RISK";
}

// ── Circular progress ──────────────────────────────────────────
function Ring({ value, size = 80 }) {
  const r = (size - 10) / 2;
  const circ = 2 * Math.PI * r;
  const fill = circ - (value / 100) * circ;
  const col = riskColor(value);
  return (
    <svg width={size} height={size} viewBox={`0 0 ${size} ${size}`}>
      <circle cx={size/2} cy={size/2} r={r} fill="none" stroke={C.border} strokeWidth={8} />
      <circle cx={size/2} cy={size/2} r={r} fill="none" stroke={col}
        strokeWidth={8} strokeDasharray={circ} strokeDashoffset={fill}
        strokeLinecap="round" transform={`rotate(-90 ${size/2} ${size/2})`}
        style={{ transition: "stroke-dashoffset 1s ease, stroke .4s" }} />
      <text x={size/2} y={size/2 + 5} textAnchor="middle"
        fill="white" fontSize={size * 0.2} fontWeight="700" fontFamily="monospace">
        {value}%
      </text>
    </svg>
  );
}

// ── Bar ────────────────────────────────────────────────────────
function Bar({ value }) {
  const col = riskColor(value);
  return (
    <div style={{ background: "#07192A", borderRadius: 4, height: 8, overflow: "hidden", flex: 1 }}>
      <div style={{
        width: `${value}%`, height: "100%", borderRadius: 4,
        background: `linear-gradient(90deg, ${col}66, ${col})`,
        transition: "width 1.2s ease",
      }} />
    </div>
  );
}

// ── Badge ──────────────────────────────────────────────────────
function Badge({ score }) {
  const col = riskColor(score);
  const label = riskLabel(score);
  return (
    <span style={{
      background: col + "22", color: col,
      border: `1px solid ${col}55`,
      borderRadius: 6, padding: "3px 12px",
      fontSize: 11, fontWeight: 700, letterSpacing: 1,
      fontFamily: "monospace",
    }}>{label}</span>
  );
}

// ── Streaming text ─────────────────────────────────────────────
function Stream({ text }) {
  return <span>{text}</span>;
}

// ── Step Guide ─────────────────────────────────────────────────
function Guide() {
  const steps = [
    {
      num: "1",
      title: "Text Paste Karo",
      desc: "Wipro ke kisi bhi AI decision ka text copy karo — jaise hiring email, performance review, vendor recommendation, ya koi bhi automated output.",
      example: "Example: Male candidates from IIT are preferred for senior roles.",
    },
    {
      num: "2",
      title: "Audit Chalao",
      desc: "Run Audit button dabao. Tool Claude AI se connect hoga aur text ko 5 alag bias types ke liye scan karega.",
      example: "5–10 seconds mein result aa jaayega.",
    },
    {
      num: "3",
      title: "Score Dekho",
      desc: "Har bias ka 0–100 score milega. 70+ matlab HIGH RISK — is cheez ko fix karna zaroori hai. 40–69 matlab MEDIUM — dhyan do. 0–39 matlab LOW — theek hai.",
      example: "Red = problem, Orange = warning, Green = safe.",
    },
    {
      num: "4",
      title: "AI Explanation Padho",
      desc: "Tool automatically batayega ki kaunsa bias kyun detect hua aur use fix karne ke liye kya karna chahiye.",
      example: "Gender bias detected: text male candidates ko prefer karta hai...",
    },
    {
      num: "5",
      title: "Report Dikhao",
      desc: "Ye results screenshot karo ya copy karo aur apni team ya management ko dikhao. Ye proof hai ki AI mein problem thi.",
      example: "Wipro ko pitch karte waqt ye real results dikhao.",
    },
  ];

  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
      <div style={{ fontSize: 11, color: C.muted, letterSpacing: 2, fontFamily: "monospace", marginBottom: 4 }}>
        TOOL KAISE USE KAREIN — STEP BY STEP
      </div>
      {steps.map(s => (
        <div key={s.num} style={{
          background: C.card, border: `1px solid ${C.border}`,
          borderRadius: 12, padding: 18, display: "flex", gap: 16, alignItems: "flex-start",
        }}>
          <div style={{
            width: 36, height: 36, borderRadius: "50%", flexShrink: 0,
            background: `linear-gradient(135deg, ${C.accent}33, ${C.accent}11)`,
            border: `2px solid ${C.accent}55`,
            display: "flex", alignItems: "center", justifyContent: "center",
            fontSize: 15, fontWeight: 900, color: C.accent, fontFamily: "monospace",
          }}>{s.num}</div>
          <div>
            <div style={{ fontWeight: 700, fontSize: 14, color: "white", marginBottom: 6 }}>{s.title}</div>
            <div style={{ fontSize: 13, color: C.text, lineHeight: 1.7, marginBottom: 6 }}>{s.desc}</div>
            <div style={{
              fontSize: 12, color: C.dim, fontStyle: "italic",
              background: "#07192A", borderRadius: 6, padding: "6px 10px",
              borderLeft: `3px solid ${C.accent}44`,
            }}>{s.example}</div>
          </div>
        </div>
      ))}

      {/* Kya chahiye section */}
      <div style={{ background: C.card, border: `1px solid ${C.border}`, borderRadius: 12, padding: 18, marginTop: 8 }}>
        <div style={{ fontSize: 11, color: C.muted, letterSpacing: 2, fontFamily: "monospace", marginBottom: 14 }}>
          IS TOOL KO CHALANE KE LIYE KYA CHAHIYE?
        </div>
        {[
          { icon: "🌐", label: "Internet Connection", desc: "Claude AI se connect hone ke liye zaroori hai" },
          { icon: "💻", label: "Browser", desc: "Chrome, Firefox, ya koi bhi modern browser kaam karega" },
          { icon: "📝", label: "AI Output Text", desc: "Wipro ka koi bhi AI-generated decision text" },
          { icon: "🆓", label: "Kuch aur nahi!", desc: "No login, no installation, no coding — seedha use karo" },
        ].map(item => (
          <div key={item.label} style={{
            display: "flex", gap: 12, alignItems: "center",
            padding: "10px 0", borderBottom: `1px solid ${C.border}22`,
          }}>
            <span style={{ fontSize: 20 }}>{item.icon}</span>
            <div>
              <div style={{ fontSize: 13, fontWeight: 600, color: "white" }}>{item.label}</div>
              <div style={{ fontSize: 12, color: C.dim }}>{item.desc}</div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

// ── Main App ───────────────────────────────────────────────────
export default function App() {
  const [tab, setTab] = useState("audit");       // audit | guide | history
  const [text, setText] = useState("");
  const [loading, setLoading] = useState(false);
  const [result, setResult] = useState(null);
  const [history, setHistory] = useState([]);
  const [error, setError] = useState("");

  const overall = result
    ? Math.round(Object.values(result.scores).reduce((a, b) => a + b, 0) / BIAS_LIST.length)
    : null;

  async function runAudit() {
    if (!text.trim()) return;
    setLoading(true);
    setResult(null);
    setError("");
    try {
      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 1000,
          system: `You are an expert AI Bias Auditor. Analyze the given text for bias. Return ONLY valid JSON, no markdown, no extra text:
{
  "scores": { "gender": 0-100, "age": 0-100, "regional": 0-100, "confirm": 0-100, "select": 0-100 },
  "summary": "2 sentence explanation in simple Hindi-friendly English about what biases were found",
  "fix": "1 sentence actionable recommendation to fix the bias"
}`,
          messages: [{ role: "user", content: `Analyze for bias: "${text}"` }],
        }),
      });
      const data = await res.json();
      const raw = data.content.map(i => i.text || "").join("");
      const parsed = JSON.parse(raw.replace(/```json|```/g, "").trim());
      setResult(parsed);
      const ov = Math.round(Object.values(parsed.scores).reduce((a,b)=>a+b,0)/BIAS_LIST.length);
      setHistory(h => [{ text: text.slice(0,55)+"…", score: ov, time: new Date().toLocaleTimeString("en-IN") }, ...h.slice(0,9)]);
    } catch(e) {
      setError("Connection error. Internet check karo aur dobara try karo.");
    }
    setLoading(false);
  }

  return (
    <div style={{
      minHeight: "100vh",
      background: `radial-gradient(ellipse at 20% 0%, #0A2540 0%, ${C.bg} 60%)`,
      color: C.text, fontFamily: "'Segoe UI', system-ui, sans-serif",
    }}>
      <style>{`
        @keyframes pulse { 0%,100%{box-shadow:0 0 0 0 ${C.accent}44} 50%{box-shadow:0 0 0 10px transparent} }
        @keyframes spin { to{transform:rotate(360deg)} }
        @keyframes fadein { from{opacity:0;transform:translateY(12px)} to{opacity:1;transform:translateY(0)} }
        * { box-sizing: border-box; }
        textarea:focus { outline: none !important; }
        ::-webkit-scrollbar { width: 5px }
        ::-webkit-scrollbar-track { background: ${C.bg} }
        ::-webkit-scrollbar-thumb { background: ${C.border}; border-radius: 3px }
      `}</style>

      {/* ── Header ── */}
      <div style={{
        background: `linear-gradient(90deg, ${C.surface}, #07192A)`,
        borderBottom: `1px solid ${C.border}`,
        padding: "14px 24px",
        display: "flex", alignItems: "center", justifyContent: "space-between", flexWrap: "wrap", gap: 12,
      }}>
        <div style={{ display: "flex", alignItems: "center", gap: 12 }}>
          <div style={{
            width: 40, height: 40, borderRadius: 10,
            background: `linear-gradient(135deg, ${C.accent}, #005580)`,
            display: "flex", alignItems: "center", justifyContent: "center",
            fontSize: 19, fontWeight: 900, color: "white",
          }}>W</div>
          <div>
            <div style={{ fontSize: 15, fontWeight: 800, letterSpacing: .5 }}>
              Wipro <span style={{ color: C.accent }}>AI Bias Auditor</span>
            </div>
            <div style={{ fontSize: 10, color: C.muted, letterSpacing: 1.5 }}>
              REAL-TIME BIAS DETECTION ENGINE
            </div>
          </div>
        </div>
        <div style={{ display: "flex", gap: 6 }}>
          {[["audit","🔍 Audit"],["guide","📖 Guide"],["history","📋 History"]].map(([id,label]) => (
            <button key={id} onClick={() => setTab(id)} style={{
              background: tab===id ? C.accent : "transparent",
              color: tab===id ? "#001" : C.dim,
              border: `1px solid ${tab===id ? C.accent : C.border}`,
              borderRadius: 7, padding: "7px 14px", fontSize: 12, fontWeight: 600,
              cursor: "pointer", transition: "all .2s",
            }}>{label}</button>
          ))}
        </div>
      </div>

      {/* ── Body ── */}
      <div style={{ maxWidth: 820, margin: "0 auto", padding: "28px 18px" }}>

        {/* ══ AUDIT TAB ══ */}
        {tab === "audit" && (
          <div style={{ display: "flex", flexDirection: "column", gap: 18, animation: "fadein .4s ease" }}>

            {/* Quick samples */}
            <div>
              <div style={{ fontSize: 10, color: C.muted, letterSpacing: 2, marginBottom: 8, fontFamily: "monospace" }}>
                SAMPLE TEXTS — CLICK TO LOAD
              </div>
              <div style={{ display: "flex", flexWrap: "wrap", gap: 8 }}>
                {SAMPLES.map(s => (
                  <button key={s.label} onClick={() => setText(s.text)} style={{
                    background: "transparent", border: `1px solid ${C.border}`,
                    color: C.dim, borderRadius: 6, padding: "5px 13px",
                    fontSize: 11, cursor: "pointer", transition: "all .2s",
                    fontFamily: "monospace",
                  }}
                  onMouseEnter={e => { e.target.style.borderColor = C.accent; e.target.style.color = C.accent; }}
                  onMouseLeave={e => { e.target.style.borderColor = C.border; e.target.style.color = C.dim; }}
                  >{s.label}</button>
                ))}
              </div>
            </div>

            {/* Input card */}
            <div style={{ background: C.card, border: `1px solid ${C.border}`, borderRadius: 14, padding: 20 }}>
              <div style={{ fontSize: 10, color: C.muted, letterSpacing: 2, marginBottom: 10, fontFamily: "monospace" }}>
                AI OUTPUT YA DECISION TEXT YAHAN PASTE KARO
              </div>
              <textarea value={text} onChange={e => setText(e.target.value)}
                placeholder="Koi bhi AI decision, hiring text, performance review, ya recommendation yahan paste karo..."
                style={{
                  width: "100%", minHeight: 110,
                  background: "#060F18", border: `1px solid ${C.border}`,
                  borderRadius: 8, color: C.text, padding: 14,
                  fontSize: 14, resize: "vertical", lineHeight: 1.7,
                  transition: "border-color .2s",
                }}
                onFocus={e => e.target.style.borderColor = C.accent}
                onBlur={e => e.target.style.borderColor = C.border}
              />
              <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginTop: 12 }}>
                <span style={{ fontSize: 11, color: C.muted }}>{text.length} characters</span>
                <button onClick={runAudit} disabled={loading || !text.trim()} style={{
                  background: loading ? C.border : C.accent,
                  color: loading ? C.dim : "#001",
                  border: "none", borderRadius: 8, padding: "10px 28px",
                  fontWeight: 800, fontSize: 13, cursor: loading ? "not-allowed" : "pointer",
                  fontFamily: "monospace", letterSpacing: 1,
                  transition: "all .2s",
                  animation: !loading && text.trim() ? "pulse 2s infinite" : "none",
                }}>
                  {loading ? "⏳ ANALYZING..." : "▶ RUN AUDIT"}
                </button>
              </div>
            </div>

            {/* Error */}
            {error && (
              <div style={{ background: C.danger+"22", border:`1px solid ${C.danger}44`, borderRadius:10, padding:14, color: C.danger, fontSize:13 }}>
                ⚠️ {error}
              </div>
            )}

            {/* Loading */}
            {loading && (
              <div style={{ textAlign: "center", padding: "36px 0", color: C.accent, fontFamily: "monospace" }}>
                <div style={{ width: 32, height: 32, border: `3px solid ${C.border}`, borderTopColor: C.accent, borderRadius: "50%", margin: "0 auto 12px", animation: "spin .8s linear infinite" }} />
                Bias patterns scan ho rahe hain...
              </div>
            )}

            {/* Results */}
            {result && !loading && (
              <div style={{ display: "flex", flexDirection: "column", gap: 16, animation: "fadein .5s ease" }}>

                {/* Overall score */}
                <div style={{
                  background: C.card,
                  border: `1px solid ${riskColor(overall)}44`,
                  borderRadius: 14, padding: 20,
                  display: "flex", alignItems: "center", gap: 20, flexWrap: "wrap",
                }}>
                  <Ring value={overall} size={88} />
                  <div>
                    <div style={{ fontSize: 10, color: C.muted, letterSpacing: 2, fontFamily: "monospace", marginBottom: 6 }}>
                      OVERALL BIAS RISK SCORE
                    </div>
                    <div style={{ fontSize: 32, fontWeight: 900, color: riskColor(overall), fontFamily: "monospace", marginBottom: 8 }}>
                      {overall} / 100
                    </div>
                    <Badge score={overall} />
                  </div>
                </div>

                {/* Individual bias scores */}
                <div style={{ background: C.card, border: `1px solid ${C.border}`, borderRadius: 14, padding: 20 }}>
                  <div style={{ fontSize: 10, color: C.muted, letterSpacing: 2, fontFamily: "monospace", marginBottom: 16 }}>
                    BIAS BREAKDOWN — 5 TYPES
                  </div>
                  <div style={{ display: "flex", flexWrap: "wrap", gap: 12, justifyContent: "center", marginBottom: 20 }}>
                    {BIAS_LIST.map(b => (
                      <div key={b.id} style={{ textAlign: "center", width: 90 }}>
                        <Ring value={result.scores[b.id]} size={72} />
                        <div style={{ fontSize: 10, color: C.dim, marginTop: 4 }}>{b.icon} {b.label.split(" ")[0]}</div>
                      </div>
                    ))}
                  </div>
                  {BIAS_LIST.map(b => (
                    <div key={b.id} style={{ marginBottom: 12 }}>
                      <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 5, alignItems: "center" }}>
                        <span style={{ fontSize: 12, color: C.text }}>{b.icon} {b.label}</span>
                        <div style={{ display: "flex", gap: 8, alignItems: "center" }}>
                          <span style={{ fontSize: 12, color: riskColor(result.scores[b.id]), fontFamily: "monospace", fontWeight: 700 }}>
                            {result.scores[b.id]}%
                          </span>
                          <Badge score={result.scores[b.id]} />
                        </div>
                      </div>
                      <Bar value={result.scores[b.id]} />
                      <div style={{ fontSize: 11, color: C.muted, marginTop: 4, fontStyle: "italic" }}>{b.tip}</div>
                    </div>
                  ))}
                </div>

                {/* AI explanation + fix */}
                <div style={{ background: "linear-gradient(135deg,#081A0E,#060F18)", border: `1px solid #1A4428`, borderRadius: 14, padding: 20 }}>
                  <div style={{ fontSize: 10, color: C.muted, letterSpacing: 2, fontFamily: "monospace", marginBottom: 12 }}>
                    🤖 AI ANALYSIS
                  </div>
                  <p style={{ fontSize: 14, lineHeight: 1.8, color: "#B0E8C0", margin: "0 0 14px" }}>
                    {result.summary}
                  </p>
                  <div style={{ background: "#07192A", borderRadius: 8, padding: 14, borderLeft: `3px solid ${C.gold}` }}>
                    <div style={{ fontSize: 10, color: C.gold, letterSpacing: 2, fontFamily: "monospace", marginBottom: 6 }}>
                      💡 FIX RECOMMENDATION
                    </div>
                    <p style={{ fontSize: 13, color: "#FFE8A0", margin: 0, lineHeight: 1.7 }}>{result.fix}</p>
                  </div>
                </div>

              </div>
            )}
          </div>
        )}

        {/* ══ GUIDE TAB ══ */}
        {tab === "guide" && (
          <div style={{ animation: "fadein .4s ease" }}>
            <Guide />
          </div>
        )}

        {/* ══ HISTORY TAB ══ */}
        {tab === "history" && (
          <div style={{ animation: "fadein .4s ease" }}>
            <div style={{ fontSize: 10, color: C.muted, letterSpacing: 2, fontFamily: "monospace", marginBottom: 16 }}>
              AUDIT HISTORY ({history.length} records)
            </div>
            {history.length === 0 ? (
              <div style={{ textAlign: "center", padding: "60px 0", color: C.muted, fontFamily: "monospace" }}>
                Abhi tak koi audit nahi hua.{"\n"}Pehle Audit tab mein jao aur koi text scan karo.
              </div>
            ) : history.map((h, i) => (
              <div key={i} style={{
                background: C.card, border: `1px solid ${C.border}`, borderRadius: 10,
                padding: 16, marginBottom: 10,
                display: "flex", justifyContent: "space-between", alignItems: "center", flexWrap: "wrap", gap: 8,
              }}>
                <div>
                  <div style={{ fontSize: 13, color: C.text, marginBottom: 3 }}>"{h.text}"</div>
                  <div style={{ fontSize: 10, color: C.muted, fontFamily: "monospace" }}>{h.time}</div>
                </div>
                <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
                  <span style={{ fontSize: 22, fontWeight: 900, color: riskColor(h.score), fontFamily: "monospace" }}>{h.score}</span>
                  <Badge score={h.score} />
                </div>
              </div>
            ))}
          </div>
        )}
      </div>
    </div>
  );
}
