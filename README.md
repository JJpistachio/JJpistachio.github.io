<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Input</title>
<style>
  :root {
    --accent: #0a84ff; --accent-text: #fff; --radius: 14px;
    --bg: #f2f2f7; --card: #fff; --text: #111; --border: #d1d1d6; --muted: #8e8e93;
  }
  @media (prefers-color-scheme: dark) {
    :root { --bg: #000; --card: #1c1c1e; --text: #fff; --border: #3a3a3c; }
  }
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body { margin: 0; height: 100%; background: var(--bg); color: var(--text);
    font: 17px -apple-system, BlinkMacSystemFont, "SF Pro Text", sans-serif; }
  body { display: flex; align-items: center; justify-content: center; padding: 16px; }
  .card { width: 100%; max-width: 440px; background: var(--card); border-radius: calc(var(--radius) + 6px);
    padding: 20px; box-shadow: 0 8px 30px rgba(0,0,0,.15); }
  h1 { margin: 0 0 14px; font-size: 20px; font-weight: 650; text-align: center; }
  textarea, input[type=text] { width: 100%; padding: 12px; font: inherit; color: var(--text);
    background: transparent; border: 1px solid var(--border); border-radius: var(--radius);
    outline: none; resize: none; }
  textarea:focus, input[type=text]:focus { border-color: var(--accent); }
  .buttons { display: flex; gap: 10px; margin-top: 14px; }
  .buttons.row { flex-direction: row; flex-wrap: wrap; }
  .buttons.column { flex-direction: column; }
  .buttons button { flex: 1 1 0; min-width: 90px; padding: 13px 10px; font: inherit; font-weight: 600;
    color: var(--accent-text); background: var(--accent); border: 0; border-radius: var(--radius); }
  .buttons button:active { opacity: .7; }
  .status { min-height: 20px; margin-top: 12px; text-align: center; font-size: 14px; color: var(--muted); }
  .shake { animation: shake .3s; border-color: #ff453a !important; }
  @keyframes shake { 25% { transform: translateX(-6px); } 75% { transform: translateX(6px); } }
</style>
</head>
<body>
<div class="card">
  <h1 id="title"></h1>
  <div id="field"></div>
  <div class="buttons" id="buttons"></div>
  <div class="status" id="status"></div>
</div>

<script>
/* =====================================================================
   USER INPUTS  (edit these, nothing else needs to change)
   ===================================================================== */

// ---- Buttons: add / remove / rename by editing this list ----
const BUTTON_LABELS = ["ONE", "TWO", "THREE"];   // one button per entry, in order

// ---- Text ----
const TITLE = "Enter text";                      // heading above the input box ("" to hide)
const PLACEHOLDER = "Type here...";              // grey hint text inside the input box
const STATUS_AFTER_SEND = "Sent";                // message shown after a button is pressed
const STATUS_IF_EMPTY = "Enter some text first"; // message if REQUIRE_TEXT is on and box is empty

// ---- Input box behavior ----
const MULTILINE = true;                          // true = multi-line box, false = single line
const INPUT_ROWS = 4;                            // height of multi-line box (rows)
const REQUIRE_TEXT = false;                      // true = buttons do nothing while box is empty
const AUTOFOCUS = true;                          // true = open keyboard immediately

// ---- Layout / colors ----
const BUTTON_LAYOUT = "row";                     // "row" (side by side, wraps) or "column" (stacked)
const ACCENT_COLOR = "#0a84ff";                  // button color
const ACCENT_TEXT_COLOR = "#ffffff";             // button text color
const CORNER_RADIUS_PX = 14;                     // roundness of box and buttons

// ---- How the result is handed back ----
const RETURN_MODE = "both";                 // "shortcut" = run another shortcut with the result
                                                 // "clipboard" = copy result to clipboard (use Get Clipboard next)
                                                 // "both" = do both
const CALLBACK_SHORTCUT_NAME = "Popup Receiver"; // exact name of the shortcut that receives the result
const KEY_TEXT = "text";                         // JSON key for the typed text
const KEY_BUTTON = "button";                     // JSON key for the pressed button's label
const KEY_INDEX = "index";                       // JSON key for the pressed button's number (1 = first)

// ---- Try to close the web view after a button press (replaces tapping "Done") ----
const CLOSE_ENABLED = true;                      // true = try to close the page after a press
const CLOSE_DELAY_SECONDS = 1.5;                 // wait this long after the press before closing
const CLOSE_FALLBACK_URL = "shortcuts://";                   // optional: URL to jump to if close fails, e.g. "shortcuts://" ("" = none)

// ---- Keystroke fired after a button press ----
const KEYSTROKE_ENABLED = false;                 // true = fire a keystroke inside this page only (cannot press Done), false = off
const KEYSTROKE_DELAY_SECONDS = 0.5;             // wait this long after the press before the keystroke
const KEYSTROKE_KEY = "Enter";                   // key to press: "Enter", "Tab", "Escape", " " (space), "a", ...
const KEYSTROKE_BUTTONS = [];                    // which buttons fire it: [] = all, or labels/numbers e.g. ["TWO", 3]
const KEYSTROKE_TARGET = "input";                // where the key lands: "input" (text box), "active" (focused element), "document"
const KEYSTROKE_BEFORE_SEND = false;             // false = send result first, then wait + keystroke
                                                 // true = wait + keystroke first, then send result

/* ===================================================================== */

const $ = id => document.getElementById(id);
const root = document.documentElement.style;
root.setProperty("--accent", ACCENT_COLOR);
root.setProperty("--accent-text", ACCENT_TEXT_COLOR);
root.setProperty("--radius", CORNER_RADIUS_PX + "px");

$("title").textContent = TITLE;
if (!TITLE) $("title").style.display = "none";

let input;
if (MULTILINE) { input = document.createElement("textarea"); input.rows = INPUT_ROWS; }
else { input = document.createElement("input"); input.type = "text"; }
input.placeholder = PLACEHOLDER;
input.autocapitalize = "sentences";
$("field").appendChild(input);
if (AUTOFOCUS) setTimeout(() => input.focus(), 150);

const box = $("buttons");
box.classList.add(BUTTON_LAYOUT === "column" ? "column" : "row");
BUTTON_LABELS.forEach((label, i) => {
  const b = document.createElement("button");
  b.type = "button";
  b.textContent = label;
  b.addEventListener("click", () => send(label, i));
  box.appendChild(b);
});

function copyText(s) {
  try { if (navigator.clipboard && window.isSecureContext) { navigator.clipboard.writeText(s); return; } } catch (e) {}
  const t = document.createElement("textarea");
  t.value = s; t.style.position = "fixed"; t.style.opacity = "0";
  document.body.appendChild(t); t.select();
  try { document.execCommand("copy"); } catch (e) {}
  document.body.removeChild(t);
}

function send(label, i) {
  const text = input.value;
  if (REQUIRE_TEXT && !text.trim()) {
    input.classList.remove("shake"); void input.offsetWidth; input.classList.add("shake");
    $("status").textContent = STATUS_IF_EMPTY;
    return;
  }
  const json = JSON.stringify({ [KEY_TEXT]: text, [KEY_BUTTON]: label, [KEY_INDEX]: i + 1 });
  $("status").textContent = STATUS_AFTER_SEND + ": " + label;

  const wantKey = KEYSTROKE_ENABLED &&
    (KEYSTROKE_BUTTONS.length === 0 || KEYSTROKE_BUTTONS.includes(label) || KEYSTROKE_BUTTONS.includes(i + 1));
  const ms = KEYSTROKE_DELAY_SECONDS * 1000;

  if (wantKey && KEYSTROKE_BEFORE_SEND) {
    setTimeout(() => { fireKey(); handBack(json); }, ms);
  } else {
    handBack(json);
    if (wantKey) setTimeout(fireKey, ms);
  }
  if (CLOSE_ENABLED) setTimeout(closeWindow, CLOSE_DELAY_SECONDS * 1000);
}

function closeWindow() {
  try { window.close(); } catch (e) {}
  try { window.open("", "_self"); window.close(); } catch (e) {}
  if (CLOSE_FALLBACK_URL) setTimeout(() => { window.location.href = CLOSE_FALLBACK_URL; }, 300);
}

function handBack(json) {
  if (RETURN_MODE === "clipboard" || RETURN_MODE === "both") copyText(json);
  if (RETURN_MODE === "shortcut" || RETURN_MODE === "both") {
    window.location.href = "shortcuts://run-shortcut?name=" + encodeURIComponent(CALLBACK_SHORTCUT_NAME) +
      "&input=text&text=" + encodeURIComponent(json);
  }
}

const KEY_CODES = { Enter: 13, Tab: 9, Escape: 27, " ": 32, Backspace: 8,
                    ArrowLeft: 37, ArrowUp: 38, ArrowRight: 39, ArrowDown: 40 };

function fireKey() {
  const target = KEYSTROKE_TARGET === "document" ? document
               : KEYSTROKE_TARGET === "active" ? (document.activeElement || document.body)
               : input;
  const kc = KEY_CODES[KEYSTROKE_KEY] ||
             (KEYSTROKE_KEY.length === 1 ? KEYSTROKE_KEY.toUpperCase().charCodeAt(0) : 0);
  ["keydown", "keypress", "keyup"].forEach(type => {
    target.dispatchEvent(new KeyboardEvent(type, {
      key: KEYSTROKE_KEY, code: KEYSTROKE_KEY === "Enter" ? "Enter" : "",
      keyCode: kc, which: kc, bubbles: true, cancelable: true
    }));
  });
}
</script>
</body>
</html>
