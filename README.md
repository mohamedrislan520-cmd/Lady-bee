<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>STYLE ONE COSMETICS &amp; FANCY - v1.8</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: "Segoe UI", Arial, Helvetica, sans-serif; }
    body { background: #ecf0f5; color: #1f2937; min-height: 100vh; font-size: 13px; }

    /* Login Screen */
    .login-wrap {
      min-height: 100vh;
      background: radial-gradient(circle at top, #2c240a, #0b0b0b 72%);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 18px;
    }
    .login-card {
      width: 100%;
      max-width: 420px;
      background: #141414;
      border: 1px solid #3f3310;
      border-radius: 14px;
      padding: 26px 22px;
      color: #fff;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
    }
    .brand-box { text-align: center; margin-bottom: 18px; }
    .logo-circle {
      width: 68px;
      height: 68px;
      border-radius: 50%;
      margin: 0 auto 10px;
      background: linear-gradient(135deg, #fde047, #ca8a04);
      color: #111;
      font-size: 30px;
      font-weight: 900;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .brand-name { color: #facc15; font-size: 18px; font-weight: 800; }
    .brand-tagline { color: #d1d5db; font-size: 10px; letter-spacing: 2px; margin-top: 4px; }
    .secure-label { color: #facc15; font-size: 11px; letter-spacing: 2px; font-weight: 700; margin-bottom: 6px; }
    .login-card h2 { font-size: 26px; margin-bottom: 6px; }
    .login-card p { color: #9ca3af; margin-bottom: 18px; }
    .form-group { margin-bottom: 14px; }
    .form-group label { display: block; margin-bottom: 6px; color: #e5e7eb; font-weight: 600; }
    .form-group input {
      width: 100%;
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid #374151;
      background: #202328;
      color: #fff;
      font-size: 14px;
    }
    .btn-signin {
      width: 100%;
      padding: 12px;
      border: none;
      border-radius: 8px;
      background: linear-gradient(90deg, #eab308, #facc15);
      color: #111;
      font-size: 15px;
      font-weight: 800;
      cursor: pointer;
    }

    /* App Shell */
    #appShell { display: none; min-height: 100vh; flex-direction: column; }
    .main-header {
      background: #2b7bba;
      color: #fff;
      height: 50px;
      padding: 0 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      z-index: 40;
    }
    .header-left { display: flex; align-items: center; gap: 8px; font-weight: 800; font-size: 13px; }
    .icon-btn {
      border: none;
      border-radius: 4px;
      color: #fff;
      padding: 5px 9px;
      cursor: pointer;
      font-weight: 700;
      font-size: 12px;
      background: rgba(0, 0, 0, 0.16);
    }
    .btn-quick-add { background: #16a34a; font-size: 14px; }
    .header-right { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }

    /* Dedicated POS / Quotation Bar */
    .pos-subbar {
      background: #256fa8;
      color: #fff;
      padding: 7px 14px;
      display: none;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
      border-top: 1px solid rgba(255,255,255,0.12);
    }
    .pos-subbar.active { display: flex; }
    .pos-subbar-links { display: flex; align-items: center; gap: 14px; font-weight: 600; font-size: 12px; }
    .pos-subbar-links span { cursor: pointer; }

    .workspace { display: flex; flex: 1; position: relative; }
    .sidebar {
      width: 220px;
      background: #222d32;
      color: #b8c7ce;
      flex-shrink: 0;
      min-height: calc(100vh - 50px);
    }
    .sidebar.hidden { display: none; }
    .admin-box {
      padding: 12px 14px;
      border-bottom: 1px solid #1a2226;
      display: flex;
      align-items: center;
      gap: 10px;
      color: #fff;
    }
    .admin-avatar {
      width: 34px;
      height: 34px;
      border-radius: 50%;
      background: #2b7bba;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
    }
    .menu-item {
      width: 100%;
      background: transparent;
      border: none;
      border-left: 3px solid transparent;
      color: #b8c7ce;
      padding: 11px 14px;
      text-align: left;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 13px;
    }
    .menu-item:hover, .menu-item.active {
      background: #1a2226;
      color: #fff;
      border-left-color: #29b6f6;
    }
    .submenu { background: #2c3b41; display: none; }
    .submenu.open { display: block; }
    .submenu button {
      width: 100%;
      background: transparent;
      border: none;
      color: #9fb3bc;
      padding: 8px 14px 8px 28px;
      text-align: left;
      cursor: pointer;
      font-size: 12px;
      display: block;
    }
    .submenu button:hover, .submenu button.active-sub { color: #fff; font-weight: 700; }

    .content-area { flex: 1; padding: 14px; overflow-x: auto; }
    .page-head { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 12px; flex-wrap: wrap; gap: 8px; }
    .page-head h1 { font-size: 20px; font-weight: 600; color: #111827; }
    .page-head small { color: #6b7280; font-size: 12px; }

    /* Cards */
    .cards-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 12px; margin-bottom: 14px; }
    .stat-card { color: #fff; border-radius: 3px; overflow: hidden; box-shadow: 0 1px 3px rgba(0,0,0,0.12); }
    .stat-main { padding: 14px; }
    .stat-num { font-size: 22px; font-weight: 800; margin-bottom: 4px; }
    .stat-title { font-size: 12px; text-transform: uppercase; }
    .stat-bar { background: rgba(0,0,0,0.12); padding: 5px 14px; font-size: 11px; }

    .bg-blue { background: #00a8e8; }
    .bg-green { background: #16a34a; }
    .bg-orange { background: #f59e0b; }
    .bg-red { background: #ef4444; }
    .bg-pink { background: #db2777; }
    .bg-purple { background: #9333ea; }

    /* Box & Table */
    .box { background: #fff; border-top: 3px solid #2b7bba; border-radius: 3px; padding: 14px; margin-bottom: 14px; box-shadow: 0 1px 2px rgba(0,0,0,0.06); }
    .table-wrap { width: 100%; overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; min-width: 560px; }
    th { background: #2b7bba; color: #fff; padding: 8px 10px; text-align: left; font-size: 12px; }
    td { padding: 8px 10px; border-bottom: 1px solid #e5e7eb; font-size: 12px; }

    .ctrl { padding: 7px 10px; border: 1px solid #cbd5e1; border-radius: 3px; font-size: 12px; background: #fff; }
    .flex-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 10px; align-items: center; }
    .grow { flex: 1; min-width: 150px; }

    .btn-action { border: none; border-radius: 3px; color: #fff; padding: 6px 11px; cursor: pointer; font-weight: 700; font-size: 12px; }
    .b-red { background: #dc2626; }
    .b-green { background: #16a34a; }
    .b-blue { background: #2563eb; }
    .b-pink { background: #d81b60; }
    .b-purple { background: #6d28d9; }
    .b-gray { background: #9ca3af; color: #111827; }

    /* Split Screen for POS & Quotation */
    .split-layout { display: grid; grid-template-columns: 1fr; gap: 12px; }
    @media (min-width: 900px) { .split-layout { grid-template-columns: 1.35fr 1fr; } }
    .product-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(135px, 1fr)); gap: 8px; max-height: 440px; overflow-y: auto; }
    .prod-card {
      background: #5cb85c;
      color: #fff;
      border-radius: 4px;
      padding: 8px;
      cursor: pointer;
      border: 1px solid #4cae4c;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      min-height: 92px;
    }
    .prod-qty-tag { background: #d9534f; color: #fff; font-size: 10px; font-weight: 700; padding: 2px 5px; border-radius: 2px; align-self: flex-start; margin-bottom: 4px; }
    .prod-name { font-size: 11px; font-weight: 700; line-height: 1.25; margin-bottom: 4px; }
    .prod-price { font-size: 11px; }

    .summary-strip {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
      gap: 8px;
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      padding: 10px;
      margin: 10px 0;
      border-radius: 4px;
    }
    .sum-lbl { font-size: 10px; color: #64748b; font-weight: 700; }
    .sum-val { font-size: 15px; font-weight: 800; color: #0f172a; margin-top: 2px; }

    .app-footer {
      background: #fff;
      border-top: 1px solid #d2d6de;
      padding: 10px 14px;
      font-size: 11px;
      color: #4b5563;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
    }

    .view-section { display: none; }
    .view-section.active { display: block; }

    .toast {
      position: fixed;
      bottom: 16px;
      right: 16px;
      background: #111827;
      color: #fff;
      padding: 10px 16px;
      border-radius: 6px;
      font-size: 12px;
      z-index: 999;
      display: none;
    }

    @media (max-width: 768px) {
      .sidebar { position: fixed; top: 50px; left: 0; bottom: 0; z-index: 35; }
    }
  </style>
</head>
<body>

  <!-- Login Screen -->
  <section id="loginView" class="login-wrap">
    <div class="login-card">
      <div class="brand-box">
        <div class="logo-circle">S</div>
        <div class="brand-name">STYLE ONE Cosmetics &amp; Fancy</div>
        <div class="brand-tagline">BEAUTY &bull; STYLE &bull; CONFIDENCE</div>
      </div>
      <div class="secure-label">&mdash; SECURE ACCESS</div>
      <h2>Welcome back.</h2>
      <p>Sign in to your Style One account to continue.</p>
      <form id="loginForm">
        <div class="form-group">
          <label for="userInput">Username</label>
          <input id="userInput" type="text" value="Admin" required />
        </div>
        <div class="form-group">
          <label for="passInput">Password</label>
          <input id="passInput" type="password" value="1234" required />
        </div>
        <button type="submit" class="btn-signin">Sign In &rarr;</button>
      </form>
    </div>
  </section>

  <!-- Main System -->
  <div id="appShell">
    <header class="main-header">
      <div class="header-left">
        <button class="icon-btn" id="sidebarBtn" title="Toggle Menu">&#9776;</button>
        <button class="icon-btn btn-quick-add" onclick="showView('grn')" title="New GRN">+</button>
        <span>STYLE ONE</span>
      </div>
      <div class="header-right">
        <button class="icon-btn" onclick="notify('Language: English')">English</button>
        <button class="icon-btn b-green" onclick="showView('pos')">+ POS</button>
        <button class="icon-btn" onclick="showView('dashboard')">Dashboard</button>
        <button class="icon-btn" onclick="logoutApp()">Logout</button>
      </div>
    </header>

    <div class="pos-subbar" id="posSubbar">
      <div style="font-weight:800;">STYLE ONE COSMETICS &amp; FANCY</div>
      <div class="pos-subbar-links">
        <span onclick="showView('sales_list')">Sales List</span>
        <span onclick="showView('pos')">New Invoice</span>
        <span onclick="showView('items')">Items List</span>
        <span onclick="showView('dashboard')">Dashboard</span>
        <span>Admin</span>
      </div>
    </div>

    <div class="workspace">
      <aside class="sidebar" id="sidebar">
        <div class="admin-box">
          <div class="admin-avatar">A</div>
          <div>
            <div style="font-weight:700;">Admin &#10004;</div>
            <div style="font-size:11px;color:#4ade80;">&#9679; Online</div>
          </div>
        </div>

        <button class="menu-item active" data-nav="dashboard" onclick="showView('dashboard')">
          <span>Dashboard</span><span>&rsaquo;</span>
        </button>

        <button class="menu-item" onclick="toggleSub('sub-sales')">
          <span>Sales</span><span>&rsaquo;</span>
        </button>
        <div class="submenu open" id="sub-sales">
          <button onclick="showView('pos')">POS</button>
          <button onclick="showView('sales_list')">Invoice List</button>
          <button onclick="showView('sales_return')">New Sales Return</button>
          <button onclick="showView('sales_returns_list')">Invoice Return List</button>
        </div>

        <button class="menu-item" onclick="toggleSub('sub-quote')">
          <span>Quotation</span><span>&rsaquo;</span>
        </button>
        <div class="submenu" id="sub-quote">
          <button onclick="showView('quotation_new')">New Quotation</button>
          <button onclick="showView('quotation_list')">Quotation List</button>
        </div>

        <button class="menu-item" onclick="toggleSub('sub-grn')">
          <span>GRN</span><span>&rsaquo;</span>
        </button>
        <div class="submenu" id="sub-grn">
          <button onclick="showView('grn')">New GRN</button>
          <button onclick="showView('items')">Items &amp; Stock</button>
        </div>

        <button class="menu-item" onclick="showView('items')">
          <span>Items</span><span>&rsaquo;</span>
        </button>
        <button class="menu-item" onclick="showView('cheque')">
          <span>Cheque</span><span>&rsaquo;</span>
        </button>
        <button class="menu-item" onclick="showView('reports')">
          <span>Reports</span><span>&rsaquo;</span>
        </button>
        <button class="menu-item" onclick="showView('users')">
          <span>Users</span><span>&rsaquo;</span>
        </button>
        <button class="menu-item" onclick="showView('settings')">
          <span>Settings</span><span>&rsaquo;</span>
        </button>
      </aside>

      <main class="content-area">
        <!-- 1. Dashboard -->
        <section id="view-dashboard" class="view-section active">
          <div class="page-head">
            <h1>Dashboard <small>Overall Information on Single Screen</small></h1>
            <small>Home</small>
          </div>

          <div class="cards-row">
            <div class="stat-card bg-blue">
              <div class="stat-main">
                <div class="stat-num" id="dashTodaySales">Rs.0.00</div>
                <div class="stat-title">TODAY SALES</div>
              </div>
              <div class="stat-bar">Live Updates</div>
            </div>
            <div class="stat-card bg-orange">
              <div class="stat-main">
                <div class="stat-num" id="dashTodayPaid">Rs.0.00</div>
                <div class="stat-title">TODAY PAID</div>
              </div>
              <div class="stat-bar">Collected Today</div>
            </div>
            <div class="stat-card bg-green">
              <div class="stat-main">
                <div class="stat-num" id="dashTodayReturn">Rs.0.00</div>
                <div class="stat-title">TODAY RETURNS</div>
              </div>
              <div class="stat-bar">Return Amount</div>
            </div>
          </div>

          <div class="cards-row">
            <div class="stat-card bg-blue">
              <div class="stat-main">
                <div class="stat-num" id="dashMonthSales">Rs.66,765.00</div>
                <div class="stat-title">THIS MONTH SALES</div>
              </div>
              <div class="stat-bar">December 2026</div>
            </div>
            <div class="stat-card bg-orange">
              <div class="stat-main">
                <div class="stat-num" id="dashMonthPaid">Rs.66,665.00</div>
                <div class="stat-title">THIS MONTH PAID</div>
              </div>
              <div class="stat-bar">Received</div>
            </div>
            <div class="stat-card bg-green">
              <div class="stat-main">
                <div class="stat-num" id="dashMonthReturn">Rs.0.00</div>
                <div class="stat-title">THIS MONTH RETURNS</div>
              </div>
              <div class="stat-bar">Returns</div>
            </div>
          </div>

          <div class="cards-row">
            <div class="stat-card bg-pink">
              <div class="stat-main"><div class="stat-num">4</div><div class="stat-title">CUSTOMERS</div></div>
              <div class="stat-bar">VIEW &rarr;</div>
            </div>
            <div class="stat-card bg-purple">
              <div class="stat-main"><div class="stat-num">22</div><div class="stat-title">SUPPLIERS</div></div>
              <div class="stat-bar">VIEW &rarr;</div>
            </div>
            <div class="stat-card bg-blue">
              <div class="stat-main"><div class="stat-num" id="dashPurchaseCount">41</div><div class="stat-title">PURCHASE INVOICE</div></div>
              <div class="stat-bar">VIEW &rarr;</div>
            </div>
            <div class="stat-card bg-green">
              <div class="stat-main"><div class="stat-num" id="dashSalesCount">37</div><div class="stat-title">SALES INVOICE</div></div>
              <div class="stat-bar">VIEW &rarr;</div>
            </div>
          </div>

          <div class="box">
            <div style="font-weight:700;margin-bottom:8px;">STOCK ALERT</div>
            <div class="table-wrap">
              <table>
                <thead>
                  <tr><th>#</th><th>Item Name</th><th>Color</th><th>Size</th><th>Stock</th></tr>
                </thead>
                <tbody id="dashStockBody"></tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- 2. Sales Invoice / POS -->
        <section id="view-pos" class="view-section">
          <div class="page-head"><h1>Sales Invoice</h1></div>
          <div class="split-layout">
            <div class="box">
              <div class="flex-row">
                <label><input type="radio" name="posTier" value="retail" checked onchange="renderPosCart()" /> Retail</label>
                <label><input type="radio" name="posTier" value="wholesale" onchange="renderPosCart()" /> Wholesale</label>
              </div>
              <div class="flex-row">
                <select id="posCustomer" class="ctrl grow">
                  <option value="CASH CUSTOMER">CASH CUSTOMER</option>
                  <option value="Regular Customer">Regular Customer</option>
                </select>
                <input id="posBarcode" class="ctrl grow" type="text" placeholder="Barcode" onkeydown="posBarcodeEnter(event)" />
                <input id="posSearch" class="ctrl grow" type="text" placeholder="Item name/Itemcode" oninput="renderProductGrid()" />
              </div>

              <div class="table-wrap">
                <table>
                  <thead>
                    <tr><th>Item Name</th><th>Quantity</th><th>U. Price</th><th>U. Discount</th><th>Subtotal</th><th>&times;</th></tr>
                  </thead>
                  <tbody id="posCartBody">
                    <tr><td colspan="6" style="text-align:center;color:#6b7280;">No items added yet</td></tr>
                  </tbody>
                </table>
              </div>

              <div class="flex-row" style="margin-top:10px;justify-content:space-between;">
                <div>
                  <label><input type="radio" name="posDoc" value="Invoice" checked /> Invoice</label>
                  <label style="margin-left:10px;"><input type="radio" name="posDoc" value="Quotation" /> Quotation</label>
                </div>
                <div>
                  <label style="font-weight:700;">Other Charges* </label>
                  <input id="posCharges" class="ctrl" type="number" value="0.00" step="0.01" style="width:95px;" oninput="renderPosCart()" />
                </div>
              </div>

              <div class="summary-strip">
                <div><div class="sum-lbl">QUANTITY</div><div class="sum-val" id="sumQty">0</div></div>
                <div><div class="sum-lbl">TOTAL AMOUNT</div><div class="sum-val" id="sumAmt">Rs.0.00</div></div>
                <div><div class="sum-lbl">TOTAL DISCOUNT</div><div class="sum-val" id="sumDisc">Rs.0.00</div></div>
                <div><div class="sum-lbl">GRAND TOTAL</div><div class="sum-val" id="sumGrand">Rs.0.00</div></div>
                <div><div class="sum-lbl">BALANCE</div><div class="sum-val" id="sumBal">Rs.0.00</div></div>
                <div><div class="sum-lbl">CHANGE RETURN</div><div class="sum-val" id="sumChange">Rs.0.00</div></div>
              </div>

              <div class="flex-row">
                <button class="btn-action b-pink grow" onclick="notify('Invoice held')">Hold</button>
                <button class="btn-action b-blue grow" onclick="finalizePos('Multiple')">Multiple</button>
                <button class="btn-action b-green grow" onclick="finalizePos('Cash')">Cash</button>
                <button class="btn-action b-purple grow" onclick="finalizePos('Pay All')">Pay All</button>
              </div>
            </div>

            <div class="box">
              <div class="flex-row">
                <input id="gridFilter" class="ctrl grow" type="text" placeholder="Filter Items" oninput="renderProductGrid()" />
                <button class="btn-action b-blue" onclick="document.getElementById('gridFilter').value='';renderProductGrid();">All</button>
              </div>
              <div class="product-grid" id="posProductGrid"></div>
            </div>
          </div>
        </section>

        <!-- 3. Sales List -->
        <section id="view-sales_list" class="view-section">
          <div class="page-head"><h1>Sales List <small>View/Search Sold Items</small></h1><small>Home &rsaquo; Sales List</small></div>
          <div class="cards-row">
            <div class="stat-card bg-blue"><div class="stat-main"><div class="stat-num" id="slCount">0</div><div class="stat-title">Total Invoices</div></div><div class="stat-bar">More info &oplus;</div></div>
            <div class="stat-card bg-green"><div class="stat-main"><div class="stat-num" id="slAmount">Rs.0.00</div><div class="stat-title">Total Invoices Amount</div></div><div class="stat-bar">More info &oplus;</div></div>
            <div class="stat-card bg-orange"><div class="stat-main"><div class="stat-num" id="slPaid">Rs.0.00</div><div class="stat-title">Total Received Amount</div></div><div class="stat-bar">More info &oplus;</div></div>
          </div>

          <div class="box">
            <div class="flex-row">
              <div><label>From Date </label><input type="date" class="ctrl" value="2026-12-11" /></div>
              <div><label>To Date </label><input type="date" class="ctrl" value="2026-12-11" /></div>
            </div>
            <div class="flex-row" style="justify-content:space-between;">
              <div>Show <select class="ctrl"><option>10</option><option>25</option></select> entries</div>
              <div class="flex-row" style="margin-bottom:0;">
                <button class="btn-action b-red" onclick="clearSalesList()">Delete</button>
                <button class="btn-action b-green" onclick="notify('Copied to clipboard')">Copy</button>
                <button class="btn-action b-green" onclick="notify('Exported Excel')">Excel</button>
                <button class="btn-action b-green" onclick="notify('Exported PDF')">PDF</button>
                <button class="btn-action b-green" onclick="window.print()">Print</button>
                <button class="btn-action b-green" onclick="notify('Exported CSV')">CSV</button>
              </div>
            </div>
            <div class="table-wrap">
              <table>
                <thead>
                  <tr><th>Sales Date</th><th>Sales Code</th><th>Sales Status</th><th>Reference No.</th><th>Customer Name</th><th>Total</th><th>Paid</th><th>Due</th><th>Payment Status</th><th>Created by</th></tr>
                </thead>
                <tbody id="salesListRows">
                  <tr><td colspan="10" style="text-align:center;color:#6b7280;">No data available in table</td></tr>
                </tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- 4. New Sales Return -->
        <section id="view-sales_return" class="view-section">
          <div class="page-head"><h1>Sales Return <small>Create New Purchase Return</small></h1><small>Home &rsaquo; New Sales &rsaquo; Sales Return</small></div>
          <div class="box">
            <div class="flex-row">
              <div class="grow"><label>Customer Name* </label><select id="retCust" class="ctrl" style="width:100%;"><option>CASH CUSTOMER</option></select></div>
              <div class="grow"><label>Date* </label><input id="retDate" type="text" class="ctrl" style="width:100%;" value="11-12-2026" /></div>
              <div class="grow"><label>Status* </label><select id="retStatus" class="ctrl" style="width:100%;"><option>Return</option></select></div>
              <div class="grow"><label>Reference No. </label><input id="retRef" type="text" class="ctrl" style="width:100%;" /></div>
            </div>
            <div class="flex-row">
              <label><input type="radio" name="retTier" value="retail" checked /> Retail</label>
              <label><input type="radio" name="retTier" value="wholesale" /> Wholesale</label>
            </div>
            <div class="flex-row">
              <input id="retBarcode" class="ctrl grow" type="text" placeholder="Barcode" onkeydown="addReturnByCode(event)" />
              <input id="retSearch" class="ctrl grow" type="text" placeholder="Item name/Itemcode" />
              <button class="btn-action b-blue" onclick="addSampleReturnItem()">+ Add Item</button>
            </div>

            <div class="table-wrap">
              <table>
                <thead><tr><th>Item Name</th><th>Quantity</th><th>Unit Price</th><th>Discount</th><th>Total Amount</th><th>Action</th></tr></thead>
                <tbody id="retCartBody">
                  <tr><td colspan="6" style="text-align:center;color:#6b7280;">No return items added</td></tr>
                </tbody>
              </table>
            </div>

            <div class="flex-row" style="margin-top:12px;justify-content:space-between;align-items:flex-start;">
              <div class="grow">
                <div class="flex-row"><label style="width:110px;">Other Charges</label><input id="retCharges" type="number" class="ctrl" value="0" oninput="renderReturnTotals()" /></div>
                <div class="flex-row"><label style="width:110px;">Discount on All</label><input id="retDisc" type="number" class="ctrl" value="0" oninput="renderReturnTotals()" /></div>
                <div class="flex-row"><label style="width:110px;">Note</label><textarea id="retNote" class="ctrl" rows="2" style="width:220px;"></textarea></div>
              </div>
              <div style="min-width:220px;">
                <div>Subtotal: <strong id="retSubText">0.00</strong></div>
                <div>Other Charges: <strong id="retChgText">0.00</strong></div>
                <div>Discount on All: <strong id="retDiscText">0.00</strong></div>
                <div style="margin-top:4px;font-size:15px;">Grand Total: <strong id="retGrandText">0.00</strong></div>
              </div>
            </div>

            <div class="flex-row" style="margin-top:14px;">
              <button class="btn-action b-pink" onclick="saveSalesReturn()">Create</button>
              <button class="btn-action b-gray" onclick="showView('sales_returns_list')">Close</button>
            </div>
          </div>
        </section>

        <!-- 5. Sales Returns List -->
        <section id="view-sales_returns_list" class="view-section">
          <div class="page-head"><h1>Sales Returns List <small>View/Search Sold Items</small></h1><small>Home &rsaquo; Sales Returns List</small></div>
          <div class="cards-row">
            <div class="stat-card bg-blue"><div class="stat-main"><div class="stat-num" id="srlCount">0</div><div class="stat-title">Total Invoices</div></div><div class="stat-bar">More info &oplus;</div></div>
            <div class="stat-card bg-green"><div class="stat-main"><div class="stat-num">Rs.0.00</div><div class="stat-title">Total Invoices Amount</div></div><div class="stat-bar">More info &oplus;</div></div>
            <div class="stat-card bg-orange"><div class="stat-main"><div class="stat-num" id="srlAmt">Rs.0.00</div><div class="stat-title">Total Returned Amount</div></div><div class="stat-bar">More info &oplus;</div></div>
            <div class="stat-card bg-red"><div class="stat-main"><div class="stat-num">Rs.0</div><div class="stat-title">Total Sales Return Due</div></div><div class="stat-bar">More info &oplus;</div></div>
          </div>
          <div class="box">
            <div class="table-wrap">
              <table>
                <thead><tr><th>Sales Date</th><th>Sales Code</th><th>Return Code</th><th>Sales Status</th><th>Reference No.</th><th>Customer Name</th><th>Total</th></tr></thead>
                <tbody id="salesReturnsRows">
                  <tr><td colspan="7" style="text-align:center;color:#6b7280;">No data available in table</td></tr>
                </tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- 6. New Quotation -->
        <section id="view-quotation_new" class="view-section">
          <div class="page-head"><h1>Quotation</h1></div>
          <div class="split-layout">
            <div class="box">
              <div class="flex-row">
                <label><input type="radio" name="qTier" value="retail" checked /> Retail</label>
                <label><input type="radio" name="qTier" value="wholesale" /> Wholesale</label>
              </div>
              <div class="flex-row">
                <select id="qCustomer" class="ctrl grow"><option>CASH CUSTOMER</option></select>
                <input id="qBarcode" class="ctrl grow" type="text" placeholder="Barcode" />
                <input id="qSearch" class="ctrl grow" type="text" placeholder="Item name/Itemcode" />
              </div>
              <div class="table-wrap">
                <table>
                  <thead><tr><th>Item Name</th><th>Quantity</th><th>U. Price</th><th>U. Discount</th><th>Subtotal</th><th>&times;</th></tr></thead>
                  <tbody id="qCartBody"><tr><td colspan="6" style="text-align:center;color:#6b7280;">Tap a product card to add</td></tr></tbody>
                </table>
              </div>
              <div class="summary-strip">
                <div><div class="sum-lbl">QUANTITY</div><div class="sum-val" id="qQty">0</div></div>
                <div><div class="sum-lbl">TOTAL AMOUNT</div><div class="sum-val" id="qAmt">Rs.0.00</div></div>
                <div><div class="sum-lbl">GRAND TOTAL</div><div class="sum-val" id="qGrand">Rs.0.00</div></div>
              </div>
              <button class="btn-action b-purple" style="padding:9px 22px;" onclick="saveQuotation()">Save</button>
            </div>
            <div class="box">
              <div class="product-grid" id="qProductGrid"></div>
            </div>
          </div>
        </section>

        <!-- 7. Quotation List -->
        <section id="view-quotation_list" class="view-section">
          <div class="page-head"><h1>Quotation List <small>View/Search Quotation Items</small></h1><small>Home &rsaquo; Quotation List</small></div>
          <div class="box">
            <div class="flex-row">
              <div><label>From Date </label><input type="date" class="ctrl" value="2026-12-11" /></div>
              <div><label>To Date </label><input type="date" class="ctrl" value="2026-12-11" /></div>
            </div>
            <div class="table-wrap">
              <table>
                <thead><tr><th>Quotation Date</th><th>Quotation Code</th><th>Reference No.</th><th>Customer Name</th><th>Total</th><th>Created by</th></tr></thead>
                <tbody id="qListBody"><tr><td colspan="6" style="text-align:center;color:#6b7280;">No quotations saved yet</td></tr></tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- 8. Purchase / New GRN -->
        <section id="view-grn" class="view-section">
          <div class="page-head"><h1>Purchase <small>Add/Update Purchase</small></h1><small>Home &rsaquo; Purchase List &rsaquo; New Purchase</small></div>
          <div class="box">
            <div class="flex-row">
              <div class="grow"><label>Supplier Name* </label><select id="grnSup" class="ctrl" style="width:100%;"><option>WAYABA TIME</option><option>BELLOSE DISTRIBUTORS</option></select></div>
              <div class="grow"><label>Purchase Date* </label><input id="grnDate" type="text" class="ctrl" style="width:100%;" value="11-12-2026" /></div>
              <div class="grow"><label>Section* </label><select id="grnSec" class="ctrl" style="width:100%;"><option>Showroom</option><option>Main Store</option></select></div>
            </div>
            <div class="flex-row">
              <input id="grnItemName" class="ctrl grow" type="text" placeholder="Item Name" />
              <input id="grnQty" class="ctrl" type="number" value="5" style="width:90px;" placeholder="Qty" />
              <input id="grnCost" class="ctrl" type="number" value="450" style="width:100px;" placeholder="Cost Price" />
              <input id="grnSale" class="ctrl" type="number" value="620" style="width:100px;" placeholder="Sale Price" />
              <button class="btn-action b-blue" onclick="addGrnRow()">Add Item</button>
            </div>
            <div class="table-wrap">
              <table>
                <thead><tr><th>#</th><th>Item Name</th><th>Quantity</th><th>Cost Price</th><th>Sale Price</th><th>Sub Total</th></tr></thead>
                <tbody id="grnTableBody"><tr><td colspan="6" style="text-align:center;color:#6b7280;">No GRN items added</td></tr></tbody>
              </table>
            </div>
            <div style="margin-top:12px;font-size:15px;">Grand Total: <strong id="grnGrandText">Rs.0.00</strong></div>
            <div class="flex-row" style="margin-top:12px;">
              <button class="btn-action b-pink" onclick="saveGrn()">Save</button>
              <button class="btn-action b-gray" onclick="showView('dashboard')">Close</button>
            </div>
          </div>
        </section>

        <!-- 9. Items -->
        <section id="view-items" class="view-section">
          <div class="page-head"><h1>Items &amp; Stock</h1></div>
          <div class="box">
            <div class="table-wrap">
              <table>
                <thead><tr><th>Code</th><th>Item Name</th><th>Retail Price</th><th>Wholesale Price</th><th>Stock</th></tr></thead>
                <tbody id="itemsBody"></tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- 10. Cheque, Reports, Users, Settings -->
        <section id="view-cheque" class="view-section">
          <div class="page-head"><h1>Cheque Management</h1></div>
          <div class="box">
            <div class="flex-row">
              <input type="text" class="ctrl grow" placeholder="Search Cheque No." />
              <button class="btn-action b-blue" onclick="notify('Cheque search updated')">Search</button>
            </div>
            <p style="color:#6b7280;">Cheque History: No pending cheques recorded for 11-12-2026.</p>
          </div>
        </section>

        <section id="view-reports" class="view-section">
          <div class="page-head"><h1>Reports</h1></div>
          <div class="box">
            <p>Profit &amp; Loss Report, Sales Report, Purchase Report, Stock Report, and Expense Report are ready for date filtering.</p>
          </div>
        </section>

        <section id="view-users" class="view-section">
          <div class="page-head"><h1>Users &amp; Roles</h1></div>
          <div class="box">
            <table>
              <thead><tr><th>Username</th><th>Role</th><th>Status</th></tr></thead>
              <tbody><tr><td>Admin</td><td>Super Admin</td><td>Active</td></tr></tbody>
            </table>
          </div>
        </section>

        <section id="view-settings" class="view-section">
          <div class="page-head"><h1>Settings</h1></div>
          <div class="box">
            <div class="form-group">
              <label>WhatsApp Number</label>
              <input id="waNum" type="text" class="ctrl" value="94707333001" style="width:240px;" />
            </div>
            <button class="btn-action b-green" onclick="notify('Saved WhatsApp Number: ' + document.getElementById('waNum').value)">Save Settings</button>
          </div>
        </section>
      </main>
    </div>

    <footer class="app-footer">
      <div>Copyright &copy; 2026 HyperFlex Innovation (pvt) Limited.</div>
      <div>STYLE ONE COSMETICS &amp; FANCY -v1.8</div>
    </footer>
  </div>

  <div class="toast" id="toastEl"></div>

  <script>
    const db = {
      todaySales: 0,
      todayPaid: 0,
      todayReturn: 0,
      monthSales: 66765,
      monthPaid: 66665,
      monthReturn: 0,
      salesCount: 37,
      purchaseCount: 41,
      posCart: [],
      qCart: [],
      retCart: [],
      grnItems: [],
      sales: [],
      returns: [],
      quotations: [],
      items: [
        { code: '4796015290562', name: 'BELLOSE 5MNT HAIR COLOUR FOR MEN 2.0', retail: 310, wholesale: 280, stock: 6 },
        { code: '4796015290241', name: 'BELLOSE KERATIN CONDITION', retail: 620, wholesale: 560, stock: 2 },
        { code: '4796015290138', name: 'BELLOSE STRAIGHT KERATIN', retail: 890, wholesale: 810, stock: 2 },
        { code: '4796015290111', name: 'BELLOSE KERATINE SHAMPOO 210ml', retail: 620, wholesale: 560, stock: 1 },
        { code: '4796015290434', name: 'BELLOSE PERFECT CURL SHAM', retail: 890, wholesale: 810, stock: 2 },
        { code: '4796015290067', name: 'BELLOSE PERFECT STRAIGHT', retail: 890, wholesale: 810, stock: 2 },
        { code: '4796015296588', name: 'BELLOSE SILICON HAIR TREAT', retail: 180, wholesale: 160, stock: 2 },
        { code: '4796015291001', name: 'KHOMBA BABY COLOGNE HERBAL 50ml', retail: 380, wholesale: 340, stock: 1 }
      ]
    };

    function notify(msg) {
      const el = document.getElementById('toastEl');
      el.textContent = msg;
      el.style.display = 'block';
      clearTimeout(window._t);
      window._t = setTimeout(() => { el.style.display = 'none'; }, 2400);
    }

    document.getElementById('loginForm').addEventListener('submit', function(e) {
      e.preventDefault();
      document.getElementById('loginView').style.display = 'none';
      document.getElementById('appShell').style.display = 'flex';
      renderAll();
      notify('Signed in as Admin');
    });

    function logoutApp() {
      document.getElementById('appShell').style.display = 'none';
      document.getElementById('loginView').style.display = 'flex';
    }

    document.getElementById('sidebarBtn').addEventListener('click', function() {
      document.getElementById('sidebar').classList.toggle('hidden');
    });

    function toggleSub(id) {
      document.getElementById(id).classList.toggle('open');
    }

    function showView(name) {
      document.querySelectorAll('.view-section').forEach(v => v.classList.remove('active'));
      const target = document.getElementById('view-' + name);
      if (target) target.classList.add('active');
      document.getElementById('posSubbar').classList.toggle('active', name === 'pos' || name === 'quotation_new');
      if (window.innerWidth <= 768) document.getElementById('sidebar').classList.add('hidden');
      renderAll();
    }

    function getPosPrice(item) {
      const tier = document.querySelector('input[name="posTier"]:checked')?.value || 'retail';
      return tier === 'wholesale' ? item.wholesale : item.retail;
    }

    function addPosItem(code) {
      const item = db.items.find(i => i.code === code);
      if (!item) return;
      const found = db.posCart.find(c => c.code === code);
      if (found) found.qty += 1;
      else db.posCart.push({ code: item.code, qty: 1, disc: 0 });
      renderPosCart();
    }

    function posBarcodeEnter(e) {
      if (e.key === 'Enter') {
        e.preventDefault();
        addPosItem(e.target.value.trim());
        e.target.value = '';
      }
    }

    function removePosItem(code) {
      db.posCart = db.posCart.filter(c => c.code !== code);
      renderPosCart();
    }

    function renderPosCart() {
      const tbody = document.getElementById('posCartBody');
      if (db.posCart.length === 0) {
        tbody.innerHTML = '<tr><td colspan="6" style="text-align:center;color:#6b7280;">No items added yet</td></tr>';
      } else {
        tbody.innerHTML = db.posCart.map(c => {
          const item = db.items.find(i => i.code === c.code);
          const price = getPosPrice(item);
          const sub = Math.max(0, price * c.qty - c.disc);
          return `
            <tr>
              <td>${item.name}</td>
              <td>${c.qty}</td>
              <td>Rs.${price.toFixed(2)}</td>
              <td>Rs.${c.disc.toFixed(2)}</td>
              <td>Rs.${sub.toFixed(2)}</td>
              <td><button class="btn-action b-red" onclick="removePosItem('${c.code}')">&times;</button></td>
            </tr>
          `;
        }).join('');
      }

      let qty = 0, amt = 0, disc = 0;
      db.posCart.forEach(c => {
        const item = db.items.find(i => i.code === c.code);
        const price = getPosPrice(item);
        qty += c.qty;
        amt += price * c.qty;
        disc += c.disc;
      });
      const charges = parseFloat(document.getElementById('posCharges').value) || 0;
      const grand = Math.max(0, amt - disc + charges);

      document.getElementById('sumQty').textContent = qty;
      document.getElementById('sumAmt').textContent = 'Rs.' + amt.toFixed(2);
      document.getElementById('sumDisc').textContent = 'Rs.' + disc.toFixed(2);
      document.getElementById('sumGrand').textContent = 'Rs.' + grand.toFixed(2);
      document.getElementById('sumBal').textContent = 'Rs.' + grand.toFixed(2);
      document.getElementById('sumChange').textContent = 'Rs.0.00';
    }

    function finalizePos(mode) {
      if (db.posCart.length === 0) {
        notify('Add items to cart before billing');
        return;
      }
      let total = 0;
      db.posCart.forEach(c => {
        const item = db.items.find(i => i.code === c.code);
        total += Math.max(0, getPosPrice(item) * c.qty - c.disc);
        item.stock = Math.max(0, item.stock - c.qty);
      });
      const charges = parseFloat(document.getElementById('posCharges').value) || 0;
      total += charges;

      db.todaySales += total;
      db.todayPaid += total;
      db.monthSales += total;
      db.monthPaid += total;
      db.salesCount += 1;
      db.sales.unshift({
        date: '2026-12-11',
        code: 'SL-' + (1000 + db.sales.length),
        status: 'Completed',
        ref: '-',
        cust: document.getElementById('posCustomer').value,
        total,
        paid: total,
        due: 0,
        payStatus: mode,
        by: 'Admin'
      });

      db.posCart = [];
      document.getElementById('posCharges').value = '0.00';
      renderAll();
      notify(`${mode} invoice saved: Rs.${total.toFixed(2)}`);
    }

    function addSampleReturnItem() {
      const first = db.items[0];
      const existing = db.retCart.find(r => r.code === first.code);
      if (existing) existing.qty += 1;
      else db.retCart.push({ code: first.code, name: first.name, qty: 1, price: first.retail, disc: 0 });
      renderReturnCart();
    }

    function addReturnByCode(e) {
      if (e.key === 'Enter') {
        e.preventDefault();
        const found = db.items.find(i => i.code === e.target.value.trim());
        if (found) {
          db.retCart.push({ code: found.code, name: found.name, qty: 1, price: found.retail, disc: 0 });
          renderReturnCart();
        }
        e.target.value = '';
      }
    }

    function renderReturnCart() {
      const tbody = document.getElementById('retCartBody');
      if (db.retCart.length === 0) {
        tbody.innerHTML = '<tr><td colspan="6" style="text-align:center;color:#6b7280;">No return items added</td></tr>';
      } else {
        tbody.innerHTML = db.retCart.map((r, idx) => `
          <tr>
            <td>${r.name}</td>
            <td>${r.qty}</td>
            <td>Rs.${r.price.toFixed(2)}</td>
            <td>Rs.${r.disc.toFixed(2)}</td>
            <td>Rs.${(r.qty * r.price - r.disc).toFixed(2)}</td>
            <td><button class="btn-action b-red" onclick="db.retCart.splice(${idx},1);renderReturnCart();">&times;</button></td>
          </tr>
        `).join('');
      }
      renderReturnTotals();
    }

    function renderReturnTotals() {
      const sub = db.retCart.reduce((acc, r) => acc + (r.qty * r.price - r.disc), 0);
      const chg = parseFloat(document.getElementById('retCharges').value) || 0;
      const disc = parseFloat(document.getElementById('retDisc').value) || 0;
      const grand = Math.max(0, sub + chg - disc);
      document.getElementById('retSubText').textContent = sub.toFixed(2);
      document.getElementById('retChgText').textContent = chg.toFixed(2);
      document.getElementById('retDiscText').textContent = disc.toFixed(2);
      document.getElementById('retGrandText').textContent = grand.toFixed(2);
    }

    function saveSalesReturn() {
      if (db.retCart.length === 0) {
        notify('Add at least one item for Sales Return');
        return;
      }
      const sub = db.retCart.reduce((acc, r) => acc + (r.qty * r.price - r.disc), 0);
      const chg = parseFloat(document.getElementById('retCharges').value) || 0;
      const disc = parseFloat(document.getElementById('retDisc').value) || 0;
      const grand = Math.max(0, sub + chg - disc);

      db.retCart.forEach(r => {
        const prod = db.items.find(i => i.code === r.code);
        if (prod) prod.stock += r.qty;
      });

      db.todayReturn += grand;
      db.monthReturn += grand;
      db.returns.unshift({
        date: document.getElementById('retDate').value,
        salesCode: 'SL-1001',
        retCode: 'SR-' + (200 + db.returns.length),
        status: document.getElementById('retStatus').value,
        ref: document.getElementById('retRef').value || '-',
        cust: document.getElementById('retCust').value,
        total: grand
      });
      db.retCart = [];
      renderAll();
      notify('Sales Return created: Rs.' + grand.toFixed(2));
    }

    function addQuoteItem(code) {
      const item = db.items.find(i => i.code === code);
      if (!item) return;
      const found = db.qCart.find(q => q.code === code);
      if (found) found.qty += 1;
      else db.qCart.push({ code: item.code, name: item.name, qty: 1, price: item.retail });
      renderQuoteCart();
    }

    function renderQuoteCart() {
      const tbody = document.getElementById('qCartBody');
      if (db.qCart.length === 0) {
        tbody.innerHTML = '<tr><td colspan="6" style="text-align:center;color:#6b7280;">Tap a product card to add</td></tr>';
      } else {
        tbody.innerHTML = db.qCart.map((q, idx) => `
          <tr>
            <td>${q.name}</td>
            <td>${q.qty}</td>
            <td>Rs.${q.price.toFixed(2)}</td>
            <td>Rs.0.00</td>
            <td>Rs.${(q.qty * q.price).toFixed(2)}</td>
            <td><button class="btn-action b-red" onclick="db.qCart.splice(${idx},1);renderQuoteCart();">&times;</button></td>
          </tr>
        `).join('');
      }
      const qty = db.qCart.reduce((a, b) => a + b.qty, 0);
      const amt = db.qCart.reduce((a, b) => a + b.qty * b.price, 0);
      document.getElementById('qQty').textContent = qty;
      document.getElementById('qAmt').textContent = 'Rs.' + amt.toFixed(2);
      document.getElementById('qGrand').textContent = 'Rs.' + amt.toFixed(2);
    }

    function saveQuotation() {
      if (db.qCart.length === 0) {
        notify('Select items for Quotation');
        return;
      }
      const total = db.qCart.reduce((a, b) => a + b.qty * b.price, 0);
      db.quotations.unshift({
        date: '2026-12-11',
        code: 'QT-' + (300 + db.quotations.length),
        ref: '-',
        cust: document.getElementById('qCustomer').value,
        total,
        by: 'Admin'
      });
      db.qCart = [];
      renderAll();
      notify('Quotation saved');
    }

    function addGrnRow() {
      const name = document.getElementById('grnItemName').value.trim() || 'BELLOSE KERATINE SHAMPOO 210ml';
      const qty = parseFloat(document.getElementById('grnQty').value) || 1;
      const cost = parseFloat(document.getElementById('grnCost').value) || 0;
      const sale = parseFloat(document.getElementById('grnSale').value) || cost;
      db.grnItems.push({ name, qty, cost, sale, sub: qty * cost });
      document.getElementById('grnItemName').value = '';
      renderGrn();
    }

    function renderGrn() {
      const tbody = document.getElementById('grnTableBody');
      if (db.grnItems.length === 0) {
        tbody.innerHTML = '<tr><td colspan="6" style="text-align:center;color:#6b7280;">No GRN items added</td></tr>';
      } else {
        tbody.innerHTML = db.grnItems.map((g, i) => `
          <tr><td>${i + 1}</td><td>${g.name}</td><td>${g.qty}</td><td>Rs.${g.cost.toFixed(2)}</td><td>Rs.${g.sale.toFixed(2)}</td><td>Rs.${g.sub.toFixed(2)}</td></tr>
        `).join('');
      }
      const grand = db.grnItems.reduce((a, b) => a + b.sub, 0);
      document.getElementById('grnGrandText').textContent = 'Rs.' + grand.toFixed(2);
    }

    function saveGrn() {
      if (db.grnItems.length === 0) {
        notify('Add GRN items first');
        return;
      }
      db.grnItems.forEach(g => {
        const existing = db.items.find(i => i.name.toLowerCase() === g.name.toLowerCase());
        if (existing) {
          existing.stock += g.qty;
          if (g.sale > 0) existing.retail = g.sale;
        } else {
          db.items.push({
            code: String(4796015292000 + db.items.length),
            name: g.name.toUpperCase(),
            retail: g.sale || 500,
            wholesale: Math.round((g.sale || 500) * 0.9),
            stock: g.qty
          });
        }
      });
      db.purchaseCount += 1;
      db.grnItems = [];
      renderAll();
      notify('Purchase GRN saved & stock updated');
    }

    function clearSalesList() {
      db.sales = [];
      renderAll();
      notify('Sales list cleared');
    }

    function renderProductGrid() {
      const q = (document.getElementById('posSearch')?.value || document.getElementById('gridFilter')?.value || '').toLowerCase();
      const filtered = db.items.filter(i => i.name.toLowerCase().includes(q) || i.code.includes(q));
      const html = filtered.map(i => `
        <div class="prod-card" onclick="addPosItem('${i.code}')">
          <div class="prod-qty-tag">Qty: ${i.stock.toFixed(2)}</div>
          <div class="prod-name">${i.name}</div>
          <div class="prod-price">Sale: Rs.${i.retail.toFixed(2)}</div>
        </div>
      `).join('');
      document.getElementById('posProductGrid').innerHTML = html;

      document.getElementById('qProductGrid').innerHTML = filtered.map(i => `
        <div class="prod-card" onclick="addQuoteItem('${i.code}')">
          <div class="prod-qty-tag">Qty: ${i.stock.toFixed(2)}</div>
          <div class="prod-name">${i.name}</div>
          <div class="prod-price">Sale: Rs.${i.retail.toFixed(2)}</div>
        </div>
      `).join('');
    }

    function renderAll() {
      const fmt = n => 'Rs.' + Number(n).toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
      document.getElementById('dashTodaySales').textContent = fmt(db.todaySales);
      document.getElementById('dashTodayPaid').textContent = fmt(db.todayPaid);
      document.getElementById('dashTodayReturn').textContent = fmt(db.todayReturn);
      document.getElementById('dashMonthSales').textContent = fmt(db.monthSales);
      document.getElementById('dashMonthPaid').textContent = fmt(db.monthPaid);
      document.getElementById('dashMonthReturn').textContent = fmt(db.monthReturn);
      document.getElementById('dashPurchaseCount').textContent = db.purchaseCount;
      document.getElementById('dashSalesCount').textContent = db.salesCount;

      document.getElementById('dashStockBody').innerHTML = db.items.slice(0, 5).map((it, idx) => `
        <tr><td>${idx + 1}</td><td>${it.name}</td><td>None</td><td>None</td><td>${it.stock.toFixed(2)}</td></tr>
      `).join('');

      document.getElementById('itemsBody').innerHTML = db.items.map(it => `
        <tr><td>${it.code}</td><td>${it.name}</td><td>Rs.${it.retail.toFixed(2)}</td><td>Rs.${it.wholesale.toFixed(2)}</td><td>${it.stock}</td></tr>
      `).join('');

      const slTotal = db.sales.reduce((a, b) => a + b.total, 0);
      const slPaid = db.sales.reduce((a, b) => a + b.paid, 0);
      document.getElementById('slCount').textContent = db.sales.length;
      document.getElementById('slAmount').textContent = fmt(slTotal);
      document.getElementById('slPaid').textContent = fmt(slPaid);

      document.getElementById('salesListRows').innerHTML = db.sales.length === 0
        ? '<tr><td colspan="10" style="text-align:center;color:#6b7280;">No data available in table</td></tr>'
        : db.sales.map(s => `
            <tr><td>${s.date}</td><td>${s.code}</td><td>${s.status}</td><td>${s.ref}</td><td>${s.cust}</td><td>Rs.${s.total.toFixed(2)}</td><td>Rs.${s.paid.toFixed(2)}</td><td>Rs.${s.due.toFixed(2)}</td><td>${s.payStatus}</td><td>${s.by}</td></tr>
          `).join('');

      const retSum = db.returns.reduce((a, b) => a + b.total, 0);
      document.getElementById('srlCount').textContent = db.returns.length;
      document.getElementById('srlAmt').textContent = fmt(retSum);
      document.getElementById('salesReturnsRows').innerHTML = db.returns.length === 0
        ? '<tr><td colspan="7" style="text-align:center;color:#6b7280;">No data available in table</td></tr>'
        : db.returns.map(r => `
            <tr><td>${r.date}</td><td>${r.salesCode}</td><td>${r.retCode}</td><td>${r.status}</td><td>${r.ref}</td><td>${r.cust}</td><td>Rs.${r.total.toFixed(2)}</td></tr>
          `).join('');

      document.getElementById('qListBody').innerHTML = db.quotations.length === 0
        ? '<tr><td colspan="6" style="text-align:center;color:#6b7280;">No quotations saved yet</td></tr>'
        : db.quotations.map(q => `
            <tr><td>${q.date}</td><td>${q.code}</td><td>${q.ref}</td><td>${q.cust}</td><td>Rs.${q.total.toFixed(2)}</td><td>${q.by}</td></tr>
          `).join('');

      renderProductGrid();
      renderPosCart();
      renderQuoteCart();
      renderReturnCart();
      renderGrn();
    }
  </script>
</body>
</html>
