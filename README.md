<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>الحقني | المساعدة العاجلة على الطريق - الفضاء الذكي</title>
    <!-- Fonts & Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background: radial-gradient(ellipse at 30% 40%, #0a0f1e, #03050b);
            color: #eef5ff;
            scroll-behavior: smooth;
            overflow-x: hidden;
            position: relative;
        }

        /* Stars background */
        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .star {
            position: absolute;
            background-color: #fff;
            border-radius: 50%;
            opacity: 0.8;
            box-shadow: 0 0 8px rgba(255,255,200,0.8);
            animation: floatStar linear infinite;
        }

        @keyframes floatStar {
            0% { transform: translateY(0vh) translateX(0) rotate(0deg); opacity: 0.3; }
            50% { opacity: 1; }
            100% { transform: translateY(100vh) translateX(20px) rotate(360deg); opacity: 0.2; }
        }

        @keyframes twinkle {
            0% { opacity: 0.2; transform: scale(1);}
            100% { opacity: 1; transform: scale(1.3);}
        }

        .container {
            position: relative;
            z-index: 2;
            max-width: 1400px;
            margin: 0 auto;
            padding: 1rem 2rem;
        }

        .glow-text {
            text-shadow: 0 0 6px #b0f0ff, 0 0 12px #4effdc, 0 0 20px #00a6c4;
        }

        h2 {
            font-size: 2rem;
            margin-bottom: 1rem;
            border-right: 4px solid #0ff;
            padding-right: 1rem;
            display: inline-block;
        }

        /* Navigation */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            background: rgba(0,0,0,0.65);
            backdrop-filter: blur(12px);
            border-radius: 60px;
            padding: 0.8rem 2rem;
            margin-bottom: 2rem;
            border: 1px solid rgba(0,255,255,0.2);
        }

        .logo i {
            font-size: 2rem;
            color: #0ff;
            margin-left: 0.5rem;
        }

        .nav-links {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .nav-links a {
            color: #eef5ff;
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 40px;
            transition: 0.2s;
        }

        .nav-links a:hover, .nav-links a.active {
            background: rgba(0, 255, 255, 0.2);
            text-shadow: 0 0 6px cyan;
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 1rem;
            background: rgba(0, 255, 255, 0.15);
            padding: 0.3rem 1rem;
            border-radius: 40px;
        }

        .logout-btn {
            background: rgba(255, 50, 50, 0.3);
            border: 1px solid #ff6666;
            padding: 0.3rem 0.8rem;
            border-radius: 30px;
            color: #ffaaaa;
            cursor: pointer;
            font-size: 0.8rem;
        }

        .logout-btn:hover {
            background: rgba(255, 50, 50, 0.6);
            color: white;
        }

        /* Page sections */
        .page {
            display: none;
            animation: fadeSlide 0.5s ease-out;
            background: rgba(8, 12, 25, 0.55);
            backdrop-filter: blur(2px);
            border-radius: 2rem;
            padding: 2rem;
            margin-top: 1rem;
            border: 1px solid rgba(0, 255, 255, 0.25);
        }

        .active-page {
            display: block;
        }

        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(15px);}
            to { opacity: 1; transform: translateY(0);}
        }

        /* Cards */
        .services-grid, .features-grid, .faq-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 1.8rem;
            margin-top: 2rem;
        }

        .card {
            background: rgba(0, 0, 0, 0.65);
            backdrop-filter: blur(5px);
            border-radius: 1.5rem;
            padding: 1.5rem;
            transition: 0.25s;
            border: 1px solid rgba(0, 255, 255, 0.3);
        }

        .card i {
            font-size: 2.5rem;
            color: #0ff;
            margin-bottom: 1rem;
        }

        .card h3 {
            margin-bottom: 0.8rem;
            font-size: 1.5rem;
        }

        .card:hover {
            transform: translateY(-8px);
            border-color: #0ff;
            box-shadow: 0 0 25px rgba(0,255,255,0.4);
        }

        .btn {
            background: linear-gradient(95deg, #00b8b0, #0088aa);
            border: none;
            padding: 0.7rem 1.4rem;
            border-radius: 2rem;
            font-family: 'Cairo', sans-serif;
            font-weight: bold;
            color: white;
            cursor: pointer;
            transition: 0.2s;
            font-size: 1rem;
        }

        .btn-outline {
            background: transparent;
            border: 1px solid #0ff;
            color: #0ff;
        }

        .btn:hover {
            transform: scale(1.02);
            background: #00d4ff;
            color: #010101;
        }

        .modern-input {
            width: 100%;
            padding: 0.9rem 1.5rem;
            margin: 0.8rem 0;
            background: rgba(20, 30, 55, 0.5);
            border: 1px solid rgba(0, 255, 200, 0.6);
            border-radius: 60px;
            color: #ffffff;
            font-family: 'Cairo', sans-serif;
            font-size: 1rem;
            outline: none;
        }

        .modern-input:focus {
            border-color: #0ff;
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.5);
        }

        /* Auth Page Styles */
        #authPage {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(ellipse at 30% 40%, #0a0f1e, #03050b);
            z-index: 1000;
            display: flex;
            justify-content: center;
            align-items: center;
            margin: 0;
            border-radius: 0;
        }

        .auth-container {
            max-width: 500px;
            width: 90%;
            margin: 0 auto;
        }

        .auth-card {
            background: rgba(0, 0, 0, 0.85);
            backdrop-filter: blur(15px);
            border-radius: 2rem;
            padding: 2rem;
            border: 1px solid rgba(0, 255, 255, 0.4);
            box-shadow: 0 0 50px rgba(0, 255, 255, 0.2);
        }

        .auth-tabs {
            display: flex;
            gap: 1rem;
            margin-bottom: 2rem;
            border-bottom: 1px solid rgba(0, 255, 255, 0.3);
            padding-bottom: 0.5rem;
        }

        .auth-tab {
            flex: 1;
            text-align: center;
            padding: 0.8rem;
            cursor: pointer;
            border-radius: 2rem;
            transition: all 0.3s;
            font-weight: 600;
        }

        .auth-tab.active {
            background: rgba(0, 255, 255, 0.2);
            box-shadow: 0 0 15px rgba(0, 255, 255, 0.3);
        }

        .auth-form {
            display: none;
        }

        .auth-form.active-form {
            display: block;
        }

        .auth-message {
            text-align: center;
            margin-top: 1rem;
            font-size: 0.85rem;
            color: #ffaa66;
        }

        .error-message {
            color: #ff6666;
            font-size: 0.85rem;
            margin-top: 0.5rem;
            text-align: center;
        }

        .footer-social {
            margin-top: 3rem;
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(12px);
            border-radius: 2rem;
            padding: 2rem;
            text-align: center;
        }

        .social-icons {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin: 1.5rem 0;
            flex-wrap: wrap;
        }

        .social-icons a {
            color: #0ff;
            font-size: 2rem;
            transition: 0.2s;
        }

        .social-icons a:hover {
            transform: scale(1.2);
            color: white;
        }

        @media (max-width: 780px) {
            .container { padding: 1rem; }
            nav { flex-direction: column; gap: 1rem; }
            h2 { font-size: 1.6rem; }
        }
    </style>
</head>
<body>
<div class="stars" id="starsContainer"></div>

<!-- PAGE: LOGIN / REGISTER - تظهر أولاً -->
<div id="authPage">
    <div class="auth-container">
        <div class="auth-card">
            <h2 class="glow-text" style="text-align: center;">🚗 الحقني</h2>
            <p style="text-align: center; margin-bottom: 1.5rem;">المساعدة العاجلة على الطريق</p>
            
            <div class="auth-tabs">
                <div class="auth-tab active" onclick="switchAuthTab('login')">تسجيل الدخول</div>
                <div class="auth-tab" onclick="switchAuthTab('register')">إنشاء حساب</div>
            </div>
            
            <!-- Login Form -->
            <div id="loginForm" class="auth-form active-form">
                <input type="email" id="loginEmail" placeholder="البريد الإلكتروني">
                <input type="password" id="loginPassword" placeholder="كلمة المرور">
                <button id="doLoginBtn" class="btn" style="width: 100%;">دخول</button>
                <div id="loginError" class="error-message"></div>
            </div>
            
            <!-- Register Form -->
            <div id="registerForm" class="auth-form">
                <input type="email" id="registerEmail" placeholder="البريد الإلكتروني">
                <input type="password" id="registerPassword" placeholder="كلمة المرور">
                <input type="password" id="confirmPassword" placeholder="تأكيد كلمة المرور">
                <button id="doRegisterBtn" class="btn" style="width: 100%;">إنشاء حساب</button>
                <div id="registerError" class="error-message"></div>
            </div>
        </div>
    </div>
</div>

<!-- MAIN APP CONTENT - يظهر بعد تسجيل الدخول -->
<div id="mainApp" style="display: none;">
    <div class="container">
        <nav>
            <div class="logo glow-text"><i class="fas fa-car-crash"></i> الحقني</div>
            <div class="nav-links" id="navLinks">
                <a href="#" data-page="home" class="active">🏠 الرئيسية</a>
                <a href="#" data-page="services">🛠️ الخدمات</a>
                <a href="#" data-page="request">📢 طلب مساعدة</a>
                <a href="#" data-page="myorders">📋 طلباتي</a>
                <a href="#" data-page="features">✨ الميزات</a>
                <a href="#" data-page="faq">❓ الأسئلة</a>
                <a href="#" data-page="contact">📞 تواصل</a>
            </div>
            <div class="user-info">
                <span><i class="fas fa-user"></i> <span id="userEmailDisplay"></span></span>
                <button id="logoutBtn" class="logout-btn">تسجيل خروج</button>
            </div>
        </nav>

        <!-- HOME PAGE -->
        <div id="home" class="page active-page">
            <h2 class="glow-text">⭐ مرحباً بك في الحقني</h2>
            <p style="font-size:1.2rem; margin-top:1rem;">تطبيق المساعدة العاجلة للسيارات والشاحنات في الجزائر — 24 ساعة، سرعة فائقة، خدمات متكاملة.</p>
            <div class="services-grid" style="margin-top:2rem;">
                <div class="card"><i class="fas fa-wrench"></i><h3>ميكانيكي متنقل</h3><p>إصلاح عاجل في موقع العطل.</p></div>
                <div class="card"><i class="fas fa-gas-pump"></i><h3>توصيل وقود</h3><p>نفذ البنزين؟ نوصل لك الوقود.</p></div>
                <div class="card"><i class="fas fa-oil-can"></i><h3>زيوت وقطع غيار</h3><p>توصيل الزيوت المناسبة.</p></div>
                <div class="card"><i class="fas fa-truck"></i><h3>ديبناج (سحب)</h3><p>شاحنة رفع لنقل سيارتك.</p></div>
            </div>
            <div style="margin-top:2rem;text-align:center;">
                <button class="btn" id="quickRequestBtnHome">📱 اطلب المساعدة الآن</button>
            </div>
        </div>

        <!-- SERVICES PAGE -->
        <div id="services" class="page">
            <h2 class="glow-text">🚛 جميع الخدمات</h2>
            <div class="services-grid">
                <div class="card"><i class="fas fa-tools"></i><h3>إصلاح ميكانيكي</h3><p>ميكانيكي محترف يصل إلى موقعك خلال دقائق.</p></div>
                <div class="card"><i class="fas fa-tint"></i><h3>توصيل الزيوت</h3><p>زيت محرك, ناقل حركة, فرامل حسب الطلب.</p></div>
                <div class="card"><i class="fas fa-charging-station"></i><h3>توصيل الوقود</h3><p>بنزين، ديزل، غاز — نصل لأي مكان.</p></div>
                <div class="card"><i class="fas fa-car-battery"></i><h3>بطارية وقطع غيار</h3><p>توصيل بطاريات، إطارات، قطع غيار.</p></div>
                <div class="card"><i class="fas fa-map-marked-alt"></i><h3>توجيه إلى ورشات</h3><p>أقرب ورشة تصليح معتمدة.</p></div>
                <div class="card"><i class="fas fa-truck-moving"></i><h3>خدمة السحب</h3><p>سيارة ديبناج مجهزة لسحب جميع المركبات.</p></div>
            </div>
        </div>

        <!-- REQUEST PAGE -->
        <div id="request" class="page">
            <h2 class="glow-text">📢 طلب مساعدة فورية</h2>
            <div class="card" style="max-width:700px; margin:1rem auto;">
                <form id="helpRequestForm">
                    <label>نوع الخدمة *</label>
                    <select id="serviceType" required class="modern-input">
                        <option value="ميكانيكي متنقل">🔧 ميكانيكي متنقل</option>
                        <option value="توصيل وقود">⛽ توصيل وقود</option>
                        <option value="توصيل زيوت">🛢️ توصيل زيوت</option>
                        <option value="قطع غيار">⚙️ قطع غيار</option>
                        <option value="ديبناج (سحب)">🚚 ديبناج / سحب</option>
                        <option value="توجيه إلى ورشة">🗺️ توجيه إلى ورشة</option>
                    </select>
                    <label>وصف المشكلة (اختياري)</label>
                    <textarea rows="2" id="problemDesc" placeholder="مثال: السيارة لا تدور..." class="modern-input" style="border-radius:1rem;"></textarea>
                    <label>رقم هاتفك *</label>
                    <input type="tel" id="phoneReq" placeholder="05xxxxxxxx" required class="modern-input">
                    <label>الموقع الجغرافي</label>
                    <div style="display:flex; gap:0.5rem; flex-wrap:wrap;">
                        <button type="button" id="getLocationBtn" class="btn btn-outline" style="flex:1"><i class="fas fa-location-dot"></i> 📍 تحديد موقعي</button>
                        <input type="text" id="locationLink" placeholder="رابط الخريطة" class="modern-input" style="flex:2">
                    </div>
                    <p id="locationMsg" style="font-size:0.8rem; color:#aaf"></p>
                    <button type="submit" class="btn" style="width:100%; margin-top:1rem;">✨ إرسال الطلب ✨</button>
                </form>
            </div>
        </div>

        <!-- MY ORDERS PAGE -->
        <div id="myorders" class="page">
            <h2 class="glow-text">📋 طلباتي</h2>
            <div id="ordersContainer" class="order-list"><p style="text-align:center;">✨ لا توجد طلبات بعد ✨</p></div>
            <button id="refreshOrdersBtn" class="btn btn-outline" style="margin-top:1rem;">🔄 تحديث</button>
        </div>

        <!-- FEATURES PAGE -->
        <div id="features" class="page">
            <h2 class="glow-text">💎 الميزات الفريدة</h2>
            <div class="features-grid">
                <div class="card"><i class="fas fa-bolt"></i><h3>هز الهاتف</h3><p>هز جهازك لطلب المساعدة بسرعة.</p></div>
                <div class="card"><i class="fas fa-chart-line"></i><h3>متابعة الطلبات</h3><p>حالة الطلب محدثة بشكل فوري.</p></div>
                <div class="card"><i class="fas fa-map-pin"></i><h3>GPS دقيق</h3><p>تحديد موقعك بدقة عالية.</p></div>
                <div class="card"><i class="fas fa-headset"></i><h3>دعم 24/7</h3><p>فريق دعم جاهز لمساعدتك.</p></div>
            </div>
        </div>

        <!-- FAQ PAGE -->
        <div id="faq" class="page">
            <h2 class="glow-text">❓ الأسئلة الشائعة</h2>
            <div class="faq-grid">
                <div class="card"><h3>❓ كيف أطلب المساعدة؟</h3><p>اختر الخدمة، حدد موقعك، ثم أرسل الطلب.</p></div>
                <div class="card"><h3>⏱️ كم سرعة الاستجابة؟</h3><p>خلال 15-30 دقيقة حسب الموقع.</p></div>
                <div class="card"><h3>💰 هل التطبيق مجاني؟</h3><p>نعم، جميع الخدمات الأساسية مجانية.</p></div>
                <div class="card"><h3>🚗 هل تغطيون كل الجزائر؟</h3><p>نعمل حالياً في كبرى المدن والطرق السريعة.</p></div>
            </div>
        </div>

        <!-- CONTACT PAGE -->
        <div id="contact" class="page">
            <h2 class="glow-text">📞 تواصل معنا</h2>
            <div class="card" style="max-width:700px; margin:1rem auto;">
                <p><i class="fas fa-envelope"></i> support@alhaqni.com</p>
                <p><i class="fas fa-phone-alt"></i> الخط الساخن: 1555</p>
                <p><i class="fab fa-whatsapp"></i> واتساب: +213 789 456</p>
                <hr>
                <h3>الإبلاغ عن مشكلة</h3>
                <form id="reportIssue">
                    <textarea rows="3" placeholder="تفاصيل المشكلة..." id="reportMsg" class="modern-input" style="border-radius:1rem;"></textarea>
                    <button type="submit" class="btn" style="width:100%; margin-top:1rem;">إرسال</button>
                </form>
            </div>
        </div>

        <div class="footer-social">
            <div class="social-icons">
                <a href="#"><i class="fab fa-facebook-f"></i></a>
                <a href="#"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-twitter"></i></a>
            </div>
            <p>© 2025 الحقني — مساعدة الطريق بلا حدود</p>
        </div>
    </div>
</div>

<style>
    .order-list {
        background: rgba(0,0,0,0.5);
        border-radius: 1rem;
        padding: 1rem;
    }
    .order-item {
        border-bottom: 1px solid cyan;
        padding: 1rem;
        margin-bottom: 0.5rem;
    }
    .status-badge {
        display: inline-block;
        padding: 0.2rem 1rem;
        border-radius: 30px;
        font-size: 0.75rem;
        font-weight: bold;
    }
    .status-pending { background: #f0b400; color: #1e1a00; }
    .status-progress { background: #0a6eff; color: white; }
    .status-completed { background: #00cc88; color: #002b1a; }
    .status-cancelled { background: #aa2e4e; color: white; }
</style>

<script>
    // Google Sheets Web App URL
    const GOOGLE_SHEETS_URL = 'https://script.google.com/macros/s/AKfycbxuCURPGs_CW_I6Lg22uCXtREWHGbWGlthVcNnyAZJSXUKJmFfeIK-vOl1TaYfOWQFDUA/exec';
    
    let currentUser = null;
    
    // Generate stars
    function generateMovingStars() {
        const starsDiv = document.getElementById('starsContainer');
        starsDiv.innerHTML = '';
        for(let i = 0; i < 200; i++) {
            let star = document.createElement('div');
            star.classList.add('star');
            let size = Math.random() * 3 + 1;
            star.style.width = size + 'px';
            star.style.height = size + 'px';
            star.style.left = Math.random() * 100 + '%';
            star.style.top = Math.random() * 100 + '%';
            let duration = 8 + Math.random() * 15;
            star.style.animation = `floatStar ${duration}s linear infinite`;
            starsDiv.appendChild(star);
        }
    }
    generateMovingStars();
    
    // Switch between login and register tabs
    function switchAuthTab(tab) {
        const loginForm = document.getElementById('loginForm');
        const registerForm = document.getElementById('registerForm');
        const tabs = document.querySelectorAll('.auth-tab');
        
        if(tab === 'login') {
            loginForm.classList.add('active-form');
            registerForm.classList.remove('active-form');
            tabs[0].classList.add('active');
            tabs[1].classList.remove('active');
        } else {
            loginForm.classList.remove('active-form');
            registerForm.classList.add('active-form');
            tabs[0].classList.remove('active');
            tabs[1].classList.add('active');
        }
    }
    
    // Register user
    async function registerUser(email, password) {
        return new Promise((resolve, reject) => {
            fetch(GOOGLE_SHEETS_URL, {
                method: 'POST',
                mode: 'no-cors',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    action: 'register',
                    email: email,
                    password: password
                })
            }).then(() => {
                // Store user locally
                const users = JSON.parse(localStorage.getItem('users') || '[]');
                if(users.find(u => u.email === email)) {
                    reject(new Error('البريد الإلكتروني مسجل بالفعل'));
                    return;
                }
                const newUser = {
                    id: Date.now().toString(),
                    email: email,
                    password: password,
                    created_at: new Date().toISOString(),
                    last_login: new Date().toISOString()
                };
                users.push(newUser);
                localStorage.setItem('users', JSON.stringify(users));
                resolve(newUser);
            }).catch(() => {
                // Even with no-cors, we assume success and store locally
                const users = JSON.parse(localStorage.getItem('users') || '[]');
                if(users.find(u => u.email === email)) {
                    reject(new Error('البريد الإلكتروني مسجل بالفعل'));
                    return;
                }
                const newUser = {
                    id: Date.now().toString(),
                    email: email,
                    password: password,
                    created_at: new Date().toISOString(),
                    last_login: new Date().toISOString()
                };
                users.push(newUser);
                localStorage.setItem('users', JSON.stringify(users));
                resolve(newUser);
            });
        });
    }
    
    // Login user
    async function loginUser(email, password) {
        return new Promise((resolve, reject) => {
            const users = JSON.parse(localStorage.getItem('users') || '[]');
            const user = users.find(u => u.email === email && u.password === password);
            
            if(!user) {
                reject(new Error('البريد الإلكتروني أو كلمة المرور غير صحيحة'));
                return;
            }
            
            user.last_login = new Date().toISOString();
            localStorage.setItem('users', JSON.stringify(users));
            resolve(user);
        });
    }
    
    // Show main app
    function showMainApp() {
        document.getElementById('authPage').style.display = 'none';
        document.getElementById('mainApp').style.display = 'block';
        document.getElementById('userEmailDisplay').innerText = currentUser.email;
    }
    
    // Logout
    function logout() {
        currentUser = null;
        localStorage.removeItem('currentUser');
        document.getElementById('authPage').style.display = 'flex';
        document.getElementById('mainApp').style.display = 'none';
        document.getElementById('loginEmail').value = '';
        document.getElementById('loginPassword').value = '';
        document.getElementById('registerEmail').value = '';
        document.getElementById('registerPassword').value = '';
        document.getElementById('confirmPassword').value = '';
    }
    
    // Do login
    async function doLogin() {
        const email = document.getElementById('loginEmail').value.trim();
        const password = document.getElementById('loginPassword').value;
        const errorDiv = document.getElementById('loginError');
        
        if(!email || !password) {
            errorDiv.innerText = 'الرجاء إدخال البريد الإلكتروني وكلمة المرور';
            return;
        }
        
        try {
            const user = await loginUser(email, password);
            currentUser = user;
            localStorage.setItem('currentUser', JSON.stringify(user));
            showMainApp();
            errorDiv.innerText = '';
        } catch(error) {
            errorDiv.innerText = error.message;
        }
    }
    
    // Do register
    async function doRegister() {
        const email = document.getElementById('registerEmail').value.trim();
        const password = document.getElementById('registerPassword').value;
        const confirmPassword = document.getElementById('confirmPassword').value;
        const errorDiv = document.getElementById('registerError');
        
        if(!email || !password) {
            errorDiv.innerText = 'الرجاء ملء جميع الحقول';
            return;
        }
        
        if(password !== confirmPassword) {
            errorDiv.innerText = 'كلمة المرور وتأكيدها غير متطابقتين';
            return;
        }
        
        if(password.length < 4) {
            errorDiv.innerText = 'كلمة المرور يجب أن تكون 4 أحرف على الأقل';
            return;
        }
        
        try {
            const user = await registerUser(email, password);
            currentUser = user;
            localStorage.setItem('currentUser', JSON.stringify(user));
            showMainApp();
            errorDiv.innerText = '';
            switchAuthTab('login');
        } catch(error) {
            errorDiv.innerText = error.message;
        }
    }
    
    // Check if user is already logged in
    function checkAuth() {
        const savedUser = localStorage.getItem('currentUser');
        if(savedUser) {
            try {
                currentUser = JSON.parse(savedUser);
                showMainApp();
            } catch(e) {
                document.getElementById('authPage').style.display = 'flex';
                document.getElementById('mainApp').style.display = 'none';
            }
        } else {
            document.getElementById('authPage').style.display = 'flex';
            document.getElementById('mainApp').style.display = 'none';
        }
    }
    
    // Page navigation
    const pages = ['home','services','request','myorders','features','faq','contact'];
    function showPage(pageId) {
        pages.forEach(p => {
            const el = document.getElementById(p);
            if(el) el.classList.remove('active-page');
        });
        document.getElementById(pageId).classList.add('active-page');
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.classList.remove('active');
            if(link.getAttribute('data-page') === pageId) link.classList.add('active');
        });
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }
    
    // Orders functions
    let orders = JSON.parse(localStorage.getItem('haqni_orders')) || [];
    function saveOrders() { localStorage.setItem('haqni_orders', JSON.stringify(orders)); }
    function renderOrders() {
        const container = document.getElementById('ordersContainer');
        if(!container) return;
        if(orders.length === 0) {
            container.innerHTML = '<p style="text-align:center;">✨ لا توجد طلبات بعد ✨</p>';
            return;
        }
        container.innerHTML = '';
        orders.slice().reverse().forEach(order => {
            let statusClass = '';
            if(order.status === 'pending') statusClass = 'status-pending';
            else if(order.status === 'in_progress') statusClass = 'status-progress';
            else if(order.status === 'completed') statusClass = 'status-completed';
            else if(order.status === 'cancelled') statusClass = 'status-cancelled';
            let statusText = {pending:'قيد الانتظار', in_progress:'قيد التنفيذ', completed:'مكتمل', cancelled:'ملغي'}[order.status] || 'قيد الانتظار';
            const div = document.createElement('div');
            div.className = 'order-item';
            div.innerHTML = `
                <strong><i class="fas fa-concierge-bell"></i> ${order.service}</strong><br>
                📞 ${order.phone} &nbsp;| 📍 ${order.location || 'موقع غير محدد'}<br>
                📝 ${order.description || 'لا يوجد وصف'}<br>
                <span class="status-badge ${statusClass}">${statusText}</span>
                <small style="float:left;">${new Date(order.timestamp).toLocaleString('ar-DZ')}</small>
                <div style="clear:both"></div>
                <button class="btn-outline" style="margin-top:6px; font-size:0.7rem;" onclick="cancelOrder('${order.id}')">إلغاء الطلب</button>
            `;
            container.appendChild(div);
        });
    }
    window.cancelOrder = function(id) {
        const idx = orders.findIndex(o => o.id === id);
        if(idx !== -1 && orders[idx].status !== 'completed' && orders[idx].status !== 'cancelled') {
            orders[idx].status = 'cancelled';
            saveOrders();
            renderOrders();
            alert("تم إلغاء الطلب بنجاح");
        } else alert("لا يمكن إلغاء طلب مكتمل أو ملغي");
    };
    function addOrder(service, phone, location, description) {
        const newOrder = {
            id: Date.now().toString() + Math.floor(Math.random()*1000),
            service, phone, location: location || 'تم تحديد الموقع تلقائياً', description,
            status: 'pending', timestamp: new Date().toISOString()
        };
        orders.unshift(newOrder);
        saveOrders();
        renderOrders();
        showPage('myorders');
        return newOrder;
    }
    
    // Event Listeners
    document.querySelectorAll('.nav-links a').forEach(link => {
        link.addEventListener('click', (e) => {
            e.preventDefault();
            const page = link.getAttribute('data-page');
            if(page && pages.includes(page)) showPage(page);
        });
    });
    
    document.getElementById('quickRequestBtnHome')?.addEventListener('click', () => showPage('request'));
    document.getElementById('doLoginBtn')?.addEventListener('click', doLogin);
    document.getElementById('doRegisterBtn')?.addEventListener('click', doRegister);
    document.getElementById('logoutBtn')?.addEventListener('click', logout);
    document.getElementById('refreshOrdersBtn')?.addEventListener('click', () => renderOrders());
    
    document.getElementById('loginPassword')?.addEventListener('keypress', (e) => {
        if(e.key === 'Enter') doLogin();
    });
    document.getElementById('confirmPassword')?.addEventListener('keypress', (e) => {
        if(e.key === 'Enter') doRegister();
    });
    
    const formReq = document.getElementById('helpRequestForm');
    if(formReq) {
        formReq.addEventListener('submit', (e) => {
            e.preventDefault();
            if(!currentUser) {
                alert('الرجاء تسجيل الدخول أولاً');
                return;
            }
            const serviceType = document.getElementById('serviceType').value;
            const problemDesc = document.getElementById('problemDesc').value;
            const phoneReq = document.getElementById('phoneReq').value;
            let locationLink = document.getElementById('locationLink').value;
            if(!phoneReq) { alert("الرجاء إدخال رقم الهاتف"); return; }
            if(!locationLink) locationLink = "لم يتم تحديد الموقع";
            addOrder(serviceType, phoneReq, locationLink, problemDesc);
            formReq.reset();
            alert("✅ تم إرسال الطلب بنجاح!");
        });
    }
    
    const getLocBtn = document.getElementById('getLocationBtn');
    if(getLocBtn) {
        getLocBtn.addEventListener('click', () => {
            if(navigator.geolocation) {
                navigator.geolocation.getCurrentPosition(pos => {
                    const mapsLink = `https://www.google.com/maps?q=${pos.coords.latitude},${pos.coords.longitude}`;
                    document.getElementById('locationLink').value = mapsLink;
                    document.getElementById('locationMsg').innerHTML = '✅ تم تحديد موقعك';
                }, () => document.getElementById('locationMsg').innerHTML = '⚠️ تعذر تحديد الموقع');
            }
        });
    }
    
    const reportForm = document.getElementById('reportIssue');
    if(reportForm) {
        reportForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const msg = document.getElementById('reportMsg').value;
            if(msg.trim() !== "") {
                alert(`شكراً، تم استلام بلاغك`);
                reportForm.reset();
            }
        });
    }
    
    renderOrders();
    checkAuth();
</script>
</body>
</html>
