<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MUHYISSUNNA LIBRARY</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap');

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        :root {
            --primary: #1a1a2e;
            --secondary: #16213e;
            --accent: #0f3460;
            --highlight: #e94560;
            --success: #00b894;
            --danger: #e74c3c;
            --warning: #fdcb6e;
            --light: #f0f2f5;
            --gradient1: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --gradient2: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            --gradient3: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            --gradient4: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            --gradient5: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
        }

        body {
            background: var(--light);
            min-height: 100vh;
            overflow-x: hidden;
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(40px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-40px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes fadeInLeft {
            from { opacity: 0; transform: translateX(-40px); }
            to { opacity: 1; transform: translateX(0); }
        }
        @keyframes fadeInRight {
            from { opacity: 0; transform: translateX(40px); }
            to { opacity: 1; transform: translateX(0); }
        }
        @keyframes scaleIn {
            from { opacity: 0; transform: scale(0.8); }
            to { opacity: 1; transform: scale(1); }
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }
        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        @keyframes ripple {
            0% { transform: scale(0); opacity: 1; }
            100% { transform: scale(4); opacity: 0; }
        }
        @keyframes bounceIn {
            0% { opacity: 0; transform: scale(0.3); }
            50% { opacity: 1; transform: scale(1.05); }
            70% { transform: scale(0.9); }
            100% { transform: scale(1); }
        }
        @keyframes slideInStagger {
            from { opacity: 0; transform: translateX(-30px); }
            to { opacity: 1; transform: translateX(0); }
        }
        @keyframes bounce {
            0%, 80%, 100% { transform: scale(0.8); opacity: 0.5; }
            40% { transform: scale(1.2); opacity: 1; }
        }
        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.2); opacity: 0.7; }
        }

        .animate-fadeInUp { animation: fadeInUp 0.6s ease forwards; }
        .animate-fadeInDown { animation: fadeInDown 0.6s ease forwards; }
        .animate-fadeInLeft { animation: fadeInLeft 0.6s ease forwards; }
        .animate-fadeInRight { animation: fadeInRight 0.6s ease forwards; }
        .animate-scaleIn { animation: scaleIn 0.5s ease forwards; }
        .animate-bounceIn { animation: bounceIn 0.8s ease forwards; }

        /* ===== FIREBASE LOADING ===== */
        .firebase-loading {
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: linear-gradient(135deg, #1a1a2e, #0f3460);
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            z-index: 99999;
        }
        .firebase-loading .loading-icon {
            font-size: 70px;
            animation: float 1.5s ease-in-out infinite;
            margin-bottom: 20px;
        }
        .firebase-loading h2 {
            color: white;
            font-size: 22px;
            font-weight: 700;
            margin-bottom: 8px;
            letter-spacing: 1px;
        }
        .firebase-loading p {
            color: rgba(255,255,255,0.6);
            font-size: 14px;
            margin-bottom: 25px;
        }
        .loading-dots {
            display: inline-flex;
            gap: 8px;
        }
        .loading-dots span {
            width: 12px; height: 12px;
            background: #667eea;
            border-radius: 50%;
            animation: bounce 1.4s ease-in-out infinite;
        }
        .loading-dots span:nth-child(2) { animation-delay: 0.2s; }
        .loading-dots span:nth-child(3) { animation-delay: 0.4s; }

        /* ===== LOGIN PAGE ===== */
        .login-container {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: url('https://images.unsplash.com/photo-1507842217343-583bb7270b66?w=1920&q=80') center/cover no-repeat;
            position: relative;
        }
        .login-container::before {
            content: '';
            position: absolute;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: rgba(26, 26, 46, 0.6);
            backdrop-filter: blur(8px);
        }
        .login-box {
            background: rgba(255,255,255,0.95);
            border-radius: 24px;
            padding: 50px 40px;
            width: 450px;
            box-shadow: 0 25px 80px rgba(0,0,0,0.4);
            text-align: center;
            position: relative;
            z-index: 2;
            animation: bounceIn 0.8s ease;
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255,255,255,0.3);
        }
        .login-box .logo {
            font-size: 70px;
            margin-bottom: 10px;
            animation: float 3s ease-in-out infinite;
        }
        .login-box h1 {
            color: var(--primary);
            font-size: 24px;
            font-weight: 800;
            letter-spacing: 1px;
        }
        .login-box .subtitle {
            color: #888;
            font-size: 13px;
            margin-bottom: 8px;
        }
        .login-box .incharge {
            color: var(--accent);
            font-size: 12px;
            font-weight: 600;
            margin-bottom: 25px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .input-group {
            position: relative;
            margin-bottom: 18px;
            text-align: left;
        }
        .input-group label {
            display: block;
            font-size: 13px;
            font-weight: 600;
            color: var(--primary);
            margin-bottom: 6px;
        }
        .input-group input, .input-group select {
            width: 100%;
            padding: 14px 18px;
            border: 2px solid #e8e8e8;
            border-radius: 14px;
            font-size: 15px;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            outline: none;
            background: #fafafa;
        }
        .input-group input:focus, .input-group select:focus {
            border-color: #667eea;
            box-shadow: 0 0 0 4px rgba(102,126,234,0.15);
            background: white;
            transform: translateY(-1px);
        }
        .login-btn {
            width: 100%;
            padding: 15px;
            background: var(--gradient1);
            background-size: 200% 200%;
            animation: gradientShift 3s ease infinite;
            color: white;
            border: none;
            border-radius: 14px;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            margin-top: 10px;
            letter-spacing: 0.5px;
        }
        .login-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(102,126,234,0.5);
        }
        .login-error {
            color: var(--danger);
            font-size: 13px;
            margin-top: 10px;
            display: none;
            animation: fadeInUp 0.3s ease;
        }

        /* ===== QUOTE OVERLAY ===== */
        .quote-overlay {
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            flex-direction: column;
        }
        .quote-overlay.show { display: flex; }
        .quote-box {
            text-align: center;
            max-width: 700px;
            padding: 40px;
            animation: scaleIn 0.8s ease;
        }
        .quote-box .quote-icon {
            font-size: 80px;
            margin-bottom: 20px;
            animation: float 2s ease-in-out infinite;
        }
        .quote-box .quote-text {
            color: white;
            font-size: 22px;
            line-height: 1.8;
            font-weight: 300;
            font-style: italic;
            margin-bottom: 15px;
        }
        .quote-box .quote-text strong { color: #667eea; font-weight: 700; }
        .quote-box .quote-text .bloom { color: #43e97b; font-weight: 700; }
        .quote-box .quote-text .bend { color: #e94560; font-weight: 700; }
        .quote-progress {
            width: 300px; height: 4px;
            background: rgba(255,255,255,0.1);
            border-radius: 10px;
            margin-top: 30px;
            overflow: hidden;
        }
        .quote-progress-bar {
            height: 100%;
            background: var(--gradient1);
            border-radius: 10px;
            width: 0%;
            transition: width 4s linear;
        }
        .quote-skip {
            margin-top: 20px;
            color: rgba(255,255,255,0.5);
            font-size: 13px;
            cursor: pointer;
            transition: color 0.3s;
        }
        .quote-skip:hover { color: white; }

        /* ===== MAIN APP ===== */
        .app-container { display: none; }

        /* Navbar */
        .navbar {
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
            padding: 0 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 4px 20px rgba(0,0,0,0.2);
            position: sticky;
            top: 0;
            z-index: 1000;
            height: 70px;
            animation: fadeInDown 0.5s ease;
        }
        .navbar-brand {
            display: flex;
            align-items: center;
            gap: 12px;
        }
        .navbar-brand .brand-icon {
            font-size: 32px;
            animation: float 3s ease-in-out infinite;
        }
        .navbar-brand h2 {
            color: white;
            font-size: 20px;
            font-weight: 700;
            letter-spacing: 1px;
        }
        .navbar-brand h2 span { font-weight: 300; opacity: 0.8; }
        .navbar-right {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        .navbar-right .incharge-badge {
            background: rgba(255,255,255,0.1);
            color: rgba(255,255,255,0.8);
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 11px;
            font-weight: 500;
        }

        /* Firebase Status */
        .firebase-status {
            display: flex;
            align-items: center;
            gap: 6px;
            background: rgba(255,255,255,0.1);
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 11px;
            color: white;
            font-weight: 500;
        }
        .status-dot {
            width: 8px; height: 8px;
            border-radius: 50%;
            background: #00b894;
            animation: pulse 2s infinite;
        }
        .status-dot.offline {
            background: #e94560;
            animation: none;
        }

        .logout-btn {
            background: rgba(233,69,96,0.2);
            color: #e94560;
            border: 2px solid rgba(233,69,96,0.3);
            padding: 8px 20px;
            border-radius: 12px;
            cursor: pointer;
            font-size: 13px;
            font-weight: 600;
            transition: all 0.3s;
        }
        .logout-btn:hover {
            background: #e94560;
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(233,69,96,0.3);
        }

        /* Sidebar */
        .main-wrapper {
            display: flex;
            min-height: calc(100vh - 70px);
        }
        .sidebar {
            width: 270px;
            background: white;
            box-shadow: 4px 0 15px rgba(0,0,0,0.05);
            padding: 15px 0;
            animation: fadeInLeft 0.5s ease;
            overflow-y: auto;
        }
        .sidebar-header {
            padding: 15px 25px 20px;
            border-bottom: 1px solid #f0f0f0;
            margin-bottom: 10px;
        }
        .sidebar-header .library-badge {
            background: var(--gradient1);
            color: white;
            padding: 8px 16px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: 600;
            display: inline-block;
        }
        .sidebar-menu { list-style: none; }
        .sidebar-menu li {
            padding: 13px 25px;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4,0,0.2,1);
            font-size: 14px;
            color: #666;
            display: flex;
            align-items: center;
            gap: 12px;
            border-left: 4px solid transparent;
            margin: 2px 0;
            position: relative;
            overflow: hidden;
        }
        .sidebar-menu li::before {
            content: '';
            position: absolute;
            left: 0; top: 0;
            width: 0; height: 100%;
            background: linear-gradient(90deg, rgba(102,126,234,0.08), transparent);
            transition: width 0.3s;
        }
        .sidebar-menu li:hover::before,
        .sidebar-menu li.active::before { width: 100%; }
        .sidebar-menu li:hover,
        .sidebar-menu li.active {
            color: #667eea;
            border-left-color: #667eea;
        }
        .sidebar-menu li .icon {
            font-size: 20px;
            width: 30px;
            text-align: center;
            position: relative;
            z-index: 1;
        }
        .sidebar-menu li .menu-text {
            position: relative;
            z-index: 1;
            font-weight: 500;
        }

        /* Content */
        .content {
            flex: 1;
            padding: 30px;
            background: #f5f7fa;
            animation: fadeInRight 0.5s ease;
        }
        .section { display: none; }
        .section.active {
            display: block;
            animation: fadeInUp 0.4s ease;
        }
        .section-title {
            font-size: 28px;
            color: var(--primary);
            margin-bottom: 25px;
            font-weight: 800;
            position: relative;
            display: inline-block;
        }
        .section-title::after {
            content: '';
            position: absolute;
            bottom: -8px; left: 0;
            width: 60px; height: 4px;
            background: var(--gradient1);
            border-radius: 2px;
        }

        /* Dashboard Cards */
        .dashboard-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px,1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        .card {
            background: white;
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.05);
            transition: all 0.4s cubic-bezier(0.4,0,0.2,1);
            position: relative;
            overflow: hidden;
            cursor: pointer;
        }
        .card::before {
            content: '';
            position: absolute;
            top: 0; right: 0;
            width: 120px; height: 120px;
            border-radius: 50%;
            opacity: 0.1;
            transform: translate(30px,-30px);
            transition: all 0.3s;
        }
        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.12);
        }
        .card:hover::before { transform: translate(20px,-20px) scale(1.2); }
        .card.total-books { border-left: 5px solid #667eea; }
        .card.total-books::before { background: #667eea; }
        .card.available-books { border-left: 5px solid #00b894; }
        .card.available-books::before { background: #00b894; }
        .card.issued-books { border-left: 5px solid #e94560; }
        .card.issued-books::before { background: #e94560; }
        .card.total-leaders { border-left: 5px solid #fdcb6e; }
        .card.total-leaders::before { background: #fdcb6e; }
        .card .card-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
        }
        .card .card-icon { font-size: 45px; position: relative; z-index: 1; }
        .card .card-number {
            font-size: 38px;
            font-weight: 800;
            color: var(--primary);
            margin-top: 10px;
            position: relative;
            z-index: 1;
        }
        .card .card-label {
            font-size: 13px;
            color: #999;
            margin-top: 4px;
            font-weight: 500;
        }
        .card .card-click-hint {
            font-size: 11px;
            color: #bbb;
            margin-top: 8px;
            font-style: italic;
        }

        /* Dashboard Search */
        .dashboard-search {
            background: white;
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.05);
            margin-bottom: 25px;
        }
        .dashboard-search h3 { margin-bottom: 15px; color: var(--primary); font-weight: 700; }
        .search-wrapper { display: flex; gap: 10px; }
        .search-wrapper input {
            flex: 1;
            padding: 14px 20px;
            border: 2px solid #e8e8e8;
            border-radius: 14px;
            font-size: 14px;
            outline: none;
            transition: all 0.3s;
        }
        .search-wrapper input:focus {
            border-color: #667eea;
            box-shadow: 0 0 0 4px rgba(102,126,234,0.1);
        }
        .search-wrapper button {
            padding: 14px 25px;
            background: var(--gradient1);
            color: white;
            border: none;
            border-radius: 14px;
            cursor: pointer;
            font-weight: 600;
            font-size: 14px;
            transition: all 0.3s;
            white-space: nowrap;
        }
        .search-wrapper button:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(102,126,234,0.4);
        }
        .search-result-box {
            margin-top: 15px;
            padding: 20px;
            background: #f8f9ff;
            border-radius: 14px;
            display: none;
            animation: fadeInUp 0.3s ease;
            border: 2px solid #e8ecff;
        }
        .search-result-box.show { display: block; }
        .search-result-box .book-info {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-bottom: 15px;
        }
        .search-result-box .info-item {
            padding: 10px 15px;
            background: white;
            border-radius: 10px;
            font-size: 13px;
        }
        .search-result-box .info-item .info-label {
            color: #999;
            font-size: 11px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
        .search-result-box .info-item .info-value {
            color: var(--primary);
            font-weight: 700;
            font-size: 15px;
            margin-top: 2px;
        }

        /* Forms */
        .form-container {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.05);
            max-width: 650px;
            margin-bottom: 25px;
            animation: fadeInUp 0.5s ease;
        }
        .form-container h3 {
            font-size: 20px;
            color: var(--primary);
            margin-bottom: 20px;
            padding-bottom: 12px;
            border-bottom: 2px solid #f0f0f0;
            font-weight: 700;
        }
        .form-row {
            display: flex;
            gap: 15px;
            margin-bottom: 15px;
        }
        .form-row .input-group { flex: 1; }
        select {
            width: 100%;
            padding: 14px 18px;
            border: 2px solid #e8e8e8;
            border-radius: 14px;
            font-size: 15px;
            outline: none;
            background: #fafafa;
            cursor: pointer;
            transition: all 0.3s;
        }
        select:focus {
            border-color: #667eea;
            box-shadow: 0 0 0 4px rgba(102,126,234,0.1);
            background: white;
        }

        /* Buttons */
        .btn {
            padding: 12px 25px;
            border: none;
            border-radius: 12px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4,0,0.2,1);
            position: relative;
            overflow: hidden;
        }
        .btn::after {
            content: '';
            position: absolute;
            inset: 0;
            background: rgba(255,255,255,0.1);
            transform: translateX(-100%);
            transition: transform 0.3s;
        }
        .btn:hover::after { transform: translateX(0); }
        .btn:hover { transform: translateY(-2px); }
        .btn-primary { background: var(--gradient1); color: white; box-shadow: 0 4px 15px rgba(102,126,234,0.3); }
        .btn-primary:hover { box-shadow: 0 8px 25px rgba(102,126,234,0.5); }
        .btn-success { background: linear-gradient(135deg,#43e97b,#38f9d7); color: white; }
        .btn-danger { background: linear-gradient(135deg,#e94560,#ff6b6b); color: white; }
        .btn-warning { background: linear-gradient(135deg,#f093fb,#f5576c); color: white; }
        .btn-info { background: linear-gradient(135deg,#4facfe,#00f2fe); color: white; }
        .btn-return { background: linear-gradient(135deg,#a18cd1,#fbc2eb); color: white; }
        .btn-sm { padding: 7px 14px; font-size: 12px; border-radius: 8px; }

        /* Tables */
        .table-container {
            background: white;
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.05);
            overflow-x: auto;
            animation: fadeInUp 0.5s ease 0.1s both;
        }
        .table-container h3 { font-size: 18px; color: var(--primary); margin-bottom: 15px; font-weight: 700; }
        table { width: 100%; border-collapse: collapse; }
        table thead { background: var(--gradient1); }
        table th {
            padding: 14px 16px;
            text-align: left;
            font-size: 12px;
            font-weight: 700;
            color: white;
            text-transform: uppercase;
            letter-spacing: 0.8px;
        }
        table th:first-child { border-radius: 12px 0 0 0; }
        table th:last-child { border-radius: 0 12px 0 0; }
        table td {
            padding: 13px 16px;
            border-bottom: 1px solid #f5f5f5;
            font-size: 14px;
            color: #555;
        }
        table tbody tr { transition: all 0.2s; }
        table tbody tr:hover { background: #f8f9ff; }

        /* Status badges */
        .status-available {
            background: linear-gradient(135deg,#e8f5e9,#c8e6c9);
            color: #27ae60;
            padding: 5px 14px;
            border-radius: 20px;
            font-size: 11px;
            font-weight: 700;
            display: inline-block;
        }
        .status-taken {
            background: linear-gradient(135deg,#ffeef0,#ffcdd2);
            color: #e74c3c;
            padding: 5px 14px;
            border-radius: 20px;
            font-size: 11px;
            font-weight: 700;
            display: inline-block;
        }
        .status-issued {
            background: linear-gradient(135deg,#fff3e0,#ffe0b2);
            color: #f39c12;
            padding: 5px 14px;
            border-radius: 20px;
            font-size: 11px;
            font-weight: 700;
            display: inline-block;
        }
        .status-returned {
            background: linear-gradient(135deg,#e8f5e9,#c8e6c9);
            color: #00b894;
            padding: 5px 14px;
            border-radius: 20px;
            font-size: 11px;
            font-weight: 700;
            display: inline-block;
        }

        /* Search results dropdown */
        .search-results {
            background: white;
            border-radius: 14px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.15);
            max-height: 200px;
            overflow-y: auto;
            display: none;
            position: absolute;
            width: 100%;
            z-index: 10;
            border: 2px solid #e8ecff;
        }
        .search-results .result-item {
            padding: 12px 18px;
            cursor: pointer;
            border-bottom: 1px solid #f5f5f5;
            font-size: 14px;
            transition: all 0.2s;
        }
        .search-results .result-item:hover {
            background: linear-gradient(90deg,#f0f3ff,white);
            padding-left: 22px;
        }

        /* Issue Form */
        .issue-form-container {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.05);
            margin-bottom: 25px;
        }
        .issue-form-container h3 {
            margin-bottom: 20px;
            color: var(--primary);
            padding-bottom: 12px;
            border-bottom: 2px solid #f0f0f0;
            font-weight: 700;
        }

        /* Checkbox */
        .checkbox-container {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 15px;
        }
        .checkbox-container input[type="checkbox"] {
            width: 22px; height: 22px;
            accent-color: #667eea;
            cursor: pointer;
        }
        .checkbox-container label { font-size: 14px; color: #555; cursor: pointer; }

        /* PDF Cards */
        .pdf-section {
            display: grid;
            grid-template-columns: repeat(auto-fit,minmax(280px,1fr));
            gap: 20px;
        }
        .pdf-card {
            background: white;
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.05);
            text-align: center;
            transition: all 0.3s;
            border: 2px solid transparent;
        }
        .pdf-card:hover {
            transform: translateY(-5px);
            border-color: #667eea;
            box-shadow: 0 10px 30px rgba(102,126,234,0.15);
        }
        .pdf-card .leader-icon { font-size: 50px; margin-bottom: 10px; }
        .pdf-card h4 { color: var(--primary); margin-bottom: 3px; font-size: 16px; }
        .pdf-card .class-badge {
            display: inline-block;
            background: var(--gradient1);
            color: white;
            padding: 3px 12px;
            border-radius: 15px;
            font-size: 11px;
            font-weight: 600;
            margin-bottom: 10px;
        }
        .pdf-card .stats { color: #666; font-size: 13px; margin-bottom: 15px; }

        /* History Tabs */
        .history-tabs {
            display: flex;
            gap: 8px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        .history-tab {
            padding: 10px 20px;
            background: white;
            border: 2px solid #e8e8e8;
            border-radius: 12px;
            cursor: pointer;
            font-size: 13px;
            font-weight: 600;
            color: #666;
            transition: all 0.3s;
        }
        .history-tab:hover, .history-tab.active {
            background: var(--gradient1);
            color: white;
            border-color: transparent;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102,126,234,0.3);
        }

        /* Activity List */
        .activity-list { list-style: none; }
        .activity-list li {
            padding: 14px 18px;
            border-left: 4px solid #667eea;
            margin-bottom: 10px;
            background: linear-gradient(90deg,#f8f9ff,white);
            border-radius: 0 12px 12px 0;
            font-size: 14px;
            color: #555;
            transition: all 0.2s;
        }
        .activity-list li:hover {
            padding-left: 22px;
            background: linear-gradient(90deg,#f0f3ff,white);
        }
        .activity-list li .time { font-size: 12px; color: #bbb; margin-top: 4px; }

        .empty-state {
            text-align: center;
            padding: 50px 20px;
            color: #bbb;
        }
        .empty-state .empty-icon { font-size: 70px; margin-bottom: 15px; opacity: 0.5; }
        .empty-state p { font-size: 16px; }

        /* Modal */
        .modal-overlay {
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: rgba(0,0,0,0.6);
            backdrop-filter: blur(5px);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 2000;
        }
        .modal-overlay.show { display: flex; }
        .modal-content {
            background: white;
            border-radius: 20px;
            padding: 30px;
            width: 700px;
            max-width: 92%;
            max-height: 85vh;
            overflow-y: auto;
            box-shadow: 0 25px 80px rgba(0,0,0,0.3);
            animation: bounceIn 0.5s ease;
        }
        .modal-content h3 { margin-bottom: 20px; color: var(--primary); font-weight: 700; }
        .modal-close {
            float: right;
            font-size: 28px;
            cursor: pointer;
            color: #ccc;
            transition: all 0.3s;
            width: 40px; height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
        }
        .modal-close:hover {
            color: var(--danger);
            background: #fff0f0;
            transform: rotate(90deg);
        }

        /* Footer */
        footer {
            background: linear-gradient(135deg,#1a1a2e 0%,#16213e 50%,#0f3460 100%);
            color: white;
            text-align: center;
            padding: 25px;
            font-size: 13px;
        }
        footer .footer-content {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }
        footer .dev-name {
            font-weight: 700;
            background: var(--gradient1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        footer .incharge-info { font-size: 11px; color: rgba(255,255,255,0.5); margin-top: 5px; }

        /* Notification */
        .notification {
            position: fixed;
            top: 20px; right: 20px;
            padding: 16px 28px;
            border-radius: 14px;
            color: white;
            font-size: 14px;
            font-weight: 600;
            z-index: 9999;
            transform: translateX(500px);
            transition: all 0.5s cubic-bezier(0.68,-0.55,0.265,1.55);
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
        }
        .notification.show { transform: translateX(0); }
        .notification.success { background: linear-gradient(135deg,#00b894,#55efc4); }
        .notification.error { background: linear-gradient(135deg,#e94560,#ff6b6b); }
        .notification.info { background: linear-gradient(135deg,#667eea,#764ba2); }

        .stagger-1 { animation-delay: 0.1s; }
        .stagger-2 { animation-delay: 0.2s; }
        .stagger-3 { animation-delay: 0.3s; }
        .stagger-4 { animation-delay: 0.4s; }

        /* Mobile */
        @media (max-width: 768px) {
            .sidebar {
                display: none;
                position: fixed;
                top: 70px; left: 0;
                height: calc(100vh - 70px);
                z-index: 500;
                width: 260px;
            }
            .sidebar.mobile-open { display: block; animation: fadeInLeft 0.3s ease; }
            .mobile-menu-btn { display: flex !important; }
            .content { padding: 15px; }
            .dashboard-cards { grid-template-columns: 1fr 1fr; gap: 12px; }
            .form-row { flex-direction: column; }
            .login-box { width: 92%; padding: 35px 25px; }
            .navbar-right .incharge-badge { display: none; }
            .firebase-status { display: none; }
            .history-tabs { overflow-x: auto; flex-wrap: nowrap; padding-bottom: 5px; }
            .search-wrapper { flex-direction: column; }
            .card .card-number { font-size: 28px; }
        }

        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: white;
            font-size: 26px;
            cursor: pointer;
            align-items: center;
            justify-content: center;
            width: 40px; height: 40px;
        }

        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #f1f1f1; }
        ::-webkit-scrollbar-thumb { background: #c0c0c0; border-radius: 3px; }
        ::-webkit-scrollbar-thumb:hover { background: #999; }

        .modal-table { width: 100%; border-collapse: collapse; margin-top: 10px; }
        .modal-table th {
            background: var(--gradient1);
            color: white;
            padding: 10px 14px;
            font-size: 12px;
            text-transform: uppercase;
        }
        .modal-table td { padding: 10px 14px; border-bottom: 1px solid #f0f0f0; font-size: 13px; }
        .modal-table tbody tr:hover { background: #f8f9ff; }
    </style>
</head>
<body>

    <!-- FIREBASE LOADING SCREEN -->
    <div class="firebase-loading" id="firebaseLoading">
        <div class="loading-icon">🔥</div>
        <h2>MUHYISSUNNA LIBRARY</h2>
        <p>Connecting to Firebase Realtime Database...</p>
        <div class="loading-dots">
            <span></span><span></span><span></span>
        </div>
    </div>

    <!-- NOTIFICATION -->
    <div class="notification" id="notification"></div>

    <!-- QUOTE OVERLAY -->
    <div class="quote-overlay" id="quoteOverlay">
        <div class="quote-box">
            <div class="quote-icon">📖</div>
            <p class="quote-text">
                "You will grow whether you read or not;<br>
                If you read, you will <span class="bloom">bloom</span> 🌸;<br>
                if you don't read, you will <span class="bend">bend</span> 🥀"
            </p>
            <div class="quote-progress">
                <div class="quote-progress-bar" id="quoteProgressBar"></div>
            </div>
            <p class="quote-skip" onclick="skipQuote()">Click to continue →</p>
        </div>
    </div>

    <!-- LOGIN PAGE -->
    <div class="login-container" id="loginPage" style="display:none;">
        <div class="login-box">
            <div class="logo">📚</div>
            <h1>MUHYISSUNNA LIBRARY</h1>
            <p class="subtitle">Digital Library Management System</p>
            <p class="incharge">Library In Charge: MUHAMMED SWALIH K</p>
            <div class="input-group">
                <label>👤 Username</label>
                <input type="text" id="username" placeholder="Enter username" autocomplete="off">
            </div>
            <div class="input-group">
                <label>🔒 Password</label>
                <input type="password" id="password" placeholder="Enter password">
            </div>
            <button class="login-btn" onclick="login()">🔐 Sign In</button>
            <p class="login-error" id="loginError">❌ Invalid username or password!</p>
        </div>
    </div>

    <!-- MAIN APPLICATION -->
    <div class="app-container" id="appContainer">

        <!-- Navbar -->
        <nav class="navbar">
            <div class="navbar-brand">
                <button class="mobile-menu-btn" onclick="toggleMobileMenu()">☰</button>
                <span class="brand-icon">📚</span>
                <h2>MUHYISSUNNA <span>LIBRARY</span></h2>
            </div>
            <div class="navbar-right">
                <div class="firebase-status" id="firebaseStatus">
                    <div class="status-dot" id="statusDot"></div>
                    <span id="statusText">🔥 Firebase Live</span>
                </div>
                <span class="incharge-badge">👤 In Charge: Muhammed Swalih K</span>
                <button class="logout-btn" onclick="logout()">🚪 Logout</button>
            </div>
        </nav>

        <div class="main-wrapper">
            <!-- Sidebar -->
            <div class="sidebar" id="sidebar">
                <div class="sidebar-header">
                    <span class="library-badge">📚 MUHYISSUNNA</span>
                </div>
                <ul class="sidebar-menu">
                    <li class="active" onclick="showSection('dashboard',this)">
                        <span class="icon">📊</span><span class="menu-text">Dashboard</span>
                    </li>
                    <li onclick="showSection('classLeaders',this)">
                        <span class="icon">👥</span><span class="menu-text">Class Leaders</span>
                    </li>
                    <li onclick="showSection('books',this)">
                        <span class="icon">📖</span><span class="menu-text">Manage Books</span>
                    </li>
                    <li onclick="showSection('issueBook',this)">
                        <span class="icon">📤</span><span class="menu-text">Issue Book</span>
                    </li>
                    <li onclick="showSection('returnBook',this)">
                        <span class="icon">📥</span><span class="menu-text">Return Book</span>
                    </li>
                    <li onclick="showSection('reports',this)">
                        <span class="icon">📋</span><span class="menu-text">Reports & PDF</span>
                    </li>
                    <li onclick="showSection('history',this)">
                        <span class="icon">📜</span><span class="menu-text">History</span>
                    </li>
                </ul>
            </div>

            <!-- Content -->
            <div class="content">

                <!-- DASHBOARD -->
                <div class="section active" id="dashboard">
                    <h2 class="section-title">📊 Dashboard</h2>
                    <div class="dashboard-cards">
                        <div class="card total-books animate-fadeInUp stagger-1" onclick="showAllBooksModal()">
                            <div class="card-header"><div class="card-icon">📚</div></div>
                            <div class="card-number" id="totalBooksCount">0</div>
                            <div class="card-label">Total Books</div>
                            <div class="card-click-hint">👆 Click to view all books</div>
                        </div>
                        <div class="card available-books animate-fadeInUp stagger-2">
                            <div class="card-header"><div class="card-icon">✅</div></div>
                            <div class="card-number" id="availableBooksCount">0</div>
                            <div class="card-label">Available Books</div>
                        </div>
                        <div class="card issued-books animate-fadeInUp stagger-3">
                            <div class="card-header"><div class="card-icon">📤</div></div>
                            <div class="card-number" id="issuedBooksCount">0</div>
                            <div class="card-label">Books Issued</div>
                        </div>
                        <div class="card total-leaders animate-fadeInUp stagger-4">
                            <div class="card-header"><div class="card-icon">👥</div></div>
                            <div class="card-number" id="totalLeadersCount">0</div>
                            <div class="card-label">Class Leaders</div>
                        </div>
                    </div>

                    <div class="dashboard-search">
                        <h3>🔍 Search Book Details</h3>
                        <p style="color:#999;font-size:13px;margin-bottom:12px;">Search by book number or name to check availability</p>
                        <div class="search-wrapper">
                            <input type="text" id="dashboardSearchInput" placeholder="Enter book number or book name...">
                            <button onclick="dashboardSearch()">🔍 Search</button>
                        </div>
                        <div class="search-result-box" id="dashboardSearchResult"></div>
                    </div>

                    <div class="table-container">
                        <h3>📋 Recent Activity</h3>
                        <ul class="activity-list" id="recentActivity">
                            <div class="empty-state">
                                <div class="empty-icon">📭</div>
                                <p>No recent activity</p>
                            </div>
                        </ul>
                    </div>
                </div>

                <!-- CLASS LEADERS -->
                <div class="section" id="classLeaders">
                    <h2 class="section-title">👥 Class Leaders</h2>
                    <div class="form-container">
                        <h3>➕ Add Class Leader</h3>
                        <div class="form-row">
                            <div class="input-group">
                                <label>📝 Class Name</label>
                                <select id="className">
                                    <option value="">Select Class</option>
                                    <option>Class 1</option><option>Class 2</option>
                                    <option>Class 3</option><option>Class 4</option>
                                    <option>Class 5</option><option>Class 6</option>
                                    <option>Class 7</option><option>Class 8</option>
                                </select>
                            </div>
                            <div class="input-group">
                                <label>👤 Leader Name</label>
                                <input type="text" id="leaderName" placeholder="Enter leader name">
                            </div>
                        </div>
                        <button class="btn btn-primary" onclick="addLeader()">➕ Add Leader</button>
                    </div>
                    <div class="table-container">
                        <h3>📋 All Class Leaders</h3>
                        <table>
                            <thead>
                                <tr>
                                    <th>#</th><th>Class</th><th>Leader Name</th>
                                    <th>Books Taken</th><th>Actions</th>
                                </tr>
                            </thead>
                            <tbody id="leadersTable"></tbody>
                        </table>
                    </div>
                </div>

                <!-- MANAGE BOOKS -->
                <div class="section" id="books">
                    <h2 class="section-title">📖 Manage Books</h2>
                    <div class="form-container">
                        <h3>➕ Add New Book</h3>
                        <div class="form-row">
                            <div class="input-group">
                                <label>🔢 Book Number</label>
                                <input type="number" id="bookNumber" placeholder="Enter book number">
                            </div>
                            <div class="input-group">
                                <label>📖 Book Name</label>
                                <input type="text" id="bookName" placeholder="Enter book name">
                            </div>
                        </div>
                        <div class="form-row">
                            <div class="input-group">
                                <label>📦 Total Copies</label>
                                <input type="number" id="bookCopies" placeholder="Number of copies" value="1" min="1">
                            </div>
                            <div class="input-group">
                                <label>📂 Category (Optional)</label>
                                <input type="text" id="bookCategory" placeholder="e.g., Science, History">
                            </div>
                        </div>
                        <div class="checkbox-container">
                            <input type="checkbox" id="bookAvailable" checked>
                            <label for="bookAvailable">✅ Book is Available for Issue</label>
                        </div>
                        <button class="btn btn-primary" onclick="addBook()">➕ Add Book</button>
                    </div>
                    <div class="table-container">
                        <h3>📚 All Books</h3>
                        <div style="margin-bottom:15px;">
                            <input type="text" id="bookSearchInput"
                                placeholder="🔍 Search books by name, number or category..."
                                style="width:100%;padding:14px 20px;border:2px solid #e8e8e8;border-radius:14px;font-size:14px;outline:none;"
                                oninput="filterBooks()">
                        </div>
                        <table>
                            <thead>
                                <tr>
                                    <th>Book No.</th><th>Book Name</th><th>Category</th>
                                    <th>Total</th><th>Available</th><th>Status</th><th>Actions</th>
                                </tr>
                            </thead>
                            <tbody id="booksTable"></tbody>
                        </table>
                    </div>
                </div>

                <!-- ISSUE BOOK -->
                <div class="section" id="issueBook">
                    <h2 class="section-title">📤 Issue Book</h2>
                    <div class="issue-form-container">
                        <h3>📤 Issue a Book to Class Leader</h3>
                        <div class="form-row">
                            <div class="input-group" style="position:relative;">
                                <label>🔍 Search Leader</label>
                                <input type="text" id="issueLeaderSearch" placeholder="Type leader name..." oninput="searchLeader()">
                                <div class="search-results" id="leaderSearchResults"></div>
                            </div>
                            <div class="input-group">
                                <label>👤 Or Select Leader</label>
                                <select id="issueLeaderSelect">
                                    <option value="">Select Leader</option>
                                </select>
                            </div>
                        </div>
                        <div class="form-row">
                            <div class="input-group" style="position:relative;">
                                <label>🔍 Search Book</label>
                                <input type="text" id="issueBookSearch" placeholder="Type book name or number..." oninput="searchBookIssue()">
                                <div class="search-results" id="bookSearchResults"></div>
                            </div>
                            <div class="input-group">
                                <label>📖 Or Select Book</label>
                                <select id="issueBookSelect">
                                    <option value="">Select Book</option>
                                </select>
                            </div>
                        </div>
                        <div class="form-row">
                            <div class="input-group">
                                <label>📅 Issue Date</label>
                                <input type="date" id="issueDate">
                            </div>
                            <div class="input-group">
                                <label>📝 Notes (Optional)</label>
                                <input type="text" id="issueNotes" placeholder="Any notes...">
                            </div>
                        </div>
                        <button class="btn btn-primary" onclick="issueBookAction()">📤 Issue Book</button>
                    </div>
                    <div class="table-container">
                        <h3>📋 Currently Issued Books</h3>
                        <table>
                            <thead>
                                <tr>
                                    <th>#</th><th>Leader</th><th>Class</th>
                                    <th>Book Name</th><th>Book No.</th><th>Issue Date</th><th>Actions</th>
                                </tr>
                            </thead>
                            <tbody id="issuedBooksTable"></tbody>
                        </table>
                    </div>
                </div>

                <!-- RETURN BOOK -->
                <div class="section" id="returnBook">
                    <h2 class="section-title">📥 Return Book</h2>
                    <div class="issue-form-container">
                        <h3>📥 Return a Book</h3>
                        <div class="form-row">
                            <div class="input-group">
                                <label>📖 Select Issued Book to Return</label>
                                <select id="returnBookSelect">
                                    <option value="">Select issued book</option>
                                </select>
                            </div>
                            <div class="input-group">
                                <label>📅 Return Date</label>
                                <input type="date" id="returnDate">
                            </div>
                        </div>
                        <button class="btn btn-return" onclick="returnBookAction()">📥 Return Book</button>
                    </div>
                    <div class="table-container">
                        <h3>📋 Return History</h3>
                        <table>
                            <thead>
                                <tr>
                                    <th>#</th><th>Leader</th><th>Class</th>
                                    <th>Book Name</th><th>Issue Date</th><th>Return Date</th>
                                </tr>
                            </thead>
                            <tbody id="returnHistoryTable"></tbody>
                        </table>
                    </div>
                </div>

                <!-- REPORTS -->
                <div class="section" id="reports">
                    <h2 class="section-title">📋 Reports & PDF</h2>
                    <div class="form-container" style="max-width:100%;">
                        <h3>📥 Download Report by Class Leader</h3>
                        <p style="color:#999;font-size:13px;margin-bottom:20px;">Click download on any leader card to get their PDF report</p>
                        <div class="pdf-section" id="pdfCards"></div>
                    </div>
                    <div class="form-container" style="max-width:100%;margin-top:20px;">
                        <h3>📊 Download Full Library Report</h3>
                        <button class="btn btn-primary" onclick="downloadFullReport()" style="margin-top:10px;">
                            📥 Download Complete Library Report (PDF)
                        </button>
                    </div>
                </div>

                <!-- HISTORY -->
                <div class="section" id="history">
                    <h2 class="section-title">📜 History by Class</h2>
                    <div class="history-tabs" id="historyTabs">
                        <div class="history-tab active" onclick="showHistoryTab('all',this)">📊 All Classes</div>
                    </div>
                    <div class="table-container">
                        <h3 id="historyTableTitle">📋 All Classes - Book Transactions</h3>
                        <table>
                            <thead>
                                <tr>
                                    <th>#</th><th>Type</th><th>Leader</th><th>Class</th>
                                    <th>Book</th><th>Book No.</th><th>Date</th><th>Notes</th>
                                </tr>
                            </thead>
                            <tbody id="historyTable"></tbody>
                        </table>
                    </div>
                </div>

            </div>
        </div>

        <footer>
            <div class="footer-content">
                <span>© 2024 MUHYISSUNNA Library Management System</span>
                <span>|</span>
                <span>Developed by <span class="dev-name">Swalih Kodumudi</span></span>
                <span>|</span>
                <span>🔥 Powered by Firebase Realtime Database</span>
            </div>
            <p class="incharge-info">Library In Charge: Muhammed Swalih K</p>
        </footer>
    </div>

    <!-- MODAL -->
    <div class="modal-overlay" id="modalOverlay" onclick="closeModalOutside(event)">
        <div class="modal-content" id="modalContent"></div>
    </div>

    <!-- ====================================================== -->
    <!-- 🔥 FIREBASE MODULAR v10 - type="module"                -->
    <!-- ====================================================== -->
    <script type="module">

        // ── Firebase imports ──────────────────────────────────
        import { initializeApp }
            from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
        import {
            getDatabase, ref, set, push, remove, onValue, get
        } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";

        // ── Your Firebase Config ──────────────────────────────
        const firebaseConfig = {
            apiKey: "AIzaSyC0rOgJ7MQRClSuK_JJbLBeFpYpA6o2EL0",
            authDomain: "madrasa-a0430.firebaseapp.com",
            databaseURL: "https://madrasa-a0430-default-rtdb.firebaseio.com",
            projectId: "madrasa-a0430",
            storageBucket: "madrasa-a0430.firebasestorage.app",
            messagingSenderId: "906400661056",
            appId: "1:906400661056:web:f3c91ab43da230fe1c69a5",
            measurementId: "G-VGJD3N2DN8"
        };

        // ── Initialize ────────────────────────────────────────
        const app  = initializeApp(firebaseConfig);
        const db   = getDatabase(app);

        // ── In-Memory Cache ───────────────────────────────────
        // All data is fetched from Firebase and stored here.
        // UI always reads from cache; Firebase listeners keep it fresh.
        const cache = {
            books        : [],
            leaders      : [],
            issuedBooks  : [],
            returnHistory: [],
            history      : []
        };

        // ── Loading tracker ───────────────────────────────────
        let loadedCount  = 0;
        const TOTAL_KEYS = 5;

        function markLoaded() {
            loadedCount++;
            if (loadedCount >= TOTAL_KEYS) {
                document.getElementById('firebaseLoading').style.display = 'none';
                document.getElementById('loginPage').style.display = 'flex';
            }
        }

        // ── Helper: object → sorted array ─────────────────────
        function toArray(val) {
            if (!val) return [];
            return Object.values(val);
        }

        // ══════════════════════════════════════════════════════
        // 📡 REALTIME LISTENERS
        // Each listener fires immediately with current data,
        // then again whenever Firebase data changes.
        // ══════════════════════════════════════════════════════

        onValue(ref(db, 'books'), snap => {
            cache.books = toArray(snap.val());
            markLoaded();
            refreshCurrentSection();
        });

        onValue(ref(db, 'leaders'), snap => {
            cache.leaders = toArray(snap.val());
            markLoaded();
            refreshCurrentSection();
        });

        onValue(ref(db, 'issuedBooks'), snap => {
            cache.issuedBooks = toArray(snap.val());
            markLoaded();
            refreshCurrentSection();
        });

        onValue(ref(db, 'returnHistory'), snap => {
            cache.returnHistory = toArray(snap.val());
            markLoaded();
            refreshCurrentSection();
        });

        onValue(ref(db, 'history'), snap => {
            cache.history = toArray(snap.val());
            markLoaded();
            refreshCurrentSection();
        });

        // ── Online / Offline indicator ────────────────────────
        onValue(ref(db, '.info/connected'), snap => {
            const online = snap.val() === true;
            const dot    = document.getElementById('statusDot');
            const txt    = document.getElementById('statusText');
            if (!dot) return;
            if (online) {
                dot.classList.remove('offline');
                txt.textContent = '🔥 Firebase Live';
            } else {
                dot.classList.add('offline');
                txt.textContent = '⚠️ Offline';
            }
        });

        // ══════════════════════════════════════════════════════
        // 🗄️ FIREBASE WRITE HELPERS
        // ══════════════════════════════════════════════════════

        function fbSave(collection, item) {
            // Use item.id as the Firebase key
            return set(ref(db, `${collection}/${item.id}`), item);
        }

        function fbDelete(collection, id) {
            return remove(ref(db, `${collection}/${id}`));
        }

        // ══════════════════════════════════════════════════════
        // 🔄 REFRESH CURRENT SECTION
        // Called whenever Firebase pushes new data
        // ══════════════════════════════════════════════════════

        function refreshCurrentSection() {
            const active = document.querySelector('.section.active');
            if (!active) return;
            switch (active.id) {
                case 'dashboard'  : updateDashboard(); break;
                case 'classLeaders': renderLeaders(); break;
                case 'books'      : renderBooks(); break;
                case 'issueBook'  : updateIssueDropdowns(); renderIssuedBooks(); break;
                case 'returnBook' : updateReturnDropdown(); renderReturnHistory(); break;
                case 'reports'    : renderPdfCards(); break;
                case 'history'    : buildHistoryTabs();
                    showHistoryTab('all', document.querySelector('.history-tab')); break;
            }
        }

        // ══════════════════════════════════════════════════════
        // 🔔 NOTIFICATION
        // ══════════════════════════════════════════════════════

        function showNotification(msg, type) {
            const n = document.getElementById('notification');
            n.textContent = msg;
            n.className   = `notification ${type} show`;
            setTimeout(() => n.classList.remove('show'), 3500);
        }

        // ══════════════════════════════════════════════════════
        // 🔐 LOGIN / LOGOUT
        // ══════════════════════════════════════════════════════

        function login() {
            const u = document.getElementById('username').value.trim();
            const p = document.getElementById('password').value.trim();

            if (u === 'library' && p === 'muhyilibrary26') {
                document.getElementById('loginPage').style.display  = 'none';
                document.getElementById('loginError').style.display = 'none';

                const overlay = document.getElementById('quoteOverlay');
                overlay.classList.add('show');
                setTimeout(() => {
                    document.getElementById('quoteProgressBar').style.width = '100%';
                }, 100);
                setTimeout(skipQuote, 4500);
            } else {
                document.getElementById('loginError').style.display = 'block';
                showNotification('Invalid username or password!', 'error');
            }
        }

        function skipQuote() {
            document.getElementById('quoteOverlay').classList.remove('show');
            document.getElementById('appContainer').style.display = 'block';
            updateDashboard();
            showNotification('Welcome to MUHYISSUNNA Library! 📚', 'success');
        }

        function logout() {
            if (!confirm('Are you sure you want to logout?')) return;
            document.getElementById('appContainer').style.display = 'none';
            document.getElementById('loginPage').style.display    = 'flex';
            document.getElementById('username').value = '';
            document.getElementById('password').value = '';
            showNotification('Logged out successfully!', 'info');
        }

        // ══════════════════════════════════════════════════════
        // 🧭 NAVIGATION
        // ══════════════════════════════════════════════════════

        function showSection(id, el) {
            document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
            document.getElementById(id).classList.add('active');
            document.querySelectorAll('.sidebar-menu li').forEach(li => li.classList.remove('active'));
            if (el) el.classList.add('active');
            refreshCurrentSection();
            document.getElementById('sidebar').classList.remove('mobile-open');
        }

        function toggleMobileMenu() {
            document.getElementById('sidebar').classList.toggle('mobile-open');
        }

        // ══════════════════════════════════════════════════════
        // 📊 DASHBOARD
        // ══════════════════════════════════════════════════════

        function updateDashboard() {
            const books       = cache.books;
            const leaders     = cache.leaders;
            const issuedBooks = cache.issuedBooks;
            const history     = cache.history;

            const totalCopies = books.reduce((s, b) => s + parseInt(b.copies || 0), 0);

            document.getElementById('totalBooksCount').textContent     = totalCopies;
            document.getElementById('availableBooksCount').textContent  = totalCopies - issuedBooks.length;
            document.getElementById('issuedBooksCount').textContent     = issuedBooks.length;
            document.getElementById('totalLeadersCount').textContent    = leaders.length;

            const list = document.getElementById('recentActivity');
            if (history.length === 0) {
                list.innerHTML = '<div class="empty-state"><div class="empty-icon">📭</div><p>No recent activity yet</p></div>';
            } else {
                list.innerHTML = history.slice(-10).reverse().map(h => `
                    <li>
                        ${h.type === 'issue' ? '📤' : '📥'}
                        <strong>${h.leaderName}</strong> (${h.className}) —
                        ${h.type === 'issue' ? 'took' : 'returned'}
                        "<strong>${h.bookName}</strong>"
                        <div class="time">📅 ${h.date}</div>
                    </li>
                `).join('');
            }
        }

        // ── Dashboard Search ──────────────────────────────────
        function dashboardSearch() {
            const q   = document.getElementById('dashboardSearchInput').value.trim().toLowerCase();
            const box = document.getElementById('dashboardSearchResult');

            if (!q) { showNotification('Please enter a search term!', 'error'); return; }

            const found = cache.books.filter(b =>
                b.name.toLowerCase().includes(q) || b.number.toString().includes(q)
            );

            if (found.length === 0) {
                box.innerHTML = '<div style="text-align:center;padding:20px;color:#999;">❌ No books found</div>';
                box.classList.add('show');
                return;
            }

            let html = '';
            found.forEach(book => {
                const issued    = cache.issuedBooks.filter(ib => ib.bookId === book.id);
                const available = book.copies - issued.length;
                html += `
                    <div style="margin-bottom:20px;padding-bottom:20px;border-bottom:2px solid #f0f0f0;">
                        <h4 style="margin-bottom:10px;">📖 ${book.name}
                            <span style="color:#999;font-size:13px;">(#${book.number})</span></h4>
                        <div class="book-info">
                            <div class="info-item">
                                <div class="info-label">Category</div>
                                <div class="info-value">${book.category}</div>
                            </div>
                            <div class="info-item">
                                <div class="info-label">Total Copies</div>
                                <div class="info-value">${book.copies}</div>
                            </div>
                            <div class="info-item">
                                <div class="info-label">Available</div>
                                <div class="info-value" style="color:${available > 0 ? '#00b894' : '#e94560'}">
                                    ${available}
                                </div>
                            </div>
                            <div class="info-item">
                                <div class="info-label">Status</div>
                                <div class="info-value">
                                    <span class="status-${available > 0 ? 'available' : 'taken'}">
                                        ${available > 0 ? 'Available' : 'All Taken'}
                                    </span>
                                </div>
                            </div>
                        </div>
                `;
                if (issued.length > 0) {
                    html += `<div><strong style="font-size:13px;color:#e94560;">📤 Taken by:</strong>
                        <ul style="margin-top:8px;list-style:none;">`;
                    issued.forEach(ib => {
                        html += `<li style="padding:8px 14px;background:#fff5f5;border-radius:10px;
                            margin-bottom:5px;font-size:13px;border-left:3px solid #e94560;">
                            👤 <strong>${ib.leaderName}</strong> (${ib.className}) — since ${ib.issueDate}
                        </li>`;
                    });
                    html += '</ul></div>';
                } else {
                    html += '<p style="color:#00b894;font-size:13px;margin-top:8px;">✅ Not taken by anyone currently.</p>';
                }
                html += '</div>';
            });
            box.innerHTML = html;
            box.classList.add('show');
        }

        // ══════════════════════════════════════════════════════
        // 📚 ALL BOOKS MODAL
        // ══════════════════════════════════════════════════════

        function showAllBooksModal() {
            const books       = cache.books;
            const issuedBooks = cache.issuedBooks;
            let html = `
                <span class="modal-close" onclick="closeModal()">✕</span>
                <h3>📚 All Books in Library</h3>
                <p style="color:#999;font-size:13px;margin-bottom:15px;">
                    Total unique titles: ${books.length}
                </p>
            `;
            if (books.length === 0) {
                html += '<div class="empty-state"><div class="empty-icon">📚</div><p>No books added yet</p></div>';
            } else {
                html += `
                    <div style="margin-bottom:12px;">
                        <input type="text" id="modalBookSearch" placeholder="🔍 Search books..."
                            style="width:100%;padding:12px 16px;border:2px solid #e8e8e8;
                                   border-radius:12px;outline:none;font-size:14px;"
                            oninput="filterModalBooks()">
                    </div>
                    <table class="modal-table" id="modalBooksTable">
                        <thead><tr>
                            <th>No.</th><th>Book Name</th><th>Category</th>
                            <th>Copies</th><th>Available</th><th>Status</th>
                        </tr></thead>
                        <tbody>
                `;
                books.forEach(book => {
                    const ic  = issuedBooks.filter(ib => ib.bookId === book.id).length;
                    const av  = book.copies - ic;
                    const ok  = av > 0 && book.available;
                    html += `
                        <tr>
                            <td><strong>#${book.number}</strong></td>
                            <td>${book.name}</td>
                            <td>${book.category}</td>
                            <td>${book.copies}</td>
                            <td>${av}</td>
                            <td><span class="status-${ok ? 'available' : 'taken'}">${ok ? 'Available' : 'Taken'}</span></td>
                        </tr>
                    `;
                });
                html += '</tbody></table>';
            }
            document.getElementById('modalContent').innerHTML = html;
            document.getElementById('modalOverlay').classList.add('show');
        }

        function filterModalBooks() {
            const q    = document.getElementById('modalBookSearch').value.toLowerCase();
            const rows = document.querySelectorAll('#modalBooksTable tbody tr');
            rows.forEach(r => {
                r.style.display = r.textContent.toLowerCase().includes(q) ? '' : 'none';
            });
        }

        function closeModal() {
            document.getElementById('modalOverlay').classList.remove('show');
        }

        function closeModalOutside(e) {
            if (e.target === document.getElementById('modalOverlay')) closeModal();
        }

        // ══════════════════════════════════════════════════════
        // 👥 CLASS LEADERS
        // ══════════════════════════════════════════════════════

        function addLeader() {
            const className  = document.getElementById('className').value;
            const leaderName = document.getElementById('leaderName').value.trim();

            if (!className || !leaderName) {
                showNotification('Please fill all fields!', 'error'); return;
            }
            if (cache.leaders.find(l => l.className === className)) {
                showNotification('Leader already exists for ' + className + '!', 'error'); return;
            }

            const newLeader = { id: Date.now(), className, leaderName };

            fbSave('leaders', newLeader)
                .then(() => {
                    document.getElementById('className').value  = '';
                    document.getElementById('leaderName').value = '';
                    addHistory('add_leader', leaderName, className, 'Leader Added',
                        new Date().toLocaleDateString(), 'New leader registered');
                    showNotification(`Leader "${leaderName}" added! ✅`, 'success');
                })
                .catch(e => showNotification('Error: ' + e.message, 'error'));
        }

        function renderLeaders() {
            const leaders     = cache.leaders;
            const issuedBooks = cache.issuedBooks;
            const tbody       = document.getElementById('leadersTable');

            if (leaders.length === 0) {
                tbody.innerHTML = '<tr><td colspan="5"><div class="empty-state"><div class="empty-icon">👥</div><p>No leaders added yet</p></div></td></tr>';
                return;
            }

            tbody.innerHTML = [...leaders]
                .sort((a, b) => a.className.localeCompare(b.className))
                .map((l, i) => {
                    const taken = issuedBooks.filter(ib => ib.leaderId === l.id).length;
                    return `
                        <tr style="animation:slideInStagger 0.3s ease ${i*0.05}s both;">
                            <td>${i + 1}</td>
                            <td><strong>${l.className}</strong></td>
                            <td>👤 ${l.leaderName}</td>
                            <td><span class="status-${taken > 0 ? 'taken' : 'available'}">
                                ${taken} book${taken !== 1 ? 's' : ''}
                            </span></td>
                            <td>
                                <button class="btn btn-danger btn-sm"
                                    onclick="deleteLeader(${l.id})">🗑️ Delete</button>
                            </td>
                        </tr>
                    `;
                }).join('');
        }

        function deleteLeader(id) {
            if (!confirm('Delete this leader?')) return;
            if (cache.issuedBooks.find(ib => ib.leaderId === id)) {
                showNotification('Cannot delete leader with issued books!', 'error'); return;
            }
            fbDelete('leaders', id)
                .then(() => showNotification('Leader deleted! 🗑️', 'success'))
                .catch(e => showNotification('Error: ' + e.message, 'error'));
        }

        // ══════════════════════════════════════════════════════
        // 📖 BOOKS
        // ══════════════════════════════════════════════════════

        function addBook() {
            const bookNumber   = document.getElementById('bookNumber').value.trim();
            const bookName     = document.getElementById('bookName').value.trim();
            const bookCopies   = parseInt(document.getElementById('bookCopies').value) || 1;
            const bookCategory = document.getElementById('bookCategory').value.trim();
            const bookAvailable= document.getElementById('bookAvailable').checked;

            if (!bookNumber || !bookName) {
                showNotification('Please enter book number and name!', 'error'); return;
            }
            if (cache.books.find(b => b.number == bookNumber)) {
                showNotification(`Book #${bookNumber} already exists!`, 'error'); return;
            }

            const newBook = {
                id      : Date.now(),
                number  : bookNumber,
                name    : bookName,
                copies  : bookCopies,
                category: bookCategory || 'General',
                available: bookAvailable
            };

            fbSave('books', newBook)
                .then(() => {
                    document.getElementById('bookNumber').value    = '';
                    document.getElementById('bookName').value      = '';
                    document.getElementById('bookCopies').value    = '1';
                    document.getElementById('bookCategory').value  = '';
                    document.getElementById('bookAvailable').checked = true;
                    showNotification(`Book "${bookName}" added! 📖`, 'success');
                })
                .catch(e => showNotification('Error: ' + e.message, 'error'));
        }

        function renderBooks() {
            const books       = cache.books;
            const issuedBooks = cache.issuedBooks;
            const tbody       = document.getElementById('booksTable');

            if (books.length === 0) {
                tbody.innerHTML = '<tr><td colspan="7"><div class="empty-state"><div class="empty-icon">📚</div><p>No books added yet</p></div></td></tr>';
                return;
            }

            tbody.innerHTML = books.map((b, i) => {
                const ic  = issuedBooks.filter(ib => ib.bookId === b.id).length;
                const av  = b.copies - ic;
                const ok  = av > 0 && b.available;
                return `
                    <tr style="animation:slideInStagger 0.3s ease ${i*0.03}s both;">
                        <td><strong>#${b.number}</strong></td>
                        <td>${b.name}</td>
                        <td>${b.category}</td>
                        <td>${b.copies}</td>
                        <td><strong style="color:${ok ? '#00b894' : '#e94560'}">${av}</strong></td>
                        <td><span class="status-${ok ? 'available' : 'taken'}">${ok ? 'Available' : 'Unavailable'}</span></td>
                        <td><button class="btn btn-danger btn-sm" onclick="deleteBook(${b.id})">🗑️</button></td>
                    </tr>
                `;
            }).join('');
        }

        function filterBooks() {
            const q           = document.getElementById('bookSearchInput').value.toLowerCase();
            const issuedBooks = cache.issuedBooks;
            const tbody       = document.getElementById('booksTable');

            const filtered = cache.books.filter(b =>
                b.name.toLowerCase().includes(q) ||
                b.number.toString().includes(q)  ||
                b.category.toLowerCase().includes(q)
            );

            if (filtered.length === 0) {
                tbody.innerHTML = '<tr><td colspan="7" style="text-align:center;padding:30px;color:#999;">❌ No books found</td></tr>';
                return;
            }

            tbody.innerHTML = filtered.map(b => {
                const ic = issuedBooks.filter(ib => ib.bookId === b.id).length;
                const av = b.copies - ic;
                const ok = av > 0 && b.available;
                return `
                    <tr>
                        <td><strong>#${b.number}</strong></td>
                        <td>${b.name}</td>
                        <td>${b.category}</td>
                        <td>${b.copies}</td>
                        <td><strong style="color:${ok ? '#00b894' : '#e94560'}">${av}</strong></td>
                        <td><span class="status-${ok ? 'available' : 'taken'}">${ok ? 'Available' : 'Unavailable'}</span></td>
                        <td><button class="btn btn-danger btn-sm" onclick="deleteBook(${b.id})">🗑️</button></td>
                    </tr>
                `;
            }).join('');
        }

        function deleteBook(id) {
            if (!confirm('Delete this book?')) return;
            if (cache.issuedBooks.find(ib => ib.bookId === id)) {
                showNotification('Cannot delete book that is currently issued!', 'error'); return;
            }
            fbDelete('books', id)
                .then(() => showNotification('Book deleted! 🗑️', 'success'))
                .catch(e => showNotification('Error: ' + e.message, 'error'));
        }

        // ══════════════════════════════════════════════════════
        // 📤 ISSUE BOOK
        // ══════════════════════════════════════════════════════

        function updateIssueDropdowns() {
            const leaders     = cache.leaders;
            const books       = cache.books;
            const issuedBooks = cache.issuedBooks;

            const lSel = document.getElementById('issueLeaderSelect');
            lSel.innerHTML = '<option value="">Select Leader</option>';
            [...leaders].sort((a, b) => a.className.localeCompare(b.className)).forEach(l => {
                lSel.innerHTML += `<option value="${l.id}">👤 ${l.leaderName} (${l.className})</option>`;
            });

            const bSel = document.getElementById('issueBookSelect');
            bSel.innerHTML = '<option value="">Select Book</option>';
            books.forEach(b => {
                const ic = issuedBooks.filter(ib => ib.bookId === b.id).length;
                const av = b.copies - ic;
                if (av > 0 && b.available) {
                    bSel.innerHTML += `<option value="${b.id}">📖 #${b.number} - ${b.name} (${av} left)</option>`;
                }
            });

            document.getElementById('issueDate').value = new Date().toISOString().split('T')[0];
        }

        function searchLeader() {
            const q      = document.getElementById('issueLeaderSearch').value.toLowerCase();
            const resDiv = document.getElementById('leaderSearchResults');
            if (!q) { resDiv.style.display = 'none'; return; }

            const filtered = cache.leaders.filter(l => l.leaderName.toLowerCase().includes(q));
            if (filtered.length === 0) { resDiv.style.display = 'none'; return; }

            resDiv.style.display = 'block';
            resDiv.innerHTML = filtered.map(l => `
                <div class="result-item"
                    onclick="selectLeader(${l.id},'${l.leaderName.replace(/'/g,"\\'")}')">
                    👤 ${l.leaderName}
                    <span style="color:#999;font-size:12px;">(${l.className})</span>
                </div>
            `).join('');
        }

        function selectLeader(id, name) {
            document.getElementById('issueLeaderSelect').value  = id;
            document.getElementById('issueLeaderSearch').value  = name;
            document.getElementById('leaderSearchResults').style.display = 'none';
        }

        function searchBookIssue() {
            const q      = document.getElementById('issueBookSearch').value.toLowerCase();
            const resDiv = document.getElementById('bookSearchResults');
            if (!q) { resDiv.style.display = 'none'; return; }

            const filtered = cache.books.filter(b => {
                const ic = cache.issuedBooks.filter(ib => ib.bookId === b.id).length;
                return (b.name.toLowerCase().includes(q) || b.number.toString().includes(q))
                    && (b.copies - ic) > 0 && b.available;
            });

            if (filtered.length === 0) { resDiv.style.display = 'none'; return; }

            resDiv.style.display = 'block';
            resDiv.innerHTML = filtered.map(b => `
                <div class="result-item"
                    onclick="selectBook(${b.id},'${b.name.replace(/'/g,"\\'")}')">
                    📖 #${b.number} - ${b.name}
                </div>
            `).join('');
        }

        function selectBook(id, name) {
            document.getElementById('issueBookSelect').value   = id;
            document.getElementById('issueBookSearch').value   = name;
            document.getElementById('bookSearchResults').style.display = 'none';
        }

        function issueBookAction() {
            const leaderId  = parseInt(document.getElementById('issueLeaderSelect').value);
            const bookId    = parseInt(document.getElementById('issueBookSelect').value);
            const issueDate = document.getElementById('issueDate').value;
            const notes     = document.getElementById('issueNotes').value.trim();

            if (!leaderId || !bookId || !issueDate) {
                showNotification('Please select leader, book, and date!', 'error'); return;
            }

            const leader = cache.leaders.find(l => l.id === leaderId);
            const book   = cache.books.find(b => b.id === bookId);

            const ic = cache.issuedBooks.filter(ib => ib.bookId === bookId).length;
            if (ic >= book.copies) {
                showNotification('No copies available!', 'error'); return;
            }

            const newIssue = {
                id         : Date.now(),
                leaderId,
                leaderName : leader.leaderName,
                className  : leader.className,
                bookId,
                bookName   : book.name,
                bookNumber : book.number,
                issueDate,
                notes
            };

            fbSave('issuedBooks', newIssue)
                .then(() => {
                    addHistory('issue', leader.leaderName, leader.className,
                        book.name, issueDate, notes || 'Book issued');
                    document.getElementById('issueLeaderSearch').value = '';
                    document.getElementById('issueBookSearch').value   = '';
                    document.getElementById('issueLeaderSelect').value = '';
                    document.getElementById('issueBookSelect').value   = '';
                    document.getElementById('issueNotes').value        = '';
                    showNotification(`📤 "${book.name}" issued to ${leader.leaderName}!`, 'success');
                })
                .catch(e => showNotification('Error: ' + e.message, 'error'));
        }

        function renderIssuedBooks() {
            const issued = cache.issuedBooks;
            const tbody  = document.getElementById('issuedBooksTable');

            if (issued.length === 0) {
                tbody.innerHTML = '<tr><td colspan="7"><div class="empty-state"><div class="empty-icon">📤</div><p>No books currently issued</p></div></td></tr>';
                return;
            }

            tbody.innerHTML = issued.map((ib, i) => `
                <tr style="animation:slideInStagger 0.3s ease ${i*0.05}s both;">
                    <td>${i + 1}</td>
                    <td><strong>👤 ${ib.leaderName}</strong></td>
                    <td>${ib.className}</td>
                    <td>${ib.bookName}</td>
                    <td><strong>#${ib.bookNumber}</strong></td>
                    <td>📅 ${ib.issueDate}</td>
                    <td>
                        <button class="btn btn-return btn-sm"
                            onclick="quickReturn(${ib.id})">📥 Return</button>
                    </td>
                </tr>
            `).join('');
        }

        function quickReturn(id) {
            if (!confirm('Return this book?')) return;
            const book = cache.issuedBooks.find(ib => ib.id === id);
            if (!book) return;

            const returnEntry = { ...book, returnDate: new Date().toISOString().split('T')[0] };

            Promise.all([
                fbSave('returnHistory', returnEntry),
                fbDelete('issuedBooks', id)
            ]).then(() => {
                addHistory('return', book.leaderName, book.className, book.bookName,
                    new Date().toLocaleDateString(), 'Book returned');
                showNotification(`📥 "${book.bookName}" returned!`, 'success');
            }).catch(e => showNotification('Error: ' + e.message, 'error'));
        }

        // ══════════════════════════════════════════════════════
        // 📥 RETURN BOOK
        // ══════════════════════════════════════════════════════

        function updateReturnDropdown() {
            const sel = document.getElementById('returnBookSelect');
            sel.innerHTML = '<option value="">Select issued book</option>';
            cache.issuedBooks.forEach(ib => {
                sel.innerHTML += `
                    <option value="${ib.id}">
                        👤 ${ib.leaderName} → 📖 ${ib.bookName} (#${ib.bookNumber})
                    </option>`;
            });
            document.getElementById('returnDate').value = new Date().toISOString().split('T')[0];
        }

        function returnBookAction() {
            const id         = document.getElementById('returnBookSelect').value;
            const returnDate = document.getElementById('returnDate').value;

            if (!id || !returnDate) {
                showNotification('Please select a book and return date!', 'error'); return;
            }

            const book = cache.issuedBooks.find(ib => ib.id == id);
            if (!book) return;

            const returnEntry = { ...book, returnDate };

            Promise.all([
                fbSave('returnHistory', returnEntry),
                fbDelete('issuedBooks', id)
            ]).then(() => {
                addHistory('return', book.leaderName, book.className, book.bookName,
                    returnDate, 'Book returned');
                showNotification(`📥 "${book.bookName}" returned!`, 'success');
            }).catch(e => showNotification('Error: ' + e.message, 'error'));
        }

        function renderReturnHistory() {
            const hist  = cache.returnHistory;
            const tbody = document.getElementById('returnHistoryTable');

            if (hist.length === 0) {
                tbody.innerHTML = '<tr><td colspan="6"><div class="empty-state"><div class="empty-icon">📥</div><p>No return history yet</p></div></td></tr>';
                return;
            }

            tbody.innerHTML = [...hist].reverse().map((rh, i) => `
                <tr>
                    <td>${i + 1}</td>
                    <td>👤 ${rh.leaderName}</td>
                    <td>${rh.className}</td>
                    <td>${rh.bookName}</td>
                    <td>${rh.issueDate}</td>
                    <td>${rh.returnDate}</td>
                </tr>
            `).join('');
        }

        // ══════════════════════════════════════════════════════
        // 📜 HISTORY
        // ══════════════════════════════════════════════════════

        function addHistory(type, leaderName, className, bookName, date, notes) {
            fbSave('history', { id: Date.now(), type, leaderName, className, bookName, date, notes });
        }

        function buildHistoryTabs() {
            const classes = [...new Set(cache.leaders.map(l => l.className))].sort();
            let html = '<div class="history-tab active" onclick="showHistoryTab(\'all\',this)">📊 All Classes</div>';
            classes.forEach(c => {
                html += `<div class="history-tab" onclick="showHistoryTab('${c}',this)">${c}</div>`;
            });
            document.getElementById('historyTabs').innerHTML = html;
        }

        function showHistoryTab(filter, el) {
            document.querySelectorAll('.history-tab').forEach(t => t.classList.remove('active'));
            if (el) el.classList.add('active');

            const issued   = filter === 'all' ? cache.issuedBooks   : cache.issuedBooks.filter(x => x.className === filter);
            const returned = filter === 'all' ? cache.returnHistory  : cache.returnHistory.filter(x => x.className === filter);

            document.getElementById('historyTableTitle').textContent =
                filter === 'all' ? '📋 All Classes - Book Transactions' : `📋 ${filter} - Book Transactions`;

            let html = '';

            if (issued.length > 0) {
                html += `<tr><td colspan="8" style="background:linear-gradient(90deg,#fff5f5,white);
                    padding:12px 16px;font-weight:700;color:#e94560;font-size:13px;border-left:4px solid #e94560;">
                    📤 Currently Held Books (${issued.length})
                </td></tr>`;
                issued.forEach((ib, i) => {
                    html += `
                        <tr>
                            <td>${i+1}</td>
                            <td><span class="status-issued">📤 Held</span></td>
                            <td>👤 ${ib.leaderName}</td>
                            <td>${ib.className}</td>
                            <td>${ib.bookName}</td>
                            <td>#${ib.bookNumber}</td>
                            <td>${ib.issueDate}</td>
                            <td>Currently with leader</td>
                        </tr>`;
                });
            }

            if (returned.length > 0) {
                html += `<tr><td colspan="8" style="background:linear-gradient(90deg,#f0fff4,white);
                    padding:12px 16px;font-weight:700;color:#00b894;font-size:13px;border-left:4px solid #00b894;">
                    📥 Returned Books (${returned.length})
                </td></tr>`;
                [...returned].reverse().forEach((rh, i) => {
                    html += `
                        <tr>
                            <td>${i+1}</td>
                            <td><span class="status-returned">📥 Returned</span></td>
                            <td>👤 ${rh.leaderName}</td>
                            <td>${rh.className}</td>
                            <td>${rh.bookName}</td>
                            <td>#${rh.bookNumber}</td>
                            <td>${rh.returnDate}</td>
                            <td>Issued: ${rh.issueDate}</td>
                        </tr>`;
                });
            }

            if (!html) {
                html = `<tr><td colspan="8">
                    <div class="empty-state">
                        <div class="empty-icon">📜</div>
                        <p>No transactions for ${filter === 'all' ? 'any class' : filter}</p>
                    </div>
                </td></tr>`;
            }

            document.getElementById('historyTable').innerHTML = html;
        }

        // ══════════════════════════════════════════════════════
        // 📋 REPORTS & PDF
        // ══════════════════════════════════════════════════════

        function renderPdfCards() {
            const leaders       = cache.leaders;
            const issuedBooks   = cache.issuedBooks;
            const returnHistory = cache.returnHistory;
            const container     = document.getElementById('pdfCards');

            if (leaders.length === 0) {
                container.innerHTML = '<div class="empty-state"><div class="empty-icon">👥</div><p>No leaders added yet</p></div>';
                return;
            }

            container.innerHTML = [...leaders]
                .sort((a, b) => a.className.localeCompare(b.className))
                .map((l, i) => {
                    const cur = issuedBooks.filter(ib => ib.leaderId === l.id).length;
                    const ret = returnHistory.filter(rh => rh.leaderId === l.id).length;
                    return `
                        <div class="pdf-card" style="animation:fadeInUp 0.5s ease ${i*0.1}s both;">
                            <div class="leader-icon">👤</div>
                            <h4>${l.leaderName}</h4>
                            <span class="class-badge">${l.className}</span>
                            <div class="stats">
                                📚 Holding: <strong>${cur}</strong> &nbsp;|&nbsp;
                                ✅ Returned: <strong>${ret}</strong> &nbsp;|&nbsp;
                                📊 Total: <strong>${cur + ret}</strong>
                            </div>
                            <button class="btn btn-primary btn-sm"
                                onclick="downloadLeaderPDF(${l.id})">📥 Download PDF</button>
                        </div>
                    `;
                }).join('');
        }

        function downloadLeaderPDF(leaderId) {
            const leader  = cache.leaders.find(l => l.id === leaderId);
            if (!leader) return;
            const current  = cache.issuedBooks.filter(ib => ib.leaderId === leaderId);
            const returned = cache.returnHistory.filter(rh => rh.leaderId === leaderId);

            const css = `
                body{font-family:'Segoe UI',Arial,sans-serif;padding:40px;color:#333;}
                h1{color:#667eea;border-bottom:3px solid #667eea;padding-bottom:12px;}
                h2{color:#1a1a2e;margin-top:30px;}
                table{width:100%;border-collapse:collapse;margin-top:15px;}
                th{background:linear-gradient(135deg,#667eea,#764ba2);color:#fff;
                   padding:12px 14px;text-align:left;font-size:12px;text-transform:uppercase;}
                td{padding:10px 14px;border-bottom:1px solid #eee;font-size:13px;}
                tr:nth-child(even){background:#f8f9ff;}
                .summary{background:#f0f3ff;padding:18px 24px;border-radius:12px;
                         margin:20px 0;border-left:4px solid #667eea;}
                .summary span{font-weight:bold;color:#667eea;font-size:18px;}
                .footer{margin-top:50px;text-align:center;color:#999;font-size:11px;
                        border-top:2px solid #f0f0f0;padding-top:15px;}
                .b{display:inline-block;padding:3px 10px;border-radius:12px;font-size:11px;font-weight:bold;}
                .bh{background:#fff3e0;color:#f39c12;}
                .br{background:#e8f5e9;color:#27ae60;}
            `;

            let html = `<html><head><title>${leader.leaderName} – Report</title>
                <style>${css}</style></head><body>
                <h1>📚 MUHYISSUNNA Library – Book Report</h1>
                <p><strong>Leader:</strong> ${leader.leaderName}</p>
                <p><strong>Class:</strong> ${leader.className}</p>
                <p><strong>Date:</strong> ${new Date().toLocaleDateString()}</p>
                <p><strong>In Charge:</strong> Muhammed Swalih K</p>
                <div class="summary">
                    📊 Holding <span>${current.length}</span> |
                    Returned <span>${returned.length}</span> |
                    Total <span>${current.length + returned.length}</span>
                </div>`;

            if (current.length > 0) {
                html += `<h2>📤 Currently Issued</h2><table>
                    <tr><th>#</th><th>Book No.</th><th>Book Name</th><th>Issue Date</th><th>Status</th><th>Notes</th></tr>
                    ${current.map((b, i) => `
                        <tr><td>${i+1}</td><td>#${b.bookNumber}</td><td>${b.bookName}</td>
                        <td>${b.issueDate}</td>
                        <td><span class="b bh">Held</span></td>
                        <td>${b.notes || '-'}</td></tr>
                    `).join('')}
                </table>`;
            }

            if (returned.length > 0) {
                html += `<h2>📥 Returned Books</h2><table>
                    <tr><th>#</th><th>Book No.</th><th>Book Name</th><th>Issue Date</th><th>Return Date</th><th>Status</th></tr>
                    ${returned.map((b, i) => `
                        <tr><td>${i+1}</td><td>#${b.bookNumber}</td><td>${b.bookName}</td>
                        <td>${b.issueDate}</td><td>${b.returnDate}</td>
                        <td><span class="b br">Returned</span></td></tr>
                    `).join('')}
                </table>`;
            }

            if (!current.length && !returned.length) {
                html += '<p style="text-align:center;color:#999;padding:40px;">No transactions found.</p>';
            }

            html += `<div class="footer">
                <p>© ${new Date().getFullYear()} MUHYISSUNNA Library Management System</p>
                <p>Developed by Swalih Kodumudi | In Charge: Muhammed Swalih K</p>
            </div></body></html>`;

            const w = window.open('', '_blank');
            w.document.write(html);
            w.document.close();
            setTimeout(() => w.print(), 500);
            showNotification(`PDF generated for ${leader.leaderName}! 📥`, 'success');
        }

        function downloadFullReport() {
            const leaders       = cache.leaders;
            const books         = cache.books;
            const issuedBooks   = cache.issuedBooks;
            const returnHistory = cache.returnHistory;

            const totalCopies = books.reduce((s, b) => s + parseInt(b.copies || 0), 0);

            const css = `
                body{font-family:'Segoe UI',Arial,sans-serif;padding:40px;color:#333;}
                h1{color:#667eea;border-bottom:3px solid #667eea;padding-bottom:12px;}
                h2{color:#1a1a2e;margin-top:35px;border-bottom:2px solid #eee;padding-bottom:8px;}
                h3{color:#667eea;margin-top:25px;}
                table{width:100%;border-collapse:collapse;margin-top:12px;}
                th{background:linear-gradient(135deg,#667eea,#764ba2);color:#fff;
                   padding:11px 14px;text-align:left;font-size:11px;text-transform:uppercase;}
                td{padding:9px 14px;border-bottom:1px solid #eee;font-size:12px;}
                tr:nth-child(even){background:#f8f9ff;}
                .sg{display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:15px;margin:20px 0;}
                .si{background:#f0f3ff;padding:18px;border-radius:12px;text-align:center;border-left:4px solid #667eea;}
                .si .num{font-size:30px;font-weight:bold;color:#667eea;}
                .si .lbl{font-size:11px;color:#999;text-transform:uppercase;}
                .footer{margin-top:50px;text-align:center;color:#999;font-size:11px;
                        border-top:2px solid #f0f0f0;padding-top:15px;}
                .cs{margin:25px 0;}
                .ch{background:#f0f3ff;padding:12px 18px;border-radius:10px;
                    border-left:4px solid #667eea;margin-bottom:10px;}
                .b{display:inline-block;padding:2px 8px;border-radius:10px;font-size:10px;font-weight:bold;}
                .bh{background:#fff3e0;color:#f39c12;}
                .br{background:#e8f5e9;color:#27ae60;}
            `;

            let html = `<html><head><title>Full Library Report</title>
                <style>${css}</style></head><body>
                <h1>📚 MUHYISSUNNA Library – Complete Report</h1>
                <p style="color:#666;">Generated: ${new Date().toLocaleString()} | In Charge: Muhammed Swalih K</p>
                <div class="sg">
                    <div class="si"><div class="num">${totalCopies}</div><div class="lbl">Total Books</div></div>
                    <div class="si"><div class="num">${totalCopies - issuedBooks.length}</div><div class="lbl">Available</div></div>
                    <div class="si"><div class="num">${issuedBooks.length}</div><div class="lbl">Issued</div></div>
                    <div class="si"><div class="num">${leaders.length}</div><div class="lbl">Leaders</div></div>
                </div>
                <h2>👥 Class Leaders</h2>
                <table>
                    <tr><th>#</th><th>Class</th><th>Leader</th><th>Held</th><th>Returned</th><th>Total</th></tr>
                    ${[...leaders].sort((a,b) => a.className.localeCompare(b.className)).map((l,i) => {
                        const h = issuedBooks.filter(ib => ib.leaderId === l.id).length;
                        const r = returnHistory.filter(rh => rh.leaderId === l.id).length;
                        return `<tr><td>${i+1}</td><td>${l.className}</td><td>${l.leaderName}</td>
                            <td>${h}</td><td>${r}</td><td>${h+r}</td></tr>`;
                    }).join('')}
                </table>
                <h2>📚 All Books</h2>
                <table>
                    <tr><th>#</th><th>Book No.</th><th>Name</th><th>Category</th><th>Copies</th><th>Available</th></tr>
                    ${books.map((b, i) => {
                        const ic = issuedBooks.filter(ib => ib.bookId === b.id).length;
                        return `<tr><td>${i+1}</td><td>#${b.number}</td><td>${b.name}</td>
                            <td>${b.category}</td><td>${b.copies}</td><td>${b.copies - ic}</td></tr>`;
                    }).join('')}
                </table>
                <h2>📋 Class-wise Details</h2>`;

            const classes = [...new Set(leaders.map(l => l.className))].sort();
            classes.forEach(cls => {
                const clLeaders  = leaders.filter(l => l.className === cls);
                const clIssued   = issuedBooks.filter(ib => ib.className === cls);
                const clReturned = returnHistory.filter(rh => rh.className === cls);

                html += `<div class="cs">
                    <div class="ch"><strong>${cls}</strong> —
                        Leader: ${clLeaders.map(l => l.leaderName).join(', ')} |
                        Holding: ${clIssued.length} | Returned: ${clReturned.length}
                    </div>`;

                if (clIssued.length > 0) {
                    html += `<h3>📤 Currently Held</h3><table>
                        <tr><th>#</th><th>Book</th><th>Book No.</th><th>Leader</th><th>Date</th></tr>
                        ${clIssued.map((ib,i) => `<tr><td>${i+1}</td><td>${ib.bookName}</td>
                            <td>#${ib.bookNumber}</td><td>${ib.leaderName}</td><td>${ib.issueDate}</td></tr>`).join('')}
                    </table>`;
                }
                if (clReturned.length > 0) {
                    html += `<h3>📥 Returned</h3><table>
                        <tr><th>#</th><th>Book</th><th>Book No.</th><th>Leader</th><th>Issued</th><th>Returned</th></tr>
                        ${clReturned.map((rh,i) => `<tr><td>${i+1}</td><td>${rh.bookName}</td>
                            <td>#${rh.bookNumber}</td><td>${rh.leaderName}</td>
                            <td>${rh.issueDate}</td><td>${rh.returnDate}</td></tr>`).join('')}
                    </table>`;
                }
                if (!clIssued.length && !clReturned.length) {
                    html += '<p style="color:#999;font-size:12px;padding:10px;">No transactions.</p>';
                }
                html += '</div>';
            });

            html += `<div class="footer">
                <p>© ${new Date().getFullYear()} MUHYISSUNNA Library Management System</p>
                <p>Developed by Swalih Kodumudi | In Charge: Muhammed Swalih K</p>
            </div></body></html>`;

            const w = window.open('', '_blank');
            w.document.write(html);
            w.document.close();
            setTimeout(() => w.print(), 500);
            showNotification('Full report generated! 📥', 'success');
        }

        // ══════════════════════════════════════════════════════
        // 🌐 EXPOSE FUNCTIONS TO HTML onclick=""
        // Because type="module" scopes functions locally,
        // we must attach them to window manually.
        // ══════════════════════════════════════════════════════
        window.login               = login;
        window.logout              = logout;
        window.skipQuote           = skipQuote;
        window.showSection         = showSection;
        window.toggleMobileMenu    = toggleMobileMenu;
        window.dashboardSearch     = dashboardSearch;
        window.showAllBooksModal   = showAllBooksModal;
        window.filterModalBooks    = filterModalBooks;
        window.closeModal          = closeModal;
        window.closeModalOutside   = closeModalOutside;
        window.addLeader           = addLeader;
        window.deleteLeader        = deleteLeader;
        window.addBook             = addBook;
        window.filterBooks         = filterBooks;
        window.deleteBook          = deleteBook;
        window.searchLeader        = searchLeader;
        window.selectLeader        = selectLeader;
        window.searchBookIssue     = searchBookIssue;
        window.selectBook          = selectBook;
        window.issueBookAction     = issueBookAction;
        window.quickReturn         = quickReturn;
        window.returnBookAction    = returnBookAction;
        window.showHistoryTab      = showHistoryTab;
        window.renderPdfCards      = renderPdfCards;
        window.downloadLeaderPDF   = downloadLeaderPDF;
        window.downloadFullReport  = downloadFullReport;

        // ── Enter key support ─────────────────────────────────
        document.addEventListener('keypress', e => {
            if (e.key !== 'Enter') return;
            if (document.getElementById('loginPage').style.display === 'flex') login();
            if (document.getElementById('quoteOverlay').classList.contains('show')) skipQuote();
            if (document.getElementById('dashboardSearchInput') === document.activeElement) dashboardSearch();
        });

        // ── Close dropdowns on outside click ─────────────────
        document.addEventListener('click', e => {
            if (!e.target.closest('.input-group')) {
                document.querySelectorAll('.search-results')
                    .forEach(s => s.style.display = 'none');
            }
        });

    </script>
</body>
</html>
