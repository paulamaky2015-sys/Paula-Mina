# Paula-Mina
Family members
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101827">
<title>Family Members PRO</title>
<style>
:root {
  --bg: #101827;
  --panel: #1b293b;
  --panel-2: #24364b;
  --text: #f4f7fb;
  --muted: #aebbd0;
  --gold: #f4c65e;
  --danger: #ed7777;
  --success: #62c69a;
  --line: rgba(255,255,255,.1);
  --shadow: 0 16px 40px rgba(0,0,0,.22);
}
* { box-sizing: border-box; }
body {
  margin: 0;
  min-height: 100vh;
  color: var(--text);
  background: radial-gradient(circle at top right, #263d59, var(--bg) 45%);
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}
button, input, select, textarea { font: inherit; }
button { cursor: pointer; }
.app { width: min(1120px, 100% - 28px); margin: auto; padding: 22px 0 48px; }
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
  margin-bottom: 22px;
}
.brand { display: flex; align-items: center; gap: 13px; }
.logo {
  width: 54px;
  height: 54px;
  display: grid;
  place-items: center;
  border-radius: 17px;
  color: #182235;
  background: linear-gradient(135deg, #ffe69a, #d89b32);
  font-size: 27px;
  box-shadow: var(--shadow);
}
h1 { margin: 0; font-size: clamp(22px, 4vw, 31px); }
.subtitle { margin: 4px 0 0; color: var(--muted); font-size: 13px; }
.header-actions { display: flex; gap: 9px; flex-wrap: wrap; }
.btn {
  border: 0;
  border-radius: 11px;
  padding: 11px 15px;
  font-weight: 700;
  color: #172235;
  background: var(--gold);
  transition: transform .15s ease, opacity .15s ease;
}
.btn:hover { transform: translateY(-1px); }
.btn:active { transform: translateY(0); }
.btn.secondary { color: var(--text); background: var(--panel-2); border: 1px solid var(--line); }
.btn.danger { color: white; background: var(--danger); }
.btn.small { padding: 8px 10px; font-size: 12px; }
.btn:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible {
  outline: 3px solid rgba(244,198,94,.45);
  outline-offset: 2px;
}
.dashboard {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 13px;
  margin-bottom: 18px;
}
.stat {
  padding: 17px;
  border-radius: 16px;
  border: 1px solid var(--line);
  background: rgba(27,41,59,.9);
  box-shadow: var(--shadow);
}
.stat-label { color: var(--muted); font-size: 12px; }
.stat-value { margin-top: 5px; color: var(--gold); font-size: 27px; font-weight: 800; }
.layout { display: grid; grid-template-columns: 340px minmax(0,1fr); gap: 18px; align-items: start; }
.panel {
  padding: 19px;
  border-radius: 17px;
  border: 1px solid var(--line);
  background: rgba(27,41,59,.94);
  box-shadow: var(--shadow);
}
.panel + .panel { margin-top: 16px; }
.panel h2 { margin: 0 0 15px; font-size: 18px; }
.field { display: grid; gap: 6px; margin-bottom: 12px; }
.field label { color: var(--muted); font-size: 12px; font-weight: 700; }
.field input, .field select, .field textarea, .search {
  width: 100%;
  min-width: 0;
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 11px 12px;
  color: var(--text);
  background: #26364a;
}
.field textarea { min-height: 76px; resize: vertical; }
.field input::placeholder, .search::placeholder { color: #9aa9bd; }
.form-actions { display: flex; gap: 8px; }
.form-actions .btn { flex: 1; }
.toolbar { display: flex; gap: 9px; margin-bottom: 13px; }
.toolbar .search { flex: 1; }
.toolbar select {
  width: 145px;
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 10px;
  color: var(--text);
  background: #26364a;
}
.member-list { display: grid; gap: 11px; }
.member-card {
  display: flex;
  align-items: center;
  gap: 13px;
  padding: 13px;
  border: 1px solid var(--line);
  border-radius: 14px;
  background: #223249;
}
.avatar {
  flex: 0 0 54px;
  width: 54px;
  height: 54px;
  display: grid;
  place-items: center;
  overflow: hidden;
  border-radius: 50%;
  color: #172235;
  background: linear-gradient(135deg, #ffe69a, #d89b32);
  font-size: 22px;
  font-weight: 800;
}
.avatar img { width: 100%; height: 100%; object-fit: cover; }
.member-info { min-width: 0; flex: 1; }
.member-info h3 { margin: 0 0 4px; overflow-wrap: anywhere; font-size: 15px; }
.member-meta { color: var(--muted); font-size: 12px; }
.member-notes { margin: 6px 0 0; color: #d4deea; font-size: 12px; overflow-wrap: anywhere; }
.card-actions { display: flex; gap: 6px; flex-wrap: wrap; }
.empty {
  padding: 28px 12px;
  text-align: center;
  color: var(--muted);
  border: 1px dashed var(--line);
  border-radius: 13px;
}
.empty strong { display: block; color: var(--text); margin-bottom: 5px; }
.section-head { display: flex; justify-content: space-between; gap: 10px; align-items: center; margin-bottom: 13px; }
.section-head h2 { margin: 0; }
.tree { display: grid; gap: 10px; }
.tree-level { display: flex; justify-content: center; flex-wrap: wrap; gap: 10px; }
.tree-node {
  min-width: 120px;
  max-width: 190px;
  padding: 10px 13px;
  border-radius: 12px;
  border: 1px solid rgba(244,198,94,.35);
  text-align: center;
  background: #26364a;
}
.tree-node strong { display: block; overflow-wrap: anywhere; }
.tree-node small { color: var(--muted); }
.tree-connector { text-align: center; color: var(--gold); font-size: 19px; }
.notice { color: var(--muted); font-size: 12px; line-height: 1.6; }
.hidden { display: none !important; }
footer { padding: 20px 5px 0; text-align: center; color: var(--muted); font-size: 12px; }
.modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 5;
  display: grid;
  place-items: center;
  padding: 18px;
  background: rgba(0,0,0,.7);
}
.modal {
  width: min(440px, 100%);
  max-height: 90vh;
  overflow: auto;
  padding: 20px;
  border-radius: 17px;
  border: 1px solid var(--line);
  background: var(--panel);
}
.modal h2 { margin-top: 0; }
.toast {
  position: fixed;
  left: 50%;
  bottom: 22px;
  z-index: 10;
  transform: translateX(-50%);
  padding: 11px 16px;
  border-radius: 11px;
  color: #172235;
  background: var(--gold);
  box-shadow: var(--shadow);
  font-weight: 700;
}
@media (max-width: 760px) {
  .layout { grid-template-columns: 1fr; }
  .dashboard { gap: 8px; }
  .stat { padding: 13px; }
  .stat-value { font-size: 23px; }
  .panel { padding: 15px; }
}
@media (max-width: 430px) {
  .app { width: min(100% - 18px, 1120px); padding-top: 14px; }
  .dashboard { grid-template-columns: 1fr 1fr; }
  .dashboard .stat:last-child { grid-column: span 2; }
  .toolbar { flex-direction: column; }
  .toolbar select { width: 100%; }
  .member-card { align-items: flex-start; flex-wrap: wrap; }
  .card-actions { width: 100%; padding-left: 67px; }
}
</style>
</head>
<body>
<div class="app">
  <header>
    <div class="brand">
      <div class="logo" aria-hidden="true">家</div>
      <div>
        <h1>Family Members PRO</h1>
        <p class="subtitle">Keep your family connected in one place</p>
      </div>
    </div>
    <div class="header-actions">
      <button class="btn secondary" id="exportBtn" type="button">Export backup</button>
      <button class="btn secondary" id="importBtn" type="button">Import backup</button>
      <input id="importFile" class="hidden" type="file" accept="application/json">
    </div>
  </header>

  <section class="dashboard" aria-label="Family statistics">
    <div class="stat"><div class="stat-label">TOTAL MEMBERS</div><div class="stat-value" id="totalMembers">0</div></div>
    <div class="stat"><div class="stat-label">PARENTS</div><div class="stat-value" id="parentCount">0</div></div>
    <div class="stat"><div class="stat-label">OTHER RELATIVES</div><div class="stat-value" id="otherCount">0</div></div>
  </section>

  <main class="layout">
    <aside>
      <section class="panel">
        <h2 id="formTitle">➕ Add a family member</h2>
        <form id="memberForm">
          <div class="field">
            <label for="memberName">Full name *</label>
            <input id="memberName" maxlength="70" required placeholder="Enter full name">
          </div>
          <div class="field">
            <label for="relationship">Relationship</label>
            <select id="relationship">
              <option>Father</option><option>Mother</option><option>Son</option>
              <option>Daughter</option><option>Brother</option><option>Sister</option>
              <option>Grandfather</option><option>Grandmother</option><option>Uncle</option>
              <option>Aunt</option><option>Cousin</option><option>Husband</option>
              <option>Wife</option><option>Other</option>
            </select>
          </div>
          <div class="field">
            <label for="memberAge">Age (optional)</label>
            <input id="memberAge" type="number" min="0" max="120" placeholder="Age">
          </div>
          <div class="field">
            <label for="memberPhone">Phone (optional)</label>
            <input id="memberPhone" type="tel" maxlength="25" placeholder="Phone number">
          </div>
          <div class="field">
            <label for="memberPhoto">Photo (optional)</label>
            <input id="memberPhoto" type="file" accept="image/*">
          </div>
          <div class="field">
            <label for="memberNotes">Notes (optional)</label>
            <textarea id="memberNotes" maxlength="300" placeholder="A few details..."></textarea>
          </div>
          <div class="form-actions">
            <button class="btn" type="submit" id="saveBtn">Add member</button>
            <button class="btn secondary hidden" type="button" id="cancelEdit">Cancel</button>
          </div>
        </form>
        <p class="notice">Your family information is saved in this browser on this device. Export a backup to keep a copy.</p>
      </section>
    </aside>

    <section>
      <div class="panel">
        <div class="section-head">
          <h2>❤️ Family directory</h2>
          <span class="notice" id="resultCount">0 members</span>
        </div>
        <div class="toolbar">
          <input class="search" id="searchInput" placeholder="Search names or relationships..." aria-label="Search family members">
          <select id="filterRelationship" aria-label="Filter by relationship">
            <option value="">All relationships</option>
            <option>Father</option><option>Mother</option><option>Son</option>
            <option>Daughter</option><option>Brother</option><option>Sister</option>
            <option>Grandfather</option><option>Grandmother</option><option>Uncle</option>
            <option>Aunt</option><option>Cousin</option><option>Husband</option>
            <option>Wife</option><option>Other</option>
          </select>
        </div>
        <div class="member-list" id="memberList"></div>
      </div>

      <div class="panel">
        <div class="section-head">
          <h2>🌳 Family tree</h2>
        </div>
        <div class="tree" id="familyTree"></div>
        <p class="notice">This simple view groups parents and other relatives. To build a connected family tree with parent-child links, add relationship-linking fields in a future version.</p>
      </div>
    </section>
  </main>

  <footer>Family Members PRO · Personal family organizer · Version 1.0</footer>
</div>

<div id="toast" class="toast hidden" role="status" aria-live="polite"></div>

<script>
"use strict";

const STORAGE_KEY = "family_members_pro_v1";
const state = {
  members: loadMembers(),
  editingId: null,
  photoData: ""
};

const elements = {
  form: document.getElementById("memberForm"),
  name: document.getElementById("memberName"),
  relationship: document.getElementById("relationship"),
  age: document.getElementById("memberAge"),
  phone: document.getElementById("memberPhone"),
  photo: document.getElementById("memberPhoto"),
  notes: document.getElementById("memberNotes"),
  list: document.getElementById("memberList"),
  tree: document.getElementById("familyTree"),
  search: document.getElementById("searchInput"),
  filter: document.getElementById("filterRelationship"),
  total: document.getElementById("totalMembers"),
  parents: document.getElementById("parentCount"),
  others: document.getElementById("otherCount"),
  resultCount: document.getElementById("resultCount"),
  formTitle: document.getElementById("formTitle"),
  saveBtn: document.getElementById("saveBtn"),
  cancelEdit: document.getElementById("cancelEdit"),
  toast: document.getElementById("toast"),
  importFile: document.getElementById("importFile")
};

function loadMembers() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY);
    const parsed = saved ? JSON.parse(saved) : [];
    return Array.isArray(parsed) ? parsed.filter(isValidMember) : [];
  } catch (error) {
    console.warn("Could not load saved family data.", error);
    return [];
  }
}

function isValidMember(member) {
  return member && typeof member === "object" &&
    typeof member.id === "string" &&
    typeof member.name === "string" &&
    typeof member.relationship === "string";
}

function saveMembers() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state.members));
    return true;
  } catch (error) {
    showToast("Storage is full. Remove a large photo or export your data.");
    console.error(error);
    return false;
  }
}

function createId() {
  if (window.crypto && typeof window.crypto.randomUUID === "function") {
    return window.crypto.randomUUID();
  }
  return "member-" + Date.now() + "-" + Math.random().toString(16).slice(2);
}

function escapeHTML(value) {
  return String(value ?? "").replace(/[&<>"']/g, character => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#39;"
  })[character]);
}

function showToast(message) {
  elements.toast.textContent = message;
  elements.toast.classList.remove("hidden");
  window.clearTimeout(showToast.timer);
  showToast.timer = window.setTimeout(() => {
    elements.toast.classList.add("hidden");
  }, 2600);
}

function isParentRelationship(relationship) {
  return ["Father", "Mother"].includes(relationship);
}

function resetForm() {
  elements.form.reset();
  state.photoData = "";
  state.editingId = null;
  elements.formTitle.textContent = "➕ Add a family member";
  elements.saveBtn.textContent = "Add member";
  elements.cancelEdit.classList.add("hidden");
}

function readPhoto(file) {
  return new Promise((resolve, reject) => {
    if (!file) {
      resolve("");
      return;
    }
    if (!file.type.startsWith("image/")) {
      reject(new Error("Please choose an image file."));
      return;
    }
    if (file.size > 1024 * 1024) {
      reject(new Error("Please choose an image smaller than 1 MB."));
      return;
    }
    const reader = new FileReader();
    reader.onload = () => resolve(String(reader.result));
    reader.onerror = () => reject(new Error("Could not read this image."));
    reader.readAsDataURL(file);
  });
}

async function handleSubmit(event) {
  event.preventDefault();

  const name = elements.name.value.trim();
  if (!name) {
    elements.name.focus();
    showToast("Please enter a name.");
    return;
  }

  const ageValue = elements.age.value.trim();
  const age = ageValue === "" ? "" : Number(ageValue);
  if (age !== "" && (!Number.isInteger(age) || age < 0 || age > 120)) {
    showToast("Please enter a valid age.");
    return;
  }

  let photo = state.photoData;
  try {
    if (elements.photo.files && elements.photo.files[0]) {
      photo = await readPhoto(elements.photo.files[0]);
    }
  } catch (error) {
    showToast(error.message);
    return;
  }

  const memberData = {
    name,
    relationship: elements.relationship.value,
    age,
    phone: elements.phone.value.trim(),
    photo,
    notes: elements.notes.value.trim()
  };

  if (state.editingId) {
    const index = state.members.findIndex(member => member.id === state.editingId);
    if (index !== -1) {
      state.members[index] = { ...state.members[index], ...memberData };
      showToast("Family member updated.");
    }
  } else {
    state.members.push({ id: createId(), ...memberData, createdAt: new Date().toISOString() });
    showToast("Family member added.");
  }

  saveMembers();
  resetForm();
  render();
}

function startEdit(id) {
  const member = state.members.find(item => item.id === id);
  if (!member) return;

  state.editingId = id;
  state.photoData = member.photo || "";
  elements.name.value = member.name;
  elements.relationship.value = member.relationship;
  elements.age.value = member.age ?? "";
  elements.phone.value = member.phone || "";
  elements.notes.value = member.notes || "";
  elements.photo.value = "";
  elements.formTitle.textContent = "✏️ Edit family member";
  elements.saveBtn.textContent = "Save changes";
  elements.cancelEdit.classList.remove("hidden");
  elements.name.focus();
  window.scrollTo({ top: 0, behavior: "smooth" });
}

function deleteMember(id) {
  const member = state.members.find(item => item.id === id);
  if (!member) return;
  const confirmed = window.confirm(`Delete ${member.name} from the family list?`);
  if (!confirmed) return;

  state.members = state.members.filter(item => item.id !== id);
  if (state.editingId === id) resetForm();
  saveMembers();
  render();
  showToast("Family member deleted.");
}

function memberAvatar(member) {
  if (member.photo) {
    return `<div class="avatar"><img src="${member.photo}" alt=""></div>`;
  }
  const initial = escapeHTML(member.name.trim().charAt(0).toUpperCase() || "?");
  return `<div class="avatar" aria-hidden="true">${initial}</div>`;
}

function memberCard(member) {
  const ageText = member.age === "" || member.age == null ? "" : ` · ${escapeHTML(member.age)} years`;
  const phoneText = member.phone ? `<div class="member-meta">☎ ${escapeHTML(member.phone)}</div>` : "";
  const notesText = member.notes ? `<p class="member-notes">${escapeHTML(member.notes)}</p>` : "";

  return `
    <article class="member-card">
      ${memberAvatar(member)}
      <div class="member-info">
        <h3>${escapeHTML(member.name)}</h3>
        <div class="member-meta">${escapeHTML(member.relationship)}${ageText}</div>
        ${phoneText}
        ${notesText}
      </div>
      <div class="card-actions">
        <button class="btn secondary small" type="button" data-action="edit" data-id="${escapeHTML(member.id)}">Edit</button>
        <button class="btn danger small" type="button" data-action="delete" data-id="${escapeHTML(member.id)}">Delete</button>
      </div>
    </article>
  `;
}

function getFilteredMembers() {
  const query = elements.search.value.trim().toLowerCase();
  const relationship = elements.filter.value;

  return state.members
    .filter(member => {
      const matchesQuery = !query ||
        member.name.toLowerCase().includes(query) ||
        member.relationship.toLowerCase().includes(query);
      const matchesRelationship = !relationship || member.relationship === relationship;
      return matchesQuery && matchesRelationship;
    })
    .sort((a, b) => a.name.localeCompare(b.name));
}

function renderMembers() {
  const members = getFilteredMembers();
  elements.resultCount.textContent = `${members.length} of ${state.members.length} members`;

  if (!members.length) {
    const hasMembers = state.members.length > 0;
    elements.list.innerHTML = `
      <div class="empty">
        <strong>${hasMembers ? "No matching members" : "Your family list is empty"}</strong>
        ${hasMembers ? "Try another search or filter." : "Add your first family member using the form."}
      </div>
    `;
    return;
  }

  elements.list.innerHTML = members.map(memberCard).join("");
}

function renderStats() {
  const parentCount = state.members.filter(member =>
    isParentRelationship(member.relationship)
  ).length;

  elements.total.textContent = state.members.length;
  elements.parents.textContent = parentCount;
  elements.others.textContent = state.members.length - parentCount;
}

function renderTree() {
  if (!state.members.length) {
    elements.tree.innerHTML = `<div class="empty"><strong>No family tree yet</strong>Add members to see them here.</div>`;
    return;
  }

  const parents = state.members.filter(member => isParentRelationship(member.relationship));
  const relatives = state.members.filter(member => !isParentRelationship(member.relationship));

  const makeNode = member => `
    <div class="tree-node">
      <strong>${escapeHTML(member.name)}</strong>
      <small>${escapeHTML(member.relationship)}</small>
    </div>
  `;

  const parentHTML = parents.length
    ? parents.map(makeNode).join("")
    : `<div class="tree-node"><small>No parents added</small></div>`;

  const relativesHTML = relatives.length
    ? relatives.map(makeNode).join("")
    : `<div class="tree-node"><small>No other relatives added</small></div>`;

  elements.tree.innerHTML = `
    <div class="tree-level">${parentHTML}</div>
    <div class="tree-connector" aria-hidden="true">↓</div>
    <div class="tree-level">${relativesHTML}</div>
  `;
}

function render() {
  renderStats();
  renderMembers();
  renderTree();
}

function exportBackup() {
  const backup = {
    app: "Family Members PRO",
    version: 1,
    exportedAt: new Date().toISOString(),
    members: state.members
  };
  const blob = new Blob([JSON.stringify(backup, null, 2)], { type: "application/json" });
  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");
  link.href = url;
  link.download = "family-members-backup.json";
  document.body.appendChild(link);
  link.click();
  link.remove();
  URL.revokeObjectURL(url);
  showToast("Backup exported.");
}

async function importBackup(file) {
  if (!file) return;
  try {
    const text = await file.text();
    const parsed = JSON.parse(text);
    const imported = Array.isArray(parsed) ? parsed : parsed.members;

    if (!Array.isArray(imported) || !imported.every(isValidMember)) {
      throw new Error("This file is not a valid Family Members backup.");
    }

    const confirmed = window.confirm(
      `Import ${imported.length} members? This will replace the current family list.`
    );
    if (!confirmed) return;

    state.members = imported.map(member => ({
      id: member.id || createId(),
      name: String(member.name).slice(0, 70),
      relationship: String(member.relationship).slice(0, 30),
      age: member.age ?? "",
      phone: String(member.phone || "").slice(0, 25),
      photo: typeof member.photo === "string" ? member.photo : "",
      notes: String(member.notes || "").slice(0, 300)
    }));

    resetForm();
    saveMembers();
    render();
    showToast("Backup imported successfully.");
  } catch (error) {
    showToast(error.message || "Could not import this file.");
  } finally {
    elements.importFile.value = "";
  }
}

elements.form.addEventListener("submit", handleSubmit);
elements.cancelEdit.addEventListener("click", resetForm);
elements.search.addEventListener("input", renderMembers);
elements.filter.addEventListener("change", renderMembers);

elements.list.addEventListener("click", event => {
  const button = event.target.closest("button[data-action]");
  if (!button) return;

  const id = button.dataset.id;
  if (button.dataset.action === "edit") startEdit(id);
  if (button.dataset.action === "delete") deleteMember(id);
});

document.getElementById("exportBtn").addEventListener("click", exportBackup);
document.getElementById("importBtn").addEventListener("click", () => {
  elements.importFile.click();
});
elements.importFile.addEventListener("change", event => {
  importBackup(event.target.files[0]);
});

render();
</script>
</body>
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PR<img width="1599" height="718" alt="29047" src="https://github.com/user-attachments/assets/4d6c7669-2778-403e-ae2c-5a5fcc3d3cad" />
O implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
<!-- Family Members PRO implementation note: reserved source line. -->
</html>
