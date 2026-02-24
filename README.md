<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AlfaR · Криптобиржа</title>
    
    <!-- PWA настройки -->
    <link rel="manifest" href="data:application/manifest+json,%7B%22name%22%3A%22AlfaR%20Bank%22%2C%22short_name%22%3A%22AlfaR%22%2C%22start_url%22%3A%22.%22%2C%22display%22%3A%22standalone%22%2C%22background_color%22%3A%22%23ffffff%22%2C%22theme_color%22%3A%22%23ffdd2d%22%2C%22icons%22%3A%5B%7B%22src%22%3A%22data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ccircle cx='50' cy='50' r='45' fill='%23ffdd2d'/%3E%3Ctext x='50' y='70' font-size='60' text-anchor='middle' fill='%23000'%3Eα%3C/text%3E%3C/svg%3E%22%2C%22sizes%22%3A%22192x192%22%2C%22type%22%3A%22image/svg+xml%22%7D%5D%7D">
    <meta name="theme-color" content="#ffdd2d">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        }

        :root {
            --bg-gradient-start: #667eea;
            --bg-gradient-end: #764ba2;
            --app-bg: rgba(255, 255, 255, 0.95);
            --text-primary: #1a1a1a;
            --text-secondary: #8c8c8c;
            --card-bg: #ffffff;
            --card-border: #eeeeee;
            --hover-bg: #f5f5f5;
            --shadow-color: rgba(0, 0, 0, 0.1);
            --input-bg: #f5f5f7;
            --input-border: #e0e0e0;
            --console-bg: #1a1f2e;
            --console-text: #fff;
            --notification-bg: #fafafa;
        }

        [data-theme="dark"] {
            --bg-gradient-start: #1a1f2e;
            --bg-gradient-end: #2a3145;
            --app-bg: rgba(26, 31, 46, 0.95);
            --text-primary: #ffffff;
            --text-secondary: #a0aec0;
            --card-bg: #2a3145;
            --card-border: #3f4a61;
            --hover-bg: #3a4555;
            --shadow-color: rgba(0, 0, 0, 0.3);
            --input-bg: #1e2537;
            --input-border: #3f4a61;
            --console-bg: #0f1422;
            --console-text: #fff;
            --notification-bg: #1e2537;
        }

        body {
            background: linear-gradient(135deg, var(--bg-gradient-start) 0%, var(--bg-gradient-end) 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 16px;
            animation: gradientBG 15s ease infinite;
            background-size: 400% 400%;
            transition: background 0.3s ease;
        }

        @keyframes gradientBG {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .app {
            background-color: var(--app-bg);
            backdrop-filter: blur(10px);
            border-radius: 32px;
            width: 100%;
            max-width: 520px;
            padding: 24px 20px 32px;
            box-shadow: 0 30px 60px var(--shadow-color);
            color: var(--text-primary);
            animation: slideUp 0.5s ease-out, float 6s ease-in-out infinite;
            transform-origin: center;
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.3s ease;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-5px); }
            100% { transform: translateY(0px); }
        }

        /* Панель настроек */
        .settings-panel {
            display: flex;
            justify-content: flex-end;
            gap: 8px;
            margin-bottom: 16px;
        }

        .settings-btn {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 40px;
            padding: 8px 16px;
            font-size: 14px;
            font-weight: 600;
            color: var(--text-primary);
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .settings-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px var(--shadow-color);
            background: var(--hover-bg);
        }

        .settings-btn:active {
            transform: scale(0.95);
        }

        /* PWA баннер */
        .pwa-banner {
            background: linear-gradient(135deg, #ffdd2d, #f5b800);
            border-radius: 20px;
            padding: 12px 16px;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            animation: slideInRight 0.5s ease-out;
            color: #000;
        }

        .pwa-banner.hidden {
            display: none;
        }

        .pwa-banner-text {
            font-size: 14px;
            font-weight: 600;
        }

        .pwa-banner-buttons {
            display: flex;
            gap: 8px;
        }

        .pwa-btn {
            background: rgba(0,0,0,0.1);
            border: none;
            border-radius: 30px;
            padding: 6px 12px;
            font-size: 12px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .pwa-btn:hover {
            background: rgba(0,0,0,0.2);
            transform: scale(1.05);
        }

        .logo {
            font-weight: 800;
            font-size: 32px;
            letter-spacing: -0.5px;
            color: var(--text-primary);
            text-align: center;
            margin-bottom: 20px;
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .logo span {
            background: #ffdd2d;
            padding: 6px 12px;
            border-radius: 40px;
            font-size: 26px;
            margin-left: 6px;
            display: inline-block;
            animation: rotate 10s linear infinite;
        }

        @keyframes rotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 20px;
            animation: fadeIn 0.8s ease-out;
        }

        .logout-btn {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 40px;
            padding: 10px 20px;
            font-size: 14px;
            font-weight: 600;
            color: var(--text-primary);
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .logout-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px var(--shadow-color);
            background: var(--hover-bg);
        }

        .logout-btn:active {
            transform: scale(0.95);
        }

        .logout-btn::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 5px;
            height: 5px;
            background: rgba(255, 255, 255, 0.5);
            opacity: 0;
            border-radius: 100%;
            transform: scale(1, 1) translate(-50%);
            transform-origin: 50% 50%;
        }

        .logout-btn:focus:not(:active)::after {
            animation: ripple 1s ease-out;
        }

        @keyframes ripple {
            0% {
                transform: scale(0, 0);
                opacity: 0.5;
            }
            100% {
                transform: scale(20, 20);
                opacity: 0;
            }
        }

        .tabs {
            display: flex;
            gap: 8px;
            margin-bottom: 20px;
            border-bottom: 2px solid var(--card-border);
            padding-bottom: 8px;
            flex-wrap: wrap;
            animation: slideInLeft 0.6s ease-out;
        }

        @keyframes slideInLeft {
            from {
                opacity: 0;
                transform: translateX(-20px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .tab {
            flex: 1;
            text-align: center;
            padding: 12px 0;
            font-weight: 600;
            font-size: 14px;
            color: var(--text-secondary);
            cursor: pointer;
            border-radius: 30px;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            min-width: 70px;
            position: relative;
            overflow: hidden;
        }

        .tab:hover {
            background: rgba(255, 221, 45, 0.1);
            transform: translateY(-2px);
        }

        .tab.active {
            background: #ffdd2d;
            color: #000000;
            animation: bounceIn 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
        }

        @keyframes bounceIn {
            0% {
                transform: scale(0.3);
                opacity: 0;
            }
            50% {
                transform: scale(1.05);
            }
            70% {
                transform: scale(0.9);
            }
            100% {
                transform: scale(1);
                opacity: 1;
            }
        }

        /* Консольная панель */
        .console-panel {
            background: var(--console-bg);
            border-radius: 24px;
            padding: 20px;
            margin-bottom: 20px;
            color: var(--console-text);
            animation: glow 3s ease-in-out infinite;
            border: 1px solid rgba(255, 221, 45, 0.3);
        }

        @keyframes glow {
            0% { box-shadow: 0 0 5px rgba(255, 221, 45, 0.2); }
            50% { box-shadow: 0 0 20px rgba(255, 221, 45, 0.4); }
            100% { box-shadow: 0 0 5px rgba(255, 221, 45, 0.2); }
        }

        .console-title {
            font-size: 18px;
            font-weight: 700;
            margin-bottom: 16px;
            color: #ffdd2d;
            display: flex;
            align-items: center;
            gap: 8px;
            animation: slideInRight 0.6s ease-out;
        }

        @keyframes slideInRight {
            from {
                opacity: 0;
                transform: translateX(20px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .stat-box {
            background: #2a3145;
            border-radius: 16px;
            padding: 12px;
            transition: all 0.3s ease;
            animation: fadeInUp 0.5s ease-out;
            animation-fill-mode: both;
        }

        .stat-box:nth-child(1) { animation-delay: 0.1s; }
        .stat-box:nth-child(2) { animation-delay: 0.2s; }
        .stat-box:nth-child(3) { animation-delay: 0.3s; }
        .stat-box:nth-child(4) { animation-delay: 0.4s; }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .stat-box:hover {
            transform: translateY(-2px) scale(1.02);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            background: #3a4555;
        }

        .user-list {
            background: #2a3145;
            border-radius: 16px;
            padding: 16px;
            max-height: 300px;
            overflow-y: auto;
        }

        .user-item {
            background: linear-gradient(135deg, #1e2537, #2a3145);
            border-radius: 12px;
            padding: 12px;
            margin-bottom: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border: 1px solid #3f4a61;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            animation: fadeIn 0.5s ease-out;
            position: relative;
            overflow: hidden;
        }

        .user-item:hover {
            transform: translateX(5px) scale(1.02);
            border-color: #ffdd2d;
            box-shadow: 0 5px 15px rgba(255, 221, 45, 0.2);
        }

        .user-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
            transition: left 0.5s;
        }

        .user-item:hover::before {
            left: 100%;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .console-btn {
            background: #ffdd2d;
            border: none;
            border-radius: 20px;
            padding: 6px 12px;
            font-size: 12px;
            font-weight: 600;
            color: #000;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .console-btn:hover {
            transform: scale(1.1);
            box-shadow: 0 5px 15px rgba(255, 221, 45, 0.4);
        }

        .console-btn:active {
            transform: scale(0.9);
        }

        .console-btn-red {
            background: linear-gradient(135deg, #ff4d4d, #ff3333);
            color: white;
        }

        /* Балансы */
        .balances-grid {
            display: flex;
            gap: 12px;
            margin-bottom: 20px;
        }

        .balance-card {
            background: var(--card-bg);
            border-radius: 24px;
            padding: 16px;
            flex: 1;
            border: 1px solid var(--card-border);
            position: relative;
            overflow: hidden;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            animation: slideInUp 0.5s ease-out;
            color: var(--text-primary);
        }

        .balance-card:nth-child(1) { animation-delay: 0.1s; }
        .balance-card:nth-child(2) { animation-delay: 0.2s; }

        @keyframes slideInUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .balance-card:hover {
            transform: translateY(-5px) scale(1.02);
            box-shadow: 0 10px 30px var(--shadow-color);
        }

        .balance-card::after {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,221,45,0.1) 0%, transparent 70%);
            opacity: 0;
            transition: opacity 0.3s;
        }

        .balance-card:hover::after {
            opacity: 1;
        }

        .balance-label {
            font-size: 13px;
            font-weight: 500;
            color: var(--text-secondary);
            margin-bottom: 6px;
            display: flex;
            align-items: center;
        }

        .balance-number {
            font-size: 28px;
            font-weight: 700;
            color: var(--text-primary);
        }

        .balance-sub {
            font-size: 12px;
            color: var(--text-secondary);
            margin-top: 6px;
        }

        .infinity-badge {
            background: #ffdd2d;
            color: #000;
            font-size: 12px;
            font-weight: 700;
            padding: 2px 8px;
            border-radius: 30px;
            margin-left: 6px;
            display: inline-block;
            animation: spin 4s linear infinite;
        }

        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        /* Карта */
        .card-preview {
            background: linear-gradient(135deg, #1a1f2e, #2a3145, #1a1f2e);
            background-size: 200% 200%;
            border-radius: 20px;
            padding: 16px;
            margin-bottom: 20px;
            color: white;
            border: 1px solid #404a60;
            position: relative;
            overflow: hidden;
            animation: gradientMove 5s ease infinite, slideInUp 0.6s ease-out;
            transition: all 0.3s ease;
        }

        @keyframes gradientMove {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .card-preview:hover {
            transform: rotateY(5deg) scale(1.02);
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        .card-preview::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.1), transparent);
            transform: rotate(45deg);
            animation: shine 3s infinite;
        }

        @keyframes shine {
            0% { transform: translateX(-100%) rotate(45deg); }
            100% { transform: translateX(100%) rotate(45deg); }
        }

        .chip-icon {
            width: 40px;
            height: 25px;
            background: linear-gradient(135deg, #ffdd2d, #f5b800);
            border-radius: 6px;
            animation: pulse 2s ease-in-out infinite;
        }

        /* Кликер */
        .clicker-area {
            background: var(--card-bg);
            border-radius: 24px;
            padding: 20px 16px;
            margin-bottom: 20px;
            text-align: center;
            border: 1px solid var(--card-border);
            animation: slideInUp 0.7s ease-out;
        }

        .click-btn {
            background: radial-gradient(circle at 30% 30%, #ffdd2d, #b28f1a);
            border: none;
            width: 140px;
            height: 140px;
            border-radius: 999px;
            font-size: 42px;
            color: #000000;
            cursor: pointer;
            box-shadow: 0 8px 0 #7a4f04, 0 10px 20px rgba(0,0,0,0.2);
            transition: all 0.08s linear;
            margin: 0 auto 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 2px solid #ffffff;
            outline: 2px solid #ffdd2d;
            position: relative;
            overflow: hidden;
            animation: pulse 2s ease-in-out infinite;
        }

        .click-btn::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.3) 0%, transparent 70%);
            animation: rotate 10s linear infinite;
        }

        .click-btn::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.8), transparent 70%);
            opacity: 0;
            transition: opacity 0.3s;
        }

        .click-btn:hover::after {
            opacity: 1;
        }

        .click-btn:active {
            transform: translateY(6px) scale(0.98);
            box-shadow: 0 2px 0 #7a4f04, 0 5px 10px rgba(0,0,0,0.2);
        }

        /* Магазин */
        .shop-grid {
            display: flex;
            gap: 8px;
            margin: 16px 0 20px;
        }

        .shop-item {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 16px 0;
            flex: 1;
            text-align: center;
            cursor: pointer;
            font-weight: 600;
            font-size: 14px;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            animation: slideInUp 0.5s ease-out;
            position: relative;
            overflow: hidden;
            border: 1px solid var(--card-border);
            color: var(--text-primary);
        }

        .shop-item:nth-child(1) { animation-delay: 0.1s; }
        .shop-item:nth-child(2) { animation-delay: 0.2s; }
        .shop-item:nth-child(3) { animation-delay: 0.3s; }

        .shop-item:hover {
            transform: translateY(-5px) scale(1.05);
            background: #ffdd2d;
            border-color: #d4a017;
            box-shadow: 0 10px 20px rgba(255, 221, 45, 0.3);
            color: #000;
        }

        .shop-item:active {
            transform: scale(0.95);
        }

        .shop-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            transition: left 0.5s;
        }

        .shop-item:hover::before {
            left: 100%;
        }

        /* Кредитная карточка */
        .credit-card {
            background: linear-gradient(135deg, #4a3f7a, #2a1f5a, #4a3f7a);
            background-size: 200% 200%;
            border-radius: 20px;
            padding: 20px;
            margin-bottom: 20px;
            color: white;
            border: 1px solid #6a5a9a;
            position: relative;
            overflow: hidden;
            animation: gradientMove 8s ease infinite, slideInUp 0.6s ease-out;
            transition: all 0.3s ease;
        }

        .credit-card:hover {
            transform: scale(1.02) translateY(-5px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        .credit-card::before {
            content: "₿";
            position: absolute;
            right: 10px;
            bottom: 10px;
            font-size: 60px;
            opacity: 0.1;
            color: #ffdd2d;
            animation: float 3s ease-in-out infinite;
        }

        .credit-progress {
            height: 8px;
            background: rgba(255,255,255,0.2);
            border-radius: 4px;
            margin-bottom: 16px;
            overflow: hidden;
        }

        .credit-progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #ffdd2d, #f5b800);
            border-radius: 4px;
            transition: width 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .credit-progress-fill::after {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            animation: shine 2s infinite;
        }

        .credit-badge {
            background: linear-gradient(135deg, #ff4d4d, #ff3333);
            color: white;
            padding: 4px 12px;
            border-radius: 30px;
            font-size: 12px;
            font-weight: 600;
            display: inline-block;
            margin-right: 8px;
            animation: pulse 2s ease-in-out infinite;
        }

        /* Крипто-панель */
        .crypto-panel {
            background: var(--card-bg);
            border-radius: 24px;
            padding: 16px;
            margin-bottom: 16px;
            border: 1px solid var(--card-border);
            animation: fadeInUp 0.5s ease-out;
            transition: all 0.3s ease;
        }

        .crypto-selector-item {
            background: var(--input-bg);
            border-radius: 30px;
            padding: 8px 16px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            white-space: nowrap;
            border: 1px solid transparent;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            animation: fadeIn 0.5s ease-out;
            position: relative;
            overflow: hidden;
            color: var(--text-primary);
        }

        .crypto-selector-item:hover {
            transform: translateY(-2px) scale(1.05);
            background: var(--hover-bg);
            box-shadow: 0 5px 15px var(--shadow-color);
        }

        .crypto-selector-item.active {
            background: #ffdd2d;
            border-color: #d4a017;
            color: #000;
            animation: pulse 2s ease-in-out infinite;
        }

        .crypto-price-large {
            font-size: 36px;
            font-weight: 700;
            margin: 8px 0;
            animation: countUp 1s ease-out;
            display: inline-block;
            color: var(--text-primary);
        }

        @keyframes countUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .chart-container {
            background: var(--card-bg);
            border-radius: 16px;
            padding: 16px;
            margin: 16px 0;
            border: 1px solid var(--card-border);
            height: 150px;
            position: relative;
            overflow: hidden;
            transition: all 0.3s ease;
        }

        .chart-container:hover {
            transform: scale(1.02);
            box-shadow: 0 10px 20px var(--shadow-color);
        }

        .chart-bars {
            display: flex;
            align-items: flex-end;
            height: 100px;
            gap: 4px;
            margin-top: 10px;
        }

        .chart-bar {
            flex: 1;
            background: linear-gradient(to top, #ffdd2d, #f5b800);
            border-radius: 4px 4px 0 0;
            transition: height 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            min-width: 4px;
            animation: barGrow 0.5s ease-out;
            transform-origin: bottom;
        }

        @keyframes barGrow {
            from { transform: scaleY(0); }
            to { transform: scaleY(1); }
        }

        .chart-bar:hover {
            background: linear-gradient(to top, #f5b800, #ffdd2d);
            transform: scaleX(1.1);
        }

        .chart-bar.negative {
            background: linear-gradient(to top, #ff8a5c, #ff4d4d);
        }

        /* Стакан цен */
        .order-column {
            background: var(--card-bg);
            border-radius: 16px;
            padding: 12px;
            transition: all 0.3s ease;
            animation: slideInLeft 0.5s ease-out;
            border: 1px solid var(--card-border);
        }

        .order-column:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px var(--shadow-color);
        }

        .order-title {
            font-weight: 700;
            margin-bottom: 12px;
            font-size: 14px;
            color: var(--text-primary);
        }

        .order-title.asks {
            color: #ff4d4d;
        }

        .order-title.bids {
            color: #00a86b;
        }

        .order-row {
            display: flex;
            justify-content: space-between;
            padding: 6px 0;
            font-size: 13px;
            border-bottom: 1px solid var(--card-border);
            transition: all 0.2s ease;
            animation: fadeIn 0.5s ease-out;
            color: var(--text-primary);
        }

        .order-row:hover {
            background: rgba(255, 221, 45, 0.1);
            transform: translateX(5px);
            padding-left: 5px;
        }

        .order-price {
            font-weight: 600;
        }

        .order-amount {
            color: var(--text-secondary);
        }

        /* Торговые кнопки */
        .trade-btn {
            flex: 1;
            padding: 14px;
            border: none;
            border-radius: 60px;
            font-weight: 700;
            font-size: 15px;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
            animation: pulse 2s ease-in-out infinite;
        }

        .trade-btn.buy {
            background: linear-gradient(135deg, #00a86b, #008f5a);
            color: white;
        }

        .trade-btn.sell {
            background: linear-gradient(135deg, #ff4d4d, #ff3333);
            color: white;
        }

        .trade-btn:hover {
            transform: translateY(-2px) scale(1.02);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        .trade-btn:active {
            transform: scale(0.98);
        }

        .trade-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            transition: left 0.5s;
        }

        .trade-btn:hover::before {
            left: 100%;
        }

        /* Крипто-таблица */
        .crypto-table {
            background: var(--card-bg);
            border-radius: 24px;
            padding: 16px;
            margin-bottom: 20px;
            border: 1px solid var(--card-border);
            overflow-x: auto;
        }

        .crypto-table-header {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            padding: 12px 8px;
            font-weight: 700;
            font-size: 13px;
            color: var(--text-secondary);
            border-bottom: 1px solid var(--card-border);
            min-width: 400px;
        }

        .crypto-row {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            padding: 14px 8px;
            border-bottom: 1px solid var(--card-border);
            align-items: center;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            min-width: 400px;
            animation: fadeIn 0.5s ease-out;
            position: relative;
            overflow: hidden;
            color: var(--text-primary);
        }

        .crypto-row:hover {
            background: var(--hover-bg);
            transform: translateX(5px) scale(1.01);
            box-shadow: 0 2px 10px var(--shadow-color);
        }

        .crypto-row::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            height: 100%;
            width: 3px;
            background: #ffdd2d;
            transform: scaleY(0);
            transition: transform 0.3s ease;
        }

        .crypto-row:hover::before {
            transform: scaleY(1);
        }

        .crypto-name {
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .crypto-icon {
            width: 28px;
            height: 28px;
            border-radius: 50%;
            background: var(--input-bg);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 14px;
            transition: all 0.3s ease;
            animation: rotate 10s linear infinite;
            color: var(--text-primary);
        }

        .crypto-row:hover .crypto-icon {
            transform: rotate(360deg) scale(1.1);
            background: linear-gradient(135deg, #ffdd2d, #f5b800);
            color: #000;
        }

        .crypto-balance {
            font-weight: 700;
            color: var(--text-primary);
        }

        .crypto-price {
            font-weight: 600;
        }

        .crypto-price.positive {
            color: #00a86b;
        }

        .crypto-price.negative {
            color: #ff4d4d;
        }

        .crypto-change {
            font-size: 13px;
        }

        .crypto-change.positive {
            color: #00a86b;
        }

        .crypto-change.negative {
            color: #ff4d4d;
        }

        /* Уведомления */
        .notifications-panel {
            background: var(--card-bg);
            border-radius: 24px;
            padding: 16px;
            margin-bottom: 20px;
            border: 1px solid #ffdd2d;
            max-height: 200px;
            overflow-y: auto;
        }

        .notification-item {
            background: var(--notification-bg);
            border-radius: 16px;
            padding: 12px;
            margin-bottom: 8px;
            border-left: 4px solid #ffdd2d;
            font-size: 13px;
            animation: slideInRight 0.3s ease-out, fadeIn 0.3s ease-out;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
            color: var(--text-primary);
        }

        .notification-item:hover {
            transform: translateX(-5px) scale(1.02);
            box-shadow: 0 5px 15px var(--shadow-color);
        }

        .notification-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            animation: shine 2s infinite;
        }

        .notification-time {
            color: var(--text-secondary);
            font-size: 11px;
            margin-bottom: 4px;
        }

        .notification-sender {
            font-weight: 600;
            color: var(--text-primary);
        }

        .notification-amount {
            font-weight: 700;
            color: #00a86b;
        }

        /* Секция переводов */
        .transfer-section {
            background: var(--card-bg);
            border-radius: 24px;
            padding: 20px 18px;
            margin-bottom: 12px;
            border: 1px solid var(--card-border);
        }

        .section-title {
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 16px;
            color: var(--text-primary);
        }

        .input-group {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-bottom: 16px;
        }

        .input-field {
            background: var(--input-bg);
            border: 1px solid var(--input-border);
            border-radius: 60px;
            padding: 14px 20px;
            font-size: 15px;
            outline: none;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            color: var(--text-primary);
        }

        .input-field:focus {
            border-color: #ffdd2d;
            background: var(--card-bg);
            transform: scale(1.02);
            box-shadow: 0 0 0 3px rgba(255, 221, 45, 0.1);
        }

        .input-field:hover {
            border-color: #ffdd2d;
        }

        select.input-field {
            appearance: none;
            background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
            background-repeat: no-repeat;
            background-position: right 20px center;
            background-size: 16px;
            color: var(--text-primary);
        }

        .button-gold {
            background: linear-gradient(135deg, #ffdd2d, #f5c800);
            border: none;
            border-radius: 60px;
            padding: 14px;
            font-weight: 700;
            font-size: 15px;
            color: #000000;
            cursor: pointer;
            width: 100%;
            margin-bottom: 8px;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .button-gold:hover {
            transform: translateY(-2px) scale(1.02);
            box-shadow: 0 10px 20px rgba(255, 221, 45, 0.3);
        }

        .button-gold:active {
            transform: scale(0.98);
        }

        .button-gold::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            transition: left 0.5s;
        }

        .button-gold:hover::before {
            left: 100%;
        }

        .button-outline {
            background: transparent;
            border: 2px solid #ffdd2d;
            border-radius: 60px;
            padding: 12px;
            font-weight: 600;
            font-size: 14px;
            color: var(--text-primary);
            cursor: pointer;
            width: 100%;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .button-outline:hover {
            background: rgba(255, 221, 45, 0.1);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(255, 221, 45, 0.2);
        }

        .button-outline:active {
            transform: scale(0.98);
        }

        /* Формы авторизации */
        .auth-forms {
            display: flex;
            flex-direction: column;
            gap: 24px;
        }

        .form-card {
            background: var(--card-bg);
            border-radius: 28px;
            padding: 28px 24px;
            border: 1px solid var(--card-border);
            animation: slideInUp 0.5s ease-out;
            transition: all 0.3s ease;
        }

        .form-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px var(--shadow-color);
        }

        .switch-text {
            text-align: center;
            margin-top: 20px;
            color: var(--text-secondary);
        }

        .link {
            color: #ffdd2d;
            font-weight: 700;
            cursor: pointer;
            text-decoration: underline;
            text-underline-offset: 3px;
        }

        .hidden {
            display: none !important;
        }

        .message {
            background: #fce8e8;
            border-radius: 60px;
            padding: 12px 18px;
            text-align: center;
            color: #b3002d;
            margin-top: 16px;
            font-size: 14px;
            border: 1px solid #ffb3b3;
            animation: shake 0.5s cubic-bezier(0.36, 0.07, 0.19, 0.97) both;
        }

        @keyframes shake {
            10%, 90% { transform: translateX(-1px); }
            20%, 80% { transform: translateX(2px); }
            30%, 50%, 70% { transform: translateX(-4px); }
            40%, 60% { transform: translateX(4px); }
        }

        .success-msg {
            background: #e6f7e6;
            color: #1f6b1f;
            border-color: #a0d9a0;
            animation: bounceIn 0.5s ease-out;
        }

        /* Модальные окна */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            backdrop-filter: blur(5px);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            animation: fadeIn 0.3s ease-out;
        }

        .modal-content {
            background: var(--card-bg);
            border-radius: 32px;
            padding: 24px;
            max-width: 400px;
            width: 90%;
            box-shadow: 0 20px 40px var(--shadow-color);
            animation: slideInUp 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            border: 1px solid rgba(255, 221, 45, 0.3);
            color: var(--text-primary);
        }

        /* Анимации для цен */
        .price-up {
            animation: priceUp 0.5s ease-out;
        }

        @keyframes priceUp {
            0% { color: #00a86b; transform: scale(1); }
            50% { color: #00a86b; transform: scale(1.1); }
            100% { color: inherit; transform: scale(1); }
        }

        .price-down {
            animation: priceDown 0.5s ease-out;
        }

        @keyframes priceDown {
            0% { color: #ff4d4d; transform: scale(1); }
            50% { color: #ff4d4d; transform: scale(1.1); }
            100% { color: inherit; transform: scale(1); }
        }

        /* PWA инструкция */
        .install-instruction {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--card-bg);
            border-radius: 40px;
            padding: 12px 24px;
            box-shadow: 0 10px 30px var(--shadow-color);
            display: flex;
            align-items: center;
            gap: 12px;
            animation: slideInUp 0.5s ease-out;
            z-index: 1001;
            border: 1px solid #ffdd2d;
            color: var(--text-primary);
        }

        .install-instruction.hidden {
            display: none;
        }

        .install-instruction button {
            background: #ffdd2d;
            border: none;
            border-radius: 30px;
            padding: 6px 16px;
            font-weight: 600;
            cursor: pointer;
        }
    </style>
</head>
<body>
<div class="app" id="app">
    <!-- БЛОК АВТОРИЗАЦИИ -->
    <div id="authBlock">
        <!-- Панель настроек (видна даже без входа) -->
        <div class="settings-panel">
            <button class="settings-btn" id="themeToggleBtn">
                <span id="themeIcon">🌙</span> Тема
            </button>
            <button class="settings-btn" id="installPwaBtn">
                📱 Установить
            </button>
        </div>

        <div class="logo">AlfaR <span>α</span></div>

        <div class="auth-forms">
            <!-- Форма входа -->
            <div class="form-card">
                <div style="font-size: 22px; font-weight: 600; margin-bottom: 24px;">Вход в AlfaR</div>
                <input type="email" id="loginEmail" class="input-field" placeholder="Email" value="demo@alfar.ru" style="margin-bottom: 12px;">
                <input type="password" id="loginPassword" class="input-field" placeholder="Пароль" value="demo" style="margin-bottom: 24px;">
                <button class="button-gold" id="loginBtn">Войти</button>
                <div class="switch-text">Нет аккаунта? <span class="link" id="showRegister">Зарегистрироваться</span></div>
            </div>
            
            <!-- Форма регистрации -->
            <div class="form-card hidden" id="registerForm">
                <div style="font-size: 22px; font-weight: 600; margin-bottom: 24px;">Регистрация</div>
                <input type="text" id="regName" class="input-field" placeholder="Имя" style="margin-bottom: 12px;">
                <input type="email" id="regEmail" class="input-field" placeholder="Email" style="margin-bottom: 12px;">
                <input type="password" id="regPassword" class="input-field" placeholder="Пароль" style="margin-bottom: 24px;">
                <button class="button-gold" id="registerBtn">Создать аккаунт</button>
                <div class="switch-text">Уже есть? <span class="link" id="showLogin">Войти</span></div>
            </div>
        </div>
        <div id="authMessage" class="message"></div>
    </div>

    <!-- ОСНОВНОЙ ИНТЕРФЕЙС БАНКА -->
    <div id="bankBlock" class="hidden">
        <div class="header">
            <span class="logo" style="font-size: 24px; margin:0;">AlfaR <span>α</span></span>
            <div style="display: flex; gap: 8px;">
                <button class="settings-btn" id="themeToggleBtnBank">🌙</button>
                <button class="logout-btn" id="logoutBtn">Выйти</button>
            </div>
        </div>

        <!-- PWA баннер -->
        <div id="pwaBanner" class="pwa-banner hidden">
            <span class="pwa-banner-text">📱 Установи приложение AlfaR</span>
            <div class="pwa-banner-buttons">
                <button class="pwa-btn" id="installPwaBtnBank">Установить</button>
                <button class="pwa-btn" id="closePwaBanner">✕</button>
            </div>
        </div>

        <!-- Уведомления о переводах -->
        <div id="notificationsPanel" class="notifications-panel hidden">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px;">
                <div style="font-weight: 700;">📬 Уведомления о переводах</div>
                <button class="console-btn-small" id="clearNotificationsBtn">Очистить</button>
            </div>
            <div id="notificationsList"></div>
        </div>

        <!-- Табы -->
        <div class="tabs">
            <div class="tab active" data-tab="main">🏦 Главная</div>
            <div class="tab" data-tab="crypto">₿ Биржа</div>
            <div class="tab" data-tab="credit">💳 Кредиты</div>
            <div class="tab" data-tab="transfers">💸 Переводы</div>
            <div class="tab" data-tab="console" id="consoleTab">🖥️ Консоль</div>
        </div>

        <!-- Консольная панель -->
        <div id="consolePanel" class="console-panel hidden">
            <div class="console-title">
                🖥️ КОНСОЛЬ УПРАВЛЕНИЯ
                <span style="background:#ff4d4d; padding:2px 8px; border-radius:20px; font-size:10px;">SYSTEM</span>
            </div>
            
            <div class="console-stats">
                <div class="stat-box">
                    <div class="stat-label">Всего пользователей</div>
                    <div class="stat-value" id="totalUsers">0</div>
                </div>
                <div class="stat-box">
                    <div class="stat-label">Всего рублей</div>
                    <div class="stat-value" id="totalRub">0</div>
                </div>
                <div class="stat-box">
                    <div class="stat-label">Активных сейчас</div>
                    <div class="stat-value" id="activeUsers">1</div>
                </div>
            </div>

            <div class="user-list" id="userList"></div>

            <div style="margin-top:16px; display: flex; gap: 8px;">
                <button class="console-btn" id="createTestUser">➕ Создать тестового</button>
                <button class="console-btn console-btn-red" id="resetAllUsers">⚠️ Сбросить всех</button>
            </div>
        </div>

        <!-- Главный таб -->
        <div id="mainTab">
            <div class="balances-grid">
                <div class="balance-card">
                    <div class="balance-label">
                        💰 Рубли
                        <span class="infinity-badge" id="rubInfinityBadge" style="display: none;">∞</span>
                    </div>
                    <div class="balance-number" id="rubBalance">0</div>
                    <div class="balance-sub" id="todayClicks">кликов: 0</div>
                </div>
                <div class="balance-card">
                    <div class="balance-label">📊 Портфель</div>
                    <div class="balance-number" id="portfolioValue">$0</div>
                    <div class="balance-sub" id="portfolioChange"></div>
                </div>
            </div>

            <div class="card-preview">
                <div style="display:flex; justify-content:space-between; align-items:center;">
                    <div class="chip-icon"></div>
                    <div style="font-size:14px; opacity:0.8;">AlfaR</div>
                </div>
                <div class="card-number" id="cardNumberDisplay">**** **** **** 1234</div>
                <div class="card-holder" id="cardHolderDisplay">ИМЯ ФАМИЛИЯ</div>
            </div>

            <div class="clicker-area">
                <button class="click-btn" id="clickerButton">💰</button>
                <div style="display: flex; justify-content: center; gap: 20px;">
                    <div><span id="clickValueDisplay">+1</span> за клик</div>
                    <div><span id="autoStatusDisplay">🚫</span> автоклик</div>
                </div>
            </div>

            <div class="shop-grid">
                <div class="shop-item" id="buyAuto">
                    <div>⚙️ Автоклик</div>
                    <div id="autoPrice">200 ₽</div>
                </div>
                <div class="shop-item" id="upgradeClick">
                    <div>🔨 Супер-клик</div>
                    <div id="clickPrice">150 ₽</div>
                </div>
                <div class="shop-item" id="mineCrypto">
                    <div>⛏️ Майнер</div>
                    <div id="minePrice">500 ₽</div>
                </div>
            </div>
        </div>

        <!-- Таб кредитов -->
        <div id="creditTab" class="hidden">
            <div class="credit-card">
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px;">
                    <div class="credit-badge">Кредитная карта</div>
                    <div style="font-size: 14px;">AlfaR Credit</div>
                </div>
                <div class="credit-limit">Кредитный лимит: <span id="creditLimit">100 000 ₽</span></div>
                <div class="credit-available" id="creditAvailable">100 000 ₽</div>
                <div class="credit-debt">Задолженность: <span id="creditDebt">0 ₽</span></div>
                <div class="credit-progress">
                    <div class="credit-progress-fill" id="creditProgress" style="width: 0%;"></div>
                </div>
                <div style="display: flex; gap: 8px;">
                    <button class="button-gold" id="takeLoanBtn" style="margin-bottom: 0;">Взять кредит</button>
                    <button class="button-outline" id="repayLoanBtn" style="margin-bottom: 0;">Погасить</button>
                </div>
            </div>

            <div class="transfer-section">
                <div class="section-title">📋 Мои кредиты</div>
                <div id="loansList" style="max-height: 200px; overflow-y: auto;">
                    <div style="text-align:center;color:var(--text-secondary);padding:20px;">Нет активных кредитов</div>
                </div>
            </div>

            <div class="transfer-section">
                <div class="section-title">💰 Проценты по кредитам</div>
                <div style="font-size: 14px; margin-bottom: 8px; color: var(--text-primary);">• Кредит до 30 дней: <strong>5%</strong></div>
                <div style="font-size: 14px; margin-bottom: 8px; color: var(--text-primary);">• Кредит 31-90 дней: <strong>10%</strong></div>
                <div style="font-size: 14px; margin-bottom: 8px; color: var(--text-primary);">• Кредит 91-365 дней: <strong>15%</strong></div>
                <div style="font-size: 12px; color: var(--text-secondary); margin-top: 8px;">Проценты начисляются каждый день</div>
            </div>
        </div>

        <!-- Таб переводов -->
        <div id="transfersTab" class="hidden">
            <div class="transfer-section">
                <div class="section-title">💳 Перевод рублей по карте</div>
                <div class="input-group">
                    <input type="text" id="transferCardNumber" class="input-field" placeholder="Номер карты получателя">
                    <input type="number" id="transferRubAmount" class="input-field" placeholder="Сумма в рублях">
                </div>
                <button class="button-gold" id="transferRubBtn">Перевести рубли</button>
            </div>

            <div class="transfer-section">
                <div class="section-title">₿ Перевод криптовалюты</div>
                <div class="input-group">
                    <select id="transferCryptoSymbol" class="input-field">
                        <option value="BTC">Bitcoin (BTC)</option>
                        <option value="ETH">Ethereum (ETH)</option>
                        <option value="BNB">Binance Coin (BNB)</option>
                        <option value="SOL">Solana (SOL)</option>
                        <option value="ADA">Cardano (ADA)</option>
                        <option value="DOT">Polkadot (DOT)</option>
                        <option value="MATIC">Polygon (MATIC)</option>
                        <option value="AVAX">Avalanche (AVAX)</option>
                        <option value="LINK">Chainlink (LINK)</option>
                        <option value="ATOM">Cosmos (ATOM)</option>
                    </select>
                    <input type="email" id="transferCryptoEmail" class="input-field" placeholder="Email получателя">
                    <input type="number" id="transferCryptoAmount" class="input-field" placeholder="Количество" step="0.001">
                </div>
                <button class="button-gold" id="transferCryptoBtn">Перевести криптовалюту</button>
            </div>

            <div class="transfer-section">
                <div class="section-title">📋 История переводов</div>
                <div id="transferHistory" style="max-height: 200px; overflow-y: auto;">
                    <!-- История будет здесь -->
                </div>
            </div>
        </div>

        <!-- Биржевой таб -->
        <div id="cryptoTab" class="hidden">
            <div class="crypto-subtabs">
                <div class="crypto-subtab active" data-crypto-subtab="market">📊 Рынок</div>
                <div class="crypto-subtab" data-crypto-subtab="trade">💱 Торговля</div>
                <div class="crypto-subtab" data-crypto-subtab="orders">📋 Мои ордера</div>
                <div class="crypto-subtab" data-crypto-subtab="balance">💰 Балансы</div>
            </div>

            <!-- Подтаб: Рынок -->
            <div id="marketTab">
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px;">
                    <h3 style="font-size: 18px; color: var(--text-primary);">📊 Рынок криптовалют</h3>
                    <button class="refresh-btn" id="refreshMarketBtn">🔄 Обновить</button>
                </div>
                <div class="crypto-table">
                    <div class="crypto-table-header">
                        <div>Валюта</div>
                        <div>Баланс</div>
                        <div>Цена</div>
                        <div>24ч</div>
                    </div>
                    <div id="cryptoMarketList"></div>
                </div>
            </div>

            <!-- Подтаб: Торговля -->
            <div id="tradeTab" class="hidden">
                <div class="crypto-panel">
                    <div class="crypto-header">
                        <div class="crypto-selector" id="cryptoSelector"></div>
                        <button class="refresh-btn" id="refreshTradeBtn">🔄</button>
                    </div>

                    <div id="selectedCryptoInfo">
                        <div class="crypto-price-large" id="currentPrice">$0</div>
                        <div class="crypto-change-large" id="currentChange">0%</div>
                    </div>

                    <div class="chart-container">
                        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px;">
                            <div style="font-size: 12px; color: var(--text-secondary);">График за 24ч</div>
                            <div style="font-size: 12px; color: var(--text-secondary);" id="currentTime"></div>
                        </div>
                        <div class="chart-bars" id="chartBars"></div>
                        <div class="chart-time" id="chartTimeLabels"></div>
                    </div>

                    <div class="order-book">
                        <div class="order-column">
                            <div class="order-title asks">📈 Продажа</div>
                            <div id="askOrders"></div>
                        </div>
                        <div class="order-column">
                            <div class="order-title bids">📉 Покупка</div>
                            <div id="bidOrders"></div>
                        </div>
                    </div>

                    <div class="trade-buttons">
                        <button class="trade-btn buy" id="openBuyModal">💰 Купить</button>
                        <button class="trade-btn sell" id="openSellModal">💸 Продать</button>
                    </div>
                </div>
            </div>

            <!-- Подтаб: Мои ордера -->
            <div id="ordersTab" class="hidden">
                <div class="user-orders">
                    <div style="font-weight: 700; margin-bottom: 16px; color: var(--text-primary);">📋 Активные ордера</div>
                    <table class="orders-table">
                        <thead>
                            <tr><th style="color: var(--text-secondary);">Время</th><th style="color: var(--text-secondary);">Пара</th><th style="color: var(--text-secondary);">Тип</th><th style="color: var(--text-secondary);">Кол-во</th><th style="color: var(--text-secondary);">Цена</th><th style="color: var(--text-secondary);">Сумма</th><th></th></tr>
                        </thead>
                        <tbody id="userOrdersList"></tbody>
                    </table>
                </div>
            </div>

            <!-- Подтаб: Балансы -->
            <div id="balanceTab" class="hidden">
                <div class="balances-grid" style="margin-bottom: 16px;">
                    <div class="balance-card">
                        <div class="balance-label">💰 Рубли</div>
                        <div class="balance-number" id="cryptoRubBalance">0</div>
                    </div>
                    <div class="balance-card">
                        <div class="balance-label">📊 Всего</div>
                        <div class="balance-number" id="totalCryptoValue">$0</div>
                    </div>
                </div>
                <div class="crypto-table">
                    <div class="crypto-table-header">
                        <div>Валюта</div>
                        <div>Баланс</div>
                        <div>Цена</div>
                        <div>Стоимость</div>
                    </div>
                    <div id="cryptoBalanceList"></div>
                </div>
            </div>
        </div>
    </div>
</div>

<!-- Инструкция по установке PWA -->
<div id="installInstruction" class="install-instruction hidden">
    <span>📱 Установи AlfaR на телефон</span>
    <button id="installInstructionBtn">Ок</button>
</div>

<!-- Модальное окно для кредита -->
<div id="loanModal" class="modal hidden">
    <div class="modal-content">
        <h3 style="margin-bottom:16px;">💰 Взять кредит</h3>
        <div class="input-group">
            <input type="number" id="loanAmount" class="input-field" placeholder="Сумма кредита" min="1000" max="100000">
            <select id="loanTerm" class="input-field">
                <option value="30">30 дней (5%)</option>
                <option value="60">60 дней (10%)</option>
                <option value="90">90 дней (10%)</option>
                <option value="180">180 дней (15%)</option>
                <option value="365">365 дней (15%)</option>
            </select>
        </div>
        <div style="background: var(--input-bg); border-radius:16px; padding:12px; margin-bottom:16px;">
            <div style="display:flex;justify-content:space-between;margin-bottom:4px;">
                <span>Сумма кредита:</span>
                <span id="loanAmountDisplay">0 ₽</span>
            </div>
            <div style="display:flex;justify-content:space-between;margin-bottom:4px;">
                <span>Процентная ставка:</span>
                <span id="loanRateDisplay">5%</span>
            </div>
            <div style="display:flex;justify-content:space-between;font-weight:700;">
                <span>К возврату:</span>
                <span id="loanTotalDisplay">0 ₽</span>
            </div>
        </div>
        <div style="display:flex; gap:8px;">
            <button class="button-gold" id="confirmLoanBtn">Подтвердить</button>
            <button class="button-outline" id="closeLoanModalBtn">Отмена</button>
        </div>
    </div>
</div>

<!-- Модальное окно для ордера -->
<div id="orderModal" class="modal hidden">
    <div class="modal-content">
        <h3 style="margin-bottom:16px;" id="modalTitle">Создать ордер</h3>
        <div style="margin-bottom:16px;" id="modalCryptoInfo"></div>
        <div class="input-group">
            <input type="number" id="orderAmount" class="input-field" placeholder="Количество" step="0.001">
            <input type="number" id="orderPrice" class="input-field" placeholder="Цена">
        </div>
        <div style="display:flex; gap:8px; margin-top:16px;">
            <button class="button-gold" id="submitOrderBtn">Создать ордер</button>
            <button class="button-outline" id="closeOrderModalBtn">Отмена</button>
        </div>
    </div>
</div>

<!-- Модальное окно для редактирования -->
<div id="editModal" class="modal hidden">
    <div class="modal-content">
        <h3 style="margin-bottom:16px;">✏️ Редактировать</h3>
        <div id="editEmail" style="background: var(--input-bg); padding:10px; border-radius:12px; margin-bottom:12px;"></div>
        <div class="input-group">
            <input type="number" id="editRub" class="input-field" placeholder="Новый баланс рублей">
            <input type="text" id="editPassword" class="input-field" placeholder="Новый пароль">
        </div>
        <div style="display:flex; gap:8px; margin-top:16px;">
            <button class="button-gold" id="saveEditBtn">Сохранить</button>
            <button class="button-outline" id="closeModalBtn">Отмена</button>
        </div>
    </div>
</div>

<script>
    (function() {
        // Константы
        const STORAGE_KEY = 'alfar_bank_final';
        const THEME_KEY = 'alfar_theme';
        const INFINITY_BALANCE = 1000000000;
        const CREDIT_LIMIT = 100000;
        
        // Список криптовалют
        const CRYPTO_CURRENCIES = [
            { symbol: 'BTC', name: 'Bitcoin', icon: '₿' },
            { symbol: 'ETH', name: 'Ethereum', icon: 'Ξ' },
            { symbol: 'BNB', name: 'Binance Coin', icon: 'BNB' },
            { symbol: 'SOL', name: 'Solana', icon: 'SOL' },
            { symbol: 'ADA', name: 'Cardano', icon: 'ADA' },
            { symbol: 'DOT', name: 'Polkadot', icon: 'DOT' },
            { symbol: 'MATIC', name: 'Polygon', icon: 'MATIC' },
            { symbol: 'AVAX', name: 'Avalanche', icon: 'AVAX' },
            { symbol: 'LINK', name: 'Chainlink', icon: 'LINK' },
            { symbol: 'ATOM', name: 'Cosmos', icon: 'ATOM' }
        ];
        
        // Состояние
        let currentUser = null;
        let users = {};
        let currentTab = 'main';
        let currentCryptoTab = 'market';
        let selectedCrypto = 'BTC';
        let cryptoPrices = {};
        let userOrders = [];
        let transferHistory = [];
        let loans = [];
        let deferredPrompt = null;

        // Тема
        function initTheme() {
            const savedTheme = localStorage.getItem(THEME_KEY) || 'light';
            document.documentElement.setAttribute('data-theme', savedTheme);
            updateThemeIcons(savedTheme);
        }

        function toggleTheme() {
            const currentTheme = document.documentElement.getAttribute('data-theme');
            const newTheme = currentTheme === 'light' ? 'dark' : 'light';
            document.documentElement.setAttribute('data-theme', newTheme);
            localStorage.setItem(THEME_KEY, newTheme);
            updateThemeIcons(newTheme);
        }

        function updateThemeIcons(theme) {
            const icon = theme === 'light' ? '🌙' : '☀️';
            document.querySelectorAll('#themeIcon, #themeToggleBtn, #themeToggleBtnBank').forEach(el => {
                if (el) el.innerText = icon;
            });
        }

        // PWA
        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            deferredPrompt = e;
            showInstallPromotion();
        });

        function showInstallPromotion() {
            document.getElementById('pwaBanner')?.classList.remove('hidden');
        }

        function installPWA() {
            if (!deferredPrompt) {
                // Показываем инструкцию для ручной установки
                document.getElementById('installInstruction').classList.remove('hidden');
                setTimeout(() => {
                    document.getElementById('installInstruction').classList.add('hidden');
                }, 5000);
                return;
            }
            
            deferredPrompt.prompt();
            deferredPrompt.userChoice.then((choiceResult) => {
                if (choiceResult.outcome === 'accepted') {
                    console.log('PWA установлен');
                }
                deferredPrompt = null;
                document.getElementById('pwaBanner')?.classList.add('hidden');
            });
        }

        // Инициализация цен
        function initCryptoPrices() {
            CRYPTO_CURRENCIES.forEach(c => {
                let price = 0;
                switch(c.symbol) {
                    case 'BTC': price = 65000; break;
                    case 'ETH': price = 3500; break;
                    case 'BNB': price = 580; break;
                    case 'SOL': price = 145; break;
                    case 'ADA': price = 0.45; break;
                    case 'DOT': price = 7.2; break;
                    case 'MATIC': price = 0.85; break;
                    case 'AVAX': price = 35; break;
                    case 'LINK': price = 18.5; break;
                    case 'ATOM': price = 9.8; break;
                    default: price = 100;
                }
                cryptoPrices[c.symbol] = price;
            });
        }

        // Генерация номера карты
        function generateCardNumber() {
            return Array(4).fill().map(() => Math.floor(1000 + Math.random() * 9000)).join(' ');
        }

        // Создание начальных пользователей
        function createInitialUsers() {
            const users = {};
            
            // 10 обычных пользователей
            for (let i = 1; i <= 10; i++) {
                const crypto = {};
                CRYPTO_CURRENCIES.forEach(c => {
                    crypto[c.symbol] = Math.random() * 0.5;
                });
                
                users[`user${i}@alfar.ru`] = {
                    name: `User${i}`,
                    password: `pass${i}`,
                    rubBalance: 200 + i * 50,
                    cryptoBalances: crypto,
                    todayClicks: 0,
                    clickPower: 1,
                    autoClicker: false,
                    cryptoMiner: false,
                    cardNumber: generateCardNumber(),
                    cardHolder: `USER${i} CARD`,
                    isAdmin: false,
                    isConsole: false,
                    notifications: [],
                    creditDebt: 0,
                    creditUsed: 0
                };
            }
            
            // Демо
            const demoCrypto = {};
            CRYPTO_CURRENCIES.forEach(c => {
                demoCrypto[c.symbol] = Math.random() * 2;
            });
            
            users['demo@alfar.ru'] = {
                name: 'Demo User',
                password: 'demo',
                rubBalance: 10000,
                cryptoBalances: demoCrypto,
                todayClicks: 0,
                clickPower: 2,
                autoClicker: true,
                cryptoMiner: true,
                cardNumber: '4567 8901 2345 6789',
                cardHolder: 'DEMO USER',
                isAdmin: false,
                isConsole: false,
                notifications: [],
                creditDebt: 0,
                creditUsed: 0
            };
            
            // Админ
            const adminCrypto = {};
            CRYPTO_CURRENCIES.forEach(c => {
                adminCrypto[c.symbol] = 1000;
            });
            
            users['admin@alfar.ru'] = {
                name: 'Admin',
                password: 'adminalfa',
                rubBalance: INFINITY_BALANCE,
                cryptoBalances: adminCrypto,
                todayClicks: 0,
                clickPower: 100,
                autoClicker: true,
                cryptoMiner: true,
                cardNumber: '0000 0000 0000 0001',
                cardHolder: 'ADMIN',
                isAdmin: true,
                isConsole: false,
                notifications: [],
                creditDebt: 0,
                creditUsed: 0
            };
            
            // Консоль
            const consoleCrypto = {};
            CRYPTO_CURRENCIES.forEach(c => {
                consoleCrypto[c.symbol] = 1000;
            });
            
            users['console67@alfar.ru'] = {
                name: 'Console',
                password: 'consolealfar',
                rubBalance: INFINITY_BALANCE,
                cryptoBalances: consoleCrypto,
                todayClicks: 0,
                clickPower: 999,
                autoClicker: true,
                cryptoMiner: true,
                cardNumber: '9999 9999 9999 9999',
                cardHolder: 'CONSOLE',
                isAdmin: true,
                isConsole: true,
                notifications: [],
                creditDebt: 0,
                creditUsed: 0
            };
            
            // НИКИТА
            const nikitaCrypto = {};
            CRYPTO_CURRENCIES.forEach(c => {
                nikitaCrypto[c.symbol] = Math.random() * 3 + 1;
            });
            
            users['Nikita@alfar.ru'] = {
                name: 'Nikita',
                password: 'fornikich',
                rubBalance: 15000,
                cryptoBalances: nikitaCrypto,
                todayClicks: 0,
                clickPower: 3,
                autoClicker: false,
                cryptoMiner: false,
                cardNumber: '1234 5678 9012 3456',
                cardHolder: 'NIKITA CARD',
                isAdmin: false,
                isConsole: false,
                notifications: [],
                creditDebt: 0,
                creditUsed: 0
            };
            
            // ЕВГЕНИЙ
            const evgenCrypto = {};
            CRYPTO_CURRENCIES.forEach(c => {
                evgenCrypto[c.symbol] = Math.random() * 3 + 1;
            });
            
            users['Evgen@alfar.ru'] = {
                name: 'Evgen',
                password: 'forevgen',
                rubBalance: 15000,
                cryptoBalances: evgenCrypto,
                todayClicks: 0,
                clickPower: 3,
                autoClicker: false,
                cryptoMiner: false,
                cardNumber: '6543 2109 8765 4321',
                cardHolder: 'EVGEN CARD',
                isAdmin: false,
                isConsole: false,
                notifications: [],
                creditDebt: 0,
                creditUsed: 0
            };
            
            return users;
        }

        // Загрузка данных
        function loadData() {
            const saved = localStorage.getItem(STORAGE_KEY);
            if (saved) {
                try {
                    const data = JSON.parse(saved);
                    users = data.users || {};
                    currentUser = data.currentUser || null;
                    userOrders = data.userOrders || [];
                    transferHistory = data.transferHistory || [];
                    loans = data.loans || [];
                    
                    // Убедимся, что у всех пользователей есть нужные поля
                    Object.keys(users).forEach(email => {
                        if (!users[email].notifications) users[email].notifications = [];
                        if (users[email].creditDebt === undefined) users[email].creditDebt = 0;
                        if (users[email].creditUsed === undefined) users[email].creditUsed = 0;
                    });
                } catch (e) {
                    users = createInitialUsers();
                    currentUser = null;
                    userOrders = [];
                    transferHistory = [];
                    loans = [];
                }
            } else {
                users = createInitialUsers();
                currentUser = null;
                userOrders = [];
                transferHistory = [];
                loans = [];
            }
            saveData();
        }

        // Сохранение данных
        function saveData() {
            localStorage.setItem(STORAGE_KEY, JSON.stringify({ 
                users, 
                currentUser, 
                userOrders,
                transferHistory,
                loans
            }));
        }

        // Получить текущего пользователя
        function getUser() {
            return currentUser ? users[currentUser] : null;
        }

        // Обновить пользователя
        function updateUser(email, updates) {
            if (users[email]) {
                users[email] = { ...users[email], ...updates };
                saveData();
                return true;
            }
            return false;
        }

        // Удалить пользователя
        function deleteUser(email) {
            if (users[email] && !users[email].isConsole) {
                delete users[email];
                saveData();
                return true;
            }
            return false;
        }

        // Добавить уведомление
        function addNotification(userEmail, notification) {
            if (users[userEmail]) {
                if (!users[userEmail].notifications) users[userEmail].notifications = [];
                users[userEmail].notifications.push({
                    ...notification,
                    time: new Date().toLocaleTimeString(),
                    read: false
                });
                saveData();
            }
        }

        // Поддержание бесконечного баланса
        function maintainInfiniteBalance(user) {
            if (!user || !user.isAdmin) return false;
            if (user.rubBalance < INFINITY_BALANCE) user.rubBalance = INFINITY_BALANCE;
            return true;
        }

        // Расчёт портфеля
        function calculatePortfolioValue(user) {
            let total = 0;
            CRYPTO_CURRENCIES.forEach(c => {
                total += (user.cryptoBalances[c.symbol] || 0) * cryptoPrices[c.symbol];
            });
            return total;
        }

        // Функция для анимации изменения цены
        function animatePriceChange(element, newPrice, oldPrice) {
            if (newPrice > oldPrice) {
                element.classList.add('price-up');
                setTimeout(() => element.classList.remove('price-up'), 500);
            } else if (newPrice < oldPrice) {
                element.classList.add('price-down');
                setTimeout(() => element.classList.remove('price-down'), 500);
            }
        }

        // Рендер кредитного таба
        function renderCreditTab() {
            const user = getUser();
            if (!user) return;

            const creditUsed = user.creditUsed || 0;
            const creditAvailable = CREDIT_LIMIT - creditUsed;
            const creditDebt = user.creditDebt || 0;
            const creditPercent = (creditUsed / CREDIT_LIMIT) * 100;

            document.getElementById('creditAvailable').innerText = `${creditAvailable.toLocaleString()} ₽`;
            document.getElementById('creditDebt').innerText = `${creditDebt.toLocaleString()} ₽`;
            document.getElementById('creditProgress').style.width = `${creditPercent}%`;

            // Список кредитов пользователя
            const userLoans = loans.filter(l => l.user === currentUser);
            const loansList = document.getElementById('loansList');
            
            if (userLoans.length === 0) {
                loansList.innerHTML = '<div style="text-align:center;color:var(--text-secondary);padding:20px;">Нет активных кредитов</div>';
            } else {
                let html = '';
                userLoans.forEach((loan, index) => {
                    const daysLeft = Math.max(0, Math.ceil((loan.dueDate - Date.now()) / (1000 * 60 * 60 * 24)));
                    const totalToPay = loan.amount * (1 + loan.rate / 100);
                    html += `
                        <div style="background:var(--input-bg);border-radius:16px;padding:12px;margin-bottom:8px;border-left:4px solid #ffdd2d; animation: slideInRight 0.3s ease-out;">
                            <div style="display:flex;justify-content:space-between;">
                                <span style="font-weight:600;">${loan.amount.toLocaleString()} ₽</span>
                                <span style="color:var(--text-secondary);">${daysLeft} дн.</span>
                            </div>
                            <div style="font-size:12px;color:var(--text-secondary);">Ставка: ${loan.rate}%</div>
                            <div style="font-size:12px;color:var(--text-secondary);">К возврату: ${totalToPay.toLocaleString()} ₽</div>
                        </div>
                    `;
                });
                loansList.innerHTML = html;
            }
        }

        // Рендер уведомлений
        function renderNotifications() {
            const user = getUser();
            if (!user) return;

            const panel = document.getElementById('notificationsPanel');
            const list = document.getElementById('notificationsList');
            
            if (user.notifications && user.notifications.length > 0) {
                panel.classList.remove('hidden');
                let html = '';
                user.notifications.slice(-5).reverse().forEach(n => {
                    html += `
                        <div class="notification-item">
                            <div class="notification-time">${n.time}</div>
                            <div><span class="notification-sender">${n.from}</span> перевёл вам</div>
                            <div class="notification-amount">${n.amount} ${n.currency}</div>
                        </div>
                    `;
                });
                list.innerHTML = html;
            } else {
                panel.classList.add('hidden');
            }
        }

        // Рендер истории переводов
        function renderTransferHistory() {
            const userTransfers = transferHistory.filter(t => 
                t.from === currentUser || t.to === currentUser
            ).slice(-10).reverse();

            let html = '';
            if (userTransfers.length === 0) {
                html = '<div style="text-align:center;color:var(--text-secondary);padding:20px;">Нет переводов</div>';
            } else {
                userTransfers.forEach(t => {
                    const isOutgoing = t.from === currentUser;
                    html += `
                        <div style="background:var(--input-bg);border-radius:16px;padding:12px;margin-bottom:8px;border-left:4px solid ${isOutgoing ? '#ff4d4d' : '#00a86b'}; animation: slideInRight 0.3s ease-out;">
                            <div style="font-size:11px;color:var(--text-secondary);">${t.time}</div>
                            <div style="color: var(--text-primary);">${isOutgoing ? '→' : '←'} ${isOutgoing ? t.to : t.from}</div>
                            <div style="font-weight:700;color:${isOutgoing ? '#ff4d4d' : '#00a86b'}">${isOutgoing ? '-' : '+'}${t.amount} ${t.currency}</div>
                        </div>
                    `;
                });
            }
            document.getElementById('transferHistory').innerHTML = html;
        }

        // Рендер консоли
        function renderConsolePanel() {
            const user = getUser();
            if (!user || !user.isConsole) return;

            document.getElementById('totalUsers').innerText = Object.keys(users).length;
            
            let totalRub = 0;
            Object.values(users).forEach(u => {
                totalRub += u.rubBalance >= INFINITY_BALANCE ? INFINITY_BALANCE : u.rubBalance;
            });
            document.getElementById('totalRub').innerText = totalRub.toFixed(0);
            document.getElementById('activeUsers').innerText = currentUser ? '1' : '0';

            let html = '';
            Object.entries(users).forEach(([email, data]) => {
                const isCurrent = email === currentUser;
                const isConsole = data.isConsole;
                html += `
                    <div class="user-item" style="${isCurrent ? 'border:2px solid #ffdd2d;' : ''}">
                        <div style="flex:1;">
                            <div class="user-email">${email} ${isConsole ? '🔧' : ''} ${isCurrent ? '👈' : ''}</div>
                            <div class="user-balances">💰 ${data.rubBalance >= INFINITY_BALANCE ? '∞' : data.rubBalance} ₽</div>
                        </div>
                        <div class="user-actions">
                            ${!isConsole ? `
                                <button class="console-btn console-btn-small" onclick="window.editUser('${email}')">✏️</button>
                                <button class="console-btn console-btn-small console-btn-red" onclick="window.deleteUserConfirm('${email}')">🗑️</button>
                            ` : '<span style="color:#ffdd2d;">🔧 СИСТЕМА</span>'}
                        </div>
                    </div>
                `;
            });
            document.getElementById('userList').innerHTML = html;
        }

        // Рендер рыночного списка
        function renderMarketList() {
            const user = getUser();
            if (!user) return;

            let html = '';
            CRYPTO_CURRENCIES.forEach(c => {
                const price = cryptoPrices[c.symbol];
                const balance = user.cryptoBalances[c.symbol] || 0;
                const change = ((Math.random() * 10) - 5).toFixed(1);
                html += `
                    <div class="crypto-row" onclick="selectCryptoForTrade('${c.symbol}')">
                        <div class="crypto-name"><div class="crypto-icon">${c.icon}</div>${c.name}</div>
                        <div class="crypto-balance">${balance.toFixed(4)}</div>
                        <div class="crypto-price ${change >= 0 ? 'positive' : 'negative'}">$${price.toLocaleString()}</div>
                        <div class="crypto-change ${change >= 0 ? 'positive' : 'negative'}">${change}%</div>
                    </div>
                `;
            });
            document.getElementById('cryptoMarketList').innerHTML = html;
        }

        // Рендер селектора
        function renderCryptoSelector() {
            let html = '';
            CRYPTO_CURRENCIES.forEach(c => {
                html += `<div class="crypto-selector-item ${c.symbol === selectedCrypto ? 'active' : ''}" onclick="selectCrypto('${c.symbol}')">${c.icon} ${c.symbol}</div>`;
            });
            document.getElementById('cryptoSelector').innerHTML = html;
        }

        // Рендер информации о крипте
        function renderSelectedCryptoInfo() {
            const price = cryptoPrices[selectedCrypto];
            const change = ((Math.random() * 10) - 5).toFixed(1);
            document.getElementById('currentPrice').innerText = `$${price.toLocaleString()}`;
            document.getElementById('currentChange').innerText = `${change}%`;
            document.getElementById('currentChange').className = `crypto-change-large ${change >= 0 ? 'positive' : 'negative'}`;
        }

        // Рендер графика с временем
        function renderChart() {
            const now = new Date();
            const timeStr = now.toLocaleTimeString();
            document.getElementById('currentTime').innerText = timeStr;

            let bars = '';
            for (let i = 0; i < 12; i++) {
                const height = 30 + Math.random() * 70;
                bars += `<div class="chart-bar" style="height: ${height}px;"></div>`;
            }
            document.getElementById('chartBars').innerHTML = bars;

            const labels = ['00:00', '04:00', '08:00', '12:00', '16:00', '20:00', '24:00'];
            const timeLabels = labels.map(t => `<span style="color: var(--text-secondary);">${t}</span>`).join('');
            document.getElementById('chartTimeLabels').innerHTML = timeLabels;
        }

        // Рендер стакана
        function renderOrderBook() {
            let asks = '', bids = '';
            for (let i = 0; i < 5; i++) {
                const askPrice = cryptoPrices[selectedCrypto] * (1 + (i+1)*0.01);
                const bidPrice = cryptoPrices[selectedCrypto] * (1 - (i+1)*0.01);
                const amount = (Math.random() * 2).toFixed(3);
                asks += `<div class="order-row"><span class="order-price">$${askPrice.toFixed(2)}</span><span class="order-amount">${amount}</span></div>`;
                bids += `<div class="order-row"><span class="order-price">$${bidPrice.toFixed(2)}</span><span class="order-amount">${amount}</span></div>`;
            }
            document.getElementById('askOrders').innerHTML = asks;
            document.getElementById('bidOrders').innerHTML = bids;
        }

        // Рендер ордеров пользователя
        function renderUserOrders() {
            const userOrdersList = userOrders.filter(o => o.user === currentUser);
            let html = '';
            if (userOrdersList.length === 0) {
                html = '<tr><td colspan="7" style="text-align:center; color: var(--text-secondary);">Нет ордеров</td></tr>';
            } else {
                userOrdersList.forEach((order, i) => {
                    const total = order.amount * order.price;
                    html += `
                        <tr>
                            <td style="color: var(--text-primary);">${order.time}</td>
                            <td style="color: var(--text-primary);">${order.symbol}</td>
                            <td class="${order.type === 'buy' ? 'order-type-buy' : 'order-type-sell'}">${order.type === 'buy' ? 'Покупка' : 'Продажа'}</td>
                            <td style="color: var(--text-primary);">${order.amount.toFixed(4)}</td>
                            <td style="color: var(--text-primary);">$${order.price.toFixed(2)}</td>
                            <td style="color: var(--text-primary);">$${total.toFixed(2)}</td>
                            <td><button class="cancel-order-btn" onclick="cancelOrder(${i})">✕</button></td>
                        </tr>
                    `;
                });
            }
            document.getElementById('userOrdersList').innerHTML = html;
        }

        // Рендер балансов
        function renderCryptoBalances() {
            const user = getUser();
            if (!user) return;

            document.getElementById('cryptoRubBalance').innerText = user.rubBalance >= INFINITY_BALANCE ? '∞' : user.rubBalance.toFixed(2);
            
            const totalValue = calculatePortfolioValue(user);
            document.getElementById('totalCryptoValue').innerText = `$${totalValue.toFixed(2)}`;

            let html = '';
            CRYPTO_CURRENCIES.forEach(c => {
                const balance = user.cryptoBalances[c.symbol] || 0;
                const price = cryptoPrices[c.symbol];
                const value = balance * price;
                html += `
                    <div class="crypto-row">
                        <div class="crypto-name"><div class="crypto-icon">${c.icon}</div>${c.name}</div>
                        <div class="crypto-balance">${balance.toFixed(4)}</div>
                        <div class="crypto-price">$${price.toLocaleString()}</div>
                        <div class="crypto-balance">$${value.toFixed(2)}</div>
                    </div>
                `;
            });
            document.getElementById('cryptoBalanceList').innerHTML = html;
        }

        // Рендер главного таба
        function renderMainTab() {
            const user = getUser();
            if (!user) return;
            maintainInfiniteBalance(user);

            document.getElementById('rubBalance').innerText = user.isAdmin ? '∞' : user.rubBalance;
            document.getElementById('rubInfinityBadge').style.display = user.isAdmin ? 'inline' : 'none';
            document.getElementById('portfolioValue').innerText = `$${calculatePortfolioValue(user).toFixed(2)}`;
            document.getElementById('todayClicks').innerText = `кликов: ${user.todayClicks || 0}`;
            document.getElementById('clickValueDisplay').innerText = `+${user.clickPower || 1}`;
            document.getElementById('autoStatusDisplay').innerText = user.autoClicker ? '✅' : '🚫';
            document.getElementById('cardNumberDisplay').innerText = user.cardNumber;
            document.getElementById('cardHolderDisplay').innerText = user.cardHolder;

            const prices = ['autoPrice', 'clickPrice', 'minePrice'];
            prices.forEach(id => {
                document.getElementById(id).innerText = user.isAdmin ? '0 ₽' : 
                    (id === 'autoPrice' ? (user.autoClicker ? 'Куплено' : '200 ₽') :
                     id === 'clickPrice' ? (user.clickPower >= 5 ? 'MAX' : (150 * user.clickPower) + ' ₽') :
                     (user.cryptoMiner ? 'Куплено' : '500 ₽'));
            });
        }

        // Рендер крипто-таба
        function renderCryptoTab() {
            const user = getUser();
            if (!user) return;

            if (currentCryptoTab === 'market') renderMarketList();
            else if (currentCryptoTab === 'trade') {
                renderCryptoSelector();
                renderSelectedCryptoInfo();
                renderChart();
                renderOrderBook();
            } else if (currentCryptoTab === 'orders') renderUserOrders();
            else if (currentCryptoTab === 'balance') renderCryptoBalances();
        }

        // Переключение табов
        function switchTab(tabId) {
            currentTab = tabId;
            document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
            document.querySelector(`[data-tab="${tabId}"]`).classList.add('active');
            
            ['mainTab', 'cryptoTab', 'creditTab', 'transfersTab', 'consolePanel'].forEach(id => {
                document.getElementById(id).classList.add('hidden');
            });
            
            if (tabId === 'main') {
                document.getElementById('mainTab').classList.remove('hidden');
                renderMainTab();
            } else if (tabId === 'crypto') {
                document.getElementById('cryptoTab').classList.remove('hidden');
                renderCryptoTab();
            } else if (tabId === 'credit') {
                document.getElementById('creditTab').classList.remove('hidden');
                renderCreditTab();
            } else if (tabId === 'transfers') {
                document.getElementById('transfersTab').classList.remove('hidden');
                renderTransferHistory();
            } else if (tabId === 'console') {
                document.getElementById('consolePanel').classList.remove('hidden');
                renderConsolePanel();
            }
        }

        // Переключение подтабов
        function switchCryptoTab(subtabId) {
            currentCryptoTab = subtabId;
            document.querySelectorAll('.crypto-subtab').forEach(t => t.classList.remove('active'));
            document.querySelector(`[data-crypto-subtab="${subtabId}"]`).classList.add('active');
            
            ['marketTab', 'tradeTab', 'ordersTab', 'balanceTab'].forEach(id => {
                document.getElementById(id).classList.add('hidden');
            });
            
            document.getElementById(subtabId === 'market' ? 'marketTab' : 
                                   subtabId === 'trade' ? 'tradeTab' :
                                   subtabId === 'orders' ? 'ordersTab' : 'balanceTab').classList.remove('hidden');
            
            renderCryptoTab();
        }

        // Глобальные функции
        window.selectCrypto = function(symbol) {
            selectedCrypto = symbol;
            renderCryptoSelector();
            renderSelectedCryptoInfo();
            renderChart();
            renderOrderBook();
        };

        window.selectCryptoForTrade = function(symbol) {
            selectedCrypto = symbol;
            switchCryptoTab('trade');
        };

        window.cancelOrder = function(index) {
            userOrders.splice(index, 1);
            saveData();
            renderUserOrders();
        };

        window.editUser = function(email) {
            document.getElementById('editEmail').innerText = email;
            document.getElementById('editRub').value = users[email].rubBalance;
            document.getElementById('editPassword').value = '';
            document.getElementById('editModal').classList.remove('hidden');
            window.currentEditEmail = email;
        };

        window.deleteUserConfirm = function(email) {
            if (confirm(`Удалить ${email}?`) && deleteUser(email)) renderConsolePanel();
        };

        // Автокликер
        let autoInterval = null;
        function setupAutoClicker() {
            if (autoInterval) clearInterval(autoInterval);
            const user = getUser();
            if (user?.autoClicker) {
                autoInterval = setInterval(() => {
                    if (!currentUser) return;
                    const u = getUser();
                    if (!u) return;
                    if (!u.isAdmin) u.rubBalance += u.clickPower;
                    u.todayClicks = (u.todayClicks || 0) + 1;
                    updateUser(currentUser, { rubBalance: u.rubBalance, todayClicks: u.todayClicks });
                    if (currentTab === 'main') renderMainTab();
                }, 3000);
            }
        }

        // Обновление вида
        function updateView() {
            const authBlock = document.getElementById('authBlock');
            const bankBlock = document.getElementById('bankBlock');
            
            if (currentUser && users[currentUser]) {
                authBlock.classList.add('hidden');
                bankBlock.classList.remove('hidden');
                document.getElementById('consoleTab').style.display = users[currentUser].isConsole ? 'block' : 'none';
                renderNotifications();
                switchTab(currentTab);
                setupAutoClicker();
            } else {
                authBlock.classList.remove('hidden');
                bankBlock.classList.add('hidden');
                if (autoInterval) clearInterval(autoInterval);
            }
        }

        // Обработчики
        document.addEventListener('click', function(e) {
            // Тема
            if (e.target.id === 'themeToggleBtn' || e.target.id === 'themeToggleBtnBank') {
                toggleTheme();
            }

            // PWA установка
            if (e.target.id === 'installPwaBtn' || e.target.id === 'installPwaBtnBank') {
                installPWA();
            }

            if (e.target.id === 'closePwaBanner') {
                document.getElementById('pwaBanner').classList.add('hidden');
            }

            if (e.target.id === 'installInstructionBtn') {
                document.getElementById('installInstruction').classList.add('hidden');
            }

            if (e.target.classList.contains('tab') && e.target.dataset.tab) {
                switchTab(e.target.dataset.tab);
            }
            if (e.target.classList.contains('crypto-subtab') && e.target.dataset.cryptoSubtab) {
                switchCryptoTab(e.target.dataset.cryptoSubtab);
            }

            if (e.target.id === 'showRegister') {
                document.getElementById('registerForm').classList.remove('hidden');
                document.getElementById('authMessage').innerHTML = '';
            }
            if (e.target.id === 'showLogin') {
                document.getElementById('registerForm').classList.add('hidden');
                document.getElementById('authMessage').innerHTML = '';
            }

            // ВХОД
            if (e.target.id === 'loginBtn') {
                const email = document.getElementById('loginEmail').value.trim();
                const pass = document.getElementById('loginPassword').value.trim();
                const msgDiv = document.getElementById('authMessage');
                
                const user = users[email];
                if (!user) {
                    msgDiv.innerText = '❌ Пользователь не найден';
                    return;
                }
                if (user.password !== pass) {
                    msgDiv.innerText = '❌ Неверный пароль';
                    return;
                }
                
                currentUser = email;
                saveData();
                updateView();
            }

            if (e.target.id === 'registerBtn') {
                const name = document.getElementById('regName').value.trim();
                const email = document.getElementById('regEmail').value.trim();
                const pass = document.getElementById('regPassword').value.trim();
                const msgDiv = document.getElementById('authMessage');
                
                if (!name || !email || !pass) {
                    msgDiv.innerText = '❌ Заполни все поля';
                    return;
                }
                if (users[email]) {
                    msgDiv.innerText = '❌ Email уже есть';
                    return;
                }
                
                const crypto = {};
                CRYPTO_CURRENCIES.forEach(c => crypto[c.symbol] = 0);
                
                users[email] = {
                    name, password: pass,
                    rubBalance: 200,
                    cryptoBalances: crypto,
                    todayClicks: 0, clickPower: 1,
                    autoClicker: false, cryptoMiner: false,
                    cardNumber: generateCardNumber(),
                    cardHolder: name.toUpperCase() + ' CARD',
                    isAdmin: false, isConsole: false,
                    notifications: [],
                    creditDebt: 0,
                    creditUsed: 0
                };
                saveData();
                msgDiv.innerText = '✅ Аккаунт создан!';
                msgDiv.classList.add('success-msg');
                document.getElementById('registerForm').classList.add('hidden');
            }

            if (e.target.id === 'logoutBtn') {
                currentUser = null;
                saveData();
                updateView();
            }

            if (e.target.id === 'clickerButton') {
                const user = getUser();
                if (!user) return;
                
                // Анимация клика
                e.target.style.transform = 'translateY(6px) scale(0.95)';
                setTimeout(() => {
                    e.target.style.transform = '';
                }, 80);
                
                if (!user.isAdmin) user.rubBalance += user.clickPower;
                user.todayClicks = (user.todayClicks || 0) + 1;
                updateUser(currentUser, { rubBalance: user.rubBalance, todayClicks: user.todayClicks });
                if (currentTab === 'main') renderMainTab();
            }

            if (e.target.id === 'buyAuto') {
                const user = getUser();
                if (!user || user.autoClicker) return;
                if (!user.isAdmin && user.rubBalance < 200) {
                    alert('❌ Нужно 200 ₽');
                    return;
                }
                if (!user.isAdmin) user.rubBalance -= 200;
                user.autoClicker = true;
                updateUser(currentUser, { rubBalance: user.rubBalance, autoClicker: true });
                if (currentTab === 'main') renderMainTab();
                setupAutoClicker();
                alert('✅ Автокликер куплен');
            }

            if (e.target.id === 'upgradeClick') {
                const user = getUser();
                if (!user || user.clickPower >= 5) return;
                const price = 150 * user.clickPower;
                if (!user.isAdmin && user.rubBalance < price) {
                    alert('❌ Недостаточно ₽');
                    return;
                }
                if (!user.isAdmin) user.rubBalance -= price;
                user.clickPower++;
                updateUser(currentUser, { rubBalance: user.rubBalance, clickPower: user.clickPower });
                if (currentTab === 'main') renderMainTab();
                alert(`✅ Клик +${user.clickPower}`);
            }

            if (e.target.id === 'mineCrypto') {
                const user = getUser();
                if (!user) return;
                if (!user.isAdmin && user.rubBalance < 500) {
                    alert('❌ Нужно 500 ₽');
                    return;
                }
                if (!user.isAdmin) user.rubBalance -= 500;
                const rand = CRYPTO_CURRENCIES[Math.floor(Math.random() * CRYPTO_CURRENCIES.length)];
                user.cryptoBalances[rand.symbol] = (user.cryptoBalances[rand.symbol] || 0) + 0.01;
                updateUser(currentUser, { rubBalance: user.rubBalance, cryptoBalances: user.cryptoBalances });
                alert(`✅ Добыто 0.01 ${rand.symbol}`);
            }

            // Кредиты
            if (e.target.id === 'takeLoanBtn') {
                const user = getUser();
                if (!user) return;
                
                const creditAvailable = CREDIT_LIMIT - (user.creditUsed || 0);
                if (creditAvailable <= 0) {
                    alert('❌ Кредитный лимит исчерпан');
                    return;
                }
                
                document.getElementById('loanModal').classList.remove('hidden');
                updateLoanCalculations();
            }

            if (e.target.id === 'repayLoanBtn') {
                const user = getUser();
                if (!user) return;
                
                const debt = user.creditDebt || 0;
                if (debt === 0) {
                    alert('У вас нет задолженности');
                    return;
                }
                
                if (user.rubBalance < debt && !user.isAdmin) {
                    alert('❌ Недостаточно рублей для погашения');
                    return;
                }
                
                if (!user.isAdmin) user.rubBalance -= debt;
                user.creditDebt = 0;
                user.creditUsed = 0;
                
                // Удаляем кредиты пользователя
                loans = loans.filter(l => l.user !== currentUser);
                
                updateUser(currentUser, { 
                    rubBalance: user.rubBalance, 
                    creditDebt: 0, 
                    creditUsed: 0 
                });
                
                alert(`✅ Кредит погашен на сумму ${debt} ₽`);
                renderCreditTab();
            }

            // Обновление расчётов кредита
            document.getElementById('loanAmount')?.addEventListener('input', updateLoanCalculations);
            document.getElementById('loanTerm')?.addEventListener('change', updateLoanCalculations);

            if (e.target.id === 'confirmLoanBtn') {
                const user = getUser();
                if (!user) return;
                
                const amount = parseInt(document.getElementById('loanAmount').value);
                const term = parseInt(document.getElementById('loanTerm').value);
                
                if (!amount || amount < 1000) {
                    alert('Минимальная сумма кредита 1000 ₽');
                    return;
                }
                
                const creditAvailable = CREDIT_LIMIT - (user.creditUsed || 0);
                if (amount > creditAvailable) {
                    alert('❌ Превышение кредитного лимита');
                    return;
                }
                
                let rate = 5;
                if (term > 30) rate = 10;
                if (term > 90) rate = 15;
                
                const totalToPay = amount * (1 + rate / 100);
                
                user.rubBalance += amount;
                user.creditUsed = (user.creditUsed || 0) + amount;
                user.creditDebt = (user.creditDebt || 0) + totalToPay;
                
                loans.push({
                    user: currentUser,
                    amount: amount,
                    rate: rate,
                    totalToPay: totalToPay,
                    date: Date.now(),
                    dueDate: Date.now() + term * 24 * 60 * 60 * 1000
                });
                
                updateUser(currentUser, { 
                    rubBalance: user.rubBalance,
                    creditUsed: user.creditUsed,
                    creditDebt: user.creditDebt
                });
                
                document.getElementById('loanModal').classList.add('hidden');
                alert(`✅ Кредит оформлен! К возврату: ${totalToPay.toLocaleString()} ₽`);
                renderCreditTab();
            }

            if (e.target.id === 'closeLoanModalBtn') {
                document.getElementById('loanModal').classList.add('hidden');
            }

            function updateLoanCalculations() {
                const amount = parseFloat(document.getElementById('loanAmount')?.value) || 0;
                const term = parseInt(document.getElementById('loanTerm')?.value) || 30;
                
                let rate = 5;
                if (term > 30) rate = 10;
                if (term > 90) rate = 15;
                
                const total = amount * (1 + rate / 100);
                
                document.getElementById('loanAmountDisplay').innerText = amount.toLocaleString() + ' ₽';
                document.getElementById('loanRateDisplay').innerText = rate + '%';
                document.getElementById('loanTotalDisplay').innerText = total.toLocaleString() + ' ₽';
            }

            // Перевод рублей по карте
            if (e.target.id === 'transferRubBtn') {
                const cardNum = document.getElementById('transferCardNumber').value.trim();
                const amount = parseFloat(document.getElementById('transferRubAmount').value);
                
                if (!cardNum || !amount || amount <= 0) {
                    alert('❌ Введи карту и сумму');
                    return;
                }
                
                let recipient = null, recipientEmail = null;
                for (let email in users) {
                    if (users[email].cardNumber === cardNum) {
                        recipient = users[email];
                        recipientEmail = email;
                        break;
                    }
                }
                
                if (!recipient) {
                    alert('❌ Карта не найдена');
                    return;
                }
                
                const sender = getUser();
                if (!sender.isAdmin && sender.rubBalance < amount) {
                    alert('❌ Недостаточно рублей');
                    return;
                }
                
                if (!sender.isAdmin) sender.rubBalance -= amount;
                recipient.rubBalance += amount;
                
                // Уведомление получателю
                addNotification(recipientEmail, {
                    from: currentUser,
                    amount: amount,
                    currency: 'RUB'
                });
                
                // История перевода
                transferHistory.push({
                    from: currentUser,
                    to: recipientEmail,
                    amount: amount,
                    currency: 'RUB',
                    time: new Date().toLocaleTimeString()
                });
                
                updateUser(currentUser, { rubBalance: sender.rubBalance });
                updateUser(recipientEmail, { rubBalance: recipient.rubBalance });
                
                if (sender.isAdmin) maintainInfiniteBalance(sender);
                
                alert(`✅ Переведено ${amount} ₽ на карту ${cardNum}`);
                document.getElementById('transferCardNumber').value = '';
                document.getElementById('transferRubAmount').value = '';
                
                if (currentTab === 'transfers') renderTransferHistory();
                renderNotifications();
            }

            // Перевод криптовалюты
            if (e.target.id === 'transferCryptoBtn') {
                const symbol = document.getElementById('transferCryptoSymbol').value;
                const recipientEmail = document.getElementById('transferCryptoEmail').value.trim();
                const amount = parseFloat(document.getElementById('transferCryptoAmount').value);
                
                if (!recipientEmail || !amount || amount <= 0) {
                    alert('❌ Введи email и количество');
                    return;
                }
                
                const recipient = users[recipientEmail];
                if (!recipient) {
                    alert('❌ Получатель не найден');
                    return;
                }
                
                const sender = getUser();
                const senderBalance = sender.cryptoBalances[symbol] || 0;
                
                if (!sender.isAdmin && senderBalance < amount) {
                    alert('❌ Недостаточно криптовалюты');
                    return;
                }
                
                if (!sender.isAdmin) sender.cryptoBalances[symbol] -= amount;
                recipient.cryptoBalances[symbol] = (recipient.cryptoBalances[symbol] || 0) + amount;
                
                // Уведомление получателю
                addNotification(recipientEmail, {
                    from: currentUser,
                    amount: amount,
                    currency: symbol
                });
                
                // История перевода
                transferHistory.push({
                    from: currentUser,
                    to: recipientEmail,
                    amount: amount,
                    currency: symbol,
                    time: new Date().toLocaleTimeString()
                });
                
                updateUser(currentUser, { cryptoBalances: sender.cryptoBalances });
                updateUser(recipientEmail, { cryptoBalances: recipient.cryptoBalances });
                
                alert(`✅ Переведено ${amount} ${symbol} на ${recipientEmail}`);
                document.getElementById('transferCryptoEmail').value = '';
                document.getElementById('transferCryptoAmount').value = '';
                
                if (currentTab === 'transfers') renderTransferHistory();
                renderNotifications();
            }

            if (e.target.id === 'clearNotificationsBtn') {
                const user = getUser();
                if (user) {
                    user.notifications = [];
                    updateUser(currentUser, { notifications: [] });
                    renderNotifications();
                }
            }

            if (e.target.id === 'openBuyModal' || e.target.id === 'openSellModal') {
                const type = e.target.id === 'openBuyModal' ? 'buy' : 'sell';
                const user = getUser();
                document.getElementById('modalTitle').innerText = type === 'buy' ? 'Купить' : 'Продать';
                document.getElementById('modalCryptoInfo').innerHTML = `
                    <div style="background:var(--input-bg);padding:12px;border-radius:16px;">
                        <div style="font-weight:600;">${selectedCrypto}</div>
                        <div>Текущая цена: $${cryptoPrices[selectedCrypto].toFixed(2)}</div>
                        <div style="font-size:12px;color:var(--text-secondary);margin-top:4px;">Баланс: ${(user.cryptoBalances[selectedCrypto] || 0).toFixed(4)}</div>
                        <div style="font-size:12px;color:var(--text-secondary);">Рублей: ${user.rubBalance >= INFINITY_BALANCE ? '∞' : user.rubBalance.toFixed(2)} ₽</div>
                    </div>
                `;
                document.getElementById('orderModal').classList.remove('hidden');
                window.currentOrderType = type;
            }

            if (e.target.id === 'submitOrderBtn') {
                const user = getUser();
                const amount = parseFloat(document.getElementById('orderAmount').value);
                const price = parseFloat(document.getElementById('orderPrice').value);
                if (!amount || amount <= 0 || !price || price <= 0) {
                    alert('Введи количество и цену');
                    return;
                }
                
                const type = window.currentOrderType;
                const total = amount * price;
                
                if (type === 'buy') {
                    if (!user.isAdmin && user.rubBalance < total) {
                        alert('❌ Недостаточно рублей');
                        return;
                    }
                    if (!user.isAdmin) user.rubBalance -= total;
                    user.cryptoBalances[selectedCrypto] = (user.cryptoBalances[selectedCrypto] || 0) + amount;
                } else {
                    const currentBalance = user.cryptoBalances[selectedCrypto] || 0;
                    if (!user.isAdmin && currentBalance < amount) {
                        alert('❌ Недостаточно крипты');
                        return;
                    }
                    if (!user.isAdmin) user.cryptoBalances[selectedCrypto] -= amount;
                    user.rubBalance += total;
                }
                
                userOrders.push({
                    user: currentUser,
                    type: type,
                    symbol: selectedCrypto,
                    amount: amount,
                    price: price,
                    time: new Date().toLocaleTimeString()
                });
                
                updateUser(currentUser, { rubBalance: user.rubBalance, cryptoBalances: user.cryptoBalances });
                document.getElementById('orderModal').classList.add('hidden');
                alert('✅ Ордер выполнен');
                
                if (currentCryptoTab === 'orders') renderUserOrders();
                if (currentCryptoTab === 'balance') renderCryptoBalances();
            }

            if (e.target.id === 'refreshMarketBtn' || e.target.id === 'refreshTradeBtn') {
                CRYPTO_CURRENCIES.forEach(c => {
                    const oldPrice = cryptoPrices[c.symbol];
                    cryptoPrices[c.symbol] *= (1 + (Math.random() * 0.1 - 0.05));
                    
                    // Анимация изменения цены
                    const priceElement = document.querySelector(`[data-symbol="${c.symbol}"] .crypto-price`);
                    if (priceElement) {
                        animatePriceChange(priceElement, cryptoPrices[c.symbol], oldPrice);
                    }
                });
                if (currentCryptoTab === 'market') renderMarketList();
                if (currentCryptoTab === 'trade') {
                    renderSelectedCryptoInfo();
                    renderOrderBook();
                }
                if (currentCryptoTab === 'balance') renderCryptoBalances();
            }

            if (e.target.id === 'closeOrderModalBtn') {
                document.getElementById('orderModal').classList.add('hidden');
            }

            if (e.target.id === 'createTestUser') {
                if (!getUser()?.isConsole) return;
                const newEmail = `test${Math.floor(Math.random()*1000)}@alfar.ru`;
                const crypto = {};
                CRYPTO_CURRENCIES.forEach(c => crypto[c.symbol] = Math.random() * 0.5);
                users[newEmail] = {
                    name: 'Test', password: 'test123',
                    rubBalance: 500, cryptoBalances: crypto,
                    todayClicks: 0, clickPower: 1,
                    autoClicker: false, cryptoMiner: false,
                    cardNumber: generateCardNumber(),
                    cardHolder: 'TEST USER',
                    isAdmin: false, isConsole: false,
                    notifications: [],
                    creditDebt: 0,
                    creditUsed: 0
                };
                saveData();
                renderConsolePanel();
            }

            if (e.target.id === 'resetAllUsers') {
                if (!getUser()?.isConsole) return;
                if (confirm('Сбросить всех?')) {
                    users = createInitialUsers();
                    currentUser = null;
                    userOrders = [];
                    transferHistory = [];
                    loans = [];
                    saveData();
                    updateView();
                }
            }
        });

        document.getElementById('closeModalBtn').addEventListener('click', () => {
            document.getElementById('editModal').classList.add('hidden');
        });

        document.getElementById('saveEditBtn').addEventListener('click', () => {
            const email = window.currentEditEmail;
            if (!email) return;
            const rub = parseFloat(document.getElementById('editRub').value);
            const pass = document.getElementById('editPassword').value.trim();
            const updates = {};
            if (!isNaN(rub)) updates.rubBalance = rub;
            if (pass) updates.password = pass;
            if (updateUser(email, updates)) {
                document.getElementById('editModal').classList.add('hidden');
                renderConsolePanel();
            }
        });

        // Инициализация
        initTheme();
        initCryptoPrices();
        loadData();
        updateView();
    })();
</script>
</body>
</html># 


