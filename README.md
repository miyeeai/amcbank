MyeeBank AMC Feature Snapshot
A single-file HTML application for managing a small Asset Management Company. ~223 KB, runs entirely in the browser, with localStorage persistence and Google Drive sync.

1. Overview
Dashboard — Real-time KPIs: Total AUM, Investment Holdings value, Scheme Cash balance, Unrealised P&L. Per-scheme snapshot table (investments, cash, AUM, NAV). Asset allocation across all schemes. Pending payout alert banner.
MIS Analytics — Top investors by current value, Top-5 concentration %, KYC funnel status, asset class distribution, monthly inflow/outflow trend, scheme performance scoreboard.

2. Investor Management
Investors (KYC Master) — Full KYC profile: Name, PAN, Aadhar, DOB, Photo upload, Mobile, Email, complete Address. Bank details (Bank/Account/IFSC/Branch/Type). Nominee details. Risk profile, income bracket, occupation. Auto-generated folio numbers (MYE00001 format). Search by name/PAN/folio/mobile.
Transactions (Subscriptions/Redemptions) — Subscription (NFO), Additional, Redemption, Switch In/Out. Auto-unit calculation (Amount ÷ NAV). Scheme capacity check — blocks subscriptions exceeding target fund size. Cash shortfall check — flags redemptions exceeding scheme cash, queues them as pending. Investor holding check — blocks redemption of more units than held. Live preview panels showing available capacity / available cash / investor's holding.
Investor Passbook — Per-investor consolidated view across all schemes. Running unit balance per scheme. P&L per scheme with current value vs invested.
Statement of Account — Print-ready (browser Print → Save as PDF). MyeeBank branded header with investor KYC block and bank mandate. Scheme-wise transaction ledger with running balance. Closing Balance & Valuation block (uses latest NAV with source label — Snapshot or Live). Consolidated Portfolio Summary. Statement-date USD→INR FX rate shown for transparency.
Investor Reports (6 tabs) —

Portfolio Holding — units, avg cost, latest NAV, invested, current value, return %
Asset Allocation — dual view: by scheme + look-through by asset class
Capital Gains — FIFO lot-matching for realised gains, STCG (<12 months) vs LTCG (≥12 months), with full lot details + unrealised gains
Transaction History — chronological across all schemes
Performance Summary — first investment date, days held, absolute & annualised return
Look-Through — proportional ownership of every underlying instrument


3. Fund Operations
Schemes (Closed-End Funds) — Code, name, objective, launch date, maturity date, target fund size, face value, management fee %, exit load %, per-scheme statement-date FX rate, status (NFO/Active/Matured/Closed). Capacity columns: Target | Subscribed | Available | % Subscribed. Reset button (clear all activity, keep scheme) and Delete button (cascade delete with confirmation showing record counts).
Scheme Holdings — Asset-class-aware: Indian Equity, US Equity (avg cost in USD + FX rate at purchase + current LTP in USD), Mutual Funds (with ISIN), Bonds (coupon + maturity), Fixed Deposits (principal + interest rate + current accrued value). Per-row Buy / Sell / Edit / Delete buttons. Auto-creates corresponding BUY trade on Add Holding (with cash impact preview), preventing the NAV inflation bug.
Scheme Cash Ledger — Per-scheme running balance ledger. Auto-tracked debits and credits: subscriptions (credit), redemptions (debit), buys (debit), sells (credit), dividends/interest (credit), expenses (debit), manual adjustments. KPI cards: Total Inflows, Total Outflows, Current Cash Balance, Total AUM. Filterable by scheme.
Portfolio Trades — Chronological history of all Buy/Sell/Dividend/Interest events. Realised gain per sale (cost basis vs sale price, with FX handling for US stocks). Filterable by scheme and trade type.
Pending Payouts — Queue of redemptions where the AMC owes cash but hasn't transferred yet. Cash Gap Analysis per scheme (pending payouts vs cash available vs shortfall) with "SELL ASSETS NEEDED" badge when gap exists. Mark Paid button after actual bank transfer. Shows investor bank details inline for the payout.
LTP / Price Master — Update Last Traded Price for every instrument. Bulk-update USD→INR FX rate across all schemes. Shows which schemes hold each instrument.
NAV Computation — Live NAV table: Investments MV | Scheme Cash | Total AUM | Units Issued | NAV/Unit | Face Value | Return %. Daily snapshot mechanism with date selector. NAV history log. Click ▼ Reconcile on any scheme to expand a full step-by-step reconciliation: (+) Subscriptions − Redemptions − Buys + Sells + Income − Expenses ± Adjustments = Expected Cash → matched against Actual Cash. Automatic "abnormal NAV" warnings with diagnostic guidance.

4. AMC Financials
AMC P&L — Income (Management Fee, Performance Fee, Advisory Income, Subscription Fee, Exit Load, Other) and Expenses (Salaries, Rent, Audit & Compliance, Technology, Marketing, Legal, Travel, Office, Bank Charges, Other). Category roll-up. Period totals with net profit/loss display.
Balance Sheet — Dual-entity view:

Scheme Trust Balance Sheet (top): Assets = Investment Holdings by asset class + Scheme Cash by scheme. Liabilities = Investor Unit Capital by scheme + Reserves & Surplus (unrealised gains) + Current Liabilities (pending payouts). Green "✓ Balanced" or red "⚠ Unbalanced" badge with diagnostic message.
AMC Entity Balance Sheet (bottom): The AMC company's own books — retained earnings from fees less operating expenses. Legally correct separation: scheme assets belong to the Trust, not the AMC.


5. System
Data Management — Full JSON backup/restore with confirmation. CSV exports per module: Investors (full KYC + bank + nominee), Transactions (with names resolved), Holdings (with cost/MV/P&L/FX), NAV History. Storage status KPIs showing record counts. Sample data loader. Reset All Data option.
Google Drive Sync — One-time OAuth Client ID setup. Sign in with Google → app auto-creates a dedicated folder. Manual "Backup Now" button. Auto-Sync toggle (every 5 minutes while tab is open). Lists existing backups with Restore and Delete buttons. Activity log with timestamps. Top-bar indicator showing last sync date.
AMC Settings — AMC profile: name, registration number, PAN, GSTIN, contact, email, address, default USD→INR FX rate, branding.

Cross-cutting Features
Persistence — All data stored in browser's localStorage (myeebank_amc_v1 key). Survives browser refresh and tab close.
Backup safety — Top-bar Backup/Restore quick-access buttons on every page. Drive sync indicator showing last successful sync.
Branding — Deep emerald (#0b7a4b) + gold accent. Bank-grade visual language. Light theme as requested.
Validation guards — Scheme capacity check (target size limit), investor unit balance check (no redemption beyond holding), scheme cash check (warns on insufficient cash, allows pending payout), NAV drift warning (flags >50% deviation from face value).
Audit trail — Every cash movement creates a ledger entry. Every asset transaction creates a portfolio trade record with realised gain. Every NAV snapshot is timestamped. Every Drive sync is logged.
Print support — Statement of Account and Investor Reports use print-aware CSS (sidebar/topbar hidden, clean PDF output via browser Print → Save as PDF).
