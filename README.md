<!DOCTYPE html>
<html lang="te">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BOOST HYDERABAD — Emergency Staff</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --primary: #0ea5e9;
      --primary-dark: #0284c7;
      --accent: #16a34a;
      --warn: #d97706;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body { background: #f1f5f9; color: var(--text); padding-bottom: 48px; }
    .ticker {
      background: var(--bg);
      color: #f8fafc;
      font-size: 12px;
      padding: 7px 12px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      border-bottom: 2px solid var(--primary);
    }
    header {
      background: linear-gradient(135deg, #0f172a, #1e293b);
      color: #fff;
      padding: 16px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      justify-content: space-between;
    }
    header h1 { font-size: 20px; letter-spacing: 0.4px; }
    header p { font-size: 12px; color: #cbd5e1; margin-top: 2px; }
    .header-actions { display: flex; gap: 8px; flex-wrap: wrap; }
    button, select, input {
      border-radius: 8px;
      border: 1px solid var(--border);
      padding: 9px 12px;
      font-size: 14px;
    }
    button { cursor: pointer; font-weight: 600; background: var(--primary); color: #fff; border: none; }
    button:hover { background: var(--primary-dark); }
    button.secondary { background: #334155; color: #fff; }
    button.success { background: var(--accent); color: #fff; }
    button.outline { background: #fff; color: var(--text); border: 1px solid var(--border); }
    .container { max-width: 980px; margin: 16px auto; padding: 0 14px; }
    .radius-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      padding: 10px 12px;
      border-radius: 10px;
      margin-bottom: 12px;
      font-size: 13px;
      font-weight: 600;
      color: #1e40af;
    }
    .filters {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 10px;
      margin-bottom: 14px;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 12px;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.05);
    }
    .card-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; }
    .badge {
      font-size: 11px;
      font-weight: 700;
      padding: 3px 8px;
      border-radius: 999px;
      background: #dcfce7;
      color: #166534;
    }
    .badge.busy { background: #fef3c7; color: #92400e; }
    .meta { font-size: 13px; color: var(--muted); margin: 8px 0; line-height: 1.45; }
    .fee-box {
      background: #f8fafc;
      border: 1px dashed #cbd5e1;
      border-radius: 8px;
      padding: 8px 10px;
      font-size: 13px;
      margin-bottom: 10px;
    }
    .action-row { display: flex; gap: 8px; flex-wrap: wrap; }
    .modal-bg {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.65);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
      z-index: 50;
    }
    .modal-bg.open { display: flex; }
    .modal {
      background: #fff;
      width: 100%;
      max-width: 460px;
      border-radius: 14px;
      padding: 18px;
      max-height: 90vh;
      overflow-y: auto;
    }
    .modal h2 { font-size: 18px; margin-bottom: 10px; }
    .field { margin-bottom: 10px; }
    .field label { display: block; font-size: 12px; font-weight: 600; margin-bottom: 4px; color: var(--muted); }
    .field input, .field select, .field textarea { width: 100%; }
    .admin-panel {
      background: #fff;
      border: 2px solid var(--primary);
      border-radius: 12px;
      padding: 14px;
      margin-bottom: 16px;
      display: none;
    }
    .admin-panel.open { display: block; }
    .status-msg { font-size: 12px; color: var(--accent); margin-top: 6px; font-weight: 600; }
  </style>
</head>
<body>
  <div class="ticker">
    BOOST HYDERABAD • Emergency Staff (10 KM) • Super Bazaar &amp; Restaurants: ₹350 | Local Shops, Hospitals &amp; Veg Shops: ₹200 • SR GHEE &amp; శ్రీలక్ష్మి ట్రేడర్స్
  </div>

  <header>
    <div>
      <h1>BOOST HYDERABAD — Emergency Staff</h1>
      <p id="ownerSessionText">Shop Owner Login: Guest (No Staff Login Required)</p>
    </div>
    <div class="header-actions">
      <button class="secondary" onclick="openOwnerModal()">Owner Login</button>
      <button class="outline" onclick="toggleAdminPanel()">Admin Panel</button>
    </div>
  </header>

  <div class="container">
    <div class="radius-bar">
      <span>Zone: Hyderabad (Max Radius: 10 KM)</span>
      <span id="syncStatus">Storage: localStorage</span>
    </div>

    <section id="adminPanel" class="admin-panel">
      <h2>Admin Staff Manager</h2>
      <div class="filters">
        <input id="admName" placeholder="Staff Name" />
        <input id="admRole" placeholder="Role (e.g. Billing / Helper / Cook)" />
        <select id="admTier">
          <option value="tier350">Super Bazaar / Restaurant (₹350)</option>
          <option value="tier200">Local / Hospital / Veg Shop (₹200)</option>
        </select>
        <input id="admDist" type="number" step="0.5" min="0.5" max="10" placeholder="Distance KM (≤10)" />
        <input id="admPhone" placeholder="Phone (e.g. 9876543210)" />
        <input id="admBio" placeholder="Short Bio Data" />
      </div>
      <div class="action-row">
        <button class="success" onclick="addStaff()">+ Add Staff</button>
        <button class="outline" onclick="resetDemoData()">Reset Demo</button>
      </div>
      <p id="adminMsg" class="status-msg"></p>
    </section>

    <div class="filters">
      <input id="searchInput" placeholder="Search role or name..." oninput="renderStaff()" />
      <select id="tierFilter" onchange="renderStaff()">
        <option value="all">All Shop Categories (₹350 / ₹200)</option>
        <option value="tier350">Super Bazaar &amp; Restaurants (₹350)</option>
        <option value="tier200">Local, Hospitals &amp; Veg Shops (₹200)</option>
      </select>
      <select id="availFilter" onchange="renderStaff()">
        <option value="all">All Availability</option>
        <option value="available">Available Now</option>
        <option value="booked">Booked</option>
      </select>
    </div>

    <div id="staffGrid" class="grid"></div>
  </div>

  <!-- Owner Login Modal -->
  <div id="ownerModal" class="modal-bg">
    <div class="modal">
      <h2>Shop Owner Login</h2>
      <div class="field">
        <label>Shop / Business Name</label>
        <input id="ownerShopName" placeholder="e.g. Sri Lakshmi Super Bazaar" />
      </div>
      <div class="field">
        <label>Shop Category (Booking Fee)</label>
        <select id="ownerTier">
          <option value="tier350">Super Bazaar / Restaurant / 5-Star (₹350)</option>
          <option value="tier200">Local Shop / Hospital / Veg Shop (₹200)</option>
        </select>
      </div>
      <div class="field">
        <label>Owner Mobile</label>
        <input id="ownerPhone" placeholder="10-digit number" />
      </div>
      <div class="action-row">
        <button class="success" onclick="saveOwnerLogin()">Save &amp; Continue</button>
        <button class="outline" onclick="closeModal('ownerModal')">Cancel</button>
      </div>
    </div>
  </div>

  <!-- Booking & Unlock Modal -->
  <div id="bookModal" class="modal-bg">
    <div class="modal">
      <h2 id="bookTitle">Book Staff</h2>
      <p id="bookBio" class="meta"></p>
      <div class="field">
        <label>Negotiated Pay (₹ / shift)</label>
        <input id="negPay" type="number" placeholder="e.g. 700" />
      </div>
      <div class="field">
        <label>Working Hours</label>
        <input id="negHours" placeholder="e.g. 6 PM - 11 PM" />
      </div>
      <div class="fee-box" id="bookFeeSummary"></div>
      <div class="action-row">
        <button class="success" onclick="confirmPaymentUnlock()">Pay &amp; Unlock Contact</button>
        <button class="outline" onclick="closeModal('bookModal')">Close</button>
      </div>
      <p id="unlockResult" class="status-msg"></p>
    </div>
  </div>

  <script>
    // Optional Firebase Realtime Database config (leave empty to use localStorage)
    const FIREBASE_DB_URL = ""; // e.g. "https://your-project-default-rtdb.firebaseio.com"

    const DEFAULT_STAFF = [
      { id: "s1", name: "Ramesh K.", role: "Billing & Counter", tier: "tier350", dist: 2.4, phone: "9848011122", bio: "4 yrs supermarket billing experience, fast POS handling.", status: "available" },
      { id: "s2", name: "Suresh M.", role: "Kitchen Helper", tier: "tier350", dist: 4.1, phone: "9848022233", bio: "Restaurant prep & hygiene trained, night shift ready.", status: "available" },
      { id: "s3", name: "Kavitha R.", role: "Ward / Reception Support", tier: "tier200", dist: 3.0, phone: "9848033344", bio: "Clinic/hospital desk & patient guidance experience.", status: "available" },
      { id: "s4", name: "Venkatesh P.", role: "Veg & Kirana Loader", tier: "tier200", dist: 6.5, phone: "9848044455", bio: "Early morning market sorting & packing.", status: "available" }
    ];

    let staffList = JSON.parse(localStorage.getItem("bh_staff_v1") || "null") || DEFAULT_STAFF;
    let unlockedIds = JSON.parse(localStorage.getItem("bh_unlocked_v1") || "[]");
    let ownerSession = JSON.parse(localStorage.getItem("bh_owner_v1") || "null");
    let activeBookingId = null;

    function maskPhone(phone) {
      const clean = String(phone || "").replace(/\D/g, "");
      if (clean.length < 4) return "XXXXXX";
      return clean.slice(0, 2) + "XXXXXX" + clean.slice(-2);
    }

    function feeForTier(tier) {
      return tier === "tier350" ? 350 : 200;
    }

    function saveLocal() {
      localStorage.setItem("bh_staff_v1", JSON.stringify(staffList));
      localStorage.setItem("bh_unlocked_v1", JSON.stringify(unlockedIds));
    }

    async function syncFirebase() {
      if (!FIREBASE_DB_URL) return;
      try {
        await fetch(`${FIREBASE_DB_URL}/emergency_staff.json`, {
          method: "PUT",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(staffList)
        });
        document.getElementById("syncStatus").textContent = "Storage: Firebase Synced";
      } catch (_) {
        document.getElementById("syncStatus").textContent = "Storage: localStorage (offline)";
      }
    }

    function updateOwnerHeader() {
      const el = document.getElementById("ownerSessionText");
      if (ownerSession && ownerSession.shop) {
        const fee = feeForTier(ownerSession.tier);
        el.textContent = `Shop Owner: ${ownerSession.shop} • Fee Tier: ₹${fee}`;
      } else {
        el.textContent = "Shop Owner Login: Guest (No Staff Login Required)";
      }
    }

    function openOwnerModal() {
      if (ownerSession) {
        document.getElementById("ownerShopName").value = ownerSession.shop || "";
        document.getElementById("ownerTier").value = ownerSession.tier || "tier350";
        document.getElementById("ownerPhone").value = ownerSession.phone || "";
      }
      document.getElementById("ownerModal").classList.add("open");
    }

    function saveOwnerLogin() {
      const shop = document.getElementById("ownerShopName").value.trim();
      const tier = document.getElementById("ownerTier").value;
      const phone = document.getElementById("ownerPhone").value.trim();
      if (!shop) return alert("Please enter Shop Name.");
      ownerSession = { shop, tier, phone };
      localStorage.setItem("bh_owner_v1", JSON.stringify(ownerSession));
      updateOwnerHeader();
      closeModal("ownerModal");
      renderStaff();
    }

    function toggleAdminPanel() {
      document.getElementById("adminPanel").classList.toggle("open");
    }

    function addStaff() {
      const name = document.getElementById("admName").value.trim();
      const role = document.getElementById("admRole").value.trim();
      const tier = document.getElementById("admTier").value;
      const dist = parseFloat(document.getElementById("admDist").value);
      const phone = document.getElementById("admPhone").value.trim();
      const bio = document.getElementById("admBio").value.trim();

      if (!name || !role || isNaN(dist) || dist <= 0 || dist > 10 || !phone) {
        document.getElementById("adminMsg").textContent = "Fill all fields (Distance must be 0.5–10 KM).";
        return;
      }

      staffList.unshift({
        id: "s_" + Date.now(),
        name, role, tier, dist, phone,
        bio: bio || "Verified Boost Hyderabad reserve staff.",
        status: "available"
      });
      saveLocal();
      syncFirebase();
      renderStaff();
      document.getElementById("adminMsg").textContent = "Staff added!";
    }

    function resetDemoData() {
      staffList = [...DEFAULT_STAFF];
      unlockedIds = [];
      saveLocal();
      renderStaff();
    }

    function openBookModal(id) {
      const s = staffList.find(x => x.id === id);
      if (!s) return;
      activeBookingId = id;
      const fee = ownerSession ? feeForTier(ownerSession.tier) : feeForTier(s.tier);
      document.getElementById("bookTitle").textContent = `Book ${s.name} (${s.role})`;
      document.getElementById("bookBio").textContent = `${s.bio} • ${s.dist} KM away`;
      document.getElementById("bookFeeSummary").textContent = `Booking Unlock Fee: ₹${fee} (Direct pay & hours negotiation after unlock)`;
      document.getElementById("unlockResult").textContent = "";
      document.getElementById("bookModal").classList.add("open");
    }

    function confirmPaymentUnlock() {
      const s = staffList.find(x => x.id === activeBookingId);
      if (!s) return;
      const pay = document.getElementById("negPay").value.trim();
      const hours = document.getElementById("negHours").value.trim();
      if (!unlockedIds.includes(s.id)) unlockedIds.push(s.id);
      s.status = "booked";
      saveLocal();
      syncFirebase();
      renderStaff();

      const msg = encodeURIComponent(`Hi ${s.name}, booking from Boost Hyderabad. Pay: ₹${pay || "Negotiable"}, Hours: ${hours || "Flexible"}.`);
      document.getElementById("unlockResult").innerHTML =
        `Unlocked! Phone: <b>${s.phone}</b> — <a href="tel:${s.phone}">Call</a> | <a target="_blank" href="https://wa.me/91${s.phone.replace(/\D/g, "")}?text=${msg}">WhatsApp</a>`;
    }

    function closeModal(id) {
      document.getElementById(id).classList.remove("open");
    }

    function renderStaff() {
      const q = document.getElementById("searchInput").value.trim().toLowerCase();
      const tierF = document.getElementById("tierFilter").value;
      const availF = document.getElementById("availFilter").value;
      const grid = document.getElementById("staffGrid");

      const filtered = staffList.filter(s => {
        if (s.dist > 10) return false;
        if (tierF !== "all" && s.tier !== tierF) return false;
        if (availF !== "all" && s.status !== availF) return false;
        if (q && !(`${s.name} ${s.role} ${s.bio}`.toLowerCase().includes(q))) return false;
        return true;
      });

      grid.innerHTML = filtered.map(s => {
        const unlocked = unlockedIds.includes(s.id);
        const fee = feeForTier(s.tier);
        const phoneDisplay = unlocked ? s.phone : maskPhone(s.phone);
        const waLink = unlocked
          ? `<a class="outline" style="padding:8px 10px;border-radius:8px;text-decoration:none;font-size:13px;" target="_blank" href="https://wa.me/91${s.phone.replace(/\D/g, "")}">WhatsApp</a>`
          : "";
        return `
          <div class="card">
            <div class="card-top">
              <div>
                <strong>${s.name}</strong>
                <div class="meta" style="margin:2px 0 0;">${s.role}</div>
              </div>
              <span class="badge ${s.status === "booked" ? "busy" : ""}">${s.status.toUpperCase()}</span>
            </div>
            <div class="meta">${s.bio}<br/>Distance: <b>${s.dist} KM</b> • Contact: <b>${phoneDisplay}</b></div>
            <div class="fee-box">Unlock Fee: <b>₹${fee}</b> (${s.tier === "tier350" ? "Super Bazaar / Restaurant" : "Local / Hospital / Veg"})</div>
            <div class="action-row">
              <button onclick="openBookModal('${s.id}')">${unlocked ? "View Details" : "Select & Unlock"}</button>
              ${waLink}
            </div>
          </div>
        `;
      }).join("") || `<div class="card">No staff found within 10 KM.</div>`;
    }

    updateOwnerHeader();
    renderStaff();
  </script>
</body>
</html>
