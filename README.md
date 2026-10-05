# Sales-Dashboard-

import { useState } from "react";
import {
  BarChart, Bar, LineChart, Line, PieChart, Pie, Cell,
  XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer
} from "recharts";

// ── DATA ──────────────────────────────────────────────────────────────────────
const revenueByYear = [
  { year: "FY2023", actual: 9.92, budget: null },
  { year: "FY2024", actual: 13.37, budget: 20.51 },
  { year: "FY2025", actual: 17.76, budget: 25.83 },
];

const byRegion = [
  { region: "East Africa",  fy23: 2.31, fy24: 2.90, fy25: 4.03 },
  { region: "South Africa", fy23: 2.15, fy24: 5.25, fy25: 3.65 },
  { region: "Tanzania",     fy23: 1.70, fy24: 1.14, fy25: 3.11 },
  { region: "Zambia",       fy23: 1.82, fy24: 2.44, fy25: 2.42 },
  { region: "Middle East",  fy23: 1.85, fy24: 1.38, fy25: 0.45 },
  { region: "WECA",         fy23: 0.05, fy24: 0.02, fy25: 3.80 },
  { region: "North Africa", fy23: 0.05, fy24: 0.23, fy25: 0.30 },
];

const byCrop = [
  { crop: "Field Corn",      fy23: 2.46, fy24: 3.57, fy25: 7.83 },
  { crop: "Canola",          fy23: 2.04, fy24: 4.87, fy25: 2.58 },
  { crop: "Sunflower",       fy23: 1.95, fy24: 0.56, fy25: 3.30 },
  { crop: "Vegetables",      fy23: 1.92, fy24: 2.55, fy25: 2.11 },
  { crop: "Forage Sorghum",  fy23: 1.33, fy24: 0.30, fy25: 0.82 },
  { crop: "Grain Sorghum",   fy23: 0.29, fy24: 1.31, fy25: 0.75 },
  { crop: "Fresh Corn",      fy23: 0.24, fy24: 0.25, fy25: 0.37 },
];

const byBrand = [
  { name: "ADVANTA", value: 11.44, color: "#00E5B4" },
  { name: "PACIFIC", value: 5.82,  color: "#00A8FF" },
  { name: "GOLDEN",  value: 0.46,  color: "#FFD600" },
  { name: "ALTA",    value: 0.06,  color: "#FF6B6B" },
];

const topCountries = [
  { country: "Nigeria",      rev: 3.80 },
  { country: "South Africa", rev: 3.24 },
  { country: "Tanzania",     rev: 3.14 },
  { country: "Zambia",       rev: 2.47 },
  { country: "Uganda",       rev: 1.82 },
  { country: "Kenya",        rev: 1.61 },
  { country: "Botswana",     rev: 0.38 },
  { country: "Ethiopia",     rev: 0.32 },
  { country: "Egypt",        rev: 0.30 },
  { country: "Oman",         rev: 0.20 },
];

const byGTM = [
  { quarter: "Q1", rev: 8.22 },
  { quarter: "Q2", rev: 10.99 },
  { quarter: "Q3", rev: 10.64 },
  { quarter: "Q4", rev: 11.21 },
];

const gtmChannel = [
  { channel: "Direct (#)", fy23: 5.65, fy24: 9.89, fy25: 11.63 },
  { channel: "B2C",        fy23: 2.19, fy24: 2.69, fy25: 5.53 },
  { channel: "B2B",        fy23: 2.09, fy24: 0.79, fy25: 0.60 },
];

// ── HELPERS ───────────────────────────────────────────────────────────────────
const fmt = (v, decimals = 2) => `$${v.toFixed(decimals)}M`;
const pct = (a, b) => (b ? (((a - b) / b) * 100).toFixed(1) : null);
const growth2324 = pct(13.37, 9.92);
const growth2425 = pct(17.76, 13.37);
const attain2024 = pct(13.37, 20.51);
const attain2025 = pct(17.76, 25.83);

const ACCENT = "#00E5B4";
const ACCENT2 = "#00A8FF";
const WARN = "#FFD600";
const NEG = "#FF6B6B";

const CustomTooltip = ({ active, payload, label }) => {
  if (!active || !payload?.length) return null;
  return (
    <div style={{
      background: "#0D1117", border: "1px solid #30363D",
      borderRadius: 8, padding: "10px 14px", fontFamily: "inherit"
    }}>
      <p style={{ color: "#8B949E", fontSize: 12, margin: "0 0 6px" }}>{label}</p>
      {payload.map((p, i) => (
        <p key={i} style={{ color: p.color || ACCENT, fontSize: 13, margin: "2px 0" }}>
          {p.name}: <strong>{typeof p.value === "number" ? fmt(p.value) : p.value}</strong>
        </p>
      ))}
    </div>
  );
};

// ── COMPONENTS ────────────────────────────────────────────────────────────────
const KPI = ({ label, value, sub, color = ACCENT, tag }) => (
  <div style={{
    background: "linear-gradient(135deg, #161B22 0%, #0D1117 100%)",
    border: `1px solid #21262D`,
    borderTop: `2px solid ${color}`,
    borderRadius: 10,
    padding: "20px 22px",
    position: "relative",
    overflow: "hidden",
  }}>
    <div style={{
      position: "absolute", top: 0, right: 0, width: 80, height: 80,
      background: `radial-gradient(circle at top right, ${color}18, transparent 70%)`,
    }} />
    <p style={{ color: "#8B949E", fontSize: 11, fontWeight: 600, letterSpacing: "0.08em",
      textTransform: "uppercase", margin: "0 0 8px" }}>{label}</p>
    <p style={{ color: "#F0F6FC", fontSize: 26, fontWeight: 700, margin: "0 0 4px",
      fontFamily: "'DM Mono', monospace" }}>{value}</p>
    {sub && <p style={{ color: color, fontSize: 12, margin: 0 }}>{sub}</p>}
    {tag && (
      <span style={{ position: "absolute", top: 14, right: 14, background: `${color}20`,
        color, fontSize: 10, fontWeight: 700, padding: "2px 7px", borderRadius: 20,
        letterSpacing: "0.05em" }}>{tag}</span>
    )}
  </div>
);

const SectionTitle = ({ children }) => (
  <div style={{ display: "flex", alignItems: "center", gap: 10, margin: "32px 0 16px" }}>
    <div style={{ width: 3, height: 18, background: `linear-gradient(${ACCENT}, ${ACCENT2})`, borderRadius: 2 }} />
    <h3 style={{ color: "#F0F6FC", fontSize: 13, fontWeight: 700, letterSpacing: "0.08em",
      textTransform: "uppercase", margin: 0 }}>{children}</h3>
  </div>
);

const ChartCard = ({ title, children, style }) => (
  <div style={{
    background: "linear-gradient(135deg, #161B22 0%, #0D1117 100%)",
    border: "1px solid #21262D", borderRadius: 10, padding: "20px 20px 12px",
    ...style
  }}>
    {title && <p style={{ color: "#8B949E", fontSize: 11, fontWeight: 700,
      letterSpacing: "0.08em", textTransform: "uppercase", margin: "0 0 16px" }}>{title}</p>}
    {children}
  </div>
);

// ── TABS ──────────────────────────────────────────────────────────────────────
const TABS = ["Overview", "By Region", "By Crop", "Countries & GTM"];

export default function Dashboard() {
  const [tab, setTab] = useState(0);

  return (
    <div style={{
      background: "#0A0E13",
      minHeight: "100vh",
      fontFamily: "'Syne', 'DM Sans', sans-serif",
      color: "#C9D1D9",
      padding: "0",
    }}>
      {/* Google Fonts */}
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@400;500;600&family=DM+Mono:wght@400;500&display=swap');
        * { box-sizing: border-box; }
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #0D1117; }
        ::-webkit-scrollbar-thumb { background: #30363D; border-radius: 3px; }
        .tab-btn { transition: all 0.2s; }
        .tab-btn:hover { background: #21262D !important; }
      `}</style>

      {/* Header */}
      <div style={{
        borderBottom: "1px solid #21262D",
        background: "linear-gradient(180deg, #161B22 0%, #0D1117 100%)",
        padding: "20px 32px 0",
        position: "sticky", top: 0, zIndex: 100,
      }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", marginBottom: 20 }}>
          <div>
            <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 4 }}>
              <div style={{ width: 8, height: 8, borderRadius: "50%", background: ACCENT,
                boxShadow: `0 0 8px ${ACCENT}` }} />
              <span style={{ color: "#8B949E", fontSize: 11, fontWeight: 700, letterSpacing: "0.1em",
                textTransform: "uppercase" }}>Advanta Seeds · AME Region</span>
            </div>
            <h1 style={{ color: "#F0F6FC", fontSize: 24, fontWeight: 800, margin: 0,
              letterSpacing: "-0.02em" }}>Revenue Performance Dashboard</h1>
            <p style={{ color: "#8B949E", fontSize: 12, margin: "4px 0 0" }}>FY2023 – FY2025 · All figures in USD millions</p>
          </div>
          <div style={{ textAlign: "right" }}>
            <p style={{ color: "#8B949E", fontSize: 11, margin: "0 0 2px" }}>Total FY2025</p>
            <p style={{ color: ACCENT, fontSize: 28, fontWeight: 800, margin: 0,
              fontFamily: "'DM Mono', monospace" }}>$17.76M</p>
          </div>
        </div>

        {/* Tabs */}
        <div style={{ display: "flex", gap: 0 }}>
          {TABS.map((t, i) => (
            <button key={i} className="tab-btn" onClick={() => setTab(i)} style={{
              background: "transparent",
              border: "none",
              borderBottom: tab === i ? `2px solid ${ACCENT}` : "2px solid transparent",
              color: tab === i ? ACCENT : "#8B949E",
              fontFamily: "inherit",
              fontSize: 12,
              fontWeight: tab === i ? 700 : 500,
              padding: "10px 18px",
              cursor: "pointer",
              letterSpacing: "0.04em",
            }}>{t}</button>
          ))}
        </div>
      </div>

      {/* Content */}
      <div style={{ padding: "24px 32px 48px" }}>

        {/* ── TAB 0: OVERVIEW ── */}
        {tab === 0 && (
          <>
            {/* KPI Row */}
            <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 14 }}>
              <KPI label="FY2023 Actual" value="$9.92M" color="#8B949E" />
              <KPI label="FY2024 Actual" value="$13.37M"
                sub={`+${growth2324}% YoY`} color={ACCENT} tag="FY24" />
              <KPI label="FY2025 Actual" value="$17.76M"
                sub={`+${growth2425}% YoY`} color={ACCENT} tag="FY25" />
              <KPI label="3-Year Growth" value="+79%"
                sub="$9.92M → $17.76M" color={ACCENT2} />
            </div>

            <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 14, marginTop: 14 }}>
              <KPI label="FY24 Budget" value="$20.51M" color="#8B949E" />
              <KPI label="FY24 Attainment" value={`${attain2024}%`}
                sub="vs $20.51M budget" color={NEG} tag="Below" />
              <KPI label="FY25 Budget" value="$25.83M" color="#8B949E" />
              <KPI label="FY25 Attainment" value={`${attain2025}%`}
                sub="vs $25.83M budget" color={WARN} tag="Below" />
            </div>

            {/* Revenue trend */}
            <SectionTitle>Annual Revenue Trend — Actual vs. Budget</SectionTitle>
            <ChartCard>
              <ResponsiveContainer width="100%" height={300}>
                <BarChart data={revenueByYear} barCategoryGap="30%">
                  <CartesianGrid strokeDasharray="3 3" stroke="#21262D" />
                  <XAxis dataKey="year" tick={{ fill: "#8B949E", fontSize: 12 }} axisLine={false} tickLine={false} />
                  <YAxis tick={{ fill: "#8B949E", fontSize: 11 }}
                    axisLine={false} tickLine={false}
                    tickFormatter={v => `$${v}M`} />
                  <Tooltip content={<CustomTooltip />} />
                  <Legend wrapperStyle={{ fontSize: 12, color: "#8B949E" }} />
                  <Bar dataKey="actual" name="Actual Revenue" fill={ACCENT} radius={[4, 4, 0, 0]} />
                  <Bar dataKey="budget" name="Budget Revenue" fill="#30363D" radius={[4, 4, 0, 0]} />
                </BarChart>
              </ResponsiveContainer>
            </ChartCard>

            {/* Brand + Quarterly side by side */}
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 14, marginTop: 14 }}>
              <ChartCard title="FY2025 Revenue by Brand">
                <ResponsiveContainer width="100%" height={240}>
                  <PieChart>
                    <Pie data={byBrand} dataKey="value" nameKey="name"
                      cx="50%" cy="50%" innerRadius={55} outerRadius={90}
                      paddingAngle={3} startAngle={90} endAngle={-270}>
                      {byBrand.map((b, i) => (
                        <Cell key={i} fill={b.color} stroke="transparent" />
                      ))}
                    </Pie>
                    <Tooltip formatter={(v) => fmt(v)} contentStyle={{
                      background: "#0D1117", border: "1px solid #30363D", borderRadius: 8,
                      fontFamily: "inherit", color: "#F0F6FC"
                    }} />
                    <Legend iconType="circle" wrapperStyle={{ fontSize: 12 }} />
                  </PieChart>
                </ResponsiveContainer>
              </ChartCard>

              <ChartCard title="MTD Revenue by Quarter">
                <ResponsiveContainer width="100%" height={240}>
                  <BarChart data={byGTM} barCategoryGap="35%">
                    <CartesianGrid strokeDasharray="3 3" stroke="#21262D" />
                    <XAxis dataKey="quarter" tick={{ fill: "#8B949E", fontSize: 12 }}
                      axisLine={false} tickLine={false} />
                    <YAxis tick={{ fill: "#8B949E", fontSize: 11 }}
                      axisLine={false} tickLine={false} tickFormatter={v => `$${v}M`} />
                    <Tooltip content={<CustomTooltip />} />
                    <Bar dataKey="rev" name="Revenue MTD" fill={ACCENT2} radius={[4, 4, 0, 0]} />
                  </BarChart>
                </ResponsiveContainer>
              </ChartCard>
            </div>
          </>
        )}

        {/* ── TAB 1: BY REGION ── */}
        {tab === 1 && (
          <>
            <SectionTitle>Revenue by Sub-Region — FY2023 to FY2025</SectionTitle>
            <ChartCard>
              <ResponsiveContainer width="100%" height={360}>
                <BarChart data={byRegion} layout="vertical" barCategoryGap="20%">
                  <CartesianGrid strokeDasharray="3 3" stroke="#21262D" horizontal={false} />
                  <XAxis type="number" tick={{ fill: "#8B949E", fontSize: 11 }}
                    axisLine={false} tickLine={false} tickFormatter={v => `$${v}M`} />
                  <YAxis type="category" dataKey="region" tick={{ fill: "#8B949E", fontSize: 12 }}
                    axisLine={false} tickLine={false} width={100} />
                  <Tooltip content={<CustomTooltip />} />
                  <Legend wrapperStyle={{ fontSize: 12, color: "#8B949E" }} />
                  <Bar dataKey="fy23" name="FY2023" fill="#30363D" radius={[0, 3, 3, 0]} />
                  <Bar dataKey="fy24" name="FY2024" fill={ACCENT2} radius={[0, 3, 3, 0]} />
                  <Bar dataKey="fy25" name="FY2025" fill={ACCENT} radius={[0, 3, 3, 0]} />
                </BarChart>
              </ResponsiveContainer>
            </ChartCard>

            {/* Region summary table */}
            <SectionTitle>Region Detail — FY2025 Performance</SectionTitle>
            <ChartCard>
              <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 13 }}>
                <thead>
                  <tr>
                    {["Sub-Region", "FY2023", "FY2024", "FY2025", "YoY Change", "3Y CAGR"].map(h => (
                      <th key={h} style={{ color: "#8B949E", fontWeight: 600, fontSize: 10,
                        letterSpacing: "0.08em", textTransform: "uppercase",
                        padding: "0 16px 12px", textAlign: h === "Sub-Region" ? "left" : "right",
                        borderBottom: "1px solid #21262D" }}>{h}</th>
                    ))}
                  </tr>
                </thead>
                <tbody>
                  {byRegion.sort((a, b) => b.fy25 - a.fy25).map((r, i) => {
                    const yoy = pct(r.fy25, r.fy24);
                    const cagr = (Math.pow(r.fy25 / r.fy23, 1 / 2) - 1) * 100;
                    const yoyColor = parseFloat(yoy) > 0 ? ACCENT : NEG;
                    return (
                      <tr key={i} style={{ borderBottom: "1px solid #161B22" }}>
                        <td style={{ padding: "12px 16px", color: "#F0F6FC", fontWeight: 600 }}>{r.region}</td>
                        <td style={{ padding: "12px 16px", textAlign: "right", color: "#8B949E",
                          fontFamily: "'DM Mono', monospace" }}>{fmt(r.fy23)}</td>
                        <td style={{ padding: "12px 16px", textAlign: "right", color: "#8B949E",
                          fontFamily: "'DM Mono', monospace" }}>{fmt(r.fy24)}</td>
                        <td style={{ padding: "12px 16px", textAlign: "right", color: ACCENT,
                          fontFamily: "'DM Mono', monospace", fontWeight: 700 }}>{fmt(r.fy25)}</td>
                        <td style={{ padding: "12px 16px", textAlign: "right", color: yoyColor,
                          fontFamily: "'DM Mono', monospace", fontWeight: 600 }}>
                          {parseFloat(yoy) > 0 ? "+" : ""}{yoy}%
                        </td>
                        <td style={{ padding: "12px 16px", textAlign: "right",
                          color: cagr > 0 ? ACCENT2 : NEG,
                          fontFamily: "'DM Mono', monospace" }}>
                          {cagr > 0 ? "+" : ""}{cagr.toFixed(1)}%
                        </td>
                      </tr>
                    );
                  })}
                </tbody>
              </table>
            </ChartCard>

            {/* GTM Channel */}
            <SectionTitle>Revenue by GTM Channel</SectionTitle>
            <ChartCard>
              <ResponsiveContainer width="100%" height={260}>
                <BarChart data={gtmChannel} barCategoryGap="30%">
                  <CartesianGrid strokeDasharray="3 3" stroke="#21262D" />
                  <XAxis dataKey="channel" tick={{ fill: "#8B949E", fontSize: 12 }}
                    axisLine={false} tickLine={false} />
                  <YAxis tick={{ fill: "#8B949E", fontSize: 11 }}
                    axisLine={false} tickLine={false} tickFormatter={v => `$${v}M`} />
                  <Tooltip content={<CustomTooltip />} />
                  <Legend wrapperStyle={{ fontSize: 12, color: "#8B949E" }} />
                  <Bar dataKey="fy23" name="FY2023" fill="#30363D" radius={[4, 4, 0, 0]} />
                  <Bar dataKey="fy24" name="FY2024" fill={ACCENT2} radius={[4, 4, 0, 0]} />
                  <Bar dataKey="fy25" name="FY2025" fill={ACCENT} radius={[4, 4, 0, 0]} />
                </BarChart>
              </ResponsiveContainer>
            </ChartCard>
          </>
        )}

        {/* ── TAB 2: BY CROP ── */}
        {tab === 2 && (
          <>
            <SectionTitle>Revenue by Crop — FY2023 to FY2025</SectionTitle>
            <ChartCard>
              <ResponsiveContainer width="100%" height={340}>
                <BarChart data={byCrop} barCategoryGap="25%">
                  <CartesianGrid strokeDasharray="3 3" stroke="#21262D" />
                  <XAxis dataKey="crop" tick={{ fill: "#8B949E", fontSize: 11 }}
                    axisLine={false} tickLine={false} />
                  <YAxis tick={{ fill: "#8B949E", fontSize: 11 }}
                    axisLine={false} tickLine={false} tickFormatter={v => `$${v}M`} />
                  <Tooltip content={<CustomTooltip />} />
                  <Legend wrapperStyle={{ fontSize: 12, color: "#8B949E" }} />
                  <Bar dataKey="fy23" name="FY2023" fill="#30363D" radius={[4, 4, 0, 0]} />
                  <Bar dataKey="fy24" name="FY2024" fill={ACCENT2} radius={[4, 4, 0, 0]} />
                  <Bar dataKey="fy25" name="FY2025" fill={ACCENT} radius={[4, 4, 0, 0]} />
                </BarChart>
              </ResponsiveContainer>
            </ChartCard>

            <SectionTitle>Crop Portfolio — Trend Lines</SectionTitle>
            <ChartCard>
              <ResponsiveContainer width="100%" height={300}>
                <LineChart data={[
                  { year: "FY23", fieldCorn: 2.46, canola: 2.04, sunflower: 1.95, veg: 1.92, forage: 1.33 },
                  { year: "FY24", fieldCorn: 3.57, canola: 4.87, sunflower: 0.56, veg: 2.55, forage: 0.30 },
                  { year: "FY25", fieldCorn: 7.83, canola: 2.58, sunflower: 3.30, veg: 2.11, forage: 0.82 },
                ]}>
                  <CartesianGrid strokeDasharray="3 3" stroke="#21262D" />
                  <XAxis dataKey="year" tick={{ fill: "#8B949E", fontSize: 12 }}
                    axisLine={false} tickLine={false} />
                  <YAxis tick={{ fill: "#8B949E", fontSize: 11 }}
                    axisLine={false} tickLine={false} tickFormatter={v => `$${v}M`} />
                  <Tooltip content={<CustomTooltip />} />
                  <Legend wrapperStyle={{ fontSize: 12, color: "#8B949E" }} />
                  <Line type="monotone" dataKey="fieldCorn" name="Field Corn" stroke={ACCENT} strokeWidth={2.5} dot={{ r: 4, fill: ACCENT }} />
                  <Line type="monotone" dataKey="canola" name="Canola" stroke={ACCENT2} strokeWidth={2.5} dot={{ r: 4, fill: ACCENT2 }} />
                  <Line type="monotone" dataKey="sunflower" name="Sunflower" stroke={WARN} strokeWidth={2.5} dot={{ r: 4, fill: WARN }} />
                  <Line type="monotone" dataKey="veg" name="Vegetables" stroke="#C084FC" strokeWidth={2.5} dot={{ r: 4, fill: "#C084FC" }} />
                  <Line type="monotone" dataKey="forage" name="Forage Sorghum" stroke="#F97316" strokeWidth={2} strokeDasharray="5 3" dot={{ r: 3, fill: "#F97316" }} />
                </LineChart>
              </ResponsiveContainer>
            </ChartCard>

            {/* Crop table */}
            <SectionTitle>Crop Detail — FY2025 Snapshot</SectionTitle>
            <ChartCard>
              <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 13 }}>
                <thead>
                  <tr>
                    {["Crop", "FY2023", "FY2024", "FY2025", "YoY Change", "FY25 Share"].map(h => (
                      <th key={h} style={{ color: "#8B949E", fontWeight: 600, fontSize: 10,
                        letterSpacing: "0.08em", textTransform: "uppercase",
                        padding: "0 16px 12px", textAlign: h === "Crop" ? "left" : "right",
                        borderBottom: "1px solid #21262D" }}>{h}</th>
                    ))}
                  </tr>
                </thead>
                <tbody>
                  {byCrop.sort((a, b) => b.fy25 - a.fy25).map((r, i) => {
                    const yoy = pct(r.fy25, r.fy24);
                    const share = ((r.fy25 / 17.76) * 100).toFixed(1);
                    const yoyColor = parseFloat(yoy) > 0 ? ACCENT : NEG;
                    return (
                      <tr key={i} style={{ borderBottom: "1px solid #161B22" }}>
                        <td style={{ padding: "12px 16px", color: "#F0F6FC", fontWeight: 600 }}>{r.crop}</td>
                        <td style={{ padding: "12px 16px", textAlign: "right", color: "#8B949E",
                          fontFamily: "'DM Mono', monospace" }}>{fmt(r.fy23)}</td>
                        <td style={{ padding: "12px 16px", textAlign: "right", color: "#8B949E",
                          fontFamily: "'DM Mono', monospace" }}>{fmt(r.fy24)}</td>
                        <td style={{ padding: "12px 16px", textAlign: "right", color: ACCENT,
                          fontFamily: "'DM Mono', monospace", fontWeight: 700 }}>{fmt(r.fy25)}</td>
                        <td style={{ padding: "12px 16px", textAlign: "right", color: yoyColor,
                          fontFamily: "'DM Mono', monospace", fontWeight: 600 }}>
                          {parseFloat(yoy) > 0 ? "+" : ""}{yoy}%
                        </td>
                        <td style={{ padding: "12px 16px", textAlign: "right" }}>
                          <div style={{ display: "flex", alignItems: "center", justifyContent: "flex-end", gap: 8 }}>
                            <div style={{ width: 60, height: 6, background: "#21262D", borderRadius: 3 }}>
                              <div style={{ width: `${share}%`, height: "100%",
                                background: ACCENT, borderRadius: 3 }} />
                            </div>
                            <span style={{ color: "#8B949E", fontFamily: "'DM Mono', monospace",
                              fontSize: 11 }}>{share}%</span>
                          </div>
                        </td>
                      </tr>
                    );
                  })}
                </tbody>
              </table>
            </ChartCard>
          </>
        )}

        {/* ── TAB 3: COUNTRIES & GTM ── */}
        {tab === 3 && (
          <>
            <SectionTitle>Top 10 Countries by FY2025 Revenue</SectionTitle>
            <ChartCard>
              <ResponsiveContainer width="100%" height={340}>
                <BarChart data={topCountries} layout="vertical" barCategoryGap="20%">
                  <CartesianGrid strokeDasharray="3 3" stroke="#21262D" horizontal={false} />
                  <XAxis type="number" tick={{ fill: "#8B949E", fontSize: 11 }}
                    axisLine={false} tickLine={false} tickFormatter={v => `$${v}M`} />
                  <YAxis type="category" dataKey="country" tick={{ fill: "#8B949E", fontSize: 12 }}
                    axisLine={false} tickLine={false} width={100} />
                  <Tooltip content={<CustomTooltip />} />
                  <Bar dataKey="rev" name="FY2025 Revenue" radius={[0, 4, 4, 0]}>
                    {topCountries.map((_, i) => (
                      <Cell key={i}
                        fill={i === 0 ? ACCENT : i < 3 ? ACCENT2 : "#30363D"} />
                    ))}
                  </Bar>
                </BarChart>
              </ResponsiveContainer>
            </ChartCard>

            {/* Country cards */}
            <SectionTitle>Top 5 Market Leaders — FY2025</SectionTitle>
            <div style={{ display: "grid", gridTemplateColumns: "repeat(5, 1fr)", gap: 12 }}>
              {topCountries.slice(0, 5).map((c, i) => {
                const colors = [ACCENT, ACCENT2, WARN, "#C084FC", "#F97316"];
                return (
                  <div key={i} style={{
                    background: "#161B22", border: `1px solid #21262D`,
                    borderRadius: 10, padding: "16px 18px", position: "relative", overflow: "hidden"
                  }}>
                    <div style={{ position: "absolute", bottom: -10, right: -10, width: 60, height: 60,
                      borderRadius: "50%", background: `${colors[i]}12` }} />
                    <div style={{ color: colors[i], fontSize: 22, fontWeight: 800, marginBottom: 4 }}>
                      #{i + 1}
                    </div>
                    <div style={{ color: "#F0F6FC", fontSize: 13, fontWeight: 700, marginBottom: 6 }}>{c.country}</div>
                    <div style={{ color: colors[i], fontSize: 18, fontWeight: 700,
                      fontFamily: "'DM Mono', monospace" }}>{fmt(c.rev)}</div>
                    <div style={{ color: "#8B949E", fontSize: 10, marginTop: 4 }}>
                      {((c.rev / 17.76) * 100).toFixed(1)}% of total
                    </div>
                  </div>
                );
              })}
            </div>

            {/* GTM channel + brand */}
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 14, marginTop: 14 }}>
              <div>
                <SectionTitle>GTM Channel Mix — FY2025</SectionTitle>
                <ChartCard>
                  <ResponsiveContainer width="100%" height={240}>
                    <PieChart>
                      <Pie
                        data={[
                          { name: "Direct", value: 11.63, color: ACCENT },
                          { name: "B2C",    value: 5.53,  color: ACCENT2 },
                          { name: "B2B",    value: 0.60,  color: "#30363D" },
                        ]}
                        dataKey="value" nameKey="name"
                        cx="50%" cy="50%" innerRadius={60} outerRadius={95}
                        paddingAngle={3} startAngle={90} endAngle={-270}>
                        {[ACCENT, ACCENT2, "#30363D"].map((c, i) => (
                          <Cell key={i} fill={c} stroke="transparent" />
                        ))}
                      </Pie>
                      <Tooltip formatter={(v) => fmt(v)} contentStyle={{
                        background: "#0D1117", border: "1px solid #30363D", borderRadius: 8,
                        fontFamily: "inherit", color: "#F0F6FC"
                      }} />
                      <Legend iconType="circle" wrapperStyle={{ fontSize: 12 }} />
                    </PieChart>
                  </ResponsiveContainer>
                </ChartCard>
              </div>

              <div>
                <SectionTitle>Brand Revenue Trend</SectionTitle>
                <ChartCard>
                  <ResponsiveContainer width="100%" height={240}>
                    <LineChart data={[
                      { year: "FY23", advanta: 9.48, pacific: 0.24, golden: 0.53 },
                      { year: "FY24", advanta: 10.15, pacific: 1.49, golden: 0.70 },
                      { year: "FY25", advanta: 11.44, pacific: 5.82, golden: 0.46 },
                    ]}>
                      <CartesianGrid strokeDasharray="3 3" stroke="#21262D" />
                      <XAxis dataKey="year" tick={{ fill: "#8B949E", fontSize: 12 }}
                        axisLine={false} tickLine={false} />
                      <YAxis tick={{ fill: "#8B949E", fontSize: 11 }}
                        axisLine={false} tickLine={false} tickFormatter={v => `$${v}M`} />
                      <Tooltip content={<CustomTooltip />} />
                      <Legend wrapperStyle={{ fontSize: 12 }} />
                      <Line type="monotone" dataKey="advanta" name="ADVANTA" stroke={ACCENT} strokeWidth={2.5} dot={{ r: 4 }} />
                      <Line type="monotone" dataKey="pacific" name="PACIFIC" stroke={ACCENT2} strokeWidth={2.5} dot={{ r: 4 }} />
                      <Line type="monotone" dataKey="golden" name="GOLDEN" stroke={WARN} strokeWidth={2} strokeDasharray="5 3" dot={{ r: 3 }} />
                    </LineChart>
                  </ResponsiveContainer>
                </ChartCard>
              </div>
            </div>
          </>
        )}
      </div>
    </div>
  );
}
