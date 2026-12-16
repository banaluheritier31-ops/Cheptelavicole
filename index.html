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
      opacity: 0.9;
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
        <select id="loginProfile">
          <option value="acc-admin">Héritier (Admin) — Admin</option>
          <option value="acc-assoc1">Associé Principal — Associé</option>
        </select>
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
        <button class="btn-secondary btn-sm" onclick="switchTab('dashboard')">Rapport dettes</button>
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
                <th>Catégorie</th>
                <th>Quantité</th>
                <th>Prix Unit.</th>
                <th>Valeur Totale</th>
                <th>Statut</th>
                <th class="no-print">Actions</th>
              </tr>
            </thead>
            <tbody id="stockTableBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- 3. RÉSERVATIONS DE COMMANDE & VENTES (MOBILE MONEY / FACTURE) -->
    <section id="panel-orders" class="panel">
      <div class="card">
        <div class="card-header">
          <h2 id="orderFormTitle">Nouvelle Réservation de Commande / Vente</h2>
          <button id="btnCancelOrderEdit" class="btn-secondary btn-sm" style="display:none;" onclick="resetOrderForm()">Annuler modification</button>
        </div>
        <form id="orderForm" onsubmit="saveOrder(event)">
          <input type="hidden" id="orderEditId" />
          <div class="form-grid">
            <div class="field">
              <label for="orderType">Type d'opération</label>
              <select id="orderType" onchange="toggleOrderDueDate()">
                <option value="Réservation">Réservation de commande</option>
                <option value="Vente">Vente directe</option>
              </select>
            </div>
            <div class="field">
              <label for="orderClient">Client</label>
              <select id="orderClient" required></select>
            </div>
            <div class="field">
              <label for="orderItem">Article du stock</label>
              <select id="orderItem" required onchange="syncOrderPriceFromStock()"></select>
            </div>
            <div class="field">
              <label for="orderQty">Quantité</label>
              <input type="number" step="0.01" min="0.01" id="orderQty" value="1" required oninput="calcOrderPreview()" />
            </div>
            <div class="field">
              <label for="orderUnitUsd">Prix unitaire (USD)</label>
              <input type="number" step="0.01" min="0" id="orderUnitUsd" required oninput="calcOrderPreview()" />
            </div>
            <div class="field">
              <label for="orderPaidUsd">Montant payé maintenant (USD)</label>
              <input type="number" step="0.01" min="0" id="orderPaidUsd" value="0" required oninput="calcOrderPreview()" />
            </div>
            <div class="field">
              <label for="orderPaymentMethod">Mode de paiement</label>
              <select id="orderPaymentMethod">
                <option value="Airtel Money">Mobile Money — Airtel Money</option>
                <option value="M-Pesa">Mobile Money — M-Pesa</option>
                <option value="Orange Money">Mobile Money — Orange Money</option>
                <option value="Cash USD">Espèces USD</option>
                <option value="Cash FC">Espèces FC</option>
              </select>
            </div>
            <div class="field">
              <label for="orderMobileRef">Référence Mobile Money / Reçu</label>
              <input type="text" id="orderMobileRef" placeholder="Ex. AM-984321" />
            </div>
            <div class="field" id="orderDueWrap">
              <label for="orderDueDate">Échéance dette (si solde restant)</label>
              <input type="date" id="orderDueDate" />
            </div>
          </div>

          <div id="orderCalcBox" style="margin-top:12px;padding:10px 12px;background:var(--surface-alt);border-radius:8px;font-size:0.88rem;"></div>

          <div class="actions">
            <button type="submit" class="btn-primary">Enregistrer la commande / vente</button>
          </div>
        </form>
      </div>

      <div class="card">
        <div class="card-header">
          <h3>Suivi des Réservations & Ventes</h3>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Réf / Date</th>
                <th>Type</th>
                <th>Client</th>
                <th>Article & Qté</th>
                <th>Total</th>
                <th>Payé / Dette</th>
                <th>Paiement</th>
                <th>Statut</th>
                <th class="no-print">Actions</th>
              </tr>
            </thead>
            <tbody id="ordersTableBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- 4. CLIENTS, DETTES & ALERTES D'ÉCHÉANCE -->
    <section id="panel-clients" class="panel">
      <div class="card">
        <div class="card-header">
          <h2 id="clientFormTitle">Enregistrer / Modifier un Client & Dette</h2>
          <button id="btnCancelClientEdit" class="btn-secondary btn-sm" style="display:none;" onclick="resetClientForm()">Annuler modification</button>
        </div>
        <form id="clientForm" onsubmit="saveClient(event)">
          <input type="hidden" id="clientEditId" />
          <div class="form-grid">
            <div class="field">
              <label for="clientName">Nom complet / Entreprise</label>
              <input type="text" id="clientName" required />
            </div>
            <div class="field">
              <label for="clientPhone">Téléphone / Mobile Money</label>
              <input type="text" id="clientPhone" placeholder="+243..." />
            </div>
            <div class="field">
              <label for="clientZone">Quartier / Adresse</label>
              <input type="text" id="clientZone" placeholder="Ex. Himbi, Goma" />
            </div>
            <div class="field">
              <label for="clientDebtUsd">Dette active (USD)</label>
              <input type="number" step="0.01" min="0" id="clientDebtUsd" value="0" required />
            </div>
            <div class="field">
              <label for="clientDueDate">Date d'échéance de la dette</label>
              <input type="date" id="clientDueDate" />
            </div>
            <div class="field">
              <label for="clientNote">Note / Motif</label>
              <input type="text" id="clientNote" placeholder="Ex. Livraison poulets / tranche" />
            </div>
          </div>
          <div class="actions">
            <button type="submit" class="btn-primary">Enregistrer le client</button>
          </div>
        </form>
      </div>

      <div class="card">
        <div class="card-header">
          <h3>Répertoire Clients & Suivi des Dettes</h3>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Client</th>
                <th>Contact & Zone</th>
                <th>Dette (USD & FC)</th>
                <th>Échéance</th>
                <th>Alerte</th>
                <th class="no-print">Actions</th>
              </tr>
            </thead>
            <tbody id="clientsTableBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- 5. CONTRIBUTION DES ASSOCIÉS (FC, %, USD) -->
    <section id="panel-partners" class="panel">
      <div class="card">
        <div class="card-header">
          <h2 id="partnerFormTitle">Ajouter / Modifier un Associé & sa Contribution</h2>
          <button id="btnCancelPartnerEdit" class="btn-secondary btn-sm" style="display:none;" onclick="resetPartnerForm()">Annuler modification</button>
        </div>
        <form id="partnerForm" onsubmit="savePartner(event)">
          <input type="hidden" id="partnerEditId" />
          <div class="form-grid">
            <div class="field">
              <label for="partnerName">Nom de l'associé</label>
              <input type="text" id="partnerName" required />
            </div>
            <div class="field">
              <label for="partnerRole">Rôle dans le projet</label>
              <input type="text" id="partnerRole" placeholder="Ex. Co-fondateur, Logistique..." />
            </div>
            <div class="field">
              <label for="partnerContribUsd">Contribution / Apport (USD)</label>
              <input type="number" step="0.01" min="0" id="partnerContribUsd" required />
            </div>
            <div class="field">
              <label for="partnerMobile">Numéro Mobile Money</label>
              <input type="text" id="partnerMobile" placeholder="Ex. Airtel / M-Pesa" />
            </div>
            <div class="field">
              <label for="partnerPhotoFile">Photo de l'associé (depuis l'appareil)</label>
              <input type="file" id="partnerPhotoFile" accept="image/*" onchange="handlePartnerPhotoChange(event)" />
              <input type="hidden" id="partnerPhotoData" />
              <div id="partnerPhotoPreviewWrap" style="display:none;margin-top:6px;align-items:center;gap:8px;">
                <img id="partnerPhotoPreview" src="" alt="Aperçu" style="width:44px;height:44px;border-radius:50%;object-fit:cover;border:1px solid var(--border);" />
                <button type="button" class="btn-secondary btn-sm" onclick="clearPartnerPhoto()">Retirer photo</button>
              </div>
            </div>
          </div>
          <div class="actions">
            <button type="submit" class="btn-primary">Enregistrer l'associé</button>
          </div>
        </form>
      </div>

      <div class="card">
        <div class="card-header">
          <h3>Répartition des Contributions (USD, FC & %)</h3>
          <span id="partnerTotalsSummary" class="badge badge-success"></span>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Photo</th>
                <th>Associé</th>
                <th>Rôle</th>
                <th>Apport (USD)</th>
                <th>Apport (FC)</th>
                <th>Part (%)</th>
                <th>Mobile Money</th>
                <th class="no-print">Actions</th>
              </tr>
            </thead>
            <tbody id="partnersTableBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- 6. FACTURE & IMPRESSION -->
    <section id="panel-invoice" class="panel">
      <div class="card no-print">
        <div class="card-header">
          <h2>Générateur de Facture / Reçu</h2>
          <div class="actions" style="margin:0;">
            <select id="invoiceOrderSelect" onchange="renderInvoice()" style="max-width:340px;"></select>
            <button class="btn-primary" onclick="window.print()">Imprimer la facture</button>
          </div>
        </div>
      </div>
      <div id="invoiceContainer" class="invoice-box"></div>
    </section>

    <!-- 7. PROFIL, ADMIN, PARAMÈTRES & JOURNAL D'AUDIT -->
    <section id="panel-admin" class="panel">
      <div class="form-grid" style="grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));">
        <div class="card">
          <div class="card-header">
            <h3>Modifier Mon Profil</h3>
          </div>
          <form onsubmit="updateMyProfile(event)">
            <div class="field" style="margin-bottom:10px;">
              <label for="myProfileName">Nom affiché</label>
              <input type="text" id="myProfileName" required />
            </div>
            <div class="field" style="margin-bottom:10px;">
              <label for="myProfilePhone">Téléphone / Mobile Money</label>
              <input type="text" id="myProfilePhone" />
            </div>
            <div class="field" style="margin-bottom:10px;">
              <label for="myProfilePin">Nouveau code PIN (laisser vide pour garder l'actuel)</label>
              <input type="password" id="myProfilePin" placeholder="Nouveau PIN" />
            </div>
            <button type="submit" class="btn-primary">Mettre à jour mon profil</button>
          </form>
        </div>

        <div class="card">
          <div class="card-header">
            <h3>Paramètres Admin & Taux de Change</h3>
          </div>
          <form onsubmit="saveAdminSettings(event)">
            <div class="field" style="margin-bottom:10px;">
              <label for="cfgBusinessName">Nom de l'entreprise / projet</label>
              <input type="text" id="cfgBusinessName" required />
            </div>
            <div class="field" style="margin-bottom:10px;">
              <label for="cfgUsdToFc">Taux de change (1 USD en FC)</label>
              <input type="number" step="1" min="1" id="cfgUsdToFc" required />
            </div>
            <div class="field" style="margin-bottom:10px;">
              <label for="cfgLowStockAlert">Seuil global stock bas</label>
              <input type="number" step="1" min="0" id="cfgLowStockAlert" required />
            </div>
            <button type="submit" class="btn-accent">Enregistrer les paramètres</button>
          </form>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3>Gestion des Comptes (Admin & Associés)</h3>
        </div>
        <form id="accountForm" onsubmit="saveAccount(event)" style="margin-bottom:14px;">
          <input type="hidden" id="accEditId" />
          <div class="form-grid">
            <div class="field">
              <label for="accName">Nom du membre</label>
              <input type="text" id="accName" required />
            </div>
            <div class="field">
              <label for="accRole">Rôle</label>
              <select id="accRole">
                <option value="admin">Administrateur (Admin)</option>
                <option value="associe">Associé / Suivi</option>
              </select>
            </div>
            <div class="field">
              <label for="accPin">Code PIN</label>
              <input type="text" id="accPin" required />
            </div>
          </div>
          <div class="actions">
            <button type="submit" class="btn-primary btn-sm">Enregistrer le compte</button>
            <button type="button" class="btn-secondary btn-sm" onclick="resetAccountForm()">Vider</button>
          </div>
        </form>

        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Nom</th>
                <th>Rôle</th>
                <th>Code PIN</th>
                <th class="no-print">Actions</th>
              </tr>
            </thead>
            <tbody id="accountsTableBody"></tbody>
          </table>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3>Sauvegarde Supabase & Piste de Modification (Audit)</h3>
          <div class="actions" style="margin:0;">
            <button class="btn-secondary btn-sm" onclick="pushToSupabase(true)">Synchroniser vers Supabase</button>
            <button class="btn-secondary btn-sm" onclick="pullFromSupabase(true)">Charger depuis Supabase</button>
          </div>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Date / Heure</th>
                <th>Utilisateur</th>
                <th>Action</th>
              </tr>
            </thead>
            <tbody id="auditTableBody"></tbody>
          </table>
        </div>
      </div>
    </section>
  </main>

  <div id="toast" class="toast"></div>

  <script>
    const SUPABASE_URL = "https://ejzwolqxyiykehhitlhx.supabase.co";
    const SUPABASE_ANON_KEY = "sb_publishable_Fsm4PihgAb5lbKu0Csm7rQ_4pw2C7fw";
    const TABLE_NAME = "cheptel_sync";
    const ROW_ID = "cheptel_main";
    const LOCAL_STORAGE_KEY = "cheptel_avicole_state_v2";

    let supabaseClient = null;
    try {
      if (window.supabase && SUPABASE_URL.includes("supabase.co") && SUPABASE_ANON_KEY && !SUPABASE_ANON_KEY.endsWith("placeholder")) {
        supabaseClient = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
      }
    } catch (e) {
      console.warn("Supabase init fallback:", e);
    }

    const DEFAULT_STATE = {
      settings: {
        businessName: "Cheptel-Aventure",
        usdToFc: 2800,
        lowStockAlert: 10
      },
      accounts: [
        { id: "acc-admin", name: "Héritier (Admin)", role: "admin", pin: "1234", phone: "" },
        { id: "acc-assoc1", name: "Associé Principal", role: "associe", pin: "2026", phone: "" }
      ],
      partners: [
        { id: "p-1", name: "Héritier Banalu", role: "Co-fondateur & Contrôle", contribUsd: 500, mobile: "Airtel Money" },
        { id: "p-2", name: "Don Mushizi", role: "Conseiller & IT", contribUsd: 300, mobile: "M-Pesa" },
        { id: "p-3", name: "Olivier Kanane", role: "Associé Opérations", contribUsd: 200, mobile: "Airtel Money" }
      ],
      stock: [
        { id: "st-1", name: "Poulets de chair (prêts)", category: "Volaille", qty: 85, minQty: 15, unitUsd: 6.5 },
        { id: "st-2", name: "Œufs à couver / table (plateau)", category: "Œufs / Incubation", qty: 24, minQty: 10, unitUsd: 4.0 },
        { id: "st-3", name: "Aliment finition (sac 30 kg)", category: "Alimentation", qty: 12, minQty: 5, unitUsd: 22.0 }
      ],
      clients: [
        { id: "cl-1", name: "Établissement Ben / Cantine", phone: "+243 990 000 001", zone: "Goma Centre", debtUsd: 130, dueDate: "2026-12-05", note: "Livraison 20 poulets" },
        { id: "cl-2", name: "Boutique Quartier Himbi", phone: "+243 990 000 002", zone: "Himbi", debtUsd: 44, dueDate: "2026-12-20", note: "2 sacs aliment" }
      ],
      orders: [
        {
          id: "ord-1001",
          date: "2026-12-10",
          type: "Réservation",
          clientId: "cl-1",
          itemId: "st-1",
          qty: 20,
          unitUsd: 6.5,
          totalUsd: 130,
          paidUsd: 0,
          debtUsd: 130,
          dueDate: "2026-12-05",
          paymentMethod: "Airtel Money",
          mobileRef: "RES-2026-01",
          status: "Réservé (Dette)"
        }
      ],
      audit: [
        { ts: new Date().toISOString(), user: "Système", action: "Initialisation du module de gestion Cheptel Avicole" }
      ]
    };

    function sanitizeState(parsed) {
      const base = JSON.parse(JSON.stringify(DEFAULT_STATE));
      if (!parsed || typeof parsed !== "object") return base;

      const mergedSettings = {
        ...base.settings,
        ...(parsed.settings && typeof parsed.settings === "object" ? parsed.settings : {})
      };

      const accounts = Array.isArray(parsed.accounts) && parsed.accounts.length > 0
        ? parsed.accounts.filter(a => a && a.id && a.name && a.pin)
        : base.accounts;

      return {
        settings: mergedSettings,
        accounts: accounts.length > 0 ? accounts : base.accounts,
        partners: Array.isArray(parsed.partners) ? parsed.partners : base.partners,
        stock: Array.isArray(parsed.stock) ? parsed.stock : base.stock,
        clients: Array.isArray(parsed.clients) ? parsed.clients : base.clients,
        orders: Array.isArray(parsed.orders) ? parsed.orders : base.orders,
        audit: Array.isArray(parsed.audit) ? parsed.audit : base.audit
      };
    }

    let state = loadLocalState();
    let currentUser = null;

    function loadLocalState() {
      try {
        const raw = localStorage.getItem(LOCAL_STORAGE_KEY);
        if (raw) {
          return sanitizeState(JSON.parse(raw));
        }
      } catch (e) {
        console.warn("Local storage error:", e);
      }
      return JSON.parse(JSON.stringify(DEFAULT_STATE));
    }

    function saveLocalState() {
      try {
        localStorage.setItem(LOCAL_STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        console.warn("Save local error:", e);
      }
    }

    async function persistState(auditMessage = null, syncRemote = true) {
      if (auditMessage) {
        state.audit.unshift({
          ts: new Date().toLocaleString("fr-FR"),
          user: currentUser ? `${currentUser.name} (${currentUser.role})` : "Système",
          action: auditMessage
        });
        if (state.audit.length > 150) state.audit.length = 150;
      }
      saveLocalState();
      renderAll();
      if (syncRemote && supabaseClient) {
        await pushToSupabase(false);
      }
    }

    async function pushToSupabase(showMessage = true) {
      const badge = document.getElementById("syncStatus");
      if (!supabaseClient) {
        badge.textContent = "Sync : Local actif";
        if (showMessage) showToast("Sauvegardé en local.");
        return;
      }
      badge.textContent = "Sync : Envoi...";
      try {
        const { error } = await supabaseClient
          .from(TABLE_NAME)
          .upsert({ id: ROW_ID, payload: state, updated_at: new Date().toISOString() }, { onConflict: "id" });
        if (error) throw error;
        badge.textContent = "Sync : Supabase OK";
        if (showMessage) showToast("Données synchronisées sur Supabase.");
      } catch (err) {
        badge.textContent = "Sync : Mode local";
        if (showMessage) showToast("Sauvegarde locale OK.");
      }
    }

    async function pullFromSupabase(showMessage = true) {
      const badge = document.getElementById("syncStatus");
      if (!supabaseClient) {
        if (showMessage) showToast("Mode local actif.");
        return;
      }
      badge.textContent = "Sync : Chargement...";
      try {
        const { data, error } = await supabaseClient
          .from(TABLE_NAME)
          .select("payload")
          .eq("id", ROW_ID)
          .maybeSingle();
        if (error) throw error;
        if (data && data.payload) {
          state = sanitizeState(data.payload);
          saveLocalState();
          renderAll();
          badge.textContent = "Sync : Supabase OK";
          if (showMessage) showToast("Données chargées depuis Supabase.");
        } else {
          badge.textContent = "Sync : Prêt";
          if (showMessage) showToast("État local actif.");
        }
      } catch (err) {
        badge.textContent = "Sync : Mode local";
        if (showMessage) showToast("Données locales affichées.");
      }
    }

    function populateLoginProfiles() {
      const sel = document.getElementById("loginProfile");
      const list = Array.isArray(state.accounts) && state.accounts.length > 0
        ? state.accounts
        : DEFAULT_STATE.accounts;
      sel.innerHTML = list
        .map(a => `<option value="${escapeHtml(a.id)}">${escapeHtml(a.name)} — ${a.role === "admin" ? "Admin" : "Associé"}</option>`)
        .join("");
    }

    function loginUser() {
      const id = document.getElementById("loginProfile").value;
      const pin = document.getElementById("loginPin").value.trim();
      const found = state.accounts.find(a => a.id === id && a.pin === pin);
      if (!found) {
        showToast("Code PIN incorrect pour ce profil.");
        return;
      }
      currentUser = found;
      document.getElementById("loginPin").value = "";
      document.getElementById("authView").style.display = "none";
      document.getElementById("appView").style.display = "block";
      document.getElementById("btnLogout").style.display = "inline-flex";
      document.getElementById("activeUserBadge").textContent = `${found.name} • ${found.role === "admin" ? "ADMIN" : "ASSOCIÉ"}`;
      persistState(`Connexion au système (${found.role})`, false);
      pullFromSupabase(false);
    }

    function logoutUser() {
      if (currentUser) {
        state.audit.unshift({
          ts: new Date().toLocaleString("fr-FR"),
          user: `${currentUser.name} (${currentUser.role})`,
          action: "Déconnexion de la session"
        });
        saveLocalState();
      }
      currentUser = null;
      document.getElementById("appView").style.display = "none";
      document.getElementById("authView").style.display = "block";
      document.getElementById("btnLogout").style.display = "none";
      document.getElementById("activeUserBadge").textContent = "Non connecté";
      populateLoginProfiles();
    }

    function isAdmin() {
      return currentUser && currentUser.role === "admin";
    }

    function requireAdmin(actionLabel = "cette action") {
      if (!isAdmin()) {
        showToast(`Accès réservé à l'Administrateur pour ${actionLabel}.`);
        return false;
      }
      return true;
    }

    function switchTab(tabName) {
      document.querySelectorAll(".tab-btn").forEach(btn => {
        btn.classList.toggle("active", btn.dataset.tab === tabName);
      });
      document.querySelectorAll(".panel").forEach(panel => {
        panel.classList.toggle("active", panel.id === `panel-${tabName}`);
      });
      if (tabName === "invoice") renderInvoice();
    }

    function fmtUsd(val) {
      const num = Number(val || 0);
      return `${num.toLocaleString("fr-FR", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} $`;
    }

    function fmtFc(usdVal) {
      const rate = Number(state.settings.usdToFc || 2800);
      const fc = Number(usdVal || 0) * rate;
      return `${Math.round(fc).toLocaleString("fr-FR")} FC`;
    }

    function fmtBoth(usdVal) {
      return `${fmtUsd(usdVal)} <span style="color:var(--muted);font-size:0.82rem;">(${fmtFc(usdVal)})</span>`;
    }

    function isOverdue(dateStr, debtUsd) {
      if (!dateStr || Number(debtUsd || 0) <= 0) return false;
      const today = new Date().toISOString().slice(0, 10);
      return dateStr < today;
    }

    function escapeHtml(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.add("show");
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => t.classList.remove("show"), 3200);
    }

    function saveStockItem(e) {
      e.preventDefault();
      const editId = document.getElementById("stockEditId").value;
      const item = {
        id: editId || "st-" + Date.now(),
        name: document.getElementById("stockName").value.trim(),
        category: document.getElementById("stockCategory").value,
        qty: Number(document.getElementById("stockQty").value || 0),
        minQty: Number(document.getElementById("stockMin").value || 0),
        unitUsd: Number(document.getElementById("stockPriceUsd").value || 0)
      };

      if (editId) {
        const idx = state.stock.findIndex(s => s.id === editId);
        if (idx !== -1) state.stock[idx] = item;
        resetStockForm();
        persistState(`Modification article stock : ${item.name} (${item.qty})`);
      } else {
        state.stock.push(item);
        resetStockForm();
        persistState(`Ajout article stock : ${item.name} (${item.qty})`);
      }
      showToast("Article de stock enregistré.");
    }

    function editStockItem(id) {
      const s = state.stock.find(x => x.id === id);
      if (!s) return;
      document.getElementById("stockEditId").value = s.id;
      document.getElementById("stockName").value = s.name;
      document.getElementById("stockCategory").value = s.category;
      document.getElementById("stockQty").value = s.qty;
      document.getElementById("stockMin").value = s.minQty;
      document.getElementById("stockPriceUsd").value = s.unitUsd;
      document.getElementById("stockFormTitle").textContent = `Modifier l'article : ${s.name}`;
      document.getElementById("btnCancelStockEdit").style.display = "inline-flex";
      switchTab("stock");
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function deleteStockItem(id) {
      if (!requireAdmin("supprimer un article du stock")) return;
      const s = state.stock.find(x => x.id === id);
      state.stock = state.stock.filter(x => x.id !== id);
      persistState(`Suppression article stock : ${s ? s.name : id}`);
      showToast("Article supprimé.");
    }

    function resetStockForm() {
      document.getElementById("stockEditId").value = "";
      document.getElementById("stockForm").reset();
      document.getElementById("stockMin").value = state.settings.lowStockAlert || 10;
      document.getElementById("stockFormTitle").textContent = "Ajouter un article au stock";
      document.getElementById("btnCancelStockEdit").style.display = "none";
    }

    function renderStock() {
      const tbody = document.getElementById("stockTableBody");
      if (!state.stock.length) {
        tbody.innerHTML = `<tr><td colspan="7" style="text-align:center;color:var(--muted);">Aucun article en stock.</td></tr>`;
        return;
      }
      tbody.innerHTML = state.stock.map(s => {
        const totalUsd = Number(s.qty || 0) * Number(s.unitUsd || 0);
        const isLow = Number(s.qty || 0) <= Number(s.minQty || 0);
        return `
          <tr class="${isLow ? "row-debt" : ""}">
            <td><strong>${escapeHtml(s.name)}</strong></td>
            <td>${escapeHtml(s.category)}</td>
            <td>${Number(s.qty || 0)}</td>
            <td>${fmtBoth(s.unitUsd)}</td>
            <td>${fmtBoth(totalUsd)}</td>
            <td>${isLow ? `<span class="badge badge-warning">Stock bas (min ${s.minQty})</span>` : `<span class="badge badge-success">Disponible</span>`}</td>
            <td class="no-print">
              <button class="btn-secondary btn-sm" onclick="editStockItem('${s.id}')">Modifier</button>
              <button class="btn-danger btn-sm" onclick="deleteStockItem('${s.id}')">Suppr.</button>
            </td>
          </tr>
        `;
      }).join("");
    }

    function populateOrderSelectors() {
      const clientSel = document.getElementById("orderClient");
      const itemSel = document.getElementById("orderItem");
      const prevClient = clientSel.value;
      const prevItem = itemSel.value;

      clientSel.innerHTML = state.clients.length
        ? state.clients.map(c => `<option value="${c.id}">${escapeHtml(c.name)} (${escapeHtml(c.zone || "Goma")})</option>`).join("")
        : `<option value="">-- Ajoutez un client d'abord --</option>`;

      itemSel.innerHTML = state.stock.length
        ? state.stock.map(s => `<option value="${s.id}" data-price="${s.unitUsd}">${escapeHtml(s.name)} (Stock: ${s.qty})</option>`).join("")
        : `<option value="">-- Ajoutez un article en stock --</option>`;

      if (prevClient && [...clientSel.options].some(o => o.value === prevClient)) clientSel.value = prevClient;
      if (prevItem && [...itemSel.options].some(o => o.value === prevItem)) itemSel.value = prevItem;
      syncOrderPriceFromStock();
    }

    function syncOrderPriceFromStock() {
      const itemSel = document.getElementById("orderItem");
      const opt = itemSel.options[itemSel.selectedIndex];
      if (opt && opt.dataset.price !== undefined && !document.getElementById("orderEditId").value) {
        document.getElementById("orderUnitUsd").value = opt.dataset.price;
      }
      calcOrderPreview();
    }

    function toggleOrderDueDate() {
      calcOrderPreview();
    }

    function calcOrderPreview() {
      const qty = Number(document.getElementById("orderQty").value || 0);
      const unit = Number(document.getElementById("orderUnitUsd").value || 0);
      const paid = Number(document.getElementById("orderPaidUsd").value || 0);
      const total = Math.max(0, qty * unit);
      const debt = Math.max(0, total - paid);
      document.getElementById("orderCalcBox").innerHTML = `
        <strong>Total commande :</strong> ${fmtBoth(total)} &nbsp;|&nbsp;
        <strong>Payé :</strong> ${fmtBoth(paid)} &nbsp;|&nbsp;
        <strong>Reste / Dette :</strong> <span style="color:${debt > 0 ? "var(--danger)" : "var(--success)"};font-weight:700;">${fmtBoth(debt)}</span>
      `;
    }

    function saveOrder(e) {
      e.preventDefault();
      const editId = document.getElementById("orderEditId").value;
      const type = document.getElementById("orderType").value;
      const clientId = document.getElementById("orderClient").value;
      const itemId = document.getElementById("orderItem").value;
      const qty = Number(document.getElementById("orderQty").value || 0);
      const unitUsd = Number(document.getElementById("orderUnitUsd").value || 0);
      const paidUsd = Number(document.getElementById("orderPaidUsd").value || 0);
      const paymentMethod = document.getElementById("orderPaymentMethod").value;
      const mobileRef = document.getElementById("orderMobileRef").value.trim();
      const dueDate = document.getElementById("orderDueDate").value;

      if (!clientId || !itemId) {
        showToast("Sélectionnez un client et un article.");
        return;
      }

      const totalUsd = qty * unitUsd;
      const debtUsd = Math.max(0, totalUsd - paidUsd);
      const stockItem = state.stock.find(s => s.id === itemId);

      if (!editId && stockItem) {
        stockItem.qty = Math.max(0, Number(stockItem.qty || 0) - qty);
      }

      const client = state.clients.find(c => c.id === clientId);
      if (client && debtUsd > 0 && !editId) {
        client.debtUsd = Number(client.debtUsd || 0) + debtUsd;
        if (dueDate && (!client.dueDate || dueDate < client.dueDate)) {
          client.dueDate = dueDate;
        }
      }

      const status = debtUsd > 0
        ? (type === "Réservation" ? "Réservé (Dette)" : "Partiel (Dette)")
        : (type === "Réservation" ? "Réservé (Payé)" : "Payé");

      const orderObj = {
        id: editId || ("CMD-" + String(Date.now()).slice(-5)),
        date: editId ? (state.orders.find(o => o.id === editId)?.date || new Date().toISOString().slice(0, 10)) : new Date().toISOString().slice(0, 10),
        type,
        clientId,
        itemId,
        qty,
        unitUsd,
        totalUsd,
        paidUsd,
        debtUsd,
        dueDate,
        paymentMethod,
        mobileRef,
        status
      };

      if (editId) {
        const idx = state.orders.findIndex(o => o.id === editId);
        if (idx !== -1) state.orders[idx] = orderObj;
        resetOrderForm();
        persistState(`Modification ${type.toLowerCase()} ${orderObj.id} (${fmtUsd(totalUsd)})`);
      } else {
        state.orders.unshift(orderObj);
        resetOrderForm();
        persistState(`${type} ${orderObj.id} enregistrée pour ${client ? client.name : "Client"} (${fmtUsd(totalUsd)})`);
      }

      populateInvoiceSelect(orderObj.id);
      showToast(`${type} enregistrée avec succès.`);
    }

    function editOrder(id) {
      const o = state.orders.find(x => x.id === id);
      if (!o) return;
      document.getElementById("orderEditId").value = o.id;
      document.getElementById("orderType").value = o.type;
      document.getElementById("orderClient").value = o.clientId;
      document.getElementById("orderItem").value = o.itemId;
      document.getElementById("orderQty").value = o.qty;
      document.getElementById("orderUnitUsd").value = o.unitUsd;
      document.getElementById("orderPaidUsd").value = o.paidUsd;
      document.getElementById("orderPaymentMethod").value = o.paymentMethod;
      document.getElementById("orderMobileRef").value = o.mobileRef || "";
      document.getElementById("orderDueDate").value = o.dueDate || "";
      document.getElementById("orderFormTitle").textContent = `Modifier la commande : ${o.id}`;
      document.getElementById("btnCancelOrderEdit").style.display = "inline-flex";
      calcOrderPreview();
      switchTab("orders");
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function convertReservationToSale(id) {
      const o = state.orders.find(x => x.id === id);
      if (!o) return;
      o.type = "Vente";
      o.status = o.debtUsd > 0 ? "Partiel (Dette)" : "Payé";
      persistState(`Réservation ${o.id} confirmée en Vente`);
      showToast("Réservation convertie en vente.");
    }

    function openInvoiceForOrder(id) {
      populateInvoiceSelect(id);
      switchTab("invoice");
    }

    function deleteOrder(id) {
      if (!requireAdmin("supprimer une commande")) return;
      state.orders = state.orders.filter(o => o.id !== id);
      persistState(`Suppression commande ${id}`);
      showToast("Commande supprimée.");
    }

    function resetOrderForm() {
      document.getElementById("orderEditId").value = "";
      document.getElementById("orderForm").reset();
      document.getElementById("orderQty").value = 1;
      document.getElementById("orderPaidUsd").value = 0;
      document.getElementById("orderFormTitle").textContent = "Nouvelle Réservation de Commande / Vente";
      document.getElementById("btnCancelOrderEdit").style.display = "none";
      syncOrderPriceFromStock();
    }

    function renderOrders() {
      const tbody = document.getElementById("ordersTableBody");
      if (!state.orders.length) {
        tbody.innerHTML = `<tr><td colspan="9" style="text-align:center;color:var(--muted);">Aucune réservation ou vente enregistrée.</td></tr>`;
        return;
      }
      tbody.innerHTML = state.orders.map(o => {
        const client = state.clients.find(c => c.id === o.clientId);
        const item = state.stock.find(s => s.id === o.itemId);
        const overdue = isOverdue(o.dueDate, o.debtUsd);
        return `
          <tr class="${overdue ? "row-overdue" : (o.debtUsd > 0 ? "row-debt" : "")}">
            <td><strong>${escapeHtml(o.id)}</strong><br><small>${escapeHtml(o.date)}</small></td>
            <td>${escapeHtml(o.type)}</td>
            <td>${escapeHtml(client ? client.name : "Client")}</td>
            <td>${escapeHtml(item ? item.name : "Article")} × ${o.qty}</td>
            <td>${fmtBoth(o.totalUsd)}</td>
            <td>
              Payé : ${fmtUsd(o.paidUsd)}<br>
              ${o.debtUsd > 0 ? `<strong style="color:var(--danger);">Dette : ${fmtUsd(o.debtUsd)}</strong>` : `<span style="color:var(--success);">Soldé</span>`}
            </td>
            <td>${escapeHtml(o.paymentMethod)}${o.mobileRef ? `<br><small>Réf: ${escapeHtml(o.mobileRef)}</small>` : ""}</td>
            <td>
              ${overdue ? `<span class="badge badge-danger">Échéance dépassée</span>` : `<span class="badge ${o.debtUsd > 0 ? "badge-warning" : "badge-success"}">${escapeHtml(o.status)}</span>`}
            </td>
            <td class="no-print">
              <button class="btn-secondary btn-sm" onclick="editOrder('${o.id}')">Modifier</button>
              <button class="btn-accent btn-sm" onclick="openInvoiceForOrder('${o.id}')">Facture</button>
              ${o.type === "Réservation" ? `<button class="btn-primary btn-sm" onclick="convertReservationToSale('${o.id}')">Valider Vente</button>` : ""}
              <button class="btn-danger btn-sm" onclick="deleteOrder('${o.id}')">Suppr.</button>
            </td>
          </tr>
        `;
      }).join("");
    }

    function saveClient(e) {
      e.preventDefault();
      const editId = document.getElementById("clientEditId").value;
      const clientObj = {
        id: editId || "cl-" + Date.now(),
        name: document.getElementById("clientName").value.trim(),
        phone: document.getElementById("clientPhone").value.trim(),
        zone: document.getElementById("clientZone").value.trim(),
        debtUsd: Number(document.getElementById("clientDebtUsd").value || 0),
        dueDate: document.getElementById("clientDueDate").value,
        note: document.getElementById("clientNote").value.trim()
      };

      if (editId) {
        const idx = state.clients.findIndex(c => c.id === editId);
        if (idx !== -1) state.clients[idx] = clientObj;
        resetClientForm();
        persistState(`Modification client : ${clientObj.name} (Dette: ${fmtUsd(clientObj.debtUsd)})`);
      } else {
        state.clients.push(clientObj);
        resetClientForm();
        persistState(`Nouveau client : ${clientObj.name} (Dette: ${fmtUsd(clientObj.debtUsd)})`);
      }
      showToast("Client enregistré.");
    }

    function editClient(id) {
      const c = state.clients.find(x => x.id === id);
      if (!c) return;
      document.getElementById("clientEditId").value = c.id;
      document.getElementById("clientName").value = c.name;
      document.getElementById("clientPhone").value = c.phone || "";
      document.getElementById("clientZone").value = c.zone || "";
      document.getElementById("clientDebtUsd").value = c.debtUsd || 0;
      document.getElementById("clientDueDate").value = c.dueDate || "";
      document.getElementById("clientNote").value = c.note || "";
      document.getElementById("clientFormTitle").textContent = `Modifier le client : ${c.name}`;
      document.getElementById("btnCancelClientEdit").style.display = "inline-flex";
      switchTab("clients");
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function settleClientDebt(id) {
      const c = state.clients.find(x => x.id === id);
      if (!c) return;
      const prevDebt = Number(c.debtUsd || 0);
      c.debtUsd = 0;
      c.dueDate = "";
      persistState(`Règlement total dette client ${c.name} (${fmtUsd(prevDebt)})`);
      showToast(`Dette de ${c.name} marquée comme soldée.`);
    }

    function deleteClient(id) {
      if (!requireAdmin("supprimer un client")) return;
      const c = state.clients.find(x => x.id === id);
      state.clients = state.clients.filter(x => x.id !== id);
      persistState(`Suppression client : ${c ? c.name : id}`);
      showToast("Client supprimé.");
    }

    function resetClientForm() {
      document.getElementById("clientEditId").value = "";
      document.getElementById("clientForm").reset();
      document.getElementById("clientDebtUsd").value = 0;
      document.getElementById("clientFormTitle").textContent = "Enregistrer / Modifier un Client & Dette";
      document.getElementById("btnCancelClientEdit").style.display = "none";
    }

    function renderClients() {
      const tbody = document.getElementById("clientsTableBody");
      if (!state.clients.length) {
        tbody.innerHTML = `<tr><td colspan="6" style="text-align:center;color:var(--muted);">Aucun client enregistré.</td></tr>`;
        return;
      }
      tbody.innerHTML = state.clients.map(c => {
        const debt = Number(c.debtUsd || 0);
        const overdue = isOverdue(c.dueDate, debt);
        let alertBadge = `<span class="badge badge-success">Aucune dette</span>`;
        if (overdue) {
          alertBadge = `<span class="badge badge-danger">ÉCHÉANCE DÉPASSÉE</span>`;
        } else if (debt > 0) {
          alertBadge = `<span class="badge badge-warning">Dette en cours</span>`;
        }
        return `
          <tr class="${overdue ? "row-overdue" : (debt > 0 ? "row-debt" : "")}">
            <td><strong>${escapeHtml(c.name)}</strong>${c.note ? `<br><small style="color:var(--muted);">${escapeHtml(c.note)}</small>` : ""}</td>
            <td>${escapeHtml(c.phone || "-")}<br><small>${escapeHtml(c.zone || "-")}</small></td>
            <td>${debt > 0 ? `<strong style="color:var(--danger);">${fmtBoth(debt)}</strong>` : fmtBoth(0)}</td>
            <td>${c.dueDate ? escapeHtml(c.dueDate) : "-"}</td>
            <td>${alertBadge}</td>
            <td class="no-print">
              <button class="btn-secondary btn-sm" onclick="editClient('${c.id}')">Modifier</button>
              ${debt > 0 ? `<button class="btn-primary btn-sm" onclick="settleClientDebt('${c.id}')">Solder dette</button>` : ""}
              <button class="btn-danger btn-sm" onclick="deleteClient('${c.id}')">Suppr.</button>
            </td>
          </tr>
        `;
      }).join("");
    }

    function handlePartnerPhotoChange(event) {
      const file = event.target.files && event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        const img = new Image();
        img.onload = function() {
          const maxSize = 240;
          let w = img.width;
          let h = img.height;
          if (w > h && w > maxSize) {
            h = Math.round((h * maxSize) / w);
            w = maxSize;
          } else if (h >= w && h > maxSize) {
            w = Math.round((w * maxSize) / h);
            h = maxSize;
          }
          const canvas = document.createElement("canvas");
          canvas.width = w;
          canvas.height = h;
          const ctx = canvas.getContext("2d");
          ctx.drawImage(img, 0, 0, w, h);
          const dataUrl = canvas.toDataURL("image/jpeg", 0.78);
          document.getElementById("partnerPhotoData").value = dataUrl;
          setPartnerPhotoPreview(dataUrl);
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function setPartnerPhotoPreview(dataUrl) {
      const wrap = document.getElementById("partnerPhotoPreviewWrap");
      const preview = document.getElementById("partnerPhotoPreview");
      if (dataUrl) {
        preview.src = dataUrl;
        wrap.style.display = "flex";
      } else {
        preview.src = "";
        wrap.style.display = "none";
      }
    }

    function clearPartnerPhoto() {
      document.getElementById("partnerPhotoFile").value = "";
      document.getElementById("partnerPhotoData").value = "";
      setPartnerPhotoPreview("");
    }

    function getPartnerInitials(name) {
      const parts = String(name || "?").trim().split(/\s+/);
      return ((parts[0] && parts[0][0]) || "") + ((parts[1] && parts[1][0]) || "");
    }

    function savePartner(e) {
      e.preventDefault();
      const editId = document.getElementById("partnerEditId").value;
      const existing = editId ? state.partners.find(p => p.id === editId) : null;
      const photoVal = document.getElementById("partnerPhotoData").value;
      const partnerObj = {
        id: editId || "p-" + Date.now(),
        name: document.getElementById("partnerName").value.trim(),
        role: document.getElementById("partnerRole").value.trim() || "Associé",
        contribUsd: Number(document.getElementById("partnerContribUsd").value || 0),
        mobile: document.getElementById("partnerMobile").value.trim(),
        photo: photoVal || (existing ? existing.photo || "" : "")
      };

      if (editId) {
        const idx = state.partners.findIndex(p => p.id === editId);
        if (idx !== -1) state.partners[idx] = partnerObj;
        resetPartnerForm();
        persistState(`Modification contribution associé ${partnerObj.name} (${fmtUsd(partnerObj.contribUsd)})`);
      } else {
        state.partners.push(partnerObj);
        resetPartnerForm();
        persistState(`Ajout associé ${partnerObj.name} (${fmtUsd(partnerObj.contribUsd)})`);
      }
      showToast("Contribution associée enregistrée.");
    }

    function editPartner(id) {
      const p = state.partners.find(x => x.id === id);
      if (!p) return;
      document.getElementById("partnerEditId").value = p.id;
      document.getElementById("partnerName").value = p.name;
      document.getElementById("partnerRole").value = p.role;
      document.getElementById("partnerContribUsd").value = p.contribUsd;
      document.getElementById("partnerMobile").value = p.mobile || "";
      document.getElementById("partnerPhotoData").value = p.photo || "";
      setPartnerPhotoPreview(p.photo || "");
      document.getElementById("partnerFormTitle").textContent = `Modifier l'associé : ${p.name}`;
      document.getElementById("btnCancelPartnerEdit").style.display = "inline-flex";
      switchTab("partners");
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function deletePartner(id) {
      if (!requireAdmin("supprimer un associé")) return;
      const p = state.partners.find(x => x.id === id);
      state.partners = state.partners.filter(x => x.id !== id);
      persistState(`Suppression associé ${p ? p.name : id}`);
      showToast("Associé supprimé.");
    }

    function resetPartnerForm() {
      document.getElementById("partnerEditId").value = "";
      document.getElementById("partnerForm").reset();
      clearPartnerPhoto();
      document.getElementById("partnerFormTitle").textContent = "Ajouter / Modifier un Associé & sa Contribution";
      document.getElementById("btnCancelPartnerEdit").style.display = "none";
    }

    function renderPartners() {
      const tbody = document.getElementById("partnersTableBody");
      const totalUsd = state.partners.reduce((acc, p) => acc + Number(p.contribUsd || 0), 0);
      document.getElementById("partnerTotalsSummary").textContent = `Total : ${fmtUsd(totalUsd)} • ${fmtFc(totalUsd)} (100%)`;

      if (!state.partners.length) {
        tbody.innerHTML = `<tr><td colspan="8" style="text-align:center;color:var(--muted);">Aucun associé enregistré.</td></tr>`;
        return;
      }

      tbody.innerHTML = state.partners.map(p => {
        const cUsd = Number(p.contribUsd || 0);
        const pct = totalUsd > 0 ? ((cUsd / totalUsd) * 100) : 0;
        const avatarHtml = p.photo
          ? `<img src="${p.photo}" alt="${escapeHtml(p.name)}" style="width:40px;height:40px;border-radius:50%;object-fit:cover;border:1px solid var(--border);" />`
          : `<span style="display:inline-flex;width:40px;height:40px;border-radius:50%;align-items:center;justify-content:center;background:var(--primary-soft);color:var(--primary);font-weight:700;font-size:0.85rem;">${escapeHtml(getPartnerInitials(p.name).toUpperCase())}</span>`;
        return `
          <tr>
            <td>${avatarHtml}</td>
            <td><strong>${escapeHtml(p.name)}</strong></td>
            <td>${escapeHtml(p.role)}</td>
            <td><strong>${fmtUsd(cUsd)}</strong></td>
            <td>${fmtFc(cUsd)}</td>
            <td><strong>${pct.toFixed(1)} %</strong></td>
            <td>${escapeHtml(p.mobile || "-")}</td>
            <td class="no-print">
              <button class="btn-secondary btn-sm" onclick="editPartner('${p.id}')">Modifier</button>
              <button class="btn-danger btn-sm" onclick="deletePartner('${p.id}')">Suppr.</button>
            </td>
          </tr>
        `;
      }).join("");
    }

    function populateInvoiceSelect(selectedId = null) {
      const sel = document.getElementById("invoiceOrderSelect");
      if (!state.orders.length) {
        sel.innerHTML = `<option value="">Aucune commande disponible</option>`;
        return;
      }
      sel.innerHTML = state.orders
        .map(o => {
          const cl = state.clients.find(c => c.id === o.clientId);
          return `<option value="${o.id}">${escapeHtml(o.id)} — ${escapeHtml(cl ? cl.name : "Client")} (${fmtUsd(o.totalUsd)})</option>`;
        })
        .join("");
      if (selectedId && [...sel.options].some(opt => opt.value === selectedId)) {
        sel.value = selectedId;
      }
    }

    function renderInvoice() {
      const box = document.getElementById("invoiceContainer");
      const orderId = document.getElementById("invoiceOrderSelect").value;
      const o = state.orders.find(x => x.id === orderId) || state.orders[0];

      if (!o) {
        box.innerHTML = `<p style="color:var(--muted);">Aucune facture à afficher. Créez d'abord une commande ou une vente.</p>`;
        return;
      }

      const client = state.clients.find(c => c.id === o.clientId) || { name: "Client", phone: "-", zone: "-" };
      const item = state.stock.find(s => s.id === o.itemId) || { name: "Article" };

      box.innerHTML = `
        <div class="invoice-head">
          <div>
            <h2 style="margin:0;color:var(--primary);">${escapeHtml(state.settings.businessName)}</h2>
            <small style="color:var(--muted);">Document : Facture / Reçu (${escapeHtml(o.type)})</small>
          </div>
          <div style="text-align:right;">
            <strong>N° : ${escapeHtml(o.id)}</strong><br>
            <span>Date : ${escapeHtml(o.date)}</span><br>
            <span>Taux : 1 $ = ${Number(state.settings.usdToFc || 2800).toLocaleString("fr-FR")} FC</span>
          </div>
        </div>
        <div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;margin-bottom:14px;">
          <div>
            <strong>Client :</strong> ${escapeHtml(client.name)}<br>
            <strong>Téléphone :</strong> ${escapeHtml(client.phone || "-")}<br>
            <strong>Adresse :</strong> ${escapeHtml(client.zone || "-")}
          </div>
          <div>
            <strong>Paiement :</strong> ${escapeHtml(o.paymentMethod)}<br>
            <strong>Réf. Mobile Money :</strong> ${escapeHtml(o.mobileRef || "-")}<br>
            <strong>Statut :</strong> ${escapeHtml(o.status)}
          </div>
        </div>
        <table>
          <thead>
            <tr>
              <th>Désignation</th>
              <th>Quantité</th>
              <th>Prix Unitaire</th>
              <th>Montant Total</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>${escapeHtml(item.name)}</td>
              <td>${o.qty}</td>
              <td>${fmtBoth(o.unitUsd)}</td>
              <td><strong>${fmtBoth(o.totalUsd)}</strong></td>
            </tr>
          </tbody>
        </table>
        <div style="margin-top:14px;text-align:right;line-height:1.7;">
          <div><strong>Montant payé :</strong> ${fmtBoth(o.paidUsd)}</div>
          <div style="color:${o.debtUsd > 0 ? "var(--danger)" : "var(--success)"};font-size:1.05rem;">
            <strong>Reste à payer / Dette :</strong> ${fmtBoth(o.debtUsd)}
            ${o.dueDate ? ` (Échéance : ${escapeHtml(o.dueDate)})` : ""}
          </div>
        </div>
      `;
    }

    function updateMyProfile(e) {
      e.preventDefault();
      if (!currentUser) return;
      const name = document.getElementById("myProfileName").value.trim();
      const phone = document.getElementById("myProfilePhone").value.trim();
      const newPin = document.getElementById("myProfilePin").value.trim();

      const acc = state.accounts.find(a => a.id === currentUser.id);
      if (acc) {
        acc.name = name;
        acc.phone = phone;
        if (newPin) acc.pin = newPin;
        currentUser = acc;
      }
      document.getElementById("myProfilePin").value = "";
      document.getElementById("activeUserBadge").textContent = `${currentUser.name} • ${currentUser.role === "admin" ? "ADMIN" : "ASSOCIÉ"}`;
      persistState("Mise à jour du profil utilisateur");
      showToast("Profil mis à jour.");
    }

    function saveAdminSettings(e) {
      e.preventDefault();
      if (!requireAdmin("modifier les paramètres généraux")) return;
      state.settings.businessName = document.getElementById("cfgBusinessName").value.trim() || "Cheptel-Aventure";
      state.settings.usdToFc = Math.max(1, Number(document.getElementById("cfgUsdToFc").value || 2800));
      state.settings.lowStockAlert = Math.max(0, Number(document.getElementById("cfgLowStockAlert").value || 10));
      persistState(`Mise à jour paramètres (Taux: 1$ = ${state.settings.usdToFc} FC)`);
      showToast("Paramètres enregistrés.");
    }

    function saveAccount(e) {
      e.preventDefault();
      if (!requireAdmin("gérer les comptes utilisateurs")) return;
      const editId = document.getElementById("accEditId").value;
      const accObj = {
        id: editId || "acc-" + Date.now(),
        name: document.getElementById("accName").value.trim(),
        role: document.getElementById("accRole").value,
        pin: document.getElementById("accPin").value.trim(),
        phone: ""
      };
      if (editId) {
        const idx = state.accounts.findIndex(a => a.id === editId);
        if (idx !== -1) state.accounts[idx] = { ...state.accounts[idx], ...accObj };
        persistState(`Modification compte ${accObj.name}`);
      } else {
        state.accounts.push(accObj);
        persistState(`Création compte ${accObj.name} (${accObj.role})`);
      }
      resetAccountForm();
      showToast("Compte enregistré.");
    }

    function editAccount(id) {
      if (!requireAdmin("modifier un compte")) return;
      const a = state.accounts.find(x => x.id === id);
      if (!a) return;
      document.getElementById("accEditId").value = a.id;
      document.getElementById("accName").value = a.name;
      document.getElementById("accRole").value = a.role;
      document.getElementById("accPin").value = a.pin;
    }

    function deleteAccount(id) {
      if (!requireAdmin("supprimer un compte")) return;
      if (state.accounts.length <= 1) {
        showToast("Impossible de supprimer le dernier compte.");
        return;
      }
      state.accounts = state.accounts.filter(a => a.id !== id);
      persistState(`Suppression compte ${id}`);
      showToast("Compte supprimé.");
    }

    function resetAccountForm() {
      document.getElementById("accEditId").value = "";
      document.getElementById("accountForm").reset();
    }

    function renderAdminPanel() {
      document.getElementById("appTitle").textContent = `${state.settings.businessName.toUpperCase()} — GESTION & SUIVI`;
      document.getElementById("appSubtitle").textContent = `Taux : 1 USD = ${Number(state.settings.usdToFc || 2800).toLocaleString("fr-FR")} FC • Synchronisation Supabase & Locale`;

      if (currentUser) {
        document.getElementById("myProfileName").value = currentUser.name || "";
        document.getElementById("myProfilePhone").value = currentUser.phone || "";
      }

      document.getElementById("cfgBusinessName").value = state.settings.businessName || "Cheptel-Aventure";
      document.getElementById("cfgUsdToFc").value = state.settings.usdToFc || 2800;
      document.getElementById("cfgLowStockAlert").value = state.settings.lowStockAlert ?? 10;

      const accBody = document.getElementById("accountsTableBody");
      accBody.innerHTML = state.accounts.map(a => `
        <tr>
          <td><strong>${escapeHtml(a.name)}</strong></td>
          <td>${a.role === "admin" ? `<span class="badge badge-success">Admin</span>` : `<span class="badge badge-warning">Associé</span>`}</td>
          <td>${isAdmin() ? escapeHtml(a.pin) : "••••"}</td>
          <td class="no-print">
            <button class="btn-secondary btn-sm" onclick="editAccount('${a.id}')">Modifier</button>
            <button class="btn-danger btn-sm" onclick="deleteAccount('${a.id}')">Suppr.</button>
          </td>
        </tr>
      `).join("");

      const auditBody = document.getElementById("auditTableBody");
      auditBody.innerHTML = state.audit.slice(0, 40).map(ev => `
        <tr>
          <td>${escapeHtml(ev.ts)}</td>
          <td>${escapeHtml(ev.user)}</td>
          <td>${escapeHtml(ev.action)}</td>
        </tr>
      `).join("");
    }

    function renderDashboardAndAlerts() {
      const totalStockUsd = state.stock.reduce((sum, s) => sum + Number(s.qty || 0) * Number(s.unitUsd || 0), 0);
      const totalOrdersUsd = state.orders.reduce((sum, o) => sum + Number(o.totalUsd || 0), 0);
      const totalPaidUsd = state.orders.reduce((sum, o) => sum + Number(o.paidUsd || 0), 0);
      const mobileMoneyUsd = state.orders
        .filter(o => (o.paymentMethod || "").includes("Money"))
        .reduce((sum, o) => sum + Number(o.paidUsd || 0), 0);

      const debtClients = state.clients.filter(c => Number(c.debtUsd || 0) > 0);
      const overdueClients = debtClients.filter(c => isOverdue(c.dueDate, c.debtUsd));
      const totalDebtUsd = debtClients.reduce((sum, c) => sum + Number(c.debtUsd || 0), 0);
      const totalContribUsd = state.partners.reduce((sum, p) => sum + Number(p.contribUsd || 0), 0);

      const banner = document.getElementById("debtAlertBanner");
      const bannerText = document.getElementById("debtAlertText");
      banner.classList.remove("show", "debt", "overdue");

      if (overdueClients.length > 0) {
        const names = overdueClients.map(c => `${c.name} (${fmtUsd(c.debtUsd)}, éch. ${c.dueDate})`).join(" ; ");
        banner.classList.add("show", "overdue");
        bannerText.innerHTML = `<strong>ALERTE ÉCHÉANCE DÉPASSÉE :</strong> ${overdueClients.length} client(s) ont dépassé la date d'échéance — ${escapeHtml(names)}`;
      } else if (totalDebtUsd > 0) {
        banner.classList.add("show", "debt");
        bannerText.innerHTML = `<strong>SIGNALEMENT DETTE ACTIVE :</strong> Total des dettes clients en cours : <strong>${fmtBoth(totalDebtUsd)}</strong> (${debtClients.length} client(s)).`;
      }

      document.getElementById("kpiGrid").innerHTML = `
        <div class="kpi-card">
          <div class="label">Chiffre d'affaires / Commandes</div>
          <div class="value">${fmtUsd(totalOrdersUsd)}</div>
          <div class="sub">${fmtFc(totalOrdersUsd)} • Encaissé : ${fmtUsd(totalPaidUsd)}</div>
        </div>
        <div class="kpi-card">
          <div class="label">Paiements Mobile Money</div>
          <div class="value">${fmtUsd(mobileMoneyUsd)}</div>
          <div class="sub">${fmtFc(mobileMoneyUsd)}</div>
        </div>
        <div class="kpi-card">
          <div class="label">Dettes Clients</div>
          <div class="value" style="color:${totalDebtUsd > 0 ? "var(--danger)" : "var(--success)"}">${fmtUsd(totalDebtUsd)}</div>
          <div class="sub">${fmtFc(totalDebtUsd)} • ${overdueClients.length} en retard</div>
        </div>
        <div class="kpi-card">
          <div class="label">Valeur du Stock</div>
          <div class="value">${fmtUsd(totalStockUsd)}</div>
          <div class="sub">${fmtFc(totalStockUsd)} • ${state.stock.length} article(s)</div>
        </div>
        <div class="kpi-card">
          <div class="label">Apports Associés</div>
          <div class="value">${fmtUsd(totalContribUsd)}</div>
          <div class="sub">${fmtFc(totalContribUsd)} • ${state.partners.length} associé(s)</div>
        </div>
      `;

      const partnerLines = state.partners.map(p => {
        const pct = totalContribUsd > 0 ? ((Number(p.contribUsd || 0) / totalContribUsd) * 100).toFixed(1) : "0.0";
        return `<li><strong>${escapeHtml(p.name)}</strong> : ${fmtUsd(p.contribUsd)} / ${fmtFc(p.contribUsd)} (<strong>${pct}%</strong>)</li>`;
      }).join("");

      const debtLines = debtClients.length
        ? debtClients.map(c => {
          const over = isOverdue(c.dueDate, c.debtUsd);
          return `<li>${over ? `<strong style="color:var(--danger);">[RETARD]</strong> ` : ""}<strong>${escapeHtml(c.name)}</strong> : ${fmtBoth(c.debtUsd)} — Échéance : ${escapeHtml(c.dueDate || "Non définie")}</li>`;
        }).join("")
        : `<li>Aucune dette client enregistrée.</li>`;

      document.getElementById("autoReportContent").innerHTML = `
        <p><strong>Rapport généré le :</strong> ${new Date().toLocaleString("fr-FR")} — <strong>Entreprise :</strong> ${escapeHtml(state.settings.businessName)}</p>
        <div class="form-grid" style="grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));">
          <div>
            <h4>1. Synthèse Financière & Mobile Money</h4>
            <ul>
              <li>Volume total commandes/ventes : <strong>${fmtBoth(totalOrdersUsd)}</strong></li>
              <li>Total encaissé : <strong>${fmtBoth(totalPaidUsd)}</strong></li>
              <li>Dont Mobile Money : <strong>${fmtBoth(mobileMoneyUsd)}</strong></li>
              <li>Valeur actuelle du stock : <strong>${fmtBoth(totalStockUsd)}</strong></li>
            </ul>
          </div>
          <div>
            <h4>2. Situation des Dettes & Échéances</h4>
            <ul>${debtLines}</ul>
          </div>
          <div>
            <h4>3. Répartition Associés (USD / FC / %)</h4>
            <ul>${partnerLines || "<li>Aucun associé enregistré.</li>"}</ul>
          </div>
        </div>
      `;
    }

    function renderAll() {
      populateLoginProfiles();
      renderDashboardAndAlerts();
      renderStock();
      populateOrderSelectors();
      renderOrders();
      renderClients();
      renderPartners();
      populateInvoiceSelect();
      renderInvoice();
      renderAdminPanel();
    }

    renderAll();
  </script>
</body>
</html>
