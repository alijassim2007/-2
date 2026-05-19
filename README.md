# -2
```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>علي ستور | متجر خدمات التواصل الاجتماعي</title>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">
  <style>
    :root{--accent:#D4AF37;--accent-light:#F5D76E;--accent-dark:#A8892A;--glow:rgba(212,175,55,0.4);--glow2:rgba(212,175,55,0.1);--black:#0A0A0A;--dark:#111;--dark2:#1A1A1A;--dark3:#222;--white:#F5F0E8;--gray:#888;--card-border:rgba(212,175,55,0.15);}
    [data-theme="purple"]{--accent:#9B59B6;--accent-light:#C39BD3;--accent-dark:#7D3C98;--glow:rgba(155,89,182,0.4);--glow2:rgba(155,89,182,0.1);--card-border:rgba(155,89,182,0.2);}
    [data-theme="blue"]{--accent:#2980B9;--accent-light:#5DADE2;--accent-dark:#1A5276;--glow:rgba(41,128,185,0.4);--glow2:rgba(41,128,185,0.1);--card-border:rgba(41,128,185,0.2);}
    [data-theme="green"]{--accent:#27AE60;--accent-light:#58D68D;--accent-dark:#1E8449;--glow:rgba(39,174,96,0.4);--glow2:rgba(39,174,96,0.1);--card-border:rgba(39,174,96,0.2);}
    [data-theme="red"]{--accent:#E74C3C;--accent-light:#F1948A;--accent-dark:#C0392B;--glow:rgba(231,76,60,0.4);--glow2:rgba(231,76,60,0.1);--card-border:rgba(231,76,60,0.2);}
    [data-theme="cyan"]{--accent:#00BCD4;--accent-light:#4DD0E1;--accent-dark:#0097A7;--glow:rgba(0,188,212,0.4);--glow2:rgba(0,188,212,0.1);--card-border:rgba(0,188,212,0.2);}
    *{margin:0;padding:0;box-sizing:border-box;}
    body{font-family:'Cairo',sans-serif;background:var(--black);color:var(--white);min-height:100vh;overflow-x:hidden;}
    body::before{content:'';position:fixed;inset:0;background:radial-gradient(ellipse at 20% 20%,var(--glow2) 0%,transparent 50%),radial-gradient(ellipse at 80% 80%,var(--glow2) 0%,transparent 50%);pointer-events:none;z-index:0;}
    
    body.ltr{direction: ltr !important;}
    body.rtl{direction: rtl !important;}
    
    #loadingScreen{position:fixed;inset:0;background:var(--black);display:flex;flex-direction:column;align-items:center;justify-content:center;z-index:2000;}
    .loading-logo{font-size:60px;margin-bottom:20px;animation:pulse 1.5s infinite;}
    @keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.1)}}
    .loading-text{font-size:20px;font-weight:900;color:var(--accent);margin-bottom:8px;}
    .loading-sub{font-size:13px;color:var(--gray);}
    .loading-bar{width:200px;height:3px;background:var(--dark3);border-radius:10px;margin-top:20px;overflow:hidden;}
    .loading-bar-fill{height:100%;background:linear-gradient(90deg,var(--accent-dark),var(--accent));border-radius:10px;animation:loadBar 1.5s infinite;}
    @keyframes loadBar{0%{width:0%}100%{width:100%}}
    
    .auth-screen{position:fixed;inset:0;background:var(--black);display:none;align-items:center;justify-content:center;z-index:1000;flex-direction:column;overflow-y:auto;padding:20px;}
    .auth-screen.active{display:flex;}
    .auth-box{background:var(--dark2);border:1px solid var(--card-border);border-radius:24px;padding:30px 32px 40px;width:100%;max-width:420px;text-align:center;position:relative;overflow:hidden;animation:slideUp 0.5s ease;box-shadow:0 20px 60px rgba(0,0,0,0.5);}
    .auth-box::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,transparent,var(--accent),transparent);}
    @keyframes slideUp{from{opacity:0;transform:translateY(40px)}to{opacity:1;transform:translateY(0)}}
    .logo-icon{width:80px;height:80px;background:linear-gradient(135deg,var(--accent-dark),var(--accent),var(--accent-light));border-radius:50%;display:flex;align-items:center;justify-content:center;margin:0 auto 12px;font-size:36px;box-shadow:0 0 30px var(--glow);}
    .logo-title{font-size:28px;font-weight:900;color:var(--accent);letter-spacing:2px;}
    .logo-sub{font-size:12px;color:var(--gray);margin-top:4px;}
    .auth-tabs{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:20px 0 18px;}
    .auth-tab{padding:10px;border-radius:12px;cursor:pointer;font-weight:700;font-size:14px;border:1px solid var(--card-border);color:var(--gray);background:var(--dark3);transition:all 0.3s;}
    .auth-tab.active{background:linear-gradient(135deg,var(--accent-dark),var(--accent));color:#fff;border-color:transparent;}
    .auth-input{width:100%;padding:13px 16px;background:var(--dark3);border:1px solid var(--card-border);border-radius:12px;color:var(--white);font-family:'Cairo',sans-serif;font-size:14px;outline:none;margin-bottom:10px;transition:border-color 0.3s;}
    .auth-input:focus{border-color:var(--accent);box-shadow:0 0 0 3px var(--glow2);}
    .auth-btn{width:100%;padding:15px;background:linear-gradient(135deg,var(--accent-dark),var(--accent));border:none;border-radius:12px;color:#fff;font-size:16px;font-weight:700;font-family:'Cairo',sans-serif;cursor:pointer;transition:all 0.3s;box-shadow:0 4px 20px var(--glow);margin-top:4px;}
    .auth-btn:hover{transform:translateY(-2px);}
    .auth-btn:disabled{opacity:0.6;cursor:not-allowed;transform:none;}
    .auth-err{color:#e74c3c;font-size:12px;margin-bottom:8px;display:none;background:rgba(231,76,60,0.1);border:1px solid rgba(231,76,60,0.2);border-radius:8px;padding:8px 12px;}
    .auth-err.show{display:block;}
    .login-theme-row{display:flex;justify-content:center;gap:10px;margin-top:18px;padding-top:16px;border-top:1px solid rgba(255,255,255,0.07);}
    .login-theme-dot{width:22px;height:22px;border-radius:50%;cursor:pointer;border:2px solid transparent;transition:all 0.25s;}
    .login-theme-dot:hover,.login-theme-dot.active{border-color:white;transform:scale(1.2);}
    
    .lang-container {
      display: flex;
      justify-content: flex-end;
      width: 100%;
      max-width: 420px;
      margin-bottom: 12px;
      gap: 6px;
    }
    .lang-pill {
      background: var(--dark2);
      border: 1px solid var(--card-border);
      border-radius: 12px;
      padding: 6px 12px;
      font-size: 11px;
      font-weight: 700;
      color: var(--gray);
      cursor: pointer;
      transition: all 0.3s;
    }
    .lang-pill.active {
      background: var(--accent);
      color: var(--black);
      border-color: transparent;
    }
    
    #adminPanel{display:none;min-height:100vh;padding-bottom:30px;}
    .admin-header{background:rgba(17,17,17,0.97);backdrop-filter:blur(20px);border-bottom:2px solid var(--accent);padding:14px 20px;position:sticky;top:0;z-index:100;display:flex;align-items:center;justify-content:space-between;}
    .admin-title{font-size:17px;font-weight:900;color:var(--accent);}
    .admin-badge{background:linear-gradient(135deg,var(--accent-dark),var(--accent));color:#fff;font-size:11px;font-weight:700;padding:3px 10px;border-radius:20px;margin-right:8px;}
    .admin-logout{background:rgba(231,76,60,0.15);border:1px solid rgba(231,76,60,0.3);color:#e74c3c;padding:8px 14px;border-radius:10px;font-family:'Cairo',sans-serif;font-size:13px;font-weight:700;cursor:pointer;}
    .admin-content{padding:20px;position:relative;z-index:1;}
    .admin-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:20px;}
    .admin-stat{background:var(--dark2);border:1px solid var(--card-border);border-radius:14px;padding:14px;text-align:center;}
    .admin-stat-val{font-size:20px;font-weight:900;color:var(--accent);}
    .admin-stat-lbl{font-size:10px;color:var(--gray);margin-top:3px;}
    .admin-section-title{font-size:16px;font-weight:900;color:var(--accent);margin:16px 0 12px;padding-bottom:8px;border-bottom:1px solid var(--card-border);}
    .user-card{background:var(--dark2);border:1px solid var(--card-border);border-radius:14px;padding:16px;margin-bottom:12px;}
    .user-card-header{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:10px;}
    .user-name{font-size:15px;font-weight:900;}
    .user-balance-badge{background:var(--glow2);border:1px solid var(--card-border);color:var(--accent);font-size:13px;font-weight:700;padding:4px 12px;border-radius:20px;white-space:nowrap;}
    .user-meta{font-size:11px;color:var(--gray);margin-bottom:10px;line-height:1.7;}
    .balance-controls{display:grid;grid-template-columns:1fr auto auto;gap:8px;align-items:center;}
    .balance-input{padding:10px 12px;background:var(--dark3);border:1px solid var(--card-border);border-radius:10px;color:var(--white);font-family:'Cairo',sans-serif;font-size:14px;outline:none;width:100%;}
    .balance-input:focus{border-color:var(--accent);}
    .btn-add{background:linear-gradient(135deg,#1E8449,#27AE60);border:none;border-radius:10px;color:#fff;padding:10px 12px;font-family:'Cairo',sans-serif;font-weight:700;font-size:13px;cursor:pointer;}
    .btn-sub{background:linear-gradient(135deg,#C0392B,#E74C3C);border:none;border-radius:10px;color:#fff;padding:10px 12px;font-family:'Cairo',sans-serif;font-weight:700;font-size:13px;cursor:pointer;}
    .user-orders-toggle{margin-top:10px;background:var(--dark3);border:1px solid var(--card-border);border-radius:10px;color:var(--gray);padding:8px 14px;font-family:'Cairo',sans-serif;font-size:12px;cursor:pointer;width:100%;text-align:center;}
    .user-orders-list{margin-top:8px;display:none;}
    .mini-order{background:var(--dark3);border-radius:10px;padding:10px 12px;margin-bottom:6px;font-size:12px;line-height:1.8;}
    .admin-search{width:100%;padding:12px 16px;background:var(--dark2);border:1px solid var(--card-border);border-radius:12px;color:var(--white);font-family:'Cairo',sans-serif;font-size:14px;outline:none;margin-bottom:14px;}
    .admin-search:focus{border-color:var(--accent);}
    
    #mainApp{display:none;min-height:100vh;}
    header{background:rgba(17,17,17,0.96);backdrop-filter:blur(20px);border-bottom:1px solid var(--card-border);padding:14px 20px;position:sticky;top:0;z-index:100;display:flex;align-items:center;justify-content:space-between;}
    .header-logo{display:flex;align-items:center;gap:10px;}
    .header-logo-icon{width:42px;height:42px;background:linear-gradient(135deg,var(--accent-dark),var(--accent));border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:22px;}
    .header-logo-text{font-size:20px;font-weight:900;color:var(--accent);}
    .header-user{font-size:11px;color:var(--gray);font-weight:600;}
    .header-right{display:flex;align-items:center;gap:8px;}
    .header-balance{background:var(--glow2);border:1px solid var(--card-border);border-radius:10px;padding:7px 13px;font-size:14px;color:var(--accent);font-weight:700;}
    .header-icon-btn{width:36px;height:36px;background:var(--dark3);border:1px solid var(--card-border);border-radius:10px;display:flex;align-items:center;justify-content:center;cursor:pointer;font-size:16px;}
    .header-icon-btn.danger{background:rgba(231,76,60,0.1);border-color:rgba(231,76,60,0.2);}
    
    #themePanel{display:none;position:fixed;top:70px;left:50%;transform:translateX(-50%);z-index:300;background:var(--dark2);border:1px solid var(--card-border);border-radius:16px;padding:16px 20px;box-shadow:0 10px 40px rgba(0,0,0,0.6);text-align:center;width:260px;}
    #themePanel.open{display:block;}
    .theme-panel-title{font-size:13px;font-weight:700;color:var(--gray);margin-bottom:12px;}
    .theme-panel-dots{display:flex;justify-content:center;gap:12px;flex-wrap:wrap;}
    .tp-dot{display:flex;flex-direction:column;align-items:center;gap:4px;cursor:pointer;}
    .tp-circle{width:30px;height:30px;border-radius:50%;border:2px solid transparent;transition:all 0.25s;}
    .tp-circle:hover,.tp-circle.active{border-color:white;transform:scale(1.15);}
    .tp-name{font-size:10px;color:var(--gray);}
    
    .stats-section{padding:20px 20px 0;display:grid;grid-template-columns:1fr 1fr;gap:14px;position:relative;z-index:1;}
    .stat-card{background:var(--dark2);border:1px solid var(--card-border);border-radius:18px;padding:20px;position:relative;overflow:hidden;}
    .stat-card::after{content:'';position:absolute;bottom:0;left:0;right:0;height:2px;background:linear-gradient(90deg,transparent,var(--accent),transparent);}
    .stat-icon{font-size:28px;margin-bottom:8px;}
    .stat-value{font-size:22px;font-weight:900;color:var(--accent);}
    .stat-label{font-size:12px;color:var(--gray);margin-top:3px;}
    
    .actions-section{padding:16px 20px;display:grid;grid-template-columns:repeat(3,1fr);gap:12px;position:relative;z-index:1;}
    .action-btn{background:var(--dark3);border:1px solid var(--card-border);border-radius:14px;padding:15px 10px;text-align:center;cursor:pointer;transition:all 0.3s;color:var(--white);text-decoration:none;}
    .action-btn:hover{border-color:var(--accent);background:var(--glow2);transform:translateY(-2px);}
    .action-btn-icon{font-size:24px;display:block;margin-bottom:6px;}
    .action-btn-label{font-size:12px;font-weight:600;}
    
    .section-title{padding:10px 20px 15px;font-size:20px;font-weight:900;color:var(--accent);position:relative;z-index:1;border-bottom:1px solid var(--card-border);margin-bottom:5px;}
    .section-title::after{content:'';position:absolute;bottom:-1px;right:20px;width:50px;height:2px;background:var(--accent);}
    
    .order-form{padding:20px;position:relative;z-index:1;}
    .form-group{margin-bottom:20px;}
    .form-label{display:block;font-size:14px;font-weight:700;color:var(--accent);margin-bottom:8px;}
    .form-select,.form-input{width:100%;padding:14px 16px;background:var(--dark2);border:1px solid var(--card-border);border-radius:12px;color:var(--white);font-family:'Cairo',sans-serif;font-size:14px;outline:none;transition:border-color 0.3s;appearance:none;-webkit-appearance:none;}
    .form-select:focus,.form-input:focus{border-color:var(--accent);box-shadow:0 0 0 3px var(--glow2);}
    
    .select-wrapper{position:relative;}
    .select-wrapper::after{content:'▼';position:absolute;top:50%;transform:translateY(-50%);color:var(--accent);font-size:10px;pointer-events:none;}
    body.rtl .select-wrapper::after {left: 14px;}
    body.ltr .select-wrapper::after {right: 14px;}
    
    .service-desc{background:var(--glow2);border:1px solid var(--card-border);border-radius:12px;padding:15px;font-size:13px;color:var(--gray);line-height:2;display:none;}
    .service-desc.active{display:block;}
    .cost-display{background:var(--dark2);border:1px solid var(--card-border);border-radius:12px;padding:15px;display:flex;justify-content:space-between;align-items:center;margin-bottom:20px;}
    .cost-label{font-size:14px;color:var(--gray);}
    .cost-value{font-size:22px;font-weight:900;color:var(--accent);}
    .avg-time{font-size:12px;color:var(--gray);text-align:center;margin-bottom:15px;}
    .avg-time span{color:var(--accent-light);}
    .submit-btn{width:100%;padding:18px;background:linear-gradient(135deg,var(--accent-dark),var(--accent),var(--accent-light));border:none;border-radius:14px;color:#fff;font-size:18px;font-weight:900;font-family:'Cairo',sans-serif;cursor:pointer;transition:all 0.3s;box-shadow:0 6px 25px var(--glow);}
    .submit-btn:hover{transform:translateY(-3px);}
    .submit-btn:disabled{opacity:0.6;cursor:not-allowed;transform:none;}
    
    #successModal{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.85);z-index:999;align-items:center;justify-content:center;}
    #successModal.show{display:flex;}
    .modal-box{background:var(--dark2);border:1px solid var(--card-border);border-radius:22px;padding:40px 30px;text-align:center;width:85%;max-width:340px;animation:popIn 0.4s cubic-bezier(0.34,1.56,0.64,1);}
    @keyframes popIn{from{opacity:0;transform:scale(0.7)}to{opacity:1;transform:scale(1)}}
    .modal-icon{font-size:60px;margin-bottom:15px;}
    .modal-title{font-size:22px;font-weight:900;color:var(--accent);margin-bottom:10px;}
    .modal-text{font-size:14px;color:var(--gray);line-height:1.8;margin-bottom:25px;white-space:pre-line;}
    .modal-close{background:linear-gradient(135deg,var(--accent-dark),var(--accent));border:none;border-radius:12px;padding:14px 30px;color:#fff;font-weight:700;font-family:'Cairo',sans-serif;font-size:15px;cursor:pointer;}
    
    .bottom-nav{position:fixed;bottom:0;left:0;right:0;background:rgba(17,17,17,0.98);border-top:1px solid var(--card-border);display:flex;z-index:100;padding-bottom:env(safe-area-inset-bottom);}
    .nav-item{flex:1;padding:12px;text-align:center;cursor:pointer;color:var(--gray);font-size:11px;transition:color 0.3s;}
    .nav-item.active{color:var(--accent);}
    .nav-icon{font-size:22px;display:block;margin-bottom:3px;}
    
    #ordersPage{display:none;padding:20px;padding-bottom:80px;position:relative;z-index:1;}
    .orders-empty{text-align:center;padding:60px 20px;}
    .orders-empty .empty-icon{font-size:60px;margin-bottom:15px;}
    .orders-empty p{color:var(--gray);font-size:15px;}
    .order-card{background:var(--dark2);border:1px solid var(--card-border);border-radius:14px;padding:16px;margin-bottom:12px;}
    .order-card-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;}
    .order-id{font-size:12px;color:var(--gray);}
    .order-status{font-size:11px;padding:4px 10px;border-radius:20px;background:var(--glow2);color:var(--accent);}
    .order-service{font-size:14px;font-weight:700;margin-bottom:5px;}
    .order-details{font-size:12px;color:var(--gray);}
    
    #chargePage{display:none;padding:20px;padding-bottom:80px;position:relative;z-index:1;}
    .charge-card{background:var(--dark2);border:1px solid var(--card-border);border-radius:18px;padding:25px;margin-bottom:15px;text-align:center;}
    .charge-icon{font-size:40px;margin-bottom:10px;}
    .charge-title{font-size:16px;font-weight:700;color:var(--accent);margin-bottom:8px;}
    .charge-desc{font-size:13px;color:var(--gray);line-height:1.7;}
    .tg-btn{display:block;width:100%;padding:14px;background:linear-gradient(135deg,#229ED9,#1A7DBF);border:none;border-radius:12px;color:white;font-family:'Cairo',sans-serif;font-size:15px;font-weight:700;cursor:pointer;text-decoration:none;margin-top:10px;text-align:center;}
    #homePage{padding-bottom:80px;}
    .input-hint{font-size:11px;color:var(--gray);margin-top:5px;}
    .gold-divider{height:1px;background:linear-gradient(90deg,transparent,var(--card-border),transparent);margin:5px 20px;}
    
    /* تصميم واجهة الدعم الفني والمحادثة الحية */
    #supportPage{display:none;padding:20px;padding-bottom:80px;position:relative;z-index:1;}
    .chat-container{background:var(--dark2);border:1px solid var(--card-border);border-radius:20px;display:flex;flex-direction:column;height:480px;overflow:hidden;margin-bottom:15px;box-shadow:0 10px 30px rgba(0,0,0,0.3);}
    .chat-header{background:var(--dark3);border-bottom:1px solid var(--card-border);padding:14px 18px;display:flex;align-items:center;gap:12px;}
    .chat-status-dot{width:10px;height:10px;background:#2ecc71;border-radius:50%;box-shadow:0 0 10px #2ecc71;animation:blink 2s infinite;}
    .chat-area{flex:1;padding:16px;overflow-y:auto;display:flex;flex-direction:column;gap:12px;background:rgba(0,0,0,0.15);}
    .chat-bubble{max-width:82%;padding:11px 15px;border-radius:16px;font-size:13px;line-height:1.6;word-wrap:break-word;animation:popIn 0.3s ease;}
    .chat-bubble.bot{background:var(--dark3);color:var(--white);border:1px solid var(--card-border);align-self:flex-start;border-top-left-radius:3px;}
    .chat-bubble.user{background:var(--accent);color:var(--black);font-weight:600;align-self:flex-end;border-top-right-radius:3px;}
    .chat-quick-wrap{padding:10px;background:var(--dark3);border-top:1px solid var(--card-border);overflow-x:auto;white-space:nowrap;display:flex;gap:8px;}
    .chat-quick-pill{background:var(--dark2);border:1px solid var(--card-border);color:var(--accent);padding:6px 12px;border-radius:12px;font-size:11px;font-weight:700;cursor:pointer;transition:all 0.2s;display:inline-block;}
    .chat-quick-pill:hover{border-color:var(--accent);background:var(--glow2);}
    .chat-input-row{padding:10px;background:var(--dark3);border-top:1px solid var(--card-border);display:flex;gap:8px;align-items:center;}
    .chat-input{flex:1;padding:12px 16px;background:var(--dark2);border:1px solid var(--card-border);border-radius:12px;color:var(--white);font-family:'Cairo',sans-serif;font-size:13px;outline:none;}
    .chat-input:focus{border-color:var(--accent);}
    .chat-send-btn{background:linear-gradient(135deg,var(--accent-dark),var(--accent));border:none;color:#fff;font-weight:700;padding:12px 18px;border-radius:12px;cursor:pointer;font-family:'Cairo',sans-serif;font-size:13px;}
    
    #supportMenu{display:none;position:fixed;bottom:80px;left:20px;z-index:200;flex-direction:column;gap:10px;}
    #supportFab{position:fixed;bottom:80px;left:20px;z-index:201;width:55px;height:55px;background:linear-gradient(135deg,var(--accent-dark),var(--accent));border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:24px;cursor:pointer;box-shadow:0 4px 20px var(--glow);transition:transform 0.3s,bottom 0.3s;}
    .notify-toast{position:fixed;bottom:30px;left:50%;transform:translateX(-50%) !important;background:var(--dark2);border:1px solid var(--accent);color:var(--accent);padding:12px 24px;border-radius:50px;font-weight:700;font-size:14px;z-index:9999;animation:toastIn 0.3s ease;pointer-events:none;white-space:nowrap;}
    @keyframes toastIn{from{opacity:0;transform:translateX(-50%) translateY(10px)}to{opacity:1;transform:translateX(-50%) translateY(0)}}
    .bal-warn{background:rgba(231,76,60,0.1);border:1px solid rgba(231,76,60,0.3);border-radius:12px;padding:12px 16px;font-size:13px;color:#e74c3c;margin-bottom:15px;display:none;}
    .bal-warn.show{display:block;}
    .live-dot{width:8px;height:8px;background:#2ecc71;border-radius:50%;display:inline-block;margin-left:6px;animation:blink 1.5s infinite;}
    @keyframes blink{0%,100%{opacity:1}50%{opacity:0.3}}
    .kd1s-badge{background:linear-gradient(135deg,#1a1a2e,#16213e);border:1px solid rgba(100,200,255,0.2);border-radius:10px;padding:8px 14px;font-size:11px;color:#5dade2;font-weight:700;display:flex;align-items:center;gap:6px;margin-bottom:15px;}
  </style>
</head>
<body class="rtl">

<div id="loadingScreen">
  <div class="loading-logo">⚡</div>
  <div class="loading-text" data-lang="app_title">علي ستور</div>
  <div class="loading-sub" data-lang="loading">جاري التحميل...</div>
  <div class="loading-bar"><div class="loading-bar-fill"></div></div>
</div>

<div id="authScreen" class="auth-screen">
  <div class="lang-container">
    <div class="lang-pill active" onclick="switchLanguage('ar', this)">العربية</div>
    <div class="lang-pill" onclick="switchLanguage('ku', this)">Kurdî</div>
    <div class="lang-pill" onclick="switchLanguage('en', this)">English</div>
  </div>
  
  <div class="auth-box">
    <div class="logo-icon">⚡</div>
    <div class="logo-title" data-lang="app_title">علي ستور</div>
    <div class="logo-sub" data-lang="app_sub">خدمات التواصل الاجتماعي</div>
    <div class="auth-tabs">
      <div class="auth-tab active" id="tabLogin" onclick="switchAuthTab('login')" data-lang="login_tab">تسجيل الدخول</div>
      <div class="auth-tab" id="tabRegister" onclick="switchAuthTab('register')" data-lang="register_tab">حساب جديد</div>
    </div>
    <div id="loginForm">
      <div id="loginErr" class="auth-err" data-lang="login_error">❌ اسم المستخدم أو كلمة المرور غلط</div>
      <input class="auth-input" id="loginUser" placeholder="اسم المستخدم" data-placeholder="username_placeholder" autocomplete="off">
      <input class="auth-input" id="loginPass" type="password" placeholder="كلمة المرور" data-placeholder="password_placeholder">
      <button class="auth-btn" id="loginBtn" onclick="doLogin()" data-lang="login_btn">🚀 دخول</button>
    </div>
    <div id="registerForm" style="display:none">
      <div id="regErr" class="auth-err"></div>
      <input class="auth-input" id="regName" placeholder="الاسم الكامل" data-placeholder="fullname_placeholder" autocomplete="off">
      <input class="auth-input" id="regUser" placeholder="اسم المستخدم (انجليزي)" data-placeholder="username_en_placeholder" autocomplete="off">
      <input class="auth-input" id="regPass" type="password" placeholder="كلمة المرور (6 أحرف فأكثر)" data-placeholder="password_min_placeholder">
      <input class="auth-input" id="regPass2" type="password" placeholder="تأكيد كلمة المرور" data-placeholder="password_confirm_placeholder">
      <button class="auth-btn" id="regBtn" onclick="doRegister()" data-lang="register_btn">✅ إنشاء الحساب</button>
    </div>
    <div class="login-theme-row">
      <div class="login-theme-dot active" style="background:linear-gradient(135deg,#A8892A,#D4AF37)" data-theme="gold" onclick="setTheme('gold',this)"></div>
      <div class="login-theme-dot" style="background:linear-gradient(135deg,#7D3C98,#9B59B6)" data-theme="purple" onclick="setTheme('purple',this)"></div>
      <div class="login-theme-dot" style="background:linear-gradient(135deg,#1A5276,#2980B9)" data-theme="blue" onclick="setTheme('blue',this)"></div>
      <div class="login-theme-dot" style="background:linear-gradient(135deg,#1E8449,#27AE60)" data-theme="green" onclick="setTheme('green',this)"></div>
      <div class="login-theme-dot" style="background:linear-gradient(135deg,#C0392B,#E74C3C)" data-theme="red" onclick="setTheme('red',this)"></div>
      <div class="login-theme-dot" style="background:linear-gradient(135deg,#0097A7,#00BCD4)" data-theme="cyan" onclick="setTheme('cyan',this)"></div>
    </div>
  </div>
</div>

<!-- ADMIN PANEL -->
<div id="adminPanel">
  <div class="admin-header">
    <div style="display:flex;align-items:center">
      <span class="admin-badge" data-lang="admin_badge">👑 مسؤل</span>
      <span class="admin-title"><span data-lang="admin_panel_title">لوحة التحكم</span><span class="live-dot"></span></span>
    </div>
    <button class="admin-logout" onclick="doLogout()"><span data-lang="logout_btn">خروج 🚪</span></button>
  </div>
  <div class="admin-content">
    <div class="admin-stats">
      <div class="admin-stat"><div class="admin-stat-val" id="adminTotalUsers">—</div><div class="admin-stat-lbl" data-lang="stat_users">👤 مستخدم</div></div>
      <div class="admin-stat"><div class="admin-stat-val" id="adminTotalOrders">—</div><div class="admin-stat-lbl" data-lang="stat_orders">📦 طلب</div></div>
      <div class="admin-stat"><div class="admin-stat-val" id="adminTotalBalance">—</div><div class="admin-stat-lbl" data-lang="stat_total_bal">💰 رصيد كلي</div></div>
    </div>
    <div class="kd1s-badge">🔗 متصل بـ kd1s · الطلبات تُرشق تلقائياً</div>
    <div class="admin-section-title" data-lang="admin_users_list">👥 المستخدمين المسجلين</div>
    <input class="admin-search" id="adminSearch" placeholder="🔍 ابحث بالاسم أو اسم المستخدم..." data-placeholder="admin_search_placeholder" oninput="filterAdminUsers()">
    <div id="adminUsersList"><div style="text-align:center;color:var(--gray);padding:30px" data-lang="admin_loading">⏳ جاري تحميل البيانات...</div></div>
  </div>
</div>

<!-- MAIN APP -->
<div id="mainApp">
  <header>
    <div class="header-logo">
      <div class="header-logo-icon">⚡</div>
      <div>
        <div class="header-logo-text" data-lang="app_title">علي ستور</div>
        <div class="header-user" id="headerUsername"></div>
      </div>
    </div>
    <div class="header-right">
      <div class="header-icon-btn" onclick="toggleLanguageMenu()" title="Language">🌐</div>
      <div class="header-icon-btn" onclick="toggleThemePanel()">🎨</div>
      <div class="header-balance">💰 $<span id="balanceDisplay">0.00</span></div>
      <div class="header-icon-btn danger" onclick="doLogout()">🚪</div>
    </div>
  </header>

  <div id="langMenuPanel" style="display:none;position:fixed;top:70px;left:50%;transform:translateX(-50%);z-index:300;background:var(--dark2);border:1px solid var(--card-border);border-radius:16px;padding:12px;box-shadow:0 10px 40px rgba(0,0,0,0.6);text-align:center;width:220px;">
    <div style="font-size:13px;font-weight:700;color:var(--gray);margin-bottom:8px;" data-lang="select_lang_title">اختر لغة الواجهة</div>
    <div style="display:flex;flex-direction:column;gap:6px;">
      <button class="auth-btn" style="padding:8px;font-size:13px;" onclick="switchLanguage('ar', null);toggleLanguageMenu();">العربية</button>
      <button class="auth-btn" style="padding:8px;font-size:13px;" onclick="switchLanguage('ku', null);toggleLanguageMenu();">Kurdî</button>
      <button class="auth-btn" style="padding:8px;font-size:13px;" onclick="switchLanguage('en', null);toggleLanguageMenu();">English</button>
    </div>
  </div>

  <div id="themePanel">
    <div class="theme-panel-title" data-lang="select_theme_title">🎨 اختر اللون المفضل</div>
    <div class="theme-panel-dots">
      <div class="tp-dot" onclick="setTheme('gold',this)"><div class="tp-circle active" style="background:linear-gradient(135deg,#A8892A,#D4AF37)"></div><div class="tp-name" data-lang="color_gold">ذهبي</div></div>
      <div class="tp-dot" onclick="setTheme('purple',this)"><div class="tp-circle" style="background:linear-gradient(135deg,#7D3C98,#9B59B6)"></div><div class="tp-name" data-lang="color_purple">بنفسجي</div></div>
      <div class="tp-dot" onclick="setTheme('blue',this)"><div class="tp-circle" style="background:linear-gradient(135deg,#1A5276,#2980B9)"></div><div class="tp-name" data-lang="color_blue">أزرق</div></div>
      <div class="tp-dot" onclick="setTheme('green',this)"><div class="tp-circle" style="background:linear-gradient(135deg,#1E8449,#27AE60)"></div><div class="tp-name" data-lang="color_green">أخضر</div></div>
      <div class="tp-dot" onclick="setTheme('red',this)"><div class="tp-circle" style="background:linear-gradient(135deg,#C0392B,#E74C3C)"></div><div class="tp-name" data-lang="color_red">أحمر</div></div>
      <div class="tp-dot" onclick="setTheme('cyan',this)"><div class="tp-circle" style="background:linear-gradient(135deg,#0097A7,#00BCD4)"></div><div class="tp-name" data-lang="color_cyan">سماوي</div></div>
    </div>
  </div>

  <div id="homePage">
    <div class="stats-section">
      <div class="stat-card"><div class="stat-icon">📦</div><div class="stat-value" id="completedOrders">0</div><div class="stat-label" data-lang="completed_orders_lbl">طلب مكتمل</div></div>
      <div class="stat-card"><div class="stat-icon">⭐</div><div class="stat-value">13.3M+</div><div class="stat-label" data-lang="platform_orders_lbl">طلب في المنصة</div></div>
    </div>
    <div class="actions-section">
      <div class="action-btn" onclick="showPage('orders')"><span class="action-btn-icon">📋</span><span class="action-btn-label" data-lang="action_orders">سجل الطلبات</span></div>
      <div class="action-btn" onclick="showPage('charge')"><span class="action-btn-icon">💳</span><span class="action-btn-label" data-lang="action_charge">شحن الرصيد</span></div>
      <div class="action-btn" onclick="showPage('support')"><span class="action-btn-icon">🤖</span><span class="action-btn-label" data-lang="bot_chat_short">الدعم الذكي</span></div>
    </div>
    <div class="gold-divider"></div>
    <div class="section-title" data-lang="new_order_title">🛒 طلب جديد</div>
    <div class="order-form">
      <div id="balWarn" class="bal-warn" data-lang="bal_warning_msg">⚠️ رصيدك غير كافٍ! اذهب لصفحة <strong>شحن الرصيد</strong> لإضافة رصيد.</div>
      <div class="form-group">
        <label class="form-label" data-lang="form_category">📁 الفئة</label>
        <div class="select-wrapper">
          <select class="form-select" id="categorySelect" onchange="loadKd1sServices()">
            <option value="" data-lang="select_category_opt">اختر الفئة</option>
            <option value="instagram" data-lang="cat_instagram">انستقرام 📸</option>
            <option value="tiktok" data-lang="cat_tiktok">تيك توك 🎵</option>
            <option value="youtube" data-lang="cat_youtube">يوتيوب ▶️</option>
            <option value="twitter" data-lang="cat_twitter">تويتر / X 🐦</option>
            <option value="telegram" data-lang="cat_telegram">تلجرام ✈️</option>
            <option value="snapchat" data-lang="cat_snapchat">سناب شات 👻</option>
            <option value="facebook" data-lang="cat_facebook">فيسبوك 👥</option>
          </select>
        </div>
      </div>
      <div class="form-group">
        <label class="form-label" data-lang="form_service">⚙️ اختر الخدمة</label>
        <div id="serviceCards" style="display:grid;gap:10px;margin-top:5px">
          <div style="text-align:center;color:var(--gray);font-size:13px;padding:20px" data-lang="select_cat_first_msg">اختر الفئة أولاً</div>
        </div>
      </div>
      <div class="service-desc" id="serviceDesc"></div>
      <div class="form-group" style="margin-top:15px">
        <label class="form-label" data-lang="form_link">🔗 رابط الحساب</label>
        <input type="url" class="form-input" id="linkInput" placeholder="https://instagram.com/username" data-placeholder="link_placeholder">
      </div>
      <div class="form-group">
        <label class="form-label" data-lang="form_quantity">🔢 الكمية</label>
        <input type="number" class="form-input" id="quantityInput" placeholder="الكمية" data-placeholder="quantity_placeholder" oninput="updateCost()">
        <div class="input-hint" id="quantityHint" data-lang="select_service_first_msg">اختر الخدمة أولاً</div>
      </div>
      <div class="cost-display">
        <span class="cost-label" data-lang="total_cost_lbl">التكلفة الإجمالية</span>
        <span class="cost-value">$<span id="costDisplay">0.00</span></span>
      </div>
      <button class="submit-btn" id="submitBtn" onclick="submitOrder()" data-lang="submit_order_btn">✅ إرسال الطلب</button>
    </div>
  </div>

  <div id="ordersPage">
    <div style="padding:20px 0 10px;display:flex;justify-content:space-between;align-items:center">
      <div style="font-size:20px;font-weight:900;color:var(--accent)" data-lang="orders_history_title">📋 سجل الطلبات</div>
      <button onclick="checkOrderStatuses();showToast('🔄 Updating...')" style="background:var(--glow2);border:1px solid var(--card-border);border-radius:10px;color:var(--accent);padding:8px 14px;font-family:Cairo,sans-serif;font-size:12px;font-weight:700;cursor:pointer" data-lang="refresh_btn">🔄 تحديث</button>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:15px">
      <div id="tabAll" onclick="switchTab('all')" style="text-align:center;padding:10px;border-radius:12px;cursor:pointer;font-weight:700;font-size:13px;background:linear-gradient(135deg,var(--accent-dark),var(--accent));color:#fff" data-lang="tab_all_orders">📋 جميع الطلبات</div>
      <div id="tabDone" onclick="switchTab('done')" style="text-align:center;padding:10px;border-radius:12px;cursor:pointer;font-weight:700;font-size:13px;background:#1A1A1A;border:1px solid var(--card-border);color:#888" data-lang="tab_done_orders">✅ المكتملة</div>
    </div>
    <div id="ordersList"></div>
  </div>

  <div id="chargePage">
    <div style="padding:20px 0 10px;font-size:20px;font-weight:900;color:var(--accent)" data-lang="charge_title">💳 شحن الرصيد</div>

    <!-- زين كاش -->
    <div style="background:linear-gradient(135deg,#1a1a2e,#16213e,#0f3460);border:1px solid rgba(255,255,255,0.1);border-radius:20px;padding:22px;margin-bottom:15px;position:relative;overflow:hidden">
      <div style="position:absolute;top:-20px;left:-20px;width:100px;height:100px;background:rgba(255,100,0,0.1);border-radius:50%"></div>
      <div style="display:flex;align-items:center;gap:12px;margin-bottom:16px">
        <div style="width:50px;height:50px;background:linear-gradient(135deg,#FF6B00,#FF8C00);border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:24px">📱</div>
        <div>
          <div style="font-size:18px;font-weight:900;color:#FF8C00" data-lang="zain_cash_title">زين كاش</div>
          <div style="font-size:11px;color:var(--gray)" data-lang="instant_transfer">تحويل فوري</div>
        </div>
        <div style="margin-right:auto;background:rgba(255,140,0,0.15);border:1px solid rgba(255,140,0,0.3);border-radius:8px;padding:4px 10px;font-size:11px;color:#FF8C00;font-weight:700" data-lang="available_all_time">متاح 24/7</div>
      </div>
      <div style="background:rgba(0,0,0,0.3);border:1px solid rgba(255,140,0,0.2);border-radius:14px;padding:16px;text-align:center;cursor:pointer;margin-bottom:12px" onclick="copyNumber('07829124648',this)">
        <div style="font-size:11px;color:var(--gray);margin-bottom:6px" data-lang="copy_zain_instruction">رقم زين كاش — اضغط للنسخ</div>
        <div style="font-size:24px;font-weight:900;color:#FF8C00;letter-spacing:3px">07829124648</div>
        <div style="font-size:11px;color:var(--gray);margin-top:4px" data-lang="copy_btn_text">📋 نسخ الرقم</div>
      </div>
      <div style="font-size:12px;color:var(--gray);line-height:2;margin-bottom:14px" data-lang="zain_instruction_sub">
        بعد التحويل أرسل <span style="color:#FF8C00;font-weight:700">صورة الإيصال + اسم مستخدمك</span> على تلجرام أو واتساب
      </div>
      <div style="background:rgba(255,140,0,0.1);border:1px solid rgba(255,140,0,0.2);border-radius:10px;padding:10px;font-size:13px;color:#FF8C00;font-weight:700;margin-bottom:14px;text-align:center">
         <span data-lang="my_username_lbl">👤 اسم مستخدمك:</span> <span id="myUsername"></span>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px">
        <a href="https://t.me/e530a" target="_blank" style="display:flex;align-items:center;justify-content:center;gap:8px;background:linear-gradient(135deg,#229ED9,#1A7DBF);color:white;padding:12px;border-radius:12px;font-family:Cairo,sans-serif;font-weight:700;font-size:14px;text-decoration:none">✈️ تلجرام</a>
        <a href="https://wa.me/9647829124648" target="_blank" style="display:flex;align-items:center;justify-content:center;gap:8px;background:linear-gradient(135deg,#128C7E,#25D366);color:white;padding:12px;border-radius:12px;font-family:Cairo,sans-serif;font-weight:700;font-size:14px;text-decoration:none">💬 واتساب</a>
      </div>
    </div>

    <!-- ماستر كارد -->
    <div style="background:linear-gradient(135deg,#1a0a2e,#2d1b69,#1a0a2e);border:1px solid rgba(255,255,255,0.1);border-radius:20px;padding:22px;margin-bottom:15px;position:relative;overflow:hidden">
      <div style="position:absolute;top:-20px;left:-20px;width:100px;height:100px;background:rgba(235,0,27,0.1);border-radius:50%"></div>
      <div style="position:absolute;top:-20px;left:20px;width:80px;height:80px;background:rgba(255,163,0,0.1);border-radius:50%"></div>
      <div style="display:flex;align-items:center;gap:12px;margin-bottom:16px">
        <div style="width:50px;height:50px;background:linear-gradient(135deg,#EB001B,#F79E1B);border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:24px">💳</div>
        <div>
          <div style="font-size:18px;font-weight:900;color:#F79E1B" data-lang="mastercard_title">ماستر كارد</div>
          <div style="font-size:11px;color:var(--gray)" data-lang="bank_transfer">تحويل بنكي</div>
        </div>
        <div style="margin-right:auto;background:rgba(247,158,27,0.15);border:1px solid rgba(247,158,27,0.3);border-radius:8px;padding:4px 10px;font-size:11px;color:#F79E1B;font-weight:700" data-lang="secure_100">آمن 100%</div>
      </div>
      <div style="background:rgba(0,0,0,0.3);border:1px solid rgba(247,158,27,0.2);border-radius:14px;padding:16px;text-align:center;cursor:pointer;margin-bottom:12px" onclick="copyNumber('07829124648',this)">
        <div style="font-size:11px;color:var(--gray);margin-bottom:6px" data-lang="copy_master_instruction">رقم الماستر كارد — اضغط للنسخ</div>
        <div style="font-size:24px;font-weight:900;color:#F79E1B;letter-spacing:3px">07829124648</div>
        <div style="font-size:11px;color:var(--gray);margin-top:4px" data-lang="copy_btn_text">📋 نسخ الرقم</div>
      </div>
      <div style="font-size:12px;color:var(--gray);line-height:2;margin-bottom:14px" data-lang="mastercard_instruction_sub">
        بعد التحويل أرسل <span style="color:#F79E1B;font-weight:700">صورة الإيصال + اسم مستخدمك</span> على تلجرام أو واتساب
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px">
        <a href="https://t.me/e530a" target="_blank" style="display:flex;align-items:center;justify-content:center;gap:8px;background:linear-gradient(135deg,#229ED9,#1A7DBF);color:white;padding:12px;border-radius:12px;font-family:Cairo,sans-serif;font-weight:700;font-size:14px;text-decoration:none">✈️ تلجرام</a>
        <a href="https://wa.me/9647829124648" target="_blank" style="display:flex;align-items:center;justify-content:center;gap:8px;background:linear-gradient(135deg,#128C7E,#25D366);color:white;padding:12px;border-radius:12px;font-family:Cairo,sans-serif;font-weight:700;font-size:14px;text-decoration:none">💬 واتساب</a>
      </div>
    </div>

    <!-- خطوات الشحن -->
    <div style="background:var(--dark2);border:1px solid var(--card-border);border-radius:18px;padding:20px;margin-bottom:80px">
      <div style="font-size:15px;font-weight:900;color:var(--accent);margin-bottom:14px" data-lang="charge_steps_title">💡 خطوات الشحن</div>
      <div style="font-size:13px;color:var(--gray);line-height:2.2" data-lang="charge_steps_content">
        1️⃣ اختر طريقة الدفع أعلاه<br>
        2️⃣ حول المبلغ على الرقم المخصص<br>
        3️⃣ أرسل صورة الإيصال + <span style="color:var(--accent-light)">اسم مستخدمك</span><br>
        4️⃣ يُضاف رصيدك خلال دقائق ✅<br><br>
        <span style="color:var(--accent-light);font-weight:700">الحد الأدنى للشحن: $5</span>
      </div>
    </div>
  </div>

  <!-- صفحة الدعم والدردشة الذكية الحية -->
  <div id="ordersPage"></div> <!-- حجز موضع لتجنب مشاكل الانتقال -->
  <div id="supportPage">
    <div style="padding:20px 0 10px;font-size:20px;font-weight:900;color:var(--accent)" data-lang="action_support">الدعم الفني</div>
    
    <div class="chat-container">
      <div class="chat-header">
        <div class="chat-status-dot"></div>
        <div>
          <div style="font-size:14px;font-weight:900;color:var(--accent)" data-lang="smart_assistant_title">المساعد الذكي لـ علي ستور</div>
          <div style="font-size:10px;color:var(--gray)" data-lang="always_online">متصل دائماً للإجابة الفورية على استفساراتك</div>
        </div>
      </div>
      
      <div class="chat-area" id="supportChat">
        <!-- الرسالة الترحيبية التلقائية ستضاف برمجياً حسب اللغة المحددة -->
      </div>
      
      <!-- أشرطة الأسئلة السريعة التفاعلية -->
      <div class="chat-quick-wrap" id="quickQuestionsContainer"></div>
      
      <div class="chat-input-row">
        <input type="text" id="supportInput" class="chat-input" placeholder="اكتب سؤالك هنا..." data-placeholder="support_input_placeholder" onkeypress="if(event.key === 'Enter') sendSupportMessage()">
        <button class="chat-send-btn" onclick="sendSupportMessage()" data-lang="send_btn">إرسال</button>
      </div>
    </div>

    <!-- دعم مباشر بشري عند الحاجة -->
    <div style="background:var(--dark2);border:1px solid var(--card-border);border-radius:18px;padding:18px;text-align:center">
      <div style="font-size:13px;font-weight:700;color:var(--white);margin-bottom:12px" data-lang="human_support_title">هل تحتاج للتحدث مع الدعم البشري المباشر؟</div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px">
        <a href="https://t.me/e530a" target="_blank" style="display:flex;align-items:center;justify-content:center;gap:8px;background:linear-gradient(135deg,#229ED9,#1A7DBF);color:white;padding:12px;border-radius:12px;font-family:Cairo,sans-serif;font-weight:700;font-size:13px;text-decoration:none">✈️ تلجرام</a>
        <a href="https://wa.me/9647829124648" target="_blank" style="display:flex;align-items:center;justify-content:center;gap:8px;background:linear-gradient(135deg,#128C7E,#25D366);color:white;padding:12px;border-radius:12px;font-family:Cairo,sans-serif;font-weight:700;font-size:13px;text-decoration:none">💬 واتساب</a>
      </div>
    </div>
  </div>

  <div class="bottom-nav">
    <div class="nav-item active" id="nav-home" onclick="showPage('home')"><span class="nav-icon">🏠</span><span data-lang="nav_home">الرئيسية</span></div>
    <div class="nav-item" id="nav-orders" onclick="showPage('orders')"><span class="nav-icon">📋</span><span data-lang="nav_orders">طلباتي</span></div>
    <div class="nav-item" id="nav-charge" onclick="showPage('charge')"><span class="nav-icon">💳</span><span data-lang="nav_charge">شحن</span></div>
    <div class="nav-item" id="nav-support" onclick="showPage('support')"><span class="nav-icon">🎧</span><span data-lang="nav_support">الدعم</span></div>
  </div>
  
  <div id="supportMenu">
    <a href="https://t.me/e530a" target="_blank" style="display:flex;align-items:center;gap:10px;background:#229ED9;color:white;padding:12px 18px;border-radius:50px;font-family:Cairo,sans-serif;font-weight:700;font-size:14px;text-decoration:none">✈️ تلجرام</a>
    <a href="https://wa.me/9647829124648" target="_blank" style="display:flex;align-items:center;gap:10px;background:#25D366;color:white;padding:12px 18px;border-radius:50px;font-family:Cairo,sans-serif;font-weight:700;font-size:14px;text-decoration:none">💬 واتساب</a>
  </div>
  <div id="supportFab" onclick="toggleSupport()">🎧</div>
</div>

<div id="successModal">
  <div class="modal-box">
    <div class="modal-icon">🎉</div>
    <div class="modal-title" data-lang="order_submitted_title">تم إرسال الطلب!</div>
    <div class="modal-text" id="modalText"></div>
    <button class="modal-close" onclick="closeModal()" data-lang="modal_close_btn">حسناً</button>
  </div>
</div>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
import { getDatabase, ref, set, get, update, onValue } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-database.js";

// =====================================================
// ⚙️ مفتاح الـ API الخاص بـ kd1s
const KD1S_API_KEY = 'af6c5ea4f43a593235ff97c14bc9dded';
// =====================================================

const KD1S_URL = 'https://kd1s.com/api/v2';
const ADMIN_USERNAME = 'alijassim';
const ADMIN_PASSWORD = 'ali1492003@@';
const TG_BOT_TOKEN = '7988028777:AAGRcblFKBYCf2hEipFKGDFMj_tYhzEKCQ4';
const TG_CHAT_ID = '5935221344';

const firebaseConfig = {
  apiKey: "AIzaSyBWCeVpOnW7kT2YQnKWaZY3_4a8iw_-ek0",
  authDomain: "ali-store-e9964.firebaseapp.com",
  projectId: "ali-store-e9964",
  storageBucket: "ali-store-e9964.firebasestorage.app",
  messagingSenderId: "1057742881073",
  appId: "1:1057742881073:web:e23dda2a8828cd7804f010",
  databaseURL: "https://ali-store-e9964-default-rtdb.firebaseio.com"
};

const app = initializeApp(firebaseConfig);
const db = getDatabase(app);

// اللغات والترجمات الكاملة لمتجر علي ستور
const LANGUAGES = {
  ar: {
    dir: 'rtl',
    app_title: 'علي ستور',
    app_sub: 'خدمات التواصل الاجتماعي',
    loading: 'جاري التحميل...',
    login_tab: 'تسجيل الدخول',
    register_tab: 'حساب جديد',
    login_error: '❌ اسم المستخدم أو كلمة المرور غلط',
    username_placeholder: 'اسم المستخدم',
    password_placeholder: 'كلمة المرور',
    login_btn: '🚀 دخول',
    fullname_placeholder: 'الاسم الكامل',
    username_en_placeholder: 'اسم المستخدم (انجليزي)',
    password_min_placeholder: 'كلمة المرور (6 أحرف فأكثر)',
    password_confirm_placeholder: 'تأكيد كلمة المرور',
    register_btn: '✅ إنشاء الحساب',
    admin_badge: '👑 مسؤل',
    admin_panel_title: 'لوحة التحكم',
    logout_btn: 'خروج 🚪',
    stat_users: '👤 مستخدم',
    stat_orders: '📦 طلب',
    stat_total_bal: '💰 رصيد كلي',
    admin_users_list: '👥 المستخدمين المسجلين',
    admin_search_placeholder: '🔍 ابحث بالاسم أو اسم المستخدم...',
    admin_loading: '⏳ جاري تحميل البيانات...',
    select_lang_title: 'اختر لغة الواجهة',
    select_theme_title: '🎨 اختر اللون المفضل',
    color_gold: 'ذهبي',
    color_purple: 'بنفسجي',
    color_blue: 'أزرق',
    color_green: 'أخضر',
    color_red: 'أحمر',
    color_cyan: 'سماوي',
    completed_orders_lbl: 'طلب مكتمل',
    platform_orders_lbl: 'طلب في المنصة',
    action_orders: 'سجل الطلبات',
    action_charge: 'شحن الرصيد',
    action_support: 'الدعم الفني',
    bot_chat_short: 'الدعم الذكي',
    new_order_title: '🛒 طلب جديد',
    bal_warning_msg: '⚠️ رصيدك غير كافٍ! اذهب لصفحة شحن الرصيد لإضافة رصيد.',
    form_category: '📁 الفئة',
    select_category_opt: 'اختر الفئة',
    form_service: '⚙️ اختر الخدمة',
    select_cat_first_msg: 'اختر الفئة أولاً',
    form_link: '🔗 رابط الحساب',
    link_placeholder: 'أدخل الرابط أو اسم المستخدم المباشر',
    form_quantity: '🔢 الكمية',
    quantity_placeholder: 'أدخل الكمية المطلوبة',
    select_service_first_msg: 'اختر الخدمة أولاً',
    total_cost_lbl: 'التكلفة الإجمالية',
    submit_order_btn: '✅ إرسال الطلب',
    orders_history_title: '📋 سجل الطلبات',
    refresh_btn: '🔄 تحديث',
    tab_all_orders: '📋 جميع الطلبات',
    tab_done_orders: '✅ المكتملة',
    charge_title: '💳 شحن الرصيد',
    zain_cash_title: 'زين كاش',
    instant_transfer: 'تحويل فوري',
    available_all_time: 'متاح 24/7',
    copy_zain_instruction: 'رقم زين كاش — اضغط للنسخ',
    copy_btn_text: '📋 نسخ الرقم',
    zain_instruction_sub: 'بعد التحويل أرسل صورة الإيصال + اسم مستخدمك على تلجرام أو واتساب',
    my_username_lbl: '👤 اسم مستخدمك:',
    mastercard_title: 'ماستر كارد',
    bank_transfer: 'تحويل بنكي',
    secure_100: 'آمن 100%',
    copy_master_instruction: 'رقم الماستر كارد — اضغط للنسخ',
    mastercard_instruction_sub: 'بعد التحويل أرسل صورة الإيصال + اسم مستخدمك على تلجرام أو واتساب',
    charge_steps_title: '💡 خطوات الشحن',
    charge_steps_content: '1️⃣ اختر طريقة الدفع أعلاه<br>2️⃣ حول المبلغ على الرقم المخصص<br>3️⃣ أرسل صورة الإيصال + <span style="color:var(--accent-light)">اسم مستخدمك</span><br>4️⃣ يُضاف رصيدك خلال دقائق ✅<br><br><span style="color:var(--accent-light);font-weight:700">الحد الأدنى للشحن: $5</span>',
    nav_home: 'الرئيسية',
    nav_orders: 'طلباتي',
    nav_charge: 'شحن',
    nav_support: 'الدعم',
    order_submitted_title: 'تم إرسال الطلب!',
    modal_close_btn: 'حسناً',
    est_completion_prefix: '⏱️ متوقع الإنجاز:',
    empty_orders_msg: 'لا يوجد طلبات بعد',
    empty_done_orders_msg: 'لا يوجد طلبات مكتملة',
    cat_instagram: 'انستقرام 📸',
    cat_tiktok: 'تيك توك 🎵',
    cat_youtube: 'يوتيوب ▶️',
    cat_twitter: 'تويتر / X 🐦',
    cat_telegram: 'تلجرام ✈️',
    cat_snapchat: 'سناب شات 👻',
    cat_facebook: 'فيسبوك 👥',
    smart_assistant_title: 'مساعد علي ستور الذكي',
    always_online: 'متصل دائماً للإجابة الفورية',
    human_support_title: 'هل تحتاج للتحدث مع الدعم البشري المباشر؟',
    support_input_placeholder: 'اكتب سؤالك هنا...',
    send_btn: 'إرسال',
    bot_welcome: '👋 أهلاً بك في الدعم الذكي لـ علي ستور! أنا هنا لمساعدتك على مدار الساعة. اختر سؤالاً من الأسفل أو اكتب استفسارك مباشرة للحصول على رد فوري.',
    unhandled_bot_reply: '🤖 عذراً، لم أفهم استفسارك بدقة. يرجى التواصل مع الدعم البشري لمساعدتك بالكامل: تلجرام @e530a'
  },
  ku: {
    dir: 'rtl',
    app_title: 'عەلی ستۆر',
    app_sub: 'خزمەتگوزارییەکانی سۆشیاڵ میدیا',
    loading: 'باردەکرێت...',
    login_tab: 'چوونە ژوورەوە',
    register_tab: 'هەژماری نوێ',
    login_error: '❌ ناوی بەکارهێنەر یان وشەی تێپەڕ هەڵەیە',
    username_placeholder: 'ناوی بەکارهێنەر',
    password_placeholder: 'وشەی تێپەڕ',
    login_btn: '🚀 چوونەژوورەوە',
    fullname_placeholder: 'ناوی تەواو',
    username_en_placeholder: 'ناوی بەکارهێنەر (ئینگلیزی)',
    password_min_placeholder: 'وشەی تێپەڕ (٦ پیت یان زیاتر)',
    password_confirm_placeholder: 'دووپاتکردنەوەی وشەی تێپەڕ',
    register_btn: '✅ دروستکردنی هەژمار',
    admin_badge: '👑 بەڕێوەبەر',
    admin_panel_title: 'پانێڵی کۆنترۆڵ',
    logout_btn: 'چوونەدەرەوە 🚪',
    stat_users: '👤 بەکارهێنەر',
    stat_orders: '📦 داواکاری',
    stat_total_bal: '💰 باڵانسی گشتی',
    admin_users_list: '👥 بەکارهێنەرە تۆمارکراوەکان',
    admin_search_placeholder: '🔍 گەڕان بەپێی ناو یان ناوی بەکارهێنەر...',
    admin_loading: '⏳ بارکردنی زانیارییەکان...',
    select_lang_title: 'زمان هەڵبژێرە',
    select_theme_title: '🎨 ڕەنگی دڵخوازت هەڵبژێرە',
    color_gold: 'زێڕینی',
    color_purple: 'مۆر',
    color_blue: 'شین',
    color_green: 'سەوز',
    color_red: 'سوور',
    color_cyan: 'شینی کاڵ',
    completed_orders_lbl: 'داواکاری تەواوکراو',
    platform_orders_lbl: 'داواکاری لە پلاتفۆرم',
    action_orders: 'مێژووی داواکارییەکان',
    action_charge: 'بارکردنی باڵانس',
    action_support: 'پشتیوانی تەکنیکی',
    bot_chat_short: 'پشتیوانی زیرەک',
    new_order_title: '🛒 داواکاری نوێ',
    bal_warning_msg: '⚠️ باڵانسی پێویستت نییە! بڕۆ بۆ لاپەڕەی بارکردنی باڵانس بۆ زیادکردنی باڵانس.',
    form_category: '📁 بەش',
    select_category_opt: 'بەشێک هەڵبژێرە',
    form_service: '⚙️ خزمەتگوزاری هەڵبژێرە',
    select_cat_first_msg: 'سەرەتا بەشەکە هەڵبژێرە',
    form_link: '🔗 لینکی ئەکاونت',
    link_placeholder: 'لیینک یان ناوی بەکارهێنەر بنووسە',
    form_quantity: '🔢 بڕ (دانە)',
    quantity_placeholder: 'بڕی داواکراو بنووسە',
    select_service_first_msg: 'سەرەتا خزمەتگوزارییەکە هەڵبژێرە',
    total_cost_lbl: 'تێچووی گشتی',
    submit_order_btn: '✅ ناردنی داواکاری',
    orders_history_title: '📋 تۆماری داواکارییەکان',
    refresh_btn: '🔄 نوێکردنەوە',
    tab_all_orders: '📋 هەموو داواکارییەکان',
    tab_done_orders: '✅ تەواوکراوەکان',
    charge_title: '💳 بارکردنی باڵانس',
    zain_cash_title: 'زەین کاش',
    instant_transfer: 'گواستنەوەی ڕاستەوخۆ',
    available_all_time: 'چالاکە ٢٤/٧',
    copy_zain_instruction: 'ژمارەی زەین کاش — داگرە بۆ کۆپیکردن',
    copy_btn_text: '📋 کۆپیکردنی ژمارە',
    zain_instruction_sub: 'دوای گواستنەوە، وێنەی پسوولەکە + ناوی بەکارهێنەرەکەت بنێرە بۆ تێلێگرام یان وەتسئەپ',
    my_username_lbl: '👤 ناوی بەکارهێنەرت:',
    mastercard_title: 'ماستەر کارت',
    bank_transfer: 'گواستنەوەی بانکی',
    secure_100: 'سەلامەتە ١٠٠٪',
    copy_master_instruction: 'ژمارەی ماستەر کارت — داگرە بۆ کۆپیکردن',
    mastercard_instruction_sub: 'دوای گواستنەوە، وێنەی پسوولەکە + ناوی بەکارهێنەرەکەت بنێرە بۆ تێلێگرام یان وەتسئەپ',
    charge_steps_title: '💡 هەنگاوەکانی بارکردن',
    charge_steps_content: '1️⃣ ڕێگای پارەدان لە سەرەوە هەڵبژێرە<br>2️⃣ پارەکە بنێرە بۆ ژمارەی دیاریکراو<br>3️⃣ وێنەی پسوولەکە بنێرە + <span style="color:var(--accent-light)">ناوی بەکارهێنەرەکەت</span><br>4️⃣ باڵانسەکەت لە چەند خولەکێکدا زیاد دەکرێت ✅<br><br><span style="color:var(--accent-light);font-weight:700">کەمترین بڕی بارکردن: ٥ دۆلار</span>',
    nav_home: 'سەرەکی',
    nav_orders: 'داواکارییەکانم',
    nav_charge: 'بارکردن',
    nav_support: 'پشتیوانی',
    order_submitted_title: 'داواکارییەکە نێردرا!',
    modal_close_btn: 'باشە',
    est_completion_prefix: '⏱️ کاتی خەمڵێندراو:',
    empty_orders_msg: 'هیچ داواکارییەک نییە هێشتا',
    empty_done_orders_msg: 'هیچ داواکارییەکی تەواوکراو نییە',
    cat_instagram: 'ئینستاگرام 📸',
    cat_tiktok: 'تیک تۆک 🎵',
    cat_youtube: 'یوتیوب ▶️',
    cat_twitter: 'تویتەر / X 🐦',
    cat_telegram: 'تیلیگرام ✈️',
    cat_snapchat: 'سناپچات 👻',
    cat_facebook: 'فەیسبووک 👥',
    smart_assistant_title: 'یاریدەدەری زیرەکی عەلی ستۆر',
    always_online: 'هەمیشە ئۆنلاین بۆ وەڵامدانەوەی خێرا',
    human_support_title: 'پێویستت بە قسەکردن لەگەڵ پشتگیری مرۆیی ڕاستەوخۆ هەیە؟',
    support_input_placeholder: 'پرسیارەکەت لێرە بنووسە...',
    send_btn: 'ناردن',
    bot_welcome: '👋 بەخێر بێیت بۆ پشتیوانی زیرەکی عەلی ستۆر! من لێرەم بۆ یارمەتیدانت لە ٢٤ کاتژمێردا. پرسیارێک لە خوارەوە هەڵبژێرە یان پرسیارەکەت ڕاستەوخۆ بنووسە.',
    unhandled_bot_reply: '🤖 ببورە، لە پرسیارەکەت تێنەگەیشتم. تکایە پەیوەندی بە پشتگیری مرۆیی بکە بۆ یارمەتیدانت: تێلێگرام @e530a'
  },
  en: {
    dir: 'ltr',
    app_title: 'Ali Store',
    app_sub: 'Social Media Services',
    loading: 'Loading...',
    login_tab: 'Login',
    register_tab: 'Register',
    login_error: '❌ Invalid username or password',
    username_placeholder: 'Username',
    password_placeholder: 'Password',
    login_btn: '🚀 Login',
    fullname_placeholder: 'Full Name',
    username_en_placeholder: 'Username (English only)',
    password_min_placeholder: 'Password (6+ characters)',
    password_confirm_placeholder: 'Confirm Password',
    register_btn: '✅ Register',
    admin_badge: '👑 Admin',
    admin_panel_title: 'Control Panel',
    logout_btn: 'Logout 🚪',
    stat_users: '👤 Users',
    stat_orders: '📦 Orders',
    stat_total_bal: '💰 Total Balance',
    admin_users_list: '👥 Registered Users',
    admin_search_placeholder: 'Search by name or username...',
    admin_loading: 'Loading user database...',
    select_lang_title: 'Choose System Language',
    select_theme_title: '🎨 Choose Theme Color',
    color_gold: 'Gold',
    color_purple: 'Purple',
    color_blue: 'Blue',
    color_green: 'Green',
    color_red: 'Red',
    color_cyan: 'Cyan',
    completed_orders_lbl: 'Completed Orders',
    platform_orders_lbl: 'Total Platforms Orders',
    action_orders: 'My Orders',
    action_charge: 'Add Funds',
    action_support: 'Tech Support',
    bot_chat_short: 'Smart AI Help',
    new_order_title: '🛒 Place New Order',
    bal_warning_msg: 'Warning: Low balance! Please go to deposit section to add funds.',
    form_category: '📁 Platform Category',
    select_category_opt: 'Select Category',
    form_service: '⚙️ Choose Service',
    select_cat_first_msg: 'Select Category First',
    form_link: '🔗 Target Account Link',
    link_placeholder: 'Paste direct link or username here',
    form_quantity: '🔢 Order Quantity',
    quantity_placeholder: 'Enter required amount',
    select_service_first_msg: 'Select Service First',
    total_cost_lbl: 'Total Cost',
    submit_order_btn: '✅ Place Order',
    orders_history_title: '📋 Order Logs',
    refresh_btn: '🔄 Refresh',
    tab_all_orders: '📋 All Orders',
    tab_done_orders: '✅ Completed Only',
    charge_title: '💳 Load Balance',
    zain_cash_title: 'Zain Cash',
    instant_transfer: 'Instant Transfer',
    available_all_time: '24/7 Service',
    copy_zain_instruction: 'Zain Cash Number — Click to copy',
    copy_btn_text: '📋 Copy Number',
    zain_instruction_sub: 'After transfer, please send receipt screenshot + username on Telegram or WhatsApp',
    my_username_lbl: '👤 Your Username:',
    mastercard_title: 'Mastercard',
    bank_transfer: 'Bank Transfer',
    secure_100: '100% Secure',
    copy_master_instruction: 'Mastercard Number — Click to copy',
    mastercard_instruction_sub: 'After transfer, please send receipt screenshot + username on Telegram or WhatsApp',
    charge_steps_title: '💡 Deposit Guide',
    charge_steps_content: '1️⃣ Choose payment option above<br>2️⃣ Transfer funds to dedicated destination<br>3️⃣ Send receipt screenshot + <span style="color:var(--accent-light)">your username</span><br>4️⃣ Funds will be added in minutes ✅<br><br><span style="color:var(--accent-light);font-weight:700">Min Deposit: $5</span>',
    nav_home: 'Home',
    nav_orders: 'Orders',
    nav_charge: 'Deposit',
    nav_support: 'Support',
    order_submitted_title: 'Order Submitted!',
    modal_close_btn: 'Okay',
    est_completion_prefix: '⏱️ Est. Delivery:',
    empty_orders_msg: 'No orders logged yet',
    empty_done_orders_msg: 'No completed orders logged yet',
    cat_instagram: 'Instagram 📸',
    cat_tiktok: 'TikTok 🎵',
    cat_youtube: 'YouTube ▶️',
    cat_twitter: 'Twitter / X 🐦',
    cat_telegram: 'Telegram ✈️',
    cat_snapchat: 'Snapchat 👻',
    cat_facebook: 'Facebook 👥',
    smart_assistant_title: 'Ali Store Smart AI Bot',
    always_online: 'Always online for instant responses',
    human_support_title: 'Do you need to talk to a direct human support agent?',
    support_input_placeholder: 'Type your question here...',
    send_btn: 'Send',
    bot_welcome: '👋 Welcome to Ali Store Smart AI Help! I am your automated virtual agent. Ask me anything or select a quick option below to get started.',
    unhandled_bot_reply: '🤖 Sorry, I could not understand your query. Please contact our live human support team: Telegram @e530a'
  }
};

let currentLanguage = localStorage.getItem('ali_language') || 'ar';

// وظيفة تبديل اللغات وتطوير عناصر اتجاه الـ LTR/RTL
window.switchLanguage = function(lang, el) {
  currentLanguage = lang;
  localStorage.setItem('ali_language', lang);
  
  if (LANGUAGES[lang].dir === 'rtl') {
    document.body.classList.remove('ltr');
    document.body.classList.add('rtl');
  } else {
    document.body.classList.remove('rtl');
    document.body.classList.add('ltr');
  }
  
  document.querySelectorAll('.lang-pill').forEach(btn => btn.classList.remove('active'));
  if (el) el.classList.add('active');
  
  document.querySelectorAll('[data-lang]').forEach(element => {
    const key = element.getAttribute('data-lang');
    if (LANGUAGES[lang][key]) {
      element.innerHTML = LANGUAGES[lang][key];
    }
  });

  document.querySelectorAll('[data-placeholder]').forEach(element => {
    const key = element.getAttribute('data-placeholder');
    if (LANGUAGES[lang][key]) {
      element.setAttribute('placeholder', LANGUAGES[lang][key]);
    }
  });
  
  renderOrders();
  renderQuickQuestions();
  resetBotChat();
  if (currentUser) {
    updateDisplay();
  }
};

window.toggleLanguageMenu = function() {
  const panel = document.getElementById('langMenuPanel');
  const isOpen = panel.style.display === 'block';
  panel.style.display = isOpen ? 'none' : 'block';
};

document.addEventListener('click', e => {
  const panel = document.getElementById('langMenuPanel');
  if (panel && panel.style.display === 'block' && !panel.contains(e.target) && !e.target.closest('[onclick*="toggleLanguageMenu"]')) {
    panel.style.display = 'none';
  }
});

const STATIC_SERVICES = {"instagram":{"انستقرام | متابعين طوارئ 🚨":[{"service":13213,"name":"متابعين انستقرام جودة عالية | بدون تعويض 🟣 | (طفي زر مراجعة متابعين قبل الطلب - اذا طلبت و الزر مفعل ف لا نستطيع اصلاح طلبك)","rate":"7.78","min":50,"max":10000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13105,"name":"متابعين انستجرام 100ك  | بدون تعويض | تحديث جديد","rate":"7.13","min":50,"max":200000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13106,"name":"متابعين انستجرام 100ك  | تعويض تلقائي 30 يوم| تحديث جديد","rate":"5.52","min":50,"max":300000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13107,"name":"متابعين انستجرام 100ك  | تعويض تلقائي 365 يوم | تحديث جديد","rate":"7.82","min":50,"max":10000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13153,"name":"متابعين انستقرام جودة ممتازة | 50ك | بدون تعويض 🌟 | (طفي زر مراجعة متابعين قبل الطلب - اذا طلبت و الزر مفعل ف لا نستطيع اصلاح طلبك)","rate":"2.07","min":50,"max":5000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":15908,"name":"متابعين انستقرام جودة ممتازة | 100ك | بدون تعويض 🌟 | (طفي زر مراجعة متابعين قبل الطلب - اذا طلبت و الزر مفعل ف لا نستطيع اصلاح طلبك)","rate":"2.30","min":50,"max":100000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13154,"name":"متابعين انستقرام جودة ممتازة | 1م | تعويض تلقائي 365 يوم ♻️🌟 | (طفي زر مراجعة متابعين قبل الطلب - اذا طلبت و الزر مفعل ف لا نستطيع اصلاح طلبك)","rate":"5.87","min":50,"max":10000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13290,"name":"متابعين انستقرام جودة عالية | بدون تعويض | نسبة الثبات عالية 👑 | (طفي زر مراجعة متابعين قبل الطلب - اذا طلبت و الزر مفعل ف لا نستطيع اصلاح طلبك)","rate":"7.78","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":15924,"name":"متابعين انستقرام بدون ضمان 10ك | طفي ميزة مراجعة متابعين طافيه قبل الطلب 🆚","rate":"2.30","min":100,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":15945,"name":"متابعين انستقرام | بدون تعويض | بطيئة | 100ك 💥","rate":"5.64","min":50,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":15946,"name":"متابعين انستقرام | تعويض تلقائي 60 يوم ♻️ | بطيئة | 100ك 💥","rate":"6.33","min":50,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13595,"name":"متابعين انستقرام بدون ضمان 100ك | طفي ميزة مراجعة متابعين طافيه قبل الطلب","rate":"1.08","min":50,"max":10000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":15960,"name":"متابعين انستقرام | بدون تعويض | 100ك 🎗️","rate":"6.79","min":10,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":15969,"name":"متابعين انستقرام | بدون تعويض | 100ك 🦊","rate":"1.43","min":50,"max":50000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13618,"name":"متابعين انستقرام جودة عالية بدون تعويض 40ك باليوم ⭐ {طفي ميزة مراجعة متابعين قبل الطلب}","rate":"8.60","min":10,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13624,"name":"متابعين انستقرام جودة عالية جداً | بدون تعويض | 1م 🌟 {طفي ميزة مراجعة متابعين قبل الطلب}","rate":"7.94","min":50,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13661,"name":"متابعين انستقرام بدون ضمان 10ك | طفي ميزة مراجعة متابعين طافيه قبل الطلب 🎁","rate":"8.60","min":50,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13687,"name":"متابعين انستقرام جودة عالية | بدون تعويض | 500ك | طفي ميزة مراجعة متابعين قبل الطلب 🔰","rate":"2.36","min":50,"max":10000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13691,"name":"متابعين انستقرام جودة عالية | تعويض تلقائي 30 يوم | 100ك 🪼","rate":"1.27","min":50,"max":10000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13695,"name":"متابعين انستقرام بدون ضمان 5ك 🥇 (طفي ميزة مراجعة متابعين قبل الطلب)","rate":"10.06","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16213,"name":"متابعين انستقرام جودة عالية | فوري | بدون تعويض | 500ك 🔰","rate":"5.52","min":50,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16230,"name":"متابعين انستقرام جودة عالية | بطيئة | بدون تعويض | 10ك 👑","rate":"2.30","min":100,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13728,"name":"متابعين انستقرام بدون ضمان 10ك | طفي ميزة مراجعة متابعين طافيه قبل الطلب 🆚","rate":"2.30","min":100,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13737,"name":"متابعين انستقرام جودة عالية بدون ضمان | 500ك 💎","rate":"8.73","min":50,"max":100000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13741,"name":"متابعين انستقرام بدون ضمان 5ك 🎭","rate":"8.60","min":10,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13746,"name":"متابعين انستقرام بدون ضمان 50ك باليوم ✨","rate":"1.15","min":50,"max":100000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13759,"name":"متابعين انستقرام جودة عالية جداً | بدون تعويض ثبات عالي | 100ك 💎","rate":"8.60","min":50,"max":10000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13820,"name":"متابعين انستقرام جودة عالية جداً | ثابت | 500ك 🦊 (طفي ميزة مراجعة متابعين قبل الطلب)","rate":"10.58","min":10,"max":50000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":13907,"name":"متابعين انستقرام جودة عالية جداً بدون تعويض 10م (تعمل مع ميزة مراجعة متابعين) 🫅🏻","rate":"8.38","min":50,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":14526,"name":"متابعين انستقرام جودة عالية جداً |  تعويض تلقائي 30 يوم ♻️ | فوري 500ك (طفي ميزة مراجعة متابعين قبل الطلب) 🏆","rate":"7.78","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":14637,"name":"متابعين انستقرام جودة عالية | بدون تعويض | تعمل بدون اطفاء زر مراجعة متابعين | 500ك 💃","rate":"4.77","min":10,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":14905,"name":"متابعين انستقرام جودة عالية | بدون تعويض 🌟 تعمل بدون اطفاء زر مراجعة متابعين 💯","rate":"0.59","min":100,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":14968,"name":"متابعين انستقرام جودة عالية | 10ك 🧿 (طفي ميزة مراجعة متابعين قبل الطلب)","rate":"0.97","min":50,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":15389,"name":"متابعين انستقرام | بدون ضمان | 100ك باليوم 🏆","rate":"2.42","min":50,"max":1000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":15396,"name":"متابعين انستقرام جودة عالية | تحديث جديد | بدون تعويض | 100ك 💎","rate":"7.78","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":15398,"name":"متابعين انستقرام جودة عالية | تحديث جديد | تعويض تلقائي 30 يوم ♻️ | 100ك 💎","rate":"7.92","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":15405,"name":"متابعين انستقرام جودة عالية | بدون تعويض | 100ك ✨","rate":"7.13","min":50,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16260,"name":"متابعين انستقرام جودة عالية | فوري | بدون تعويض | 500ك 🍓","rate":"4.14","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16283,"name":"متابعين انستقرام جودة عالية | نزول 10% | بدون تعويض | 500ك 🉑","rate":"7.71","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16298,"name":"متابعين انستقرام جودة عالية | نزول قليل 5-10% | بدون تعويض | 5ك 🧛","rate":"5.52","min":50,"max":5000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16303,"name":"متابعين انستقرام | نزول قليل | بدون تعويض | 10ك 🍼","rate":"2.19","min":500,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16438,"name":"متابعين انستقرام جودة عالية | فوري | بدون تعويض | 100ك 🪩","rate":"5.87","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16441,"name":"متابعين انستقرام جودة عالية | فوري | تعويض تلقائي 365 يوم ♻️ | 500ك 🔋","rate":"6.67","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16450,"name":"متابعين انستقرام جودة عالية | نزول قليل | بدون تعويض | 10ك 🥇","rate":"0.87","min":100,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16497,"name":"متابعين انستقرام جودة عالية | نزول قليل | بدون تعويض | برو ماكس 10ك 🥇","rate":"1.73","min":100,"max":50000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16560,"name":"متابعين انستقرام جودة عالية | ثابت | فوري | بدون تعويض | 500ك 🦊","rate":"2.12","min":50,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16580,"name":"متابعين انستقرام | فوري | بدون تعويض | 100ك 🍇","rate":"0.87","min":100,"max":50000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16666,"name":"متابعين انستقرام | hiatus | بدون تعويض | 10ك 🐹","rate":"0.87","min":100,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16816,"name":"متابعين انستقرام جودة عالية | بدون تعويض | 10ك 🫅","rate":"12.65","min":10,"max":50000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16844,"name":"متابعين انستقرام | فوري | بدون تعويض | 50ك 🍇","rate":"0.92","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16857,"name":"متابعين انستقرام | 10ك 🫦","rate":"0.87","min":100,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16868,"name":"متابعين انستقرام جودة عالية | ثابت | بدون تعويض | 100ك 👑","rate":"1.38","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17260,"name":"متابعين انستقرام جودة عالية | ثابت | بدون تعويض | 10ك 👑","rate":"0.83","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16959,"name":"متابعين انستقرام جودة عالية | ثابت | تعويض تلقائي 30 يوم ✳️ | 100ك 👑","rate":"2.07","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17267,"name":"متابعين انستقرام جودة عالية | ثابت | تعويض تلقائي 30 يوم ✳️ | 10ك 👑","rate":"1.00","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16960,"name":"متابعين انستقرام جودة عالية | ثابت | تعويض تلقائي 365 يوم ✳️ | 100ك 👑","rate":"2.76","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17270,"name":"متابعين انستقرام جودة عالية | ثابت | تعويض تلقائي 365 يوم ✳️ | 10ك 👑","rate":"1.65","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16900,"name":"متابعين انستقرام | الارخص | بدون تعويض | 10ك 🥇","rate":"0.59","min":100,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16905,"name":"متابعين انستقرام الارخص | بدون تعويض | 10ك 🗿","rate":"0.92","min":100,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16957,"name":"متابعين انستقرام | فوري | 100ك 💃","rate":"0.92","min":100,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16985,"name":"متابعين انستقرام جودة متوسطه | بدون تعويض | 500ك 🦊","rate":"0.92","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16987,"name":"متابعين انستقرام جودة متوسطه | تعويض تلقائي 30 يوم 🔁 | 500ك 🦊","rate":"1.71","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":16993,"name":"متابعين انستقرام جودة عالية | ثابت | الارخص | 500ك 🟪","rate":"1.00","min":50,"max":100000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17061,"name":"متابعين انستقرام جودة عالية | فوري | 100ك 🏎️","rate":"0.92","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17168,"name":"متابعين انستقرام | فوري | بدون تعويض | 10ك 🧲","rate":"0.42","min":100,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17238,"name":"متابعين انستقرام جودة عالية | نزول قليل | 10ك 💅","rate":"0.63","min":100,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17242,"name":"متابعين انستقرام | الارخص | 10ك 🐭","rate":"0.35","min":200,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17255,"name":"متابعين انستقرام | الارخص | بدون تعويض | 10ك 🌠","rate":"0.55","min":100,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17280,"name":"متابعين انستقرام جودة عالية | بدون تعويض | 10ك 🧩","rate":"0.40","min":10,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17298,"name":"متابعين انستقرام جودة عالية | 500ك 🔷","rate":"0.53","min":100,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17308,"name":"متابعين انستقرام جودة عالية | 10ك 🍭","rate":"0.59","min":100,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17332,"name":"متابعين انستقرام جودة عالية | 10ك 🏖️","rate":"0.51","min":100,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17339,"name":"متابعين انستقرام جودة عالية | 10ك 🎄","rate":"0.59","min":100,"max":100000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17344,"name":"متابعين انستقرام جودة عالية | جديده | 10ك 🍇","rate":"0.59","min":100,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17382,"name":"متابعين انستقرام جودة عالية | بطيئه | 10ك الارخص 🐰","rate":"0.42","min":100,"max":500000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17391,"name":"متابعين انستقرام | 10ك 💅","rate":"0.29","min":100,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17398,"name":"متابعين انستقرام جودة عالية | الارخص | 500ك 🟪","rate":"0.44","min":100,"max":100000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17429,"name":"متابعين انستقرام جودة عالية | الارخص | 100ك 🧩","rate":"0.53","min":100,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17436,"name":"متابعين انستقرام | الارخص | 10ك 🎩","rate":"0.29","min":1000,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17439,"name":"متابعين انستقرام جديدة | 10ك 🎄","rate":"0.23","min":50,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17458,"name":"متابعين انستقرام جودة عالية | ثابت | fouri | 500ك 🦊","rate":"0.66","min":100,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17461,"name":"متابعين انستقرام جودة عالية | فوري | 50ك 🚲","rate":"0.43","min":100,"max":50000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17479,"name":"متابعين انستقرام جودة عالية | ثابت | بدون تعويض | 1 مليون 🐑","rate":"0.68","min":100,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17484,"name":"متابعين انستقرام جودة عالية | 10ك 🏆","rate":"0.34","min":100,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17486,"name":"متابعين انستقرام جودة عالية | تحديث جديد | بدون تعويض | 5ك 💎","rate":"2.07","min":50,"max":5000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17489,"name":"متابعين انستقرام جودة عالية | تحديث جديد | بدون تعويض | 100ك 💎","rate":"2.30","min":50,"max":100000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17493,"name":"متابعين انستقرام جودة عالية | تحديث جديد | بدون تعويض | 500ك 💪","rate":"0.53","min":100,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17533,"name":"متابعين انستقرام جودة عالية | ثابت | تعويض تلقائي 365 يوم 🔁 | 500ك 🦊","rate":"1.37","min":100,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17563,"name":"متابعين انستقرام جودة عالية | ثابت | تعويض تلقائي 30 يوم 🔁 | 500ك 🦊","rate":"1.00","min":100,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17539,"name":"متابعين انستقرام جودة عالية | 500ك 🍁","rate":"0.35","min":100,"max":1000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17552,"name":"متابعين انستقرام جودة عالية | 10ك 🍓","rate":"0.35","min":50,"max":10000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17586,"name":"متابعين انستقرام جودة عالية | ثابت | 100ك 🐮","rate":"0.46","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"},{"service":17587,"name":"متابعين انستقرام جودة عالية | ثابت | تعويض تلقائي 365 يوم | 100ك 🐮","rate":"0.92","min":50,"max":5000000,"category":"انستقرام | متابعين طوارئ 🚨"}]}};

let currentService = null, currentTab = 'all', themePanelOpen = false;
let currentTheme = localStorage.getItem('ali_theme') || 'gold';
let currentUser = null, currentUserData = null, allUsersCache = {}, userListener = null;
let kd1sServicesCache = [];

// ===== kd1s API =====
async function kd1sRequest(params) {
  const body = new URLSearchParams({ key: KD1S_API_KEY, ...params });
  const bodyStr = body.toString();

  const attempts = [
    async () => {
      const r = await fetch('/.netlify/functions/kd1s', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: bodyStr
      });
      return await r.json();
    },
    async () => {
      const url = 'https://api.allorigins.win/raw?url=' + encodeURIComponent(KD1S_URL + '?' + bodyStr);
      const r = await fetch(url);
      return await r.json();
    },
    async () => {
      const r = await fetch('https://corsproxy.io/?' + encodeURIComponent(KD1S_URL), {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: bodyStr
      });
      return await r.json();
    },
    async () => {
      const r = await fetch('https://thingproxy.freeboard.io/fetch/' + KD1S_URL, {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: bodyStr
      });
      return await r.json();
    },
    async () => {
      const r = await fetch('https://cors-anywhere.herokuapp.com/' + KD1S_URL, {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded', 'X-Requested-With': 'XMLHttpRequest' },
        body: bodyStr
      });
      return await r.json();
    },
    async () => {
      const r = await fetch(KD1S_URL, {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: bodyStr
      });
      return await r.json();
    }
  ];

  for (let i = 0; i < attempts.length; i++) {
    try {
      const data = await attempts[i]();
      if (data && !data.error_message && (Array.isArray(data) || data.order || data.balance !== undefined || data.status)) {
        console.log('✅ proxy ' + (i+1) + ' worked');
        return data;
      }
    } catch(e) { console.log('❌ proxy ' + (i+1) + ' failed:', e.message); }
  }
  return {};
}

// جلب الخدمات - من البيانات الثابتة
async function fetchKd1sServices() {
  const all = [];
  for (const platform of Object.values(STATIC_SERVICES)) {
    for (const services of Object.values(platform)) {
      all.push(...services);
    }
  }
  kd1sServicesCache = all;
  return all;
}

// تحميل الخدمات حسب الفئة
window.loadKd1sServices = async function() {
  const cat = document.getElementById('categorySelect').value;
  const cards = document.getElementById('serviceCards');
  document.getElementById('serviceDesc').classList.remove('active');
  currentService = null; updateCost();

  if (!cat) { cards.innerHTML = `<div style="text-align:center;color:var(--gray);font-size:13px;padding:20px" data-lang="select_cat_first_msg">${LANGUAGES[currentLanguage].select_cat_first_msg}</div>`; return; }

  cards.innerHTML = '<div style="text-align:center;color:var(--gray);font-size:13px;padding:20px">⏳ loading...</div>';

  if (kd1sServicesCache.length === 0) await fetchKd1sServices();

  const platformData = STATIC_SERVICES[cat] || {};
  const allServices = Object.values(platformData).flat();
  const filtered = allServices;

  if (!filtered.length) {
    cards.innerHTML = '<div style="text-align:center;color:var(--gray);font-size:13px;padding:20px">No services found</div>';
    return;
  }

  const platformData2 = STATIC_SERVICES[cat] || {};
  let html = '';
  for (const [subCat, services] of Object.entries(platformData2)) {
    html += `<div style="font-size:12px;font-weight:900;color:var(--accent);padding:10px 4px 6px;border-bottom:1px solid var(--card-border);margin-bottom:8px;margin-top:10px">${subCat}</div>`;
    html += services.map(s => {
      const displayRate = (parseFloat(s.rate||0) * 1.3).toFixed(3);
      return `<div class="service-card" id="card-${s.service}" onclick="selectKd1sService(${s.service})" style="background:var(--dark2);border:1px solid var(--card-border);border-radius:14px;padding:14px 16px;cursor:pointer;transition:all 0.25s;display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:8px">
        <div style="flex:1">
          <div style="font-size:12px;font-weight:700;color:var(--white);margin-bottom:4px;line-height:1.5">${s.name}</div>
          <div style="font-size:10px;color:var(--gray)">⚡ ${displayRate}/1000 · Min: ${parseInt(s.min||0).toLocaleString()} · Max: ${parseInt(s.max||0).toLocaleString()}</div>
        </div>
        <div style="text-align:center;min-width:65px">
          <div style="font-size:15px;font-weight:900;color:var(--accent)">$${displayRate}</div>
          <div style="font-size:10px;color:var(--gray)">/ 1000</div>
        </div>
      </div>`;
    }).join('');
  }
  cards.innerHTML = html;
};

window.selectKd1sService = function(serviceId) {
  document.querySelectorAll('.service-card').forEach(c => { c.style.border='1px solid var(--card-border)'; c.style.background='var(--dark2)'; });
  const sel = document.getElementById('card-' + serviceId);
  if (sel) { sel.style.border='1px solid var(--accent)'; sel.style.background='var(--glow2)'; }

  currentService = kd1sServicesCache.find(s => s.service == serviceId);
  if (!currentService) return;

  const desc = document.getElementById('serviceDesc');
  desc.classList.add('active');
  const markedRate = (parseFloat(currentService.rate||0) * 1.3).toFixed(4);
  
  if (currentLanguage === 'ar') {
    desc.innerHTML = `<div>
      <strong>${currentService.name}</strong><br>
      الحد الأدنى: ${parseInt(currentService.min||0).toLocaleString()}<br>
      الحد الأقصى: ${parseInt(currentService.max||0).toLocaleString()}<br>
      السعر: $${markedRate} لكل 1000
    </div>`;
    document.getElementById('quantityHint').textContent = `الحد الأدنى: ${parseInt(currentService.min||0).toLocaleString()} — الحد الأقصى: ${parseInt(currentService.max||0).toLocaleString()}`;
  } else if (currentLanguage === 'ku') {
    desc.innerHTML = `<div>
      <strong>${currentService.name}</strong><br>
      کەمترین بڕ: ${parseInt(currentService.min||0).toLocaleString()}<br>
      زۆرترین بڕ: ${parseInt(currentService.max||0).toLocaleString()}<br>
      نرخ: $${markedRate} بۆ هەر ١٠٠٠ دانە
    </div>`;
    document.getElementById('quantityHint').textContent = `کەمترین: ${parseInt(currentService.min||0).toLocaleString()} — زۆرترین: ${parseInt(currentService.max||0).toLocaleString()}`;
  } else {
    desc.innerHTML = `<div>
      <strong>${currentService.name}</strong><br>
      Min Limit: ${parseInt(currentService.min||0).toLocaleString()}<br>
      Max Limit: ${parseInt(currentService.max||0).toLocaleString()}<br>
      Price: $${markedRate} per 1000
    </div>`;
    document.getElementById('quantityHint').textContent = `Min: ${parseInt(currentService.min||0).toLocaleString()} — Max: ${parseInt(currentService.max||0).toLocaleString()}`;
  }

  document.getElementById('quantityInput').min = currentService.min;
  document.getElementById('quantityInput').max = currentService.max;
  updateCost();
};

window.updateCost = function() {
  const qty = parseInt(document.getElementById('quantityInput').value) || 0;
  const cost = currentService && qty > 0 ? (qty / 1000) * parseFloat(currentService.rate || 0) * 1.3 : 0;
  document.getElementById('costDisplay').textContent = cost.toFixed(4);
};

// إرسال الطلب لـ kd1s
window.submitOrder = async function() {
  if (!currentUser || !currentUserData) return;
  const link = document.getElementById('linkInput').value.trim();
  const qty = parseInt(document.getElementById('quantityInput').value);
  const btn = document.getElementById('submitBtn');

  if (!currentService) return alert(currentLanguage === 'en' ? '⚠️ Please select a service' : '⚠️ الرجاء اختيار الخدمة');
  if (!link) return alert(currentLanguage === 'en' ? '⚠️ Please enter the link' : '⚠️ الرجاء إدخال الرابط');
  if (!qty || qty < parseInt(currentService.min)) return alert(currentLanguage === 'en' ? `⚠️ Min limit is ${parseInt(currentService.min).toLocaleString()}` : `⚠️ الحد الأدنى ${parseInt(currentService.min).toLocaleString()}`);
  if (qty > parseInt(currentService.max)) return alert(currentLanguage === 'en' ? `⚠️ Max limit is ${parseInt(currentService.max).toLocaleString()}` : `⚠️ الحد الأقصى ${parseInt(currentService.max).toLocaleString()}`);

  const originalCost = (qty / 1000) * parseFloat(currentService.rate || 0);
  const cost = originalCost * 1.3;

  const bal = parseFloat(currentUserData.balance || 0);
  if (bal < cost) return alert(currentLanguage === 'en' ? `⚠️ Low Balance ($${bal.toFixed(3)})` : `⚠️ رصيدك غير كافٍ ($${bal.toFixed(3)})`);

  btn.disabled = true; btn.textContent = currentLanguage === 'en' ? '⏳ Sending to kd1s...' : '⏳ جاري الإرسال لـ kd1s...';

  try {
    const kd1sRes = await kd1sRequest({
      action: 'add',
      service: currentService.service,
      link: link,
      quantity: qty
    });

    if (kd1sRes.error) {
      alert('❌ Error: ' + kd1sRes.error);
      btn.disabled = false; btn.textContent = LANGUAGES[currentLanguage].submit_order_btn;
      return;
    }

    const kd1sOrderId = kd1sRes.order;
    const orderId = 'KD-' + kd1sOrderId;

    const newBal = parseFloat((bal - cost).toFixed(4));
    const order = {
      id: orderId,
      kd1sId: kd1sOrderId,
      service: currentService.name,
      serviceId: currentService.service,
      link, qty,
      cost: cost.toFixed(4),
      status: 'قيد المعالجة',
      date: new Date().toLocaleDateString('ar'),
      timestamp: Date.now()
    };

    await update(ref(db, `users/${currentUser}`), {
      balance: newBal,
      [`orders/${orderId}`]: order
    });

    // إشعار تلجرام
    const msg = `🆕 طلب جديد - علي ستور\n━━━━━━━━━━━━\n👤 ${currentUserData.name} (@${currentUser})\n📦 رقم kd1s: ${kd1sOrderId}\n⚙️ ${currentService.name}\n🔗 ${link}\n🔢 ${qty.toLocaleString()}\n💰 $${cost.toFixed(4)}\n━━━━━━━━━━━━`;
    fetch(`https://api.telegram.org/bot${TG_BOT_TOKEN}/sendMessage`, { method:'POST', headers:{'Content-Type':'application/json'}, body:JSON.stringify({chat_id:TG_CHAT_ID,text:msg}) }).catch(()=>{});

    document.getElementById('linkInput').value='';
    document.getElementById('quantityInput').value='';
    document.getElementById('serviceDesc').classList.remove('active');
    document.getElementById('costDisplay').textContent='0.00';
    document.getElementById('categorySelect').value='';
    document.getElementById('serviceCards').innerHTML=`<div style="text-align:center;color:var(--gray);font-size:13px;padding:20px" data-lang="select_cat_first_msg">${LANGUAGES[currentLanguage].select_cat_first_msg}</div>`;
    currentService=null;

    if (currentLanguage === 'en') {
      document.getElementById('modalText').textContent = `Order ID: ${orderId}\nService: ${order.service}\nQuantity: ${qty.toLocaleString()}\nCost: $${cost.toFixed(4)}\n\n✅ Sent directly to kd1s!`;
    } else {
      document.getElementById('modalText').textContent = `رقم الطلب: ${orderId}\nالخدمة: ${order.service}\nالكمية: ${qty.toLocaleString()}\nالتكلفة: $${cost.toFixed(4)}\n\n✅ تم الإرسال مباشرة لـ kd1s`;
    }
    document.getElementById('successModal').classList.add('show');

  } catch(e) {
    alert('❌ Error: ' + e.message);
  }
  btn.disabled=false; btn.textContent=LANGUAGES[currentLanguage].submit_order_btn;
};

// ثيمات التطبيق
window.setTheme = function(theme, el) {
  currentTheme=theme; localStorage.setItem('ali_theme',theme);
  if(theme==='gold') document.body.removeAttribute('data-theme');
  else document.body.setAttribute('data-theme',theme);
  document.querySelectorAll('.login-theme-dot,.tp-circle').forEach(d=>d.classList.remove('active'));
  if(el){ if(el.classList.contains('tp-dot')) el.querySelector('.tp-circle').classList.add('active'); else el.classList.add('active'); }
  document.querySelectorAll(`.login-theme-dot[data-theme="${theme}"]`).forEach(d=>d.classList.add('active'));
  document.querySelectorAll('.tp-dot').forEach(d=>{ if((d.getAttribute('onclick')||'').includes(`'${theme}'`)) d.querySelector('.tp-circle').classList.add('active'); });
};
setTheme(currentTheme,null);
window.toggleThemePanel=function(){ themePanelOpen=!themePanelOpen; document.getElementById('themePanel').classList.toggle('open',themePanelOpen); };
document.addEventListener('click',e=>{ if(themePanelOpen&&!document.getElementById('themePanel').contains(e.target)&&!e.target.closest('.header-icon-btn')){ themePanelOpen=false; document.getElementById('themePanel').classList.remove('open'); } });

// المصادقة والدخول
window.switchAuthTab=function(tab){ document.getElementById('loginForm').style.display=tab==='login'?'block':'none'; document.getElementById('registerForm').style.display=tab==='register'?'block':'none'; document.getElementById('tabLogin').classList.toggle('active',tab==='login'); document.getElementById('tabRegister').classList.toggle('active',tab==='register'); };

window.doLogin=async function(){
  const u=document.getElementById('loginUser').value.trim().toLowerCase();
  const p=document.getElementById('loginPass').value;
  const err=document.getElementById('loginErr'); const btn=document.getElementById('loginBtn');
  err.classList.remove('show'); btn.disabled=true; btn.textContent='⏳ login...';
  if(u===ADMIN_USERNAME.toLowerCase()&&p===ADMIN_PASSWORD){ localStorage.setItem('ali_session','__admin__'); showAdminPanel(); btn.disabled=false; btn.textContent='🚀'; return; }
  try{
    const snap=await get(ref(db,`users/${u}`));
    if(!snap.exists()||snap.val().password!==p){ err.classList.add('show'); }
    else{ localStorage.setItem('ali_session',u); currentUser=u; showMainApp(); }
  }catch(e){ showToast('❌ Connection Error'); }
  btn.disabled=false; btn.textContent=LANGUAGES[currentLanguage].login_btn;
};

window.doRegister=async function(){
  const name=document.getElementById('regName').value.trim();
  const u=document.getElementById('regUser').value.trim().toLowerCase();
  const p=document.getElementById('regPass').value; const p2=document.getElementById('regPass2').value;
  const err=document.getElementById('regErr'); const btn=document.getElementById('regBtn');
  const showErr=msg=>{err.textContent=msg;err.classList.add('show');}; err.classList.remove('show');
  if(!name||!u||!p) return showErr('❌ Please complete all fields / تکایە هەموو خانەکان پربکەوە');
  if(!/^[a-z0-9_]+$/.test(u)) return showErr('❌ English letters and numbers only / تەنها پیت و ژمارەی ئینگلیزی');
  if(u.length<3) return showErr('❌ Username too short / ناوی بەکارهێنەر زۆر کورتە');
  if(p.length<6) return showErr('❌ Password min 6 chars / وشەی تێپەڕ کەمتر نەبێت لە ٦ پیت');
  if(p!==p2) return showErr('❌ Passwords match error / وشەی تێپەڕ یەکناگرێتەوە');
  if(u===ADMIN_USERNAME.toLowerCase()) return showErr('❌ Reserved username');
  btn.disabled=true; btn.textContent='⏳ sending...';
  try{
    const snap=await get(ref(db,`users/${u}`));
    if(snap.exists()){ showErr('❌ Username exists / ناوی بەکارهێنەر پێشتر تۆمارکراوە'); btn.disabled=false; btn.textContent=LANGUAGES[currentLanguage].register_btn; return; }
    await set(ref(db,`users/${u}`),{name,username:u,password:p,balance:0,joinDate:new Date().toLocaleDateString('ar'),joinTimestamp:Date.now()});
    fetch(`https://api.telegram.org/bot${TG_BOT_TOKEN}/sendMessage`,{
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body:JSON.stringify({chat_id:TG_CHAT_ID,text:`🆕 مستخدم جديد - علي ستور\n━━━━━━━━━━━━\n👤 ${name}\n🔐 @${u}\n⏰ ${new Date().toLocaleString('ar')}`})
    }).catch(()=>{});
    showToast(currentLanguage === 'en' ? '✅ Account created! Login now' : '✅ تم إنشاء الحساب! سجل دخولك الآن');
    switchAuthTab('login');
    document.getElementById('loginUser').value=u; document.getElementById('loginPass').value='';
  }catch(e){ showErr('❌ Connection Error'); }
  btn.disabled=false; btn.textContent=LANGUAGES[currentLanguage].register_btn;
};

window.doLogout=function(){
  if(userListener){userListener();userListener=null;}
  stopOrderChecker();
  currentUser=null;currentUserData=null;
  localStorage.removeItem('ali_session');
  document.getElementById('mainApp').style.display='none';
  document.getElementById('adminPanel').style.display='none';
  document.getElementById('authScreen').classList.add('active');
  document.getElementById('loginUser').value=''; document.getElementById('loginPass').value='';
};

function showAdminPanel(){ document.getElementById('authScreen').classList.remove('active'); document.getElementById('mainApp').style.display='none'; document.getElementById('adminPanel').style.display='block'; loadAdminData(); }
function showMainApp(){ 
  document.getElementById('authScreen').classList.remove('active'); 
  document.getElementById('adminPanel').style.display='none'; 
  document.getElementById('mainApp').style.display='block'; 
  listenToUser(currentUser); 
  fetchKd1sServices(); 
  startOrderChecker(); 
  autoUpdatePrices(); 
  switchLanguage(currentLanguage, null);
}

function listenToUser(username){
  if(userListener) userListener();
  userListener=onValue(ref(db,`users/${username}`),snap=>{ if(!snap.exists()) return; currentUserData=snap.val(); updateDisplay(); });
}

function updateDisplay(){
  if(!currentUserData) return;
  const bal=parseFloat(currentUserData.balance||0);
  document.getElementById('balanceDisplay').textContent=bal.toFixed(3);
  document.getElementById('headerUsername').textContent='👤 '+currentUserData.name;
  const mu=document.getElementById('myUsername'); if(mu) mu.textContent=currentUser;
  const orders=currentUserData.orders?Object.values(currentUserData.orders):[];
  document.getElementById('completedOrders').textContent=orders.filter(o=>o.status==='مكتمل').length;
  const warn=document.getElementById('balWarn'); if(warn) warn.classList.toggle('show',bal<5);
  renderOrders();
}

function loadAdminData(){
  onValue(ref(db,'users'),snap=>{ allUsersCache=snap.exists()?snap.val():{}; renderAdminStats(); filterAdminUsers(); });
}

function renderAdminStats(){
  const keys=Object.keys(allUsersCache); let totalOrders=0,totalBalance=0;
  keys.forEach(k=>{ const orders=allUsersCache[k].orders?Object.values(allUsersCache[k].orders):[]; totalOrders+=orders.length; totalBalance+=parseFloat(allUsersCache[k].balance||0); });
  document.getElementById('adminTotalUsers').textContent=keys.length;
  document.getElementById('adminTotalOrders').textContent=totalOrders;
  document.getElementById('adminTotalBalance').textContent='$'+totalBalance.toFixed(2);
}

window.filterAdminUsers=function(){
  const search=(document.getElementById('adminSearch').value||'').toLowerCase();
  const list=document.getElementById('adminUsersList');
  const keys=Object.keys(allUsersCache).filter(k=>k.includes(search)||(allUsersCache[k].name||'').toLowerCase().includes(search));
  if(!keys.length){list.innerHTML='<div style="text-align:center;color:var(--gray);padding:40px">لا يوجد مستخدمين بعد</div>';return;}
  keys.sort((a,b)=>(allUsersCache[b].joinTimestamp||0)-(allUsersCache[a].joinTimestamp||0));
  list.innerHTML=keys.map(k=>{
    const u=allUsersCache[k]; const orders=u.orders?Object.values(u.orders):[]; const done=orders.filter(o=>o.status==='مكتمل').length;
    return `<div class="user-card">
      <div class="user-card-header">
        <div><div class="user-name">👤 ${u.name}</div><div style="font-size:11px;color:var(--gray);margin-top:2px">@${u.username} · ${u.joinDate}</div></div>
        <div class="user-balance-badge">💰 $${parseFloat(u.balance||0).toFixed(3)}</div>
      </div>
      <div class="user-meta">📦 الطلبات: ${orders.length} | ✅ مكتملة: ${done} | ⏳ معالجة: ${orders.length-done}</div>
      <div class="balance-controls">
        <input class="balance-input" id="balInp_${k}" type="number" placeholder="المبلغ $" min="0.5" step="0.5">
        <button class="btn-add" onclick="adjustBalance('${k}','add')">➕ شحن</button>
        <button class="btn-sub" onclick="adjustBalance('${k}','sub')">➖ خصم</button>
      </div>
      ${orders.length?`<button class="user-orders-toggle" id="ordBtn_${k}" onclick="toggleUserOrders('${k}')">📋 عرض الطلبات (${orders.length})</button>
      <div class="user-orders-list" id="ordList_${k}">
        ${orders.slice().reverse().map(o=>`<div class="mini-order">
          <span style="color:var(--accent);font-weight:700">${o.id}</span>${o.kd1sId?` (kd1s: ${o.kd1sId})`:''} · ${o.date}<br>
          <strong>${o.service}</strong><br>
          الكمية: ${(o.qty||0).toLocaleString()} · التكلفة: $${o.cost}<br>
          <span style="${o.status==='مكتمل'?'color:#2ecc71':'color:var(--accent)'}">${o.status==='مكتمل'?'✅ مكتمل':'⏳ '+o.status}</span>
        </div>`).join('')}
      </div>`:'<div style="font-size:12px;color:var(--gray);margin-top:8px;text-align:center">لا يوجد طلبات بعد</div>'}
    </div>`;
  }).join('');
};

window.adjustBalance=async function(username,action){
  const inp=document.getElementById('balInp_'+username); const amount=parseFloat(inp.value);
  if(!amount||amount<=0) return showToast('❌ أدخل مبلغاً صحيحاً');
  const snap=await get(ref(db,`users/${username}/balance`)); let bal=parseFloat(snap.val()||0);
  if(action==='add'){bal+=amount;showToast(`✅ تم شحن $${amount.toFixed(2)} لـ ${allUsersCache[username].name}`);}
  else{if(amount>bal) return showToast('❌ الرصيد أقل من المبلغ'); bal-=amount; showToast(`✅ تم خصم $${amount.toFixed(2)} من ${allUsersCache[username].name}`);}
  await update(ref(db,`users/${username}`),{balance:parseFloat(bal.toFixed(4))});
  inp.value='';
};

window.toggleUserOrders=function(k){
  const el=document.getElementById('ordList_'+k); const btn=document.getElementById('ordBtn_'+k);
  const open=el.style.display==='block'; el.style.display=open?'none':'block';
  const cnt=allUsersCache[k].orders?Object.keys(allUsersCache[k].orders).length:0;
  btn.textContent=open?`📋 عرض الطلبات (${cnt})`:'🔼 إخفاء الطلبات';
};

window.showPage=function(page){
  ['homePage','ordersPage','chargePage','supportPage'].forEach(id=>{
    const el = document.getElementById(id);
    if(el) el.style.display='none';
  });
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  
  if(page==='home'){
    document.getElementById('homePage').style.display='block';
    document.getElementById('nav-home').classList.add('active');
  }
  else if(page==='orders'){
    document.getElementById('ordersPage').style.display='block';
    document.getElementById('nav-orders').classList.add('active');
    renderOrders();
    checkOrderStatuses();
  }
  else if(page==='charge'){
    document.getElementById('chargePage').style.display='block';
    document.getElementById('nav-charge').classList.add('active');
  }
  else if(page==='support'){
    document.getElementById('supportPage').style.display='block';
    document.getElementById('nav-support').classList.add('active');
    resetBotChat();
  }
};

window.openTelegram=()=>window.open('https://t.me/e530a','_blank');
let supportOpen=false;
window.toggleSupport=window.openSupport=function(){ supportOpen=!supportOpen; const m=document.getElementById('supportMenu'); const f=document.getElementById('supportFab'); m.style.display=supportOpen?'flex':'none'; f.style.transform=supportOpen?'rotate(45deg)':'rotate(0)'; f.style.bottom=supportOpen?'150px':'80px'; m.style.bottom=supportOpen?'150px':'80px'; };
window.closeModal=()=>document.getElementById('successModal').classList.remove('show');

window.switchTab=function(tab){
  currentTab=tab;
  const a=document.getElementById('tabAll'),d=document.getElementById('tabDone');
  if(tab==='all'){
    a.style.cssText='text-align:center;padding:10px;border-radius:12px;cursor:pointer;font-weight:700;font-size:13px;background:linear-gradient(135deg,var(--accent-dark),var(--accent));color:#fff';
    d.style.cssText='text-align:center;padding:10px;border-radius:12px;cursor:pointer;font-weight:700;font-size:13px;background:#1A1A1A;border:1px solid var(--card-border);color:#888';
  } else {
    d.style.cssText='text-align:center;padding:10px;border-radius:12px;cursor:pointer;font-weight:700;font-size:13px;background:linear-gradient(135deg,var(--accent-dark),var(--accent));color:#fff';
    a.style.cssText='text-align:center;padding:10px;border-radius:12px;cursor:pointer;font-weight:700;font-size:13px;background:#1A1A1A;border:1px solid var(--card-border);color:#888';
  }
  renderOrders();
};

function renderOrders(){
  const list=document.getElementById('ordersList'); if(!list||!currentUserData) return;
  const orders=currentUserData.orders?Object.values(currentUserData.orders).sort((a,b)=>(b.timestamp||0)-(a.timestamp||0)):[];
  const filtered=currentTab==='done'?orders.filter(o=>o.status==='مكتمل'):orders;
  
  if(!filtered.length){
    const msgKey = currentTab==='done' ? 'empty_done_orders_msg' : 'empty_orders_msg';
    list.innerHTML=`<div class="orders-empty"><div class="empty-icon">${currentTab==='done'?'🏆':'📭'}</div><p>${LANGUAGES[currentLanguage][msgKey]}</p></div>`;
    return;
  }
  
  list.innerHTML=filtered.map(o=>{
    const estimate = estimateCompletion(o.qty||0, o.rate||0);
    const statusText = o.status === 'مكتمل' ? (currentLanguage === 'en' ? 'Completed' : 'مكتمل') : o.status;
    return `<div class="order-card">
    <div class="order-card-header">
      <span class="order-id">${o.id} · ${o.date}</span>
      <span class="order-status" style="${o.status==='مكتمل'?'background:rgba(39,174,96,0.15);color:#2ecc71':''}">${o.status==='مكتمل'?'✅ ' + statusText:'⏳ ' + statusText}</span>
    </div>
    <div class="order-service">${o.service}</div>
    <div class="order-details">${currentLanguage === 'en' ? 'Quantity' : 'الكمية'}: ${(o.qty||0).toLocaleString()} · ${currentLanguage === 'en' ? 'Cost' : 'التكلفة'}: $${o.cost}</div>
    <div class="order-details" style="margin-top:4px;color:var(--accent-light);font-size:11px">${LANGUAGES[currentLanguage].est_completion_prefix} ${estimate}</div>
    <div class="order-details" style="margin-top:4px;word-break:break-all;font-size:11px">${o.link}</div>
  </div>`;
  }).join('');
}

function showToast(msg){ const t=document.createElement('div'); t.className='notify-toast'; t.textContent=msg; document.body.appendChild(t); setTimeout(()=>t.remove(),2800); }
window.showToast=showToast;

// نسخ رقم الشحن
window.copyNumber = function(num, el) {
  navigator.clipboard.writeText(num).then(() => {
    const orig = el.querySelector('div:last-child').textContent;
    el.querySelector('div:last-child').textContent = '✅ Copied!';
    setTimeout(() => el.querySelector('div:last-child').textContent = orig, 1500);
  });
};
window.copyZain = function() { copyNumber('07829124648', document.querySelector('[onclick*="copyZain"]')); };

// تحديث الأسعار تلقائياً كل 24 ساعة
async function autoUpdatePrices() {
  const lastUpdate = localStorage.getItem('ali_prices_updated');
  const now = Date.now();
  if (lastUpdate && (now - parseInt(lastUpdate)) < 86400000) return;
  try {
    const data = await kd1sRequest({ action: 'services' });
    if (!Array.isArray(data) || !data.length) return;
    kd1sServicesCache = data;
    localStorage.setItem('ali_prices_updated', now.toString());
    console.log('✅ Prices updated automatically');
  } catch(e) { console.log('price update failed:', e); }
}

// حساب المدة المتوقعة للخدمات
function estimateCompletion(qty, rate) {
  const hours = Math.max(1, Math.ceil(qty / 1000));
  if (hours < 24) {
    return currentLanguage === 'en' ? `~${hours} Hours` : `~${hours} ساعة`;
  }
  const days = Math.ceil(hours / 24);
  return currentLanguage === 'en' ? `~${days} Days` : `~${days} يوم`;
}

// قاعدة بيانات الأسئلة الذكية الفورية مقسمة حسب اللغات الثلاث
const BOT_DATA = {
  ar: {
    questions: [
      { text: "كيف أشحن رصيدي؟ 💰", q: "كيف اشحن" },
      { text: "لماذا طلبي متأخر؟ ⏳", q: "الطلب ما اكتمل" },
      { text: "ما هو الحد الأدنى للشحن؟ 💳", q: "الحد الادنى للشحن" },
      { text: "أرسلت رابطاً خاطئاً! 🔗", q: "رابط غلط" }
    ],
    answers: {
      "كيف اشحن": "كيفية الشحن سهلة جداً! 💳\n1️⃣ اذهب إلى صفحة 'شحن الرصيد' من الشريط السفلي.\n2️⃣ انسخ رقم المحفظة (زين كاش أو ماستر كارد).\n3️⃣ بعد إرسال الأموال، خذ لقطة شاشة للإيصال وأرسلها مع اسم مستخدمك إلى الدعم الفني لتفعيل الرصيد فوراً.",
      "الطلب ما اكتمل": "حالة معالجة الطلبات: ⏳\nمتوسط البدء في الخدمات يستغرق من 5 دقائق إلى ساعة واحدة كحد أقصى. إذا مرّ أكثر من 24 ساعة ولم يبدأ الطلب، يرجى تزويد الدعم برقم الطلب (مثال: KD-XXXXX) ليتم تتبع الإرسال فوراً.",
      "الحد الادنى للشحن": "الحد الأدنى لشحن الرصيد في المتجر هو 5$ فقط. يتم تفعيل رصيدك مباشرة بعد إرسال إيصال التحويل للدعم.",
      "رابط غلط": "في حال أرسلت رابطاً خاطئاً: ⚠️\nيرجى مراسلة الدعم الفني البشري فوراً وتقديم رقم الطلب مع الرابط الصحيح قبل أن يبدأ النظام بمعالجة الطلب ورشقه."
    }
  },
  ku: {
    questions: [
      { text: "چۆن باڵانسەکەم زیاد بکەم؟ 💰", q: "how_deposit" },
      { text: "بۆچی داواکارییەکەم دواکەوتووە؟ ⏳", q: "order_late" },
      { text: "کەمترین بڕی بارکردن چەندە؟ 💳", q: "min_deposit" },
      { text: "من لینکێکی هەڵەم ناردووە! 🔗", q: "wrong_link" }
    ],
    answers: {
      "how_deposit": "شێوازی بارکردنی باڵانس زۆر ئاسانە! 💳\n1️⃣ بڕۆ بۆ بەشی 'شحن' لە خوارەوە.\n2️⃣ ژمارەی زەین کاش یان ماستەرکارت کۆپی بکە.\n3️⃣ دوای ناردنی پارەکە، وێنەی پسوولەکە و ناوی بەکارهێنەرەکەت بۆ پشتیوانی بنێرە تا باڵانسەکەت بۆ چالاک بکەن.",
      "order_late": "کاتی جێبەجێکردنی داواکارییەکان: ⏳\nزۆربەی خزمەتگوزارییەکان لە نێوان ٥ خولەک بۆ ١ کاتژمێر دەستپێدەکەن. ئەگەر زیاتر لە ٢٤ کاتژمێر تێپەڕی و دەستی پێنەکرد، تکایە ژمارەی داواکارییەکەت بۆ پشتیوانی بنێرە.",
      "min_deposit": "کەمترین بڕی بارکردنی باڵانس لە عەلی ستۆر تەنها ٥ دۆلارە. باڵانسەکەت ڕاستەوخۆ دوای ناردنی پسوولە چالاک دەبێت.",
      "wrong_link": "ئەگەر لینکێکی هەڵەت ناردووە: ⚠️\nتکایە دەستبەجێ پەیوەندی بە پشتیوانی مرۆیی بکە و ژمارەی داواکارییەکەت لەگەڵ لینکی ڕاست بنێرە پێش ئەوەی سیستم دەست بە جێبەجێکردنی بکات."
    }
  },
  en: {
    questions: [
      { text: "How to add funds? 💰", q: "how_deposit" },
      { text: "Why is my order delayed? ⏳", q: "order_late" },
      { text: "What is the minimum deposit? 💳", q: "min_deposit" },
      { text: "I entered a wrong link! 🔗", q: "wrong_link" }
    ],
    answers: {
      "how_deposit": "Adding funds is very simple! 💳\n1️⃣ Head to the 'Deposit' page from the bottom navigation bar.\n2️⃣ Copy our Zain Cash or Mastercard number.\n3️⃣ Send the transfer and share the receipt screenshot + your username to our support on Telegram or WhatsApp.",
      "order_late": "Order processing times: ⏳\nMost services start within 5 minutes up to 1 hour. If your order has not started after 24 hours, please share your Order ID with live support to trace it immediately.",
      "min_deposit": "The minimum deposit on Ali Store is only $5. Your wallet balance will be credited as soon as we receive your transfer receipt.",
      "wrong_link": "If you provided a wrong link: ⚠️\nPlease contact live human support immediately with your Order ID and the correct link before the system initiates the delivery process."
    }
  }
};

// توليد أزرار الأسئلة التفاعلية الفورية حسب اللغة
function renderQuickQuestions() {
  const container = document.getElementById('quickQuestionsContainer');
  if (!container) return;
  const data = BOT_DATA[currentLanguage] || BOT_DATA.ar;
  
  container.innerHTML = data.questions.map(q => {
    return `<div class="chat-quick-pill" onclick="triggerSmartReply('${q.q}', '${q.text}')">${q.text}</div>`;
  }).join('');
}

// إعادة تصفير المحادثة والترحيب باللغة الصحيحة
function resetBotChat() {
  const chat = document.getElementById('supportChat');
  if (!chat) return;
  chat.innerHTML = `<div style="display:flex; justify-content:flex-start;">
    <div class="chat-bubble bot">${LANGUAGES[currentLanguage].bot_welcome}</div>
  </div>`;
  renderQuickQuestions();
}

// معالجة النقر على سؤال سريع
window.triggerSmartReply = function(questionKey, questionText) {
  appendChatMessage(questionText, 'user');
  
  setTimeout(() => {
    const data = BOT_DATA[currentLanguage] || BOT_DATA.ar;
    const answer = data.answers[questionKey] || LANGUAGES[currentLanguage].unhandled_bot_reply;
    appendChatMessage(answer, 'bot');
  }, 400);
};

// إضافة رسالة في صندوق الدردشة مع تمرير آلي لأسفل المحادثة
function appendChatMessage(text, sender) {
  const chat = document.getElementById('supportChat');
  if (!chat) return;
  
  const bubble = document.createElement('div');
  bubble.style.display = 'flex';
  bubble.style.justifyContent = sender === 'user' ? 'flex-end' : 'flex-start';
  bubble.innerHTML = `<div class="chat-bubble ${sender}">${text.replace(/\n/g, '<br>')}</div>`;
  
  chat.appendChild(bubble);
  chat.scrollTop = chat.scrollHeight;
}

// إرسال رسالة من حقل الإدخال
window.sendSupportMessage = function() {
  const input = document.getElementById('supportInput');
  const msg = input.value.trim();
  if (!msg) return;
  
  appendChatMessage(msg, 'user');
  input.value = '';
  
  setTimeout(() => {
    const data = BOT_DATA[currentLanguage] || BOT_DATA.ar;
    let foundAnswer = null;
    
    // محاكاة مطابقة ذكية للكلمات المفتاحية
    const lowerMsg = msg.toLowerCase();
    for (const [key, answer] of Object.entries(data.answers)) {
      if (lowerMsg.includes(key.toLowerCase()) || key.toLowerCase().includes(lowerMsg)) {
        foundAnswer = answer;
        break;
      }
    }
    
    const reply = foundAnswer || LANGUAGES[currentLanguage].unhandled_bot_reply;
    appendChatMessage(reply, 'bot');
  }, 500);
};

// مدقق حالة الطلب الآلي
let orderCheckerInterval = null;

async function checkOrderStatuses() {
  if (!currentUser || !currentUserData) return;
  const orders = currentUserData.orders ? Object.entries(currentUserData.orders).map(([id,o])=>({...o,id})) : [];
  const pending = orders.filter(o => o.status !== 'مكتمل' && o.status !== 'ملغي' && o.kd1sId);
  if (!pending.length) return;

  for (const order of pending) {
    try {
      const data = await kd1sRequest({ action: 'status', order: order.kd1sId });
      if (!data || !data.status) continue;

      const s = data.status.toLowerCase();
      let newStatus = null;

      if (s === 'completed') newStatus = 'مكتمل';
      else if (s === 'cancelled' || s === 'canceled') newStatus = 'ملغي';
      else if (s === 'processing') newStatus = 'قيد التنفيذ';
      else if (s === 'in progress') newStatus = 'جاري التنفيذ';
      else if (s === 'partial') newStatus = 'منجز جزئياً';

      if (newStatus && newStatus !== order.status) {
        if (newStatus === 'ملغي' && order.status !== 'ملغي') {
          const refundAmount = parseFloat(order.cost || 0);
          const newBalance = parseFloat(currentUserData.balance || 0) + refundAmount;
          
          await update(ref(db, `users/${currentUser}`), {
            balance: newBalance,
            [`orders/${order.id}`]: { ...order, status: 'ملغي', refunded: true }
          });
          
          showToast(currentLanguage === 'en' ? `✅ Refunded $${refundAmount.toFixed(4)}` : `✅ تم استرجاع $${refundAmount.toFixed(4)} من الطلب الملغي`);
          
          const msg = `❌ طلب ملغي مع رجوع مبلغ - علي ستور\n━━━━━━━━━━━━\n👤 ${currentUserData.name} (@${currentUser})\n📦 رقم kd1s: ${order.kd1sId}\n⚙️ ${order.service}\n💰 المبلغ المُرجع: $${refundAmount.toFixed(4)}\n💳 الرصيد الجديد: $${newBalance.toFixed(4)}`;
          fetch(`https://api.telegram.org/bot${TG_BOT_TOKEN}/sendMessage`, {
            method: 'POST',
            headers: {'Content-Type':'application/json'},
            body: JSON.stringify({ chat_id: TG_CHAT_ID, text: msg })
          }).catch(()=>{});
          
          return;
        }
        
        await update(ref(db, `users/${currentUser}/orders/${order.id}`), { status: newStatus });
        
        if (newStatus === 'مكتمل') {
          showToast(currentLanguage === 'en' ? '✅ Order Completed!' : '✅ اكتمل طلبك الخاص');
          const msg = `✅ اكتمل طلب - علي ستور\n━━━━━━━━━━━━\n👤 ${currentUserData.name} (@${currentUser})\n📦 رقم kd1s: ${order.kd1sId}\n⚙️ ${order.service}\nالكمية: ${(order.qty||0).toLocaleString()}\nالتكلفة: $${order.cost}`;
          fetch(`https://api.telegram.org/bot${TG_BOT_TOKEN}/sendMessage`, {
            method: 'POST',
            headers: {'Content-Type':'application/json'},
            body: JSON.stringify({ chat_id: TG_CHAT_ID, text: msg })
          }).catch(()=>{});
        }
      }
    } catch(e) { console.log('status check error:', e); }
  }
}

function startOrderChecker() {
  if (orderCheckerInterval) clearInterval(orderCheckerInterval);
  orderCheckerInterval = setInterval(checkOrderStatuses, 30000);
  setTimeout(checkOrderStatuses, 5000);
}

function stopOrderChecker() {
  if (orderCheckerInterval) { clearInterval(orderCheckerInterval); orderCheckerInterval = null; }
}

// تهيئة الدخول التلقائي
(async function(){
  const session=localStorage.getItem('ali_session');
  if(session==='__admin__'){ document.getElementById('loadingScreen').style.display='none'; showAdminPanel(); }
  else if(session){
    try{
      const snap=await get(ref(db,`users/${session}`));
      document.getElementById('loadingScreen').style.display='none';
      if(snap.exists()){ currentUser=session; showMainApp(); }
      else{ localStorage.removeItem('ali_session'); document.getElementById('authScreen').classList.add('active'); }
    }catch(e){ document.getElementById('loadingScreen').style.display='none'; document.getElementById('authScreen').classList.add('active'); }
  } else { document.getElementById('loadingScreen').style.display='none'; document.getElementById('authScreen').classList.add('active'); }
  
  switchLanguage(currentLanguage, document.querySelector(`.lang-pill[onclick*="'${currentLanguage}'"]`));
})();
</script>
</body>
</html>

```
