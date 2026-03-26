/**
 * Personal Watchlist App
 * Manages anime, movies, and web series with full progress tracking.
 * Uses persistent storage (window.storage) to save data across sessions.
 * Aesthetic: Cinematic dark theme with gold accents.
 */

import { useState, useEffect, useCallback } from "react";

// ─── Constants ────────────────────────────────────────────────────────────────

const TYPES = ["Anime", "Movie", "Web Series"];
const STATUSES = ["Plan to Watch", "Currently Watching", "Watched"];
const STATUS_COLORS = {
  "Plan to Watch":       { bg: "#1e293b", text: "#94a3b8", dot: "#64748b" },
  "Currently Watching":  { bg: "#0f2a1e", text: "#4ade80", dot: "#22c55e" },
  "Watched":             { bg: "#1e1500", text: "#fbbf24", dot: "#f59e0b" },
};
const TYPE_ICONS = { Anime: "⛩", Movie: "🎬", "Web Series": "📺" };

const EMPTY_FORM = {
  title: "", type: "Anime", status: "Plan to Watch",
  posterUrl: "", totalEpisodes: "", totalSeasons: "",
  episodesCompleted: "", seasonsCompleted: "",
  startDate: "", completionDate: "", rating: "",
  notes: "", episodeDates: [],
};

const STORAGE_KEY = "watchlist-data-v1";

// ─── Helpers ──────────────────────────────────────────────────────────────────

/** Generate a unique ID */
const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2);

/** Format date string nicely */
const fmtDate = (d) => d ? new Date(d).toLocaleDateString("en-US", { year:"numeric", month:"short", day:"numeric" }) : "—";

/** Clamp number for star/rating display */
const clamp = (v, lo, hi) => Math.min(hi, Math.max(lo, Number(v) || 0));

// ─── Sub-components ──────────────────────────────────────────────────────────

/** Pill badge */
function Badge({ label, color }) {
  return (
    <span style={{
      display: "inline-flex", alignItems: "center", gap: 5,
      padding: "3px 10px", borderRadius: 20, fontSize: 11, fontWeight: 700,
      letterSpacing: "0.05em", textTransform: "uppercase",
      background: color.bg, color: color.text,
    }}>
      <span style={{ width: 6, height: 6, borderRadius: "50%", background: color.dot, display: "inline-block" }} />
      {label}
    </span>
  );
}

/** Star rating display */
function Stars({ rating }) {
  const r = clamp(rating, 0, 10);
  const filled = Math.round(r / 2);
  return (
    <span style={{ color: "#f59e0b", fontSize: 13, letterSpacing: 1 }}>
      {"★".repeat(filled)}{"☆".repeat(5 - filled)}
      <span style={{ color: "#94a3b8", fontSize: 11, marginLeft: 5 }}>
        {r > 0 ? `${r}/10` : "Unrated"}
      </span>
    </span>
  );
}

/** Progress bar */
function ProgressBar({ done, total }) {
  const pct = total > 0 ? Math.min(100, (done / total) * 100) : 0;
  return (
    <div style={{ background: "#0f172a", borderRadius: 4, height: 6, overflow: "hidden", width: "100%" }}>
      <div style={{
        height: "100%", width: `${pct}%`,
        background: "linear-gradient(90deg, #f59e0b, #fde68a)",
        borderRadius: 4, transition: "width 0.4s ease",
      }} />
    </div>
  );
}

/** Poster image with fallback */
function Poster({ url, title, size = 80 }) {
  const [err, setErr] = useState(false);
  return (
    <div style={{
      width: size, height: size * 1.4, borderRadius: 8, overflow: "hidden", flexShrink: 0,
      background: "linear-gradient(135deg, #1e293b 0%, #0f172a 100%)",
      display: "flex", alignItems: "center", justifyContent: "center",
      border: "1px solid #1e293b", position: "relative",
    }}>
      {url && !err
        ? <img src={url} alt={title} onError={() => setErr(true)}
            style={{ width: "100%", height: "100%", objectFit: "cover" }} />
        : <span style={{ fontSize: size * 0.4, opacity: 0.4 }}>🎞</span>
      }
    </div>
  );
}

/** Stat card for summary panel */
function StatCard({ icon, label, value, sub }) {
  return (
    <div style={{
      background: "linear-gradient(135deg, #0f1b2d 0%, #0a0f1e 100%)",
      border: "1px solid #1e293b", borderRadius: 12, padding: "18px 22px",
      display: "flex", alignItems: "center", gap: 14,
    }}>
      <span style={{ fontSize: 28 }}>{icon}</span>
      <div>
        <div style={{ fontSize: 26, fontWeight: 800, color: "#f59e0b", lineHeight: 1 }}>{value}</div>
        <div style={{ fontSize: 12, color: "#64748b", marginTop: 3, fontWeight: 600, textTransform: "uppercase", letterSpacing: "0.05em" }}>{label}</div>
        {sub && <div style={{ fontSize: 11, color: "#475569", marginTop: 2 }}>{sub}</div>}
      </div>
    </div>
  );
}

// ─── Form Modal ───────────────────────────────────────────────────────────────

function FormModal({ initial, onSave, onClose }) {
  const [form, setForm] = useState(initial || EMPTY_FORM);
  const [epDates, setEpDates] = useState(initial?.episodeDates || []);
  const [tab, setTab] = useState("basic");

  const isMovie = form.type === "Movie";
  const set = (k, v) => setForm(f => ({ ...f, [k]: v }));

  const handleSave = () => {
    if (!form.title.trim()) return alert("Title is required!");
    onSave({ ...form, episodeDates: epDates, id: initial?.id || uid() });
  };

  const addEpDate = () => setEpDates(d => [...d, { label: "", date: "" }]);
  const updateEpDate = (i, k, v) => setEpDates(d => d.map((x, j) => j === i ? { ...x, [k]: v } : x));
  const removeEpDate = (i) => setEpDates(d => d.filter((_, j) => j !== i));

  const inputStyle = {
    background: "#0f172a", border: "1px solid #1e293b", borderRadius: 8,
    color: "#e2e8f0", padding: "9px 12px", fontSize: 13, width: "100%",
    outline: "none", boxSizing: "border-box",
    fontFamily: "inherit",
  };
  const labelStyle = { fontSize: 11, color: "#64748b", fontWeight: 700, letterSpacing: "0.08em", textTransform: "uppercase", marginBottom: 4, display: "block" };

  const tabs = ["basic", "progress", "dates", "notes"];

  return (
    <div style={{
      position: "fixed", inset: 0, background: "rgba(0,0,0,0.85)", zIndex: 1000,
      display: "flex", alignItems: "center", justifyContent: "center",
      backdropFilter: "blur(4px)", padding: 16,
    }}>
      <div style={{
        background: "linear-gradient(160deg, #0f1b2d 0%, #070d1a 100%)",
        border: "1px solid #1e293b", borderRadius: 16, width: "100%", maxWidth: 560,
        maxHeight: "90vh", overflow: "hidden", display: "flex", flexDirection: "column",
        boxShadow: "0 25px 80px rgba(0,0,0,0.8)",
      }}>
        {/* Header */}
        <div style={{ padding: "20px 24px 0", borderBottom: "1px solid #1e293b" }}>
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 16 }}>
            <h2 style={{ margin: 0, fontSize: 18, fontWeight: 800, color: "#f8fafc", fontFamily: "'Playfair Display', serif" }}>
              {initial ? "✏️ Edit Entry" : "➕ Add New Title"}
            </h2>
            <button onClick={onClose} style={{ background: "none", border: "none", color: "#64748b", fontSize: 20, cursor: "pointer", padding: 4 }}>✕</button>
          </div>
          {/* Tabs */}
          <div style={{ display: "flex", gap: 4 }}>
            {tabs.map(t => (
              <button key={t} onClick={() => setTab(t)} style={{
                padding: "7px 14px", borderRadius: "8px 8px 0 0", border: "none",
                background: tab === t ? "#f59e0b" : "transparent",
                color: tab === t ? "#000" : "#64748b",
                fontSize: 12, fontWeight: 700, cursor: "pointer",
                textTransform: "capitalize", letterSpacing: "0.05em",
              }}>{t}</button>
            ))}
          </div>
        </div>

        {/* Body */}
        <div style={{ padding: "20px 24px", overflowY: "auto", flex: 1 }}>

          {tab === "basic" && (
            <div style={{ display: "flex", flexDirection: "column", gap: 14 }}>
              <div>
                <label style={labelStyle}>Title *</label>
                <input style={inputStyle} value={form.title} onChange={e => set("title", e.target.value)} placeholder="e.g. Attack on Titan" />
              </div>
              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
                <div>
                  <label style={labelStyle}>Type</label>
                  <select style={inputStyle} value={form.type} onChange={e => set("type", e.target.value)}>
                    {TYPES.map(t => <option key={t}>{t}</option>)}
                  </select>
                </div>
                <div>
                  <label style={labelStyle}>Status</label>
                  <select style={inputStyle} value={form.status} onChange={e => set("status", e.target.value)}>
                    {STATUSES.map(s => <option key={s}>{s}</option>)}
                  </select>
                </div>
              </div>
              <div>
                <label style={labelStyle}>Poster Image URL</label>
                <input style={inputStyle} value={form.posterUrl} onChange={e => set("posterUrl", e.target.value)} placeholder="https://..." />
              </div>
              <div>
                <label style={labelStyle}>Rating (1–10)</label>
                <input style={inputStyle} type="number" min="1" max="10" value={form.rating} onChange={e => set("rating", e.target.value)} placeholder="e.g. 8" />
              </div>
            </div>
          )}

          {tab === "progress" && (
            <div style={{ display: "flex", flexDirection: "column", gap: 14 }}>
              {!isMovie ? (
                <>
                  <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
                    <div>
                      <label style={labelStyle}>Total Episodes</label>
                      <input style={inputStyle} type="number" min="0" value={form.totalEpisodes} onChange={e => set("totalEpisodes", e.target.value)} placeholder="e.g. 24" />
                    </div>
                    <div>
                      <label style={labelStyle}>Episodes Completed</label>
                      <input style={inputStyle} type="number" min="0" value={form.episodesCompleted} onChange={e => set("episodesCompleted", e.target.value)} placeholder="e.g. 12" />
                    </div>
                  </div>
                  <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
                    <div>
                      <label style={labelStyle}>Total Seasons</label>
                      <input style={inputStyle} type="number" min="0" value={form.totalSeasons} onChange={e => set("totalSeasons", e.target.value)} placeholder="e.g. 4" />
                    </div>
                    <div>
                      <label style={labelStyle}>Seasons Completed</label>
                      <input style={inputStyle} type="number" min="0" value={form.seasonsCompleted} onChange={e => set("seasonsCompleted", e.target.value)} placeholder="e.g. 2" />
                    </div>
                  </div>
                </>
              ) : (
                <div style={{ padding: "16px", background: "#0f172a", borderRadius: 8, color: "#64748b", fontSize: 13, textAlign: "center" }}>
                  🎬 Movies don't have episodes or seasons. Track dates in the <strong style={{ color: "#94a3b8" }}>Dates</strong> tab.
                </div>
              )}
              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
                <div>
                  <label style={labelStyle}>Start Date</label>
                  <input style={inputStyle} type="date" value={form.startDate} onChange={e => set("startDate", e.target.value)} />
                </div>
                <div>
                  <label style={labelStyle}>Completion Date</label>
                  <input style={inputStyle} type="date" value={form.completionDate} onChange={e => set("completionDate", e.target.value)} />
                </div>
              </div>
            </div>
          )}

          {tab === "dates" && (
            <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
              <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
                <span style={{ fontSize: 12, color: "#64748b", fontWeight: 700, textTransform: "uppercase", letterSpacing: "0.08em" }}>
                  Episode / Season Completion Dates
                </span>
                <button onClick={addEpDate} style={{
                  background: "#f59e0b", border: "none", borderRadius: 6, color: "#000",
                  padding: "5px 12px", fontSize: 12, fontWeight: 700, cursor: "pointer",
                }}>+ Add</button>
              </div>
              {epDates.length === 0 && (
                <div style={{ padding: 16, background: "#0f172a", borderRadius: 8, color: "#475569", fontSize: 12, textAlign: "center" }}>
                  No dates recorded yet. Click "+ Add" to log when you finished an episode or season.
                </div>
              )}
              {epDates.map((ep, i) => (
                <div key={i} style={{ display: "flex", gap: 8, alignItems: "center" }}>
                  <input style={{ ...inputStyle, flex: 2 }} value={ep.label} onChange={e => updateEpDate(i, "label", e.target.value)} placeholder="e.g. Episode 5 / Season 1" />
                  <input style={{ ...inputStyle, flex: 1 }} type="date" value={ep.date} onChange={e => updateEpDate(i, "date", e.target.value)} />
                  <button onClick={() => removeEpDate(i)} style={{ background: "#1e293b", border: "none", borderRadius: 6, color: "#ef4444", padding: "8px 10px", cursor: "pointer", fontSize: 14 }}>✕</button>
                </div>
              ))}
            </div>
          )}

          {tab === "notes" && (
            <div>
              <label style={labelStyle}>Notes / Comments</label>
              <textarea
                style={{ ...inputStyle, minHeight: 160, resize: "vertical", lineHeight: 1.6 }}
                value={form.notes}
                onChange={e => set("notes", e.target.value)}
                placeholder="Your thoughts, favorite moments, spoiler notes..."
              />
            </div>
          )}
        </div>

        {/* Footer */}
        <div style={{ padding: "16px 24px", borderTop: "1px solid #1e293b", display: "flex", gap: 10, justifyContent: "flex-end" }}>
          <button onClick={onClose} style={{
            padding: "9px 20px", borderRadius: 8, border: "1px solid #1e293b",
            background: "transparent", color: "#94a3b8", cursor: "pointer", fontSize: 13, fontWeight: 600,
          }}>Cancel</button>
          <button onClick={handleSave} style={{
            padding: "9px 22px", borderRadius: 8, border: "none",
            background: "linear-gradient(135deg, #f59e0b, #fbbf24)",
            color: "#000", cursor: "pointer", fontSize: 13, fontWeight: 800,
          }}>💾 Save Entry</button>
        </div>
      </div>
    </div>
  );
}

// ─── Detail Drawer ────────────────────────────────────────────────────────────

function DetailDrawer({ entry, onEdit, onDelete, onClose }) {
  const sc = STATUS_COLORS[entry.status];
  const isMovie = entry.type === "Movie";
  const epDone = Number(entry.episodesCompleted) || 0;
  const epTotal = Number(entry.totalEpisodes) || 0;
  const seDone = Number(entry.seasonsCompleted) || 0;
  const seTotal = Number(entry.totalSeasons) || 0;

  return (
    <div style={{
      position: "fixed", inset: 0, background: "rgba(0,0,0,0.8)", zIndex: 900,
      display: "flex", justifyContent: "flex-end", backdropFilter: "blur(3px)",
    }} onClick={onClose}>
      <div style={{
        background: "linear-gradient(160deg, #0d1a2d 0%, #070d1a 100%)",
        width: "min(480px, 100%)", height: "100%", overflowY: "auto",
        borderLeft: "1px solid #1e293b",
        boxShadow: "-20px 0 60px rgba(0,0,0,0.7)",
      }} onClick={e => e.stopPropagation()}>

        {/* Poster hero */}
        <div style={{ position: "relative", height: 220, overflow: "hidden" }}>
          {entry.posterUrl
            ? <img src={entry.posterUrl} alt={entry.title}
                style={{ width: "100%", height: "100%", objectFit: "cover", filter: "brightness(0.4)" }}
                onError={() => {}} />
            : <div style={{ height: "100%", background: "linear-gradient(160deg, #0f2a3d 0%, #0a0f1e 100%)" }} />
          }
          <div style={{ position: "absolute", inset: 0, background: "linear-gradient(to top, #070d1a 0%, transparent 60%)" }} />
          <button onClick={onClose} style={{
            position: "absolute", top: 16, right: 16,
            background: "rgba(0,0,0,0.6)", border: "1px solid #334155",
            borderRadius: 8, color: "#94a3b8", fontSize: 16, cursor: "pointer", padding: "6px 10px",
          }}>✕</button>
          <div style={{ position: "absolute", bottom: 16, left: 20, right: 20 }}>
            <div style={{ fontSize: 11, color: "#94a3b8", marginBottom: 4 }}>
              {TYPE_ICONS[entry.type]} {entry.type}
            </div>
            <h2 style={{ margin: 0, fontSize: 22, fontWeight: 900, color: "#fff", fontFamily: "'Playfair Display', serif", lineHeight: 1.2 }}>
              {entry.title}
            </h2>
          </div>
        </div>

        {/* Content */}
        <div style={{ padding: "20px 22px", display: "flex", flexDirection: "column", gap: 20 }}>
          {/* Status + Rating row */}
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", flexWrap: "wrap", gap: 8 }}>
            <Badge label={entry.status} color={sc} />
            <Stars rating={entry.rating} />
          </div>

          {/* Progress (series only) */}
          {!isMovie && (
            <div style={{ background: "#0f172a", borderRadius: 10, padding: "14px 16px", display: "flex", flexDirection: "column", gap: 12 }}>
              {epTotal > 0 && (
                <div>
                  <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 6 }}>
                    <span style={{ fontSize: 12, color: "#94a3b8", fontWeight: 600 }}>Episodes</span>
                    <span style={{ fontSize: 12, color: "#f59e0b", fontWeight: 700 }}>{epDone} / {epTotal}</span>
                  </div>
                  <ProgressBar done={epDone} total={epTotal} />
                </div>
              )}
              {seTotal > 0 && (
                <div>
                  <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 6 }}>
                    <span style={{ fontSize: 12, color: "#94a3b8", fontWeight: 600 }}>Seasons</span>
                    <span style={{ fontSize: 12, color: "#f59e0b", fontWeight: 700 }}>{seDone} / {seTotal}</span>
                  </div>
                  <ProgressBar done={seDone} total={seTotal} />
                </div>
              )}
            </div>
          )}

          {/* Dates */}
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 10 }}>
            {[["Started", entry.startDate], ["Completed", entry.completionDate]].map(([l, d]) => (
              <div key={l} style={{ background: "#0f172a", borderRadius: 8, padding: "10px 14px" }}>
                <div style={{ fontSize: 10, color: "#475569", fontWeight: 700, textTransform: "uppercase", letterSpacing: "0.08em" }}>{l}</div>
                <div style={{ fontSize: 13, color: "#cbd5e1", marginTop: 4, fontWeight: 600 }}>{fmtDate(d)}</div>
              </div>
            ))}
          </div>

          {/* Episode / Season dates log */}
          {entry.episodeDates?.length > 0 && (
            <div>
              <div style={{ fontSize: 11, color: "#64748b", fontWeight: 700, textTransform: "uppercase", letterSpacing: "0.08em", marginBottom: 10 }}>
                📅 Viewing Log
              </div>
              <div style={{ display: "flex", flexDirection: "column", gap: 6 }}>
                {entry.episodeDates.map((ep, i) => (
                  <div key={i} style={{
                    background: "#0f172a", borderRadius:
