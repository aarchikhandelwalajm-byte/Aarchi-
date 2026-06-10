import { useState, useCallback, useRef, useMemo } from "react";

// ─── COLOR / DESIGN TOKENS ───────────────────────────────────────────────────
const C = {
  navy: "#0A1628",
  navyMid: "#112040",
  blue: "#1A56DB",
  blueLight: "#3B82F6",
  teal: "#0D9488",
  tealLight: "#2DD4BF",
  emerald: "#059669",
  amber: "#D97706",
  red: "#DC2626",
  surface: "#FFFFFF",
  surfaceAlt: "#F8FAFC",
  surfaceBorder: "#E2E8F0",
  textPrimary: "#0F172A",
  textSecondary: "#475569",
  textMuted: "#94A3B8",
};

// ─── INITIAL DATA ─────────────────────────────────────────────────────────────
const defaultYears = ["FY2020", "FY2021", "FY2022", "FY2023", "FY2024"];

const defaultIS = {
  revenue: [85000, 96500, 112000, 128400, 145200],
  cogs: [51000, 57200, 65800, 74900, 83600],
  grossProfit: [34000, 39300, 46200, 53500, 61600],
  operatingExpenses: [18500, 20800, 23400, 26100, 29200],
  ebitda: [18200, 21400, 26000, 31200, 36800],
  depreciation: [2700, 2900, 3200, 3800, 4400],
  ebit: [15500, 18500, 22800, 27400, 32400],
  interestExpense: [2100, 2000, 1900, 1750, 1600],
  ebt: [13400, 16500, 20900, 25650, 30800],
  tax: [3350, 4125, 5225, 6413, 7700],
  netIncome: [10050, 12375, 15675, 19238, 23100],
  shares: [5000, 5000, 5000, 5000, 5000],
};

const defaultBS = {
  cash: [12000, 15400, 19200, 24600, 31000],
  receivables: [14200, 16100, 18700, 21400, 24200],
  inventory: [9800, 11200, 13000, 14900, 16800],
  otherCurrentAssets: [3200, 3600, 4100, 4700, 5300],
  totalCurrentAssets: [39200, 46300, 55000, 65600, 77300],
  ppe: [38000, 40500, 43200, 46800, 51200],
  intangibles: [12000, 11400, 10800, 10200, 9600],
  otherLongTermAssets: [5800, 6200, 6800, 7400, 8100],
  totalAssets: [95000, 104400, 115800, 130000, 146200],
  payables: [11500, 13000, 15100, 17300, 19500],
  shortTermDebt: [8000, 7500, 7000, 6500, 6000],
  otherCurrentLiabilities: [4500, 5100, 5800, 6600, 7400],
  totalCurrentLiabilities: [24000, 25600, 27900, 30400, 32900],
  longTermDebt: [28000, 25000, 22000, 19000, 16000],
  otherLongTermLiabilities: [3000, 3200, 3400, 3600, 3800],
  totalLiabilities: [55000, 53800, 53300, 53000, 52700],
  equity: [40000, 50600, 62500, 77000, 93500],
  totalLiabilitiesEquity: [95000, 104400, 115800, 130000, 146200],
};

const defaultCF = {
  cfoNetIncome: [10050, 12375, 15675, 19238, 23100],
  cfoDA: [2700, 2900, 3200, 3800, 4400],
  cfoWorkingCapital: [-1200, -1400, -1600, -1800, -2000],
  cfoOther: [800, 900, 1000, 1100, 1200],
  cfo: [12350, 14775, 18275, 22338, 26700],
  cfiCapex: [-4200, -4800, -5500, -6800, [-7800]].map(v => Array.isArray(v) ? v[0] : v),
  cfiAcquisitions: [0, -2000, 0, 0, 0],
  cfiOther: [500, 600, 700, 800, 900],
  cfi: [-3700, -6200, -4800, -6000, -6900],
  cffDebtRepayment: [-3500, -3500, [-3500]].concat([-3500, -3500]),
  cffDividends: [-1000, [-1200], [-1400], [-1600], [-1800]].map(v => Array.isArray(v) ? v[0] : v),
  cffOther: [200, 200, 200, 200, 200],
  cff: [-4300, -4500, -4700, -4900, -5100],
  netCashChange: [4350, 4075, 8775, 11438, 14700],
};

// ─── FINANCIAL ENGINE ─────────────────────────────────────────────────────────
function calcRatios(is, bs, cf, years) {
  const n = years.length;
  const fmt = (v, d = 1) => isFinite(v) ? parseFloat(v.toFixed(d)) : null;

  return years.map((yr, i) => {
    const rev = is.revenue[i], gp = is.grossProfit[i], ebitda = is.ebitda[i];
    const ebit = is.ebit[i], ni = is.netIncome[i], tax = is.tax[i];
    const intExp = is.interestExpense[i], shares = is.shares[i];
    const ta = bs.totalAssets[i], eq = bs.equity[i];
    const tca = bs.totalCurrentAssets[i], tcl = bs.totalCurrentLiabilities[i];
    const cash = bs.cash[i], inv = bs.inventory[i], rec = bs.receivables[i];
    const pay = bs.payables[i], std = bs.shortTermDebt[i], ltd = bs.longTermDebt[i];
    const totalDebt = std + ltd;
    const cfo = cf.cfo[i], capex = Math.abs(cf.cfiCapex[i]);
    const fcf = cfo - capex;
    const prevRev = i > 0 ? is.revenue[i - 1] : null;
    const prevNI = i > 0 ? is.netIncome[i - 1] : null;
    const prevEBITDA = i > 0 ? is.ebitda[i - 1] : null;
    const prevEq = i > 0 ? bs.equity[i - 1] : null;

    return {
      year: yr,
      // Profitability
      grossMargin: fmt(gp / rev * 100),
      ebitdaMargin: fmt(ebitda / rev * 100),
      ebitMargin: fmt(ebit / rev * 100),
      netMargin: fmt(ni / rev * 100),
      roa: fmt(ni / ta * 100),
      roe: fmt(ni / eq * 100),
      roce: fmt(ebit / (ta - tcl) * 100),
      // Liquidity
      currentRatio: fmt(tca / tcl, 2),
      quickRatio: fmt((tca - inv) / tcl, 2),
      cashRatio: fmt(cash / tcl, 2),
      workingCapital: fmt(tca - tcl),
      // Efficiency
      assetTurnover: fmt(rev / ta, 2),
      inventoryTurnover: fmt(is.cogs[i] / inv, 2),
      receivableTurnover: fmt(rev / rec, 2),
      payableTurnover: fmt(is.cogs[i] / pay, 2),
      dso: fmt(rec / rev * 365),
      dio: fmt(inv / is.cogs[i] * 365),
      dpo: fmt(pay / is.cogs[i] * 365),
      ccc: fmt((rec / rev * 365) + (inv / is.cogs[i] * 365) - (pay / is.cogs[i] * 365)),
      // Solvency
      debtToEquity: fmt(totalDebt / eq, 2),
      debtToAssets: fmt(totalDebt / ta, 2),
      interestCoverage: fmt(ebit / intExp, 2),
      netDebtToEBITDA: fmt((totalDebt - cash) / ebitda, 2),
      // Market
      eps: fmt(ni / shares, 2),
      bvps: fmt(eq / shares, 2),
      // Growth
      revenueGrowth: prevRev ? fmt((rev - prevRev) / prevRev * 100) : null,
      niGrowth: prevNI ? fmt((ni - prevNI) / prevNI * 100) : null,
      ebitdaGrowth: prevEBITDA ? fmt((ebitda - prevEBITDA) / prevEBITDA * 100) : null,
      // Cash Flow
      fcf: fmt(fcf),
      cfoToRevenue: fmt(cfo / rev * 100),
      capexToRevenue: fmt(capex / rev * 100),
      // Raw
      revenue: rev, ebitda, ebit, netIncome: ni, equity: eq,
      totalDebt, cash, ta, cfo, capex, fcf,
    };
  });
}

// ─── CHART COMPONENT (pure SVG sparkline/bar) ─────────────────────────────────
function MiniBar({ data, color = C.blue, height = 60, showLabel = false }) {
  const max = Math.max(...data.map(Math.abs));
  const w = 100 / data.length;
  return (
    <svg width="100%" height={height} viewBox={`0 0 100 ${height}`} preserveAspectRatio="none">
      {data.map((v, i) => {
        const pct = max > 0 ? Math.abs(v) / max : 0;
        const bh = pct * (height - 4);
        return (
          <rect key={i} x={i * w + 1} y={height - bh - 2} width={w - 2} height={bh}
            fill={v >= 0 ? color : C.red} rx="1" opacity="0.85" />
        );
      })}
    </svg>
  );
}

function MiniLine({ data, color = C.blue, height = 50 }) {
  if (!data || data.length < 2) return null;
  const min = Math.min(...data), max = Math.max(...data);
  const range = max - min || 1;
  const pts = data.map((v, i) => {
    const x = (i / (data.length - 1)) * 98 + 1;
    const y = ((max - v) / range) * (height - 8) + 4;
    return `${x},${y}`;
  }).join(" ");
  return (
    <svg width="100%" height={height} viewBox={`0 0 100 ${height}`} preserveAspectRatio="none">
      <polyline points={pts} fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" />
      {data.map((v, i) => {
        const x = (i / (data.length - 1)) * 98 + 1;
        const y = ((max - v) / range) * (height - 8) + 4;
        return <circle key={i} cx={x} cy={y} r="2" fill={color} />;
      })}
    </svg>
  );
}

function BarChart({ labels, datasets, height = 220, stack = false }) {
  const allVals = datasets.flatMap(d => d.data);
  const maxV = Math.max(...allVals.map(Math.abs)) * 1.15 || 1;
  const n = labels.length;
  const chartH = height - 40;
  const barW = stack ? 60 : Math.max(20, Math.min(48, (580 / n) - 8));
  const gap = (580 - barW * (stack ? n : n * datasets.length)) / (n + 1);

  return (
    <svg width="100%" viewBox={`0 0 600 ${height}`} preserveAspectRatio="xMidYMid meet">
      {/* grid */}
      {[0, 0.25, 0.5, 0.75, 1].map(t => (
        <line key={t} x1="0" y1={chartH * t + 8} x2="600" y2={chartH * t + 8}
          stroke={C.surfaceBorder} strokeWidth="0.5" />
      ))}
      {/* bars */}
      {labels.map((lbl, li) => {
        const baseX = gap + li * (gap + barW * (stack ? 1 : datasets.length));
        return (
          <g key={li}>
            {datasets.map((ds, di) => {
              const v = ds.data[li] ?? 0;
              const bh = (Math.abs(v) / maxV) * chartH;
              const x = stack ? baseX : baseX + di * barW;
              const y = chartH - bh + 8;
              return <rect key={di} x={x} y={y} width={barW - 2} height={bh}
                fill={ds.color} rx="2" opacity="0.88" />;
            })}
            <text x={baseX + (barW * (stack ? 0.5 : datasets.length / 2)) - 2}
              y={height - 6} textAnchor="middle" fontSize="9" fill={C.textMuted}>{lbl}</text>
          </g>
        );
      })}
    </svg>
  );
}

function MultiLine({ labels, datasets, height = 220 }) {
  const allVals = datasets.flatMap(d => d.data.filter(Boolean));
  const min = Math.min(...allVals), max = Math.max(...allVals);
  const range = max - min || 1;
  const chartH = height - 40;
  const n = labels.length;

  return (
    <svg width="100%" viewBox={`0 0 600 ${height}`} preserveAspectRatio="xMidYMid meet">
      {[0, 0.25, 0.5, 0.75, 1].map(t => (
        <line key={t} x1="0" y1={chartH * t + 8} x2="600" y2={chartH * t + 8}
          stroke={C.surfaceBorder} strokeWidth="0.5" />
      ))}
      {datasets.map((ds, di) => {
        const pts = ds.data.map((v, i) => {
          if (v == null) return null;
          const x = (i / (n - 1)) * 580 + 10;
          const y = ((max - v) / range) * chartH + 8;
          return `${x},${y}`;
        }).filter(Boolean).join(" ");
        return (
          <g key={di}>
            <polyline points={pts} fill="none" stroke={ds.color}
              strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"
              strokeDasharray={di > 0 ? (di > 1 ? "6 3" : "none") : "none"} />
            {ds.data.map((v, i) => {
              if (v == null) return null;
              const x = (i / (n - 1)) * 580 + 10;
              const y = ((max - v) / range) * chartH + 8;
              return <circle key={i} cx={x} cy={y} r="3" fill={ds.color} stroke="white" strokeWidth="1" />;
            })}
          </g>
        );
      })}
      {labels.map((lbl, i) => (
        <text key={i} x={(i / (n - 1)) * 580 + 10} y={height - 6}
          textAnchor="middle" fontSize="9" fill={C.textMuted}>{lbl}</text>
      ))}
    </svg>
  );
}

// ─── HELPER COMPONENTS ───────────────────────────────────────────────────────
const fmt = (v, type = "number") => {
  if (v == null || isNaN(v)) return "—";
  if (type === "pct") return `${v > 0 ? "+" : ""}${v.toFixed(1)}%`;
  if (type === "ratio") return v.toFixed(2) + "x";
  if (type === "M") return `₹${(v / 1000).toFixed(1)}Cr`;
  if (type === "abs") return v.toFixed(1);
  return v.toLocaleString();
};

const fmtK = (v) => {
  if (!v || isNaN(v)) return "—";
  if (Math.abs(v) >= 100000) return `₹${(v / 100000).toFixed(1)}L`;
  if (Math.abs(v) >= 1000) return `₹${(v / 1000).toFixed(1)}K`;
  return `₹${v}`;
};

const delta = (curr, prev) => {
  if (!prev || !curr) return null;
  return ((curr - prev) / Math.abs(prev)) * 100;
};

function KPICard({ label, value, sub, trend, color = C.blue, mini, icon }) {
  const up = trend > 0;
  return (
    <div style={{ background: C.surface, border: `1px solid ${C.surfaceBorder}`, borderRadius: 12,
      padding: "1rem 1.25rem", display: "flex", flexDirection: "column", gap: 4 }}>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start" }}>
        <span style={{ fontSize: 11, color: C.textMuted, textTransform: "uppercase", letterSpacing: "0.06em", fontWeight: 500 }}>{label}</span>
        {trend != null && (
          <span style={{ fontSize: 11, color: up ? C.emerald : C.red, fontWeight: 600,
            background: up ? "#ECFDF5" : "#FEF2F2", padding: "2px 6px", borderRadius: 4 }}>
            {up ? "▲" : "▼"} {Math.abs(trend).toFixed(1)}%
          </span>
        )}
      </div>
      <div style={{ fontSize: 22, fontWeight: 600, color, lineHeight: 1.2 }}>{value}</div>
      {sub && <div style={{ fontSize: 11, color: C.textMuted }}>{sub}</div>}
      {mini && <div style={{ marginTop: 4 }}><MiniLine data={mini} color={color} height={32} /></div>}
    </div>
  );
}

function RatioRow({ label, value, bench, trend, good = "high", format = "ratio" }) {
  const v = parseFloat(value);
  const b = parseFloat(bench);
  const isGood = good === "high" ? v >= b : v <= b;
  const pct = bench ? Math.min(100, Math.max(0, good === "high" ? (v / (b * 2)) * 100 : (1 - v / (b * 2)) * 100)) : 50;
  return (
    <div style={{ display: "grid", gridTemplateColumns: "1fr 80px 80px 80px", gap: 8,
      alignItems: "center", padding: "8px 0", borderBottom: `1px solid ${C.surfaceBorder}` }}>
      <span style={{ fontSize: 12, color: C.textPrimary }}>{label}</span>
      <span style={{ fontSize: 13, fontWeight: 600, color: C.textPrimary, textAlign: "right" }}>
        {format === "pct" ? `${v?.toFixed(1)}%` : format === "ratio" ? `${v?.toFixed(2)}x` : v?.toFixed(1)}
      </span>
      <span style={{ fontSize: 11, color: C.textMuted, textAlign: "right" }}>{bench ?? "—"}</span>
      <div style={{ display: "flex", alignItems: "center", gap: 4 }}>
        <div style={{ flex: 1, height: 4, background: C.surfaceAlt, borderRadius: 2 }}>
          <div style={{ width: `${pct}%`, height: "100%", background: isGood ? C.emerald : C.amber, borderRadius: 2 }} />
        </div>
        <span style={{ width: 8, height: 8, borderRadius: "50%", background: isGood ? C.emerald : C.amber, flexShrink: 0 }} />
      </div>
    </div>
  );
}

// ─── EDITABLE TABLE ───────────────────────────────────────────────────────────
function EditableTable({ title, rows, years, data, onChange }) {
  return (
    <div style={{ marginBottom: "2rem" }}>
      <h3 style={{ fontSize: 14, fontWeight: 600, color: C.textSecondary, marginBottom: 12,
        textTransform: "uppercase", letterSpacing: "0.05em" }}>{title}</h3>
      <div style={{ overflowX: "auto" }}>
        <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 12 }}>
          <thead>
            <tr style={{ background: C.navyMid }}>
              <th style={{ padding: "8px 12px", textAlign: "left", color: "white", fontWeight: 500, width: 200 }}>Item</th>
              {years.map(y => (
                <th key={y} style={{ padding: "8px 12px", textAlign: "right", color: "white", fontWeight: 500 }}>{y}</th>
              ))}
            </tr>
          </thead>
          <tbody>
            {rows.map((row, ri) => (
              <tr key={row.key} style={{ background: ri % 2 === 0 ? C.surface : C.surfaceAlt,
                borderBottom: `1px solid ${C.surfaceBorder}` }}>
                <td style={{ padding: "6px 12px", color: row.bold ? C.textPrimary : C.textSecondary,
                  fontWeight: row.bold ? 600 : 400, paddingLeft: row.indent ? 24 : 12 }}>
                  {row.label}
                </td>
                {years.map((y, yi) => (
                  <td key={y} style={{ padding: "4px 8px", textAlign: "right" }}>
                    {row.calc ? (
                      <span style={{ fontSize: 12, color: row.bold ? C.textPrimary : C.textSecondary,
                        fontWeight: row.bold ? 600 : 400 }}>
                        {(data[row.key]?.[yi] ?? 0).toLocaleString()}
                      </span>
                    ) : (
                      <input type="number"
                        value={data[row.key]?.[yi] ?? ""}
                        onChange={e => onChange(row.key, yi, parseFloat(e.target.value) || 0)}
                        style={{ width: "100%", textAlign: "right", border: "none", background: "transparent",
                          fontSize: 12, color: C.textPrimary, outline: "none", padding: "2px 4px" }} />
                    )}
                  </td>
                ))}
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
}

// ─── DUPONT ANALYSIS ─────────────────────────────────────────────────────────
function DuPontCard({ ratios }) {
  const latest = ratios[ratios.length - 1];
  const nm = latest.netMargin / 100;
  const at = latest.assetTurnover;
  const lev = latest.ta / latest.equity;
  const roe = nm * at * lev * 100;
  const steps = [
    { label: "Net Margin", value: `${latest.netMargin?.toFixed(1)}%`, color: C.blue },
    { label: "×", value: "", color: C.textMuted },
    { label: "Asset Turnover", value: `${at?.toFixed(2)}x`, color: C.teal },
    { label: "×", value: "", color: C.textMuted },
    { label: "Equity Mult.", value: `${lev?.toFixed(2)}x`, color: C.amber },
    { label: "=", value: "", color: C.textMuted },
    { label: "ROE", value: `${roe?.toFixed(1)}%`, color: C.emerald },
  ];
  return (
    <div style={{ display: "flex", alignItems: "center", gap: 8, flexWrap: "wrap", padding: "1rem 0" }}>
      {steps.map((s, i) => s.label === "×" || s.label === "=" ? (
        <span key={i} style={{ fontSize: 20, color: C.textMuted, fontWeight: 300 }}>{s.label}</span>
      ) : (
        <div key={i} style={{ background: C.surfaceAlt, border: `1px solid ${C.surfaceBorder}`,
          borderRadius: 10, padding: "12px 18px", textAlign: "center", minWidth: 120,
          borderTop: `3px solid ${s.color}` }}>
          <div style={{ fontSize: 18, fontWeight: 700, color: s.color }}>{s.value}</div>
          <div style={{ fontSize: 10, color: C.textMuted, marginTop: 2 }}>{s.label}</div>
        </div>
      ))}
    </div>
  );
}

// ─── HEALTH SCORE ─────────────────────────────────────────────────────────────
function HealthScore({ ratios }) {
  const latest = ratios[ratios.length - 1];
  const scores = [
    { cat: "Profitability", score: Math.min(100, Math.max(0, (latest.netMargin / 20) * 100)), color: C.blue },
    { cat: "Liquidity", score: Math.min(100, Math.max(0, (latest.currentRatio / 3) * 100)), color: C.teal },
    { cat: "Solvency", score: Math.min(100, Math.max(0, (1 - latest.debtToAssets) * 100)), color: C.emerald },
    { cat: "Efficiency", score: Math.min(100, Math.max(0, (latest.assetTurnover / 2) * 100)), color: C.amber },
    { cat: "Cash Flow", score: Math.min(100, Math.max(0, (latest.cfoToRevenue / 25) * 100)), color: "#8B5CF6" },
  ];
  const overall = scores.reduce((a, s) => a + s.score, 0) / scores.length;
  const grade = overall >= 80 ? "A" : overall >= 65 ? "B" : overall >= 50 ? "C" : "D";

  return (
    <div style={{ display: "grid", gridTemplateColumns: "auto 1fr", gap: 24, alignItems: "center" }}>
      <div style={{ textAlign: "center", width: 120 }}>
        <svg width="120" height="120" viewBox="0 0 120 120">
          <circle cx="60" cy="60" r="50" fill="none" stroke={C.surfaceBorder} strokeWidth="10" />
          <circle cx="60" cy="60" r="50" fill="none" stroke={overall >= 65 ? C.emerald : overall >= 50 ? C.amber : C.red}
            strokeWidth="10" strokeDasharray={`${overall * 3.14} 314`}
            transform="rotate(-90 60 60)" strokeLinecap="round" />
          <text x="60" y="56" textAnchor="middle" fontSize="28" fontWeight="700" fill={C.textPrimary}>{grade}</text>
          <text x="60" y="74" textAnchor="middle" fontSize="11" fill={C.textMuted}>{overall.toFixed(0)}/100</text>
        </svg>
        <div style={{ fontSize: 11, color: C.textMuted, marginTop: 4 }}>Financial Health</div>
      </div>
      <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
        {scores.map(s => (
          <div key={s.cat}>
            <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 4 }}>
              <span style={{ fontSize: 12, color: C.textSecondary }}>{s.cat}</span>
              <span style={{ fontSize: 12, fontWeight: 600, color: s.color }}>{s.score.toFixed(0)}</span>
            </div>
            <div style={{ height: 6, background: C.surfaceAlt, borderRadius: 3 }}>
              <div style={{ width: `${s.score}%`, height: "100%", background: s.color, borderRadius: 3 }} />
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

// ─── COMMON SIZE TABLE ────────────────────────────────────────────────────────
function CommonSizeTable({ is, years }) {
  const items = [
    { label: "Revenue", key: "revenue", bold: true },
    { label: "COGS", key: "cogs" },
    { label: "Gross Profit", key: "grossProfit", bold: true },
    { label: "Operating Expenses", key: "operatingExpenses" },
    { label: "EBITDA", key: "ebitda", bold: true },
    { label: "EBIT", key: "ebit", bold: true },
    { label: "Net Income", key: "netIncome", bold: true },
  ];
  return (
    <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 12 }}>
      <thead>
        <tr style={{ background: C.navyMid }}>
          <th style={{ padding: "8px 12px", textAlign: "left", color: "white", fontWeight: 500 }}>Item</th>
          {years.map(y => <th key={y} style={{ padding: "8px 12px", textAlign: "right", color: "white", fontWeight: 500 }}>{y}</th>)}
        </tr>
      </thead>
      <tbody>
        {items.map((row, ri) => (
          <tr key={row.key} style={{ background: ri % 2 === 0 ? C.surface : C.surfaceAlt,
            borderBottom: `1px solid ${C.surfaceBorder}` }}>
            <td style={{ padding: "6px 12px", color: row.bold ? C.textPrimary : C.textSecondary,
              fontWeight: row.bold ? 600 : 400 }}>{row.label}</td>
            {years.map((y, yi) => {
              const pct = (is[row.key][yi] / is.revenue[yi]) * 100;
              return (
                <td key={y} style={{ padding: "6px 12px", textAlign: "right" }}>
                  <span style={{ fontSize: 12, color: row.bold ? C.blue : C.textSecondary,
                    fontWeight: row.bold ? 600 : 400 }}>{pct.toFixed(1)}%</span>
                </td>
              );
            })}
          </tr>
        ))}
      </tbody>
    </table>
  );
}

// ─── MAIN APP ─────────────────────────────────────────────────────────────────
export default function FinancialPlatform() {
  const [activeTab, setActiveTab] = useState("executive");
  const [activeInput, setActiveInput] = useState("income");
  const [years] = useState(defaultYears);
  const [is, setIS] = useState(defaultIS);
  const [bs, setBS] = useState(defaultBS);
  const [cf, setCF] = useState(defaultCF);
  const [companyName, setCompanyName] = useState("Acme Industries Ltd.");
  const [ticker, setTicker] = useState("ACME.NS");
  const [industry, setIndustry] = useState("Industrials · BSE Listed");
  const [sharePrice, setSharePrice] = useState(285);
  const [marketCap, setMarketCap] = useState(142500);
  const [sidebar, setSidebar] = useState(true);

  const ratios = useMemo(() => calcRatios(is, bs, cf, years), [is, bs, cf, years]);
  const latest = ratios[ratios.length - 1];
  const prev = ratios[ratios.length - 2];

  const updateIS = useCallback((key, yi, val) => {
    setIS(prev => {
      const next = { ...prev, [key]: [...prev[key]] };
      next[key][yi] = val;
      // Recalc derived
      next.grossProfit = next.revenue.map((r, i) => r - next.cogs[i]);
      next.ebitda = next.grossProfit.map((gp, i) => gp - next.operatingExpenses[i]);
      next.ebit = next.ebitda.map((e, i) => e - next.depreciation[i]);
      next.ebt = next.ebit.map((e, i) => e - next.interestExpense[i]);
      next.netIncome = next.ebt.map((e, i) => e - next.tax[i]);
      return next;
    });
  }, []);

  const updateBS = useCallback((key, yi, val) => {
    setBS(prev => {
      const next = { ...prev, [key]: [...prev[key]] };
      next[key][yi] = val;
      return next;
    });
  }, []);

  const updateCF = useCallback((key, yi, val) => {
    setCF(prev => {
      const next = { ...prev, [key]: [...prev[key]] };
      next[key][yi] = val;
      next.cfo = next.cfoNetIncome.map((n, i) => n + next.cfoDA[i] + next.cfoWorkingCapital[i] + next.cfoOther[i]);
      next.cfi = next.cfiCapex.map((c, i) => c + next.cfiAcquisitions[i] + next.cfiOther[i]);
      next.cff = next.cffDebtRepayment.map((d, i) => d + next.cffDividends[i] + next.cffOther[i]);
      next.netCashChange = next.cfo.map((c, i) => c + next.cfi[i] + next.cff[i]);
      return next;
    });
  }, []);

  const cagr5 = (arr) => {
    const v0 = arr[0], vn = arr[arr.length - 1];
    if (!v0 || !vn) return null;
    return ((Math.pow(vn / v0, 1 / (arr.length - 1)) - 1) * 100).toFixed(1);
  };

  const tabs = [
    { id: "executive", label: "Executive Summary" },
    { id: "pnl", label: "P&L Analysis" },
    { id: "balance", label: "Balance Sheet" },
    { id: "cashflow", label: "Cash Flow" },
    { id: "ratios", label: "Ratio Analysis" },
    { id: "health", label: "Financial Health" },
    { id: "advanced", label: "Advanced Analytics" },
    { id: "investor", label: "Investor Dashboard" },
    { id: "data", label: "Data Explorer" },
  ];

  const ev = marketCap + latest.totalDebt - latest.cash;
  const evEbitda = (ev / latest.ebitda).toFixed(1);
  const pe = (sharePrice / latest.eps).toFixed(1);
  const pb = (sharePrice / latest.bvps).toFixed(1);

  return (
    <div style={{ minHeight: "100vh", background: C.surfaceAlt, fontFamily: "system-ui, -apple-system, sans-serif" }}>
      {/* ── HEADER ── */}
      <div style={{ background: C.navy, padding: "0 24px", display: "flex", alignItems: "center",
        height: 56, gap: 16, borderBottom: `2px solid ${C.blue}` }}>
        <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
          <div style={{ width: 28, height: 28, background: C.blue, borderRadius: 6, display: "flex",
            alignItems: "center", justifyContent: "center" }}>
            <span style={{ color: "white", fontSize: 14, fontWeight: 700 }}>F</span>
          </div>
          <span style={{ color: "white", fontSize: 15, fontWeight: 600, letterSpacing: "-0.02em" }}>FintelliQ</span>
          <span style={{ color: "#334155", fontSize: 13 }}>|</span>
          <span style={{ color: "#94A3B8", fontSize: 12 }}>Financial Intelligence Platform</span>
        </div>
        <div style={{ flex: 1 }} />
        <div style={{ display: "flex", alignItems: "center", gap: 16 }}>
          <input value={companyName} onChange={e => setCompanyName(e.target.value)}
            style={{ background: "transparent", border: "none", color: "white", fontSize: 14,
              fontWeight: 600, outline: "none", minWidth: 180, textAlign: "right" }} />
          <div style={{ textAlign: "right" }}>
            <div style={{ fontSize: 11, color: "#94A3B8" }}>{ticker}</div>
            <div style={{ fontSize: 11, color: "#64748B" }}>{industry}</div>
          </div>
          <div style={{ background: "#1E293B", borderRadius: 6, padding: "4px 10px" }}>
            <span style={{ color: "#22C55E", fontSize: 12, fontWeight: 600 }}>₹{sharePrice}</span>
            <span style={{ color: "#94A3B8", fontSize: 10, marginLeft: 4 }}>NSE</span>
          </div>
          <button onClick={() => setSidebar(s => !s)}
            style={{ background: "#1E293B", border: "none", color: "#94A3B8", padding: "6px 12px",
              borderRadius: 6, cursor: "pointer", fontSize: 12 }}>
            {sidebar ? "Hide Input" : "Show Input"}
          </button>
        </div>
      </div>

      {/* ── NAV TABS ── */}
      <div style={{ background: C.navyMid, padding: "0 24px", display: "flex", gap: 2, overflowX: "auto" }}>
        {tabs.map(t => (
          <button key={t.id} onClick={() => setActiveTab(t.id)}
            style={{ padding: "10px 14px", background: activeTab === t.id ? C.blue : "transparent",
              border: "none", color: activeTab === t.id ? "white" : "#94A3B8",
              fontSize: 12, cursor: "pointer", borderRadius: "6px 6px 0 0", fontWeight: activeTab === t.id ? 600 : 400,
              whiteSpace: "nowrap", transition: "all 0.15s" }}>
            {t.label}
          </button>
        ))}
      </div>

      {/* ── BODY ── */}
      <div style={{ display: "flex", gap: 0, minHeight: "calc(100vh - 110px)" }}>
        {/* SIDEBAR DATA INPUT */}
        {sidebar && (
          <div style={{ width: 320, flexShrink: 0, background: C.surface, borderRight: `1px solid ${C.surfaceBorder}`,
            overflowY: "auto", padding: "16px" }}>
            <div style={{ marginBottom: 12 }}>
              <div style={{ display: "flex", gap: 4 }}>
                {["income", "balance", "cashflow"].map(t => (
                  <button key={t} onClick={() => setActiveInput(t)}
                    style={{ flex: 1, padding: "6px 8px", background: activeInput === t ? C.navy : C.surfaceAlt,
                      border: `1px solid ${activeInput === t ? C.navy : C.surfaceBorder}`, color: activeInput === t ? "white" : C.textSecondary,
                      borderRadius: 6, cursor: "pointer", fontSize: 10, fontWeight: 500 }}>
                    {t === "income" ? "P&L" : t === "balance" ? "Balance Sheet" : "Cash Flow"}
                  </button>
                ))}
              </div>
            </div>

            {activeInput === "income" && (
              <div>
                <CompactInputTable title="Income Statement" years={years}
                  rows={[
                    { key: "revenue", label: "Revenue" },
                    { key: "cogs", label: "COGS" },
                    { key: "operatingExpenses", label: "Opex" },
                    { key: "depreciation", label: "D&A" },
                    { key: "interestExpense", label: "Interest" },
                    { key: "tax", label: "Tax" },
                    { key: "shares", label: "Shares (000s)" },
                  ]}
                  data={is} onChange={updateIS} />
                <div style={{ padding: "8px 0", borderTop: `1px solid ${C.surfaceBorder}` }}>
                  <div style={{ fontSize: 10, color: C.textMuted, marginBottom: 6, textTransform: "uppercase", fontWeight: 600 }}>Calculated</div>
                  {[
                    { key: "grossProfit", label: "Gross Profit" },
                    { key: "ebitda", label: "EBITDA" },
                    { key: "ebit", label: "EBIT" },
                    { key: "netIncome", label: "Net Income" },
                  ].map(row => (
                    <div key={row.key} style={{ display: "flex", justifyContent: "space-between",
                      padding: "3px 0", fontSize: 11 }}>
                      <span style={{ color: C.textSecondary }}>{row.label}</span>
                      <div style={{ display: "flex", gap: 8 }}>
                        {years.map((y, yi) => (
                          <span key={y} style={{ color: C.blue, fontWeight: 600, fontSize: 10 }}>
                            {(is[row.key]?.[yi] ?? 0).toLocaleString()}
                          </span>
                        ))}
                      </div>
                    </div>
                  ))}
                </div>
              </div>
            )}

            {activeInput === "balance" && (
              <CompactInputTable title="Balance Sheet" years={years}
                rows={[
                  { key: "cash", label: "Cash" },
                  { key: "receivables", label: "Receivables" },
                  { key: "inventory", label: "Inventory" },
                  { key: "ppe", label: "PP&E" },
                  { key: "intangibles", label: "Intangibles" },
                  { key: "payables", label: "Payables" },
                  { key: "shortTermDebt", label: "ST Debt" },
                  { key: "longTermDebt", label: "LT Debt" },
                  { key: "equity", label: "Equity" },
                ]}
                data={bs} onChange={updateBS} />
            )}

            {activeInput === "cashflow" && (
              <CompactInputTable title="Cash Flow" years={years}
                rows={[
                  { key: "cfoDA", label: "D&A (Add back)" },
                  { key: "cfoWorkingCapital", label: "WC Change" },
                  { key: "cfiCapex", label: "CapEx" },
                  { key: "cffDebtRepayment", label: "Debt Repayment" },
                  { key: "cffDividends", label: "Dividends" },
                ]}
                data={cf} onChange={updateCF} />
            )}

            {/* Validation */}
            <BSValidation bs={bs} years={years} />

            {/* Market inputs */}
            <div style={{ marginTop: 16, padding: "12px", background: C.surfaceAlt, borderRadius: 8 }}>
              <div style={{ fontSize: 10, color: C.textMuted, marginBottom: 8, textTransform: "uppercase", fontWeight: 600 }}>Market Data</div>
              {[
                { label: "Share Price (₹)", val: sharePrice, set: setSharePrice },
                { label: "Market Cap (₹L)", val: marketCap, set: setMarketCap },
              ].map(f => (
                <div key={f.label} style={{ display: "flex", justifyContent: "space-between", alignItems: "center",
                  marginBottom: 6, fontSize: 11 }}>
                  <span style={{ color: C.textSecondary }}>{f.label}</span>
                  <input type="number" value={f.val} onChange={e => f.set(parseFloat(e.target.value) || 0)}
                    style={{ width: 90, textAlign: "right", border: `1px solid ${C.surfaceBorder}`,
                      borderRadius: 4, padding: "2px 6px", fontSize: 11, background: C.surface }} />
                </div>
              ))}
            </div>
          </div>
        )}

        {/* MAIN CONTENT */}
        <div style={{ flex: 1, padding: "20px 24px", overflowY: "auto" }}>

          {/* ════ PAGE 1: EXECUTIVE SUMMARY ════ */}
          {activeTab === "executive" && (
            <div>
              <SectionHeader title="Executive Summary" sub={`${companyName} · ${years[0]}–${years[years.length - 1]}`} />

              {/* Top KPIs */}
              <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(160px, 1fr))", gap: 12, marginBottom: 20 }}>
                <KPICard label="Revenue" value={fmtK(latest.revenue)} trend={latest.revenueGrowth}
                  color={C.blue} mini={is.revenue} />
                <KPICard label="EBITDA" value={fmtK(latest.ebitda)} trend={latest.ebitdaGrowth}
                  color={C.teal} mini={is.ebitda} />
                <KPICard label="Net Income" value={fmtK(latest.netIncome)} trend={latest.niGrowth}
                  color={C.emerald} mini={is.netIncome} />
                <KPICard label="EBITDA Margin" value={`${latest.ebitdaMargin?.toFixed(1)}%`}
                  trend={prev ? latest.ebitdaMargin - prev.ebitdaMargin : null} color={C.blue} />
                <KPICard label="ROE" value={`${latest.roe?.toFixed(1)}%`}
                  trend={prev ? latest.roe - prev.roe : null} color="#8B5CF6" />
                <KPICard label="Net Debt / EBITDA" value={`${latest.netDebtToEBITDA?.toFixed(2)}x`}
                  color={C.amber} />
              </div>

              {/* Charts Row */}
              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="Revenue & EBITDA Trend">
                  <BarChart labels={years}
                    datasets={[
                      { label: "Revenue", data: is.revenue, color: C.blue },
                      { label: "EBITDA", data: is.ebitda, color: C.teal },
                    ]} height={180} />
                  <Legend items={[{ label: "Revenue", color: C.blue }, { label: "EBITDA", color: C.teal }]} />
                </ChartCard>
                <ChartCard title="Net Income & FCF">
                  <MultiLine labels={years} height={180}
                    datasets={[
                      { label: "Net Income", data: is.netIncome, color: C.emerald },
                      { label: "FCF", data: ratios.map(r => r.fcf), color: C.amber },
                    ]} />
                  <Legend items={[{ label: "Net Income", color: C.emerald }, { label: "FCF", color: C.amber }]} />
                </ChartCard>
              </div>

              {/* CAGR + Market Data */}
              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="5-Year CAGR Metrics">
                  <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
                    {[
                      { label: "Revenue CAGR", val: cagr5(is.revenue), color: C.blue },
                      { label: "EBITDA CAGR", val: cagr5(is.ebitda), color: C.teal },
                      { label: "Net Income CAGR", val: cagr5(is.netIncome), color: C.emerald },
                      { label: "Equity CAGR", val: cagr5(bs.equity), color: "#8B5CF6" },
                      { label: "CFO CAGR", val: cagr5(cf.cfo), color: C.amber },
                      { label: "Asset CAGR", val: cagr5(bs.totalAssets), color: C.textSecondary },
                    ].map(m => (
                      <div key={m.label} style={{ background: C.surfaceAlt, borderRadius: 8, padding: "10px 12px",
                        borderLeft: `3px solid ${m.color}` }}>
                        <div style={{ fontSize: 11, color: C.textMuted }}>{m.label}</div>
                        <div style={{ fontSize: 20, fontWeight: 700, color: m.color }}>{m.val}%</div>
                      </div>
                    ))}
                  </div>
                </ChartCard>
                <ChartCard title="Valuation Snapshot">
                  <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
                    {[
                      { label: "Market Cap", val: `₹${(marketCap / 100000).toFixed(0)}L Cr` },
                      { label: "Enterprise Value", val: `₹${(ev / 100000).toFixed(0)}L Cr` },
                      { label: "EV/EBITDA", val: `${evEbitda}x`, highlight: true },
                      { label: "P/E Ratio", val: `${pe}x`, highlight: true },
                      { label: "P/B Ratio", val: `${pb}x`, highlight: true },
                      { label: "EPS", val: `₹${latest.eps}` },
                      { label: "Book Value / Share", val: `₹${latest.bvps}` },
                    ].map(r => (
                      <div key={r.label} style={{ display: "flex", justifyContent: "space-between",
                        padding: "6px 0", borderBottom: `1px solid ${C.surfaceBorder}` }}>
                        <span style={{ fontSize: 12, color: C.textSecondary }}>{r.label}</span>
                        <span style={{ fontSize: 13, fontWeight: r.highlight ? 700 : 500,
                          color: r.highlight ? C.blue : C.textPrimary }}>{r.val}</span>
                      </div>
                    ))}
                  </div>
                </ChartCard>
              </div>

              {/* Margin Trend */}
              <ChartCard title="Margin Trend Analysis">
                <MultiLine labels={years} height={180}
                  datasets={[
                    { label: "Gross Margin %", data: ratios.map(r => r.grossMargin), color: C.blue },
                    { label: "EBITDA Margin %", data: ratios.map(r => r.ebitdaMargin), color: C.teal },
                    { label: "Net Margin %", data: ratios.map(r => r.netMargin), color: C.emerald },
                  ]} />
                <Legend items={[
                  { label: "Gross Margin", color: C.blue },
                  { label: "EBITDA Margin", color: C.teal },
                  { label: "Net Margin", color: C.emerald },
                ]} />
              </ChartCard>
            </div>
          )}

          {/* ════ PAGE 2: P&L ANALYSIS ════ */}
          {activeTab === "pnl" && (
            <div>
              <SectionHeader title="Profit & Loss Analysis" sub="Income Statement Breakdown" />
              <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 12, marginBottom: 20 }}>
                {[
                  { label: "Revenue", val: fmtK(latest.revenue), trend: latest.revenueGrowth, color: C.blue },
                  { label: "Gross Profit", val: fmtK(latest.grossProfit), trend: prev ? delta(latest.grossProfit, prev.grossProfit) : null, color: C.teal },
                  { label: "EBITDA", val: fmtK(latest.ebitda), trend: latest.ebitdaGrowth, color: C.emerald },
                  { label: "Net Income", val: fmtK(latest.netIncome), trend: latest.niGrowth, color: "#8B5CF6" },
                ].map(k => <KPICard key={k.label} {...k} />)}
              </div>

              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="Revenue Growth (YoY %)">
                  <BarChart labels={years.slice(1)}
                    datasets={[{ label: "Revenue Growth", data: ratios.slice(1).map(r => r.revenueGrowth), color: C.blue }]} height={180} />
                </ChartCard>
                <ChartCard title="Cost Structure (% of Revenue)">
                  <BarChart labels={years} height={180} stack
                    datasets={[
                      { label: "COGS", data: is.cogs.map((v, i) => (v / is.revenue[i]) * 100), color: C.red },
                      { label: "Opex", data: is.operatingExpenses.map((v, i) => (v / is.revenue[i]) * 100), color: C.amber },
                    ]} />
                  <Legend items={[{ label: "COGS %", color: C.red }, { label: "Opex %", color: C.amber }]} />
                </ChartCard>
              </div>

              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="PAT & EBIT Trend">
                  <MultiLine labels={years} height={180}
                    datasets={[
                      { label: "EBIT", data: is.ebit, color: C.blue },
                      { label: "Net Income", data: is.netIncome, color: C.emerald },
                    ]} />
                  <Legend items={[{ label: "EBIT", color: C.blue }, { label: "PAT", color: C.emerald }]} />
                </ChartCard>
                <ChartCard title="Margin Analysis (%)">
                  <MultiLine labels={years} height={180}
                    datasets={[
                      { label: "Gross Margin", data: ratios.map(r => r.grossMargin), color: C.blue },
                      { label: "EBITDA Margin", data: ratios.map(r => r.ebitdaMargin), color: C.teal },
                      { label: "Net Margin", data: ratios.map(r => r.netMargin), color: C.emerald },
                    ]} />
                  <Legend items={[
                    { label: "Gross Margin", color: C.blue },
                    { label: "EBITDA Margin", color: C.teal },
                    { label: "Net Margin", color: C.emerald },
                  ]} />
                </ChartCard>
              </div>

              <ChartCard title="Common Size Income Statement (% of Revenue)">
                <CommonSizeTable is={is} years={years} />
              </ChartCard>
            </div>
          )}

          {/* ════ PAGE 3: BALANCE SHEET ════ */}
          {activeTab === "balance" && (
            <div>
              <SectionHeader title="Balance Sheet Analysis" sub="Assets, Liabilities & Equity" />
              <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 12, marginBottom: 20 }}>
                {[
                  { label: "Total Assets", val: fmtK(latest.ta), trend: prev ? delta(latest.ta, prev.ta) : null, color: C.blue },
                  { label: "Net Worth", val: fmtK(latest.equity), trend: prev ? delta(latest.equity, prev.equity) : null, color: C.emerald },
                  { label: "Total Debt", val: fmtK(latest.totalDebt), trend: null, color: C.amber },
                  { label: "Working Capital", val: fmtK(latest.workingCapital), trend: null, color: C.teal },
                ].map(k => <KPICard key={k.label} {...k} />)}
              </div>

              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="Assets Composition">
                  <BarChart labels={years} height={180} stack
                    datasets={[
                      { label: "Current Assets", data: bs.totalCurrentAssets, color: C.blue },
                      { label: "Fixed Assets", data: bs.ppe, color: C.teal },
                      { label: "Intangibles", data: bs.intangibles, color: C.textMuted },
                    ]} />
                  <Legend items={[
                    { label: "Current Assets", color: C.blue },
                    { label: "PP&E", color: C.teal },
                    { label: "Intangibles", color: C.textMuted },
                  ]} />
                </ChartCard>
                <ChartCard title="Liabilities & Equity">
                  <BarChart labels={years} height={180} stack
                    datasets={[
                      { label: "ST Debt", data: bs.shortTermDebt, color: C.red },
                      { label: "LT Debt", data: bs.longTermDebt, color: C.amber },
                      { label: "Other Liabilities", data: bs.totalCurrentLiabilities.map((v, i) => v - bs.shortTermDebt[i]), color: "#94A3B8" },
                      { label: "Equity", data: bs.equity, color: C.emerald },
                    ]} />
                  <Legend items={[
                    { label: "ST Debt", color: C.red },
                    { label: "LT Debt", color: C.amber },
                    { label: "Other Liab.", color: "#94A3B8" },
                    { label: "Equity", color: C.emerald },
                  ]} />
                </ChartCard>
              </div>

              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="Debt vs Equity Trend">
                  <MultiLine labels={years} height={180}
                    datasets={[
                      { label: "Total Debt", data: bs.shortTermDebt.map((v, i) => v + bs.longTermDebt[i]), color: C.amber },
                      { label: "Equity", data: bs.equity, color: C.emerald },
                    ]} />
                  <Legend items={[{ label: "Debt", color: C.amber }, { label: "Equity", color: C.emerald }]} />
                </ChartCard>
                <ChartCard title="Working Capital Components">
                  <BarChart labels={years} height={180}
                    datasets={[
                      { label: "Receivables", data: bs.receivables, color: C.blue },
                      { label: "Inventory", data: bs.inventory, color: C.teal },
                      { label: "Payables", data: bs.payables, color: C.red },
                    ]} />
                  <Legend items={[
                    { label: "Receivables", color: C.blue },
                    { label: "Inventory", color: C.teal },
                    { label: "Payables", color: C.red },
                  ]} />
                </ChartCard>
              </div>

              {/* Balance Sheet Validation */}
              <ChartCard title="Balance Sheet Integrity Check">
                <div style={{ display: "grid", gridTemplateColumns: "repeat(5, 1fr)", gap: 8 }}>
                  {years.map((y, yi) => {
                    const ta = bs.totalAssets[yi];
                    const tle = bs.totalLiabilities[yi] + bs.equity[yi];
                    const ok = Math.abs(ta - tle) < 1;
                    return (
                      <div key={y} style={{ background: ok ? "#ECFDF5" : "#FEF2F2",
                        border: `1px solid ${ok ? "#A7F3D0" : "#FECACA"}`, borderRadius: 8, padding: "10px 12px" }}>
                        <div style={{ fontSize: 11, color: C.textMuted, marginBottom: 4 }}>{y}</div>
                        <div style={{ fontSize: 13, fontWeight: 600, color: ok ? C.emerald : C.red }}>
                          {ok ? "✓ Balanced" : "✗ Mismatch"}
                        </div>
                        <div style={{ fontSize: 10, color: C.textMuted }}>Δ {Math.abs(ta - tle).toLocaleString()}</div>
                      </div>
                    );
                  })}
                </div>
              </ChartCard>
            </div>
          )}

          {/* ════ PAGE 4: CASH FLOW ════ */}
          {activeTab === "cashflow" && (
            <div>
              <SectionHeader title="Cash Flow Analysis" sub="Operating, Investing & Financing" />
              <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 12, marginBottom: 20 }}>
                {[
                  { label: "Operating CF", val: fmtK(cf.cfo[cf.cfo.length - 1]), trend: prev ? delta(cf.cfo[cf.cfo.length - 1], cf.cfo[cf.cfo.length - 2]) : null, color: C.blue },
                  { label: "Free Cash Flow", val: fmtK(latest.fcf), trend: null, color: C.emerald },
                  { label: "CapEx", val: fmtK(Math.abs(cf.cfiCapex[cf.cfiCapex.length - 1])), trend: null, color: C.red },
                  { label: "CFO / Revenue", val: `${latest.cfoToRevenue?.toFixed(1)}%`, trend: null, color: C.teal },
                ].map(k => <KPICard key={k.label} {...k} />)}
              </div>

              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="Cash Flow Waterfall">
                  <BarChart labels={years} height={180}
                    datasets={[
                      { label: "CFO", data: cf.cfo, color: C.blue },
                      { label: "CFI", data: cf.cfi, color: C.red },
                      { label: "CFF", data: cf.cff, color: C.amber },
                    ]} />
                  <Legend items={[
                    { label: "Operating", color: C.blue },
                    { label: "Investing", color: C.red },
                    { label: "Financing", color: C.amber },
                  ]} />
                </ChartCard>
                <ChartCard title="Free Cash Flow & CapEx">
                  <MultiLine labels={years} height={180}
                    datasets={[
                      { label: "FCF", data: ratios.map(r => r.fcf), color: C.emerald },
                      { label: "CapEx", data: cf.cfiCapex.map(v => Math.abs(v)), color: C.amber },
                      { label: "CFO", data: cf.cfo, color: C.blue },
                    ]} />
                  <Legend items={[
                    { label: "FCF", color: C.emerald },
                    { label: "CapEx", color: C.amber },
                    { label: "CFO", color: C.blue },
                  ]} />
                </ChartCard>
              </div>

              <ChartCard title="Cash Balance Trend">
                <MultiLine labels={years} height={160}
                  datasets={[{ label: "Cash", data: bs.cash, color: C.blue }]} />
              </ChartCard>
            </div>
          )}

          {/* ════ PAGE 5: RATIO ANALYSIS ════ */}
          {activeTab === "ratios" && (
            <div>
              <SectionHeader title="Ratio Analysis Dashboard" sub="All financial ratios vs. benchmarks" />

              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="Profitability Ratios">
                  <div style={{ padding: "4px 0" }}>
                    <div style={{ display: "grid", gridTemplateColumns: "1fr 80px 80px 80px",
                      gap: 8, padding: "4px 0 8px", marginBottom: 4, borderBottom: `2px solid ${C.navy}` }}>
                      <span style={{ fontSize: 10, color: C.textMuted, fontWeight: 600 }}>METRIC</span>
                      <span style={{ fontSize: 10, color: C.textMuted, fontWeight: 600, textAlign: "right" }}>ACTUAL</span>
                      <span style={{ fontSize: 10, color: C.textMuted, fontWeight: 600, textAlign: "right" }}>BENCH</span>
                      <span style={{ fontSize: 10, color: C.textMuted, fontWeight: 600, textAlign: "right" }}>STATUS</span>
                    </div>
                    <RatioRow label="Gross Margin" value={latest.grossMargin} bench="35%" good="high" format="pct" />
                    <RatioRow label="EBITDA Margin" value={latest.ebitdaMargin} bench="20%" good="high" format="pct" />
                    <RatioRow label="Net Margin" value={latest.netMargin} bench="10%" good="high" format="pct" />
                    <RatioRow label="ROE" value={latest.roe} bench="15%" good="high" format="pct" />
                    <RatioRow label="ROA" value={latest.roa} bench="8%" good="high" format="pct" />
                    <RatioRow label="ROCE" value={latest.roce} bench="12%" good="high" format="pct" />
                  </div>
                </ChartCard>
                <ChartCard title="Liquidity & Solvency Ratios">
                  <div style={{ padding: "4px 0" }}>
                    <div style={{ display: "grid", gridTemplateColumns: "1fr 80px 80px 80px",
                      gap: 8, padding: "4px 0 8px", marginBottom: 4, borderBottom: `2px solid ${C.navy}` }}>
                      <span style={{ fontSize: 10, color: C.textMuted, fontWeight: 600 }}>METRIC</span>
                      <span style={{ fontSize: 10, color: C.textMuted, fontWeight: 600, textAlign: "right" }}>ACTUAL</span>
                      <span style={{ fontSize: 10, color: C.textMuted, fontWeight: 600, textAlign: "right" }}>BENCH</span>
                      <span style={{ fontSize: 10, color: C.textMuted, fontWeight: 600, textAlign: "right" }}>STATUS</span>
                    </div>
                    <RatioRow label="Current Ratio" value={latest.currentRatio} bench="2" good="high" format="ratio" />
                    <RatioRow label="Quick Ratio" value={latest.quickRatio} bench="1" good="high" format="ratio" />
                    <RatioRow label="Cash Ratio" value={latest.cashRatio} bench="0.5" good="high" format="ratio" />
                    <RatioRow label="Debt/Equity" value={latest.debtToEquity} bench="1" good="low" format="ratio" />
                    <RatioRow label="Interest Coverage" value={latest.interestCoverage} bench="3" good="high" format="ratio" />
                    <RatioRow label="Net Debt/EBITDA" value={latest.netDebtToEBITDA} bench="2" good="low" format="ratio" />
                  </div>
                </ChartCard>
              </div>

              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="Efficiency Ratios">
                  <div>
                    <RatioRow label="Asset Turnover" value={latest.assetTurnover} bench="1" good="high" format="ratio" />
                    <RatioRow label="Inventory Turnover" value={latest.inventoryTurnover} bench="6" good="high" format="ratio" />
                    <RatioRow label="Receivable Turnover" value={latest.receivableTurnover} bench="8" good="high" format="ratio" />
                    <RatioRow label="Payable Turnover" value={latest.payableTurnover} bench="6" good="low" format="ratio" />
                    <RatioRow label="DSO (days)" value={latest.dso} bench="45" good="low" format="abs" />
                    <RatioRow label="DIO (days)" value={latest.dio} bench="60" good="low" format="abs" />
                    <RatioRow label="DPO (days)" value={latest.dpo} bench="45" good="high" format="abs" />
                    <RatioRow label="Cash Conv. Cycle" value={latest.ccc} bench="60" good="low" format="abs" />
                  </div>
                </ChartCard>
                <ChartCard title="Ratio Trend (5Y)">
                  <MultiLine labels={years} height={180}
                    datasets={[
                      { label: "Current Ratio", data: ratios.map(r => r.currentRatio), color: C.blue },
                      { label: "D/E Ratio", data: ratios.map(r => r.debtToEquity), color: C.amber },
                      { label: "Interest Coverage", data: ratios.map(r => r.interestCoverage / 5), color: C.emerald },
                    ]} />
                  <Legend items={[
                    { label: "Current Ratio", color: C.blue },
                    { label: "D/E Ratio", color: C.amber },
                    { label: "Int. Coverage ÷5", color: C.emerald },
                  ]} />
                </ChartCard>
              </div>

              {/* Heatmap */}
              <ChartCard title="Ratio Heatmap (Historical Performance)">
                <RatioHeatmap ratios={ratios} years={years} />
              </ChartCard>
            </div>
          )}

          {/* ════ PAGE 6: FINANCIAL HEALTH ════ */}
          {activeTab === "health" && (
            <div>
              <SectionHeader title="Financial Health Dashboard" sub="Comprehensive strength & risk assessment" />

              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="Overall Financial Health Score">
                  <HealthScore ratios={ratios} />
                </ChartCard>
                <ChartCard title="Risk Assessment">
                  <RiskMatrix ratios={ratios} latest={latest} />
                </ChartCard>
              </div>

              <div style={{ display: "grid", gridTemplateColumns: "repeat(3, 1fr)", gap: 12, marginBottom: 20 }}>
                {[
                  { cat: "Liquidity", items: [
                    { label: "Current Ratio", val: `${latest.currentRatio}x`, ok: latest.currentRatio >= 1.5 },
                    { label: "Quick Ratio", val: `${latest.quickRatio}x`, ok: latest.quickRatio >= 1 },
                    { label: "Working Capital", val: fmtK(latest.workingCapital), ok: latest.workingCapital > 0 },
                  ]},
                  { cat: "Profitability", items: [
                    { label: "Net Margin", val: `${latest.netMargin?.toFixed(1)}%`, ok: latest.netMargin >= 8 },
                    { label: "ROE", val: `${latest.roe?.toFixed(1)}%`, ok: latest.roe >= 15 },
                    { label: "ROCE", val: `${latest.roce?.toFixed(1)}%`, ok: latest.roce >= 12 },
                  ]},
                  { cat: "Leverage", items: [
                    { label: "D/E Ratio", val: `${latest.debtToEquity}x`, ok: latest.debtToEquity <= 1 },
                    { label: "Interest Coverage", val: `${latest.interestCoverage}x`, ok: latest.interestCoverage >= 3 },
                    { label: "Net Debt/EBITDA", val: `${latest.netDebtToEBITDA}x`, ok: latest.netDebtToEBITDA <= 2 },
                  ]},
                ].map(section => (
                  <ChartCard key={section.cat} title={section.cat}>
                    {section.items.map(item => (
                      <div key={item.label} style={{ display: "flex", justifyContent: "space-between",
                        alignItems: "center", padding: "8px 0", borderBottom: `1px solid ${C.surfaceBorder}` }}>
                        <span style={{ fontSize: 12, color: C.textSecondary }}>{item.label}</span>
                        <div style={{ display: "flex", alignItems: "center", gap: 6 }}>
                          <span style={{ fontSize: 13, fontWeight: 600, color: item.ok ? C.emerald : C.red }}>{item.val}</span>
                          <span style={{ fontSize: 14 }}>{item.ok ? "✓" : "✗"}</span>
                        </div>
                      </div>
                    ))}
                  </ChartCard>
                ))}
              </div>
            </div>
          )}

          {/* ════ PAGE 7: ADVANCED ANALYTICS ════ */}
          {activeTab === "advanced" && (
            <div>
              <SectionHeader title="Advanced Analytics" sub="DuPont, Trend & Variance Analysis" />

              <ChartCard title="DuPont Decomposition (Latest Year)" style={{ marginBottom: 20 }}>
                <DuPontCard ratios={ratios} />
                <div style={{ marginTop: 16 }}>
                  <MultiLine labels={years} height={160}
                    datasets={[
                      { label: "Net Margin (÷10)", data: ratios.map(r => r.netMargin / 10), color: C.blue },
                      { label: "Asset Turnover", data: ratios.map(r => r.assetTurnover), color: C.teal },
                      { label: "ROE ÷10", data: ratios.map(r => r.roe / 10), color: C.emerald },
                    ]} />
                  <Legend items={[
                    { label: "Net Margin ÷10", color: C.blue },
                    { label: "Asset Turnover", color: C.teal },
                    { label: "ROE ÷10", color: C.emerald },
                  ]} />
                </div>
              </ChartCard>

              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="Year-on-Year Growth Analysis">
                  <BarChart labels={years.slice(1)} height={180}
                    datasets={[
                      { label: "Revenue Growth", data: ratios.slice(1).map(r => r.revenueGrowth), color: C.blue },
                      { label: "EBITDA Growth", data: ratios.slice(1).map(r => r.ebitdaGrowth), color: C.teal },
                      { label: "PAT Growth", data: ratios.slice(1).map(r => r.niGrowth), color: C.emerald },
                    ]} height={180} />
                  <Legend items={[
                    { label: "Revenue", color: C.blue },
                    { label: "EBITDA", color: C.teal },
                    { label: "PAT", color: C.emerald },
                  ]} />
                </ChartCard>
                <ChartCard title="Operating Leverage">
                  <MultiLine labels={years} height={180}
                    datasets={[
                      { label: "Gross Margin %", data: ratios.map(r => r.grossMargin), color: C.blue },
                      { label: "EBITDA Margin %", data: ratios.map(r => r.ebitdaMargin), color: C.teal },
                      { label: "Net Margin %", data: ratios.map(r => r.netMargin), color: C.emerald },
                    ]} />
                  <Legend items={[
                    { label: "Gross Margin", color: C.blue },
                    { label: "EBITDA Margin", color: C.teal },
                    { label: "Net Margin", color: C.emerald },
                  ]} />
                </ChartCard>
              </div>

              <ChartCard title="Common Size Balance Sheet (% of Total Assets)">
                <CommonSizeBS bs={bs} years={years} />
              </ChartCard>
            </div>
          )}

          {/* ════ PAGE 8: INVESTOR DASHBOARD ════ */}
          {activeTab === "investor" && (
            <div>
              <SectionHeader title="Investor Dashboard" sub="Investment Snapshot & Qualitative Assessment" />

              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="Investment Summary">
                  <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
                    {[
                      { label: "Revenue (LTM)", val: fmtK(latest.revenue) },
                      { label: "EBITDA (LTM)", val: fmtK(latest.ebitda) },
                      { label: "Net Income (LTM)", val: fmtK(latest.netIncome) },
                      { label: "FCF Yield", val: `${((latest.fcf / marketCap) * 100).toFixed(1)}%` },
                      { label: "Revenue CAGR (5Y)", val: `${cagr5(is.revenue)}%` },
                      { label: "EV / EBITDA", val: `${evEbitda}x` },
                      { label: "P/E Ratio", val: `${pe}x` },
                      { label: "P/B Ratio", val: `${pb}x` },
                    ].map(r => (
                      <div key={r.label} style={{ display: "flex", justifyContent: "space-between",
                        padding: "6px 0", borderBottom: `1px solid ${C.surfaceBorder}` }}>
                        <span style={{ fontSize: 12, color: C.textSecondary }}>{r.label}</span>
                        <span style={{ fontSize: 13, fontWeight: 600, color: C.textPrimary }}>{r.val}</span>
                      </div>
                    ))}
                  </div>
                </ChartCard>
                <ChartCard title="Business Quality Indicators">
                  <QualityIndicators ratios={ratios} latest={latest} />
                </ChartCard>
              </div>

              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 20 }}>
                <ChartCard title="Key Strengths">
                  <StrengthsWeaknesses ratios={ratios} latest={latest} type="strengths" />
                </ChartCard>
                <ChartCard title="Key Risks & Weaknesses">
                  <StrengthsWeaknesses ratios={ratios} latest={latest} type="weaknesses" />
                </ChartCard>
              </div>

              <ChartCard title="Total Shareholder Returns — Key Metrics">
                <MultiLine labels={years} height={180}
                  datasets={[
                    { label: "EPS", data: ratios.map(r => r.eps), color: C.blue },
                    { label: "BVPS", data: ratios.map(r => r.bvps), color: C.emerald },
                    { label: "FCF/Share", data: ratios.map(r => r.fcf / is.shares[0]), color: C.amber },
                  ]} />
                <Legend items={[
                  { label: "EPS", color: C.blue },
                  { label: "Book Value/Share", color: C.emerald },
                  { label: "FCF/Share", color: C.amber },
                ]} />
              </ChartCard>
            </div>
          )}

          {/* ════ PAGE 9: DATA EXPLORER ════ */}
          {activeTab === "data" && (
            <div>
              <SectionHeader title="Interactive Data Explorer" sub="Editable financial statements with audit trail" />

              <EditableTable title="Income Statement (₹ in thousands)"
                rows={[
                  { key: "revenue", label: "Net Revenue" },
                  { key: "cogs", label: "Cost of Goods Sold", indent: true },
                  { key: "grossProfit", label: "Gross Profit", bold: true, calc: true },
                  { key: "operatingExpenses", label: "Operating Expenses", indent: true },
                  { key: "depreciation", label: "Depreciation & Amortization", indent: true },
                  { key: "ebitda", label: "EBITDA", bold: true, calc: true },
                  { key: "ebit", label: "EBIT", bold: true, calc: true },
                  { key: "interestExpense", label: "Interest Expense", indent: true },
                  { key: "tax", label: "Tax", indent: true },
                  { key: "netIncome", label: "Net Income", bold: true, calc: true },
                  { key: "shares", label: "Shares Outstanding (000s)" },
                ]}
                years={years} data={is} onChange={updateIS} />

              <EditableTable title="Balance Sheet (₹ in thousands)"
                rows={[
                  { key: "cash", label: "Cash & Equivalents" },
                  { key: "receivables", label: "Accounts Receivable", indent: true },
                  { key: "inventory", label: "Inventory", indent: true },
                  { key: "totalCurrentAssets", label: "Total Current Assets", bold: true, calc: true },
                  { key: "ppe", label: "Property, Plant & Equipment" },
                  { key: "intangibles", label: "Intangible Assets", indent: true },
                  { key: "totalAssets", label: "Total Assets", bold: true, calc: true },
                  { key: "payables", label: "Accounts Payable" },
                  { key: "shortTermDebt", label: "Short-term Debt", indent: true },
                  { key: "totalCurrentLiabilities", label: "Total Current Liabilities", bold: true, calc: true },
                  { key: "longTermDebt", label: "Long-term Debt" },
                  { key: "totalLiabilities", label: "Total Liabilities", bold: true, calc: true },
                  { key: "equity", label: "Shareholders' Equity", bold: true },
                ]}
                years={years} data={bs} onChange={updateBS} />

              <EditableTable title="Cash Flow Statement (₹ in thousands)"
                rows={[
                  { key: "cfo", label: "Cash from Operations", bold: true, calc: true },
                  { key: "cfoDA", label: "Depreciation add-back", indent: true },
                  { key: "cfoWorkingCapital", label: "Working Capital Change", indent: true },
                  { key: "cfi", label: "Cash from Investing", bold: true, calc: true },
                  { key: "cfiCapex", label: "Capital Expenditures", indent: true },
                  { key: "cff", label: "Cash from Financing", bold: true, calc: true },
                  { key: "cffDebtRepayment", label: "Debt Repayment", indent: true },
                  { key: "cffDividends", label: "Dividends Paid", indent: true },
                  { key: "netCashChange", label: "Net Change in Cash", bold: true, calc: true },
                ]}
                years={years} data={cf} onChange={updateCF} />

              {/* Calculated Ratios Table */}
              <div style={{ marginTop: 24 }}>
                <h3 style={{ fontSize: 14, fontWeight: 600, color: C.textSecondary, marginBottom: 12,
                  textTransform: "uppercase", letterSpacing: "0.05em" }}>Calculated Ratios Summary</h3>
                <div style={{ overflowX: "auto" }}>
                  <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 12 }}>
                    <thead>
                      <tr style={{ background: C.navyMid }}>
                        <th style={{ padding: "8px 12px", textAlign: "left", color: "white", fontWeight: 500 }}>Ratio</th>
                        {years.map(y => <th key={y} style={{ padding: "8px 12px", textAlign: "right", color: "white", fontWeight: 500 }}>{y}</th>)}
                      </tr>
                    </thead>
                    <tbody>
                      {[
                        { label: "Gross Margin %", key: "grossMargin", fmt: v => `${v?.toFixed(1)}%` },
                        { label: "EBITDA Margin %", key: "ebitdaMargin", fmt: v => `${v?.toFixed(1)}%` },
                        { label: "Net Margin %", key: "netMargin", fmt: v => `${v?.toFixed(1)}%` },
                        { label: "ROE %", key: "roe", fmt: v => `${v?.toFixed(1)}%` },
                        { label: "ROA %", key: "roa", fmt: v => `${v?.toFixed(1)}%` },
                        { label: "Current Ratio", key: "currentRatio", fmt: v => `${v?.toFixed(2)}x` },
                        { label: "Quick Ratio", key: "quickRatio", fmt: v => `${v?.toFixed(2)}x` },
                        { label: "Debt/Equity", key: "debtToEquity", fmt: v => `${v?.toFixed(2)}x` },
                        { label: "Interest Coverage", key: "interestCoverage", fmt: v => `${v?.toFixed(2)}x` },
                        { label: "Asset Turnover", key: "assetTurnover", fmt: v => `${v?.toFixed(2)}x` },
                        { label: "Cash Conv. Cycle (days)", key: "ccc", fmt: v => `${v?.toFixed(0)}` },
                        { label: "EPS (₹)", key: "eps", fmt: v => `₹${v?.toFixed(2)}` },
                        { label: "BVPS (₹)", key: "bvps", fmt: v => `₹${v?.toFixed(2)}` },
                        { label: "FCF (₹ 000s)", key: "fcf", fmt: v => v?.toLocaleString() },
                      ].map((row, ri) => (
                        <tr key={row.key} style={{ background: ri % 2 === 0 ? C.surface : C.surfaceAlt,
                          borderBottom: `1px solid ${C.surfaceBorder}` }}>
                          <td style={{ padding: "6px 12px", color: C.textSecondary, fontWeight: 500 }}>{row.label}</td>
                          {ratios.map((r, ri2) => (
                            <td key={ri2} style={{ padding: "6px 12px", textAlign: "right",
                              color: C.textPrimary, fontWeight: 500 }}>
                              {row.fmt(r[row.key])}
                            </td>
                          ))}
                        </tr>
                      ))}
                    </tbody>
                  </table>
                </div>
              </div>
            </div>
          )}
        </div>
      </div>
    </div>
  );
}

// ─── HELPER SUB-COMPONENTS ────────────────────────────────────────────────────
function SectionHeader({ title, sub }) {
  return (
    <div style={{ marginBottom: 20, paddingBottom: 12, borderBottom: `2px solid ${C.navy}` }}>
      <h2 style={{ fontSize: 20, fontWeight: 700, color: C.navy, margin: 0 }}>{title}</h2>
      <p style={{ fontSize: 12, color: C.textMuted, margin: "4px 0 0" }}>{sub}</p>
    </div>
  );
}

function ChartCard({ title, children }) {
  return (
    <div style={{ background: C.surface, border: `1px solid ${C.surfaceBorder}`, borderRadius: 12,
      padding: "1rem 1.25rem", marginBottom: 0 }}>
      {title && <h3 style={{ fontSize: 12, fontWeight: 600, color: C.textMuted, marginBottom: 12,
        textTransform: "uppercase", letterSpacing: "0.05em", margin: "0 0 12px" }}>{title}</h3>}
      {children}
    </div>
  );
}

function Legend({ items }) {
  return (
    <div style={{ display: "flex", gap: 16, marginTop: 8, flexWrap: "wrap" }}>
      {items.map(item => (
        <span key={item.label} style={{ display: "flex", alignItems: "center", gap: 4, fontSize: 11, color: C.textMuted }}>
          <span style={{ width: 10, height: 10, borderRadius: 2, background: item.color, flexShrink: 0 }} />
          {item.label}
        </span>
      ))}
    </div>
  );
}

function CompactInputTable({ title, years, rows, data, onChange }) {
  return (
    <div style={{ marginBottom: 12 }}>
      <div style={{ fontSize: 10, color: C.textMuted, marginBottom: 6, textTransform: "uppercase", fontWeight: 600 }}>{title}</div>
      {rows.map(row => (
        <div key={row.key} style={{ marginBottom: 4 }}>
          <div style={{ fontSize: 10, color: C.textMuted, marginBottom: 2 }}>{row.label}</div>
          <div style={{ display: "flex", gap: 4 }}>
            {years.map((y, yi) => (
              <input key={y} type="number"
                value={data[row.key]?.[yi] ?? ""}
                onChange={e => onChange(row.key, yi, parseFloat(e.target.value) || 0)}
                placeholder={y}
                style={{ flex: 1, minWidth: 0, padding: "4px", fontSize: 10, border: `1px solid ${C.surfaceBorder}`,
                  borderRadius: 4, textAlign: "right", background: C.surfaceAlt }} />
            ))}
          </div>
        </div>
      ))}
    </div>
  );
}

function BSValidation({ bs, years }) {
  const issues = years.filter((y, i) => Math.abs(bs.totalAssets[i] - bs.totalLiabilities[i] - bs.equity[i]) > 1);
  return (
    <div style={{ marginTop: 12, padding: "8px 10px", borderRadius: 6,
      background: issues.length === 0 ? "#ECFDF5" : "#FEF9C3",
      border: `1px solid ${issues.length === 0 ? "#A7F3D0" : "#FDE68A"}` }}>
      <div style={{ fontSize: 10, fontWeight: 600, color: issues.length === 0 ? C.emerald : C.amber }}>
        {issues.length === 0 ? "✓ Balance sheet balanced" : `⚠ Imbalance: ${issues.join(", ")}`}
      </div>
    </div>
  );
}

function RatioHeatmap({ ratios, years }) {
  const metrics = [
    { label: "Gross Margin", key: "grossMargin", good: "high", max: 60 },
    { label: "Net Margin", key: "netMargin", good: "high", max: 25 },
    { label: "ROE", key: "roe", good: "high", max: 30 },
    { label: "Current Ratio", key: "currentRatio", good: "high", max: 4 },
    { label: "D/E Ratio", key: "debtToEquity", good: "low", max: 3 },
    { label: "Asset Turnover", key: "assetTurnover", good: "high", max: 2 },
  ];
  return (
    <div style={{ overflowX: "auto" }}>
      <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 11 }}>
        <thead>
          <tr>
            <th style={{ padding: "6px 12px", textAlign: "left", color: C.textMuted, fontWeight: 500, width: 150 }}>Metric</th>
            {years.map(y => <th key={y} style={{ padding: "6px 8px", textAlign: "center", color: C.textMuted, fontWeight: 500 }}>{y}</th>)}
          </tr>
        </thead>
        <tbody>
          {metrics.map(m => (
            <tr key={m.key}>
              <td style={{ padding: "4px 12px", color: C.textSecondary, fontSize: 11 }}>{m.label}</td>
              {ratios.map((r, i) => {
                const v = r[m.key];
                const pct = Math.min(1, Math.max(0, m.good === "high" ? v / m.max : 1 - v / m.max));
                const g = Math.round(pct * 180 + 30);
                const bg = m.good === "high"
                  ? `rgba(${Math.round((1 - pct) * 220 + 30}, ${g}, ${Math.round((1 - pct) * 60 + 30)}, 0.25)`
                  : `rgba(${g}, ${Math.round((1 - pct) * 60 + 60)}, ${Math.round((1 - pct) * 60 + 30)}, 0.25)`;
                return (
                  <td key={i} style={{ padding: "4px 8px", textAlign: "center",
                    background: bg, borderRadius: 4, fontWeight: 500, color: C.textPrimary }}>
                    {typeof v === "number" ? (m.key.includes("Ratio") || m.key.includes("turnover") || m.key.includes("Turnover") || m.key.includes("Coverage") ? `${v.toFixed(2)}` : `${v.toFixed(1)}%`) : "—"}
                  </td>
                );
              })}
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}

function RiskMatrix({ ratios, latest }) {
  const risks = [
    { label: "Liquidity Risk", score: Math.min(100, latest.currentRatio * 33), color: C.blue, inv: false },
    { label: "Leverage Risk", score: Math.min(100, Math.max(0, 100 - latest.debtToEquity * 40)), color: C.amber, inv: true },
    { label: "Profitability Risk", score: Math.min(100, latest.netMargin * 6), color: C.emerald, inv: false },
    { label: "Coverage Risk", score: Math.min(100, latest.interestCoverage * 15), color: C.teal, inv: false },
    { label: "Efficiency Risk", score: Math.min(100, latest.assetTurnover * 60), color: "#8B5CF6", inv: false },
  ];
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
      {risks.map(r => (
        <div key={r.label}>
          <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 4 }}>
            <span style={{ fontSize: 12, color: C.textSecondary }}>{r.label}</span>
            <span style={{ fontSize: 11, fontWeight: 600,
              color: r.score >= 60 ? C.emerald : r.score >= 40 ? C.amber : C.red }}>
              {r.score >= 60 ? "LOW" : r.score >= 40 ? "MEDIUM" : "HIGH"}
            </span>
          </div>
          <div style={{ height: 8, background: C.surfaceAlt, borderRadius: 4 }}>
            <div style={{ width: `${r.score}%`, height: "100%", borderRadius: 4,
              background: r.score >= 60 ? C.emerald : r.score >= 40 ? C.amber : C.red }} />
          </div>
        </div>
      ))}
    </div>
  );
}

function QualityIndicators({ ratios, latest }) {
  const indicators = [
    { label: "Revenue Visibility", score: 72, note: "Stable recurring revenues" },
    { label: "Margin Trajectory", score: latest.ebitdaMargin >= 20 ? 85 : 60, note: `EBITDA margin: ${latest.ebitdaMargin?.toFixed(1)}%` },
    { label: "FCF Generation", score: latest.cfoToRevenue >= 15 ? 80 : 55, note: `CFO/Rev: ${latest.cfoToRevenue?.toFixed(1)}%` },
    { label: "Capital Efficiency", score: latest.roe >= 15 ? 78 : 52, note: `ROE: ${latest.roe?.toFixed(1)}%` },
    { label: "Balance Sheet", score: latest.debtToEquity <= 0.5 ? 90 : latest.debtToEquity <= 1 ? 70 : 40, note: `D/E: ${latest.debtToEquity?.toFixed(2)}x` },
  ];
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
      {indicators.map(ind => (
        <div key={ind.label}>
          <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 2 }}>
            <span style={{ fontSize: 12, color: C.textPrimary, fontWeight: 500 }}>{ind.label}</span>
            <span style={{ fontSize: 11, fontWeight: 700, color: ind.score >= 70 ? C.emerald : C.amber }}>{ind.score}/100</span>
          </div>
          <div style={{ height: 6, background: C.surfaceAlt, borderRadius: 3, marginBottom: 2 }}>
            <div style={{ width: `${ind.score}%`, height: "100%", borderRadius: 3,
              background: ind.score >= 70 ? C.emerald : C.amber }} />
          </div>
          <div style={{ fontSize: 10, color: C.textMuted }}>{ind.note}</div>
        </div>
      ))}
    </div>
  );
}

function StrengthsWeaknesses({ ratios, latest, type }) {
  const all = [
    { text: `Revenue growing at ${ratios[ratios.length - 1].revenueGrowth?.toFixed(1)}% YoY`, type: "strengths", ok: latest.revenueGrowth > 8 },
    { text: `Strong EBITDA margin of ${latest.ebitdaMargin?.toFixed(1)}%`, type: "strengths", ok: latest.ebitdaMargin > 18 },
    { text: `ROE of ${latest.roe?.toFixed(1)}% exceeds cost of equity`, type: "strengths", ok: latest.roe > 15 },
    { text: `Current ratio of ${latest.currentRatio?.toFixed(2)}x — healthy liquidity buffer`, type: "strengths", ok: latest.currentRatio > 1.5 },
    { text: `Consistent FCF generation at ${latest.cfoToRevenue?.toFixed(1)}% of revenue`, type: "strengths", ok: latest.cfoToRevenue > 12 },
    { text: `Net debt/EBITDA of ${latest.netDebtToEBITDA?.toFixed(2)}x — well-managed leverage`, type: "strengths", ok: latest.netDebtToEBITDA < 2 },
    { text: `Low net margin of ${latest.netMargin?.toFixed(1)}% suggests cost pressure`, type: "weaknesses", ok: latest.netMargin < 8 },
    { text: `Elevated D/E ratio of ${latest.debtToEquity?.toFixed(2)}x — high leverage risk`, type: "weaknesses", ok: latest.debtToEquity > 1 },
    { text: `Cash conversion cycle of ${latest.ccc?.toFixed(0)} days — working capital intensive`, type: "weaknesses", ok: latest.ccc > 80 },
    { text: `Asset turnover of ${latest.assetTurnover?.toFixed(2)}x — below industry norm`, type: "weaknesses", ok: latest.assetTurnover < 1 },
  ];
  const filtered = all.filter(a => a.type === type && a.ok);
  const color = type === "strengths" ? C.emerald : C.red;
  const icon = type === "strengths" ? "✓" : "✗";
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
      {filtered.length === 0 && (
        <div style={{ fontSize: 12, color: C.textMuted }}>No significant items identified.</div>
      )}
      {filtered.map((item, i) => (
        <div key={i} style={{ display: "flex", gap: 8, alignItems: "flex-start",
          padding: "8px 10px", background: type === "strengths" ? "#ECFDF5" : "#FEF2F2",
          borderRadius: 6, border: `1px solid ${type === "strengths" ? "#A7F3D0" : "#FECACA"}` }}>
          <span style={{ color, fontWeight: 700, flexShrink: 0 }}>{icon}</span>
          <span style={{ fontSize: 12, color: C.textPrimary }}>{item.text}</span>
        </div>
      ))}
    </div>
  );
}

function CommonSizeBS({ bs, years }) {
  const items = [
    { label: "Cash", key: "cash" },
    { label: "Receivables", key: "receivables" },
    { label: "Inventory", key: "inventory" },
    { label: "Total Current Assets", key: "totalCurrentAssets", bold: true },
    { label: "PP&E", key: "ppe" },
    { label: "Intangibles", key: "intangibles" },
    { label: "Total Assets", key: "totalAssets", bold: true },
    { label: "Payables", key: "payables" },
    { label: "Total Current Liabilities", key: "totalCurrentLiabilities", bold: true },
    { label: "LT Debt", key: "longTermDebt" },
    { label: "Equity", key: "equity", bold: true },
  ];
  return (
    <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 12 }}>
      <thead>
        <tr style={{ background: C.navyMid }}>
          <th style={{ padding: "8px 12px", textAlign: "left", color: "white", fontWeight: 500 }}>Item</th>
          {years.map(y => <th key={y} style={{ padding: "8px 12px", textAlign: "right", color: "white", fontWeight: 500 }}>{y}</th>)}
        </tr>
      </thead>
      <tbody>
        {items.map((row, ri) => (
          <tr key={row.key} style={{ background: ri % 2 === 0 ? C.surface : C.surfaceAlt,
            borderBottom: `1px solid ${C.surfaceBorder}` }}>
            <td style={{ padding: "6px 12px", color: row.bold ? C.textPrimary : C.textSecondary,
              fontWeight: row.bold ? 600 : 400 }}>{row.label}</td>
            {years.map((y, yi) => {
              const pct = (bs[row.key][yi] / bs.totalAssets[yi]) * 100;
              return (
                <td key={y} style={{ padding: "6px 12px", textAlign: "right" }}>
                  <span style={{ fontSize: 12, color: row.bold ? C.blue : C.textSecondary, fontWeight: row.bold ? 600 : 400 }}>
                    {pct.toFixed(1)}%
                  </span>
                </td>
              );
            })}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
