<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AuraKart - All-India Flat Sale Store</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --brand-primary: #f97316;
            --brand-primary-dark: #c2410c;
            --brand-accent: #facc15;
            --brand-cta: #ea580c;
            --brand-cta-dark: #9a3412;
            --brand-success: #10b981;
            --old-mode-main: #8b5cf6;
            --old-mode-dark: #5b21b6;
            --bg-gray: #090d16;
            --surface: #111827;
            --surface-2: #1f2937;
            --text-dark: #f8fafc;
            --text-muted: #94a3b8;
            --border-light: rgba(148, 163, 184, 0.16);
            --shadow-sm: 0 4px 14px rgba(0, 0, 0, 0.28);
            --shadow-md: 0 12px 28px rgba(0, 0, 0, 0.42);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        h1, h2, h3, .logo-title {
            font-family: 'Space Grotesk', 'Inter', sans-serif;
        }

        body {
            background-color: var(--bg-gray);
            color: var(--text-dark);
            max-width: 480px;
            margin: 0 auto;
            padding-bottom: 82px;
            min-height: 100vh;
            border-left: 1px solid var(--border-light);
            border-right: 1px solid var(--border-light);
            box-shadow: 0 0 48px rgba(0, 0, 0, 0.65);
        }

        .mode-bar {
            background: #05080f;
            padding: 10px 12px 6px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
        }
        body.old-mode .mode-bar {
            background: #090614;
        }
        .mode-btn {
            padding: 9px 10px;
            border-radius: 999px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            font-weight: 700;
            font-size: 0.74rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            transition: all 0.2s ease;
        }
        .mode-btn.active {
            background: linear-gradient(135deg, #f97316, #ea580c);
            color: #fff;
            border-color: rgba(250, 204, 21, 0.45);
            box-shadow: 0 4px 14px rgba(249, 115, 22, 0.35);
        }
        body.old-mode .mode-btn.active {
            background: linear-gradient(135deg, #8b5cf6, #6d28d9);
            border-color: rgba(196, 181, 253, 0.45);
            box-shadow: 0 4px 14px rgba(139, 92, 246, 0.35);
        }
        .mode-btn.inactive {
            background: var(--surface);
            color: var(--text-muted);
        }
        .soon-pill {
            background: rgba(139, 92, 246, 0.22);
            color: #ddd6fe;
            font-size: 0.6rem;
            padding: 2px 6px;
            border-radius: 999px;
            border: 1px solid rgba(139, 92, 246, 0.45);
        }

        .header {
            background: rgba(17, 24, 39, 0.92);
            backdrop-filter: blur(14px);
            color: #fff;
            padding: 10px 12px 13px;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid var(--border-light);
            border-bottom-left-radius: 20px;
            border-bottom-right-radius: 20px;
            box-shadow: var(--shadow-md);
        }
        .header-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 11px;
        }
        .logo-title {
            font-size: 1.32rem;
            font-weight: 700;
            letter-spacing: -0.4px;
            background: linear-gradient(90deg, #ffffff, #fdba74);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        body.old-mode .logo-title {
            background: linear-gradient(90deg, #ffffff, #c4b5fd);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .logo-sub {
            font-size: 0.66rem;
            color: var(--text-muted);
            margin-top: 2px;
            font-weight: 500;
        }
        .logo-sub span {
            color: var(--brand-primary);
            font-weight: 700;
        }
        body.old-mode .logo-sub span {
            color: var(--old-mode-main);
        }
        .header-right {
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .coin-pill {
            background: rgba(249, 115, 22, 0.14);
            border: 1px solid rgba(249, 115, 22, 0.38);
            padding: 5px 9px;
            border-radius: 999px;
            font-size: 0.7rem;
            font-weight: 700;
            color: #fdba74;
            cursor: pointer;
        }
        body.old-mode .coin-pill {
            background: rgba(139, 92, 246, 0.16);
            border-color: rgba(139, 92, 246, 0.4);
            color: #ddd6fe;
        }
        .login-pill {
            background: linear-gradient(135deg, #f97316, #ea580c);
            color: #fff;
            border: none;
            padding: 6px 11px;
            border-radius: 999px;
            font-size: 0.71rem;
            font-weight: 700;
            cursor: pointer;
        }
        body.old-mode .login-pill {
            background: linear-gradient(135deg, #8b5cf6, #6d28d9);
        }
        .icon-btn {
            background: var(--surface-2);
            border: 1px solid var(--border-light);
            color: #fff;
            font-size: 0.98rem;
            width: 32px;
            height: 32px;
            border-radius: 10px;
            cursor: pointer;
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .badge {
            position: absolute;
            top: -5px;
            right: -5px;
            background: #ef4444;
            color: #fff;
            font-size: 0.58rem;
            font-weight: 800;
            padding: 1px 5px;
            border-radius: 999px;
            border: 1.5px solid var(--surface);
        }

        .search-box {
            display: flex;
            background: var(--surface-2);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 14px;
            padding: 9px 13px;
            align-items: center;
            gap: 8px;
        }
        .search-box input {
            border: none;
            outline: none;
            width: 100%;
            font-size: 0.84rem;
            color: #fff;
            background: transparent;
            font-weight: 500;
        }
        .search-box input::placeholder {
            color: var(--text-muted);
        }

        .delivery-bar {
            background: rgba(249, 115, 22, 0.08);
            margin: 10px 10px 6px;
            padding: 8px 13px;
            border-radius: 12px;
            font-size: 0.74rem;
            color: #fed7aa;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border: 1px solid rgba(249, 115, 22, 0.24);
        }
        body.old-mode .delivery-bar {
            background: rgba(139, 92, 246, 0.1);
            color: #ddd6fe;
            border-color: rgba(139, 92, 246, 0.28);
        }

        .categories {
            display: flex;
            overflow-x: auto;
            background: var(--surface);
            margin: 6px 10px 10px;
            padding: 10px;
            gap: 9px;
            border-radius: 16px;
            border: 1px solid var(--border-light);
            scrollbar-width: none;
        }
        .categories::-webkit-scrollbar {
            display: none;
        }
        .cat-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            min-width: 64px;
            padding: 6px 4px;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.18s ease;
        }
        .cat-item.active {
            background: rgba(249, 115, 22, 0.15);
            border: 1px solid rgba(249, 115, 22, 0.45);
        }
        .cat-icon {
            width: 40px;
            height: 40px;
            border-radius: 12px;
            background: var(--surface-2);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            margin-bottom: 4px;
        }
        .cat-item.active .cat-icon {
            background: var(--brand-primary);
            color: #fff;
        }
        .cat-name {
            font-size: 0.68rem;
            font-weight: 600;
            color: var(--text-dark);
        }

        .filter-bar {
            background: var(--surface);
            margin: 0 10px 10px;
            border-radius: 14px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            border: 1px solid var(--border-light);
            overflow: hidden;
        }
        .filter-bar select, .filter-bar button {
            padding: 10px;
            border: none;
            background: transparent;
            font-size: 0.75rem;
            font-weight: 600;
            color: var(--text-dark);
            border-right: 1px solid var(--border-light);
            cursor: pointer;
            outline: none;
        }
        .filter-bar select option {
            background: var(--surface);
            color: var(--text-dark);
        }
        .filter-bar button:last-child {
            border-right: none;
        }
        .filter-bar button.active-filter {
            background: rgba(249, 115, 22, 0.16);
            color: #fdba74;
        }

        .banner {
            margin: 0 10px 10px;
            background: linear-gradient(135deg, #1c1917 0%, #431407 55%, #7c2d12 100%);
            border-radius: 18px;
            padding: 16px;
            color: #fff;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            border: 1px solid rgba(251, 146, 60, 0.35);
            box-shadow: var(--shadow-md);
        }
        .banner h2 {
            font-size: 1rem;
            color: var(--brand-accent);
        }
        .banner p {
            font-size: 0.73rem;
            margin-top: 4px;
            color: #e2e8f0;
        }

        .deal-strip {
            background: var(--surface);
            margin: 0 10px 10px;
            padding: 10px 13px;
            border-radius: 14px;
            border: 1px solid var(--border-light);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .deal-strip h3 {
            font-size: 0.86rem;
        }
        .timer {
            background: rgba(250, 204, 21, 0.14);
            color: var(--brand-accent);
            border: 1px solid rgba(250, 204, 21, 0.35);
            padding: 4px 9px;
            border-radius: 8px;
            font-size: 0.72rem;
            font-weight: 700;
        }

        .product-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            padding: 0 10px;
        }
        .product-card {
            background: var(--surface);
            padding: 10px;
            border-radius: 16px;
            border: 1px solid var(--border-light);
            position: relative;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            box-shadow: var(--shadow-sm);
            transition: transform 0.18s ease, border-color 0.18s ease;
        }
        .product-card:hover {
            transform: translateY(-2px);
            border-color: rgba(249, 115, 22, 0.45);
        }
        .wish-btn {
            position: absolute;
            top: 10px;
            right: 10px;
            background: rgba(15, 23, 42, 0.75);
            backdrop-filter: blur(6px);
            border: 1px solid rgba(255, 255, 255, 0.15);
            border-radius: 50%;
            width: 30px;
            height: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
        }
        .prod-img {
            width: 100%;
            height: 136px;
            object-fit: cover;
            border-radius: 12px;
            margin-bottom: 8px;
            background: var(--surface-2);
        }
        .prod-title {
            font-size: 0.8rem;
            font-weight: 600;
            color: var(--text-dark);
            margin-bottom: 5px;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
        .rating-row {
            display: flex;
            align-items: center;
            gap: 5px;
            margin-bottom: 5px;
            flex-wrap: wrap;
        }
        .rating-badge {
            background: rgba(16, 185, 129, 0.18);
            color: #34d399;
            border: 1px solid rgba(16, 185, 129, 0.35);
            font-size: 0.66rem;
            font-weight: 700;
            padding: 2px 6px;
            border-radius: 6px;
        }
        .sold-pill {
            font-size: 0.64rem;
            color: var(--text-muted);
            font-weight: 600;
        }
        .assured {
            background: rgba(249, 115, 22, 0.16);
            color: #fdba74;
            border: 1px solid rgba(249, 115, 22, 0.35);
            font-size: 0.65rem;
            font-weight: 700;
            padding: 3px 8px;
            border-radius: 7px;
            display: inline-block;
        }
        .price-row {
            display: flex;
            align-items: baseline;
            gap: 5px;
            flex-wrap: wrap;
        }
        .price {
            font-size: 0.96rem;
            font-weight: 800;
            color: #fff;
        }
        .mrp {
            font-size: 0.7rem;
            color: var(--text-muted);
            text-decoration: line-through;
        }
        .discount {
            font-size: 0.7rem;
            color: #34d399;
            font-weight: 700;
        }
        .offer-tag {
            font-size: 0.66rem;
            color: #fdba74;
            font-weight: 600;
            margin-top: 4px;
        }

        .coming-soon-card {
            margin: 14px 10px;
            padding: 36px 20px;
            background: linear-gradient(145deg, #131126, #1e163b);
            border: 1px solid rgba(139, 92, 246, 0.38);
            border-radius: 20px;
            text-align: center;
            box-shadow: var(--shadow-md);
        }
        .coming-soon-badge {
            display: inline-block;
            background: rgba(139, 92, 246, 0.22);
            color: #ddd6fe;
            border: 1px solid rgba(139, 92, 246, 0.45);
            padding: 5px 14px;
            border-radius: 999px;
            font-size: 0.72rem;
            font-weight: 700;
            margin-bottom: 12px;
        }

        .view-section {
            display: none;
        }
        .view-section.active {
            display: block;
        }
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: var(--bg-gray);
            z-index: 200;
            max-width: 480px;
            margin: 0 auto;
            overflow-y: auto;
            padding-bottom: 84px;
        }
        .modal-header {
            background: var(--surface);
            color: #fff;
            padding: 13px 14px;
            display: flex;
            align-items: center;
            gap: 12px;
            position: sticky;
            top: 0;
            z-index: 10;
            border-bottom: 1px solid var(--border-light);
        }
        .detail-img {
            width: 100%;
            height: 260px;
            object-fit: contain;
            background: var(--surface);
            border-bottom: 1px solid var(--border-light);
        }
        .thumb-strip {
            display: flex;
            gap: 8px;
            padding: 9px 14px;
            overflow-x: auto;
            background: var(--surface);
            border-bottom: 1px solid var(--border-light);
        }
        .thumb-item {
            width: 54px;
            height: 54px;
            object-fit: cover;
            border-radius: 8px;
            border: 2px solid transparent;
            cursor: pointer;
            flex-shrink: 0;
        }
        .thumb-item.active {
            border-color: var(--brand-primary);
        }
        .detail-body {
            padding: 15px;
            background: var(--surface);
            margin: 10px;
            border-radius: 16px;
            border: 1px solid var(--border-light);
        }
        .offer-box {
            background: rgba(16, 185, 129, 0.1);
            border: 1px dashed rgba(16, 185, 129, 0.45);
            padding: 10px 12px;
            border-radius: 12px;
            font-size: 0.78rem;
            margin: 11px 0;
            color: #a7f3d0;
            line-height: 1.45;
        }
        .aura-desc-box {
            background: var(--surface-2);
            border: 1px solid var(--border-light);
            border-radius: 12px;
            padding: 11px;
            margin: 11px 0;
        }
        .aura-desc-text {
            font-size: 0.8rem;
            line-height: 1.5;
            color: #cbd5e1;
            display: -webkit-box;
            -webkit-line-clamp: 3;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
        .aura-desc-text.expanded {
            -webkit-line-clamp: unset;
            display: block;
        }
        .read-more-btn {
            background: none;
            border: none;
            color: #fdba74;
            font-size: 0.75rem;
            font-weight: 700;
            margin-top: 5px;
            cursor: pointer;
        }
        .review-card {
            border-top: 1px solid var(--border-light);
            padding: 10px 0;
        }
        .review-photo {
            width: 70px;
            height: 70px;
            object-fit: cover;
            border-radius: 8px;
            margin-top: 6px;
            border: 1px solid var(--border-light);
        }

        .sticky-buy-bar {
            position: fixed;
            bottom: 0;
            width: 100%;
            max-width: 480px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            background: var(--surface);
            box-shadow: 0 -8px 24px rgba(0, 0, 0, 0.5);
            z-index: 210;
            border-top: 1px solid var(--border-light);
        }
        .btn-cart {
            padding: 15px;
            background: var(--surface-2);
            color: #fff;
            font-weight: 700;
            font-size: 0.82rem;
            border: none;
            cursor: pointer;
        }
        .btn-buy {
            padding: 15px;
            background: linear-gradient(135deg, var(--brand-cta), var(--brand-cta-dark));
            color: #fff;
            font-weight: 700;
            font-size: 0.82rem;
            border: none;
            cursor: pointer;
        }

        .card-box {
            background: var(--surface);
            margin: 10px;
            padding: 14px;
            border-radius: 16px;
            border: 1px solid var(--border-light);
            box-shadow: var(--shadow-sm);
        }
        .cart-item {
            display: flex;
            gap: 12px;
            border-bottom: 1px solid var(--border-light);
            padding-bottom: 11px;
            margin-bottom: 11px;
        }
        .cart-item:last-child {
            border-bottom: none;
            margin-bottom: 0;
            padding-bottom: 0;
        }
        .cart-thumb {
            width: 68px;
            height: 68px;
            object-fit: cover;
            border-radius: 10px;
            background: var(--surface-2);
        }
        .qty-controls {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 7px;
        }
        .qty-btn {
            width: 26px;
            height: 26px;
            border-radius: 8px;
            border: 1px solid var(--border-light);
            background: var(--surface-2);
            font-weight: 700;
            cursor: pointer;
            color: #fff;
        }
        input.form-input, select.form-input, textarea.form-input {
            width: 100%;
            padding: 10px 12px;
            margin: 5px 0 11px;
            border: 1px solid var(--border-light);
            border-radius: 11px;
            font-size: 0.84rem;
            background: var(--surface-2);
            color: #fff;
            outline: none;
        }
        select.form-input option {
            background: var(--surface);
            color: #fff;
        }

        .wallet-card {
            background: linear-gradient(135deg, #271306 0%, #7c2d12 55%, #ea580c 100%);
            color: #fff;
            border-radius: 18px;
            padding: 16px;
            margin: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border: 1px solid rgba(251, 146, 60, 0.35);
            box-shadow: var(--shadow-md);
        }
        .wallet-use-box {
            background: rgba(16, 185, 129, 0.12);
            border: 1px solid rgba(16, 185, 129, 0.35);
            padding: 11px 12px;
            border-radius: 11px;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            color: #a7f3d0;
        }

        .qr-pay-box {
            background: var(--surface-2);
            border: 1.5px solid var(--brand-primary);
            border-radius: 16px;
            padding: 14px;
            text-align: center;
            margin: 10px 0;
        }
        .qr-amount-badge {
            background: var(--brand-primary);
            color: #fff;
            font-size: 1rem;
            font-weight: 800;
            padding: 6px 15px;
            border-radius: 999px;
            display: inline-block;
            margin-bottom: 10px;
        }
        .qr-img-frame {
            background: #fff;
            padding: 10px;
            border-radius: 12px;
            display: inline-block;
            margin-bottom: 8px;
        }
        .qr-img-frame img {
            width: 190px;
            height: 190px;
            display: block;
        }
        .upi-direct-btn {
            display: block;
            width: 100%;
            background: var(--brand-primary);
            color: #fff;
            text-decoration: none;
            padding: 11px;
            border-radius: 10px;
            font-weight: 700;
            font-size: 0.85rem;
            margin: 8px 0 12px;
        }
        .utr-box {
            background: rgba(250, 204, 21, 0.1);
            border: 1px solid rgba(250, 204, 21, 0.35);
            padding: 11px;
            border-radius: 11px;
            text-align: left;
        }
        .order-action-row {
            display: flex;
            gap: 8px;
            margin-top: 9px;
            flex-wrap: wrap;
        }
        .rate-btn {
            background: rgba(250, 204, 21, 0.15);
            border: 1px solid rgba(250, 204, 21, 0.4);
            color: var(--brand-accent);
            padding: 6px 11px;
            border-radius: 8px;
            font-size: 0.74rem;
            font-weight: 700;
            cursor: pointer;
        }
        .refund-btn {
            background: rgba(239, 68, 68, 0.12);
            border: 1px solid rgba(239, 68, 68, 0.4);
            color: #fca5a5;
            padding: 6px 11px;
            border-radius: 8px;
            font-size: 0.74rem;
            font-weight: 700;
            cursor: pointer;
        }
        .star-picker {
            display: flex;
            gap: 8px;
            margin: 8px 0 12px;
        }
        .star-choice {
            flex: 1;
            padding: 8px 4px;
            border: 1px solid var(--border-light);
            border-radius: 9px;
            background: var(--surface-2);
            color: #fff;
            font-weight: 700;
            font-size: 0.8rem;
            cursor: pointer;
        }
        .star-choice.selected {
            background: var(--brand-accent);
            border-color: var(--brand-accent);
            color: #090d16;
        }

        .policy-link-card {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: var(--surface-2);
            border: 1px solid rgba(249, 115, 22, 0.38);
            color: #fdba74;
            padding: 12px 14px;
            border-radius: 12px;
            text-decoration: none;
            font-weight: 700;
            font-size: 0.82rem;
            margin-top: 8px;
        }

        .bottom-nav {
            position: fixed;
            bottom: 0;
            width: 100%;
            max-width: 480px;
            background: rgba(17, 24, 39, 0.95);
            backdrop-filter: blur(12px);
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            border-top: 1px solid var(--border-light);
            padding: 8px 0;
            z-index: 150;
        }
        .nav-btn {
            background: none;
            border: none;
            display: flex;
            flex-direction: column;
            align-items: center;
            font-size: 0.65rem;
            color: var(--text-muted);
            cursor: pointer;
            font-weight: 600;
        }
        .nav-btn.active {
            color: var(--brand-primary);
            font-weight: 700;
        }
        body.old-mode .nav-btn.active {
            color: var(--old-mode-main);
        }
        .nav-btn span.ico {
            font-size: 1.15rem;
            margin-bottom: 2px;
        }

        .toast {
            position: fixed;
            bottom: 82px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--surface-2);
            color: #fff;
            border: 1px solid rgba(255, 255, 255, 0.14);
            padding: 10px 18px;
            border-radius: 999px;
            font-size: 0.78rem;
            font-weight: 600;
            display: none;
            z-index: 300;
            box-shadow: var(--shadow-md);
        }
    </style>
</head>
<body>

    <div class="mode-bar">
        <button class="mode-btn active" id="modeNew" onclick="switchMarket('new')">🛍️ New Market</button>
        <button class="mode-btn inactive" id="modeOld" onclick="switchMarket('old')">♻️ Old Market <span class="soon-pill">SOON</span></button>
    </div>

    <div class="header">
        <div class="header-top">
            <div onclick="switchMarket('new'); switchTab('home');" style="cursor:pointer;">
                <div class="logo-title">AuraKart</div>
                <div class="logo-sub" id="logoSubText">365 Days Flat Sale <span>All-India ✨</span></div>
            </div>
            <div class="header-right">
                <div class="coin-pill" onclick="switchTab('account')">💳 ₹<span id="headerWalletBal">0</span></div>
                <button class="login-pill" id="headerLoginBtn" onclick="openLoginModal()">Login</button>
                <button class="icon-btn" onclick="switchTab('wishlist')">❤️<span class="badge" id="wishCount">0</span></button>
                <button class="icon-btn" onclick="switchTab('cart')">🛒<span class="badge" id="cartCount">0</span></button>
            </div>
        </div>
        <div class="search-box">
            <span>🔍</span>
            <input type="text" id="searchInput" placeholder="Search Gadgets, Kitchen, Fashion Deals..." onkeyup="filterProducts()">
            <span style="cursor:pointer;" onclick="voiceSearch()">🎤</span>
        </div>
    </div>

    <div class="delivery-bar">
        <span id="pincodeText">📍 Deliver to <strong>India - Set Pincode</strong></span>
        <span style="font-weight:700; cursor:pointer; text-decoration:underline;" onclick="openLoginModal()">Change</span>
    </div>

    <!-- HOME TAB -->
    <div id="tab-home" class="view-section active">
        <div id="newMarketWrapper">
            <div class="categories" id="categoryList"></div>
            <div class="filter-bar">
                <select id="sortSelect" onchange="filterProducts()">
                    <option value="default">⇅ Sort: Popularity</option>
                    <option value="low">₹ Price: Low to High</option>
                    <option value="high">₹ Price: High to Low</option>
                </select>
                <button id="filterToggleBtn" onclick="toggleAssuredOnly()">🛡️ Aura Verified Only</button>
            </div>
            <div class="banner">
                <div>
                    <h2>FLAT DISCOUNT STORE</h2>
                    <p>Handpicked Deals • Up to 75% Off | COD & UPI</p>
                </div>
                <button style="background:var(--brand-cta); color:#fff; border:none; padding:8px 12px; border-radius:10px; font-size:0.72rem; font-weight:700; cursor:pointer; white-space:nowrap;" onclick="showToast('🔥 365 Days Flat Sale Active on All Items!')">ALL TIME SALE</button>
            </div>
            <div class="deal-strip">
                <h3>⚡ Deals of the Day</h3>
                <div class="timer" id="dealTimer">04h : 59m : 59s</div>
            </div>
            <div class="product-grid" id="productGrid"></div>
        </div>

        <!-- OLD MARKET COMING SOON SCREEN -->
        <div id="oldMarketComingSoon" style="display:none;">
            <div class="coming-soon-card">
                <div class="coming-soon-badge">🚀 LAUNCHING SOON</div>
                <div style="font-size:3rem; margin-bottom:10px;">♻️</div>
                <h2 style="font-size:1.25rem; color:#fff; margin-bottom:8px;">Aura Old Market (Second-Hand)</h2>
                <p style="font-size:0.82rem; color:#cbd5e1; line-height:1.55; margin-bottom:18px;">
                    We are building a 100% verified peer-to-peer marketplace for pre-owned mobiles, books, cycles & electronics. Stay tuned for our next update!
                </p>
                <button class="btn-buy" style="border-radius:12px; padding:12px 22px;" onclick="switchMarket('new')">
                    🛍️ Explore New Market Deals
                </button>
            </div>
        </div>
    </div>

    <!-- CATEGORIES TAB -->
    <div id="tab-categories" class="view-section">
        <div class="card-box">
            <h3 style="margin-bottom:12px; font-size:0.95rem;">Shop by Category</h3>
            <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;" id="allCatGrid"></div>
        </div>
    </div>

    <!-- WISHLIST TAB -->
    <div id="tab-wishlist" class="view-section">
        <div class="card-box">
            <h3 style="font-size:0.95rem;">❤️ My Wishlist</h3>
            <div id="wishlistItems" style="margin-top:12px;"></div>
        </div>
    </div>

    <!-- CART TAB -->
    <div id="tab-cart" class="view-section">
        <div class="card-box">
            <h3 style="font-size:0.95rem;">🛒 My Cart</h3>
            <div id="cartItems" style="margin-top:12px;"></div>
        </div>
        <div class="card-box" id="priceDetailsBox" style="display:none;">
            <h4 style="color:var(--text-muted); margin-bottom:10px; font-size:0.74rem; letter-spacing:0.5px;">PRICE DETAILS</h4>
            <div style="display:flex; justify-content:space-between; margin-bottom:7px; font-size:0.84rem;">
                <span>Price (<span id="itemTotalCount">0</span> items)</span>
                <span id="totalMrp">₹0</span>
            </div>
            <div style="display:flex; justify-content:space-between; margin-bottom:7px; font-size:0.84rem; color:#34d399;">
                <span>Flat Sale Discount</span>
                <span id="totalDiscount">- ₹0</span>
            </div>
            <div style="display:flex; justify-content:space-between; margin-bottom:8px; font-size:0.84rem;">
                <span>Delivery Charges</span>
                <span id="cartDeliveryText" style="color:#34d399; font-weight:700;">FREE</span>
            </div>
            <hr style="margin:9px 0; border:none; border-top:1px dashed var(--border-light);">
            <div style="display:flex; justify-content:space-between; font-weight:800; font-size:1rem;">
                <span>Total Payable</span>
                <span id="finalPayable">₹0</span>
            </div>
            <button class="btn-buy" style="width:100%; margin-top:13px; border-radius:12px;" onclick="openCheckout()">PROCEED TO ORDER</button>
        </div>
    </div>

    <!-- CUSTOMER ACCOUNT & WALLET TAB -->
    <div id="tab-account" class="view-section">
        <div class="card-box" style="background:linear-gradient(135deg, #1e293b, #0f172a);">
            <div style="display:flex; justify-content:space-between; align-items:center; gap:8px;">
                <div>
                    <h3 id="accUserName" style="font-size:1rem;">👋 Guest Shopper</h3>
                    <p id="accUserPhone" style="font-size:0.76rem; margin-top:4px; color:var(--text-muted);">Login to save address & track orders</p>
                </div>
                <button onclick="openLoginModal()" style="background:var(--brand-primary); color:#fff; border:none; padding:7px 12px; border-radius:9px; font-weight:700; font-size:0.75rem; cursor:pointer; white-space:nowrap;">Edit Profile</button>
            </div>
            <p style="font-size:0.75rem; margin-top:10px; color:var(--brand-accent); font-weight:600;">🪙 AuraCoins: <strong id="accCoins">120</strong> | All-India Store</p>
        </div>

        <div class="wallet-card">
            <div>
                <div style="font-size:0.72rem; color:#fed7aa; font-weight:700; letter-spacing:0.4px;">💳 AURAWALLET (REFUND & CASHBACK)</div>
                <div style="font-size:1.5rem; font-weight:800; margin-top:3px;">₹<span id="accWalletBal">0</span></div>
                <div style="font-size:0.68rem; color:#ffedd5; margin-top:3px;">Use wallet balance to buy any product on AuraKart!</div>
            </div>
            <div style="font-size:2.1rem;">👛</div>
        </div>

        <div class="card-box">
            <h3 style="font-size:0.95rem;">📦 My Orders, Reviews & Return</h3>
            <div id="orderHistoryList" style="margin-top:10px;">
                <p style="font-size:0.82rem; color:var(--text-muted);">No orders placed yet.</p>
            </div>
        </div>

        <div class="card-box">
            <h3 style="font-size:0.92rem; margin-bottom:4px;">🛡️ Legal & Support</h3>
            <p style="font-size:0.75rem; color:var(--text-muted);">Read our privacy policy, marketplace terms, and support details.</p>
            <a href="https://stickmotin.neocities.org/AURAKART/privacy" target="_blank" rel="noopener noreferrer" class="policy-link-card">
                <span>📄 Privacy Policy & Customer Support</span>
                <span>↗</span>
            </a>
        </div>
    </div>

    <!-- USER LOGIN MODAL -->
    <div class="modal" id="loginModal">
        <div class="modal-header">
            <button class="icon-btn" onclick="closeLoginModal()">⬅</button>
            <span style="font-weight:700; font-size:0.92rem;">Login & Save Delivery Details</span>
        </div>
        <div class="card-box">
            <p style="font-size:0.78rem; color:var(--text-muted); margin-bottom:12px;">Enter your details once for fast orders & AuraWallet sync across India!</p>
            <label style="font-size:0.78rem; font-weight:700;">Full Name *</label>
            <input type="text" id="userFullName" class="form-input" placeholder="Enter your full name">
            <label style="font-size:0.78rem; font-weight:700;">10-Digit Mobile Number *</label>
            <input type="tel" id="userMobile" class="form-input" placeholder="e.g. 9876543210">
            <label style="font-size:0.78rem; font-weight:700;">City & Pincode *</label>
            <input type="text" id="userPincode" class="form-input" placeholder="e.g. Kolkata - 700145">
            <label style="font-size:0.78rem; font-weight:700;">Full Delivery Address *</label>
            <input type="text" id="userAddress" class="form-input" placeholder="House No, Street, Landmark, Post Office, State">
            <button class="btn-buy" style="width:100%; border-radius:12px; margin-top:6px;" onclick="saveUserProfile()">SAVE & CONTINUE</button>
        </div>
    </div>

    <!-- PRODUCT DETAIL MODAL -->
    <div class="modal" id="productModal">
        <div class="modal-header">
            <button class="icon-btn" onclick="closeModal()">⬅</button>
            <span style="font-weight:700; font-size:0.92rem;">Product Details</span>
        </div>
        <div id="modalContent"></div>
        <div class="sticky-buy-bar">
            <button class="btn-cart" id="modalAddCartBtn">ADD TO CART</button>
            <button class="btn-buy" id="modalBuyNowBtn">BUY NOW</button>
        </div>
    </div>

    <!-- RATE & PHOTO REVIEW MODAL -->
    <div class="modal" id="rateModal">
        <div class="modal-header">
            <button class="icon-btn" onclick="closeRateModal()">⬅</button>
            <span style="font-weight:700; font-size:0.92rem;">⭐ Rate & Upload Product Photo</span>
        </div>
        <div class="card-box">
            <p style="font-size:0.78rem; color:var(--text-muted); margin-bottom:8px;">
                Reviewing Order: <strong id="rateOrderIdText" style="color:#fff;"></strong>
            </p>
            <div id="rateProductSelectorBox" style="margin-bottom:10px;"></div>

            <label style="font-size:0.78rem; font-weight:700;">Tap to Select Star Rating *</label>
            <div class="star-picker" id="starPicker">
                <button type="button" class="star-choice" onclick="selectStar(1)">1 ★</button>
                <button type="button" class="star-choice" onclick="selectStar(2)">2 ★</button>
                <button type="button" class="star-choice" onclick="selectStar(3)">3 ★</button>
                <button type="button" class="star-choice" onclick="selectStar(4)">4 ★</button>
                <button type="button" class="star-choice selected" onclick="selectStar(5)">5 ★</button>
            </div>

            <label style="font-size:0.78rem; font-weight:700;">Write Your Experience *</label>
            <textarea id="reviewTextInput" rows="3" class="form-input" placeholder="How is the product quality, fitting, or delivery?"></textarea>

            <label style="font-size:0.78rem; font-weight:700;">📸 Upload Product Photo (Optional)</label>
            <input type="file" id="reviewPhotoInput" accept="image/*" class="form-input" style="padding:7px;" onchange="previewReviewPhoto(event)">
            <img id="reviewPhotoPreview" style="display:none; width:90px; height:90px; object-fit:cover; border-radius:8px; margin-bottom:10px; border:1px solid var(--border-light);">

            <button class="btn-buy" style="width:100%; background:linear-gradient(135deg, #059669, #10b981); border-radius:12px; margin-top:4px;" onclick="submitProductReview()">✅ SUBMIT VERIFIED REVIEW</button>
        </div>
    </div>

    <!-- RETURN / REFUND MODAL -->
    <div class="modal" id="refundModal">
        <div class="modal-header">
            <button class="icon-btn" onclick="closeRefundModal()">⬅</button>
            <span style="font-weight:700; font-size:0.92rem;">🔄 Request Return / Refund</span>
        </div>
        <div class="card-box">
            <p style="font-size:0.78rem; color:var(--text-muted); margin-bottom:10px;">
                Order ID: <strong id="refOrderIdText" style="color:#fff;"></strong> • Amount: <strong id="refAmountText" style="color:#34d399;"></strong>
            </p>

            <label style="font-size:0.78rem; font-weight:700;">Where do you want your refund? *</label>
            <select id="refundModeSelect" class="form-input" onchange="toggleRefundUpiField()">
                <option value="AuraWallet">💳 AuraWallet (Recommended for COD & Fast Shopping)</option>
                <option value="UPI">📲 Direct UPI Bank Transfer (For Online Paid Orders)</option>
            </select>

            <div id="refundUpiBox" style="display:none;">
                <label style="font-size:0.78rem; font-weight:700;">Your UPI ID (PhonePe / GPay / Paytm) *</label>
                <input type="text" id="refundUpiInput" class="form-input" placeholder="e.g. yourname@okaxis">
            </div>

            <label style="font-size:0.78rem; font-weight:700;">Reason for Return / Refund *</label>
            <select id="refundReasonSelect" class="form-input">
                <option value="Product damaged / defective">Product damaged / defective</option>
                <option value="Wrong item delivered">Wrong item delivered</option>
                <option value="Quality not as expected">Quality not as expected</option>
                <option value="Order delayed / Cancel order">Order delayed / Cancel order</option>
            </select>

            <button class="btn-buy" id="submitRefundBtn" style="width:100%; background:linear-gradient(135deg, #b91c1c, #ef4444); border-radius:12px; margin-top:6px;" onclick="submitRefundRequest()">SUBMIT REFUND REQUEST</button>
        </div>
    </div>

    <!-- CHECKOUT MODAL -->
    <div class="modal" id="checkoutModal">
        <div class="modal-header">
            <button class="icon-btn" onclick="closeCheckout()">⬅</button>
            <span style="font-weight:700; font-size:0.92rem;">Delivery & Payment</span>
        </div>
        <div class="card-box">
            <label style="font-size:0.78rem; font-weight:700;">Receiver Full Name *</label>
            <input type="text" id="custName" class="form-input" placeholder="Enter full name">
            <label style="font-size:0.78rem; font-weight:700;">10-Digit Mobile Number *</label>
            <input type="tel" id="custPhone" class="form-input" placeholder="10-digit mobile number">
            <label style="font-size:0.78rem; font-weight:700;">Pincode & City *</label>
            <input type="text" id="custPin" class="form-input" placeholder="e.g. 700145 - Kolkata">
            <label style="font-size:0.78rem; font-weight:700;">Full Delivery Address *</label>
            <input type="text" id="custAddress" class="form-input" placeholder="House/Village, Post Office, District, State">

            <div class="wallet-use-box" id="checkoutWalletBox" style="display:none;">
                <div>
                    <div style="font-size:0.8rem; font-weight:800; color:#6ee7b7;">💳 Use AuraWallet (₹<span id="availWalletText">0</span>)</div>
                    <div style="font-size:0.7rem; color:#a7f3d0;" id="walletDeductNote">Save instantly using your wallet balance</div>
                </div>
                <input type="checkbox" id="useWalletCheck" style="width:20px; height:20px; cursor:pointer;" onchange="recalculateCheckout()">
            </div>

            <div style="background:var(--surface-2); border:1px solid var(--border-light); padding:10px 12px; border-radius:11px; display:flex; justify-content:space-between; font-weight:800; font-size:0.95rem; margin-bottom:11px;">
                <span>Net Payable Amount:</span>
                <span style="color:#fdba74;" id="netCheckoutPayable">₹0</span>
            </div>

            <div id="paymentModeContainer">
                <label style="font-size:0.78rem; font-weight:700;">Select Payment Method *</label>
                <select id="payMethod" class="form-input" onchange="togglePaymentModeUI()">
                    <option value="COD">💵 Cash on Delivery (COD)</option>
                    <option value="UPI">📱 UPI QR / GPay / PhonePe (Instant)</option>
                </select>
                <p id="highValuePrepaidNote" style="display:none; font-size:0.72rem; color:#fde68a; margin:-6px 0 10px;">
                    🔒 Orders ₹2,500+ require Prepaid UPI / AuraWallet for fast insured delivery.
                </p>

                <div class="qr-pay-box" id="upiQrContainer" style="display:none;">
                    <div style="font-size:0.74rem; font-weight:700; color:var(--text-muted); margin-bottom:5px;">🔒 AMOUNT-LOCKED UPI PAYMENT</div>
                    <div class="qr-amount-badge" id="qrPayAmountText">Pay Exact: ₹0</div>
                    <br>
                    <div class="qr-img-frame">
                        <img id="dynamicQrImg" src="" alt="Scan UPI QR">
                    </div>
                    <div style="font-size:0.76rem; color:#fff; font-weight:700;">Pay to: samir prasad</div>
                    <div style="font-size:0.72rem; color:var(--text-muted); margin-bottom:6px;">UPI ID: prasadsamir583@okhdfcbank</div>

                    <a id="directUpiAppBtn" href="#" class="upi-direct-btn">📲 Pay Directly via GPay / PhonePe / Paytm</a>

                    <div class="utr-box">
                        <label style="font-size:0.75rem; font-weight:800; color:var(--brand-accent); display:block; margin-bottom:5px;">
                            ⚠️ Payment Proof Required (12-Digit UTR / Ref No.) *
                        </label>
                        <input type="tel" id="utrInput" maxlength="12" class="form-input" style="margin:0; font-weight:700; letter-spacing:1px;" placeholder="Enter 12-digit UPI Ref / UTR Number">
                        <p style="font-size:0.68rem; color:#fde68a; margin-top:5px;">Online orders without valid 12-digit UTR will not be placed.</p>
                    </div>
                </div>
            </div>

            <button class="btn-buy" id="confirmOrderBtn" style="width:100%; border-radius:12px; margin-top:8px;" onclick="confirmOrder()">CONFIRM & PLACE ORDER</button>
        </div>
    </div>

    <!-- Bottom Navigation -->
    <div class="bottom-nav">
        <button class="nav-btn active" id="nav-home" onclick="switchTab('home')"><span class="ico">🏠</span>Home</button>
        <button class="nav-btn" id="nav-categories" onclick="switchTab('categories')"><span class="ico">📂</span>Categories</button>
        <button class="nav-btn" id="nav-wishlist" onclick="switchTab('wishlist')"><span class="ico">❤️</span>Wishlist</button>
        <button class="nav-btn" id="nav-account" onclick="switchTab('account')"><span class="ico">👤</span>Account</button>
        <button class="nav-btn" id="nav-cart" onclick="switchTab('cart')"><span class="ico">🛒</span>Cart</button>
    </div>

    <div class="toast" id="toastMsg">Added!</div>

    <script>
        const DB_URL = "https://aurakart-f1dd4-default-rtdb.asia-southeast1.firebasedatabase.app";

        async function fbPost(path, data) {
            const res = await fetch(`${DB_URL}/${path}.json`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(data)
            });
            if (!res.ok) throw new Error("Server Error: " + res.status);
            return await res.json();
        }

        async function fbPut(path, data) {
            const res = await fetch(`${DB_URL}/${path}.json`, {
                method: 'PUT',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(data)
            });
            if (!res.ok) throw new Error("Server Error: " + res.status);
            return await res.json();
        }

        async function fbGet(path) {
            const res = await fetch(`${DB_URL}/${path}.json`);
            if (!res.ok) return null;
            return await res.json();
        }

        const newCategories = [
            { name: "All", icon: "🔥" }, { name: "Electronics", icon: "🎧" }, { name: "Home", icon: "🏠" },
            { name: "Fashion", icon: "👕" }, { name: "Gadgets", icon: "⌚" }, { name: "Kitchen", icon: "🍳" }
        ];

        let products = [], reviewsMap = {}, soldCountsMap = {};
        let currentMarket = "new", selectedCategory = "All", assuredOnly = false, auraCoins = 120;
        let cartTotalNumeric = 0, netPayableNumeric = 0, activeRefundOrderId = null, activeRateOrderId = null, selectedStarRating = 5, reviewPhotoBase64 = "";
        let cart = [], wishlist = [];
        let orders = JSON.parse(localStorage.getItem('aurakart_orders') || '[]');
        let usedUtrs = JSON.parse(localStorage.getItem('aurakart_utrs') || '[]');
        let userProfile = JSON.parse(localStorage.getItem('aurakart_user') || 'null');
        let walletBalance = Number(localStorage.getItem('aurakart_wallet') || '0');

        async function loadAllCloudData() {
            try {
                const prodData = await fbGet('products');
                const cloudList = [];
                if (prodData) {
                    Object.keys(prodData).forEach(k => {
                        const item = prodData[k];
                        if ((item.market || 'new') === 'new') {
                            cloudList.unshift({ id: k, market: 'new', ...item });
                        }
                    });
                }
                products = cloudList;
                filterProducts();

                const revData = await fbGet('reviews');
                const rMap = {};
                if (revData) {
                    Object.keys(revData).forEach(pid => {
                        const rObj = revData[pid];
                        rMap[pid] = Object.keys(rObj).map(rk => rObj[rk]).reverse();
                    });
                }
                reviewsMap = rMap;

                const ordData = await fbGet('orders');
                const counts = {};
                if (ordData) {
                    Object.keys(ordData).forEach(ok => {
                        const o = ordData[ok];
                        if (Array.isArray(o.productIds)) {
                            o.productIds.forEach(pid => { counts[pid] = (counts[pid] || 0) + 1; });
                        }
                    });
                }
                soldCountsMap = counts;
                filterProducts();

                if (userProfile && userProfile.phone) {
                    const wVal = await fbGet('wallets/' + userProfile.phone);
                    if (wVal !== null && !isNaN(wVal)) setWalletBalance(Number(wVal));
                }
            } catch (e) {
                console.log("Syncing...", e);
            }
        }

        function setWalletBalance(bal) {
            walletBalance = bal;
            localStorage.setItem('aurakart_wallet', String(walletBalance));
            updateWalletUI();
        }

        function updateWalletUI() {
            document.getElementById('headerWalletBal').innerText = walletBalance;
            document.getElementById('accWalletBal').innerText = walletBalance;
        }

        function getProductImages(p) {
            let imgs = [];
            if (Array.isArray(p.images) && p.images.length > 0) imgs = p.images;
            else if (p.img) imgs = String(p.img).split(',').map(s => s.trim()).filter(Boolean);
            return imgs.length > 0 ? imgs : ['https://via.placeholder.com/400?text=AuraKart'];
        }

        function getProductRatingStats(prodId) {
            const list = reviewsMap[prodId] || [];
            if (list.length === 0) return { avg: "New ★", count: 0 };
            const sum = list.reduce((s, r) => s + Number(r.stars || 5), 0);
            return { avg: (sum / list.length).toFixed(1) + " ★", count: list.length };
        }

        function initApp() {
            updateWalletUI();
            applyUserProfileUI();
            renderCategories();
            renderOrders();
            startTimer();
            loadAllCloudData();
        }

        function openLoginModal() {
            if (userProfile) {
                document.getElementById('userFullName').value = userProfile.name || "";
                document.getElementById('userMobile').value = userProfile.phone || "";
                document.getElementById('userPincode').value = userProfile.pincode || "";
                document.getElementById('userAddress').value = userProfile.address || "";
            }
            document.getElementById('loginModal').style.display = 'block';
        }
        function closeLoginModal() { document.getElementById('loginModal').style.display = 'none'; }

        async function saveUserProfile() {
            const name = document.getElementById('userFullName').value.trim();
            const phone = document.getElementById('userMobile').value.trim();
            const pincode = document.getElementById('userPincode').value.trim();
            const address = document.getElementById('userAddress').value.trim();
            if (!name || phone.length < 10 || !pincode || !address) return alert("Please fill all details properly!");

            userProfile = { name, phone, pincode, address };
            localStorage.setItem('aurakart_user', JSON.stringify(userProfile));
            applyUserProfileUI();
            closeLoginModal();
            showToast("✅ Logged in as " + name);
            const wVal = await fbGet('wallets/' + phone);
            if (wVal !== null && !isNaN(wVal)) setWalletBalance(Number(wVal));
        }

        function applyUserProfileUI() {
            if (!userProfile) return;
            const firstName = userProfile.name.split(" ")[0];
            document.getElementById('headerLoginBtn').innerText = "👤 " + firstName;
            document.getElementById('pincodeText').innerHTML = `📍 Deliver to <strong>${firstName} - ${userProfile.pincode}</strong>`;
            document.getElementById('accUserName').innerText = "👋 " + userProfile.name;
            document.getElementById('accUserPhone').innerText = `📞 ${userProfile.phone} • 📍 ${userProfile.pincode}`;
        }

        function switchMarket(market) {
            currentMarket = market;
            switchTab('home');
            if (market === 'old') {
                document.body.classList.add('old-mode');
                document.getElementById('modeOld').className = 'mode-btn active';
                document.getElementById('modeNew').className = 'mode-btn inactive';
                document.getElementById('logoSubText').innerHTML = `Old Market <span>Coming Soon ♻️</span>`;
                document.getElementById('newMarketWrapper').style.display = 'none';
                document.getElementById('oldMarketComingSoon').style.display = 'block';
            } else {
                document.body.classList.remove('old-mode');
                document.getElementById('modeNew').className = 'mode-btn active';
                document.getElementById('modeOld').className = 'mode-btn inactive';
                document.getElementById('logoSubText').innerHTML = `365 Days Flat Sale <span>All-India ✨</span>`;
                document.getElementById('newMarketWrapper').style.display = 'block';
                document.getElementById('oldMarketComingSoon').style.display = 'none';
                renderCategories();
                filterProducts();
            }
        }

        function renderCategories() {
            const list = document.getElementById('categoryList'), allGrid = document.getElementById('allCatGrid');
            list.innerHTML = ""; allGrid.innerHTML = "";
            newCategories.forEach(c => {
                list.innerHTML += `<div class="cat-item ${selectedCategory === c.name ? 'active' : ''}" onclick="selectCategory('${c.name}')"><div class="cat-icon">${c.icon}</div><div class="cat-name">${c.name}</div></div>`;
                allGrid.innerHTML += `<div style="background:var(--surface-2); padding:15px; border-radius:14px; text-align:center; cursor:pointer; border:1px solid var(--border-light);" onclick="selectCategory('${c.name}'); switchMarket('new');"><div style="font-size:2rem; margin-bottom:5px;">${c.icon}</div><div style="font-weight:700; font-size:0.85rem;">${c.name}</div></div>`;
            });
        }

        function selectCategory(cat) { selectedCategory = cat; renderCategories(); filterProducts(); }
        function toggleAssuredOnly() {
            assuredOnly = !assuredOnly;
            const btn = document.getElementById('filterToggleBtn');
            btn.classList.toggle('active-filter', assuredOnly);
            filterProducts();
        }

        function filterProducts() {
            const query = document.getElementById('searchInput').value.toLowerCase();
            const sortVal = document.getElementById('sortSelect').value;
            let filtered = products.filter(p => (selectedCategory === "All" || p.cat === selectedCategory) && (p.name.toLowerCase().includes(query) || p.cat.toLowerCase().includes(query)) && (!assuredOnly || p.assured));
            if (sortVal === 'low') filtered.sort((a, b) => Number(a.price) - Number(b.price));
            if (sortVal === 'high') filtered.sort((a, b) => Number(b.price) - Number(a.price));
            renderProducts(filtered);
        }

        function renderProducts(list) {
            const grid = document.getElementById('productGrid');
            grid.innerHTML = "";
            if (list.length === 0) {
                grid.innerHTML = `<div style="grid-column: span 2; text-align:center; padding:40px 15px; background:var(--surface); border-radius:16px; border:1px solid var(--border-light); color:var(--text-muted); font-size:0.85rem;">No products found yet. Check back soon!</div>`;
                return;
            }
            list.forEach(p => {
                const imgs = getProductImages(p);
                const rStat = getProductRatingStats(p.id);
                const soldCount = soldCountsMap[p.id] || 0;
                const price = Number(p.price || 0);
                const mrp = Number(p.mrp || price);
                const delFee = Number(p.deliveryFee || 0);
                const disc = mrp > price ? Math.round(((mrp - price) / mrp) * 100) : 0;
                const isWished = wishlist.includes(p.id);

                grid.innerHTML += `
                    <div class="product-card" onclick="openProduct('${p.id}')">
                        <button class="wish-btn" onclick="toggleWish(event, '${p.id}')">${isWished ? '❤️' : '🤍'}</button>
                        <img src="${imgs[0]}" class="prod-img" alt="${p.name}">
                        <div>
                            <div class="prod-title">${p.name}</div>
                            <div class="rating-row">
                                <span class="rating-badge">${rStat.avg}</span>
                                <span class="sold-pill">(${rStat.count}) • ${soldCount} Sold</span>
                            </div>
                            <div class="price-row">
                                <span class="price">₹${price}</span>
                                ${mrp > price ? `<span class="mrp">₹${mrp}</span>` : ''}
                                ${disc > 0 ? `<span class="discount">${disc}% off</span>` : ''}
                            </div>
                            <div class="offer-tag">${delFee === 0 ? 'Free Delivery' : `+₹${delFee} Delivery`} • ${price >= 2500 ? 'Prepaid UPI' : 'COD & UPI'}</div>
                        </div>
                    </div>`;
            });
        }

        function switchDetailGalleryImg(thumbEl, imgUrl) {
            document.getElementById('mainDetailImg').src = imgUrl;
            document.querySelectorAll('.thumb-item').forEach(el => el.classList.remove('active'));
            thumbEl.classList.add('active');
        }

        function toggleDescExpand() {
            const box = document.getElementById('auraDescText');
            const btn = document.getElementById('auraReadMoreBtn');
            if (box.classList.contains('expanded')) {
                box.classList.remove('expanded');
                btn.innerText = "Read more...";
            } else {
                box.classList.add('expanded');
                btn.innerText = "Show less";
            }
        }

        function openProduct(id) {
            const p = products.find(item => String(item.id) === String(id));
            if (!p) return;
            const imgs = getProductImages(p);
            const rStat = getProductRatingStats(p.id);
            const soldCount = soldCountsMap[p.id] || 0;
            const revList = reviewsMap[p.id] || [];
            const price = Number(p.price || 0);
            const mrp = Number(p.mrp || price);
            const delFee = Number(p.deliveryFee || 0);
            const disc = mrp > price ? Math.round(((mrp - price) / mrp) * 100) : 0;

            let thumbsHtml = "";
            if (imgs.length > 1) {
                thumbsHtml = `<div class="thumb-strip">` + imgs.map((url, idx) =>
                    `<img src="${url}" class="thumb-item ${idx === 0 ? 'active' : ''}" onclick="switchDetailGalleryImg(this, '${url}')">`
                ).join('') + `</div>`;
            }

            let reviewsHtml = "";
            if (revList.length === 0) {
                reviewsHtml = `<p style="font-size:0.78rem; color:var(--text-muted); margin-top:6px;">No reviews yet. Order this product to be the first verified reviewer!</p>`;
            } else {
                reviewsHtml = revList.map(r => `
                    <div class="review-card">
                        <div style="display:flex; align-items:center; gap:6px;">
                            <span class="rating-badge">${r.stars} ★</span>
                            <strong style="font-size:0.8rem;">${r.user || 'Verified Buyer'}</strong>
                            <span style="font-size:0.68rem; color:#34d399; font-weight:700;">✔ Verified Buyer</span>
                        </div>
                        <p style="font-size:0.8rem; color:#e2e8f0; margin-top:5px;">${r.comment}</p>
                        ${r.photo ? `<img src="${r.photo}" class="review-photo">` : ''}
                        <div style="font-size:0.68rem; color:var(--text-muted); margin-top:4px;">${r.date || ''}</div>
                    </div>
                `).join('');
            }

            document.getElementById('modalContent').innerHTML = `
                <img id="mainDetailImg" src="${imgs[0]}" class="detail-img">
                ${thumbsHtml}
                <div class="detail-body">
                    ${p.assured ? `<span class="assured" style="font-size:0.74rem;">🛡️ Aura Verified</span>` : ''}
                    <h3 style="margin:7px 0; font-size:1.06rem;">${p.name}</h3>
                    <div class="rating-row">
                        <span class="rating-badge">${rStat.avg}</span>
                        <span style="font-size:0.78rem; color:var(--text-muted);">${rStat.count} Ratings & Reviews • <strong>🔥 ${soldCount} Sold</strong></span>
                    </div>
                    <div class="price-row" style="margin:10px 0;">
                        ${disc > 0 ? `<span class="discount" style="font-size:1.08rem;">↓ ${disc}%</span>` : ''}
                        ${mrp > price ? `<span class="mrp" style="font-size:0.94rem;">₹${mrp}</span>` : ''}
                        <span class="price" style="font-size:1.35rem;">₹${price}</span>
                    </div>
                    <div class="offer-box">
                        <strong>🏷️ AuraKart Assurance:</strong><br>
                        • Delivery Charge: <strong>${delFee === 0 ? 'FREE All-India Delivery' : '₹' + delFee}</strong><br>
                        • ${price >= 2500 ? 'Prepaid UPI & AuraWallet Accepted' : 'Cash on Delivery, UPI & AuraWallet Accepted'}
                    </div>

                    <div class="aura-desc-box">
                        <div style="font-size:0.78rem; font-weight:700; color:#e2e8f0; margin-bottom:4px;">Product Description</div>
                        <div id="auraDescText" class="aura-desc-text">${p.desc || 'Handpicked quality product at all-time flat discount.'}</div>
                        <button id="auraReadMoreBtn" class="read-more-btn" onclick="toggleDescExpand()">Read more...</button>
                    </div>

                    <div style="margin-top:14px;">
                        <h4 style="font-size:0.9rem; margin-bottom:4px;">⭐ Ratings & Customer Photos (${rStat.count})</h4>
                        ${reviewsHtml}
                    </div>
                </div>`;

            document.getElementById('modalAddCartBtn').onclick = () => { addToCart(p.id); closeModal(); };
            document.getElementById('modalBuyNowBtn').onclick = () => { addToCart(p.id); closeModal(); switchTab('cart'); };
            document.getElementById('productModal').style.display = 'block';
        }
        function closeModal() { document.getElementById('productModal').style.display = 'none'; }

        function toggleWish(e, id) {
            e.stopPropagation();
            if (wishlist.includes(id)) { wishlist = wishlist.filter(w => w !== id); showToast("Removed from Wishlist"); }
            else { wishlist.push(id); showToast("Added to Wishlist ❤️"); }
            document.getElementById('wishCount').innerText = wishlist.length;
            filterProducts(); renderWishlist();
        }

        function renderWishlist() {
            const box = document.getElementById('wishlistItems');
            if (wishlist.length === 0) { box.innerHTML = `<p style="font-size:0.84rem; color:var(--text-muted);">Your wishlist is empty.</p>`; return; }
            box.innerHTML = "";
            wishlist.forEach(id => {
                const p = products.find(item => String(item.id) === String(id));
                if (!p) return;
                const imgs = getProductImages(p);
                box.innerHTML += `<div class="cart-item"><img src="${imgs[0]}" class="cart-thumb"><div style="flex:1;"><div style="font-size:0.85rem; font-weight:700;">${p.name}</div><div style="font-weight:800; margin:4px 0;">₹${p.price}</div><button class="btn-buy" style="padding:6px 12px; font-size:0.74rem; border-radius:8px;" onclick="addToCart('${p.id}')">Move to Cart</button></div></div>`;
            });
        }

        function addToCart(id) {
            const existing = cart.find(c => String(c.id) === String(id));
            if (existing) existing.qty += 1; else cart.push({ id: id, qty: 1 });
            updateCartUI(); showToast("Added to Cart 🛒");
        }

        function changeQty(id, delta) {
            const item = cart.find(c => String(c.id) === String(id));
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) cart = cart.filter(c => String(c.id) !== String(id));
            updateCartUI();
        }

        function updateCartUI() {
            const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
            document.getElementById('cartCount').innerText = totalItems;
            const box = document.getElementById('cartItems'), priceBox = document.getElementById('priceDetailsBox');
            if (cart.length === 0) {
                box.innerHTML = `<p style="font-size:0.84rem; color:var(--text-muted);">Your cart is empty! Start shopping.</p>`;
                priceBox.style.display = 'none';
                cartTotalNumeric = 0;
                return;
            }
            box.innerHTML = "";
            let mrpSum = 0, priceSum = 0, deliverySum = 0;
            cart.forEach(c => {
                const p = products.find(item => String(item.id) === String(c.id));
                if (!p) return;
                const imgs = getProductImages(p);
                const price = Number(p.price || 0);
                const mrp = Number(p.mrp || price);
                const delFee = Number(p.deliveryFee || 0);
                mrpSum += mrp * c.qty;
                priceSum += price * c.qty;
                deliverySum += delFee;
                box.innerHTML += `<div class="cart-item"><img src="${imgs[0]}" class="cart-thumb"><div style="flex:1;"><div style="font-size:0.84rem; font-weight:600;">${p.name}</div><div style="font-weight:800; margin-top:4px;">₹${price * c.qty} ${mrp > price ? `<span class="mrp">₹${mrp * c.qty}</span>` : ''}</div><div style="font-size:0.7rem; color:var(--text-muted);">${delFee === 0 ? 'Free Delivery' : 'Delivery: ₹' + delFee}</div><div class="qty-controls"><button class="qty-btn" onclick="changeQty('${p.id}', -1)">-</button><span style="font-weight:700; font-size:0.84rem;">${c.qty}</span><button class="qty-btn" onclick="changeQty('${p.id}', 1)">+</button></div></div></div>`;
            });
            priceBox.style.display = 'block';
            cartTotalNumeric = Math.max(1, priceSum + deliverySum);
            document.getElementById('itemTotalCount').innerText = totalItems;
            document.getElementById('totalMrp').innerText = `₹${mrpSum}`;
            document.getElementById('totalDiscount').innerText = `- ₹${Math.max(0, mrpSum - priceSum)}`;
            document.getElementById('cartDeliveryText').innerText = deliverySum === 0 ? "FREE" : `₹${deliverySum}`;
            document.getElementById('finalPayable').innerText = `₹${cartTotalNumeric}`;
        }

        function openCheckout() {
            if (cart.length === 0 || cartTotalNumeric <= 0) return alert("Your cart is empty!");
            if (userProfile) {
                document.getElementById('custName').value = userProfile.name || "";
                document.getElementById('custPhone').value = userProfile.phone || "";
                document.getElementById('custPin').value = userProfile.pincode || "";
                document.getElementById('custAddress').value = userProfile.address || "";
            }
            document.getElementById('utrInput').value = "";
            document.getElementById('useWalletCheck').checked = false;

            const paySelect = document.getElementById('payMethod');
            const prepaidNote = document.getElementById('highValuePrepaidNote');
            if (cartTotalNumeric >= 2500) {
                paySelect.innerHTML = `<option value="UPI">📱 UPI QR / GPay / PhonePe (Required for ₹2,500+)</option>`;
                prepaidNote.style.display = 'block';
            } else {
                paySelect.innerHTML = `<option value="COD">💵 Cash on Delivery (COD)</option><option value="UPI">📱 UPI QR / GPay / PhonePe (Instant)</option>`;
                prepaidNote.style.display = 'none';
            }

            if (walletBalance > 0) {
                document.getElementById('checkoutWalletBox').style.display = 'flex';
                document.getElementById('availWalletText').innerText = walletBalance;
            } else {
                document.getElementById('checkoutWalletBox').style.display = 'none';
            }

            recalculateCheckout();
            document.getElementById('checkoutModal').style.display = 'block';
        }
        function closeCheckout() { document.getElementById('checkoutModal').style.display = 'none'; }

        function recalculateCheckout() {
            const useWallet = document.getElementById('useWalletCheck').checked;
            const walletUsed = useWallet ? Math.min(walletBalance, cartTotalNumeric) : 0;
            netPayableNumeric = Math.max(0, cartTotalNumeric - walletUsed);

            document.getElementById('netCheckoutPayable').innerText = `₹${netPayableNumeric}`;
            if (useWallet) {
                document.getElementById('walletDeductNote').innerText = `₹${walletUsed} will be deducted from AuraWallet`;
            } else {
                document.getElementById('walletDeductNote').innerText = `Save instantly using your wallet balance`;
            }

            if (netPayableNumeric === 0) {
                document.getElementById('paymentModeContainer').style.display = 'none';
            } else {
                document.getElementById('paymentModeContainer').style.display = 'block';
                const upiId = "prasadsamir583@okhdfcbank";
                const payeeName = "samir prasad";
                const upiUri = `upi://pay?pa=${upiId}&pn=${encodeURIComponent(payeeName)}&am=${netPayableNumeric}&cu=INR&tn=${encodeURIComponent('AuraKart Order')}`;
                const qrApiUrl = `https://api.qrserver.com/v1/create-qr-code/?size=240x240&data=${encodeURIComponent(upiUri)}`;

                document.getElementById('qrPayAmountText').innerText = `Pay Exact: ₹${netPayableNumeric}`;
                document.getElementById('dynamicQrImg').src = qrApiUrl;
                document.getElementById('directUpiAppBtn').href = upiUri;
                document.getElementById('directUpiAppBtn').innerText = `📲 Pay ₹${netPayableNumeric} via GPay / PhonePe / Paytm`;
                togglePaymentModeUI();
            }
        }

        function togglePaymentModeUI() {
            const mode = document.getElementById('payMethod').value;
            document.getElementById('upiQrContainer').style.display = (mode === 'UPI') ? 'block' : 'none';
        }

        async function confirmOrder() {
            const name = document.getElementById('custName').value.trim();
            const phone = document.getElementById('custPhone').value.trim();
            const pin = document.getElementById('custPin').value.trim();
            const addr = document.getElementById('custAddress').value.trim();
            const useWallet = document.getElementById('useWalletCheck').checked;
            const walletUsed = useWallet ? Math.min(walletBalance, cartTotalNumeric) : 0;
            const payMode = document.getElementById('payMethod').value;
            const utr = document.getElementById('utrInput').value.trim();

            if (!name || phone.length < 10 || !pin || !addr) {
                return alert("Please fill all delivery details!");
            }

            let paymentLabel = "";
            let orderStatus = "Order Confirmed ✔";

            if (netPayableNumeric === 0) {
                paymentLabel = `Paid via AuraWallet (₹${walletUsed})`;
            } else if (payMode === 'UPI') {
                if (!/^\d{12}$/.test(utr)) {
                    return alert("⚠️ Payment Not Verified! Please pay ₹" + netPayableNumeric + " on the QR code and enter the exact 12-digit UPI Ref / UTR number.");
                }
                if (usedUtrs.includes(utr)) {
                    return alert("❌ This UTR / Transaction ID has already been used! Please enter a new valid payment UTR.");
                }
                usedUtrs.push(utr);
                localStorage.setItem('aurakart_utrs', JSON.stringify(usedUtrs));
                paymentLabel = walletUsed > 0 ? `Wallet ₹${walletUsed} + UPI (UTR: ${utr})` : `UPI Paid (UTR: ${utr})`;
                orderStatus = "Payment Verifying ⏳";
            } else {
                paymentLabel = walletUsed > 0 ? `Wallet ₹${walletUsed} + COD ₹${netPayableNumeric}` : `Cash on Delivery (COD)`;
            }

            const btn = document.getElementById('confirmOrderBtn');
            btn.disabled = true;
            btn.innerText = "⏳ SENDING ORDER...";

            try {
                if (walletUsed > 0) {
                    const updatedBal = walletBalance - walletUsed;
                    setWalletBalance(updatedBal);
                    await fbPut('wallets/' + phone, updatedBal);
                }

                userProfile = { name, phone, pincode: pin, address: addr };
                localStorage.setItem('aurakart_user', JSON.stringify(userProfile));
                applyUserProfileUI();

                const orderId = "OD" + Math.floor(100000 + Math.random() * 900000);
                const orderedItemsList = [];
                const itemSummaryParts = [];

                cart.forEach(c => {
                    const p = products.find(item => String(item.id) === String(c.id));
                    if (p) {
                        orderedItemsList.push({
                            id: String(p.id || ""),
                            name: String(p.name || "Product"),
                            qty: Number(c.qty || 1)
                        });
                        itemSummaryParts.push(`${p.name} (x${c.qty})`);
                    }
                });

                const newOrder = {
                    id: String(orderId),
                    customer: String(name),
                    phone: String(phone),
                    pincode: String(pin),
                    address: String(addr),
                    payment: String(paymentLabel),
                    utr: payMode === 'UPI' ? String(utr) : "",
                    amount: "₹" + Number(cartTotalNumeric || 0),
                    numericAmount: Number(cartTotalNumeric || 0),
                    items: itemSummaryParts.join(", ") || "AuraKart Product",
                    orderedItems: orderedItemsList,
                    productIds: orderedItemsList.map(i => String(i.id)),
                    status: String(orderStatus),
                    isCompleted: false,
                    rated: false,
                    date: new Date().toLocaleDateString()
                };

                await fbPost('orders', newOrder);

                orders.unshift(newOrder);
                localStorage.setItem('aurakart_orders', JSON.stringify(orders));

                auraCoins += 10;
                document.getElementById('accCoins').innerText = auraCoins;

                cart = [];
                updateCartUI();
                closeCheckout();
                renderOrders();
                switchTab('account');
                alert("✅ Order Placed Successfully! ID: " + orderId);
            } catch (err) {
                alert("❌ Order Error (Check Internet): " + err.message);
            } finally {
                btn.disabled = false;
                btn.innerText = "CONFIRM & PLACE ORDER";
            }
        }

        function openRateModal(orderId) {
            const ord = orders.find(o => o.id === orderId);
            if (!ord) return;
            activeRateOrderId = orderId;
            selectedStarRating = 5;
            reviewPhotoBase64 = "";
            document.getElementById('rateOrderIdText').innerText = ord.id;
            document.getElementById('reviewTextInput').value = "";
            document.getElementById('reviewPhotoInput').value = "";
            document.getElementById('reviewPhotoPreview').style.display = 'none';
            selectStar(5);

            const selBox = document.getElementById('rateProductSelectorBox');
            const items = ord.orderedItems || [];
            if (items.length > 0) {
                selBox.innerHTML = `<label style="font-size:0.78rem; font-weight:700;">Select Ordered Product *</label>
                    <select id="rateTargetProdSelect" class="form-input">` +
                    items.map(it => `<option value="${it.id}">${it.name}</option>`).join('') +
                    `</select>`;
            } else {
                selBox.innerHTML = `<p style="font-size:0.78rem; color:var(--text-muted);">Product: <strong>${ord.items}</strong></p>`;
            }

            document.getElementById('rateModal').style.display = 'block';
        }
        function closeRateModal() { document.getElementById('rateModal').style.display = 'none'; }

        function selectStar(num) {
            selectedStarRating = num;
            document.querySelectorAll('.star-choice').forEach((btn, idx) => {
                btn.classList.toggle('selected', idx + 1 === num);
            });
        }

        function previewReviewPhoto(e) {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(ev) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement('canvas');
                    const maxW = 360;
                    const scale = Math.min(1, maxW / img.width);
                    canvas.width = img.width * scale;
                    canvas.height = img.height * scale;
                    canvas.getContext('2d').drawImage(img, 0, 0, canvas.width, canvas.height);
                    reviewPhotoBase64 = canvas.toDataURL('image/jpeg', 0.72);
                    const prev = document.getElementById('reviewPhotoPreview');
                    prev.src = reviewPhotoBase64;
                    prev.style.display = 'block';
                };
                img.src = ev.target.result;
            };
            reader.readAsDataURL(file);
        }

        async function submitProductReview() {
            const ord = orders.find(o => o.id === activeRateOrderId);
            if (!ord) return;
            const comment = document.getElementById('reviewTextInput').value.trim();
            if (!comment) return alert("Please write a short review!");

            const selEl = document.getElementById('rateTargetProdSelect');
            const targetProdId = selEl ? selEl.value : (products[0] ? String(products[0].id) : "general");

            await fbPost('reviews/' + targetProdId, {
                orderId: ord.id,
                user: ord.customer,
                stars: selectedStarRating,
                comment: comment,
                photo: reviewPhotoBase64 || "",
                date: new Date().toLocaleDateString()
            });

            ord.rated = true;
            localStorage.setItem('aurakart_orders', JSON.stringify(orders));
            closeRateModal();
            renderOrders();
            loadAllCloudData();
            showToast("⭐ Thank you! Your review & photo are now live!");
        }

        function openRefundModal(orderId) {
            const ord = orders.find(o => o.id === orderId);
            if (!ord) return;
            activeRefundOrderId = orderId;
            document.getElementById('refOrderIdText').innerText = ord.id;
            document.getElementById('refAmountText').innerText = ord.amount;
            document.getElementById('refundUpiInput').value = "";
            document.getElementById('refundModeSelect').value = "AuraWallet";
            toggleRefundUpiField();
            document.getElementById('refundModal').style.display = 'block';
        }
        function closeRefundModal() { document.getElementById('refundModal').style.display = 'none'; }

        function toggleRefundUpiField() {
            const mode = document.getElementById('refundModeSelect').value;
            document.getElementById('refundUpiBox').style.display = (mode === 'UPI') ? 'block' : 'none';
        }

        async function submitRefundRequest() {
            const ord = orders.find(o => o.id === activeRefundOrderId);
            if (!ord) return;
            const mode = document.getElementById('refundModeSelect').value;
            const upi = document.getElementById('refundUpiInput').value.trim();
            const reason = document.getElementById('refundReasonSelect').value;

            if (mode === 'UPI' && (!upi || !upi.includes('@'))) {
                return alert("Please enter a valid UPI ID (e.g. name@okaxis)!");
            }

            const btn = document.getElementById('submitRefundBtn');
            btn.disabled = true;
            btn.innerText = "⏳ SENDING REQUEST...";

            try {
                await fbPost('refunds', {
                    orderId: String(ord.id),
                    customer: String(ord.customer),
                    phone: String(ord.phone),
                    amount: String(ord.amount),
                    numericAmount: Number(ord.numericAmount || String(ord.amount).replace(/\D/g, '')) || 0,
                    refundMode: String(mode),
                    upiId: mode === 'UPI' ? String(upi) : 'AuraWallet',
                    reason: String(reason),
                    status: "Pending",
                    date: new Date().toLocaleDateString()
                });

                ord.status = "Refund Requested 🟠";
                localStorage.setItem('aurakart_orders', JSON.stringify(orders));

                closeRefundModal();
                renderOrders();
                alert("✅ Refund Request Sent!");
            } catch (err) {
                alert("❌ Refund Error (Check Internet): " + err.message);
            } finally {
                btn.disabled = false;
                btn.innerText = "SUBMIT REFUND REQUEST";
            }
        }

        function renderOrders() {
            const list = document.getElementById('orderHistoryList');
            if (orders.length === 0) return;
            list.innerHTML = "";
            orders.forEach(o => {
                const canRefund = !o.status.includes("Refund");
                const rateBtnHtml = o.rated
                    ? `<span style="font-size:0.74rem; color:#34d399; font-weight:700; padding:5px 0;">⭐ Reviewed ✔</span>`
                    : `<button class="rate-btn" onclick="openRateModal('${o.id}')">⭐ Rate & Review</button>`;
                list.innerHTML += `
                    <div style="border:1px solid var(--border-light); background:var(--surface-2); padding:11px; border-radius:12px; margin-bottom:9px;">
                        <div style="display:flex; justify-content:space-between; font-size:0.74rem; color:var(--text-muted);">
                            <span>ID: ${o.id}</span><span>${o.date}</span>
                        </div>
                        <div style="font-weight:700; margin:4px 0; color:${o.status.includes('Refund') ? '#fb923c' : '#34d399'};">${o.status}</div>
                        <div style="font-size:0.8rem; color:#e2e8f0;">${o.items}</div>
                        <div style="font-size:0.77rem; color:var(--text-muted); margin-top:4px;">Deliver to: <strong style="color:#fff;">${o.customer}</strong> (${o.pincode} - ${o.address})</div>
                        <div style="font-size:0.82rem; margin-top:5px;">Total: <strong>${o.amount}</strong> • ${o.payment}</div>
                        <div class="order-action-row">
                            ${rateBtnHtml}
                            ${canRefund ? `<button class="refund-btn" onclick="openRefundModal('${o.id}')">🔄 Return / Refund</button>` : ''}
                        </div>
                    </div>`;
            });
        }

        function voiceSearch() {
            const sample = prompt("🎤 Speak or type product to search:");
            if (sample !== null) {
                switchMarket('new');
                document.getElementById('searchInput').value = sample;
                filterProducts();
            }
        }

        function switchTab(tab) {
            document.querySelectorAll('.view-section').forEach(v => v.classList.remove('active'));
            document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
            document.getElementById('tab-' + tab).classList.add('active');
            document.getElementById('nav-' + tab).classList.add('active');
        }

        function showToast(msg) {
            const t = document.getElementById('toastMsg');
            t.innerText = msg; t.style.display = 'block';
            setTimeout(() => t.style.display = 'none', 2200);
        }

        function startTimer() {
            let sec = 18000;
            setInterval(() => {
                sec--;
                const h = String(Math.floor(sec / 3600)).padStart(2, '0'), m = String(Math.floor((sec % 3600) / 60)).padStart(2, '0'), s = String(sec % 60).padStart(2, '0');
                document.getElementById('dealTimer').innerText = `${h}h : ${m}m : ${s}s`;
            }, 1000);
        }

        window.onload = initApp;
    </script>
</body>
</html>
