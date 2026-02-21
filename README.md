<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>معرض أعمالي الاحترافي</title>
    <style>
        :root {
            --primary: #00d2ff;
            --secondary: #3a7bd5;
            --dark: #1a1a2e;
            --light: #ffffff;
            --gray: #f4f4f4;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--dark);
            color: var(--light);
            scroll-behavior: smooth;
        }

        /* الهيدر */
        header {
            height: 60vh;
            background: linear-gradient(rgba(26, 26, 46, 0.8), rgba(26, 26, 46, 0.8)), 
                        url('https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&q=80&w=1000') no-repeat center/cover;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        header h1 { font-size: 3.5rem; margin-bottom: 10px; color: var(--primary); }
        header p { font-size: 1.5rem; opacity: 0.8; }

        .container { max-width: 1100px; margin: auto; padding: 20px; }

        /* معرض الأعمال */
        .section-title { text-align: center; margin: 50px 0; font-size: 2rem; color: var(--primary); }

        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }

        .project-card {
            background: #16213e;
            border-radius: 15px;
            overflow: hidden;
            transition: 0.4s;
            border: 1px solid #252934;
        }

        .project-card:hover { transform: translateY(-10px); box-shadow: 0 10px 20px rgba(0,210,255,0.2); }

        .project-img { width: 100%; height: 200px; background: #252934; display: flex; align-items: center; justify-content: center; font-weight: bold; }

        .project-info { padding: 20px; }
        .project-info h3 { margin: 0 0 10px 0; color: var(--primary); }

        /* نموذج الاتصال */
        .contact-form {
            background: #16213e;
            padding: 40px;
            border-radius: 15px;
            max-width: 600px;
            margin: 50px auto;
        }

        .form-group { margin-bottom: 20px; }
        input, textarea {
            width: 100%;
            padding: 12px;
            border-radius: 8px;
            border: 1px solid #252934;
            background: #1a1a2e;
            color: white;
            box-sizing: border-box;
        }

        .submit-btn {
            background: linear-gradient(to left, var(--primary), var(--secondary));
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 30px;
            cursor: pointer;
            width: 100%;
            font-size: 1.1rem;
            transition: 0.3s;
        }

        .submit-btn:hover { opacity: 0.9; transform: scale(1.02); }

        footer { text-align: center; padding: 40px; color: #555; border-top: 1px solid #252934; }
    </style>
</head>
<body>

    <header>
        <h1>مرحباً، أنا المبدع القادم</h1>
        <p>أقوم بتحويل الأفكار المعقدة إلى واجهات بسيطة وذكية</p>
    </header>

    <div class="container">
        <h2 class="section-title">مشاريعي المختارة</h2>
        <div class="portfolio-grid">
            <div class="project-card">
                <div class="project-img">مشروع 1</div>
                <div class="project-info">
                    <h3>متجر إلكتروني ذكي</h3>
                    <p>منصة متكاملة للبيع عبر الإنترنت مع نظام دفع آمن.</p>
                </div>
            </div>
            <div class="project-card">
                <div class="project-img">مشروع 2</div>
                <div class="project-info">
                    <h3>تطبيق تحليل البيانات</h3>
                    <p>لوحة تحكم تفاعلية لعرض البيانات باستخدام الذكاء الاصطناعي.</p>
                </div>
            </div>
            <div class="project-card">
                <div class="project-img">مشروع 3</div>
                <div class="project-info">
                    <h3>موقع خدماتي</h3>
                    <p>واجهة عصرية لتقديم الاستشارات التقنية بشكل مبسط.</p>
                </div>
            </div>
        </div>

        <h2 class="section-title">لنعمل معاً</h2>
        <div class="contact-form">
            <form>
                <div class="form-group">
                    <input type="text" placeholder="الاسم الكامل" required>
                </div>
                <div class="form-group">
                    <input type="email" placeholder="البريد الإلكتروني" required>
                </div>
                <div class="form-group">
                    <textarea rows="5" placeholder="رسالتك أو تفاصيل مشروعك..." required></textarea>
                </div>
                <button type="submit" class="submit-btn">إرسال الرسالة</button>
            </form>
        </div>
    </div>

    <footer>
        <p>تم التصميم بواسطة Gemini 3 Flash &copy; 2026</p>
    </footer>

</body>
</html>

