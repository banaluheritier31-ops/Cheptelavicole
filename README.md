<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cheptel Avicole — Gestion & Suivi Intégré</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    :root {
      --bg: #f4f6f8;
      --surface: #ffffff;
      --surface-alt: #f9fafb;
      --text: #111827;
      --muted: #6b7280;
      --border: #d1d5db;
      --primary: #0f5132;
      --primary-hover: #0a3622;
      --primary-soft: #e8f5ee;
      --accent: #1d4ed8;
      --danger: #b91c1c;
      --danger-soft: #fef2f2;
      --warning: #b45309;
      --warning-soft: #fffbeb;
      --success: #15803d;
      --success-soft: #f0fdf4;
      --radius: 10px;
      --shadow: 0 2px 8px rgba(17, 24, 39, 0.06);
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.45;
    }

    .topbar {
      background: var(--primary);
      color: #fff;
      padding: 14px 18px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      position: sticky;
      top: 0;
      z-index: 30;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.12);
    }

    .brand h1 {
      margin: 0;
      font-size: 1.15rem;
      font-weight: 700;
      letter-spacing: 0.2px;
    }

    .brand small {
      display: block;
      opacity: 0.88;
      font-size: 0.8rem;
    }

    .session-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
      background: rgba(255, 255, 255, 0.16);
      color: #fff;
    }

    .badge-danger {
      background: var(--danger-soft);
      color: var(--danger);
      border: 1px solid #fecaca;
    }

    .badge-warning {
      background: var(--warning-soft);
      color: var(--warning);
      border: 1px solid #fde68a;
    }

    .badge-success {
      background: var(--success-soft);
      color: var(--success);
      border: 1px solid #bbf7d0;
    }

    .container {
      max-width: 1240px;
      margin: 0 auto;
      padding: 16px;
    }

    .alert-banner {
      border-radius: var(--radius);
      padding: 12px 16px;
      margin-bottom: 14px;
      display: none;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      border: 1px solid transparent;
    }

    .alert-banner.show {
      display: flex;
    }

    .alert-banner.debt {
      background: var(--warning-soft);
      border-color: #f59e0b;
      color: #78350f;
    }

    .alert-banner.overdue {
      background: var(--danger-soft);
      border-color: #ef4444;
      color: #7f1d1d;
    }

    .tabs {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 6px;
      margin-bottom: 16px;
      border-bottom: 1px solid var(--border);
    }

    .tab-btn {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      padding: 9px 14px;
      border-radius: 8px 8px 0 0;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
    }

    .tab-btn.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .panel {
      display: none;
    }

    .panel.active {
      display: block;
    }

    .grid-kpis {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(195px, 1fr));
      gap: 12px;
      margin-bottom: 16px;
    }

    .kpi-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px;
      box-shadow: var(--shadow);
    }

    .kpi-card .label {
      font-size: 0.78rem;
      color: var(--muted);
      text-transform: uppercase;
      font-weight: 600;
    }

    .kpi-card .value {
      font-size: 1.35rem;
      font-weight: 700;
      margin: 4px 0;
    }

    .kpi-card .sub {
      font-size: 0.8rem;
      color: var(--muted);
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      margin-bottom: 16px;
      box-shadow: var(--shadow);
    }

    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 12px;
      padding-bottom: 10px;
      border-bottom: 1px solid #e5e7eb;
    }

    .card-header h2, .card-header h3 {
      margin: 0;
      font-size: 1.05rem;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 12px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .field label {
      font-size: 0.82rem;
      font-weight: 600;
      color: #374151;
    }

    input, select, textarea {
      width: 100%;
      padding: 9px 10px;
      border: 1px solid var(--border);
      border-radius: 7px;
      font-size: 0.92rem;
      background: #fff;
      color: var(--text);
    }

    input:focus, select:focus, textarea:focus {
      outline: 2px solid rgba(15, 81, 50, 0.25);
      border-color: var(--primary);
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 12px;
    }

    button {
      border: none;
      border-radius: 7px;
      padding: 9px 13px;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--primary-hover);
    }

    .btn-secondary {
      background: #e5e7eb;
      color: #111827;
    }

    .btn-accent {
      background: var(--accent);
      color: #fff;
    }

    .btn-danger {
      background: var(--danger);
      color: #fff;
    }

    .btn-sm {
      padding: 5px 9px;
      font-size: 0.78rem;
    }

    .table-wrap {
      width: 100%;
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.88rem;
    }

    th, td {
      padding: 9px 10px;
      border-bottom: 1px solid #e5e7eb;
      text-align: left;
      vertical-align: top;
    }

    th {
      background: var(--surface-alt);
      font-weight: 700;
      color: #374151;
    }

    .row-overdue {
      background: #fef2f2;
    }

    .row-debt {
      background: #fffbeb;
    }

    .invoice-box {
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      background: #fff;
    }

    .invoice-head {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
      border-bottom: 2px solid var(--primary);
      padding-bottom: 10px;
      margin-bottom: 14px;
    }

    .lock-screen {
      max-width: 440px;
      margin: 36px auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 22px;
      box-shadow: var(--shadow);
    }

    .toast {
      position: fixed;
      bottom: 18px;
      right: 18px;
      background: #111827;
      color: #fff;
      padding: 10px 15px;
      border-radius: 8px;
      font-size: 0.88rem;
      z-index: 60;
      opacity: 0;
      transform: translateY(10px);
      transition: all 0.2s ease;
      pointer-events: none;
    }

    .toast.show {
      opacity: 1;
      transform: translateY(0);
    }

    @media print {
      .topbar, .tabs, .alert-banner, .no-print, button {
        display: none !important;
      }
      body {
        background: #fff;
      }
      .card, .invoice-box {
        box-shadow: none;
        border: 1px solid #9ca3af;
      }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="brand">
      <h1 id="appTitle">CHEPTEL AVICOLE — GESTION & SUIVI</h1>
      <small id="appSubtitle">Taux : 1 USD = 2 800 FC • Synchronisation Supabase & Locale</small>
    </div>
    <div class="session-bar">
      <span id="syncStatus" class="badge">Sync : Prêt</span>
      <span id="activeUserBadge" class="badge">Non connecté</span>
      <button id="btnPrintTop" class="btn-secondary btn-sm" onclick="window.print()">Imprimer</button>
      <button id="btnLogout" class="btn-danger btn-sm" style="display:none;" onclick="logoutUser()">Déconnexion</button>
    </div>
  </header>

  <div id="authView" class="container">
    <div class="lock-screen">
      <h2 style="margin-top:0;">Connexion Sécurisée</h2>
      <p style="color:var(--muted);font-size:0.9rem;">
        Choisissez votre profil (Administrateur ou Associé) et saisissez votre code PIN pour accéder au suivi.
      </p>
      <div class="field" style="margin-bottom:12px;">
        <label for="loginProfile">Profil</label>
        <select id="loginProfile"></select>
      </div>
      <div class="field" style="margin-bottom:14px;">
        <label for="loginPin">Code PIN</label>
        <input type="password" id="loginPin" placeholder="Ex. 1234" />
      </div>
      <button class="btn-primary" style="width:100%;justify-content:center;" onclick="loginUser()">Se connecter</button>
      <p style="font-size:0.78rem;color:var(--muted);margin-top:12px;">
        PIN Admin par défaut : <strong>1234</strong> • PIN Associé par défaut : <strong>2026</strong> (modifiable dans Profil & Admin).
      </p>
    </div>
  </div>

  <main id="appView" class="container" style="display:none;">
    <div id="debtAlertBanner" class="alert-banner">
      <div id="debtAlertText"></div>
      <div style="display:flex;gap:8px;">
        <button class="btn-danger btn-sm" onclick="switchTab('clients')">Voir les dettes</button>
        <button class="btn-secondary btn-sm" onclick="switchTab('reports')">Rapport dettes</button>
      </div>
    </div>

    <nav class="tabs" role="tablist">
      <button class="tab-btn active" data-tab="dashboard" onclick="switchTab('dashboard')">Tableau & Rapport</button>
      <button class="tab-btn" data-tab="stock" onclick="switchTab('stock')">Gestion Stock</button>
      <button class="tab-btn" data-tab="orders" onclick="switchTab('orders')">Réservations & Ventes</button>
      <button class="tab-btn" data-tab="clients" onclick="switchTab('clients')">Clients & Dettes</button>
      <button class="tab-btn" data-tab="partners" onclick="switchTab('partners')">Associés (FC / % / USD)</button>
      <button class="tab-btn" data-tab="invoice" onclick="switchTab('invoice')">Facture & Impression</button>
      <button class="tab-btn" data-tab="admin" onclick="switchTab('admin')">Profil, Admin & Audit</button>
    </nav>

    <!-- 1. TABLEAU DE BORD & RAPPORT AUTOMATIQUE -->
    <section id="panel-dashboard" class="panel active">
      <div class="grid-kpis" id="kpiGrid"></div>

      <div class="card">
        <div class="card-header">
          <h2>Rapport Automatique d'Activité</h2>
          <div class="actions" style="margin:0;">
            <button class="btn-accent btn-sm" onclick="renderAll()">Actualiser le rapport</button>
            <button class="btn-secondary btn-sm" onclick="window.print()">Imprimer le rapport</button>
          </div>
        </div>
        <div id="autoReportContent"></div>
      </div>
    </section>

    <!-- 2. GESTION DE STOCK -->
    <section id="panel-stock" class="panel">
      <div class="card">
        <div class="card-header">
          <h2 id="stockFormTitle">Ajouter un article au stock</h2>
          <button id="btnCancelStockEdit" class="btn-secondary btn-sm" style="display:none;" onclick="resetStockForm()">Annuler modification</button>
        </div>
        <form id="stockForm" onsubmit="saveStockItem(event)">
          <input type="hidden" id="stockEditId" />
          <div class="form-grid">
            <div class="field">
              <label for="stockName">Désignation (ex. Poulet de chair, Œufs, Aliment 30kg)</label>
              <input type="text" id="stockName" required />
            </div>
            <div class="field">
              <label for="stockCategory">Catégorie</label>
              <select id="stockCategory">
                <option value="Volaille">Volaille</option>
                <option value="Œufs / Incubation">Œufs / Incubation</option>
                <option value="Alimentation">Alimentation</option>
                <option value="Santé / Intrants">Santé / Intrants</option>
                <option value="Autre">Autre</option>
              </select>
            </div>
            <div class="field">
              <label for="stockQty">Quantité en stock</label>
              <input type="number" step="0.01" min="0" id="stockQty" required />
            </div>
            <div class="field">
              <label for="stockMin">Seuil d'alerte stock bas</label>
              <input type="number" step="0.01" min="0" id="stockMin" value="10" required />
            </div>
            <div class="field">
              <label for="stockPriceUsd">Prix unitaire (USD)</label>
              <input type="number" step="0.01" min="0" id="stockPriceUsd" required />
            </div>
          </div>
          <div class="actions">
            <button type="submit" class="btn-primary" id="btnSaveStock">Enregistrer l'article</button>
          </div>
        </form>
      </div>

      <div class="card">
        <div class="card-header">
          <h3>État du Stock (USD & FC)</h3>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Article</th>
