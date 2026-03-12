<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عمران وزريق - Voir Nos Réalisations</title>
    <!-- خطوط عربية جميلة من جوجل -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&family=Tajawal:wght@400;700&display=swap" rel="stylesheet">
    <!-- أيقونات FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --primary-color: #005f73; /* لون أزرق عميق يوحي بالثقة والرخام */
            --secondary-color: #94d2bd; /* لون فاتح للزليج */
            --accent-color: #ee9b00; /* لون ذهبي للتميز */
            --bg-color: #f8f9fa;
            --text-color: #333;
            --white: #ffffff;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Tajawal', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.6;
            padding-bottom: 80px; /* مساحة للشريط السفلي إذا لزم الأمر */
        }

        /* الهيدر */
        header {
            background: linear-gradient(135deg, var(--primary-color), #0a9396);
            color: var(--white);
            text-align: center;
            padding: 40px 20px;
            border-bottom-left-radius: 30px;
            border-bottom-right-radius: 30px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        header h1 {
            font-size: 1.8rem;
            margin-bottom: 10px;
            font-weight: 700;
        }

        header .subtitle {
            font-family: 'Cairo', sans-serif;
            font-size: 1.2rem;
            opacity: 0.9;
            letter-spacing: 1px;
        }

        header .stars {
            font-size: 1.5rem;
            color: var(--accent-color);
            margin-top: 10px;
        }

        /* الأقسام العامة */
        section {
            padding: 25px 20px;
            margin: 15px auto;
            max-width: 600px;
            background: var(--white);
            border-radius: 15px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }

        h2 {
            color: var(--primary-color);
            border-right: 4px solid var(--accent-color);
            padding-right: 10px;
            margin-bottom: 15px;
            font-size: 1.4rem;
        }

        p {
            margin-bottom: 10px;
            font-size: 1rem;
        }

        /* قائمة الخدمات */
        .services-list {
            list-style: none;
        }

        .services-list li {
            background: #eefbff;
            margin-bottom: 8px;
            padding: 10px 15px;
            border-radius: 8px;
            display: flex;
            align-items: center;
        }

        .services-list li i {
            color: var(--primary-color);
            margin-left: 10px;
            font-size: 1.2rem;
        }

        /* لماذا تختارنا */
        .features-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .feature-card {
            background: var(--bg-color);
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            border: 1px solid #eee;
        }

        .feature-card i {
            color: var(--accent-color);
            font-size: 1.5rem;
            margin-bottom: 8px;
        }

        .feature-card span {
            display: block;
            font-weight: bold;
            font-size: 0.9rem;
        }

        .discount-note {
            background-color: #fff3cd;
            color: #856404;
            padding: 10px;
            border-radius: 8px;
            font-size: 0.9rem;
            margin-top: 15px;
            border: 1px solid #ffeeba;
        }

        /* نموذج الحجز */
        .booking-form input, 
        .booking-form textarea, 
        .booking-form select {
            width: 100%;
            padding: 12px;
            margin-bottom: 15px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-family: 'Tajawal', sans-serif;
            font-size: 1rem;
        }

        .btn-submit {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            font-size: 1.1rem;
            cursor: pointer;
            width: 100%;
            transition: background 0.3s;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 10px;
        }

        .btn-submit:hover {
            background-color: #004c5c;
        }

        /* معلومات الاتصال */
        .contact-info {
            text-align: center;
        }

        .contact-item {
            margin-bottom: 15px;
            font-size: 1.1rem;
        }

        .contact-item a {
            color: var(--primary-color);
            text-decoration: none;
            font-weight: bold;
        }

        .social-buttons {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
        }

        .social-btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            color: white;
            font-size: 1.5rem;
            text-decoration: none;
            transition: transform 0.2s;
        }

        .social-btn:active {
            transform: scale(0.95);
        }

        .fb { background-color: #1877F2; }
        .wa { background-color: #25D366; }
        .phone { background-color: var(--primary-color); }

        footer {
            text-align: center;
            padding: 20px;
            font-size: 0.8rem;
            color: #777;
        }

    </style>
</head>
<body>

    <header>
        <h1>عمران وزريق</h1>
        <div class="subtitle">VOIR NOS RÉALISATIONS</div>
        <div class="stars">🌟 🌟 🌟</div>
        <p style="margin-top: 10px; font-size: 0.9rem;">خبرة في الرخام والزليج بمراكش</p>
    </header>

    <!-- قسم التقديم -->
    <section>
        <h2><i class="fas fa-home"></i> من نحن</h2>
        <p>مرحباً بكم في <strong>عمران وزريق</strong>. نقدم لكم خدمة صناعة الجلاسات الرخامية أو بالزليج بمراكش، مع تغطية شاملة لجميع احتياجاتكم اليومية.</p>
        <p>سواء كنتم تحتاجون إلى:</p>
        <ul class="services-list">
            <li><i class="fas fa-check-circle"></i> أمكن في المطبخ</li>
            <li><i class="fas fa-check-circle"></i> إصلاح أرضية</li>
            <li><i class="fas fa-check-circle"></i> إصلاحات عامودية</li>
            <li><i class="fas fa-check-circle"></i> تجهيز الحمامات</li>
        </ul>
        <p style="margin-top: 10px; font-weight: bold;">نحن هنا لخدمتكم!</p>
    </section>

    <!-- قسم لماذا تختارنا -->
    <section>
        <h2><i class="fas fa-star"></i> لماذا تختارنا؟</h2>
        <div class="features-grid">
            <div class="feature-card">
                <i class="fas fa-shipping-fast"></i>
                <span>سرعة التوصيل</span>
            </div>
            <div class="feature-card">
                <i class="fas fa-shield-alt"></i>
                <span>أمان وموثوقية</span>
            </div>
            <div class="feature-card">
                <i class="fas fa-tags"></i>
                <span>أسعار تنافسية</span>
            </div>
            <div class="feature-card">
                <i class="fas fa-headset"></i>
                <span>خدمة عملاء ممتازة</span>
            </div>
        </div>
        <div class="discount-note">
            <i class="fas fa-gift"></i> <strong>عرض خاص:</strong> نقدم عروضاً وتخفيضات للعملاء حسب المسافة. لن يتجاوز ثمن الحجز المبلغ الذي تقدمه لنا!
        </div>
    </section>

    <!-- قسم تحديد الموعد -->
    <section id="booking">
        <h2><i class="fas fa-calendar-alt"></i> تحديد موعد / استشارة</h2>
        <p style="font-size: 0.9rem; margin-bottom: 15px;">يرجى ملء البيانات وسنقوم بالتواصل معك لتأكيد الموعد أو إرسال عرض السعر.</p>
        
        <form class="booking-form" id="orderForm" onsubmit="sendToWhatsApp(event)">
            <input type="text" id="name" placeholder="الاسم الكامل" required>
            <input type="tel" id="phone" placeholder="رقم الهاتف" required>
            <select id="serviceType">
                <option value="" disabled selected>اختر نوع الخدمة</option>
                <option value="تركيب رخام">تركيب رخام</option>
                <option value="تركيب زليج">تركيب زليج</option>
                <option value="إصلاح مطبخ">إصلاح مطبخ</option>
                <option value="إصلاح حمام">إصلاح حمام</option>
                <option value="أرضيات">أرضيات</option>
                <option value="أخرى">أخرى</option>
            </select>
            <input type="date" id="date" required>
            <textarea id="message" rows="3" placeholder="اكتب تفاصيل الطلب أو ملاحظات إضافية..."></textarea>
            
            <button type="submit" class="btn-submit">
                <i class="fab fa-whatsapp"></i> إرسال الطلب عبر واتساب
            </button>
        </form>
    </section>

    <!-- قسم الاتصال والعنوان -->
    <section class="contact-info">
        <h2><i class="fas fa-address-book"></i> اتصل بنا الآن</h2>
        
        <div class="contact-item">
            <i class="fas fa-phone-alt" style="color: var(--primary-color);"></i>
            <br>
            <a href="tel:+212701211261">+212 701211261</a>
        </div>

        <div class="contact-item">
            <i class="fas fa-map-marker-alt" style="color: var(--accent-color);"></i>
            <br>
            <strong>العنوان:</strong><br>
            مراكش - تاركة - 16-02ـ01
        </div>

        <div class="social-buttons">
            <!-- زر الاتصال -->
            <a href="tel:+212701211261" class="social-btn phone">
                <i class="fas fa-phone"></i>
            </a>
            <!-- زر الفيسبوك -->
            <a href="https://www.facebook.com/profile.php?id=61585611085695" target="_blank" class="social-btn fb">
                <i class="fab fa-facebook-f"></i>
            </a>
            <!-- زر الواتساب المباشر -->
            <!-- ملاحظة: الرابط الذي وضعته يحتوي على صيغة غير معتادة، قمت بتصحيحها لترسل لرقمك المغربي -->
            <a href="https://wa.me/212701211261" target="_blank" class="social-btn wa">
                <i class="fab fa-whatsapp"></i>
            </a>
        </div>
    </section>

    <footer>
        <p>جميع الحقوق محفوظة © 2026 عمران وزريق<br>VOIR NOS RÉALISATIONS</p>
    </footer>

    <script>
        function sendToWhatsApp(e) {
            e.preventDefault();
            
            // جمع البيانات من النموذج
            const name = document.getElementById('name').value;
            const phone = document.getElementById('phone').value;
            const service = document.getElementById('serviceType').value;
            const date = document.getElementById('date').value;
            const message = document.getElementById('message').value;

            // رقم هاتف الشركة (بدون علامة +)
            const companyNumber = "212701211261";

            // بناء الرسالة
            const text = `*طلب جديد من التطبيق* %0a` +
                         `------------------------%0a` +
                         `👤 *الاسم:* ${name}%0a` +
                         `📱 *الهاتف:* ${phone}%0a` +
                         `🛠️ *الخدمة المطلوبة:* ${service}%0a` +
                         `📅 *تاريخ الموعد المقترح:* ${date}%0a` +
                         `📝 *الرسالة:* ${message}%0a` +
                         `------------------------%0a` +
                         `أرجو تأكيد الموعد والسعر.`;

            // فتح واتساب
            const url = `https://wa.me/${companyNumber}?text=${text}`;
            window.open(url, '_blank');
        }
    </script>
</body>
</html>

